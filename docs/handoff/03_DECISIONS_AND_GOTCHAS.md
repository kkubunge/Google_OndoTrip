# 03. Google_OndoTrip 의사결정 기록(ADR) 및 함정/제약 (Do Not Touch)

## 1. 기술적 의사결정 (ADR)

### ADR-1. Windows 작업 스케줄러 → Cloudflare Workers Cron + GitHub Actions 이관
- 커밋 `13ccd1b`: 로컬 PC 의존성을 제거하고, GitHub Actions 자체 `schedule` cron 정각 드롭을 피하기 위해 외부 `Slack_AutoBot` Cloudflare Workers Cron(`0 1 * * *`)이 `workflow_dispatch`를 트리거하는 무인 구조 채택.

### ADR-2. 행사(`15`) 및 숙박(`32`)·숙박성 키워드 업로드 제외 정책
- 시효성이 짧은 축제와 변동이 큰 숙박/캠핑 시설을 `EXCLUDED_CONTENT_TYPES = {"15", "32"}` 및 `LODGING_TITLE_KEYWORDS`(17개)로 차단.
- 과거 발행된 `그날의 쉼터` 10건은 통계 호환성을 위해 `ARCHIVED_BLOG_CATEGORIES`로 분리 집계.

### ADR-3. 공공누리 제3유형(변경금지) 준수 + 이미지 HTTP 사전 검증
- 한국관광공사 `Type3` 이미지는 리사이징·크롭·워터마크 가공이 금지되므로 원본 URL 그대로 `<img>`(`max-width:100%; height:auto`) 삽입 및 푸터에 출처 통합 표기.
- 구버전 404/깨진 이미지를 `is_valid_image_url()`로 사전 차단해 엑박 방지.

### ADR-4. 유료 지도 API 대신 OpenStreetMap + Leaflet 무료 지도
- API 키·과금·도메인 제한 없이 Blogger 본문에 임베드하고, 여행코스(`25`)는 Leaflet 번호 마커·폴리라인 통합 지도를 제공하되 JS 차단 환경에는 OSM iframe으로 폴백.

### ADR-5. `requests` + `httplib2` 이중 SSL 대응
- `google-api-python-client`는 `requests`가 아닌 `httplib2`를 사용하므로 `certifi`와 Windows `ROOT`/`CA` 스토어를 병합한 임시 PEM(`get_ca_bundle_path()`)을 `httplib2.Http(ca_certs=...)`에 주입.

### ADR-6. 공공데이터 `serviceKey` `unquote()` 필수
- Encoding 키를 그대로 `requests` `params`에 넘기면 `%`가 `%25`로 이중 인코딩되어 `SERVICE_KEY_IS_NOT_REGISTERED_ERROR` 발생 → `unquote()` 필수.

## 2. 건드리면 안 되는 제약 (Do Not Touch)

1. **Google OAuth 동의 화면 "프로덕션 게시" 유지**: "테스트" 상태이면 `refresh_token`이 7일마다 만료되어 클라우드 자동 발행이 중단됨.
2. **`daily_post.yml`의 `if: always()` `rm -f token.json` 보안 스텝 절대 삭제 금지**: 커밋 대상도 `git add posted_history.json`으로 엄격 제한 유지.
3. **`KorService2/searchKeyword2` v4.4에 `contentTypeId` 파라미터 전달 금지**: v4.4 스펙에 없으므로 응답 수신 후 `_is_candidate_eligible()`에서 클라이언트 필터링 유지.
4. **CARTO API 키 워터마크 타일 사용 금지** (커밋 `093e11d`): 무인증 공개 타일(`Esri World_Topo_Map` + `tile.openstreetmap.de` 폴백) 유지.
5. **로컬/클라우드 Slack 알림 중복 방지**: `GITHUB_ACTIONS == "true"`일 때 `main.py` 알림 비활성화 유지.
6. **`posted_history.json` 병합 충돌 주의**: 로컬 수동 발행 시 즉시 커밋·푸시하거나 클라우드 `workflow_dispatch` 사용 권장.

## 3. 해결된 트러블슈팅 이력

| 증상 | 원인 | 해결책 |
| :--- | :--- | :--- |
| Blogger `invalid_grant` / 토큰 만료 | OAuth 테스트 모드 7일 만료 등 | 로컬 `token.json` 삭제 → `main.py --auth-only` 재인증 → GitHub Secret `GOOGLE_TOKEN_JSON` 갱신 |
| 지도 타일 403 차단 / API KEY 워터마크 (`56ced59`, `093e11d`) | Carto 유료/차단 타일 | Esri `World_Topo_Map` + `tile.openstreetmap.de` 무인증 폴백으로 교체 |
| 본문 내 깨진 이미지 404 (`29a5165`) | 공공데이터 구버전 이미지 URL | `is_valid_image_url()` HEAD + 32바이트 매직바이트 사전 검증 추가 |
| 기본 `GEMINI_MODEL` 불일치 | `config.py`(`gemini-3.8-flash`) vs `.env.example`/`daily_post.yml`(`gemini-3.1-flash-lite`) | 7개 폴백 체인으로 동작 보장되나 환경변수 명시 권장 |
