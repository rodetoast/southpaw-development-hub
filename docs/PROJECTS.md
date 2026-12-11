# 프로젝트 목록

운영 기준 확인일 2026-12-10. [Rod 카탈로그19](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000019) 공개 자산과 운영 서명, [Toast 호환 카탈로그9](https://github.com/toast-source/creative-group-releases/releases/tag/production-catalog-000009) 및 시험11 보존을 확인했습니다. 세부 범위는 [배포 기록](https://github.com/rodetoast/creative-group-launcher/blob/e17c72d21dbb8b89a7537a73b1afb0191f35c703/docs/SPRITE_PIVOT_ROD19.ko.md#rod19-정식-배포)을 참고합니다.

공통 시각·사용성 참고 [Southpaw Design System](design-system/README.md) · [기존 도구 UI 가이드](TOOL_UI_DESIGN_GUIDE.md).

## 개발 관리 번호

사용자가 2026-11-25 지정한 대화·개발 관리용 번호입니다. 런처는 번호 없이 런처 개발 및 전체 프로그램 종합 관리·감독을 담당합니다.

| 관리 번호 | 관리용 프로그램 명칭 | 프로젝트 요약 |
| --- | --- | --- |
| 없음 | Southpaw Tools Launcher (런처 개발 및 종합 관리감독) | [런처](../projects/launcher.md) |
| 1 | Photoshop ↔ Aseprite | [PS2ASE](../projects/ps2ase.md) |
| 2 | Sprite Pivot | [Sprite Pivot](../projects/pivot-fixer.md) |
| 3 | Aseprite Tag Tools (이전 TagMaster) | [Tag Tools](../projects/tag-master.md) |
| 4 | Ase Viewer | [Ase Viewer](../projects/ase-viewer.md) |
| 5 | TileNamer | [TileNamer](../projects/tilenamer.md) |
| 6 | Pixel Effect Maker | [Pixel Effect Maker](../projects/pixel-effect-maker.md) |
| 7 | Pixel Motion Studio | [Pixel Motion Studio](../projects/pixel-motion-studio.md) |

- 사용자는 번호만으로 프로그램을 지칭할 수 있습니다. GPT는 대상 프로그램을 언급하거나 Codex 지시를 작성할 때 번호와 위 관리용 프로그램 명칭을 함께 표기합니다(예: (1) Photoshop ↔ Aseprite). 런처는 번호 없이 이름으로 지칭합니다.
- 번호는 개발 관리용 별칭이며 런처 app_id, 저장소 이름, 실행 파일, 실제 제품 표시명, 배포 설정에 영향을 주지 않습니다. 번호를 임의로 재배정하지 않습니다.

## 운영 및 개발 상태

| 프로그램 | 런처 app_id | 운영 버전 | 개발 상태 | 상세 |
| --- | --- | --- | --- | --- |
| [Southpaw 도구 런처](../projects/launcher.md) | `creative-group-launcher` | 0.2.5 | Rod19 / Bootstrap v4. [0.2.6 #5·#6 개발·검증](https://github.com/rodetoast/creative-group-launcher/blob/20541321560b725748a2ace898909aaa1f4c36ec/docs/LAUNCHER_0.2.6_SHORTCUTS.ko.md) 및 [#8 설계 검토 대기](https://github.com/rodetoast/creative-group-launcher/blob/20541321560b725748a2ace898909aaa1f4c36ec/docs/CARD_ICON_CHANNEL.ko.md). | [운영 Release](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000019) |
| [TileNamer](../projects/tilenamer.md) | `tilenamer` | 0.1.6 RC3 | 개발 브랜치에서 다중 프레임 Aseprite 로드, 오류 안내·진단 CLI, Windows Light/Dark 제목 표시줄을 검증했습니다. | [상세](https://github.com/rodetoast/TileNamer/blob/19b48f00b94398b173bd1ea408cf183a4d6c5bc0/docs/PROJECT_STATUS.md) |
| [ase_viewer](../projects/ase-viewer.md) | `ase-viewer` | 0.5.8.4 | 0.5.8.5 개발 소스에 Viewport Quick Inspector를 추가했습니다. 운영은 0.5.8.4입니다. | [상세](https://github.com/rodetoast/toastie/blob/codex/migration-checkpoint-20261117/docs/PROJECT_STATUS.md) |
| [Aseprite Tag Tools](../projects/tag-master.md) | `tag-master` | 0.5.0 | 검증된 RC4 원본을 Rod18에 정식 공개했습니다. 기존 식별자와 사용자 데이터 계약 유지. | [Release](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000018) · [독립 검증](https://github.com/rodetoast/southpaw-development-hub/issues/4#issuecomment-7403819988) |
| [Photoshop ↔ Aseprite](../projects/ps2ase.md) | `ps2ase` | 0.3.7 | 기존 검증 RC3가 Rod17에 정식 공개됐습니다. 기존 바로가기 보존. | [Release](https://github.com/rodetoast/creative-group-releases/releases/tag/rodetoast-catalog-000017) · [검증](https://github.com/rodetoast/creative-group-launcher/blob/codex/workspace-refinement-20261125/docs/PS2ASE_0.3.7_LAUNCHER_ACCEPTANCE.ko.md#rod17-운영-배포-2026-12-01) |
| [Sprite Pivot](../projects/pivot-fixer.md) | `pivot-fixer` | 0.4.0 | 기존 검증 RC3 (`0.4.0-rc3-04fb658`)를 Rod19에 공개했습니다. 기존 설치·실행 계약 유지. | [릴리스 검증](https://github.com/rodetoast/creative-group-launcher/blob/e17c72d21dbb8b89a7537a73b1afb0191f35c703/docs/SPRITE_PIVOT_ROD19.ko.md#rod19-정식-배포) · [프로젝트 상태](https://github.com/rodetoast/Pivot-Fixer/blob/93e2813a2f4027a75f605a161c4262ee1ebde3d6/docs/PROJECT_STATUS.md) |
| [Pixel Effect Maker](../projects/pixel-effect-maker.md) | 미확정 | 등록 없음 | 소스 0.0.25 Early Preview입니다. 운영 카탈로그 및 독립 Latest Release는 확인되지 않았습니다. | [상세](https://github.com/rodetoast/Pixel_Effect_Maker/blob/codex/migration-checkpoint-20261117/docs/PROJECT_STATUS.md) |

## 로컬 프로젝트 및 지원 저장소

- [Pixel Motion Studio](../projects/pixel-motion-studio.md) · 로컬 보존
- [Rod 운영](https://github.com/rodetoast/creative-group-releases) · [Toast 호환](https://github.com/toast-source/creative-group-releases) · [시험 배포](https://github.com/rodetoast/creative-group-trial-releases)
- 시험 증거는 별도 저장소와 기존 접근 정책으로 관리합니다.
