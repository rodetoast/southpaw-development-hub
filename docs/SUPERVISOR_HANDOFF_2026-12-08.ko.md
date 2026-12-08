# Southpaw Games 관리감독 대화 인계

2026-12-08 KST · 범위: 공통 개발 관리와 Southpaw Tools Launcher. 기준 허브는 인계 전 `92664795aaae55e18fc3e305521f7496784e6cf9`입니다. 이후 변경은 이 인계와 상태·참조 문서 갱신입니다.

## 새 대화에 넣을 자료

이 인계서와 [통합 참조 파일](../SOUTHPAW_AI_CONTEXT.md)을 함께 전달하세요. GitHub 접근이 가능하면 [AI 시작 안내](AI_START_HERE.md)에서 실제 원문과 원격 상태를 확인합니다. 프로그램을 번호로 호출하면 [프로그램 관리 번호](PROJECTS.md#개발-관리-번호)를 따릅니다. 런처는 번호 없이 종합 관리감독을 맡습니다.

- [공통 개발 지침](DEVELOPMENT_RULES.md) · [유지하는 결정](DECISIONS.md) · [협업과 이슈](COLLABORATION.md)
- [Southpaw Design System](design-system/README.md) · [화면·설계 기록](design-system/REFERENCES.md)
- [진단 및 자동화 검증](DIAGNOSTICS_GUIDE.md) · [독립 검증과 역할 분담](DEVELOPMENT_RULES.md#개발-환경과-독립-검증) · [시각 자료 공유](DEVELOPMENT_RULES.md#디자인-시안과-구현-검토-자료)
- [배포 승인 절차](RELEASE_GUIDE.md) · [공통 릴리스 노트](RELEASE_NOTES_GUIDE.md)

이 인계는 기존 규칙을 참조합니다. 제품 변경, 빌드, 배포, 직원 환경 확인은 이번 작업 범위에 포함되지 않았습니다.

## 직접 확인한 운영 기준

2026-12-08 실제 원격 Latest는 [Rod18](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000018) (저장소 ID `1462539740`, Release ID `468797389`, 순번 18), [Toast9](https://github.com/toast-source/creative-group-releases/releases/tag/production-catalog-000009) (ID `1447701732`, Release ID `452305050`, 순번 9), [시험11](https://github.com/rodetoast/creative-group-trial-releases/releases/tag/trial-catalog-000011) (Release ID `448334904`)입니다. Rod18·Toast9은 이미 보존한 자산 전체의 크기·SHA-256을 원격 메타데이터와 대조하고 Ed25519 서명을 확인했습니다. 시험11은 원격 Latest 메타데이터로 확인했습니다.

- Rod 운영 런처는 **GUI 0.2.4 / Bootstrap v4**입니다. Rod18 관리형 ZIP의 v4 교체 명세에서 진입 EXE SHA-256 `66671ec5d219a7f1a781cba8c300551875f267ce525cf41cacc9e1bd9b17aba6`을 확인했습니다. [Rod18 자산과 검증](https://github.com/rodetoast/creative-group-launcher/blob/131ab6c44f42c80f8d6a8c564b3e2916fcca56ff/docs/UPDATE_DIALOG_0.2.4.ko.md#rod18-정식-배포)
- 공개 Setup 태그·자산 메타데이터는 [Rod 0.1.6.0](https://github.com/rodetoast/creative-group-releases/releases/tag/employee-setup-0.1.6.0) 및 [Toast 0.1.4.1](https://github.com/toast-source/creative-group-releases/releases/tag/employee-setup-0.1.4.1)입니다. 기존 배포 기록에서 Toast Bridge 0.1.6의 Rod 전환 경로와 Rod17·Toast9 정책의 Rod18 조회·수락, 순번 하향 차단을 확인했습니다. 직원별 적용이나 설치 PC 상태는 확인하지 않았습니다.
- 런처의 작업 기준은 [개발 브랜치](https://github.com/rodetoast/creative-group-launcher/tree/codex/workspace-refinement-20261125)입니다. 현재 인계 기준 HEAD는 상태 문서 커밋 `5115507c62b70ff6328052c88bd2e04b147a964d`입니다. Rod18 배포 기록은 `131ab6c44f42c80f8d6a8c564b3e2916fcca56ff`입니다. 0.2.4 구현은 `01e8bbd0057f2d6a3b6e33f3f90916fb876c16f6`입니다. 기본 `main`의 보존 체크포인트와 개발 브랜치를 구분합니다.

## 전체 프로그램 스냅샷

운영 버전은 위 Rod18 카탈로그, 소스 기준은 실제 GitHub ref, 기능과 검증은 기존 보고서에 근거합니다. 확인된 상세 문서는 [프로그램 목록](PROJECTS.md)에서 엽니다.

| 대상 | Rod18 운영 | 확인한 개발 기준 및 다음 상태 |
| --- | --- | --- |
| Southpaw Tools Launcher | 0.2.4 | `131ab6c` 배포 기록, `01e8bbd` 구현. QML 갱신·복구 증거를 재사용합니다. 이슈 #5·#6은 다음 주기입니다. |
| (1) Photoshop ↔ Aseprite | 0.3.7 | `33bca3f` 배포 상태, 운영 원본 RC3 빌드 `ac0d5d9`. 격리 Windows 설치·복구 기록이 있습니다. 이름 변경 후 명시적으로 바로가기를 다시 만들면 추가 링크가 생길 수 있습니다. |
| (2) Pivot Fixer | 0.3.3 | `9a862b1` UX04 구현·검증, `3c5bba7` UX05 승인 설계. 기존 CLI·Qt 검증 기록이 있으며 실제 Windows 제목 표시줄·물리 드롭·DPI·실사용 저장과 최종 패키지 검증은 남아 있습니다. |
| (3) Aseprite Tag Tools | 0.5.0 | `9f9aa48` 배포 상태, 운영 원본 RC4 빌드 `e2a5608`. 독립 Windows 통과, #4 종료. 런처 0.2.3·0.2.4 경로의 데이터 보존은 격리 검증 기록에 있습니다. |
| (4) Ase Viewer | 0.5.8.4 | `1e5de2b`. 0.5.8.5 Viewport Quick Inspector 개발 이력. 후속 빌드와 실제 Aseprite 연동은 확인이 남아 있습니다. |
| (5) TileNamer | 0.1.6 RC3 | `26819e0`. 현재 RC3 운영. 후속 배포 시 내부 규칙 데이터와 Windows/Aseprite 연동을 해당 프로젝트에서 확인합니다. |
| (6) Pixel Effect Maker | 카탈로그 미등록 | `afcb17c`, 0.0.25 Early Preview. 등록된 app_id나 독립 배포는 확인되지 않았습니다. 편입 여부는 식별자·후보 확정 이후 검토합니다. |
| (7) Pixel Motion Studio | 카탈로그 미등록 | 0.1.0 alpha 및 0.5.0 내부 마일스톤은 보존된 로컬 보고서 기준입니다. 이번 확인에서 최신 로컬 HEAD, 공개 원격 또는 운영 배포를 확인하지 못했습니다. |

## 다음 대화에서 이어갈 일

1. **(2) Pivot Fixer UX05**. [승인 설계](https://github.com/rodetoast/Pivot-Fixer/blob/3c5bba7da767cb41a5b00abf38ad10b2ee023f13/docs/design-references/ux-finishing-05/README.md)와 [UX04 검증](https://github.com/rodetoast/Pivot-Fixer/blob/9a862b1d134503fc0d2bd61f795e7106b3170447/docs/ui-reviews/real-use-04/README.md)을 함께 엽니다. 확인한 UX05 커밋에는 설계 자료가 있습니다. 구현·검증 결과는 확인되지 않았습니다. 제품명·아이콘은 별도 사용자 결정, 패키징·독립 Windows 배포 검증·정식 배포는 별도 승인 범위입니다.
2. **런처 다음 개발 주기**. [#5 설치 완료 안내의 실행 버튼](https://github.com/rodetoast/southpaw-development-hub/issues/5)은 업데이트 전용 실행 필드가 숨겨져 발생하는 소스상 원인이 기록됐습니다. [#6 바탕화면 링크 미표시](https://github.com/rodetoast/southpaw-development-hub/issues/6)는 생성·기존 링크 안내가 나온 사용자 보고가 있으나 실제 원인은 미확정입니다. DesktopDirectory·Explorer의 폴더·기존 링크 경로/대상/인자를 읽기 전용으로 대조하는 것이 다음 진단입니다. 사용자 결정에 따라 두 건을 함께 처리할 다음 주기까지 Rod18을 유지합니다.
3. **추가 운영 변경은 별도 승인**. 확인한 공개 이슈에서 다음 운영 배포 승인은 확인되지 않았습니다. 알려진 런처 제약은 과거 Bootstrap WinError 5 원인 미확정, Windows 설치 목록 비노출, 직원별 설치 및 작업 표시줄 그룹화 미확인입니다.

이전 GPT 대화에만 남은 결정, 진행 중인 비공개 작업, 이번에 읽지 못한 직원 PC 상태는 이 인계에서 미확인입니다. 문서와 실제 원격 상태가 바뀌면 확인한 최신 소스·서명 자산과 이슈를 우선합니다.
