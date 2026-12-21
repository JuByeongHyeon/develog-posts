# Bob 3D 엔진 사용법, 블렌더 대체? 최대 275배, 맥에선 7.5배

> 디벨로그에서 쓴 글 · 2026-12-20
>
> https://develog.develrocket.com/@wnqudgus1234/bob-3d-engine-usage

## Bob 3D 엔진이란?

Bob 3D 엔진은 AI 에이전트가 짧은 스크립트로 3D 모델을 만들고 조명과 렌더까지 하게 해 주는 1.1MB짜리 프로그램이에요. 블렌더(Blender)를 깔지 않고 리눅스에서 파일 하나로 돌아가고, 맥과 윈도우에서는 Docker나 WSL을 거쳐요. 이름이 흔해서 Bob만 검색하면 다른 것이 먼저 나오는데, 이 글의 Bob은 GitHub의 Bndrwe/bob이고 Anthropic이 공개한 Rattle 언어로 만든 도구예요. 한국 시간 2026년 12월 19일 새벽 GitHub에 올라왔고, 12월 20일 밤 기준 별이 1,978개예요.

> **바로 하는 법 (리눅스 3분, 설치할 건 파일 하나)**
>
> 1. GitHub의 Bndrwe/bob 릴리스에서 bob-linux-x86_64와 SHA256SUMS 두 파일을 받고, sha256sum -c SHA256SUMS에 OK가 나오는지 봐요.
> 2. chmod +x로 실행 권한을 주고 bob spec으로 문법 31줄을 읽어요. 에이전트에게 읽히면 돼요.
> 3. 모양을 .pipe 파일에 적고 bob eval --preview --render 그림.png 파일.pipe를 치면 검사 결과와 미리보기 그림이 같이 나와요.
> 4. Bob은 맥에서 Docker 안 에뮬레이션(리눅스용 파일을 흉내 내어 돌리는 방식)으로 돌아서 느려요. 맥에서는 검사와 미리보기까지만 하고, 큰 렌더와 GIF는 리눅스에서 뽑으세요.

Bob 3D 엔진이 정말 블렌더보다 빠른지, 리눅스와 맥북 M4 Pro에서 같은 부품 3개를 만들어 직접 테스트해봤습니다. 리눅스에서는 Bob이 Blender보다 50배에서 275배 빨리 끝났고, 메모리는 Blender의 60분의 1도 쓰지 않았어요. 맥에서는 리눅스용 파일을 Docker 안에서 흉내 내어 돌리는 에뮬레이션을 거쳐서 3.3배에서 7.5배에 그쳤어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797771453477-m3e7x1/bob-3d-engine-usage-1.gif)

&nbsp;

위 장면은 MCP 연결 없이 Claude Code에게 Bob 문법 설명을 읽히고 쓰게 한 스크립트 40줄이에요. 첫 판부터 부품 19개가 모두 구멍 없이 닫힌 모양(솔리드)으로 나왔고, 다듬은 뒤 부품 20개짜리 장면을 검사하는 데 0.09초가 걸렸어요.

2026년 12월 20일에 리눅스(x86-64) 서버와 맥북 M4 Pro의 Docker 안에서 해 본 내용이에요. Claude Code에 MCP로 붙인 뒤 말로 시키는 단계만 직접 못 해 봤고, 그 부분(6번 끝)은 공식 문서 기준으로 적었어요. 왜 맥에서 느린지, 숫자를 어떻게 쟀는지는 글 뒤쪽에 정리했어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797771453664-nz9als/bob-3d-engine-usage-2.png)

&nbsp;


| 무엇을                         | 리눅스 x86-64 (본래 속도)                        | 맥북 M4 Pro (Docker 안)                        |
| --------------------------- | ----------------------------------------- | ------------------------------------------- |
| 구멍 뚫린 판을 만들어 3D 파일(GLB)로 저장 | Bob 11.3ms · Blender 1,175ms · 104배       | Bob 56.1ms · Blender 320.1ms · 5.7배         |
| 와셔를 만들어 GLB로 저장             | Bob 3.7ms · Blender 1,013ms · 275배        | Bob 36.7ms · Blender 274.8ms · 7.5배         |
| T자 파이프를 만들어 GLB로 저장         | Bob 23.9ms · Blender 1,203ms · 50배        | Bob 89.0ms · Blender 297.8ms · 3.3배         |
| 그때 쓴 메모리(최대)                | Bob 1.8MB에서 3.8MB · Blender 230MB에서 235MB | Bob 19.8MB에서 21.9MB · Blender 263MB에서 305MB |
| 설치                          | Bob 1.1MB 파일 하나 · Blender 74초, 495MB      | Bob 같은 파일과 QEMU · Blender 93초, 989MB        |
| 눈사람 장면(부품 20개) 검사           | 0.09초                                     | 0.41초                                       |
| 같은 장면 미리보기 그림(400×225)      | 2.7초                                      | 13.8초                                       |
| 같은 장면 GIF 한 장(640×360)      | 약 14초                                     | 64초                                         |



| 준비물         | 제가 쓴 것                                                                    |
| ----------- | ------------------------------------------------------------------------- |
| Bob         | 0.1.10 (12월 20일 릴리스, 1,109,488바이트)                                        |
| 리눅스         | Ubuntu 24.04.5, x86-64, CPU 2개(Intel Xeon 2.20GHz), 메모리 12GB인 클라우드 서버     |
| 맥           | 맥북 M4 Pro, Docker 안 Ubuntu 24.04.5(arm64)와 QEMU 8.2.2, CPU 2개·메모리 4GB로 제한 |
| 비교 대상       | Blender 4.0.2(Ubuntu apt 패키지), Sculta 0.4.7                               |
| Claude Code | 2.1.353 (MCP 등록 확인용, 맥의 Debian 12 컨테이너, QEMU 7.2.22, Node 22.24.0)        |


## 1. Bob 3D 엔진을 설치하려면?

Bob은 릴리스 파일 하나를 받아 해시를 확인하고 실행 권한을 주면 설치가 끝나요. README에 있는 직접 내려받기 명령을 한 줄씩 돌렸어요.

```bash
curl -LO https://github.com/bndrwe/bob/releases/latest/download/bob-linux-x86_64
curl -LO https://github.com/bndrwe/bob/releases/latest/download/SHA256SUMS
sha256sum -c SHA256SUMS
chmod +x bob-linux-x86_64

```

```text
bob-linux-x86_64: OK

```

`OK`가 나오면 받은 파일이 릴리스에 올라온 것과 같다는 뜻이에요. 저는 이 파일을 홈의 `.local/bin` 폴더에 `bob`이라는 이름으로 옮겼어요.

```bash
mkdir -p ~/.local/bin
mv bob-linux-x86_64 ~/.local/bin/bob
~/.local/bin/bob version

```

```text
bob 0.1.10

```

이 폴더가 PATH에 들어 있으면 `bob`만 쳐도 돼요. 아래 명령은 모두 `bob`으로 적었어요.

맥에서는 이 파일이 바로 돌지 않아요. 저는 Docker에서 `ubuntu:24.04` 이미지로 컨테이너를 열고, 그 안에 QEMU(다른 CPU용 프로그램을 흉내 내서 돌려 주는 에뮬레이터)를 깔아 그 위에서 돌렸어요. QEMU는 Ubuntu의 `qemu-user-static` 패키지로 깔았어요.

```bash
qemu-x86_64-static ./bob-linux-x86_64 version

```

리눅스와 같은 버전 줄(`bob 0.1.10`)이 나오면 된 거예요.

## 2. Bob 문법은 어디서 배우나요?

Bob 문법은 `bob spec` 한 번이면 한 화면에 다 나와요. 31줄, 2,918바이트라 에이전트에게 통째로 읽혀도 부담이 없어요.

```bash
bob spec

```

```text
Bob-Pipe (Sculta-Pipe compatible): Z up, metres, degrees, # comments. More: bob spec materials|scene|anim|sculta|cli|all
name = shape(...) | op(...) | ...  (a line starting with | continues; _name: a helper, not exported)
…

```

모양(shape)을 만들고 `|`로 작업을 이어 붙이는 방식이에요. Z축이 위, 길이는 미터, 각도는 도예요. 재질·장면·애니메이션까지 다 보려면 `bob spec all`을 쳐요(77줄, 8,156바이트).

## 3. Bob으로 모델을 만들고 검사하려면?

Bob은 `bob eval`로 스크립트를 실행하고, 부품마다 제대로 닫힌 모양인지 검사한 결과를 돌려줘요. 맨 위 장면에서 눈사람만 떼어 낸 스크립트예요. 스크립트는 `scene` 폴더에 두고 결과는 `out` 폴더에 받았어요.

```text
# A snowman. Metres, Z up.
smooth(35)

snowman = sphere(0.42, segs=48, rings=24, z0=0)
  | add(sphere(0.30, segs=48, rings=24, at=(0, 0, 0.98)))
  | add(sphere(0.21, segs=48, rings=24, at=(0, 0, 1.42)))
  | smooth()
  | mat(color=(0.93, 0.95, 0.98), roughness=0.9)
nose = cone(0.035, 0.005, 0.24, rot=(90, 0, 0), at=(0, -0.30, 1.42)) | mat(color=(1.0, 0.4, 0.05), roughness=0.6)
eyes = sphere(0.024, at=[(-0.075, -0.19, 1.49), (0.075, -0.19, 1.49)]) | mat(color=(0.02, 0.02, 0.02), roughness=0.4)
buttons = sphere(0.028, at=[(0, -0.285, 1.07), (0, -0.30, 0.98), (0, -0.285, 0.89)]) | mat(color=(0.02, 0.02, 0.02), roughness=0.4)
scarf = torus(0.175, 0.05, at=(0, 0, 1.25)) | mat("fabric", color=(0.78, 0.05, 0.08))
hat = cyl(0.19, 0.025, z0=1.575) + cyl(0.12, 0.2, z0=1.59) | mat(color=(0.04, 0.04, 0.05), roughness=0.5)
arms = tube([(0.24, 0, 1.02), (0.52, -0.02, 1.22), (0.70, -0.04, 1.18)], 0.016) + tube([(-0.24, 0, 1.02), (-0.50, -0.02, 1.30), (-0.66, -0.04, 1.48)], 0.016) | mat(color=(0.22, 0.13, 0.07), roughness=0.9)

ground(color=(0.90, 0.93, 0.97), roughness=0.95)
world(top=(0.10, 0.15, 0.34), horizon=(0.62, 0.68, 0.86), strength=0.85, fog=0.012, fog_color=(0.62, 0.68, 0.86))
light("area", at=(-2.6, -3.2, 3.6), look=(0, 0, 0.8), size=2.2, power=520, color=(1.0, 0.93, 0.82))
camera((0.4, -4.2, 1.5), (0, 0, 0.85), fov=30)

```

구 3개를 `add`로 이어 붙여 몸을 만들고, `mat`으로 색과 거칠기를 줬어요. 아래 네 줄은 바닥, 하늘, 조명, 카메라예요.

```bash
bob eval scene/snowman.pipe

```

```text
OK [38.43ms] parts=7
- snowman: V=2594 F=2640 WT=ok NM=0 B=0 g=0 vol=0.4445 bbox=[-0.42,-0.42,0.00]..[0.42,0.42,1.63]
…
- scarf: V=512 F=512 WT=ok NM=0 B=0 g=1 vol=0.008362 bbox=[-0.22,-0.22,1.20]..[0.22,0.22,1.30]
…

```

부품 7개가 0.04초에 만들어졌어요. `WT=ok`는 물이 새지 않게 닫힌 솔리드라는 뜻이에요. 3D 프린터나 게임 엔진에 넣어도 구멍 난 면이 없다는 거예요. `g`는 뚫린 구멍 수라서 고리 모양인 목도리만 1이고, `vol`은 부피, `bbox`는 차지하는 범위예요. `--json`을 붙이면 같은 내용이 에이전트가 읽기 좋은 JSON으로 나와요.

### Bob은 실수를 어떻게 알려 주나요?

Bob은 틀린 곳을 줄 번호와 고칠 방법까지 붙여서 알려 줘요. 일부러 네 가지를 틀리게 써서 테스트해봤습니다.

머리를 10cm 높여서 몸통에서 떨어뜨렸을 때예요.

```text
warning: line 4: snowman is 2 separate pieces: what was added near (0.000, 0.000, 1.520) does not touch the rest

```

코를 얼굴에서 3mm 띄웠을 때예요.

```text
warning: parts "snowman" and "nose" almost touch (gap 0.0030); join them with add() or move one

```

`mat`을 `matt`으로 잘못 쳤을 때와, 없는 옵션을 넣었을 때예요.

```text
error: line 12 col 47: unknown function 'matt'; did you mean 'mat'?
error: line 12 col 9: torus: unknown keyword 'thickness' (valid: R r segs rings axis rot z0 at)

```

한 가지는 알아 두세요. 「almost touch」 경고는 부품이 많으면 나오지 않아요. 부품 20개짜리 전체 장면에서는 코를 0.2mm부터 10mm까지 띄워 봐도 경고가 없었어요. 소스([src/lang.rt](https://github.com/Bndrwe/bob/blob/main/src/lang.rt))를 보니 보이는 부품이 8개를 넘으면 이 검사를 건너뛴다고 적혀 있어요. 부품이 많은 장면은 미리보기 그림으로 한 번 더 확인해야 해요.

## 4. Bob으로 미리보기와 렌더, GIF를 뽑으려면?

Bob은 `--preview --render`로 작은 미리보기를 먼저 보고, 괜찮으면 크기와 샘플 수를 올려 렌더해요. 미리보기는 가로 400픽셀, 픽셀당 샘플 8개로 그려요.

```bash
bob eval --preview --render out/snowman-preview.png scene/snowman.pipe

```

```text
OK [1678.59ms] parts=7
…
wrote out/snowman-preview.png

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797771453678-rddvdr/bob-3d-engine-usage-3.png)

&nbsp;

리눅스에서 1.7초가 걸렸어요. 큰 그림은 `--size`와 `--spp`(픽셀 하나에 쏘는 빛 샘플 수, 높을수록 깨끗하고 느려요)를 줘요. 트리와 선물 상자까지 넣은 전체 장면 `xmas.pipe`를 이렇게 뽑았어요.

```bash
bob eval --size 1280x720 --spp 48 --render out/xmas-still.png scene/xmas.pipe

```

```text
OK [156905.46ms] parts=20
…
wrote out/xmas-still.png

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797771453673-bbrdae/bob-3d-engine-usage-4.png)

&nbsp;

1280×720 한 장에 2분 37초가 걸렸어요. Bob 릴리스 파일은 그래픽 카드를 쓰지 않고 CPU로만 그리고, 제 서버는 CPU가 2개뿐이었어요.

GIF는 `--frames`와 `--fps`를 주고 파일 이름을 `.gif`로 쓰면 돼요. Bob은 그림 한 장마다 스크립트를 다시 실행하면서 `frame`(지금 몇 번째 장)과 `frames`(전체 장수) 값을 넣어 줘요. 저는 카메라 위치를 이 값으로 계산해서 좌우로 돌게 했어요.

```text
_a = radians(-90 + 32 * sin(2 * pi * frame / frames))
camera((0.15 + 4.3 * cos(_a), 0.1 + 4.3 * sin(_a), 1.75), (0.15, 0.1, 0.80), fov=33)

```

```bash
bob eval --frames 40 --fps 10 --size 640x360 --spp 16 --render out/xmas.gif scene/xmas.pipe

```

```text
OK [547960.06ms] parts=20
…
wrote out/xmas.gif

```

640×360 40장에 9분 8초, 한 장에 약 14초였어요. 다만 Bob이 바로 쓴 GIF는 색이 256개로 줄면서 하늘에 자잘한 무늬가 생겼어요. 그래서 맨 위 GIF는 같은 장면을 PNG 40장으로 뽑아(파일 이름만 `.png`로 바꾸면 돼요) ffmpeg로 묶은 거예요. 걸린 시간은 똑같이 9분 8초였어요.

```bash
bob eval --frames 40 --fps 10 --size 640x360 --spp 16 --render out/frames/x.png scene/xmas.pipe
ffmpeg -framerate 10 -i out/frames/x_%04d.png -vf "split[a][b];[a]palettegen=stats_mode=full[p];[b][p]paletteuse=dither=sierra2_4a" -loop 0 out/xmas-clean.gif

```

저장소에 든 주전자 예제(`examples/teapot.pipe`)도 테스트해봤습니다. 640×480, 64샘플 한 장에 2분 2초가 걸렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797771453669-lkio0t/bob-3d-engine-usage-5.png)

&nbsp;

## 5. Bob 모델을 GLB·STL로 내보내려면?

Bob은 `--out`에 파일 이름을 주면 GLB·STL·OBJ로 내보내요. 장면 전체를 내보내려면 `--scene`을 붙여요.

```bash
bob eval --scene --out out/xmas.glb scene/xmas.pipe

```

```text
…
wrote out/xmas.glb

```

0.13초 만에 2,992,292바이트짜리 GLB가 나왔어요. Blender에서 열어 보니 메시 20개, 재질 20개, 카메라 1개, 조명 3개가 그대로 들어왔어요.

`--scene`을 빼면 마지막 부품 하나만 나가요. 눈사람 스크립트를 `--out out/snowman.stl`로만 내보냈더니 맨 끝에 적은 팔(arms)만 들어 있었어요. 3D 프린터용 STL은 `bob inspect`로 다시 검사할 수 있어요.

```bash
bob eval --scene --out out/snowman-all.stl scene/snowman.pipe
bob inspect out/snowman-all.stl

```

```text
…
wrote out/snowman-all.stl
- out/snowman-all.stl: V=5780 F=11520 WT=ok NM=0 B=0 g=1 vol=0.4658 bbox=[-0.67,-0.42,0.00]..[0.70,0.42,1.79]

```

장면 전체를 합친 STL도 `WT=ok`, 곧 닫힌 솔리드로 나왔어요.

## 6. Bob을 Claude Code에 MCP로 연결하려면?

Bob은 MCP 서버 파일(`bob-mcp.py`)을 받아 `claude mcp add`로 등록하면 Claude Code에 연결돼요. MCP는 Claude가 다른 프로그램을 만질 수 있게 이어 주는 연결 방식이에요. 서버는 파이썬 파일 하나(29,799바이트)이고 따로 깔 패키지가 없어요.

```bash
curl -fsSL -o ~/.local/bin/bob-mcp.py https://raw.githubusercontent.com/Bndrwe/bob/38c5000dbf6ed1eefd38a730b6f7eb4f13010538/tools/mcp/bob-mcp.py
claude mcp add -s user bob -- python3 ~/.local/bin/bob-mcp.py
claude mcp list

```

```text
Added stdio MCP server bob with command: python3 /root/.local/bin/bob-mcp.py to user config
…
bob: python3 /root/.local/bin/bob-mcp.py - - Not checked (folder not trusted; run `claude` here)

```

등록은 됐고, 연결 확인은 건너뛰었다고 나왔어요. Claude Code가 아직 이 폴더를 믿어도 되는지 확인받지 않았다는 뜻이라, 메시지대로 그 폴더에서 `claude`를 한 번 실행한 뒤 다시 보면 돼요.

그래서 서버가 실제로 답하는지는 Claude Code가 보내는 것과 같은 MCP 메시지를 직접 보내서 확인했어요. 도구는 4개였어요.


| 도구      | 하는 일                                                  |
| ------- | ----------------------------------------------------- |
| spec    | Bob 문법 설명을 돌려줘요                                       |
| eval    | 스크립트를 실행하고 부품별 검사 결과와 경고를 JSON으로 돌려줘요. 파일로 내보낼 수도 있어요 |
| render  | 그림·GIF로 렌더하고, PNG면 그림 자체를 함께 돌려줘요                     |
| inspect | 이미 있는 STL·OBJ 파일을 검사해요                                |


눈사람 스크립트를 `eval`에 넣으니 위와 같은 검사 결과가 JSON으로 왔고, 코를 3mm 띄운 판에는 같은 경고가 `warnings`에 담겨 왔어요. `render`를 미리보기로 부르면 43,744바이트 PNG가 응답에 그대로 실려 와요. 에이전트가 자기가 만든 모양을 직접 보고 고칠 수 있는 구조예요. 저장소에 든 MCP 시험(`tools/mcp/test_mcp.py`)도 리눅스에서 통과했어요.

```text
…
PASS: 0 failed

```

Claude Code에서는 평소처럼 말로 시키면 된다고 README에 적혀 있어요. 예를 들면 호두나무 탁자 위의 흰 도자기 머그컵을 아침 햇살로 렌더하고 Blender에서 열 GLB도 달라는 식이에요.

## 설치 전에 알아 둘 점은?

Bob의 설치 스크립트와 MCP 서버 코드를 읽어 본 판정은 「주의」예요. 바깥으로 데이터를 보내거나 키를 읽는 코드는 찾지 못했지만, 아래 세 가지는 알고 쓰는 게 좋아요. 릴리스 파일이 공개 소스로 빌드한 것과 같은지까지는 확인하지 못했어요.

- 한 줄 설치(`tools/install.sh`)는 받은 파일의 해시를 대조하지 않고 버전도 고정하지 않아요. 그래서 저는 1번처럼 직접 받아 `sha256sum`으로 확인했어요.
- 맥에서 설치 스크립트를 쓰면 Docker로 돌리는데, 홈 폴더 전체를 읽고 쓸 수 있게 붙이고 네트워크도 막지 않아요. Docker 안이라고 내 파일과 떨어져 있는 게 아니에요.
- 설치 스크립트는 묻지 않고 홈의 `.claude/skills/bob/SKILL.md`를 만들고 `.local/bin` 폴더의 `bob`, `bob-mcp.py`를 덮어써요. MCP 서버는 절대 경로도 받아서, 작업 폴더 밖에도 결과 파일을 쓸 수 있어요.

## 왜 맥에서는 Bob이 느린가요?

Bob은 64비트 리눅스(x86-64)용 파일 하나만 나오기 때문에, 애플 실리콘 맥에서는 에뮬레이터를 거쳐서 느려요. README는 Bob을 만든 언어인 Rattle의 컴파일러가 x86-64 리눅스만 지원해서라고 설명해요.

제가 잰 숫자로 보면 이래요.

- 같은 부품을 만들 때 Bob은 리눅스에서 3.7ms에서 23.9ms였는데, 맥의 QEMU 안에서는 36.7ms에서 89.0ms로 4배에서 10배 느려졌어요.
- Blender는 반대로 맥에서 더 빨리 켜졌어요. 아무것도 안 하고 켰다 끄는 데 리눅스 서버는 1,085ms, 맥은 227ms였어요. 두 기계의 CPU가 다르다는 점은 감안하세요.
- 그래서 맥에서는 모델을 만드는 계산만 보면 Blender가 더 빨랐어요(구멍 뚫린 판: Bob 48ms, Blender 36ms). 맥에서 Bob이 앞선 건 프로그램이 켜지는 시간이 짧아서예요.

README에 따르면 Docker의 기본 Rosetta 에뮬레이션은 Bob에서 틀린 결과를 내요(모서리 깎기가 틀리고 자르기에서 멈춤, [이슈 34번](https://github.com/Bndrwe/bob/issues/34)). 그래서 설치 스크립트는 QEMU를 쓰고, Docker를 직접 꾸몄다면 Docker Desktop의 「Use Rosetta」를 끄라고 해요.

컨테이너의 CPU 수를 제한했다면 `render(threads=2)`처럼 스레드 수를 맞추는 게 좋아요. 제 컨테이너는 CPU 2개로 제한했는데 Bob은 스레드 12개를 띄웠고, 2개로 맞추니 주전자 예제 미리보기가 58.4초에서 26.5초로 줄었어요.

## Bob이 블렌더보다 몇 배 빠른지는 어떻게 테스트했나요?

Bob과 Blender에 같은 부품 3개를 만들게 하고, 프로그램을 켜서 GLB 파일을 저장할 때까지 걸린 전체 시간을 쟀어요. 5번씩 돌려 가운데 값을 썼어요.

- 부품은 Bob 저장소의 `bench/tasks`에 있는 `flange_plate`, `washer`, `pipe_tee`예요.
- Bob은 `bob eval --out 부품.glb 부품.pipe`로 돌렸어요.
- Blender는 같은 크기와 순서로 만드는 파이썬 스크립트를 제가 따로 써서 화면 없이(`blender -b`) 돌렸어요. 공식 벤치마크의 스크립트가 아니에요.
- 두 결과의 부피가 같은지도 봤어요. 판은 2.575와 2.5746, 와셔는 0.1807과 0.1807, T자 파이프는 3.13과 3.1302였어요.
- 메모리는 GNU time이 알려 주는 최대 사용량이에요.

README의 숫자와 나란히 놓으면 이래요.


| 항목       | README (Bob 0.1.7, 부품 31개) | 제가 잰 값 (Bob 0.1.10, 부품 3개, 리눅스) |
| -------- | -------------------------- | ------------------------------- |
| 전체 실행 시간 | 평균 192배 빠름 (70배에서 407배)    | 50배에서 275배 빠름                   |
| 메모리      | 115배 적게 씀                  | 63배에서 131배 적게 씀                 |
| 켜지는 시간   | Bob 0.95ms · Blender 413ms | Bob 0.6ms · Blender 1,085ms     |


제 값은 README 범위(70배에서 407배)와 겹쳤고, 가장 낮은 50배는 README의 가장 낮은 값보다 낮았어요. 다만 README도 밝히듯 시험 부품이 작아서 Blender가 켜지는 시간이 숫자의 대부분이에요. README는 큰 장면(메시 62개)에서는 예전 버전 Bob이 약 7배 빨랐다고 적었어요.

SNS에 도는 숫자와 지금 README가 조금 달라요. 제가 본 [Threads 소개 글](https://www.threads.com/share/FsT-pshbR)은 189배, 1.35MB, 메모리 98분의 1이라고 했는데 12월 20일 README는 192배, 1.11MB, 115분의 1이에요. README 숫자는 Bob 0.1.7로 잰 것이고 지금 릴리스는 0.1.10이에요. 릴리스가 한국 시간 12월 20일 새벽 1시부터 오후 2시까지 13시간 동안 10번 나왔으니, 버전이 바뀌면서 숫자도 같이 바뀐 것으로 보여요.

## Bob과 Sculta 차이는 뭔가요?

Bob은 Sculta와 호환되는 문법에 조명, 사진 같은 렌더, 애니메이션을 더한 도구이고, Sculta는 맥과 윈도우에서도 바로 돌고 도면과 STEP 파일까지 내보내는 도구예요. Sculta(옛 Forma)는 스크립트로 3D 부품을 만드는 도구로, Bob이 그 문법을 따랐어요. 같은 리눅스 서버에서 Bob 저장소의 시험 부품 32개를 둘 다 테스트해봤습니다.


| 항목                    | Bob 0.1.10                     | Sculta 0.4.7                     |
| --------------------- | ------------------------------ | -------------------------------- |
| 돌아가는 곳                | 리눅스 x86-64 (맥·윈도우는 Docker·WSL) | 리눅스·맥·윈도우용 파일이 따로 있음             |
| 실행 파일 크기 (리눅스 x86-64) | 1,109,488바이트                   | 4,109,160바이트                     |
| 부품 32개 전체 실행 시간       | 32개 모두 Bob이 빠름                 | 평균 2.2배 느림 (1.3배에서 4.1배)         |
| 메모리(최대)               | 1.0MB에서 4.8MB                  | 2.8MB에서 4.4MB (평균 1.7배)          |
| 그림                    | 조명을 놓고 패스 트레이싱으로 렌더, GIF       | 제가 써 본 건 4면 미리보기 그림              |
| 내보내기                  | GLB, STL, OBJ                  | GLB, STEP, 3MF, STL, OBJ, SVG 도면 |
| 라이선스                  | MIT                            | GPL-3.0                          |


속도와 메모리만 비교한 값이에요. 두 도구가 부품마다 똑같은 모양을 만들었는지는 확인하지 못했어요.

패스 트레이싱은 빛이 튕기는 길을 따라가며 계산해서 사진처럼 그리는 방식이에요. README에 따르면 Bob에는 Sculta의 `nurbs`, `unwrap`, `remesh`, `decimate`, `bisect`, `group`, `pivot`이 아직 없고, Sculta의 스크립트 719개 중 659개가 Bob에서 같은 결과를 내요. 색 숫자를 읽는 방식도 서로 달라서(Bob은 선형 값, Sculta는 sRGB), Sculta 스크립트를 그대로 돌리면 색이 다르게 나온다고 해요.

Sculta 설치와 MCP 연결은 예전 글 [Sculta(옛 Forma) MCP 설정 방법, 블렌더 없이 3D 부품·PNG까지](https://develog.develrocket.com/@wnqudgus1234/forma-3d-mcp-setup-guide)에 정리해 뒀어요. Blender를 그대로 두고 AI로 조작하는 방법은 [Claude Code 블렌더 MCP 연결 방법](https://develog.develrocket.com/@wnqudgus1234/claude-code-blender-mcp)과 [rust-blender-mcp 사용법](https://develog.develrocket.com/@wnqudgus1234/rust-blender-mcp-guide)에 있어요.

### Bob을 만든 Rattle은 어떤 언어인가요?

Rattle은 Anthropic이 GitHub에 공개한 연구용 프로그래밍 언어예요. Rust와 비슷한 문법에, 프로그램이 의도대로 동작하는지 증명하는 기능을 더한 언어라고 README가 소개해요.

## 해 보니

가장 와닿은 건 검사 속도였어요. 부품 20개짜리 장면을 고치고 다시 검사하는 데 0.09초라, 에이전트가 틀린 곳을 고쳐 가며 몇 번이고 다시 돌려도 부담이 없어요. 설치도 1.1MB 파일 하나라 74초에 495MB를 깔아야 했던 Blender와 차이가 컸어요. 아쉬운 건 렌더인데, CPU로만 그려서 1280×720 한 장에 2분 37초, 4초짜리 GIF에 9분 8초가 걸렸고, 맥에서는 같은 그림이 5배쯤 더 걸렸어요.

## 자주 묻는 질문

### Q. Bob 3D 엔진은 애플 실리콘 맥에서 Docker로 무료로 쓸 수 있나요?

세 가지 다 돼요. Bob은 MIT 라이선스라 무료이고 API 키도 필요 없어요. 애플 실리콘 맥에서는 Docker 안에서 QEMU 에뮬레이션으로 돌아요. 다만 제 맥북 M4 Pro에서는 리눅스보다 4배에서 10배 느렸고, Docker의 Rosetta 설정은 끄라고 README가 안내해요.

### Q. Bob 3D 엔진은 블렌더(Blender)를 대체할 수 있나요?

에이전트가 스크립트로 부품을 만들고 검사하고 렌더하는 일은 Bob으로 대신할 수 있어요. 손으로 다듬기, 그래픽 카드 렌더, 큰 장면은 Blender가 맡아야 해요. README도 손으로 고칠 때는 Bob이 내보낸 GLB를 Blender에서 열라고 해요.

### Q. Bob과 Sculta 중 무엇을 써야 하나요?

리눅스에서 조명을 넣은 그림이나 GIF까지 뽑으려면 Bob, 맥·윈도우에서 바로 돌리거나 STEP·도면이 필요하면 Sculta가 맞아요. 속도는 제 측정에서 Bob이 평균 2.2배 빨랐어요.

### Q. Bob MCP를 등록했는데 claude mcp list에 Not checked (folder not trusted)가 나와요.

MCP 서버 등록은 된 상태예요. Claude Code가 그 폴더를 아직 믿는다고 확인받지 않아 연결 검사를 건너뛴 거예요. 메시지 안내대로 그 폴더에서 claude를 한 번 실행한 뒤 다시 확인하세요.

### Q. Bob은 그래픽 카드(GPU)가 있어야 하나요?

아니요. Bob 릴리스 파일은 CPU로만 렌더해서, 모델 검사는 0.1초 안에 끝나도 렌더는 한 장에 몇 초에서 몇 분이 걸려요. README에는 애플 실리콘용 Metal과 윈도우용 CUDA 렌더러가 실험 단계로 따로 있다고 적혀 있어요.

### Q. Bob 3D 엔진 GitHub 주소와 라이선스는요?

[github.com/Bndrwe/bob](https://github.com/Bndrwe/bob)이고 MIT 라이선스예요. 릴리스에는 리눅스 x86-64용 파일 `bob-linux-x86_64` 하나와 해시 파일 `SHA256SUMS`가 올라와 있어요.

## 출처

- Bob GitHub 저장소와 README: [https://github.com/Bndrwe/bob](https://github.com/Bndrwe/bob)
- Bob 릴리스 목록(v0.1.10): [https://github.com/Bndrwe/bob/releases](https://github.com/Bndrwe/bob/releases)
- Bob 벤치마크 방법과 부품별 표: [https://github.com/Bndrwe/bob/blob/main/bench/results/BLENDER.md](https://github.com/Bndrwe/bob/blob/main/bench/results/BLENDER.md)
- Bob MCP 서버 문서: [https://github.com/Bndrwe/bob/blob/main/tools/mcp/README.md](https://github.com/Bndrwe/bob/blob/main/tools/mcp/README.md)
- 맥 Rosetta 문제(이슈 34번): [https://github.com/Bndrwe/bob/issues/34](https://github.com/Bndrwe/bob/issues/34)
- Sculta GitHub 저장소: [https://github.com/wrong-nebula/sculta](https://github.com/wrong-nebula/sculta)
- Rattle GitHub 저장소: [https://github.com/anthropics/rattle](https://github.com/anthropics/rattle)
- Claude Code MCP 공식 문서: [https://code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)

&nbsp;
