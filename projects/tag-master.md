# AsepriteTagMaster

애니메이터가 Aseprite 태그 이름과 속성을 규칙에 맞춰 일괄 검수·수정합니다.

- **구현 범위** 파일 일괄 불러오기, 규칙·사전 기반 검수, 변경 미리보기와 개별 적용 선택. 개발 소스는 용량 제한 없는 자동 개수/직접 태그 경계 분할과 원본·출력 검증, 원본 옆/고정 폴더 백업을 포함합니다.
- **운영 버전** 0.4.0
- **개발 상태** 소스 표시 버전은 0.4.0이나 운영 EXE와 다릅니다. [UI 개발 브랜치](https://github.com/rodetoast/toasty/tree/codex/tagmaster-ui-refresh-20261201)의 [피드백 구현7a61ed2](https://github.com/rodetoast/toasty/commit/7a61ed2fb4c770a94f42c2246b1dfb0715b281d8), [검증·갤러리fd2cf88](https://github.com/rodetoast/toasty/commit/fd2cf886605e26bd50a6c70b9c19be28015416c8)를 반영했습니다. 원본 dirty 소스와 기존 운영본은 보존했고 후속 EXE/ZIP은 만들지 않았습니다.
- **다음 단계** GPT 이미지 검토, 독립 Windows 물리 입력·네이티브 창 시각/DPI, 큰 실제 리소스 성능 및 네트워크/실제 ACL 백업 확인. 의심 사전 단어/AttackEnd 표기/Loop 인식 확대는 사용자 결정 대기입니다. 새 버전·빌드·운영 배포는 별도 승인입니다.
- **1차 UI 이력 (2026-12-01)** 공통 테마, 파일 중심 작업 공간·치환 예시, 읽기 전용 리포트·선택 동기화, 사전 검색과 사용자 영구 오타 규칙, 제안 단어 등록·이번 검수 무시, 분할 프레임 막대, 소개·설정。신규13/GUI23/엔진52 및 기존 회귀, 실제 Aseprite 임시 복사본 분할·저장·백업 통과.
- **2차 완성도 (2026-12-01)** Pretendard/OFL 내장·spec 계약, 선형 아이콘·체크/부분선/비활성 표식, 파일명+경로, 실제 Repeat/리포트 제안 버튼, 사전 필터/보호, 출력별 계획표, 그래픽 소개, 세션·경로·요청 세대별 실행 상태. 신규11/GUI23의 Qt100~200%, UI13/안정성 및 실제 Aseprite1.3.18.6 --version·임시 설정 저장 후 메인 반영 통과. 교정·분할 엔진 및 1차 호스트 저장 검증은 재사용(재실행 아님). app_id/제품명·제품 아이콘/버전/설정·사전/백업/10MB/런처 계약 유지.
- **사용자 피드백 (2026-12-02, 8b8b808 승인)** 기존 10MB 정책을 폐지했습니다(위 2차 기록은 당시 이력). 자동 N은 프레임 수를 근사 분배하되 파일별 동일 요청/원본 순서를 유지하며 태그 부족은 실패합니다. 직접 경계는 임의 변경하지 않습니다. 고정 백업은 원본별 매핑/배타 생성/SHA 검증을 거치며 실패하면 Lua 저장하지 않고 대체 위치로 몰래 저장하지 않습니다. 태그 단어 바꾸기, 정확한 규칙 도움말·소개, 설정 중복 제거, DWM 표준 다크 캡션을 구현했습니다. 사전·교정 정책 자체는 변경하지 않았습니다.
- **검증** 변경 엔진52/GUI23/UI13/polish11·신규10/안정성/문법 검사 통과. 신규10·GUI23은 Qt200%에서도 통과. 실제 임시 복사본 자동3개·직접4개 분할, 고정 백업 동명 원본 분리·태그/Repeat 저장 검증, 원본 SHA 불변 확인. Windows Qt 창9종 DWM 다크 속성 조회 성공(수동 시각 검수 아님). 큰 단일 태그 출력은 mock이며 실제 큰 파일 저장 성공으로 주장하지 않습니다.
- **시각 자료** [최신 실제 Qt 갤러리](https://github.com/rodetoast/toasty/blob/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/README.md) · [개수 분할](https://raw.githubusercontent.com/rodetoast/toasty/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/100/split-auto.png) · [저장 확인](https://raw.githubusercontent.com/rodetoast/toasty/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/100/save-confirmation.png) · [결정·규칙 감사](https://github.com/rodetoast/toasty/blob/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/USER_FEEDBACK_IMPLEMENTATION.md). 합성 캡처/실제 복사본/네이티브 속성 검증을 구분합니다. 운영 EXE 검증은 아닙니다.
- **확인일** 2026-12-02

[상세 개발 현황](https://github.com/rodetoast/toasty/blob/codex/tagmaster-ui-refresh-20261201/docs/PROJECT_STATUS.md) · [소스 저장소](https://github.com/rodetoast/toasty) · [프로젝트 목록](../docs/PROJECTS.md)
