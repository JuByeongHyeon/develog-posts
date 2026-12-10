# 나노바나나3 사용법, 무료로 누끼 따 보니 픽셀 55%만 그대로였어요

> 디벨로그에서 쓴 글 · 2026-12-09
>
> https://develog.develrocket.com/@wnqudgus1234/nano-banana-3-gemini

> **요약**
>
> - 나노바나나3(Nano Banana 3)는 구글이 2026년 12월 8일(미국 시간) 낸 이미지 생성 / 편집 모델이에요.
> - 제미나이(Gemini) 앱 채팅창에 "배경 지워서 투명 PNG로 줘", "레이어로 나눠줘"라고 말하면 돼요. 업그레이드하지 않은 무료 계정으로 해 봤어요(12월 9일 기준).
> - "한 픽셀도 바꾸지 마"라고 해도 캐릭터 픽셀은 55%만 원본과 거의 같았어요. 오려 낸 게 아니라 다시 그린 쪽이에요.

나노바나나3로 누끼를 따려면 제미나이 앱에서 그림을 만든 뒤 "배경을 지워서 투명 배경 PNG로 줘"라고 말하면 돼요. 아래 오른쪽이 그렇게 받은 파일이에요. 회색 격자가 보이는 곳이 투명한 부분이에요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796768733560-31nv1z/fig-cutout.png)

## 1. 어떻게 시키나요?

제미나이(gemini.google.com) 채팅창에 말로 시키면 돼요. 기본 "자동 모드" 그대로 썼어요. PC 웹 왼쪽 메뉴의 "이미지"를 누르면 입력창이 "이미지를 설명하세요"로 바뀌는데, 이걸 누르지 않아도 그림이 나왔어요. 구글이 차례로 배포 중이라 계정마다 화면이 다를 수 있어요.

이번에 넣은 문장은 세 개예요.

**① 그림 만들기**

```
이미지 만들어줘: 일본 TV 애니메이션 셀화 그림체의 오리지널 캐릭터. 분홍 트레이닝복을 입은 소심한 고등학생 여자아이가 일렉 기타를 꼭 안고 방 안 벽장 앞에 앉아 있음. 방에는 책상, 앰프, 창문 빛. 16:9
```

**② 누끼(투명 배경)**

```
방금 그림에서 캐릭터와 기타만 남기고 배경을 지워서 투명 배경 PNG로 줘. 캐릭터는 한 픽셀도 바꾸지 마.
```

**③ 레이어 분리**

```
첫 번째 방 그림을 레이어로 나눠줘. 배경(방), 캐릭터, 기타, 앰프를 각각 따로 투명 PNG로. 캐릭터에 가려진 벽장 부분은 채워서.
```

세 번 모두 한 번에 됐고, 다시 시킨 건 없어요. 한 번에 1분 안팎 걸렸고, 레이어 분리가 조금 더 오래 걸렸어요.

유명 애니 작품과 캐릭터 이름도 넣어 봤는데, 거절 없이 바로 그려졌어요. 다만 원작 캐릭터를 그린 그림은 저작권 문제가 생길 수 있어서 이 글에는 싣지 않았어요. 글에 실은 그림은 모두 오리지널 캐릭터예요.

## 2. 누끼는 진짜 투명하게 나오나요?

네. 내려받은 파일이 투명도가 들어 있는 PNG였어요. 그림 면적의 87%가 완전히 투명했고, 캐릭터와 기타만 남았어요.

다만 "한 픽셀도 바꾸지 마"는 그대로 지켜지지 않았어요. 원본과 겹쳐 비교해 보니 캐릭터 부분에서 색이 거의 같은 픽셀은 절반 조금 넘는 정도(55%)였어요. 눈으로는 차이를 못 느끼지만, 원본을 오려 낸 게 아니라 비슷하게 다시 그린 쪽에 가까워요.

오른쪽 아래의 작은 반짝이 표시는 제미나이가 넣는 표시예요. 투명 PNG에도 그대로 남아 있었어요.

## 3. 레이어 분리도 되나요?

됐어요. "레이어로 나눠줘"라고 하니 그림 4장이 따로 나왔어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796768733566-b8thkm/fig-layers.png)

- **방:** 캐릭터에 가려졌던 벽장 아랫부분과 다다미가 새로 채워져 있었어요.
- **캐릭터:** 기타가 빠진 자리에 팔짱 낀 팔이 새로 그려졌어요.
- **기타, 앰프:** 배경이 투명한 PNG로 나왔어요.
- 4장 모두 원본과 같은 크기(1344 x 756)로 나와서, 포토샵 같은 프로그램에서 겹쳐 쓰기 편해요.

구글 공식 안내에서 레이어 분리는 Flow와 API 기능으로 소개돼 있고, 제미나이 앱 안내 글에는 나오지 않아요. 그런데 앱에서 말로 시키니 이렇게 나눠 줬어요. 공식 레이어 기능(그림 한 장을 3~6장으로 나눔)과 같은 방식인지는 확인하지 못했어요.

## 4. 나노바나나3에서 새로 된 건 뭔가요?

구글 발표를 정리하면, 한 번에 완성본을 뽑는 것보다 골라서 고쳐 가는 쪽에 힘을 줬어요.

<table><colgroup><col width="155"><col><col></colgroup><tr><th width="155"><p>기능</p></th><th><p>내용</p></th><th><p>제미나이 앱</p></th></tr><tr><td><p>물체 골라 고치기</p></td><td><p>손가락으로 누르기, 낙서하듯 칠하기, 말로 지정하기 =&gt; 그 부분만 고침</p></td><td><p>된다고 안내됨</p></td></tr><tr><td><p>투명 배경</p></td><td><p>배경을 뺀 투명 PNG로 바로 내보냄</p></td><td><p>됨 (직접 해 봄)</p></td></tr><tr><td><p>레이어 분리</p></td><td><p>그림 한 장을 3~6장으로 나누고, 가려진 뒤쪽도 채움</p></td><td><p>안내엔 없음, 말로 시키니 됨</p></td></tr><tr><td><p>색 / 글꼴 지정</p></td><td><p>HEX 색 코드, 글꼴 이름을 적으면 그대로 맞춤</p></td><td><p>된다고 안내됨</p></td></tr><tr><td><p>SVG 내보내기</p></td><td><p>레이어가 나뉜 SVG 파일, 그림 속 글자를 바로 고침</p></td><td><p>안 됨 (API, Flow)</p></td></tr><tr><td><p>4K / 8K</p></td><td><p>1K / 2K로 만든 뒤 4K / 8K로 키움</p></td><td><p>앱 안내엔 없음</p></td></tr><tr><td><p>글자 번역</p></td><td><p>그림 속 글자만 다른 언어로 바꾸고 배치는 그대로</p></td><td><p>안 해 봄</p></td></tr></table>

제미나이 앱 안내 글에는 이런 것도 있어요. 한 번에 4장까지(Pro, Ultra는 10장) 만들 수 있고, 나만의 스타일(custom styles)을 만들어 그림에 입힐 수 있어요. 만든 그림에는 눈에 안 보이는 SynthID 워터마크와 C2PA 정보가 들어가요.

지시한 부분만 정확히 고쳤는지 보는 점수(Precise Edit Score)는 나노바나나3 0.824, 오픈AI Sunburst 0.794, 나노바나나 2.1 0.701이었어요. 구글 딥마인드 페이지의 그래프를 직접 읽어 보니, 투명 배경 점수는 0.930으로 2.1(0.429)의 두 배가 넘고 Sunburst(0.922)와 비슷했어요. 글로 그림을 새로 만드는 평가라 제 누끼(있는 그림에서 배경 지우기)와 같은 시험은 아니에요. 그래도 투명 PNG는 한 번에 나왔고, 대신 원본 픽셀은 55%만 그대로였어요.

## 5. 무료로 쓸 수 있나요? API는 얼마인가요?

제미나이 앱은 18세 이상이면 무료 계정도 쓸 수 있어요. 무료 계정이 하루에 몇 장까지 되는지는 구글이 숫자로 밝히지 않았고, 요금제마다 한도가 다르다고만 밝혔어요.

직접 써 보니 무료 계정은 한도가 있었어요. 오전에 그림 만들기와 고치기를 여러 번 한 뒤, 입력창 위에 "한도에 도달함 · 오후 HH:MM에 초기화됩니다"가 뜨고 더 만들어지지 않았어요(12월 9일). 풀리는 시각이 자정이 아니라 따로 적혀 나왔어요.

어디서 쓸 수 있는지는 구글이 이렇게 밝혔어요(12월 9일 기준).

<table><colgroup><col width="150"><col></colgroup><tr><th width="150"><p>누가</p></th><th><p>어디서</p></th></tr><tr><td><p>누구나</p></td><td><p>제미나이 앱, 구글 검색(AI 모드), 제미나이 노트북. 제미나이 앱은 18세 이상</p></td></tr><tr><td><p>AI Pro / Ultra 구독자</p></td><td><p>위에 더해 구글 Docs / Slides / Drive, Google Pics 앱</p></td></tr><tr><td><p>디자이너</p></td><td><p>Flow(Pro / Ultra는 추가 도구), 어도비, Comfy, Figma Weave</p></td></tr><tr><td><p>개발자</p></td><td><p>Gemini API 유료 등급, Google AI Studio(유료 API 키 또는 Pro / Ultra 구독), Antigravity</p></td></tr><tr><td><p>기업</p></td><td><p>Gemini for business, 일부 Google Workspace 기업 요금제, Google Ads</p></td></tr></table>

개발자용 Gemini API는 무료 구간이 없어요. 한 장 가격은 아래와 같고, 나노바나나 2.1과 같은 값이에요(12월 9일 기준).

<table><colgroup><col width="108"><col></colgroup><tr><th width="108"><p>해상도</p></th><th><p>한 장 가격</p></th></tr><tr><td><p>1K</p></td><td><p>0.0336달러</p></td></tr><tr><td><p>2K</p></td><td><p>0.0504달러</p></td></tr><tr><td><p>4K</p></td><td><p>0.113달러</p></td></tr><tr><td><p>8K</p></td><td><p>0.3402달러</p></td></tr></table>

모아서 천천히 처리하는 Batch로 보내면 절반이에요. 모델 ID는 `gemini-nano-banana-3`이에요.

## 6. 이번에 안 해 본 것

- SVG 내보내기는 API와 Flow 기능이라서, 4K / 8K 키우기는 앱 안내에 없어서 해 보지 않았어요.
- 그림 위 "수정" 버튼으로 물체를 손가락으로 골라 고치는 건 해 보지 않았어요. 이번에는 모두 채팅창에 말로 시켰어요.
- 앱 화면에는 어떤 모델이 그렸는지 표시가 없었어요. 구글은 18세 이상 모든 제미나이 사용자에게 나노바나나3를 배포한다고 밝혔어요.

## 자주 묻는 질문

### Q. 나노바나나3는 언제 나왔나요?

2026년 12월 8일(미국 시간)이에요. 한국 시간으로는 12월 9일 새벽이에요.

### Q. 제미나이에서 모델을 따로 골라야 하나요?

이번에는 고르지 않았어요. 기본 "자동 모드"에서 "이미지 만들어줘"라고 하니 바로 그림이 나왔어요.

### Q. 누끼 결과를 그대로 써도 되나요?

오른쪽 아래에 반짝이 표시가 남고, 원본과 픽셀이 조금씩 달라요. 원본 그대로가 꼭 필요한 작업이면 확인하고 쓰세요.

### Q. 유명 애니 캐릭터도 그려 주나요?

작품과 캐릭터 이름만 넣어도 거절 없이 그려졌어요. 다만 원작 캐릭터 그림을 블로그나 상품에 쓰면 저작권 문제가 생길 수 있어요.

### Q. 제미나이 앱에서 SVG로 받을 수 있나요?

아니요. 구글 안내에 따르면 SVG는 Gemini API와 Flow에서만 돼요.

## 출처

- 구글 블로그, 나노바나나3 발표: [https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)
- 구글 블로그, 제미나이 앱의 나노바나나3: [https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
- 구글 딥마인드 모델 페이지: [https://deepmind.google/models/nano-banana/nano-banana-3/](https://deepmind.google/models/nano-banana/nano-banana-3/)
- 구글 클라우드 블로그: [https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3)
- Gemini API 이미지 생성 문서: [https://aistudio.google.com/docs/image-generation](https://aistudio.google.com/docs/image-generation)
- Gemini API 가격: [https://aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- nano-banana-parallax 사용법, $1.24로 패럴랙스 사이트 만들기: [https://develog.develrocket.com/@wnqudgus1234/nano-banana-parallax-guide](https://develog.develrocket.com/@wnqudgus1234/nano-banana-parallax-guide)

&nbsp;
