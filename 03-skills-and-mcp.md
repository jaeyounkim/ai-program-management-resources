# Skills and MCP servers for program management

MCP (Model Context Protocol) servers let an AI assistant read and write your PM tools; skills package a repeatable workflow (instructions plus scripts) the assistant loads on demand.

- Background
  - [Model Context Protocol: introduction](https://modelcontextprotocol.io/docs/getting-started/intro) · 📄 Living doc
  - [Anthropic: Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) · 📄 Living doc
  - [anthropics/skills](https://github.com/anthropics/skills): official example skills; template for writing your own. · 📄 Living doc
- Official MCP servers for PM tools (all hosted, OAuth sign-in)
  - [Atlassian Rovo MCP server](https://github.com/atlassian/atlassian-mcp-server) (Jira, Confluence, JSM, Compass): [setup guide](https://support.atlassian.com/atlassian-ai-gateway/docs/get-started-with-the-atlassian-remote-mcp-server/); includes a [`generate-status-report`](https://github.com/atlassian/atlassian-mcp-server/tree/main/skills/generate-status-report) skill that queries Jira and publishes an executive report to Confluence. · 📄 Living doc
  - [Microsoft Planner MCP server](https://techcommunity.microsoft.com/blog/plannerblog/enable-agentic-work-management-with-microsoft-planner-mcp-server/4529339): create and update plans and tasks; [catalog of official Microsoft MCP servers](https://github.com/microsoft/mcp). · 📅 6/23/26
  - [Slack MCP server](https://docs.slack.dev/ai/slack-mcp-server/): search, read, and post messages; needs admin approval. · 📄 Living doc
  - [GitHub MCP server](https://github.com/github/github-mcp-server): issues, PRs, projects; read-only mode available. · 📄 Living doc
  - [Asana MCP server](https://developers.asana.com/docs/using-asanas-mcp-server) · 📄 Living doc
  - [monday.com MCP](https://developer.monday.com/api-reference/docs/mondaycom-mcp) · 📄 Living doc
  - [Linear MCP server](https://linear.app/docs/mcp) · 📄 Living doc
  - [Notion MCP](https://developers.notion.com/guides/mcp/get-started-with-mcp) · 📄 Living doc
- Community skill libraries for PM work (review before installing)
  - [alirezarezvani/claude-skills: project-management](https://github.com/alirezarezvani/claude-skills/tree/main/project-management): senior-pm (portfolio health, risk, resourcing), scrum-master, jira-expert, confluence-expert, meeting-analyzer; Monte Carlo forecasts instead of fixed dates. · 📄 Living doc
  - [borghei/Claude-Skills: project-management](https://github.com/borghei/Claude-Skills/tree/main/project-management): status updates, cycle time, dependency tooling across Jira, Linear, Notion, Confluence. · 📄 Living doc
  - [phuryn/pm-skills](https://github.com/phuryn/pm-skills): 100+ skills, more product-management oriented (discovery, prioritization, strategy). · 📄 Living doc
- Worked examples
  - [DEV: Automating Jira ticket investigation with Claude Code and MCP](https://dev.to/__f4d90f1f20b8/how-i-automate-jira-tickets-investigation-using-claude-code-mcp-5haj): Jira + Confluence + Slack, auto-drafts clarification requests for blocked tickets. · 📅 4/19/26
  - [mySecond: Connect Claude Code to Linear, Jira, Slack, and your PM stack](https://mysecond.ai/blog/mcp-integrations-product-management): pull sprint data, draft the stakeholder update, post it to Slack in one session. · 📅 3/26/26

[Back to index](README.md)
