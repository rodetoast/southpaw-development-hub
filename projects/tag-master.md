# Aseprite Tag Tools

2026-12-02 사용자 확정 개발 표시명. 이전 AsepriteTagMaster와 같은 제품이며 app_id
`tag-master`, 실행 파일 `AsepriteTagMaster.exe`, 저장소와 사용자 데이터/업데이트 계약은 유지합니다.
Rod18은 확정 표시명과 아이콘, 표준 릴리스 노트를 사용합니다.

애니메이터가 Aseprite 태그 이름과 속성을 규칙에 맞춰 일괄 검수·수정합니다.

- **구현 범위** 파일 일괄 불러오기, 규칙·사전 기반 검수, 변경 미리보기와 개별 적용 선택. 개발 소스는 용량 제한 없는 자동 개수/직접 태그 경계 분할과 원본·출력 검증, 원본 옆/고정 폴더 백업을 포함합니다.
- **운영 버전** [0.5.0 / Rod18](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000018) · `0.5.0-rc4-e2a5608`
- **개발 상태** 소스 표시 버전은 0.4.0이나 운영 EXE와 다릅니다. [UI 개발 브랜치](https://github.com/rodetoast/toasty/tree/codex/tagmaster-ui-refresh-20261201)의 [확정 제품명·아이콘 구현8c8c85a](https://github.com/rodetoast/toasty/commit/8c8c85ab80359cd5f472e7eea0ba05c9ecb87db9), [검증·갤러리12c3f27](https://github.com/rodetoast/toasty/commit/12c3f27413953b2bf4e84a9b81d947fd49e4daaf)를 반영했습니다. 원본 dirty 소스와 기존 운영본은 보존했고 후속 EXE/ZIP은 만들지 않았습니다.
- **다음 단계** GPT 이미지 검토, 독립 Windows 물리 입력·네이티브 창 시각/DPI, 큰 실제 리소스 성능 및 네트워크/실제 ACL 백업 확인. 의심 사전 단어/AttackEnd 표기/Loop 인식 확대는 사용자 결정 대기입니다. 새 버전·빌드·운영 배포는 별도 승인입니다.
- **1차 UI 이력 (2026-12-01)** 공통 테마, 파일 중심 작업 공간·치환 예시, 읽기 전용 리포트·선택 동기화, 사전 검색과 사용자 영구 오타 규칙, 제안 단어 등록·이번 검수 무시, 분할 프레임 막대, 소개·설정。신규13/GUI23/엔진52 및 기존 회귀, 실제 Aseprite 임시 복사본 분할·저장·백업 통과.
- **2차 완성도 (2026-12-01)** Pretendard/OFL 내장·spec 계약, 선형 아이콘·체크/부분선/비활성 표식, 파일명+경로, 실제 Repeat/리포트 제안 버튼, 사전 필터/보호, 출력별 계획표, 그래픽 소개, 세션·경로·요청 세대별 실행 상태. 신규11/GUI23의 Qt100~200%, UI13/안정성 및 실제 Aseprite1.3.18.6 --version·임시 설정 저장 후 메인 반영 통과. 교정·분할 엔진 및 1차 호스트 저장 검증은 재사용(재실행 아님). app_id/제품명·제품 아이콘/버전/설정·사전/백업/10MB/런처 계약 유지.
- **사용자 피드백 (2026-12-02, 8b8b808 승인)** 기존 10MB 정책을 폐지했습니다(위 2차 기록은 당시 이력). 자동 N은 프레임 수를 근사 분배하되 파일별 동일 요청/원본 순서를 유지하며 태그 부족은 실패합니다. 직접 경계는 임의 변경하지 않습니다. 고정 백업은 원본별 매핑/배타 생성/SHA 검증을 거치며 실패하면 Lua 저장하지 않고 대체 위치로 몰래 저장하지 않습니다. 태그 단어 바꾸기, 정확한 규칙 도움말·소개, 설정 중복 제거, DWM 표준 다크 캡션을 구현했습니다. 사전·교정 정책 자체는 변경하지 않았습니다.
- **검증** 변경 엔진52/GUI23/UI13/polish11·신규10/안정성/문법 검사 통과. 신규10·GUI23은 Qt200%에서도 통과. 실제 임시 복사본 자동3개·직접4개 분할, 고정 백업 동명 원본 분리·태그/Repeat 저장 검증, 원본 SHA 불변 확인. Windows Qt 창9종 DWM 다크 속성 조회 성공(수동 시각 검수 아님). 큰 단일 태그 출력은 mock이며 실제 큰 파일 저장 성공으로 주장하지 않습니다.
- **시각 자료** [최신 실제 Qt 갤러리](https://github.com/rodetoast/toasty/blob/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/README.md) · [개수 분할](https://raw.githubusercontent.com/rodetoast/toasty/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/100/split-auto.png) · [저장 확인](https://raw.githubusercontent.com/rodetoast/toasty/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/ui-reviews/user-feedback-20261202/100/save-confirmation.png) · [결정·규칙 감사](https://github.com/rodetoast/toasty/blob/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/USER_FEEDBACK_IMPLEMENTATION.md). 합성 캡처/실제 복사본/네이티브 속성 검증을 구분합니다. 운영 EXE 검증은 아닙니다.
- **확인일** 2026-12-02

## 확정 제품명·아이콘 및 최종 UX

사용자 편집 최종 PNG를 바이트/투명도 그대로 보관하고 ICO9해상도·런처용256px PNG로
변환했습니다. 앱/다이얼로그·표준 Windows 아이콘과 향후 EXE spec을 연결했습니다. 직접 모드
개수 입력 숨김, 간결한 설정, 저장 확인의 집계·위치·원본 보호 구분, 예시 소개/도움말 및 접는
기술 상세를 개선했습니다. 사전/교정/분할 엔진/백업 정책은 변경하지 않았습니다.

관련64개와 신규 설정 검사 포함8개100/200%·기존 안정성/오타/문법 통과. Windows Qt 창9종
WM_GETICON 큰/작은 핸들·DWM dark 확인. 기존 실제 복사본 저장 검증 재사용. worktree 자체
venv 부재로 배치 환경 생성은 실패했으나 UI_TEST 공유 venv 의존성/main 검사는 통과했습니다.
새 EXE/Explorer 캐시/실제 작업표시줄 시각·런처 적용은 향후 승인 빌드 검증 범위입니다.

[최신 실제 Qt 갤러리](https://github.com/rodetoast/toasty/blob/12c3f27413953b2bf4e84a9b81d947fd49e4daaf/docs/ui-reviews/product-identity-20261202/README.md) ·
[자연 크기 아이콘](https://raw.githubusercontent.com/rodetoast/toasty/12c3f27413953b2bf4e84a9b81d947fd49e4daaf/docs/ui-reviews/product-identity-20261202/icon-sizes.png) ·
[호환성·검증](https://github.com/rodetoast/toasty/blob/12c3f27413953b2bf4e84a9b81d947fd49e4daaf/docs/PRODUCT_IDENTITY_IMPLEMENTATION.md).

## 시각 도움말 후속 — 2026-12-02

추가 시안88667c7 승인 후 [구현7133619](https://github.com/rodetoast/toasty/commit/713361913f59857ffb5e7796c8a5df9b01d34843),
[최신 갤러리e82409c](https://github.com/rodetoast/toasty/blob/e82409c3940674a1f78481c29d71c590ff0ddafd/docs/ui-reviews/help-visual-20261202/README.md).
단일 텍스트 도움말을 독립 규칙 카드/전후 패널·화살표/선택 안내로 개선하고 기술 상세는 접어
보존했다. 좁은 창은 세로 비교/스크롤, 닫기는 고정. 소개는 기존 그래픽과 규칙별 목적을 제공한다.
관련13개·신규5개200% 및 문법 검사 통과. 시안의 로컬 HTML 브라우저 열기는 보안 정책으로
차단되어 실제 브라우저 렌더는 미확인이고, 원문 구조와 실제 Qt 캡처를 구분했다.
엔진/교정/백업·이미 완료한 설정/저장 확인/직접 분할은 변경하지 않았으며 전체 회귀는 반복하지
않았다. 버전/제품 빌드/운영 배포 변경 없음.

## Windows 실사용 후속 — 2026-12-02

[개발 소스 8aaaa69](https://github.com/rodetoast/toasty/commit/8aaaa69462b9a8b4de34d1e7d1bd6c0cb591f1e5) ·
[100/200% 실제 Qt 화면](https://github.com/rodetoast/toasty/blob/8aaaa69462b9a8b4de34d1e7d1bd6c0cb591f1e5/docs/ui-reviews/usability-cleanup-20261202/README.md).
환경 설정·사전, 이번 작업의 백업 선택, 빈 파일 목록, 정적 치환 예시, 검사값 기반 분할 진단,
간단한 소개와 주제별 도움말, 스크롤 여백을 개선했다. 고정 경로와 기존 설정 키는 보존하고
선택 모드만 워커에 전달한다. 분할 허용 범위나 교정·원본 보호 로직을 완화하지 않았다.
관련 117개, 200% 11개, 실제 임시 복사본 분할·고정 백업·저장 확인 통과. Windows 실창
제목·스크롤바 좌표·아이콘 핸들·소스 전용 Shell ID 검증. 이후 사용자가 소스 개발판 실사용과
작업표시줄 아이콘 정상 표시를 확인했다. 기존 app_id/EXE/버전/런처 운영은 그대로다.

## 중첩 태그 안전 분할 — 2026-12-02

[개발 소스 f21d9d2](https://github.com/rodetoast/toasty/commit/f21d9d2b3dfc438cd84f4fedf34d1074d6103142) ·
[실제 Qt 화면](https://github.com/rodetoast/toasty/blob/f21d9d2b3dfc438cd84f4fedf34d1074d6103142/docs/ui-reviews/nested-tag-split/README.md).
중첩/겹침은 한 묶음으로 보존하고 자동 최대 개수와 직접 경계에 동일 모델을 적용한다.
실제 Aseprite API41 합성 태그 순서/범위/속성 및 픽셀·레이어·Duration과 기존 일반 파일
복사본 검증, 관련118개 및 Qt200% 신규3개 통과. 출력 내부 순서를 호스트가 바꾸면
재열기 검증에서 전체 미공개한다. 기존 원본 보호·교정·백업·설치 계약 유지.
사용자의 작업표시줄 확인은 소스 개발판이며, 버전 변경·빌드·운영 배포 없음.

## 태그 검수 정확도 — 2026-12-02

[개발 소스 0d1facd](https://github.com/rodetoast/toasty/commit/0d1facdcbe3c4d95da045b0c8fe3527e51dc8c90) ·
[실제 Qt 화면](https://github.com/rodetoast/toasty/blob/0d1facdcbe3c4d95da045b0c8fe3527e51dc8c90/docs/ui-reviews/tag-review-accuracy/README.md).
기본 사전 확장 및 Backt/Mutantl 명시화, 사용자 JSON 호환, 숫자/언더바/복합어 보호,
애매한 표기의 이번 변경/유지/건너뛰기와 선택적 일괄 판단을 적용했다. 관련60개 및
200% 신규7개, 실제 Aseprite 합성 복사본 재열기·백업·픽셀 불변 검증 통과.
업무 원본과 전체 목록을 올리지 않았다. 중첩 분할 추가 수동 검증은 사용자 결정으로 보류;
분할/Loop/백업·런처 및 버전/배포는 유지.

## 검수 판단 UX와 컴팩트 메인 — 2026-12-02

[개발 소스 4216b4d](https://github.com/rodetoast/toasty/commit/4216b4d86754873c283ad4bacbc85737f8230cc8) ·
[실제 Qt 화면](https://github.com/rodetoast/toasty/blob/4216b4d86754873c283ad4bacbc85737f8230cc8/docs/ui-reviews/review-decision-ux/README.md).
행별 이름/스펠링 팝업 및 상단 미확인 안내, 변경/유지/제외·같은 미확인 후보 적용과 재판단.
미확인과 실제 저장을 분리하고, 선택 뒤 충돌·백업·저장 검증을 유지했다. Windows 소스판 논리
크기 메인440×760/리포트1200×800 및 새 다크 팝업 확인. 관련57개·200% 신규7개·실제
합성 복사본 백업/재열기 통과. 후보 생성·사전/분할 엔진 및 버전·런처·운영 배포 변경 없음.

## Windows 실사용 UI 후속 (2026-12-04)

[개발 소스 186269f](https://github.com/rodetoast/toasty/commit/186269f2d6cd3f2b3f064bdedfdfd7780a3193b6) ·
[실제 Qt 화면](https://github.com/rodetoast/toasty/blob/186269f2d6cd3f2b3f064bdedfdfd7780a3193b6/docs/ui-reviews/windows-ui-fixes-20261204/README.md).
440×340 도움말 목록과 같은 창에서 주제별 확장·복귀, 메인 단어 바꾸기 및 사전 오타 규칙
입력 글자 잘림 수정, 자동 분할 태그 목록 스크롤 및 안전 경계/출력 색상 표시.
관련 65개, Windows Qt와 오프스크린 200%에서 각각 신규 4개 통과.
엔진·사용자 데이터·버전·빌드·운영 배포 변경 없음.

## v0.5.0 로컬 배포 후보 (2026-12-04)

`0.5.0-rc1-f60b609`, [빌드 소스 `f60b609`](https://github.com/rodetoast/toasty/commit/f60b60943abaade36e6e3ee7fb725a6df52dfa23).
실제 Windows EXE로 합성 복사본 검수·판단·고정 폴더 백업·저장 후 재열기 및 기존 사전/설정 호환을 확인했습니다.
ZIP 압축·해시·필수 경로와 보존 대상 선정 통과. `tag-master`, `AsepriteTagMaster.exe`, onefile, 기존 보존 계약 유지.
[런처 표시명·아이콘·소개 및 인계](https://github.com/rodetoast/toasty/blob/e3b271b58a6147034e162fd1da5803e358b8eb0b/docs/releases/V0.5.0_LAUNCHER_HANDOFF.ko.md) ·
[직원용 한글 요약과 상세 릴리스 노트](https://github.com/rodetoast/toasty/blob/e3b271b58a6147034e162fd1da5803e358b8eb0b/docs/releases/V0.5.0_RELEASE_NOTES.ko.md).
독립 Windows 설치/업데이트·롤백 검증 대기. 운영 0.4.0 유지, 서명/카탈로그/정식 게시 없음.

## v0.5.0 RC2 독립 테스트 PC 인계 (2026-12-04)

`0.5.0-rc2-54ea6e2`, [빌드 커밋](https://github.com/rodetoast/toasty/commit/54ea6e25ead8fee1bde3bfd8482847fdb9b9df61).
파일·폴더 선택창의 22px 선형 탐색 아이콘/활성 대비/한국어/다크 캡션을 개선했습니다.
소스 관련 27개와 Windows Qt 기본/200% 각각 4개, 패키지 구성 및 인증 Draft 재다운로드 해시가 통과했습니다.
[합성 픽스처, 후보 해시, 시험절차 및 런처 자료](https://github.com/rodetoast/toasty/blob/7a0f57750e01a6c56258dab63d23bf9fe7696984/docs/releases/V0.5.0_RC2_HANDOFF.ko.md).
RC1 결과는 이력으로 보존합니다. RC2는 이후 별도 Windows PC에서 [핵심 기능·저장·백업 검증을 통과](https://github.com/rodetoast/southpaw-development-hub/issues/4)했습니다.

## v0.5.0 RC3 최종 후보 및 시험 인계 (2026-12-04)

`0.5.0-rc3-c2c873f`, [빌드 `c2c873f`](https://github.com/rodetoast/toasty/commit/c2c873fdce13a9c5772d05c651e47d37069310f2).
이슈 #4의 파일 창 한글 레이블·취소 안내·16×16 합성 파일 문서 및 Windows EXE 버전 속성을 개선했습니다.
관련 소스 14개, Windows Qt 150% 6개, PE/ZIP 검사 및 인증 Draft 재다운로드 검증 통과.
[RC3 독립 PC 및 런처 인계](https://github.com/rodetoast/toasty/blob/eb9ec292b1e6e44270febcd4f9ca5cd5282a4f80/docs/releases/V0.5.0_RC3_HANDOFF.ko.md) ·
[표준 사용자용 업데이트 내역](https://github.com/rodetoast/toasty/blob/c2c873fdce13a9c5772d05c651e47d37069310f2/docs/release-notes/0.5.0.md).
RC3는 [독립 실기동에서 두 레이블 외에 통과](https://github.com/rodetoast/southpaw-development-hub/issues/4#issuecomment-7403095023)했습니다. RC1·RC2와 운영 0.4.0은 보존합니다.

## v0.5.0 RC4 파일 선택창 한글화 (2026-12-04)

`0.5.0-rc4-e2a5608`, [빌드 `e2a5608`](https://github.com/rodetoast/toasty/commit/e2a5608b9aa315d1899d8292294381e21acbf92a).
Qt `LanguageChange` 뒤 두 레이블만 초기화되는 문제를 네 진입점에서 재현했고, 명시적인 대화상자 레이블 설정으로 바꿨습니다.
관련 소스 14개·Windows Qt 150% 6개·패키지 및 인증 Draft 재다운로드 검증을 통과했습니다.
[RC4 및 독립 Windows 재검증 인계](https://github.com/rodetoast/toasty/blob/f75f12ec10c7e686954d1559b75dedb0d0027faa/docs/releases/V0.5.0_RC4_HANDOFF.ko.md).
RC4 독립 Windows 실기동과 네 선택창 한글 표기 재확인 통과, 이슈 #4 종료. [독립 검증](https://github.com/rodetoast/southpaw-development-hub/issues/4#issuecomment-7403819988) · [Rod18 배포 전 검증](https://github.com/rodetoast/creative-group-launcher/blob/codex/workspace-refinement-20261125/docs/UPDATE_DIALOG_0.2.4.ko.md#rod18-통합-후보-확정). 런처 격리 갱신·RC4 실행·사전/설정/로그 보존을 확인했습니다. 원본 RC4를 Rod18에 게시하고 공개 자산·서명을 확인했습니다. [배포 기록](https://github.com/rodetoast/creative-group-launcher/blob/codex/workspace-refinement-20261125/docs/UPDATE_DIALOG_0.2.4.ko.md#rod18-정식-배포).

[상세 개발 현황](https://github.com/rodetoast/toasty/blob/f75f12ec10c7e686954d1559b75dedb0d0027faa/docs/PROJECT_STATUS.md) · [소스 저장소](https://github.com/rodetoast/toasty) · [프로젝트 목록](../docs/PROJECTS.md)
