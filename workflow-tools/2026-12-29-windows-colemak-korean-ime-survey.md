# Windows에서 커스텀 영문 자판(Colemak / Colemakp)과 한글 두벌식 병행 서베이

> 2026-12-29 기준. 1차 목표는 Windows에서 `Right Alt`(한/영) 전환과 최상위 앱 호환성을 갖춘 `colemak` / `colemakp` + 한글 두벌식 입력 환경이며, 2차 목표는 Linux 및 macOS로의 확장이다.

## 배경 및 요구사항

[vimkim/colemakp](https://github.com/vimkim/colemakp)는 Colemak을 기반으로 프로그래밍 시 잦은 Shift 입력 부담을 줄이기 위해 만든 커스텀 영문 자판 배열이다. 기존 저장소에는 Microsoft Keyboard Layout Creator(MSKLC)로 빌드한 Windows 인스톨러(`.msi` / `.dll`)가 들어 있으며, 핵심 변경 사항은 다음과 같다.

| 변경 항목 | 기본 Colemak (QWERTY 숫자·괄호열) | `colemakp` |
| --- | --- | --- |
| 숫자열 비-Shift | `` `1234567890 `` | `` ~!@#$%^&*() `` |
| 숫자열 Shift | `` ~!@#$%^&*() `` | `` `1234567890 `` |
| 괄호 키 비-Shift / Shift | `[]` / `{}` | `{}` / `[]` |

기존에는 **날개셋 입력기**를 통해 이 배열과 두벌식 한글을 함께 사용해 왔으나, GUI 설정 관리가 번거롭고 업데이트마다 구성이 깨지는 문제가 있었다. 이를 코드·스크립트 기반으로 직접 통제·유지보수할 수 있는 구조로 전환하고자 하며, 핵심 요구사항은 다음과 같다.

1. **Alt(`Right Alt` / 한·영 키) 한 번으로 확실하게 한영 전환**: 상태 꼬임(Desync) 없이 `colemakp` 영문 ↔ 두벌식 한글이 전환되어야 한다.
2. **최상위 앱 호환성**: Windows Terminal, VS Code, 브라우저, UWP 앱, 관리자 권한 창 등 현대 Windows 11 환경 전반에서 일관되게 동작해야 한다.
3. **코드 기반 유지보수성**: 단일 저장소에서 `colemak`(일반 사용자용)과 `colemakp`(프로그래머용) 두 프로파일을 함께 관리할 수 있어야 한다.
4. **크로스플랫폼 확장성(2차 목표)**: 이후 Linux와 macOS에도 같은 배열 명세를 재사용할 수 있어야 한다.

## 핵심 문제 구조

Windows에서 커스텀 영문 배열과 한글 두벌식을 병행하기 어려운 이유는 세 가지다.

1. **MS 기본 한글 IME의 QWERTY 전제**: Windows 기본 Microsoft 한글 IME는 물리 키 위치가 표준 QWERTY라고 가정하고 두벌식 자모를 매핑한다. OS 레이아웃이나 외부 리매퍼가 키를 Colemak / Colemakp로 먼저 바꾸면 한글 자모 위치가 모두 어긋난다.
2. **창별 IME 상태와 상태 꼬임(Desync)**: Windows는 창(앱)마다 IME 입력 모드(`A` / `가`)를 따로 기억한다. 외부 리매퍼가 자체 변수로만 현재 언어를 추적하면서 `Alt`를 토글하면, 창 전환(`Alt+Tab`), 비밀번호 입력창, 새 앱 실행 순간에 "OS는 영문인데 리매퍼는 한글 레이어" 같은 Desync가 반드시 발생한다.
3. **입력 언어 전환 vs 단일 IME 내부 전환의 2계층 구조**:
   - **입력 언어 전환 (`Win+Space`)**: `ENG`(예: MSKLC `colemakp.dll`) ↔ `KOR`(MS 한글 IME) 전환.
   - **IME 내부 입력 모드 전환 (`Right Alt` / `VK_HANGUL`)**: `KOR` 내부에서 영문(`A`, QWERTY) ↔ 한글(`가`, 두벌식) 전환.
   - 두 계층을 함께 쓰면 `KOR`로 돌아왔을 때 기본 모드가 `A`(QWERTY 영문)로 열리면서 **3-상태 함정(`colemakp` / `QWERTY-A` / `한글-가`)**이 생긴다.

따라서 좋은 해법의 기준은 **"Alt 한 번으로 전환되면서도 OS IME 상태와 절대 어긋나지 않는 단일 진실 원천(Single Source of Truth)을 가지는가"**이다.

```mermaid
flowchart LR
    subgraph External["외부 리매퍼 구조 (Desync 위험)"]
        K1["키 입력"] --> R1["AHK 또는 Kanata"]
        R1 -->|"상태 추정 조회"| IME1["MS 한글 IME (QWERTY 전제)"]
        IME1 --> A1["앱 (창별 상태 분리)"]
    end

    subgraph Native["네이티브 TSF IME 구조 (단일 상태)"]
        K2["키 입력"] --> TSF["Colemak KRW (Windows TSF IME)"]
        TSF -->|"영문: colemak/colemakp, 한글: 두벌식"| A2["모든 앱 (TSF 통합)"]
    end
```

## Windows 1차 목표: 4가지 접근 방식 비교

| 방식 | 구현 언어·형태 | `Right Alt` 전환 및 Desync 방지 | Shift 반전 (`1`↔`!`, `[]`↔`{}`) | 앱 호환성 (Terminal / UWP / 관리자 창) | 2차 목표 (Linux / macOS) 연계 |
| --- | --- | --- | --- | --- | --- |
| **1. AutoHotkey v2 단독** | `.ahk` 스크립트 | 좋음 (실시간 IME 상태 조회 필요, 일부 Win11 TSF 앱은 실측 검증 필요) | 매우 쉬움 | 높음 (`*uiaccess` 실행 시 관리자 창 대응, 일부 안티치트 제외) | Windows 전용 (공통 명세에서 생성 필요) |
| **2. Kanata + 경량 IME 워처** | `.kbd` + 소형 동기화 브릿지 | 보통~좋음 (단독 불가 → TCP `ChangeLayer`로 IME 상태 동기화 필요) | 지원 (`defoverrides` / `switch` + `unshift`) | 매우 높음 (Interception 백엔드 사용 시) | **최상** (Win / Linux / macOS 모두 `.kbd` 재사용) |
| **3. 네이티브 Windows TSF IME** | Rust(또는 C) COM DLL | **완벽** (IME 자체가 영문·한글 상태를 소유 → Desync 원천 불가) | 코드 매핑 테이블로 완벽 지원 | **완벽** (OS 기본 한글 IME와 동급, 날개셋 대체) | Windows 전용 (코어 키맵·두벌식 명세는 재사용 가능) |
| **4. MSKLC DLL + 언어전환 브릿지** | `.klc` + AHK 소량 | 보통 (`RAlt`→언어 전환 + 강제 `가` 모드 동기화 필요, 3-상태 함정) | DLL 네이티브 지원 | 높음 (단, MSKLC 빌드 도구가 구식) | 개념 동일 (`.keylayout` / `xkb`와 1:1 대응) |

### 1. AutoHotkey v2 단독 스크립트

- **동작 원리**: Windows 입력기를 MS 한글 IME 하나만 두고, AHK v2가 활성 창의 IME 상태를 조회해 영문(`A`)일 때만 `colemakp` 매핑을 적용하고 한글(`가`)일 때는 키를 통과시킨다.
- **상태 조회 API**: `GetGUIThreadInfo`로 포커스된 컨트롤 핸들을 얻은 뒤 `imm32\ImmGetDefaultIMEWnd` → `SendMessage(WM_IME_CONTROL, IMC_GETCONVERSIONMODE)`의 최하위 비트(`& 1`)를 검사한다.
- **한계**: Windows 11의 UWP, WinUI 3, Windows Terminal, 일부 Chromium/Electron 앱은 레거시 IMM32 대신 **TSF(Text Services Framework)**를 사용하므로 `ImmGetDefaultIMEWnd`가 `NULL`을 반환하거나 부정확한 상태를 돌려줄 수 있다. 관리자 권한 창 대응도 전체 관리자 승격 대신 `*uiaccess` 구성을 고려해야 한다.
- **장점**: 단일 `.ahk` 파일로 Git 관리가 간편하고 프로토타입 제작 속도가 가장 빠르다.

### 2. Kanata + 경량 Windows IME 동기화 브릿지

- **동작 원리**: 크로스플랫폼 키보드 리매퍼 [Kanata](https://github.com/jtroo/kanata)에 `colemakp` 레이어와 `qwerty`(한글 통과) 레이어를 정의한다. 숫자열·괄호열 Shift 반전은 `defoverrides` 또는 `switch` + `unshift`로 구현한다.
- **상태 동기화**: Kanata 자체는 Windows IME 상태를 알 수 없으므로 `--port <PORT>`로 TCP 서버를 열고, 별도의 경량 워처가 IME 상태 변화를 감지해 `ChangeLayer` 명령(JSON)으로 레이어를 맞춘다.
- **장점**: Linux/macOS까지 같은 `.kbd` 설정 언어를 재사용할 수 있으며, Windows에서 Interception 드라이버(`kanata_wintercept`)를 사용하면 저수준 호환성이 매우 높다.
- **단점**: Desync를 막기 위해 결국 1번과 같은 IME 상태 감지 브릿지를 함께 띄워야 하는 2-컴포넌트 구조가 된다.

### 3. 네이티브 Windows TSF IME (선택안)

- **동작 원리**: Windows 공식 입력기 프레임워크인 **TSF(Text Services Framework)** 위에 영문 배열(`colemak` / `colemakp`)과 두벌식 한글 조합기를 함께 구현한 네이티브 IME를 등록한다.
- **레퍼런스**: 오픈소스 C 프로젝트 [rayshoo/kolemak](https://github.com/rayshoo/kolemak) (2026-10-13 기준 최근 갱신, MIT가 아닌 GPLv3 라이선스)이 TSF 기반 Colemak + 두벌식 한글 + `Right Alt`/한글키 전환의 실전 동작 구조를 잘 보여 준다.
- **장점**:
  - **Desync 원천 제거**: IME가 자체적으로 한글/영문 상태를 소유하고 키 이벤트 처리와 조합을 직접 수행하므로 창 전환·터미널·UWP 어디서나 상태가 어긋나지 않는다.
  - **최상위 앱 호환성**: OS 기본 한글 IME와 동일한 인터페이스를 구현하므로 날개셋을 완전히 대체할 수 있다.
  - **직접 유지보수 가능**: 내 코드와 릴리스 파이프라인으로 통제하므로 서드파티 업데이트에 의해 깨지지 않는다.
- **단점**: 스크립트가 아니라 COM `cdylib` DLL 빌드·등록이 필요해 초기 구현 난이도가 가장 높다.

### 4. MSKLC(`colemakp.dll`) + 언어 전환 브릿지

- **동작 원리**: 기존 MSKLC 레이아웃을 `English` 언어 프로필에 등록하고, `Korean`에는 MS 한글 IME를 둔 채 AHK로 `Right Alt`를 `ENG ↔ KOR` 전환에 연결하고 `KOR` 진입 시 강제로 한글(`가`) 모드를 맞춘다.
- **한계**: `ENG`/`KOR`과 `A`/`가` 이중 계층 때문에 3-상태 함정이 생기기 쉽고, MSKLC 자체도 유지보수가 중단된 구식 도구다.

## 선택안 심층 설계: Rust 기반 네이티브 Windows TSF IME (`colemak-krw`)

최상위 앱 호환성과 장기 유지보수성을 우선해 **3번(네이티브 Windows TSF IME)**을 **Rust**로 직접 구현한다. 저장소는 [vimkim/colemak-krw](https://github.com/vimkim/colemak-krw)로 초기화했다.

### 확정된 4-변종(Variant) 불변 DLL 아키텍처

[vimkim/colemakp](https://github.com/vimkim/colemakp) v1.0.0이 OS 비의존 단일 명세(SSOT)인 `spec/colemakp.json`을 제공하며, `colemak-krw`는 런타임 프로파일 전환이나 설정 UI 대신 **고유한 CLSID · ProfileGUID · DLL을 가진 4개의 불변(immutable) 변종**으로 빌드된다.

| 변종 (`crates/variants/*`) | 출력 DLL | Windows 표시 이름 | 영문 프로파일 | CapsLock 동작 |
| --- | --- | --- | --- | --- |
| `colemak-capslock-unmapped` | `colemak_capslock_unmapped.dll` | `Colemak KRW` | `Profile::Colemak` | 미매핑(기본 동작 유지) |
| `colemakp-capslock-unmapped` | `colemakp_capslock_unmapped.dll` | `Colemakp KRW` | `Profile::Colemakp` | 미매핑(기본 동작 유지, **기본 타깃**) |
| `colemak-capslock-to-backspace` | `colemak_capslock_to_backspace.dll` | `Colemak KRW (Caps->Bksp)` | `Profile::Colemak` | `CapsLock` → `Backspace`, `Shift+CapsLock` → `CapsLock` |
| `colemakp-capslock-to-backspace` | `colemakp_capslock_to_backspace.dll` | `Colemakp KRW (Caps->Bksp)` | `Profile::Colemakp` | `CapsLock` → `Backspace`, `Shift+CapsLock` → `CapsLock` |

런타임 설정 UI 대신 변종별 CLSID + ProfileGUID + DLL 분리를 선택한 이유는 다음과 같다.

- **프로세스 간 설정 동기화와 트레이 UI 제거**: TSF DLL은 모든 앱 프로세스에 개별적으로 로드되므로 레지스트리 감시, IPC, 트레이 메뉴 같은 설정 동기화 코드가 전혀 필요 없다.
- **단일 변종 설치의 단순함**: 사용자는 원하는 조합의 DLL 하나만 등록하면 추가 설정 없이 즉시 사용할 수 있다.
- **네이티브 `Win+Space` 전환**: 여러 변종을 함께 설치하더라도 별도 전환 UI 없이 Windows 기본 `Win+Space` 입력기 전환으로 바로 오갈 수 있다.
- **외부 CapsLock 리매핑과 무충돌**: 기본 타깃인 `*-capslock-unmapped`는 CapsLock을 건드리지 않으므로 외부 키보드 리매퍼나 펌웨어(QMK/VIA) 설정과 충돌하지 않는다.

### TSF 아키텍처 핵심 인터페이스

Windows TSF 입력기는 일반 실행 파일(`.exe`)이 아니라 COM 기반 **In-Process Server DLL(`cdylib`)**로 동작하며, 핵심 구성 요소는 다음과 같다.

- **DLL 엔트리포인트 / COM 등록**: `DllGetClassObject`, `DllCanUnloadNow`, `DllRegisterServer`, `DllUnregisterServer`
- **입력기 수명주기**: `ITfTextInputProcessorEx` (활성화·비활성화, 카테고리·프로파일 등록)
- **키 이벤트 가로채기**: `ITfKeyEventSink` (`OnTestKeyDown`, `OnKeyDown`, `OnTestKeyUp`, `OnKeyUp`, `OnPreservedKey`)
- **문서 텍스트 편집**: `ITfEditSession` (TSF는 비동기·동기 편집 세션 안에서만 조합 중 텍스트와 확정 텍스트를 안전하게 갱신 가능)
- **언어 표시줄 / 상태 표시**: `ITfLangBarItemButton` (작업 표시줄 `A` / `가` 및 프로파일 상태 반영)

### 레퍼런스(`rayshoo/kolemak`) 모듈과 Rust 크레이트 구조 매핑

레퍼런스의 C 모듈 구성을 참고하되, **순수 Rust로 단위 테스트 가능한 코어 로직**, **공통 TSF `rlib`**, **얇은 변종별 `cdylib`**, **터미널 시뮬레이터**로 계층을 분리한다. 트레이·툴팁·런타임 설정 모듈(`tray.c`, `tooltip.c`, `settings.c`)은 불변 4-변종 DLL 설계로 대체되어 의도적으로 제외한다.

| `rayshoo/kolemak` (C) | `colemak-krw` (Rust 워크스페이스) | 책임 |
| --- | --- | --- |
| `hangul.c`, `keymap.c` | `crates/colemak-krw-core` | `build.rs`가 `spec/colemakp.json` v1.0.0에서 키맵 생성, `keymap`, `hangul`, `engine`(`will_handle_key_down` / `will_handle_key_up` 포함) |
| `text_service.c`, `key_handler.c`, `edit_session.c`, `langbar.c` | `crates/colemak-krw-tsf` | 공통 `rlib`: `VariantSpec`, `export_tsf_variant!` 매크로, `ITfTextInputProcessorEx`, `ITfKeyEventSink`, `ITfEditSession`, `A`/`가`를 표시하는 `ITfLangBarItemButton` |
| `dll_main.c`, `kolemak.def` | `crates/variants/*` | 4개의 얇은 `cdylib` 크레이트(각 변종의 CLSID · ProfileGUID · `VariantSpec`만 선언) |
| *(해당 없음)* | `crates/colemak-krw-cli` | 터미널 키맵 검사기 및 타이핑 시뮬레이터 |
| `tray.c`, `tooltip.c`, `settings.c` | *(불변 DLL 구조로 대체)* | 런타임 설정 UI·프로세스 간 동기화 없이 변종 선택 및 `Win+Space`로 단순화 |

### 구현 시 주요 주의점

1. **아키텍처별 DLL 등록(x64 / WOW64)**: 64비트 Windows에서도 32비트 앱에서 IME가 동작하려면 `x86_64`와 `i686` DLL 모두 빌드·등록하는 패키징을 염두에 두어야 한다.
2. **COM 스레드와 리엔트런시 안전성**: TSF 콜백은 앱 UI 스레드에서 호출되며, 편집 세션 내부에서 다시 키/포커스 이벤트가 들어올 수 있으므로 `RefCell`/락 설계와 `panic` 경계(`catch_unwind`)를 엄격히 다뤄야 한다.
3. **`Right Alt` / `VK_HANGUL` 처리**: 키보드 하드웨어 유형(101키 Type 1 / 106키)에 따라 물리 `Right Alt`가 `VK_RMENU`, `VK_HANGUL`(`0x15`), 또는 스캔코드 `0x72`/`0xe072`로 들어온다. `OnKeyUp` 유실 시 전환 상태가 영구 잠기는 sticky-latch 버그를 피하기 위해, 별도 `ralt_down` 플래그 대신 Windows 하드웨어 **`lParam` 비트 30(`is_repeat`)**으로 auto-repeat만 무시하면서 **`OnKeyDown`에서 즉시 전환**하고, `OnTestKeyUp`/`OnKeyUp`은 무상태(stateless)로 `Right Alt`/한영키 release를 항상 소비해 앱 메뉴바 포커스 이탈을 막는다. (`Left Alt`인 `0x38`/`VK_LMENU`는 그대로 통과시켜 `Alt+Tab`, `Alt+F4`, `Alt+X`를 보존한다.)
4. **조합 중 단독 `Shift` 흡수 및 비동기 편집 폴백**: 한글 조합 중(`ㅎ` → `하` → `좋아져`)에 쌍자음(`ㅆ`, `ㄲ` 등)을 입력하려고 `Shift`를 단독으로 누르는 순간, TSF가 `VK_SHIFT`를 호스트 앱으로 통과시키면 터미널·브라우저·에디터가 활성 `ITfComposition`을 조기 종료해 `좋아져ㅆ다`처럼 받침이 분리된다. 조합 중일 때만 단독 `Shift`(`VK_SHIFT`/`VK_LSHIFT`/`VK_RSHIFT`) 키다운을 흡수(`consumed: true`, 불필요한 `EditSession` 생략)하고, `RequestEditSession`이 `TF_E_SYNCHRONOUS`를 반환하면 `TF_ES_ASYNC`로 폴백한다.
5. **수정자 단축키(`Ctrl` / `Win`) 정책**: `Ctrl+C`, `Ctrl+V`, `Win+E`는 물리 QWERTY 위치로 유지할지 Colemak 위치로 리맵할지 명확한 통과 정책으로 고정한다.
6. **재현 가능한 빌드·설치**: `cargo` 빌드와 등록/해제 스크립트(또는 인스톨러)를 함께 버전 관리해 Windows 업데이트나 PC 이전 시 동일하게 복구할 수 있게 한다.
7. **라이선스 유의**: `rayshoo/kolemak`은 GPLv3이므로 코드를 직접 포크·이식할 경우 라이선스 의무가 승계된다. 구조만 참고해 독립적으로 Rust로 구현할 때는 클린룸 구현을 유지한다.

## 2차 목표(Linux / macOS) 확장 전략

1차 목표가 안정화된 뒤에는 [vimkim/colemakp](https://github.com/vimkim/colemakp) v1.0.0의 `spec/colemakp.json`을 **단일 명세(SSOT)**로 삼아 문서(SVG 다이어그램 포함)와 OS별 설정을 함께 생성하는 방향을 취한다.

| 플랫폼 | 권장 스택 | 한영 전환 방식 |
| --- | --- | --- |
| **Windows (1차)** | `colemak-krw` (Rust TSF IME) | IME 내장 `Right Alt` / `VK_HANGUL` |
| **Linux (2차)** | `xkb` 커스텀 레이아웃 + **`kime`** (Rust 한글 IME) 또는 `fcitx5` | `kime` YAML에서 영문 레이아웃 + `Right Alt` 전환 네이티브 지원 |
| **macOS (2차)** | `.keylayout`(XML) + 기본 두벌식 + **Karabiner-Elements** | `Right Alt`로 `colemak`/`colemakp` ↔ 두벌식 2-상태 전환 |

## 참고 링크

- [vimkim/colemakp](https://github.com/vimkim/colemakp) — Colemakp v1.0.0 OS 중립 JSON SSOT 명세 저장소 (레거시 MSKLC는 `v0.1.0-msklc` 태그)
- [vimkim/colemak-krw](https://github.com/vimkim/colemak-krw) — Rust 네이티브 Windows TSF IME 신규 저장소
- [rayshoo/kolemak](https://github.com/rayshoo/kolemak) — C/CMake 기반 Windows TSF Colemak + 두벌식 IME 레퍼런스
- [jtroo/kanata](https://github.com/jtroo/kanata) — 크로스플랫폼 소프트웨어 키보드 리매퍼
