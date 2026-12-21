# 04. Google_OndoTrip 작업 인계서 (기준일: 2026-12-21)

## 1. 완료된 기능 및 실운영 누적 현황
- **원격 동기화 완료 기준(`9b24777`) `posted_history.json` 실측**:
  - **총 처리 콘텐츠**: **156건** (기간: `2026-11-18` ~ `2026-12-20`)
  - **발행 상태**: 공개 발행 `14`건 / 임시저장(Draft) `142`건
  - **카테고리 분포**: `그날의 장소` 66건 / `그날의 미식` 65건 / `그날의 여정` 15건 / `(중단/과거 이력) 그날의 쉼터` 10건
- 10:1 여정 자동 배분, 17개 지역 순환, `PhotoGalleryService1` 사진 보강, 깨진 이미지 사전 차단, Leaflet 코스 통합 동선 지도, Cloudflare Cron + GitHub Actions 무인 실행 및 Slack DM 보고 완료.

## 2. 미완성 / 알려진 한계 / TODO
- **자동화된 단위 테스트(`tests/`) 부재**: pytest 스위트 미구축(수동 `--status`/`--preview-only`/`--auth-only` 검증).
- **`category_widget.html` 동기화 여부**: 90줄에 과거 `"그날의 쉼터"` 항목이 남아 있음(기존 10건 탐색용 유지 vs 제거 정책 확정 필요).
- **임시저장(`is_draft: true`) 142건 누적**: `blogger_client.py`에 `patch_post()`는 있으나 CLI 일괄 공개/라벨 수정 명령은 미노출.
- **`BloggerClient.insert_post()` 재시도 로직 없음**: 일시적 5xx/네트워크 오류 시 해당 회차 실패 처리.
- **`config.py` `GEMINI_MODEL` 기본값 차이**: `config.py`(`gemini-3.8-flash`) vs `.env.example`/`daily_post.yml`(`gemini-3.1-flash-lite`).

## 3. 테스트 검증 방법
```powershell
cd d:\99_MyPJT\GoogleAI_PJT\Google_OndoTrip

# 1) 누적 현황 검증 (API 키/네트워크 불필요)
.\.venv\Scripts\python.exe main.py --status

# 2) 특정 콘텐츠 로컬 HTML 미리보기 (업로드·이력 변경 없음)
.\.venv\Scripts\python.exe main.py --content-id 126128 --preview-only

# 3) 자동 모드 1건 미리보기 검증
.\.venv\Scripts\python.exe main.py --mode auto --count 1 --preview-only

# 4) Blogger OAuth 연결 점검
.\.venv\Scripts\python.exe main.py --auth-only
```
- **기대 출력**: `--status`는 총 156건(장소 66 / 미식 65 / 여정 15 / 쉼터 10) 출력, `--preview-only`는 `output/<content_id>_<장소명>.html` 생성.
- **클라우드 점검**: GitHub Actions `OndoTrip Daily Auto Post` 수동 실행 시 `status_only: true` 또는 `preview_only: true`, `count: "1"`로 실행.

## 4. 다음 개발 시작점 (Next Steps)
1. `tests/` pytest 단위 테스트 신설 (`is_excluded_content`, `get_category_stats`/`choose_next_auto_category`, `PhotoGalleryClient._matches_location`, `writer._extract_json_block`/`_generate_fallback_copy`).
2. `category_widget.html`의 `"그날의 쉼터"` 유지/제거 정책 확정 및 `config.py` `GEMINI_MODEL` 기본값 통일.
3. `BloggerClient.insert_post()`에 지수 백오프 재시도 추가 및 필요 시 Draft 일괄 공개/정리 CLI 옵션 검토.
