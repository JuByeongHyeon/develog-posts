# 오르카 봇(Orca Bots) 설정 방법, 커밋 요약 봇 직접 만들고 평일 아침 9시 자동 실행까지

> 디벨로그에서 쓴 글 · 2026-11-30
>
> https://develog.develrocket.com/@wnqudgus1234/orca-bots-setup-guide

> **요약**
>
> - 오르카 봇(Orca Bots)은 Orca 앱 안에 만드는 AI 팀원이에요. 내 컴퓨터의 Claude Code나 Codex로 일해요.
> - 직접 만들어 봤어요. develog-web 저장소의 전날 커밋을 평일 아침 9시에 3줄로 요약해 주는 봇이에요. 만들기부터 예약까지 5분 걸렸어요.
> - 순서: 새 봇 → 이름과 할 일 → 컴퓨터와 에이전트 → 생성 → 첫 일 맡기기 → "평일 9시마다 해 줘".
> - Orca 1.4.265부터 있는 기능이에요. 제 맥은 1.4.197이라 업데이트부터 했어요.
> - Orca는 무료 오픈소스(MIT)예요. 봇이 하는 일은 내 에이전트 요금제를 써요.

2026년 11월 30일, 맥에서 Orca 1.4.283으로 직접 해 본 내용이에요.

12월 19일 추가: 공식 문서와 변경 기록을 다시 확인했어요. 1.4.310(12월 14일)부터 Telegram으로 봇을 부를 수 있고, 지금 공식 문서에는 Discord, Feishu/Lark, iMessage 연결도 있어요. WhatsApp은 아직 없어요. 연결 설명과 자주 묻는 질문을 이에 맞게 고쳤어요.

## 오르카 봇이란?

Orca는 Claude Code, Codex 같은 코딩 에이전트를 여러 개 나란히 돌리는 앱이에요. Stably AI가 만들었어요.  
오르카 봇은 그 안에 만드는 **AI 팀원**이에요. 봇마다 이름, 할 일, 메모리, 자동화가 있어요.

봇은 내 컴퓨터에서 내 Claude Code나 Codex로 일해요.  
일은 봇 채팅, 예약, Slack · GitHub · Linear에서 받을 수 있어요. 지금은 Telegram, Discord 같은 메신저에서도 받아요.

## 먼저 업데이트하세요 (1.4.265 이상)

제 맥의 Orca는 1.4.197이었고, 봇 메뉴가 없었어요.  
봇은 1.4.265부터 들어간 기능이에요. 업데이트하고 앱을 여니 이 안내가 떴어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876474-fvm7w8/01-intro.png)

**봇 만들기**를 누르면 바로 시작할 수 있어요. 사이드바 **Bots** 옆 **+**를 눌러도 돼요.

## 1. 새 봇 만들기

"새 봇" 창이 떠요. 채울 건 네 칸이에요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876522-qgs9bq/02-new-bot-empty.png)


| 칸              | 제가 넣은 것                                          |
| :------------- | :----------------------------------------------- |
| 이름             | 디벨로그 리포터                                         |
| 어떤 봇이고 무엇을 하는지 | develog-web 저장소에서 어제 바뀐 커밋을 평일 아침마다 3줄로 요약해 주는 봇 |
| 컴퓨터            | 로컬 Mac                                           |
| 에이전트           | 채팅 기본값                                           |


할 일 칸은 비워도 돼요. 첫 대화에서 말해도 봇이 알아서 적어 둬요.  
처음부터 만들기 어렵다면 아래 **템플릿**을 눌러 골라도 돼요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876489-vioivb/03-new-bot-filled.png)

## 2. 에이전트와 권한 고르기

**에이전트** 칸을 누르면 봇이 어떤 AI로 일할지 골라요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876530-r8fmzm/04-agent-select.png)

- 위쪽 아이콘에서 Claude, Codex 같은 에이전트를 골라요.
- 모델을 골라요. 저는 Opus 5.5였어요.
- 생각 깊이를 골라요. 기본값부터 최대, Ultracode까지 있어요.
- 맨 아래 **권한**도 여기서 정해요.

제 화면은 권한이 "채팅과 동일 · **전체 액세스**"였고, 옆에 경고 표시가 있었어요.  
나만 쓰는 봇이면 괜찮아요. 다른 사람도 시킬 수 있게 할 봇이면 승인을 받고 진행하는 모드(Ask for approval)로 낮추는 게 좋아요. 공식 문서도 그렇게 권해요.

## 3. 생성

**생성**(⌘ + Enter)을 누르면 봇 화면으로 바뀌어요.  
"봇 만들기 → Claude Code 시작 → 첫 메시지" 순서로 준비해요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876505-1hvbqd/05-bot-home.png)

화면은 세 부분이에요.

- **왼쪽**: Bots 목록에 새 봇이 생겨요.
- **가운데**: 봇과 나누는 채팅이에요.
- **오른쪽**: 홈 · 커넥터 · 채팅 · 파일 탭이 있어요.

오른쪽 홈 패널에는 처음부터 자동화가 두 개 있어요.

- **둘러보기**: 하루 몇 번 Slack, GitHub, Linear, 프로젝트에서 나를 기다리는 일을 읽고 다음 할 일을 제안해요. 읽기만 해요.
- **메모리 정리**: 대화가 있던 날 밤에 메모리를 정리해요.

둘 다 내 에이전트 요금제를 써요. 봇 설정에서 끄거나 횟수를 바꿀 수 있어요.

## 4. 첫 일 맡기기

봇이 먼저 물어봐요. "안녕하세요! 어제 develog-web 커밋 요약부터 바로 해 볼까요?"  
"develog-web 저장소의 어제 커밋을 3줄로 요약해 줘"라고 보냈어요.

**51초** 뒤 답이 왔어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876498-cb4zqc/06-first-job.png)

해 보니 이랬어요.

- 어제는 일요일이라 커밋이 없었어요. 봇은 "없음"에서 끝내지 않고 마지막 커밋과 오늘 올라온 커밋까지 찾아 줬어요.
- "SOUL.md에 일하는 방식을 적어 두었습니다"라고 했어요. 봇이 자기가 일하는 방식을 파일로 남겨서, 다음 대화에서도 같은 기준으로 일해요.
- 끝에 "평일 아침 9시에 자동으로 보내 드릴까요?"라고 먼저 제안했어요.

## 5. 예약 실행 걸기

"응, 평일 아침 9시로 자동으로 보내줘"라고 답했어요.  
**31초** 뒤 자동화가 생겼어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876664-hzdyfq/07-automation.png)

- 채팅에 "자동화 생성됨 · develog-web 전날 커밋 3줄 요약 · 평일 오전 9:00"이 떠요.
- 오른쪽 자동화 목록에도 추가돼요. 첫 실행은 다음 날(화) 오전 9시였어요.
- 봇이 "커밋 목록은 읽기만 하고 저장소는 아무것도 바꾸지 않습니다"라고 알려 줬어요.
- 결과는 지금은 이 채팅으로 와요. Slack을 연결하면 Slack으로도 받을 수 있다고 했어요.
- 아래에 "Memory updated · 1 added"가 보여요. 이 약속을 메모리에 적어 둔 거예요.

예약은 설정 화면을 뒤질 필요 없이 채팅으로 말하면 돼요.  
공식 문서 기준으로 매시간, 매일, 평일, 매주, cron, RRULE로 걸 수 있어요. "PR이 열리면"처럼 일이 생길 때로도 걸 수 있는데, 이건 커넥터가 필요해요.

## 직접 해 보고 느낀 점

- **5분이면 됐어요.** 새 봇 창을 연 게 오후 2:05, 자동화가 생긴 게 2:10이에요.
- **설정 화면을 거의 안 봤어요.** 할 일도, 예약도 채팅으로 말하니 됐어요.
- **봇이 다음 단계를 먼저 물어봐요.** 요약을 해 보고 나서 "매일 보내 드릴까요?"를 제안하는 식이에요.
- **컴퓨터가 켜져 있어야 해요.** 봇은 자기가 사는 컴퓨터에서 돌아요. 맥 뚜껑을 닫으면 잠들어서 멈춰요.

## Slack · GitHub · Linear · Telegram · Discord 연결 (이번엔 안 해 봤어요)

이번에는 연결하지 않고 채팅으로만 받았어요. 연결은 봇 화면 위쪽 **커넥터** 탭에서 해요.  
아래는 공식 문서 기준이에요.


| 연결     | 사람들이 부르는 법                      | 필요한 것                                                                               |
| :----- | :------------------------------ | :---------------------------------------------------------------------------------- |
| Slack  | 채널에서 `@봇이름`, 또는 DM              | 워크스페이스마다 한 번 App Configuration Token(`xoxe-`로 시작하는 Refresh Token). 관리자 승인이 필요할 수 있음 |
| GitHub | 이슈나 PR에서 봇 멘션                   | 봇이 일할 저장소에 Orca 앱 설치                                                                |
| Linear | 이슈에 `@Orca 봇이름` 또는 라벨 `bot:봇이름` | 워크스페이스에 Orca 설치(관리자 한 번)                                                            |


지금은 Telegram, Discord로도 부를 수 있어요. 이것도 공식 문서 기준이에요.

**Telegram**: 1.4.310(12월 14일)부터 있어요. 커넥터에서 Telegram을 고르고, QR 코드를 찍어 Telegram에서 봇을 새로 만들거나 이미 있는 봇의 BotFather 토큰을 넣어요. 봇에게 DM을 보내거나 그룹에서 멘션하면 돼요. 내 컴퓨터에서 바로 연결돼서 Orca 로그인이 없어도 돼요.

**Discord**: 채널에서 `@Orca` 또는 `@Orca 봇이름`으로 멘션하거나 DM을 보내요. 봇은 스레드로 답해요. 서버에 Orca 앱을 설치해야 해요.

이 밖에 Feishu/Lark와 맥의 iMessage도 있어요. WhatsApp은 아직 없어요.

Slack, Discord, GitHub, Linear 연결은 Orca 로그인이 먼저 필요해요. Telegram은 로그인 없이도 돼요.  
요청이 왔는데 컴퓨터가 꺼져 있으면 최대 하루 기다렸다가 처리돼요.

## 누가 봇에게 시킬 수 있나

기본은 **나만** 시킬 수 있어요.  
동료도 부르게 하려면 봇 설정의 **Who can ask**에 추가해요.

동료의 요청도 **내 컴퓨터에서, 내 권한으로** 돌아요.  
그래서 공식 문서도 "내 키보드를 맡길 수 있는 사람만" 넣으라고 해요. 이럴 땐 2단계의 권한을 낮춰 두세요.

## 자주 묻는 질문

### Q. 오르카 봇은 유료인가요?

Orca 앱은 무료 오픈소스(MIT 라이선스)예요.  
봇이 하는 일은 그 컴퓨터에 로그인된 Claude Code, Codex 같은 에이전트의 요금제를 써요. 둘러보기와 메모리 정리도 마찬가지예요.

### Q. 오르카 봇과 Hermes는 뭐가 달라요?

새 봇을 만들 때 이런 안내가 떴어요. "Hermes에서 봇을 찾았습니다. [가져오기]"

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796017876668-3sa77z/08-hermes-found.png)

Hermes는 Orca와 따로 쓰는 AI 에이전트예요. 이 맥에 Hermes로 만든 봇이 있어서 Orca가 찾아낸 거예요.  
둘의 관계는 두 가지예요.

- **옮겨 오기**: Hermes에서 쓰던 봇을 Orca 봇으로 가져올 수 있어요. 역할, 메모리, 능력, 예약은 따라오고, 키와 로그인 정보는 따라오지 않아요.
- **엔진으로 쓰기**: 1.4.268부터 Hermes를 Orca 봇이 일할 에이전트로 고를 수 있어요.

정리하면 오르카 봇은 이름, 메모리, 자동화, 연결을 가진 "자리"이고, Hermes나 Claude Code는 그 자리에서 실제로 일하는 "엔진"이에요.

### Q. 오르카 봇과 메타 뮤즈는 뭐가 달라요?

둘 다 예약을 걸어 두면 알아서 일하는 AI 에이전트예요. 차이는 일하는 컴퓨터예요.

오르카 봇은 내 컴퓨터에서 내 Claude Code나 Codex로 일해요. 컴퓨터를 끄면 멈춰요.  
메타 뮤즈는 메타가 주는 클라우드 컴퓨터에서 일해서 앱을 닫아도 계속 일해요.

뮤즈가 12월 10일 한국에 나와서 바로 가입해 봤어요.  
메일 요약과 쇼핑 최저가 비교를 시킨 과정은 [메타 뮤즈 한국 출시 사용법](https://develog.develrocket.com/@wnqudgus1234/meta-muse-korea) 글에 정리했어요.

### Q. Bots 메뉴가 안 보여요.

버전부터 확인하세요. 봇은 1.4.265부터 있어요.  
최신 버전인데도 안 보이면 설정의 **Bots → Enable bots**를 켜세요.

### Q. 컴퓨터를 끄면 어떻게 돼요?

봇도 멈춰요. Slack, Discord, GitHub, Linear 요청은 최대 하루 기다렸다가 컴퓨터가 켜지면 처리돼요.  
늘 받게 하려면 Orca와 연결한 서버에서 봇을 돌리세요.

### Q. Telegram이나 WhatsApp으로도 부를 수 있나요?

Telegram은 돼요. 1.4.310(12월 14일)부터 커넥터에서 Telegram을 연결할 수 있어요. Orca에 로그인하지 않아도 연결돼요.  
WhatsApp은 아직 안 돼요. 공식 문서 기준으로 지금 부를 수 있는 곳은 봇 채팅, Slack, Discord, GitHub, Linear, Telegram, Feishu/Lark, iMessage(맥)예요. 다른 봇 앱에서 옮겨 올 때도 WhatsApp 연결은 따라오지 않는다고 적혀 있어요.

### Q. 오르카 봇을 Discord 서버에서 동료도 부르게 할 수 있나요?

공식 문서 기준으로 돼요. 다만 세 가지가 필요해요.

**1. Orca 로그인**: Discord는 Orca Cloud를 거쳐서, 로그인부터 해야 해요.

**2. 서버에 Orca 앱 설치**: 커넥터 탭에서 Discord를 고르고, Link Discord로 내 Discord 계정을 이어요. 그다음 Add to Discord로 서버에 Orca 앱을 넣어요. 서버 관리자가 아니면 일회용 초대 링크를 관리자에게 보내면 돼요.

**3. Who can ask에 추가**: 기본은 나만 부를 수 있어요. 커넥터 카드의 Who can ask에 동료나 Discord 역할을 넣어요. 승인은 계속 나만 할 수 있어요.

동료는 채널에서 `@Orca 봇이름`으로 불러요. 동료의 요청도 내 컴퓨터에서, 내 권한으로 돌아요. 그래서 권한을 낮춰 두는 게 좋아요.

## 출처

- [Orca 공식 문서 — Bots quickstart](https://orca.dev/docs/bots)
- [Orca 공식 문서 — Bot connectors](https://orca.dev/docs/bots/connectors)
- [Orca 공식 문서 — Bot security](https://orca.dev/docs/bots/security)
- [Orca 공식 문서 — Import a bot](https://orca.dev/docs/bots/import)
- [Orca 변경 기록(Changelog)](https://orca.dev/changelog)
- [Orca 변경 기록 — 1.4.310 Telegram 연결(2026년 12월 14일)](https://orca.dev/changelog/1-4-310)
- [Orca GitHub 저장소 (MIT)](https://github.com/stablyai/orca)

&nbsp;
