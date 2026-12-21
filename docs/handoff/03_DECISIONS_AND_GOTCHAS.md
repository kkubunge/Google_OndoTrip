# 03. Google_OndoTrip 의사결정 기록(ADR) 및 함정/제약 (Do Not Touch)

## 1. 기술적 의사결정 (ADR)

### ADR-1. Windows 작업 스케줄러 → Cloudflare Workers Cron + GitHub Actions 이관
- 커밋 `13ccd1b` (2026-11-23): 로컬 PC 의존성을 제거하고, GitHub Actions 자체 `schedule` cron 정각 드롭을 피하기 위해 외부 `Slack_AutoBot` Cloudflare Workers Cron(`0 1 * * *`)이 `workflow_dispatch`를 트리거하는 무인 구조 채택.

### ADR-2. 행사(`15`) 및 숙박(`32`)·숙박성 키워드 업로드 제외 정책
- 커밋 `23f6cba` (2026-11-24): 시효성이 짧은 축제와 변동이 큰 숙박/캠핑 시설을 `EXCLUDED_CONTENT_TYPES = {"15", "32"}` 및 `LODGING_TITLE_KEYWORDS`(17개)로 차단.
- 과거 발행된 `그날의 쉼터` 10건은 통계 호환성을 위해 `ARCHIVED_BLOG_CATEGORIES`로 분리 집계.

### ADR-3. 공공누리 제3유형(변경금지) 준수 + 이미지 HTTP 사전 검증
- 커밋 `29a5165` (2026-11-24): 한국관광공사 `Type3` 이미지는 리사이징·크롭·워터마크 가공이 금지되므로 원본 URL 그대로 `<img>`(`max-width:100%; height:auto`) 삽입 및 푸터에 출처 통합 표기.
- 구버전 404/깨진 이미지를 `is_valid_image_url()`로 사전 차단해 엑박 방지.

### ADR-4. 유료 지도 API 대신 OpenStreetMap + Leaflet 무료 지도
- API 키·과금·도메인 제한 없이 Blogger 본문에 임베드하고, 여행코스(`25`)는 Leaflet 번호 마커·폴리라인 통합 지도를 제공하되 JS 차단 환경에는 OSM iframe으로 폴백.

### ADR-5. `requests` + `httplib2` 이중 SSL 대응
- `google-api-python-client`는 `requests`가 아닌 `httplib2`를 사용하므로 `certifi`와 Windows `ROOT`/`CA` 스토어를 병합한 임시 PEM(`get_ca_bundle_path()`)을 `httplib2.Http(ca_certs=...)`에 주입.

### ADR-6. 공공데이터 `serviceKey` `unquote()` 필수
- Encoding 키를 그대로 `requests` `params`에 넘기면 `%`가 `%25`로 이중 인코딩되어 `SERVICE_KEY_IS_NOT_REGISTERED_ERROR` 발생 → `unquote()` 필수.

### ADR-7. 클라우드 일일 자동 실행 기본값을 즉시 공개 → 임시저장(Draft)으로 전환
- 커밋 `98fa6ff` & `Slack_AutoBot` `bbfbe7a` (2026-11-25): 2026-11-25 10:00 KST(Run `#3`)에 의도와 달리 5건이 즉시 공개 발행된 원인을 분석한 결과, Worker `index.js`의 `publish: "true"` 명시 전달과 `daily_post.yml`의 `default: true` 및 `$INPUT_PUBLISH != "false"` 조건문이 겹쳐 있었음.
- 검수 우선 운영을 위해 두 저장소(`daily_post.yml`, Worker `index.js`, `cloud_repos.yaml`) 모두 `publish: false` 기본값 + `$INPUT_PUBLISH = "true"` 명시 시에만 `--publish`로 전환하고 Cloudflare Worker 재배포(`6d4e79c5-...`) 및 Actions Run `#4`(`DRAFT` 존재 / `LIVE` 미노출) 교차 검증 완료.

### ADR-8. Warm Editorial Minimal 포토 에세이 구조 및 비노출 요소 확정
- 커밋 `34044ac`, `fdead5a`, `ad76e45`, `5e9c21d`, `29a5165`, `147592d` (2026-11-24):
  - 20대 여성 에디터의 자연스러운 해요체 + 760px 단일 컬럼 인라인 스타일 채택.
  - '좋았던 이유'와 '방문 팁' 번호 목록 분리 대신 3개 이야기 섹션에 통합하고, 기본 추가 사진과 `PhotoGalleryService1` 보강 사진을 구분 없이 대형 무크롭으로 교차 배치(`_build_inline_photos()`).
  - 본문 해시태그 칩 및 `관광사진갤러리` 별도 섹션·출처 구분 표기를 제거하고 푸터에 출처·촬영자 통합 표기.
  - 이미지 파일명 확장자·언더스코어·끝 번호를 `_clean_image_caption()`으로 정제.
  - 헤더 `<h1>` 아래 부제 문구 가독성을 높이기 위해 `17.5px`, `font-weight: 500`, 좌측 들여쓰기(`margin-left: 6px`), `2.5px` 세이지그린 수직 포인트 라인으로 확정(`147592d`).

### ADR-9. 여행코스(`25`) 경유지 5줄 요약·미니맵, `(0,0)` 차단 및 통합 지도 타일 확정
- 커밋 `6e21600`, `a859dff`, `56ced59`, `093e11d` (2026-11-24):
  - 긴 경유지 설명을 5줄 이내(`course_summaries` 180자 / `_summarize_course_text` 210자)로 축약하고 경유지별 주소·컴팩트 OSM 미니맵 추가.
  - 코스 본체에 `(0, 0)` 좌표가 내려와 아프리카 앞바다가 노출되던 버그를 `_parse_valid_korea_coords()` 대한민국 범위 필터로 차단.
  - 하단 단일 길찾기 대신 모든 경유지를 번호 마커·점선 폴리라인으로 잇는 Leaflet 통합 지도 도입.
  - `tile.openstreetmap.org`(`403 Access blocked`) → `CartoDB Voyager`(`HTTP 200`이나 `2,049B`짜리 `API KEY REQUIRED` 워터마크 PNG 반환)를 실제 여수 타일 육안 검증으로 적발 후, **1차 `Esri World_Topo_Map` + 2차 `tileerror >= 2` 시 `tile.openstreetmap.de` 폴백**으로 확정.

## 2. 건드리면 안 되는 제약 (Do Not Touch)

1. **Google OAuth 동의 화면 "프로덕션 게시" 유지**: "테스트" 상태이면 `refresh_token`이 7일마다 만료되어 클라우드 자동 실행이 중단됨.
2. **`daily_post.yml`의 `if: always()` `rm -f token.json` 보안 스텝 절대 삭제 금지**: 커밋 대상도 `git add posted_history.json`으로 엄격 제한 유지.
3. **`KorService2/searchKeyword2` v4.4에 `contentTypeId` 파라미터 전달 금지**: v4.4 스펙에 없으므로 응답 수신 후 `_is_candidate_eligible()`에서 클라이언트 필터링 유지.
4. **CARTO API 키 워터마크 타일 및 `tile.openstreetmap.org` 직접 타일 사용 금지** (`093e11d`): 무인증 공개 타일(`Esri World_Topo_Map` + `tile.openstreetmap.de` 폴백) 유지.
5. **로컬/클라우드 Slack 알림 중복 방지**: `GITHUB_ACTIONS == "true"`일 때 `main.py` 알림 비활성화 유지.
6. **`posted_history.json` 병합 충돌 및 선동기화 필수**: 로컬 수동 발행·원격 커밋 전에는 반드시 원격 `main` HEAD와 `posted_history.json` 최신본을 먼저 내려받아 동기화할 것.
7. **일일 자동 실행 `publish: false` 기본값 양방향 유지**: `Google_OndoTrip/daily_post.yml`과 `Slack_AutoBot`의 `cloud/worker/src/index.js`·`cloud/cloud_repos.yaml`을 반드시 함께 점검해 임의로 즉시 공개 발행으로 되돌아가지 않도록 유지.
8. **Blogger 본문 HTML 내 `<style>` 태그 금지**: 에디터/테마가 `<style>` 블록을 제거·충돌시킬 수 있으므로 100% 인라인 스타일 유지(사이드바 가젯용 `category_widget.html`만 예외).
9. **해시태그 칩 및 `관광사진갤러리` 별도 표기 재도입 금지**: 사용자 확정 디자인 정책에 따라 푸터 통합 출처·촬영자 표기만 유지.
10. **`_parse_valid_korea_coords()` 무효 좌표 차단 유지**: 코스 본체 또는 경유지의 `(0, 0)`/해외 오좌표로 인한 바다 지도 방지.
11. **시크릿·개인 식별자 평문 노출/커밋 금지**: `token.txt`, `.env`, `token.json`, `client_secret_*.json`, 실제 Slack DM ID 등은 코드·문서·콘솔 출력·Git 커밋에 절대 포함하지 말 것.

## 3. 해결된 트러블슈팅 이력

| 증상 | 원인 | 해결책 |
| :--- | :--- | :--- |
| Blogger `invalid_grant` / 토큰 만료 | OAuth 테스트 모드 7일 만료 등 | 로컬 `token.json` 삭제 → `main.py --auth-only` 재인증 → GitHub Secret `GOOGLE_TOKEN_JSON` 갱신 |
| 여행코스 하단에 아프리카 앞바다 표시 (`a859dff`) | 코스 본체 좌표가 `(0, 0)` | `_parse_valid_korea_coords()` 범위 필터 추가 + 경유지 통합 지도로 대체 |
| 여정 통합 지도 타일 `403 Access blocked` (`56ced59`) | `tile.openstreetmap.org` Referer 정책 차단 | 타일 서버 교체(`CartoDB` → 아래 워터마크 이슈 재적발) |
| 지도 타일에 `API KEY REQUIRED` 워터마크 (`093e11d`) | CARTO가 HTTP `200`(`2,049B`)으로 워터마크 이미지 반환 | 실제 타일 육안 검증 후 `Esri World_Topo_Map` + `tile.openstreetmap.de` 폴백으로 확정 |
| 본문 내 깨진 이미지 404 (`29a5165`) | 공공데이터 구버전 이미지 URL | `is_valid_image_url()` HEAD + 32바이트 매직바이트 사전 검증 추가 |
| 매일 10시 자동 실행이 임시저장이 아닌 즉시 공개 (`98fa6ff` / `Slack_AutoBot` `bbfbe7a`) | Worker `publish: "true"` + `daily_post.yml` `default: true` | 양쪽 모두 `publish: false` 기본값 + `$INPUT_PUBLISH = "true"` 엄격 분기 적용 |
| Windows 사내 프록시 SSL `CERTIFICATE_VERIFY_FAILED` | `certifi` 번들에 사내/OS 루트 인증서 부재 | `_SystemSSLAdapter` 및 `get_ca_bundle_path()` 병합 PEM 주입 |
| PowerShell 5.1 `&&` 파서 오류·인라인 Python 따옴표 오류 | PS 5.1 구문 제약 | `; if ($LASTEXITCODE -eq 0) { ... }` 및 `@' ... '@ \| python -` Here-String 사용 |
| 기본 `GEMINI_MODEL` 불일치 | `config.py`(`gemini-3.8-flash`) vs `.env.example`/`daily_post.yml`(`gemini-3.1-flash-lite`) | 7개 폴백 체인으로 동작 보장되나 환경변수 명시 권장 |
