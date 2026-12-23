# DVERA — CT C/C++ 검증을 위한 코딩 에이전트 Skill

> 이 문서는 [README.md](README.md)의 한국어 번역입니다. 두 문서의 내용이 다를 경우 영문판이 기준입니다.

DVERA(Dynamic Verification Agent)는 Claude Code, Codex CLI, Cursor, GitHub Copilot 등의 코딩 에이전트([전체 목록](#지원-코딩-에이전트)) 안에서 CT C/C++ 검증 작업을 연결합니다. 소스 코드·요구사항·빌드 정보·변경 이력·기존 테스트 자산의 작업 맥락을 바탕으로 CT 검증 작업을 준비하고 요청합니다.

CT(Controller Tester)는 미션 크리티컬 C/C++ 소프트웨어를 위한 단위·통합·코드 기반 테스트 자동화 솔루션입니다. 테스트 환경 구성, 테스트 설계·생성, 실행, 코드 커버리지 분석, 보고, 추적성 관리를 하나의 작업 흐름으로 연결합니다.

기능안전 프로젝트의 단위·통합 검증, 코드 커버리지, 요구사항 추적성과 ISO 26262 적용 예시는 [CT 공식 제품 페이지](https://apps.suresofttech.com/ct/)에서 확인할 수 있습니다.

DVERA가 CT의 검증 결과를 대체하지는 않습니다. 코딩 에이전트는 검증 작업을 준비·조율하고, CT는 실제 분석·빌드·테스트 실행·결과 집계를 수행합니다. 생성한 테스트는 테스트 의도·데이터·기대 결과를 검토한 뒤 실제 실행 결과와 측정된 커버리지로 확인해야 합니다.

## CT와 DVERA 작업 흐름이 더하는 것

| 검증 과제 | CT와 DVERA 작업 흐름 |
|---|---|
| 복잡한 C/C++ 환경 | 분석 전에 컴파일러·매크로·include 경로·툴체인·빌드·타깃 조건을 수집 |
| 단위·통합 검증 | 함수·모듈·인터페이스 수준의 테스트를 설계·실행하고, 해당하는 경우 기존 GoogleTest 자산도 활용 |
| 검토 가능한 근거 | 테스트 의도, 실행 결과, 구문·분기·MC/DC 커버리지, 보고서, 요구사항 연결을 함께 검토 |
| 변경 후 반복 검증 | 코드 변경 뒤 영향 테스트를 다시 실행하고 새 실패·커버리지 변화를 회귀 관점에서 검토 |
| AI 기반 테스트 작업 | 코드·요구사항·변경 맥락으로 테스트 작업을 준비하고 CT 분석·측정 결과로 보완 |

## 작업 흐름 한눈에 보기

1. CT 프로젝트에 필요한 컴파일러·매크로·include 경로·툴체인·타깃 맥락을 준비합니다.
2. 프로젝트를 분석하고, 환경·구성 문제를 피드백 루프로 해결합니다.
3. 빌드·실행·커버리지 피드백을 사용해 단위·통합 테스트를 생성·실행·보완합니다.
4. 커버리지와 결과를 검토·보고하고, 소스 변경 뒤 영향 범위를 다시 검증합니다.

이 저장소의 Skill은 위 제품 연동 작업 흐름을 문서화합니다. CT 설치본을 대체하는 독립 도구는 아닙니다.

## 설치

Claude Code에서:

```text
/plugin marketplace add SuresoftTechnologies/dvera-plugin
/plugin install dvera@suresofttech
```

터미널에서:

```text
claude plugin marketplace add SuresoftTechnologies/dvera-plugin
claude plugin install dvera@suresofttech
```

설치 후 Skill은 `/dvera:ct-init-project`, `/dvera:ct-test-loop` 형태로 호출됩니다. 플러그인은 세션마다 약 620토큰을 사용하며, 각 Skill 본문은 해당 Skill이 실행될 때만 읽힙니다.

OpenCode 2.x에서는 이 저장소 `skills/` 아래의 폴더를 OpenCode 전역 Skill 폴더
`~/.config/opencode/skills/`(Windows는 `%USERPROFILE%\.config\opencode\skills\`)에 복사합니다.
`OPENCODE_CONFIG_DIR`이 설정되어 있으면 `$OPENCODE_CONFIG_DIR/skills/`를, 그렇지 않고
`XDG_CONFIG_HOME`이 설정되어 있으면 `$XDG_CONFIG_HOME/opencode/skills/`를 사용합니다. 복사 후 Skill은
`ct-init-project`처럼 이름으로 호출됩니다. MCP 도구도 함께 쓰려면 [MCP 도구](#mcp-도구)를 참고하세요.

다른 코딩 에이전트(Codex CLI, Cursor, GitHub Copilot, Gemini CLI 등)에서는
[`skills` CLI](https://github.com/vercel-labs/skills)로 원하는 에이전트에 Skill을 설치할 수 있습니다.

```text
npx skills add SuresoftTechnologies/dvera-plugin
```

제품 연동 동작에는 배포된 CT 환경이 필요합니다. 환경이 없으면 Skill은 설치 확인 단계에서 중단하고 제품 문의 경로를 안내합니다.

## 요청 예시

CT 사용자 가이드를 바탕으로 한 예시입니다. 요청에 CT를 적으면 에이전트가 이 Skill을 고르기 쉽습니다. 동일한 요청이라도 사용하는 AI 모델과 대화 컨텍스트에 따라 응답이 달라질 수 있습니다. 결과가 예상과 다르면 요청을 더 구체적으로 다시 입력하고 재시도하세요.

| 요청 | Skill |
|---|---|
| `CT 프로젝트를 만들어서 검증을 시작해 주세요.` | `ct-init-project` |
| `CT에서 테스트를 진행해 주세요.` | `ct-init-project` |
| `calculate_checksum 함수에 CT 테스트를 생성해 주세요.` | `ct-test-loop` |
| `CT 프로젝트에서 테스트가 없는 함수를 찾아서 테스트를 생성해 주세요.` | `ct-test-loop` |
| `CT 테스트를 다시 실행해서 회귀 여부를 확인해 주세요.` | `ct-regression` |
| `CT를 열어주세요.` | `ct-open` |

## 공개 Skill

모든 Skill은 제품 연동 작업을 수행하려면 배포된 CT 환경이 필요하며, 설치본을 찾지 못하면 설치 안내를 표시하고 중단합니다.

| Skill | CT 작업 단계 |
|---|---|
| `ct-init-project` | CT 검증 프로젝트 시작 또는 준비 |
| `ct-extract-macro` | 타깃 컴파일러 매크로와 빌드 환경 정보 수집 |
| `ct-make-conf` | 선택한 툴체인용 분석 구성 준비 |
| `ct-setup-project` | CT 프로젝트 생성과 빌드 입력 적용 |
| `ct-analysis-loop` | 분석과 구성·툴체인 문제 해결 |
| `ct-test-loop` | 테스트 생성·실행·보완 |
| `ct-kb-update` | 완료된 CT 작업의 검증 관찰 기록 수집 |
| `ct-regression` | 코드 변경 후 회귀 검증 |
| `ct-self-healing` | 회귀 실행 근거를 수집하고 CT Self-Healing 검토 대상을 식별 |
| `ct-run-gtest` | CT에 등록된 GoogleTest를 재실행하고 결과·커버리지 검토 |
| `ct-req-to-test` | 승인된 요구사항으로 CT AI 테스트를 생성·실행 |
| `ct-report` | 실행·커버리지 근거 내보내기 |
| `ct-open` | CT 프로젝트 화면 검토 |
| `ct-orchestrator` | 진행 중인 검증 작업의 다음 단계 선택 |

## 제품 연동 작업 흐름

DVERA는 CT와 DVERA가 구축된 환경에서 사용합니다. 이 저장소는 검증 작업 흐름을 문서화하고, 로컬에 설치된 CT로 도구 호출을 전달하는 MCP 서버를 함께 배포하지만, CT 실행 환경과 제품 설치는 포함하지 않습니다.

구축 전에는 이 저장소의 작업 흐름을 검토할 수 있지만, CT 동작이 필요한 Skill은 설치 확인에서 중단합니다. CT 분석·실행·커버리지 측정·보고가 수행됐다고 주장하지 않습니다.

## MCP 도구

CT의 검증 도구를 에이전트에 그대로 넘깁니다. MCP 서버(`scripts/dvera-mcp.py`)를 연결하면
프로젝트 생성, 분석 실행, 테스트 생성·실행, 커버리지 확인을 대화에서 벗어나지 않고 처리할 수
있습니다. CT가 자체 에이전트에 제공하는 것과 같은 도구입니다. 호출은 CT의 `ct_tool.py`
진입점으로 전달되며, 서버는 호출 사이에 자체 프로세스를 남기지 않습니다.

두 가지 방법으로 연결합니다.

**MCP 클라이언트가 CT 동봉 인터프리터를 쓰도록 설정** — 추가 설치가 없습니다:

```json
{
  "mcpServers": {
    "dvera": {
      "command": "C:/Program Files/Suresoft/CT 2026/python/python.exe",
      "args": ["/플러그인/경로/dvera-plugin/scripts/dvera-mcp.py"]
    }
  }
}
```

Linux에서는 인터프리터가 `<CT 설치 경로>/python/python3`에 있습니다. 직접 준비한 Python을
쓰려면 3.8 이상이면 됩니다. 스크립트 경로는 이 저장소가 있는 위치로 바꿔 주세요. 직접
clone하거나, 플러그인 매니저가 설치한 사본을 쓰면 됩니다(`claude plugin list`가 위치를
보여줍니다). 서버는 클라이언트의 작업 디렉터리를 소스 위치로 읽으므로, 검증할 프로젝트에서
클라이언트를 실행해 주세요.

**또는 번들 설치** — 이 저장소의 릴리스에서 `dvera-mcp.mcpb`를 내려받아 MCP 번들을 설치할 수
있는 클라이언트로 엽니다. Python을 스스로 조달하므로 미리 설치할 것이 없습니다.

CT를 기본 경로 밖에 설치했다면 `CT_HOME`을 설정해 주세요. 어느 환경에 설정해 두어도
안전합니다. 서버는 어느 쪽이든 정상적으로 시작하며, CT가 없으면 `dvera_check_environment`
도구 하나만 제공합니다. 이 도구는 무엇이 없고 무엇을 하면 되는지 알려주며, CT가 있을 때도
그대로 있습니다. 검증 도구가 목록에 보이지 않으면 먼저 실행해 보세요.

## 지원 코딩 에이전트

[CT 2026.06 사용자 가이드](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/ko/topic/dvera)에 DVERA 지원 코딩 에이전트로 다음이 실려 있습니다.

| 코딩 에이전트 | 비고 |
|---|---|
| Claude Code | |
| Codex CLI | |
| Cursor | v2.4 이상 |
| Gemini CLI | |
| GitHub Copilot | |
| Windsurf | |

2026년 6월 기준 목록입니다. 각 에이전트의 구독·라이선스 조건은 해당 제공사가 정합니다. 에이전트별 Skill 설치 방법은 [설치](#설치)를 참고하세요.

## 제품 기반 검증 요구사항

- CT 2026.06 이상
- 유효한 CT 라이선스
- 지원되는 C/C++ 빌드·타깃 환경
- 설치된 CT 환경에서 제공되는 DVERA 연동

제품 데모, 구매 또는 구축 상담은 [bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com)으로 문의해 주세요.

## 명령행과 CI에서 CT 실행

CT에는 CI 작업이나 코딩 에이전트가 바로 호출할 수 있는 명령행 도구 `csc`(Windows는 `csc.exe`)가 들어 있습니다.
아래 명령은 공개된 CT 2026.06 설명서에 있는 것이며, 전체 명령은 `csc --help`로 볼 수 있습니다.

```sh
# CLI.ini 설정대로 프로젝트 생성, 분석, 테스트 생성·실행, 보고서 생성
csc.exe -e -w "<워크스페이스 경로>" --ini -O "<CLI.ini 파일 경로>"

# 기존 프로젝트에 설정된 작업 실행
csc.exe -e -w "<워크스페이스 경로>" -p "<프로젝트 이름>"

# 프로젝트 분석 정보(제어 흐름 그래프, 메트릭 보고서) 내보내기
csc.exe -r -w "<워크스페이스 경로>" -p "<프로젝트 이름>" -o "<내보낼 경로>" --cfg --metric
```

- 기본 CLI.ini는 CT의 [Project] > [Generate command line interface INI file]로 만듭니다
  ([Create Projects and Execute Tests with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/cli-project-execution)).
- 다른 CLI 설명: [Export Analysis Information and VPES Data with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/cli-export-vpes),
  [Configure Environment with CLI](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/preferences-cli), [Automation (CI/CD)](https://www.manula.com/manuals/codescroll/controller-tester/2026.06/en/topic/ci-cd).
- Jenkins: CT Jenkins plugin이 CT 테스트 실행 빌드 단계를 추가합니다
  ([CT Jenkins plugin 사용 가이드](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/ko/topic/jenkins-plugin)). 사용자 가이드에 Windows·Linux CT와
  Windows·Linux Jenkins 조합별 연결 방법이 있습니다(예: [Linux CT 2026.06를 Linux 환경의 Jenkins와 연결하기](https://www.manula.com/manuals/codescroll/controller-tester-user-guides/2026.06/ko/topic/linux-ct-linux-jenkins)).

## 개인정보 처리방침

이 저장소의 MCP 서버는 전적으로 사용자 PC에서 동작합니다.

- 자체 네트워크 호출·텔레메트리·분석이 없습니다. 다만 AI 테스트 생성을 쓰면 CT가 AI 서비스로 데이터를
  보낼 수 있습니다. 아래 설명을 참고하세요.
- 도구 인자는 같은 PC에 설치된 CT로 전달되고, CT의 응답이 MCP 클라이언트로 돌아갑니다. CT 자체
  워크스페이스 밖에는 아무것도 기록하지 않습니다.
- 자격증명을 저장하지 않으며, CT 설치 디렉터리와 도구 호출이 지정한 경로 외의 파일을 읽지 않습니다.
- CT가 자체적으로 남기는 것(워크스페이스, 분석 산출물, 보고서)은 이 저장소가 아니라 CT 제품의 데이터
  처리 방침을 따릅니다.

Skill은 문서이며, 사용자 PC에서 실행되는 코드를 포함하지 않습니다.

다만 에이전트가 Skill을 따르면 사용자 PC에서 로컬 명령을 실행합니다. CT 설치본에 포함된
`ct_tool.py` CLI와 보조 스크립트, 프로젝트의 C/C++ 컴파일러(기본 매크로 확인용), JSON 입력을 만드는
짧은 Python 명령입니다. Skill은 소스 트리와 CT 설치 디렉터리를 읽고, 세션 상태(`state.json`,
`compiler_info.json`, 임시 JSON 파일)를 CT 워크스페이스와 시스템 임시 디렉터리에 씁니다. CT는 호출
사이에 로컬 보조 프로세스를 띄워 둘 수 있으며, 이 프로세스는 유휴 상태가 되면 스스로 종료됩니다.

**AI 테스트 생성은 CT에 설정된 AI 서비스로 소스 코드를 보냅니다.** `ct-test-loop`와 `ct-req-to-test`,
MCP 서버의 `ct_ai_generate_test` 도구가 CT의 AI 테스트 생성 기능을 사용합니다.

- **운영 주체:** 사용자나 관리자가 CT의 [ALIRA AI] 환경 설정에서 고른 서비스(LiteLLM, OpenAI, Azure
  OpenAI, Anthropic, Google)입니다. 이 플러그인이 서비스를 제공하거나 고르지 않습니다.
- **실행 위치:** 그 서비스가 있는 곳입니다. LiteLLM 게이트웨이처럼 사내망의 다른 장비일 수도 있고,
  제3자의 클라우드 서비스일 수도 있습니다.
- **보내는 내용:** 대상 함수의 소스 코드와 관련 선언(타입, 전역 변수, 호출 함수), 사용자가 승인한 테스트
  명세, 테스트를 고치고 보완하는 동안에는 생성된 테스트 코드와 컴파일러 메시지, 커버리지 결과입니다.

Skill은 처음 사용하기 전에 이 내용을 알리고 동의를 구합니다. 코딩 에이전트가 대화 내용을 자신의 AI 제공자에게 보내는 것은 [PRIVACY.md](PRIVACY.md)에
설명되어 있습니다.

전문은 [PRIVACY.md](PRIVACY.md)에 있습니다. CT 제품 자체의 데이터 처리에 대한 문의는
[bizcenter@suresofttech.com](mailto:bizcenter@suresofttech.com)으로 주세요.

## 라이선스 및 상표

이 저장소는 [MIT 라이선스](LICENSE)를 따릅니다. 라이선스는 이 저장소의 전부 — 문서, Skill 파일, MCP 서버 소스 — 에 적용됩니다. CT 자체에는 적용되지 않습니다. CT와 DVERA는 Suresoft Technologies의 제품이며, 이 저장소의 라이선스로 제품 기능이나 제품 라이선스가 제공되지는 않습니다.

GoogleTest는 Google LLC의 상표입니다. 이 저장소는 Google과 제휴 관계에 있지 않으며 Google의 후원이나 승인을 받지 않았습니다. 그 밖의 제품명은 각 소유자의 상표일 수 있습니다.
