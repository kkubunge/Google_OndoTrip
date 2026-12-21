# 01. Google_OndoTrip 시스템 아키텍처

## 1. 프로젝트 개요
- **목적**: 한국관광공사 국문 관광정보(`KorService2`, v4.4) 및 관광사진 정보(`PhotoGalleryService1`, v4.2) Open API로 국내 여행지·맛집·여행코스 데이터를 수집(일회성 행사/축제 `15` 및 숙박 `32`·숙박성 시설 제외)하고, Gemini AI(20대 여성 에디터 어투 · Warm Editorial Minimal 포토 에세이 디자인) + 무료 지도(OpenStreetMap/Leaflet)를 결합해 Google Blogger(`https://ondotrip.blogspot.com/`)에 **기본 임시저장(Draft)** 형태로 자동 업로드하는 파이프라인. *(명시적으로 `--publish` 또는 `publish: true`를 넘길 때만 즉시 공개 발행)*
- **클라우드 무인 스케줄러**: 외부 `Slack_AutoBot`의 **Cloudflare Workers Cron(`slack-aibot-gateway.kkubunge.workers.dev`)** → GitHub Actions `workflow_dispatch` 트리거(`.github/workflows/daily_post.yml`).
  1. **일일 자동 임시저장** (`0 1 * * *` = 매일 **10:00 KST**): `daily_post.yml`에 `count: "5"`, `publish: "false"`, `preview_only: "false"`, `status_only: "false"`, `slack_channel_id`를 전달하고 시작 알림 DM 전송.
  2. **일일 누락·지연·실패 감시 워치독** (`30 10 * * *` = 매일 **19:30 KST**): `runDailyHealthWatchdog`가 당일 GitHub Actions 실행 이력을 조회해 실행 누락·20분 이상 지연(`queued`/`in_progress`)·종료 실패(`failure`/`cancelled`/`timed_out`) 감지 시 Slack 경고 DM 전송.
  3. **Slack 수동 원격 제어**: `!실행 온도트립`, `!실행 온도트립 상태` 및 `Slack_AutoBot/cloud/cloud_repos.yaml` 프리셋(`ondotrip`, `ondotrip-draft`, `ondotrip-preview`, `ondotrip-status`).
- **GitHub 저장소**: `https://github.com/kkubunge/Google_OndoTrip.git` (기본 브랜치: `main`)

## 2. 실행 및 빌드 환경

| 항목 | 구성 / 버전 |
| :--- | :--- |
| 런타임 | Python `3.12.10` (로컬 `.venv`) / GitHub Actions `ubuntu-latest` Python `3.12` |
| Google Blogger API & OAuth | `google-api-python-client==2.202.0`, `google-auth==2.62.2`, `google-auth-httplib2==0.4.4`, `google-auth-oauthlib==1.5.0`, `httplib2==0.32.1` |
| HTTP / TLS / 설정 | `requests==2.34.2`, `urllib3==2.8.0`, `certifi==2026.10.23`, `cryptography==50.0.2`, `python-dotenv==1.2.4` |
| 생성 HTML 내 지도 CDN | Leaflet `1.9.4` (`cdn.jsdelivr.net`), Esri `World_Topo_Map` + `tile.openstreetmap.de` 자동 폴백, OSM `export/embed.html` |

### 로컬 Windows 운영 특이사항
- 현재 개발 PC에는 `git.exe`, `gh.exe` CLI가 설치되어 있지 않음 → 원격 저장소 조회·동기화는 GitHub REST / Git Data API(`blobs → trees → commits → PATCH /git/refs/heads/main`)와 상위 `GoogleAI_PJT\token.txt` PAT(메모리로만 로드, 출력 절대 금지)로 수행.
- 셸 환경은 **Windows PowerShell 5.1**이므로 `&&` / `||` 체이닝 대신 `; if ($LASTEXITCODE -eq 0) { ... }`를 사용하고, 인라인 Python 실행 시 따옴표 충돌을 피하기 위해 Here-String 파이프(`@' ... '@ | .\.venv\Scripts\python.exe -`) 사용.

### 주요 실행 명령어
```powershell
# 최초 1회 OAuth 인증 (token.json 생성)
.\.venv\Scripts\python.exe main.py --auth-only

# 누적 현황 및 10:1 여정 카운터 조회
.\.venv\Scripts\python.exe main.py --status

# 자동 배분 실행 (10:1 여정 규칙 + 17개 지역 순환 + 품질 필터)
.\.venv\Scripts\python.exe main.py --mode auto --count 3              # 임시저장(Draft, 기본값)
.\.venv\Scripts\python.exe main.py --mode auto --count 5 --publish    # 즉시 공개 발행(명시적)

# 로컬 HTML 미리보기 전용 (업로드·이력 기록 없음)
.\.venv\Scripts\python.exe main.py --preview-only --category 장소 --area 강원 --count 1
.\.venv\Scripts\python.exe main.py --content-id 126128 --preview-only

# 수동 지정 / Windows 래퍼
.\.venv\Scripts\python.exe main.py --category 미식 --area 서울 --keyword 카페 --count 1
.\run_post.bat --status
```

### 클라우드 워크플로우 (`.github/workflows/daily_post.yml`)
- 트리거: `workflow_dispatch` 전용 (`count` 기본 `"5"`, `publish` 기본 **`false`**, `preview_only`, `status_only`, `slack_channel_id`). 자체 `schedule` 트리거는 없음(외부 `Slack_AutoBot` Cloudflare Cron이 호출).
- `concurrency`: `ondotrip-daily-post` (`cancel-in-progress: false`), `permissions: { contents: write }`
- 실행 흐름: `GOOGLE_TOKEN_JSON` → 임시 `token.json` 생성 → 실행 전 키 스냅샷(`/tmp/ondotrip_before.json`) → `main.py` 실행(`INPUT_PUBLISH == "true"`일 때만 `--publish` 추가) → `if: always()` `rm -f token.json` → `posted_history.json` 변경 시 `git pull --rebase origin main` 후 커밋(`[skip ci]`) → `if: always()` Slack DM 보고.

## 3. 디렉터리 트리
```text
Google_OndoTrip/
├── .github/workflows/daily_post.yml  # 클라우드 자동 임시저장·이력 커밋·Slack 보고 (228줄)
├── docs/handoff/                     # LLM 인수인계 문서 4종 (01~04)
├── AGENTS.md                         # 에이전트 개발·보안·검증 규칙
├── README.md                         # 프로젝트 사용 안내 및 Secrets 설명
├── config.py                         # .env, 3대 카테고리/타입/시도코드 매핑, SSL/CA 번들 (355줄)
├── tour_api.py                       # KorService2 & PhotoGalleryService1, 이미지 유효성 검증 (666줄)
├── writer.py                         # Gemini 원고·폴백, Editorial HTML, OSM/Leaflet 지도 (1,391줄)
├── blogger_client.py                 # Blogger API v3 OAuth 2.0 클라이언트 (132줄)
├── history_store.py                  # posted_history.json 중복 방지, 10:1 여정 결정 (105줄)
├── main.py                           # CLI 진입점, auto 배분·품질 필터·로컬 Slack 보고 (641줄)
├── category_widget.html              # Blogger 사이드바 아코디언 카테고리 위젯 (177줄)
├── posted_history.json               # 발행/임시저장 누적 이력 (Git 추적, 현재 161건)
├── requirements.txt                  # 고정 의존성 26개
├── .env.example / .gitignore         # .env, client_secret_*.json, token.json, output/, logs/, _Doc/ 제외
├── run_post.bat                      # Windows CLI 래퍼
└── output/ / logs/ / _Doc/           # (.gitignore) 로컬 산출물 및 Open API 매뉴얼
```

## 4. 핵심 데이터 흐름

```mermaid
flowchart TD
  CRON["Cloudflare Workers Cron (매일 10:00 KST)"] --> GHA["GitHub Actions: daily_post.yml"]
  GHA --> MAIN["main.py (--mode auto, 기본 Draft)"]
  MAIN --> HIST["history_store.py (10:1 여정 + 17권역 순환 + 중복 차단)"]
  HIST --> API["tour_api.py (KorService2 상세 + PhotoGalleryService1)"]
  API --> FILTER{"품질 필터: 개요 길이 + 이미지 1장 이상?"}
  FILTER -- "미달" --> API
  FILTER -- "통과" --> WRITER["writer.py (Gemini 7모델 폴백 / 규칙 폴백)"]
  WRITER --> IMG["is_valid_image_url() (HEAD + Range 매직바이트)"]
  IMG --> MAP["OSM iframe / Leaflet 코스 통합 동선 지도"]
  MAP --> OUT["output/*.html 미리보기 저장"]
  OUT --> BLOG["blogger_client.py (Blogger API v3 insert, isDraft=true 기본)"]
  BLOG --> SAVE["posted_history.json 갱신 및 [skip ci] 커밋"]
  SAVE --> SLACK["Slack DM 결과 보고 (클라우드/로컬 중복 방지)"]
  WATCH["Cloudflare Watchdog (매일 19:30 KST)"] -.-> GHA
```

## 5. Warm Editorial Minimal 포토 에세이 본문 레이아웃 사양
- **공통 규칙**: 본문 컨테이너 `max-width: 760px` 단일 컬럼, **`<style>` 태그 금지(100% 인라인 스타일)**, 20대 여성 에디터의 차분하고 자연스러운 해요체.
- **컬러 팔레트**: 포인트 세이지그린 `#3d5a4c`, 배경 카드 웜크림 `#faf8f5`, 구분선 웜샌드 `#eae4db`, 본문 `#262626`/`#333333`, 보조 메타 `#736c63`/`#8c8378`, 반려동물 연녹 `#eef3f0`.
- **렌더링 순서**:
  1. **헤더**: `블로그 카테고리 · 지역 · 관광타입` 메타라인(+ 반려동물 동반 배지) → `<h1>`(`26px`, 볼드) → **부제 문구**(`17.5px`, `font-weight: 500`, `margin: 12px 0 14px 6px`, `padding: 3px 0 3px 14px`, `border-left: 2.5px solid #3d5a4c`) → 주소(`margin: 8px 0 0 6px`).
  2. **대표 대형 이미지**: 원본 비율 무크롭(`width: auto; max-width: 100%; height: auto; max-height: 640px`).
  3. **도입 에세이 카드**: 좌측 `3px` 세이지그린 라인 + `#faf8f5` 배경(`lead_paragraph`).
  4. **매력·팁 통합 3섹션 + 대형 사진 인터리빙**: '좋았던 이유'와 '방문 팁'을 분리하지 않고 3개 이야기 문단으로 통합하고, 기본 추가 사진과 `PhotoGalleryService1` 보강 사진을 구분 없이 교차 배치(`_build_inline_photos()`, 최대 6장).
  5. **방문 전에 참고할 정보 표**: 주소, 전화, 홈페이지, 영업시간, 휴무일, 주차, 요금 등 실제 공공데이터 항목만 표기.
  6. **추가 상세 안내**: 여행코스(`25`)는 「코스 따라 둘러보기」 카드(경유지별 `COURSE NN`, 제목, 주소, **5줄 이내 축약 소개**, 유효 사진, 컴팩트 OSM 미니맵 + 지도 링크), 일반 타입은 「조금 더 알아두면 좋은 정보」 카드.
  7. **반려동물 안내**: `detailPetTour2` 데이터가 있을 때만 노출.
  8. **지도**: 일반 장소·미식은 단일 OSM 약도 + 네이버/카카오/구글 링크, 여행코스(`25`)는 「전체 코스 한눈에 보기」 Leaflet 통합 동선 지도(무효 `(0,0)` 좌표 차단).
  9. **마무리 문장 + 통합 출처 푸터**: 공공누리 유형(`TYPE3`/`TYPE1`/기본) 및 촬영자 목록을 한 블록에 통합 표기.
- **명시적 비노출 요소**: 본문 해시태그 칩 없음, `관광사진갤러리` 별도 섹션·출처 구분 배지 없음.

## 6. 핵심 파일 · 클래스 · 함수 1줄 매핑표

| 파일 | 핵심 심볼 | 1줄 역할 |
| :--- | :--- | :--- |
| `config.py` | `resolve_blog_category()`, `is_excluded_content()`, `resolve_ldong_regn()` | 3대 카테고리·관광타입·제외정책(15/32/숙박키워드)·법정동 시도코드 매핑 |
| `config.py` | `_SystemSSLAdapter`, `mount_system_ssl()`, `create_http_session()`, `get_ca_bundle_path()` | Windows/OS 인증서 기반 `requests`/OAuth 세션 어댑터 및 `httplib2`용 병합 CA PEM 생성 |
| `tour_api.py` | `is_valid_image_url()` | HTTP HEAD 및 `Range: bytes=0-31` 매직 바이트로 404/깨진 이미지 사전 차단 |
| `tour_api.py` | `PhotoGalleryClient.find_matching_photos()` | `gallerySearchList1` 검색 + 키워드/지역 이중 검증으로 고화질 사진 보강 |
| `tour_api.py` | `TourAPIClient.get_full_spot_bundle()` | `KorService2` 상세 5종 + 코스 경유지 `detailCommon2` 보강 + 관광사진 통합 번들 수집 |
| `writer.py` | `_call_gemini_editorial()`, `_generate_fallback_copy()`, `generate_blog_post()` | 20대 여성 에디터 어투 JSON 생성, 폴백, 이미지 검증, 최종 HTML 조립 |
| `writer.py` | `_build_inline_photos()`, `_clean_image_caption()`, `_resolve_copyright_notice()` | 기본·보강 사진 무구분 교차 배치, 파일명 캡션 정제, 공공누리·촬영자 통합 푸터 |
| `writer.py` | `_summarize_course_text()`, `_parse_valid_korea_coords()` | 경유지 설명 5줄 이내 축약, 대한민국 유효 범위 좌표 검증(`(0,0)` 등 차단) |
| `writer.py` | `_render_map_html()`, `_render_mini_map_html()`, `_render_course_overview_map_html()` | 단일 OSM 약도, 경유지 미니맵, Leaflet 번호 마커·폴리라인 통합 지도 |
| `blogger_client.py` | `BloggerClient` | OAuth 2.0 `token.json` 로드/갱신/인증 및 Blogger v3 `blogs`/`posts` CRUD |
| `history_store.py` | `load_history()`, `record_post()`, `get_category_stats()`, `choose_next_auto_category()` | `posted_history.json` 관리, 아카이브 분리 집계, 10:1 여정 비율 결정 |
| `main.py` | `_run_auto_mode()`, `_select_candidates()`, `_passes_quality_check()`, `_process_single_item()` | 자동 배분 루프, 페이지 순회 후보 선정, 품질 필터, 업로드·로컬 Slack 알림 |
