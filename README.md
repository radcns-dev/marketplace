# RADCNS 플러그인 목록 (radcns-dev)

RADCNS 사내에서 쓰는 Claude Code 플러그인을 한 곳에서 받아 설치하기 위한 마켓플레이스입니다. 이 저장소에는 목록(`.claude-plugin/marketplace.json`)만 있고, 플러그인 각각은 GitHub 조직 `radcns-dev` 밑의 자기 저장소에 있습니다.

## 들어 있는 플러그인

| 플러그인 | 하는 일 | 저장소 |
|---|---|---|
| `mem-janitor` | claude-mem 이 남기는 찌꺼기(끝나지 않은 세션 표시, 빈 관찰 폴더, 쌓이는 관찰 대화, 부모 잃은 mcp-server 프로세스)를 하루 한 번 정리합니다. `/mem-cleanup` 명령이 있습니다. | https://github.com/radcns-dev/mem-janitor |
| `writing-style-skill` | 커밋 메시지와 코드 주석을 사람이 쓴 것처럼 남기는 규칙입니다. 개발 저장소의 커밋을 납품용 저장소로 옮기는 `deliver` 스킬도 들어 있습니다. | https://github.com/radcns-dev/writing-style-skill |
| `deliverable-docs-skill` | 납품 산출물(ERD, 테이블·API 정의서, 코드·배치 목록, 구성도와 PDF)을 만들고 검증·검수하는 절차입니다. `writing-style-skill` 과 짝으로 씁니다. | https://github.com/radcns-dev/deliverable-docs-skill |
| `constitution-workflow-skill` | 헌법(constitution) 문서 체계, PDCA 작업 루프, 멀티 에이전트 오케스트레이션을 프로젝트에 적용하는 작업 방법론 스킬입니다. | https://github.com/radcns-dev/constitution-workflow-skill |

### 이름 규칙

- 스킬만 든 플러그인은 이름 끝에 `-skill` 을 붙입니다(`writing-style-skill`).
- MCP 서버를 담은 플러그인은 `-mcp` 를 붙입니다.
- 훅이나 명령이 있는 플러그인은 이름 그대로 둡니다(`mem-janitor`).

스킬을 부르는 이름은 `<플러그인>:<스킬>` 입니다. 예: `/writing-style-skill:deliver`. 이름을 바꾸기 전에 `writing-style`, `deliverable-docs`, `constitution-workflow` 로 설치해 둔 곳은 옛 것을 지우고 새 이름으로 설치합니다.

## 설치

GitHub 조직 `radcns-dev` 의 저장소를 읽을 수 있어야 합니다. 터미널에서 `git ls-remote https://github.com/radcns-dev/marketplace.git` 이 되면 준비된 것입니다. 안 되면 조직에 초대받았는지 확인하고 GitHub 로그인(`gh auth login` 등)을 먼저 해 두세요.

Claude Code 안에서:

```
/plugin marketplace add radcns-dev/marketplace
/plugin install mem-janitor@radcns-dev
/plugin install writing-style-skill@radcns-dev
/plugin install deliverable-docs-skill@radcns-dev
/plugin install constitution-workflow-skill@radcns-dev
```

필요한 것만 골라 설치하면 됩니다. 설치한 뒤 Claude Code 를 새로 시작하면 적용됩니다.

- 목록 새로 받기: `/plugin marketplace update radcns-dev`
- 지우기: `/plugin uninstall mem-janitor@radcns-dev`

예전에 같은 이름(`radcns-dev`)의 마켓플레이스를 다른 주소로 등록해 둔 적이 있으면 이름이 겹칩니다(이름을 바꾸기 전의 `writing-style` 이나 `deliverable-docs` 저장소를 직접 추가했던 경우가 그렇습니다). `/plugin marketplace remove radcns-dev` 로 옛 것을 지운 뒤 위 명령으로 다시 등록하세요.

## 개발자용 — 로컬에서 시험하기

목록 저장소와 플러그인 저장소를 한 폴더 밑에 나란히 받아 놓고 작업합니다.

```bash
mkdir ai-worksets && cd ai-worksets
git clone https://github.com/radcns-dev/marketplace.git
git clone https://github.com/radcns-dev/mem-janitor.git
git clone https://github.com/radcns-dev/writing-style-skill.git
git clone https://github.com/radcns-dev/deliverable-docs-skill.git
git clone https://github.com/radcns-dev/constitution-workflow-skill.git
```

고친 플러그인을 올리기 전에 로컬 폴더에서 바로 설치해 봅니다. 플러그인 저장소가 자기 마켓플레이스 정의를 갖고 있으면(예: `mem-janitor`) Claude Code 안에서:

```
/plugin marketplace add /받은/경로/ai-worksets/mem-janitor
/plugin install mem-janitor@mem-janitor
```

시험이 끝나면 `/plugin uninstall mem-janitor@mem-janitor` 와 `/plugin marketplace remove mem-janitor` 로 치우고, 위의 정식 설치로 돌아갑니다.

올리기 전에 확인:

```bash
claude plugin validate mem-janitor      # 플러그인
claude plugin validate marketplace      # 이 목록
```

## 플러그인 추가하기

1. 플러그인을 조직 `radcns-dev` 밑 자기 저장소로 만듭니다. 이름은 위의 이름 규칙을 따르고, `claude-`·`anthropic-` 으로 시작할 수 없습니다(예약 이름).
2. `.claude-plugin/marketplace.json` 의 `plugins` 에 항목을 더합니다.

   ```json
   {
     "name": "플러그인-이름",
     "description": "한 줄 설명",
     "source": { "source": "github", "repo": "radcns-dev/플러그인-이름" }
   }
   ```

3. `claude plugin validate .` 가 통과하는지 확인하고 올립니다.

## 라이선스

사내 전용입니다. 회사 밖으로 배포하지 않습니다.
