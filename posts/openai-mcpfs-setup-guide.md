# OpenAI mcpfs 사용 방법, MCP 서버를 폴더처럼 ls·cat으로 쓰는 리눅스 데모 직접 빌드해 봤어요

> 디벨로그에서 쓴 글 · 2026-12-08
>
> https://develog.develrocket.com/@wnqudgus1234/openai-mcpfs-setup-guide

> **요약**
>
> - mcpfs(MCP 파일시스템)는 OpenAI가 12월 초에 공개한 오픈소스 도구예요. MCP 서버를 **읽기 전용 폴더**로 마운트해서, 리소스는 파일로 읽고 도구는 셸 명령처럼 실행해요.
> - README 기준 **리눅스 전용**이에요. 맥에서 쓰려면 리눅스 VM이나 `/dev/fuse`가 열린 리눅스 환경이 필요해요.
> - 리눅스 컨테이너에서 `cargo build`는 1분 29초 만에 끝났어요. 마운트는 컨테이너에 `/dev/fuse`가 없어서 안 됐고, 대신 FUSE 없이 도는 테스트 58개가 통과하는 걸 확인했어요.
> - 공식 README가 스스로 "개발자용 데모, 운영용 아님"이라고 적어 뒀어요. 믿을 수 있는 MCP 서버에만 붙여야 해요.
> - 무료(Apache-2.0)예요. 기준: 2026년 12월 6일, 첫 공개 커밋 `48b359f`, 별 1.9k.

2026년 12월 6일, 맥 안의 리눅스 컨테이너(Docker, Debian 12, Rust 1.100.1)에서 mcpfs 첫 공개 커밋 `48b359f`로 직접 해 본 내용이에요.

## mcpfs란?

MCP는 Claude 같은 AI가 다른 프로그램과 데이터를 쓸 수 있게 이어 주는 연결 방식이에요. 보통은 Claude Code나 Cursor 같은 **MCP 클라이언트**가 서버에 붙어서 도구를 불러요.

mcpfs는 이 MCP 서버를 **폴더**로 바꿔요. 마운트하면 이렇게 보여요(README 예시).

```
search
resources/foo/a/b/c
resources/skill/demo/SKILL.md
skills/demo/SKILL.md
skills/demo/references/guide.txt
tools/do_stuff

```

- `resources/`, `skills/` 안의 파일은 `cat`으로 읽어요.
- `tools/` 안의 파일은 실행할 수 있는 Bash 스크립트예요. `tools/do_stuff --foo 7`처럼 부르면 MCP 서버에 실제 호출이 가요.
- 맨 위 `search`로 도구·리소스·스킬을 검색해요.

12월 5일 X에서 이 저장소를 소개한 글이 좋아요 2,234개, 조회 20만 회를 넘겼어요. "MCP 서버를 일반 폴더처럼 쓰고, 도구는 실행 파일, 리소스는 파일이 된다"는 발상이 반응을 얻었어요.

## 맥에서 바로 쓸 수 있나요?

**아니요.** README는 빌드부터 마운트까지 모든 단계를 "on Linux" 기준으로만 적었고, macOS 얘기는 없어요. 마운트 방식이 두 가지인데 둘 다 리눅스 기능이에요.


| 방식         | 실행 파일            | 필요한 것                                     |
| ---------- | ---------------- | ----------------------------------------- |
| 내 컴퓨터에 마운트 | `mcpfs-fusefs`   | 리눅스, `/dev/fuse` 접근, FUSE 3 `fusermount3` |
| VM 안에 넘겨주기 | `mcpfs-virtiofs` | 리눅스 호스트, QEMU 같은 VM의 vhost-user virtio-fs |


맥 사용자는 리눅스 VM을 하나 띄우고 그 안에서 쓰는 게 현실적이에요. 저는 맥에서 Docker 리눅스 컨테이너로 해 봤는데, 빌드는 됐지만 컨테이너에 `/dev/fuse`가 없어서 마운트는 안 됐어요(아래 4번).

## 준비물


| 칸     | 제가 쓴 것                                                       |
| ----- | ------------------------------------------------------------ |
| OS    | Debian 12(bookworm) 컨테이너, aarch64                            |
| Rust  | rustc 1.100.1, cargo 1.100.1                                 |
| 빌드 도구 | C 컴파일러, `pkg-config`, `libssl-dev`(README: OpenSSL 개발 헤더 필요) |
| 마운트용  | `fuse3`(fusermount3), Python 3.11.2(예제 MCP 서버용)              |


```bash
sudo apt-get install -y pkg-config libssl-dev fuse3 python3

```

저장소에 `rust-toolchain` 파일이나 최소 버전 표시는 없어요. `edition = "2024"`라서 오래된 Rust로는 안 될 수 있으니 `rustup update`부터 해 두세요.

## 1. 소스 받기

```bash
git clone --depth 1 https://github.com/openai/mcpfs
cd mcpfs
git log --oneline -1

```

```
48b359f Initial public release

```

커밋이 이것 하나뿐이고 태그(버전)도 없어요. 나중에 바뀌어도 같은 코드로 따라 하려면 `git checkout 48b359f`로 고정하면 돼요.

## 2. 빌드하기

README에 적힌 명령 그대로예요.

```bash
cargo build --workspace --locked --release

```

```
    Updating crates.io index
    Finished `release` profile [optimized] target(s) in 1m 29s

```

실행 파일 세 개가 생겨요.

```
-rwxr-xr-x 2 root root   900536 Dec  6 03:12 target/release/mcpfs
-rwxr-xr-x 2 root root 11936528 Dec  6 03:12 target/release/mcpfs-fusefs
-rwxr-xr-x 2 root root 12012008 Dec  6 03:12 target/release/mcpfs-virtiofs

```


| 파일               | 하는 일                  |
| ---------------- | --------------------- |
| `mcpfs-fusefs`   | 내 리눅스에 FUSE로 마운트      |
| `mcpfs-virtiofs` | VM에 virtio-fs로 넘겨주는 쪽 |
| `mcpfs`          | 도구 실행·검색을 돕는 작은 도우미   |


## 3. 명령 도움말 보기

```bash
target/release/mcpfs-fusefs --help

```

```
mcpfs-fusefs mount SERVER_URI MOUNTPOINT [--resource URI]... [-- PROGRAM ARG...]
mcpfs-fusefs mount MOUNTPOINT --server NAME URI [--resource URI]... [--bearer-token-env VAR] [--command PROGRAM ARG...] [--server NAME URI ...]...

In a named mount, --command consumes arguments up to the next --server.

```

```bash
target/release/mcpfs --help

```

```
mcpfs invoke TOOL_PATH [--pretty] [JSON_OBJECT | -]
mcpfs search SEARCH_SCRIPT [--tools] [--resources] [--skills] QUERY

```

서버 주소는 세 가지 모양을 받아요(README 기준).


| 서버              | 쓰는 모양                                                                  |
| --------------- | ---------------------------------------------------------------------- |
| 원격 HTTP 서버      | `https://host.example/mcp /tmp/mcp`                                    |
| 내 컴퓨터의 stdio 서버 | `stdio:// /tmp/mcp -- program arg1 arg2`                               |
| 서버 여러 개         | `/tmp/mcp --server docs https://… --server local stdio:// --command …` |


## 4. 마운트하려면? (공식 문서 기준)

README의 첫 예시는 OpenAI 공개 문서 MCP 서버를 마운트해요. 마운트는 앞에서 계속 돌기 때문에, 쓰는 건 **다른 터미널**에서 해요.

```bash
mkdir -p /tmp/openai-docs
target/release/mcpfs-fusefs mount https://developers.openai.com/mcp /tmp/openai-docs

```

다른 터미널에서:

```bash
ls /tmp/openai-docs/tools
/tmp/openai-docs/tools/list_api_endpoints --help
/tmp/openai-docs/tools/search_openai_docs --pretty --query 'Responses API streaming' --limit=1
fusermount3 -u -- /tmp/openai-docs

```

마지막 줄이 마운트를 푸는 명령이에요. 마운트 중에는 `mcpfs-fusefs` 실행 파일을 다른 곳으로 옮기면 안 돼요. README에 "Keep the binary at its original path while mounted"라고 적혀 있어요.

### 마운트가 안 될 때: `/dev/fuse`가 없다는 오류

저는 저장소에 들어 있는 예제 MCP 서버(`tests/mcp_server.py`, `fuse-single` 예제가 쓰는 것)를 마운트해 봤어요.

```bash
mkdir -p /tmp/mcp
target/release/mcpfs-fusefs mount stdio:// /tmp/mcp -- python3 tests/mcp_server.py

```

```
mcpfs-fusefs: mounting FUSE filesystem: No such file or directory (os error 2)

```

**이 단계는 안 됐어요. 이유: Docker 컨테이너에** `/dev/fuse` **장치가 없어서예요.** 같은 상자에서 확인한 결과예요.

```
ls: cannot access '/dev/fuse': No such file or directory
/usr/bin/fusermount3

```

`fuse3` 패키지를 깔아서 `fusermount3`는 있는데, 커널 장치 `/dev/fuse`가 컨테이너 안으로 안 들어온 거예요. 일반 리눅스 PC나 리눅스 VM에서는 보통 `/dev/fuse`가 있어요. 컨테이너에서 꼭 해 보려면 `/dev/fuse` 장치를 넘겨주고 권한을 더 줘야 하는데, 저는 시험용 상자의 권한을 넓히지 않았어요.

## 5. 도구는 어떻게 불러요? (공식 문서 기준)

README에 따르면 아래 세 줄은 같은 입력을 보내요. 옵션으로 줘도 되고, JSON으로 줘도 돼요.

```bash
tool=/tmp/openai-docs/tools/search_openai_docs
"$tool" --query 'Responses API streaming' --limit=1
printf '%s\n' '{"query":"Responses API streaming","limit":1}' | "$tool"
"$tool" '{"query":"Responses API streaming","limit":1}'

```

- `--help`를 붙이면 그 도구의 이름·설명·입력 스키마가 나와요. 도구 파일을 텍스트로 열어도 맨 위 주석에 같은 내용이 있어요.
- 결과는 표준 출력으로 나와요. 도구 오류나 잘못된 입력이면 0이 아닌 종료 코드로 끝나요.
- 도구 하나의 help는 64KiB까지예요. 넘으면 `--help`가 짧은 사용법만 보여 줘요.

## 6. FUSE 없이 테스트로 확인하기

마운트를 못 해도, 저장소의 테스트는 대부분 FUSE 없이 돌아요. 테스트가 직접 Python 예제 MCP 서버를 띄워서 "목록 가져오기 → 파일 트리 만들기 → 도구 스크립트 만들기"를 확인해요.

```bash
cargo test --workspace --locked --no-fail-fast

```

실제로 나온 요약이에요(46초 걸림).

```
     Running tests/linux_mount.rs (…)
test result: ok. 0 passed; 0 failed; 1 ignored; …
     Running unittests src/lib.rs (…/mcpfs_ioctl-…)
test result: ok. 5 passed; 0 failed; 0 ignored; …
     Running unittests src/lib.rs (…/mcpfs_vfs-…)
test result: ok. 47 passed; 0 failed; 0 ignored; … finished in 5.38s
     Running unittests src/main.rs (…/mcpfs_virtiofs-…)
test result: ok. 3 passed; 0 failed; 0 ignored; …
     Running tests/vhost_user.rs (…)
test result: ok. 3 passed; 0 failed; 0 ignored; … finished in 6.44s

```

58개 통과, 1개 건너뜀이에요. 건너뛴 하나가 진짜 마운트 테스트예요.

```
test mounted_filesystem ... ignored, requires /dev/fuse and fusermount3

```

테스트 이름만 봐도 무엇을 신경 썼는지 보여요. 몇 개만 옮기면 이래요.

```
test tool::tests::script_starts_with_readable_metadata_comments ... ok
test tool::tests::malformed_options_cannot_turn_into_another_argument ... ok
test tree::tests::paths_are_unique_and_confined ... ok
test tree::tests::prefix_collisions_keep_both_files ... ok
test mcp::tests::stdio_discovery_and_integrity ... ok
test virtiofs_serves_mcp_over_vhost_user ... ok

```

- 도구 스크립트 맨 위에 읽을 수 있는 설명 주석이 붙는지
- 이상한 옵션 값이 다른 인자로 바뀌어 끼어들지 못하는지
- 서버가 보낸 이름이 마운트 폴더 밖 경로를 만들지 못하는지
- 서버 두 개의 이름이 겹쳐도 파일이 둘 다 남는지

### `cargo test`가 HTTP 403으로 실패할 때

처음 돌렸을 땐 47개 중 4개가 실패했어요. 전부 HTTP 테스트였어요.

```
test mcp::tests::streamable_http_session ... FAILED
…
error: unexpected server response: HTTP 403 Forbidden, when send discover request

```

제 시험용 컨테이너는 인터넷을 프록시(`HTTPS_PROXY`)로만 나가게 해 뒀는데, 테스트가 띄운 `127.0.0.1` 서버로 가는 요청까지 프록시로 보내다가 막힌 거예요. 테스트할 때만 내 컴퓨터 주소를 프록시에서 빼니 모두 통과했어요.

```bash
export NO_PROXY=127.0.0.1,localhost,::1 no_proxy=127.0.0.1,localhost,::1
cargo test --workspace --locked --no-fail-fast

```

회사 프록시를 쓰는 환경이라면 같은 일이 생길 수 있어요.

## mcpfs 쓸 때 보안 주의점

설치 전에 공개 원문 코드를 읽어 보게 했어요(서브 에이전트로 GitHub 원문만 읽음). 판정은 **주의**예요. 텔레메트리나, 내가 지정한 서버 말고 다른 곳으로 보내는 요청은 못 찾았어요. 그래도 아래는 꼭 알고 쓰세요.

- **믿을 수 있는 MCP 서버에만 붙이세요.** README 원문은 "mcpfs is a developer demo and is not production ready. Only use it with MCP servers you trust."예요. 마운트하는 순간 서버 목록을 바로 처리하고, 도구 파일을 실행할 때마다 원격 서버에 실제 호출이 가요. 쓰기 성격의 도구라면 원격 상태가 바뀔 수 있어요.
- `stdio://`**는 넘긴 프로그램을 내 권한으로 그대로 실행해요.** 토큰 환경변수(`MCPFS_BEARER_TOKEN` 등)는 자식 프로세스에서 지워 주지만, 나머지 환경변수는 그대로 넘어가요.
- **토큰은** `https://` **주소에만 쓰세요.** README에 "With `http://`, mcpfs sends the token in the clear."라고 적혀 있어요. 토큰 값은 셸 기록에 남지 않게 환경변수로 넘기세요.
- **다른 사용자에게는 안 열려요.** 마운트 옵션에 `allow_other`가 없어서 마운트한 사용자만 폴더에 들어갈 수 있어요.

## 직접 해 보고 느낀 점

- **발상이 단순해서 이해가 빨라요.** "도구 = 실행 파일, 리소스 = 파일"이라 MCP를 처음 보는 사람도 `ls`로 구조를 바로 볼 수 있어요.
- **빌드는 쉬웠어요.** 의존성이 전부 crates.io에 있고 `--locked`라서 첫 빌드가 1분 29초에 끝났어요.
- **맥 사용자에게는 아직 멀어요.** 리눅스 FUSE나 VM이 있어야 해서, 맥에서 Claude Code를 쓰는 분이라면 지금은 기존 MCP 연결 방식이 더 편해요.
- **"데모"라는 말을 진지하게 받아들이세요.** 커밋 하나, 태그 없음, README의 경고까지 보면 지금은 구경하고 배우는 단계예요.

## 자주 묻는 질문

### Q. mcpfs를 맥(macOS)에서 쓸 수 있나요?

README는 리눅스 기준으로만 적혀 있어요. 마운트가 리눅스 FUSE(`/dev/fuse`)나 리눅스 VM의 virtio-fs를 써서, 맥에서는 리눅스 VM 안에서 쓰는 게 현실적이에요.

### Q. mcpfs 마운트가 "No such file or directory (os error 2)"로 실패해요.

`/dev/fuse`가 없을 때 이 오류가 나요. Docker 컨테이너처럼 `/dev/fuse`가 안 보이는 환경이면 마운트가 안 돼요. `ls -la /dev/fuse`로 먼저 확인하세요.

### Q. Claude Code에 MCP 서버를 연결하는 것과 뭐가 달라요?

Claude Code의 MCP 연결은 Claude Code가 직접 서버와 이야기해요. mcpfs는 서버를 폴더로 바꿔서, 셸 명령을 쓸 수 있는 프로그램이면 무엇이든 `ls`, `cat`, 실행으로 쓸 수 있게 해 줘요. 제 생각엔 셸만 쓰는 에이전트나 VM 안에 갇힌 에이전트에 MCP 도구를 넘겨줄 때 쓸모가 있어 보여요.

### Q. 토큰이 필요한 MCP 서버는 어떻게 붙여요?

서버 하나를 마운트할 때는 `MCPFS_BEARER_TOKEN` 환경변수에 토큰을 넣어요. 서버 여러 개를 이름 붙여 마운트할 때는 서버마다 `--bearer-token-env 변수이름`을 줘요. 이때 주소는 꼭 `https://`로 쓰세요.

### Q. 마운트를 어떻게 풀어요?

다른 터미널에서 `fusermount3 -u -- /tmp/openai-docs`처럼 마운트한 폴더를 넣어 실행해요.

### Q. mcpfs `cargo test`가 HTTP 403 Forbidden으로 실패해요.

프록시 환경변수(`HTTPS_PROXY` 등)가 있으면, 테스트가 띄운 `127.0.0.1` 서버로 가는 요청도 프록시로 갈 수 있어요. `NO_PROXY=127.0.0.1,localhost,::1`을 주고 다시 돌리면 제 환경에서는 모두 통과했어요.

## 출처

- [https://github.com/openai/mcpfs](https://github.com/openai/mcpfs) (README, Apache-2.0)
- [https://github.com/openai/mcpfs/tree/main/examples](https://github.com/openai/mcpfs/tree/main/examples) (fuse-single, fuse-multi, qemu-single, qemu-multi 예제)
- [https://modelcontextprotocol.io](https://modelcontextprotocol.io) (MCP 공식 사이트)
- [https://x.com/mathieu_brglt/status/2128986533965525300](https://x.com/mathieu_brglt/status/2128986533965525300) (12월 5일 X 소개 글)

&nbsp;
