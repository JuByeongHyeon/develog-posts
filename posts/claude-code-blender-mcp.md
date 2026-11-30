# Claude Code 블렌더 MCP 연결 방법, 블렌더 몰라도 말로 3D 모델 만든다

> 디벨로그에서 쓴 글 · 2026-11-30
>
> https://develog.develrocket.com/@wnqudgus1234/claude-code-blender-mcp

Claude Code에 블렌더 MCP를 연결하면 Claude가 블렌더를 만져서 3D 모델을 만든다.   
나는 말로만 클로드 코드에게 명령한다.  
연결은 터미널 명령 두 줄, 블렌더에서 애드온 켜기, 연결 버튼 하나다. Claude Code 말고는 돈 드는 게 없다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189288-wphzwu/claude-code-blender-mcp-train-model.png)

> 말로 시켜서 만든 전철 앞머리

MCP는 Claude가 다른 프로그램을 만질 수 있게 이어 주는 연결 방식이다.

연결해 두면 Claude Code가 블렌더를 조작한다.   
블렌더 안에서 파이썬 코드를 돌려 모델을 만들고, 렌더해서 결과를 본다. 이상하면 다시 고친다.

나는 3D 툴을 할 줄 모른다.   
"전철 앞머리 만들어 줘. 둥근 차체에 와이퍼, 크롬 전조등, 행선지 화면까지." 이렇게 말로 시켜서 만든 게 위 모델이다.

## 그래서 블렌더

무료 3D 툴 중에 Claude가 MCP로 다룰 수 있는 걸 찾아봤다. 블렌더였다.

블렌더는 무료다. 그리고 "MCP for Blender"라는 연결 도구가 있다.   
블렌더 재단이 만든 건 아니고, 오픈소스(MIT)다. 예전 이름은 blender-mcp였다.

공식 저장소는 [https://github.com/ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) 하나다. 다른 계정이 올린 ZIP은 공식이 아니라고 써 있다.

돈 내고 AI로 모델을 뽑아 주는 서비스도 있다. 이번엔 안 썼다.   
무료로, Claude가 코드로 직접 만들게 하고 싶었다.

### 블렌더를 배워야 하나?

아니다. 블렌더는 연결할 때 N 키 하나 누르는 정도만 알면 된다. **만드는 건 Claude가 한다.**

## Claude Code 블렌더 MCP 연결 방법

내가 한 순서 그대로다.   
2026-11-30에 맥(Apple 실리콘)에서 했다.   
블렌더 5.3.0, Claude Code 2.1.332, MCP for Blender 2.4.0(블렌더 패널엔 Addon 2.0으로 나온다)이었다.

필요한 건 블렌더, uv, Claude Code다.   
uv는 파이썬 도구를 따로 설치하지 않고 바로 돌려 주는 프로그램이다.   
없으면 `brew install uv`로 깔면 된다.

### 1. 블렌더 설치

[https://www.blender.org/download/](https://www.blender.org/download/) 에서 받는다. 나는 맥용 5.3.0(blender-5.3.0-macos-arm64.dmg)을 받았다.

용량은 넉넉히 비워 두자. 나는 맥 저장 공간이 꽉 차서 정리부터 했다.

### 2. 블렌더 애드온 설치

터미널에서 한 줄.

```bash
uvx mcp-for-blender install-addon

```

블렌더 애드온 폴더에 연결용 파일을 복사만 해 준다. 켜는 건 내가 해야 한다.   
블렌더를 열고 Edit > Preferences > Add-ons(편집 > 환경 설정 > 애드온)에서 "MCP for Blender"를 검색해 체크한다.  
목록에 안 보이면 블렌더를 껐다 켜면 된다.

공식 안내엔 `uvx mcp-for-blender setup` 한 줄로 애드온 설치랑 켜기, Claude Code 등록까지 해 주는 방법도 있다. 나는 하나씩 손으로 했다.

### 3. Claude Code에 MCP 서버 등록

터미널에서 또 한 줄.

```bash
claude mcp add blender -s user -e DISABLE_TELEMETRY=true -- uvx mcp-for-blender

```

- `-s user`는 내 컴퓨터의 모든 프로젝트에서 쓰겠다는 뜻이다.
- `-e DISABLE_TELEMETRY=true`는 사용 기록을 안 보내게 한다. MCP for Blender는 원래 어떤 도구를 썼는지 같은 익명 기록을 보낸다.

### 4. 블렌더에서 연결

블렌더 3D 화면에서 N 키를 누르면 오른쪽에 사이드 패널이 열린다. "MCP for Blender" 탭으로 간다.

"Connected on localhost:9876"이 떠 있으면 연결된 거다. 안 떠 있으면 "Connect to MCP server"를 누른다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189302-dgkpsq/blender-mcp-panel-connected.png)

"Connected on localhost:9876"이 보이면 성공

패널 아래 체크 상자는 전부 껐다. 위쪽은 Poly Haven, Sketchfab, Poly Pizza 같은 에셋 라이브러리고,   
아래쪽은 Hyper3D Rodin 같은 AI 모델 생성이다. AI 생성은 따로 API 키나 유료 플랜이 있어야 한다.

다 끄면 Claude가 코드로만 모델을 만든다. 블렌더 쪽에선 돈이 안 든다.

### 5. Claude Code 새로 열고 /mcp로 확인

Claude Code를 껐다가 다시 연다. 그러면 blender 도구가 생긴다. `/mcp`를 쳐 보면 blender가 붙어 있는지 보인다.

자주 쓴 도구는 이 세 개였다.

<table><colgroup><col width="311"><col></colgroup><tr><th align="left" width="311"><p>도구</p></th><th align="left"><p>하는 일</p></th></tr><tr><td align="left"><p>get_addon_status</p></td><td align="left"><p>블렌더랑 애드온 버전 확인</p></td></tr><tr><td align="left"><p>execute_blender_code</p></td><td align="left"><p>블렌더 안에서 파이썬(bpy) 코드 실행. 모델은 이걸로 만든다</p></td></tr><tr><td align="left"><p>look</p></td><td align="left"><p>만든 걸 렌더해서 Claude가 눈으로 확인한다</p></td></tr></table>

시키기 전에 블렌더 파일은 꼭 저장해 두자. Claude가 블렌더 안에서 아무 파이썬이나 돌릴 수 있어서다.

이제 말로 시키면 된다.

### 블렌더 MCP가 다른 폴더에서 안 보일 때 (-s user 빼먹기)

나도 처음엔 `-s` 없이 등록했다.

```bash
claude mcp add blender uvx mcp-for-blender

```

공식 안내에 있는 명령도 이거다. 그런데 이렇게 하면 기본값인 local 범위로 들어간다. 명령을 친 그 폴더에서만 블렌더가 보인다. 다른 폴더에서 Claude Code를 열면 블렌더가 없다.

지우고 다시 등록하면 된다.

```bash
claude mcp remove blender -s local
claude mcp add blender -s user -e DISABLE_TELEMETRY=true -- uvx mcp-for-blender

```

### 연결이 안 될 때

공식 안내에 나온 방법이다.

- 블렌더 패널에 "Connected on localhost:9876"이 떠 있는지 본다.
- 터미널에서 `uvx mcp-for-blender`를 따로 돌리지 않는다. Claude Code가 알아서 띄운다.
- 첫 요청은 가끔 안 먹는다. 한 번 더 시키면 된다.
- 그래도 안 되면 Claude Code랑 블렌더 쪽 연결을 둘 다 껐다 켠다.

### 원래 장면은 건드리지 않게

execute_blender_code는 블렌더 안에서 아무 파이썬이나 돌릴 수 있다. 공식 안내에도 시작 전에 꼭 저장하라고 나와 있다.

나는 블렌더 안에 작업용 장면(subway_kit)을 하나 따로 두고 거기서만 작업하게 했다.

## 이렇게 만들 수 있다

나는 브라우저에서 하는 3D 웹게임을 만들고 있다. 거기 들어갈 지하철역 소품을 이 방법으로 만들었다.

- 전철 앞머리(둥근 차체, 와이퍼, 크롬 전조등, 행선지 화면)
- 만남의 광장 철제 장식 기둥
- 에스컬레이터 끝
- 개찰구
- 교통카드 충전기
- 가게 앞면과 줄무늬 차양
- 회사 정문
- 소화전함과 분리수거함
- 열차 안내 화면과 CCTV
- 극락조화 화분

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189315-juibv9/blender-mcp-subway-models.png)

> 블렌더 안에서 한눈에

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189306-35vy1a/blender-mcp-plaza-pillar.png)

> 만남의 광장 기둥

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189321-baua3g/blender-mcp-wall-props.png)

> 소화전함, 분리수거함, 교통카드 충전기

게임에 넣으면 이렇게 보인다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189335-bf8hkt/blender-models-in-webgame-platform.jpg)

승강장. 벽의 소화전함, 분리수거함, 열차 안내 화면이 블렌더로 만든 모델이다

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1795996189467-8l9ixl/blender-models-in-webgame-plaza.jpg)

만남의 광장. 가운데 기둥이 블렌더로 만든 모델이다

### GLB로 내보내 웹 게임에 넣기

블렌더에서 GLB 파일로 내보낸다. 그대로 넣기엔 커서 gltf-transform으로 줄였다.

```bash
npx gltf-transform optimize in.glb out.glb --compress meshopt --join true --join-named true --flatten true --simplify false --palette false --texture-compress false --instance false --prune-attributes false

```

전철 앞머리는 82KB가 27KB가 됐다. 광장 기둥은 367KB가 67KB가 됐다.

게임(React Three Fiber)에선 drei의 useGLTF로 불러온다.

### 블렌더 모델을 웹 게임에 넣을 때 주의할 점

**압축하면 화면 글씨가 사라질 수 있다.** gltf-transform은 기본으로 안 쓰는 것 같은 UV를 지운다.   
그 바람에 전철 행선지 화면 글씨가 사라졌다. `--prune-attributes false`를 넣으면 된다.

**똑같은 재질은 하나로 합쳐진다.** 색이랑 값이 똑같은 재질 두 개는 압축할 때 하나로 합쳐진다.   
간판이 노선색 띠 색으로 바뀌어 버렸다. 재질 값을 조금이라도 다르게 두면 된다.

**캔버스 텍스처는 flipY = false.** 캔버스로 그린 글씨를 glTF 모델에 붙일 때는 flipY를 false로 둬야 글씨가 뒤집히지 않는다.

**같은 모델을 여러 개 놓을 땐 한 번에 그리기.** 개찰구 6개, 충전기 4개, 에스컬레이터 끝 20개를 InstancedMesh로 한 번에 그렸다. 이 물건들을 그리는 횟수가 150번에서 44번으로 줄었다. 폰에서 버벅이지 않게 하려고 했다.

## 궁금할 만한 것

**윈도우도 되나?** 나는 맥에서만 해 봤다.   
공식 안내엔 윈도우 방법도 따로 있다. uv는 `winget install --id=astral-sh.uv -e`로 깔라고 돼 있다.

**Claude 데스크톱 앱도 되나?** 공식 안내엔 된다고 돼 있다.   
Settings > Developer > Edit Config에서 설정 파일에 blender를 넣는 방식이다. 나는 Claude Code로만 해 봤다.

**블렌더 몇 버전부터 되나?** 공식 안내엔 3.0 이상이다. 나는 5.3.0으로 했다.
