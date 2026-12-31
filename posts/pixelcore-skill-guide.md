# pixelcore(픽셀코어) 사용법, 클로드 픽셀 아트 스킬로 17분 만에 GIF

> 디벨로그에서 쓴 글 · 2026-12-07
>
> https://develog.develrocket.com/@wnqudgus1234/pixelcore-skill-guide

## pixelcore(픽셀코어)란?

pixelcore(픽셀코어)는 클로드 코드(Claude Code)에 넣는 무료 픽셀 아트 스킬이에요. 말로 시키면 빛과 그림자를 계산해서 도트 그림, 반복 영상, 작은 게임을 만들어요. 12월 28일 기준 깃허브(GitHub) 별은 3,845개예요.

> **바로 하는 법 (설치 1분, 그림 한 편 17분)**
>
> 1. 프로젝트 폴더에서 npx skills add xikhar/pixelcore -a claude-code 를 실행해요.
> 2. 클로드 코드를 열고 "눈 오는 겨울밤 포장마차 도트 루프 6초, GIF로 줘. 시간은 20분만 써"처럼 말해요.
> 3. 나온 그림을 보고 고칠 곳을 말해요.

이미지 생성 AI 없이, 문장 하나로 아래 6초 영상이 나왔어요. 클로드 코드(Opus 5.6)에게 시켜서 직접 테스트해봤습니다. 시작부터 완성까지 **16분 34초**가 걸렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798443642299-62z99v/pojang.gif)

&nbsp;

2026년 12월 28일, 맥북(M4 Pro)과 리눅스에서 pixelcore 0.4.0으로 테스트한 내용이에요. 윈도우와 휴대폰에서는 돌려 보지 못했어요. 12월 7일에 0.2.0으로 썼던 글을 새 판에 맞춰 다시 썼어요.


| 준비물  | 제가 쓴 것                          |
| ---- | ------------------------------- |
| 스킬   | pixelcore 0.4.0 (커밋 `d136d71`)  |
| Node | 22.23.4 (22 이상 필요)              |
| 브라우저 | Chrome (Chromium도 돼요)           |
| 영상   | ffmpeg 8.1.2 (없으면 PNG 프레임만 나와요) |


## 1. 설치하려면?

한 줄이면 깔려요. 프로젝트 폴더에서 돌려요.

```bash
npx -y skills add xikhar/pixelcore -a claude-code -y

```

```text
✓ pixelcore (copied)
  → ./.claude/skills/pixelcore

```

이 두 줄이 보이면 된 거예요. 모든 프로젝트에서 쓰려면 `-g`를 붙여요.

내 컴퓨터에서 돌아가는지는 `selftest`로 확인해요. 아래 `$S`는 방금 생긴 스킬 폴더예요. 내프로젝트는 내 폴더 이름으로 바꿔요.

```bash
S=~/내프로젝트/.claude/skills/pixelcore
node $S/scripts/selftest.mjs

```

```text
selftest: PASS (0 failed, 0 warning(s))

```

맥에서는 4초 만에 끝났어요. Chrome을 못 찾는다고 나오면 앞에 `CHROME=브라우저경로`를 붙여요.

## 2. 이미 깔았다면 업데이트는?

설치 명령을 한 번 더 치면 돼요. 0.2.0을 깔아 둔 폴더에서 테스트해보니 0.4.0으로 바뀌었어요. 지금 버전은 이렇게 봐요.

```bash
grep version: .claude/skills/pixelcore/SKILL.md

```

만들던 작품은 바뀌지 않아요. 작품 폴더마다 엔진 복사본이 따로 들어 있거든요. 작품까지 새 엔진으로 올리는 방법은 공식 변경 기록의 Upgrading 부분에 있어요.

## 3. 클로드 코드에는 어떻게 시키나요?

평소처럼 말로 시키면 돼요. 저는 이렇게 적었어요.

```text
눈 오는 겨울밤 포장마차 도트 루프 6초짜리 만들어 줘.
천막 안 전구가 따뜻하게 켜져 있고, 어묵 냄비에서 김이 올라오고,
손님 한 명이 앉아 있게. 크기는 480×270, MP4와 GIF로 줘.
시간은 20분만 써.

```

여기에 스킬 폴더 위치와 작업 규칙 몇 줄(인터넷 그림 쓰지 않기, 중간 그림 남기기 등)을 덧붙였어요. 첫 그림은 3분 18초 뒤에 나왔고, 클로드가 스스로 그림을 보면서 15번 고쳤어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798443642290-mbhsra/pojang-steps.gif)

&nbsp;

첫 화면, 중간, 완성 순서예요. 처음에는 벽이 얼룩덜룩하고 손님이 허공에 떠 있었어요.

**시간을 꼭 정해 주세요.** 따로 말하지 않으면 정지 그림은 약 45분, 루프와 게임은 약 90분을 잡고 일해요. 이번 17분 작업에 토큰은 약 26만 개가 들었어요.

아쉬운 점도 있어요. 김이 부드럽지 않고 덩어리로 보여요. 어묵은 뒤쪽 벽과 색이 비슷해서 잘 안 보여요. 줄무늬 천막은 한국 포장마차보다 서양 노점에 가까워요.

## 4. 결과를 빨리 보려면?

0.4.0에 새로 생긴 `preview`를 쓰면 돼요. 브라우저를 켜지 않고 그림을 뽑아요.

```bash
node $S/scripts/new-project.mjs demo --size 16:9-tiny
cd demo
node $S/scripts/preview.mjs main.js --at 0,1.5,3 --out preview.png

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798443642322-14q3g3/preview-3.png)

&nbsp;

0초, 1.5초, 3초 장면이 한 장에 나왔어요. 맥에서 1.8초, 브라우저가 없는 리눅스에서 2.4초 걸렸어요. 빛은 조금 간단하게 계산해서, 등불 근처 색은 완성본과 살짝 다를 수 있어요.

## 5. GIF와 MP4로 녹화하려면?

`record`를 쓰면 돼요. 로컬 서버는 알아서 켜져요.

```bash
export PX_PORT=8401
node $S/scripts/record.mjs index.html --out walk.mp4 --seconds 4 --fps 20 --gif walk.gif
node $S/scripts/serve.mjs --port 8401 --stop

```

```text
record: OK 80 frames @ 20 fps (time mode, 320x180 internal) in 3.6s

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798443642294-ohki16/starter.gif)

&nbsp;

4초 영상을 녹화하는 데 **3.6초**가 걸렸어요. 12월 7일에 그래픽 카드가 없는 리눅스에서 0.2.0으로 했을 때는 11분이 걸렸어요. 환경이 달라서 새 판이 빨라졌다는 뜻은 아니에요. 그래픽 카드가 있는 컴퓨터에서 돌리는 게 좋아요.

마지막 줄은 뒤에 남은 서버를 끄는 명령이에요.

## 0.2.0에서 0.4.0, 뭐가 바뀌었나요?

3주 사이에 새 판이 두 번 나왔어요. 쓰는 사람에게 와닿는 것만 골랐어요.


| 바뀐 것            | 예전 (0.2.0)       | 지금 (0.4.0)                  |
| --------------- | ---------------- | --------------------------- |
| 윈도우 Chrome      | 기본 설정에서 화면이 안 켜짐 | 고쳐짐 (0.3.0부터)               |
| 바로가기로 연결한 스킬 폴더 | 명령을 쳐도 아무 반응 없음  | 고쳐짐 (0.3.0부터)               |
| 미리 보기           | 브라우저가 필요함        | 브라우저 없이 2초 안팎               |
| 첫 페이지           | 옆에서 본 게임         | 위에서 본 게임, 장난감 추가            |
| 그리는 도구          | 물, 천, 식물, 등불 등   | 눈, 불, 번개, 군중, 부서지는 벽 등이 늘어남 |


윈도우 문제는 제보와 변경 기록으로 확인했어요. 위에서 본 게임은 이렇게 시작해요.

```bash
node $S/scripts/new-project.mjs my-game --kind game --view above

```

처음 화면은 회색 방에 캐릭터 하나만 있어요. 여기에 색과 물건을 채워 달라고 시키면 돼요.

## 설치 전에 알아 둘 점은?

코드를 훑어보니 밖으로 정보를 보내거나 키, 쿠키를 읽는 곳은 찾지 못했어요. 그래도 네 가지는 알고 쓰세요.

- 12월 4일에 처음 나온 새 저장소예요. 판이 바뀔 때마다 많은 파일이 바뀌니 변경 기록을 한 번 보세요.
- 일부 안드로이드 폰에서는 0.4.0으로 만든 화면이 검게 나온다는 제보가 있어요. 고치는 코드가 올라왔지만 12월 28일 기준 아직 합쳐지지 않았어요.
- 설치 도구(`skills`)는 익명 사용 기록을 보내요. 끄려면 설치 명령 앞에 `DISABLE_TELEMETRY=1`을 붙여요.
- 로컬 서버는 실행한 폴더 전체를 보여 줘요. 작품 폴더에서만 켜고, 끝나면 꺼요.

## 빛을 계산한다는 게 무슨 뜻인가요?

보통 도트 그림은 그림자까지 사람이 칠해요. pixelcore는 물건의 모양과 재질만 정하고, 빛은 엔진이 계산해요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798443642244-1dfemt/starter-final-albedo-light.gif)

&nbsp;

완성 화면, 빛을 뺀 색, 빛만 본 화면 순서예요. 빛을 빼면 밋밋한데, 빛만 보면 등불 주변만 따뜻하게 밝아요.

이 세 장은 `shot`으로 찍었어요.

```bash
node $S/scripts/shot.mjs index.html --out starter.png --view final,albedo,light --scale 3

```

## 해 보니

지난번에는 스크립트만 돌려 보고 끝나서, 말로 시키면 어디까지 나오는지가 궁금했어요. 이번에 시켜 보니 17분 만에 쓸 만한 장면이 나왔어요. 눈과 전구, 손님은 첫눈에 들어와요. 다만 한국 포장마차다운 모습은 말로 더 자세히 적어 줘야겠어요.

## 자주 묻는 질문

### Q. pixelcore는 이미지 생성 AI를 쓰나요?

아니요. 클로드가 코드를 쓰고, 엔진이 그 코드로 그려요. 저장소 갤러리에 있는 "generated" 그림만 이미지 AI로 만든 참고용이에요.

### Q. 결과가 마음에 안 들면 어떻게 하나요?

참고 그림을 같이 주세요. 비슷한 고민이 올라온 글에 만든 사람이 "참고 이미지를 먼저 써 보라"고 답했어요. 다만 그림을 줬는데도 이상하게 나왔다는 댓글도 있어요.

### Q. Codex에서도 쓸 수 있나요?

네. 손으로 넣을 때는 스킬 폴더를 `.agents/skills/pixelcore/`에 복사하면 된다고 공식 문서에 나와요.

### Q. 녹화가 너무 오래 걸려요.

`selftest`에 software 경고가 뜨면 그래픽 카드 없이 돌고 있는 거예요. 크기를 `16:9-tiny`로 줄이고, `record`에 `--dry-estimate`를 붙여서 걸릴 시간부터 확인해 보세요.

### Q. 만든 게임을 다른 사람에게 보낼 수 있나요?

네. `build-single`로 HTML 파일 하나로 묶을 수 있어요.

## 출처

- pixelcore 저장소: [https://github.com/xikhar/pixelcore](https://github.com/xikhar/pixelcore)
- 0.4.0 배포 글: [https://github.com/xikhar/pixelcore/releases/tag/v0.4.0](https://github.com/xikhar/pixelcore/releases/tag/v0.4.0)
- 변경 기록: [https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md](https://github.com/xikhar/pixelcore/blob/main/CHANGELOG.md)
- 윈도우 오류 제보: [https://github.com/xikhar/pixelcore/issues/3](https://github.com/xikhar/pixelcore/issues/3)
- 안드로이드 폰 수정 제안: [https://github.com/xikhar/pixelcore/pull/9](https://github.com/xikhar/pixelcore/pull/9)
- 결과가 마음에 안 든다는 글: [https://github.com/xikhar/pixelcore/issues/7](https://github.com/xikhar/pixelcore/issues/7)

&nbsp;
