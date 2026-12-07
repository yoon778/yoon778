<a href="https://yoon778.github.io/">
  <img src="assets/portfolio-header.svg" width="100%" alt="최윤서의 포트폴리오 웹사이트 — 게임과 일상의 작은 상호작용을 만듭니다" />
</a>

<div align="center">
  <h1>최윤서 <sub>Yoonseo Choi</sub></h1>
  <p>게임의 선택, 하루의 기록, 대화의 흐름을 코드로 구현합니다.</p>
  <h3><a href="https://yoon778.github.io/">포트폴리오 웹사이트 열기 ↗</a></h3>
  <p>프로젝트의 과정과 결과, 학습과 회고를 한곳에서</p>
  <p><a href="#지금-만들고-있는-것">지금 만드는 것</a> · <a href="#게임">게임</a> · <a href="#웹">웹</a> · <a href="#앱">앱</a> · <a href="#수업에서-만든-게임">수업에서 만든 게임</a></p>
  <p><sub>2026.12.07 갱신 · 매주 월요일 업데이트</sub></p>
</div>

---

## 대표 프로젝트

| 프로젝트 | 분야 · 상태 | 핵심 구현 |
| --- | --- | --- |
| [말사이](https://github.com/yoon778/mal-sai) | 앱 · 토스 출시 | 대화 상태, 평가 근거 검증, 회귀 테스트 |
| [기특해](https://github.com/yoon778/giteukhae) | 앱 · 토스 출시 | 칭찬일기, 동물 성장, 기기 저장과 복원 |
| [고백은 세이브 로드가 없다](https://github.com/yoon778/26_WinAPI_No_Save_Love_Project) | 게임 · 2인 팀 · 수업 프로젝트 | Win32 게임 진행, 시나리오와 미니게임 |
| [나가도 되나요?](https://github.com/yoon778/out-of-scale) | 게임 · 2인 팀 · 수업 프로젝트 | OpenGL 1인칭 크기 착시 퍼즐 |

## 지금 만들고 있는 것

| 프로젝트 | 분야 | 최근 진행 (12월 첫 주) |
| --- | --- | --- |
| Extra Shot, Please! <sub>비공개</sub> | Unity 카페 시뮬레이터 | 아이스 라떼·우유 디스펜서 추가, Steam 출시 로드맵 작성 |
| 마법 영업 중 · Magic on Shift <sub>비공개</sub> | Unity 카페 랜덤 디펜스 | 로봇 직원·카드 드로우 웨이브, 캐릭터 8명 보행 아트 |
| 일진 키우기 · School Dominion <sub>비공개</sub> | Roblox 성장·권투 게임 | 60층 종례식까지 구현, 모바일 터치 전투 |
| 학점 서바이버 <sub>비공개</sub> | 도트 생존 액션 (웹·Android·Unity) | 현재 게임 소스와 에셋 정리 |
| [나가도 되나요?](https://github.com/yoon778/out-of-scale) | OpenGL 퍼즐 · 수업 팀 프로젝트 | 네 구역 독백·퍼즐 안내 통합, 최종 보고서와 발표 |
| [Dead Route](https://github.com/yoon778/2D_project) | pico2d 잠입 배달 게임 · 수업 프로젝트 | 3차 발표와 90초 시연 영상, 실녹음 효과음 |

<sub>비공개 저장소는 이름과 진행 내용만 공개합니다. 전체 진행 보드는 [포트폴리오 웹사이트](https://yoon778.github.io/#studio)에서 볼 수 있습니다.</sub>

## 게임

### [고백은 세이브 로드가 없다](https://github.com/yoon778/26_WinAPI_No_Save_Love_Project)

**플레이 결과와 인물 선택이 7개 엔딩으로 이어지는 Win32 비주얼노벨** · <sub>Windows 프로그래밍 수업 팀 프로젝트</sub>

`C++20` `Win32 API` `GDI / GDI+`

- **게임 구성** — 다섯 미니게임과 능력치·선택 기반 엔딩 분기
- **최윤서 담당** — 2인 팀의 공동 프로그래밍, 시나리오, 등교길, 유혹피하기
- **코드에서 볼 것** — 메시지·입력 분배, 장면 전환, 화면 버퍼 재사용

<details>
<summary>플레이 화면 펼치기</summary>

![노래연습 리듬게임 화면](assets/no-save-love.png)

<sub>기존 발표·튜토리얼의 플레이 화면 · 아래 팀 크레딧에서 담당 역할과 출처 확인</sub>

</details>

[구현과 실행 방법](https://github.com/yoon778/26_WinAPI_No_Save_Love_Project) · [팀 역할과 크레딧](https://github.com/yoon778/26_WinAPI_No_Save_Love_Project/blob/main/docs/CREDITS.md)

## 웹

### [말사이](https://github.com/yoon778/mal-sai)

**상황을 읽고, 직접 답하고, 실제 대화를 돌아보는 AI 대화 연습**

`JavaScript` `Node.js` `SQLite` `OpenAI API`

가상 시간과 대화 상태를 연결하고, 평가가 사용자가 실제 보낸 답장을 근거로 삼는지 검사합니다. 재도전·기록 복원과 AI 요청 사용량 관리도 함께 다룬 프로토타입입니다.

<details>
<summary>대화 연습 화면 펼치기</summary>

![말사이의 상황과 이전 대화를 읽는 화면](assets/mal-sai.png)

<sub>AI 호출 없이 실행한 로컬 체험 화면 · 체험 모드에서는 AI 점수를 제공하지 않음</sub>

</details>

[핵심 코드와 로컬 실행](https://github.com/yoon778/mal-sai)

### 직접 둘러볼 수 있는 서비스

- **[팬테스트 · 팬심 체크](https://fansim-check.vercel.app/)** — 주제를 골라 사진과 단서로 푸는 팬 퀴즈
- **[선행동](https://seonhaengdong.pages.dev/)** — 비공개 실천 일지, 누적 실천일수로 성장하는 나무, 선택형 공개 나눔

## 앱

### [기특해 · 칭찬일기](https://github.com/yoon778/giteukhae)

**오늘 잘한 일 한 줄을 동물 친구의 칭찬 도장으로 남기는 앱인토스 미니앱**

`React` `TypeScript` `Apps in Toss` `Vercel`

**토스 출시** · 한 줄 기록과 달력, 동물 성장, 가족사진과 추억 카드. 기기 저장소 복원과 AI 실패 시 대체 응답을 구현했습니다.

<details>
<summary>칭찬일기 화면 펼치기</summary>

<p align="center"><img src="assets/giteukhae.png" width="320" alt="기특해의 오늘 기록과 칭찬 도장 화면" /></p>

<sub>공개 저장소에 포함된 앱 UI 캡처</sub>

</details>

[토스에서 열기](https://minion.toss.im/Bw9g6nEe) · [구현과 실행 방법](https://github.com/yoon778/giteukhae)

### [AutoMoney](https://github.com/yoon778/AutoMoney)

**금융 알림을 거래 기록으로 정리하는 Android 가계부 MVP** · <sub>MVP까지 만들고 개발 중단</sub>

`Kotlin` `Jetpack Compose` `Room` `Coroutines / Flow`

알림 파싱·중복 판별과 규칙 분류를 거쳐 확인이 필요한 거래를 수정 대기함으로 보냅니다. 확정된 기록은 월간 리포트와 예산 관리로 이어집니다.

[알림 처리 흐름과 Android 실행](https://github.com/yoon778/AutoMoney)

## 수업에서 만든 게임

수업 실습 저장소는 빼고, 수업에서 직접 기획하고 완성한 게임만 남겼습니다.

| 게임 | 수업 | 내용 |
| --- | --- | --- |
| [고백은 세이브 로드가 없다](https://github.com/yoon778/26_WinAPI_No_Save_Love_Project) | Windows 프로그래밍 · 2인 팀 | 미니게임 5개와 엔딩 7개의 Win32 비주얼노벨 |
| [나가도 되나요?](https://github.com/yoon778/out-of-scale) | 컴퓨터그래픽스 · 2인 팀 | 시점과 크기 착시로 방을 빠져나가는 OpenGL 1인칭 퍼즐 |
| [Dead Route](https://github.com/yoon778/2D_project) | 2D 게임 프로그래밍 | 빛과 소음을 피해 좀비 골목에서 택배를 배달하는 2D 잠입 게임 |

---

<p align="center"><a href="https://yoon778.github.io/"><strong>포트폴리오 웹사이트 ↗</strong></a> · <a href="https://yoon778.github.io/#studio">진행 보드</a> · <a href="https://github.com/yoon778?tab=repositories">공개 저장소 전체</a> · <a href="assets/SOURCES.md">화면 출처</a></p>
