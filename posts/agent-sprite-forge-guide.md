# AI 스프라이트 시트 만들기, 구독 하나로 될까? Agent Sprite Forge 사용법과 후기

> 디벨로그에서 쓴 글 · 2026-12-28
>
> https://develog.develrocket.com/@wnqudgus1234/agent-sprite-forge-guide

## AI로 스프라이트 시트 만들기, 진짜 돼요?

AI 스프라이트 시트 만들기는 **Codex를 쓸 수 있는 ChatGPT 유료 구독 하나로도 돼요.** 무료 공개 도구인 Agent Sprite Forge를 깔고 한국어로 부탁했더니, 3분 11초 만에 투명 배경 스프라이트 시트 두 장이 나왔어요. 다만 Claude Code만 있으면 그림이 안 나와요.

> **화장실이 급하다면**
>
> 1. Codex, Grok, Antigravity 중 **하나만 있으면** 돼요. API 키는 필요 없어요. Codex는 ChatGPT Plus 이상이어야 하고, **무료 요금제로는 그림을 못 그려요.**
> 2. **Claude Code는 그림을 못 그려요.** 지휘만 하니 위 셋 중 하나를 같이 써야 해요.
> 3. 편의점 알바 고양이를 시켜 보니 그림 2장으로 서 있기 2장, 휘두르기 10장이 나왔어요.
> 4. 시험용 게임에는 바로 쓸 만하지만 빗자루 길이가 장면마다 조금 달라요. 손과 도구는 꼭 직접 보세요.
> 5. 아래 3번에 그대로 복사해 쓰는 한국어 지시문이 있어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798449821955-bgk25i/fig1.gif)

&nbsp;

## 1. Agent Sprite Forge가 뭐예요?

AI에게 2D 게임 그림 만드는 법을 가르쳐 주는 스킬 모음이에요. 그림만 뽑고 끝나지 않고, 배경을 지우고, 발 위치를 맞추고, 게임에 넣을 한 줄짜리 시트로 묶는 일까지 해요. 코드는 MIT 라이선스로 공개돼 있어요.


| 만들 수 있는 것                  | 더 필요한 것                                   |
| -------------------------- | ----------------------------------------- |
| 픽셀 캐릭터 동작 (서기, 걷기, 공격, 점프) | Codex면 없음. Grok만 쓰면 ffmpeg                |
| 8방향 캐릭터, 돌고 부서지는 물건        | Codex 권장. Grok만으로는 어려워요                   |
| 영상에서 동작 뽑기                 | ffmpeg 5.1 이상, 그리고 영상 (Grok이나 API 키로 만들기) |
| 깊이감 있는 전투, 횡스크롤 장면         | Blender 4.2 이상, 크롬이나 엣지                   |


## 2. 어떤 AI를 구독해야 하나요?

여기서 가장 많이 헷갈려요. 스킬은 일하는 방법이고, 그림은 AI가 그려요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798449821971-8ee9cv/fig2.png)

&nbsp;


| 내가 가진 것                  | 되나요?                                          |
| ------------------------ | --------------------------------------------- |
| Codex만 (ChatGPT Plus 이상) | 돼요. 이 글에서 해 본 방법이에요                           |
| Grok만                    | 돼요. 동작을 영상으로 만들어서 ffmpeg가 필요하고, 8방향 캐릭터는 어려워요 |
| Antigravity만             | 그림은 돼요. 개발자 시험에서는 그림 2장 뒤에 한도가 찼어요            |
| Claude Code만             | 그림이 안 나와요. 위 셋 중 하나나 API 키가 더 필요해요            |


개발자는 주인공 캐릭터라면 Claude Code, Codex, Grok을 같이 쓰는 조합을 추천해요. 나머지는 구독 하나면 된다고 해요. 처음이라면 가진 것 하나로 먼저 해 보세요.

## 3. 설치하고 한국어로 시키기

Python 3.10 이상이 있어야 하고, Codex CLI가 깔려 있고 로그인돼 있어야 해요. Codex라면 이렇게 깔아요.

```bash
git clone https://github.com/0x0funky/agent-sprite-forge.git
cd agent-sprite-forge
python -m pip install -r requirements.txt
python tools/install_skills.py --apply --host codex

```

Grok은 마지막을 `--host grok`, Antigravity는 `--host agents`로 바꿔요. 맥에서 `python`이 없다고 나오면 `python3`으로 바꾸세요.

**맥에서** `externally-managed-environment` **오류가 나면** 가상환경을 먼저 만드세요. 이 글을 쓴 맥에서도 이 오류가 났어요. 아래 세 줄을 넣은 다음 네 번째 줄(`install_skills.py`)을 이어서 하고, **같은 터미널에서** Codex를 켜면 돼요.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt

```

Claude Code는 플러그인으로 깔아요. 그림을 그릴 Codex, Grok, Antigravity 중 하나도 같은 컴퓨터에 로그인돼 있어야 해요.

```bash
claude plugin marketplace add 0x0funky/agent-sprite-forge --sparse .claude-plugin skills
claude plugin install agent-sprite-forge@agent-sprite-forge
python -m pip install "numpy>=1.26" "Pillow>=10.1" "scipy>=1.11"

```

이 글에서 직접 해 본 건 Codex 설치예요. Grok, Antigravity, Claude Code 명령은 공식 문서에 있는 그대로 옮겼어요.

설치가 끝나면 **새 폴더를 만들어 들어간 다음** `codex`를 켜세요. 설치 전에 켜 둔 대화에서는 스킬이 안 보여요. 그리고 이렇게 시켰어요. 캐릭터와 동작만 바꾸면 돼요.

```text
$generate2dsprite 스킬을 써서 게임 캐릭터를 하나 만들어 줘.

초록 조끼를 입고 빗자루를 든 통통한 편의점 알바 고양이. 옆에서 보는 액션 게임에 쓸 진짜 픽셀 아트이고 오른쪽을 본다. 동작은 두 개, 숨 쉬며 서 있기와 빗자루를 크게 한 번 휘두르기.

조건:
- 중간에 묻지 말고 끝까지 알아서 진행해. 첫 그림도 네가 골라서 승인해.
- 그림은 최대 10장, 영상은 최대 3개까지만 만들어.
- API 키는 쓰지 마. 이 작업 폴더 밖의 파일은 바꾸지 마.
- 결과는 outputs/final 폴더에 동작별 투명 PNG 스프라이트 시트와 미리보기 GIF로 남겨.
- 끝나면 outputs/final/report.md에 한국어로 적어. 만든 그림 수와 영상 수, 동작별 장수와 한 장 크기, 네가 고친 곳, 아직 어색한 곳.
- 그림은 Codex의 그림 기능으로만 그려. Grok이나 Antigravity는 부르지 마.

```

**그림 수를 정해 두는 게 중요해요.** 구독 한도를 쓰는 일이라, 안 정하면 어디까지 그릴지 알 수 없어요.

## 4. 실제로 나온 결과

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798449821975-s9ljag/fig3.png)

&nbsp;


| 항목        | 결과                            |
| --------- | ----------------------------- |
| 걸린 시간     | 3분 11초                        |
| AI가 그린 그림 | 2장 (첫 그림 1장, 자세 6개를 모은 그림 1장) |
| 숨 쉬며 서 있기 | 2장 (한 장은 몸통을 살짝 줄여 만든 것)      |
| 빗자루 휘두르기  | 10장, 1초                       |
| 한 장 크기    | 160x128 픽셀                    |
| 색과 배경     | 16색, 완전히 투명한 배경               |


10장을 다 새로 그린 건 아니에요. 비교해 보니 **서로 다른 장은 7장**이에요. 처음과 끝은 서 있는 장이고, 빗자루를 들 때 쓴 두 장은 내려칠 때 다시 나와요.

**3분은 짧은 편이에요.** 자세 6개를 그림 한 장에 모아 그렸고, 그림을 한 번 더 다듬는 단계는 Codex가 건너뛰었어요. 개발자가 비슷한 수달 캐릭터를 Codex로 만들었을 때는 그림 5장에 13분이 걸렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798449821980-kqrvqw/fig4.png)

&nbsp;

간단한 게임 화면에도 넣어 봤어요. 스페이스를 누르면 빗자루를 휘두르고, 끝나면 다시 서 있는 동작으로 돌아와요. 12장 모두 발바닥 높이가 같아서 동작이 바뀌어도 위아래로 튀지 않아요. 걷기는 안 만들어서 제자리에서만 확인했어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798449821965-ljkodv/fig5.png)

&nbsp;

## 5. 아직 어색한 곳

- **빗자루 길이가 달라져요.** 자세마다 자루 길이가 조금씩 달라요. 두 발 사이 간격도 조금 바뀌어요.
- **한 손이 사라져요.** 빗자루를 똑바로 세운 장면에서는 한 손으로 든 것처럼 보여요.
- **돌아오는 동작이 빨라요.** 바닥을 친 다음 장에서 바로 선 자세가 돼요.
- **숨 쉬기가 작아요.** 두 장뿐이라 살짝 들썩이는 정도예요.

공식 문서도 손과 얼굴은 도구가 판단하지 못하니 직접 보라고 해요. 마음에 안 드는 곳은 "휘두르기 9번째 장의 빗자루 길이를 8번째 장과 맞춰 줘"처럼 **어느 동작의 몇 번째 장, 무엇인지** 짚어서 말해 보세요. 이 글에서는 고치는 것까지는 안 해 봤어요.

## 자주 묻는 질문

**무료인가요?** 도구는 무료예요. 그림은 구독 중인 AI의 사용량을 써요. Codex는 ChatGPT 무료 요금제에서는 그림 기능이 없고, Plus 이상에서는 그림을 만들 때 비슷한 다른 요청보다 사용량이 평균 3배에서 5배 줄어들어요. 정확히 몇 장까지 되는지는 확인하지 못했어요.

**맥에서도 되나요?** 이 글은 맥에서 한 결과예요. 그림 그리기와 시트 만들기는 됐어요. 다만 개발자는 윈도우 11에서만 시험했다고 밝혔으니, 영상이나 Blender 기능은 따로 확인해 보세요.

**만든 그림을 게임에 써도 되나요?** 도구의 MIT 라이선스는 그림에는 적용되지 않아요. 그림을 그린 AI 회사의 약관을 따라야 하니, 출시 전에 확인하세요.

**유니티나 고도에도 넣을 수 있나요?** 결과가 투명 PNG라 스프라이트 시트를 읽는 엔진이면 잘라 쓸 수 있어요. 이 글에서는 웹 화면에만 넣어 봤어요.

## 같이 보면 좋은 글

- [그림 한 장 안 그렸는데 게임이 나왔습니다, 클로드 코드로 도트 게임 만들기 pixelart.studio 사용법](https://develog.develrocket.com/@wnqudgus1234/pixelart-studio-engine-guide)
- [Claude Code 게임 개발 오픈소스 6개, 클로드 코드로 게임 만들 때 넣을 스킬·MCP 비교](https://develog.develrocket.com/@wnqudgus1234/claude-code-game-dev-skills)

> 2026년 12월 28일, Agent Sprite Forge 1.1.2와 Codex CLI 0.177.4로 한 번 만들어 본 결과예요. 다시 시키면 그림과 시간이 달라질 수 있어요.
>
> 참고: [Agent Sprite Forge 저장소](https://github.com/0x0funky/agent-sprite-forge), [AI별 비교](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/which-ai.md), [Codex 요금과 사용량](https://learn.chatgpt.com/docs/pricing), [알려진 제한](https://github.com/0x0funky/agent-sprite-forge/blob/main/docs/known-limitations.md)

&nbsp;
