# Claude Code 게임 개발 오픈소스 6개, 클로드 코드로 게임 만들 때 넣을 스킬·MCP 비교

> 디벨로그에서 쓴 글 · 2026-12-14
>
> https://develog.develrocket.com/@wnqudgus1234/claude-code-game-dev-skills

> **요약**
>
> - Claude Code로 게임을 만들 때 많이 쓰는 오픈소스 6개를 한 글에 모았어요. 스킬 묶음 4개, 게임 엔진을 직접 조작하는 MCP·플러그인 2개예요.
> - 엔진 없이 브라우저 게임부터 만들려면 **Claude Code Game Studios**, 이미 쓰는 엔진이 있으면 **GameDev Agent Skills**가 시작하기 쉬워요.
> - Godot·Unreal 에디터를 Claude Code가 직접 만지게 하려면 **Godot AI**, **Unreal Engine Skills for Claude Code**를 봐요.
> - 6개 모두 무료 오픈소스예요(5개는 MIT, GameDev Agent Skills는 Apache 2.0). 다만 그림·3D·소리를 만드는 단계는 유료 API 키나 NVIDIA GPU가 필요한 것도 있어요.
> - 2026년 12월 8일, 리눅스 컨테이너(시험상자)에서 6개 저장소를 직접 내려받아 스킬·에이전트·훅 개수를 세고, 스킬 2개는 실제로 설치해 봤어요.

## Claude Code로 게임 만들 때 뭐가 막힐까?

Claude Code에 "게임 만들어 줘"라고 하면 돌아가는 데모는 금방 나와요. 막히는 건 그다음이에요.  
"**문제는 제작이 아니라 내가 뭘 시킬 수 있는지 모른다는 것**"이라고 적었어요.

오늘 고른 6개는 이 빈칸을 채워요. 엔진마다 알아야 할 함정, 스스로 화면을 찍어 보고 고치는 순서, 에디터를 직접 만지는 도구를 Claude Code에 미리 넣어 두는 거예요.

스킬은 Claude Code가 필요할 때 꺼내 읽는 작업 설명서 폴더예요.  
MCP는 Claude Code가 다른 프로그램(여기서는 게임 엔진 에디터)을 만질 수 있게 이어 주는 연결 방식이에요.

## 한눈에 비교

<table><colgroup><col width="55"><col><col width="255"><col width="78"><col><col></colgroup><tr><th width="55"><p>#</p></th><th><p>이름</p></th><th width="255"><p>무엇</p></th><th width="78"><p>GitHub 별 (12/8)</p></th><th><p>설치</p></th><th><p>꼭 필요한 것</p></th></tr><tr><td><p>1</p></td><td><p>Claude Code Game Studios</p></td><td><p>게임 스튜디오 템플릿 (에이전트 49개, 스킬 75개)</p></td><td><p>42.5k</p></td><td><p><code>git clone</code> 후 <code>claude</code></p></td><td><p>Git, Python 3, Bash</p></td></tr><tr><td><p>2</p></td><td><p>Awesome GameDev Agent Skills</p></td><td><p>엔진 12개용 스킬 79개 + 라우터</p></td><td><p>13.8k</p></td><td><p><code>npx skills add</code></p></td><td><p>Node.js</p></td></tr><tr><td><p>3</p></td><td><p>Godogen</p></td><td><p>엔진 고르기·에셋 만들기 스킬 2개</p></td><td><p>7.6k</p></td><td><p><code>npx skills add</code></p></td><td><p>Node.js (에셋은 키나 GPU)</p></td></tr><tr><td><p>4</p></td><td><p>Three.js Game Skills</p></td><td><p>웹 3D 게임용 스킬 10개</p></td><td><p>3.5k</p></td><td><p><code>npx skills add</code></p></td><td><p>Node.js</p></td></tr><tr><td><p>5</p></td><td><p>Godot AI</p></td><td><p>Godot 에디터용 MCP (도구 46개)</p></td><td><p>4k</p></td><td><p>Godot 애드온 + MCP</p></td><td><p>Godot 4.7 이상, uv</p></td></tr><tr><td><p>6</p></td><td><p>Unreal Engine Skills for Claude Code</p></td><td><p>Unreal 에디터용 공식 플러그인</p></td><td><p>2.1k</p></td><td><p><code>/plugin install</code></p></td><td><p>Unreal Editor (MCP 플러그인 켬)</p></td></tr></table>

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683607345-jhhu09/game-repos-6.gif)

## 1. Claude Code Game Studios — 한 줄 아이디어로 브라우저 게임 첫 판까지

**무엇**: Claude Code 프로젝트를 게임 스튜디오처럼 꾸민 템플릿이에요. 이 저장소를 복사한 폴더에서 Claude Code를 열고 `/prototype 해 질 녘에만 희귀 물고기가 무는 낚시 게임`처럼 말하면, 질문 한 바퀴 → 한 쪽짜리 기획서(`design/game-brief.md`) → 더블클릭으로 열리는 브라우저 게임(`prototypes/{이름}/`) 순서로 진행된다고 README에 적혀 있어요. 만든 게임은 헤드리스 브라우저로 키를 눌러 보고 화면을 찍어 확인한 뒤 넘겨준대요.

**왜 떴나**: 별 42.5k로 오늘 고른 것 중 가장 많아요. 최신 릴리스는 11월 9일 v1.3.0 「make me a game」이고, README 첫머리가 기획 문서가 아니라 `/prototype`으로 놀 수 있는 게임부터 만드는 흐름이에요.

**설치** (README 기준):

```bash
git clone https://github.com/Donchitos/Claude-Code-Game-Studios.git my-game
cd my-game
claude

```

그다음 Claude Code 안에서 `/prototype {아이디어}`나 `/start`를 입력해요. 꼭 저장소 맨 위 폴더(`CLAUDE.md`, `project.yaml`이 있는 곳)에서 `claude`를 실행해야 훅과 권한 규칙이 켜진대요.

**직접 세어 본 것** (시험상자, 커밋 `abc0de7`, 2026-11-09):

```text
agents (.claude/agents/*.md): 49
skills (.claude/skills/*/): 78
hooks (.claude/hooks/*): 18
rules (.claude/rules/*): 14
-- hook events in .claude/settings.json:
SessionStart, PreToolUse, PostToolUse, Notification, PreCompact, Stop, SubagentStart, SubagentStop
defaultMode: default
deny rules: 130

```

스킬 폴더가 78개인 건 README 설명대로 스킬 75개에 옛 이름 3개가 더해져서예요. 훅 스크립트 18개는 이벤트 훅 15개와 보조 스크립트 3개예요.

**써 볼 만한 사람**: 엔진을 아직 안 정했고, 일단 브라우저에서 돌아가는 걸 보고 싶은 사람. 나중에 `/setup-engine godot 4.7`처럼 엔진을 고를 수 있어요(Godot 4, Unity, Unreal 5, 웹).

## 2. Awesome GameDev Agent Skills — 엔진 12개, 스킬 79개를 라우터가 골라 줘요

**무엇**: 게임 개발용 스킬 79개와 라우터 하나를 묶은 모음이에요. 만들 게임을 말하면 라우터가 맞는 스킬 2~3개를 먼저 불러온 뒤 코드를 쓰게 한다고 README에 적혀 있어요. Godot, Unity, Unreal, Roblox, three.js, Phaser 등 엔진 12개를 다뤄요.

**왜 떴나**: 별 13.8k. 12월 7일에도 커밋이 올라왔어요. 한국어로는 Threads에 소개 글이 하나(11월 22일) 있었어요.

**설치** (README 기준):

```bash
npx skills add gamedev-skills/awesome-gamedev-agent-skills

```

**직접 세어 본 것** (시험상자, 커밋 `38c4a02`, 2026-12-07): `SKILL.md` 파일이 80개였어요. `skills/` 아래 폴더는 `godot`, `unity`, `unreal`, `web-engines`, `ebitengine`, `other-engines`, `genres`, `disciplines`, `workflows`로 나뉘어 있어요.

**엔진 하나만 쓴다면**: README는 스킬이 이미 많은 사람에게 `router`와 내 엔진 스킬만 넣으라고 권해요. Claude Code는 스킬 목록에 컨텍스트 창의 1%만 쓰기 때문에 79개를 다 넣으면 목록이 잘릴 수 있대요. 저는 라우터만 프로젝트에 넣어 봤어요.

```bash
DISABLE_TELEMETRY=1 npx -y skills add gamedev-skills/awesome-gamedev-agent-skills --skill router -a claude-code -y

```

```text
◇  Installed 1 skill ───────────╮
│  Router                       │
│  ✓ router (copied)            │
│    → ./.claude/skills/router  │
└  Done!  Review skills before use; they run with full agent permissions.

```

3.3초 만에 `.claude/skills/router/` 아래 `SKILL.md`, `agents/`, `references/`가 들어왔어요. `DISABLE_TELEMETRY=1`은 skills CLI가 기본으로 보내는 사용 통계를 끄는 설정이에요.

**써 볼 만한 사람**: 이미 Unity나 Godot으로 만들고 있는데, Claude Code가 엔진 버전에 안 맞는 코드를 자꾸 쓰는 사람.

## 3. Godogen — 엔진 고르기부터 에셋 만들기까지 스킬 2개

**무엇**: 스킬이 딱 2개예요. `engine-guide`는 Godot(C#·GDScript), Bevy, Babylon.js, three.js, HTML 가운데 무엇을 고를지와 헤드리스로 화면·영상을 찍는 법, 에러 없이 망가지는 함정을 알려 줘요. `asset-gen`은 이미지·스프라이트·3D·효과음·목소리를 만드는 방법을 담고 있어요.

**왜 떴나**: 별 7.6k. README에 "에이전트가 스스로 잘하게 된 건 덜어 내고, 혼자 빨리 못 알아내는 것만 남겼다"는 방향이 적혀 있어요.

**설치** (README 기준):

```bash
npx skills add htdt/godogen

```

라우터를 넣은 같은 프로젝트에 `DISABLE_TELEMETRY=1 npx -y skills add htdt/godogen -a claude-code -y`로 넣어 보니 1.1초 만에 이렇게 들어왔어요. 엔진별 안내가 파일 하나씩 따로 있어요.

```text
.claude/skills/asset-gen/SKILL.md
.claude/skills/asset-gen/api.md
.claude/skills/asset-gen/motion.md
.claude/skills/asset-gen/scripts
.claude/skills/engine-guide/SKILL.md
.claude/skills/engine-guide/babylon.md
.claude/skills/engine-guide/bevy.md
.claude/skills/engine-guide/godot-gdscript.md
.claude/skills/engine-guide/godot.md
.claude/skills/engine-guide/html.md
.claude/skills/engine-guide/setup.md
.claude/skills/engine-guide/threejs.md

```

**돈이 드는 부분**: 그림·3D를 유료 API로 만들려면 `OPENAI_API_KEY`(이미지, 권장), `XAI_API_KEY`, `GEMINI_API_KEY`(또는 `GOOGLE_API_KEY`), `TRIPO_API_KEY` 중 필요한 키를 환경 변수로 넣어요. NVIDIA GPU가 있으면 3D·소리·목소리를 내 컴퓨터에서 무료로 만들 수 있대요. 예산을 말하지 않으면 첫 유료 호출 전에 물어본다고 적혀 있어요.

**써 볼 만한 사람**: 엔진을 정하지 못했고, 그림·소리까지 한 번에 붙여 보고 싶은 사람.

## 4. Three.js Game Skills — 웹 3D 게임 전용 스킬 10개

**무엇**: three.js로 브라우저 3D 게임을 만들 때 쓰는 스킬 10개예요. 시험상자에서 세어 보니 이렇게 나뉘어 있었어요.

```text
threejs-3d-generator
threejs-aaa-graphics-builder
threejs-aaa-vfx-builder
threejs-audio-generator
threejs-debug-profiler
threejs-game-director
threejs-game-ui-designer
threejs-gameplay-systems
threejs-image-generator
threejs-qa-release

```

**왜 떴나**: 별 3.5k. 그래픽·이펙트·UI·QA까지 역할별로 나뉘어 있어서 "웹 게임인데 너무 밋밋하다"는 고민에 맞아요.

**설치** (README 기준, Claude Code용 전부):

```bash
npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a claude-code -g -y

```

**써 볼 만한 사람**: 엔진 설치 없이 웹에서 바로 도는 3D 게임을 만들고 싶은 사람.

## 5. Godot AI — Godot 에디터를 Claude Code가 직접 만져요

**무엇**: Godot 에디터와 MCP 클라이언트(Claude Code 등)를 실시간으로 잇는 MCP 서버예요. 도구 46개, 작업 120가지 이상으로 씬을 만들고 노드·스크립트를 고치고 시그널을 잇고 UI·머티리얼·애니메이션·파티클을 설정한다고 README에 적혀 있어요.

**왜 떴나**: 별 4k. 12월 7일에도 커밋이 올라왔어요.

**설치** (README 기준): Godot 4.7 이상과 uv가 필요해요. Godot의 AssetLib 탭이나 GitHub 릴리스에서 애드온을 받아 `your-project/addons/godot_ai/`에 넣고 켠 뒤, MCP 클라이언트를 연결해요. 다만 2026년 9월 패키징 문서에는 AssetLib에 이전 v3판을 남긴다고 적혀 있어서, 최신판(v4.5.3, 12월 7일)은 GitHub 릴리스에서 받는 게 확실해요. 에디터 화면이 필요한 단계라 이번엔 직접 해 보지 않았어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683607340-b9m8ie/godot-ai-v4.5.3-assets.png)

**써 볼 만한 사람**: Godot을 쓰는데, Claude Code가 `.tscn` 파일을 손으로 고치다 씬을 깨뜨린 적이 있는 사람.

## 6. Unreal Engine Skills for Claude Code — Epic Games가 올린 Unreal 플러그인

**무엇**: GitHub의 EpicGames 계정에 올라온 Claude Code 플러그인이에요. Unreal 에디터의 MCP 서버를 통해 30개가 넘는 툴셋(액터, 블루프린트, 머티리얼, Niagara, 시퀀서, 위젯, 자동 테스트 등)을 Claude Code가 쓰게 해요. 시험상자에서 보니 스킬 3개(`unreal-mcp`, `unreal-skill`, `create-toolset`)와 `SessionStart` 훅 하나가 들어 있었어요.

**왜 떴나**: 별 2.1k. 엔진을 만든 회사 계정에서 나온 Claude Code 플러그인이라는 점이 컸어요.

**설치** (README 기준, Claude Code 안에서):

```text
/plugin install unreal-engine-skills-for-claude-code@claude-plugins-official

```

공식 마켓플레이스가 안 보이면 `/plugin marketplace add anthropics/claude-plugins-official`을 먼저 해요. Unreal 에디터에서 ModelContextProtocol·AllToolsets 플러그인을 켜고 콘솔에서 `ModelContextProtocol.StartServer`를 실행해야 도구가 보여요. 기본 포트는 8000이에요.

**써 볼 만한 사람**: Unreal 5로 작업하고, 블루프린트·머티리얼 반복 작업을 맡기고 싶은 사람.

## 어떤 걸 골라야 할까요?


| 내 상황                              | 먼저 볼 것                      |
| --------------------------------- | --------------------------- |
| 엔진 없음, 일단 놀 수 있는 게임부터             | 1번 Claude Code Game Studios |
| 웹 3D 게임                           | 4번 Three.js Game Skills     |
| Unity·Godot·Roblox 등 이미 쓰는 엔진이 있음 | 2번 GameDev Agent Skills     |
| 엔진도 에셋도 같이 고민 중                   | 3번 Godogen                  |
| Godot 에디터를 직접 조작                  | 5번 Godot AI                 |
| Unreal 에디터를 직접 조작                 | 6번 Unreal Engine Skills     |


스킬(1~~4번)과 에디터 연결(5~~6번)은 겹치지 않아서 같이 써도 돼요. 예를 들어 Godot이면 2번이나 3번으로 엔진 지식을 넣고, 5번으로 에디터를 만지게 하는 식이에요.

고른 기준: 12월 4일 X에서 좋아요 4.8천, 북마크 9.2천을 받은 「AI로 게임 만들 때 쓸 무료 오픈소스 20개」 목록 가운데, Claude Code에 바로 붙는 것만 골랐어요. 스킬 묶음 4개는 2026년 12월 8일 GitHub 별 순서로, 엔진 에디터 연결 2개는 뒤에 따로 놓았어요.

## 설치 전에 확인할 점

설치 스크립트와 스킬 코드를 공개 원문으로 따로 읽어 봤어요. 6개 모두 키나 쿠키를 빼 가는 코드는 없었어요. 판정은 2번만 「괜찮음」, 나머지는 「주의」예요. 알고 쓰면 좋은 점을 적어요.

- **skills CLI 사용 통계**: `npx skills add`는 기본으로 사용 통계를 보내요. 앞에 `DISABLE_TELEMETRY=1`을 붙이면 꺼져요.
- **1번 Game Studios (주의)**: 저장소 맨 위에서 `claude`를 열면 훅 15개가 세션 시작·도구 호출마다 자동으로 돌아요. 바깥으로 나가는 건 `update-check.sh`가 GitHub API(`api.github.com`)에 최신 릴리스 번호를 묻는 것 하나였어요. 끄려면 `/project-settings --local updates.check=false`를 써요. 그날의 `main` 대신 버전을 고정하려면 `git clone --branch v1.3.0 ...`처럼 태그를 붙여요.
- **2번 GameDev Agent Skills (괜찮음)**: 마크다운 스킬과 로컬 보조 스크립트뿐이고 훅·MCP 설정은 없었어요. 스킬이 많으니 엔진 하나만 쓰면 `router`와 그 엔진만 넣는 게 좋아요.
- **3번 Godogen (주의)**: 고른 엔진과 도구(Godot, ffmpeg 등)를 에이전트가 최신판으로 직접 설치해요. 유료 API 키를 넣으면 실제 돈이 나가니, 처음에 "무료로만" 같은 예산을 말해 두세요.
- **4번 Three.js Game Skills (주의)**: README 명령의 `-g -y`는 10개 스킬을 묻지 않고 내 모든 프로젝트(`~/.claude/skills`)에 넣어요. 한 프로젝트에서만 쓰려면 `-g`를 빼요. README는 API 키를 `~/.zshrc`에 넣으라고 안내하는데, 그러면 모든 프로그램이 키를 보게 되니 필요할 때만 넣는 걸 권해요.
- **5번 Godot AI (주의)**: 연결은 내 컴퓨터 안(`127.0.0.1`)에서만, 실행마다 바뀌는 토큰으로 이뤄져요. 대신 알아 둘 게 세 가지 있어요.
  - 에디터가 `uvx`로 Python 서버(PyPI `godot-ai`)를 띄우고, 첫 실행 때 필요한 패키지를 자동으로 받아요. 직접 쓰는 패키지는 버전이 고정돼 있어요.
  - 익명 사용 통계가 기본으로 켜져 있어요. 도구 이름·성공 횟수·OS·Godot 버전·프로젝트 이름 해시를 보내고, 코드·씬 내용·파일 경로는 안 보낸다고 문서에 적혀 있어요. 끄려면 dock의 Clients & Settings → Settings에서 Telemetry를 끄고 Apply & Restart Server를 누른 뒤 Configure를 한 번 더 눌러요. 환경 변수 `GODOT_AI_DISABLE_TELEMETRY=true`로도 꺼져요.
  - dock의 Configure 버튼은 `claude mcp add --scope user`로 **모든 프로젝트에 등록**해요. 한 프로젝트에서만 쓰려면 Godot 설정 `godot_ai/mcp_client_scope`를 `project`로 바꿔요. AI가 GDScript를 쓰고 게임을 실행까지 하니 시작 전에 커밋해 두세요.
- **6번 Unreal 플러그인 (주의)**: 플러그인 자체는 마크다운 스킬 3개와, 세션 시작 때 지금 폴더가 Unreal 프로젝트인지 파일 이름만 확인하는 훅 하나예요. 바깥 접속은 없었어요. 주의할 건 연결되는 Unreal 에디터 MCP 서버 쪽이에요. README Security 절에 따르면 서버는 `localhost:8000`에 Origin 검사만 하고 열리고, `execute_tool_script`로 에디터 안에서 Python을 마음대로 돌릴 수 있어요. README도 `--dangerously-skip-permissions`로 쓰지 말고, 오래 맡기기 전에 저장·커밋하라고 해요. 출처를 모르는 Unreal 프로젝트를 열 때는 그 프로젝트에 든 스킬 지시도 Claude Code가 따르게 된다는 점을 기억해 두세요.
- **5번과 6번을 같이 쓴다면**: 둘 다 기본 포트가 8000이라 부딪쳐요. Unreal 쪽을 `ModelContextProtocol.StartServer` 뒤에 다른 포트 번호를 붙여 띄워요.

## 직접 해 보고 느낀 점

- **"뭘 시킬지"를 대신 정리해 준다**: 6개 모두 결국 Claude Code에게 엔진별 함정과 확인 순서를 미리 쥐여 주는 도구였어요. Threads에서 본 고민에 가장 직접 답하는 건 스킬 쪽(1~4번)이에요.
- **규모 차이가 크다**: 같은 "게임 스킬"인데 Godogen은 스킬 2개, Game Studios는 에이전트 49개·스킬 75개·훅 15개예요. 가볍게 시작하려면 작은 쪽부터 넣는 게 좋아요.
- **에디터 연결은 에디터가 켜져 있어야 한다**: 5·6번은 컨테이너에서 내려받기까지만 됐어요. 실제 조작은 Godot·Unreal 에디터를 띄운 내 컴퓨터에서 해야 해요.
- **설치 자체는 몇 초**: 라우터 스킬은 3.3초, Godogen 스킬 2개는 1.1초 만에 들어왔어요. 시간이 드는 건 설치가 아니라 엔진·에셋 도구를 준비하는 쪽이에요.

## 자주 묻는 질문

### Q. Claude Code로 게임을 만들 수 있나요?

네. 별도 도구 없이도 간단한 브라우저 게임은 나와요. 위 스킬들은 엔진 선택, 화면 확인, 에셋 만들기처럼 혼자 하면 자주 막히는 단계를 채워 줘요.

### Q. 무료로 쓸 수 있나요?

6개 저장소 모두 오픈소스라 무료예요(5개 MIT, GameDev Agent Skills는 Apache 2.0). Claude Code 사용료는 따로 들고, Godogen·Three.js Game Skills의 그림·3D·소리 생성은 유료 API 키를 쓰는 경로가 있어요.

### Q. 게임 엔진을 꼭 설치해야 하나요?

아니요. 1번과 4번은 브라우저(웹)에서 도는 게임부터 만들 수 있어요. 5번(Godot AI)과 6번(Unreal)은 해당 엔진 에디터가 꼭 필요해요.

### Q. 여러 개를 같이 설치해도 되나요?

네. 한 프로젝트에 2번 라우터와 3번 Godogen을 같이 넣어 봤는데 폴더가 겹치지 않고 들어왔어요. 다만 1번은 템플릿 폴더라 다른 프로젝트에 섞기보다 새 폴더로 시작하는 게 깔끔해요.

### Q. 블렌더(Blender)로 3D 모델도 만들 수 있나요?

Godogen의 `asset-gen`에는 정확한 3D가 필요할 때 Blender를 쓴다고 적혀 있어요. 다만 오늘 고른 6개 가운데 블렌더 화면을 Claude Code가 직접 조작하게 해 주는 도구는 없어요.

## 출처

- [Claude Code Game Studios (GitHub)](https://github.com/Donchitos/Claude-Code-Game-Studios)
- [Awesome GameDev Agent Skills (GitHub)](https://github.com/gamedev-skills/awesome-gamedev-agent-skills)
- [Godogen (GitHub)](https://github.com/htdt/godogen)
- [Three.js Game Skills (GitHub)](https://github.com/majidmanzarpour/threejs-game-skills)
- [Godot AI (GitHub)](https://github.com/hi-godot/godot-ai)
- [Unreal Engine Skills for Claude Code (GitHub)](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)
- [X 원글: AI로 게임 만들 때 쓸 무료 오픈소스 20개 (@double_burger_2, 2026-12-04)](https://x.com/double_burger_2/status/2128762823241277481)

&nbsp;
