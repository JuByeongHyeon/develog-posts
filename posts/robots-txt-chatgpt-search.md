# robots.txt 설정 10가지 중 ChatGPT 검색을 막는 2가지

> 디벨로그에서 쓴 글 · 2026-12-28
>
> https://develog.develrocket.com/@wnqudgus1234/robots-txt-chatgpt-search

## OAI-SearchBot이란?

사이트가 ChatGPT 검색에 안 나올 때는 OAI-SearchBot이 막혀 있는지부터 보세요. ChatGPT 검색에 보여 줄 사이트를 찾는 OpenAI의 봇이에요. robots.txt 설정 10가지를 돌려 보니 2가지가 이 봇을 막았어요. Cloudflare를 쓰지 않으면 2번까지만 읽으면 돼요.

> **바로 하는 법 (4단계, 도구 설치 없음)**
>
> 1. 브라우저에서 내 사이트 주소 뒤에 /robots.txt를 붙여 열어요. 봇에게 어디까지 들어와도 되는지 알려 주는 파일이에요. 모든 봇을 막는 줄이나 OAI-SearchBot을 막는 줄이 있는지 봐요.
> 2. 막는 목록에 OAI-SearchBot이 있으면 그 줄부터 지워요. 모든 봇을 막아 둔 파일이면 User-agent: OAI-SearchBot 줄과 Allow: / 줄을 차례로 추가해요. 따로 막아 둔 폴더가 있으면 아래 본문 2번을 먼저 보세요.
> 3. 여기부터는 Cloudflare를 쓰는 사람만 해요. 대시보드의 AI Crawl Control에서 OAI-SearchBot이 Block이면 Allow로 바꿔요.
> 4. 1월 15일 전에 Agent Readiness의 Share site and page insights를 끌지 정해요. 페이지 주소를 검색과 AI 서비스에 알려 주는 설정이에요. 알려도 괜찮으면 그대로 두세요.

자주 쓰는 robots.txt 모양 10가지를 직접 테스트해봤습니다. 그중 "모든 봇 막기"와 "AI 봇 목록 통째로 막기" 2가지가 검색 봇(OAI-SearchBot)까지 막았어요. 학습 봇(GPTBot)만 막은 것은 검색을 막지 않았어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1798404837860-jfzi9p/cloudflare-chatgpt-search-robots-1.png)

&nbsp;

2026년 12월 28일, Python 3.12.16에 들어 있는 robots.txt 읽기 도구로 확인한 내용이에요. Cloudflare 대시보드(3번과 4번)는 계정이 필요해서 직접 못 해 봤고 공식 문서 기준으로 적었어요. OpenAI 봇이 실제로 들어오는지까지 잰 시험은 아니에요.


| 내 상황                   | 할 일                                |
| ---------------------- | ---------------------------------- |
| robots.txt가 모든 봇을 막음   | 2번에서 OAI-SearchBot만 열기             |
| robots.txt는 열려 있음      | 3번에서 Cloudflare 차단 보기              |
| 둘 다 열려 있음              | 3번을 끝까지 보고, 막는 곳이 없으면 4번을 정하고 기다리기 |
| 학습에는 안 쓰이고 검색에만 나오고 싶음 | GPTBot만 막기                         |


## 1. robots.txt가 ChatGPT 검색을 막는지 보려면?

내 사이트 주소 뒤에 `/robots.txt`를 붙여 열고, 아래 두 가지 모양이 있는지 보면 돼요. 파일이 없다고 나오면(404) robots.txt로 막은 것은 없다고 보면 돼요.

모든 봇을 막는 모양이에요. 사이트를 만드는 동안 넣어 두고 잊기 쉬워요.

```text
User-agent: *
Disallow: /

```

AI 봇을 한꺼번에 막는 모양이에요. 여러 이름 사이에 `OAI-SearchBot`이 끼어 있으면 ChatGPT 검색도 막혀요.

```text
User-agent: GPTBot
User-agent: OAI-SearchBot
User-agent: ClaudeBot
Disallow: /

```

OpenAI 봇은 이름마다 하는 일이 달라요. 이름만 보고 전부 막으면 검색까지 같이 사라져요.


| 봇 이름          | 하는 일                    | 막으면                                                           |
| ------------- | ----------------------- | ------------------------------------------------------------- |
| OAI-SearchBot | ChatGPT 검색에 보여 줄 사이트 찾기 | ChatGPT 검색 답변에 안 나와요. 다만 사이트로 가는 링크로는 나올 수 있어요                |
| GPTBot        | AI 학습에 쓸 글 모으기          | 학습에 쓰지 말라는 뜻이 돼요. 검색과는 따로예요                                   |
| ChatGPT-User  | 사용자가 시켰을 때 페이지 열기       | 검색에 나오는지는 이 봇이 정하지 않아요. 사용자가 시킨 일이라 robots.txt를 따르지 않을 수도 있어요 |


두 모양이 보이면 바로 2번으로 가면 돼요. 줄이 많아서 눈으로 보기 어렵고 Python을 쓸 수 있으면 파일을 `robots.txt`로 저장하고 아래 코드를 `check.py`로 저장해서 돌려 보세요.

```python
import sys
from urllib.robotparser import RobotFileParser

rp = RobotFileParser()
rp.parse(open(sys.argv[1], encoding="utf-8-sig").read().splitlines())
for bot in ["OAI-SearchBot", "GPTBot"]:
    print(bot, "열림" if rp.can_fetch(bot, "/") else "막힘")

```

```bash
python3 check.py robots.txt

```

모든 봇을 막은 파일을 넣으면 이렇게 나와요.

```text
OAI-SearchBot 막힘
GPTBot 막힘

```

규칙이 겹치거나 *가 섞인 복잡한 파일은 Python 버전에 따라 결과가 다를 수 있어요.

## 2. ChatGPT 검색 봇만 열어 주려면?

robots.txt를 고치는 곳은 사이트를 만든 서비스마다 달라요. 관리 화면에서 robots.txt 메뉴를 찾아보고, 없으면 그 서비스에 물어보세요.

robots.txt에 OAI-SearchBot 전용 묶음을 추가하면 돼요. 다른 봇은 계속 막고 ChatGPT 검색만 여는 모양이에요.

```text
User-agent: *
Disallow: /

User-agent: OAI-SearchBot
Allow: /

```

고친 파일을 같은 코드로 다시 확인했어요.

```text
OAI-SearchBot 열림
GPTBot 막힘

```

AI 봇 목록에 `OAI-SearchBot`이 끼어 있던 파일이라면 목록에서 그 줄부터 지우세요. 막는 줄과 여는 줄이 같이 있으면 읽는 프로그램마다 답이 달라질 수 있어요.

주의할 점이 하나 더 있어요. 전용 묶음을 만들면 그 봇은 위쪽 공통 규칙을 더 이상 보지 않아요. 원래 모두에게 `/admin`을 막아 둔 사이트에 위 두 줄만 더했더니, OAI-SearchBot에게는 `/admin`도 열렸어요. 막을 곳은 전용 묶음에도 다시 적어야 해요.

```text
User-agent: *
Disallow: /admin

User-agent: OAI-SearchBot
Disallow: /admin
Allow: /

```

robots.txt를 안 지키는 봇도 있어요. 남이 보면 안 되는 화면은 로그인으로 막으세요. 고친 내용이 OpenAI 쪽에 반영되기까지는 약 24시간이 걸릴 수 있어요.

서버나 호스팅에 방화벽이 있으면 OpenAI가 공개한 [OAI-SearchBot IP 목록](https://openai.com/searchbot.json)도 허용돼 있는지 보세요. OpenAI는 검색에 나오려면 robots.txt와 이 IP를 둘 다 열어 두라고 안내해요.

## 3. Cloudflare가 봇을 막고 있는지 보려면?

Cloudflare 대시보드에서 계정과 도메인을 고르고 AI Crawl Control로 들어가면 봇마다 허용인지 차단인지 볼 수 있어요. robots.txt가 열려 있어도 여기서 막으면 봇은 못 들어와요.

1. Crawlers 탭의 봇 목록에서 OAI-SearchBot을 찾아요. 없으면 아직 온 적이 없는 것일 수 있어요.
2. Actions 칸이 Block이면 Allow로 바꿔요.
3. Requests 칸에서 요청이 들어오는지, 실패가 많은지 봐요.
4. 여기서 Allow인데도 막히면 두 곳을 더 봐요. Security의 Settings에 있는 AI Crawler and Agent access policies에서 Search가 Block인지, 보안 규칙(WAF)에 봇을 막는 규칙이 있는지예요.

학습만 막고 싶을 때도 봇 전체를 막을 필요는 없어요. Cloudflare는 2026년 7월부터 검색, 에이전트, 학습을 따로 고를 수 있게 했고 무료 요금제도 돼요. 같은 AI Crawler and Agent access policies에서 Training을 Disallow로 고르고 Bot Preference Sync를 켜면 돼요. Cloudflare 문서에 나온 학습 차단 예시를 돌려 보니 GPTBot은 막히고 OAI-SearchBot은 열려 있었어요.

**Training을 Block으로 고르지는 마세요.** 2026년 9월 15일부터 Block은 구글봇과 빙봇에도 적용돼서, 구글과 빙 검색에서도 빠질 수 있어요.

## 4. 1월 15일 전에 Cloudflare에서 정할 것은?

Share site and page insights를 켜 둘지 끌지만 정하면 돼요. 이 설정은 내 사이트에 어떤 페이지가 있고, 열리는지, 바뀌었는지를 참여하는 검색과 AI 서비스에 알려 줘요. 위치는 Agent Readiness, Overview 순서예요.


| 궁금한 것     | 공식 설명                                                     |
| --------- | --------------------------------------------------------- |
| 언제 켜지나    | 기존 사이트는 2027년 1월 15일부터. 2026년 12월 8일부터 가입한 새 사이트는 가입할 때부터 |
| 무엇을 나누나   | 페이지 주소, 페이지가 열리는지, 바뀌었는지, 요청 수와 요청이 온 국가 등                |
| 무엇은 안 나누나 | 글, 이미지, 파일, 방문자의 IP, 쿠키, 계정                               |
| 끄려면       | 기존 사이트는 1월 15일 전에 끄면 아무것도 나누지 않아요. 나중에도 켜고 끌 수 있어요        |
| 이미 나눈 것은  | 끄더라도 되돌리지 않아요                                             |


비공개로 만드는 중인 사이트라면 한 가지를 더 보세요. 이 설정이 켜져 있으면 Cloudflare의 확인 봇(Cloudflare-Verifier)은 "모든 봇 막기" 줄을 따르지 않아요. 빼려면 설정을 끄거나, robots.txt나 보안 규칙에서 Cloudflare-Verifier를 이름으로 막아야 해요.

## Cloudflare 설정을 켜도 왜 ChatGPT 검색에 안 나오나요?

페이지가 있다고 알려 주는 것과 봇이 들어와서 읽게 하는 것은 다른 일이기 때문이에요. Cloudflare의 새 설정은 앞쪽만 해 줘요. robots.txt가 모든 봇을 막은 사이트는 페이지 주소는 알려질 수 있어도 OAI-SearchBot이 글을 읽으러 들어오지 못해요.

Cloudflare도 "찾는 것이 색인은 아니다"라고 적어 두었어요. 색인은 검색에 쓰려고 저장해 두는 일이에요. 2026년 7월에 시작한 시범의 결과가 10월에 나왔어요. Cloudflare 네트워크의 약 1%만 참여했는데, OpenAI가 전에 못 봤던 페이지를 수억 개 찾아 색인했다고 해요. 하지만 내 사이트의 방문자가 얼마나 늘지는 약속하지 않아요.

## robots.txt 10가지를 돌린 결과

아래는 10가지를 모두 돌린 결과예요. 검색 봇은 OAI-SearchBot, 학습 봇은 GPTBot이고 첫 화면 기준이에요.


| robots.txt에 적은 것                   | 검색 봇             | 학습 봇 |
| ---------------------------------- | ---------------- | ---- |
| 파일이 비어 있음                          | 열림               | 열림   |
| GPTBot만 막음                         | 열림               | 막힘   |
| ChatGPT-User만 막음                   | 열림               | 열림   |
| 모두에게 `/admin`만 막음                  | 열림               | 열림   |
| 모든 봇을 전부 막음                        | 막힘               | 막힘   |
| AI 봇 목록을 통째로 막음                    | 막힘               | 막힘   |
| 전부 막고 OAI-SearchBot만 허용            | 열림               | 막힘   |
| `/admin`을 막고 OAI-SearchBot 허용 줄 추가 | 열림(`/admin`까지)   | 열림   |
| `/admin`을 두 묶음에 모두 적음              | 열림(`/admin`은 막힘) | 열림   |
| Cloudflare가 붙여 준 학습 차단 목록(문서 예시)   | 열림               | 막힘   |


## 해 보니

AI 봇을 막을 때 ChatGPT 검색까지 막히는지는 이름 하나 차이였어요. 학습용 GPTBot만 막으면 검색은 그대로 열려 있었거든요. 가장 뜻밖이었던 건 허용 줄을 더했다가 `/admin`까지 열린 경우예요. 아쉬운 점은 robots.txt와 Cloudflare를 다 열어도 언제 검색에 나올지 알 수 없다는 거예요.

## 자주 묻는 질문

### Q. Cloudflare 무료 요금제에서 AI 학습은 막고 ChatGPT 검색에는 나오게 할 수 있나요?

네. 무료 요금제도 검색과 학습을 따로 고를 수 있어요. 학습용 GPTBot은 막고, 검색용 OAI-SearchBot은 robots.txt와 AI Crawl Control 두 곳에서 모두 열어 두세요. 학습을 막을 때는 Block 대신 Disallow를 고르세요. Block은 구글봇과 빙봇까지 막아요. 그리고 열어 둔다고 꼭 나오는 건 아니에요.

### Q. Share site and page insights를 끄면 ChatGPT 검색에서 빠지나요?

끄는 것만으로 봇이 막히지는 않아요. 허용한 봇은 계속 들어올 수 있어요. 새 페이지를 찾는 데 도움이 되는 정보를 안 보낼 뿐이에요.

### Q. robots.txt를 고쳤는데 ChatGPT 검색에 바로 안 나와요.

OpenAI는 바뀐 robots.txt를 검색 쪽 시스템이 반영하기까지 약 24시간이 걸릴 수 있다고 해요. 하루 뒤에 꼭 나온다는 뜻은 아니에요. 그동안 3번의 Cloudflare 차단도 확인하세요.

### Q. GPTBot과 OAI-SearchBot 차이는 뭔가요?

GPTBot은 AI 학습에 쓸 글을 모으고, OAI-SearchBot은 ChatGPT 검색에 보여 줄 사이트를 찾아요. OpenAI 문서에 두 설정은 서로 따로라고 적혀 있어서, GPTBot만 막아도 검색은 막히지 않아요.

## 출처

- [OpenAI 봇 안내(OAI-SearchBot, GPTBot, ChatGPT-User)](https://developers.openai.com/api/docs/bots.md)
- [Cloudflare 발표: Making sites using Cloudflare easier to find](https://blog.cloudflare.com/ai-discovery/)
- [Cloudflare 문서: Share site and page insights](https://developers.cloudflare.com/agent-readiness/features/page-insights/)
- [Cloudflare 문서: AI Crawl Control에서 봇 관리하기](https://developers.cloudflare.com/ai-crawl-control/features/manage-ai-crawlers/)
- [Cloudflare 문서: 관리형 robots.txt](https://developers.cloudflare.com/bots/additional-configurations/managed-robots-txt/)
- [Cloudflare 변경 기록: 검색/에이전트/학습 따로 고르기](https://developers.cloudflare.com/changelog/post/2026-07-01-ai-traffic-options/)
- [OpenAI 도움말: ChatGPT 검색에 사이트가 나오려면](https://help.openai.com/en/articles/9237897-searching-the-web-with-chatgpt)
- [Cloudflare 문서: AI Crawler and Agent access policies](https://developers.cloudflare.com/bots/additional-configurations/block-ai-bots/)
- [Cloudflare 발표: 9월 15일부터 바뀐 Block과 Disallow](https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/)
- [Cloudflare 발표: OpenAI와 한 시범 결과](https://blog.cloudflare.com/cloudflare-openai-discovery-agentic-web/)
- [robots.txt 표준 RFC 9309](https://www.rfc-editor.org/rfc/rfc9309.html)

&nbsp;
