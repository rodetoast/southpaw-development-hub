# (2) Pivot Fixer

픽셀 아티스트가 PNG의 피벗과 여백을 맞추고 Aseprite 레이어를 보정합니다.

- **구현 범위** 피벗과 캔버스 일괄 보정, Aseprite 레이어 이동 및 보정 복사본
- **운영 버전** 0.3.3 · `pivot-fixer`
- **개발 상태** `codex/pivot-fixer-engine`에서 UX05를 완료했습니다. 저장 결과·예정 경로, 최초 연결, 좁은 창 미리보기 집중/복원, 옵션, 보조 화면 및 파일 이력을 마감했습니다. 관련 Qt 시험 8개와 대표 실제 Aseprite CLI를 확인했습니다. 842×770에서 집중 미리보기는 폭 375 논리 px이며 복원 후 레이어/태그 7/6행을 유지합니다.
- **STL V2 검수 후 보완** 기존 조건부 검수의 네 항목을 구현했습니다. 저장 오류와 취소·전부 제외, 설정·옵션 위계, 저장본 재읽기 및 파일 이력 화면을 Qt 시험 4개와 대표 실제 Aseprite CLI로 확인했습니다. 842×770에서 7/6행을 유지했습니다. 최종 사용자 평가는 별도입니다.
- **종합 검수** [STL V2 합격](https://github.com/rodetoast/Pivot-Fixer/blob/c5f1ec5787e9a15aa424b057a9d27d00a2cb408a/docs/PROJECT_STATUS.md). 신규 실제 구현 캡처 7장과 보완 diff 직접 검토, 기존 시험 재사용. 다음은 사용자 실사용 평가이며 좁은 PNG 취소 상태의 잘림/중복 안내를 확인. 실제 Windows 재현은 미확인. 전체 UI 재설계 불필요.
- **다음 단계** 실제 Windows 제목 표시줄·물리 드롭·모니터 DPI 이동·네이티브 선택창은 별도 실사용 검증 범위입니다. 파일 이름 변경을 수반하는 덮어쓰기의 파일 Undo/Redo는 미지원입니다. 제품명·아이콘, 패키징과 독립 검증 및 운영 배포는 별도 범위입니다.
- **확인일** 2026-12-08

[상세 개발 현황](https://github.com/rodetoast/Pivot-Fixer/blob/codex/pivot-fixer-engine/docs/PROJECT_STATUS.md) · [UX05 구현 화면 및 검증](https://github.com/rodetoast/Pivot-Fixer/blob/8695ee2693b0e098ab63eaf54581a58be0422085/docs/ui-reviews/ux-finishing-05/README.md) · [승인 명세](https://github.com/rodetoast/Pivot-Fixer/blob/17dcae724837db04783ebd04bd49536e04fd28bc/docs/design-references/ux-finishing-05/README.md) · [소스 저장소](https://github.com/rodetoast/Pivot-Fixer) · [프로젝트 목록](../docs/PROJECTS.md)
