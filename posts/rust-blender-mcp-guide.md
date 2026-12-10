# rust-blender-mcp 사용법, 20배 빠르다? 씬 조회 1ms 이하

> 디벨로그에서 쓴 글 · 2026-12-09
>
> https://develog.develrocket.com/@wnqudgus1234/rust-blender-mcp-guide

> **요약**
>
> - rust-blender-mcp는 Claude Code 같은 AI 에이전트가 Blender를 조작하게 해 주는 MCP 서버를 Rust로 새로 만든 거예요. 도구는 21개이고, 호출 200개까지 한 번에 묶는 `batch`가 있어요.
> - rust-blender-mcp 설치는 `npm install -g @el4cteo/rust-blender-mcp`, `rust-blender-mcp install`, `claude mcp add` 세 줄이고, Blender 4.2 이상이 있어야 해요.
> - rust-blender-mcp는 무료(Apache-2.0)예요. **그래픽 카드 없는 리눅스 arm64 시험 환경**에서 재 보니 장면 읽기는 1ms 이하(0.6에서 1.0ms), 큐브 100개는 batch 한 번이 하나씩 보낼 때보다 2.1~2.2배 빨랐어요.

rust-blender-mcp를 쓰려면 npm으로 설치하고, `rust-blender-mcp install`로 Blender에 확장을 넣은 뒤 Claude Code에 등록하면 돼요. 화면 없는 리눅스 시험 환경에서 Blender를 창 없이(headless) 띄워 장면 만들기부터 렌더까지 MCP 요청만으로 해 봤는데, 장면 읽기는 0.6에서 1.0ms, 12단계짜리 장면 만들기는 batch 한 번에 34~39ms였어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796785591070-s4kbtz/rust-blender-mcp-guide-1.gif)

2026년 12월 9일, 리눅스(arm64) 시험 환경에서 해 본 내용이에요. Claude Code 대신 MCP 요청을 직접 보내는 작은 Node 스크립트로 서버를 불렀고, Claude Code 등록(3번)과 Blender 창 안 MCP 탭은 직접 못 해 봐서 공식 README 기준으로 적었어요.

## rust-blender-mcp란?

rust-blender-mcp는 AI 에이전트가 Blender를 직접 만질 수 있게 이어 주는 MCP 서버를 Rust로 다시 짠 거예요. MCP는 Claude 같은 AI가 다른 프로그램을 만질 수 있게 이어 주는 연결 방식이에요.

X에서 "Blender MCP를 Rust로 다시 짰더니 20배 빨라졌다"는 소개 글이 12월 7일에 올라와 조회 10.9만을 넘겼고(12월 9일에 본 숫자), GitHub 별은 12월 9일 기준 1천 개(1k)를 넘었어요. README는 Python으로 짠 mcp-for-blender 2.4.1과 비교해 Python 한 줄 1.3ms 대 53ms, 장면 읽기 0.25ms 대 53ms라고 적었어요. 다만 rust-blender-mcp 쪽 값은 이번 릴리스에서 headless Blender로 다시 잰 것이고, Python 서버 값은 예전에 Blender 5.3(Windows 11)에서 잰 것이에요.

빠르기 말고 눈에 띄는 건 되돌리기예요. 모든 변경이 Blender undo 한 단계로 묶이고, 실패하면 그 변경 전체를 되돌려요. `batch`는 12월 8일 0.5.0에서 생겼어요.

<table><colgroup><col width="208"><col></colgroup><tr><th width="208"><p>준비물</p></th><th><p>제가 쓴 것</p></th></tr><tr><td><p>Blender 4.2 이상</p></td><td><p>Blender 4.3.2 (Debian trixie의 apt 패키지)</p></td></tr><tr><td><p>Node.js와 npm</p></td><td><p>Node 20.19.2</p></td></tr><tr><td><p>rust-blender-mcp</p></td><td><p>0.5.5</p></td></tr><tr><td><p>MCP 클라이언트</p></td><td><p>Claude Code(README 기준), 시험은 직접 짠 Node 스크립트</p></td></tr></table>

## 1. rust-blender-mcp를 설치하려면?

rust-blender-mcp는 npm 한 줄로 설치돼요. 내 운영체제에 맞는 실행 파일이 플랫폼별 패키지로 같이 들어와요.

```bash
npm install -g @el4cteo/rust-blender-mcp
rust-blender-mcp --version

```

```text
added 2 packages in 2s
rust-blender-mcp 0.5.5

```

제 시험 환경은 리눅스 arm64였는데, 그 빌드가 npm 패키지에 들어 있어서 바로 설치됐어요. 맥(애플 실리콘)이라면 한 가지를 알아 두세요. 0.5.5 GitHub 릴리스 노트에 macOS arm64 빌드는 빌드 서버가 뜨지 않아 아직 못 올렸다고 적혀 있어요.

## 2. Blender에 확장을 넣으려면?

`rust-blender-mcp install`이 Blender 확장을 설치하고 켜 줘요. 이어서 `doctor`로 Blender, 확장, 연결 라이브러리를 한 번에 확인해요.

```bash
rust-blender-mcp install
rust-blender-mcp doctor

```

```text
Installed and enabled "Blender MCP (Rust)". It starts with Blender.
…
Everything looks good.

```

설치와 점검이 합쳐서 3초 안에 끝났어요. Blender를 못 찾으면 `--blender` 옵션이나 `BLENDER_PATH` 환경 변수로 실행 파일 경로를 알려 주면 돼요.

## 3. Claude Code에 연결하려면?

rust-blender-mcp는 `claude mcp add` 한 줄로 Claude Code에 등록해요.

```bash
claude mcp add --scope user blender -- rust-blender-mcp

```

다른 MCP 클라이언트는 설정 파일에 `{"mcpServers": {"blender": {"command": "rust-blender-mcp"}}}`를 넣으면 돼요. Blender 창을 띄운 경우에는 3D 화면에서 N을 눌러 나오는 사이드바의 MCP 탭에서 연결 상태와 Blender 프로세스 번호(PID)를 볼 수 있어요.

## 4. Blender 창 없이(headless) 쓰려면?

rust-blender-mcp의 `session` 도구에 `headless: true`를 주면 창 없는 Blender가 떠요. 제 시험 환경에서는 0.5초 만에 떴어요.

```json
{"name": "session", "arguments": {"action": "launch", "headless": true}}

```

```text
Launched and active: pid 11178 | Blender 4.3.2 | bridge 0.5.5 | headless | capabilities: batch, revisions
this server: exec policy guarded, read-write

```

화면이 없는 서버나 CI에서도 이렇게 쓸 수 있어요. 0.5.5부터는 headless Blender가 `session` 도구의 `close`를 부르거나 서버가 멈출 때까지 계속 살아 있어요. 그전에는 다른 Blender가 활성화되면 2초 뒤에 꺼졌어요.

## 5. batch로 장면을 한 번에 만들려면?

rust-blender-mcp의 `batch`에 단계를 넣으면 한 번에 실행되고, undo 한 단계로 묶여요. 단계 하나라도 실패하면 전부 되돌려요.

```json
{
  "name": "batch",
  "arguments": {
    "label": "demo scene",
    "steps": [
      {"op": "object", "args": {"action": "delete", "objects": ["Cube"]}},
      {"op": "object", "args": {"action": "create", "kind": "plane", "name": "Ground", "options": {"size": 16}}},
      {"op": "object", "args": {"action": "create", "kind": "monkey", "name": "Suzanne", "location": [0, 0, 1.2]}},
      {"op": "material", "args": {"action": "set", "name": "Orange", "base_color": [0.9, 0.3, 0.04], "objects": ["Suzanne"]}},
      {"op": "modifier", "args": {"action": "add", "objects": ["Suzanne"], "type": "SUBSURF", "props": {"levels": 2}}},
      {"op": "object", "args": {"action": "drop", "objects": ["Suzanne"]}}
    ]
  }
}

```

위 예시는 기본 큐브를 지우고 바닥판과 원숭이 머리(Suzanne)를 만든 뒤, 주황 재질과 표면을 매끄럽게 하는 SUBSURF를 붙이고 바닥에 내려놓는 6단계예요. 실제로는 고리, 공, 재질, 조명까지 12단계를 넣었어요. 답에는 단계별 결과와 바뀐 것 목록이 같이 와요.

```text
Batch committed: 12 step(s) as one undo step "demo scene", revision 0 -> 1.
…
[10] object: ok
  Suzanne: lowered 0.228 onto Ground
  Ring: lowered 0.25 onto Ground
  Ball: lowered 0.7 onto Ground

```

12단계가 34~39ms에 끝났어요. `drop`은 물체를 바닥에 닿을 때까지 내려 주는 동작인데, 얼마나 내렸는지까지 알려 줘서 에이전트가 장면을 다시 읽지 않아도 돼요. 만든 장면은 `look` 도구로 확인해요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796785591114-dbgq9s/rust-blender-mcp-guide-2.png)

## 6. 렌더와 궤도 카메라는 어떻게 하나요?

rust-blender-mcp의 `render` 도구가 정지 화면과 애니메이션을 파일로 뽑아 줘요. 아래는 빛을 실제처럼 계산하는 Cycles 엔진을 CPU로 돌려, 샘플 64번(많을수록 깨끗하고 느려요)과 960×540 크기로 `/out/render-cycles.png`에 저장하는 요청이에요.

```json
{"name": "render", "arguments": {"action": "run", "engine": "CYCLES", "device": "CPU", "samples": 64, "resolution": [960, 540], "output": "/out/render-cycles.png"}}

```

```text
Rendered frame 1 with a 960x540 canvas using CYCLES in 41.4 s. Saved to /out/render-cycles.png.

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796785591107-djw9f0/rust-blender-mcp-guide-3.png)

맨 위 GIF는 `animate` 도구의 `camera_path`로 물체 주위를 한 바퀴 도는 카메라를 만들고 렌더한 거예요.

```json
{"name": "animate", "arguments": {"action": "camera_path", "mode": "orbit", "targets": ["Suzanne", "Ring", "Ball"], "radius": 11, "height": 4.5, "frames": 48}}

```

```text
Camera path (orbit) on new camera 'PathCamera': frames 1-48 (48 frames), 360 degrees linear around (0.33, -0.02, 1.25) at radius 11 m and height 4.5 m, …

```

렌더 전에 `look`에 `view: "frames"`를 주면 원하는 프레임만 한 장에 모아 볼 수 있어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796785591118-2xgk04/rust-blender-mcp-guide-4.png)

빛 계산 없이 작업 화면처럼 그리는 Workbench로는 48프레임에 8.3초 걸렸어요. Cycles로는 24프레임(24샘플)에 99.5초 걸렸어요. 실시간 렌더 엔진인 EEVEE로 48프레임을 돌렸을 때는 13분이 지나도 끝나지 않아 시험 환경이 멈췄어요. 프레임 PNG는 시험 환경의 ffmpeg로 GIF로 묶었어요.

## rust-blender-mcp는 정말 빠른가요?

rust-blender-mcp는 제 시험 환경에서 장면 읽기 0.6에서 1.0ms, Python 한 줄 2.0~2.9ms였지만, 원조 서버와 나란히 재지 않아 "20배"는 확인하지 못했어요. 같은 장면을 여러 번 만들며 잰 값의 범위를 README 값과 나란히 놓으면 이래요.


| 잰 것                | README(headless Blender로 다시 잰 값) | 제 시험 환경(리눅스 arm64, Blender 4.3.2) |
| ------------------ | -------------------------------- | --------------------------------- |
| 서버 시작부터 첫 응답까지     | 19ms                             | 49~61ms(4번)                       |
| Python 한 줄(`exec`) | 1.3ms                            | 2.0~2.9ms(2번)                     |
| 장면 읽기(`scene`)     | 0.25ms                           | 0.6~1.0ms(6번)                     |
| 큐브 100개, batch 한 번 | 246ms                            | 682~770ms(2번)                     |
| 큐브 100개, 하나씩 100번  | 540ms                            | 1,524~1,595ms(2번)                 |


batch 한 번이 하나씩 보낼 때보다 2.1~2.2배 빨랐고, README의 2.2배와 비슷했어요. README 첫 줄은 "30x faster tool calls", 저장소 소개는 "20x faster tool calls"로 서로 달라요.

## apt로 깐 Blender에서 렌더가 안 될 때는?

Debian의 apt로 깐 Blender 4.3.2라면 rust-blender-mcp의 `render`에서 `denoise`를 끄고 `engine`을 비우면 돼요. 이 두 가지 때문에 오류가 두 번 났어요.

첫째, `denoise: true`로 Cycles 렌더를 하면 바로 멈췄어요.

```text
Internal error: Blender raised RuntimeError: Error: Failed to denoise, build has no OpenImageDenoise support

```

이 Blender는 노이즈 제거 라이브러리(OpenImageDenoise) 없이 빌드돼 있었어요. `denoise: false`로 끄고 샘플 수를 64로 올리니 렌더됐어요.

둘째, `engine: "BLENDER_EEVEE"`를 주면 거절됐어요.

```text
Invalid arguments: unknown render engine 'BLENDER_EEVEE' (CYCLES, BLENDER_EEVEE, BLENDER_WORKBENCH)

```

오류 문구 괄호 안에 `BLENDER_EEVEE`가 있는데도 거절됐어요. `render`에 `action: "settings"`를 주고 보니, Blender 4.3.2의 장면 기본 엔진은 `BLENDER_EEVEE_NEXT`로 잡혀 있었어요. `engine`을 아예 빼니 이 기본 엔진으로 렌더됐어요. 그래픽 카드 없는 시험 환경이라 960×540 한 장에 62.6초 걸렸어요.

## 설치 전에 알아 둘 점은?

rust-blender-mcp 공개 코드를 따로 검사한 판정은 "주의"예요. 악성 동작은 찾지 못했지만, 아래 세 가지는 알고 쓰세요.

- 기본값 `guarded`는 샌드박스가 아니에요. 작성자도 CHANGELOG(0.5.0)에 "it is not a sandbox"라고 적었어요. 중요한 파일이 있는 컴퓨터라면 장면 변경과 파일 쓰기를 막는 `--read-only`나, Python 실행을 끄는 `--exec off`로 띄우세요.
- `install`은 Blender에 확장을 설치해 켜고, 그 뒤로 Blender를 켤 때마다 내 컴퓨터 안에서만 쓰는 연결 통로(로컬 소켓)를 열어요.
- `cargo install`로 설치하면 Blender 안에 들어갈 연결 라이브러리를 서버가 따로 내려받아요. npm으로 설치하면 패키지에 같이 들어 있어요.

## 해 보니

batch 답에 단계별 결과와 바뀐 것 목록이 같이 와서, 에이전트가 장면을 다시 읽느라 오가는 일이 줄겠다는 게 가장 와닿았어요. 호출은 빨랐지만 렌더 시간은 그대로라서, 그래픽 카드 없는 환경에서는 Workbench로 먼저 보고 Cycles는 마지막에 돌리는 게 나아요. 시험 환경에서 apt로 Blender를 깔기부터 장면 만들기, 렌더 세 번, GIF까지 3분 29초 걸렸고, 그중 Cycles 렌더가 141초였어요.

## 자주 묻는 질문

### Q. rust-blender-mcp와 blender-mcp 차이는 뭔가요?

둘 다 AI가 Blender를 조작하게 하는 MCP 서버예요. 원조 blender-mcp는 Python으로 짠 서버이고, 저장소 주소를 열면 지금은 mcp-for-blender로 넘어가요. rust-blender-mcp README는 Python 한 줄을 1.3ms 대 53ms로 적었는데, 두 값은 서로 다른 때에 잰 거예요.

### Q. rust-blender-mcp는 Blender 몇 버전부터 되나요?

README 기준 Blender 4.2 이상이에요. Debian apt판 Blender 4.3.2에서 써 본 도구(session, batch, object, material, modifier, scene, look, render, animate, exec)는 다 됐고, `render`의 `denoise: true`와 `engine: "BLENDER_EEVEE"`만 오류가 났어요.

### Q. rust-blender-mcp 렌더에서 "Failed to denoise" 오류가 나요.

Blender가 노이즈 제거 라이브러리(OpenImageDenoise) 없이 빌드된 경우예요. `render`에 `denoise: false`를 주고 샘플 수를 올리면 렌더돼요.

### Q. AI가 장면을 망치면 되돌릴 수 있나요?

모든 변경이 Blender undo 한 단계로 묶여요. `batch`는 단계 하나라도 실패하면 전부 되돌리고, `undo` 도구도 따로 있어요.

### Q. 맥(애플 실리콘)에서 0.5.5 설치가 안 돼요.

0.5.5 릴리스 노트에 macOS arm64 빌드가 아직 못 올라왔다고 적혀 있어요. 릴리스 페이지에 빌드가 붙었는지 먼저 확인해 보세요.

## 출처

- [GitHub: EL4CTEO/rust-blender-mcp](https://github.com/EL4CTEO/rust-blender-mcp)
- [rust-blender-mcp 0.5.5 릴리스 노트](https://github.com/EL4CTEO/rust-blender-mcp/releases/tag/v0.5.5)
- [CHANGELOG.md](https://github.com/EL4CTEO/rust-blender-mcp/blob/main/CHANGELOG.md)
- [비교 대상: mcp-for-blender](https://github.com/ahujasid/mcp-for-blender)
- [X 소개 글(@oliviscusAI)](https://x.com/oliviscusAI/status/2129866861516890221)
- [이전 글: Claude Code 블렌더 MCP 연결 방법, 블렌더 몰라도 말로 3D 모델 만든다](https://develog.develrocket.com/@wnqudgus1234/claude-code-blender-mcp)
- [이전 글: Sculta(옛 Forma) MCP 설정 방법, 블렌더 없이 3D 부품·PNG까지](https://develog.develrocket.com/@wnqudgus1234/forma-3d-mcp-setup-guide)

&nbsp;
