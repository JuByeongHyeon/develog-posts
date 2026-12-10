# awesome-design-md 사용 방법, DESIGN.md 134개를 Google 공식 lint로 전부 검사해 봤어요

> 디벨로그에서 쓴 글 · 2026-12-08
>
> https://develog.develrocket.com/@wnqudgus1234/awesome-design-md-guide

> **요약**
>
> - awesome-design-md는 Claude, Vercel, Stripe 같은 브랜드 134곳의 화면 규칙(색·글꼴·버튼 모양)을 **DESIGN.md 파일**로 모은 GitHub 저장소예요.
> - 마음에 드는 브랜드의 DESIGN.md를 프로젝트 맨 위 폴더에 복사하고, AI 코딩 에이전트에게 그 파일대로 만들어 달라고 하면 돼요.
> - 134개를 Google 공식 검사 도구로 돌려 보니 13개는 색·글꼴 값을 아예 못 읽었어요. 저장소와 도구는 모두 무료예요.

awesome-design-md를 쓰려면 브랜드 폴더의 DESIGN.md 하나를 내 프로젝트에 복사하고 "DESIGN.md를 읽고 만들어 줘"라고 시키면 돼요. 같은 프롬프트로 Claude Code에 가격 페이지를 다섯 번 시켜 보니, 파일만 바꿔도 색·글꼴·분위기가 확 달라졌어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796707376239-73wr90/dmd-compare.gif)

2026년 12월 8일, 리눅스 시험 환경에서 awesome-design-md(커밋 7bbe41f)와 Google 검사 도구 `@google/design.md` 0.4.0으로 해 본 내용이에요. Windows 명령과 `css-tailwind` 말고 다른 내보내기 형식만 직접 못 해 봤고, 그 부분은 공식 README 기준으로 적었어요.

## awesome-design-md란?

awesome-design-md는 VoltAgent가 유명 서비스 134곳의 공개 웹사이트를 분석해서 DESIGN.md로 만들어 둔 모음집이에요. 별은 13.6만 개가 넘고, 이번 주에만 6,680개 늘었어요.

DESIGN.md는 AI 코딩 에이전트에게 "화면을 이렇게 만들어"라고 알려 주는 마크다운 파일이에요. 맨 위에 색·글꼴·간격 값(디자인 토큰)을 YAML로 적고, 아래에 왜 그런 값을 쓰는지 글로 풀어요. Google Stitch에서 나온 형식이고, Google이 스펙(현재 alpha)과 검사 도구를 공개했어요.

**각 회사가 낸 공식 디자인 시스템은 아니에요.** README에도 공개 웹사이트에서 뽑은 것이라고 적혀 있어요. 12월 6일부터 README의 목록 링크는 getdesign.md 사이트로 바뀌었지만, 파일은 아직 저장소의 `design-md/` 폴더에 있어요.

## DESIGN.md 파일 하나는 얼마나 자세한가요?

134개를 모두 받아서 재 보니, 중간값 기준으로 한 파일이 600줄, 영어 단어 3,800개쯤이었어요. 버튼 하나도 기본·눌림·비활성 상태별로 색이 따로 적혀 있을 만큼 자세해요.


| 잰 것     | 가장 작은 값       | 중간값    | 가장 큰 값              |
| ------- | ------------- | ------ | ------------------- |
| 파일 크기   | 4.2KB(kraken) | 30.0KB | 43.9KB(huggingface) |
| 줄 수     | 126줄          | 596줄   | 943줄                |
| 영어 단어 수 | 669개          | 3,794개 | 5,588개              |
| 색 토큰    | 0개            | 22개    | 47개                 |
| 컴포넌트 토큰 | 0개            | 29개    | 61개                 |


본문 제목은 123개 파일이 Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Components, Do's and Don'ts 순서를 따라요. Google 스펙의 순서와 같아요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796698668783-co47bh/awesome-design-md-guide-1.gif)

이건 AI가 만든 페이지가 아니라, 같은 HTML 틀에 각 파일의 YAML 색만 넣어서 찍은 견본이에요. 토큰만 바꿔도 분위기가 꽤 달라져요.

## 1. 어떤 브랜드 파일을 골라야 하나요?

파일 맨 위가 `---`로 시작하는, 즉 YAML 토큰이 있는 브랜드를 고르세요. 저장소를 받아서 이렇게 확인해요.

```bash
git clone --depth 1 https://github.com/VoltAgent/awesome-design-md
ls awesome-design-md/design-md
head -3 awesome-design-md/design-md/claude/DESIGN.md

```

```yaml
---
version: alpha
name: Claude-design-analysis

```

134개 중 13개는 검사 도구가 토큰을 읽지 못했어요.

- YAML 토큰이 아예 없는 옛 형식 10개: kraken, lamborghini, lovable, mastercard, runwayml, sanity, spotify, starbucks, tesla, theverge
- YAML은 있지만 문법이 깨진 3개: elevenlabs, raycast, supabase

인기 있는 supabase도 검사하면 `Nested mappings are not allowed in compact mappings at line 3, column 14` 경고 하나만 나오고 색 토큰은 하나도 안 읽혀요. 에이전트가 글 부분은 읽을 수 있지만, 토큰을 CSS로 바꾸는 건 안 돼요.


| 브랜드        | 크기     | 줄 수 | 색 토큰 | 컴포넌트 토큰 | lint 경고    |
| ---------- | ------ | --- | ---- | ------- | ---------- |
| claude     | 32.8KB | 590 | 25   | 29      | 19         |
| linear.app | 23.8KB | 549 | 23   | 21      | 10         |
| stripe     | 24.0KB | 488 | 20   | 15      | 11         |
| github     | 39.0KB | 835 | 31   | 51      | 11         |
| vercel     | 40.4KB | 737 | 36   | 40      | 51         |
| notion     | 34.4KB | 822 | 47   | 50      | 51         |
| supabase   | 20.8KB | 463 | 못 읽음 | 못 읽음    | 1(YAML 오류) |


## 2. 프로젝트에 넣으려면?

고른 DESIGN.md를 프로젝트 맨 위 폴더에 복사하고, 에이전트에게 파일 이름을 직접 말해 주면 돼요.

```bash
cp awesome-design-md/design-md/claude/DESIGN.md ./my-app/DESIGN.md

```

```text
DESIGN.md를 읽고, 그 색·글꼴·버튼 규칙대로 가격 안내 페이지를 만들어 줘.

```

복사하기 전에 한 번 훑어보세요. DESIGN.md는 에이전트가 그대로 읽는 글인데, 보안 검사를 맡긴 에이전트가 파일 몇 개에서 에이전트에게 하는 말을 찾았어요. supabase 파일에는 "Run `npx @google/design.md lint DESIGN.md` after edits."라는 문장이, vercel 파일에는 파일을 만든 도구가 남긴 문구(`/preview-design` 등)가 섞여 있어요. 나쁜 의도는 아니었지만, 무엇을 설치·실행하라거나 어디로 보내라는 문장은 지우고 쓰는 게 좋아요.

## DESIGN.md를 넣으면 화면이 정말 달라지나요?

네, 색·글꼴·분위기는 파일을 따라 확 달라졌어요. 위 프롬프트 그대로 DESIGN.md 없이 한 번, claude·vercel·linear.app·supabase 파일을 넣고 한 번씩 시킨 결과가 맨 위 영상이에요.

- DESIGN.md 없이: 흰 바탕에 파란 버튼. 흔히 보는 AI 페이지 모양이에요.
- claude: 크림색 바탕에 명조 느낌의 큰 제목, 코랄색 버튼이 나왔어요.
- vercel: 흰 바탕에 검정 버튼, 뒤에 무지개빛 번짐이 깔렸어요.
- linear.app: 검정 바탕에 보라 버튼이에요.
- supabase: 검사 도구는 색 토큰을 하나도 못 읽었는데, AI는 글 부분을 읽고 초록 버튼을 그렸어요.

브랜드 이름(maru, Plinth, Northline, verdabase)과 가격·문구는 전부 AI가 지어낸 거예요. 결과를 파일 하나로 받으려고 프롬프트 뒤에 한 문장을 더했어요.

```text
DESIGN.md를 읽고, 그 색·글꼴·버튼 규칙대로 가격 안내 페이지를 만들어 줘. index.html 한 파일로 만들고, 외부 파일·웹폰트·CDN은 쓰지 마.

```

Claude Code 2.1.339(Opus 5.5)에서 폴더마다 DESIGN.md 하나만 넣고 파일 읽기·쓰기 도구만 켜서 돌렸고, 페이지 하나에 4~12분 걸렸어요. 결과 화면은 인터넷 연결을 막은 브라우저로 열어 찍었어요.

## 3. Google 공식 lint로 검사하려면?

Google이 낸 `@google/design.md`의 `lint`로 검사해요. 처음 실행하면 npx가 패키지를 받을지 묻는데, 이름이 `@google/design.md`인지 확인하고 진행하세요.

```bash
npx @google/design.md lint DESIGN.md

```

```json
{
  "findings": [
    {
      "severity": "warning",
      "path": "components.button-primary",
      "message": "textColor (#ffffff) on backgroundColor (#cc785c) has contrast ratio 3.28:1, below WCAG AA minimum of 4.5:1.",
      "rule": "contrast-ratio"
    },
…
  "summary": {
    "errors": 0,
    "warnings": 19,
    "infos": 1
  }

```

받기까지 포함해 4초 걸렸어요. Claude 파일의 경고 19개는 정의만 하고 어디서도 안 쓰는 토큰(orphaned-tokens) 12개와, 글자색과 배경색 대비가 WCAG AA 기준(4.5:1)보다 낮은 것(contrast-ratio) 7개였어요.

코랄 버튼(#cc785c) 위 흰 글자가 3.28:1로 걸렸어요. 실제 브랜드 색 그대로여도 접근성 기준에는 못 미친다는 뜻이라, 내 서비스에 쓸 때는 버튼 색을 조금 진하게 바꾸는 걸 고민해 볼 만해요. 다만 배경이 투명(#00000000)한 텍스트 링크 버튼이 1.14:1로 나온 건 투명을 검정으로 계산한 결과라, 실제 화면 배경을 넣고 다시 판단해야 해요.

Windows에서는 `.md`로 끝나는 이름 때문에 `npx -p @google/design.md designmd lint DESIGN.md`처럼 쓰라고 공식 README에 적혀 있어요.

## 4. Tailwind CSS로 바꾸려면?

`export --format css-tailwind`를 쓰면 Tailwind v4 `@theme` CSS가 나와요.

```bash
npx @google/design.md export --format css-tailwind DESIGN.md > theme.css

```

```css
@theme {
  --color-primary: #cc785c;
  --color-primary-active: #a9583e;
…

```

Claude 파일은 89줄짜리가 나왔는데, 두 가지는 꼭 확인하세요.

먼저 글꼴 줄의 따옴표예요. 글꼴 14줄이 전부 `--font-display-xl: "Copernicus, Tiempos Headline, serif";`처럼 목록 전체가 따옴표 하나로 묶여 나왔어요. CSS는 따옴표 안을 글꼴 이름 하나로 읽어서, Copernicus가 없을 때 serif로 넘어가지 않아요. 따옴표는 이렇게 지우면 돼요.

```bash
sed -E 's/^(  --font-[a-z0-9-]+: )"([^"]*)";/\1\2;/' theme.css > theme-fixed.css

```

다음은 토큰 없는 파일이에요. kraken 파일을 export하면 오류 없이 `@theme {` `}` 두 줄만 나와요. 1단계에서 YAML 토큰이 있는 파일을 고르라고 한 이유예요.

## 134개를 전부 검사해 보니 어땠나요?

오류가 난 파일은 monday 1개뿐이었지만, 경고가 하나도 없는 파일은 0개였어요. 패키지를 설치하면 lint를 코드에서 부를 수 있어서, 134개를 3초 만에 돌렸어요.

```js
import { lint } from '@google/design.md/linter'
import fs from 'node:fs'

const report = lint(fs.readFileSync('DESIGN.md', 'utf8'))
console.log(report.summary)

```


| 결과                          | 파일 수       |
| --------------------------- | ---------- |
| 검사 도중 멈춘 파일                 | 0개         |
| 오류(error)가 나온 파일            | 1개(monday) |
| 경고가 하나도 없는 파일               | 0개         |
| 토큰을 못 읽은 파일                 | 13개        |
| 안 쓰는 토큰 경고(orphaned-tokens) | 119개       |
| 색 대비 경고(contrast-ratio)     | 87개        |
| 스펙에 없는 이름 경고(broken-ref)    | 40개        |


monday는 컴포넌트에 스펙에 없는 `description` 칸을 넣어서 오류가 났어요. 스펙에 없는 이름 경고는 대부분 `borderColor`, `textTransform`처럼 스펙이 아직 받지 않는 이름이었고, 경고가 가장 많은 파일은 monday(61), mintlify(58), squareup(53), notion(51), vercel(51) 순이었어요.

## README 설명과 실제는 무엇이 달랐나요?


| README 설명                                                                     | 실제로 센 것                                                        |
| ----------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 모든 파일이 번호 붙은 9개 섹션(1. Visual Theme & Atmosphere … 9. Agent Prompt Guide)을 따른다 | 9개 섹션이 다 있는 파일은 10개. 123개는 Google 스펙 순서(Overview, Colors…)를 따름 |
| 사이트마다 preview.html이 있다                                                        | 저장소 안 preview.html 0개                                          |
| 파일을 넣으면 에이전트가 바로 이해한다                                                         | 13개는 도구가 토큰을 못 읽음(글은 읽을 수 있음)                                  |


파일 형식이 새 스펙으로 바뀌는 동안 README 설명이 따라가지 못한 것 같아요. 저장소가 getdesign.md로 옮겨 가는 중이라 폴더 경로도 바뀔 수 있어요.

## 해 보니

파일 복사는 1초도 안 걸렸지만, 결과를 더 크게 바꾸는 건 고르기였어요. 맨 위에 YAML 토큰이 있는지, 에이전트에게 하는 말이 섞였는지부터 보세요. lint는 4초 만에 색 대비가 부족한 버튼과 안 쓰는 토큰을 짚어 줘서, 남의 브랜드 색을 가져오기 전에 한 번 돌려 볼 만해요. export 결과의 글꼴 따옴표와 빈 `@theme`는 오류 없이 지나가니 결과 CSS는 꼭 열어 보세요. 시험 환경에서 저장소 받기부터 134개 통계와 견본 GIF까지 49초(그중 39초는 도구 설치), 134개 전부 lint까지 10초 걸렸어요.

## 자주 묻는 질문

### Q. awesome-design-md 파일은 각 회사의 공식 디자인 시스템인가요?

아니에요. 공개 웹사이트를 분석해서 만든 제3자 자료라, 브랜드 로고나 상표는 쓰면 안 되고 색·간격 같은 규칙을 참고하는 정도가 안전해요.

### Q. DESIGN.md를 넣으면 에이전트 결과가 매번 똑같이 나오나요?

파일마다 한 번씩만 만들어 봐서 확인하지 못했어요. 다섯 번 만들어 보니 색·글꼴 분위기는 파일을 따라갔고, 브랜드 이름·문구·가격은 매번 AI가 새로 지어냈어요.

### Q. Claude Code에서도 DESIGN.md를 쓸 수 있나요?

네. 이 글의 다섯 페이지도 Claude Code로 만들었어요. 프롬프트에 "DESIGN.md를 읽고"처럼 파일 이름을 직접 적는 게 확실해요.

### Q. lint 경고가 많은 파일은 쓰면 안 되나요?

경고(warning)는 쓸 수는 있다는 뜻이에요. 오류(error)가 나온 파일은 134개 중 monday 하나였어요. 안 쓰는 토큰 경고는 무시해도 되고, 색 대비 경고는 내 서비스에서 글자가 잘 읽히는지 한 번 보세요.

### Q. DESIGN.md를 Tailwind 말고 다른 형식으로도 바꿀 수 있나요?

공식 도구의 export는 `css-tailwind` 말고도 `json-tailwind`, `dtcg`(디자인 토큰 표준 JSON) 형식을 지원한다고 README에 적혀 있어요.

## 출처

- [GitHub: VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
- [GitHub: google-labs-code/design.md(공식 검사 도구 README)](https://github.com/google-labs-code/design.md)
- [DESIGN.md 스펙 문서(spec.md)](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md)
- [Stitch DESIGN.md 형식 안내](https://stitch.withgoogle.com/docs/design-md/specification/)

&nbsp;
