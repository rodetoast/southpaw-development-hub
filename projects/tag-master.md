# AsepriteTagMaster

애니메이터가 Aseprite 태그 이름과 속성을 규칙에 맞춰 일괄 검수·수정합니다.

- **구현 범위** 파일 일괄 불러오기, 규칙·사전 기반 검수, 변경 미리보기와 개별 적용 선택. 개발 소스에는 10MB 자동/직접 분할과 원본·출력 검증 포함.
- **운영 버전** 0.4.0
- **개발 상태** 소스 표시 버전은 0.4.0이나 운영 EXE와 다릅니다. [UI 개발 브랜치](https://github.com/rodetoast/toasty/tree/codex/tagmaster-ui-refresh-20261201)의 2차 [구현8597d1b](https://github.com/rodetoast/toasty/commit/8597d1b259d9ba1896d722364fe1937ab1ac19cb), [검토 기록6de7264](https://github.com/rodetoast/toasty/commit/6de7264dd9505be34442c1369cd7f6496811c09d)를 반영했습니다. 원본 dirty 소스와 기존 운영본은 보존했고 후속 EXE/ZIP은 만들지 않았습니다.
- **다음 단계** GPT 이미지 검토, 독립 Windows 물리 입력·네이티브 창/DPI 및 실제 >10MB 샘플 확인. 새 버전·빌드·운영 배포는 별도 승인입니다.
- **1차 UI 이력 (2026-12-01)** 공통 테마, 파일 중심 작업 공간·치환 예시, 읽기 전용 리포트·선택 동기화, 사전 검색과 사용자 영구 오타 규칙, 제안 단어 등록·이번 검수 무시, 분할 프레임 막대, 소개·설정。신규13/GUI23/엔진52 및 기존 회귀, 실제 Aseprite 임시 복사본 분할·저장·백업 통과.
- **2차 완성도 (2026-12-01)** Pretendard/OFL 내장·spec 계약, 선형 아이콘·체크/부분선/비활성 표식, 파일명+경로, 실제 Repeat/리포트 제안 버튼, 사전 필터/보호, 출력별 계획표, 그래픽 소개, 세션·경로·요청 세대별 실행 상태. 신규11/GUI23의 Qt100~200%, UI13/안정성 및 실제 Aseprite1.3.18.6 --version·임시 설정 저장 후 메인 반영 통과. 교정·분할 엔진 및 1차 호스트 저장 검증은 재사용(재실행 아님). app_id/제품명·제품 아이콘/버전/설정·사전/백업/10MB/런처 계약 유지.
- **시각 자료** [2차 실제 Qt 갤러리](https://github.com/rodetoast/toasty/blob/6de7264dd9505be34442c1369cd7f6496811c09d/docs/ui-reviews/southpaw-polish/README.md) · [작업 화면](https://raw.githubusercontent.com/rodetoast/toasty/6de7264dd9505be34442c1369cd7f6496811c09d/docs/ui-reviews/southpaw-polish/100/workspace.png) · [리포트](https://raw.githubusercontent.com/rodetoast/toasty/6de7264dd9505be34442c1369cd7f6496811c09d/docs/ui-reviews/southpaw-polish/100/report.png) · [그래픽 소개](https://raw.githubusercontent.com/rodetoast/toasty/6de7264dd9505be34442c1369cd7f6496811c09d/docs/ui-reviews/southpaw-polish/100/introduction.png). 합성 자료와 실제 --version 화면을 구분하며 물리 Windows·운영 EXE 검증은 아닙니다.
- **확인일** 2026-12-01

[상세 개발 현황](https://github.com/rodetoast/toasty/blob/codex/tagmaster-ui-refresh-20261201/docs/PROJECT_STATUS.md) · [소스 저장소](https://github.com/rodetoast/toasty) · [프로젝트 목록](../docs/PROJECTS.md)
