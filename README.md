# RADCNS 플러그인 목록 (radcns-dev)

RADCNS 사내에서 쓰는 Claude Code 플러그인을 한 곳에서 받아 설치하기 위한 마켓플레이스입니다. 이 저장소에는 목록(`.claude-plugin/marketplace.json`)만 있고, 플러그인 각각은 GitHub 조직 `radcns-dev` 밑의 자기 저장소에 있습니다.

## 들어 있는 플러그인

플러그인마다 자기 저장소가 있고, 이 목록은 그 저장소들을 가리키기만 합니다. 필요한 것만 골라 설치합니다.

| 플러그인 | 부르는 이름 | 하는 일 | 저장소 |
|---|---|---|---|
| `radcns-writing-style` | `radcns-writing-style:writing-style` (자동)<br>`/radcns-writing-style:deliver` | 커밋 메시지와 코드 주석을 사람이 쓴 것처럼 남기는 규칙. 개발 저장소의 커밋을 납품용 저장소로 옮기는 `deliver` 스킬도 들어 있습니다. | https://github.com/radcns-dev/writing-style-skill |
| `radcns-deliverable-docs` | `radcns-deliverable-docs:deliverable-docs` (자동) | 납품 산출물(ERD, 테이블·API 정의서, 코드·배치 목록, 구성도와 PDF)을 만들고 검증·검수하는 절차. `radcns-writing-style` 과 짝으로 씁니다. | https://github.com/radcns-dev/deliverable-docs-skill |
| `radcns-mem-janitor` | `/radcns-mem-janitor:mem-cleanup` + 세션 시작 훅 | claude-mem 이 남기는 찌꺼기를 하루 한 번 정리합니다. claude-mem 을 안 쓰면 아무것도 하지 않습니다. | https://github.com/radcns-dev/claude-mem-janitor |
| `radcns-constitution-workflow` | `radcns-constitution-workflow:constitution-workflow` (자동)<br>`radcns-constitution-workflow:apply-harness` (요청 시)<br>`/radcns-constitution-workflow:init` · `:harness` · `:status` | 헌법 문서 체계와 PDCA 작업 틀을 세우고(설계 시작), 멀티 에이전트 하네스(분배·보고 스크립트, 보고 강제·수신 주입 훅, 복원 스크립트)를 요청할 때만 설치합니다. 플러그인을 설치해도 하네스 장치는 자동으로 깔리지 않습니다. | https://github.com/radcns-dev/constitution-workflow-skill |
| `radcns-design-sets` | `radcns-design-sets:design-sets` (자동) | 디자인셋(디자인 규칙, 토큰, 복사해 쓰는 화면 코드) 모음에서 하나를 골라 프로젝트에 적용하고, 적용한 프로젝트에서 화면을 만들 때 맞는 규칙 문서를 찾아 읽습니다. **비공개 저장소**라 조직에서 권한을 받은 사람만 설치됩니다. | https://github.com/radcns-dev/design-sets |

### 이름 규칙

- 플러그인 이름은 `radcns-<이름>` 입니다. 부르는 이름은 `<플러그인>:<스킬>` 이라 `radcns-<이름>:<스킬>` 이 됩니다.
- 저장소 이름은 종류를 붙입니다. 스킬만 든 것은 `-skill`, MCP 서버는 `-mcp`. 그래서 저장소 이름과 플러그인 이름은 다를 수 있습니다. `design-sets` 는 스킬보다 디자인셋 자료가 주라서 종류를 붙이지 않았습니다.
- `claude-`, `anthropic-` 으로 시작하는 플러그인 이름은 쓸 수 없습니다(예약 이름).

## 설치

`radcns-design-sets` 를 뺀 나머지는 공개 저장소라 GitHub 계정이나 로그인 없이 설치할 수 있습니다.

Claude Code 안에서:

```
/plugin marketplace add radcns-dev/marketplace
/plugin install radcns-writing-style@radcns-dev
/plugin install radcns-deliverable-docs@radcns-dev
/plugin install radcns-mem-janitor@radcns-dev
/plugin install radcns-constitution-workflow@radcns-dev
```

필요한 것만 골라 설치하면 됩니다. 전부 받으려면 묶음 플러그인 `radcns-all` 하나만 설치합니다.

```
/plugin install radcns-all@radcns-dev
```

`radcns-all` 은 내용 없이 위 네 플러그인을 함께 설치하게만 합니다(`plugins/radcns-all/`). `radcns-all` 을 지워도 함께 설치된 플러그인은 남으니, 빼려면 하나씩 지웁니다.

`radcns-design-sets` 는 `radcns-all` 에 들어 있지 않습니다. 비공개 저장소라 권한이 없으면 묶음 설치까지 실패하기 때문입니다. 저장소 권한을 받고 GitHub 에 로그인한 상태(`gh auth login` 뒤 `gh auth setup-git`)에서 따로 설치합니다.

```
/plugin install radcns-design-sets@radcns-dev
```

설치한 뒤 Claude Code 를 새로 시작하면 적용됩니다. `radcns-constitution-workflow` 는 설치만으로 하네스 장치가 프로젝트에 깔리지 않습니다 — 하네스 반영을 요청할 때만, 목록을 확인받은 뒤에 깔립니다.

- 목록 새로 받기: `/plugin marketplace update radcns-dev`
- 지우기: `/plugin uninstall radcns-mem-janitor@radcns-dev`

### 예전 이름으로 설치해 둔 경우

플러그인 이름이 두 번 바뀌었습니다. 같은 스킬이 두 번 잡히지 않게 옛 것을 지우고 새 이름으로 설치합니다. 프로젝트 문서(CLAUDE.md 등)에 옛 부르는 이름이 적혀 있으면 고칩니다.

| 지금 | 예전 이름 |
|---|---|
| `radcns-writing-style` | `writing-style-skill`, `writing-style` |
| `radcns-deliverable-docs` | `deliverable-docs-skill`, `deliverable-docs` |
| `radcns-mem-janitor` | `mem-janitor` |
| `radcns-constitution-workflow` | `constitution-workflow-skill`, `constitution-workflow` |
| `radcns-constitution-workflow` | `radcns-constitution-workflow:constitution-workflow` (자동)<br>`radcns-constitution-workflow:apply-harness` (요청 시)<br>`/radcns-constitution-workflow:init` · `:harness` · `:status` | 헌법 문서 체계와 PDCA 작업 틀을 세우고(설계 시작), 멀티 에이전트 하네스(분배·보고 스크립트, 보고 강제·수신 주입 훅, 복원 스크립트)를 요청할 때만 설치합니다. 플러그인을 설치해도 하네스 장치는 자동으로 깔리지 않습니다. | https://github.com/radcns-dev/constitution-workflow-skill |

예전에 같은 이름(`radcns-dev`)의 마켓플레이스를 다른 주소(gitlab 등)로 등록해 둔 적이 있으면 이름이 겹칩니다. `/plugin marketplace remove radcns-dev` 로 옛 것을 지운 뒤 위 명령으로 다시 등록하세요.

## 개발자용 — 로컬에서 시험하기

목록 저장소와 플러그인 저장소를 한 폴더 밑에 나란히 받아 놓고 작업합니다.

```bash
mkdir ai-worksets && cd ai-worksets
git clone https://github.com/radcns-dev/marketplace.git
git clone https://github.com/radcns-dev/claude-mem-janitor.git
git clone https://github.com/radcns-dev/writing-style-skill.git
git clone https://github.com/radcns-dev/deliverable-docs-skill.git
git clone https://github.com/radcns-dev/constitution-workflow-skill.git
```

고친 플러그인을 올리기 전에 로컬 폴더에서 바로 설치해 봅니다. 플러그인 저장소는 저마다 플러그인 이름과 같은 이름의 시험용 목록을 갖고 있습니다. 예를 들어 `radcns-mem-janitor` 는 Claude Code 안에서:

```
/plugin marketplace add /받은/경로/ai-worksets/claude-mem-janitor
/plugin install radcns-mem-janitor@radcns-mem-janitor
```

시험이 끝나면 `/plugin uninstall radcns-mem-janitor@radcns-mem-janitor` 와 `/plugin marketplace remove radcns-mem-janitor` 로 치우고, 위의 정식 설치로 돌아갑니다.

올리기 전에 확인:

```bash
claude plugin validate claude-mem-janitor      # 플러그인
claude plugin validate marketplace      # 이 목록
```

## 플러그인 추가하기

1. 플러그인을 조직 `radcns-dev` 밑 자기 저장소로 만듭니다. 플러그인 이름은 `radcns-<이름>`, 저장소 이름은 위의 이름 규칙을 따릅니다.
2. `.claude-plugin/marketplace.json` 의 `plugins` 에 항목을 더합니다.

   ```json
   {
     "name": "radcns-<이름>",
     "description": "한 줄 설명",
     "source": { "source": "url", "url": "https://github.com/radcns-dev/<저장소>.git" }
   }
   ```

   `{"source": "github", "repo": ...}` 형식은 쓰지 않습니다. 이 형식은 SSH 로 받아서, GitHub 에 SSH 키를 등록하지 않은 사람은 공개 저장소인데도 설치에 실패합니다.

3. `plugins/radcns-all/.claude-plugin/plugin.json` 의 `dependencies` 에 이름을 더하고 `version` 을 올립니다. 그래야 `radcns-all` 로 설치한 사람도 새 플러그인을 받습니다. 비공개 저장소의 플러그인은 넣지 않습니다.
4. `claude plugin validate .` 가 통과하는지 확인하고 올립니다.

## 라이선스

MIT 입니다. `LICENSE` 참고. 목록과 `radcns-all` 이 이 저장소의 `LICENSE` 를 따르고, 각 플러그인은 자기 저장소의 `LICENSE` 를 따릅니다(공개 저장소는 모두 MIT). `radcns-design-sets` 는 사내용 비공개라 `LICENSE` 가 없습니다.
