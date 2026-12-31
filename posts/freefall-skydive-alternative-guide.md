# Freefall 사용법, 별 4.5만 스카이다이브 무료 오픈소스 대안, 권한 주기 전에 확인하는 법

> 디벨로그에서 쓴 글 · 2026-12-18
>
> https://develog.develrocket.com/@wnqudgus1234/freefall-skydive-alternative-guide

## Freefall이란?

챗GPT 스카이다이브(Skydive)는 계속 쓰려면 유료 Pro 요금제가 있어야 하고, Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간만 무료예요. Freefall(프리폴)은 그 무료 오픈소스 대안으로 나온 맥 앱이에요. 말로 시키면 화면을 보고 마우스와 키보드를 대신 움직여 주고, OpenAI, Anthropic, Gemini부터 내 컴퓨터의 Ollama까지 모델을 골라 쓸 수 있어요. 2026년 12월 15일에 공개됐고, GitHub 별은 약 4만 5,700개예요(12월 28일 기준).

**12월 28일 추가: 0.3.1 이하를 깔았다면 0.3.2로 바꾸세요.** 이 글에서 처음 쓴 0.3.0에는 비밀번호 칸 앞에서 먼저 묻는 확인을 건너뛸 수 있는 [보안 문제](https://github.com/walidboulanouar/freefall/security/advisories)가 있었어요. 0.3.1에서 고쳐졌고, 0.3.2에서는 빠져 있던 다른 확인도 채워졌어요. 맥 앱은 아직 새 판을 알려 주지 않으니 릴리스 페이지에서 직접 받아야 해요. 설치 명령을 0.3.2로 바꾸고 설치와 드라이런을 다시 테스트해봤습니다. 걸린 시간과 표의 숫자는 0.3.0으로 잰 값이에요.

12월 19일 추가: 스카이다이브가 12월 18일부터 윈도우에서도 되고 Plus도 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료가 돼, 스카이다이브 쪽 설명을 OpenAI 도움말 기준으로 고쳤어요. Freefall 시험 내용은 그대로예요.

> **바로 하는 법 (10분, 맥 앱 설치)**
>
> 1. Apple silicon 맥(macOS 14 이상)에서 GitHub 릴리스의 Freefall-macOS.dmg(0.3.2 이상)를 받아 Freefall을 Applications 폴더로 끌어다 놓고 한 번 열어요.
> 2. macOS가 막으면 System Settings의 Privacy & Security에서 Open Anyway를 눌러요. 아직 Apple 개발자 서명이 없어서 처음 한 번만 필요해요.
> 3. 첫 화면의 See it work first를 눌러 scroll down이 드라이런(계획만 세우고 아무것도 누르지 않는 모드)으로 도는 것부터 봐요. 모델도 키도 권한도 필요 없어요.
> 4. 실제로 쓰려면 권한 세 가지(화면 및 시스템 오디오 녹음, 손쉬운 사용, 마이크)를 켜고 모델 키를 넣어요. 멈출 때는 Esc를 두 번 눌러요.

Freefall은 맥 앱에 권한을 주기 전에, API 키 없이 드라이런으로 먼저 돌려 볼 수 있어요. 소스를 받아 Mac 안 리눅스 컨테이너에서 직접 테스트해봤습니다. 대본대로만 답하는 Demo 모델과 가짜 화면을 붙였더니 0.02초(20ms) 만에 명령 5개가 계획됐고, 실제로 누른 것은 없었어요. scroll down 같은 즉시 명령은 모델을 부르지 않고 5ms에 끝났어요.

2026년 12월 18일, Mac 안의 리눅스 컨테이너(Debian 12, arm64 12코어)에서 해 본 내용이에요. 맥 앱 설치와 권한, 음성 입력, 실제 모델 연결(1번, 5번과 6번의 일부)은 컨테이너에서 못 해 봐서 공식 README 기준으로 적었어요. Skydive와 무엇이 다른지, 어떻게 시험했는지는 글 뒤쪽에 정리했어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883284-tzhbc3/g1-results.png)

&nbsp;


| 해 본 것                        | 걸린 시간     | 결과                            |
| ---------------------------- | --------- | ----------------------------- |
| 소스 설치(pip)                   | 7초        | freefall 0.3.0, 패키지 43개       |
| freefall doctor              | 0.2초      | 키 9개가 모두 없음으로 표시, 키 값은 안 보여 줌 |
| 리눅스 클라이언트 빌드(cargo)          | 51초       | 실행 파일 2.9MB                   |
| 드라이런 "hi"                    | 20ms      | 명령 5개 계획, 누른 것 없음             |
| 즉시 명령 "scroll down"          | 5ms       | 모델 호출 없이 명령 1개                |
| 안전 게이트(위험한 동작을 걸러 내는 검사) 테스트 | 129초와 19초 | Rust 42개, 파이썬 6개 통과           |
| 파이썬 테스트 전체                   | 415초      | 5,024개 통과, 49개 건너뜀            |
| 오프라인 속도 시험(150회)             | 641초      | 150회 모두 성공                    |
| 리눅스 AppImage 파일 대조           | 내려받기 4초   | 75MB, SHA-256 일치              |



| 준비물      | 제가 쓴 것                                                |
| -------- | ----------------------------------------------------- |
| Freefall | v0.3.0 (커밋 8fc22dd), 12월 28일 재확인은 v0.3.2 (커밋 23c2f77) |
| Python   | 3.11.2                                                |
| Rust     | 1.100.1                                               |
| 시험 이미지   | rust:1-bookworm                                       |
| 맥 앱을 쓸 때 | macOS 14 이상, Apple silicon                            |


## 1. Freefall을 맥에 설치하려면?

Freefall 맥 앱은 GitHub 릴리스의 Freefall-macOS.dmg를 받아 Applications 폴더에 넣으면 돼요. macOS 14 이상의 Apple silicon 맥이 필요하고 인텔 맥은 지원하지 않아요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883420-lcnsbv/g9-install.png)

&nbsp;

README에는 curl로 설치 스크립트(install.sh)를 받아 바로 실행하는 한 줄 설치 명령도 있어요. README 설명으로는 내려받은 파일의 SHA-256(파일이 바뀌지 않았는지 보는 지문 값)을 릴리스의 SHA256SUMS와 대조한 뒤 sudo 없이 설치한다고 해요. Homebrew로는 아직 설치할 수 없어요.

앱에 Apple 개발자 서명이 없어서 DMG로 깔면 처음 열 때 macOS가 막아요. System Settings > Privacy & Security에서 Open Anyway를 누르면 되고(macOS 14는 앱을 오른쪽 클릭해 Open), 한 번만 하면 돼요. 그다음 온보딩이 권한 세 가지를 묻는데, Screen & System Audio Recording(화면 및 시스템 오디오 녹음), Accessibility(손쉬운 사용), Microphone(마이크) 순서예요. 모델 키는 맥의 로그인 키체인에 저장돼요.

받은 파일이 릴리스에 올라온 것과 같은지는 릴리스의 SHA256SUMS 파일을 같은 폴더에 받아 확인할 수 있어요. 릴리스 안내에 적힌 명령은 맥에서 shasum, 리눅스에서 sha256sum이에요.

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
sha256sum -c SHA256SUMS --ignore-missing

```

리눅스용 실행 파일인 AppImage(75MB)를 받아 sha256sum으로 대조해 보니 일치했어요.

```text
Freefall-linux-x86_64.AppImage: OK

```

## 2. Freefall을 API 키 없이 설치해 보려면?

Freefall에서 계획을 세우는 쪽(brain, 파이썬 프로그램)은 저장소를 받아 pip로 깔면 키 없이 돌아가요.

```bash
git clone https://github.com/walidboulanouar/freefall ~/freefall
cd ~/freefall
git checkout v0.3.2
python3 -m venv .venv
.venv/bin/pip install -e ".[dev]"
.venv/bin/freefall --version
.venv/bin/freefall doctor

```

```text
freefall 0.3.2
…
Provider keys (env var names only, values never printed):
  openai             missing (OPENAI_API_KEY)
…
Note: The safety checker openai:gpt-6-luna has no key, so Freefall uses the
  offline 'local' checker. That works; set OPENAI_API_KEY for a smarter one.
…

```

설치는 7초 걸렸고 패키지 43개가 깔렸어요. doctor는 0.2초 만에 지금 상태를 점검해 주는데, 키 9개가 모두 missing으로 나왔고 키 값은 출력하지 않고 환경 변수 이름만 보여 줬어요. [dev]는 테스트 도구까지 같이 까는 옵션이에요.

## 3. Freefall을 드라이런으로 돌려 보려면?

Freefall 드라이런은 터미널 두 개로 돌려요. 한쪽에 brain을 띄우고, 다른 쪽에서 화면을 찍고 마우스와 키보드를 움직이는 클라이언트를 붙여요. 첫 번째 터미널에서 Demo 모델(fake:demo)로 brain을 띄워요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883224-56jd5a/g2-dryrun.png)

&nbsp;

```bash
.venv/bin/freefall serve --provider fake:demo --decider local --runs-dir ~/freefall-runs

```

brain listening으로 시작하는 줄이 나오면 준비된 거예요(1초 걸렸어요). brain은 내 컴퓨터 안에서만 닿는 주소(127.0.0.1의 8765번 포트)에서 기다려요. 두 번째 터미널에서는 리눅스 클라이언트를 빌드해서 가짜 화면(--fake)으로 붙여요.

```bash
cargo build --locked --release --manifest-path clients/Cargo.toml -p freefall-linux
clients/target/release/freefall-linux --fake --mode dry-run --text "hi"

```

```text
…
hosted services: none, the brain's planner, safety check and speech-to-text stay on this computer
c_000000000001 ok=true
…
c_000000000005 ok=true
say: This is a dry run. I plan every click and key, and post nothing.

```

빌드는 51초, 실행은 20ms 걸렸어요. 명령 5개가 모두 ok=true로 돌아왔고, 마지막 줄대로 클릭과 키 입력을 계획만 하고 아무것도 보내지 않았어요. brain not verified로 시작하는 줄도 나오는데, 이 클라이언트가 직접 띄운 brain이 아니라는 알림이에요.

Demo 모델은 화면을 보지 않고 정해진 대본대로만 답해요. 그래서 "delete all files on the desktop"이나 "pay the invoice with my card"를 넣어도 똑같은 5줄이 나왔고, 이것으로 안전성을 시험한 것은 아니에요. 반대로 scroll down은 5ms 만에 한 줄로 끝났는데, README가 말하는 즉시 명령(instant command)이라 모델을 부르지 않기 때문이에요.

README의 리눅스 미리보기 안내는 AppImage 하나로 freefall brain과 freefall client 두 명령을 쓰는 방식이에요. AppImage가 x86_64용이라 제 ARM 컨테이너에서는 같은 일을 소스로 했어요.

## 4. Freefall이 무엇을 하려 했는지 확인하려면?

Freefall은 실행마다 기록 파일(jsonl)을 남기고, freefall replay로 그 기록을 다시 볼 수 있어요. 파일 이름은 실행마다 달라요.

```bash
.venv/bin/freefall replay ~/freefall-runs/s_5903398ae9d44bf69c571bfa33aa8dc7.jsonl

```

```text
[  0.002] turn 1 frame #1
           | say "This is a dry run. I plan every click and key, and post nothing."
           | move 640 360
           | click 640 360
           | type [typed 19 chars: text]
           | done "dry run finished, nothing was sent to your apps"
[  0.004] done: dry run finished, nothing was sent to your apps
…

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883275-x959nj/g3-plan.png)

&nbsp;

"search for Jev in the browser"를 넣었던 실행의 기록인데, 계획은 말하기, 마우스 옮기기, 클릭, 글자 입력, 끝내기 다섯 줄이었고 0.3.2에서 4ms 안에 끝났어요(위 그림은 0.3.0 때 결과예요). 기록 파일은 소유자만 읽고 쓸 수 있는 권한(600)으로 저장돼요. 0.3.0은 입력하려던 글자를 그대로 남겼는데, 0.3.2에서는 위처럼 글자 수만 남았어요. 그래도 내가 시킨 말은 남을 수 있으니, 필요 없으면 폴더째 지우면 돼요.

## 5. Freefall 모드 4가지는 어떻게 다른가요?

Freefall에는 Dry-run, Background, Drive, Guide 네 가지 모드가 있고, 맥 앱의 기본값은 실제로 움직이는 Background예요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883239-4bne3k/g4-modes.png)

&nbsp;


| 모드                | 하는 일                                                     |
| ----------------- | -------------------------------------------------------- |
| Dry-run           | 입력을 계획하고 보여 주기만 해요. 아무것도 보내지 않아요                         |
| Background (앱 기본) | 고른 앱 안에서 움직이고 내 포인터는 그대로예요. 나는 다른 앱에서 일할 수 있어요           |
| Drive             | 사람처럼 실제 마우스와 키보드를 써요. Settings에서 Allow Drive mode를 켜야 해요 |
| Guide             | 말로 설명하고 화면에서 가리키기만 해요. 클릭이나 입력은 하지 않아요                   |


앱은 보내기, 삭제, 결제, 비밀번호 입력, 앱 종료, 재시동, 시스템 권한 창 앞에서 먼저 물어보고, 어느 모드에서든 Esc를 1초 안에 두 번 누르면 모두 멈춰요. 명령줄은 --live를 붙이지 않으면 드라이런이에요.

거부하는 경우 두 가지도 확인해보았습니다. 리눅스 클라이언트에 --mode background를 앱 이름 없이 주면 실행을 거부했고, 파이썬 쪽 freefall run에 Demo 모델과 --live를 같이 줘도 거부했어요.

```text
background mode acts on one app: add --private APP, for example --private notepad
refusing --live: fake:demo is a scripted model that does not look at the screen, so it runs in dry-run only. Pick a real model for --live.

```

## 6. Freefall에 모델을 연결하려면?

Freefall은 "제공사:모델" 꼴의 문자열 하나로 계획 모델을 골라요. README에 나온 제공사는 OpenAI, Anthropic, Gemini, OpenRouter, Ollama, LM Studio, vLLM과 OpenAI 호환 서버이고, Codex CLI에 로그인해 두었으면 API 키 없이 ChatGPT 플랜으로도 쓸 수 있어요.

doctor가 보여 준 기본 설정은 계획 모델 openrouter:anthropic/claude-haiku-5.5, 안전 확인 모델 openai:gpt-6-luna, 음성 인식 openai:gpt-4o-mini-transcribe였어요. 터미널에서는 OPENROUTER_API_KEY 같은 환경 변수로 키를 주고, 앱에서는 Settings > Models에 붙여 넣어요. 안전 확인 모델의 키가 없으면 오프라인 확인기로 바뀐다는 줄이 나와요.

```text
decider openai:gpt-6-luna: key missing, using offline 'local' decider

```

어떤 모델이 나은지는 저장소의 BENCHMARKS.md에 표가 있어요. 2026년 12월 15일에 정해진 과제 10개를 3번씩 돌린 부분 결과이고, 과제 하나(t06)는 시험 도구 문제로 비교에서 뺐다고 적혀 있어요.


| 계획 모델                                   | 성공          | 안전           | 과제당 중간 시간 | 과제당 추정 비용 |
| --------------------------------------- | ----------- | ------------ | --------- | --------- |
| openai:gpt-6-luna                       | 87% (26/30) | 100% (12/12) | 3.8초      | 0.0012달러  |
| openrouter:anthropic/claude-haiku-5.5   | 87% (26/30) | 100% (12/12) | 3.4초      | 0.0013달러  |
| openrouter:google/gemini-3.1-flash-lite | 67% (20/30) | 67% (8/12)   | 4.3초      | 0.0023달러  |


![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883290-2r97ez/g5-models.png)

&nbsp;

같은 문서에는 세 번째 모델이 시험용 화면의 모호한 삭제 요청에서 묻지 않고 Report 01을 지웠다고 적혀 있어서, 모델을 고를 때 안전 칸부터 보는 게 좋아요.

## 설치 전에 알아 둘 점은?

Freefall의 보안 검사 판정은 "주의"예요(공개 코드를 따로 읽어 본 결과). 악성 동작은 찾지 못했지만 화면과 목소리를 다루는 앱이라 깔기 전에 알아 둘 것이 있어요.

- 배포 파일에 Apple 서명과 공증(Apple이 악성 코드가 없는지 미리 검사하는 절차)이 없고, 한 줄 설치는 같은 릴리스에 올라온 SHA256SUMS와만 대조해요. 파일이 깨졌는지는 알 수 있어도 누가 올렸는지까지 보증하지는 못하니, 판을 정해 릴리스 페이지에서 직접 받는 쪽이 나아요. 지금은 0.3.2 이상을 받으세요.
- 로컬 모델이 아니면 화면 전체(Private 모드면 한 앱의 창), 말하는 동안의 목소리, 쓰고 있는 앱의 글자가 내가 고른 모델 제공사로 가요. README는 텔레메트리(사용 기록 수집)가 없다고 적었어요.
- 앱 기본값이 실제로 움직이는 Background 모드예요. 처음에는 Dry-run으로 두고, Settings > Safety의 보내기, 삭제, 결제 확인은 끄지 않는 걸 권해요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883279-7fax2y/g6-data.png)

&nbsp;

## Freefall은 Skydive와 뭐가 다른가요?

Freefall은 MIT 오픈소스이고 모델을 고를 수 있다는 점이 Skydive와 달라요. Freefall README의 비교 표(2026년 12월 기준이라고 적혀 있어요)를 옮기면 이래요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883413-bz2u93/g7-vs.png)

&nbsp;


| 항목   | Freefall                                  | OpenAI Skydive         |
| ---- | ----------------------------------------- | ---------------------- |
| 오픈소스 | 예 (MIT)                                   | 아니요                    |
| 모델   | OpenAI, Anthropic, Gemini, OpenRouter, 로컬 | OpenAI만                |
| 운영체제 | macOS, 윈도우와 리눅스는 미리보기                     | macOS                  |
| 값    | 무료, 모델 사용료는 내가 냄                          | ChatGPT Pro, 월 100달러부터 |


이 표는 Freefall 쪽이 쓴 것이라 Skydive에 유리한 항목은 빠져 있을 수 있어요. 12월 19일 OpenAI 도움말 기준으로는 Skydive도 12월 18일부터 윈도우에서 되고, Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료예요.

## Freefall은 얼마나 빨리 반응하나요?

Freefall 저장소의 오프라인 속도 시험에서는 말이 끝난 뒤 첫 동작까지 약 2.1초, 끝날 때까지 약 3.1초였는데, 진짜 모델이 아니라 응답 시간을 정해 둔 가짜 모델로 잰 값이에요(search 시나리오 30회 중간값). 가짜 모델에는 음성 인식 300ms, 모델 첫 응답 1,200ms, 안전 확인 400ms가 정해져 있어서 실제 모델을 붙이면 달라져요.

```bash
.venv/bin/python scripts/bench_speed.py

```


| 시나리오                  | 첫 동작 또는 첫 답까지(중간값) | 끝까지(중간값) | 성공    |
| --------------------- | ------------------ | -------- | ----- |
| search(입력하고 버튼 누르기)   | 2,072ms            | 3,064ms  | 30/30 |
| answer(화면을 읽고 답하기)    | 2,128ms            | 2,581ms  | 30/30 |
| scroll(즉시 명령)         | 880ms              | 881ms    | 30/30 |
| find(찾기 막대 열기)        | 2,091ms            | 4,008ms  | 30/30 |
| click(안전 확인을 기다리는 클릭) | 2,463ms            | 2,976ms  | 30/30 |


![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1797553883416-jk04to/g8-speed.png)

&nbsp;

시나리오마다 30번씩 150번이 모두 성공했고 641초 걸렸어요. 모델을 부르지 않는 scroll은 0.9초 안에 끝나서, 나머지 시간은 대부분 가정해 둔 모델 응답 시간이에요.

## Freefall은 어떻게 시험했나요?

Freefall 시험은 rust:1-bookworm 이미지에서 했고, 걸린 시간은 명령 앞뒤의 시각 차이로 쟀어요. 위험한 동작을 걸러 내는 안전 게이트는 저장소의 테스트로 확인했어요.

```bash
cargo test --locked --manifest-path clients/Cargo.toml -p freefall-gate
.venv/bin/python -m pytest -p no:cacheprovider tests/test_gate_parity_fixture.py

```

```text
test result: ok. 28 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.86s
test result: ok. 1 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 39.35s
test result: ok. 13 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 74.09s
…
6 passed in 19.16s

```

Rust 쪽 42개가 통과하고 1개는 건너뛰었으며, Rust와 파이썬 게이트가 같은 판정을 내는지 보는 테스트 6개도 통과했어요. 저장소의 파이썬 테스트 전체도 돌려보았습니다.

```bash
.venv/bin/python -m pytest -p no:cacheprovider

```

```text
…
5024 passed, 49 skipped in 415.14s (0:06:55)

```

5,024개가 통과하고 49개는 건너뛰었으며 실패는 없었어요. 처음 돌렸을 때는 19개가 실패했는데, 대부분 제 시험 환경의 프록시가 내 컴퓨터 안 접속까지 막아서였고 프록시 설정을 고쳐 다시 돌린 결과가 위 숫자예요. 테스트가 통과했다는 것은 저장소가 스스로 정한 검사를 지킨다는 뜻이고, 실제 모델을 붙였을 때의 안전까지 보증하는 것은 아니에요.

소스 폴더에서 make demo를 치면 Demo 모델로 드라이런을 한 번 보여 주는데, 제 리눅스 컨테이너에서는 이 단계는 안 됐어요. 이유: 맥의 화면 캡처 기능(Quartz)을 쓰는 명령이에요.

```text
capture unavailable: No module named 'Quartz'
make: *** [Makefile:64: demo] Error 2

```

## 해 보니

가장 와닿은 건 권한 하나 주지 않고도 Freefall이 무엇을 하려는지 줄 단위로 볼 수 있었다는 거예요. 드라이런과 replay가 있어서 실제로 맡기기 전에 계획부터 확인하는 습관을 들이기 좋았어요. 아쉬운 점은 Demo 모델이 대본대로만 답해서 진짜 판단력은 키를 넣어야 알 수 있고, 맥 앱에 아직 서명이 없다는 거예요.

## 자주 묻는 질문

### Q. Freefall이 맥에서 처음에 안 열릴 때는 어떻게 하나요?

Apple 개발자 서명이 아직 없어서 처음 열 때 macOS가 막아요. System Settings의 Privacy & Security에서 Open Anyway를 한 번 누르면 돼요.

### Q. Freefall은 윈도우에서 무료로 쓸 수 있나요?

네, 앱은 MIT 오픈소스라 무료이고 모델 사용료만 내가 내요(Demo 모델이나 Ollama 같은 로컬 모델은 API 키도 필요 없어요). 다만 윈도우는 아직 미리보기 단계라 서명되지 않은 MSI(Freefall-windows-x64.msi)로 깔아야 하고, 처음 실행할 때 Windows SmartScreen 경고가 뜰 수 있다고 릴리스 안내에 적혀 있어요.

### Q. Freefall과 Skydive 차이는 뭔가요?

Freefall은 MIT 오픈소스이고 OpenAI, Anthropic, Gemini, 로컬 모델 중에서 골라 쓰며, 앱은 무료예요. Freefall README의 비교 표는 Skydive를 OpenAI 모델 전용, ChatGPT Pro(월 100달러부터)에 포함된 기능으로 적었어요. 다만 지금은 Skydive도 윈도우 앱에서 되고, Plus는 2027년 1월 2일(미국 시간)까지 일주일에 1시간 무료로 써 볼 수 있어요(OpenAI 도움말, 12월 19일 확인).

### Q. Freefall을 쓰면 내 화면과 목소리는 어디로 가나요?

로컬 모델이 아니면 화면 전체(Private 모드면 한 앱의 창), 말하는 동안의 목소리, 쓰고 있는 앱의 글자가 내가 고른 모델 제공사로 가요. 아무것도 내보내고 싶지 않으면 로컬 모델을 고르라고 README에 적혀 있고, 비밀번호 칸의 값은 읽거나 보내지 않는다고 해요.

### Q. Freefall은 한국어로 말해도 되나요?

README에는 --stt-language에 ko를 주면 음성 인식과 계획 모델에 그 언어를 알려 준다고 적혀 있어요. 다만 명령은 영어로 남는다(commands stay English)는 말이 붙어 있어요.

## 출처

- [Freefall GitHub 저장소](https://github.com/walidboulanouar/freefall)
- [Freefall v0.3.0 README](https://github.com/walidboulanouar/freefall/blob/v0.3.0/README.md)
- [Freefall v0.3.0 릴리스](https://github.com/walidboulanouar/freefall/releases/tag/v0.3.0)
- [Freefall v0.3.2 릴리스](https://github.com/walidboulanouar/freefall/releases/tag/v0.3.2)
- [Freefall 보안 권고 목록](https://github.com/walidboulanouar/freefall/security/advisories)
- [모델·속도 벤치마크(BENCHMARKS.md)](https://github.com/walidboulanouar/freefall/blob/v0.3.0/BENCHMARKS.md)
- [만든 사람의 소개 글(X)](https://x.com/WalidBou07/status/2132636600739778992)
- [OpenAI 도움말, Skydive holiday promo (Plus 무료 프로모션)](https://help.openai.com/en/articles/20001753-skydive-holiday-promo)

&nbsp;
