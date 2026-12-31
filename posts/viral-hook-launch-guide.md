# 홍보영상 외주 주지 마세요, 주소 넣으면 53초 viral-hook-launch 사용법

> 디벨로그에서 쓴 글 · 2026-12-26
>
> https://develog.develrocket.com/@wnqudgus1234/viral-hook-launch-guide

## viral-hook-launch란?

viral-hook-launch는 웹사이트 주소 하나로 7초짜리 출시 영상을 만들어 주는 에이전트 스킬이에요. 에이전트 스킬은 Claude Code 같은 AI에게 일하는 방법을 알려 주는 파일 묶음이에요. 12월 23일에 처음 올라왔고, 12월 26일 아침 GitHub 별이 200개였어요.

> **바로 하는 법 (설치 한 줄)**
>
> 1. 터미널에서 npx skills add atharvamhaske/viral-hook-launch 를 쳐서 스킬을 깔아요.
> 2. Claude Code에 「내 사이트 주소로 viral hook launch 영상 만들어 줘」라고 말해요.
> 3. 새로 생긴 영상 폴더에서 src 폴더의 brand.json을 열어 이름과 문구를 한국어로 고쳐요.
> 4. 「다시 렌더링해 줘」라고 말하면 out 폴더에 hook.mp4가 나와요. 렌더링은 장면을 영상 파일로 뽑는 일이에요.

viral-hook-launch에 사이트 주소를 넣으면 출시 영상 초안이 나오고, 이름과 문구는 한국어로 고치면 돼요. 가상의 한국어 사이트 「하루잔디」를 만들어 직접 테스트해봤습니다. 12코어 리눅스에서 설치 7초, 사이트 읽기 7초, 렌더링 39초로 **모두 53초**가 걸렸어요. 크롬을 내려받는 시간과 문구를 고쳐 다시 뽑는 시간은 뺐어요. 이름은 「Harujandi」로 나와서 손으로 고쳐야 했어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239897471-6e0srv/viral-hook-launch-guide-1.gif)

&nbsp;

이름과 문구를 한국어로 고친 뒤의 영상이에요. 로고가 계속 보이는 동안 장면 30개가 지나가요. 실제 영상은 훨씬 빠른데, 번쩍임이 심해서 여기에는 1초에 3장씩 천천히 넘긴 판을 넣었어요.

2026년 12월 26일, 리눅스 시험 환경에서 에이전트 없이 명령으로 돌렸어요. 스킬 설치 한 줄, 말로 시키기, 크롬 자동 내려받기는 직접 못 해 봤어요. 앞의 둘은 공식 README를, 크롬은 공개 코드를 보고 적었어요. 번쩍임을 어떻게 쟀는지는 글 뒤쪽에 정리했어요.


| 준비물   | 제가 쓴 것                                           |
| ----- | ------------------------------------------------ |
| 스킬    | viral-hook-launch 커밋 `c522a4a` (정식 버전 번호는 아직 없음) |
| Node  | 22.23.5 (22.18 이상 필요)                            |
| 브라우저  | Chromium 156                                     |
| 영상 도구 | ffmpeg 5.1.9 (장면 모아 보기에만 필요)                     |


## 1. viral-hook-launch를 설치하려면?

viral-hook-launch는 `skills` 설치 도구로 한 줄이면 깔려요.

```bash
npx skills add atharvamhaske/viral-hook-launch

```

그다음 Claude Code에 이렇게 말하면 돼요. 사이트 읽기부터 장면 확인까지 에이전트가 이어서 해요.

```text
https://내-사이트.com 으로 viral hook launch 영상 만들어 줘. 이름과 문구는 한국어로.

```

에이전트 없이 직접 돌리고 싶으면 저장소를 받아 `film` 폴더만 복사하세요. 저는 이 방법으로 했어요.

```bash
git clone https://github.com/atharvamhaske/viral-hook-launch
cp -R viral-hook-launch/skills/viral-hook-launch/film my-hook
cd my-hook
npm install

```

```text
added 247 packages in 7s

```

## 2. viral-hook-launch로 내 사이트 로고와 색을 읽어 오려면?

viral-hook-launch의 `brand` 명령에 주소를 넣으면 로고, 색, 글꼴, 화면을 한 번에 읽어 와요.

```bash
npm run brand -- https://내-사이트.com

```

```text
Harujandi: accent #16a34a, flat logo from the navbar, 1 font files, 2 screenshots.
The site's own words are in public/brand/site.json. Now rewrite the text in src/brand.json with them.

```

버튼의 초록색, 메뉴에 있던 새싹 로고, 노트북과 휴대폰 화면까지 맞게 가져왔어요. 처음 돌릴 때는 화면을 읽을 크롬을 따로 내려받아서 조금 더 걸려요.

아직 배포하지 않은 사이트도 돼요. 내 컴퓨터에 띄운 주소를 넣어도 똑같이 읽었어요. 이때는 이름이 「Localhost」, 주소가 「localhost」로 나오니 다음 단계에서 꼭 바꾸세요. 아래 3000은 내 사이트의 포트 번호로 바꾸면 돼요.

```bash
HOST=localhost:3000
npm run brand -- "http://$HOST"

```

## 3. viral-hook-launch 영상에 한글 이름이 안 나올 때는?

viral-hook-launch가 만든 `src/brand.json`에서 `name`을 한국어로 바꾸면 돼요. 사이트 제목과 메뉴에는 「하루잔디」라고 적혀 있었는데, 영상에는 주소에서 딴 「Harujandi」가 들어갔어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239897489-y5hmec/viral-hook-launch-guide-2.png)

&nbsp;

낱말 칸도 대부분 메뉴 이름을 그대로 채워 둔 임시 글이에요. 고치기 전에는 「기능」, 「요금」, 「후기」가 큰 글씨로 지나갔어요. 자주 고치는 칸은 다섯 개예요.

- `name`은 제품 이름이에요.
- `shout`는 큰 로고 아래에 나오는 한마디예요.
- `words`는 한 장면에 하나씩 나오는 낱말 4개예요.
- `keys`는 키보드 모양 버튼에 들어갈 글자 2개예요.
- `ends`는 로고 옆에 나오는 짧은 말이에요.

저는 이렇게 바꿨어요.

```json
{
  "name": "하루잔디",
  "shout": "하루 1분이면 끝",
  "words": ["잔디 기록", "아침 알림", "친구 응원", "무료 시작"],
  "keys": ["하", "루"],
  "ends": "하루 1분"
}

```

파일 전체가 아니라 바꾼 곳 가운데 다섯 줄만 옮긴 거예요. `intro`, `chips`, `topics`, `rows`, `icons`도 같은 방법으로 바꿨어요. 목록마다 개수가 정해져 있으니 원래 개수를 지켜 주세요.

글꼴도 한 번 보세요. 한글 글꼴을 잘게 나눠 쓰는 사이트라면 일부만 저장돼요. Pretendard를 나눠 쓴 사이트로 해 보니 한글이 **13자만** 저장됐고, 나머지 글자는 컴퓨터에 있던 다른 글꼴로 나왔어요. 이럴 때는 한글이 다 든 글꼴 파일 하나를 `public/brand`에 넣고, `brand.json`의 `fonts` 안 `faces`에 파일 이름을 적어요.

```json
"faces": [{ "family": "Pretendard Variable", "file": "PretendardVariable.woff2", "weight": "45 920" }]

```

## 4. viral-hook-launch 영상을 뽑고 확인하려면?

viral-hook-launch는 `render`로 영상을 만들고, `sheet`로 장면 30개를 그림 한 장에 모아 줘요.

```bash
npm run render
npm run sheet

```

39초 만에 `out/hook.mp4`가 나왔어요. 1920×1080, 60fps, 7.03초이고 소리는 없어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798239897492-outruf/viral-hook-launch-guide-3.png)

&nbsp;

올리기 전에 이 그림에서 글자가 잘린 곳과 빈 화면이 없는지 보세요.

## 5. viral-hook-launch 영상의 첫 1초 번쩍임을 줄이려면?

viral-hook-launch의 `src/timeline.ts`에서 앞 장면을 길게 늘리면 번쩍임이 줄어요. 밝은 화면과 어두운 화면이 빠르게 바뀌면 빛에 민감한 사람에게 해로울 수 있다고 README도 알려요. 원래 영상은 첫 1초에 장면이 12번 바뀌고, 제가 재 보니 화면의 93%가 네 번 이상 번쩍였어요. 웹 접근성 기준(WCAG 2.3.1)이 허용하는 번쩍임은 1초에 세 번까지예요.

이 파일에서 `at30`, `total`, `CARDS_DARK` 세 곳을 이렇게 바꿔요. 모든 장면을 적어도 3분의 1초 보여 주는 값이에요.

```ts
const at30 = { build: 0, dawn: 10, field: 20, chips: 30, night: 40, keys: 50, wave: 60, marquee: 70, lines: 80, word1: 90, word2: 100, word3: 110, word4: 120, waveBright: 130, hills: 140, words: 150, orbit: 160, terminal: 170, list: 180, ends: 190, dock: 200, phone: 210, dawnAgain: 220, closeup: 230, laptop: 241, tagline: 252, ascii: 265, cards: 278, strips: 293, name: 309 };
export const total = 343 * 2;
export const CARDS_DARK = (286 - at30.cards) * 2;

```

바꾼 뒤 `npm run render`를 다시 돌려요. 영상은 11.4초로 길어졌지만 첫 1초 번쩍임은 한 번으로 줄었고, 글자도 읽을 수 있어요.

그래도 9초쯤에는 화면의 29%가 1초에 세 번 넘게 번쩍였어요. 기준을 다 지킨 영상은 아니니, 올릴 때 「빠르게 번쩍이는 화면이 있어요」라고 적어 주세요.

## 설치 전에 알아 둘 점은?

viral-hook-launch의 공개 코드를 따로 검사한 판정은 **괜찮음**이에요. 저장소 코드에는 키나 내 브라우저 쿠키를 읽는 곳, 내 정보를 밖으로 빼돌리는 곳이 없었어요. 네 가지만 알고 쓰세요.

- 설치 명령에 쓰는 `skills` 도구는 익명 사용 통계를 보내요. 싫으면 명령 앞에 `DISABLE_TELEMETRY=1`을 붙이세요.
- 내 제품이나 내가 일하는 곳의 사이트에만 쓰세요. 로고와 화면은 주인이 따로 있어요.
- 영상 도구인 Remotion은 개인, 직원 3명 이하 회사, 비영리 단체가 무료로 써요. 직원이 더 많은 영리 회사는 라이선스를 사야 해요.
- 나온 지 며칠 안 된 저장소예요. 업데이트를 받으면 바뀐 부분을 다시 보세요.

## 번쩍임은 어떻게 쟀나요?

영상을 작은 화면으로 줄이고, 점마다 1초 동안 밝기가 크게 오르내린 횟수를 셌어요. 밝기가 10% 넘게 올랐다가 내려오면 한 번이에요. WCAG의 번쩍임 정의를 따라 한 계산이고, 공인된 검사 도구는 아니에요.


| 영상               | 길이     | 첫 1초 번쩍임 | 첫 1초에 세 번 넘게 번쩍인 넓이 |
| ---------------- | ------ | -------- | ------------------- |
| 원래 영상            | 7.03초  | 4번       | 93%                 |
| ffmpeg 필터를 거친 영상 | 7.03초  | 1번       | 0%                  |
| 장면을 늘린 영상        | 11.43초 | 1번       | 0%                  |


ffmpeg에는 번쩍임을 줄여 주는 `photosensitivity` 필터가 있어요. 숫자는 좋아졌지만 처음 0.6초쯤은 첫 장면에 멈춰 있었고, 그 뒤로는 장면이 서로 겹쳐 글자가 뭉개졌어요. 그래서 저는 장면을 늘리는 쪽을 골랐어요.

## 해 보니

주소만 넣고 1분 안에 첫 영상이 나온 게 가장 놀라웠어요. 서비스를 만들고 홍보가 막막할 때 첫 영상으로 쓰기 좋아요. 다만 한국어 사이트는 이름과 문구를 손봐야 내 제품처럼 보여요. 누가 만들어도 장면 순서가 같으니, 여러 번 쓰기보다 출시하는 날 한 번 쓰는 게 어울려요.

## 자주 묻는 질문

### Q. viral-hook-launch는 한국어 사이트에서 무료로 쓸 수 있나요?

네. 한국어 사이트에서도 되고 스킬은 무료(MIT 라이선스)예요. 다만 영상 도구인 Remotion은 직원이 4명 이상인 영리 회사라면 라이선스를 사야 해요.

### Q. viral-hook-launch와 Remotion은 뭐가 다른가요?

Remotion은 코드로 영상을 만드는 도구예요. viral-hook-launch는 그 Remotion으로 7초 출시 영상을 뽑아 주는 스킬이에요.

### Q. viral-hook-launch는 Claude Code 없이도 쓸 수 있나요?

네. Node가 있으면 `film` 폴더를 복사해 `npm install`을 한 뒤 `brand`, `render` 두 명령으로 영상이 나와요. 저도 에이전트 없이 만들었어요.

### Q. viral-hook-launch 영상에 소리를 넣으려면?

원래 소리 없이 나와요. 직접 만들었거나 써도 되는 소리 파일을 `public/brand`에 넣고 `brand.json`의 `sound`에 파일 이름을 적으세요.

### Q. viral-hook-launch가 실행되지 않을 때는?

터미널에서 `node -v`를 쳐서 Node 버전부터 보세요. 22.18보다 낮으면 올린 뒤 다시 돌리세요.

## 출처

- viral-hook-launch 저장소: [https://github.com/atharvamhaske/viral-hook-launch](https://github.com/atharvamhaske/viral-hook-launch)
- 스킬 설명 원문: [SKILL.md](https://raw.githubusercontent.com/atharvamhaske/viral-hook-launch/main/skills/viral-hook-launch/SKILL.md)
- 번쩍임 기준: [WCAG 2.3.1 설명](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)
- Remotion 라이선스: [LICENSE.md](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)

&nbsp;
