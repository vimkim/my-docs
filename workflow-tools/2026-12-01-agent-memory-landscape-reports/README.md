# 에이전트 메모리 도구 상세 보고서

[에이전트 메모리 도구 비교와 work-tracker 개선 아이디어](../2026-12-01-agent-memory-landscape.md)를 쓸 때 근거로 쓴 원본 보고서다. 작성 기준일은 **2026-12-01**이고, 원문은 영어다.

본문은 이 보고서들을 요약하고 검토해서 고친 결과다. 둘이 다르면 **본문이 우선한다**. 보고서에는 본문에 옮기지 않은 소스 위치(파일:줄)가 더 많이 들어 있다. work-tracker 개선 항목을 구현할 때 참고한다.

## 작성 방법

- 도구마다 subagent 하나가 저장소를 얕게 clone해서 코드를 읽었다. 설치, 빌드, 실행은 하지 않았다.
- 모든 보고서는 같은 14개 비교 축으로 썼다. 13번째 축이 work-tracker가 가져올 만한 아이디어다.
- 보고서에 적힌 파일:줄은 각 보고서 첫머리에 적힌 커밋 기준이다. 저장소가 바뀌면 위치가 달라질 수 있다.
- 보관할 때 바꾼 것은 세 가지다. 로컬 clone 경로를 지웠고, 내부 항목 이름을 일반적인 표현으로 바꿨고, 사용 통계의 낡은 설계 상태를 바로잡았다.

## 보고서

| 파일 | 대상 | 기준 커밋 |
| --- | --- | --- |
| [claude-mem.md](claude-mem.md) | [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | v17.1.2 (`170de9d`) |
| [agentmemory.md](agentmemory.md) | [rohitg00/agentmemory](https://github.com/rohitg00/agentmemory) | v0.9.34 (`da093fa`) |
| [tencentdb-agent-memory.md](tencentdb-agent-memory.md) | [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/tencentdb-agent-memory) | v2.0.4 |
| [tigerless-agent-memory.md](tigerless-agent-memory.md) | [tigerless-labs/agent-memory](https://github.com/tigerless-labs/agent-memory) | v0.1.0 |
| [hermes-agent.md](hermes-agent.md) | [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | `58fc292` |
| [landscape.md](landscape.md) | 그 밖의 후보 조사와 beads, Backlog.md 코드 분석 | beads v1.3.4 (`c9d5848`), Backlog.md v1.57.4 |
| [work-tracker-usage.md](work-tracker-usage.md) | work-tracker ledger 집계값 | 2026-12-01 snapshot |

## 본문에서 바로잡은 내용

본문을 쓰면서 critic 검토로 고친 점이다. 보고서 원문에는 고치기 전 내용이 남아 있을 수 있다.

- 독점 claim(beads의 CAS claim)은 work-tracker의 worker participation 결정("등록은 독점권을 주지 않는다")과 충돌한다. 그래서 본문에서는 참여 신선도(lease, heartbeat, 만료)만 가져온다.
- 정확히 같은 제목의 중복은 실제 ledger에서 0건이다. 그래서 "중복 생성 차단"은 우선순위를 낮췄다.
- 비밀값 가리기 역시 현재 note에서 토큰 패턴이 0건이라 예방 차원으로 낮췄다.
