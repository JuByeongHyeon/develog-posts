# nano-banana-parallax 사용법, $1.24로 패럴랙스 사이트 만들기

> 디벨로그에서 쓴 글 · 2026-12-09
>
> https://develog.develrocket.com/@wnqudgus1234/nano-banana-parallax-guide

> **화장실이 급하다면..!**
>
> 1. nano-banana-parallax는 구글 Gemini 팀이 12월 8일(한국 시간 9일 새벽)에 공개한 에이전트 스킬이다. Nano Banana 3로 4K 배경과 투명 레이어를 뽑는다. 그 레이어를 겹쳐서 스크롤 패럴랙스 사이트를 만든다.
> 2. 설치는 `npx skills add google-gemini/demolab --skill nano-banana-parallax` 한 줄이다. 대신 Gemini API 유료 등급 키가 필요하다. Nano Banana 3는 무료 등급에서 안 된다.
> 3. 가상의 겨울 인디게임 "Winter Post" 소개 페이지를 3씬으로 만들어 봤다. 4K 이미지는 다시 뽑은 2장을 합쳐 11장을 썼다. 이미지값은 장당 $0.113으로 계산하면 약 $1.24다.
> 4. 스킬에 들어 있는 QA를 돌렸더니 글자 대비 검사 10건 중 4건이 걸렸다. 고치고 나서는 10건 모두 통과했다.
> 5. 모바일 화면은 대비 검사를 안 한다. 제목이 두 줄로 접혀 부제목과 겹친 건 캡처를 눈으로 보다가 찾았다.

---

> 이 글은 60% 제 손으로 쓴 검니다. (출처와 중간 설명 글, 결과물은 AI와 같이...! 썸네일도 AI와 같이...!)

---

## nano-banana-parallax가 뭐냐면

nano-banana-parallax는 코딩 에이전트에 붙여 쓰는 스킬이다. 순서는 이렇다. 에이전트가 설명서(SKILL.md)를 읽는다. Nano Banana 3로 레이어 그림을 뽑아서 겹치면 스크롤 패럴랙스 사이트가 된다. 끝에는 Playwright가 화면을 찍어서 글자가 배경에 묻히지 않는지 픽셀 단위로 잰다.

패럴랙스가 뭐냐면, 스크롤할 때 앞에 있는 건 빨리 움직이고 뒤에 있는 건 천천히 움직이는 효과다. 그래서 납작한 화면이 입체처럼 보인다. 2D 횡스크롤 게임 배경을 떠올리면 된다. 딱 그거다.

내가 제일 끌린 건 Nano Banana 3의 투명 배경 기능이다. Nano Banana 3는 배경이 투명한 PNG를 바로 뽑아 준다. 그래서 맨 뒤 배경은 꽉 찬 그림으로 뽑는다. 중간이랑 앞쪽 물건은 투명 그림으로 따로 뽑는다. 배경 지우는 작업이 아예 없다. 참고로 이 기능은 Nano Banana 3를 v1beta API로 부를 때만 된다. 파일 형식도 PNG만 된다.

반응은 어땠냐면, X 출시 글(@genevieve__h)이 12월 9일 오후 3시쯤 조회 239,770을 찍었다. 북마크는 3,820개였다. 설치를 소개한 다른 글(@JackWoth98)도 조회 56,849였다. 스킬이 들어 있는 google-gemini/demolab 저장소의 별은 5,697개다.

## 그래서 한 번 해 보고 싶었다

해외는 저렇게 난리다. 근데 한국어로 된 글은 스레드 글 하나가 전부였다. 긴 글은 아예 없었다. 그럼 내가 먼저 해 보자.

주제는 좀 고민했다. 스킬 설명서에서 예로 드는 주제는 건축, 베이커리, 결혼식 같은 것들이다. 기본은 사진 위주 사이트다. 근데 디벨로그를 쓰는 분들은 게임 만드는 분들이 많다. 그래서 **가상의 인디게임 소개 페이지**로 정했다. 이름은 "Winter Post"다. 눈 내리는 크리스마스 밤에 산골 마을로 소포를 배달하는 게임이라는 설정이다. (게임은 없다. 페이지만 있다.)

겨울 마을이면 하늘, 산, 마을, 소나무로 앞뒤가 알아서 나뉜다. 사실 더 궁금한 건 따로 있었다. 이 투명 레이어를 2D 게임 배경으로도 쓸 수 있을까?

스킬 기본값은 씬 5~6개다. 나는 시간이랑 돈 때문에 3씬으로 줄였다. 표지, 얼어붙은 호수, 창가 피날레 이렇게 셋이다. 설명서에도 사용자가 따로 말하면 줄여도 된다고 써 있다.

해 본 환경은 이렇다. 2026년 12월 9일, 맥에 띄운 리눅스(arm64) Docker 컨테이너 안에서 했다. 에이전트는 Claude Code를 썼다. Claude Code가 SKILL.md 순서대로 스크립트를 돌렸다. API 키는 그림 뽑는 명령을 돌릴 때만 컨테이너에 넣었다.

## 1. 설치는 명령어 한 문장, 2초면 끝

nano-banana-parallax 설치는 `skills` 설치 도구로 한 줄이면 끝난다.  
빈 폴더에서 Claude Code용으로 깔았더니 2초 걸렸다.

```bash
npx skills add google-gemini/demolab --skill nano-banana-parallax --agent claude-code -y

```

설치 화면에 보안 점검표가 같이 뜬다. 이건 좀 좋았다. 아래는 그 화면에서 필요한 줄만 옮긴 거다.

```text
Security Risk Assessments
                        Gen               Socket            Snyk
  nano-banana-parallax  Safe              0 alerts          Med Risk
    Risk: MEDIUM, 1 issue

Installed 1 skill
  nano-banana-parallax (copied)
    ./.claude/skills/nano-banana-parallax

Done!  Review skills before use; they run with full agent permissions.

```

Snyk가 걸었다는 1건이 뭔지 들어가 봤다. 의존성을 깔 때 개인이 관리하는 sharp 패키지(이미지 처리 라이브러리)를 받는다는 내용이었다. 같은 설명에 "no warning signs"(경고 신호 없음)라고도 써 있다.

그래도 찝찝해서 스크립트를 따로 읽어 봤다. 기본 설정에서는 바깥으로 나가는 곳이 Gemini API 주소 하나뿐이었다. 키는 요청 헤더에만 실린다. 스크립트가 키를 로그나 파일에 따로 쓰지도 않는다.

그다음엔 스킬 폴더에서 의존성이랑 브라우저를 깐다.

```bash
cd .claude/skills/nano-banana-parallax/scripts
npm install
npx playwright install --with-deps chromium

```

`npm install`은 2초 걸렸다(`found 0 vulnerabilities`). 브라우저 받기는 27초 걸렸다. 설명서 명령에는 `--with-deps`가 없다. 리눅스에서는 브라우저가 쓰는 시스템 라이브러리가 따로 필요해서 붙였다.

## 2. 키랑 돈은 얼마나 드냐면

nano-banana-parallax로 그림을 뽑으려면 Gemini API **유료 등급** 키가 있어야 한다. 가격 페이지의 무료 등급 칸에는 "Not available"이라고 써 있다. 키는 `GEMINI_API_KEY` 환경 변수로 넣는다.

<table><colgroup><col width="101"><col></colgroup><tr><th width="101"><p>해상도</p></th><th><p>한 장 값(Standard)</p></th></tr><tr><td><p>1K</p></td><td><p>$0.0336</p></td></tr><tr><td><p>2K</p></td><td><p>$0.0504</p></td></tr><tr><td><p>4K</p></td><td><p>$0.113</p></td></tr><tr><td><p>8K</p></td><td><p>$0.3402</p></td></tr></table>

스킬은 4K로 뽑는다. 나는 9장이면 될 줄 알았다. 근데 2장을 다시 뽑아서 11장이 됐다. 11장에 $0.113씩이면 약 $1.24다. 이건 이미지 출력값만 계산한 거다. 참고 그림을 넣는 입력 토큰과 모델이 그리기 전에 생각하는 토큰(thinking)은 따로 붙는다. 실제 청구서는 아직 안 봤다.

그리고 키 얘기 하나 더. 스크립트가 쓰는 구글 SDK는 `GOOGLE_GENAI_DEBUG` 환경 변수를 켜면 키가 든 요청 헤더를 콘솔에 그대로 찍는다. 디버그한다고 켜 두지 말자.

## 3. 배경 3장부터 뽑았다

nano-banana-parallax는 배경(z-scene)부터 뽑는다. 배경이 괜찮은지 눈으로 본 다음에야 앞쪽 레이어로 넘어간다. 표지 배경은 이렇게 뽑았다. 프롬프트는 길어서 줄였다.

```bash
S=.claude/skills/nano-banana-parallax/scripts
node $S/layer_pipeline.mjs generate --background opaque --prompt "Full-frame edge-to-edge 16:9 ... A small snowy mountain village at night ... Keep the upper 55% of the frame a calm, open starry sky ..." --out work/s1_scene_raw.png
node $S/layer_pipeline.mjs export-base --src work/s1_scene_raw.png --out assets/layers/s1-scene-3840.webp
```

```text
Saved generated image -> work/s1_scene_raw.png (12539.6 KB, 3840x2160, channels=3, hasAlpha=false)
Exported opaque 4K scene plate -> assets/layers/s1-scene-3840.webp (3840x2160)

```

여기서 신경 쓴 건 프롬프트에 넣은 "위쪽 55%는 별하늘로 비워 둬" 한 줄이다. 큰 제목 자리를 그림 뽑을 때부터 비워 두는 거다. (설명서가 시킨 대로 했다)

설명서에 동시 생성은 많아야 2장이라고 나와 있다. 그래서 2장씩 돌렸다. 한 장에 32초에서 75초 걸렸다.

근데 3번째 씬(창가)에서 문제가 생겼다. 왼쪽은 비워 두라고 했다. 근데 왼쪽에 집이 빽빽하게 들어찼다. (아니 왜) 글자 넣을 데가 없었다. 설명서에도 "Image generators drift"(이미지 생성기는 계획에서 어긋난다)라는 말이 있다. 그래서 "왼쪽 55%는 건물도 굴뚝도 없는 별하늘"로 고쳐서 한 장 다시 뽑았다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799160513-09wwbz/nano-banana-parallax-guide-1.png)

## 4. 투명 레이어 6장, 우체통이 떠 있었다

nano-banana-parallax는 중간(z-mid)과 앞(z-near) 레이어를 뽑을 때 배경 원본을 `--ref`(참고 그림)로 같이 넘긴다. 그래야 카메라 높이랑 빛 방향이 배경과 맞는다. 뽑고 나면 `clean-rgba`로 떨어져 나온 부스러기를 지운다. `inspect-alpha`는 레이어가 화면 어느 테두리에 붙어 있는지 알려 준다.

```bash
node $S/layer_pipeline.mjs generate --background transparent --ref work/s1_scene_raw.png --prompt "Matching the exact camera elevation angle ... a bold snowy foreground ridge ... a small wooden delivery sled loaded with wrapped parcels ... RGBA PNG." --out work/s1_mid_raw.png
node $S/layer_pipeline.mjs clean-rgba --src work/s1_mid_raw.png --bleed 12,16,14 --out assets/layers/s1-mid-3840.webp
node $S/layer_pipeline.mjs inspect-alpha --src assets/layers/s1-mid-3840.webp
```

```text
s1-mid-3840.webp: 3840x2160, transparent=80.4%
  anchored outer borders: left, right, bottom
```

출력에서 필요한 줄만 옮겼다. 표지의 썰매 레이어는 왼쪽, 오른쪽, 아래 테두리에 붙어 있다고 나왔다. 정상이다.

근데 2번째 씬(호수)의 빨간 우체통은 이랬다.

```text
s2-mid-3840.webp: 3840x2160, transparent=95.8%
  anchored outer borders: NONE (warning: floating island!)
```

floating island, 떠 있는 섬이라는 뜻이다. 우체통 기둥이 화면 아래까지 안 내려오고 중간에서 끝나 있었다. 이대로 스크롤하면 우체통만 배경보다 빨리 움직인다. 공중에 뜬 스티커처럼 보인다. 그래서 "오른쪽 아래 구석의 눈 더미에 우체통을 박아 줘"로 다시 뽑았다. 두 번째는 `right, bottom`에 붙었다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799160557-lluvop/nano-banana-parallax-guide-2.png)

3번째 씬은 앞 레이어로 나무 창틀을 뽑았다. 근데 창틀이 너무 두툼하게 나왔다. 창턱 위의 소포랑 머그컵(중간 레이어)을 덮어 버렸다. 이건 다시 안 뽑았다. HTML에서 쌓는 순서만 바꿔서 창턱이 창틀보다 앞에 오게 했다.

레이어를 벌려 보면 맨 뒤에 마을과 별하늘, 가운데에 썰매, 맨 앞에 소나무 가지가 있다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799160562-l4wdtz/nano-banana-parallax-guide-3.gif)

합치면 배경 3장, 레이어 6장, 다시 뽑은 2장으로 11장이다. 15시 33분에 첫 장을 시작했다. 11장째는 15시 40분에 나왔다. 그 사이에는 내가 그림을 보면서 다시 뽑을지 고민한 시간도 들어 있다.

## 5. 무대는 Claude Code가 짰다

nano-banana-parallax의 4단계는 무대 짜기다. 화면에 고정한 무대 위에 16:9 상자를 깐다. 모든 움직임은 스크롤 진행도(p) 하나로 계산한다. 그래야 되감아도 같은 화면이 나온다. 이 코드(index.html, styles.css, app.js)는 Claude Code가 설명서를 보고 짰다.

나는 중간중간 화면을 찍어서 봤다. 그러다 씬이 넘어가는 중간에 표지 소나무 가지 아래쪽이 칼로 자른 것처럼 끊겨 보이는 걸 찾았다. 앞 레이어를 너무 빨리 올려서 그림 끝이 화면 안으로 들어온 거였다. 앞 레이어가 다음 씬보다 빨리 못 올라가게 막아서 고쳤다.

## 6. QA를 돌렸더니 4건이 걸렸다

nano-banana-parallax에는 qa_capture.mjs라는 QA 스크립트가 들어 있다. 이 스크립트는 사이트를 화면 크기별로 찍는다. 그리고 글자와 글자 뒤 배경의 대비를 픽셀로 잰다. 잣대는 웹 접근성 기준(WCAG)이다. 본문은 4.5:1, 큰 글씨는 3:1이 안 되면 실패다.

먼저 미리보기 서버를 띄운다. 설명서에는 `npx serve -l 8124 .`가 나온다.

```bash
npx serve -l 8124 .

```

다른 터미널에서 QA를 돌린다. `--url`에는 방금 띄운 미리보기 서버 주소(8124번 포트)를 넣는다.

```bash
node $S/qa_capture.mjs --url "미리보기 주소" --out-dir ./qa-captures --chapters "0.00,0.10,0.48,0.88,0.98" --transitions "0.22:0.36,0.62:0.76" --cover-allow-busy-bg
```

`--chapters`는 멈춰서 찍을 스크롤 위치다. 0이 맨 위고 1이 맨 끝이다. `--transitions`는 씬이 넘어가는 구간이다. 위 숫자는 내 3씬 사이트에 맞춘 값이다. 첫 결과는 이랬다.

```text
=== QA SUMMARY ===
Total captures: 28
Contrast audits: 6/10 passed
Page runtime/asset errors: 0
```

걸린 건 4건이다. 따져 보니 원인은 세 가지였다.

- **오른쪽 위 "위시리스트" 버튼**: 테두리만 있는 버튼이 하필 눈 쌓인 소나무 가지 위에 놓였다. 대비가 2.96:1밖에 안 나왔다. 버튼 안을 어두운 남색으로 채웠다.
- **노란 "데모 알림 받기" 버튼**: 버튼 자체는 멀쩡했다. 알약 모양 둥근 모서리 바깥의 밤하늘까지 같이 재는 바람에 하위 15% 대비가 3.70:1로 나왔다(기준 3.82:1). 모서리를 10px로 줄였다.
- **표지 부제목**: 스크롤을 시작하면 제목이 서서히 사라진다. 반쯤 사라진 순간(불투명도 0.53)이 찍혀서 대비가 4.40:1이었다(기준 4.50:1). 읽는 동안은 진하게 뒀다. 사라지는 건 짧게 끝나게 바꿨다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799160568-b2as7l/nano-banana-parallax-guide-4.png)

고치고 다시 돌리니 `Contrast audits: 10/10 passed`가 나왔다. QA 한 번 도는 데 23초다. 솔직히 노란 버튼 모서리 같은 건 눈으로는 절대 못 찾았을 거다.

## 7. 모바일은 눈으로 봐야 했다

qa_capture.mjs는 모바일 화면(390x844)도 찍는다. 근데 찍기만 한다. 대비 검사는 안 한다. 설명서에도 "for visual review"라고 써 있다. 눈으로 보라는 말이다.

그래서 봤다. "WINTER POST" 제목이 폰에서 두 줄로 접히면서 부제목이랑 겹쳐 있었다. QA는 10/10 통과였는데도 그랬다. 폰에서는 제목을 한 줄로 묶었다. 크기도 화면 폭에 맞췄다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799160565-xmeivo/nano-banana-parallax-guide-5.png)

QA가 10/10이어도 폰 화면은 직접 봐야 한다.

## 결과물

이렇게 나왔다. 표지에서 시작해서 얼어붙은 호수를 지나 창가에서 끝난다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796799270083-v6ddj7/winter-post-scroll.gif)

다 만들고 나면 index.html, styles.css, app.js와 assets 폴더만 남는다.  
그냥 정적 파일이라 키도 안 들어 있다. 사이트를 열 때 API를 부르지도 않는다. 돈은 그림 뽑을 때만 든다.

그래서 Cloudflare Pages에 그대로 올렸다. 직접 스크롤해 보고 싶으면 [winter-post-parallax.pages.dev](https://winter-post-parallax.pages.dev)에서 보면 된다.

## 해 보고 나서

그림 뽑는 건 생각보다 금방이었다. 다시 뽑을지 고민한 시간까지 합쳐도 7분이 안 걸렸다.  
정작 시간을 잡아먹은 건 찍은 화면을 직접 보고 검증하는 것. (이상한 데 없나 계속 봄)

제일 좋았던 건 QA다. 이런 사이트는 보통 예쁘면 끝이다. 이 스킬은 글자가 배경에 묻히는지까지 숫자로 잡아 준다.  
대신 모바일은 아쉽다. 다들 폰으로 제일 많이 볼 거다. 정작 거기서 대비 검사를 안 한다.

투명 레이어를 게임 배경으로 쓰는 건 아직 못 해 봤다.  
레이어가 3840x2160 투명 WebP로 나오니까 겹쳐 쓸 수 있는 모양이긴 하다.  
근데 이어 붙여서 반복하는 배경(타일)을 만드는 방법은 설명서에 없다. 이건 다음에 해 보겠다.

## 자주 묻는 질문

### Q. nano-banana-parallax는 무료인가요?

스킬 코드는 Apache-2.0이라 무료다. 근데 그림 뽑는 Nano Banana 3가 유료 등급 전용이다. 4K 한 장에 $0.113이 든다. 3씬이면 기본 9장이라 이미지값은 약 $1.02다.

### Q. Claude Code 말고 다른 에이전트에서도 되나요?

된다. `npx skills add`의 `--agent`를 바꾸면 된다. Gemini CLI, Codex, Cursor는 `.agents/skills/` 폴더에 깔린다. 저장소 README에는 Claude Code, Antigravity, Cursor, Codex용 플러그인 설치 명령도 있다.

### Q. 씬을 꼭 5~6개 만들어야 하나요?

아니다. 5~6개는 사용자가 따로 말하지 않을 때의 기본값이다. 나는 3씬으로 줄였다. 씬 하나를 줄이면 4K 3장, 약 $0.34가 준다.

### Q. 완성 사이트에서도 API 비용이 계속 드나요?

안 든다. 완성본은 정적 파일이다. 키도 안 들어 있다. 실행 중에 API를 부르지도 않는다.

## 출처

- [google-gemini/demolab 저장소](https://github.com/google-gemini/demolab)
- [nano-banana-parallax SKILL.md (커밋 27dc198)](https://github.com/google-gemini/demolab/blob/27dc19876c1fef740fbb01ca9b58ac01a5c2c75f/skills/nano-banana-parallax/SKILL.md)
- [Gemini API 이미지 생성 문서](https://ai.google.dev/gemini-api/docs/image-generation)
- [Gemini API 가격](https://ai.google.dev/gemini-api/docs/pricing#gemini-nano-banana-3)
- [skills.sh 스킬 페이지와 보안 점검](https://skills.sh/google-gemini/demolab/nano-banana-parallax)
- [skills CLI (vercel-labs/skills)](https://github.com/vercel-labs/skills)
- [출시 글 (X, @genevieve__h)](https://x.com/genevieve__h/status/2130348417347948565)
- [설치 한 줄 소개 글 (X, @JackWoth98)](https://x.com/JackWoth98/status/2130355135712743776)

&nbsp;
