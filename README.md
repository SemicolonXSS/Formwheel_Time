# Formwheel_Time

장애물을 피하며 시간을 모으고 점수·콤보·이벤트·공격으로 겨루는 생존 게임.

- 실행: https://semicolonxss.github.io/Formwheel_Time/
- 프로젝트 목록: https://semicolonxss.github.io/Formwheel/
- 진행 상태: https://semicolonxss.github.io/Formwheel_Check/

## 사용

브라우저에서 실행 링크를 여세요. 화면에 표시된 설명과 버튼으로 진행합니다. 온라인 기능은 Firebase 연결이 필요하며, 방 게임은 같은 코드로 참가합니다. 로컬 저장은 현재 브라우저에만 남습니다.

## 2026-10-08 개선

모래시계 콤보·점수·공격 충전, 상대 시간을 줄이는 배틀 공격, 고정 시드로 공유하는 별/방패 이벤트. 별은 +3초, 방패는 장애물 1회 방어, 공격은 충전 3개로 상대 -2초입니다. Solo는 공통 카운트다운·결과·재시작을 제공합니다. 공격과 점수의 신뢰 가능한 서버 검증은 후속 대상입니다.

## 개발 및 검증

정적 HTML/JavaScript 프로젝트입니다. HTTP 서버로 제공하세요. Firebase 운영 설정·Rules는 이 저장소의 화면 파일만 배포해서 바뀌지 않습니다.

```sh
node scripts/check-syntax.cjs
node tests/regression.test.cjs
node --test tests/room-entry.test.cjs
# Playwright 및 Chromium이 설치된 환경에서 선택적으로 실행
node tests/room-entry.browser.cjs
```

첫 검사는 JavaScript 구문과 상대경로 파일 존재를 확인합니다. 방 입장 회귀 테스트는 실제 앱의 방 생성·참가 버튼을 독립된 DOM 및 Firebase 모의 환경에서 실행하며, 운영 Firebase에 접속하지 않습니다. 모든 앱의 실제 멀티플레이와 운영 권한을 보증하는 검사는 아닙니다.

## 데이터 및 운영 보안

공통 안내: https://semicolonxss.github.io/Formwheel/privacy.html

닉네임·답안·점수·채팅 등이 서버에 저장될 수 있습니다. 새 보안 스키마와 서버 코드는 [Formwheel/firebase-security](https://github.com/SemicolonXSS/Formwheel/tree/main/firebase-security)에 준비했습니다. 현재 운영 적용 및 기존 경로 전환이 완료되었다고 가정하지 마세요. 계정/제공자 설정, 서버 보안 검증이 필요한 항목은 Check에서 별도로 남겨둡니다.

화면 마크업은 `index.html`, 앱별 스타일과 실행 코드는 `assets/`에 분리했습니다. 공통 UI는 Formwheel 저장소의 `shared/`를 사용합니다.

## 🎮 게임 가이드

**시간 수집 게임** — 제한된 시간을 아끼며 장애물을 피하고 모래시계를 획득하는 기록 경쟁 게임입니다.

### 플레이 방법

1. 솔로 또는 배틀 선택
2. 게임 시작
3. 장애물을 피하고 시간 아이템 획득
4. 남은 시간과 결과 확인

### 주요 기능

- 장애물 시간 감소
- 모래시계 시간 증가
- 리더보드
- 배틀 모드

> 지원 모드와 버튼 이름은 배포 버전에 따라 달라질 수 있습니다.

## 2026-12-27 인증 경로

온라인 기능은 Firebase UID 인증을 사용하고 기존 비인증 방·순위표는 수정하거나 삭제하지 않습니다. 새 방은 `timeRooms/v2`, 새 순위표는 `timeLeaderboard/v2/{uid}`입니다. 이전 이름 기반 순위표는 소유권을 확인할 수 없어 자동 병합하지 않습니다. 방장 시작/종료 전환은 방장 권위 모델이며 클라이언트 측 점수·공격은 자체 신고 기록으로 서버에서 게임 물리를 인증하지 않습니다. 동일 UID의 여러 탭은 동일 온라인 참가자로 간주됩니다.
