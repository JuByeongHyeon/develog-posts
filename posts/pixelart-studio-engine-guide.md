# 그림 한 장 안 그렸는데 게임이 나왔습니다, 클로드 코드로 도트 게임 만들기 pixelart.studio 사용법

> 디벨로그에서 쓴 글 · 2026-12-26
>
> https://develog.develrocket.com/@wnqudgus1234/pixelart-studio-engine-guide

## pixelart.studio 엔진이란?

pixelart.studio 엔진(pixelart.studio Engine)은 내가 쓰는 AI에게 말로 시켜 도트 게임을 만드는 오픈소스 게임 엔진이에요. AI가 Lua라는 쉬운 언어로 게임을 쓰면, 엔진이 돌려서 화면을 보여 주고 웹·리눅스·윈도우용으로 묶어 줘요. 12월 25일 밤에 공개된 아주 새 프로젝트이고, 계정 없이 무료로 써요.

> **바로 하는 법 (12코어 컴퓨터에서 빌드 66초)**
>
> 1. GitHub에서 LegoFighter/pixelart-studio-engine 저장소를 받고 Rust로 빌드해요.
> 2. Claude Code에 「docs 폴더의 lua.md를 읽고 도트 게임을 만들어 줘. 화면을 직접 찍어 보고 고쳐 줘」라고 말해요.
> 3. 한글이 빈칸으로 나오면 아래 4번의 스크립트로 한글을 도트 글자로 바꿔요.
> 4. web으로 내보낸 뒤, 나온 zip 파일을 풀어서 웹 서버에 올려요.

pixelart.studio 엔진은 그림 파일이 하나도 없어도 게임이 돼요. 밤 골목에서 붕어빵을 배달하는 게임을 만들어 직접 테스트해봤습니다. **게임 코드 270줄**로 집, 눈, 불빛까지 다 그렸고, 웹용으로 묶으니 863KB였어요. 한글 글자는 4번에서 만드는 파일을 따로 썼어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239865339-aqzfjk/pixelart-studio-engine-guide-1.gif)

&nbsp;

봉투가 식을수록 주변이 어두워지는 게임이에요. 난로 옆에 서면 다시 따뜻해져요. 위 화면은 시험용 봇이 조작했어요.

2026년 12월 26일, 리눅스 시험 환경에서 돌렸어요. 게임 코드는 Claude가 엔진 설명서를 읽고 썼어요. 앱에 Claude Code를 연결하는 마지막 단계만 직접 못 해 봐서, 같은 명령을 보내는 시험 프로그램으로 대신했어요. 한글이 왜 안 나오는지는 글 뒤쪽에 정리했어요.


| 준비물      | 제가 쓴 것                                            |
| -------- | ------------------------------------------------- |
| 엔진       | pixelart.studio Engine 0.1.0-alpha (커밋 `6194b0e`) |
| Rust     | 1.100.1 (1.95 이상 필요)                              |
| 한글 도트 글꼴 | Galmuri 2.40.3                                    |
| 그 밖에     | Python 3와 Pillow, Node.js의 npm (한글을 바꿀 때만)        |


## 1. pixelart.studio 엔진을 설치하려면?

pixelart.studio 엔진은 저장소를 받아 Rust로 빌드하면 돼요. 빌드는 코드를 실행 파일로 바꾸는 일이에요. Rust 1.95 이상이 없으면 rustup으로 먼저 설치하고, 우분투·데비안이면 아래 첫 줄의 도구도 깔아요.

```bash
sudo apt install build-essential pkg-config libasound2-dev
git clone https://github.com/LegoFighter/pixelart-studio-engine
cd pixelart-studio-engine
cargo build --locked --release -p pxs-player

```

`pxs-player`는 게임을 돌리는 작은 프로그램이에요. 12코어 컴퓨터에서 66초 걸렸어요. 빌드가 부담스러우면 공식 사이트에 미리 만든 리눅스용 판과 브라우저에서 쓰는 편집기도 있어요. 브라우저 편집기는 무료 계정이 필요해요.

## 2. Claude Code에게 도트 게임을 시키려면?

pixelart.studio 엔진의 설명서인 `docs/lua.md`를 먼저 읽게 하고, 화면을 직접 찍어 보라고 시키면 돼요. 저장소 폴더에서 Claude Code를 열고 이렇게 말하세요.

```text
docs/lua.md를 끝까지 읽고 ~/bungeo 폴더에 게임을 만들어 줘.
밤 골목에서 붕어빵을 배달하는 게임이고, 봉투가 식으면 져.
그림 파일 없이 코드로만 그려 줘.
다 쓰면 pxs-player의 --shot으로 화면을 찍어서 직접 보고 고쳐 줘.

```

게임 폴더는 단순해요. 크기와 색을 적는 `game.json`과 코드인 `scripts/main.lua`만 있으면 돌아가요.

부탁한 말의 마지막 줄, 화면을 찍어서 보라는 말이 중요해요. 엔진은 창을 띄우지 않고도 게임을 돌려서 원하는 순간을 그림으로 저장해요. 그래서 AI가 자기가 만든 화면을 보고 고칠 수 있어요.

```bash
target/release/pxs-player ~/bungeo --shot run.png --frames 330 --keys right

```

오른쪽 키를 5.5초 누른 뒤의 화면이에요. 5.5초를 다 돌리고 찍는 데 **0.09초**가 걸렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239865375-g4gnrn/pixelart-studio-engine-guide-2.png)

&nbsp;

이렇게 찍어 보고 달 모양, 점수 표시, 봉투가 식는 속도를 고쳤어요. 처음에는 달리기만 해도 이겼는데, 지금은 난로에 들르지 않으면 네 집만 돌고 져요.

## 3. 게임이 멈추고 오류가 뜰 때는?

pixelart.studio 엔진은 틀린 파일과 줄 번호를 알려 주니 그 문구를 AI에게 그대로 주면 돼요. 일부러 코드를 틀리게 써 보니 이렇게 나왔어요.

```text
the game stopped: scripts/main.lua:170: attempt to index a nil value (global 'nothing')

```

170번째 줄에서 없는 이름을 썼다는 뜻이에요. 같은 문구가 찍은 그림 위에도 나와요. 명령이 실패로 끝나기 때문에 AI도 바로 알아채요.

## 4. 한글이 빈칸으로 나올 때는?

pixelart.studio 엔진의 글꼴에는 한글이 없어서, 한글을 점으로 찍는 코드로 바꿔 넣어야 해요. 이때도 그림 파일은 생기지 않아요. 위쪽이 엔진의 글자 명령, 아래쪽이 바꾼 뒤예요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239865379-lezh1c/pixelart-studio-engine-guide-3.png)

&nbsp;

아래 스크립트는 게임 코드에 나오는 한글만 골라 `ko.lua` 파일로 만들어요. 글꼴은 무료 도트 글꼴 Galmuri를 썼어요. `make_ko.py`로 저장하세요.

```python
import pathlib, sys
from PIL import Image, ImageDraw, ImageFont

font = ImageFont.truetype(sys.argv[1], 12)
folder = pathlib.Path(sys.argv[2])
text = "".join(f.read_text("utf8") for f in folder.glob("*.lua") if f.name != "ko.lua")
used = sorted({c for c in text if "가" <= c <= "힣"} | set("0123456789/.,!?%+-"))
rows = []
for c in used:
    w = max(1, round(font.getlength(c)))
    im = Image.new("1", (w, 14))
    ImageDraw.Draw(im).text((0, 0), c, font=font, fill=1)
    art = ",".join('"' + "".join("#" if im.getpixel((x, y)) else "." for x in range(w)) + '"' for y in range(14))
    rows.append(f"[{ord(c)}]={{{art}}}")
(folder / "ko.lua").write_text("local G = {\n" + ",\n".join(rows) + """
}
local ko = {}
function ko.width(s)
  local w = 0
  for _, c in utf8.codes(s) do w = w + (G[c] and #G[c][1] or 4) end
  return w
end
function ko.text(x, y, s, color, o)
  o = o or {}
  local k = o.size or 1
  if o.align == "center" then x = x - ko.width(s) * k // 2 elseif o.align == "right" then x = x - ko.width(s) * k end
  for _, c in utf8.codes(s) do
    local g = G[c]
    if g and o.shadow then gfx.draw(gfx.art(g, { ["#"] = o.shadow }), x + k, y + k, { scale = k }) end
    if g then gfx.draw(gfx.art(g, { ["#"] = color }), x, y, { scale = k }) end
    x = x + (g and #g[1] or 4) * k
  end
end
return ko
""", "utf8")
print(len(used), "letters")

```

글꼴을 받고 스크립트를 한 번 돌려요.

```bash
npm install galmuri
python3 make_ko.py node_modules/galmuri/dist/Galmuri11.ttf ~/bungeo/scripts

```

```text
55 letters

```

게임 코드에서는 `gfx.text` 대신 `ko.text`를 쓰면 돼요.

```lua
local ko = require("ko")
function draw()
  ko.text(14, 63, "붕어빵 배달 1/5", "#ffcf70")
end

```

새 한글 문구를 넣을 때마다 스크립트를 다시 돌리세요. 안 그러면 새 글자만 빈칸으로 나와요.

## 5. 만든 게임을 웹에 올리려면?

pixelart.studio 엔진에서 `web`으로 내보내고, 나온 zip 파일을 풀어 웹 서버에 두면 돼요.

```bash
cargo run --locked --release -p pxs-export --example export -- ~/bungeo web ~/bungeo-web

```

863KB짜리 파일이 나왔고, 풀면 2.3MB예요. 풀어서 웹 서버에 두고 브라우저로 열었더니 키보드로 그대로 플레이됐어요. 휴대폰에서는 화면에 방향 패드와 버튼이 나온다고 설명서에 적혀 있어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239865383-5usu3h/pixelart-studio-engine-guide-4.png)

&nbsp;

## 6. pixelart.studio 앱에 Claude Code를 연결하려면?

pixelart.studio 엔진 앱을 켜고 「Connect your AI」에서 「Claude Code, Codex」를 고르면 붙여 넣을 한 줄이 나와요. 앱은 이 명령으로 켜요. 처음 빌드에 2분 47초 걸렸어요.

```bash
cargo run --locked --release -p pxs-editor

```

「New game」을 누르면 장소, 할 일, 방해 거리가 적힌 카드 세 장이 나와요. 「Make this」를 누르면 그 카드로 새 게임이 생겨요.

연결은 MCP로 돼요. MCP는 AI가 다른 프로그램을 만질 수 있게 이어 주는 방식이에요. 시험 프로그램이 같은 방식으로 게임 파일 3개를 보냈더니 앱 화면이 바로 붕어빵 게임으로 바뀌었어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239865389-078yn1/pixelart-studio-engine-guide-5.png)

&nbsp;

아래쪽 「Show it」을 누르고 화면의 한 곳을 짚으면, AI가 그 자리와 관련 코드를 같이 받아요. 「여기 색이 이상해」 같은 말을 하기 편해요.

## 설치 전에 알아 둘 점은?

pixelart.studio 엔진의 공개 코드를 읽어 본 범위에서 판정은 **괜찮음**이에요. 로그인하지 않으면 엔진이 스스로 서버에 연락하지 않고, 게임 코드에는 내 컴퓨터의 다른 파일을 여는 기능이 빠져 있어요. 세 가지만 알고 쓰세요.

- 나온 지 하루 된 시험판이에요. 만드는 사람도 아직 안 되는 것이 있다고 밝혀요.
- 맥용 빌드 스크립트는 있지만 맥에서 아직 돌려 본 적이 없다고 README에 적혀 있어요.
- 게임을 다른 곳에 올려 주는 플러그인은 제한된 공간에서 돌지만, 플러그인이 켜는 업로드 프로그램은 그 밖에서 돌아요. 필요한 것만 깔아요.

## 왜 한글이 빈칸으로 나오나요?

pixelart.studio 엔진에 든 글꼴 두 개에는 로마자만 들어 있어요. 설명서에도 아시아 문자는 글꼴에 없어서 빈칸으로 그린다고 적혀 있어요. 오류가 나지 않으니 화면을 봐야만 알 수 있어요.

그래서 글자를 점으로 찍는 방법을 골랐어요. 엔진의 `gfx.art`는 점과 기호로 적은 줄을 도트 그림으로 바꿔 줘요. 한글 한 글자를 14줄짜리 점무늬로 적어 두고 차례로 찍는 방식이에요. 게임에 쓴 글자만 담아서 파일은 11KB예요.

## 해 보니

그림 파일이 하나도 없는데 눈 오는 골목과 난로 불빛까지 나온 게 가장 놀라웠어요. 창 없이 화면을 찍는 기능 덕분에 AI에게 맡기기 좋아요. 아쉬운 건 한글이에요. 처음 한 번은 글자를 바꿔 넣는 준비가 필요해요.

## 자주 묻는 질문

### Q. pixelart.studio 엔진은 계정 없이 무료로 쓸 수 있나요?

네. 내 컴퓨터에 빌드해서 쓰면 계정이 필요 없고 무료예요. 브라우저 편집기나 공식 사이트에 게임을 올리는 기능은 계정이 필요해요.

### Q. 그림을 못 그려도 Claude Code로 도트 게임을 만들어 웹에 올릴 수 있나요?

네. 저는 그림 파일 없이 게임 코드 270줄로 만들었고, 863KB zip 파일로 내보내 브라우저에서 플레이했어요.

### Q. 맥이나 윈도우에서도 되나요?

미리 만든 앱은 12월 26일 기준으로 리눅스용만 받을 수 있어요. 윈도우용과 맥용은 공식 사이트에 「Soon」(곧 나옴)이라고 적혀 있어요. 윈도우나 맥이라면 브라우저 편집기가 안전해요.

### Q. 만든 게임을 팔아도 되나요?

네. 엔진이 The Unlicense라서 고치거나 팔아도 돼요. 함께 들어가는 다른 사람의 코드는 각자 라이선스가 있고, 내보낸 파일의 LICENSES 폴더에 적혀 있어요.

### Q. pixelart.studio 엔진에서 한글이 빈칸으로 나오면 어떻게 하나요?

엔진 글꼴에 한글이 없어서 그래요. 4번의 스크립트로 한글을 점으로 찍는 코드로 바꾸면 나와요.

## 출처

- pixelart.studio Engine 저장소: [https://github.com/LegoFighter/pixelart-studio-engine](https://github.com/LegoFighter/pixelart-studio-engine)
- 게임 코드 설명서: [docs/lua.md](https://raw.githubusercontent.com/LegoFighter/pixelart-studio-engine/main/docs/lua.md)
- 엔진 구조 설명: [ARCHITECTURE.md](https://raw.githubusercontent.com/LegoFighter/pixelart-studio-engine/main/ARCHITECTURE.md)
- 한글 도트 글꼴: [Galmuri](https://github.com/quiple/galmuri)

&nbsp;
