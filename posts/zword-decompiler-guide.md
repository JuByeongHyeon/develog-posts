# zword 사용법, 실행 파일을 2초 만에 C 코드로 되돌려 봤어요

> 디벨로그에서 쓴 글 · 2026-12-09
>
> https://develog.develrocket.com/@wnqudgus1234/zword-decompiler-guide

> **요약**
>
> - zword는 실행 파일을 읽어 함수를 찾고 기계어를 C 형태의 의사코드로 바꿔 주는 AI 에이전트용 디컴파일러예요.
> - zword는 `cargo install`로 직접 빌드한 뒤 `zword decompile`로 쓰거나 `zword-mcp setup`으로 Claude Code에 MCP 서버로 붙여요. 2026년 12월 9일 기준 미리 빌드된 파일이 없고, 빌드는 메모리 4GiB에서 6분 안에 끝났어요(2GiB에서는 멈춤).
> - 직접 해 보니 GNU tar 실행 파일의 함수 1,145개를 2초 안팎에 모두 디컴파일했어요. zword는 오픈소스(Apache 2.0)라 무료예요.

zword를 쓰려면 저장소를 받아 `cargo install`로 `zword`와 `zword-mcp`를 빌드한 뒤, 터미널에서 `zword decompile`을 부르거나 `zword-mcp setup`으로 Claude Code에 MCP 서버로 붙이면 돼요. 제가 C로 짠 함수를 컴파일해 실행 파일만 넣어 보니 같은 계산을 하는 C 형태의 코드로 돌아왔고, GNU tar 실행 파일의 함수 1,145개는 2초 안팎에 모두 디컴파일됐어요. 빌드는 메모리 4GiB 리눅스 컨테이너에서 5분 54초 걸렸어요.

![](https://data.develog.develrocket.com/upload/develog/wnqudgus1234/1796768929996-xyex0g/zword-decompiler-guide-1.png)

그림 왼쪽은 제가 쓴 C 코드, 오른쪽은 컴파일한 실행 파일만 zword에 넣어 되살린 코드예요. 2026년 12월 9일에 Docker로 띄운 aarch64(ARM 64비트) 리눅스 컨테이너(메모리 한도 4GiB)에서 해 봤어요. Claude Code 화면에서 zword 도구를 불러 질문하는 단계만 직접 못 해 봤고, 그 부분(6번 마지막 문단)은 공식 문서 기준으로 적었어요.

## zword란?

zword는 실행 파일이나 라이브러리를 읽어서 함수를 찾고, 기계어를 사람이 읽을 수 있는 C 형태의 의사코드로 바꿔 주는 디컴파일러예요. 의사코드는 원래 소스는 아니지만 C처럼 읽히게 되살린 코드예요. 디컴파일러는 컴파일된 프로그램을 거꾸로 소스 코드에 가깝게 되돌리는 도구이고, 이렇게 프로그램 속을 들여다보는 일을 리버스 엔지니어링이라고 해요. zword가 기드라(Ghidra) 같은 기존 디컴파일러와 다른 점은 처음부터 AI 에이전트가 쓰도록 만들었다는 거예요. 터미널용 `zword`와, Claude Code 같은 에이전트가 붙는 MCP 서버 `zword-mcp` 두 개로 나와요. MCP는 Claude 같은 AI가 다른 프로그램을 불러 쓸 수 있게 이어 주는 연결 방식이에요.

zword는 2026년 12월 7일 GitHub에 공개됐고, 이틀 뒤인 12월 9일 기준 별이 1.2천 개를 넘었어요. zword README에는 만든 사람이 CPU 하나로 잰 숫자로, 실행 파일 8개를 통째로 디컴파일하는 데 기드라(Ghidra) 12.2는 40분, zword는 61초가 걸렸다고 나와요.


| 준비물   | 제가 쓴 것                                         |
| ----- | ---------------------------------------------- |
| zword | 0.1.0, 커밋 `13399e6` (12월 7일)                   |
| Rust  | 1.100.1 (1.98 이상 필요)                           |
| C 링커  | gcc 12.2                                       |
| 운영체제  | Debian 12 aarch64 컨테이너 (`rust:1-bookworm` 이미지) |
| 메모리   | 4GiB 한도 (2GiB에서는 빌드 실패)                        |
| 디스크   | 빌드 폴더 900MB                                    |


## 1. zword를 설치하려면?

zword는 2026년 12월 9일 기준 GitHub 릴리스가 없어서, 저장소를 받아 그 폴더에서 `cargo install`로 빌드해요.

```bash
git clone --depth 1 https://github.com/sai2fast/zword
cd zword
cargo install -j 2 --locked --path . --bin zword --bin zword-mcp
zword --version

```

`-j 2`는 동시에 컴파일하는 작업 수를 2개로 묶는 옵션이에요. 공식 설치 명령에는 없는데, 메모리를 아끼려고 붙였어요. 끝나면 이렇게 나와요.

```text
warning: `zword` (lib) generated 18 warnings (run `cargo fix --lib -p zword` to apply 3 suggestions)
    Finished `release` profile [optimized] target(s) in 5m 54s
  Installing /usr/local/cargo/bin/zword
  Installing /usr/local/cargo/bin/zword-mcp
…
zword 0.1.0 (commit 13399e63690f, aarch64-unknown-linux-gnu)

```

경고 18개는 쓰지 않는 함수·필드 같은 컴파일 경고라 빌드는 정상으로 끝났어요. `--bin` 두 개를 빼면 개발자용 도구 세 개까지 같이 깔려요. rustup으로 Rust를 깔았다면 `~/.cargo/bin`에 생기고, 제 컨테이너는 Cargo 폴더가 `/usr/local/cargo`라 그쪽에 생겼어요. Rust 버전 오류나 메모리 부족으로 멈추면 7·8번을 보세요.

## 2. zword로 함수를 찾아 디컴파일하려면?

`zword find-function`으로 함수 위치를 찾고, `zword decompile … --text`로 C 의사코드를 봐요. 시험용으로 글자 점수를 더하는 작은 C 프로그램(score.c)을 `gcc -O1`로 컴파일해서 넣었어요.

```bash
gcc -O1 -o samples/score score.c
zword find-function samples/score word_score --store zword-store
zword decompile samples/score word_score --text --store zword-store

```

`--store`는 분석 결과를 남길 폴더예요. 빼면 지금 폴더의 `.zword`에 남고, 다음 명령에서 다시 써요. find-function은 `word_score`를 주소 `0x854`(파일 안에서 함수가 시작하는 위치)에서 찾았고, 디컴파일할 수 있다(`"decompilable":true`)고 알려 줘요.

decompile 결과는 맨 위 그림 오른쪽과 같아요. 처음과 끝만 옮기면 이래요.

```text
uint64_t word_score(uint64_t x0) {
…
        if (((v4 - 0x61) & 0xff) <= 0x19) {
            v5 = v4 - 0x60;
…
    return (uint64_t)(v1 > 5 ? v6 << 1 : v6);
}

```

원래 코드의 `letter_value` 함수는 gcc가 `word_score` 안에 합쳐 버려서 따로 나오지 않았어요. 소문자 검사는 `0x61`부터 `0x7a`까지(글자 a부터 z까지의 번호) 범위 검사로, `* 2`는 `<< 1`로 바뀌었지만 계산은 원래와 같았어요. 명령마다 0.1초 안에 답이 왔어요.

## 3. zword로 함수 호출 관계를 보려면?

`zword callers`는 이 함수를 부르는 곳을, `zword callees`는 이 함수가 부르는 곳을, `zword find-string`은 문자열을 쓰는 함수를 찾아 줘요.

```bash
zword callers samples/score word_score --store zword-store
zword callees samples/score main --store zword-store
zword find-string samples/score "usage:" --store zword-store

```

세 결과 모두 원래 코드와 맞았어요. `main`이 `word_score`를 한 번 부르고 `printf`·`fprintf`도 부르며, 사용법 문자열 `usage: %s WORD`도 `main`이 써요.

## 4. zword로 함수 이름을 지운(strip) 파일을 디컴파일하려면?

strip으로 함수 이름을 지운 파일은 이름으로 찾을 수 없어서, `zword find-string`으로 함수 주소를 찾은 뒤 그 주소로 디컴파일해요. 같은 파일을 `strip`한 복사본에서 이름으로 불러 봤어요.

```bash
strip -o samples/score-stripped samples/score
zword decompile samples/score-stripped main --text --store zword-store

```

이름으로는 못 찾는다는 `"status":"not_found"`가 나와요. 이름이 지워져 색인에 없을 뿐 함수는 있을 수 있다는 안내도 같이 와요.

`usage:` 문자열로 찾으면 그 문자열을 쓰는 함수가 `0x8d8`에 있다고 알려 줘요. 이름 대신 실행 파일에 남아 있는 예외 처리용 표(unwind table)로 함수의 시작과 끝을 잡았다고 나와요. 그 주소를 넘기면 디컴파일돼요.

```bash
zword find-string samples/score-stripped "usage:" --store zword-store
zword decompile samples/score-stripped 0x8d8 --text --store zword-store

```

```text
uint64_t sub_8d8(uint32_t x0, struct s_8d8_1 *x1) {
…
        fprintf(*(uint64_t*)(g_1ffc8), "usage: %s WORD\012" /* 0x960 */, x1->field_0) /* arguments inferred */;
…
    printf("%s = %d\012" /* 0x970 */, v1, (uint64_t)(uint32_t)sub_854(v1) /* arguments inferred */) /* arguments inferred */;

```

`main`이 `sub_8d8`로, `word_score`가 `sub_854`로 이름만 바뀌었고 내용은 이름이 있는 파일과 같았어요.

## 5. zword로 실행 파일 전체를 한 번에 디컴파일하려면?

`zword sweep-export`가 파일 속 함수를 모두 디컴파일해서 TSV 파일(탭으로 칸을 나눈 표 파일) 하나로 내보내요. 컨테이너에 들어 있던 GNU tar 1.34(aarch64)와, 같은 Debian 패키지의 x86-64판을 받아서 해 봤어요.

```bash
cp /usr/bin/tar samples/tar
zword sweep-export samples/tar --output tar.tsv --store zword-store

```


| 파일                   | 함수    | complete | partial | failed | 걸린 시간(두 번) |
| -------------------- | ----: | -------: | ------: | -----: | ---------- |
| tar (aarch64)        | 1,145 | 1,105    | 40      | 0      | 1.9초, 2.2초 |
| tar (x86-64, strip됨) | 1,186 | 1,142    | 44      | 0      | 2.1초, 2.1초 |


함수를 나눠 푸는 작업자(worker)는 1개였어요. README 표에는 x86-64 tar 함수 1,038개를 0.96초에 끝냈다고 나오는데, CPU 32개 컴퓨터에서 잰 숫자이고 tar 빌드도 달라요. TSV 한 줄에는 주소, 상태, 의사코드, 추가 정보가 차례로 들어 있어요. 의사코드는 base64(글자를 영문·숫자로 바꿔 적는 방식)라 풀어야 읽혀요.

## 6. zword를 Claude Code에 MCP로 연결하려면?

zword를 Claude Code에 붙이려면 `zword-mcp setup --client claude-code`를 실행하면 돼요. `zword-mcp setup`은 설치된 AI 도구를 찾아 설정에 zword를 넣어 주니, 먼저 `--print`로 무엇을 바꿀지 보고 필요한 도구만 `--client`로 골라요.

```bash
zword-mcp setup --print
zword-mcp setup --client claude-code

```

빈 `.claude`·`.cursor` 폴더만 만든 가짜 홈 폴더에서 돌려 봤어요. `--print`는 이렇게 보여 주기만 하고, 앞뒤로 파일 목록을 비교해 보니 하나도 만들지 않았어요.

```text
zword-mcp setup (dry run: nothing is written)
…
  tools        compact: 22 tools, 75 KB of tool descriptions in the client
…
Claude Code: /work/project/.mcp.json: would add entry zword
…
Cursor: /work/fakehome/.cursor/mcp.json: would add entry zword

```

`--client claude-code`로 실제로 넣으면 실행한 폴더의 `.mcp.json`에 `zword` 항목이 생기고, `zword-mcp`를 stdio로 띄우면서 `--store`·`--import-root`·`--tools compact` 옵션을 붙여요.

```json
{
  "mcpServers": {
    "zword": {
      "args": [
        "--store",
        "/work/fakehome/zword/store",
        "--import-root",
        "/work/fakehome/zword/samples",
        "--tools",
        "compact"
      ],
      "command": "/usr/local/cargo/bin/zword-mcp",
      "type": "stdio"
    }
  }
}

```

setup은 `~/zword/store`(분석 결과)와 `~/zword/samples`(분석할 파일을 넣는 곳) 폴더도 만들어요. 모든 프로젝트에서 쓰려면 setup이 출력해 주는 `claude mcp add --scope user …` 명령을 따로 돌려요.

서버가 제대로 뜨는지는 MCP 첫 인사(initialize)와 도구 목록(tools/list) 요청을 직접 보내 확인했고, 서버 이름 `zword-mcp`와 버전 0.1.0이 돌아왔어요. setup이 넣는 `--tools compact`는 도구 22개만 올리고 나머지는 `discover_tools`로 찾아 쓰게 해요. 이 옵션 없이 서버를 띄우면 기본값이 all이라 도구 166개(설명 323KB)가 한꺼번에 올라와요.

Claude Code를 다시 켠 뒤 분석할 파일을 `~/zword/samples`에 넣고 「decompile main in 파일이름」처럼 물으면 돼요.

## 7. zword 빌드 중 Rust 버전 오류가 나면?

Rust 버전 때문에 zword 빌드가 멈추면, 이미 깔린 1.98 이상 Rust 이름을 `RUSTUP_TOOLCHAIN`에 넣고 다시 빌드하면 돼요. zword 저장소에는 Rust 1.98.1을 쓰라는 고정 파일(`rust-toolchain.toml`)이 있어서, 처음 빌드할 때 rustup이 그 버전을 내려받으려고 해요. 인터넷이 되면 알아서 깔리지만, 내려받을 수 없는 환경이면 이렇게 멈춰요.

```text
info: syncing channel updates for 1.98.1-aarch64-unknown-linux-gnu
error: could not download file from 'https://static.rust-lang.org/dist/channel-rust-1.98.1.toml.sha256' …

```

`rustup toolchain list`로 깔린 이름을 확인해 넣어요. 고정 파일 안에도 이 방법이 적혀 있어요.

```bash
rustup toolchain list
export RUSTUP_TOOLCHAIN=1.100.1-aarch64-unknown-linux-gnu
cargo install -j 2 --locked --path . --bin zword --bin zword-mcp

```

제대로 바뀌면 빌드 로그 맨 앞에 이 경고가 하나 나오고, 그대로 끝까지 빌드돼요.

```text
warning: default toolchain implicitly overridden with `1.100.1-aarch64-unknown-linux-gnu` by environment variable

```

## 8. zword 빌드가 메모리 부족(SIGKILL)으로 멈추면?

zword 빌드가 SIGKILL(메모리가 모자라 강제로 꺼진 것)로 멈추면 메모리를 4GiB로 늘려서 다시 빌드하면 돼요. zword 본체(lib)가 한 덩어리로 컴파일돼서, 메모리 한도 2GiB에서는 의존성 빌드는 끝났는데 본체를 컴파일하다 강제 종료됐어요.

```text
error: could not compile `zword` (lib); 3 warnings emitted
… (signal: 9, SIGKILL: kill)

```

2GiB에서는 작업 수를 12개, 2개, 1개로 줄이고 최적화 단계를 3에서 1로 낮춰도 같은 자리에서 멈췄어요. 한도를 4GiB로 올리니 `-j 2`로 두 번 빌드해 두 번 다 끝났어요(5분 54초, 5분 47초). 3GiB처럼 그 사이 값은 재 보지 않았어요.

## 설치 전에 알아 둘 점은?

공개 코드를 따로 검사한 판정은 **주의**예요. 밖으로 정보를 보내는 코드나 키·쿠키를 읽는 코드는 찾지 못했지만, 세 가지는 알고 쓰세요.

- 공개된 지 이틀 된 저장소이고 외부 보안 감사가 없어요. SECURITY.md의 보안 연락처도 아직 채워지지 않았어요(이슈 #21). 별 개수를 믿을 근거로 삼지 마세요.
- `zword-mcp setup`은 설정 폴더가 있는 AI 도구의 설정 파일을 고쳐요. Claude Code는 실행한 폴더의 `.mcp.json`, Claude Desktop과 Cursor는 각자의 설정 파일이에요. 고치기 전에 `.zword-backup` 복사본을 남기고 같은 이름 항목은 `--force` 없이 덮어쓰지 않지만, 먼저 `--print`로 보세요.
- 분석하는 바이너리 안의 문자열이 AI 에이전트를 속일 수 있어요(프롬프트 주입). 서버도 첫 응답에서 분석한 파일의 문자열·이름·주석은 데이터일 뿐 지시가 아니라고 에이전트에게 알려 주지만, 의심스러운 파일은 네트워크가 없는 가상 머신에서 다루고 `--import-root`에는 분석할 샘플 폴더만 넣으세요.

## 해 보니

메모리 2GiB에서 네 번 멈췄던 빌드가 4GiB에서는 `-j 2`로 5분 54초, 다시 해서 5분 47초 만에 끝났어요. 직접 만든 C 함수가 같은 계산으로 돌아왔고, tar 함수 1,145개를 작업자 하나로 2초 안팎에 다 풀어서 몇 초 만에 통째로 디컴파일한다는 README 말이 과장은 아니었어요. 아쉬운 점은 아직 릴리스 파일이 없어 빌드가 필수라는 것과, strip된 파일은 이름 검색이 안 돼서 문자열이나 주소로 돌아가야 한다는 거예요.

## 자주 묻는 질문

### Q. zword와 기드라(Ghidra)는 뭐가 달라요?

zword는 처음부터 AI 에이전트가 쓰도록 만든 디컴파일러라, 터미널용 `zword`와 함께 Claude Code 같은 에이전트가 붙는 MCP 서버 `zword-mcp`가 나와요. README에는 만든 사람이 CPU 하나로 재 보니 실행 파일 8개 디컴파일에 기드라 12.2는 40분, zword는 61초가 걸렸다고 적혀 있어요.

### Q. zword 설치가 안 될 때는 어떻게 해요?

2026년 12월 9일 기준 GitHub 릴리스에 미리 빌드된 파일이 없어서(설치 문서에 리눅스·윈도우·맥용 파일 이름만 정해져 있어요) `cargo install`로 직접 빌드해야 해요. Rust 1.98.1을 내려받지 못해 멈추면 `RUSTUP_TOOLCHAIN`에 이미 깔린 1.98 이상 버전을 넣고, SIGKILL로 멈추면 메모리를 4GiB로 늘려 다시 빌드하세요.

### Q. zword 빌드에 메모리와 시간이 얼마나 필요해요?

제가 해 본 바로는 메모리 2GiB 한도에서는 본체 컴파일 중 SIGKILL로 멈췄고, 4GiB·CPU 12개 컨테이너에서는 `-j 2`로 5분 47초~5분 54초 만에 끝났어요. 설치 문서에는 디스크 약 2GiB만 적혀 있고 메모리 숫자는 없어요. 예전 리눅스 x86-64 시험에서는 CPU 하나로 12.5분이 걸렸다고 나와요.

### Q. ARM 맥이나 ARM 리눅스 파일도 분석돼요?

README 지원 목록에 AArch64(arm64e 포함)가 있고, 저도 aarch64 리눅스 실행 파일로 해 봤어요. x86-64, RISC-V, MIPS 등도 목록에 있어요.

### Q. find-function 결과에 partial이 붙는데 실패한 건가요?

아니에요. 파일 안에 분석이 닿지 않은 바이트(제 시험 파일은 2040바이트)가 있다는 표시이고, 찾은 함수는 `"decompilable":true`로 나와 디컴파일됐어요.

## 출처

- zword 저장소: [https://github.com/sai2fast/zword](https://github.com/sai2fast/zword)
- zword README 원문: [https://raw.githubusercontent.com/sai2fast/zword/main/README.md](https://raw.githubusercontent.com/sai2fast/zword/main/README.md)
- 설치 문서: [https://raw.githubusercontent.com/sai2fast/zword/main/docs/install.md](https://raw.githubusercontent.com/sai2fast/zword/main/docs/install.md)
- Rust 버전 고정 파일: [https://raw.githubusercontent.com/sai2fast/zword/main/rust-toolchain.toml](https://raw.githubusercontent.com/sai2fast/zword/main/rust-toolchain.toml)
- setup 코드: [https://raw.githubusercontent.com/sai2fast/zword/main/src/bin/zword_mcp/setup.rs](https://raw.githubusercontent.com/sai2fast/zword/main/src/bin/zword_mcp/setup.rs)
- 보안 연락처 이슈 #21: [https://github.com/sai2fast/zword/issues/21](https://github.com/sai2fast/zword/issues/21)

&nbsp;
