# agy KV Cache 미스 심층 포렌식: 서버 라우팅 vs 클라이언트 Prefix 변형과 LCP 판별법

조사일: **2026-12-16** (KST)

[선행 분석: agy 컨텍스트 소모와 Usage Limit 급감 분석](./2026-12-16-agy-context-and-usage-limit-analysis.md)에서 확인한 2026-12-15 돌발 KV Cache 미스를 한 단계 더 깊게 검증한 후속 보고서입니다.
특히 **"연속된 두 요청의 LCP(Longest Common Prefix)를 비교하면 원인이 `agy`(클라이언트)인지 구글 서버인지 확정할 수 있는가?"**라는 질문과, 3가지 가설(① 서버 Replica Switching, ② 메모리 압박 Eviction, ③ `agy` Prompt Prefix 변경)을 로컬 SQLite DB(`conversations/*.db`) 포렌식으로 교차 검증한 결과를 정리합니다.

## 요약

1. **원문 LCP 비교는 클라이언트 vs 서버를 가르는 가장 확실한 기준이지만, 로컬 DB에는 과거 턴 원문이 남지 않습니다.**
   - `conversations/<id>.db`의 `gen_metadata`는 디스크 절약을 위해 **마지막 1개 턴만 전체 프롬프트(209KB~1.49MB)**를 저장하고, 이전 턴들은 약 `1.3KB`의 요약 메타데이터만 보관합니다.
2. **대신 `steps.metadata` 정밀 포렌식으로 가설 ①과 가설 ③이 모두 실제로 작동함을 확인했습니다.**
   - **가설 ① (서버 Replica Switching) 직접 입증**: 동일 384,627토큰 프롬프트 4연속 재시도에서 `cache_read_tokens`가 `378,836 → 382,578 → 382,578 → 378,836`으로 **왕복(후퇴)**한 사례와, 59분 전 `step 54` 경계(`157,767`)를 쳤다가 11초 전의 `407,354`로 즉시 복귀한 사례가 확인되었습니다.
   - **가설 ③ (`agy` Prompt Prefix 변경) 강력 정황 확인**: 생애 첫 모델 호출에서 이미 적중한 `~21.4K` 정적 Prefix 경계(`21,372`~`23,878`)가 `exit_plan_mode` 직후 4연속 미스 및 `[Message]` wakeup 직후 붕괴(`step 54~65`, `step 72`)에서 반복 관측되었으며, 이는 공개 이슈 `#1633`·`#2256`과 일치합니다.
   - **가설 ② (메모리 압박 Eviction)**: 이론적으로 컨텍스트 크기에 비례해 메모리 부담이 커지지만, 구글의 실제 캐시 교체 알고리즘(LRU 여부, 꼬리 우선 제거 등)과 Neon의 실제 메모리 사용량은 공개 정보로 확인할 수 없습니다.

```mermaid
flowchart TD
    Q["연속 요청 Req(t-1) vs Req(t) 비교"] --> HasRaw{"원문 프롬프트 캡처 가능?"}
    HasRaw -->|예: 로컬 프록시·캡처| LCP["LCP(Req(t-1), Req(t)) 계산"]
    HasRaw -->|아니오: 기존 로컬 DB| Meta["steps.metadata 간접 포렌식"]

    LCP -->|"LCP < prev_total (앞부분 변형)"| H3["가설 3 확정: agy Prompt Prefix 변경"]
    LCP -->|"LCP == prev_total 인데 cache_read 급락"| Server["구글 서버 측 확정: 가설 1(Replica Switch) 또는 2(Eviction)"]

    Meta -->|"동일 프롬프트 재시도 시 cache_read 후퇴/왕복"| H1["가설 1 입증: Replica Switching"]
    Meta -->|"정적 Prefix(~21.4K)만 잔존 + exit_plan_mode/wakeup 직후"| H3S["가설 3 강력 의심: #1633 / #2256 패턴"]
```

## 1. 연속 요청 간 LCP 판별 원리와 로컬 DB 한계

Gemini의 암묵적 캐시(Implicit Caching)는 요청 입력의 앞부분부터 토큰 단위로 일치하는 최대 공통 접두사(LCP)를 기준으로 적중 여부가 결정됩니다. 따라서 연속된 두 API 호출 `Req(t-1)`과 `Req(t)`의 실제 전송 payload(`systemInstruction`, `tools`, `contents`, `thinkingConfig`)를 확보해 바이트·토큰 단위 LCP를 계산하면 책임 소재가 즉시 갈립니다.

| 원문 LCP 측정 결과 | 서버 응답 `cache_read_tokens` | 판정 |
| --- | --- | --- |
| `LCP < prev_total` (예: `23,426`토큰 지점에서 불일치) | `~23,426` 이하 | **`agy` 책임 (가설 ③)**: 클라이언트가 앞쪽 도구 명세·시스템 프롬프트·과거 대화를 변경 또는 재정렬함 |
| `LCP == prev_total` (직전 턴 끝까지 100% 동일, 뒤에만 새 메시지 추가) | `0` 또는 `prev_total`보다 크게 낮음 | **구글 서버 책임 (가설 ① 또는 ②)**: 동일 prefix가 서버 레플리카 라우팅 불일치 또는 메모리 축출로 미스됨 |

### 로컬 `conversations/*.db` (`gen_metadata`) 확인 결과

과거 2026-12-15 호출들의 원문 LCP를 사후 계산할 수 있는지 확인하기 위해 주요 6개 세션의 `~/.gemini/antigravity-cli/conversations/<id>.db`를 점검했습니다.

| 세션 ID (앞 8자리) | 전체 `gen_metadata` 행 | `>1KB` 행 | 마지막 행 크기 (전체 프롬프트) | 이전 행 크기 (요약 메타데이터) |
| --- | ---: | ---: | ---: | ---: |
| `105f305c` | 1,167 | 1,167 | 1,227,739 B (`idx 1166`) | 1,283 ~ 1,297 B |
| `99119b92` | 67 | 67 | 1,404,665 B (`idx 66`) | 1,532 ~ 1,546 B |
| `24d4a28d` | 105 | 105 | 209,136 B (`idx 104`) | 1,267 ~ 1,275 B |
| `230dde73` | 136 | 136 | 1,494,050 B (`idx 135`) | 1,274 ~ 1,281 B |
| `6094a361` | 83 | 83 | 1,108,823 B (`idx 82`) | 1,261 ~ 1,277 B |
| `e66bf580` | 157 | 157 | 945,444 B (`idx 156`) | 1,272 ~ 1,284 B |

모든 DB에서 **마지막 1개 턴만 전체 프롬프트를 보관**하고 이전 턴의 원문은 덮어쓰기(또는 요약본으로 축소)합니다. 따라서 지나간 12/15 미스 건은 원문 바이트 LCP로 직접 diff할 수 없으며, `steps.metadata`의 토큰 경계·모델 ID·`exec_id`·`sessionID` 등 정황 신호를 조합해 검증해야 합니다.

## 2. 발생 원인별 3가지 가설과 포렌식 검증

### 가설 ① 서버 측 Replica Switching (직접 입증)

대규모 LLM 서빙 인프라에서는 여러 추론 서버(레플리카)가 요청을 분산 처리합니다. 직전 턴의 KV Cache를 보유한 레플리카 A가 아니라 다른 레플리카 B로 라우팅되면 캐시 미스가 발생하고, 이후 레플리카 A로 돌아오거나 B가 새 캐시를 채우면 다음 턴에 즉시 복구됩니다.

```text
14:03:23  AGY ──────→ Replica A  (KV Cache 409K 적중)
14:03:31  AGY ──────→ Replica B  (KV Cache 0 미스)
14:03:42  AGY ──────→ Replica A 또는 워밍된 Replica (KV Cache 412K 복구)
```

[Google 공식 Context Caching 문서](https://ai.google.dev/gemini-api/docs/caching) 역시 암묵적 캐시가 서버 용량과 요청 라우팅에 따라 퇴출되거나 미스될 수 있음을 명시하고 있습니다. 로컬 `steps.metadata`에서는 **클라이언트 prefix 변형(가설 ③)만으로는 설명할 수 없는 가설 ①의 직접 증거**가 두 건 확인되었습니다.

#### 증거 1: 동일 384,627토큰 프롬프트 4연속 재시도 중 `cache_read` 후퇴 (`24d4a28d` step 238~241)

```text
10:23:20Z  step 238  Hydrogen  tot=384,627  in=5,791  cache=378,836  out=5   (직전 step 229의 378,838 - 2)
10:23:27Z  step 239  Hydrogen  tot=384,627  in=2,049  cache=382,578  out=5
10:23:34Z  step 240  Hydrogen  tot=384,627  in=2,049  cache=382,578  out=5
10:23:39Z  step 241  Hydrogen  tot=384,627  in=5,791  cache=378,836  out=5   ← 382,578에서 다시 378,836으로 후퇴
```

19초 동안 완전히 동일한 `384,627`토큰 프롬프트를 4번 재시도하는 사이 캐시 적중 경계가 `378,836 → 382,578 → 382,578 → 378,836`으로 왕복했습니다. 클라이언트가 prefix 앞부분을 한 번 변형했다면 적중 길이가 앞으로 갔다가 다시 뒤로 후퇴할 수 없으며, 서로 다른 시점의 캐시를 들고 있는 **두 서빙 레플리카 사이를 오간 것**으로만 설명됩니다.

#### 증거 2: 59분 전 `step 54` 경계 적중 후 즉시 `407K` 복구 (`24d4a28d` step 231~235)

```text
09:15:07Z  step  54  Neon  tot=157,769
... (59분 경과) ...
10:13:51Z  step 231  Neon  tot=407,662  in= 23,246  cache=384,416
10:14:02Z  step 233  Neon  tot=409,208  in=251,441  cache=157,767   ← 59분 전 step 54 (157,769 - 2) 경계!
10:23:04Z  step 235  Neon  tot=411,109  in=  3,755  cache=407,354   ← 다음 턴에서 407K 즉시 복구
```

만약 `agy`가 `step 233`에서 `step 54` 직후의 과거 메시지를 변형했다면, 이후 `step 235`에서도 `407,354`가 아니라 `157,767` 근처에서 끊겼어야 합니다. **59분 전 `step 54` 캐시만 남아 있던 다른 레플리카로 `step 233`이 잠깐 라우팅되었다가 복귀한 것**으로 부합합니다.

#### 증거 3: 동일 `model_id`·`exec_id`·`sessionID`에서 8초 만에 `409K → 0 → 412K` (`99119b92` step 188~192)

```text
05:03:23Z  step 188  Neon (model_id=1532, exec=b1f48298)  in=  5,431  cache=409,535  tot=414,966
05:03:31Z  step 190  Neon (model_id=1532, exec=b1f48298)  in=415,701  cache=      0  tot=415,701
05:03:42Z  step 192  Neon (model_id=1532, exec=b1f48298)  in=  3,340  cache=412,917  tot=416,257
```

클라이언트 메타데이터(`model_id`, `exec_id`, `sessionID`)가 완전히 동일한 상태에서 8초 만에 전체 미스 후 즉시 99.2% 히트로 복구되었습니다. (복구 이유는 기존 레플리카 A로의 복귀이거나, 미스 요청 처리 중 새 레플리카 B에 캐시가 생성된 것 두 가지 모두 가능합니다.)

### 가설 ② 메모리 압박에 의한 Cache Eviction (이론적 근거와 미확인 경계)

일반적인 표준 Transformer(GQA 포함) 구조에서 KV Cache의 메모리 요구량은 다음과 같습니다.

$$
M_{\text{KV}} = 2 L N h_{\text{KV}} d_h b
$$

$$
M_{\text{KV}} \propto N
$$

- $L$: Transformer 레이어 수
- $N$: 컨텍스트 토큰 수
- $h_{\text{KV}}$: KV 헤드 수
- $d_h$: 헤드 차원
- $b$: 원소당 바이트 수

참고용으로 **80개 레이어, KV 헤드 8개, 헤드 차원 128, BF16($b=2$)**인 가상의 모델을 가정하면 컨텍스트 크기에 따른 KV Cache 메모리는 다음과 같습니다.

| 컨텍스트 크기 ($N$) | 가상 모델 KV Cache 메모리 |
| --- | ---: |
| 32K | 10 GiB |
| 128K | 40 GiB |
| 256K | 80 GiB |
| 512K | 160 GiB |

> **주의**: Gemini 4 Neon의 실제 아키텍처(MoE/하이브리드 어텐션 여부, 레이어 수, KV 헤드 수, 양자화 여부)와 메모리 사용량은 공개 정보로 확정할 수 없으므로 위 표는 비례 관계를 설명하기 위한 예시입니다.

다만 이번 작업 환경에는 **350K~500K 초대형 컨텍스트, 최대 19~21개 동시 세션, 반복적인 대용량 Read, 빈번한 Compaction**이 존재해 서버 측 캐시 메모리 관리 정책의 영향을 받을 가능성은 높습니다. 단, 구글의 실제 캐시 교체 알고리즘이 엄밀한 LRU인지, 혹은 긴 대화의 뒷부분부터 선택적으로 제거하는지는 공개 문서만으로 확인할 수 없습니다.

### 가설 ③ `agy`의 Prompt Prefix 변경 (강력한 정황 확인)

Gemini의 암묵적 캐시는 입력의 앞부분부터 일치하는 토큰을 재사용합니다.

```text
이전 호출:  [A 도구 명세] [B 시스템 프롬프트] [C 대화 기록]  [D 신규 입력]
다음 호출:  [A 도구 명세] [B 시스템 프롬프트] [C' 대화 기록] [E 신규 입력]
                                            ^ 여기서부터 불일치 → A+B까지만 캐시 히트
```

[Google 공식 Prompt Prefix Engineering 문서](https://ai.google.dev/gemini-api/docs/caching#prompt-prefix-engineering)가 명시하는 캐시 무효화 요인은 다음과 같습니다.

| 변경 사항 | 캐시 무효화 범위 |
| --- | --- |
| Thinking Level 변경 | 전체 Prefix |
| 도구 명세 추가·삭제·순서 변경 | 도구 명세 및 이후 컨텍스트 |
| 시스템 프롬프트 변경 | 시스템 프롬프트 및 이후 대화 |
| 기존 파일·대화 기록의 순서 또는 내용 변경 | 최초 변경 지점 이후 |
| Tool Signature(thought signature 등) 제거 | 기존 대화 재사용에 영향 가능 |

#### `21,372` / `23,426` 잔존 캐시 크기의 정체

`105f305c`의 **생애 첫 모델 호출(`step 2`)**을 확인하면 `~21.4K`와 `~23.9K` 숫자의 정체가 드러납니다.

```text
step 0: USER_INPUT (1,145 B)
step 1: SYSTEM_MESSAGE SessionStart hook (660 B)
step 2: PLANNER_RESPONSE  in=2,552  cache=21,372  tot=23,924
```

새 대화의 첫 턴에서 이미 `21,372`토큰이 캐시 적중했습니다. 즉 **`~21.4K`는 모든 세션이 공유하는 고정 정적 Prefix(시스템 프롬프트 + 19개 도구 스키마 + 102개 스킬 목록 + 글로벌 rules)**이고, **`~23.4K~23.9K`는 워크스페이스 규칙(`AGENTS.md`) + 첫 턴 경계**입니다.

따라서 미스 턴에서 `cache_read=21,372` 또는 `23,426`(12/15 `105f305c` step 461 등)이 관측될 때는 두 가능성이 경합합니다.

1. **(가설 ① 해석)** 다른 레플리카로 라우팅되었는데, 그 레플리카 메모리에는 동시 실행 중인 다른 세션들이 워밍해 둔 공용 정적 Prefix(`~21.4K` / 같은 워크스페이스의 `~23.4K`)만 살아 있는 경우
2. **(가설 ③ 해석)** `agy`가 대화 본문 `C`의 앞부분(초기 턴 부근)을 변형해 정적 Prefix `A+B`까지만 매칭되고 대화 본문 전체가 무효화된 경우

#### 실제로 가설 ③이 강하게 의심되는 구간 (`105f305c` step 51~72)

`105f305c`에서 `exit_plan_mode`(`step 51`) 직후의 시퀀스는 단순 랜덤 서버 미스로 보기 어려운 연속 패턴을 보입니다.

```text
10:34:04Z  step 51  Neon      in= 87,857  cache= 21,372  tot=109,229  tools=['exit_plan_mode']
10:35:02Z  step 54  Hydrogen  in=110,292  cache=      0  tot=110,292  (모델 전환 직후)
10:35:08Z  step 58  Hydrogen  in= 89,167  cache= 21,826  tot=110,993  ← 6초 뒤인데 또 21.8K만 히트
10:35:18Z  step 62  Hydrogen  in= 91,745  cache= 21,816  tot=113,561  ← 10초 뒤인데 또 21.8K만 히트
10:35:33Z  step 65  Hydrogen  in=116,328  cache=      0  tot=116,328  ← 15초 뒤 0 히트
10:35:38Z  step 68  Hydrogen  in=  2,569  cache=114,279  tot=116,848  (여기서야 대화 본문 히트 시작)
10:36:21Z  step 71  SYSTEM_MESSAGE ([Message] wakeup)
10:36:21Z  step 72  Hydrogen  in= 96,417  cache= 23,878  tot=120,295  ← wakeup 직후 23.9K로 붕괴
```

- `step 54 → 58 → 62 → 65`의 연속 4턴 워밍업 지연과 `step 71 [Message]` wakeup 직후 `step 72`의 `23,878` 붕괴는 공개된 CLI 이슈인 **[#1633 (3-step warmup delay)](https://github.com/google-antigravity/antigravity-cli/issues/1633)** 및 **[#2256 (`exit_plan_mode` 후 첫 `[Message]` wakeup 시 KV cache 무효화)](https://github.com/google-antigravity/antigravity-cli/issues/2256)**와 패턴이 일치합니다.

## 3. 가설별 종합 판정

| 가설 | 검증 상태 | 핵심 근거 | 미확인 영역 |
| --- | --- | --- | --- |
| **① 서버 Replica Switching** | **직접 입증** | `24d4a28d` step 238~241의 `378K↔382K` 왕복·후퇴 + step 233의 59분 전 `step 54` 경계(`157K`) 히트 후 `407K` 복구 | 복구 시 기존 레플리카 복귀 vs 신규 레플리카 워밍 비중 |
| **② 메모리 압박 Eviction** | **이론상 유력 (미확정)** | 350K~500K × 19~21세션의 높은 메모리 점유, 12/15 고트래픽일 집중 | Neon 실제 KV 메모리 용량, 구글 내부 교체 알고리즘(LRU·꼬리 제거 여부) |
| **③ `agy` Prompt Prefix 변경** | **강력 정황 확인** | `step 2` 기준 `~21.4K` 정적 Prefix 확인 + `exit_plan_mode` 이후 `21.8K` 4연속 미스(`#1633`) 및 `[Message]` 직후 `23.9K` 붕괴(`#2256`) | 지나간 12/15 개별 미스 턴의 원문 바이트 LCP (DB 미보관) |

즉, 12/15에 체감된 캐시 붕괴는 어느 한쪽만의 문제가 아니라 **클라이언트 측 Orchestrator·wakeup prefix 불안정성(가설 ③) 위에 서버 측 레플리카 스위칭·부하 변동(가설 ①·②)이 겹친 복합 현상**으로 보는 것이 가장 정확합니다.

## 4. 향후 원문 LCP로 100% 확정하는 검증 절차

1. 재현 테스트 시 로컬 HTTP 프록시(또는 디버그 요청 캡처)를 통해 연속 두 `v1internal:streamGenerateContent` 요청의 JSON 본문을 저장합니다.
2. `Req(t-1)`과 `Req(t)`에서 아래 4개 블록을 순서대로 diff해 **최초 불일치 위치(LCP)**를 구합니다.
   - `generationConfig.thinkingConfig` (thinking level)
   - `tools` (함수 목록·스키마·순서)
   - `systemInstruction` (시스템 프롬프트·skills·rules)
   - `contents[0..k]` (대화 메시지 및 `thoughtSignature` 유지 여부)
3. **판정**:
   - `contents` 끝(`Req(t-1)` 전체)까지 바이트 동일인데 `cache_read_tokens`가 급락하면 → **100% 구글 서버 측(가설 ①·②)**.
   - `tools`·`systemInstruction`·앞선 `contents`에서 1바이트라도 바뀌어 있다면 → **100% `agy` 클라이언트 측(가설 ③)**.

## 참고 자료

- [선행 보고서: agy 컨텍스트 소모와 Usage Limit 급감 분석](./2026-12-16-agy-context-and-usage-limit-analysis.md)
- [Google Gemini API — Context Caching](https://ai.google.dev/gemini-api/docs/caching)
- [Google Gemini API — Prompt Prefix Engineering](https://ai.google.dev/gemini-api/docs/caching#prompt-prefix-engineering)
- [antigravity-cli#2617: Gemini 4 Neon prompt cache drops & mid-turn zero-hit spikes](https://github.com/google-antigravity/antigravity-cli/issues/2617)
- [antigravity-cli#2256: KV cache invalidation on first [Message] wakeup after exit_plan_mode](https://github.com/google-antigravity/antigravity-cli/issues/2256)
- [antigravity-cli#1633: 3-step warmup delay and exit_plan_mode cache reset](https://github.com/google-antigravity/antigravity-cli/issues/1633)
- [antigravity-cli#2624: Orchestrator duplicate plan body injection](https://github.com/google-antigravity/antigravity-cli/issues/2624)
