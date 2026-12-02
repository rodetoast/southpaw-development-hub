# 유지하는 개발 결정

| 결정 | 이유와 적용 범위 |
| --- | --- |
| AGENTS.md와 공개 Markdown 허브 | 2026-11-24부터 공개 문서를 웹 ChatGPT와 Codex가 GitHub 연결 없이 읽을 수 있습니다. 문서 변경은 기존 GitHub 쓰기 권한으로 관리합니다. |
| 제품명과 app_id 분리 | 표시 이름이나 브랜드가 달라져도 설치 상태, 영수증과 업데이트 연결을 유지합니다. |
| 운영 기준은 실제 서명 카탈로그 | 개발 소스와 서명 후보를 실제 직원 배포와 구분합니다. Rod와 Toast는 각자의 신뢰 바인딩과 순번을 유지합니다. |
| 기존 직원 업데이트 버튼 유지 | 기존 Toast 설치는 호환 Bridge, Rod 설치는 관리형 Rod 업데이트를 사용합니다. Toast 채널을 유지해 과거 설치도 업데이트에 접근할 수 있게 합니다. |
| QML 화면과 기존 엔진 재사용 | QML은 표현 계층이며 기존 Python 설치·검증과 Bootstrap 실행·복구 계약을 유지합니다. |
| 도구별 UI 프레임워크를 유지하며 런처 시각 토큰 적용 | [PS2ASE 적용 예](https://github.com/rodetoast/PS2ASE/blob/582f185e79ec2a10dee2253bf2cd380960f3bce9/docs/ui-reviews/launcher-system/README.md): 런처 글꼴과 다크 색상을 공유하되, 작업 도구에는 더 조밀한 간격을 적용하고 기존 Widgets와 입력·전송 계약을 유지합니다. 동작 설명 그림은 시안이 아니라 구현을 기준으로 합니다. [공통 도구 UI/UX 설계 가이드](TOOL_UI_DESIGN_GUIDE.md)와 각 도구별 인계 자료를 활용합니다. |

[런처 현황](../projects/launcher.md)

2026-12-01 적용 기록: [(3) TagMaster](../projects/tag-master.md)에 공통 시각 토큰을 PyQt6로 적용했다.
설정·사전의 기존 저장 계약과 10MB 분할 엔진을 보존하고 신규 오타 규칙은 기존 설정 파일의
추가 키로 관리한다. [실제 Qt 구현 갤러리](https://github.com/rodetoast/toasty/blob/418c9334d10b313a062cd1ac9dfee0fbc1f1fdfb/docs/ui-reviews/southpaw-refresh/README.md).
프레임 막대를 용량 예측으로 표시하지 않고, 경로 존재와 호스트 실행 확인을 구분한다.
Qt offscreen 자료는 물리 Windows·배포 EXE 검증을 대신하지 않는다.

같은 날 2차 적용: Pretendard/OFL을 내장하고 UI 선형 아이콘/라이선스와 체크·부분 선택·비활성
모양을 함께 관리한다. 실행 확인은 세션·경로·요청 세대에 묶어 늦은 결과를 버리며 저장 검증과
혼동하지 않는다. [2차 Qt 구현 근거](https://github.com/rodetoast/toasty/blob/6de7264dd9505be34442c1369cd7f6496811c09d/docs/ui-reviews/southpaw-polish/README.md).

2026-12-02 사용자 피드백 승인8b8b808에 따라 (3) TagMaster 개발 소스의 10MB 정책을 폐지했다.
자동은 동일 요청 개수 N/순서 유지/프레임 근사 분배, 직접은 선택 경계를 유지한다. 태그 부족은
개수를 임의 조정하지 않고 실패한다. 원본별 매핑·SHA 검증이 있는 고정 백업을 선택할 수 있으며
실패 시 저장 차단/암묵적 로컬 대체 금지, 실제 백업 하위 트리만 입력 제외한다. 기존 교정 정책과
app_id/설정·사전/운영 계약은 유지했다. [구현·검증·미검증](https://github.com/rodetoast/toasty/blob/fd2cf886605e26bd50a6c70b9c19be28015416c8/docs/USER_FEEDBACK_IMPLEMENTATION.md).
위 10MB 보존 문구는 당시 결정 이력이며 현재 개발 소스 정책이 아니다. 운영 EXE는 변경하지 않았다.

같은 날 후속 사용자 결정: (3)의 개발 표시명은 **Aseprite Tag Tools**, 사용자 편집 PNG는 최종
제품 아이콘으로 확정했다. 원본 바이트/투명도 보존 후 ICO9해상도와 런처 PNG로 변환했다.
`tag-master`/`AsepriteTagMaster.exe`/저장소/설정·사전·업데이트 계약은 유지한다. 브랜드 표시와
저장·실행 식별자를 구분하고 운영 카탈로그 변경은 별도 승인으로 남긴다.
[구현·검증·원본 출처](https://github.com/rodetoast/toasty/blob/12c3f27413953b2bf4e84a9b81d947fd49e4daaf/docs/PRODUCT_IDENTITY_IMPLEMENTATION.md).
