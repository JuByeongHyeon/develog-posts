# pixelcore(픽셀코어) 스킬 사용 방법, Claude Code용 도트 픽셀아트 엔진으로 GIF·MP4를 이미지 생성 AI 없이 뽑아 봤어요

> 디벨로그에서 쓴 글 · 2026-12-07
>
> https://develog.develrocket.com/@wnqudgus1234/pixelcore-skill-guide

> **요약**
>
> - pixelcore는 Claude Code·Codex에 넣는 **도트(픽셀아트) 스킬**이에요. 그림을 붙여 넣지 않고, 엔진이 빛과 그림자를 계산해서 장면·루프 영상·작은 게임을 만들어요.
> - 설치는 `npx skills add xikhar/pixelcore` 한 줄이에요. 스크립트를 돌리려면 Node 22 이상과 Chrome(또는 Chromium)이 있어야 해요.
> - 직접 해 본 것: 설치 → `selftest` → 데모 장면 PNG 3장 → 4초 GIF·MP4 → 말로 쓴 장면 계획으로 첫 프레임 그리기.
> - 버전: pixelcore 0.2.0(커밋 `d6ed15e`), skills CLI 1.10.1, Node 22.23.5, Chromium 156.
> - 가격: 무료(MIT). 이미지 생성 API는 안 써요. 스킬을 돌리는 에이전트 요금만 들어요.

2026년 12월 7일, 시험용 리눅스 컨테이너(Node 22.23.5, Chromium 156, ffmpeg 5.1.9)에서 pixelcore 0.2.0으로 직접 해 본 내용이에요. Claude Code에게 말로 장면을 시키는 단계는 이번엔 안 해 봤어요. 그 부분은 공식 문서 기준으로 적었어요.

pixelcore를 쓰려면 `npx skills add xikhar/pixelcore -a claude-code`로 스킬을 깔고, Claude Code에게 "6초짜리 도트 루프 만들어 줘"처럼 말하면 돼요. 스킬에 든 WebGL2 엔진이 빛을 계산하고, 함께 오는 Node 스크립트가 PNG·GIF·MP4로 뽑아 줘요. 저는 에이전트 없이 스크립트만 돌려서 GIF와 MP4까지 나오는 걸 확인했어요.

## pixelcore란?

pixelcore는 "빛이 계산되는 도트 그림"을 만드는 에이전트 스킬이에요. 에이전트 스킬은 Claude Code가 특정 일을 할 때 꺼내 읽는 설명서와 도구 묶음이에요.

보통 도트 그림은 스프라이트(미리 그린 그림 조각)를 붙여서 만들어요. pixelcore는 그런 그림을 하나도 안 써요.

- 장면을 **깊이별 층**(앞·가운데·먼 배경·하늘)으로 나눠요.
- 층마다 **모양·면의 방향·재질**을 정해요.
- 그 위에 **빛**(해, 등불, 그림자, 안개, 반사)을 엔진이 계산해요.
- 마지막에 정해 둔 **팔레트 색으로 맞춰서** 도트 느낌을 내요.

엔진은 의존성 없는 WebGL2 모듈 146개로 되어 있어요. 만들 수 있는 것은 정지 그림(still), 루프(loop), 짧은 영상(film), 작은 게임(game), 캐릭터 시트(character), UI 화면(ui)이에요.

만든 사람 @xikhar가 12월 4일 X에 올린 소개 글은 좋아요 1,926개, 북마크 2,193개, 조회 15만 회를 넘었어요(12월 7일 아침 기준). 일본어 소개 글도 좋아요 869개를 받았어요. 저장소는 별 783개, 포크 72개였어요.

## 준비물과 버전


| 칸     | 제가 넣은 것                                             |
| ----- | --------------------------------------------------- |
| 스킬    | `xikhar/pixelcore` 0.2.0, 커밋 `d6ed15e` (2026-12-06) |
| 설치 도구 | `skills` CLI 1.10.1 (npm)                           |
| Node  | 22.23.5 (22 이상 필요)                                  |
| 브라우저  | Chromium 156 (Chrome이어도 돼요)                         |
| 영상    | ffmpeg 5.1.9 (없으면 PNG 프레임만 나와요)                     |
| 에이전트  | Claude Code (대화 단계는 공식 문서 기준)                       |


## 1. Claude Code에 pixelcore 설치하려면?

프로젝트 폴더에서 돌려요. 저는 `@1.10.1`로 설치 도구 버전을 고정했어요.

```bash
npx -y skills@1.10.1 add xikhar/pixelcore -a claude-code -y

```

제가 받은 마지막 화면이에요.

```
◇  Installed 1 skill ──────────────╮
│                                  │
│  ✓ pixelcore (copied)            │
│    → ./.claude/skills/pixelcore  │
│                                  │
├──────────────────────────────────╯

└  Done!  Review skills before use; they run with full agent permissions.

```

- 모든 프로젝트에서 쓰려면 `-g`를 붙여요. 그러면 `~/.claude/skills/`에 들어가요.
- 손으로 넣어도 돼요. 저장소의 `skills/pixelcore/` 폴더를 `~/.claude/skills/pixelcore/`로 복사하면 돼요.
- 설치 도구가 보내는 사용 기록을 끄려면 명령 앞에 `DISABLE_TELEMETRY=1`을 붙여요. 이건 설치 도구 코드를 읽고 확인한 내용이에요.

아래 명령에서 `$S`는 스킬 폴더예요. 저는 `/work`에서 설치해서 `S=/work/.claude/skills/pixelcore`로 두고 썼어요. 결과 파일은 시험 환경에서 꺼내려고 `/out`에 저장했어요.

## 2. selftest로 내 컴퓨터에서 돌아가는지 확인하기

스크립트가 Chrome을 띄워 WebGL2가 되는지, 화면을 찍을 수 있는지 한 번에 검사해요.

```bash
CHROME=/usr/bin/chromium node $S/scripts/selftest.mjs

```

Chrome은 보통 알아서 찾아요. 못 찾을 때만 `CHROME=경로`를 앞에 붙여요. 저는 Chromium 경로를 직접 줬어요. 제 결과예요.

```
ok    Node 22.23.5 (global WebSocket)
ok    PNG encode/decode round-trip, Oklab, resize
ok    ffmpeg: ffmpeg — ffmpeg version 5.1.9-0+deb12u1 Copyright (c) 2000-2026 the F
ok    Chrome: /usr/bin/chromium
ok    WebGL2 via ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (LLVM 16.0.0) (0x0000C0DE)), SwiftShader driver) (SOFTWARE, gpu=swiftshader)
WARN  software WebGL2 (SwiftShader): correct but slow; frame-time numbers mean nothing
ok    EXT_color_buffer_float (float render targets)
ok    rAF 59.9 fps
ok    WebGL2 test page rendered (FBO RGBA16F), console captured
ok    screenshot 800x450, not blank (9309 colours)
ok    keyboard + mouse input delivered
WARN  page rAF 49.83 fps (expected ~60; battery saver or a loaded machine)
ok    perf picks up window.__px.stats()
ok    page contract: __px.capture final/depth decoded (320x180, 53 colours)
ok    page contract: time(t) is reproducible (same t -> same bytes)
ok    no uncaught page errors
selftest: PASS (0 failed, 2 warning(s)); screenshots in /tmp/pixelcore-selftest

```

제 시험 환경은 그래픽 카드가 없어서 소프트웨어 WebGL2(SwiftShader)로 돌았어요. 결과는 맞지만 느리다고 경고가 나왔어요. 그래픽 카드가 있는 컴퓨터에서는 속도가 다를 거예요. 그건 이번엔 안 재 봤어요.

## 3. 데모 장면을 PNG로 찍으려면?

`new-project`가 엔진과 첫 페이지를 새 폴더에 복사해요. `--kind`를 안 주면 뜯어보기 좋은 데모 장면이 들어가요. 크기는 `16:9-tiny`(320×180)로 했어요.

```bash
node $S/scripts/new-project.mjs /work/demo --size 16:9-tiny

```

```
new-project: OK demo — engine 146 file(s), starter 3 file(s), internal 320x180 (1 size line(s) set)

```

폴더에는 `DECISIONS.md`, `engine/`, `index.html`, `main.js`가 생겨요. 이어서 다음에 할 일을 포트 번호와 함께 길게 알려 줘요.

이제 장면을 찍어요. `--view`로 최종 화면과 디버그 화면 두 개를 같이 찍었어요. 페이지를 띄울 로컬 서버는 스크립트가 알아서 켜요. 명령의 `$PAGE`는 그 서버의 페이지 주소예요. 저는 `localhost:8401`을 http 주소로 넣었어요(포트는 `PX_PORT`와 같게).

```bash
cd /work/demo
export PX_PORT=8401
node $S/scripts/shot.mjs "$PAGE" --out /out/starter.png --view final,albedo,light --scale 3 --strict

```

```
shot: final -> /out/starter.png (960x540, 32.8 KB)
shot: albedo -> /out/starter_albedo.png (960x540, 29.2 KB)
shot: light -> /out/starter_light.png (960x540, 51.0 KB)
shot: 0 console errors, 0 exceptions, 0 failed requests, 0 GL errors — --strict: OK
shot: OK 3 file(s) in 36.9s  [software WebGL2]

```

세 장을 나란히 보면 이 엔진이 뭘 하는지 바로 보여요.

- **final**: 폐허 사이 벽돌집, 등불, 위에서 내려오는 빛줄기가 있는 완성 화면이에요.
- **albedo**: 빛을 빼고 재질 색만 남긴 화면이에요. 전부 어둡고 밋밋해요.
- **light**: 빛만 따로 본 화면이에요. 등불이 비추는 곳만 따뜻하게 밝아요.

그림에 그림자를 칠한 게 아니라 엔진이 계산한 거예요. `--strict`는 콘솔 오류나 WebGL 오류가 하나라도 있으면 실패로 끝내는 검사예요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978722-65ksts/starter-final-albedo-light.gif)

## 4. GIF·MP4로 녹화하려면?

`record`는 시간을 한 프레임씩 넘기며 찍어요. 그래서 같은 명령이면 늘 같은 영상이 나와요. `--gif`를 주면 GIF도 같이 만들어요.

```bash
node $S/scripts/record.mjs "$PAGE" --out /out/starter.mp4 --seconds 4 --fps 20 --gif /out/starter.gif

```

```
record: first frames ~8560 ms/frame -> at least 685 s for 80 frames; later frames are often 1.5-2.5x slower (--dry-estimate times the middle and end)
record: 26 % in 180 s, now 8532 ms/frame -> about 504 s left
record: 51 % in 353 s, now 8695 ms/frame -> about 340 s left
record: 76 % in 527 s, now 8676 ms/frame -> about 165 s left
record: mp4 -> /out/starter.mp4 (1280x720, x4 nearest, 99.4 KB, h264 yuv420p, 80 frames)
record: gif -> /out/starter.gif (x2, 617.2 KB)
record: contact sheet -> /out/starter.mp4.sheet.png (20 frames, every 4)
record: OK 80 frames @ 20 fps (time mode, 320x180 internal) in 687.7s; facts -> /out/starter.mp4.json

```

4초 영상에 약 11분 걸렸어요. 소프트웨어 WebGL2라 한 프레임에 8.6초씩 들었어요. 길게 뽑기 전에 `--dry-estimate`로 걸릴 시간을 먼저 재 보는 게 좋아요.

나온 영상에서는 사람이 오른쪽으로 걸어가고, 화면이 따라 움직이고, 벽돌집 등불 빛이 계속 계산돼요. MP4는 320×180을 4배로 키워 1280×720이 됐어요. 도트가 뭉개지지 않게 정수 배로만 키워요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978704-u8zvj7/starter-walk.gif)

&nbsp;

녹화가 끝나도 로컬 서버는 뒤에서 계속 떠 있어요. 다 쓰면 꺼요.

```bash
node $S/scripts/serve.mjs --port 8401 --stop

```

## 5. 말로 쓴 장면 계획으로 첫 프레임 그리기

Claude Code가 하는 일의 앞부분을 손으로 따라 해 봤어요. 스킬은 먼저 장면을 "계획"(brief)으로 적어요. 층, 모양, 재질, 빛, 움직임을 화면 비율 숫자로 쓰는 JSON이에요. 빈 양식은 이렇게 받아요.

```bash
node $S/scripts/refkit.mjs plan --template --size 320x180 > brief.json

```

저는 "밤, 창문에 불 켜진 집과 가로등 하나, 뒤에 언덕"을 적었어요. 가로등 부분만 보여 드릴게요.

```json
{ "id": "post", "plane": "play", "box": [0.68, 0.48, 0.012, 0.3], "tone": "#303030", "form": "flat", "role": "mass" },
{ "id": "bulb", "plane": "play", "box": [0.665, 0.46, 0.022, 0.03], "tone": "#ffe0a0", "role": "light", "emis": 120 }

```

`--kind still`로 정지 그림 프로젝트를 만들고, 계획을 `plan.json`으로 바꾼 뒤 찍었어요.

```bash
node $S/scripts/new-project.mjs /work/night --kind still --size 16:9-tiny
cd /work/night
node $S/scripts/refkit.mjs plan --brief brief.json --out plan.json --sheet /out/night-plan.png

```

```
plan: 320x180 · planes play 23-100, mid 18-95, far 32-48, sky 20-60 · 8 shapes · 8 ramps, 40 colours
light: key from 120 deg, elevation 30 · haze 20-60 % · 2 lamp(s) · 0 mirror(s) · 0 thing(s) that would move
contradiction: shapes.roof.form: a plane that faces up recedes upward, but its horizon 0.5 lies on the other side of the shape
PLAN: no shape on a plane in front of the play plane: a near plane of 10 % to 20 % of the frame, in two or three tones with a broken edge, frames a view (a shape on plane "fore"; ref.mjs primitives 4)
PLAN: ground seen in section (cast 'slab') holds 22.2 % of the first view (12 % at most as one face): a slab's face is in its own shade, so raise the ground line, or paint its face as strata (ref.mjs surfaces 8)
wrote /out/night-plan.png
wrote plan.json

```

AI 없이도 계획을 검사해서 세 가지를 짚어 줬어요.

- 지붕 면의 방향과 지평선 위치가 서로 맞지 않는다.
- 맨 앞 층(fore)이 없다. 화면의 10~20%쯤 앞 층을 두면 장면이 액자처럼 잡힌다.
- 땅이 화면의 22.2%나 된다. 단면으로 보이는 땅은 12% 안쪽으로 줄이라.

에이전트는 이런 지적을 보고 계획을 고치며 "보기 회차"(look round)를 돌아요. 저는 고치지 않고 그대로 찍었어요. 이번 `$PAGE`는 포트 8403 주소예요.

```bash
export PX_PORT=8403
node $S/scripts/shot.mjs "$PAGE" --out /out/night.png --view final,albedo,light --scale 3 --strict

```

```
shot: final -> /out/night.png (960x540, 16.4 KB)
shot: albedo -> /out/night_albedo.png (960x540, 13.8 KB)
shot: light -> /out/night_light.png (960x540, 26.9 KB)
shot: 0 console errors, 0 exceptions, 0 failed requests, 0 GL errors — --strict: OK
shot: OK 3 file(s) in 30.9s  [software WebGL2]

```

창문 불빛이 벽에 번지고, 가로등 아래 바닥만 따뜻하게 밝은 첫 프레임이 나왔어요. 아직 단순한 덩어리 그림이에요. 공식 문서도 이건 "첫 페이지"이고, 여기서부터 재질과 빛을 하나씩 다듬는다고 해요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978750-lyjykw/night-final-albedo-light.gif)

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796599574719-j1al0x/night-plan.png)

## 6. Claude Code에서는 어떻게 시키나요? (공식 문서 기준)

이 단계는 이번엔 안 해 봤어요. README에 나온 방법이에요.

평소 말로 시키면 돼요. 도트 그림, 레트로 화면, 2D 게임, 플랫포머, 도트 애니메이션, 시차 스크롤, 2D 조명 같은 말이 나오면 스킬이 켜져요. README의 예시를 옮기면 이런 식이에요.

- "황혼의 케이블카 정류장 6초 도트 루프. 차가 움직이고 등불이 켜지게. MP4와 GIF로 줘."
- "480×270 횡스크롤 화면. 정오의 언덕 위 벌목장, 그림자는 진하게, 캐릭터 하나 조작 가능, HTML 한 파일로."
- "내 거리 사진이야. 새벽의 도트 그림으로 만들어 줘."

시간 예산도 정해요. 따로 말하지 않으면 정지 그림·UI는 약 45분, 루프·영상·작은 게임은 약 90분으로 잡아요. 예산의 80%쯤에서 "CAPTURE NOW"가 뜨면 최종 녹화를 하고 넘겨줘요.

&nbsp;

## 설치 전에 알아 둘 점은?

공개 원문 코드를 따로 검사했어요. 판정은 **주의**예요. 외부로 정보를 보내거나 키·쿠키를 읽는 코드는 찾지 못했어요. 그래도 아래는 알고 쓰세요.

- **아주 새 저장소예요.** 12월 7일 기준 커밋이 2개뿐이에요. 업데이트가 오면 바뀐 부분을 다시 한 번 보세요.
- **설치 도구가 사용 기록을 보내요.** `skills` CLI는 설치한 저장소 이름 등을 `skills.sh`로 보내요. `DISABLE_TELEMETRY=1`이나 `DO_NOT_TRACK=1`을 붙이면 꺼져요.
- **로컬 서버가 뒤에 남아요.** 기본은 내 컴퓨터 안(127.0.0.1)에서만 열려요. 그래도 실행한 폴더 전체를 보여 주니, 꼭 프로젝트 폴더에서 쓰고 끝나면 `serve.mjs --stop`으로 꺼요.
- **Chrome은 임시 프로필로 떠요.** 평소 쓰는 Chrome 프로필이나 쿠키는 건드리지 않아요.
- **시간과 토큰이 많이 들 수 있어요.** 기본 작업 시간이 45~90분이라, 에이전트 사용량을 보며 예산을 말해 주는 게 좋아요.

## 직접 해 보고 느낀 점

- **빛이 계산된다는 게 디버그 화면에서 바로 보였어요.** albedo는 밋밋한데 final은 등불 주변만 따뜻해요. 그림에 칠한 그림자가 아니에요.
- **에이전트 없이도 스크립트가 꽤 많은 걸 해요.** 설치 검사, 찍기, 녹화, 계획 검사까지 사람이 직접 돌릴 수 있어요. 에이전트가 할 일을 미리 짐작하기 좋았어요.
- **그래픽 카드 없는 환경에서는 느려요.** 4초 녹화에 11분이 걸렸어요. 길게 뽑기 전에 `--dry-estimate`부터 돌려요.
- **계획 검사기가 꼼꼼해요.** 제 엉성한 계획에서 지붕 방향, 앞 층, 땅 비율 세 가지를 숫자로 짚어 줬어요.

## 자주 묻는 질문

### Q. pixelcore는 이미지 생성 AI를 쓰나요?

아니에요. 스프라이트나 생성 이미지를 붙이지 않고, WebGL2 엔진이 모양·재질·빛을 계산해서 그려요. README 갤러리의 "Generated" 그림만 이미지 모델로 만든 참고용이라고 따로 적혀 있어요.

### Q. Claude Code 말고 Codex에서도 쓸 수 있나요?

네. `npx skills add`가 여러 에이전트를 지원하고, 손으로 넣을 때는 에이전트의 스킬 폴더(예: `.agents/skills/pixelcore/`)에 복사하면 된다고 README에 적혀 있어요.

### Q. ffmpeg가 꼭 있어야 하나요?

없어도 돼요. 없으면 `record`가 MP4·GIF 대신 PNG 프레임을 저장해요. 영상 파일이 필요하면 ffmpeg를 깔아요.

### Q. 만든 결과물은 어떻게 봐요?

WebGL2가 되는 브라우저면 돼요. 프로젝트 폴더를 `serve.mjs`로 열고 브라우저에서 보거나, `build-single`로 HTML 한 파일로 묶을 수 있어요.

### Q. 녹화가 너무 오래 걸려요.

그래픽 카드 없이 소프트웨어 WebGL2로 돌면 느려요. `selftest`에 SwiftShader 경고가 뜨는지 보고, `--dry-estimate`로 시간을 먼저 재요. 크기를 `16:9-tiny`(320×180)처럼 작게 잡으면 빨라져요.

## 출처

- pixelcore 저장소: [https://github.com/xikhar/pixelcore](https://github.com/xikhar/pixelcore)
- pixelcore README 원문: [https://raw.githubusercontent.com/xikhar/pixelcore/main/README.md](https://raw.githubusercontent.com/xikhar/pixelcore/main/README.md)
- 변경 기록(0.2.0): [https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md](https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md)
- skills CLI 텔레메트리 코드: [https://github.com/vercel-labs/skills/blob/main/src/utils/telemetry.ts](https://github.com/vercel-labs/skills/blob/main/src/utils/telemetry.ts)
- 만든 사람의 소개 글(X): [https://x.com/xikhar/status/2128659387103445054](https://x.com/xikhar/status/2128659387103445054)

&nbsp;
