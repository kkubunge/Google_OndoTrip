# Google_OndoTrip 에이전트 개발 규칙

## 1. 작업 전 필수 선독
코드 수정·기능 추가 전에 반드시 아래 인수인계 문서 4종을 먼저 읽고 설계 의도와 제약을 확인하세요.
- `docs/handoff/01_ARCHITECTURE.md` — 클라우드 파이프라인 구조, 디렉터리, 파일 매핑
- `docs/handoff/02_INTERFACE_SPEC.md` — TourAPI/Gemini/Blogger 명세, 스키마, 시크릿 참조표
- `docs/handoff/03_DECISIONS_AND_GOTCHAS.md` — ADR 및 **Do Not Touch** 제약
- `docs/handoff/04_HANDOFF_STATUS.md` — 실운영 누적 현황, 한계, 검증 방법 및 다음 작업

## 2. 핵심 Do Not Touch 제약
- **보안 정리 스텝 유지**: `daily_post.yml`의 `if: always()` `rm -f token.json` 및 `git add posted_history.json` 제한 유지.
- **일일 자동 실행 Draft 기본값 유지**: `daily_post.yml`과 외부 `Slack_AutoBot` (`cloud/worker/src/index.js`, `cloud/cloud_repos.yaml`) 모두 `publish: false` 기본값 유지.
- **Blogger 본문 인라인 스타일 & 비노출 정책**: 본문 HTML 내 `<style>` 태그 금지(100% 인라인 스타일), 해시태그 칩 및 `관광사진갤러리` 별도 표기 재도입 금지.
- **공공누리 제3유형(변경금지)**: 한국관광공사 사진 원본 URL 무크롭 삽입 및 푸터 통합 출처·촬영자 표기 유지.
- **`KorService2/searchKeyword2` v4.4 제약**: `contentTypeId` 쿼리 파라미터 전달 금지(클라이언트 필터링 유지).
- **제외 정책 & 지도 좌표·타일**: 행사(`15`)/숙박(`32`) 제외 유지, `_parse_valid_korea_coords()` 무효 좌표(`(0,0)` 등) 차단 유지, CARTO 유료/워터마크 타일 사용 금지(`Esri World_Topo_Map` + `tile.openstreetmap.de` 폴백 유지).
- **원격 커밋 선동기화**: 로컬 수동 발행·원격 커밋 전 `posted_history.json` 원격 최신본을 먼저 동기화할 것.

## 3. 작업 후 문서 현행화 및 Git 규칙
- 기능 변경·버그 수정 완료 후 `docs/handoff/` 문서도 함께 업데이트할 것.
- 문서 전용 커밋 및 이력 갱신 커밋에는 `[skip ci]`를 포함할 것.

## 4. 시크릿 보안 규칙
- `.env`, `client_secret_*.json`, `token.json` 및 `..\token.txt`의 실제 키/토큰 평문을 코드·문서·커밋에 절대 포함하지 말 것.
- 로컬 검증은 `--status` 및 `--preview-only`를 우선 사용할 것.

## 5. 엔지니어링 분석·다안 검토 및 검증 규칙 (Project Engineering & Verification Rules)
- **성급한 실행 금지 (Think & Verify First)**: 코드 수정 전 `docs/handoff/` 4종, 실제 소스코드, 설정 파일, 로그, Git 커밋 이력을 직접 확인해 팩트(Fact) 기반으로만 진행할 것(추측·가정 금지).
- **다각도 개발 방향 검토 (Multi-Option Analysis)**: 기능 구현·버그 수정 시 최소 2~3가지 접근 방식(아키텍처·알고리즘·구현 패턴)을 도출해 ① 장점·기대 효과, ② 단점·잠재 리스크(사이드 이펙트·성능·유지보수), ③ 예외 상황(Edge Case)·장애 대응력을 비교한 뒤, 가장 확실하고 안전한 최적안을 스스로 확정·구현하고 선택 근거를 명시할 것.
- **꼼꼼한 검증 및 자기 비판 (Self-Critique & Regression)**: 비판적 시각(Devil's Advocate)으로 경계값, 비정상 입력, 통신 지연/타임아웃, 메모리 누수, 동시성(Race Condition), 기존 모듈 회귀(Regression) 및 본 파일의 Do Not Touch 위반 여부를 반드시 점검할 것.
- **작업 완료 후 최종 체크리스트 보고**: 모든 개발·수정 작업 보고 마지막에 아래 체크리스트 검증 결과를 요약할 것:
  - [ ] 기존 로직과의 충돌 및 사이드 이펙트 여부 확인 완료
  - [ ] 주요 예외 상황(Edge Case)에 대한 방어 코드/처리 반영 완료
  - [ ] 대안 비교를 통한 최적의 구조 선택 근거 명시 완료
