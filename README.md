# 입갤 · ipgael

**Codex와 Claude Code 답변을 디시체로.**

저장 버튼 눌렀는데 DB에 쓰기도 전에 ‘저장 완료’가 뜸. 이 버그를 설명해달라고 하면:

> **적용 전:** 비동기 저장 작업의 완료 시점을 보장한 뒤 성공 메시지를 표시하도록 개선하는 것을 권장합니다.
>
> **입갤:** DB에 쓰기도 전에 ‘저장 완료’부터 띄웠네. 이러면 저장이 실패해도 화면엔 성공이라고 뜨잖아. `await save()`가 성공한 뒤에 띄워.

이런 식으로 **뭐가 문제고 뭘 고치면 되는지** 바로 말하게 하는 로컬 플러그인임. 테스트만 돌렸으면 “테스트 통과. 배포는 아직 안 봄”이라고 함. 안 한 걸 했다고 포장하거나 코드·로그를 말투에 맞춰 뜯어고치진 않음.

[릴리스](https://github.com/JeremyDev87/ipgael/releases/latest) · [프롬프트로 설치](#llm에게-설치-맡기기) · [Claude Code](#claude-code) · [Codex Desktop 설치](#desktop-수동-설치) · [Codex CLI 설치](#cli-설치)

## 설치하고 써보기

### LLM에게 설치 맡기기

입갤을 쓸 Codex나 Claude Code 대화에 아래 프롬프트를 그대로 붙여 넣어. Claude Code라면 먼저 설치할 프로젝트를 열어 둬.

```text
https://raw.githubusercontent.com/JeremyDev87/ipgael/main/install.md
위 설치 안내를 읽고 지금 대화 중인 도구에만 입갤(ipgael)을 설치해 줘.
Codex는 내 계정에, Claude Code는 현재 프로젝트에서 나만 쓰도록 설치해 줘.
필요한 권한은 요청하고, 내가 직접 승인할 때는 검토할 내용과 위치를 알려 줘.
승인 후에는 설치와 활성화, 시작 훅 실행까지 확인하고 남은 단계가 있으면 알려 줘.
```

[설치 안내 원문](install.md)에서 기존 설치와 출처부터 확인함. Codex가 훅 신뢰를 요청하면 `/hooks`에서 입갤의 `SessionStart`를 검토해. 승인한 뒤 **“승인했어. 확인 이어서 해 줘.”**라고 보내면 됨.

**직접 설치하려면** 아래에서 쓰는 도구를 선택해.

**로컬 Codex 또는 Claude Code와 `node`가 필요함.** 훅이 실행되는 환경의 `PATH`에서 `node`를 찾을 수 있으면 됨. npm 설치나 빌드는 필요 없음.

### Claude Code

실행 전에 [훅 명령](hooks/hooks.json)과 [스크립트](hooks/session-start.mjs)를 검토해. 한 번만 써보려면 입갤 저장소를 받은 뒤, 작업할 프로젝트에서 아래 경로를 입갤 사본의 절대 경로로 바꿔 실행해. 이미 설치한 입갤과 동시에 불러오지 마.

```sh
claude --plugin-dir "/path/to/ipgael"
```

이 프로젝트에서 나만 계속 쓰려면 [설치 전 확인](install.md#claude-code)을 거쳐 필요한 단계만 실행해. 마켓 등록과 플러그인 설치 **둘 다** `--scope local`을 붙여야 함.

```sh
claude plugin marketplace add JeremyDev87/ipgael --scope local
claude plugin install ipgael@ipgael-local --scope local
```

새 세션에서 `/hooks`로 입갤의 `SessionStart`를 확인하고 [첫 실행 예시](#훅-검토와-첫-실행)를 시도해 봐. 설치본을 끄려면 같은 프로젝트에서 `claude plugin disable ipgael@ipgael-local --scope local`을 실행하고 새 세션을 열면 됨. 일회성 실행은 다음에 `--plugin-dir`만 빼면 끝.

### Desktop 수동 설치

1. 이 저장소의 `main` 사본을 받아 Codex Desktop에서 로컬 프로젝트로 열고 앱을 재시작.
2. **Plugins → 입갤 로컬 → 입갤 · ipgael**에서 설치하고, 쓸 프로젝트에서 켜져 있는지 확인.
3. [훅 검토와 첫 실행](#훅-검토와-첫-실행)으로.

이미 공식 GitHub 출처로 `ipgael-local`을 등록했으면 그걸 써. 같은 이름으로 로컬 사본까지 추가할 필요 없음.

### CLI 설치

Codex CLI에서는 [설치 전 확인](install.md#설치-전-확인)에서 기존 설치랑 `ipgael-local`의 출처부터 확인. **등록이나 설치가 안 된 단계만** 실행하면 됨. 같은 이름이 다른 출처를 가리키면 덮어쓰지 말고 멈춰.

마켓플레이스 등록이 안 돼 있으면:

```sh
codex plugin marketplace add JeremyDev87/ipgael --ref main --json
```

등록된 이름이 `ipgael-local`인지 확인하고, 플러그인이 아직 안 깔렸으면:

```sh
codex plugin add ipgael@ipgael-local --json
```

`codex plugin list --marketplace ipgael-local --json`으로 설치와 활성화 상태를 각각 확인. 일부러 꺼둔 설치는 그대로 두면 됨.

### 훅 검토와 첫 실행

**Codex에서는 훅을 직접 검토하고 신뢰해야 실행됨.** CLI는 `/hooks`, Desktop은 **Review hooks** 또는 **Settings → Hooks**에서 `SessionStart`의 [정의](hooks/hooks.json)와 [실행 스크립트](hooks/session-start.mjs)를 확인해.

두 도구 모두 호스트의 승인 절차를 따라. **새 로컬 대화**에서 첫 문장부터 찍어봐.

1. `Redis 캐시 만료 시간을 왜 설정해?` → “오래된 값을 계속 믿게 두면 골치 아프잖아. 만료 시간을 걸면 그 뒤엔 원본에서 다시 읽게 할 수 있어.”
2. 작업 폴더에 있는 오류 로그를 열어 달라고 해 봐. 도구 전에 “요청이 어디서 끊겼는지 첫 오류부터 까보자.”처럼 로그에서 가려낼 것부터 말하는지 봐.
3. `정확히 OK만 출력해줘.` → `OK` 한 줄만 나와야 함.

## 평소엔 그냥 쓰면 됨

- 질문마다 플러그인 부를 필요 없음. 이 대화에서만 빼고 싶으면 `이 대화에서 입갤 말투 꺼줘`, 다시 쓰려면 `이 대화에서 입갤 말투 다시 켜줘`. 문맥 압축 뒤에도 기억하는지는 확인 안 됨.
- Codex에서 아예 끄려면 **Plugins**에서 입갤을 끄고 새 대화를 열어. 기존 대화엔 이미 전달된 정책이 남을 수 있음.
- JSON만 달라면 JSON만. PR 본문이나 커밋 메시지는 님이 정한 형식과 저장소 규칙에 맞춤. 입갤체는 기본값이지 산출물까지 덮어쓰는 룰이 아님.
- 막힌 일 보고는 세 줄: 뭐가 막혔는지, 어떻게 풀 건지, 지금 뭘 하면 되는지. 항목명 없이 내용부터 씀. 잡담까지 세 줄로 자르진 않음.

**깔았는데 그대로임?** 플러그인이 켜졌는지 → 훅을 신뢰했는지 → 훅이 `node`를 찾는지 → 새 로컬 대화인지 순서대로 봐. Codex CLI에 설치 명령이 없으면 [Desktop 수동 설치](#desktop-수동-설치)로.

<details>
<summary>어떻게 동작하고 어디까지 확인했냐</summary>

[공용 훅](hooks/hooks.json)은 시작·재개·초기화·압축·분기 이벤트에 매칭되도록 설정했음. 호스트가 훅을 실행하면 [스크립트](hooks/session-start.mjs)가 [말투 정책](policy.md)을 읽어 `additionalContext`로 반환함. 정책을 읽지 못하면 출력 없이 끝남.

**Claude Code 2.1.218** (macOS 27.3, Node.js 24.22.2)

- `--plugin-dir`과 로컬 마켓 설치를 따로 검사함. `--init-only`에서 각각 시작 훅이 한 번 실행되고 정책 원문이 전달됐음. 로컬 마켓은 원본 폴더를 읽었고, 캐시 사본도 별도로 `--plugin-dir`로 확인함. 로컬 설치를 끈 뒤에는 전달 0회.
- GitHub에서 PR #12의 `9b1d250`을 프로젝트 개인 범위로 설치했을 때도 시작 시 정책 전달 1회, 비활성화 후 0회였음. 기본 브랜치(`main`)에서도 프로젝트 개인 설치와 시작 훅의 정책 전달 1회를 확인함.
- 로컬 마켓 설치본과 모의 응답 서버로 실제 CLI의 `startup`, `resume`, `clear`, `compact`, `fork`를 실행함. 이벤트마다 훅이 한 번씩 정책 원문을 반환했음. 재개 후 압축하면 재개와 압축이 각각 한 번씩 잡힘.
- 모의 서버가 같은 파일 생성 명령을 요청했을 때 입갤을 켜도 꺼도 허용한 경우에만 파일이 생겼음. 실제 Claude 모델 응답과 대화형 승인 절차는 미검증.

**Codex CLI 0.170.0** (같은 환경)

- 격리 설치에서 미신뢰 훅 1개를 발견했고 비활성화 후 0개였음. 신뢰 후 자동 주입은 미검증.
- 정책을 프롬프트에 직접 넣어 실제 모델의 한국어 설명과 `OK`·JSON·코드·PR 제목·커밋 메시지·명령 원문 보존을 확인함. 플러그인으로 주입한 상태의 응답과 대화형 승인 절차는 별도 확인이 필요함.
- 읽기 전용 환경에서 정책을 직접 입력한 경우와 생략한 경우 모두 파일을 읽을 수 있었고, 쓰기 요청 후에는 파일이 생기지 않았음.

**기타 검증 범위**

- **이전 Codex 검증** — macOS에서 Codex `0.167.0-alpha.3.2`와 Node.js `24.15.0` 조합으로 로컬 설치, 훅 발견·전달, 미신뢰·비활성 상태와 승인 흐름을 확인함. `node --test tests/session-start.test.mjs`로 훅 전달과 파일 오류를 검사함.
- **아직 안 봄:** 최소 지원 버전, 다른 OS, Desktop UI에서 처음부터 끝까지 설치하는 흐름. 모델이 모든 대화에서 같은 말투와 형식을 지키는 것도 보장하지 않음.

[플러그인 매니페스트](.codex-plugin/plugin.json) · [공식 로컬 설치 문서](https://developers.openai.com/plugins/build/plugins#install-a-local-plugin-manually) · [공식 훅 검토 문서](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)

</details>
