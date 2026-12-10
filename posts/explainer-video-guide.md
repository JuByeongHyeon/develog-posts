# 클로드 코드 영상 제작 스킬 explainer-video 사용법, 크레딧 0원 8초 영상 렌더 3분 23초

> 디벨로그에서 쓴 글 · 2026-12-09
>
> https://develog.develrocket.com/@wnqudgus1234/explainer-video-guide

클로드 코드 영상 제작 스킬 explainer-video 사용법을 정리했어요(12월 9일 기준). explainer-video는 Claude Code나 Codex에 붙여 쓰는 무료 오픈소스 도구로, GitHub 저장소 이름 하나로 1080p 3D 소개 영상(MP4)을 만들어요. 그래픽 카드 없는 리눅스 시험 환경에서 8초 영상을 뽑는 데 3분 23초 걸렸어요.

> **요약**
>
> - explainer-video는 Claude Code·Codex 같은 AI 코딩 에이전트에 붙여 쓰는 영상 만들기 도구예요. Three.js·WebGL·Canvas 코드로 그린 템플릿 100개를 화면 없이 도는 브라우저(헤드리스 Chromium)로 찍어 1080p MP4를 만들어요.
> - explainer-video 설치는 저장소를 받아 `npm install` 하고 Chromium(또는 Chrome)과 ffmpeg를 준비하면 돼요. explainer-video 폴더에서 `node bin/cli.mjs owner/repo` 한 줄이면 그 GitHub 저장소의 소개 영상이 나와요.
> - explainer-video는 MIT 라이선스라 무료이고 영상 생성 API를 쓰지 않아요. 2026년 12월 9일 그래픽 카드 없는 리눅스 arm64 시험 환경에서 explainer-video로 8초짜리 1080p 영상을 15fps로 렌더하니 3분 23초 걸렸어요.

explainer-video를 쓰려면 저장소를 받아 `npm install` 한 뒤, `node bin/cli.mjs anthropics/claude-code`처럼 GitHub 저장소 이름을 주면 돼요. 그래픽 카드 없는 시험 환경에서 음악을 빼고 길이 8초·15fps로 줄여 1080p 소개 영상을 뽑아 보니 203초(3분 23초) 걸렸고, 영상 생성 API 비용은 들지 않았어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796789241570-wq433i/explainer-video-guide-2.gif)![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796865565683-m0nkb7/claude-code-t4.gif)

2026년 12월 9일, 리눅스(arm64) 시험 환경에서 해 본 내용이에요. 음악·효과음 섞기는 끄고(`--silent`) 길이와 프레임 수를 줄여(`--duration`, `--fps 15`) 렌더했어요. 세로(9:16) 영상과 Claude Code 스킬 연결(5번)은 직접 못 해 봐서 공식 README와 SKILL.md 기준으로 적었어요.

## explainer-video란?

explainer-video는 AI 코딩 에이전트가 코드로 설명 영상을 만들게 해 주는 스킬 겸 렌더 도구예요. 웹 페이지에 그린 애니메이션을 헤드리스 Chromium(화면 없이 도는 크롬)이 한 장씩 찍고, ffmpeg가 그 장면들을 MP4로 묶어요.

만든 사람(@CrazyKaomei)이 12월 7일 X에 출시 글을 올렸고, @AveryRunsAI가 12월 7일 X에 올린 소개 글 「Video Generation now Costs $0: The End of AI Credits」는 조회 5만을 넘겼어요(12월 9일에 본 숫자). AI 영상 크레딧을 사지 않고 코드만으로 3D 영상을 만든다는 점이 눈길을 끌었어요. GitHub 별은 12월 9일 기준 130개를 넘었고, 저장소에 한국어 README(README.ko.md)도 있어요.


| 준비물                | 제가 쓴 것                                  |
| ------------------ | --------------------------------------- |
| Node.js            | Node 22.23.5                            |
| Chromium 또는 Chrome | Chromium 156 (Debian bookworm의 apt 패키지) |
| ffmpeg             | ffmpeg 5.1.9                            |
| explainer-video    | 4.0.0 (커밋 dde4483, 12월 6일)              |


## 1. explainer-video를 설치하려면?

explainer-video는 저장소를 받아 `npm install` 하면 설치돼요. 같이 깔리는 패키지(의존성)는 `playwright-core`와 `three` 두 개뿐이에요.

```bash
git clone --depth 1 https://github.com/kaomei/explainer-video
cd explainer-video
npm install

```

```text
added 2 packages in 1s

```

받기와 설치가 합쳐서 4초 걸렸어요. 렌더에는 Chromium과 ffmpeg가 따로 필요해요. 시험 환경(Debian bookworm)에서는 apt로 깔았고, 한중일 글자가 깨지지 않게 글꼴(fonts-noto-cjk)도 같이 깔았어요.

```bash
apt-get install -y --no-install-recommends chromium ffmpeg fonts-noto-cjk

```

시험 환경에서는 `CHROME_PATH=/usr/bin/chromium`으로 정해 두고 돌렸어요.

## 2. explainer-video 템플릿 100개는 어떻게 보나요?

explainer-video의 `list` 명령이 템플릿 100개를 분야별로 보여 줘요.

```bash
node bin/cli.mjs list

```

```text
  ◆ Explainer Video Catalog — 100 Deterministic Templates across 8 Categories
…

```

목록을 분야별로 세면 이래요.


| 분야                                           | 템플릿 수 |
| -------------------------------------------- | ----- |
| 제품·앱 소개(Product & App Showcases)             | 10    |
| 짧은 영상·카운트다운(Viral Shorts & Countdowns)       | 14    |
| AI 작업 흐름·기술 리뷰(AI Workflows & Tech Reviews)  | 13    |
| 탐사·사기·사건(Investigations, Scams & True Crime) | 15    |
| 돈·경제·세계 지도(Business, Money & Global Maps)    | 16    |
| 원리·3D 단면(How Things Work & 3D Cutaways)      | 10    |
| 마음가짐·심리·책(Mindset, Psychology & Books)       | 12    |
| 영화 같은 에세이(Cinematic Essays & Visual Craft)   | 10    |


## 3. explainer-video로 GitHub 저장소 소개 영상을 만들려면?

explainer-video에 `owner/repo` 꼴로 저장소 이름을 주면, 저장소 이름·설명·언어·라이선스를 읽어 3D 노트북 소개 영상을 만들어 줘요.

```bash
node bin/cli.mjs anthropics/claude-code --silent --duration 8 --fps 15 --out /tmp/work/claude-code-launch.mp4

```

```text
  ◆ explainer-video v4.0.0 — Instant Repo-to-Film Compiler
    Repository  anthropics/claude-code · TypeScript · MIT
…
  ✓ Ship-ready MP4 saved: /tmp/work/claude-code-launch.mp4

```

1920×1080, 8초, 120프레임짜리 MP4가 203초 만에 나왔어요. 맨 위 GIF가 이 영상이에요. 출력에 별 수는 빠져 있었는데, 시험 환경은 GitHub API(api.github.com) 접속이 막혀 있었어요. 그래서 출력의 언어·라이선스(TypeScript · MIT)도 저장소에서 읽은 값이 아니라 도구에 정해진 기본값이에요.

옵션은 세 가지만 알면 돼요.

- `--silent`: 음악·효과음 섞기를 건너뛰어요. 이 옵션과 `--duration`을 둘 다 빼면 글자 겹침 검사와 음악 섞기까지 하는 완성본 모드로 가요.
- `--style`: 소개 영상 모양을 `macbook`(기본), `skyline`, `cli` 중에서 골라요.
- `--aspect`: `16:9`(기본), `9:16`, `both`를 골라요. `both`는 가로·세로 영상을 둘 다 만들어요.

README에는 저장소를 받지 않고 바로 돌리는 `npx github:kaomei/explainer-video anthropics/claude-code` 꼴 명령도 있는데, 버전을 고정하지 않고 그때그때 최신 코드를 받아 실행해요.

## 4. explainer-video 템플릿 하나만 렌더하려면?

explainer-video의 `render` 명령에 템플릿 이름을 주면 돼요. 블랙홀 템플릿(blackhole-glsl)을 4초만 뽑아 봤어요.

```bash
node bin/cli.mjs render blackhole-glsl --silent --duration 4 --fps 15 --out /tmp/work/blackhole.mp4

```

```text
  ◆ Rendering blackhole-glsl (16:9) -> /tmp/work/blackhole.mp4
  ✓ Saved /tmp/work/blackhole.mp4

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796789241570-wq433i/explainer-video-guide-2.gif)

터미널 화면 모양 템플릿(cli-terminal-launch)도 6초 뽑아 봤어요. 템플릿에 들어 있는 기본 문구(kaomei/explainer-video)가 그대로 나와요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796789241340-8my4e5/explainer-video-guide-3.gif)

## explainer-video 렌더는 얼마나 걸리나요?

explainer-video는 그래픽 카드 없는 시험 환경에서 1080p 한 프레임에 1.1~1.7초 걸렸어요. 세 영상 모두 1초에 15장(15fps)으로 뽑았어요.


| 영상                                  | 길이·프레임    | 걸린 시간 | 한 프레임당 |
| ----------------------------------- | --------- | ----- | ------ |
| claude-code 소개(macbook-3d-showcase) | 8초·120프레임 | 203초  | 1.7초   |
| 블랙홀(blackhole-glsl)                 | 4초·60프레임  | 96초   | 1.6초   |
| 터미널(cli-terminal-launch)            | 6초·90프레임  | 95초   | 1.1초   |


기본값은 30fps라 같은 길이면 프레임 수가 두 배예요. 영상 API 비용은 0원이지만, 그만큼 내 컴퓨터가 시간을 써요.

## 5. Claude Code에서 explainer-video 스킬로 쓰려면?

explainer-video 저장소 안의 `skills/explainer-video` 폴더를 Claude Code 스킬 폴더에 이어 주면 돼요. README의 수동 설치 방법이에요. 저장소를 홈 폴더(`~/explainer-video`)에 받았다면 이래요.

```bash
ln -s ~/explainer-video/skills/explainer-video ~/.claude/skills/explainer-video

```

README는 에이전트에게 설치를 통째로 맡기는 문장(「Help me install … clone it, run npm install, connect skills/explainer-video, and read SKILL.md.」)도 안내해요. 연결한 뒤에는 「Using explainer-video, create a 25-second 16:9 film in the wealth-scale-skyscraper style …」처럼 템플릿 이름과 길이, 비율을 적어 부탁하면 돼요.

## 설치 전에 알아 둘 점은?

explainer-video 공개 코드를 따로 검사한 판정은 "주의"예요. 악성 동작은 찾지 못했지만, 아래 세 가지는 알고 쓰세요.

- `--voice`를 켜면 내레이션 문장이 외부 음성 합성 서비스(edge-tts)로 나가요.
- 저장소로 영상을 만들 때 `GITHUB_TOKEN` 환경 변수가 있으면 GitHub API 요청에 실어 보내고, 실패하면 로그인된 `gh` 명령을 실행해요.
- Chromium을 늘 보안 격리를 끈 채(`--no-sandbox`) 띄우고, 렌더하는 동안 내 컴퓨터 안에서만 열리는 로컬 서버가 explainer-video 폴더 전체를 열어 둬요.

## 해 보니

"크레딧 0원"은 맞았어요. 영상 생성 API 없이 코드만으로 1080p 3D 영상이 나왔고, 저장소 이름 하나로 그럴듯한 소개 영상이 나온 게 가장 와닿았어요. 대신 그래픽 카드 없는 환경에서는 15fps로 낮춰도 8초에 3분 넘게 걸렸어요. 그래서 길이(`--duration`)와 프레임 수(`--fps`)를 줄여 먼저 보고, 완성본은 마지막에 뽑는 게 나아요. 시험 환경에서 apt 설치 21초, 받기·설치 4초, 렌더 세 번에 203초·96초·95초 걸렸어요.

## 자주 묻는 질문

### Q. explainer-video는 video-explainer와 같은 도구인가요?

아니요, 이름만 비슷한 다른 도구예요. video-explainer는 Peter Yang이 만든 에이전트 스킬로, 주제·문서·URL을 자막과 내레이션이 붙은 1분 안팎의 설명 영상으로 만들어요. explainer-video는 kaomei가 만든 도구로, GitHub 저장소 이름을 3D 소개 영상으로 만들고 템플릿 100개를 함께 줘요.

### Q. explainer-video는 정말 무료인가요?

코드는 MIT라 무료이고, 영상 생성 API를 쓰지 않아서 API 비용도 없어요. 렌더는 내 컴퓨터에서 하니 그 시간은 들어요.

### Q. explainer-video를 쓰려면 블렌더를 배워야 하나요?

아니요. explainer-video는 블렌더 없이 Three.js·WebGL·Canvas 코드로 그린 장면을 헤드리스 Chromium으로 찍어 MP4로 만들어요.

### Q. explainer-video는 그래픽 카드(GPU) 없이도 되나요?

네. 그래픽 카드 없는 리눅스 시험 환경에서 1080p 영상이 나왔고, 한 프레임에 1.1~1.7초 걸렸어요.

### Q. explainer-video로 세로 쇼츠(9:16)도 만들 수 있나요?

`--aspect 9:16`을 주면 1080×1920 세로 영상이 나오고, `--aspect both`는 가로·세로를 둘 다 만들어요.

### Q. explainer-video 렌더가 너무 느려요.

`--duration`으로 길이를 줄이고 `--fps`를 15쯤으로 낮춰 먼저 확인하세요. 기본값 30fps보다 프레임 수가 절반으로 줄어요.

## 출처

- [GitHub: kaomei/explainer-video](https://github.com/kaomei/explainer-video)
- [README 한국어판(README.ko.md)](https://github.com/kaomei/explainer-video/blob/main/README.ko.md)
- [SKILL.md(에이전트용 사용 설명)](https://github.com/kaomei/explainer-video/blob/main/skills/explainer-video/SKILL.md)
- [이름이 비슷한 다른 도구: petergyang/video-explainer](https://github.com/petergyang/video-explainer)
- [만든 사람의 출시 글(X, @CrazyKaomei)](https://x.com/CrazyKaomei/status/2129874052408037619)
- [영어권 소개 글(X, @AveryRunsAI)](https://x.com/AveryRunsAI/status/2129862667384897708)

&nbsp;
