# Game-Anything 사용법, 공부할 내용을 게임으로 만드는 홍콩대 오픈소스 직접 돌려 봤다

> 디벨로그에서 쓴 글 · 2026-12-07
>
> https://develog.develrocket.com/@wnqudgus1234/game-anything-guide

Game-Anything은 배우고 싶은 내용을 브라우저 게임으로 만들어 주는 오픈소스다.  
홍콩대학교 HKUDS(Data Intelligence Lab@HKU)가 2026년 12월 6일에 공개했다.  
Claude Code나 Codex 같은 AI 코딩 도구에 붙여서 쓰고, 이미 만들어 둔 게임 16개는 설치 없이 바로 해 볼 수 있다.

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
라이선스는 MIT다. 12월 7일 저녁 기준 깃허브 별이 1,377개였다. 공개 하루 만이다.

## 설치 없이 바로 해 볼 수 있는 게임 16개

GameHub(agx.cool)에 공개 게임 16개가 올라와 있다.  
로그인 없이 바로 하고, 오프라인 파일로 받을 수도 있다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796636617870-vv0opg/game-anything-gamehub.jpg)

> GameHub. 오른쪽 위 English를 누르면 영어로 바뀐다

10개 분야에 16개다. 몇 개만 보면 이렇다.

<table><colgroup><col width="99"><col width="219"><col></colgroup><tr><th align="left" width="99"><p>분야</p></th><th align="left" width="219"><p>게임</p></th><th align="left"><p>배우는 것</p></th></tr><tr><td align="left"><p>컴퓨터 과학</p></td><td align="left"><p>Big-O Warehouse</p></td><td align="left"><p>정렬과 탐색, 최선 / 최악의 경우, n log n</p></td></tr><tr><td align="left"><p>물리 / 공학</p></td><td align="left"><p>Light the Town</p></td><td align="left"><p>직렬 / 병렬 회로, 퓨즈</p></td></tr><tr><td align="left"><p>의학</p></td><td align="left"><p>Who's Next</p></td><td align="left"><p>응급실 환자 분류(트리아지) 5단계</p></td></tr><tr><td align="left"><p>법</p></td><td align="left"><p>Objection!</p></td><td align="left"><p>미국 연방 증거 규칙. 질문을 듣고 대답 전에 이의 제기</p></td></tr><tr><td align="left"><p>경제</p></td><td align="left"><p>Twelve Months at the Bank</p></td><td align="left"><p>열두 번의 회의에서 금리를 정해 경기 침체 없이 물가 잡기</p></td></tr><tr><td align="left"><p>음악</p></td><td align="left"><p>Street Band</p></td><td align="left"><p>화성학. 멜로디에 맞는 코드 고르기</p></td></tr></table>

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
2026-12-07에 맥에서 했다. Node.js 22.23.4였다. Node.js는 20.10 이상이면 된다.

### 1. 받아서 설치

```bash
git clone --depth 1 https://github.com/HKUDS/Game-Anything.git game-anything
cd game-anything
npm install
node harness/cli/ga.mjs --help

```

저장소가 커서 `--depth 1`로 최근 것만 받았다. 그래도 641MB였다.  
나는 `npm install --ignore-scripts`로 설치 스크립트를 끄고 깔았는데, 아래 템플릿 게임 띄우기까지는 그걸로 됐다.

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

AI 코딩 도구 작업 폴더에 Game-Anything을 넣어야 한다.  
받은 폴더 안에서 쓰는 도구에 맞는 명령 한 줄을 친다. Claude Code는 이렇다.

```bash
mkdir ~/ga-workspace
bash scripts/install.sh ~/ga-workspace --claude
cd ~/ga-workspace
```

Codex는 `--codex`, Gemini CLI는 `--gemini`, Cursor는 `--cursor`다. OpenCode, GitHub Copilot, WorkBuddy도 된다.

그 폴더에서 AI 코딩 도구를 열고 이렇게 말한다.

```
Use ga-start to make a game about ...

```

공식 안내에 나온 예시는 이거다.

> 창고 로봇이 상자를 정렬하는 게임을 만들어 줘. 무게를 잴 때마다 배터리가 닳으니까, 트럭마다 맞는 정렬 알고리즘을 고르게 해 줘.

이 한 문장이 위에서 해 본 Big-O Warehouse가 됐다고 한다.

만드는 과정은 세 단계다.


| 단계          | 하는 일                                                                            |
| :---------- | :------------------------------------------------------------------------------ |
| 1. 배울 걸 말하기 | AI가 한 번 질문한다. 플레이어가 뭘 하는지, 그림체, 언어                                              |
| 2. 해 보고 고치기 | 처음 2분을 해 보고, 끝까지 한 판 해 본다. 피드백 주고 두세 번 고친다                                      |
| 3. 확인하고 올리기 | `ga verify`로 6가지를 확인한다. 실행되는지, 처음 하는 사람이 알아듣는지, 규칙이 맞는지 등. 그다음 GameHub에 올릴 수 있다 |


나는 템플릿 게임 띄우기까지만 해 봤다. 내 주제로 게임 만들기는 아직 안 해 봤다.

## 알아 둘 것

- **공개 게임은 영어 / 중국어로 돼 있다.** 한국어는 없다.
- **내 게임을 만들려면 AI 코딩 도구가 있어야 한다.** Claude Code, Codex, Gemini CLI, Cursor 같은 것들이다.
- **12월 6일에 처음 나왔다.** 버전이 0.1.1이라 사용법이 바뀔 수 있다.
- **아직 과학 / 공학 / 의학 쪽이 많다.** 16개 중 12개다. 역사, 지리, 문학, 철학, 수학(확률, 기하)은 아직 없고 앞으로 하겠다고 써 있다.
- **AI 훈련장이기도 하다.** 같은 게임을 AI 에이전트가 같은 규칙으로 연습한다. 사람은 클릭하고, 에이전트는 API로 한다.

## 공부하면서 만든 게임은 기록으로

Game-Anything 게임은 브라우저에서 돌아가는 웹 게임이다.

디벨로그에는 웹 게임 빌드 폴더를 고르면 글 안에서 바로 플레이되는 게임 올리기 기능이 있다.  
무엇을 배우려고 만들었는지, 해 보니 뭘 알게 됐는지 글로 같이 남겨 두면 그게 공부 기록이 된다.

[[develog] 게임 올리기 기능이 생겼어요!](https://develog.develrocket.com/@wnqudgus1234/develog-%EA%B2%8C%EC%9E%84-%EC%98%AC%EB%A6%AC%EA%B8%B0-%EA%B8%B0%EB%8A%A5%EC%9D%B4-%EC%83%9D%EA%B2%BC%EC%96%B4%EC%9A%94)

## 출처

- 깃허브 저장소: [https://github.com/HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything)
- GameHub: [https://agx.cool/#/gamehub](https://agx.cool/#/gamehub)
- Big-O Warehouse: [https://sorter.gameanything.cc/game/index.html?lang=en](https://sorter.gameanything.cc/game/index.html?lang=en)

&nbsp;
