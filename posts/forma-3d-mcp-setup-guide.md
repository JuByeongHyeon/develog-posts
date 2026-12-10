# Sculta(옛 Forma) MCP 설정 방법, 블렌더 없이 3D 부품·PNG까지

> 디벨로그에서 쓴 글 · 2026-12-04
>
> https://develog.develrocket.com/@wnqudgus1234/forma-3d-mcp-setup-guide

> **요약**
>
> - Sculta(옛 이름 Forma)는 AI 에이전트가 3D 부품을 만들도록 만든 가벼운 3D 모델링 엔진이에요. 블렌더 없이 짧은 한 줄 문법으로 모양을 만들어요.
> - npm 한 줄로 부품을 만들고 PNG·GLB·SVG로 내보낸 뒤, Claude Code에 MCP 서버로 연결해 `✔ Connected`까지 확인했어요.
> - 순서: npx로 맛보기 → 버전 고정해서 설치 → `claude mcp add` → 연결 확인
> - 버전: forma-3d 0.4.4, Claude Code 2.1.336, Node v22.23.5
> - 가격: 무료(GPL-3.0). API 키도 GPU도 필요 없어요.

2026년 12월 4일, 리눅스 컨테이너(Docker)에서 forma-3d 0.4.4로 직접 해 본 내용이에요.

12월 7일에 Forma가 Sculta로 이름을 바꿨어요. 새 npm 패키지는 `sculta-3d`, 명령은 `sculta`·`sculta-mcp`예요(공식 README 기준). 이 글의 `forma-3d@0.4.4` 명령은 지금도 깔리지만 「Renamed to sculta-3d」 경고가 떠요. 아래는 이름이 바뀌기 전 0.4.4로 해 본 내용이에요.

Forma MCP를 쓰려면 `npm i -g forma-3d@0.4.4`로 설치하고 `claude mcp add forma -- forma-3d-mcp` 한 줄로 Claude Code에 연결하면 돼요. 블렌더는 깔 필요가 없어요.

## Sculta(옛 Forma)란?

Forma는 AI 에이전트용 3D 모델링 엔진이에요. Rust로 만들었고, npm에는 WebAssembly(WASM)로 들어 있어요. 블렌더를 켜고 파이썬(bpy)을 짜는 대신, `box(4, 2, 0.4) | cut(cyl(0.5, 1))`처럼 모양과 작업을 `|`로 이어 붙이는 Forma-Pipe 문법을 써요.

GitHub 설명에는 "headless Blender를 Rust로 다시 썼다"고 적혀 있어요. 다만 X 커뮤니티 노트는 "블렌더를 다시 쓴 게 아니라 새 경량 3D 엔진"이라고 바로잡았어요. README 본문도 블렌더 전체가 아니라 "헤드리스 블렌더로 하던 메시 모델링, 불리언, 미리보기 작업"을 대신한다고 설명해요.

12월 3일 만든 사람의 X 글이 좋아요 8.3천, 조회 76만을 넘겼어요. 12월 4일 아침 기준 GitHub 별 4.9천 개로, 11월 27일 이후 만들어진 MCP 저장소 중 별이 가장 많아요.

README가 밝힌 숫자는 이래요. 제가 잰 값은 아니에요.


| 항목          | 헤드리스 Blender 5.3 | Forma              |
| ----------- | ---------------- | ------------------ |
| 설치 크기       | 953 MB           | 약 1.7~1.8 MB(네이티브) |
| 8개 모델 처리 속도 | 기준               | 약 77~89배 빠름        |
| 메모리         | 기준               | 약 16~36배 적게 씀      |


## 준비물·버전 확인

- Node.js와 npm: 제 환경은 Node v22.23.5, npm 10.9.9였어요.
- Claude Code: 2.1.336으로 했어요.
- 블렌더: 필요 없어요. `.blend` 파일로 내보낼 때만 내 컴퓨터의 블렌더를 불러요.

## 1. 설치 없이 npx로 부품 하나 만들어 보기

README 첫 예제를 그대로 돌렸어요. 가운데 큰 구멍 하나와 네 귀퉁이에 작은 구멍 4개가 뚫린 판(플랜지)이에요.

```bash
npx -y forma-3d@0.4.4 eval --strict --out flange.glb --render flange.png --draw flange.svg <<'EOF'
flange = box(4, 2, 0.4) | mat("brushed_steel", color=(0.55, 0.68, 0.85), metallic=0.9, roughness=0.25) | cut(cyl(0.5, 1)) | cut(cyl(0.25, 1), at=[(-1.4,-0.5,0), (-1.4,0.5,0), (1.4,-0.5,0), (1.4,0.5,0)])
section(flange, 0.0)
EOF

```

실제로 나온 결과예요.

```text
OK [35.79ms] parts=1
- flange: V=330 F=676 WT=ok NM=0 B=0 g=5 vol=2.576 bbox=[-2.00,-1.00,-0.20]..[2.00,1.00,0.20] size=[4.00,2.00,0.40]
  tags: back(2) bottom(174) front(2) left(2) right(2) side(320) top(174)
diff: +flange (vol=2.576)
query: section(part, z=0.000): loops=6 area=6.4393 perim=21.4096 xy=[-2.000,-1.000]..[2.000,1.000] size=[4.000,2.000]

```

`OK`가 나오면 성공이에요. 부품 하나에 0.04초도 안 걸렸어요. 파일 세 개가 생겼어요.

```text
-rw-r--r-- 1 root root 36696 Dec  3 23:19 flange.glb
-rw-r--r-- 1 root root 21289 Dec  3 23:19 flange.png
-rw-r--r-- 1 root root 77089 Dec  3 23:19 flange.svg

```


| 파일         | 무엇                             |
| ---------- | ------------------------------ |
| flange.glb | 3D 모델(glTF). 웹 뷰어나 게임 엔진에서 열려요 |
| flange.png | 4면 미리보기 그림. GPU 없이 그려요         |
| flange.svg | 치수가 들어간 도면                     |


![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796343264037-pyoqol/flange.png)

## 2. 버전을 고정해서 설치하기

`npx -y forma-3d`처럼 버전을 안 쓰면 실행할 때마다 그때의 최신판을 받아요. Forma는 공개된 지 며칠 안 된 저장소라서 저는 버전을 고정했어요.

```bash
npm i -g forma-3d@0.4.4

```

```text
added 1 package in 202ms
/usr/local/bin/forma-3d
/usr/local/bin/forma-3d-mcp

```

명령 두 개가 생겨요. `forma-3d`는 CLI, `forma-3d-mcp`는 MCP 서버예요. `forma-3d --help`의 앞부분이에요.

```text
forma 0.4.4 (WASM) — pure-Rust headless 3D polyhedral modeling engine for AI agents

USAGE:
  forma-3d eval [--dialect pipe|compact] [--unit m|cm|mm|um|in|ft] [--strict|--no-strict] [--json] [--scene] [--out path.(glb|obj|stl|3mf|step|blend)] [--render preview.png] [--size 512] [--draw blueprint.svg] [file|-]
  forma-3d render [--size 512] --out preview.png [file|-]
  forma-3d draw --out blueprint.svg [file|-]
  forma-3d spec [--dialect pipe|compact] [--topic TOPIC] [--gbnf]
  forma-3d mcp
  forma-3d version | --version | -V

```

## 3. Claude Code에 MCP로 연결하려면?

MCP는 Claude가 다른 프로그램을 만질 수 있게 이어 주는 연결 방식이에요. 설치한 `forma-3d-mcp`를 Claude Code에 등록해요.

```bash
claude mcp add forma -- forma-3d-mcp
claude mcp list

```

```text
Added stdio MCP server forma with command: forma-3d-mcp  to local config
File modified: /root/.claude.json [project: /work]
Checking MCP server health…

forma: forma-3d-mcp  - ✔ Connected

```

`✔ Connected`가 보이면 끝이에요. 이 등록은 지금 폴더(프로젝트)에서만 쓰여요.

Claude Desktop처럼 JSON 설정 파일을 쓰는 프로그램은 README 기준으로 이렇게 넣어요. 이 방식은 이번엔 안 해 봤어요.

```json
{ "mcpServers": { "forma": { "command": "npx", "args": ["-y", "-p", "forma-3d", "forma-3d-mcp"] } } }

```

## MCP 연결이 timed out으로 실패할 때

처음엔 README처럼 npx로 등록했다가 연결 확인에서 막혔어요.

```bash
claude mcp add forma -- npx -y -p forma-3d@0.4.4 forma-3d-mcp
claude mcp list

```

```text
forma: npx -y -p forma-3d@0.4.4 forma-3d-mcp - ✘ Failed to connect — MCP server "forma" connection timed out after 30000ms

```

npx가 패키지를 확인하는 동안 30초를 넘긴 거예요. 제 시험 환경은 프록시를 거쳐 인터넷에 나가서 더 느렸을 수 있어요. 2번처럼 전역 설치한 뒤 `forma-3d-mcp`로 등록하니 바로 `✔ Connected`가 나왔어요.

공식 문서 기준으로 `MCP_TIMEOUT` 환경변수로 기다리는 시간을 늘리는 방법도 있어요(예: `MCP_TIMEOUT=10000 claude`는 10초). 이 방법은 이번엔 안 해 봤어요.

## 4. MCP 도구 4개는 무엇을 하나?

MCP 서버에 도구 목록을 직접 물어보니 4개가 나왔어요.


| 도구      | 하는 일                                                       |
| ------- | ---------------------------------------------------------- |
| eval    | Forma-Pipe 코드를 실행해 모양을 만들고 크기·부피·검사 결과를 돌려줘요               |
| inspect | 지금 장면의 상태나 문법 설명을 보여 줘요                                    |
| tx      | 저장점 만들기, 되돌리기(checkpoint, rollback, undo, reset)           |
| export  | .glb, .step, .3mf, .stl, .obj, .svg, .blend나 4면 .png로 내보내요 |


Claude Code에 말로 시키는 단계는 로그인이 필요해서 이번엔 안 해 봤어요. 대신 Claude Code가 보내는 것과 같은 MCP 메시지를 직접 보내 컵을 만들어 봤어요.

```text
eval:   cup = cyl(0.4, 1, segs=48) | shell(0.04, open_top=true) | add(arc_tube(center=(0.4,0,0.5), rx=0.25, rz=0.3, start=-90, end=90, r=0.04)) | mat("ceramic", color=(0.9,0.9,0.85))
export: {"path": "cup.png", "scene": true}

```

```text
OK [26.36ms] parts=1
- cup: V=403 F=802 WT=ok NM=0 B=0 g=0 vol=0.116 bbox=[-0.40,-0.40,-0.50]..[0.69,0.40,0.84] size=[1.09,0.80,1.34]
OK rendered 512x512 scene quad preview 'cup.png' (parts=1) [24.00ms]

```

export는 PNG 그림을 MCP 응답 안에 이미지로 함께 돌려줘요. 그래서 에이전트가 만든 모양을 직접 보고 고칠 수 있어요.

## 직접 해 보고 느낀 점

- **정말 가벼워요.** 전역 설치가 0.2초, 부품 하나 만드는 데 0.03~0.04초였어요.
- **블렌더를 통째로 바꾸는 도구는 아니에요.** 모델링·불리언·미리보기 쪽이고, 애니메이션 같은 건 블렌더 몫이에요.
- **npx 방식은 연결 확인에서 막힐 수 있어요.** 전역 설치 후 `forma-3d-mcp`로 등록하는 쪽이 안정적이었어요.
- **새 저장소라 버전을 고정하세요.** 보안 검사에서 설치 스크립트·네트워크·사용 기록 전송 코드는 보이지 않았어요. 다만 공개된 지 며칠 안 됐고, MCP의 내보내기 경로에 제한이 없어서 프로젝트 폴더 안에서만 쓰는 게 좋아요.

## 자주 묻는 질문

### Q. Forma는 블렌더를 Rust로 다시 만든 건가요?

아니에요. 저장소 설명에는 그렇게 적혀 있지만, X 커뮤니티 노트와 README 본문을 보면 헤드리스 블렌더로 하던 모델링 작업을 대신하는 새 경량 엔진이에요.

### Q. Forma를 쓰려면 블렌더를 깔아야 하나요?

아니에요. `.blend` 파일로 내보낼 때만 내 컴퓨터의 블렌더를 불러요. GLB, STL, STEP, PNG, SVG는 블렌더 없이 나와요.

### Q. API 키나 GPU가 필요한가요?

둘 다 필요 없어요. 저는 키 없이, GPU 없는 컨테이너에서 PNG까지 만들었어요.

### Q. Claude Code에서 "connection timed out after 30000ms"가 나와요.

npx가 늦게 뜨는 경우예요. `npm i -g forma-3d@0.4.4`로 설치하고 `claude mcp add forma -- forma-3d-mcp`로 다시 등록해 보세요.

### Q. 3D 프린터용 파일도 나오나요?

README와 `--help` 기준으로 `.stl`, `.3mf`, `.step`으로 내보낼 수 있어요. 실제 출력은 이번엔 안 해 봤어요.

### Q. Forma와 Sculta는 같은 건가요?

네. 12월 7일에 Forma가 Sculta로 이름을 바꿨어요. GitHub 주소는 wrong-nebula/sculta, npm 패키지는 `sculta-3d`예요.

## 출처

- Sculta(옛 Forma) GitHub 저장소: [https://github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
- Forma v0.4.4 릴리스: [https://github.com/wrong-nebula/forma/releases/tag/v0.4.4](https://github.com/wrong-nebula/forma/releases/tag/v0.4.4)
- 만든 사람의 X 글과 커뮤니티 노트: [https://x.com/WrongNebula/status/2128203228391395390](https://x.com/WrongNebula/status/2128203228391395390)
- Claude Code MCP 공식 문서: [https://code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

&nbsp;
