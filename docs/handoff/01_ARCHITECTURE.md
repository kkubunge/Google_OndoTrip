# 01. Google_OndoTrip 시스템 아키텍처

## 1. 프로젝트 개요
- **목적**: 한국관광공사 국문 관광정보(`KorService2`, v4.4) 및 관광사진 정보(`PhotoGalleryService1`, v4.2) Open API로 국내 여행지·맛집·여행코스 데이터를 수집(일회성 행사/축제 `15` 및 숙박 `32`·숙박성 시설 제외)하고, Gemini AI(20대 여성 에디터 어투 · Warm Editorial Minimal 디자인) + 무료 지도(OpenStreetMap/Leaflet)를 결합해 Google Blogger(`https://ondotrip.blogspot.com/`)에 자동 발행하는 파이프라인.
- **클라우드 무인 스케줄러**: 외부 `Slack_AutoBot`의 **Cloudflare Workers Cron(`0 1 * * *` = 매일 10:00 KST)** → GitHub Actions `workflow_dispatch` 트리거(`.github/workflows/daily_post.yml`).
- **GitHub 저장소**: `https://github.com/kkubunge/Google_OndoTrip.git` (기본 브랜치: `main`)

## 2. 실행 및 빌드 환경

| 항목 | 구성 / 버전 |
| :--- | :--- |
| 런타임 | Python `3.12.10` (로컬 `.venv`) / GitHub Actions `ubuntu-latest` Python `3.12` |
| Google Blogger API & OAuth | `google-api-python-client==2.202.0`, `google-auth==2.62.2`, `google-auth-httplib2==0.4.4`, `google-auth-oauthlib==1.5.0`, `httplib2==0.32.1` |
| HTTP / TLS / 설정 | `requests==2.34.2`, `urllib3==2.8.0`, `certifi==2026.10.23`, `cryptography==50.0.2`, `python-dotenv==1.2.4` |
| 생성 HTML 내 지도 CDN | Leaflet `1.9.4` (`cdn.jsdelivr.net`), Esri `World_Topo_Map` + `tile.openstreetmap.de` 폴백, OSM `export/embed.html` |

### 주요 실행 명령어
```powershell
# 최초 1회 OAuth 인증 (token.json 생성)
.\.venv\Scripts\python.exe main.py --auth-only

# 누적 현황 및 10:1 여정 카운터 조회
.\.venv\Scripts\python.exe main.py --status

# 자동 배분 실행 (10:1 여정 규칙 + 17개 지역 순환 + 품질 필터)
.\.venv\Scripts\python.exe main.py --mode auto --count 3              # 임시저장(Draft)
.\.venv\Scripts\python.exe main.py --mode auto --count 5 --publish    # 즉시 공개 발행

# 로컬 HTML 미리보기 전용 (업로드·이력 기록 없음)
.\.venv\Scripts\python.exe main.py --preview-only --category 장소 --area 강원 --count 1
.\.venv\Scripts\python.exe main.py --content-id 126128 --preview-only

# 수동 지정 / Windows 래퍼
.\.venv\Scripts\python.exe main.py --category 미식 --area 서울 --keyword 카페 --count 1
.\run_post.bat --status
```

### 클라우드 워크플로우 (`.github/workflows/daily_post.yml`)
- 트리거: `workflow_dispatch` 전용 (`count` 기본 `"5"`, `publish` 기본 `false`, `preview_only`, `status_only`, `slack_channel_id`)
- `concurrency`: `ondotrip-daily-post` (`cancel-in-progress: false`), `permissions: { contents: write }`
- 실행 흐름: `GOOGLE_TOKEN_JSON` → 임시 `token.json` 생성 → 실행 전 키 스냅샷 → `main.py` 실행 → `if: always()` `rm -f token.json` → `posted_history.json` 변경 시 `git pull --rebase origin main` 후 커밋(`[skip ci]`) → `if: always()` Slack DM 보고.

## 3. 디렉터리 트리
```text
Google_OndoTrip/
├── .github/workflows/daily_post.yml  # 클라우드 자동 발행·이력 커밋·Slack 보고 (228줄)
├── config.py                         # .env, 3대 카테고리/타입/시도코드 매핑, SSL/CA 번들 (355줄)
├── tour_api.py                       # KorService2 & PhotoGalleryService1, 이미지 유효성 검증 (666줄)
├── writer.py                         # Gemini 원고·폴백, Editorial HTML, OSM/Leaflet 지도 (1,391줄)
├── blogger_client.py                 # Blogger API v3 OAuth 2.0 클라이언트 (132줄)
├── history_store.py                  # posted_history.json 중복 방지, 10:1 여정 결정 (105줄)
├── main.py                           # CLI 진입점, auto 배분·품질 필터·로컬 Slack 보고 (641줄)
├── category_widget.html              # Blogger 사이드바 아코디언 카테고리 위젯 (177줄)
├── posted_history.json               # 발행/임시저장 누적 이력 (Git 추적, 현재 156건)
├── requirements.txt                  # 고정 의존성 26개
├── .env.example / .gitignore         # .env, client_secret_*.json, token.json, output/, logs/, _Doc/ 제외
├── run_post.bat                      # Windows CLI 래퍼
└── output/ / logs/ / _Doc/           # (.gitignore) 로컬 산출물 및 매뉴얼
```

## 4. 핵심 데이터 흐름

```mermaid
flowchart TD
  CRON["Cloudflare Workers Cron (매일 10:00 KST)"] --> GHA["GitHub Actions: daily_post.yml"]
  GHA --> MAIN["main.py (--mode auto)"]
  MAIN --> HIST["history_store.py (10:1 여정 + 17권역 순환 + 중복 차단)"]
  HIST --> API["tour_api.py (KorService2 상세 + PhotoGalleryService1)"]
  API --> FILTER{"품질 필터: 개요 길이 + 유효 이미지 1장 이상?"}
  FILTER -- "미달" --> API
  FILTER -- "통과" --> WRITER["writer.py (Gemini 7모델 폴백 / 규칙 폴백)"]
  WRITER --> IMG["is_valid_image_url() (HEAD + Range 매직바이트)"]
  IMG --> MAP["OSM iframe / Leaflet 코스 통합 동선 지도"]
  MAP --> OUT["output/*.html 미리보기 저장"]
  OUT --> BLOG["blogger_client.py (Blogger API v3 insert)"]
  BLOG --> SAVE["posted_history.json 갱신 및 [skip ci] 커밋"]
  SAVE --> SLACK["Slack DM 결과 보고 (클라우드/로컬 중복 방지)"]
```

## 5. 핵심 파일 · 클래스 · 함수 1줄 매핑표

| 파일 | 핵심 심볼 | 1줄 역할 |
| :--- | :--- | :--- |
| `config.py` | `resolve_blog_category()`, `is_excluded_content()`, `resolve_ldong_regn()` | 3대 카테고리·관광타입·제외정책(15/32/숙박키워드)·법정동 시도코드 매핑 |
| `config.py` | `_SystemSSLAdapter`, `create_http_session()`, `get_ca_bundle_path()` | Windows/OS 인증서 기반 `requests` 세션 및 `httplib2`용 병합 CA PEM 생성 |
| `tour_api.py` | `is_valid_image_url()` | HTTP HEAD 및 `Range: bytes=0-31` 매직 바이트로 404/깨진 이미지 사전 차단 |
| `tour_api.py` | `PhotoGalleryClient.find_matching_photos()` | `gallerySearchList1` 검색 + 키워드/지역 이중 검증으로 고화질 사진 보강 |
| `tour_api.py` | `TourAPIClient.get_full_spot_bundle()` | `KorService2` 상세 5종 + 코스 경유지 보강 + 관광사진 통합 번들 수집 |
| `writer.py` | `_call_gemini_editorial()`, `_generate_fallback_copy()`, `generate_blog_post()` | 20대 여성 에디터 어투 JSON 생성, 폴백, 이미지 검증, 최종 HTML 조립 |
| `writer.py` | `_render_map_html()`, `_render_mini_map_html()`, `_render_course_overview_map_html()` | 단일 OSM 약도, 경유지 미니맵, Leaflet 번호 마커·폴리라인 통합 지도 |
| `blogger_client.py` | `BloggerClient` | OAuth 2.0 `token.json` 로드/갱신/인증 및 Blogger v3 `blogs`/`posts` CRUD |
| `history_store.py` | `load_history()`, `record_post()`, `get_category_stats()`, `choose_next_auto_category()` | `posted_history.json` 관리, 아카이브 분리 집계, 10:1 여정 비율 결정 |
| `main.py` | `_run_auto_mode()`, `_select_candidates()`, `_passes_quality_check()`, `_process_single_item()` | 자동 배분 루프, 페이지 순회 후보 선정, 품질 필터, 업로드·알림 |
