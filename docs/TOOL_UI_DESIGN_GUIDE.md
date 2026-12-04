# Southpaw Tool UI Design Guide

2026-12-01 · 공통 UI/UX 설계 참고 기준 · PS2ASE의 실제 개선 및 런처 스타일을 다른 도구로 확장하기 위한 자료.
최초 적용 대상: [(3) Aseprite TagMaster 인계](https://github.com/rodetoast/toasty/blob/3793350cd06874e7e79138cb9bc1ee8fc8ba33c3/docs/design-references/southpaw-ui-refresh/README.md). 이 가이드는 개별 프로그램의 기능 변경, 프레임워크 전환, 최종 디자인 확정 또는 운영 배포 승인이 아니다. 기존 [공통 개발 지침](DEVELOPMENT_RULES.md)과 [유지하는 개발 결정](DECISIONS.md)을 보완하는 시각·사용성 참고 문서다.

공통 디자인 철학, 상세 구성 요소, 실제 화면 예시 및 사용자 디자인 결정은 [Southpaw Design System 자료실](design-system/README.md)을 함께 참조합니다. 기존 토큰과 기능별 적용 기준은 이 문서에서 유지합니다.

## 1. 원본과 실제 화면

런처의 글꼴·시각 토큰을 PS2ASE에 적용하고, 작업 중심 레이아웃, 초기 설정, 맥락형 도움말, 오류와 안전 상태, 실제 파일 기반 실습을 개선했다. 기준은 운영 0.3.7의 제품 소스 [ac0d5d9](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/bridge_ui.py)이며, 아래 캡처는 그 소스에 보존된 개발 단계별 실제 Qt UI이다. 모든 이미지가 최종 운영 EXE 캡처인 것은 아니다.

![PS2ASE 실제 구현: 작업 공간, 상태, 편집 동작, 옵션, 두 방향 전송](https://raw.githubusercontent.com/rodetoast/PS2ASE/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-copied.png)

[런처 스타일 적용과 검증](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/README.md) · [설정](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-settings.png) · [진단](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-diagnostics.png) · [200% DPI 좁은 창](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/launcher-system/workspace-narrow-200.png).

![PS2ASE 첫 실행 소개 실제 구현: 시각적 설명과 진입 선택](https://raw.githubusercontent.com/rodetoast/PS2ASE/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/onboarding-guidance-followup/introduction.png)

[첫 실행 개선과 도움말](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/onboarding-guidance-followup/README.md) · [미리보기 크기 대응](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/docs/ui-reviews/onboarding-guidance-followup/preview-default.png) · [런처 원본 QML](https://github.com/rodetoast/creative-group-launcher/blob/8bb91efeeb0b67f948309eeb379cc7c37f245321/southpaw_tools/quick/Launcher.qml).

독립 검증 근거: [RC2 실제 EXE 화면·로그](https://github.com/rodetoast/southpaw-development-hub/blob/f475f5abf0b4322d8457dd726bb7d25b117c9db4/evidence/ps2ase/0.3.7-rc2-windows/README.md), [RC3 최종 확인](https://github.com/rodetoast/southpaw-development-hub/issues/3#issuecomment-7300983306). 이 근거는 PS2ASE의 검증 범위이며 다른 도구의 검증을 대신하지 않는다.

## 2. 공통 시각 언어

아래 값은 기준 PS2ASE 소스의 실제 토큰이다. 라이트 모드, 고대비 모드, OS 네이티브 요소가 이미 있는 프로그램의 계약을 파괴하지 않는다. 표·타임라인·캔버스 등 각 도구의 데이터 표현에는 역할별로 조정한다.

| 역할 | 값 | 사용 |
| --- | --- | --- |
| 창/캔버스 배경 | `#151822` | 기본 작업 배경 |
| 패널/입력 표면 | `#202432` | 카드, 그룹, 입력 |
| 구분선/패널 경계 | `#393E51` | 1 논리 px 수준 |
| 조작 가능한 경계 | `#50566E` | 중립 버튼/입력 |
| 본문 | `#F5F3FF` | 기본 텍스트 |
| 보조 | `#B7B9CB` | 설명, 경로, 메타데이터 |
| 비활성 | `#9296AC` / `#1B1E2B` | 글자/표면, 활성 상태와 구별 |
| 주요 동작 | `#7146BD` + 흰 글자 | 현재 단계의 주 실행 |
| 주요 hover / pressed | `#7B50C9` / `#6039A6` | 즉시 조작 피드백 |
| 선택 배경 / 테두리 | `#302743` / `#9F87E4` | 선택 탭, 모드, 행 등 |
| 포커스 | `#C5B6FF` | 키보드 포커스, 명확한 윤곽 |
| 성공 | `#253B36` / `#8ED4B4` | 검증 성공/완료, 실제 상태에만 사용 |
| 주의 | `#332A25` / `#FFD29B` | 경고, 미확인, 사용자 판단 |
| 실패 | 배경과 대비되는 적색 계열 | 공통 추가 권장: 실제 실패·파괴 위험만, 문구/아이콘 동반; PS2ASE의 확정 공통 적색 토큰이라고 주장하지 않음 |
| 상세 진단 배경 | `#191C2A` | 로그/콘솔 |
| 스크롤 | `#1B1E2B` / `#545A74` | 트랙/핸들, hover #9296AC |

- Pretendard Variable을 우선 사용하고 OFL 라이선스 및 리소스 포함 계약을 준수. [기존 라이선스](https://github.com/rodetoast/PS2ASE/blob/ac0d5d96c4f33859f18e191e3eef63cc280fd1f2/assets/fonts/Pretendard-OFL.txt). Segoe UI Variable/Segoe UI/Malgun Gothic/Yu Gothic UI 등 실제 설치 폰트 fallback. 폰트 누락 시 실행 실패 금지. 로그나 코드 값에 기존 고정폭 폰트 유지 가능.
- PS2ASE는 기본 13 논리 px, 섹션 15, 제목 18 수준, 카드 내부 5–8 px 간격, 6–8 px 모서리를 사용한다. 다른 도구는 콘텐츠에 따라 기본 13–14, 섹션 15–17, 제목 18–20, 외곽 12–16, 내부 8–12를 출발점으로 검토할 수 있다. 모든 화면에 픽셀 단위로 강제하지 않는다.
- 대표 조작에 단색 SVG/Qt 아이콘과 짧은 실제 기능명. 단순 이모지 의존을 줄이고 아이콘의 활성/비활성/포커스 구분. 공식 회사 심볼과 앱 제품 아이콘을 구별. 기존 EXE/Windows 아이콘/작업 표시줄 식별자 보존.
- 기본 실행만 보라색, 보조 버튼은 중립, 모드 선택은 보라색 윤곽/은은한 배경. 성공/경고/실패/진행/미확인을 서로 다른 문구와 상태로 표시. 색만으로 의미를 전달하지 않는다.
- 전역 Qt 팔레트와 역할 기반 QSS를 함께 관리. 각 다이얼로그·팝업·목록·테이블·체크박스·탭·툴팁·비활성/hover/pressed/focus를 동일하게 정리한다. 각 프로그램의 기존 UI 기술을 유지한다(PyQt6, PySide6, QML 등). 공통 코드 패키지 도입은 별도 판단; PS2ASE 소스를 무작정 복제하지 않는다. Windows 네이티브 다크 캡션은 지원 시 안전하게 적용, OS 네이티브 메뉴/대화상자 및 fallback 유지.

## 3. 이식할 UX 개선의 의미

| 개선 | PS2ASE에서 배운 이유 | 다른 도구에 적용 |
| --- | --- | --- |
| 작업 중심 계층 | 편집, 전송, 옵션, 진단을 역할별 구획 | 각 도구의 핵심 데이터·작업에 최대 공간; 설정·버전·로그가 주 화면을 압도하지 않음 |
| 기본과 보조 동작 | 상황에 맞는 다음 동작, 선택/불가 상태 | 가장 자주 수행하는 동작을 명확히; 클릭 가능 상태와 실행 조건 일치 |
| 실제 값 기반 미리보기 | 최근접 보간, 종횡비, 창 높이에 반응 | 픽셀 툴은 nearest-neighbor 유지; 표·타임라인 도구는 표/프리뷰에 적절한 공간, 긴 이름·복사·스크롤 보존 |
| 초회 소개/설정 분리 | 첫 화면에서 기능 이해 후 설정/바로 작업 선택 | 처음 쓰는 사람만 필요한 안내; 기존 설정 사용자는 재진입 강제하지 않음; 도움말에서 다시 열기 |
| 요청형 맥락 도움말 | 모드별 실제 결과 그림, F1/툴팁, 실제 승인 안내 | 사용자가 요청할 때 짧은 시각 예시; 실제 구현과 설명 일치; 자동 타이머나 팝업으로 작업을 방해하지 않음 |
| 실제 상태와 다음 행동 | 설치됨/설정됨/실행됨/결과 검증을 분리 | 파일·호스트·규칙·백업·작업 결과를 확인 범위대로 표시. 실패 시 원인/해결 버튼, 무조건 성공으로 표시하지 않음 |
| 안전한 적용 경계 | 실습과 일반 클립보드·미리보기 분리, 명시적 스크립트 설치 승인 | 읽기 전용 검수/계획과 실제 저장·삭제·설정 변경 구분; 확인·취소·백업, 데이터 보호 및 실습 격리 |
| 종료·재시작·오류 복구 | 파일 잠금/Unicode/클립보드 보호, 세션 종료와 정리 분리 | 작업 중 안전한 닫기/취소, 임시 정리 실패에 의해 핵심 UI가 멈추지 않도록 설계. 기존 데이터·설정 보존 |
| 크기·DPI·언어 | 긴 다국어 버튼과 좁은 창 대응 | 유연 레이아웃, 텍스트 줄바꿈, 스크롤, 최소/최대 크기, 100~200% 관련 DPI 및 실제 지원 언어 검증 |
| 오류/진단 | 기본은 간단한 상태, 필요 시 상세 진단 | 완료·부분 성공·실패 구별, 로그는 요청 시 확장; 상세 오류/로그 접근을 숨기지 않음 |

공통화하지 않을 것: PS2ASE의 Photoshop 연동, F4/F5, JSX/Trust 안내, 전송 모드, 클립보드, 4단계 설정을 다른 도구에 그대로 추가하는 것. 모든 프로그램에 Splash/첫 실행/가이드/새 언어를 무조건 넣는 것도 아니다. 실제 필요성과 기존 지원 범위에 맞게 선택한다.

## 4. 적용·검토 순서

1. 담당 GPT가 최신 소스, 제품의 실제 작업 흐름, 기존 사용 계약, 현재 화면과 문제를 확인하고 적용할 것/하지 않을 것을 판단한다. 참고 화면과 시안을 구분하며 사용자 제품 결정이 필요한 사항을 먼저 검토한다.
2. 공통 색/폰트/아이콘/상태·위계와 도구별 레이아웃의 근거를 `docs/design-references/`에 남긴다. 기존 기능 및 데이터 계약과 직접 관련 없는 리팩터링은 피한다.
3. Codex가 기존 기술 구조에 맞게 구현하고 영향받은 자동 테스트/실제 상태 및 전후 화면을 확인한다. 개발 PC는 CLI/소스 우선, 실제 GUI는 필요한 경우 테스트 PC. 동일 조건 기존 결과 재사용. 소스 검증과 배포 EXE 검증 구분.
4. 실제 구현 갤러리는 `docs/ui-reviews/`에 기준 커밋과 상태, 검증·미검증 범위 포함. 의미 있는 개발 변경은 PROJECT_STATUS와 허브에 기록. 운영 배포는 별도 승인.

## 5. 개별 도구 설계 인계

- [(3) Aseprite TagMaster: 담당 GPT용 인계 및 화면별 적용 제안](https://github.com/rodetoast/toasty/blob/3793350cd06874e7e79138cb9bc1ee8fc8ba33c3/docs/design-references/southpaw-ui-refresh/README.md) — 2026-12-01, 설계 참고 등록. 구현과 배포는 미진행.
