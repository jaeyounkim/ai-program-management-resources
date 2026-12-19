# 🛠 실무자 워크플로

실제 실무자들이 기록한 엔드투엔드 레시피입니다. 단순한 도구 목록이 아니라, 실제로 사용하는 구체적인 프롬프트, 저장소, 일정, 가드레일을 담았습니다.

레시피 대신 작업별 도구를 찾고 있나요? [01 PM 작업별 AI](01-ai-by-pm-task.md)를 참고하세요.

## 🎯 한눈에 보기

| 발견 | 출처 |
|---|---|
| 미분류 Jira 티켓 **240건** 처리 시간이 **반나절**에서 **15분**으로 단축 | [DevOps AI Toolkit](https://devopsaitoolkit.com/blog/ai-assisted-jira-ticket-triage-and-routing-automation/) · 📅 6/18/26 |
| 프로젝트 수준 시스템 프롬프트로 메시지별 프롬프트 엔지니어링(prompt engineering)을 **60~70%** 절감 | [Enterprise DNA](https://enterprisedna.co/resources/blog/practitioner-claude-projects/) · 📅 6/18/26 |
| 수동 CI/CD 변경 기록(changelog) 작성 시간이 **2분**에서 **10초**로 단축 | [Aftab Bashir](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940) · 📅 4/15/26 |
| AI 프로젝트 매니저 "Clara"는 **128줄** 시스템 프롬프트와 **969줄** 분량의 스킬로 동작 | [SWARECO](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) · 📅 9/17/26 |
| **240개 항목**의 Confluence 스펙을 읽고 **1분 이내**에 새 Key Result 제안 | [Tability](https://www.tability.io/odt/articles/agentic-okr-claude-rovo-tability-mcp) · 📅 10/18/26 |

## 📑 목차
1. [상태 보고서와 브리핑](#-1-상태-보고서와-브리핑)
2. [트리아지(triage)와 백로그 정리](#-2-트리아지와-백로그-정리)
3. [회의와 후속 조치](#-3-회의와-후속-조치)
4. [포트폴리오와 프로그램 뷰](#-4-포트폴리오와-프로그램-뷰)
5. [개인 PM 시스템과 툴킷](#-5-개인-pm-시스템과-툴킷)
6. [스킬과 빌딩 블록](#-6-스킬과-빌딩-블록)

```mermaid
flowchart TD
  A[출처: Jira, GitHub, Slack, 녹취록] --> B[에이전트 초안: 상태, 트리아지 제안, 또는 KR]
  B --> C{사람 검토}
  C -->|승인| D[게시됨: Slack, Jira, Confluence, CHANGELOG]
  C -->|수정 또는 에스컬레이션| B
```

## 🗒 1. 상태 보고서와 브리핑

| 항목 | 구축한 내용 |
|---|---|
| **상태 보고서** · [Let your coding agent draft the weekly status report](https://dev.to/sapph1re/let-your-coding-agent-draft-the-weekly-status-report-2jjk) (Roman V, dev.to) · 📅 11/24/26 | 주당 파일 1개(`status/2026-w48.md`)를 고정된 형식으로 작성: 전체 상태(녹색/황색/빨강 + 한 문장), 완료, 다음, 차단됨, 결정 필요<br>**스택:** 코딩 에이전트 + 병합된 PR 이력<br>에이전트가 병합된 PR을 기반으로 초안을 작성하고, 실제로 무엇을 내보낼지는 실무자가 최종 결정 |
| **상태 보고서** · [How to build a weekly product status report in Claude](https://www.devplan.com/resources/blog/how-to-build-a-weekly-product-status-report-in-claude/) (Devplan) · 📅 8/12/26 | `weekly-product-status` 스킬이 GitHub 저장소 **1개**, Linear/Jira 프로젝트 **1개**, Slack 채널 2~3개를 검토하며 매주 월요일 오전 7시에 실행<br>**스택:** Claude Code 스킬 + GitHub + Linear/Jira + Slack<br>모든 주장이 출처로 연결되며, 상태 로그가 기억 역할을 해서 재실행 시 이전 내용을 반복하지 않음 |
| **릴리스 노트** · [I added AI-generated release notes to my CI/CD pipeline](https://dev.to/aftabkh4n/i-added-ai-generated-release-notes-to-my-cicd-pipeline-using-claude-and-github-actions-3940) (Aftab Bashir, dev.to) · 📅 4/15/26 | 병합된 PR당 수동 변경 기록 작성 시간이 **2분**에서 **10초**로 단축. 단순 종료가 아니라 실제 병합 시에만 워크플로 실행<br>**스택:** Claude Haiku API($0.80/M 입력 토큰, PR 페이로드 약 500 토큰) + GitHub Actions<br>항목이 `CHANGELOG.md`에 바로 커밋되며 파이프라인에 사람 단계 없음 |
| **상태 보고서** · [What MCP can and cannot do for project managers today](https://medium.com/@marc.bara.iniesta/what-mcp-can-and-cannot-do-for-project-managers-today-b1ce7ccc804a) (Marc Bara) · 📅 2/20/26 | LLM이 종합과 대상별 톤 조정을 맡으면 세 대상에게 보내는 45분짜리 상태 보고서가 몇 분으로 단축<br>PM은 문서 작성과 서면 커뮤니케이션 전반에 주당 **10~15시간**을 소요<br>MCP는 대체로 n8n, Make, Zapier가 이미 제공하던 것과 같은 CRUD를 표준화할 뿐이며, 반복되는 보고서는 여전히 채팅보다 고정 워크플로에 더 적합 |

## 🧹 2. 트리아지와 백로그 정리

| 항목 | 구축한 내용 |
|---|---|
| **티켓 작성** · [Jira Ticket Skill for Claude Code and Cursor: Free SKILL.md](https://simplify-software.org/blog/jira-ticket-skill) (Simplify) · 📅 11/24/26 | 원문 채팅 메모는 준비성 체크 **12개 중 2개**만 통과했지만, 스킬이 작성한 티켓은 **12개 중 11개**를 통과했고 유일한 미달 항목은 추정치(estimate)<br>**스택:** `.claude/skills/write-agent-ready-jira-tickets/`에 있는 무료 MIT `SKILL.md`(약 **140줄**, **1,340 토큰**), Atlassian MCP 서버는 선택 사항<br>붙여넣은 메모에 남아 있던 비밀번호를 제거하고 교체(rotation) 대상으로 표시하며, 사용자가 승인하기 전에는 Jira에 저장하지 않음 |
| **Jira 연동** · [Claude Jira Integration: 5 Ways, and 3 Real Claude Code Runs](https://simplify-software.org/blog/claude-jira) (Simplify) · 📅 11/18/26 | Claude Code **2.1.319**로 실제 Jira 티켓에 대해 실행한 **3회**의 실전 실행은 Atlassian MCP 서버를 거쳐 건당 **$0.17 ~ $0.37** 소요<br>**스택:** 로컬 작업용 `claude mcp add` + Atlassian MCP 서버(OAuth), vs. Claude Agent for Jira(GitHub 전용, Zero Data Retention 미지원, 베타)<br>인수 조건이 자리표시자(placeholder)로 남은 티켓에서, Claude는 수행 권한이 없는 자격 증명 교체(credential rotation)를 꾸며내는 대신 완료 처리를 거부 |
| **스프린트 상태** · [Building an AI-assisted sprint health report with Claude Code and Jira MCP](https://medium.com/@shivasmukkala/building-an-ai-assisted-sprint-health-report-with-claude-code-and-jira-mcp-709e6cf26c8a) (shanmuki reddy, Medium) · 📅 8/6/26 | Jira MCP 기반 `/sprint-health` Claude Code 스킬은 의도적으로 읽기 전용: 스프린트 데이터와 이슈 상세를 읽어 보고서를 생성<br>**스택:** Claude Code + Jira MCP<br>티켓 생성, 업데이트, 상태 전환, 댓글 작성은 차단됨. DevOps 마이크로 인턴십 과제로 제작 |
| **스프린트 계획** · [AI-assisted sprint planning for product teams using Claude Code and Jira](https://interworks.com/blog/2026/07/08/ai-assisted-sprint-planning-for-product-teams-using-claude-code-and-jira/) (InterWorks) · 📅 7/8/26 | 버그 백로그, 팀 가용 인력(capacity), 남은 개발 시간, 신규 기능 여력을 하나의 초안 계획으로 압축해 몇 분 만에 PM 검토 준비 완료<br>**스택:** Claude Code MCP 연동 + GitHub + Jira<br>K-12 교육 소프트웨어 기업 사례. 우선순위 결정은 여전히 PM 몫 |
| **티켓 트리아지** · [AI-assisted Jira ticket triage and routing](https://devopsaitoolkit.com/blog/ai-assisted-jira-ticket-triage-and-routing-automation/) (DevOps AI Toolkit) · 📅 6/18/26 | 미분류 티켓 **240건** 큐를 읽는 데 걸리던 **반나절**이 **15분** 작업으로 단축<br>**스택:** Claude(Messages API, structured output) + Jira REST 폴러(poller)<br>신뢰도 임계값 이상일 때만 댓글/라벨로 제안을 남기며, 봇은 재배정이나 종료를 절대 하지 않고 모든 조치는 사람이 승인 |
| **백로그 정리** · [How We Cut up to 80% of Engineering "Chores" Using AI Agents in Jira](https://www.atlassian.com/blog/development/ai-agents-jira-engineering-maintenance) (Atlassian) · 📅 6/1/26 | 오래된 기능 플래그 정리만으로 지난 **70일**간 **500개 이상의 병합된 PR**을 처리<br>**스택:** 매일 실행되는 cron 작업이 Jira 작업 항목(플래그 이름/유형, 저장소/파일/라인 참조, 목표 최종 상태) 작성 + 저장소별 에이전트 스킬<br>엔지니어는 티켓 상태 변경으로 위임하며, 저장소 전용 스킬이 없으면 에이전트가 범용 스킬로 전환 |
| **백로그 정리** · [Weekly Update, November 16, 2026](https://github.github.com/gh-aw/blog/2026-11-16-weekly-update/) (GitHub Agentic Workflows) · 📅 11/16/26 | 예약 실행되는 "Sub-Issue Closer" 워크플로가 최근 예약 실행 **3회**에 걸쳐 **30개의 상위 이슈**를 종료하고 각각에 댓글 작성<br>**스택:** Copilot/GPT-5 엔진 위에서 매일 실행되는 gh-aw 예약 워크플로<br>실행당 **7~8.5분** 소요. 세 번 모두 성공 |

Jira Ticket Skill이 원문 메모를 에이전트가 처리 가능한 티켓으로 바꾸는 과정:

```mermaid
flowchart TD
  A["채팅 메모 또는 버그 리포트를 에이전트에 붙여넣기"] --> B["에이전트가 저장소에서 관련 코드와 테스트를 확인하고, MCP가 있으면 Jira에서 중복 항목 검색"]
  B --> C["에이전트가 티켓 초안 작성: 배경, 단계, 인수 조건"]
  C --> E{"사람이 검토 후 승인?"}
  E -->|예, MCP 연결됨| F["Jira에 티켓 생성됨"]
  E -->|예, MCP 없음| G["붙여넣을 수 있도록 사용자에게 Markdown 전달"]
  E -->|아니요| C
```

Atlassian의 오래된 기능 플래그 정리가 단계별로 어떻게 실행되는지:

```mermaid
flowchart TD
  A["매일 cron이 코드에서 오래된 플래그 탐색"] --> B["Jira 작업 항목 생성/업데이트: 플래그 이름/유형, 저장소/파일/라인 참조, 목표 최종 상태"]
  B --> C["엔지니어가 작업 항목 검토"]
  C --> D["엔지니어가 상태를 변경해 에이전트에 위임"]
  D --> E{"저장소 전용 정리 스킬 존재?"}
  E -->|yes| F["에이전트가 저장소 스킬 사용"]
  E -->|no, worth one| G["에이전트가 전용 스킬 필요성을 저장소에 표시"]
  E -->|no| H["에이전트가 범용 정리 스킬 사용"]
  F --> I["에이전트가 초안 PR 생성"]
  G --> I
  H --> I
  I --> J["엔지니어가 PR 검토 후 병합"]
```

## 🕒 3. 회의와 후속 조치

| 항목 | 구축한 내용 |
|---|---|
| **회의 → 액션** · [From meeting notes to Jira, docs, and decisions with Claude Code, step by step](https://secondaxis.ai/workflows/meeting-actions-router-with-claude-code) (Second Axis) · 📅 7/6/26 | 매일 예약 실행으로 새 녹취록에서 4가지 항목 유형을 추출: 액션(트래커), 결정(로그), 질문(다이제스트), 고객 약속(항상 검토 게이트 적용)<br>**스택:** Claude Code `/schedule` 또는 자체 호스팅 `claude -p` cron + Slack Stop 훅<br>추출된 모든 항목에 원문 인용과 타임스탬프가 포함되며, `quote_is_verbatim` 플래그가 의역을 감지 |

## 📊 4. 포트폴리오와 프로그램 뷰

| 항목 | 구축한 내용 |
|---|---|
| **프로그램 조율** · [Claude Code Projects update: proactive coordinator, sharing, thread controls](https://explainx.ai/blog/claude-code-projects-proactive-coordinator-november-2026) (explainx.ai) · 📅 11/14/26 | 11/13/26부터 프로젝트 코디네이터가 질의를 기다리지 않고 메인 프로젝트 채팅에 능동적으로 상태 업데이트를 게시<br>**스택:** Claude Code Projects, 읽기 전용 스레드 링크, 리마인더<br>같은 릴리스에서 프로젝트 내 `/btw`와 `/fork`도 추가 |
| **OKR 추적** · [What an agentic OKR actually looks like, with Claude, Rovo, and Tability MCP](https://www.tability.io/odt/articles/agentic-okr-claude-rovo-tability-mcp) (Tability) · 📅 10/18/26 | Claude가 Rovo를 통해 **240개 항목**의 Confluence 마이그레이션 스펙을 읽고, 확인 한 번 후 라이브 Q2 계획에 대한 새 Key Result를 **1분 이내**에 제안<br>**스택:** Claude + Rovo(Confluence) + Tability MCP<br>같은 패턴이 체크인 데이터 소스로 Sentry, Amplitude, Stripe, GitHub에도 일반화됨 |
| **프로그램 조율** · [Projects redesigned: from folder to conversation](https://claude.com/resources/articles/projects-redesigned) (Anthropic) · 📅 9/17/26 | 코디네이터 채팅이 목표 범위를 정하고 병렬 클라우드 세션 스레드로 위임한 뒤 결과를 취합<br>각 스레드는 자신만의 브랜치와 저장소 사본에서 작업하며, 겹치는 수정은 일반적인 PR 병합 충돌로 드러남<br>예: 프로그램 목표("폐기 예정 v1 엔드포인트 종료")가 API, 웹, 모바일 저장소에 걸쳐 있으며 저장소당 스레드 1개 |
| **AI 프로젝트 매니저** · [How we built an AI project manager on Claude Managed Agents](https://www.swareco.com/blog/ai-project-manager-claude-managed-agents) (SWARECO) · 📅 9/17/26 | "Clara"는 파일 8개에 걸친 **128줄** 시스템 프롬프트, 파일 7개에 걸친 **969줄** 분량의 스킬, **536줄** Rails 지원 앱으로 동작<br>**스택:** Claude Managed Agents + Slack(봇이 아닌 자체 사용자 토큰) + Jira(쓰기 작업 4개만 허용, 나머지는 읽기 전용)<br>세션당 지출 한도를 센트 단위로 두고 예약된 Claude 플랫폼 배포로 실행 |
| **실무자 발견 사항** · [Claude Projects: what practitioners actually found](https://enterprisedna.co/resources/blog/practitioner-claude-projects/) (Enterprise DNA) · 📅 6/18/26 | 프로젝트 수준 시스템 프롬프트로 메시지별 프롬프트 엔지니어링이 **60~70%** 절감. 한 팀의 "컨텍스트 다시 붙여넣기" 주간 Slack 메시지가 **약 30건에서 5건 미만**으로 감소<br>업로드 파일 3~4개를 넘어서는 종합은 신뢰도가 낮음. 한 실무자 표현으로는 "80%의 경우에만 작동하는 RAG"<br>두 번째 문서 코퍼스 추가 후 한 팀의 월 비용이 **$400에서 $1,100**로 급증했는데 비용 대시보드 경고는 없었음 |

## 🧰 5. 개인 PM 시스템과 툴킷

| 항목 | 구축한 내용 |
|---|---|
| **결정 로그** · [Decide: a decision-workflow and decision-log skill](https://maker-skills.com/skills/decide) (Corey Haines) · 📅 11/11/26 | 질문 38개(37signals Guide to Making Decisions에 기회비용을 다루는 자체 Q39 추가)를 해당 결정에 맞는 **6~8개**로 추려 하나씩 질문<br>**스택:** 일반 SKILL.md, `npx skills add coreyhaines31/makerskills --skill decide`(Codex에서도 로드 가능)<br>각 결정을 Markdown 파일 1개와 `INDEX.md` 항목으로 보관하며, 모두 재검토 날짜를 기록 |
| **도서 + 저장소 키트** · [Companion repo: The Technical Program Manager's Guide to Practical AI](https://github.com/PacktPublishing/Technical-Program-Manager-s-Guide-to-Practical-AI) (Packt) · 📅 10/26/26 | 책의 모든 프롬프트는 가상 샘플 데이터(NovaGrid, Inc.)로 챕터별로 실행 가능하며 계정이나 API 키 불필요<br>**스택:** `example-agentic-os/`, 스킬·워크플로·에이전트 **60개 이상**으로 구성된 실제 작동하는 Claude Code 설정<br>6~8장 키트는 이해관계자 디브리핑(debrief), 리스크 로그, 프로그램 지식 베이스, 회고, 포트폴리오 보고를 다룸 |
| **포트폴리오 브리핑** · [I don't read my portfolio anymore, it reports to me every hour](https://michigoetz.substack.com/p/tpm-portfolio-management-operating-system) (Michi Goetz, TPM Breakdowns) · 📅 7/7/26 | "The Daily 360": 아침에 한 번 실행하면 프로그램 **7개**가 한 페이지에 정리<br>**스택:** 예약된 에이전트 세션 + 완료된 액션 메모리 피드<br>완료된 액션이 유지되어 다음 세션에 반영되므로, 다음날 읽을 때 이미 처리된 내용을 알 수 있음 |
| **포트폴리오 확장** · [How to scale a TPM portfolio with Claude Code across breadth and depth](https://medium.com/@paul.gedeon/how-to-scale-a-tpm-portfolio-with-claude-code-across-breadth-and-depth-58cf637773fc) (Paul Gedeon, Medium) · 📅 4/29/26 | 프로젝트 상태는 Google Suite, Slack, Notion, GitHub, Glean, Jira에 그대로 두고, 에이전트가 있는 자리에서 읽으며 중앙 재입력 없음<br>**스택:** 기계적 스킬은 Haiku, 규칙 기반 판단은 Sonnet, 품질 게이트가 필요한 작성은 Opus<br>일일 포트폴리오 브리핑과 예약된 OKR 리마인더, 주간 조직 다이제스트 |
| **팁** · [Top 10 tips for TPMs using Claude Code](https://tpminstitute.org/top-10-tips-technical-program-managers-need-to-follow-when-using-claude-code/) (TPM Institute) · 📅 4/7/26 | MCP 연동으로 코드와 프로그램 운영 사이의 루프를 닫음. 예: 설계 문서를 코드베이스와 대조 확인<br>하나의 측정된 워크플로라기보다 일반적인 실무자 체크리스트 |
| **스프린트 계획** · [Building a Sprint Planning System That Claude Can't Forget](https://medium.com/@brentwpeterson/building-a-sprint-planning-system-that-claude-cant-forget-c04801e02c1e) (Brent W. Peterson, Medium) · 📅 1/13/26 | 소규모 백로그 API를 연동한 커스텀 `/add-backlog` Claude 명령으로 스프린트 스토리 포인트 **50**을 계획<br>같은 작업에서 MCP를 통해 HubSpot 연락처 **14개**를 보강하고 백로그 항목 **6개**를 추가<br>재사용 가능한 포인트-시간 매핑: 1포인트 = 15~30분, 최대 13포인트 = 여러 날 |

## 🧩 6. 스킬과 빌딩 블록

| 항목 | 구축한 내용 |
|---|---|
| **툴킷** · [TPM-Agent: a multi-tool TPM automation toolkit](https://github.com/colt23x/TPM-Agent) (colt23x) · 📅 12/12/26 | `tpm-command-center`: MCP로 연결된 Jira + 캘린더 뷰에 결정론적 리스크 감지(차단됨, 지연 중, 정체, 미처리)와 회의 준비 컨텍스트 팩 포함<br>`sprint-report-agent`: GitHub(선택적으로 Jira/Linear)에서 스프린트 요약, 이해관계자 업데이트, 주간 롤업(rollup)을 생성해 GitHub Actions 일정으로 Slack에 게시<br>엔지니어 **약 50명** 규모 조직에서 코딩 에이전트를 운영하기 위한 플레이북과 30/60/90 도입 계획 포함 |
| **스킬 팩** · [claude-skills: 9 production project-management skills on the Atlassian Remote MCP](https://github.com/alirezarezvani/claude-skills/blob/main/project-management/CLAUDE.md) (alirezarezvani) · 📅 10/21/26 | 스킬 **9개** 제공: `pm-skills`(오케스트레이터), `senior-pm`, `scrum-master`, `jira-expert`, `confluence-expert`, `atlassian-admin`, `atlassian-templates`, `meeting-analyzer`, `team-communications`, Python 자동화 도구 **15개** 포함(`meeting-analyzer`는 프롬프트 기반, `team-communications`는 참조 기반)<br>**스택:** `.mcp.json`에 번들된 Atlassian Remote MCP, OAuth는 Claude Code가 처리, 환경 변수 설정 불필요 |
| **스킬 저장소** · [anthropics/skills: public Agent Skills repository](https://github.com/anthropics/skills) (Anthropic) · 📄 상시 갱신 문서 | 스킬은 `SKILL.md`(이름과 설명 필수)를 담은 폴더이며, Claude는 관련 있을 때만 로드해 시스템 프롬프트를 짧게 유지<br>PM을 위한 기성 스킬: `internal-comms`(상태 보고서, 뉴스레터, FAQ), `pdf`/`docx`/`pptx`, `mcp-builder`<br>플러그인 마켓플레이스를 통한 설치(`/plugin install document-skills@anthropic-agent-skills`) 또는 Claude API를 통한 커스텀 스킬 업로드 |
| **Jira 에이전트** · [Building an AI Agent Inside Jira: A Jira Copilot Implementation Guide](https://shenxianpeng.github.io/en/posts/2026/jira-ai-agent/) (Xianpeng Shen) · 📅 5/12/26 | 봇 계정과 Jenkins로 연결되는 Jira Automation 웹훅, 추론은 스킬 기반 백엔드가 담당<br>경험칙: 스크립트 로직이 **50줄** 미만이면 LLM 호출을 건너뜀<br>요청별 토큰 로깅으로 한 예시의 토큰 사용량이 **2,000에서 1,200**으로 감소 |
| **스킬 키트** · [Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) (deanpeters) · 📅 12/10/26 | 실전 검증된 스킬 **97개**와 명령 워크플로 **6개**, 버전 v0.87<br>**스택:** Claude Code, Cursor, Codex, n8n, OpenClaw<br>CC BY-NC-SA 4.0 라이선스 |
| **스킬 키트** · [pm-skills](https://github.com/product-on-purpose/pm-skills) (product-on-purpose) · 📅 12/10/26 | 바로 쓰는 PM 스킬 **68개**: 트리플 다이아몬드(Triple Diamond) 생애주기 기반 단계(phase) 30개, 기반(foundation) 11개, 유틸리티 12개, 도구 스킬 15개<br>`/workflow-*` 오케스트레이터 명령 **10개**와 샘플 출력 **200개 이상** 추가<br>최신 릴리스 v2.36.0에서 기계 검증 가능한 출력 계약 추가. Apache 2.0 |

이 워크플로들의 동영상 설명(Claude Agent SDK로 만든 AI 프로젝트 매니저를 다루는 CharlieCowanAI, PM을 위한 Claude Code를 다루는 Teresa Torres)은 [10: Claude와 MCP](10-learn-videos-and-courses.md#-claude와-mcp)에 있습니다.

⬅ [01 PM 작업별 AI](01-ai-by-pm-task.md) · [목차로 돌아가기](README.md) · [03 내장 에이전트](03-built-in-agents.md) ➡
