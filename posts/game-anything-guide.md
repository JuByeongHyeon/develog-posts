# Game-Anything 사용법, 공부할 내용을 게임으로 만드는 홍콩대 오픈소스 직접 돌려 봤다

> 디벨로그에서 쓴 글 · 2026-12-07
>
> https://develog.develrocket.com/@wnqudgus1234/game-anything-guide

Game-Anything은 배우고 싶은 내용을 브라우저 게임으로 만들어 주는 오픈소스다.  
홍콩대학교 HKUDS(Data Intelligence Lab@HKU)가 2026년 12월 6일에 공개했다.  
Claude Code나 Codex 같은 AI 코딩 도구에 붙여서 쓰고, 이미 만들어 둔 게임 23개는 설치 없이 바로 해 볼 수 있다.

**12월 18일 추가:** 0.1.3으로 설치를 다시 해 봤다. AI 코딩 도구에 넣는 명령이 `npx --yes game-anything@latest init` 한 줄로 바뀌어서 그 부분을 고쳤고, 공개 게임 수도 16개에서 23개로 고쳤다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796636617863-bweqok/game-anything-big-o-warehouse.jpg)

> 정렬 알고리즘을 배우는 게임 Big-O Warehouse

## Game-Anything이 뭔데

배우고 싶은 걸 한 문장으로 말한다.  
그러면 AI 코딩 도구가 그 지식이 규칙으로 들어간 게임을 만든다.

퀴즈 게임이 아니다.  
지식이 게임 규칙 안에 들어 있어서, 이기려면 배운 걸 써야 한다.

흐름은 이렇다.

1. 배울 걸 고른다
2. 게임으로 만든다
3. 해 본다
4. 뭐가 됐고 뭐가 안 됐는지 돌아본다
5. 다시 하거나, 게임을 고쳐 달라고 한다

만든 곳은 HKUDS다. LightRAG, nanobot, CLI-Anything을 만든 홍콩대 연구실이다.  
라이선스는 MIT다. 12월 7일 저녁 기준 깃허브 별이 1,377개였다. 공개 하루 만이다. 12월 18일 저녁엔 8,296개였다.

## 설치 없이 바로 해 볼 수 있는 게임 23개

GameHub(agx.cool)에 공개 게임 23개가 올라와 있다.  
처음 공개 때 16개였고, 12월 14일에 5개, 16일에 2개가 더 올라왔다.  
로그인 없이 바로 하고, 오프라인 파일로 받을 수도 있다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796636617870-vv0opg/game-anything-gamehub.jpg)

> GameHub. 오른쪽 위 English를 누르면 영어로 바뀐다

분야는 10개 그대로다. 처음 16개 중 몇 개만 보면 이렇다.

<table><colgroup><col width="99"><col width="219"><col></colgroup><tr><th align="left" width="99"><p>분야</p></th><th align="left" width="219"><p>게임</p></th><th align="left"><p>배우는 것</p></th></tr><tr><td align="left"><p>컴퓨터 과학</p></td><td align="left"><p>Big-O Warehouse</p></td><td align="left"><p>정렬과 탐색, 최선 / 최악의 경우, n log n</p></td></tr><tr><td align="left"><p>물리 / 공학</p></td><td align="left"><p>Light the Town</p></td><td align="left"><p>직렬 / 병렬 회로, 퓨즈</p></td></tr><tr><td align="left"><p>의학</p></td><td align="left"><p>Who's Next</p></td><td align="left"><p>응급실 환자 분류(트리아지) 5단계</p></td></tr><tr><td align="left"><p>법</p></td><td align="left"><p>Objection!</p></td><td align="left"><p>미국 연방 증거 규칙. 질문을 듣고 대답 전에 이의 제기</p></td></tr><tr><td align="left"><p>경제</p></td><td align="left"><p>Twelve Months at the Bank</p></td><td align="left"><p>열두 번의 회의에서 금리를 정해 경기 침체 없이 물가 잡기</p></td></tr><tr><td align="left"><p>음악</p></td><td align="left"><p>Street Band</p></td><td align="left"><p>화성학. 멜로디에 맞는 코드 고르기</p></td></tr></table>

12월 14일부터 들어온 7개는 이렇다.

- A Flight Through Van Gogh: 미술. 그림 열두 점을 날아다니며 색과 붓질을 본다
- Pip Sings: 음높이와 멜로디 기억
- Air Mail: 옆바람과 비행 궤적
- Three Glass Jars: 부피와 들이. 눈금 없는 병 세 개로 물을 똑같이 나눈다
- Relay 09: 모스 부호
- WRECK IT!: 건물 균형. 카페가 무너지지 않게 기둥과 벽을 뺀다
- Clinic Scheduler: 운영체제의 작업 순서 정하기를 진료실로 바꾼 게임. 커뮤니티가 만들었다

게임은 영어와 중국어로 돼 있다. 한국어는 아직 없다.

### Big-O Warehouse 해 봤다

로봇 배터리가 다 닳기 전에 트럭 8대의 상자를 정렬하는 게임이다.  
상자 무게를 한 번 잴 때마다 배터리가 1 닳는다.

첫 화면에서 바로 뭘 누를지 알려 준다.  
"이 트럭은 거의 정렬돼 있다. 삽입 정렬은 삐져나온 몇 개만 옮긴다. 눌러 봐."

삽입 정렬을 눌렀다. 6번 재고 끝났다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796636617873-ez60tx/game-anything-big-o-warehouse-result.jpg)

> 6번 만에 정렬. 이 트럭을 비교 정렬로 하면 최악일 때 적어도 10번이라고 알려 준다

끝나면 다음 트럭을 위해 카드를 하나 고른다.  
버블 정렬 버리기, 랜덤 퀵 정렬 넣기, 힙 정렬 넣기 중 하나다. 덱을 만들어 가는 게임이다.

"거의 정렬된 데이터엔 삽입 정렬이 빠르다"를 외우는 대신 배터리로 느끼게 만든 게임이다.

## 내 컴퓨터에 설치해서 돌려 보기

내가 한 순서 그대로다.  
처음엔 2026-12-07에 맥에서 했다. Node.js 22.23.4였다.  
12월 18일에 0.1.3 기준으로 Docker 리눅스 컨테이너(Node.js 22.23.5)에서 다시 해 봤다. 아래 명령은 그대로 됐다.  
Node.js는 20.10 이상이면 된다.

### 1. 받아서 설치

```bash
git clone --depth 1 https://github.com/HKUDS/Game-Anything.git game-anything
cd game-anything
npm install
node harness/cli/ga.mjs --help
```

저장소가 커서 `--depth 1`로 최근 것만 받았다. 12월 7일엔 641MB였는데, 12월 18일엔 821MB였다.  
처음엔 `npm install --ignore-scripts`로 설치 스크립트를 끄고 깔았다. 12월 18일엔 그냥 `npm install`로 깔았고 문제없었다.

`--help`를 치면 맨 위에 `start`, `next`, `serve`, `verify`, `doctor` 다섯 개가 먼저 나온다.

### 2. 템플릿 게임 하나 만들어서 띄우기

```bash
node harness/cli/ga.mjs init first-game --id first-game --title "First Game" --template room-management
node harness/cli/ga.mjs serve first-game

```

`serve`를 치면 브라우저로 열 주소가 한 줄 나온다. 그 주소를 열면 된다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796636617880-q3x7hw/game-anything-template-bakery.jpg)

<iframe src="https://data.develog.develrocket.com/game/e30d815d-2175-4871-8037-4b253d22de1b/03d04c8f-c37d-47bc-bff1-b196b49faa6a/game/index.html" style="width:100%;aspect-ratio:16/9;" frameborder="0" allow="fullscreen; gamepad; xr-spatial-tracking" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>


> 템플릿 게임. 반죽하고, 굽고, 포장해서 문 닫기 전까지 주문 47개를 채운다

이건 빵집 템플릿이다. 이걸 내 공부 주제로 바꾸는 건 AI 코딩 도구가 한다.

## 내 공부 주제로 게임 만들기

AI 코딩 도구가 Game-Anything을 쓰려면 작업 폴더가 하나 있어야 한다.  
12월 14일에 나온 0.1.3부터는 npm 명령 한 줄로 만든다. 저장소를 받지 않아도 된다.

```bash
mkdir my-game-studio
cd my-game-studio
npx --yes game-anything@latest init
```

새 빈 폴더에서 친다. 그 폴더가 작업 폴더가 된다.  
[1/4]부터 [4/4]까지 네 단계가 돈다. Game-Anything 설치, Chromium 준비, Python 3.12 / 오디오 분석 / FFmpeg 준비, AI 코딩 도구 설정이다.  
마지막에 `Ready.`가 나오면 끝이다.

폴더에는 `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`와 `.claude`, `.agents`, `.codebuddy` 스킬 폴더가 생긴다.  
한 번 설치로 Claude Code, Codex, Gemini CLI, Cursor, OpenCode, GitHub Copilot, WorkBuddy 등 10개 도구에서 다 쓴다. 도구마다 옵션을 붙이지 않는다.  
설치가 잘 됐는지는 `npx --no-install ga doctor --require-browser`로 본다.

리눅스 컨테이너에서는 처음에 [3/4]에서 멈췄다. Chromium이 쓰는 시스템 라이브러리(libnspr4)가 없어서다.  
`npx --no-install playwright install-deps chromium`으로 라이브러리를 깔고 같은 명령을 다시 치니 됐다.  
공식 릴리스 노트에도 맥(ARM64)에서만 해 봤고 윈도우와 리눅스 실제 기기는 확인 전이라고 써 있다.

> 이 글 처음 버전에 쓴 `bash scripts/install.sh ~/ga-workspace --claude`는 이제 안 된다. 글을 올린 12월 7일 밤에 도구별 옵션이 빠졌다. 지금 치면 사용법 한 줄만 나오고 끝난다.

저장소를 받아 둔 사람은 받은 폴더 안에서 옵션 없이 쳐도 된다.

```bash
bash scripts/install.sh ~/ga-workspace
```

이것도 한 번으로 모든 도구에 깔린다. 다만 Python과 FFmpeg 준비는 하지 않는다.

### Native와 Guided

12월 14일에 나온 0.1.2부터 만드는 방식이 두 가지다.


| 방식     | 하는 일                                                   |
| :----- | :----------------------------------------------------- |
| Native | 주제 한 줄을 주면 AI가 규칙, 화면, 조작, 소리를 다 정해서 만든다               |
| Guided | 처음에 질문을 한 번에 몰아서 받는다. 디자인, 그림체, 첫 장면을 내가 고르고 확인하면서 만든다 |


작업 폴더에서 AI 코딩 도구를 열고 이렇게 말하면 된다. 공식 릴리스 노트에 나온 예시다.

```
Use Native Mode to make a game about getting a ferry home before low tide.
```

예전처럼 `Use ga-start to make a game about ...`라고 해도 된다. README에 아직 이 문장이 있다.

명령으로 직접 시작할 수도 있다.

```bash
npx --no-install ga start harbor "Get the ferry home before low tide" --mode native
npx --no-install ga next harbor
```

`ga start`가 게임을 만들어 주지는 않는다. 요청을 적어 두고 다음에 할 일을 보여 준다.  
쳐 보니 Native는 3단계(만들기, 확인, 넘기기)가 나왔다. `--mode guided`로 바꾸니 9단계가 나왔고, 첫 단계는 "필요한 걸 처음에 한 번에 묻기"였다.  
실제로 만드는 건 AI 코딩 도구가 `ga next`를 보면서 이어 간다.

공식 안내에 나온 예시는 이거다.

> 창고 로봇이 상자를 정렬하는 게임을 만들어 줘. 무게를 잴 때마다 배터리가 닳으니까, 트럭마다 맞는 정렬 알고리즘을 고르게 해 줘.

이 한 문장이 위에서 해 본 Big-O Warehouse가 됐다고 한다.

README는 Guided 과정을 크게 세 단계로 설명한다.


| 단계          | 하는 일                                                                            |
| :---------- | :------------------------------------------------------------------------------ |
| 1. 배울 걸 말하기 | AI가 한 번 질문한다. 플레이어가 뭘 하는지, 그림체, 언어                                              |
| 2. 해 보고 고치기 | 처음 2분을 해 보고, 끝까지 한 판 해 본다. 피드백 주고 두세 번 고친다                                      |
| 3. 확인하고 올리기 | `ga verify`로 6가지를 확인한다. 실행되는지, 처음 하는 사람이 알아듣는지, 규칙이 맞는지 등. 그다음 GameHub에 올릴 수 있다 |


작업 폴더에서도 위 빵집 템플릿이 똑같이 뜬다. `node harness/cli/ga.mjs` 대신 `npx --no-install ga`를 쓰면 된다.  
리눅스 컨테이너(arm64)에서 손대지 않은 빵집 템플릿에 `ga verify`를 돌려 보니 4분쯤 걸렸고, 6가지 중 1가지만 통과했다.  
README는 템플릿이 만든 직후 통과한다고 적었는데, 원인은 확인하지 못했다.

12월 18일엔 작업 폴더 만들기, `ga start`, 템플릿 게임에 `ga verify` 돌리기까지 해 봤다. AI 코딩 도구로 내 주제 게임을 끝까지 만들기는 아직 안 해 봤다.

## 알아 둘 것

- **공개 게임은 영어 / 중국어로 돼 있다.** 한국어는 없다. GameHub에 올리려면 영어와 중국어(간체)가 있어야 한다.
- **내 게임 요청은 한국어로 넣어도 들어간다.** `ga start`에 한국어 문장과 `--lang ko`를 넣었더니 그대로 기록됐다. 다만 템플릿 게임에는 영어 / 중국어 번역 파일만 있다. AI가 한국어 게임을 끝까지 만들어 주는지는 직접 해 보지 않았다.
- **내 게임을 만들려면 AI 코딩 도구가 있어야 한다.** Claude Code, Codex, Gemini CLI, Cursor 같은 것들이다.
- **12월 6일에 처음 나왔다.** 12월 18일 기준 0.1.3이다. 나온 지 열흘 사이에 설치 방법이 두 번 바뀌었다. 12월 7일엔 도구별 옵션이 빠졌고, 12월 14일엔 npm 한 줄 설치가 생겼다.
- **아직 과학 / 공학 쪽이 많다.** README 분야표로 물리 / 공학이 6개, 생명과학 / 의학이 4개다. 디자인 / 예술은 12월 14일에 1개에서 3개가 됐다. 역사, 지리, 문학, 철학 게임은 아직 없다. 확률 / 기하 게임은 만들 계획이고, 역사 / 지리 / 문학 / 철학은 커뮤니티 게임을 받겠다고 써 있다.
- **AI 훈련장이기도 하다.** 같은 게임을 AI 에이전트가 같은 규칙으로 연습한다. 사람은 클릭하고, 에이전트는 API로 한다.

## 공부하면서 만든 게임은 기록으로

Game-Anything 게임은 브라우저에서 돌아가는 웹 게임이다.

디벨로그에는 웹 게임 빌드 폴더를 고르면 글 안에서 바로 플레이되는 게임 올리기 기능이 있다.  
무엇을 배우려고 만들었는지, 해 보니 뭘 알게 됐는지 글로 같이 남겨 두면 그게 공부 기록이 된다.

[[develog] 게임 올리기 기능이 생겼어요!](https://develog.develrocket.com/@wnqudgus1234/develog-%EA%B2%8C%EC%9E%84-%EC%98%AC%EB%A6%AC%EA%B8%B0-%EA%B8%B0%EB%8A%A5%EC%9D%B4-%EC%83%9D%EA%B2%BC%EC%96%B4%EC%9A%94)

## 자주 묻는 질문

### Game-Anything으로 한국어 주제 게임을 Claude Code에서 무료로 만들 수 있나요?

Game-Anything 자체는 MIT 라이선스라 무료다.  
게임을 만드는 건 AI 코딩 도구라서, Claude Code 이용료는 Claude Code 요금제를 따른다.  
한국어 요청은 들어간다. `ga start`에 한국어 문장과 `--lang ko`를 넣으니 그대로 기록되는 것까지 확인했다.  
실제 게임 생성은 AI 도구 로그인이 필요해서 직접 해 보지 않았다. GameHub의 공개 게임은 영어와 중국어만 있다.

### 예전 명령 install.sh --claude를 치면 왜 사용법만 나오나요?

12월 7일 밤에 도구별 옵션이 빠졌다.  
지금은 새 빈 폴더에서 `npx --yes game-anything@latest init` 한 줄이면 Claude Code, Codex, Gemini CLI, Cursor 등에서 다 쓴다.

## 출처

- 깃허브 저장소: [https://github.com/HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)
- GameHub: [https://agx.cool/#/gamehub](https://agx.cool/#/gamehub)
- Big-O Warehouse: [https://sorter.gameanything.cc/game/index.html?lang=en](https://sorter.gameanything.cc/game/index.html?lang=en)
- v0.1.3 릴리스 노트(npm 한 줄 설치): [https://github.com/HKUDS/Game-Anything/releases/tag/v0.1.3](https://github.com/HKUDS/Game-Anything/releases/tag/v0.1.3)
- v0.1.2 릴리스 노트(Native / Guided): [https://github.com/HKUDS/Game-Anything/releases/tag/v0.1.2](https://github.com/HKUDS/Game-Anything/releases/tag/v0.1.2)
- npm 패키지: [https://www.npmjs.com/package/game-anything](https://www.npmjs.com/package/game-anything)

&nbsp;
