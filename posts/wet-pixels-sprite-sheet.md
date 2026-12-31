# wet-pixels 사용법, 도트 스프라이트 시트 뽑고 밤낮 조명 한 장 4초

> 디벨로그에서 쓴 글 · 2026-12-31
>
> https://develog.develrocket.com/@wnqudgus1234/wet-pixels-sprite-sheet

## wet-pixels란?

wet-pixels는 도트 그림(픽셀 아트)을 게임용 스프라이트 시트(움직임 컷을 한 장에 모은 그림)로 정리하고, 고도(Godot) 엔진으로 시간대와 날씨에 맞는 조명을 입혀 보는 무료 도구예요. 파이썬으로 만든 명령줄 도구이고, Claude Code나 Codex 같은 코딩 에이전트에 스킬로 붙여 쓰도록 만들어졌어요. 한국 시간으로 2026년 12월 31일 새벽에 GitHub에 올라왔고, 그날 아침 기준 별이 1.6천 개, 포크가 189개예요. 라이선스는 MIT예요.

> **바로 하는 법 (4단계, pip 설치 2초)**
>
> 1. git clone으로 저장소를 받고 가상 환경 안에서 python -m pip install . 을 쳐요.
> 2. pixel import로 내 도트 그림을 한 칸 크기와 함께 넣어요.
> 3. pixel export로 스프라이트 시트 PNG와 actor.json(컷 위치와 시간을 적은 파일)을 받아요.
> 4. 고도 4.8이 있으면 pixel stage로 시간을 정해 조명 입힌 그림이나 GIF를 뽑아요.

wet-pixels를 쓰려면 pixel import로 도트 그림을 넣고 pixel export로 시트를 꺼낸 뒤 pixel stage에 시간을 주면 돼요. 2026년 12월 31일 그래픽 카드 없는 리눅스 ARM 도커에서 직접 테스트해봤습니다. pip 설치에 2초, 조명 입힌 그림 한 장에 4.1초에서 4.4초가 걸렸어요. 16픽셀짜리 슬라임 4컷을 직접 그려 넣고 아침 7시, 낮 12시, 저녁 6시, 밤 11시로 바꿔 뽑으니 **그림자 방향과 바닥에 비친 색이 시간마다 달라졌어요.**

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798672596601-59pu33/wet-pixels-sprite-sheet-1.png)

&nbsp;

테스트한 것은 커밋 43d4108(0.2.0 알파 1)이고 Python 3.12.16, Pillow 13.0.0, 고도 4.8 stable을 썼어요. 화면과 그래픽 카드가 없는 시험 환경이라 CPU로만 그렸어요(소프트웨어 렌더링). 맥 · 윈도우에서 돌리는 것과 에이전트에 스킬로 붙여 말로 시키는 것은 해 보지 못했어요.

## 1. wet-pixels를 설치하려면?

wet-pixels 설치는 저장소를 받아 가상 환경 안에서 pip로 까는 방식이고, 테스트해보니 pip 설치에 2초 걸렸어요. 파이썬 3.10 이상이 필요하고, 같이 깔린 패키지는 Pillow 하나였어요.

```bash
git clone https://github.com/DeadInternetStudios/wet-pixels
cd wet-pixels
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
pixel doctor

```

마지막 줄의 doctor는 준비가 됐는지 알려 주는 명령이에요. 고도가 없을 때는 이렇게 나왔어요.

```text
Wet Pixels 0.2.0 | Python 3.12.16 | Pillow 13.0.0
Core ready
…
Optional Godot 4.8 stable version check failed (Provide --bin /path/to/godot or set WET_PIXELS_GODOT to a 4.8 stable executable)

```

고도가 없어도 2번 절의 시트 뽑기까지는 돼요. 조명은 고도 4.8 stable이 있어야 해요.

## 2. wet-pixels로 내 도트 그림을 스프라이트 시트로 뽑으려면?

wet-pixels로 스프라이트 시트를 뽑으려면 import로 그림을 넣고 export로 꺼내면 돼요. 저는 16픽셀 슬라임 4컷을 가로로 이어 붙인 64×16 PNG를 하나 그려서 넣었어요.

```bash
pixel import slime-strip.png --cell 16 16 --ms 120 --clip bounce -o build/slime
pixel proof build/slime --scale 6 -o build/slime-proof.png
pixel export build/slime --no-godot -o build/slime-sheets

```

- import: 한 칸 크기(--cell)와 한 컷을 보여 주는 시간(--ms)을 주면 그림을 컷으로 잘라 「drawing」 폴더로 만들어요. 「16 x 16  4 cels  480 ms」라고 답했어요.
- proof: 컷마다 색과 실루엣(윤곽만 칠한 모양)을 나란히 놓은 확인용 그림을 만들어요.
- export: 게임에 넣을 시트 PNG와 actor.json을 만들어요. --no-godot를 붙이면 고도 없이 PNG와 JSON만 써요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798672596597-2gp5ee/wet-pixels-sprite-sheet-2.png)

&nbsp;

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798672596618-8vwum6/wet-pixels-sprite-sheet-3.png)

&nbsp;

가로 4컷이던 그림이 32×32 크기의 2×2칸 시트(bounce.png)로 바뀌어 나왔어요. 같이 나온 actor.json에는 컷마다 시트의 어느 자리인지(rect), 몇 ms 보여 줄지(ms), 발이 닿는 기준점(pivot)이 들어 있어요. 아래는 줄여서 옮긴 것이고, 실제 파일에서는 이 값들이 clips 아래 bounce 안에 들어 있어요.

```json
{
  "clip": "bounce",
  "columns": 2,
  "rows": 2,
  "duration_ms": 480,
  "loop": true,
  "pivot": [8, 16],
  "frames": [
    { "ms": 120, "rect": [0, 0, 16, 16] },
    { "ms": 120, "rect": [16, 0, 16, 16] }
  ]
}

```

이 JSON만 읽어서 움직임을 다시 만들 수 있는지도 확인했어요. Pillow로 rect대로 잘라 pivot에 맞춰 바닥에 세우니 아래 GIF가 됐어요. 고도가 아닌 다른 엔진에서도 같은 방식으로 읽으면 돼요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798672596623-v401ws/wet-pixels-sprite-sheet-4.gif)

&nbsp;

## 3. wet-pixels로 시간대별 조명을 입히려면?

wet-pixels로 조명을 입히려면 고도 4.8 stable 실행 파일의 위치를 알려 주고 pixel stage에 시간(--hour)을 주면 돼요. 그래픽 카드 없는 리눅스 ARM 도커에서 테스트해보니 그림 한 장에 4.1초에서 4.4초, 16컷짜리 GIF에 5초가 걸렸어요.

```bash
export WET_PIXELS_GODOT=/tmp/godot/Godot_v4.8-stable_linux.arm64
pixel doctor
pixel stage build/slime --hour 18 --zoom 3 -o build/lit-18.png
pixel stage build/slime --hour 18 --zoom 3 --duration-ms 1920 --fps 12 -o build/lit-18.gif

```

고도 위치를 알려 준 뒤에는 doctor의 마지막 줄이 「Godot 4.8 stable version check passed」로 바뀌었어요. 고도는 공식 릴리스의 리눅스 ARM용 압축 파일(약 64MB)을 받아서 썼어요. 제 시험 환경은 화면이 없어서 명령 앞에 xvfb-run을 붙여 가짜 화면에서 돌렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798672596621-gw4epq/wet-pixels-sprite-sheet-5.gif)

&nbsp;

기본 무대는 젖은 바닥에 파란 등과 주황 등이 하나씩 있는 장면이었어요. 원래 크기는 240×144이고 --zoom 3을 주면 720×432로 나와요. 아침 7시 그림에는 슬라임 오른쪽으로 긴 그림자가 생겼고, 밤 11시 그림은 전체가 어두워지면서 등 빛만 남았어요.

stage의 --view 옵션에는 lit(조명), normals(면 방향), shadow(그림자), reflection(반사)처럼 16가지가 있어서, 그림자만 따로 보는 것도 돼요. 저는 기본값인 lit만 뽑아 봤어요.

## wet-pixels를 설치하기 전에 알아 둘 점

wet-pixels 코드 일부를 읽어 본 범위에서는 인터넷으로 무엇을 보내거나 키를 읽는 코드를 찾지 못했어요. 다만 코드 전체를 읽지는 못했고, 공개 첫날이라 3가지는 알고 설치하세요.

- 2026년 12월 31일 아침 기준으로 별이 1.6천 개인데 커밋은 2개, 올린 사람은 1명이에요. 아직 다른 사람이 검토할 시간이 없었어요.
- README가 요구하는 것은 Pillow 10 이상이고, pip로 설치하니 제 시험 환경에는 Pillow 13.0.0이 깔렸어요.
- 저장소에는 고도 스크립트(GDScript)가 들어 있고, 조명은 고도 4.8 stable로 그려요. 저는 버리는 도커 환경 안에서만 돌렸어요.

README에는 에이전트에게 이 페이지를 알려 주면 알아서 설치한다는 안내가 있어요. 에이전트가 무엇을 깔지 직접 보고 싶다면 이 글처럼 명령을 하나씩 치는 편이 좋아요.

## wet-pixels가 안 될 때는?

wet-pixels가 멈추거나 경고를 낸 경우를 두 가지 봤어요. 고도 경고는 메시지대로 위치를 알려 주니 풀렸어요.


| 메시지                                                      | 왜 나오나                            | 고치는 법                                         |
| -------------------------------------------------------- | -------------------------------- | --------------------------------------------- |
| Choose a fresh output, build/slime-sheets already exists | 이미 있는 폴더나 파일에는 덮어쓰지 않아요(종료 코드 2) | 메시지대로라면 -o에 새 이름을 주면 돼요                       |
| Optional Godot 4.8 stable version check failed           | 고도 4.8 stable을 못 찾았어요            | WET_PIXELS_GODOT에 실행 파일 위치를 넣거나 --bin으로 알려 줘요 |


## 해 보니

도트 4컷을 넣고 시간만 바꿔 네 장을 뽑는 데 17초쯤 걸렸어요. 도트를 시간대마다 다시 칠하지 않아도 저녁 버전과 밤 버전이 나온다는 점이 가장 좋았어요. 덮어쓰기를 막아 둔 것도 에이전트에게 맡길 때 안심이 돼요. 아쉬운 점은 조명을 보려면 고도 4.8 stable이 꼭 있어야 한다는 것, 그리고 아직 알파라 명령이 바뀔 수 있다는 것이에요.

## 자주 묻는 질문

### Q. wet-pixels는 맥에서 고도 없이 무료로 쓸 수 있나요?

README는 맥과 리눅스에서 같은 명령으로 설치하라고 안내해요. 저는 리눅스 ARM 도커에서만 돌려 봤어요. 고도가 없어도 import, proof, export는 --no-godot로 돌았고, 조명 그림만 고도 4.8 stable이 있어야 해요. 도구는 MIT 라이선스라 무료예요.

### Q. wet-pixels가 만든 시트는 고도가 아닌 엔진에서도 쓸 수 있나요?

네. export 결과는 보통 PNG와 JSON이에요. actor.json에 컷마다 rect, ms, pivot이 들어 있어서, 저는 Pillow만으로 그 값을 읽어 GIF를 만들었어요.

### Q. wet-pixels 조명 그림 한 장은 얼마나 걸리나요?

제 시험 환경에서는 4.1초에서 4.4초였어요. 그래픽 카드 없이 CPU로만 그린 값이에요. README는 조명 그림을 고도와 그래픽 장치가 있는 환경에서 뽑으라고 적어 두었으니, 그래픽 카드가 있는 컴퓨터에서는 다를 수 있어요.

## 출처

- wet-pixels 저장소와 README: [github.com/DeadInternetStudios/wet-pixels](https://github.com/DeadInternetStudios/wet-pixels)
- wet-pixels 커밋 기록: [github.com/DeadInternetStudios/wet-pixels/commits/main](https://github.com/DeadInternetStudios/wet-pixels/commits/main)
- 고도 4.8 stable 릴리스: [github.com/godotengine/godot](https://github.com/godotengine/godot/releases/tag/4.8-stable)

&nbsp;
