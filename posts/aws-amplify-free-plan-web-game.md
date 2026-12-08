# AWS Amplify 무료 플랜 조건 정리, 3D 웹게임은 한 달 몇 명까지 버틸까

> 디벨로그에서 쓴 글 · 2026-12-08
>
> https://develog.develrocket.com/@wnqudgus1234/aws-amplify-free-plan-web-game

AWS Amplify의 새 무료 플랜(Basic)은 웹 호스팅, PostgreSQL 데이터베이스, 로그인을 월 $0에 묶은 요금제입니다. AWS가 2026년 11월 30일(미국 시간) re:Invent에서 발표했고, 기간 제한이 없다고 밝혔습니다.

실제 3D 웹게임 하나로 계산해 보면, 한 달에 처음 오는 사람 약 2만 4천 명(하루 약 800명)까지 무료 한도 안에 들어갑니다. 먼저 바닥나는 건 용량이 아니라 파일 요청 수입니다.

## AWS Amplify 무료 플랜(Basic)에서 주는 것


| 항목                     | Basic 한도 (월)                 |
| ---------------------- | ---------------------------- |
| 가격                     | $0, 기간 제한 없음, 인원당 요금 없음      |
| 앱                      | 최대 25개 (앱마다 환경 2개)           |
| 백엔드 (PostgreSQL + 로그인) | 최대 2개                        |
| 데이터베이스                 | 브랜치당 1GB (계정 전체 2GB-월)       |
| 전송량                    | 100GB                        |
| CDN 요청                 | 100만 건                       |
| 컴퓨트                    | 5 vCPU-시간 (빌드와 서버 렌더링이 같이 씀) |
| 백엔드 컴퓨트                | 백엔드마다 100 BCU-시간             |


유료는 Pro가 월 $20(팀 전체 정액), Pro Plus가 월 $45입니다.

## 3D 웹게임 올리면 한 달 몇 명까지 버틸까

계산에 쓴 게임은 제가 만든 3D 웹게임 "지하철 출근길 브라더스"입니다. 서버 없이 브라우저에서만 도는 게임이고, 지금은 다른 무료 호스팅에 올라가 있습니다. 브라우저로 처음 열 때 받는 양을 재 봤습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683609534-k8gr8h/subway-commute-bros-lobby.jpg)

> 계산에 쓴 3D 웹게임. 캐릭터 20명이 지하철에서 개찰구까지 달리는 게임입니다


| 잰 것                      | 값             |
| ------------------------ | ------------- |
| 빌드 결과 폴더                 | 3.8MB, 파일 54개 |
| 처음 접속할 때 실제로 받는 양 (압축 후) | 약 2.15MB      |
| 처음 접속할 때 파일 요청 수         | 41번           |


이걸 무료 한도에 넣으면 이렇게 나옵니다. 처음 오는 사람 1명이 첫 접속 1번입니다.


| 한도            | 계산             | 한 달 첫 접속      | 하루         |
| ------------- | -------------- | ------------- | ---------- |
| 전송량 100GB     | 100GB / 2.15MB | 약 4만 6천 번     | 약 1,500번   |
| CDN 요청 100만 건 | 100만 / 41      | **약 2만 4천 번** | **약 800번** |


두 한도 중 먼저 닿는 쪽에서 멈추니까, 이 게임은 요청 수 때문에 한 달 약 2만 4천 번이 끝입니다.

AWS 문서는 CDN 요청을 "CDN이 앱을 위해 처리한 요청"이라고만 정의합니다. 여기서는 파일 하나를 받는 요청 하나를 1건으로 셌습니다. 검색 로봇 같은 봇이 들어온 요청도 같이 세고, AWS 방화벽(WAF)이 막은 요청은 세지 않습니다.

계산하면서 알게 된 것:

- **파일 개수가 용량보다 먼저 막힙니다.** 3D 웹게임은 모델 / 텍스처 파일이 많아서 요청이 빨리 쌓입니다.
- **파일을 20개 정도로 묶으면 두 한도가 비슷해집니다.** 100만 / 20 = 5만 번이라 전송량 한도(약 4만 6천 번)와 거의 같아집니다.
- **다시 오는 사람은 보통 덜 씁니다.** 브라우저에 남은 파일은 다시 받지 않을 수 있어서, 위 숫자는 모두 처음 오는 사람 기준으로 잡았습니다.
- **한 번 접속해서 여러 판 하는 건 상관없습니다.** 게임 파일은 처음 한 번만 받습니다.

## 한도를 넘으면 돈이 나가나요

Amplify 요금은 안 나갑니다. Basic은 돈 대신 멈춥니다. AWS 요금 페이지에 "Amplify never bills you on Basic"이라고 써 있습니다.

- 전송량이나 CDN 요청 수를 넘으면 사이트 자체가 멈춥니다. 문서 표현은 "Your website stops serving when usage exceeds the allowance"입니다.
- 한도는 달력 기준 한 달이라, 다음 달이 되면 저절로 다시 뜹니다. 그 전에 유료 플랜으로 올려도 다시 뜹니다.
- 50% / 80% / 100%가 되면 알림을 보내 줍니다.
- 단, 내 도메인 DNS(Route 53)나 로그(CloudWatch 무료 5GB 초과)처럼 Amplify 밖의 AWS 서비스는 따로 요금이 붙습니다.

게임 홍보 글이 한 번 터지면 그달은 게임이 안 열릴 수 있다는 뜻입니다.

## 7일 안 쓰면 멈춘다는 게 무슨 말인가요

데이터베이스와 로그인(백엔드)을 붙였을 때 이야기입니다.

- 5분 동안 요청이 없으면 백엔드가 잠들고, 다음 요청이 오면 몇 초 만에 깨어납니다.
- Basic에서는 7일 동안 아무도 안 쓰면 백엔드가 일시 중지됩니다. 이때는 요청이 와도 안 깨어나고, `aws amplifygen3 backend resume --app 앱이름` 명령으로 직접 다시 켜야 합니다(몇 분 걸림).
- 그달 백엔드 컴퓨트(100 BCU-시간)를 다 써도 백엔드가 멈춥니다. 이때도 다음 달에 저절로 켜지지 않고 직접 다시 켜야 합니다.

백엔드 없이 게임 파일만 올린 앱은 이 7일 규칙 대상이 아닙니다. 문서는 "Amplify pauses backends after 7 days of inactivity"라고 백엔드만 말합니다.

랭킹 / 로그인이 있는 게임을 포트폴리오로 걸어 두면, 채용 담당자가 2주 뒤에 열었을 때 그 기능이 안 돌 수 있습니다.

## 서울 리전이 있나요

없습니다. 처음 열린 리전은 9곳이고, 아시아는 도쿄 / 뭄바이 / 시드니입니다.

- 정적 파일(게임 파일)은 전 세계 CDN으로 나갑니다.
- 데이터베이스와 서버 렌더링은 정해진 리전에서 돕니다. 새 가입 방식으로 한국 주소를 넣으면 첫 프로젝트 리전이 시드니로 정해진다고 AWS 계정 문서에 나와 있습니다.
- 기존 Amplify Hosting(지금도 운영 중)에는 서울 리전이 있습니다. 새 Amplify와 헷갈리기 쉬우니 검색할 때 날짜를 보세요.

## 카드 없이 가입되나요

사람마다 다릅니다. 저는 카드를 내라고 했습니다.

AWS는 9월에 새 가입 방식을 열었고, 구글 / 애플 / 깃허브 / 아마존 계정으로 가입할 수 있습니다. AWS 블로그에는 "For most new customers, no credit card is required"라고 써 있습니다. 대부분은 카드가 필요 없다는 뜻이지, 모두 그렇다는 말은 아닙니다.

직접 가입해 보니 결제 정보 입력 화면이 나왔습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796683609538-a8zce6/aws-signup-card-required.png)

> 가입 중 나온 결제 정보 화면. 확인용으로 $1을 3~5일 잡아 두고, 유료 플랜으로 올리기 전에는 청구하지 않는다고 써 있습니다. AWS 가입 문서에도 같은 내용이 있습니다

카드가 없으면 여기서 더 갈 수 없습니다. 그래서 이 글은 게임을 직접 올려 본 글이 아니라, 실제 게임을 재서 공식 한도로 계산한 글입니다.

하나 더 있습니다. AWS 프리 티어 안내에는 Free plan 계정이 만든 지 6개월이 지나거나 크레딧을 다 쓰면 저절로 닫힌다고 써 있습니다. Amplify Basic의 "기간 제한 없음"과 이 규칙이 어떻게 맞물리는지는 문서에 없습니다. 6개월 넘게 쓸 생각이라면 가입 전에 확인해 보세요.

## 어떻게 세팅하나요 (공식 문서 기준)

아래는 2026-12-08 공식 문서에 나온 순서입니다. 저는 카드 단계에서 멈춰서 직접 해 보지는 못했습니다.

**1. 가입**

1. AWS 새 가입 페이지(signin.aws.amazon.com/signup)를 엽니다.
2. 이메일을 넣거나 구글 / 애플 / 깃허브 / 아마존 중 하나로 로그인합니다.
3. 이름, 이메일 인증 코드, 비밀번호, 연락처를 넣습니다.
4. 사람에 따라 결제 정보 화면이 나옵니다.

**2. 콘솔로 올리기 (Git 없이)**

1. Amplify 콘솔에서 Create app을 누릅니다.
2. Upload code를 고르고, 빌드한 결과 폴더를 .zip으로 묶어 올립니다. index.html이 zip 맨 위에 있어야 합니다.
3. 앱 이름을 넣고, Root directory는 `./` 그대로 둡니다.
4. Create and Deploy를 누르면 보통 `앱이름.amplify.app` 주소가 나옵니다. 같은 이름이 이미 있으면 뒤에 임의 문자가 붙으니 화면에 나온 주소를 쓰세요.

콘솔에서 zip을 올릴 때 빌드를 건너뛰는지는 문서에 나와 있지 않습니다.

**3. 명령어로 올리기 (빌드 없이)**

AWS CLI v2 최신 버전(2.43.0 이상)이 필요합니다. `aws amplifygen3 help`가 되면 됩니다.

```bash
aws amplifygen3 create --name my-game
aws amplifygen3 deploy --app my-game --prebuilt dist --env production
```

`--prebuilt`는 내 컴퓨터에서 이미 빌드한 폴더를 그대로 올리는 옵션입니다. 이때 Amplify는 설치 / 빌드 명령을 돌리지 않습니다. `--env`를 빼면 미리보기 환경에 올라갑니다.

기본 `amplify.app` 주소는 바꿀 수 없습니다. 내 도메인은 Basic에서도 연결할 수 있습니다.

## 다른 무료 플랜과 비교


| 서비스                               | 가격            | 전송량 / 요청                | DB / 로그인           | 안 쓰면 멈춤            | 한도 넘으면                  | 상업 이용      |
| --------------------------------- | ------------- | ----------------------- | ------------------ | ------------------ | ----------------------- | ---------- |
| AWS Amplify Basic                 | $0, 기간 제한 없음  | 월 100GB / 100만 건        | DB 1GB / 로그인 포함    | 백엔드만 7일 뒤 정지       | 사이트 멈춤, 다음 달 재개         | 금지 문구 못 찾음 |
| Vercel Hobby                      | $0            | 월 100GB / 100만 건        | 외부 연동(Marketplace) | 못 찾음               | 정지, 30일 뒤 직접 복구         | 개인 / 비상업용만 |
| Supabase Free                     | $0, 프로젝트 2개   | egress 5GB / API 무제한    | DB 500MB / MAU 5만  | 1주 뒤 정지(Studio 복구) | 알림 뒤 서비스 제한             | 금지 문구 못 찾음 |
| Cloudflare Pages (+ Workers Free) | $0, 빌드 월 500회 | 정적 무제한 / Workers 하루 10만 | D1 5GB / 로그인 못 찾음  | 못 찾음               | Workers만 1027 오류, 매일 리셋 | 금지 문구 못 찾음 |
| Firebase Spark                    | $0            | 하루 360MB (저장 10GB)      | DB 1GiB / 로그인 포함   | 못 찾음               | 그달 말까지 사이트 꺼짐           | 금지 문구 못 찾음 |


2026-12-08 각 서비스 공식 요금 / 문서 페이지 기준입니다. "못 찾음"은 공식 페이지에서 해당 내용을 찾지 못했다는 뜻입니다.

같은 게임(처음 접속 2.15MB, 요청 41번)으로 보면:

- **Vercel Hobby**는 숫자가 Amplify Basic과 같아서 결과도 한 달 약 2만 4천 번입니다. 다만 개인 / 비상업용만 됩니다.
- **Cloudflare Pages**는 정적 파일 요청에 한도가 없어서, 서버 없는 웹게임만 올릴 때는 가장 오래 버팁니다.
- **Firebase Spark**는 하루 전송 360MB라 하루 약 170번입니다.
- **Supabase Free**는 웹 호스팅이 아니라 DB / 로그인 쪽이라, 게임 파일은 다른 곳에 올려야 합니다.

## 게임 / 기획 하는 사람은 언제 쓰면 좋을까


| 상황                       | 추천                                               |
| ------------------------ | ------------------------------------------------ |
| 서버 없는 웹게임만 올릴 때          | 요청 수 한도가 있으니 파일을 묶거나, 정적 파일 요청에 한도가 없는 곳과 비교해 보기 |
| 랭킹 / 로그인 / 저장 기능이 있는 웹게임 | Amplify가 의미 있는 경우. DB와 로그인이 한 곳에 있음. 단 7일 멈춤 주의  |
| 기획 포트폴리오, 클릭 프로토타입       | 정적 페이지라 한도 걱정은 거의 없음                             |
| 외주 납품, 늘 켜져 있어야 하는 서비스   | Basic은 맞지 않음. 멈추면 곧 장애                           |


## 출처

- AWS What's New, Reintroducing AWS Amplify for web apps that go live in under a minute (2026-11-30): [https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/](https://aws.amazon.com/about-aws/whats-new/2026/11/reintroducing-aws-amplify-for-web-apps/)
- AWS News Blog (2026-11-30): [https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/](https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/)
- AWS Amplify 요금: [https://aws.amazon.com/amplify/pricing/](https://aws.amazon.com/amplify/pricing/)
- AWS Amplify FAQ: [https://aws.amazon.com/amplify/faqs/](https://aws.amazon.com/amplify/faqs/)
- Amplify 문서, 요금: [https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html)
- Amplify 문서, 백엔드 용량 / 일시 중지: [https://docs.aws.amazon.com/amplify/latest/userguide/backend-capacity.html](https://docs.aws.amazon.com/amplify/latest/userguide/backend-capacity.html)
- Amplify 문서, 할당량(리전): [https://docs.aws.amazon.com/amplify/latest/userguide/quotas-chapter.html](https://docs.aws.amazon.com/amplify/latest/userguide/quotas-chapter.html)
- Amplify 문서, 직접 배포(빌드 없이 올리기): [https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html](https://docs.aws.amazon.com/amplify/latest/userguide/manual-deploys.html)
- AWS CLI, amplifygen3 deploy: [https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/deploy.html](https://docs.aws.amazon.com/cli/latest/reference/amplifygen3/deploy.html)
- AWS 새 가입 방식: [https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html](https://docs.aws.amazon.com/accounts/latest/reference/sign-in-new.html)
- AWS 계정 문서, 프로젝트 리전: [https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html](https://docs.aws.amazon.com/accounts/latest/reference/project-regions.html)
- AWS 블로그, 새 가입 경험 (2026-09-16): [https://aws.amazon.com/blogs/aws/aws-reimagines-the-getting-started-experience/](https://aws.amazon.com/blogs/aws/aws-reimagines-the-getting-started-experience/)
- AWS 프리 티어: [https://aws.amazon.com/free/](https://aws.amazon.com/free/)
- AWS CLI 변경 기록(amplifygen3는 2.43.0부터): [https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst](https://github.com/aws/aws-cli/blob/v2/CHANGELOG.rst)
- Amplify 문서, 시작하기: [https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html](https://docs.aws.amazon.com/amplify/latest/userguide/getting-started.html)
- Amplify 문서, 앱 만들기: [https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-app.html](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-your-app-app.html)
- 기존 Amplify Hosting 리전(서울 포함): [https://docs.aws.amazon.com/general/latest/gr/amplify.html](https://docs.aws.amazon.com/general/latest/gr/amplify.html)
- Vercel Hobby: [https://vercel.com/docs/plans/hobby](https://vercel.com/docs/plans/hobby)
- Vercel 이용 약관(Hobby 비상업): [https://vercel.com/legal/terms](https://vercel.com/legal/terms)
- Supabase 요금: [https://supabase.com/pricing](https://supabase.com/pricing)
- Cloudflare Pages Functions 요금(정적 요청 무료): [https://developers.cloudflare.com/pages/functions/pricing/](https://developers.cloudflare.com/pages/functions/pricing/)
- Cloudflare Workers 요금: [https://developers.cloudflare.com/workers/platform/pricing/](https://developers.cloudflare.com/workers/platform/pricing/)
- Firebase 요금: [https://firebase.google.com/pricing](https://firebase.google.com/pricing)

&nbsp;
