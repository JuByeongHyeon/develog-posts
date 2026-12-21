# Sculta(옛 Forma) MCP 설정 방법, 블렌더 없이 3D 부품·PNG까지

> 디벨로그에서 쓴 글 · 2026-12-04
>
> https://develog.develrocket.com/@wnqudgus1234/forma-3d-mcp-setup-guide

> **요약**
>
> - Sculta(옛 이름 Forma)는 AI 에이전트가 3D 부품을 만들도록 만든 가벼운 3D 모델링 엔진이에요. 블렌더 없이 짧은 한 줄 문법으로 모양을 만들어요.
> - npm 한 줄로 부품을 만들고 PNG·GLB·SVG로 내보낸 뒤, Claude Code에 MCP 서버로 연결해 `✔ Connected`까지 확인했어요.
> - 순서: npx로 맛보기 → 버전 고정해서 설치 → `claude mcp add` → 연결 확인
> - 버전: sculta-3d 0.4.7, Claude Code 2.1.352, Node v22.24.0 (12월 18일 다시 확인)
> - Node가 없으면 0.4.7부터 나온 설치 스크립트로 `sculta`·`sculta-mcp`를 바로 깔 수 있어요.
> - 가격: 무료(GPL-3.0). API 키도 GPU도 필요 없어요.

**12월 18일 추가:** forma-3d가 sculta-3d로 이름이 바뀌어서, 새 패키지 0.4.7로 처음부터 다시 해 봤어요. 설치·연결 명령을 새 이름으로 바꾸고, Node 없이 까는 방법과 내보내기 폴더를 막는 `--root` 옵션을 더했어요. 옛 forma에서 옮기는 방법도 적었어요.

2026년 12월 18일, 리눅스 컨테이너(Docker)에서 sculta-3d 0.4.7로 다시 해 본 내용이에요. 처음 글은 12월 4일 forma-3d 0.4.4로 썼어요.

12월 7일에 Forma가 Sculta로 이름을 바꿨어요. npm 패키지는 `forma-3d`에서 `sculta-3d`로, 명령은 `forma-3d`·`forma-3d-mcp`에서 `sculta`·`sculta-mcp`로 바뀌었어요. 옛 `forma-3d`는 12월 18일 기준 0.4.6이 마지막이고, 지금도 깔리지만 "Renamed to sculta-3d" 경고가 떠요. 0.4.7 릴리스 노트도 forma-3d를 쓰고 있다면 sculta-3d로 바꾸라고 해요. 아래 명령은 모두 새 이름으로 다시 돌려 본 거예요.

Sculta MCP를 쓰려면 `npm i -g sculta-3d@0.4.7`로 설치하고 `claude mcp add sculta -- sculta-mcp` 한 줄로 Claude Code에 연결하면 돼요. 블렌더는 깔 필요가 없어요.

## Sculta(옛 Forma)란?

Sculta는 AI 에이전트용 3D 모델링 엔진이에요. Rust로 만들었고, npm에는 WebAssembly(WASM)로 들어 있어요. 블렌더를 켜고 파이썬(bpy)을 짜는 대신, `box(4, 2, 0.4) | cut(cyl(0.5, 1))`처럼 모양과 작업을 `|`로 이어 붙이는 Sculta-Pipe 문법을 써요(옛 이름 Forma-Pipe).

12월 4일엔 GitHub 설명에 "headless Blender를 Rust로 다시 썼다"고 적혀 있었어요. X 커뮤니티 노트는 "블렌더를 다시 쓴 게 아니라 새 경량 3D 엔진"이라고 바로잡았어요. 12월 18일 기준 GitHub 설명은 "헤드리스 블렌더의 독립 대안(an independent alternative to headless Blender)"으로 바뀌었어요. README 본문도 블렌더 전체가 아니라 "헤드리스 블렌더로 하던 메시 모델링, 불리언, 미리보기 작업"을 대신한다고 설명해요.

12월 3일 만든 사람의 X 글이 좋아요 8.3천, 조회 76만을 넘겼어요. 12월 4일 아침 기준 GitHub 별 4.9천 개로, 11월 27일 이후 만들어진 MCP 저장소 중 별이 가장 많았어요. 12월 18일 저녁엔 별이 3.1만 개를 넘었어요.

README가 밝힌 숫자는 이래요. 제가 잰 값은 아니에요.


| 항목          | 헤드리스 Blender 5.3 | Sculta             |
| ----------- | ---------------- | ------------------ |
| 설치 크기       | 953 MB           | 약 1.7~1.8 MB(네이티브) |
| 8개 모델 처리 속도 | 기준               | 약 77~89배 빠름        |
| 메모리         | 기준               | 약 16~36배 적게 씀      |


참고로 12월 18일 설치 스크립트로 받은 리눅스용 `sculta` 파일은 3.1MB(ARM64), 4.1MB(x64)였어요. README 표의 숫자보다는 커요.

## 준비물·버전 확인

- Node.js와 npm: npm으로 깔 때만 필요해요(Node 18 이상). 제 환경은 Node v22.24.0, npm 10.9.9였어요. Node가 없으면 2번의 설치 스크립트를 쓰면 돼요.
- Claude Code: 2.1.352로 했어요.
- 블렌더: 필요 없어요. `.blend` 파일로 내보낼 때만 내 컴퓨터의 블렌더를 불러요.

## 1. 설치 없이 npx로 부품 하나 만들어 보기

README 첫 예제를 그대로 돌렸어요. 가운데 큰 구멍 하나와 네 귀퉁이에 작은 구멍 4개가 뚫린 판(플랜지)이에요.

```bash
npx -y sculta-3d@0.4.7 eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4) | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25) | cut(cyl(0.5, 1)) | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF
```

실제로 나온 결과예요.

```text
OK [31.54ms] parts=1
- flange: V=328 F=672 WT=ok NM=0 B=0 g=5 vol=2.576 bbox=[-2.00,-1.00,-0.20]..[2.00,1.00,0.20] size=[4.00,2.00,0.40]
  tags: back(2) bottom(172) front(2) left(2) right(2) side(320) top(172)
diff: +flange (vol=2.576)
query: section(flange, z=0.000): loops=6 area=6.4393 perim=21.4096 xy=[-2.000,-1.000]..[2.000,1.000] size=[4.000,2.000]
```

`OK`가 나오면 성공이에요. 부품 하나에 0.04초도 안 걸렸어요. 파일 세 개가 생겼어요.

```text
-rw-r--r-- 1 root root 21004 Dec 18 09:08 flange.glb
-rw-r--r-- 1 root root 31995 Dec 18 09:08 flange.png
-rw-r--r-- 1 root root 78745 Dec 18 09:08 flange.svg
```


| 파일         | 무엇                             |
| ---------- | ------------------------------ |
| flange.glb | 3D 모델(glTF). 웹 뷰어나 게임 엔진에서 열려요 |
| flange.png | 4면 미리보기 그림. GPU 없이 그려요         |
| flange.svg | 치수가 들어간 도면                     |


![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796343264037-pyoqol/flange.png)

위 그림은 12월 4일 0.4.4로 만든 거예요. 0.4.7에서는 왼쪽 위 칸이 정면(F) 대신 뒤쪽에서 비스듬히 본 모습(ISO-B)으로 나와요. 나머지 세 칸은 같아요.

## 2. 버전을 고정해서 설치하기

`npx -y sculta-3d`처럼 버전을 안 쓰면 실행할 때마다 그때의 최신판을 받아요. Sculta는 12월 초에 공개된 저장소이고, 그새 이름까지 바뀌었어요. 그래서 저는 버전을 고정했어요.

```bash
npm i -g sculta-3d@0.4.7
```

```text
added 1 package in 131ms
/usr/local/bin/sculta
/usr/local/bin/sculta-mcp
/usr/local/bin/sculta-3d
/usr/local/bin/sculta-3d-mcp
```

명령 네 개가 생겨요. `sculta`(`sculta-3d`와 같아요)는 CLI, `sculta-mcp`(`sculta-3d-mcp`와 같아요)는 MCP 서버예요. 버전은 이렇게 확인해요.

```bash
sculta --version
```

```text
sculta 0.4.7
```

`sculta --help`를 치면 eval, lint, render, draw, spec, mcp 같은 하위 명령이 나와요. 1번 예제의 `npx -y sculta-3d@0.4.7`을 `sculta`로 바꿔 돌려도 같은 결과가 나왔어요.

### Node 없이 설치하려면? (0.4.7부터)

0.4.7부터 Node 없이 `sculta`와 `sculta-mcp`를 바로 까는 설치 스크립트가 생겼어요. 스크립트는 GitHub 릴리스에서 내 컴퓨터에 맞는 파일을 받고, SHA-256 체크섬을 확인한 뒤 깔아요. 맥·리눅스는 `~/.local/bin`에 깔려요.

```bash
curl -fsSL https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.sh | sh
```

Node가 없는 리눅스 컨테이너(Debian 12)에서 돌린 결과예요. ARM64와 x64 둘 다 깔렸어요.

```text
sculta: downloading https://github.com/wrong-nebula/sculta/releases/latest/download/sculta-linux-aarch64-musl.tar.gz
sculta: installed /root/.local/bin/sculta
sculta: installed /root/.local/bin/sculta-mcp
sculta 0.4.7
```

설치가 끝나면 `~/.local/bin`을 PATH에 넣으라는 안내가 함께 나와요. 안내대로 셸 설정에 넣으면 돼요. 저는 PATH에 넣은 뒤 `sculta --version`으로 0.4.7을 다시 확인했어요.

이 스크립트는 그때의 최신판을 받아요. 버전을 고정하려면 `SCULTA_VERSION`을 붙여요.

```bash
curl -fsSL https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.sh | SCULTA_VERSION=v0.4.7 sh
```

윈도우(x64)는 PowerShell에서 아래 명령을 써요(README 기준). 스크립트를 읽어 보면 `%LOCALAPPDATA%\sculta\bin`에 깔고 사용자 PATH에 더해 줘요. 새 터미널을 열어야 `sculta`가 잡혀요.

```powershell
irm https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.ps1 | iex
```

맥과 윈도우에서는 직접 해 보지 않았어요. 파이프로 바로 돌리는 명령이라, 저는 스크립트를 먼저 열어 읽은 뒤 컨테이너 안에서만 돌렸어요.

## 3. Claude Code에 MCP로 연결하려면?

MCP는 Claude가 다른 프로그램을 만질 수 있게 이어 주는 연결 방식이에요. 설치한 `sculta-mcp`를 Claude Code에 등록해요.

```bash
claude mcp add sculta -- sculta-mcp
claude mcp list
```

```text
Added stdio MCP server sculta with command: sculta-mcp to local config
File modified: /root/.claude.json [project: /work/p]
Checking MCP server health…

sculta: sculta-mcp - ✔ Connected
```

`✔ Connected`가 보이면 끝이에요. 이 등록은 지금 폴더(프로젝트)에서만 쓰여요. npm으로 깐 `sculta-mcp`도, 설치 스크립트로 깐 `sculta-mcp`도 이 명령으로 붙었어요.

Claude Code도 Node 없이 깔 수 있어요. 저는 공식 설치 안내([Claude Code 설치 문서](https://code.claude.com/docs/en/setup))대로 Node가 없는 컨테이너에 Claude Code를 깔고 `✔ Connected`까지 확인했어요.

Claude Desktop처럼 JSON 설정 파일을 쓰는 프로그램은 README 기준으로 이렇게 넣어요.

```json
{ "mcpServers": { "sculta": { "command": "npx", "args": ["-y", "-p", "sculta-3d", "sculta-mcp"] } } }
```

Claude Desktop에서는 해 보지 않았어요. 대신 같은 명령(`npx -y -p sculta-3d sculta-mcp`)을 직접 띄워 MCP 도구 4개가 돌아오는 것까지 확인했어요.

### 내보내기 폴더를 막으려면? (`--root`)

0.4.7부터 `--root` 옵션으로 MCP가 파일을 쓰고 읽는 폴더를 정할 수 있어요. 켜지 않으면 예전처럼 제한이 없어요. 이렇게 등록하면 그 폴더 밖으로는 내보내지 않아요. `~/my-project` 자리에 내 프로젝트 폴더 경로를 넣으세요.

```bash
claude mcp add sculta -- sculta-mcp --root ~/my-project
claude mcp list
```

```text
Added stdio MCP server sculta with command: sculta-mcp --root /root/my-project to local config
sculta: sculta-mcp --root /root/my-project - ✔ Connected
```

앞에서 이미 `sculta`로 등록했다면 "MCP server sculta already exists in local config"가 나와요. `claude mcp remove sculta`로 지운 뒤 다시 등록하세요.

폴더 밖 경로로 내보내라고 하면 파일을 만들지 않고 이렇게 거절해요.

```text
ERR: output path '/work/other/outside.glb' is outside the allowed --root folder(s): /root/my-project
```

환경변수 `SCULTA_MCP_ROOT`로 정해도 똑같이 막혔어요. 없는 폴더를 `--root`로 주면 서버가 아예 뜨지 않아요(종료 코드 2).

## forma-3d에서 sculta-3d로 바꾸려면?

12월 4일 글대로 `forma`를 등록해 둔 분은 이렇게 바꾸면 돼요. 등록했던 프로젝트 폴더에서 실행하고, `~/my-project` 자리에는 그 폴더 경로를 넣으세요.

```bash
claude mcp remove forma
npm uninstall -g forma-3d
npm i -g sculta-3d@0.4.7
claude mcp add sculta -- sculta-mcp --root ~/my-project
claude mcp list
```

```text
Removed MCP server "forma" from local config
removed 1 package in 96ms
added 1 package in 379ms
Added stdio MCP server sculta with command: sculta-mcp --root /root/my-project to local config
sculta: sculta-mcp --root /root/my-project - ✔ Connected
```

## MCP 연결이 timed out으로 실패할 때

12월 4일 처음 해 볼 때, README처럼 npx로 등록했다가 연결 확인에서 막혔어요. 그때 이름은 forma였어요.

```text
forma: npx -y -p forma-3d@0.4.4 forma-3d-mcp - ✘ Failed to connect — MCP server "forma" connection timed out after 30000ms
```

npx가 패키지를 확인하는 동안 30초를 넘긴 거예요. 그때 시험 환경은 프록시를 거쳐 인터넷에 나가서 더 느렸을 수 있어요. 전역 설치한 뒤 등록하니 바로 `✔ Connected`가 나왔어요.

12월 18일에는 npm 캐시가 빈 새 컨테이너에서 sculta로 다시 해 봤는데, npx 방식도 바로 붙었어요.

```bash
claude mcp add sculta -- npx -y -p sculta-3d@0.4.7 sculta-mcp
claude mcp list
```

```text
sculta: npx -y -p sculta-3d@0.4.7 sculta-mcp - ✔ Connected
```

그래도 인터넷이 느린 곳에서는 같은 일이 생길 수 있어요. 그럴 땐 `npm i -g sculta-3d@0.4.7`로 깔고 `claude mcp add sculta -- sculta-mcp`로 다시 등록하세요.

공식 문서 기준으로 `MCP_TIMEOUT` 환경변수로 기다리는 시간을 늘리는 방법도 있어요(예: `MCP_TIMEOUT=10000 claude`는 10초). 이 방법은 해 보지 않았어요.

## 4. MCP 도구 4개는 무엇을 하나?

MCP 서버에 도구 목록을 직접 물어보니 4개가 나왔어요. 12월 4일과 같아요.


| 도구      | 하는 일                                                       |
| ------- | ---------------------------------------------------------- |
| eval    | Sculta-Pipe 코드를 실행해 모양을 만들고 크기·부피·검사 결과를 돌려줘요              |
| inspect | 지금 장면의 상태나 문법 설명을 보여 줘요                                    |
| tx      | 저장점 만들기, 되돌리기(checkpoint, rollback, undo, reset)           |
| export  | .glb, .step, .3mf, .stl, .obj, .svg, .blend나 4면 .png로 내보내요 |


Claude Code에 말로 시키는 단계는 로그인이 필요해서 이번에도 해 보지 않았어요. 대신 Claude Code가 보내는 것과 같은 MCP 메시지를 직접 보내 컵을 만들어 봤어요.

```text
eval:   cup = cyl(0.4, 1, segs=48) | shell(0.04, open_top=true) | add(arc_tube(center=(0.4,0,0.5), rx=0.25, rz=0.3, start=-90, end=90, r=0.04)) | mat("ceramic", color=(0.9,0.9,0.85))
export: {"path": "cup.png", "scene": true}
```

```text
OK [27.87ms] parts=1
- cup: V=399 F=794 WT=ok NM=0 B=0 g=0 vol=0.116 bbox=[-0.40,-0.40,-0.50]..[0.69,0.40,0.84] size=[1.09,0.80,1.34]
OK rendered 512x512 scene quad preview 'cup.png' (parts=1) [15.80ms]
```

export는 PNG 그림을 MCP 응답 안에 이미지로 함께 돌려줘요. 그래서 에이전트가 만든 모양을 직접 보고 고칠 수 있어요.

## 직접 해 보고 느낀 점

- **정말 가벼워요.** npm 전역 설치가 0.2초 안, 부품 하나 만드는 데 0.03초 정도였어요. Node 없이 깐 네이티브판은 같은 부품이 0.004초였어요.
- **블렌더를 통째로 바꾸는 도구는 아니에요.** 모델링·불리언·미리보기 쪽이고, 애니메이션 같은 건 블렌더 몫이에요.
- **npx 방식은 인터넷이 느리면 막힐 수 있어요.** 12월 4일엔 30초를 넘겨 실패했고, 12월 18일엔 바로 붙었어요. 전역 설치 후 `sculta-mcp`로 등록하는 쪽이 더 안정적이에요.
- **새 저장소라 버전을 고정하세요.** 이름이 바뀐 것처럼 아직 빠르게 바뀌어요. 0.4.7 npm 패키지도 설치할 때 저절로 도는 스크립트가 없었고, 제가 훑어본 코드(bin, lib 폴더)에서 바깥으로 데이터를 보내는 부분은 보이지 않았어요. 다만 MCP가 파일을 쓰는 폴더는 기본으로 제한이 없어요. `--root`로 프로젝트 폴더만 열어 두는 게 좋아요.

## 자주 묻는 질문

### Q. Sculta MCP를 윈도우에서 Node 없이 Claude Code에 연결할 수 있나요?

설치 방법은 있어요. 다만 윈도우에서 직접 해 보지는 않았어요. Sculta는 0.4.7부터 윈도우 x64용 설치 스크립트(`irm https://raw.githubusercontent.com/wrong-nebula/sculta/main/scripts/install.ps1 | iex`)로 `sculta.exe`와 `sculta-mcp.exe`를 Node 없이 깔아요. Claude Code도 공식 문서에 PowerShell 설치 명령(`irm https://claude.ai/install.ps1 | iex`)이 있어 Node가 필요 없어요. 그다음 새 터미널에서 `claude mcp add sculta -- sculta-mcp`로 등록하는 순서예요. 제가 확인한 건 Node가 없는 리눅스 컨테이너에서 같은 순서로 `✔ Connected`까지예요.

### Q. Sculta(옛 Forma)는 블렌더를 Rust로 다시 만든 건가요?

아니에요. 12월 4일엔 저장소 설명에 그렇게 적혀 있었지만, 지금은 "헤드리스 블렌더의 독립 대안"으로 바뀌었어요. 헤드리스 블렌더로 하던 모델링·불리언·미리보기 작업을 대신하는 새 경량 엔진이에요.

### Q. Sculta를 쓰려면 블렌더를 깔아야 하나요?

아니에요. `.blend` 파일로 내보낼 때만 내 컴퓨터의 블렌더를 불러요. GLB, STL, STEP, PNG, SVG는 블렌더 없이 나와요. 블렌더가 없는데 `.blend`로 내보내면 "Blender executable not found" 오류가 나요.

### Q. API 키나 GPU가 필요한가요?

둘 다 필요 없어요. 저는 키 없이, GPU 없는 컨테이너에서 PNG까지 만들었어요.

### Q. Claude Code에서 "connection timed out after 30000ms"가 나와요.

npx가 늦게 뜨는 경우예요. `npm i -g sculta-3d@0.4.7`로 설치하고 `claude mcp add sculta -- sculta-mcp`로 다시 등록해 보세요. 예전 이름(forma)으로 등록했다면 `claude mcp remove forma`로 먼저 지우세요.

### Q. 3D 프린터용 파일도 나오나요?

README와 MCP 문서 기준으로 `.stl`, `.3mf`, `.step`으로 내보낼 수 있어요. 12월 18일에 세 파일이 만들어지는 것까지 확인했어요. 3D 프린터로 뽑아 보지는 않았어요.

### Q. Forma와 Sculta는 같은 건가요?

네. 12월 7일에 Forma가 Sculta로 이름을 바꿨어요. GitHub 주소는 wrong-nebula/sculta, npm 패키지는 `sculta-3d`예요. 옛 `forma-3d`는 12월 18일 기준 0.4.6이 마지막이고, 깔면 "Renamed to sculta-3d" 경고가 떠요.

## 출처

- Sculta(옛 Forma) GitHub 저장소: [https://github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
- Sculta v0.4.7 릴리스(Node 없이 설치, `--root`): [https://github.com/wrong-nebula/sculta/releases/tag/v0.4.7](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.7)
- Sculta MCP 문서(도구 4개, `--root`): [https://github.com/wrong-nebula/sculta/blob/main/docs/reference/apis.md](https://github.com/wrong-nebula/sculta/blob/main/docs/reference/apis.md)
- npm sculta-3d: [https://www.npmjs.com/package/sculta-3d](https://www.npmjs.com/package/sculta-3d)
- Forma v0.4.4 릴리스(처음 글 기준): [https://github.com/wrong-nebula/sculta/releases/tag/v0.4.4](https://github.com/wrong-nebula/sculta/releases/tag/v0.4.4)
- 만든 사람의 X 글과 커뮤니티 노트: [https://x.com/WrongNebula/status/2128203228391395390](https://x.com/WrongNebula/status/2128203228391395390)
- Claude Code MCP 공식 문서: [https://code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)
- Claude Code 설치 공식 문서: [https://code.claude.com/docs/en/setup](https://code.claude.com/docs/en/setup)

&nbsp;
