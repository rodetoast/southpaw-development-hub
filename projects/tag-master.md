# AsepriteTagMaster

애니메이터가 Aseprite 태그 이름과 속성을 규칙에 맞춰 일괄 검수·수정합니다.

- **구현 범위** 파일 일괄 불러오기, 규칙·사전 기반 검수, 변경 미리보기와 개별 적용 선택. 개발 소스에는 10MB 자동/직접 분할과 원본·출력 검증 포함.
- **운영 버전** 0.4.0
- **개발 상태** 소스 표시 버전은 0.4.0이나 운영 EXE와 다릅니다. [UI 개발 브랜치](https://github.com/rodetoast/toasty/tree/codex/tagmaster-ui-refresh-20261201)의 [구현 3c7be75](https://github.com/rodetoast/toasty/commit/3c7be759e6ab29d2a222c52af906cf51810ae9a3) 및 [검토 기록 418c933](https://github.com/rodetoast/toasty/commit/418c9334d10b313a062cd1ac9dfee0fbc1f1fdfb)을 반영했습니다. 원본 dirty 소스와 기존 운영본은 보존했고 후속 EXE/ZIP은 만들지 않았습니다.
- **다음 단계** GPT 이미지 검토, 독립 Windows 물리 입력·네이티브 창/DPI 및 실제 >10MB 샘플 확인. 새 버전·빌드·운영 배포는 별도 승인입니다.
- **UI/UX 구현 (2026-12-01)** 공통 테마, 파일 중심 작업 공간·치환 예시, 읽기 전용 리포트·선택 동기화, 사전 검색과 사용자 영구 오타 규칙, 제안 단어 등록·이번 검수 무시, 분할 프레임 막대, 소개·설정. 기존 app_id/제품명·아이콘/설정·사전 형식/백업/10MB 엔진 유지. 신규13/GUI23/엔진52 및 기존 회귀, 실제 Aseprite 임시 복사본 분할·저장·백업 통과. Qt offscreen 100~200% 검사이며 물리 DPI·EXE 검증은 아닙니다.
- **시각 자료** [실제 Qt 구현 갤러리](https://github.com/rodetoast/toasty/blob/418c9334d10b313a062cd1ac9dfee0fbc1f1fdfb/docs/ui-reviews/southpaw-refresh/README.md) · [작업 화면 원본](https://raw.githubusercontent.com/rodetoast/toasty/418c9334d10b313a062cd1ac9dfee0fbc1f1fdfb/docs/ui-reviews/southpaw-refresh/100/workspace.png) · [리포트 원본](https://raw.githubusercontent.com/rodetoast/toasty/418c9334d10b313a062cd1ac9dfee0fbc1f1fdfb/docs/ui-reviews/southpaw-refresh/100/report.png). 합성 데이터로 촬영한 구현 화면이며 HTML 시안과 운영 제품 근거를 구분합니다.
- **확인일** 2026-12-01

[상세 개발 현황](https://github.com/rodetoast/toasty/blob/codex/tagmaster-ui-refresh-20261201/docs/PROJECT_STATUS.md) · [소스 저장소](https://github.com/rodetoast/toasty) · [프로젝트 목록](../docs/PROJECTS.md)
