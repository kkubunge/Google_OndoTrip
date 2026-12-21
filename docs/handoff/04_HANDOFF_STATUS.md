# 04. Google_OndoTrip 작업 인계서 (기준일: 2026-12-21)

## 1. 완료된 기능 및 실운영 누적 현황
- **원격 동기화 완료 기준(`843c58a`, `2026-12-21T01:01:36Z` / 10:01 KST) `posted_history.json` 실측**:
  - **총 처리 콘텐츠**: **161건** (기간: `2026-11-18` ~ `2026-12-21`)
  - **발행 상태**: 공개 발행 `14`건 / 임시저장(Draft) `147`건
  - **카테고리 분포**: `그날의 장소` 68건 / `그날의 미식` 68건 / `그날의 여정` 15건 / `(업로드 중단/과거 이력) 그날의 쉼터` 10건
  - **여정 10:1 카운터**: 마지막 여정 이후 비여정 누적 `8 / 10`개 (다음 `[그날의 여정]` 업로드까지 장소·미식 **2개** 남음)
- **적용 완료 핵심 기능**: 10:1 여정 자동 배분, 17개 권역 순환, 숙박(`32`)·행사(`15`)·캠핑 제외, `PhotoGalleryService1` 사진 보강, 깨진 이미지 사전 차단, Warm Editorial Minimal 포토 에세이(부제 스타일 확대·들여쓰기·무크롭 교차 배치), 여행코스 경유지 5줄 요약·미니맵·Leaflet 통합 지도(Esri + OSM.DE), Cloudflare Cron 일일 자동 임시저장 + 19:30 KST 워치독 + Slack DM 보고.

## 2. 주요 개발 마일스톤 타임라인
| 일자 | 주요 커밋 | 내용 |
| :--- | :--- | :--- |
| 2026-11-23 | `c5a3873` ~ `00cd14f` | 초기 파이프라인·GitHub Actions 추가, Windows 작업 스케줄러 제거(`13ccd1b`), 클라우드·로컬 Slack 보고(`8f99e85`, `d07a0e2`) |
| 2026-11-24 | `23f6cba` ~ `147592d` | 숙박(`32`) 제외(`23f6cba`), 관광사진 보강·20대 여성 어투(`34044ac`), 포토 에세이 통합(`fdead5a`), `관광사진갤러리` 별도 표기 제거(`5e9c21d`), 깨진 이미지 차단(`29a5165`), 여정 5줄 요약·미니맵(`6e21600`), `(0,0)` 차단·통합 지도(`a859dff`), 무인증 Esri/OSM.DE 타일 확정(`093e11d`), 부제 스타일 개편(`147592d`) |
| 2026-11-25 | `98fa6ff` (+ `Slack_AutoBot` `bbfbe7a`) | 일일 자동 실행 기본값을 임시저장(Draft)으로 전면 전환, Cloudflare Worker 재배포 및 Actions Run `#4` Draft/LIVE 교차 검증 완료 |
| 2026-12-21 | `4700e06`, `be155e9`, 금번 보완 | LLM 인수인계 문서 4종 및 `AGENTS.md` 신설, 개발·대화 이력 반영 보완 및 `README.md` 정합성·보안 점검 정비 |

## 3. 연동 운영 리소스 요약 (시크릿 제외)
- **Google Blogger**: `그날의 온도` (`https://ondotrip.blogspot.com/`, Blog ID: `8940691281577533512`)
- **GitHub 저장소**: `kkubunge/Google_OndoTrip` (`main`) / 연동 스케줄러 `kkubunge/Slack_AutoBot` (`main`)
- **Cloudflare Worker**: `slack-aibot-gateway` (`https://slack-aibot-gateway.kkubunge.workers.dev`)
  - Cron `0 1 * * *` (매일 10:00 KST, OndoTrip 5건 자동 임시저장)
  - Cron `30 10 * * *` (매일 19:30 KST, 실행 누락·지연·실패 워치독)

## 4. 미완성 / 알려진 한계 / 운영 참고사항
- **자동화된 단위 테스트(`tests/`) 부재**: pytest 스위트 미구축(수동 `--status`/`--preview-only`/`--auth-only` 검증).
- **`category_widget.html` 동기화 여부**: 90줄에 과거 `"그날의 쉼터"` 항목이 남아 있음(기존 10건 탐색용 유지 vs 제거 정책 확정 필요).
- **임시저장(`is_draft: true`) 147건 누적**: `blogger_client.py`에 `patch_post()`는 있으나 CLI 일괄 공개/라벨 수정 명령은 미노출.
- **`BloggerClient.insert_post()` 재시도 로직 없음**: 일시적 5xx/네트워크 오류 시 해당 회차 실패 처리.
- **`config.py` `GEMINI_MODEL` 기본값 차이**: `config.py`(`gemini-3.8-flash`) vs `.env.example`/`daily_post.yml`(`gemini-3.1-flash-lite`).
- **2026-11-25 Run `#3` 공개 발행 5건 유지 중**: 자동 실행 Draft 전환 이전에 발행된 글(`2572025295207896925`, `5603696215517554268`, `7267175956385845421`, `175180189798249901`, `2422753354406110714`)은 임의로 내리지 않고 유지 중(필요 시 `posts().revert()`로 Draft 전환 가능).
- **2026-12-18 일일 커밋 부재 관찰**: `posted_history.json` 기준 `2026-12-14`~`17`, `19`~`21`은 각 5건씩 기록되었으나 `2026-12-18`은 0건. 필요 시 GitHub Actions 실행 로그 및 `Slack_AutoBot` 19:30 KST 워치독 알림 이력 점검 권장.
- **로컬 PC `git`/`gh` CLI 미설치**: 원격 저장소 동기화는 GitHub Git Data API(`GoogleAI_PJT\token.txt` PAT, 출력 금지) 사용 필요.

## 5. 테스트 검증 방법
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
- **기대 출력**: `--status`는 총 **161개**(장소 68 / 미식 68 / 여정 15 / 쉼터 10, 마지막 여정 이후 `8 / 10`개, 다음 여정까지 2개 남음) 출력, `--preview-only`는 `output/<content_id>_<장소명>.html` 생성.
- **클라우드 점검**: GitHub Actions `OndoTrip Daily Auto Post` 수동 실행 시 `status_only: true` 또는 `preview_only: true`, `count: "1"`로 실행.
- **문서·보안 점검**: 수정 후 `docs/handoff/*.md`, `README.md`, `AGENTS.md` 대상 시크릿 패턴(`ghp_`, `AIza`, `xoxb-`, `xapp-`, `AQ.`, 개인 DM ID 등) 미노출 스캔 수행.

## 6. 다음 개발 시작점 (Next Steps)
1. `tests/` pytest 단위 테스트 신설 (`is_excluded_content`, `get_category_stats`/`choose_next_auto_category`, `PhotoGalleryClient._matches_location`, `writer._extract_json_block`/`_generate_fallback_copy`/`_parse_valid_korea_coords`).
2. `category_widget.html`의 `"그날의 쉼터"` 유지/제거 정책 확정 및 `config.py` `GEMINI_MODEL` 기본값 통일.
3. `BloggerClient.insert_post()`에 지수 백오프 재시도 추가 및 필요 시 Draft 일괄 공개/정리 CLI 옵션 검토.
4. `2026-12-18` 누락 원인(Actions 로그/워치독 동작) 확인.
