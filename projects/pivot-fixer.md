# (2) Sprite Pivot

기존 Pivot Fixer와 같은 프로그램입니다. 픽셀 아티스트가 PNG의 피벗과 여백을 맞추고 Aseprite 레이어를 보정합니다.

- **구현 범위** 피벗과 캔버스 일괄 보정, Aseprite 레이어 이동 및 보정 복사본
- **운영 버전** 0.3.3 · `pivot-fixer`
- **개발 상태** `codex/pivot-fixer-engine`에서 UX05를 완료했습니다. 저장 결과·예정 경로, 최초 연결, 좁은 창 미리보기 집중/복원, 옵션, 보조 화면 및 파일 이력을 마감했습니다. 관련 Qt 시험 8개와 대표 실제 Aseprite CLI를 확인했습니다. 842×770에서 집중 미리보기는 폭 375 논리 px이며 복원 후 레이어/태그 7/6행을 유지합니다.
- **STL V2 검수 후 보완** 기존 조건부 검수의 네 항목을 구현했습니다. 저장 오류와 취소·전부 제외, 설정·옵션 위계, 저장본 재읽기 및 파일 이력 화면을 Qt 시험 4개와 대표 실제 Aseprite CLI로 확인했습니다. 842×770에서 7/6행을 유지했습니다. 최종 사용자 평가는 별도입니다.
- **종합 검수** [STL V2 합격](https://github.com/rodetoast/Pivot-Fixer/blob/c5f1ec5787e9a15aa424b057a9d27d00a2cb408a/docs/PROJECT_STATUS.md). 신규 실제 구현 캡처 7장과 보완 diff 직접 검토, 기존 시험 재사용. 이후 사용자 수동 테스트에서는 특별한 문제를 보고하지 않았습니다. 실제 Windows 재현은 미확인. 전체 UI 재설계 불필요.
- **제품명·아이콘** UX05 수동 테스트에서 특별한 문제가 없었다는 사용자 보고 후, 승인된 Sprite Pivot 표시명과 전용 아이콘을 개발 브랜치에 적용했습니다. [Windows 창 제목·아이콘 검증과 캡처](https://github.com/rodetoast/Pivot-Fixer/blob/12a25c598548ff7f43dd488ee64d75417e3fa98b/docs/ui-reviews/product-identity-01/README.md) · [STL V2 런처 PNG](https://github.com/rodetoast/Pivot-Fixer/blob/a38791989fe2a87896e37fceb229c7d4442030d3/assets/product/sprite-pivot.png). 운영 카탈로그는 변경하지 않았습니다.
- **v0.4.0 배포 준비 1단계 완료** 개발 표시 버전·CLI를 v0.4.0으로 맞추고 전달 ZIP의 마스터·PNG·ICO 해시를 모두 검증해 최종 아이콘을 등록했습니다. 실제 Windows Qt 창 로딩을 확인했습니다. [STL V2 최종 PNG](https://github.com/rodetoast/Pivot-Fixer/blob/a38791989fe2a87896e37fceb229c7d4442030d3/assets/product/sprite-pivot.png) · [준비·검증 기록](https://github.com/rodetoast/Pivot-Fixer/blob/a38791989fe2a87896e37fceb229c7d4442030d3/docs/RELEASE_PREP_v0.4.0.md). 운영 v0.3.3과 카탈로그는 변경하지 않았습니다.
- **v0.4.0 Qt 배포 후보 RC1** [인계 및 실제 Windows 검증](https://github.com/rodetoast/Pivot-Fixer/blob/d02cf11d8fff3dec5ad4c7284bb902f559d34c60/docs/RELEASE_CANDIDATE_v0.4.0.md). 기준 빌드 `e53eb94`, 후보 ID `0.4.0-rc1-e53eb94`. 실제 후보 EXE 정상 실행·종료, PNG/Aseprite 복사 저장과 원본 해시, 레거시 설정 이관을 확인했습니다. 기존 app_id와 실행 상대 경로를 유지했습니다. 운영 v0.3.3 및 카탈로그는 그대로입니다.
- **v0.4.0 RC2** [테마 수정·독립 PC 인계](https://github.com/rodetoast/Pivot-Fixer/blob/eede2e5b4a0532e3313465070aada90a3a4c9b01/docs/RELEASE_CANDIDATE_v0.4.0_RC2.md). `0.4.0-rc2-de8bb25`는 미리보기 팔레트만 변경했습니다. RC1 보존, 인증 제한 시험 Draft 운송 및 재다운로드 ZIP·EXE SHA-256 일치 확인. 운영 v0.3.3, 운영·시험 Latest 및 카탈로그는 유지했습니다.
- **RC2 독립 검증** 주 미리보기, Alt+Tab, 격리 설치 엔진 업데이트와 설정 보존은 통과했습니다. 도움말 미표시를 재현했습니다. [보고서](https://github.com/rodetoast/Pivot-Fixer/blob/cbcad25997edb8dee5d9ba069420a6c36aa0c46b/docs/ui-reviews/release-candidate-v0.4.0-rc2-independent/README.md) · [이슈 #7](https://github.com/rodetoast/southpaw-development-hub/issues/7)
- **v0.4.0 RC3** [도움말 수정 및 독립 PC 인계](https://github.com/rodetoast/Pivot-Fixer/blob/ba1d66044480cbfbcad34ba36ab9d476509425bf/docs/RELEASE_CANDIDATE_v0.4.0_RC3.md). 빌드 `04fb658`, 후보 `0.4.0-rc3-04fb658`. 개발 PC Windows Qt에서 버튼·두 테마의 모든 탭·예시 팔레트 시험 통과, 인증 제한 Draft의 재다운로드 ZIP·EXE 해시 일치. RC1·RC2와 운영 v0.3.3, 운영·시험 카탈로그는 유지했습니다.
- **RC3 독립 Windows 통과** 2026-12-10. 실제 Draft ZIP·EXE 무결성, 기동·종료, 라이트·다크의 도움말 각 5개 탭과 예시 색상, PNG 저장본 테마 및 작업 표시줄 아이콘을 확인했습니다. [검증 보고서와 대표 화면](https://github.com/rodetoast/Pivot-Fixer/blob/448760a999d48af9289405e78edded7e0e16eac5/docs/ui-reviews/release-candidate-v0.4.0-rc3-independent/README.md) · [Hub 이슈 #7 검증 결과](https://github.com/rodetoast/southpaw-development-hub/issues/7#issuecomment-7577798385)
- **다음 단계** STL V3가 최종 배포 검수를 이어받습니다. 운영 배포는 사용자 승인 대기입니다. 처리 기능·설치 엔진·업데이트·시험용 바로가기·설정 보존은 RC1·RC2 결과를 재사용합니다. 운영 버전은 v0.3.3입니다.
- **확인일** 2026-12-10

[상세 개발 현황](https://github.com/rodetoast/Pivot-Fixer/blob/448760a999d48af9289405e78edded7e0e16eac5/docs/PROJECT_STATUS.md) · [UX05 구현 화면 및 검증](https://github.com/rodetoast/Pivot-Fixer/blob/8695ee2693b0e098ab63eaf54581a58be0422085/docs/ui-reviews/ux-finishing-05/README.md) · [승인 명세](https://github.com/rodetoast/Pivot-Fixer/blob/17dcae724837db04783ebd04bd49536e04fd28bc/docs/design-references/ux-finishing-05/README.md) · [소스 저장소](https://github.com/rodetoast/Pivot-Fixer) · [프로젝트 목록](../docs/PROJECTS.md)
