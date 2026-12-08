# Cloudflare 정적 호스팅과 Wrangler 배포 구조

확인 기준일은 **2026-12-08**이다. 기준 구현은 `cubrid-dev2-sos`의 `just deploy-pages`(`utils/public_hosting.py`)다.

`cubrid-dev2-sos`에서 `wrangler`는 로컬에서 조립한 정적 번들을 Cloudflare Pages 프로덕션 브랜치로 직접 올리는 **Direct Upload CLI** 역할만 맡는다. 한편 Cloudflare의 최신 공식 권장 경로는 신규 프로젝트 기준 **Workers Static Assets**(`wrangler deploy`), **Git 연동 / GitHub Actions** 자동 배포, 그리고 커스텀 도메인이 있는 경우 **Cloudflare Tunnel(`cloudflared`)** 연동이다.

## 1. `wrangler`의 역할 (하는 일과 하지 않는 일)

`wrangler`는 `npx --yes wrangler@4.129.0`로 즉석 실행되며, Cloudflare Pages 프로젝트 생성이나 dev2 터널 주소 탐색은 `utils/public_hosting.py`와 dev2의 systemd 사용자 서비스가 처리한다.

| 구분 | 담당 주체 | 구체적 역할 |
| --- | --- | --- |
| 하는 일 | `wrangler pages deploy` | 임시 디렉터리의 정적 파일(`index.html`, `style.css`, `app.js`, `api-docs.html`, `architecture.html`, `openapi.json`, `config.json`)을 패키징·해시해 `cubrid-dev2-sos` 프로젝트의 `main` 브랜치에 업로드 |
| 하지 않는 일 | `utils/public_hosting.py` | Cloudflare 인증 정보(`CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`) 로드, Pages REST API로 프로젝트 조회 및 `404` 시 자동 생성, `config.json` 및 `openapi.json` 동적 생성 |
| 하지 않는 일 | dev2 systemd 서비스 (`dev2-sos-devtunnel.service`, `dev2-sos-public-api.service`) | Microsoft Dev Tunnels 실행 및 `journalctl`을 통한 활성 터널 URL(`https://...-8789.devtunnels.ms`) 노출, `127.0.0.1:8789`에서 CORS 허용 백엔드 API 서빙 |
| 하지 않는 일 | Cloudflare Workers / Pages Functions | 서버리스 백엔드 로직 실행 없음 (`pages.dev`는 정적 파일만 서빙) |

## 2. `cubrid-dev2-sos`의 실제 배포 및 요청 흐름

`just deploy-pages`를 실행하면 `utils/public_hosting.py`의 `deploy_pages()`가 다음 순서로 동작한다.

1. **Cloudflare 인증 로드**: 환경 변수 또는 `~/.config/cubrid-dev2-sos/cloudflare.env`(폴백: `~/.config/cubrid-pr-review/cloudflare.env`)에서 `CLOUDFLARE_ACCOUNT_ID`와 `CLOUDFLARE_API_TOKEN`을 읽는다.
2. **활성 Dev Tunnel 확인**: `dev2-sos-devtunnel.service`의 현재 실행 로그(`journalctl`)에서 `https://...-8789.devtunnels.ms` 주소를 추출하고 `/healthz` 응답이 정상(`ok: true`)인지 확인한다.
3. **Pages 프로젝트 조회 및 생성**: Cloudflare Pages REST API로 `cubrid-dev2-sos` 프로젝트 존재 여부를 확인하고, 없으면(`404`) `production_branch: "main"`으로 새 프로젝트를 생성한다.
4. **정적 번들 조립 (`build_pages()`)**: 임시 `assets/` 디렉터리에 UI 정적 파일(`index.html`, `style.css`, `app.js`, `api-docs.html`), 기본 테마를 `light`로 치환한 `docs/architecture.html`, `containers.json`과 터널 주소를 반영한 `openapi.json`, 그리고 `{"apiUrl": "<devtunnel-origin>"}`을 담은 `config.json`을 생성한다.
5. **Wrangler 업로드**: 임시 디렉터리에서 `npx --yes wrangler@4.129.0 pages deploy <assets> --project-name cubrid-dev2-sos --branch main`을 실행한다.
6. **배포 주소 기록**: 응답받은 기본 도메인(`https://cubrid-dev2-sos.pages.dev`)을 `~/.config/cubrid-dev2-sos/cubrid-dev2-sos.pages-url`에 저장한다.

```mermaid
flowchart LR
    Deploy["dev2: just deploy-pages"] --> Bundle["build_pages() 임시 번들 + config.json"]
    Bundle --> Wrangler["wrangler pages deploy"]
    Wrangler --> Pages["Cloudflare Pages (cubrid-dev2-sos.pages.dev)"]
    Browser["사용자 브라우저"] -->|"1. UI + config.json 요청"| Pages
    Browser -->|"2. apiUrl로 CORS API 호출"| Tunnel["Microsoft Dev Tunnels"]
    Tunnel --> Api["dev2 public API (127.0.0.1:8789)"]
```

## 3. Cloudflare가 공식 권장하는 정석 방식 비교

Cloudflare 문서 기준으로 정적 프론트엔드와 내부 서버 노출을 구성하는 4가지 주요 패턴은 다음과 같다.

| 방식 | 특징 및 장점 | 제약 및 주의점 | 공식 문서 |
| --- | --- | --- | --- |
| **Pages Direct Upload** (`wrangler pages deploy`, 현재 방식) | 로컬 빌드나 동적 설정(`config.json`) 주입 직후 바로 업로드 가능. `package.json`이나 `wrangler.jsonc`를 리포에 두지 않아도 됨 | 수동 또는 별도 스크립트로 트리거해야 함. Direct Upload로 만든 Pages 프로젝트는 나중에 Git 연동 프로젝트로 전환 불가 | [Direct Upload](https://developers.cloudflare.com/pages/get-started/direct-upload/) |
| **Pages Git 연동 / GitHub Actions** (`cloudflare/wrangler-action`) | `git push` 시 자동 빌드·배포, PR별 프리뷰 URL 자동 생성. CI 환경에서 표준화된 배포 가능 | 원격 CI 러너가 dev2의 로컬 터널 상태를 직접 읽을 수 없으므로 고정 API URL이나 시크릿 주입이 필요 | [Git integration](https://developers.cloudflare.com/pages/get-started/git-integration/) · [wrangler-action](https://github.com/cloudflare/wrangler-action) |
| **Workers Static Assets** (`wrangler.jsonc` + `wrangler deploy`) | **신규 정적·SPA·풀스택 앱에 대한 Cloudflare의 현재 공식 권장 방식**. 정적 자산은 Worker 실행 과금 없이 캐시에서 서빙되며, 필요 시 같은 프로젝트에 동적 Worker API/프록시를 바로 추가 가능 | `wrangler.jsonc`(또는 `wrangler.toml`) 설정이 필요. 기존에 정상 운영 중인 Pages 프로젝트를 단순히 맞추기 위해 강제 마이그레이션할 필요는 없음 | [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) · [wrangler deploy](https://developers.cloudflare.com/workers/wrangler/commands/#deploy) |
| **Cloudflare Tunnel** (`cloudflared`) | dev2의 `127.0.0.1:8789`를 Cloudflare 네트워크 안으로 직접 연결해 고정 HTTPS 호스트 제공. Cloudflare Access로 인증 제어 추가 가능 | Cloudflare DNS가 관리하는 커스텀 도메인이 필요 | [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/) |

신규 프로젝트를 **Workers Static Assets** 정석 구성으로 시작할 때의 최소 `wrangler.jsonc` 예시는 다음과 같다.

```jsonc
{
  "$schema": "./node_modules/wrangler/config-schema.json",
  "name": "my-static-site",
  "compatibility_date": "2026-12-08",
  "assets": {
    "directory": "./dist",
    "not_found_handling": "single-page-application"
  }
}
```

## 4. 현재 구조를 유지할지 바꿀지 판단 기준

`cubrid-dev2-sos`가 현재 **Pages Direct Upload + Dev Tunnels**를 쓰는 이유는 의도적이다.

- **런타임 터널 URL 주입**: `config.json`과 `openapi.json`에 들어가는 `devtunnels.ms` URL을 dev2의 systemd 로그에서 실시간으로 읽어 조립해야 한다.
- **무료·무도메인 구성**: 커스텀 도메인 구매 없이 `*.pages.dev`와 `devtunnels.ms` 조합만으로 외부 접근이 가능하다.
- **Python 단일 스택 유지**: Node 빌드 도구 없이 `uv` + Python 스크립트로 전체 수명 주기를 관리하고, 필요 시점에만 `npx wrangler`를 호출한다.

상황별 선택 기준은 다음과 같다.

- **현재 Direct Upload 유지**: 커스텀 도메인 없이 dev2에서 터널 URL을 동적으로 주입하며 운영할 때 가장 단순하고 합리적이다.
- **Workers Static Assets로 전환**: 정적 사이트에 엣지 프록시, 인증 미들웨어, 서버리스 API를 함께 붙이거나 신규 사이트를 시작할 때 선택한다.
- **`cloudflared` + Git 연동/GitHub Actions로 전환**: Cloudflare에 등록된 커스텀 도메인을 확보했고, 고정 API 도메인(`api.example.com`)을 전제로 `git push` 기반 자동 배포로 통일하고 싶을 때 선택한다.
