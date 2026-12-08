# OpenUI(오픈UI) 사용 방법, LLM 답을 글자 대신 차트·표 화면으로 그리는 생성형 UI를 API 키 없이 띄워 봤어요

> 디벨로그에서 쓴 글 · 2026-12-08
>
> https://develog.develrocket.com/@wnqudgus1234/openui-generative-ui-guide

> **요약**
>
> - OpenUI는 LLM 답을 마크다운 글자 대신 **차트·표·폼 같은 화면 컴포넌트**로 그려 주는 오픈소스(MIT)예요. 모델은 OpenUI Lang이라는 짧은 언어로 답하고, 렌더러가 그걸 받는 대로 화면에 그려요.
> - 해 본 것: CLI로 컴포넌트 라이브러리에서 **시스템 프롬프트 만들기**, LLM 없이 손으로 적은 OpenUI Lang을 **브라우저 번들로 렌더링해 PNG로 찍기**, 스트리밍 중간 화면 보기, Claude Code에 OpenUI 스킬 넣기.
> - 순서: 텔레메트리 끄기 → `openui generate` → 브라우저 번들로 그리기 → (필요하면) `openui create`로 앱 만들기.
> - 버전: `@openuidev/cli` 0.6.3, `lang-core`·`react-lang` 1.3.0, `react-ui` 0.20.3, `browser-bundle` 0.2.4.
> - 가격: 라이브러리는 무료예요. 실제 앱에서 모델을 부르려면 OpenUI Cloud 키(`THESYS_API_KEY`)나 다른 모델 API가 필요해요.

2026년 12월 8일, 리눅스 컨테이너(시험상자, Node 22.23.5)에서 `@openuidev/cli` 0.6.3과 `@openuidev/browser-bundle` 0.2.4로 직접 해 본 내용이에요. 맥에서 한 게 아니라서, 맥 화면이 필요한 단계는 공식 문서 기준으로 적었어요.

## OpenUI란?

OpenUI는 "생성형 UI(Generative UI)"를 만드는 오픈소스예요. 생성형 UI는 AI가 글로 설명하는 대신, 답에 맞는 화면(차트, 표, 입력 폼, 버튼)을 그때그때 만들어 보여 주는 방식이에요.

흐름은 이래요. 내가 쓸 컴포넌트 목록(라이브러리)을 정하면 → 그걸로 시스템 프롬프트를 만들고 → 모델이 OpenUI Lang으로 답하면 → 렌더러가 받는 대로 화면을 그려요. 모델은 내가 허락한 컴포넌트만 쓸 수 있어요.

GitHub 별은 20.5k이고, 12월 8일 GitHub 트렌딩에서 하루 1,306개, 한 주 3,232개 별을 받았어요. React 말고도 Vue, Svelte, Angular, SwiftUI, Jetpack Compose용 렌더러와 Slack·Teams·Discord·Telegram·WhatsApp 메시지로 바꿔 주는 패키지가 있어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683547356-9f5pcc/openui-streaming.gif)

## 준비물과 버전


| 칸       | 제가 쓴 것                                                      |
| ------- | ----------------------------------------------------------- |
| Node.js | 22.23.5 (Docker `node:22-bookworm`)                         |
| CLI     | `@openuidev/cli` 0.6.3                                      |
| 라이브러리   | `@openuidev/react-ui` 0.20.3, `@openuidev/react-lang` 1.3.0 |
| 브라우저 번들 | `@openuidev/browser-bundle` 0.2.4                           |
| 화면 찍기   | Debian `chromium` 156 (헤드리스) + `fonts-noto-cjk`             |
| API 키   | 안 씀                                                         |


## 1. 텔레메트리부터 끄려면?

OpenUI CLI는 기본으로 사용 통계를 보내요. CLI README에 `--no-telemetry`나 `DO_NOT_TRACK=1`로 끈다고 적혀 있어요. 코드·프롬프트·키·명령 출력은 보내지 않는다고 해요.

설치할 때 도는 것도 하나 있어요. 시험상자에서 패키지를 열어 보니 `@openuidev/lang-core` 1.3.0에만 `postinstall`이 있었어요.

```text
lang-core 1.3.0 scripts: {..., "postinstall":"node ./postinstall.cjs", ...}
-- env switches mentioned in postinstall / install telemetry code:
    109 CI
      8 DO_NOT_TRACK
      8 OPENUI_TELEMETRY_DISABLED
      8 remote.origin.url
-- other @openuidev packages: install scripts?
react-lang 1.3.0 install-like scripts: none
react-ui 0.20.3 install-like scripts: none
browser-bundle 0.2.4 install-like scripts: none
cli 0.6.3 install-like scripts: none

```

`browser-bundle`은 `react-lang`에, `react-lang`은 `lang-core`에 기대고 있어서(각 `package.json`의 dependencies), 어느 걸 깔아도 `lang-core`가 같이 들어와 이 스크립트가 돌아요. 저는 터미널에 이걸 먼저 넣고 시작했어요.

```bash
export DO_NOT_TRACK=1

```

`OPENUI_TELEMETRY_DISABLED=1`도 같은 역할이에요. 설치 스크립트를 아예 안 돌리려면 `npm install --ignore-scripts`를 써요.

## 2. CLI가 되는지 확인하기

```bash
npx -y @openuidev/cli@latest --version
npx -y @openuidev/cli@latest --help

```

```text
0.6.3
Usage: openui [options] [command]

Commands:
  create [options] [directory]     Scaffold a generative UI agent with Next.js
                                   and your choice of agent framework
  deploy [options] [dir]           Deploy an OpenUI project
  feedback [options] <message...>  Send anonymous feedback about OpenUI to the
                                   OpenUI team
  generate-api-key [options]       Mint an OpenUI Gateway API key and write it
                                   to a project env file
  generate [options] [entry]       Generate the system prompt + serialized spec
                                   from a library definition
  setup-agent [directory]          Add OpenUI instructions for coding agents to
                                   a project's AGENTS.md

```

(도움말 앞쪽 옵션 설명은 줄였어요.)

## 3. 컴포넌트 라이브러리로 시스템 프롬프트 만들기

모델에게 "이 컴포넌트만 써서 답해"라고 알려 주는 시스템 프롬프트를 CLI가 만들어 줘요. 기본 채팅 라이브러리(`openuiChatLibrary`)를 꺼내는 파일 한 줄을 만들고 `generate`를 돌렸어요.

```bash
mkdir lib && cd lib && npm init -y
npm install @openuidev/react-ui @openuidev/react-lang react react-dom
printf 'export { openuiChatLibrary as library } from "@openuidev/react-ui/genui-lib";\n' > library.ts
npx -y @openuidev/cli@latest generate ./library.ts --out ./system-prompt.txt

```

```text
added 233 packages in 35s
Written System Prompt to /out/system-prompt.txt
Written Library Spec to /out/system-prompt.spec.json

```

나온 프롬프트는 198줄, 26,909바이트였어요. 첫머리는 이렇게 시작해요.

```text
You are an AI assistant that responds using openui-lang, a declarative UI language. Your ENTIRE response must be valid openui-lang code — no markdown, no explanations, just openui-lang.

## Syntax Rules

1. Each statement is on its own line: `identifier = Expression`
2. `root` is the entry point — every program must define `root = Card(...)`
...
6. Arguments are POSITIONAL (order matters, not names).

```

정리하면 OpenUI Lang 규칙은 세 가지예요.

- 한 줄에 `이름 = 식` 하나.
- 첫 줄은 `root = Card([...])`.
- 인자는 이름이 아니라 **순서**로 넣어요. `BarChart(labels, series, variant, xLabel, yLabel)`처럼요.

같이 나온 spec 파일에는 컴포넌트가 84개 들어 있었어요. `Card`, `CardHeader`, `TextContent`, `Table`, `BarChart`, `LineChart`, `PieChart`, `Form`, `Input`, `Select`, `Button`, `FollowUpBlock`, `Tabs`, `Accordion`, `Steps` 같은 것들이에요.

## 4. API 키 없이 OpenUI Lang을 화면으로 그려 보기

LLM이 할 일(OpenUI Lang 쓰기)을 제가 손으로 대신했어요. 오늘 GitHub 주간 트렌딩 숫자를 넣었어요.

```text
root = Card([header, intro, chart, table, follow])
header = CardHeader("이번 주 GitHub에서 뜬 저장소", "2026년 12월 8일 GitHub 주간 트렌딩, 이번 주 받은 별 기준")
intro = TextContent("LLM 없이 손으로 적은 OpenUI Lang 문자열을 렌더러에 넣어 그린 화면이에요.")
chart = BarChart(["orca", "Claude-BugHunter", "awesome-design-md", "superpowers"], [s1], "grouped", "저장소", "이번 주 별")
s1 = Series("이번 주 별", [15240, 7983, 5939, 5642])
table = Table([c1, c2])
c1 = Col("저장소", ["stablyai/orca", "elementalsouls/Claude-BugHunter", "VoltAgent/awesome-design-md", "obra/superpowers"])
c2 = Col("이번 주 별", [15240, 7983, 5939, 5642], "number")
follow = FollowUpBlock([f1, f2])
f1 = FollowUpItem("이 중에 Claude Code용만 다시 보여줘")
f2 = FollowUpItem("설치가 제일 쉬운 건 뭐야?")

```

11줄, 868바이트예요. 이걸 그리는 데는 빌드 없이 쓰는 `@openuidev/browser-bundle`을 썼어요. README는 jsDelivr CDN 주소를 권하는데, 시험상자에서는 CDN이 막혀 있어서 npm으로 받아 로컬 파일을 불렀어요.

```bash
npm install @openuidev/browser-bundle@0.2

```

HTML에는 이 정도만 넣으면 돼요. `window.__OpenUI`에서 렌더러와 라이브러리를 꺼내 쓰는 방식이 README에 나온 사용법이에요.

```html
<link rel="stylesheet" href="node_modules/@openuidev/browser-bundle/dist/openui-styles.css">
<div id="root"></div>
<script src="node_modules/@openuidev/browser-bundle/dist/openui-bundle.min.js"></script>
<script>
  const { React, createRoot, Renderer, openuiChatLibrary } = window.__OpenUI;
  const response = "root = Card([header, intro, chart, table, follow])\n...";
  createRoot(document.getElementById("root")).render(
    React.createElement(Renderer, { response, library: openuiChatLibrary }));
</script>

```

헤드리스 크롬으로 찍었어요.

```bash
chromium --headless=new --no-sandbox --disable-gpu --hide-scrollbars \
  --window-size=900,1150 --virtual-time-budget=8000 \
  --screenshot=/out/openui-full.png file:///tmp/render/full.html

```

```text
52476 bytes written to file /out/openui-full.png
real	0m1.545s

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683319430-6djx86/openui-full.png)

제목, 막대 차트, 표, 후속 질문 두 개가 그대로 나왔어요. 후속 질문 묶음(`FollowUpBlock`)에는 "Related Queries"라는 영어 제목이 자동으로 붙었어요. 번들 파일 크기는 `openui-bundle.min.js` 3,235,484바이트, `openui-styles.css` 396,606바이트였어요.

## 5. 스트리밍 중간에는 화면이 어떻게 보일까?

모델 답은 한 번에 오지 않고 조금씩 와요. 앞의 3줄만 도착했다고 치고 같은 방법으로 찍어 봤어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683319463-53iluo/openui-half.png)

&nbsp;

에러 없이 제목과 설명만 먼저 나왔어요. 아직 정의가 안 온 `chart`, `table`, `follow`는 비어 있다가 뒷줄이 오면 채워지는 구조예요. 시스템 프롬프트에도 "`root = Card(...)`를 첫 줄에 써야 화면 뼈대가 바로 뜬다"고 적혀 있어요.

## 6. 새 앱을 만들려면? (`openui create`)

README의 빠른 시작 명령은 이거예요.

```bash
npx @openuidev/cli@latest create --name genui-chat-app

```

시험상자에서는 이 단계가 안 됐어요. 이유: 템플릿 목록을 받아 오다 이렇게 멈추고 폴더가 만들어지지 않았어요. 시험상자 인터넷이 GitHub 내려받기 일부만 허용해서 생긴 문제로 보여요.

```text
Fetching templates/templates.json failed (CHECKOUT_FAILED); retrying in 1s (attempt 2/3)...

```

공식 문서 기준으로는 이렇게 진행돼요.

- Next.js 앱을 만들고, 에이전트 프레임워크는 `langgraph`(기본), `vercel-ai-sdk`, `vercel-eve` 중에서 골라요.
- 뼈대를 만드는 데는 계정이나 키가 필요 없어요. 마지막에 Thesys 로그인을 하면 `THESYS_API_KEY`를 `.env`에 넣어 주고, `Esc`를 누르면 키 없이 끝나요. 키는 나중에 `openui generate-api-key`로 넣을 수 있어요.
- 코딩 에이전트처럼 대답할 사람이 없을 때는 기본값으로 만들고 개발 서버는 띄우지 않아요.

## 7. Claude Code에 OpenUI 스킬 넣기

OpenUI는 코딩 에이전트용 스킬도 따로 내놨어요. 프로젝트 폴더에서 이렇게 넣었어요(skills CLI 텔레메트리는 `DISABLE_TELEMETRY=1`로 껐어요).

```bash
DISABLE_TELEMETRY=1 npx -y skills add thesysdev/skills --skill openui -a claude-code -y

```

```text
◇  Installed 1 skill ───────────╮
│  ✓ openui (copied)            │
│    → ./.claude/skills/openui  │
└  Done!  Review skills before use; they run with full agent permissions.

```

`.claude/skills/openui/`에 `SKILL.md` 1개와 `references/` 문서 19개(`openui-lang.md`, `component-library.md`, `new-app.md`, `deploy.md`, `direct-provider.md` 등)가 들어왔어요. 스크립트나 훅 파일은 없었어요. 설치에 2초가 안 걸렸어요.

## 설치 전에 알아 둘 점

설치 명령과 패키지 코드를 공개 원문으로 따로 읽어 봤어요(판정: **주의**). 키나 쿠키를 빼 가는 코드는 없었어요. 다만 이 네 가지는 알고 쓰는 게 좋아요.

- **텔레메트리가 두 군데 기본으로 켜져 있어요.** CLI 사용 통계, 그리고 `lang-core` 설치 때 도는 `postinstall`이에요. 위 1단계처럼 `DO_NOT_TRACK=1`을 먼저 넣어 두세요.
- **기본 템플릿은 OpenUI Cloud(Thesys)를 써요.** `create`로 만든 앱은 Thesys 키(`THESYS_API_KEY`)로 모델을 불러요. 다른 모델 API를 직접 쓰려면 스킬의 `direct-provider.md` 안내를 먼저 읽어 보세요.
- **스킬은 OpenUI Gateway 쪽으로 이끌어요.** `SKILL.md` 규칙에 "모델 호출은 OpenUI Gateway(OpenUI Cloud)로 보내라"가 있고, 다른 모델 회사를 말해도 Gateway를 거친 BYOK(내 키 가져오기)를 권하게 돼 있어요. 배포 안내(`deploy.md`)도 들어 있으니, 내 컴퓨터에서만 써 볼 거라면 Claude Code에 처음부터 "배포하지 마"라고 말해 두세요. 피드백은 문구를 보여 주고 내가 "예"라고 해야 보내게 돼 있어요.
- `feedback` **명령은 텔레메트리를 꺼도 보내져요.** CLI README에 그렇게 적혀 있어요. 메시지에 키·코드·개인 정보를 넣지 마세요.

## OpenUI Lang이 JSON보다 토큰을 덜 쓴다는데?

README의 벤치마크(GPT-5 인코더, tiktoken) 기준으로, 표·차트·폼 등 7가지 화면을 합치면 OpenUI Lang이 4,800토큰, Vercel JSON-Render가 10,180토큰이었어요(52.8% 적음). 화면 하나로는 최대 67%까지 줄었다고 해요. 이 숫자는 프로젝트가 직접 잰 값이고, 저는 따로 재 보지 않았어요.

## 직접 해 보고 느낀 점

- **LLM 없이도 화면을 먼저 확인할 수 있다**: 키 없이 OpenUI Lang 11줄만으로 차트와 표가 나왔어요. 컴포넌트를 고르고 모양을 미리 보는 단계는 모델 비용 없이 해 볼 수 있어요.
- **순서 인자라 손으로 쓰긴 헷갈린다**: `BarChart`의 다섯 번째 칸이 y축 이름이라는 건 생성된 시스템 프롬프트를 보고서야 알았어요. 사람이 쓰기보다 모델이 쓰게 만든 언어예요.
- **스트리밍 중간 화면이 깔끔하다**: 3줄만 넣어도 에러 없이 제목부터 떴어요. 채팅창에서 답이 오는 동안 빈 화면이 덜 보이겠다는 느낌이었어요.
- **시간**: 시스템 프롬프트 만들기는 패키지 설치 35초 포함 1분이 안 걸렸고, 화면 한 장 찍는 데 1.5초였어요. 막힌 곳은 `create` 하나였어요.

## 자주 묻는 질문

### Q. OpenUI는 무료인가요?

네. 저장소는 MIT 라이선스이고 npm 패키지도 무료예요. 다만 `create`로 만든 기본 앱은 OpenUI Cloud(Thesys) 키로 모델을 부르니, 모델 사용료는 그쪽 요금을 따라요.

### Q. OpenAI나 Claude 같은 다른 모델로도 쓸 수 있나요?

README의 흐름은 `generate`로 만든 시스템 프롬프트를 내가 고른 모델에 보내는 방식이에요. 스킬 안에도 모델 회사에 바로 붙이는 안내(`direct-provider.md`)가 따로 있어요. 다만 스킬 규칙은 OpenUI Gateway를 거치는 쪽을 먼저 권해요. 이번엔 실제 모델 연결은 안 해 봤어요.

### Q. React를 안 쓰면 못 쓰나요?

쓸 수 있어요. README 기준으로 Vue(`@openuidev/vue-lang`), Svelte(`@openuidev/svelte-lang`), Angular(`@openuidev/angular-lang`), SwiftUI, Jetpack Compose 렌더러가 있어요. 빌드 없이 스크립트 파일 하나로 쓰려면 이번에 쓴 `@openuidev/browser-bundle`을 써요.

### Q. 화면이 안 그려지고 비어 있을 때는?

첫 줄이 `root = Card([...])`인지, `root` 말고 다른 이름이 모두 어딘가에서 쓰이는지 보세요. 시스템 프롬프트에 "어디서도 안 쓰인 변수는 조용히 버려진다"고 적혀 있어요. 인자를 `direction: "row"`처럼 이름으로 쓰면 깨진다는 것도 같이 적혀 있어요.

### Q. 텔레메트리는 어떻게 끄나요?

터미널에서 `export DO_NOT_TRACK=1`을 먼저 실행하세요. CLI는 `--no-telemetry`, 설치 스크립트는 `OPENUI_TELEMETRY_DISABLED=1`이나 `npm install --ignore-scripts`로도 막을 수 있어요.

## 출처

- [OpenUI (GitHub)](https://github.com/thesysdev/openui)
- [@openuidev/cli README](https://github.com/thesysdev/openui/tree/main/packages/openui-cli)
- [@openuidev/browser-bundle README](https://github.com/thesysdev/openui/tree/main/packages/browser-bundle)
- [OpenUI 에이전트 스킬 (thesysdev/skills)](https://github.com/thesysdev/skills/tree/main/skills/openui)
- [OpenUI 공식 문서](https://www.openui.com/docs)

&nbsp;
