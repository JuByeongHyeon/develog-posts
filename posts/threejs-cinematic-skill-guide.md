# threejs cinematic skill 사용법, 영상 AI 없이 6초 GIF

> 디벨로그에서 쓴 글 · 2026-12-10
>
> https://develog.develrocket.com/@wnqudgus1234/threejs-cinematic-skill-guide

> **요약**
>
> - threejs cinematic skill(threejs-cinematic-skill-for-agents)은 그림 한 장을 주면 코딩 에이전트가 영화 렌즈로 찍은 것 같은 three.js 실시간 장면과 예고편을 만들게 하는 스킬이에요. 영상 생성 AI가 아니라 코드로 그려요.
> - threejs cinematic skill 설치는 저장소를 받아 `skills/threejs-cinematic-scenes` 폴더를 `~/.claude/skills/`에 복사하면 끝이에요. Codex·Cursor는 AGENTS.md에 한 줄을 더해요.
> - threejs cinematic skill은 무료(MIT)이고, 예제 예고편 「Last Autumn on Earth」 전체 소스가 함께 들어 있어요.

threejs cinematic skill을 쓰려면 스킬 폴더를 `~/.claude/skills/`에 복사하고, Claude Code에 참고 그림을 붙여 「이 그림을 시네마틱 three.js 장면으로 만들어 줘」라고 시키면 돼요. 저는 스킬에 든 예제 예고편을 그래픽 카드 없는 리눅스에서 빌드하고, 스킬의 촬영 도구로 컷 4장(223초 걸림)과 6초짜리 움직이는 GIF(60장, 499초 걸림)를 직접 뽑아 봤어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796857791471-gyjjyh/threejs-cinematic-skill-guide-1.gif)

2026년 12월 10일, 그래픽 카드가 없는 리눅스 Docker 시험 환경에서 해 본 내용이에요. Claude Code에게 그림을 주고 새 장면을 만들게 하는 6번은 직접 못 해 봤고, 그 부분은 공식 README 기준으로 적었어요.

## threejs cinematic skill이란?

threejs cinematic skill은 three.js 장면을 「게임 엔진 화면」이 아니라 「영화 렌즈로 찍은 화면」처럼 보이게 만드는 방법을 코딩 에이전트에게 가르치는 스킬이에요. 필름 렌즈 후처리, 해 질 녘 대기, 부피 구름과 빛내림(god rays), 낡은 금속 재질, 카메라 움직임, 음악에 맞춘 컷 편집까지 숫자로 정해 둔 기본값이 들어 있어요. 이 숫자는 64초짜리 실시간 예고편 「Last Autumn on Earth」(12컷, three.js r187)를 만들며 맞췄고, 그 예고편 소스 전체가 저장소에 같이 있어요.

만든 사람 Michael Heina의 12월 8일 X 소개 글 「Your AI agent can now direct films in @threejs」는 12월 10일 오전 8시 기준 조회 17,314회였어요. 같은 날 아침 저장소 별은 222개였어요.


| 준비물    | 제가 쓴 것                                      |
| ------ | ------------------------------------------- |
| 스킬     | threejs-cinematic-scenes (저장소 커밋 `036ee2a`) |
| Node   | 22.23.5                                     |
| 브라우저   | Chromium 156 (헤드리스 촬영용, Chrome이어도 돼요)       |
| 영상     | ffmpeg 5.1.9 (프레임을 GIF로 묶을 때만)              |
| 그래픽 카드 | 없음 (SwiftShader 소프트웨어 렌더)                   |


## 1. threejs cinematic skill을 설치하려면?

threejs cinematic skill은 저장소를 받아 스킬 폴더 하나를 복사하면 깔려요.

```bash
git clone https://github.com/michaelheina/threejs-cinematic-skill-for-agents
cp -r threejs-cinematic-skill-for-agents/skills/threejs-cinematic-scenes ~/.claude/skills/

```

복사되는 건 SKILL.md 한 장과 참고 문서 11개예요. SKILL.md에는 에이전트 규칙 10개, 작업 순서, 기본값 표가 있고, 구름·지형·재질 같은 자세한 코드는 필요할 때 참고 문서를 열어 보게 돼 있어요.

Codex나 Cursor는 폴더를 프로젝트에 넣고 AGENTS.md(또는 규칙 파일)에 이 한 줄을 더해요.

```text
For cinematic three.js work, follow skills/threejs-cinematic-scenes/SKILL.md and its references.

```

claude.ai에서는 폴더를 zip으로 묶어 Settings → Capabilities → Skills에서 올려요.

## 2. threejs cinematic skill 예제 예고편을 빌드하려면?

threejs cinematic skill 저장소의 예제 폴더에서 두 줄이면 HTML 한 파일이 나와요.

```bash
cd threejs-cinematic-skill-for-agents/example/last-autumn-on-earth
npm install
npm run build

```

```text
added 15 packages in 6s
…
built 1068 KB

```

장면 코드는 1.1MB짜리 `dist/index.html` 한 파일에 다 들어가고, three.js만 인터넷(jsDelivr)에서 불러와요. 아무 정적 서버로 열면 되는데 README는 `npx serve dist`를 써요. 열면 스페이스로 재생·정지, C로 자유 카메라, M으로 소리를 켜고 꺼요.

## 3. threejs cinematic skill 예제 장면을 그림으로 찍으려면?

threejs cinematic skill 예제의 `tools/cams.mjs`는 헤드리스 Chrome(창을 띄우지 않고 뒤에서 도는 Chrome)으로 예고편의 원하는 시각을 그림으로 찍어요. 찍을 컷 이름(`name`)과 예고편 시각(`tt`, 초)을 `shots.json`에 적어요.

```json
[{"name":"01-wide","tt":4.0},
 {"name":"05-orbit","tt":22.0},
 {"name":"08-spiral","tt":35.0},
 {"name":"12-home","tt":60.0}]

```

```bash
CHROME_PATH=/usr/bin/chromium node tools/cams.mjs out/test shots.json 640 274

```

```text
done in 223.0s

```

그래픽 카드 없이 640×274 컷 4장에 223초, 장당 1분쯤 걸렸어요(그래픽 카드가 없으면 먼저 4번처럼 시간 제한을 늘려야 해요). 결과는 `out/test_01-wide.png`처럼 한 장씩 나오고, 4장을 한데 모은 `out/test_sheet.jpg`도 같이 나와요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796857791495-5s1hhc/threejs-cinematic-skill-guide-2.gif)

&nbsp;

해 질 녘 빛이 구름 사이로 번지고, 로켓 탑 금속에 낡은 자국과 붉은 줄이 보여요. 모두 three.js 코드와 셰이더(픽셀 색을 계산하는 작은 프로그램)로 그린 거예요.

## 4. page.goto Timeout 30000ms exceeded가 뜰 때는?

그래픽 카드 없이 threejs cinematic skill 예제의 촬영 도구를 돌리다 이 오류가 나면, 도구 파일에 `page.setDefaultNavigationTimeout(1500000);` 한 줄을 넣어 시간 제한을 늘리면 풀려요. 저도 처음 `cams.mjs`와 `seq.mjs`를 그대로 돌렸을 때 둘 다 페이지를 여는 단계에서 30초 만에 멈췄어요.

```text
page.goto: Timeout 30000ms exceeded.

```

그래픽 카드 대신 CPU로 그리는 소프트웨어 렌더(SwiftShader)로는 페이지 로딩이 Playwright(브라우저를 코드로 움직이는 도구) 기본 시간 30초 안에 안 끝나서예요. 시간 제한을 늘리니 바로 풀렸어요. 도구 파일에서 `page.goto(` 줄보다 앞에(저는 `await page.route(` 줄 바로 앞에) 이 한 줄을 넣어요.

```js
page.setDefaultNavigationTimeout(1500000);

```

저는 장면 준비를 기다리는 `timeout: 900000`도 1500000으로 같이 늘렸어요. 3번의 223초가 이렇게 고친 뒤에 잰 숫자예요.

## 5. threejs cinematic skill 예고편을 GIF로 뽑으려면?

threejs cinematic skill 예제의 `seq.mjs`로 프레임을 연달아 찍고 ffmpeg로 묶으면 GIF가 돼요. `seq.mjs`는 예고편 시간을 일정 간격으로 넘기며 모션 블러를 넣은 프레임을 찍어요. 스킬은 모션 블러 잔상이나 깜빡임처럼 움직일 때만 보이는 문제를 이걸로 확인하라고 해요. 0:20부터 0.1초 간격으로 20장을 찍었어요.

```bash
CHROME_PATH=/usr/bin/chromium node tools/seq.mjs out/seq "tt=20" 20 0.1 640 274

```

```text
done in 156.8s

```

프레임 20장이 157초 만에 나왔고, ffmpeg로 초당 10장 GIF로 묶었어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796857791499-03283b/threejs-cinematic-skill-guide-3.gif)

맨 위의 6초 GIF는 같은 방법으로 0:31부터 60장을 찍은 거예요. 60장에는 499초, 장당 8초쯤 걸렸어요.

```bash
CHROME_PATH=/usr/bin/chromium node tools/seq.mjs out/clip "tt=31" 60 0.1 640 274

```

## 6. Claude Code에서는 어떻게 시키나요?

threejs cinematic skill은 그림을 붙이고 말로 시키면 돼요. README의 예시를 옮기면 이런 식이에요.

- 「이 그림을 threejs-cinematic-scenes 스킬로 시네마틱 실시간 three.js 장면으로 만들어 줘. 21:9, 해 질 녘, 천천히 다가가는 카메라, 필름 그레인. HTML 한 페이지로.」
- 「이 콘셉트 아트로 음악에 맞춘 8컷짜리 40초 예고편을 만들어 줘.」
- 「내 three.js 장면이야. 스킬의 룩 점검을 돌려서 게임처럼 보이는 부분을 고쳐 줘.」

화면 비율, 정지 그림·카메라 움직임·예고편 중 무엇인지, 길이, 음악 여부, 돌릴 기기를 처음에 같이 말하라고 README에 적혀 있어요. 스킬 규칙상 에이전트는 바꿀 때마다 확인 프레임을 찍어 보고, 버전은 덮어쓰지 않고 `versions/` 폴더에 남겨요. 답은 묻는 말의 언어로 해요.

## 설치 전에 알아 둘 점은?

threejs cinematic skill 공개 코드를 따로 검사한 판정은 **괜찮음**이에요. 밖으로 정보를 보내거나 키를 읽는 코드는 없었고, 세 가지만 알고 쓰세요.

- 스킬의 선택 단계인 「AI 참고 루프」는 렌더한 프레임을 바깥 이미지 모델에 보내 실사처럼 다시 그리게 해요. 내 그림을 밖으로 보내기 싫으면 처음에 「외부 업로드·외부 API는 쓰지 마」라고 말해 두세요.
- 예제의 촬영 도구는 Chromium을 보안 격리를 끈 상태(`--no-sandbox`)로 띄워요. 내가 만든 장면에만 쓰세요.
- 예제 의존성은 버전이 고정되지 않은 범위라 설치할 때마다 조금씩 달라질 수 있어요.

## 해 보니

가장 와닿은 건 그래픽 카드 없는 리눅스에서도 영화 같은 컷이 그대로 나왔다는 점이에요. 해 질 녘 빛, 부피 구름, 녹슨 로켓 탑이 모두 코드로 그려지고, 영상 AI는 한 장도 쓰지 않아요. 다만 그래픽 카드 없이는 컷 한 장에 1분쯤, GIF용 연속 프레임은 장당 8초쯤 걸렸고, 처음엔 30초 Timeout부터 풀어야 했어요. 예고편을 실시간으로 보려면 README 말대로 그래픽 카드가 괜찮은 노트북이나 데스크톱이 좋아요.

## 자주 묻는 질문

### Q. threejs cinematic skill은 영상 생성 AI를 쓰나요?

아니요. 장면은 모두 three.js 코드와 셰이더로 그려요. 선택 단계인 AI 참고 루프에서만 이미지 모델에게 프레임을 실사 영화 스틸처럼 다시 그리게 해서 차이를 찾아요.

### Q. threejs cinematic skill은 Codex나 Cursor에서도 쓸 수 있나요?

네. 폴더를 프로젝트에 넣고 AGENTS.md(또는 에이전트 규칙 파일)에 한 줄을 더하면 돼요.

### Q. threejs cinematic skill 라이브 데모는 휴대폰에서도 돌아가나요?

README에 따르면 라이브 데모는 그래픽 카드가 괜찮은 노트북·데스크톱을 권하지만 휴대폰에서도 돌아가요.

### Q. 예제를 열었는데 효과음이 안 나요.

예제 저장소에는 음악 파일(`dist/music-a.mp3`)만 있고, Pixabay 효과음은 라이선스 때문에 빠져 있어요. 예제 README에 적힌 이름의 mp3를 `dist/sfx/`에 넣으면 전체 소리가 나요.

### Q. threejs cinematic skill은 그래픽 카드 없이도 되나요?

컷과 GIF를 찍는 건 돼요. 그래픽 카드 없는 리눅스에서 컷 4장이 223초 걸렸고, 실시간 재생은 README 말대로 그래픽 카드가 괜찮은 노트북·데스크톱이 좋아요.

## 출처

- threejs cinematic skill 저장소: [https://github.com/michaelheina/threejs-cinematic-skill-for-agents](https://github.com/michaelheina/threejs-cinematic-skill-for-agents)
- README 원문: [https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/README.md](https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/README.md)
- SKILL.md 원문: [https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/skills/threejs-cinematic-scenes/SKILL.md](https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/skills/threejs-cinematic-scenes/SKILL.md)
- 예제 README(촬영 도구·컷 목록): [https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/example/last-autumn-on-earth/README.md](https://raw.githubusercontent.com/michaelheina/threejs-cinematic-skill-for-agents/main/example/last-autumn-on-earth/README.md)
- 라이브 데모: [https://www.michaelheina.com/lab/last-autumn-on-earth/](https://www.michaelheina.com/lab/last-autumn-on-earth/)
- 만든 사람의 소개 글(X): [https://x.com/michaelheina/status/2130018306652270807](https://x.com/michaelheina/status/2130018306652270807)

&nbsp;
