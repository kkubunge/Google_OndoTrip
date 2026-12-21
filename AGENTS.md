# Google_OndoTrip 에이전트 개발 규칙

## 1. 작업 전 필수 선독
코드 수정·기능 추가 전에 반드시 아래 인수인계 문서 4종을 먼저 읽고 설계 의도와 제약을 확인하세요.
- `docs/handoff/01_ARCHITECTURE.md` — 클라우드 파이프라인 구조, 디렉터리, 파일 매핑
- `docs/handoff/02_INTERFACE_SPEC.md` — TourAPI/Gemini/Blogger 명세, 스키마, 시크릿 참조표
- `docs/handoff/03_DECISIONS_AND_GOTCHAS.md` — ADR 및 **Do Not Touch** 제약
- `docs/handoff/04_HANDOFF_STATUS.md` — 실운영 누적 현황, 한계, 검증 방법 및 다음 작업

## 2. 핵심 Do Not Touch 제약
- **보안 정리 스텝 유지**: `daily_post.yml`의 `if: always()` `rm -f token.json` 및 `git add posted_history.json` 제한 유지.
- **공공누리 제3유형(변경금지)**: 한국관광공사 사진 원본 URL 무크롭 삽입 및 출처 표기 유지.
- **`KorService2/searchKeyword2` v4.4 제약**: `contentTypeId` 쿼리 파라미터 전달 금지(클라이언트 필터링 유지).
- **제외 정책 & 지도 타일**: 행사(`15`)/숙박(`32`) 제외 유지, CARTO 유료/워터마크 타일 사용 금지.

## 3. 작업 후 문서 현행화 및 Git 규칙
- 기능 변경·버그 수정 완료 후 `docs/handoff/` 문서도 함께 업데이트할 것.
- 문서 전용 커밋 및 이력 갱신 커밋에는 `[skip ci]`를 포함할 것.

## 4. 시크릿 보안 규칙
- `.env`, `client_secret_*.json`, `token.json` 및 `..\token.txt`의 실제 키/토큰 평문을 코드·문서·커밋에 절대 포함하지 말 것.
- 로컬 검증은 `--status` 및 `--preview-only`를 우선 사용할 것.
