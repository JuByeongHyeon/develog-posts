# pixelcore(픽셀코어) 스킬 사용 방법, Claude Code용 도트 픽셀아트 엔진으로 GIF·MP4를 이미지 생성 AI 없이 뽑아 봤어요

> 디벨로그에서 쓴 글 · 2026-12-07
>
> https://develog.develrocket.com/@wnqudgus1234/pixelcore-skill-guide

> **요약**
>
> - pixelcore는 Claude Code에 넣는 **도트(픽셀아트) 스킬**이에요. 그림을 붙이지 않고 빛과 그림자를 계산해서 장면·루프 영상·작은 게임을 만들어요.
> - 설치는 `npx skills add xikhar/pixelcore` 한 줄이고, Node 22 이상과 Chrome이 있으면 돼요.
> - 무료(MIT)이고 이미지 생성 AI는 쓰지 않아요.

pixelcore를 쓰려면 스킬을 깔고 Claude Code에게 "6초짜리 도트 루프 만들어 줘"처럼 말하면 돼요. 저는 에이전트 없이 스킬에 든 스크립트만 돌려서, 캐릭터가 걷는 동안 등불 빛이 계속 계산되는 4초 영상까지 뽑아 봤어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978704-u8zvj7/starter-walk.gif)

2026년 12월 7일, 리눅스 시험 환경에서 pixelcore 0.2.0으로 해 본 내용이에요. Claude Code에게 말로 시키는 단계만 직접 못 해 봤고, 그 부분(6번)은 공식 README 기준으로 적었어요.

## pixelcore란?

pixelcore는 빛이 계산되는 도트 그림을 만드는 Claude Code용 에이전트 스킬이에요. 도트 게임 그림은 보통 미리 그린 그림 조각(스프라이트)을 붙여서 만들고, 그림자도 사람이 칠해요. pixelcore는 장면을 앞·가운데·먼 배경·하늘 층으로 나누고 모양과 재질만 정해 두면, 빛과 그림자는 엔진이 계산해요. 마지막에 정해 둔 팔레트 색으로 맞춰서 도트 느낌을 내요. 만들 수 있는 건 정지 그림, 루프 영상, 짧은 영상, 작은 게임, 캐릭터 시트, UI 화면 여섯 가지예요.

만든 사람 @xikhar가 12월 4일 X에 올린 소개 글은 북마크 2,193개, 조회 15만 회를 넘겼어요(12월 7일 기준).


| 준비물  | 제가 쓴 것                          |
| ---- | ------------------------------- |
| 스킬   | pixelcore 0.2.0 (커밋 `d6ed15e`)  |
| Node | 22.23.5 (22 이상 필요)              |
| 브라우저 | Chromium 156 (Chrome이어도 돼요)     |
| 영상   | ffmpeg 5.1.9 (없으면 PNG 프레임만 나와요) |


## 1. 설치하려면?

pixelcore는 `skills` 설치 도구로 한 줄이면 깔려요. 프로젝트 폴더에서 돌려요.

```bash
npx -y skills@1.10.1 add xikhar/pixelcore -a claude-code -y

```

끝에 `✓ pixelcore (copied) → ./.claude/skills/pixelcore`가 보이면 된 거예요. 모든 프로젝트에서 쓰려면 `-g`를 붙이고, 설치 도구가 보내는 사용 기록을 끄려면 앞에 `DISABLE_TELEMETRY=1`을 붙여요.

아래 명령의 `$S`는 방금 생긴 스킬 폴더예요.

## 2. 내 컴퓨터에서 돌아가는지 확인하려면?

pixelcore에 든 `selftest`를 돌리면 Chrome, 그래픽(WebGL2), 화면 찍기, 키 입력이 되는지 한 번에 검사해요.

```bash
CHROME=/usr/bin/chromium node $S/scripts/selftest.mjs

```

Chrome은 보통 알아서 찾아서 `CHROME=`은 못 찾을 때만 붙이면 돼요. 마지막 줄에 결과가 나와요.

```text
…
WARN  software WebGL2 (SwiftShader): correct but slow; frame-time numbers mean nothing
…
selftest: PASS (0 failed, 2 warning(s)); screenshots in /tmp/pixelcore-selftest

```

경고 2개는 그래픽 카드가 없어서 소프트웨어로 돌았다는 뜻이에요. 결과는 맞고 느리기만 해요.

## 3. 장면을 그림으로 찍으려면?

pixelcore로 장면을 찍으려면 `new-project`로 폴더를 만들고 `shot`으로 찍어요.

```bash
node $S/scripts/new-project.mjs /work/demo --size 16:9-tiny
cd /work/demo
export PX_PORT=8401
node $S/scripts/shot.mjs "$PAGE" --out /out/starter.png --view final,albedo,light --scale 3 --strict

```

`--kind`를 안 주면 데모 장면이 들어가고, `shot`이 로컬 서버를 알아서 띄워요. `$PAGE`는 그 서버의 페이지 주소예요. 37초 만에 세 장이 나왔어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978722-65ksts/starter-final-albedo-light.gif)

완성 화면, 빛을 뺀 재질 색, 빛만 따로 본 화면이에요. 빛을 빼면 전부 어둡고 밋밋한데, 빛만 보면 등불 주변만 따뜻하게 밝아요. 그림자를 칠한 게 아니라 계산했다는 게 여기서 보여요.

## 4. GIF·MP4로 녹화하려면?

pixelcore의 `record`는 시간을 한 프레임씩 넘기며 찍어서, 같은 명령이면 늘 같은 영상이 나와요. `--gif`를 주면 GIF도 같이 만들어요.

```bash
node $S/scripts/record.mjs "$PAGE" --out /out/starter.mp4 --seconds 4 --fps 20 --gif /out/starter.gif

```

```text
…
record: OK 80 frames @ 20 fps (time mode, 320x180 internal) in 687.7s

```

맨 위의 걷는 영상이 이 결과예요. MP4는 320×180을 4배로 키운 1280×720으로 나왔어요. 4초짜리인데 11분이 걸렸어요. 그래픽 카드 없이 한 프레임에 8.6초씩 들었거든요. 길게 뽑기 전엔 `--dry-estimate`로 걸릴 시간부터 재 보세요.

녹화가 끝나도 로컬 서버는 뒤에 남아 있으니 다 쓰면 꺼요.

```bash
node $S/scripts/serve.mjs --port 8401 --stop

```

## 5. 내가 원하는 장면을 그리려면?

원하는 장면은 먼저 "계획" JSON으로 적고, `refkit`으로 검사한 뒤 찍어요. Claude Code가 하는 일의 앞부분을 제가 손으로 따라 해 봤어요. 저는 "밤, 불 켜진 집과 가로등 하나, 뒤에 언덕"을 적었고, 가로등은 이렇게 들어가요.

```json
{ "id": "post", "plane": "play", "box": [0.68, 0.48, 0.012, 0.3], "tone": "#303030", "form": "flat", "role": "mass" },
{ "id": "bulb", "plane": "play", "box": [0.665, 0.46, 0.022, 0.03], "tone": "#ffe0a0", "role": "light", "emis": 120 }

```

```bash
node $S/scripts/new-project.mjs /work/night --kind still --size 16:9-tiny
cd /work/night
node $S/scripts/refkit.mjs plan --brief brief.json --out plan.json --sheet /out/night-plan.png

```

계획을 넣자마자 AI 없이 세 가지를 짚어 줬어요. 지붕 면의 방향이 지평선과 안 맞고, 맨 앞 층이 없고, 땅이 화면의 22.2%나 돼서 12% 안쪽으로 줄이라는 거였어요. 고치지 않고 그대로 찍었더니 이렇게 나왔어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796611978750-lyjykw/night-final-albedo-light.gif)

창문 불빛이 벽에 번지고 가로등 아래 바닥만 밝아요. 아직 덩어리 그림이고, 공식 문서도 여기서부터 재질과 빛을 하나씩 다듬는다고 해요.

## 6. Claude Code에서는 어떻게 시키나요?

Claude Code에는 평소처럼 말로 시키면 돼요. 도트 그림, 레트로 화면, 2D 게임 같은 말이 나오면 스킬이 켜져요. README의 예시는 이런 식이에요.

- "황혼의 케이블카 정류장 6초 도트 루프. 차가 움직이고 등불이 켜지게. MP4와 GIF로 줘."
- "480×270 횡스크롤 화면. 정오의 언덕 위 벌목장, 캐릭터 하나 조작 가능, HTML 한 파일로."
- "내 거리 사진이야. 새벽의 도트 그림으로 만들어 줘."

따로 말하지 않으면 정지 그림은 약 45분, 루프·영상·게임은 약 90분을 잡고 일해요. 에이전트 사용량이 걱정되면 시간을 먼저 정해 주세요.

## 설치 전에 알아 둘 점은?

공개 코드를 따로 검사한 판정은 **주의**예요. 밖으로 정보를 보내거나 키·쿠키를 읽는 코드는 없었지만, 세 가지는 알고 쓰세요.

- 12월 7일 기준 커밋이 2개뿐인 아주 새 저장소예요. 업데이트가 오면 바뀐 부분을 다시 보세요.
- 설치 도구(`skills` CLI)가 설치한 저장소 이름을 `skills.sh`로 보내요. `DISABLE_TELEMETRY=1`로 꺼요.
- 로컬 서버는 실행한 폴더 전체를 보여 줘요. 프로젝트 폴더에서만 쓰고, 끝나면 꺼요.

## 해 보니

제일 와닿은 건 3번의 세 장이었어요. 밋밋하던 그림이 빛을 넣으니 등불 주변만 살아나는 게 한눈에 보였어요. 에이전트 없이 스크립트만으로도 검사, 촬영, 녹화, 계획 검사까지 다 돼서 Claude Code가 무슨 일을 할지 미리 짐작하기 좋았어요. 다만 그래픽 카드가 없는 환경에서는 4초 녹화에 11분이 걸릴 만큼 느려요.

## 자주 묻는 질문

### Q. pixelcore는 이미지 생성 AI를 쓰나요?

아니에요. 모양·재질·빛을 엔진이 계산해서 그려요. README 갤러리의 "Generated" 그림만 이미지 모델로 만든 참고용이에요.

### Q. Codex에서도 쓸 수 있나요?

네. `npx skills add`가 여러 에이전트를 지원하고, 손으로 넣을 땐 `.agents/skills/pixelcore/`에 복사하면 된다고 README에 적혀 있어요.

### Q. ffmpeg가 꼭 있어야 하나요?

아니요. 없으면 MP4·GIF 대신 PNG 프레임으로 저장돼요.

### Q. 만든 결과물은 어떻게 봐요?

WebGL2가 되는 브라우저면 돼요. `build-single`로 HTML 한 파일로 묶을 수도 있어요.

### Q. 녹화가 너무 오래 걸려요.

selftest에 소프트웨어 경고가 뜨면 그래픽 카드 없이 돌고 있는 거예요. 크기를 `16:9-tiny`(320×180)로 줄이고, `--dry-estimate`로 시간부터 재 보세요.

## 출처

- pixelcore 저장소: [https://github.com/xikhar/pixelcore](https://github.com/xikhar/pixelcore)
- pixelcore README 원문: [https://raw.githubusercontent.com/xikhar/pixelcore/main/README.md](https://raw.githubusercontent.com/xikhar/pixelcore/main/README.md)
- 변경 기록(0.2.0): [https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md](https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md)
- skills CLI 텔레메트리 코드: [https://github.com/vercel-labs/skills/blob/main/src/utils/telemetry.ts](https://github.com/vercel-labs/skills/blob/main/src/utils/telemetry.ts)
- 만든 사람의 소개 글(X): [https://x.com/xikhar/status/2128659387103445054](https://x.com/xikhar/status/2128659387103445054)

&nbsp;
