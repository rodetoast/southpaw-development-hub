# 실제 구현 사례와 디자인 결정 기록

[자료실 시작](README.md) · [구성 요소 설계 예시](components.svg)

아래 링크는 각 제품의 고정 커밋에 보존된 실제 UI 캡처 또는 검토 문서다. 기존 공개 자료를 재사용하므로 동일 이미지를 복제하지 않는다. 실제 제품 위젯의 캡처와 설계 시안, 운영 EXE 검증은 서로 구분한다. 원본 이미지를 직접 열 수 있을 때만 시각 검토했다고 보고한다.

## 1. Southpaw Tools Launcher — 제품군의 기본 분위기

![런처 업데이트 팝업](https://raw.githubusercontent.com/rodetoast/creative-group-launcher/7153a2cc53c88637e8a85ab4eccc6b97d5b1d572/docs/ui-reviews/0.2.4/update-dark.png)

[실제 화면 갤러리](https://github.com/rodetoast/creative-group-launcher/blob/7153a2cc53c88637e8a85ab4eccc6b97d5b1d572/docs/ui-reviews/0.2.4/README.md) · [좁은 라이트 화면](https://github.com/rodetoast/creative-group-launcher/blob/7153a2cc53c88637e8a85ab4eccc6b97d5b1d572/docs/ui-reviews/0.2.4/update-light-narrow.png)

**계승:** 제품명/아이콘, 단순한 정보 위계, 기존 실행과 업데이트 구분, 하단 행동 고정, 기존 테마 유지. 설치 완료 실행 및 바로가기 문제는 [이슈 #5](https://github.com/rodetoast/southpaw-development-hub/issues/5), [이슈 #6](https://github.com/rodetoast/southpaw-development-hub/issues/6)에 보류되어 있으므로 모든 동작이 검증 완료된 모범으로 취급하지 않는다.

## 2. (1) Photoshop ↔ Aseprite — 작업 공간과 도움말

![PS2ASE 작업 공간](https://raw.githubusercontent.com/rodetoast/PS2ASE/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-copied.png)

[작업 공간 검토](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/README.md) · [첫 실행 소개 및 도움말](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/onboarding-guidance-followup/README.md) · [진단 화면](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-diagnostics.png)

**계승:** 공통 시각 토큰의 기준, 작업 이미지와 상태의 분리, 짧은 기능명, 필요한 설정과 진단만 열기, 실제 기능에 대응하는 시각 도움말.

## 3. (3) Aseprite Tag Tools — 파일 중심 작업, 목록과 판단

![Tag Tools 컴팩트 작업 공간](https://raw.githubusercontent.com/rodetoast/toasty/4216b4d86754873c283ad4bacbc85737f8230cc8/docs/ui-reviews/review-decision-ux/100/compact-workspace.png)

[검수 판단 UX](https://github.com/rodetoast/toasty/blob/4216b4d86754873c283ad4bacbc85737f8230cc8/docs/ui-reviews/review-decision-ux/README.md) · [검수 결과 화면](https://github.com/rodetoast/toasty/blob/4216b4d86754873c283ad4bacbc85737f8230cc8/docs/ui-reviews/review-decision-ux/100/review-resolved.png) · [실제 스타일 코드 (정식 후보)](https://github.com/rodetoast/toasty/blob/e2a5608b9aa315d1899d8292294381e21acbf92a/ui_theme.py)

**계승:** 조밀한 파일 목록, 읽기 전용 검수와 저장 분리, 미결/유지/변경/건너뜀 구분, 필요한 백업 정보, 단색 기능 아이콘, 작은 창에서의 가독성.

[사용자 피드백 개선 사례](https://github.com/rodetoast/toasty/blob/e2a5608b9aa315d1899d8292294381e21acbf92a/docs/ui-reviews/user-feedback-20261202/README.md) · [파일 분할 구간](https://github.com/rodetoast/toasty/blob/e2a5608b9aa315d1899d8292294381e21acbf92a/docs/ui-reviews/user-feedback-20261202/100/split-auto.png) · [Windows UI 보완](https://github.com/rodetoast/toasty/blob/e2a5608b9aa315d1899d8292294381e21acbf92a/docs/ui-reviews/windows-ui-fixes-20261204/README.md)

분할 구간용 청색 #435A83은 데이터 구분색이다. 개인 프로그램의 시그니처 하늘색을 공통 테마에 추가하는 근거가 아니다.

## 4. (2) Pivot Fixer — 미리보기 중심의 Qt 작업 공간

![Qt 초기 시제품 PNG 화면](https://raw.githubusercontent.com/rodetoast/Pivot-Fixer/455d681bf98620a054a1279db6aaea777548030e/docs/ui-reviews/qt-workspace/png-workspace.png)

[초기 시제품 검토](https://github.com/rodetoast/Pivot-Fixer/blob/455d681bf98620a054a1279db6aaea777548030e/docs/ui-reviews/qt-workspace/README.md) · [좁은 창 개선 과제](https://github.com/rodetoast/Pivot-Fixer/blob/455d681bf98620a054a1279db6aaea777548030e/docs/ui-reviews/qt-workspace/aseprite-workspace-narrow.png) · [후속 기능 이식 보고서](https://github.com/rodetoast/Pivot-Fixer/blob/517c09f7860039258d18aaed9be8ca0b00099fb0/docs/ui-reviews/qt-workspace-parity/README.md)

**계승:** 동일 배율 원본/결과 비교, 최근접 픽셀, 실제 엔진·작업 큐·진단 연결. 초기 시제품의 스크롤 아래 주요 옵션, 큰 이미지 탐색, 파일별 상태 및 보기/수정 레이어 구분은 개선 검토 사례이며 확정 완료 디자인이 아니다. 후속 보고서는 중앙 목록에서 연결된 개발 기록이며 이 자료실 작성 시 후속 이미지 픽셀까지 재검증하지 않았다.

## 5. 디자인 결정 기록

| 날짜 | 결정 / 경험 | 공통 적용 |
| --- | --- | --- |
| 2026-12-01 | 런처/PS2ASE의 네이비·보라색·Pretendard를 공통 기반으로 채택 | 기존 UI 가이드 토큰 |
| 2026-12-02~04 | Tag Tools의 컴팩트한 작업 화면, 검수 판단과 실제 저장 분리, 글자 잘림·좁은 창·도움말 개선 | 주요 조작과 결과를 가까이 두고 사용자 확인 범위를 명확히 |
| 2026-12-04 | 런처 업데이트 시 기존 버전 실행과 업데이트를 선택 | 실행/저장/업데이트의 실제 행동을 명시 |
| 2026-12-04 | 중첩 경계와 휠로 인한 의도치 않은 값 변경 지양 | 단일 경계, 닫힌 입력의 값 변경 방지, 필요한 스크롤 |
| 2026-12-04 | 개인용 하늘색을 회사 시그니처에서 분리 | 회사 공통 보조 강조색으로 추가하지 않음; 데이터 구분색은 별도 |
| 2026-12-04 | 디자인 자료실을 중앙 허브에 구성 | 새 UI 작업 때 이 자료실 및 관련 실제 화면을 확인 |

새 사례는 날짜, 관련 프로그램, 사용자 승인 여부, 결정 이유, 고정 커밋 링크, 실제 검증 범위를 기록한다. 개별 도구의 임시 시안을 공통 확정 규칙으로 승격하지 않는다.