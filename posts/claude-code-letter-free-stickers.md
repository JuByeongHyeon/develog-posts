# 클로드 코드 스티커 받는법, 클로드 코드에 /letter 치면 스티커 4장이 공짜, 1/3까지

> 디벨로그에서 쓴 글 · 2026-12-22
>
> https://develog.develrocket.com/@wnqudgus1234/claude-code-letter-free-stickers

크리스마스에 클로드가 주는 무료 선물이에요. 유료 구독자라면 클로드 코드에 /letter를 쳐서 스티커 4장을 신청할 수 있고, 재고가 남아 있으면 1월 3일까지예요.

다른 AI 서비스의 혜택은 여기에 모았어요: [힉스필드 크리스마스 할인과 AI 혜택 모음](https://develog.develrocket.com/@wnqudgus1234/ai-christmas-deals-2026)

## 클로드 코드(Claude Code) 무료 스티커란?

클로드 코드(Claude Code) 무료 스티커는 앤트로픽이 연말 홀리데이 프로모션으로 Pro·Max·Ultra·Team 구독자(체험판 포함)에게 4장 세트를 무료로 보내 주는 한정 이벤트예요. 터미널에서 슬래시 명령어 하나만 치면 감사 편지가 열리고, 바로 배송 신청 화면으로 이어져요. 2026년 12월 22일 한국어 스레드에 신청 제보가 올라왔고, 공식 지원 문서 기준으로 재고가 소진되거나 2027년 1월 3일이 지나면 마감돼요.

> **바로 하는 법 (수령 화면까지 1분 미만, 유료 플랜 필요)**
>
> 1. 터미널에서 Claude Code를 최신 버전으로 올린 뒤 /letter를 입력해요.
> 2. 연말 감사 편지가 나오면 Enter로 편지를 넘기고 s 키를 눌러 브라우저 수령 화면을 열어요.
> 3. 화면에서 Claim your stickers 버튼을 눌러 외부 배송사 Brilliant 주문 페이지로 넘어가요.
> 4. 영문 도로명주소와 본인의 개인통관고유부호를 정확히 입력해 무료 신청을 끝내요. 번호를 모르면 먼저 조회하고 오세요.

클로드 코드 무료 스티커를 받으려면 터미널에서 `/letter`를 입력해 브라우저 수령 링크를 열고, 해외 배송에 필요한 영문 주소와 개인통관고유부호(해외 물품이 한국 세관을 통과할 때 주민등록번호 대신 쓰는 번호)를 입력하면 돼요. 저는 macOS 환경에서 편지 애니메이션부터 신청 완료 화면까지 테스트해봤습니다. 다만 그때 개인통관고유부호를 몰라 아무 숫자나 넣었는데도 완료 화면이 떴어요. 완료 화면이 떴다고 번호가 맞다는 뜻은 아니니 꼭 본인 번호를 넣으세요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797893867815-6hgxpl/claude-code-letter-free-stickers-1.gif)

&nbsp;

2026년 12월 22일 기준 내용이에요. 프로모션 세부 약관과 배송 정책은 공식 지원 문서 기준으로 정리했고, 같은 기간 함께 열리는 사용량 2배 혜택은 글 뒤쪽에 모았어요.


| 항목       | 공식 지원 문서·수령 화면 기준 (2026년 12월 22일 확인)  |
| -------- | ------------------------------------- |
| 대상 플랜    | Pro, Max, Ultra, Team (체험판·신규 구독자 포함) |
| 제공 구성    | 무료 스티커 4장 세트 (팩마다 디자인 다름)             |
| 신청 마감    | 2027년 1월 3일까지 (재고 소진 시 조기 마감)         |
| 제한 조건    | 1인 1팩, 만 18세 이상                       |
| 배송 대행    | 외부 회사 Brilliant (배송 가능 지역 한정)         |
| 한국 필수 준비 | 개인통관고유부호(P로 시작하는 13자리)와 영문 주소         |



| 준비물         | 제가 쓴 것                      |
| ----------- | --------------------------- |
| Claude Code | v2.1.354 (macOS 터미널)        |
| 계정 플랜       | Claude Ultra                |
| 통관 번호       | 번호를 몰라 임의 숫자 입력 (따라 하지 마세요) |


## 1. Claude Code에서 /letter 편지를 열려면?

Claude Code를 터미널에서 켠 뒤 입력창(프롬프트)에 `/letter`를 입력하면 연말 감사 편지 화면이 바로 열려요.

```text
/letter

```

명령을 치면 검은 화면 가운데 주황색 편지 봉투가 열리면서 사용자 이름이 들어간 감사 메시지가 한 글자씩 찍혀요. 만약 `/letter`가 알 수 없는 명령어로 나오면 구버전일 수 있으니, 터미널에서 최신 버전으로 올린 뒤 다시 실행해요.

```bash
claude update

```

Node.js 설치 도구인 npm으로 깔았던 환경이라면 아래 명령으로 최신 버전을 덮어쓸 수 있어요.

```bash
npm install -g @anthropic-ai/claude-code@latest

```

## 2. Claude Code에서 무료 스티커 4장 수령 화면을 열려면?

Claude Code 편지 문구가 나오면 안내에 따라 `Enter`로 편지를 넘긴 뒤 `s` 키를 누르면 브라우저에 무료 스티커 4장 수령 페이지가 열려요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797894097246-254r1f/letter-press-s-claude.png)

&nbsp;

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797893867834-cq6oa9/claude-code-letter-free-stickers-2.png)

&nbsp;

화면 왼쪽에 픽셀 캐릭터 4종이 보이고, 오른쪽에 `You've got stickers.` 안내와 `A set of four, on us. Packs vary, while supplies last.` 문구가 떠요. 여기서 주황색 **Claim your stickers** 버튼을 누르면 주문과 배송을 맡은 외부 회사 Brilliant 페이지로 넘어가요.

## 3. 클로드 코드 무료 스티커를 한국으로 받을 때 개인통관고유부호는 어떻게 준비하나요?

클로드 코드 무료 스티커를 한국으로 받으려면 관세청 [개인통관고유부호 발급·조회 페이지](https://unipass.customs.go.kr/csp/persIndex.do)에서 본인 인증을 거쳐 **개인통관고유부호**를 미리 조회하거나 발급받아 두면 돼요.

한국 배송지를 넣으면 통관에 쓸 번호를 묻는 칸이 나와요. 여기에 개인통관고유부호(P로 시작하는 13자리)를 넣으면 돼요. 저는 번호를 몰라 아무 숫자나 넣었는데 오류 없이 넘어갔어요. 신청 화면이 틀린 번호를 걸러 주지 않으니, 배송이나 통관에서 막히지 않으려면 제출 전에 번호를 다시 확인하세요. 입력을 마치면 아래와 같이 완료 화면이 뜨고, 새해에 배송된다는 안내(`We've got your address, and your stickers will reach you in the new year.`)를 확인할 수 있어요. 세부 주소와 연락처 입력 형식은 Brilliant 주문 페이지 안내를 따르면 돼요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797893867837-jid3t7/claude-code-letter-free-stickers-3.png)

&nbsp;

## 클로드 코드 무료 스티커 신청 전에 알아 둘 점은?

클로드 코드 무료 스티커는 재고가 떨어지면 2027년 1월 3일 전이라도 마감되고, 만 18세 이상 1인 1팩 제한과 외부 회사 Brilliant 약관이 적용돼요.

- 2027년 1월 3일이 지나지 않았더라도 준비된 재고가 떨어지거나 앤트로픽 사정에 따라 언제든 조기 종료될 수 있어요.
- 주문과 배송은 앤트로픽이 아니라 외부 회사 Brilliant가 처리하며, 주소를 넣을 때 Brilliant 사이트 약관이 적용돼요.
- 1인당 1팩만 신청할 수 있고 만 18세 이상이 대상이에요. 직장인이라면 소속 회사의 선물 수령 규정도 함께 확인해야 해요.

## 클로드(Claude) 홀리데이 프로모션에서 함께 챙길 혜택은?

같은 기간 대상 유료 플랜은 사용량 2배도 자동으로 적용되고, 한국 시간 2027년 1월 4일 오전 9시에 끝나요. 함께 주던 무료 초기화 1회는 12월 25일에 끝났어요. 자세한 조건은 [이 글](https://develog.develrocket.com/@wnqudgus1234/claude-opus-sonnet-56)에 정리했어요.

## 해 보니

2026년 12월 22일 macOS 터미널의 최신 버전 Claude Code에서 `/letter`를 쳤을 때 봉투가 열리고 편지가 찍히는 연출이 깔끔했고, 수령 화면까지 넘어가는 데 1분도 걸리지 않았어요. 아쉬운 건 한국 배송지 입력 단계였어요. 개인통관고유부호를 몰라 아무 숫자나 넣었는데도 신청 완료 화면이 떴고, 이대로 스티커가 도착할지는 아직 몰라요. 선착순 재고 소진 시 조기 종료되니 대상 플랜을 쓰고 있다면 개인통관고유부호를 먼저 확인한 뒤 바로 신청해 두는 편이 좋아요.

## 자주 묻는 질문

### Q. 무료 요금제나 한국에서 새로 결제한 Claude Pro 구독자도 무료 스티커를 받을 수 있나요?

무료 요금제는 대상이 아니지만, 체험판이나 신규 구독자를 포함한 Claude Pro·Max·Ultra·Team 구독자는 받을 수 있어요. 공식 문서에 Brilliant 배송 가능 지역 한정으로 적혀 있고, 2026년 12월 22일 기준 한국 주소로 신청 완료 화면까지 뜨는 것을 확인해보았습니다. 실제로 도착하는지는 아직 확인하지 못했어요.

### Q. Enterprise 플랜인데 /letter 스티커도 무료로 나오나요?

공식 문서에서 사용량 2배 프로모션 대상에는 시트 기반 Enterprise가 들어가지만, 홀리데이 스티커 대상 문구에는 Pro, Max, Ultra, Team만 적혀 있어요. Enterprise 계정은 터미널에서 `/letter`가 열리는지 직접 확인해 보셔야 해요.

### Q. Claude Code에서 /letter를 쳤는데 명령이 안 먹혀요.

구버전 Claude Code를 쓰고 있을 가능성이 커요. 터미널에서 `claude update`로 최신 버전으로 올린 뒤 Claude Code를 껐다가 다시 켜서 입력해 보세요.

## 출처

- 앤트로픽 공식 홀리데이 프로모션·스티커 안내: [Holiday 2026 usage promotion](https://support.claude.com/en/articles/19096155-holiday-2026-usage-promotion)
- 관세청 개인통관고유부호 발급·조회: [관세청 UNI-PASS](https://unipass.customs.go.kr/csp/persIndex.do)
- 한국어 제보 글(Threads): [Threads /letter 무료 스티커 안내](https://www.threads.com/@alleveryall/post/DhOedlPGTmw)

&nbsp;
