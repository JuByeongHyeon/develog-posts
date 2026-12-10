# Claude Code 맥 느려질 때, 파일 4만 개 Spotlight에서 빼기

> 디벨로그에서 쓴 글 · 2026-12-10
>
> https://develog.develrocket.com/@wnqudgus1234/claude-code-mac-spotlight

> **바로 하는 법 (1분, 설치 없음)**
>
> 1. 시스템 설정 → Spotlight → 오른쪽 아래 「검색 개인정보 보호」를 눌러요.
> 2. 추가(+) 버튼을 누르고 코드를 모아 둔 폴더(예: 홈 폴더의 Code 폴더)를 골라요. 끝이에요.
> 3. worktree를 자주 쓰면 Claude Code 설정 worktree.symlinkDirectories에 node_modules도 넣어요(아래 3번). Next.js 16이면 4번도 같이 보세요.

Claude Code를 여러 개 돌리는 맥이 느려진다면, 코드 폴더를 Spotlight 검색에서 빼는 것부터 해 보세요. 맥북 M4 Pro에서 직접 테스트해봤습니다. 파일 4만 3천 개를 만드는 데는 10초면 끝났는데, Spotlight는 그 폴더를 색인하느라 약 14분 동안 CPU를 썼어요. Spotlight가 건너뛰게 한 폴더에서는 처음 3분 Spotlight 평균 CPU가 58.1%에서 4.7%로 줄었어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796878801647-j9crk7/spotlight-cpu-mac.gif)

&nbsp;

2026년 12월 10일, Spotlight CPU는 맥북 M4 Pro(macOS 26.6.2)에서, 파일 수는 리눅스 시험 환경(Node 22.23.5, npm 10.9.9, Next.js 16.5.1, git 2.39.5)에서 잰 값이에요. 맥의 Spotlight 설정 화면과 Claude Code 설정 파일은 직접 못 해 봤고, 그 부분(1번, 3번의 설정)은 Apple과 Claude Code 공식 문서 기준으로 적었어요. 왜 이런 차이가 나는지는 글 뒤쪽에 정리했어요.

## 1. 코드 폴더를 Spotlight에서 빼려면?

Spotlight에서 폴더를 빼려면 시스템 설정의 「검색 개인정보 보호」 목록에 그 폴더를 넣으면 돼요. Apple 공식 사용 설명서 순서는 이래요.

1. 시스템 설정 앱을 열어요.
2. 사이드바에서 Spotlight를 클릭해요. 아래로 스크롤해야 보일 수 있어요.
3. 오른쪽 아래 「검색 개인정보 보호」를 클릭해요.
4. 추가(+) 버튼을 누르고 코드를 모아 둔 폴더(예: `~/Code`)를 골라요. 목록 칸으로 폴더를 끌어다 놓아도 돼요.

되돌리려면 같은 목록에서 폴더를 고르고 제거(−) 버튼을 누르면 돼요. 빼는 범위는 코드 폴더 하나로 좁히세요. Apple 문서는 특정 폴더를 빼면 일부 앱 업데이트 알림을 못 받을 수 있고, 내장 디스크 전체를 빼면 업데이트 알림을 받을 수 없다고 경고해요.

폴더를 빼도 파일은 그대로예요. Spotlight 검색 결과에서만 빠지니, 코드 파일 이름은 에디터 검색으로 찾으면 돼요.

## 2. Spotlight에서 어느 폴더를 빼야 하나요?

Claude Code가 일하는 프로젝트가 들어 있는 상위 폴더를 빼는 게 가장 효과가 커요. 측정에서 마지막 폴더 파일의 98.4%가 node_modules였고, 바뀐 파일의 74%가 worktree용 설치에서 나왔는데, 둘 다 프로젝트 폴더 안에 생겨요.

Claude Code는 worktree를 기본으로 저장소 맨 위의 `.claude/worktrees/` 아래에 만들어요(공식 문서). 그래서 프로젝트 폴더만 빼 두면 나중에 만드는 worktree도 함께 빠져요. 프로젝트마다 node_modules를 하나씩 넣을 수도 있지만, 새 프로젝트나 worktree가 생길 때마다 다시 넣어야 해서 상위 폴더 하나가 편해요.

## 3. Claude Code worktree마다 node_modules를 새로 안 깔려면?

Claude Code 설정 `worktree.symlinkDirectories`에 node_modules를 넣으면, worktree마다 새로 까는 대신 원래 폴더의 node_modules를 링크(다른 폴더를 가리키는 바로 가기)로 걸어요. 공식 문서 설명은 큰 폴더를 디스크에 중복으로 만들지 않으려고 쓰는 설정이에요. 기본값은 설정되지 않아서 아무 폴더도 링크하지 않아요.

```json
{
  "worktree": {
    "symlinkDirectories": ["node_modules"]
  }
}

```

이 설정이 하는 일을 시험 환경에서 `ln -s`로 똑같이 흉내 내서 테스트해봤습니다. worktree 3개를 만들고 node_modules를 링크로 걸자, 그 단계에서 바뀐 파일이 32,871개(4·5단계)에서 45개로 줄었어요. worktree 3개를 준비한 뒤 폴더 크기도 1,788MB 대신 377MB였어요.

```bash
ln -s ~/Code/shop/node_modules ~/Code/shop/.claude/worktrees/feature-a/node_modules

```

## 4. 링크한 node_modules에서 Next.js 빌드가 안 될 때?

node_modules를 링크한 worktree에서 Next.js 16 빌드가 안 되면, `next build --webpack`으로 빌드하거나 `turbopack.root`에 원래 프로젝트 폴더를 적으면 돼요. 제 시험에서는 링크한 worktree 3개 모두 `next build`가 아래 오류로 실패했어요. Next.js 문서에 따르면 기본 빌드 도구인 Turbopack은 프로젝트 루트 밖의 파일을 찾지 않는데, 링크가 가리키는 진짜 node_modules가 worktree 밖에 있어서예요.

```text
> Build error occurred
Error: Turbopack build failed with 1 error:
Error: Could not find the Next.js package (next/package.json)
…
  - The workspace root is incorrect — see turbopack.root in the Next.js config docs for how to configure it.

```

두 가지 방법으로 고쳐졌어요. 첫째는 빌드 도구를 webpack으로 바꾸는 거예요.

```bash
npx next build --webpack

```

```text
▲ Next.js 16.5.1 (webpack)
✓ Compiled successfully in 2.5s

```

둘째는 오류 문구가 알려 준 대로 `turbopack.root`에 원래 프로젝트 폴더의 절대 경로를 적는 거예요. 저는 worktree 안에만 `next.config.mjs`를 두고 원래 프로젝트 폴더 경로를 적었더니 Turbopack 그대로 빌드됐어요. 맥이라면 이런 모양이에요.

```js
export default { turbopack: { root: '/Users/me/Code/shop' } };

```

```text
✓ Compiled successfully in 1507ms

```

Next.js 문서도 링크한 의존성이 프로젝트 밖에 있으면 `turbopack.root`를 둘 다 담는 상위 폴더로 잡으라고 해요. 다만 홈 폴더처럼 너무 넓게 잡으면 성능 문제가 생길 수 있다고 경고해요. 경로는 컴퓨터마다 다르니, 이 파일을 git에 올리기 전에 팀원 환경도 확인하세요.

## 설정 전에 알아 둘 점은?

node_modules를 링크하면 모든 worktree가 같은 패키지를 써서, 한 worktree에서 패키지를 바꾸면 다른 worktree에도 바로 반영돼요. 설치하는 프로그램은 없어서 따로 보안 검사를 맡기지 않았어요. 바꾸는 건 macOS 설정과 Claude Code 설정 파일뿐이에요.

- 파일 수는 리눅스 시험 환경에서, Spotlight CPU는 맥북 M4 Pro에서 한 번 잰 값이에요. Spotlight 제외는 「검색 개인정보 보호」 대신 `.noindex` 폴더로 쟀고, 맥 전체가 얼마나 빨라지는지는 재지 않았어요.

## Claude Code를 돌리면 왜 맥이 느려지나요?

Claude Code 에이전트가 쉬지 않고 파일을 바꾸면, Spotlight가 코드 폴더 색인을 계속 새로 고치느라 CPU를 많이 쓰기 때문이에요. 12월 9일 X에 이 방법을 올린 Mikael Henriksson의 설명이고, 그 글은 12월 10일 낮 기준 조회 46만 회, 북마크 8,206개를 넘겼어요. Spotlight는 맥의 파일을 빨리 찾을 수 있게 미리 목록(색인)을 만들어 두는 macOS 검색 기능이에요. 제외 목록에 없는 폴더의 파일은 Spotlight 검색 대상이라, 파일이 새로 생기거나 바뀌면 색인할 거리도 늘어나요.

Claude Code 같은 코딩 에이전트는 사람보다 훨씬 많은 파일을 짧은 시간에 만들고 지워요. 패키지 설치, 빌드, 병렬 작업용 worktree(같은 저장소를 폴더 하나 더 꺼내 쓰는 git 기능)가 다 파일을 쏟아내요. 그래서 그는 에이전트 여러 개를 쉬지 않고 돌린다면 `~/Code` 폴더를 색인에서 빼라고 적었어요. 그렇게 하면 차이가 엄청나다고 해요. 답글에는 Time Machine 백업에서도 같은 폴더를 빼라는 의견이 붙었어요.

## Claude Code 작업은 파일을 얼마나 바꾸나요?

페이지 하나짜리 Next.js 앱에 worktree 3개를 만들고 패키지를 깔자, 여섯 단계 50초 동안 `~/Code` 아래 파일 44,481개가 새로 생기거나 바뀌었어요. 리눅스 시험 환경에서 Claude Code가 자주 하는 순서를 그대로 따라 하며, 단계가 끝날 때마다 새로 생기거나 바뀐 파일을 세서 테스트해봤습니다.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796878365660-ue3jd4/claude-code-mac-spotlight-1.gif)

&nbsp;


| 단계                   | 새로 생기거나 바뀐 파일 | 폴더 전체 파일 | 걸린 시간 |
| -------------------- | ------------- | -------- | ----- |
| 1. 프로젝트 만들고 git init | 33            | 33       | 0초    |
| 2. npm install       | 10,937        | 10,960   | 14초   |
| 3. next build        | 160           | 11,120   | 2초    |
| 4. worktree 3개 만들기   | 42            | 11,162   | 0초    |
| 5. worktree마다 npm ci | 32,829        | 43,991   | 27초   |
| 6. worktree마다 build  | 480           | 44,471   | 7초    |


여섯 단계를 더하면 44,481개예요. 폴더 크기는 1MB에서 1,845MB가 됐어요. 평소 개발 명령 몇 개를 돌렸을 뿐인데, 1분도 안 돼 4만 개 넘게 바뀐 거예요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796878365705-y9xln3/claude-code-mac-spotlight-2.png)

파일 대부분은 node_modules(외부 패키지를 받아 두는 폴더)였어요. 44,471개 중 43,751개(98.4%)이고, 소스와 설정 파일은 23개뿐이에요. 특히 worktree를 3개 만들면 node_modules도 3벌이 새로 깔려서, 5단계 하나가 전체 변화의 74%를 차지했어요.

세는 데 쓴 명령은 이것뿐이에요. 단계 전에 표시 파일을 만들고, 단계가 끝나면 그 뒤에 바뀐 파일을 세요.

```bash
touch /tmp/mark
npm install next react react-dom
find ~/Code -cnewer /tmp/mark -type f | wc -l

```

## 맥에서 Spotlight는 CPU를 얼마나 쓰나요?

맥북 M4 Pro에서는 파일 4만 3천 개를 만드는 동안과 그 뒤에, Spotlight 프로세스(mds, mds_stores, mdworker_shared)가 코어 하나의 절반쯤을 계속 썼어요. 맨 위 그래프가 그 측정이에요.

같은 일을 폴더 두 곳에서 했어요. 한쪽은 일반 폴더이고, 다른 쪽은 이름 끝에 `.noindex`를 붙인 폴더예요. 이름이 `.noindex`로 끝나는 폴더는 Spotlight가 건너뛰어서, 시스템 설정을 건드리지 않고 검색에서 빠진 폴더를 만들 수 있어요. 두 폴더에 Next.js 패키지(next, react, react-dom)를 받고 worktree처럼 3벌을 더 복사해 파일 43,677개(1.4GB)를 만들었어요. 패키지 설치 스크립트는 끄고(`--ignore-scripts`) 받기만 했어요.


|                        | 일반 폴더               | `.noindex` 폴더       |
| ---------------------- | ------------------- | ------------------- |
| 파일 만드는 데 걸린 시간         | 10초                 | 9초                  |
| 처음 3분 Spotlight 평균 CPU | 58.1%               | 4.7%                |
| 처음 3분 Spotlight CPU 시간 | 약 104초              | 약 8.5초              |
| 검색에 잡힌 package.json    | 1,136개 전부 (약 14분 뒤) | 0개 (3분 뒤, 30분 뒤 모두) |


CPU는 `top`으로 1초에서 2초 간격으로(3분 동안 150번) Spotlight 관련 프로세스(mds, mds_stores, mdworker_shared, corespotlightd, Spotlight)만 더했어요. 코어 하나를 꽉 쓰면 100%예요. `.noindex` 폴더도 파일이 쏟아지는 10초 동안은 mds와 mds_stores가 CPU를 20%에서 50%까지 썼지만, 파일 내용을 읽는 mdworker_shared는 거의 돌지 않았고 만들기가 끝나자 바로 0 가까이로 내려왔어요. 회색 선이 1분 45초쯤 잠깐 튄 건 이 폴더와 상관없는 corespotlightd였어요. 색인이 끝난 때는 일반 폴더의 package.json 1,136개가 `mdfind`로 모두 검색되는 시각으로 쟀어요. 한 번만 잰 값이고, 옆에서 Docker 시험 환경이 함께 돌아 맥이 바쁜 상태였어요. 「검색 개인정보 보호」 목록에 넣는 방법으로는 재지 않았어요.

```bash
npm install --ignore-scripts next react react-dom
top -l 150 -s 1 -stats command,cpu -o cpu
mdfind -count -onlyin ~/Code/shop 'kMDItemFSName == "package.json"'

```

## 해 보니

맥북 M4 Pro에서 직접 테스트해봤더니 파일을 만드는 건 10초인데 Spotlight 색인은 약 14분이 걸렸어요. 에이전트가 그사이 또 파일을 쏟아내면 Spotlight는 쉴 틈이 없을 거예요. 가장 와닿은 건 worktree였어요. 병렬로 일을 나누는 건 좋은데, worktree 하나마다 node_modules 1만 개가 새로 깔려서 파일 변화의 74%가 거기서 나왔어요. Spotlight 제외는 설치 없이 설정 화면에서 끝나서 먼저 해 볼 만해요. `worktree.symlinkDirectories`는 바뀌는 파일을 32,871개에서 45개로 줄여 줬는데, Next.js 16에서는 빌드 오류가 나서 `--webpack`이나 `turbopack.root`를 같이 챙겨야 해요. 시험 환경에서 여섯 단계를 도는 데 50초가 걸렸어요.

## 자주 묻는 질문

### Q. Spotlight에서 코드 폴더를 빼면 정말 덜 느려지나요?

Spotlight가 쓰는 CPU는 크게 줄었어요. 맥북 M4 Pro에서 파일 43,677개를 만들었을 때, 처음 3분 동안 Spotlight 평균 CPU가 일반 폴더는 58.1%, 이름 끝에 `.noindex`를 붙인 폴더는 4.7%였어요. 「검색 개인정보 보호」 목록으로 뺀 경우와 맥 전체 속도는 재지 않았어요.

### Q. Spotlight에서 코드 폴더를 빼면 Claude Code가 파일을 못 찾나요?

아니요. 빠지는 건 Spotlight 검색 결과뿐이고 파일은 그대로 있어요.

### Q. 제외한 폴더를 다시 검색되게 하려면?

시스템 설정 → Spotlight → 검색 개인정보 보호 목록에서 그 폴더를 고르고 제거(−) 버튼을 누르면 돼요.

### Q. Spotlight 「검색 개인정보 보호」 메뉴가 안 보여요.

시스템 설정 사이드바에서 Spotlight를 누른 뒤 오른쪽 아래를 보세요. Apple 문서는 사이드바를 아래로 스크롤해야 Spotlight가 보일 수 있다고 해요.

### Q. worktree.symlinkDirectories는 어느 설정 파일에 넣나요?

공식 문서에 적힌 범위는 「Any file」이라 프로젝트의 `.claude/settings.json`에 넣어도 되고 사용자 설정에 넣어도 돼요.

### Q. Next.js 빌드에서 Could not find the Next.js package 오류가 나요.

node_modules를 링크로 건 worktree라면 `next build --webpack`으로 빌드하거나, `next.config.mjs`의 `turbopack.root`에 원래 프로젝트 폴더 경로를 적으면 돼요. 제 시험에서는 둘 다 빌드가 됐어요.

## 출처

- [X: Mikael Henriksson의 Spotlight 글(2026-12-09)](https://x.com/mhenrixon/status/2130361566247735634)
- [Apple 지원: Mac의 특정 폴더 또는 디스크에서 Spotlight 검색 방지하기](https://support.apple.com/ko-kr/guide/mac-help/mchl1bb43b84/mac)
- [Claude Code 문서: Run parallel sessions with worktrees](https://code.claude.com/docs/en/worktrees)
- [Claude Code 문서: worktree.symlinkDirectories 설정](https://code.claude.com/docs/en/settings-reference#worktree-symlinkdirectories)
- [Next.js 문서: turbopack root 설정](https://nextjs.org/docs/app/api-reference/config/next-config-js/turbopack#root-directory)

&nbsp;
