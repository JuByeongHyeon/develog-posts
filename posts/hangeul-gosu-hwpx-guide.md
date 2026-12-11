# 한글 고수로 HWPX 자동화, 제출 전 주민번호·틀린 합계 잡기

> 디벨로그에서 쓴 글 · 2026-12-11
>
> https://develog.develrocket.com/@wnqudgus1234/hangeul-gosu-hwpx-guide

> **바로 하는 법 (5분, 설치 두 줄)**
>
> 1. Claude Code 대화창에서 /plugin marketplace add yoorrard/hangeul-gosu 를 치고, 이어서 /plugin install hangeul-gosu@hangeul-gosu 를 쳐요.
> 2. 「이 자료로 결과 보고서를 한글 파일로 만들어 줘」처럼 말로 시켜요. 한글 고수는 자료에 없는 숫자를 빨간 ○○로 남겨요.
> 3. 다 만든 뒤 「이 보고서 hwpx 점검해 줘」라고 하면 한글 고수가 개인정보·표 합계·문장을 검사해 '고칠 것'과 '살펴볼 것' 목록을 줘요.
> 4. 다음부터는 '고칠 것'이 0이 될 때까지 고친 뒤, 쪽 나눔만 한글 프로그램에서 마지막으로 확인하세요.

한글 고수(hangeul-gosu)는 Claude Code 같은 AI가 한글 프로그램의 HWPX 파일(.hwpx)을 만들고 점검하게 해 주는 오픈소스 스킬이에요. 한글 프로그램이 없는 리눅스 시험 환경에서 설치, 문서 만들기, 점검까지 직접 테스트해봤습니다. 자체 시험 185개가 모두 통과했고, 주민등록번호·틀린 합계·AI 말투를 일부러 넣은 문서에서 '고칠 것' 3개와 '살펴볼 것' 3개를 잡아냈어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796944614293-6ckf7z/hangeul-gosu-hwpx-guide-1.gif)

2026년 12월 11일, 리눅스 시험 환경(Debian 12 컨테이너, 한글 프로그램 없음)에서 해보았습니다. Claude Code 플러그인 설치, 말로 시키는 단계, MCP를 Claude Code에 붙이는 단계, 한글 프로그램에서 여는 단계는 직접 못 해 봤고, 그 부분(바로 하는 법, 1번 첫 방법, 5번 설정)은 저장소 README와 docs 기준으로 적었어요. 점검이 왜 그렇게 나뉘는지는 글 뒤쪽에 정리했어요.


| 일부러 넣은 것                 | 한글 고수 점검 결과                | 도구가 알려 준 할 일    |
| ------------------------ | -------------------------- | --------------- |
| 주민등록번호 900101-1234567    | 고칠 것 1 (주민등록번호 꼴)          | 반드시 지움          |
| 휴대전화·전자우편                | 살펴볼 것 2                    | 사람이 보고 판단       |
| 「…기대된다 🚀」 끝맺음과 이모지      | 고칠 것 2                     | 끝맺음 바꾸기, 이모지 삭제 |
| 1반 12명 + 2반 15명 = 합계 30명 | 살펴볼 것 1 (적힌 값 30, 더한 값 27) | 합계 다시 보기        |



| 준비물      | 제가 쓴 것                                            |
| -------- | ------------------------------------------------- |
| 한글 고수    | v3.8.0 (커밋 58ba120, 2026-12-09)                   |
| Python   | 3.11.2 (가상 환경)                                    |
| 파이썬 꾸러미  | lxml 6.2.1, pillow 13.0.0, python-hwpx 7.3.1 등 9개 |
| Node.js  | 22.23.5 (쪽을 그려 주는 렌더러 내려받기용)                      |
| Chromium | 156 (미리 보기 PDF용)                                  |
| 한글 프로그램  | 없음                                                |


## 1. 한글 고수를 설치하려면?

한글 고수는 Claude Code에서는 플러그인 명령 두 줄로, 터미널에서는 저장소를 받아 파이썬 꾸러미만 깔아도 써요. 플러그인 설치는 README에 나온 이 두 줄이에요.

```text
/plugin marketplace add yoorrard/hangeul-gosu
/plugin install hangeul-gosu@hangeul-gosu

```

저는 README의 한 줄 설치 스크립트 대신 저장소를 받아 가상 환경에 꾸러미만 깔았어요(이유는 아래 「설치 전에 알아 둘 점」). pip 설치는 4초 걸렸어요.

```bash
git clone --depth 1 https://github.com/yoorrard/hangeul-gosu
cd hangeul-gosu
python3 -m venv venv
. venv/bin/activate
pip install -r requirements.txt
python3 install.py --check

```

```text
…
꾸러미: 모두 있음
스킬 폴더(Claude Code): 없음
…
쪽 채움 렌더러: 없음(없어도 문서는 만들어지고, 쪽 끝은 한글에서 확인)

```

「스킬 폴더: 없음」은 스킬 폴더에 넣는 단계(python3 install.py)를 건너뛰어서 나온 줄이에요. 설치가 잘 됐는지는 자체 시험으로 확인했어요. 19초 걸렸어요.

```bash
python3 tools/selftest.py

```

```text
…
185/185 통과

```

## 2. 한글 고수로 HWPX 문서를 만들려면?

한글 고수는 파이썬 몇 줄이나 JSON 설계서(문서 구성을 적은 JSON 파일) 하나로 HWPX 파일을 만들어요. AI에게 말로 시키면 AI가 이 코드를 대신 써요. 함께 오는 결과 보고서 견본부터 만들어 보니 1초 만에 약 2MB(1,991,782바이트)짜리 HWPX가 나왔어요.

```bash
python3 samples/make_report.py out/make_report.hwpx

```

```text
saved out/make_report.hwpx

```

도식 모음 견본(samples/make_diagrams.py)도 같은 방법으로 1초 만에 만들어졌어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796944614317-vx3gjd/hangeul-gosu-hwpx-guide-2.gif)

직접 쓴 문서도 짧아요. 장 제목, 문단, 표를 차례로 부르고 저장하면 돼요. 아래는 제가 만든 「겨울 코딩 캠프 결과」 문서예요.

```python
import sys
sys.path.insert(0, 'engine')
from gosu import Book
b = Book(preset='formal')
b.page(1)
b.chapter('01', '겨울 코딩 캠프 결과', lede='참가자 수와 만족도를 정리했다.')
b.para('문의는 교무부로 한다. 참가자 연락처는 캠프가 끝난 뒤 지웠다.')
b.para('참가자 27명 가운데 24명이 다음 캠프에도 오겠다고 답했다.')
b.table([60, 40], ['반', '인원'], [['1반', '12'], ['2반', '15'], ['합계', '27']])
b.save(sys.argv[1])

```

코드 없이 JSON 설계서로도 만들 수 있어요. 견본 가정통신문 설계서로 만들자 1초 안에 끝났고, 점검 결과에 채우지 않은 자리 2곳을 알려 줬어요.

```bash
python3 tools/build.py samples/spec_letter.json out/letter.hwpx --check

```

```text
  통과           채우지 않은 자리(○○, [확인])  [2곳: 지어내지 말고 자료를 받아 채운다]
…
고칠 것 0 · 살펴볼 것 0 | 자세한 결과: /work/hangeul-gosu/out/letter.hwpx.check.txt

```

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796944614324-twjdfk/hangeul-gosu-hwpx-guide-3.png)

## 3. 한글 고수 점검(check_all)은 무엇을 잡나요?

한글 고수의 check_all.py는 HWPX 하나를 열어 문장, 수치, 개인정보, 인쇄, 공문서 표기 같은 항목을 한 번에 보고 '고칠 것'과 '살펴볼 것'으로 나눠 줘요. README는 점검을 16가지로 소개하는데, 렌더러 없이(--no-render) 돌리자 13줄이 나왔어요. 2번 문서의 두 문단과 합계를 아래처럼 바꿔, 개인정보·AI 말투·틀린 합계 세 가지를 일부러 넣었어요.

```python
b.para('담당자 김민수(010-1234-5678, minsu@example.com)에게 문의한다. 주민등록번호 900101-1234567은 보관하지 않는다.')
b.para('이를 통해 혁신적인 성과를 달성할 수 있을 것으로 기대된다 🚀')
b.table([60, 40], ['반', '인원'], [['1반', '12'], ['2반', '15'], ['합계', '30']])

```

```bash
python3 tools/check_all.py out/mydoc.hwpx --no-render

```

```text
  고칠 것 2       문장: 반드시 고침
  살펴볼 것 1      수치: 인원·비율·합계
  고칠 것 1       개인정보 흔적
…
고칠 것 3 · 살펴볼 것 3 | 자세한 결과: /work/hangeul-gosu/out/mydoc.hwpx.check.txt

```

명령이 끝나며 돌려준 종료 코드는 1이었어요(고친 뒤에는 0). 자세한 결과 파일에는 어느 문장의 무엇이 문제인지 그대로 나와요.

```text
== 반드시 고침 ==
  [계획서 말뭉치에서 쓰지 않는 종결(51편 0회)] …과를 달성할 수 있을 것으로 기대된다 🚀…  → '~한다', '~할 수 있다', 개조식 '향상', '확산'
  [이모지·그림 문자] …할 수 있을 것으로 기대된다 🚀…  → 삭제
…
  합계가 다름: 적힌 값 30, 더한 값 27 | 합계 | 30
…
== 주민등록번호 꼴 1곳 (반드시 지움) ==
  900101-1234567 | … 문의한다. 주민등록번호 900101-1234567은 보관하지 않는다…
== 휴대전화 1곳 (살펴봄) ==
== 전자우편 1곳 (살펴봄) ==

```

주민번호와 연락처를 빼고, 끝맺음과 이모지를 고치고, 합계를 27로 바꾼 문서는 「고칠 것 0 · 살펴볼 것 0」으로 통과했어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796944614327-oasrb3/hangeul-gosu-hwpx-guide-4.png)

## 4. 한글 고수로 한글 프로그램 없이 HWPX를 미리 보려면?

한글 고수의 preview_pdf.py가 rhwp 렌더러와 Chromium으로 미리 보기 PDF를 만들어 줘요. 제출용은 아니고, 한글이 없는 사람에게 보여 주는 용도예요. 이미 깔린 Chromium은 CHROME 환경 변수에 경로를 적어 두면 다시 받지 않아요.

```bash
export CHROME=/usr/bin/chromium
bash tools/setup_renderer.sh
python3 tools/preview_pdf.py out/make_report.hwpx /work/make_report.pdf

```

```text
[3/3] chromium
  크롬이 있어 건너뜀
…
/work/make_report.pdf: 9쪽 미리 보기 PDF(제출용은 한글에서 PDF로 저장)

```

렌더러 준비는 4초, 9쪽 미리 보기는 9초 걸렸어요. 나온 PDF는 A4였어요.

## 5. Claude Code에 한글 고수 MCP를 붙이려면?

한글 고수는 바깥 꾸러미 없이 도는 MCP 서버(tools/mcp_server.py)를 함께 줘서, MCP 설정에 경로 한 줄만 넣으면 돼요. MCP는 Claude가 다른 프로그램의 기능을 도구처럼 부를 수 있게 이어 주는 연결 방식이에요. docs/ai-platforms.md에 나온 설정은 이래요.

```json
{"mcpServers":{"hangeul-gosu":{"command":"python3","args":["/경로/hangeul-gosu/tools/mcp_server.py"]}}}

```

Claude Code에서는 claude mcp add로, Claude Desktop에서는 claude_desktop_config.json에 이 설정을 넣어요. /경로/ 자리는 저장소를 받은 폴더로 바꿔요.

서버에 initialize와 tools/list 요청을 표준 입력으로 보내 보니 서버가 도구 12개를 돌려줬어요. 문서에는 「MCP 도구는 8개」로 적혀 있는데, 양식 채우기(map_form, fill_form), 문장 고치기(fix_text), 예시 문서 따라 하기(like_reference) 4개가 더 있었어요.

```text
server {'name': 'hangeul-gosu', 'version': '3.8.0'}
tools 12 ['get_guide', 'list_parts', 'build_document', 'check_document', 'image_prompts', 'fetch_images', 'read_source', 'map_form', 'fill_form', 'fix_text', 'like_reference', 'render_pages']

```

## 설치 전에 알아 둘 점은?

한글 고수 공개 코드를 따로 검사한 판정은 「주의」예요(12월 11일 기준). 저절로 실행되는 스크립트(훅)는 없지만, 설치와 쪽 그림 만들기에서 조심할 점이 있어요.

- README의 한 줄 설치는 Claude Code·에이전트 스킬 폴더(홈 폴더의 .claude/skills와 .agents/skills)에 hangeul-gosu가 있으면 지우고 새로 복사해요. 홈 폴더의 .hangeul-gosu도 git으로 받은 폴더가 아니면 지우고 다시 받아요. 그 폴더를 고쳐 썼다면 먼저 백업하세요.
- 쪽 그림을 만들 때 문서 사본을 tools/rhwp_www/doc.hwpx에 둬요. 이때 8765 포트 로컬 웹 서버를 같은 네트워크의 다른 기기에서도 닿게 열고, Chromium은 보호 장치를 끈 채(--no-sandbox) 띄워요. 공용 와이파이에서는 맥 방화벽을 켜 두세요.
- 이미지 생성 도구(Canva 등)가 연결돼 있으면 한글 고수가 삽화 자리까지 채워서, 그림 주문 글이 그 서비스로 가요. 회사 문서라면 「그림 없이」라고 먼저 말하세요.

## 한글 고수란?

한글 고수는 HWPX로 계획서, 보고서, 공문, 안내문을 쓰는 AI 스킬이에요. README에 따르면 HWPX는 2026년 11월부터 공공기관 문서의 기본 저장 형식이 됐어요. 라이선스는 MIT예요. 12월 11일 아침 기준 GitHub 별 133개, 커밋 41개예요. 도식과 그래프를 그림으로 붙이지 않고 한글 표·도형으로 그려서, 받은 사람이 한글에서 숫자를 바로 고칠 수 있어요.

만든 사람이 README에 올린 블라인드 평가에서는 AI 평가자(Claude)가 출처를 가린 문서 세 묶음을 같은 기준 7가지로, 10점 만점으로 매겼어요. 평균이 한글 고수 8.7, 사람이 만든 실제 기관 문서 7.0, 지침 없는 일반 AI 4.6이었어요(2026년 12월). 색상 테마 32종과 글꼴 조합 13종이 들어 있고, 글꼴은 한글을 설치하면 함께 깔리는 것만 써요.

## 한글 고수 점검은 왜 '고칠 것'과 '살펴볼 것'으로 나누나요?

한글 고수는 틀린 게 분명한 것('고칠 것')과 사람이 판단할 것('살펴볼 것')을 가르려고 둘로 나눠요. README는 '고칠 것'은 0이 될 때까지 고치고, '살펴볼 것'은 사람이 보고 판단하라고 적어요. 그래서 주민등록번호 꼴은 「반드시 지움」인데, 담당자 휴대전화와 전자우편은 공문에 일부러 적을 때도 있어서 「살펴봄」으로 나와요.

문장 점검은 맞춤법 검사와 달라요. 계획서 51편을 모은 말뭉치에서 한 번도 안 쓴 끝맺음(「…기대된다」)을 찾아 바꿀 말을 알려 줘요. 표 합계는 위 칸들을 다시 더해서 적힌 값과 견줘요. 도구가 못 보는 것은 점검표(rules/checklist.md)로 눈으로 보고, 마지막에 한글에서 쪽수·쪽 시작·줄 나눔을 확인하라는 줄이 점검 결과 끝에 늘 붙어요.

## 해 보니

가장 와닿은 건 주민등록번호와 틀린 합계를 둘 다 한 번에 잡아 준 점이었어요. 사람이 눈으로 찾기 어려운 실수인데, 고친 뒤 다시 돌리면 바로 0이 돼서 제출 전 마지막 확인용으로 좋아요. 한글 프로그램 없이 설치부터 미리 보기 GIF까지 시험 전체가 87초에 끝났어요. 아쉬운 점은 한 줄 설치가 기존 폴더를 지우는 방식이라 회사 컴퓨터에서는 저장소를 받아 쓰는 편이 마음 편하다는 거예요.

## 자주 묻는 질문

### Q. 한글 프로그램이 없어도 HWPX를 만들 수 있나요?

네. 이번 시험에서 만들기와 점검은 파이썬만으로 됐어요. 제출 전 쪽 나눔 확인과 HWP·PDF로 다시 저장하는 일은 한글에서 하라고 README가 안내해요.

### Q. 맥에서도 한글 고수를 쓸 수 있나요?

네. README에 맥·리눅스용 한 줄 설치가 있어요. 맥용 한글이나 한컴독스 웹에서 볼 문서라면 글꼴 조합을 basic으로 고르라고 권해요.

### Q. 받은 HWP 양식에 내용만 채울 수도 있나요?

네. README 기준으로 fill_form.py가 .hwp 양식도 읽어서 글만 채우고, 모자란 줄은 같은 모양으로 늘려요. 채운 결과는 HWPX로 저장돼요.

### Q. Claude 앱이나 ChatGPT에서도 되나요?

README 기준으로 돼요. GitHub Releases에서 Claude 앱용 hangeul-gosu.skill, ChatGPT용 hangeul-gosu-offline.zip을 받아 스킬 메뉴에 올리면 돼요.

### Q. 한글 고수 pip 설치가 안 될 때는요?

install.py는 가상 환경을 쓰거나, 리눅스에서 막히면 --user를 붙이라고 안내해요. 저는 python3 -m venv로 가상 환경을 만들어 4초 만에 깔았어요.

## 출처

- [yoorrard/hangeul-gosu GitHub 저장소](https://github.com/yoorrard/hangeul-gosu)
- [한글 고수 docs/ai-platforms.md, AI별 설정과 MCP 연결](https://github.com/yoorrard/hangeul-gosu/blob/main/docs/ai-platforms.md)
- [한글 고수 Releases, Claude 앱·ChatGPT용 파일](https://github.com/yoorrard/hangeul-gosu/releases)

&nbsp;
