# 🔌 커넥터: 프로그램 관리를 위한 MCP 서버와 스킬

MCP(Model Context Protocol) 서버는 AI 어시스턴트가 PM 도구를 읽고 쓸 수 있게 해주며, 스킬(skill)은 반복 가능한 워크플로(지침과 스크립트)를 패키징해 어시스턴트가 필요할 때 불러옵니다.

## 🎯 한눈에 보기

| 핵심 내용 | 출처 |
| --- | --- |
| Claude용 MCP 커넥터(connector) **10,000+** 개, MCP SDK 다운로드는 월 **7억** 건 돌파 | [Anthropic: MCP servers can now ship skills, run tasks, and more](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 |
| 공식 MCP 레지스트리(Official MCP Registry)에 등재된 서버 **53,541** 개, 아직 프리뷰(preview) 라벨 | [Apideck: MCP directories, where to list your MCP server](https://www.apideck.com/blog/mcp-server-directories) · 📅 10/31/26 |
| 스킬 **100만** 개 게시, 70여 개 에이전트 플랫폼에서 설치 수 약 **2억 8,000만** 건 | [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 |
| Miro MCP 도구 호출 누적 **19M+** 건; 사용자 4명 중 3명은 엔지니어링 외부 소속 | [Miro: 19 million tool calls and counting](https://miro.com/blog/miro-mcp-server/) · 📅 10/7/26 |
| Atlassian Rovo MCP v2: 도구 **220+** 개, 동일한 Jira/Confluence 작업에서 v1 대비 최대 토큰 **25%** 절감 | [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 |
| GitHub Agentic Workflows(`gh aw`)가 [**10/28/26**에 GA](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) 도달; GitHub 자체 `gh-aw` 저장소에서 [**360+** 개의 액티브 에이전틱 워크플로](https://github.github.com/gh-aw/blog/2026-11-18-agent-of-the-day/) 실행 중 | [GitHub Changelog: GitHub Agentic Workflows generally available](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/) · 📅 10/28/26 |

## 📑 목차

1. [배경](#-1-배경)
2. [공식 서버](#-2-공식-서버)
3. [Jira, Confluence, GitHub: 자동화는 어디까지 가능한가](#-3-jira-confluence-github-자동화는-어디까지-가능한가)
4. [커뮤니티 서버](#-4-커뮤니티-서버)
5. [스킬 라이브러리](#-5-스킬-라이브러리)
6. [CLI 확장](#-6-cli-확장)
7. [예시](#-7-예시)

```mermaid
flowchart TD
    AI["AI 어시스턴트<br>(Claude, ChatGPT, Copilot, Gemini)"] --> MCP[MCP]
    MCP --> Jira
    MCP --> Confluence
    MCP --> Planner["Microsoft Planner"]
    MCP --> Slack
    MCP --> GitHub
    MCP --> Asana
    MCP --> Monday["monday.com"]
    AI --> Skills["스킬: 재사용 가능한 지침"]
```

## 🗒 1. 배경

| 출처 | 내용 |
| --- | --- |
| [Model Context Protocol: introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · 📄 상시 갱신 문서 | Anthropic의, 외부 도구와 데이터에 AI 어시스턴트를 연결하는 오픈 프로토콜 |
| [Anthropic: Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · 📄 상시 갱신 문서 | SKILL.md 형식: 어시스턴트가 필요할 때만 불러오는 지침과 스크립트 |
| [anthropics/skills](https://github.com/anthropics/skills) · 📄 상시 갱신 문서 | 공식 예시 스킬; 직접 스킬을 작성할 때 쓰는 템플릿 |
| [Anthropic: MCP servers can now ship skills, run tasks, and more with Claude](https://claude.com/resources/articles/skills-over-mcp-tasks-and-more) · 📅 11/24/26 | "Skills over MCP" 퍼블릭 베타: 서버가 도구와 함께 스킬을 게시하며, 필요할 때만 로드됨; Atlassian이 얼리 어답터<br>Tasks와 Elicitation(백그라운드 작업, 작업 중간 확인)이 이제 GA(정식 출시)<br>MCP SDK 다운로드는 월 **7억** 건 돌파([7/28/26](https://claude.com/resources/articles/bringing-mcp-2026-07-28-to-claude) 기준 4억 건에서 증가), Claude용 MCP 커넥터 **10,000+** 개 |
| [Anthropic: Donating Agent Skills to the Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) · 📅 10/22/26 | Agent Skills가 Anthropic 전용 표준에서 Linux Foundation 산하 Agentic AI Foundation으로 이전, MCP와 함께<br>**70+** 개 에이전트 플랫폼이 통합 완료<br>스킬 **100만** 개가 게시되었고 설치 수는 약 **2억 8,000만** 건 |
| [Official MCP Registry](https://registry.modelcontextprotocol.io/) · 📅 10/31/26 | 커뮤니티가 운영하는(Anthropic 제품은 아니지만 Anthropic도 기여) 공개 등재 MCP 서버의 중앙화된 메타데이터 인덱스<br>**10/31/26** 기준 서버 **53,541** 개([Apideck API 집계](https://www.apideck.com/blog/mcp-server-directories)), 아직 프리뷰 라벨<br>Anthropic은 별도로 자체 검증된 Claude 커넥터 디렉터리(Claude 앱 내, 로그인 필요)를 통해 리뷰된 공식 서버를 큐레이션 |

## 🧰 2. 공식 서버

| 도구 | 호스팅 및 인증 | 클라우드 / Data Center | 주요 사항 |
| --- | --- | --- | --- |
| [Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server) (Jira, Confluence, JSM, Compass) · 📄 상시 갱신 문서 | 호스팅형, OAuth(`mcp.atlassian.com/v2/mcp`); [설정 가이드](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/) | 클라우드 전용(Server/Data Center는 아래 커뮤니티 서버로 가능) | [변경 기록](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/9/26<br>[v2 공지](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) · 📅 10/6/26 · **220+** 개 도구, v1 대비 최대 토큰 **25%** 절감<br>[크레딧](https://support.atlassian.com/rovo/docs/rovo-usage-limits/): Standard 사용자당 25, Premium 70, Enterprise 150; 12/3/26부터 초과 시 크레딧당 $0.01<br>12/1/26: 관리자가 하나의 연결로 둘 이상의 사이트와 워크스페이스에 접근할 수 있게 할지 선택 가능(2026년 12월 초 순차 적용)<br>[`generate-status-report`](https://github.com/atlassian/atlassian-mcp-server/tree/main/skills/generate-status-report) 스킬; [Atlassian + Anthropic partnership guide](https://www.atlassian.com/partnerships/anthropic/guide)도 참고 |
| [Trello MCP server](https://trello.com/mcp) · 📄 상시 갱신 문서 | 호스팅형, OAuth 2.0(`mcp.trello.com/v1`); Atlassian Rovo MCP와는 별도로 제공되며, Atlassian은 이를 Trello까지 확장할 계획 | 클라우드 전용 | 보드, 리스트, 카드를 Trello에서와 동일한 접근 권한으로 사용<br>영구 삭제 불가(보관만 가능) |
| [Microsoft Planner MCP server](https://techcommunity.microsoft.com/blog/plannerblog/enable-agentic-work-management-with-microsoft-planner-mcp-server/4529339) · 📅 6/16/26 | Microsoft Work IQ API의 일부 | 클라우드 전용 | 6/16/26 GA<br>기본(Basic) 플랜만 지원; 프리미엄 기능(종속성, 커스텀 필드)은 아직 미지원<br>[공식 Microsoft MCP 서버 카탈로그](https://github.com/microsoft/mcp) |
| [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/) · 📅 11/6/26 | 호스팅형, 관리자 승인 필요 | 클라우드 전용 | Real-Time Search API와 함께 [2/17/26 GA](https://slack.com/blog/news/mcp-real-time-search-api-now-available)<br>메시지 검색, 읽기, 게시<br>[Slackbot MCP Client](https://docs.slack.dev/changelog/2026/06/18/slackbot-mcp-client)(6/18/26)로 Slack이 외부 MCP 서버의 도구를 호출 가능 |
| [GitHub MCP server](https://github.com/github/github-mcp-server) · 📅 12/11/26 | 자체 호스팅/로컬; 읽기 전용 모드 제공 | GitHub.com 및 Enterprise | 이슈, PR, 프로젝트<br>[v2.2.0 "The one with Skills"](https://github.com/github/github-mcp-server/releases/tag/v2.2.0) · 📅 11/16/26 · 서버 지침(instructions)을 `--features=skills`로 필터링된 MCP 스킬로 대체<br>[GitHub 인증 MCP 서버를 통해 Azure DevOps, Trello 등 **17** 개 서비스가 Copilot과 추가 연동, 기존 **30+** 개에 합류](https://blog.github.com/changelog/2026-12-03-connect-azure-devops-trello-cypress-and-more-to-copilot/) · 📅 12/3/26<br>[`list_code_quality_findings` 도구](https://blog.github.com/changelog/2026-12-17-list-github-code-quality-findings-with-the-github-mcp-server/) · 📅 12/17/26 · 에이전트가 저장소의 열린/해제된 Code Quality 발견 사항을 나열·정렬·페이지 탐색한 뒤 `get_code_quality_finding`에 전달해 수정 가능; `code_quality` 툴셋 활성화 필요, GitHub Team 또는 Enterprise Cloud 전용 |
| [GitHub Noodles](https://blog.github.com/changelog/2026-12-15-github-noodles-in-technical-preview/) · 📅 12/15/26 | 테크니컬 프리뷰, 초대/대기자 명단 전용 | GitHub.com | 저장소 옆에 두는 사람과 코딩 에이전트 공용 작업 공간: 문서, 화이트보드, 클릭 가능한 HTML 목업, 담당자와 마감일이 있는 결정 사항<br>Claude를 포함한 로컬 에이전트는 MCP 서버, 도구, 스킬을 번들한 Noodles 플러그인으로 연결해 작업 공간을 읽고 진행 상황을 게시<br>GA 일정은 미정; Noodles 내 Copilot 기능은 GitHub AI Credits로 과금 |
| [MCP Apps in the GitHub Copilot app](https://blog.github.com/changelog/2026-12-16-mcp-apps-in-ghcp-app-public-preview/) · 📅 12/16/26 | 퍼블릭 프리뷰, 연결된 MCP 서버가 MCP App을 반환할 때 트리거됨 | GitHub.com(Copilot 앱) | 도구의 출력이 대화나 세션 사이드 패널 안에서 인터랙티브 UI(차트, 대시보드, 폼)로 렌더링될 수 있음. 예: 지연 시간 차트용 Datadog MCP server, 아키텍처 다이어그램용 Excalidraw MCP server<br>인터랙티브 뷰가 없는 도구는 기존과 동일하게 동작 |
| [Copilot Automations: easier sharing and new tools](https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/) · 📅 12/15/26 | 호스팅형, 클라우드에서 실행되는 자동화(프롬프트 + 트리거 + 도구) | GitHub.com | 자동화를 다른 저장소로 복사하거나, 해당 자동화의 트리거·도구·프롬프트 스냅샷을 담은 링크로 공유할 수 있음<br>이슈/PR 아티팩트를 읽고 생성·관리 가능, 예: 보고된 버그를 재현해 재현 단계를 첨부하거나 브라우저에서 PR을 테스트해 결과를 첨부함 |
| [GitHub Copilot for Jira](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira) (클라우드 에이전트) · 📅 6/25/26 | Atlassian Forge 앱과 GitHub App 둘 다 필요 | Rovo가 활성화된 Jira Cloud + GitHub | 6/25/26 GA([변경 기록](https://github.blog/changelog/2026-06-25-github-copilot-for-jira-is-now-generally-available/)); 할당/@멘션/Jira 자동화 트리거로 초안 PR이 열리고 **진행 상황이 Jira 이슈에 실시간으로 스트리밍됨**<br>프리뷰 기간 중 MCP를 통한 Confluence 컨텍스트 지원이 제공됨; 연결된 GitHub 에이전트 패널에서의 후속 지시가 동일한 PR을 업데이트 |
| [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) · 📅 6/4/26 | 호스팅형, OAuth, Streamable HTTP(`mcp.asana.com/v2/mcp`) | 클라우드 전용 | [v2가 2/4/26 GA, 8/5/26에 v1을 완전히 대체](https://forum.asana.com/t/new-v2-mcp-server-now-generally-available/1122647)<br>[`create_tasks`, `add_comment`, `create_project_status_update`](https://developers.asana.com/docs/mcp-tools-reference) 추가 |
| [monday.com MCP](https://developer.monday.com/api-reference/docs/mondaycom-mcp) · 📄 상시 갱신 문서 | 호스팅형, [모든 계정·플랜에 추가 비용 없이 사전 설치](https://support.monday.com/hc/en-us/articles/28588158981266-Get-started-with-monday-MCP) | 클라우드 전용 | GraphQL API 기반 도구 **60+** 개<br>[SSE는 완전히 폐지되고 Streamable HTTP만 지원](https://developer.monday.com/api-reference/docs/integrate-with-monday-mcp)(`mcp.monday.com/mcp`)<br>앱 개발용 별도 Apps MCP 제공 |
| [Linear MCP server](https://linear.app/docs/mcp) · 📅 12/3/26 | 호스팅형, OAuth 2.1, Streamable HTTP(SSE는 지원 중단되었으나 폴백으로 계속 사용 가능) | 클라우드 전용 | [이니셔티브/마일스톤/프로젝트 업데이트 도구](https://linear.app/changelog/2026-02-05-linear-mcp-for-product-management) 2/5/26에 추가<br>[생성/수정을 `save_issue`로 통합](https://linear.app/changelog/2026-02-26-deeplink-to-ai-coding-tools) 2/26/26<br>[Linear Documents](https://linear.app/changelog/2026-12-03-linear-documents)로 프로젝트와 함께 명세서를 관리하며, Linear Agent나 MCP로 연결된 모든 에이전트가 수정 가능 |
| [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · 📄 상시 갱신 문서 | 호스팅형, OAuth, Streamable HTTP(`mcp.notion.com/mcp`); 자체 호스팅 저장소는 더 이상 적극적으로 관리되지 않음 | 클라우드 전용 | 기존 SSE 엔드포인트는 2/23/27 폐지<br>[Notion 3.8 Skills API](https://www.notion.com/releases/2026-10-13) · 📅 10/13/26 · GitHub를 통해 SKILL.md 페이지를 Claude, ChatGPT 등 다른 에이전트와 동기화<br>[makenotion/claude-code-notion-plugin](https://github.com/makenotion/claude-code-notion-plugin)으로 MCP 서버와 Cookbook 스킬을 원클릭 설치 |
| [Smartsheet MCP server](https://developers.smartsheet.com/ai-mcp/smartsheet/mcp-server) · 📄 상시 갱신 문서 | 호스팅형 | 클라우드 전용 | ChatGPT, Microsoft 365 Copilot, Gemini Enterprise에서도 접근 가능<br>시나리오 플래닝/포트폴리오 도구(`list_portfolios`, `get_portfolio`) 추가<br>스탠드업 준비와 리스크 점검을 위한 오픈소스 CLI Agent Power Tools 제공 |
| [ClickUp MCP server](https://developer.clickup.com/docs/connect-an-ai-assistant-to-clickups-mcp-server) · 📅 10/27/26 | 호스팅형, OAuth 2.1 전용(`mcp.clickup.com/mcp`) | 클라우드 전용 | GA, 도구 **73** 개: 작업, 문서, 시간 추적, 댓글<br>[`clickup_delete_task`/`clickup_delete_comment`](https://developer.clickup.com/docs/mcp-tools)는 민감한 삭제 도구로 분류됨 |
| [ProjectManager MCP server](https://www.projectmanager.com/blog/mcp-server) · 📅 12/7/26 | 호스팅형 | 클라우드 전용 | 실제 프로젝트, 작업, 팀 워크로드에 읽기/쓰기 접근<br>Claude, ChatGPT, GitHub Copilot, Cursor와 연동 |
| [Celoxis MCP](https://www.celoxis.com/kb/latest/mcp/concepts/overview) · 📄 상시 갱신 문서 (베타) | 액세스 토큰, SaaS 및 온프레미스 계정 모두 지원 | 둘 다 | 자연어로 프로젝트, 작업, 담당자, 리포트에 접근하며 사용자 본인 권한을 그대로 따름<br>데스크톱 앱만 지원(ChatGPT Desktop, Claude Desktop, Cursor), 브라우저 기반 클라이언트는 미지원 |
| [Wrike MCP server](https://developers.wrike.com/docs/wrike-mcp-server-overview) · 📄 상시 갱신 문서 | 호스팅형, Streamable HTTP(`mcp.wrike.com/v2`), 모든 플랜에서 베타 종료 | 클라우드 전용 | [도구 **34** 개](https://developers.wrike.com/docs/available-tools-on-wrike-mcp): 검색, 작업/프로젝트 생성, 최대 20개 항목 일괄 업데이트, 승인, 요청 양식<br>삭제, 시간 추적, 웹훅 도구는 아직 미지원<br>Claude, ChatGPT, Gemini에도 내장; v1은 지원 중단(deprecated), 2/28/27에 지원 종료 |
| [Azure DevOps MCP server](https://github.com/microsoft/azure-devops-mcp) · 📅 8/5/26 | 기존 로컬/stdio 서버보다 호스팅형 원격 서버 권장(Streamable HTTP, Microsoft Entra 인증) | Azure DevOps Services(클라우드)만 지원, 온프레미스는 불가 | [8/5/26 GA](https://devblogs.microsoft.com/devops/azure-devops-remote-mcp-server-ga/)<br>작업 항목, PR, 빌드, 테스트 계획<br>전용 Boards 툴셋: 작업 항목 조회, 생성, 수정, 연결, 댓글 |
| [Airtable MCP server](https://airtable.com/developers/agents/mcp/getting-started) · 📄 상시 갱신 문서 | 호스팅형(`mcp.airtable.com/mcp`), 모든 플랜에 포함 | 클라우드 전용 | 8/26에 스킬 라이브러리 추가, 런칭 조율과 로드맵을 위한 product-ops 스킬 포함<br>비빌더(non-builder)는 양식/인터페이스 접근만 가능<br>[자동화](https://community.airtable.com/announcements-6/new-build-and-manage-automations-with-ai-agents-48471)는 사람이 직접 활성화할 때까지 일시 중지 상태로 도착; 레코드 생성/업데이트/조건 일치, 예약 시간, 양식 제출, 뷰 진입 트리거는 완전히 지원 |
| [Basecamp MCP](https://github.com/basecamp/basecamp-cli) · 📄 상시 갱신 문서 | 로컬 stdio 전용, 공식 Basecamp CLI에 내장되어 제공(`basecamp mcp`) | 해당 없음 | 도메인 게이트웨이 도구 **16** 개, `--read-only` 모드 제공<br>웹 기반 클라이언트(ChatGPT, 웹용 Claude)는 아직 Basecamp에 접근 불가 |
| [Coda MCP](https://help.coda.io/hc/en-us/articles/44722661982989-Connect-to-the-Coda-MCP) · 📄 상시 갱신 문서 | 호스팅형, 아직 베타(`coda.io/apis/mcp`), `docs.superhuman.com/apis/mcp`로 이전 중 | 클라우드 전용 | Coda는 7/26에 Superhuman Docs로 이름 변경<br>[도구 **39** 개](https://docs.superhuman.com/@bharat-batra/tools-and-endpoints): 문서, 페이지, 테이블, 콘텐츠, 수식(삭제 포함)<br>전체 접근에는 유료 Doc Maker 시트 필요 |
| [Plane MCP server](https://github.com/makeplane/plane-mcp-server) · 📄 상시 갱신 문서 | 호스팅형(`mcp.plane.so/http/mcp`) 또는 자체 호스팅, MIT 라이선스 | 둘 다(오픈소스) | 도구 **33** 개: 작업 항목, 사이클, 모듈, 릴리스, 고객 |
| [Aha! Software MCP server](https://www.aha.io/blog/introducing-the-aha-software-mcp-server) · 📄 상시 갱신 문서 | 공식 | 클라우드 | 이니셔티브, 기능, 요구사항, 로드맵<br>계정의 AI 제어 설정에서 수정 권한을 활성화하면 레코드 생성/수정 가능(삭제는 불가) |
| [Miro MCP server](https://developers.miro.com/docs/miro-mcp) · 📅 2/2/26 | 공식(`mcp.miro.com`) | 클라우드 | [**19M+** 건의 도구 호출](https://miro.com/blog/miro-mcp-server/)이 2026년 2월 출시 이후 발생; 사용자 4명 중 3명은 엔지니어링 외부(제품, 운영, PM)<br>보드, 다이어그램, 문서, 테이블을 읽고 생성; 코드나 PR로부터 다이어그램 생성; 댓글 스레드 해결 |
| [Lucid MCP server](https://help.lucid.co/hc/en-us/articles/42578801807508) · 📄 상시 갱신 문서 | 공식(`mcp.lucid.app/mcp`) | 클라우드 | 프롬프트로 Lucidchart/Lucidspark 다이어그램과 프로세스 문서를 검색·생성<br>Edit Document API로 다이어그램을 그 자리에서 수정, ChatGPT Apps SDK 연동도 제공([3/26/26 발표](https://www.prnewswire.com/news-releases/lucid-software-advances-mcp-server-offering-and-lucid-ai-capabilities-debuts-process-agent-to-boost-speed-and-clarity-across-teams-302725846.html)) |
| [Figma MCP server](https://developers.figma.com/docs/figma-mcp-server/) · 📄 상시 갱신 문서 | 공식 원격(`mcp.figma.com/mcp`) | 클라우드 | 코드 생성을 위해 디자인 컨텍스트(컴포넌트, 변수, 레이아웃)를 읽음<br>Figma Design, FigJam, Slides에 다시 기록<br>FigJam 로드맵/회고와 오픈 베타 Figma Specs 기능을 통해 PM 업무와도 관련 |
| [Zoom MCP servers](https://developers.zoom.us/docs/mcp/) · 📄 상시 갱신 문서 | 공식 제품군(`mcp.zoom.us`) | 클라우드 | 회의, 녹화, 트랜스크립트, My Notes, Canvas, Zoom 및 연결된 서드파티 앱(Google Drive, Salesforce 등) 전반의 에이전틱 검색<br>Claude, ChatGPT, Codex, Microsoft 365 Copilot용 내장 커넥터 제공 |
| [Google Workspace MCP servers](https://developers.google.com/workspace/guides/configure-mcp-servers) · 📅 11/24/26 | 공식, Google 호스팅 | 클라우드 | 11/24/26 GA: Calendar, Drive, Docs, Sheets, Slides, Chat, Tasks<br>MCP form elicitation(사용자 확인 요청)을 통한 휴먼인더루프 승인이 민감한 작업(전송, 공유, 삭제, 휴지통 이동)을 통제<br>무료 [표준 등급(Standard Tier)](https://developers.google.com/workspace/guides/quota-usage-tiers)은 프로젝트/제품당 일 MCP 요청 **5,000** 건; [AI 에이전트는 REST API 직접 호출 대신 MCP나 Workspace CLI를 사용해야 함](https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html), 2/1/27부터 적용 |
| [Microsoft Agent 365 / Work IQ MCP servers](https://github.com/microsoft/mcp) · 📅 11/3/26 | 사전 인증된 공식 서버, Microsoft 365 Copilot 라이선스와 테넌트 관리자 승인 필요 | 클라우드 | Outlook 메일/캘린더, Teams, SharePoint, OneDrive, Word<br>[Work IQ의 SharePoint 도구](https://techcommunity.microsoft.com/blog/spblog/introducing-sharepoint-tools-in-work-iq/4569917)(SharePoint용 Copilot이 쓰는 것과 동일한 작업 **60+** 개)가 11/3/26 퍼블릭 프리뷰에 도달, Microsoft 365 Copilot 라이선스와 별개로 Copilot Credits로 과금 |
| [Box MCP server](https://developer.box.com/guides/box-mcp) · 📄 상시 갱신 문서 | 공식 호스팅 게이트웨이; 관리자가 Admin Console에서 MCP를 활성화해야 함 | 클라우드 | Box 보안 정책을 그대로 유지<br>기존 자체 호스팅 커뮤니티 서버는 이 호스팅 서버로 대체되어 사용 중단(deprecated) |
| [Dropbox MCP servers](https://help.dropbox.com/integrations/connect-dropbox-mcp-server) · 📄 상시 갱신 문서 | 공식 서버 2종 | 클라우드 | 읽기/쓰기 파일 서버(`mcp.dropbox.com/mcp`, 베타): 파일, Dropbox Sign, Paper<br>읽기 전용 Dash 검색 서버는 연결된 도구(Google Workspace, Slack, GitHub) 전반을 검색 |
| [Salesforce Hosted MCP Servers](https://developer.salesforce.com/blogs/2026/04/salesforce-hosted-mcp-servers-are-now-generally-available) · 📅 4/29/26 | 공식 호스팅, 4/29/26부터 GA | 클라우드 | 조직 데이터, 플로우, Apex 액션을 노출<br>인증된 사용자별로 기존 CRUD/필드 레벨 보안/공유 권한을 그대로 적용<br>Developer Edition 조직은 무료; [프로덕션 조직은 사용량 기반 과금이 필요](https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/hosted-mcp-servers-overview.html)하며, 샌드박스 등 비프로덕션 조직은 과금 없이 운영 |
| [ServiceNow MCP Server Console](https://www.servicenow.com/community/servicenow-otto-articles/action-fabric-mcp-server-mcp-client-and-a2a-explained/ta-p/3557794) · 📅 6/16/26 | 인스턴스 호스팅, ServiceNow AI Control Tower가 관리 | 클라우드(인스턴스 호스팅) | ServiceNow "Action Fabric"의 일부<br>[기본 제공 서버](https://www.servicenow.com/community/itsm-blog/servicenow-launches-out-of-the-box-mcp-servers-for-claude/ba-p/3596376)가 ITSM, ITOM, CMDB, SPM 대상으로 9/10/26에 Claude, Copilot, Gemini용으로 GA<br>Zurich Patch 9 또는 Australia Patch 2 이상 필요 |
| [Workday Agent-Ready Tools](https://www.workday.com/en-us/ai-platform/agent-tools-mcp.html) · 📅 10/23/26 | MCP 기반 커넥터, [Workday Rising 2026](https://newsroom.workday.com/2026-10-13-Workdays-Trusted-Agent-Platform-Now-Delivers-Headless-Access-to-HR-and-Finance%2C-Letting-Customers-Build-and-Run-Lawful-AI-Agents) 기준(10/13/26) 외부 에이전트용 GA | 클라우드 | HR 및 재무 데이터<br>별도의 [Adaptive Planning MCP 서버](https://doc.workday.com/adaptive-planning/en-us/what-s-new/releases/2026r2-release-notes/2026r2-planning-for-hcm-and-financials/adaptive-planning-mcp-server.html)가 10/23/26에 제한적 출시(limited availability)에 도달<br>[Extend Professional 라이선스 필요](https://doc.workday.com/admin-guide/en-us/workday-ai/agents/external-agents/connect-an-external-agent-with-workday-mcp.html) |

## 🔗 3. Jira, Confluence, GitHub: 자동화는 어디까지 가능한가

오늘날 엔드투엔드 PM 파이프라인은 호스팅형 Atlassian 서버, GitHub 서버, CI 시스템을 연결하며, 쓰기 작업이 신뢰 경계를 넘을 때마다 사람의 승인 게이트를 둡니다.

```mermaid
flowchart TD
    A["회의록 또는<br>Slack 스레드"] --> B["에이전트<br>(Claude Code, Copilot)"]
    B --> C["이슈 생성/수정<br>(Atlassian Rovo MCP)"]
    C --> D["PR 오픈, 이슈 연결<br>(GitHub MCP, gh CLI)"]
    D --> E["CI 실행<br>(GitHub Actions, gh aw)"]
    D --> I["Code Quality 발견 사항 나열/분류<br>(GitHub MCP list_code_quality_findings)"]
    E --> H["이슈/PR에 첨부되는 증빙<br>(Copilot Automations 아티팩트)"]
    I --> H
    H --> F["상태 페이지/릴리스 노트<br>(Rovo MCP: Confluence)"]
    F --> G["주간 보고서<br>(generate-status-report 스킬)"]
    E -.->|"승인 게이트"| D
    C -.->|"승인 게이트"| B
```

각 서버 자체 문서를 기준으로 한 **기능 매트릭스**:

| PM 작업 | Atlassian Rovo MCP | sooperset mcp-atlassian | GitHub MCP | gh CLI / Actions |
| --- | --- | --- | --- | --- |
| JQL로 이슈 검색 | ✅ | ✅ | ❌ | ❌ |
| 이슈 생성/전환 | ✅ | ✅ | ❌ (GitHub 이슈만) | ❌ |
| 스프린트 업데이트 | ✅ v2 discover 도구로 가능 | ✅ 전용 스프린트 도구 | ❌ | ❌ |
| Confluence 페이지 생성/수정 | ✅ | ✅ | ❌ | ❌ |
| PR을 이슈에 연결 | ❌ | ❌ | ✅ | ✅ 네이티브 `gh pr`/`gh issue` |
| CI 트리거/조회 | ❌ | ❌ | ✅ `actions` 툴셋 | ✅ `gh run`, `gh workflow` |
| 릴리스 노트 작성 | ⚠️ status-report 스킬 경유, 릴리스 전용은 아님 | ❌ | ⚠️ 아직 전용 릴리스 툴셋 없음 | ✅ `gh release create --generate-notes` |
| 포트폴리오/에픽 롤업(Jira Align) | ✅ `read_jira_align`/`write_jira_align` 툴셋, 11/2/26 추가([변경 기록](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) · 📅 12/9/26) | ❌ | ❌ | ❌ |

| 매트릭스 출처 | 표시 |
| --- | --- |
| [Atlassian Rovo MCP changelog](https://developer.atlassian.com/cloud/rovo-mcp/changelog/) | 📅 12/9/26 |
| [Atlassian MCP brings more of your work within reach of any AI agent](https://www.atlassian.com/blog/company-news/team26-europe-atlassian-mcp) | 📅 10/6/26 |
| [generate-status-report skill](https://github.com/atlassian/atlassian-mcp-server/blob/main/skills/generate-status-report/SKILL.md) | 📄 상시 갱신 문서 |
| [sooperset/mcp-atlassian tools reference](https://mcp-atlassian.soomiles.com/docs/tools-reference) | 📄 상시 갱신 문서 |
| [GitHub MCP server toolsets](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md) | 📄 상시 갱신 문서 |
| [GitHub CLI release docs](https://cli.github.com/manual/gh_release_create) | 📄 상시 갱신 문서 |
| [GitHub Copilot server-to-server authentication GA](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) | 📅 12/3/26 |

여기서는 도구 개수 차트를 생략합니다. 공식 Rovo 수치(도구 **220+** 개)와 GitHub MCP 서버의 기본 **5** 개 + 선택 **18** 개 툴셋은 측정 단위가 다르고, sooperset/mcp-atlassian의 경우 자체 문서, DeepWiki, mcp.so가 활발히 통합 중인 동일 저장소에 대해 각각 다른 도구 총합(**98**, **72**, **77**)을 보고하고 있어, 아직 공정한 단일 축 비교가 불가능하기 때문입니다.

**자동화 수준**:

| 수준 | 무인으로 실행되는 작업 | 가능하게 하는 요소 | 사람이 계속 관여하는 부분 |
| --- | --- | --- | --- |
| 0: 수동 | 없음; PM이 Jira/Confluence/GitHub UI에서 직접 작업 | 해당 없음 | 모든 작업 |
| 1: 보조 읽기 | 에이전트가 검색/읽기 수행(JQL, CI 상태, 페이지 내용) | 위 MCP 서버 중 어느 것이든, 읽기 전용 모드 | 모든 쓰기 작업 |
| 2: 초안 작성 | 에이전트가 검토용 이슈, PR, 상태 페이지 초안을 작성 | Rovo MCP, mcp-atlassian, GitHub MCP(쓰기 스코프 요청) | 초안 승인/게시 |
| 3: 범위 지정 쓰기 | 사전 부여된 OAuth/PAT 범위 내에서 에이전트가 이슈 생성/전환, PR 오픈, Confluence 페이지 수정 | Rovo MCP v2 write/execute 등급, GitHub MCP(비잠금 모드) | 파괴적인 "execute" 작업, 머지 |
| 4: 무인 파이프라인 | 예약되거나 트리거된 에이전트가 단계별 프롬프트 없이 회의록부터 보고서까지 전체 체인을 실행 | `gh aw`(safe-outputs, 위협 탐지, AI 크레딧 상한); [GitHub Copilot server-to-server auth (GA)](https://github.blog/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/) 📅 12/3/26 덕분에 Copilot-SDK 에이전트가 로그인한 사용자의 자격 증명 없이 자체 GitHub App 설치 토큰으로 동작 가능; 다음 gh aw 릴리스에서는 기존 Jira, Linear, Azure DevOps 네이티브 도구를 선언적(declarative) 커넥터 런타임으로 교체 예정([변경 기록, 미출시](https://raw.githubusercontent.com/github/gh-aw/main/CHANGELOG.md) · 📄 상시 갱신 문서) | 프런트매터에 선언된 승인 게이트와 지출 상한만 |

**GitHub Copilot for Jira**는 MCP 설정 없이도 동일한 결과에 도달합니다. PM이 Jira 작업 항목에 에이전트를 할당하면, 아무도 맥락을 수작업으로 전달하지 않아도 풀 리퀘스트가 열립니다. GitHub의 [통합 가이드](https://docs.github.com/en/copilot/how-tos/copilot-integrations/integrate-cloud-agent-with-jira)(📄 상시 갱신 문서)에 나온 단계:

```mermaid
sequenceDiagram
    participant PM
    participant Jira
    participant Copilot as Copilot 클라우드 에이전트
    participant GitHub
    PM->>Jira: @GitHub Copilot 할당 또는 Jira 자동화 규칙
    Jira->>Copilot: 작업 항목 컨텍스트 전달
    Copilot->>GitHub: 초안 풀 리퀘스트 오픈
    Copilot-->>Jira: 채팅 패널에 실시간으로 진행 상황 스트리밍
    PM->>GitHub: 에이전트 패널에서 후속 조치(Jira에서 연결됨)
    GitHub->>Copilot: 동일한 풀 리퀘스트 업데이트
```

## 🌐 4. 커뮤니티 서버

| 출처 | 내용 |
| --- | --- |
| [sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian) · 📅 12/10/26 | 공식 Rovo 서버가 클라우드 전용이라 Jira/Confluence Server 및 Data Center(8.14+/6.0+)의 실질적 기본 선택지<br>스타 **6,209** 개, MIT 라이선스, PyPI 릴리스 12/10/26; PAT, mTLS, OAuth 2.0 지원<br>v0.17.0에서 [CVE-2026-27825](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-xjgw-4wvw-rgm4)(파일 쓰기를 통한 코드 실행, CVSS 9.0) 및 [CVE-2026-27826](https://github.com/sooperset/mcp-atlassian/security/advisories/GHSA-7r34-79r5-rcc9)(헤더 SSRF, CVSS 8.2) 패치<br>2026년 [보안 권고 **74**건](https://github.com/sooperset/mcp-atlassian/security/advisories) 게시, 최신 수정은 v0.24.9 |
| [Softeria ms-365-mcp-server](https://github.com/softeria/ms-365-mcp-server) · 📄 상시 갱신 문서 | Graph API를 통해 Outlook, Teams, SharePoint, OneDrive를 다룸<br>위의 공식 Microsoft Agent 365/Work IQ 서버와 달리 Microsoft 365 Copilot 라이선스 불필요 |
| [ankitpokhrel/jira-cli](https://github.com/ankitpokhrel/jira-cli) · 📄 상시 갱신 문서 | 대화형 터미널 Jira 클라이언트(MCP 아님): 전환, 연결, 복제, CSV/JSON 출력을 지원하는 TUI<br>PAT/bearer, basic, mTLS 인증; 최신 릴리스 v1.7.0, 여전히 활발히 PR 반영 중(페이지네이션, worklog CRUD) |

## 📚 5. 스킬 라이브러리

| 출처 | 내용 |
| --- | --- |
| [alirezarezvani/claude-skills: project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management) · 📄 상시 갱신 문서 | senior-pm(포트폴리오 상태, 리스크, 리소싱), scrum-master, jira-expert, confluence-expert, meeting-analyzer<br>고정 일정 대신 몬테카를로 예측 사용 |
| [langpingxue/atlassian-skills](https://github.com/langpingxue/atlassian-skills) · 📄 상시 갱신 문서 | 클라우드 및 Data Center용 Jira, Confluence, Bitbucket 특화 스킬<br>읽기 전용 버전 포함 |
| [phuryn/pm-skills](https://github.com/phuryn/pm-skills) · 📄 상시 갱신 문서 | 스킬 **72** 개(그리고 9개 플러그인에 걸친 체인형 워크플로 42개), 제품 관리(PM) 쪽에 더 가까움(디스커버리, 우선순위화, 전략, 시장 출시 전략(go-to-market)) |
| [SpillwaveSolutions/jira](https://github.com/SpillwaveSolutions/jira) · 📄 상시 갱신 문서 | Atlassian MCP 서버 기반의 JIRA 특화 스킬<br>이슈, 에픽, 스프린트, 그리고 여러 고객사를 넘나드는 컨설턴트를 위한 다중 인스턴스 설정을 포괄 |
| [numal-ai/project-manager-skills](https://github.com/numal-ai/project-manager-skills) · 📄 상시 갱신 문서 | Claude Code, Claude Cowork, claude.ai, OpenAI Codex용 무료 스킬 **17** 개<br>상태 보고서, RAID 로그, 의사결정 로그, 회의록/안건, RACI 매트릭스, 이해관계자 맵과 커뮤니케이션 계획, 변경 관리, 교훈 등록부(lessons-learned register)<br>스킬별 개별 설치, 예: `/plugin install raid-log --marketplace numal-ai/project-manager-skills` |

## 💻 6. CLI 확장

| 출처 | 내용 |
| --- | --- |
| [Codex for (almost) everything](https://openai.com/index/codex-for-almost-everything/) (OpenAI) · 📅 4/16/26 | 스킬, 앱 연동, MCP 서버를 결합한 Codex 플러그인 **90+** 개 추가<br>Atlassian Rovo(Jira 관리 지원), GitLab Issues, Microsoft Suite 플러그인 포함 |
| [Conductor for Gemini CLI](https://www.scriptbyai.com/project-manager-gemini-cli-conductor/) · 📄 상시 갱신 문서 | 무료 오픈소스 Gemini CLI 확장<br>마크다운 계획(`workflow.md`/`plan.md`, `/conductor:setup`과 `/conductor:implement`로 편집)을 관리형 구현으로 전환<br>[자동 가이드라인, 테스트, 보안 리뷰 게이트](https://developers.googleblog.com/conductor-update-introducing-automated-reviews/) 2/13/26 추가 |
| [GitHub Agentic Workflows (`gh aw`)](https://github.github.com/gh-aw/) · 📄 상시 갱신 문서 | [**10/28/26** GA](https://blog.github.com/changelog/2026-10-28-github-agentic-workflows-generally-available/); 마크다운 워크플로와 프런트매터를 `.lock.yml` GitHub Actions 파일로 컴파일하는 `gh` CLI 확장<br>엔진으로 Copilot, Claude Code, Codex, Gemini, Pi 중 선택해 실행; 기본값은 읽기 전용이며 쓰기 작업은 "safe outputs"로 처리<br>AI Credits로 지출 추적, `gh aw forecast`/`gh aw audit`, 실행당 기본 상한 **1,000** AIC |
| [Copilot CLI v1.0.128](https://github.com/github/copilot-cli/releases/tag/v1.0.128) · 📅 12/16/26 | Agent Plugins 1.1 지원 추가: Copilot CLI 세션에 로드 가능한 이식형 훅과 스킬, MCP 프로필 및 확장<br>같은 릴리스에서 GPT-6.3 Astra 오디오 녹음 첨부 기능과 조직 단위 모델 선호도 제어 추가 |

GitHub의 [Automated issue triage gallery example](https://github.github.com/gh-aw/gallery/ai-issue-triage/) (📄 상시 갱신 문서)은 새로 열리거나 재오픈된 모든 이슈에서 실행되는 `gh aw` 워크플로를 보여줍니다(`gh aw add-wizard githubnext/agentics/issue-triage`):

```mermaid
flowchart TD
    A["이슈 오픈 또는 재오픈"] --> B["에이전트가 이슈와 저장소를 읽음,<br>읽기 전용 권한"]
    B --> C["완성도 확인,<br>관련 이슈 및 중복 이슈 검색"]
    C --> D["이슈 유형<br>및 우선순위 라벨 선택"]
    D --> E["Safe outputs는 허용된 라벨만 쓰기<br>(최대 4개)와 코멘트 한 개"]
    E --> F["트리아지 보고서 또는<br>구체적인 확인 질문"]
```

## 🧪 7. 예시

| 출처 | 내용 |
| --- | --- |
| [Ready Solutions AI: Connecting Claude to Jira, GitHub, and Confluence](https://readysolutions.ai/blog/2026-03-29-connecting-claude-jira-github-confluence-mcp/) · 📅 7/1/26 | 세 MCP 서버를 한 번에 연결; Claude에 티켓 하나를 조사해 달라고 요청하면 해당 티켓, 댓글, 연결된 티켓, 연결된 Confluence 페이지까지 모두 가져옴<br>"내가 직접 수작업으로 조립했다면 2시간 걸렸을 작업"이 "약 2분"으로 단축 |
| [Code With Seb: Claude Code + Jira/Linear issue-driven development](https://www.codewithseb.com/blog/claude-code-jira-linear-issue-driven-dev-guide) · 📅 4/20/26 | 한 문장짜리 티켓 참조만으로 티켓을 불러오고, 파일을 찾아 수정하고, 테스트하고, 커밋하고, 상태를 업데이트 |
| [DEV: Automating Jira ticket investigation with Claude Code and MCP](https://dev.to/__f4d90f1f20b8/how-i-automate-jira-tickets-investigation-using-claude-code-mcp-5haj) · 📅 4/19/26 | Jira + Confluence + Slack<br>막힌 티켓에 대한 확인 요청을 자동으로 초안 작성 |
| [mySecond: Connect Claude Code to Linear, Jira, Slack, and your PM stack](https://mysecond.ai/blog/mcp-integrations-product-management) · 📅 3/26/26 | 스프린트 데이터를 가져와 이해관계자 업데이트 초안을 작성하고, 한 세션 안에 Slack에 게시 |
| [Irtiza Hafiz: 6 useful MCPs for engineering managers using Claude Code](https://irtizahafiz.com/blog/6-useful-mcps-for-engineering-managers) · 📅 5/16/26 | Sourcegraph, Slack, Confluence, Jira MCP를 결합해 Slack 맥락으로 티켓을 생성하고, 티켓 상태를 요약하고, 스프린트 워크로드를 평가 |

⬅ [03 내장 에이전트](03-built-in-agents.md) · [목차로 돌아가기](README.md) · [05 결과](05-real-world-results.md) ➡
