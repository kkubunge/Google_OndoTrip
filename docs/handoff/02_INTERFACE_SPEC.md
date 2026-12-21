# 02. Google_OndoTrip 인터페이스 및 프로토콜 명세

## 1. 외부 API · 통신 프로토콜 명세

### 1.1 한국관광공사 국문 관광정보 (`KorService2`, v4.4)
- **Base URL**: `https://apis.data.go.kr/B551011/KorService2`
- **공통 파라미터**: `serviceKey=<unquote(TOUR_API_KEY)>`, `MobileOS=ETC`, `MobileApp=OndoTrip`, `_type=json`
- **오퍼레이션**: `areaBasedList2`(arrange=`Q`→빈 결과 시 `C` 폴백), `searchKeyword2`(v4.4에는 `contentTypeId` 파라미터 없음 → 클라이언트 필터링), `detailCommon2`, `detailIntro2`, `detailInfo2`, `detailImage2`(`imageYN=Y`), `detailPetTour2`.
- **타임아웃/오류**: `timeout=20초`, XML 오류 응답(`<` 시작) 감지 시 `_parse_xml_error()`, 부가 상세 API는 `_safe_call()`로 예외 격리.

### 1.2 한국관광공사 관광사진 정보 (`PhotoGalleryService1`, v4.2)
- **Base URL**: `https://apis.data.go.kr/B551011/PhotoGalleryService1`
- **오퍼레이션**: `gallerySearchList1` (`serviceKey=<unquote(PHOTO_API_KEY or TOUR_API_KEY)>`, `arrange=A`, `numOfRows=20`, `keyword`, `timeout=15초`)
- **오매칭 방지**: 키워드 및 시/도 지역(`_matches_location`) 이중 검증 + 음식점(`39`) `strict_exact=True`.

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
    "course_summaries": ["(여정 25일 때만) 경유지별 180자 이내 배열"]
  }
  ```

### 1.4 Google Blogger API v3 & Slack Web API
- **Blogger**: `googleapiclient.discovery.build("blogger", "v3", http=AuthorizedHttp(creds, httplib2.Http(ca_certs=...)), cache_discovery=False)` / Scope `https://www.googleapis.com/auth/blogger` / `blogs().get`, `posts().list`, `posts().insert(blogId, body, isDraft)`, `posts().patch`. (명시적 재시도 루프 없음)
- **Slack**: `POST https://slack.com/api/chat.postMessage` (`Bearer <SLACK_BOT_TOKEN>`). `GITHUB_ACTIONS=true`일 때 `main.py` 알림 비활성화(워크플로우 스텝 단독 보고).

### 1.5 이미지 유효성 검증 (`is_valid_image_url`)
- `timeout=8초`. `HEAD` 200 & `Content-Type: image/*` 통과(404/410 즉시 거부) → 실패 시 `Range: bytes=0-31` 스트리밍 `GET`으로 매직 바이트(JPEG/PNG/GIF/BMP/WEBP) 검사. `writer.py` 내 `image_cache` 딕셔너리로 중복 검사 방지.

## 2. 데이터 구조 · 상태 저장 스키마

### 2.1 `posted_history.json` 스키마 (딕셔너리: `content_id` → 레코드)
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

## 3. 모듈 경계 (Boundary) 시그니처
- `TourAPIClient.get_full_spot_bundle(content_id: str, content_type_id: str|None=None, summary_item: dict|None=None) -> dict[str, Any]`
- `PhotoGalleryClient.find_matching_photos(title: str, addr1: str="", content_type_id: str="12", info_list: list|None=None, max_count: int=4) -> list[dict[str, Any]]`
- `generate_blog_post(bundle: dict[str, Any], category_override: str|None=None) -> dict[str, Any]`
- `BloggerClient.insert_post(title: str, html_content: str, labels: list[str]|None=None, is_draft: bool=True) -> dict[str, Any]`
- `get_category_stats(history_file: Path|None=None) -> dict[str, Any]`
- `choose_next_auto_category(counts: dict[str, int], since_last_journey: int, interval: int|None=None) -> str`

## 4. 필요 API 키 · 토큰 · 시크릿 참조표 (평문 금지)

| 환경변수 / Secret명 | 필수 여부 | 용도 | 저장 위치 / 공통 참고 |
| :--- | :--- | :--- | :--- |
| `TOUR_API_KEY` | 필수 | `KorService2` 국문 관광정보 Open API | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `PHOTO_API_KEY` | 선택 | `PhotoGalleryService1` (미지정 시 `TOUR_API_KEY` 재사용) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `BLOGGER_BLOG_ID` / `BLOGGER_URL` | 필수/선택 | 대상 Blogger ID 및 URL | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `GOOGLE_CLIENT_SECRET_FILE` | 로컬 최초 인증 | OAuth 2.0 Installed App 클라이언트 시크릿 JSON | 로컬 `client_secret_*.json` (`.gitignore`) |
| `GOOGLE_TOKEN_JSON` | 클라우드 필수 | `token.json` 전체 JSON 문자열 (실행 후 `rm -f token.json`) | GitHub Secrets |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | 선택 | 원고 생성 (미지정 시 규칙 폴백) | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |
| `SLACK_BOT_TOKEN` / `SLACK_REPORT_CHANNEL_ID` | 선택 | 발행 결과 Slack DM 보고 | `.env` / GitHub Secrets / `GoogleAI_PJT\token.txt` |

## 5. 타 프로젝트 이식 및 재사용 가이드
- **변경할 Config**: `BLOGGER_BLOG_ID`, `BLOGGER_URL`, `config.py`의 `BLOG_CATEGORIES`, `AUTO_THEME_KEYWORDS`, `JOURNEY_EVERY_N_POSTS(10)`, `MIN_OVERVIEW_BY_CATEGORY`.
- **하드코딩 제약**: `writer.py`의 브랜드명 `'그날의 온도(OndoTrip)'`, 20대 여성 에디터 페르소나, 컬러 팔레트(`#3d5a4c`, `#faf8f5`, `#eae4db`), 대한민국 좌표 범위(`33.0~39.0`, `124.0~132.5`), `tour_api.py`의 `MobileApp="OndoTrip"`, `config.py`의 `ondotrip_ca_bundle.pem`, `category_widget.html`의 카테고리 배열.
