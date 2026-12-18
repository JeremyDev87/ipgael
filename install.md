# LLM용 입갤 설치 안내

사용자가 설치를 요청한 경우에만 진행하세요. 현재 대화 중인 도구가 Codex라면 [Codex](#codex), Claude Code라면 [Claude Code](#claude-code) 절차만 실행하세요. 대상 도구나 프로젝트를 확인할 수 없으면 먼저 물어보세요. 문서 열람만으로는 설치하거나 권한을 변경하지 마세요.

## 권한 요청과 재개

1. 설치할 사용자와 작업 폴더를 확인하세요. Codex는 현재 사용자 범위, Claude Code는 현재 프로젝트의 개인 범위입니다. 두 도구 모두 설치할 필요는 없습니다.
2. 호스트가 네트워크나 쓰기 승인을 요구하면 실행할 명령, 공식 출처(`JeremyDev87/ipgael`), 변경 범위를 설명하고 해당 작업에 필요한 권한만 요청하세요. 승인되면 중단된 단계의 상태부터 다시 조회하고 빠진 작업만 실행하세요. 거절되면 해당 작업을 중단하고 남은 단계를 알려 주세요.
3. 설치가 끝나면 [훅 검토와 설치 확인](#훅-검토와-설치-확인)까지 진행하세요. 로그인이 필요하면 사용자에게 해당 도구의 로그인 화면에서 직접 인증하도록 안내하세요. 비밀번호나 토큰을 채팅으로 받지 마세요.
4. 기존 설정과 의도적으로 꺼 둔 플러그인은 보존하세요. 관리자 권한, 포괄적인 명령 허용, 신뢰 우회 옵션, 신뢰 기록 직접 변경은 사용하지 마세요. 도구 업데이트·제거·재설치는 이 절차에 포함되지 않습니다.

## Claude Code

일회성 요청이면 검토한 입갤 사본의 절대 경로를 사용해 [한 세션만 실행](README.md#claude-code)하고 마켓 등록과 설치는 건너뛰세요. 지속 설치는 대상 프로젝트에서 현재 사용자에게만 적용합니다. 아래 절차를 마친 뒤 Codex 절차는 건너뛰세요.

1. 대상 프로젝트에서 다음 명령으로 지원 옵션과 설치 상태를 확인하세요.

   ```sh
   claude --version
   node --version
   claude plugin marketplace add --help
   claude plugin install --help
   claude plugin marketplace list --json
   claude plugin list --json
   ```

2. 두 명령 모두 `--scope local`을 지원하고 훅에서 `node`를 찾을 수 있어야 합니다. 조회 실패, 동일 이름의 다른 출처, 출처나 범위가 불명확한 경우 중단하세요. 기존 사용자·팀 설정이나 비활성화 상태는 바꾸지 마세요.
3. `ipgael-local`이 없을 때만 `claude plugin marketplace add JeremyDev87/ipgael --scope local`을 실행하세요. 목록을 다시 읽고 GitHub 출처가 `JeremyDev87/ipgael`인지 확인하세요. 등록된 로컬 사본과 GitHub 출처를 구분하세요.
4. 설치가 없을 때만 `claude plugin install ipgael@ipgael-local --scope local`을 실행하세요. `claude plugin list --json`에서 ID, `scope: local`, 대상 프로젝트 경로, 활성 상태를 확인하세요. 설치 경로의 `.claude-plugin/plugin.json`, `hooks/hooks.json`, `hooks/session-start.mjs`, `policy.md`를 확인하세요.
5. [훅 검토와 설치 확인](#훅-검토와-설치-확인)으로 이동하세요.

[Claude Code 설치 범위와 명령](https://code.claude.com/docs/en/plugins/cli-reference) · [호스트별 검증 환경과 한계](README.md#평소엔-그냥-쓰면-됨)

## Codex

현재 사용자 계정의 로컬 Codex에 설치합니다.

### 설치 전 확인

사용자가 실제로 쓸 Codex 실행 환경에서 도구와 옵션을 확인하세요.

```sh
codex --version
node --version
codex plugin marketplace list --help
codex plugin marketplace add --help
codex plugin list --help
codex plugin add --help
```

검증한 환경은 macOS의 Codex `0.167.0-alpha.3.2`, Node.js `24.15.0`입니다. `node`는 훅 실행 환경의 `PATH`에 있어야 합니다. 최소 Node.js 버전은 미확인이며 npm 설치나 빌드는 필요 없습니다. 도구가 없거나 필수 옵션이 지원되지 않으면 CLI 설치를 멈추고 확인 결과를 보고하세요. 지원되는 Codex Desktop이 있다면 [수동 설치](README.md#desktop-수동-설치)를 안내할 수 있습니다. [공식 CLI 문서](https://learn.chatgpt.com/docs/cli/reference#codex-plugin)

같은 이름으로 발견되는 프로젝트 마켓플레이스와 계정에 등록된 출처를 구분할 수 있도록, 가능하면 `ipgael` 체크아웃 밖에서 목록을 확인하세요.

```sh
codex plugin marketplace list --json
codex plugin list --marketplace ipgael-local --json
```

| 확인 결과 | 처리 |
| --- | --- |
| `ipgael-local`이 `github.com/JeremyDev87/ipgael`의 Git 마켓플레이스로 확인됨 | 기존 등록을 재사용하세요. 목록이 ref를 제공하면 `main`인지도 확인하세요. |
| 같은 `ipgael-local` 이름이 다른 저장소, 로컬 사본, 다른 ref를 가리키거나 출처를 확인할 수 없음 | 기존 등록을 보존하고 충돌 내용을 보고한 뒤 중단하세요. Desktop 수동 설치에서도 같은 이름의 두 출처를 동시에 사용하지 마세요. |
| 공식 출처의 `ipgael@ipgael-local`이 현재 사용자 범위에 이미 설치됨 | 설치 사본과 `enabled` 상태를 확인해 보고하세요. 의도적으로 비활성화된 설치는 그대로 유지하세요. |
| 정상 조회 결과에 등록 또는 설치가 없음 | 확인된 단계만 아래에서 진행하세요. |
| 목록 조회 실패, 결과 해석 실패 또는 설치 범위 불명확 | 미설치로 간주하지 말고 확인할 항목을 보고한 뒤 중단하세요. |

마켓플레이스 목록의 `marketplaceSource`와 `root`를 확인하세요. 저장소 주소는 GitHub 축약형 또는 Git URL로 보일 수 있습니다. 플러그인 목록의 `source`가 `local`이면 마켓플레이스 사본 안의 상대 경로라는 뜻이므로, 그 값만으로 GitHub 출처를 판단할 수 없습니다. `installed` 목록의 `pluginId`와 설치 상태를 보고, `available`에만 있는 항목은 아직 설치되지 않은 것입니다.

### 필요한 단계만 실행

1. 마켓플레이스가 아직 없고 출처 충돌이 없을 때 등록하세요.

   ```sh
   codex plugin marketplace add JeremyDev87/ipgael --ref main --json
   ```

   명령 성공과 `marketplaceName`이 `ipgael-local`인지 확인하세요. `installedRoot`가 등록한 사본을 가리키는지 확인하고 목록을 다시 조회하세요. 이미 동일 출처가 등록되어 있다면 이 단계를 건너뜁니다.

2. 공식 출처를 확인했고 사용자 설치가 없을 때 설치하세요.

   ```sh
   codex plugin add ipgael@ipgael-local --json
   ```

   명령 성공, `pluginId`가 `ipgael@ipgael-local`인지, `installedPath`가 현재 사용자의 Codex 저장소 아래 실제 사본인지 확인하세요. 설치 사본의 `.codex-plugin/plugin.json`, `hooks/hooks.json`, `hooks/session-start.mjs`, `policy.md`를 확인하고 `codex plugin list --marketplace ipgael-local --json`을 다시 읽으세요. 기존 설치는 목록과 Codex가 표시하는 설치 경로를 대조해 재사용하세요. [공식 목록 출력 문서](https://learn.chatgpt.com/docs/cli/reference#codex-plugin)

## 훅 검토와 설치 확인

먼저 **설치된 사본**의 `hooks/hooks.json`, `hooks/session-start.mjs`, `policy.md`를 공식 출처와 대조하세요. 입갤의 `SessionStart`가 하나만 등록되고, Node.js가 설치 폴더의 스크립트를 실행해 말투 정책을 읽고 `additionalContext`로 반환하는지 확인하세요. 출처가 다르거나 예상하지 않은 명령이 있으면 실행과 신뢰 요청을 중단하세요.

- **Codex** — 훅이 새로 등록됐거나 변경됐다면 실행 명령과 검토 결과를 사용자에게 보여 주세요. 사용자가 CLI의 `/hooks` 또는 Desktop의 **Review hooks**나 **Settings → Hooks**에서 입갤의 `SessionStart`를 직접 검토하고 신뢰 여부를 선택하도록 안내하세요. 이미 신뢰한 동일 훅이면 다시 요청하지 마세요. [공식 훅 신뢰 절차](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)
- **Claude Code** — 대상 프로젝트에서 새 세션을 열고 `/hooks`로 입갤의 `SessionStart`를 확인하세요. 프로젝트 신뢰나 플러그인 승인 화면이 나오면 해당 폴더와 출처를 사용자에게 알려 주고 직접 결정하도록 하세요. Codex의 훅 신뢰 절차를 적용하지 마세요. [공식 훅 안내](https://code.claude.com/docs/en/hooks)

사용자가 승인 후 돌아오면 같은 호스트와 범위에서 설치 목록과 활성 상태를 다시 읽으세요. 재설치하지 말고 새 세션에서 훅 실행 기록을 확인하세요. 직접 볼 수 없는 화면은 사용자에게 해당 항목의 상태만 물어보세요. 훅 목록에 보인다는 사실만으로 실행 성공을 판단하지 마세요.

[첫 실행 예시](README.md#훅-검토와-첫-실행)로 한국어 설명과 정확히 `OK`만 출력하는지 확인하세요. **설치 범위, 활성화, 권한·신뢰, 훅 실행, 실제 응답**을 구분해 보고하세요. 확인하지 못한 항목은 이유와 이어서 할 작업을 적고, 설치 사본은 그대로 두세요.
