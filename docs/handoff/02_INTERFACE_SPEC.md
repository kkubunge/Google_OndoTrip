# 02. Google_OndoTrip 인터페이스 및 프로토콜 명세

## 1. 외부 API · 통신 프로토콜 명세

### 1.1 한국관광공사 국문 관광정보 (`KorService2`, v4.4)
- **Base URL**: `https://apis.data.go.kr/B551011/KorService2`
- **공통 파라미터**: `serviceKey=<unquote(TOUR_API_KEY)>`, `MobileOS=ETC`, `MobileApp=OndoTrip`, `_type=json`
- **오퍼레이션**: `areaBasedList2`(arrange=`Q`→빈 결과 시 `C` 폴백), `searchKeyword2`(v4.4에는 `contentTypeId` 파라미터 없음 → 클라이언트 필터링), `detailCommon2`, `detailIntro2`, `detailInfo2`, `detailImage2`(`imageYN=Y`), `detailPetTour2`.
  - *(참고)* `search_festival()`(`searchFestival2`) 메서드는 코드에 존재하나 행사/축제 제외 정책(`15`)에 따라 운영 파이프라인에서는 호출하지 않음.
- **여행코스(`25`) 경유지 보강**: `detailInfo2` 각 항목의 `subcontentid`에 대해 `sub_cache` 딕셔너리로 중복 호출을 방지하며 `detailCommon2`를 1회씩 조회해 `sub_addr1`, `sub_mapx`, `sub_mapy`를 주입하고, `subdetailoverview`가 비어 있으면 `sub_common["overview"]`로 채움.
- **타임아웃/오류**: `timeout=20초`, XML 오류 응답(`<` 시작) 감지 시 `_parse_xml_error()`, 부가 상세 API는 `_safe_call()`로 예외 격리.

### 1.2 한국관광공사 관광사진 정보 (`PhotoGalleryService1`, v4.2)
- **Base URL**: `https://apis.data.go.kr/B551011/PhotoGalleryService1`
- **오퍼레이션**: `gallerySearchList1` (`serviceKey=<unquote(PHOTO_API_KEY or TOUR_API_KEY)>`, `arrange=A`, `numOfRows=20`, `keyword`, `timeout=15초`).
- **검색 전략**:
  - 1차 원제목 검색(괄호 부가 설명 제거 `_clean_search_title()`).
  - 2차 접미사 제거 검색: 음식점(`39`)을 제외한 4자 이상 제목이 `수목원|박물관|해수욕장|전망대|스카이워크|공원|둘레길|미술관|기념관|체험관`으로 끝나고 1차 결과가 부족하면 본명 재검색.
  - 여행코스(`25`)는 경유지 `subname` 최대 4개를 대상당 최대 2장씩 추가 조회.
- **오매칭 방지 및 정제**: 키워드 및 시/도 지역(`_matches_location`) 이중 검증 + 음식점(`39`) `strict_exact=True`. 이미지 URL은 `http://` → `https://` 정규화 후 `is_valid_image_url()` 통과분만 채택.
- **날짜 보정(`format_photo_month`)**: 6자리 `YYYYMM`(`19`/`20` 시작) → `YYYY.MM`, 혼재된 6자리 `YYMMDD`(예: `260414`) → `20YY.MM.DD`, 8자리 `YYYYMMDD` → `YYYY.MM.DD`.

### 1.3 Google Gemini REST API (`v1beta`)
- **엔드포인트**: `POST https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent?key={GEMINI_API_KEY}`
- **폴백 모델 체인**: `[config.GEMINI_MODEL, "gemini-3.1-flash-lite", "gemini-flash-lite-latest", "gemini-3.8-flash", "gemini-3.7-flash", "gemini-3.6-flash", "gemini-3.5-flash"]` (중복 제거)
- **파라미터**: `temperature=0.75`, `timeout=15초`. 모두 실패 시 `_generate_fallback_copy()` 규칙 기반 생성.
- **기대 응답 JSON**:
  ```json
  {
    "post_title": "35자 내외 제목",
    "subtitle": "20~40자 요약",
    "lead_paragraph": "2~3문장 도입",
    "sections": [{"heading": "...", "body": "..."}],
    "closing_note": "1~2문장 마무리",
    "course_summaries": ["(여정 25일 때만) 경유지별 180자·5줄 이내 배열"]
  }
  ```

### 1.4 Google Blogger API v3 & Slack Web API
- **Blogger**: `googleapiclient.discovery.build("blogger", "v3", http=AuthorizedHttp(creds, httplib2.Http(ca_certs=...)), cache_discovery=False)` / Scope `https://www.googleapis.com/auth/blogger`.
  - 구현 메서드: `get_blog_info()`(`blogs().get`), `list_posts(status, max_results)`(`posts().list`), `patch_post(post_id, labels, title, html_content)`(`posts().patch`), `insert_post(title, html_content, labels, is_draft=True)`(`posts().insert`). *(명시적 재시도 루프 없음)*
  - *(운영 참고)* 이미 공개(`LIVE`)된 글을 임시저장(`DRAFT`)으로 되돌려야 할 때는 Blogger v3의 `service.posts().revert(blogId=..., postId=...)` 호출 가능.
- **Slack**: `POST https://slack.com/api/chat.postMessage` (`Bearer <SLACK_BOT_TOKEN>`). DM 본문 응답을 위해 `thread_ts`를 전달하지 않음. `GITHUB_ACTIONS=true`일 때 `main.py` 내 `_notify_slack_local_posts()` 알림을 비활성화해 워크플로우 스텝과 중복 보고되지 않도록 함.
- **`Slack_AutoBot` 원격 연동**:
  - Cloudflare Workers Cron `0 1 * * *`(매일 10:00 KST) 자동 트리거 및 `30 10 * * *`(매일 19:30 KST) 지연·누락·실패 워치독 감시 대상.
  - Slack 한글 별칭 지원: `!실행 온도트립`, `!실행 구글블로그 상태`, `!실행 온도트립 미리보기` (`inputs.slack_channel_id` 자동 주입).

### 1.5 이미지 유효성 검증 (`is_valid_image_url`)
- `timeout=8초`. `HEAD` 200 & `Content-Type: image/*` 통과(404/410 즉시 거부) → 실패 시 `Range: bytes=0-31` 스트리밍 `GET`으로 매직 바이트(JPEG/PNG/GIF/BMP/WEBP) 검사. `writer.py` 내 `image_cache` 딕셔너리로 중복 검사 방지.

### 1.6 Cloudflare Worker(`Slack_AutoBot`) ↔ GitHub Actions(`daily_post.yml`) 호출 계약
- **GitHub `workflow_dispatch` 입력 파라미터**:

| 입력값 | 타입 | 기본값 | 동작 |
| :--- | :--- | :--- | :--- |
| `count` | `string` | `"5"` | 생성할 포스트 수 |
| `publish` | `boolean` | `false` | **엄격 분기**: `if [ "$INPUT_PUBLISH" = "true" ]`일 때만 `--publish` 전달, 그 외 모두 임시저장(Draft) |
| `preview_only` | `boolean` | `false` | `true`면 업로드·커밋 없이 미리보기 HTML만 생성 |
| `status_only` | `boolean` | `false` | `true`면 `--status`만 출력 |
| `slack_channel_id` | `string` | `""` | 미지정 시 `secrets.SLACK_REPORT_CHANNEL_ID` 사용 |

- **`Slack_AutoBot` Worker (`cloud/worker/src/index.js`) `scheduled()` 기본 페이로드 (`0 1 * * *`)**:
  ```json
  { "count": "5", "publish": "false", "preview_only": "false", "status_only": "false", "slack_channel_id": "<REPORT_CHANNEL_ID>" }
  ```
- **`Slack_AutoBot/cloud/cloud_repos.yaml` 프리셋**: `ondotrip`(`count: "5", publish: false`), `ondotrip-draft`(`count: "5", publish: false`), `ondotrip-preview`(`count: "1", preview_only: true`), `ondotrip-status`(`count: "1", status_only: true`).

### 1.7 지도 좌표 검증 및 HTML 렌더링 계약
- **좌표 검증(`_parse_valid_korea_coords`)**: 대한민국 유효 범위(`33.0 <= lat <= 39.0`, `124.0 <= lon <= 132.5`) 외 좌표(`(0, 0)` 등)는 `None`을 반환해 지도 렌더링 차단.
- **일반 장소·미식(`_render_map_html`)**: OpenStreetMap `export/embed.html` iframe(`320px`) + 네이버·카카오·구글 지도 버튼.
- **여행코스(`25`)**:
  - **경유지 요약**: `course_summaries`(180자) 또는 `_summarize_course_text()`(`max_chars=210`, 최대 3문장·5줄 이내).
  - **경유지 미니맵(`_render_mini_map_html`)**: `180px` OSM iframe + 네이버·카카오·구글 버튼(좌표 없으면 검색 링크 버튼만 노출).
  - **전체 코스 통합 지도(`_render_course_overview_map_html`)**:
    - 유효 경유지 **0곳**: 섹션 미노출.
    - 유효 경유지 **1곳**: `_render_map_html()` 단일 지도로 위임.
    - 유효 경유지 **2곳 이상**: Leaflet `1.9.4`(`380px`), **1차 타일 Esri `World_Topo_Map`**, `tileerror` 2회 이상 시 **2차 타일 `tile.openstreetmap.de/{z}/{x}/{y}.png`** 자동 전환, 번호 원형 마커·점선 폴리라인·팝업(네이버 지도 링크)·구글 지도 전체 경로 버튼(최대 10곳). JS 차단 환경에서는 초기 OSM `export/embed.html` iframe 폴백 유지.

## 2. 데이터 구조 · 상태 저장 스키마

### 2.1 `posted_history.json` 스키마 (최상위 딕셔너리: `content_id` → 레코드, `"posts"` 래퍼 없음)
```json
{
  "128966": {
    "content_id": "128966",
    "category": "그날의 장소",
    "title": "...",
    "post_id": "9051310355815023358",
    "post_url": "https://ondotrip.blogspot.com/...",
    "is_draft": false,
    "created_at": "2026-11-18T11:38:25"
  }
}
```
- 임시저장(`is_draft: true`)도 기록되며 Blogger API 특성상 Draft는 `post_url`이 블로그 루트로 내려올 수 있음.
- Blogger 라벨 2개 자동 부여: `[blog_category, f"{blog_category}-{region_name}"]`.

### 2.2 `generate_blog_post()` 반환 딕셔너리 스키마
| 키 | 타입 | 설명 |
| :--- | :--- | :--- |
| `content_id` | `str` | 관광공사 콘텐츠 ID |
| `blog_category` | `str` | 공식 3대 카테고리(`그날의 장소` / `그날의 미식` / `그날의 여정`) |
| `spot_title` | `str` | 정제된 원 장소/코스명 |
| `title` | `str` | 블로그 게시용 제목(Gemini 생성 또는 폴백) |
| `html` | `str` | Blogger 본문 삽입용 100% 인라인 스타일 HTML |
| `labels` | `list[str]` | `[카테고리, 카테고리-지역]` 라벨 목록 |
| `ai_model` | `str` | 실제 생성 모델명 또는 `"rule-based-fallback"` |
| `photo_gallery_count` | `int` | 본문·대표에 채택된 `PhotoGalleryService1` 사진 수 |

## 3. 모듈 경계 (Boundary) 시그니처
- `TourAPIClient.get_full_spot_bundle(content_id: str, content_type_id: str|None=None, summary_item: dict|None=None) -> dict[str, Any]`
- `PhotoGalleryClient.find_matching_photos(title: str, addr1: str="", content_type_id: str="12", info_list: list|None=None, max_count: int=4) -> list[dict[str, Any]]`
- `generate_blog_post(bundle: dict[str, Any], category_override: str|None=None) -> dict[str, Any]`
- `BloggerClient.insert_post(title: str, html_content: str, labels: list[str]|None=None, is_draft: bool=True) -> dict[str, Any]`
- `BloggerClient.list_posts(status: list[str]|None=None, max_results: int=50) -> list[dict[str, Any]]`
- `BloggerClient.patch_post(post_id: str, labels: list[str]|None=None, title: str|None=None, html_content: str|None=None) -> dict[str, Any]`
- `BloggerClient.get_blog_info() -> dict[str, Any]`
- `get_category_stats(history_file: Path|None=None) -> dict[str, Any]`
- `choose_next_auto_category(counts: dict[str, int], since_last_journey: int, interval: int|None=None) -> str`

## 4. 필요 API 키 · 토큰 · 시크릿 참조표 (평문 금지)

### 4.1 `Google_OndoTrip` (로컬 `.env` / GitHub Actions Secrets)
| 환경변수 / Secret명 | 필수 여부 | 용도 | 저장 위치 / 공통 참고 |
| :--- | :--- | :--- | :--- |
| `TOUR_API_KEY` | 필수 | `KorService2` 국문 관광정보 Open API | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `TOUR_API_ENDPOINT` | 선택 | `KorService2` 기본 엔드포인트 재정의 | `.env` / 워크플로우 고정값 |
| `PHOTO_API_KEY` | 선택 | `PhotoGalleryService1` (미지정 시 `TOUR_API_KEY` 재사용) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `PHOTO_API_ENDPOINT` | 선택 | `PhotoGalleryService1` 기본 엔드포인트 재정의 | `.env` / 워크플로우 고정값 |
| `BLOGGER_BLOG_ID` / `BLOGGER_URL` | 필수/선택 | 대상 Blogger ID 및 URL | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `GOOGLE_CLIENT_SECRET_FILE` | 로컬 최초 인증 | OAuth 2.0 Installed App 클라이언트 시크릿 JSON | 로컬 `client_secret_*.json` (`.gitignore`) |
| `GOOGLE_TOKEN_JSON` | 클라우드 필수 | `token.json` 전체 JSON 문자열 (실행 후 `rm -f token.json`) | GitHub Secrets |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | 선택 | 원고 생성 (미지정 시 규칙 폴백, 모델 기본값 주의) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `SLACK_BOT_TOKEN` / `SLACK_REPORT_CHANNEL_ID` | 선택 | 발행 결과 Slack DM 보고 | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |

### 4.2 연동 측 `Slack_AutoBot` Cloudflare Worker (`slack-aibot-gateway`)
| 변수 / Secret명 | 용도 | 비고 |
| :--- | :--- | :--- |
| `GITHUB_TOKEN` | GitHub `workflow_dispatch` 및 워치독 실행 이력 조회 | Worker Secret (평문 기록 금지) |
| `SLACK_BOT_TOKEN` | 시작·실패·워치독 경고 DM 발송 | Worker Secret (평문 기록 금지) |
| `REPORT_CHANNEL_ID` | 자동 실행 결과/경고 수신 DM·채널 ID | Worker Secret/변수 (개인 ID 문서 기재 금지) |
| `ONDOTRIP_REPO` / `ONDOTRIP_WORKFLOW` / `ONDOTRIP_DAILY_COUNT` | 호출 대상 저장소·워크플로우·일일 생성 건수(기본 `"5"`) | `wrangler.toml` / Worker 환경변수 |

## 5. 타 프로젝트 이식 및 재사용 가이드
- **변경할 Config**: `BLOGGER_BLOG_ID`, `BLOGGER_URL`, `config.py`의 `BLOG_CATEGORIES`, `AUTO_THEME_KEYWORDS`, `JOURNEY_EVERY_N_POSTS(10)`, `MIN_OVERVIEW_BY_CATEGORY`.
- **하드코딩 제약**: `writer.py`의 브랜드명 `'그날의 온도(OndoTrip)'`, 20대 여성 에디터 페르소나, 컬러 팔레트(`#3d5a4c`, `#faf8f5`, `#eae4db`), 대한민국 좌표 범위(`33.0~39.0`, `124.0~132.5`), `tour_api.py`의 `MobileApp="OndoTrip"`, `config.py`의 `ondotrip_ca_bundle.pem`, `category_widget.html`의 카테고리 배열.
