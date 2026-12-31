# 챗GPT 스카이다이브 무료 대안 Opensky 사용법, 윈도우에서도 말로 PC 조작

> 디벨로그에서 쓴 글 · 2026-12-17
>
> https://develog.develrocket.com/@wnqudgus1234/opensky-skydive-free

챗GPT 스카이다이브(Skydive)는 12월 18일부터 윈도우에서도 되지만, 계속 쓰려면 유료 Pro 요금제가 필요하고 Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간만 무료입니다. 무료 대안 Opensky는 윈도우, 맥, 리눅스에서 말이나 글로 시키면 AI가 화면을 보고 대신 클릭하는 오픈소스 앱입니다. 차이와 설치, 한국어 사용법, 주의할 점을 담았습니다.

**12월 28일 추가: Opensky의 기본 설정이 바뀌었습니다.** 0.9.1부터는 결제, 전송, 삭제처럼 중요한 일 앞에서만 먼저 묻고, 그 밖의 클릭과 글자 입력은 묻지 않고 합니다. 매번 확인하려면 설정 => 먼저 확인할 작업에서 "모든 클릭과 키 입력"을 고르세요. 버튼 이름, 업데이트 방법, 요금도 0.9.19의 한국어 안내와 앱 번역 파일을 보고 고쳤습니다. 0.9.19는 직접 켜 보지 않았고, 글 속 화면은 0.8.0이라 지금과 다릅니다.

12월 19일 추가: 스카이다이브가 12월 18일부터 윈도우 ChatGPT 앱에서도 되고, Plus 요금제도 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료로 써 볼 수 있게 돼 스카이다이브 쪽 설명을 OpenAI 도움말 기준으로 고쳤습니다.

12월 17일 추가: 리눅스에서 Opensky 0.8.0을 직접 켜 보고, 메뉴 이름과 작업 승인 설명을 실제 화면에 맞게 고쳤습니다. 직접 찍은 화면 6장도 넣었습니다.

> **요약**
> 스카이다이브는 12월 14일 나온 ChatGPT 데스크톱 앱 기능입니다. 맥에 이어 12월 18일부터 윈도우에서도 됩니다. ChatGPT Pro나 Business Premium이 있어야 하고, Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간만 무료입니다.
> Opensky는 OpenAI와 관계없는 개인 개발자의 무료 오픈소스 앱입니다. 스카이다이브 발표 당일 GitHub에 올라왔고, 윈도우에서도 됩니다.
> 설치한 뒤 Ctrl + Space로 입력창을 열고 말하거나 쓰면 됩니다.
> 연결할 AI는 ChatGPT, 제미나이 등에서 고릅니다. 인터넷 없이 PC에서 돌리는 무료 AI(Ollama)도 됩니다.
> "계산기 열어 줘" 같은 정해진 짧은 한국어 명령은 입력창에 쓰면 AI 없이 바로 실행됩니다.
> 화면을 보고 키보드와 마우스를 움직이는 권한을 줘야 하니, 회사 PC라면 사내 보안 규정부터 확인하세요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797480350710-jfc600/1-banner.png)

&nbsp;

## 스카이다이브가 뭔가요

OpenAI가 12월 14일(한국 시간 15일 새벽) 공개한 ChatGPT 데스크톱 앱 기능입니다. 말이나 글로 시키면 ChatGPT가 화면을 실시간으로 보면서 직접 클릭하고 입력합니다. 여러 앱을 오가며 일하기도 합니다.

OpenAI는 ChatGPT가 예전에 PC를 대신 다루던 방식보다 10배 넘게 빠르다고 소개했습니다. 작업 중에 마우스를 움직이면 바로 사람이 조작을 넘겨받습니다. 멈추려면 Esc를 두 번 누릅니다.


| 항목    | 내용                                                                                                                        |
| ----- | ------------------------------------------------------------------------------------------------------------------------- |
| 앱     | ChatGPT 맥(macOS 26 이상), 윈도우(12월 18일부터) 데스크톱 앱                                                                             |
| 요금제   | ChatGPT Pro(유럽 경제 지역, 영국, 스위스 제외) 또는 Business Premium. Plus와 Business Standard 좌석은 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료(프로모션) |
| 윈도우   | 12월 18일부터 됨                                                                                                               |
| 사용 시간 | 기존 ChatGPT / Codex 사용 한도에서 빠짐. 한도를 모두 쓰면 Pro 100 기준 한 주 약 5시간                                                             |


그래서 Pro나 Business Premium 요금제가 없으면 Plus 프로모션으로 일주일에 1시간만 써 볼 수 있고, 프로모션은 2027년 1월 2일 오전 10시(미국 태평양 시간, 한국 시간 1월 3일 새벽 3시)에 끝납니다.

스카이다이브를 켜는 곳, Plus 무료 조건, 한국에서 되는 요금제, 요금제별 사용 시간은 앞서 쓴 글 [챗GPT Skydive 사용법, 말하면 맥을 10배 빨리 조작한다](https://develog.develrocket.com/@wnqudgus1234/chatgpt-skydive-mac)에 정리해 두었습니다.

## Opensky는 뭐가 다른가요

Opensky는 개발자 Saad Kamal이 GitHub에 공개한 오픈소스 앱입니다. 스카이다이브 발표 당일(미국 시간 12월 14일) 올라왔고, 이틀 남짓 만에 GitHub 별(관심 표시) 3,200개를 넘겼습니다(12월 17일 기준). OpenAI와는 관계없는 독립 프로젝트이고, 항공기 추적 서비스 OpenSky Network와도 다른 앱입니다.


|         | 스카이다이브                                                    | Opensky                    |
| ------- | --------------------------------------------------------- | -------------------------- |
| 운영체제    | 맥(macOS 26 이상), 윈도우(12월 18일부터)                            | 윈도우, 맥(Apple Silicon), 리눅스 |
| 비용      | Pro 또는 Business Premium 요금제 필요(Plus는 1월 2일까지 일주일에 1시간 무료) | 앱은 무료(오픈소스)                |
| 연결하는 AI | ChatGPT                                                   | ChatGPT, 제미나이 등에서 고름       |
| 인터넷 없이  | 클라우드에서 처리(화면 영상과 음성을 OpenAI로 실시간 전송)                      | 가능(AI를 PC에 내려받아 쓸 때)       |


앱은 무료입니다. 다만 연결하는 AI에 따라 돈이 들 수 있습니다. ChatGPT는 쓰던 요금제 사용량 안에서 쓰고, 제미나이나 OpenRouter는 쓴 만큼 냅니다.

## 말로 쇼핑하는 데모

Opensky 소개 맨 앞에 나오는 영상입니다. 개발자가 말로 호주 전자제품 쇼핑몰 JB Hi-Fi에서 분홍색 인스탁스 미니 13(즉석카메라)을 찾아 리뷰를 열고, 장바구니에 담아 달라고 시켰습니다. 결제 직전에서 멈췄습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797480350844-vfmnz5/2-demo.gif)

&nbsp;

그림: 33초 데모 영상 중 리뷰를 묻는 부분입니다. 화면 속 상표와 상품은 각 회사 것이며, 이 글과 관계없습니다.

리눅스에서 ChatGPT를 연결해 돌렸고, 실제로는 73초가 걸렸다고 합니다. 영상은 기다리는 시간을 줄이고 합성 음성과 음악을 넣어 33초로 편집했습니다. 중간에 "리뷰 좀 보여 줄래?"라고 묻자, 분홍색 카메라 페이지에서 찾은 리뷰가 흰색 모델 것이라고 짚어 주는 장면도 나옵니다.

## Opensky 설치하고 처음 켜기

GitHub의 다운로드 페이지(Releases)에서 받습니다. 12월 28일 기준 최신은 0.9.19입니다. 맥과 윈도우 설치 파일은 서명돼 있고, 맥은 애플 공증도 받았습니다.


| 운영체제             | 받을 파일                                                                            |
| ---------------- | -------------------------------------------------------------------------------- |
| 윈도우              | Opensky-0.9.19-win-x64-Setup.exe(설치 파일). 설치 없이 쓰려면 ZIP을 받아 폴더째 풀고 Opensky.exe 실행 |
| 맥(Apple Silicon) | DMG 또는 ZIP                                                                       |
| 리눅스              | AppImage 또는 tar.gz                                                               |


설치 파일은 GitHub 다운로드 페이지에서만 받으세요. 다른 사이트에 올라온 파일은 받지 마세요.

윈도우, 맥, 리눅스 언어가 한국어면 Opensky 메뉴도 한국어로 나옵니다. 괄호 안은 영어 화면 이름입니다. 처음 켜면 이 순서로 하면 됩니다.

1. 계정 없이 시험하려면 **나중에 결정**(Decide later)을 골라 설정을 마치고, 명령 막대에 `label 안녕하세요`를 입력한 뒤 Enter를 누릅니다. 화면에 "안녕하세요" 글자가 잠깐 뜨면 제대로 설치된 것입니다.
2. **설정 => 사용할 AI**(Settings => Your AI)에서 연결할 AI를 고릅니다. ChatGPT 요금제가 있으면 **ChatGPT 사용**, 계정 없이 무료로 쓰려면 **이 PC에서만 사용**(맥은 이 Mac에서만 사용)을 고릅니다. 종류는 아래 "어떤 AI를 연결하나요"에 있습니다.
3. **설정 => 접근 권한**(Settings => Access)에서 꺼진 항목을 켭니다. 맥은 시스템 설정 => 개인정보 보호 및 보안에서 손쉬운 사용과 화면 및 시스템 오디오 녹음을 허용합니다. 윈도우에서는 켤 때 관리자 권한을 묻는 창에서 "예"를 누른 프로그램은 조작하지 못합니다. 리눅스(X11)는 xdotool이 필요합니다.
4. 말로 시키려면 **마이크 켜기**(Turn on microphone)를 누릅니다. 글로만 써도 됩니다.
5. 그다음부터는 Ctrl + Space를 누르면 명령 막대(화면에 뜨는 입력창)가 열립니다. 맥에서 Ctrl + Space를 한영 전환으로 쓰고 있다면 설정의 **단축키**(Shortcut)에서 바꿉니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339690-xa9hgw/6-welcome-ko.png)

&nbsp;

그림: 리눅스(우분투)에서 Opensky 0.8.0을 직접 켠 첫 화면입니다. 언어를 한국어로 둔 PC라 메뉴가 한국어로 나옵니다. 아래쪽에 "일단 건너뛰기"가 있습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339744-7qulzl/7-permissions-linux.png)

&nbsp;

그림: 같은 PC의 권한 탭입니다. 데스크톱 제어와 화면 캡처가 "준비됨"이고, 맨 아래에 "텍스트만 사용"과 "듣기 시작"이 있습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797480350815-pkmdjw/3-permissions.png)

&nbsp;

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797480350817-dl2o7x/4-command.png)

&nbsp;

## Opensky 한국어로 쓰기

**설정 => 음성 => 언어**(Settings => Voice => Language)에서 Automatic이나 Korean · 한국어를 고릅니다. "아래로 스크롤해 줘", "위로 스크롤", "계산기 열어 줘", "브라우저 열어 줘"는 명령 막대에 쓰면 AI 없이 바로 실행됩니다. AI 요금도 들지 않습니다. 문장은 그대로 써야 합니다. "계산기 좀 열어 줘"처럼 조금만 달라도 AI에게 넘어갑니다. 스크롤은 마우스 포인터가 올라가 있는 창에서 됩니다. 말로 할 때도 바로 실행하려면 PC에서 도는 음성 인식(Whisper)을 켜야 합니다. 복잡한 요청과 음성은 연결한 AI가 한국어를 얼마나 잘하는지에 달렸습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339739-oyo0vj/8-calc.png)

&nbsp;

그림: 직접 해 본 화면입니다. AI를 연결하지 않았는데도 "계산기 열어 줘"를 쓰고 Enter를 누르자 3초 안에 계산기가 열렸습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797480350852-0f2y75/5-connect.png)

&nbsp;

## 어떤 AI를 연결하나요


| 연결                                                          | 특징                                                            |
| ----------------------------------------------------------- | ------------------------------------------------------------- |
| ChatGPT 계정 로그인                                              | 쓰고 있는 ChatGPT 요금제 사용량 안에서 씀(OpenAI 코딩 도구 Codex와 같은 한도)        |
| 제미나이 라이브(구글 AI 스튜디오 키)                                      | 말소리와 화면을 실시간으로 보냄. 쓴 만큼 요금                                    |
| OpenRouter 같은 유료 AI 서비스                                     | 그 서비스에서 받은 API 키(이용 코드)를 넣고 쓴 만큼 요금                           |
| Ollama(AI를 PC에 내려받아 쓰는 무료 프로그램) + Whisper(말을 글자로 바꾸는 음성 인식) | PC 안에서만 처리(Ollama 클라우드 기능을 끈 경우). 사용료 없음. 따로 설치하고 모델을 내려받아야 함 |


맥과 윈도우에서는 이제 Ollama를 따로 깔지 않아도 됩니다. **이 PC에서만 사용**(맥은 이 Mac에서만 사용)을 고르면 1.9GB를 한 번 내려받아 무료로 쓰고, 데이터가 밖으로 나가지 않는다고 개발자는 안내합니다. 리눅스는 지금도 Ollama 같은 서버를 직접 켜야 합니다.

개발자가 계산한 예상 요금도 있습니다. 한 시간에 6초짜리 음성 명령 30개를 쓴다고 가정한 값입니다(12월 28일에 확인한 값, 미국 달러).


| 연결                                 | 1시간 예상 요금 |
| ---------------------------------- | --------- |
| OpenAI GPT-Realtime-2.1 mini       | $0.22     |
| OpenRouter Gemini 4 Neon           | $0.55     |
| 제미나이 라이브(한 시간 중 10분만 화면과 소리를 보낼 때) | $1.03     |
| 제미나이 라이브(한 시간 내내 보낼 때)             | $5.09     |


## 쓰기 전에 알아둘 것

Opensky는 화면을 보고 키보드와 마우스를 대신 움직이는 앱입니다. 그래서 화면과 조작 권한을 줘야 하고, 말로 쓰면 마이크 권한도 필요합니다.

기본 설정은 **중요할 때만**(Only when it matters) 먼저 묻는 것입니다. 결제, 주문, 전송, 게시, 공유, 삭제, 이동, 녹화, 명령 실행, 설치, 약관 동의 앞에서 묻고, **그 밖의 클릭과 글자 입력은 묻지 않고 합니다.** 개발자도 이 확인이 놓치는 것이 있을 수 있다고 적었습니다. 처음 쓰거나 개인 정보가 있는 화면이라면 **설정 => 먼저 확인할 작업**(Ask before)을 "모든 클릭과 키 입력"으로 바꾸세요. "안 함"으로 두면 거의 묻지 않습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339705-u14lok/9-approval.png)

&nbsp;

그림: 0.8.0의 작업 승인 화면입니다. 지금은 "먼저 확인할 작업"으로 이름이 바뀌었고 "클릭만 확인"은 없어졌습니다.

AI가 요청을 잘못 알아듣거나, 웹페이지에 숨은 악성 지시를 따를 수도 있습니다. 처음에는 개인 정보가 없는 계정이나 시험용 화면에서 써 보세요. 이미 실행된 클릭과 입력은 중지(Stop)로 되돌릴 수 없습니다.

제미나이 라이브로 연결하면 듣기를 켠 동안 말을 안 할 때도 마이크 소리와 화면이 구글로 계속 전송됩니다. 모니터가 여럿이면 메인 모니터 화면이 나갑니다. 구글 무료 키를 쓴다면 민감한 화면을 띄우기 전에 구글 데이터 사용 약관부터 읽어 보라고 개발자도 안내합니다. 설정의 "Opensky를 열 때 듣기 시작"은 처음에는 꺼 두세요.

멈출 때는 명령 막대의 중지(Stop)를 누릅니다. 막대가 숨어 있으면 작업 표시줄 오른쪽 아래 Opensky 아이콘(맥은 화면 위 메뉴 막대)에서 누릅니다. 단축키가 되는 환경에서는 작업 중에 Esc를 누르면 바로 멈춥니다. 1초 안에 한 번 더 누르면 막대가 숨겨집니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339750-gimred/10-stop.png)

&nbsp;

그림: 작업 중에는 명령 막대에 중지 버튼(■)이 생깁니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797482339713-44zh71/11-tray.png)

&nbsp;

그림: 작업 표시줄의 Opensky 아이콘 메뉴입니다. 여기서도 중지와 업데이트 확인을 누를 수 있습니다.

업데이트는 하루에 한 번 새 판을 받아 두었다가 앱을 끌 때 설치합니다. 원하지 않으면 끌 수 있고, 리눅스 tar.gz는 직접 받아야 합니다. 0.9.0 이하를 쓴다면 업데이트 확인(Check for updates)을 한 번 눌러야 합니다. API 키는 운영체제 키 저장소에 암호화해 저장합니다.

공개된 지 며칠 안 된 개인 프로젝트이고, MIT 라이선스라 어떤 보증도 없습니다. 한국 시간 12월 15일부터 16일까지 이틀 동안 0.3.0부터 0.8.0까지 9번 나왔을 만큼 업데이트도 잦습니다. 업무 계정이 열린 회사 PC라면 사내 보안 규정부터 확인하세요.

## 자주 묻는 것

**스카이다이브, 윈도우에서 되나요?**
됩니다. 12월 18일부터 윈도우 ChatGPT 앱에서도 스카이다이브를 쓸 수 있습니다. 다만 Pro나 Business Premium 요금제가 필요하고, Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간만 무료입니다. 요금제 없이 윈도우에서 비슷하게 쓰려면 Opensky 같은 대안을 쓰면 됩니다.

**스카이다이브 무료인가요? 어떤 요금제가 필요한가요?**
정식으로는 무료가 아닙니다. ChatGPT Pro나 Business Premium이 필요합니다. 다만 Plus 요금제는 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료로 써 볼 수 있고, 무료 요금제는 대상이 아닙니다. Opensky는 앱이 무료이고, 연결하는 AI 요금만 따로 나옵니다. PC에서 돌리는 Ollama를 연결하면 AI 사용료도 들지 않습니다.

**윈도우에서 무료로, 한국어로 스카이다이브처럼 쓸 방법이 있나요?**
Opensky를 윈도우에 설치하고 언어를 한국어로 두면 됩니다. 앱은 무료이고, PC에서 돌리는 Ollama를 연결하면 AI 사용료도 없습니다. 다만 PC 사양에 따라 느릴 수 있고, 복잡한 요청은 클라우드 AI보다 서툴 수 있습니다.

**Opensky, ChatGPT 계정이 꼭 있어야 하나요?**
아니요. 스크롤, 계산기 열기 같은 기본 명령은 계정 없이 됩니다. 복잡한 일을 시키려면 AI를 하나 연결해야 합니다. PC에서 돌리는 Ollama는 계정이 필요 없습니다.

**Opensky, 한국어 되나요?**
메뉴가 한국어로 나오고, 정해진 짧은 한국어 명령은 입력하면 바로 실행됩니다. 긴 요청은 연결한 AI에 따라 다릅니다.

## 출처

- OpenAI, Meet Skydive(2026년 12월 14일, 12월 18일 윈도우 업데이트): [https://openai.com/index/meet-skydive/](https://openai.com/index/meet-skydive/)
- OpenAI 도움말, Skydive holiday promo(Plus 무료 프로모션): [https://help.openai.com/en/articles/20001753-skydive-holiday-promo](https://help.openai.com/en/articles/20001753-skydive-holiday-promo)
- ChatGPT 도움말, Skydive: [https://learn.chatgpt.com/docs/features/skydive](https://learn.chatgpt.com/docs/features/skydive)
- Opensky GitHub 저장소: [https://github.com/saadkamal/opensky](https://github.com/saadkamal/opensky)
- Opensky 한국어 안내: [https://github.com/saadkamal/opensky/blob/main/docs/languages/ko.md](https://github.com/saadkamal/opensky/blob/main/docs/languages/ko.md)
- Opensky 보안 안내: [https://github.com/saadkamal/opensky/blob/main/SECURITY.md](https://github.com/saadkamal/opensky/blob/main/SECURITY.md)
- Opensky 0.8.0 릴리스: [https://github.com/saadkamal/opensky/releases/tag/v0.8.0](https://github.com/saadkamal/opensky/releases/tag/v0.8.0)
- Opensky 0.9.19 릴리스: [https://github.com/saadkamal/opensky/releases/tag/v0.9.19](https://github.com/saadkamal/opensky/releases/tag/v0.9.19)
- 디벨로그, 챗GPT Skydive 사용법, 말하면 맥을 10배 빨리 조작한다(2026년 12월 15일): [https://develog.develrocket.com/@wnqudgus1234/chatgpt-skydive-mac](https://develog.develrocket.com/@wnqudgus1234/chatgpt-skydive-mac)
- 글 속 그림: Opensky 저장소([https://github.com/saadkamal/opensky](https://github.com/saadkamal/opensky)), Copyright (c) 2026 Saad Kamal and Opensky contributors, MIT 라이선스([https://github.com/saadkamal/opensky/blob/main/LICENSE](https://github.com/saadkamal/opensky/blob/main/LICENSE))

&nbsp;
