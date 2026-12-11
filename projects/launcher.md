# Southpaw 도구 런처

사내 직원이 제작 도구를 설치·실행·업데이트하는 통합 런처입니다.

- **구현 범위** 도구 5개 관리, 서명 카탈로그 검증, GUI·Bootstrap 관리형 교체와 복구, Toast → Rod 전환, 설정과 테마
- **Rod18 통합 배포** 런처 0.2.4와 (3) Aseprite Tag Tools 0.5.0을 공개했습니다. [공개 자산과 운영 검증](https://github.com/rodetoast/creative-group-launcher/blob/codex/workspace-refinement-20261125/docs/UPDATE_DIALOG_0.2.4.ko.md#rod18-정식-배포).
- **운영 버전** [0.2.5 / Bootstrap v4 / Rod Latest19](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000019). (2) Sprite Pivot 0.4.0을 함께 공개했습니다.
- **검증** Draft·공개 HTTPS의 8개 자산과 운영 서명, 순번, 기존 런처 관리형 업데이트 및 Toast9 Bridge의 공개 Rod19 다운로드·초기화를 확인했습니다. [공개 기록](https://github.com/rodetoast/creative-group-launcher/blob/e17c72d21dbb8b89a7537a73b1afb0191f35c703/docs/SPRITE_PIVOT_ROD19.ko.md#rod19-정식-배포).
- **0.2.6 개발** [#5·#6 구현 및 격리 검증](https://github.com/rodetoast/creative-group-launcher/blob/20541321560b725748a2ace898909aaa1f4c36ec/docs/LAUNCHER_0.2.6_SHORTCUTS.ko.md). 설치 직후 안내 실행, 관리 바로가기 생성·갱신·제거 및 실제 링크를 통한 Sprite Pivot 기동을 확인했습니다. 실제 바탕화면 자동 표시는 미확인입니다. [#8 카드 아이콘 설계](https://github.com/rodetoast/creative-group-launcher/blob/20541321560b725748a2ace898909aaa1f4c36ec/docs/CARD_ICON_CHANNEL.ko.md)는 [STL V3 조건부 구현 승인](https://github.com/rodetoast/southpaw-development-hub/issues/8#issuecomment-7610184169)에 따라 별도 서명 아이콘 문서 방식으로 구현한다. 운영 상태는 Rod19 / 0.2.5입니다.
- **시각 검토 자료** 공식 회사 심볼은 헤더에 적용하고 기존 제품 아이콘은 제목 표시줄에 유지했습니다. [0.2.2 헤더 변경 전후 갤러리](https://github.com/rodetoast/creative-group-launcher/blob/8bb91efeeb0b67f948309eeb379cc7c37f245321/docs/ui-reviews/header-branding/README.md) · [변경 후 다크 100% 대표 PNG](https://raw.githubusercontent.com/rodetoast/creative-group-launcher/8bb91efeeb0b67f948309eeb379cc7c37f245321/docs/ui-reviews/header-branding/after-dark-100.png)
- **작업 공간 검토** [Windows 갤러리](https://github.com/rodetoast/creative-group-launcher/blob/89b3b28f5c20f0834a97aa2781156da310bb8c91/docs/ui-reviews/workspace-refinement-20261125/README.md) · [실행 중 도구 상세 PNG](https://raw.githubusercontent.com/rodetoast/creative-group-launcher/89b3b28f5c20f0834a97aa2781156da310bb8c91/docs/ui-reviews/workspace-refinement-20261125/running-detail.png). 도구 상태는 합성 자료입니다.
- **작업 공간 후속 검토** [Windows 갤러리](https://github.com/rodetoast/creative-group-launcher/blob/72d7926325b82cd82612e29714371a4b2514e38b/docs/ui-reviews/workspace-followup-20261125/README.md) · [바로가기 패널 대표 PNG](https://raw.githubusercontent.com/rodetoast/creative-group-launcher/72d7926325b82cd82612e29714371a4b2514e38b/docs/ui-reviews/workspace-followup-20261125/shortcut-actions.png). 실제 Qt 화면에서 합성 도구 상태를 사용했습니다.
- **PS2ASE 정식 배포** [Rod17 공개 검증과 자산 해시](https://github.com/rodetoast/creative-group-launcher/blob/codex/workspace-refinement-20261125/docs/PS2ASE_0.3.7_LAUNCHER_ACCEPTANCE.ko.md#rod17-운영-배포-2026-12-01) · [격리 Windows 설치·갱신·복구](https://github.com/rodetoast/creative-group-launcher/blob/2a98b9cabb4a8d35d2f11bc4445af45ab72464fd/docs/PS2ASE_0.3.7_LAUNCHER_ACCEPTANCE.ko.md). 기존 링크는 유지되며 명시적 재생성 시 추가 링크가 생길 수 있습니다.
- **확인일** 2026-12-11

### PS2ASE 0.3.7 후보 인계 (2026-12-01)

당시 별도 검증으로 인계한 PS2ASE RC3는 격리 설치·전환·복구를 통과했고 Rod17에 공개됐습니다. 현행 Rod19에도 같은 ZIP을 사용합니다. 위 [PS2ASE 배포 기록](ps2ase.md)을 참고합니다.

[상세 개발 현황](https://github.com/rodetoast/creative-group-launcher/blob/codex/launcher-0.2.6-shortcuts-20261211/docs/PROJECT_STATUS.md) · [소스 저장소](https://github.com/rodetoast/creative-group-launcher) · [프로젝트 목록](../docs/PROJECTS.md)

2026-12-10 · STL V3 최종 검수와 사용자 운영 승인에 따라 [Rod19를 공개](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000019)했습니다. Toast Latest9, 시험 Latest11, 기존 Setup과 Bootstrap v4를 유지했습니다.
