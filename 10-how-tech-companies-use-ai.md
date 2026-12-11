# How tech companies use AI for program and product management

How top tech companies use the latest LLMs and AI agents internally to raise productivity and run programs, projects, and product work. Public sources only, last 12 months. First-party company posts unless a publisher is named; numbers are self-reported. Companies A to Z, newest first within each.

## Contents

- [Patterns across companies](#patterns-across-companies)
- [Token budgets per person](#token-budgets-per-person)
- Companies: [Adobe](#adobe) · [Airbnb](#airbnb) · [Amazon](#amazon) · [AMD](#amd) · [Anthropic](#anthropic) · [Asana](#asana) · [Block](#block) · [Box](#box) · [Cisco](#cisco) · [Coinbase](#coinbase) · [DoorDash](#doordash) · [eBay](#ebay) · [Figma](#figma) · [Google](#google) · [HubSpot](#hubspot) · [IBM](#ibm) · [Instacart](#instacart) · [Intel](#intel) · [LinkedIn](#linkedin) · [Meta](#meta) · [Microsoft](#microsoft) · [Netflix](#netflix) · [Notion](#notion) · [NVIDIA](#nvidia) · [Okta](#okta) · [OpenAI](#openai) · [Oracle](#oracle) · [PayPal](#paypal) · [Ramp](#ramp) · [Salesforce](#salesforce) · [ServiceNow](#servicenow) · [Shopify](#shopify) · [Snowflake](#snowflake) · [Stripe](#stripe) · [Tesla](#tesla) · [Uber](#uber) · [Zapier](#zapier)

## Patterns across companies

- **Agents for everyone, not just engineers**
  - OpenAI: Legal, Finance, and Recruiting made Codex their main AI tool around April 2026.
  - Stripe Kai: 83% of employees weekly. Cisco: 90% adoption. Uber Vibe: most app builders are outside engineering.
- **One connector layer, many agents**
  - DoorDash Agent Gateway (200+ MCP servers), Stripe Toolshed (about 500 tools), Shopify's single LLM proxy, Uber Vibe on an MCP server plus skills.
- **AI does the PM chores**
  - Figma's PM OS: 31 shared skills, including a "what's up" digest of Slack and projects run six times a day.
  - Uber's PRD Evaluator scores a PRD before leadership review; Notion routes all product feedback to the right team automatically.
- **The bottleneck moves to specs, review, and coordination**
  - Amazon: the hard part is "crafting the right specification and the tests"; Oracle: new bottlenecks in testing, validation, and release management.
  - Okta: communication and waiting on decisions took over half of engineers' time.
- **Usage gets measured, then budgets get capped**
  - Uber, Apple, Salesforce, and Tesla moved to per-person spending caps in 2026; Meta and Microsoft moved away from rewarding raw token counts.

## Token budgets per person

Publicly reported AI token budgets, caps, and targets, normalized to USD per person per month (daily figures × 21.7 workdays, weekly × 52 / 12). Most companies publish no number.

```mermaid
xychart-beta horizontal
    title "AI token spend per person per month (USD)"
    x-axis ["NVIDIA target", "OpenAI researcher (actual)", "Apple cap", "Uber cap per tool", "Salesforce cap (top tier)", "Tesla cap"]
    y-axis "USD per month" 0 --> 22000
    bar [20833, 13020, 4333, 1500, 1000, 867]
```

- **NVIDIA (target)**: a $500,000 engineer should use at least $250,000 of tokens a year, about $20,833 a month.
  - [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/jensen-huang-says-nvidia-engineers-should-use-ai-tokens-worth-half-their-annual-salary-every-year-to-be-fully-productive-compares-not-using-ai-to-using-paper-and-pencil-for-designing-chips) · 📅 3/23/26
- **OpenAI (actual)**: by mid-August the median researcher used more than $600 a day of inference at API prices.
  - [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26
- **Apple (cap)**: some engineers' daily limit cut from $300 to $200, with $100 planned for some teams.
  - [The State of AI, citing Bloomberg](https://www.thestateofai.com/news/apple-employee-ai-spending-caps) · 📅 11/4/26
- **Uber (cap)**: $1,500 a month per employee per agentic coding tool, after spending its annual AI budget in four months; engineers had been running $500 to $2,000 a month.
  - [TechCrunch](https://techcrunch.com/2026/06/02/uber-caps-employee-ai-spending-after-blowing-through-budget-in-four-months/) · 📅 6/2/26
- **Salesforce (cap by role)**: $1,000 a month for technical sales, $500 for technical customer success and professional services, $100 for non-technical roles.
  - [Digital Journal](https://www.digitaljournal.com/article/salesforce-sets-monthly-ai-spending-limits-by-job-role/) · 📅 12/1/26
- **Tesla (cap)**: $200 a week, manager sign-off above it; Grok and other xAI betas excluded. Some engineers had used thousands of dollars of tokens a week.
  - [Electrek](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) · 📅 7/2/26
- **Shopify (unlimited)**: Tobi Lütke: "We have an unlimited token policy... We want people to use it a lot."
  - [Uncapped podcast](https://uncappedpod.com/p/tobi-lutke-building-shopify-and-the) · 📅 5/28/26
- **Microsoft (division budgets, no number)**: engineers spend "hundreds of dollars a month to a few thousand dollars in tokens"; "Tokenmaxxing is not what we are optimizing for."
  - [The Next Web](https://thenextweb.com/news/microsoft-tokenmaxxing-ai-spending-limits) · 📅 8/4/26

## Adobe

- [How Adobe's AI-powered innovation is redefining the future of marketing](https://business.adobe.com/blog/how-adobes-ai-powered-innovation-is-redefining-the-future-of-marketing) · 📅 3/18/26
  - "Customer Zero": Adobe's marketing team runs on its own AI products (Firefly, GenStudio, Workfront).
  - Workfront is the system of record, so agencies and internal teams see planning and project management across every campaign element.

## Airbnb

- [How Airbnb evaluates coding models](https://airbnb.tech/ai-ml/how-airbnb-evaluates-coding-models/) · 📅 12/2/26
  - 14 benchmark suites, 241 real engineering tasks, run on every new model release before teams switch.
  - Tasks come partly from engineers donating scrubbed coding-agent sessions.

## Amazon

- [Two pizzas and a prototype: how agentic AI is rewiring Amazon's teams](https://www.geekwire.com/2026/how-agentic-ai-is-rewiring-amazons-teams-and-upending-its-traditions/) (GeekWire) · 📅 6/16/26
  - A six-engineer team rebuilt the Bedrock inference engine in 76 days, against an original estimate of 30 developers and 12 to 18 months.
  - Teams that restructured their workflow around AI saw a median 4.5x productivity gain; teams that bolted AI onto old processes did not.
  - New bottleneck: "crafting the right specification and the tests and the right product and customer experience."

## AMD

- [AI productivity at scale: from everyday assistance to autonomous execution](https://www.amd.com/en/blogs/2026/ai-productivity-at-scale.html) (AMD public blog) · 📅 9/10/26
  - ACE (AMD Concierge for Employees): an agentic front door for employee productivity inside Microsoft Teams.

## Anthropic

- [Working at the frontier shapes expectations for the future](https://www.anthropic.com/research/expectations-for-the-future) · 📅 10/16/26
  - By August 2026 Anthropic ran six times more AI agents than employees; agents passed employees in hours worked by March 2026.
  - More code per person, more sales closed per rep, more contracts processed; the bottleneck is now human attention, so staff build ways to monitor their agents.
- [How one Anthropic seller rebuilt his team's workflows with Claude Code](https://claude.com/resources/articles/how-anthropic-uses-claude-gtm-engineering) · 📅 6/5/26
  - An account executive with no coding background built a Gmail drafting app on the Claude API, saving 2 to 3 hours a day, and became the go-to-market team's product manager.
- [Cat Wu: AI will anticipate your needs](https://techcrunch.com/2026/05/13/anthropics-cat-wu-says-that-in-the-future-ai-will-anticipate-your-needs-before-you-know-what-they-are/) (TechCrunch) · 📅 5/13/26
  - The Claude Code and Cowork product lead describes moving from synchronous work to automated "routines," and next to Claude setting up automations unprompted.
- [Product development in the agentic era](https://claude.com/blog/product-management-on-the-ai-exponential) · 📅 4/29/26
  - A Claude Managed Agents PM had a working end-to-end prototype in an afternoon and reshaped the API design from what it revealed.
  - "API design used to live in documents and comment threads... a spec can fall apart the first time you try to build against it."
  - She spins up small agents for each job: an outlier-finding query agent with memory, a developer-sentiment monitor.
- [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) · 📅 date not shown (cites May 2026 data)
  - More than 80% of code merged at Anthropic was written by Claude as of May 2026.
  - Engineers ship about 8x as much code per quarter as in 2021 to 2025, which Anthropic says "is almost certainly an overstatement of the true productivity gain."

## Asana

- [3 AI workflows that transform customer research](https://asana.com/resources/get-closer-to-your-customers-with-ai) · 📅 5/16/26
  - Asana's own UX research team uses AI Studio to turn product briefs into research objectives and auto-generate project plans (method, sample size, timeline).
  - Built after recruiting and operations were found to cause 36.3% of research project delays.

## Block

- [How Block deployed AI agents to 12,000 employees in 8 weeks](https://chainofthought.show/podcast/48-how-block-deployed-ai-agents-to-12-000-employees-in-8-weeks-w-mcp-angie-jones/) (Chain of Thought podcast) · 📅 1/21/26
  - Block rolled its open-source agent goose out to all 12,000 employees in about 8 weeks, with "no playbook."

## Box

- [How AI transformation really happens](https://blog.box.com/coo-ai-transformation-lessons) · 📅 3/31/26
  - Phases: "Let a thousand flowers bloom," then "No Boxer left behind" (training for everyone), then scaling to production, then redesigning workflows.

## Cisco

- [MyAgent and the rise of ambient intelligence](https://blogs.cisco.com/news/my-agent-and-the-rise-of-ambient-intelligence-ciscos-next-step-in-enterprise-ai) · 📅 8/27/26
  - MyAgent is rolling out to 90,000 employees; work moves from chat into supervised workflows across Outlook, Webex, Jira, and SharePoint.
- [From AI experiments to 90% adoption](https://blogs.cisco.com/news/from-ai-experiments-to-90-adoption-how-cisco-operationalized-ai-at-scale) · 📅 7/27/26
  - Internal platform Circuit: 100,000+ users, 90% adoption. "We didn't get there through mandates or usage targets."
  - Engineers save about 6 hours a week, other employees about 5.

## Coinbase

- [Coding had a concurrency problem: how Mux helped solve it](https://www.coinbase.com/blog/coding-had-a-concurrency-problem-how-mux-helped-solve-it) · 📅 5/11/26
  - Mux, an internal tool for running many coding agents in parallel, is used by 600+ engineers across every org.
  - Mux users merged 3.5x more pull requests per engineer (39.6 vs 11.4).

## DoorDash

- [Delegating engineering work to cloud-based agents](https://careersatdoordash.com/blog/delegating-engineering-work-to-cloud-based-agents/) · 📅 8/11/26
  - The Flux platform automated 130,000 engineering tasks in one month; 300+ playbooks.
  - Flux Responder: an internal Slack agent built on the same platform.
- [A centralized gateway for AI agent tool access](https://careersatdoordash.com/blog/how-doordash-built-a-centralized-gateway-for-ai-agent-tool-access/) · 📅 7/30/26
  - 200+ MCP servers behind one Agent Gateway; millions of authenticated tool calls a week.
- [An AI code reviewer engineers actually listen to](https://careersatdoordash.com/blog/doordash-built-an-ai-code-reviewer-engineers-actually-listen-to/) · 📅 5/11/26
  - Reviews 10,000+ pull requests a week across 56 repos, loading only the rules relevant to what the change touches.
  - 60.2% of high and critical findings are acted on before merge, up from 46% with the previous vendor tool.

## eBay

- [How eBay is scaling enterprise AI responsibly](https://onug.net/blog/how-ebay-is-scaling-enterprise-ai-responsibly/) (ONUG) · 📅 8/7/26
  - Agents help developers navigate about 3,000 microservices and hand off to a human when they cannot answer.
  - "Not primarily about deploying more tools, it is about changing how the organization operates."

## Figma

- [Inside a Figma PM's AI toolkit](https://www.figma.com/blog/inside-a-figma-pms-ai-toolkit/) · 📅 12/9/26
  - "PM OS": a shared toolkit of 31 AI skills built for Figma's product managers.
  - A "what's up" skill runs six times a day: pulls relevant Slack threads and projects together, who the PM owes things to, which decisions are outstanding.
  - Another skill answers "who works on what" across org chart tools that are not stitched together.
  - Started in a small Slack channel; at an offsite every PM installed it, used it, and improved it.

## Google

In short: agentic coding is a daily habit for 100,000+ Googlers, agents now do large migrations with engineers, and AI use counts in performance reviews, including for non-technical roles.

- [How autonomous agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/) · 📅 11/30/26
  - More than 100,000 Googlers build with Antigravity and Gemini 4 every day in production repositories.
  - Five weeks of internal use on multi-package migrations and cross-system root-cause work shaped the new `/swarm` feature.
  - Engineers asked to see what agents do, so Swarm has a live message board, agent roster, and trajectory graph.
- [Sundar Pichai at Google Cloud Next 2026](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/cloud-next-2026-sundar-pichai/) · 📅 4/22/26
  - 75% of all new code at Google is AI-generated and approved by engineers, up from 50% last fall.
  - A complex internal code migration done by agents and engineers together finished six times faster than one a year earlier with engineers alone.
  - Engineers are moving to "orchestrating fully autonomous digital task forces."
- [Google's internal AI coding tool is so popular it's now restricted](https://trak.in/stories/googles-internal-ai-coding-tool-is-so-popular-that-its-now-restricted-within-office/) (Trak.in) · 📅 4/2/26
  - Internal agent "Agent Smith" runs coding and system tasks asynchronously; employees assign work from their phones and check back later.
  - Demand grew so fast that access had to be restricted.
- [Google broadens AI use for non-technical teams in performance reviews](https://www.storyboard18.com/digital/google-expands-ai-access-to-non-technical-employees-90974.htm) (Storyboard18, citing Business Insider) · 📅 2/27/26
  - AI tool use counts in GRAD, Google's review process, for sales, strategy, and other non-technical roles.
  - Senior staff are expected to show more AI fluency than junior staff.

## HubSpot

- [How we build with AI](https://www.hubspot.com/company-news/how-we-build-with-ai) · 📅 5/22/26
  - 100% of engineers use AI; 96% adoption and a 60% velocity increase by the end of phase 2.

## IBM

- [IBM as Client Zero](https://www.ibm.com/case-studies/ibm-client-zero) · 📅 1/15/26
  - $4.5 billion in productivity gains from AI, hybrid cloud, automation, and consulting; 155+ AI use cases across core functions.

## Instacart

- [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/02/12/instacart-cart-q4-2025-earnings-call-transcript/) (The Motley Fool transcript) · 📅 2/12/26
  - Average output per engineer up nearly 40% year over year; 10% of engineers up 80%.

## Intel

- [Intel and Google Cloud collaborate on Intel's AI-enabled transformation](https://www.googlecloudpresscorner.com/2026-07-16-Intel-and-Google-Cloud-Announce-Collaboration-to-Accelerate-Intels-AI-Enabled-Enterprise-Transformation) (press release) · 📅 7/16/26
  - Gemini Enterprise rolls out across engineering, supply chain, and corporate operations as "a central hub to build and deploy agents."

## LinkedIn

- [High-signal AI code review that adapts to your codebase at scale](https://www.linkedin.com/blog/engineering/ai/high-signal-ai-code-review-that-adapts-to-your-codebase-at-scale) · 📅 8/13/26
  - Multi-agent review: 79,000+ reviews a week across 40,000+ pull requests in 7,500+ repos.
  - 63.9% of review suggestions accepted.

## Meta

- [How Meta uses AI agents to scale ML innovations across ads ranking models](https://engineering.fb.com/2026/11/18/ml-applications/ai-agents-to-scale-ml-innovations-across-ads-ranking-models/) · 📅 11/18/26
  - Agents now do over 60% of the work of carrying proven techniques across models; 3x engineering productivity and an estimated $45M+ compute savings this year.
- [How Meta built Forum with AI-native engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) · 📅 10/15/26
  - "Human-on-the-loop": the agent loops plan, implement, build, test, correct; the engineer sets the goal and approves.
  - "Done" means verified (tests and visual checks pass), not code volume.
- [Meta turned engineers' judgment into agent skills](https://leaddev.com/software-quality/meta-turned-engineers-judgment-into-agent-skills) (LeadDev) · 📅 10/5/26
  - Senior engineers' review judgment is packaged as reusable agent skills.
- [Zuckerberg's own town hall on agentic development](https://finance.yahoo.com/technology/ai/articles/zuckerberg-promised-ai-replace-engineers-183523439.html) (Yahoo Finance) · 📅 7/7/26
  - "The trajectory of the agentic development over at least the last four months hasn't really accelerated in the way that we expected."
- [Meta makes AI adoption part of performance reviews](https://www.eweek.com/news/meta-ai-performance-reviews/) (eWeek) · 📅 2/4/26
  - "AI-driven impact" became a formal input to promotions and bonuses in 2026.
- [Q4 2025 earnings call](https://www.fool.com/earnings/call-transcripts/2026/01/28/meta-meta-q4-2025-earnings-call-transcript/) (The Motley Fool transcript) · 📅 1/28/26
  - CFO Susan Li: output per engineer up 30% since the start of 2025, mostly from agentic coding; power users up 80%.

## Microsoft

- [Customer Zero guide: enabling agent creation across Microsoft 365 Copilot, Copilot Studio, and Foundry](https://www.microsoft.com/insidetrack/blog/our-customer-zero-guide-enabling-agent-creation-across-microsoft-365-copilot-copilot-studio-and-foundry/) (Inside Track) · 📅 10/8/26
  - Employees build agents for project information, meeting preparation, team knowledge hubs, and readiness.
  - DigitalMe: a Copilot Studio digital twin that scales a change-management lead's expertise in Teams and Outlook.
- [From alerts to action: AI agents in network operations](https://www.microsoft.com/insidetrack/blog/from-alerts-to-action-how-ai-agents-are-reshaping-network-operations-at-microsoft/) (Inside Track) · 📅 9/10/26
  - Falcon Agent handles about 60% of incident volume; users saved about 300 hours in the first months.
- [Implementing Agent 365: governing AI agents at Microsoft](https://www.microsoft.com/insidetrack/blog/implementing-agent-365-how-were-governing-and-managing-ai-agents-at-microsoft/) (Inside Track) · 📅 8/6/26
  - Manual review of "hundreds of thousands of agents" is impossible, so oversight runs on rules engines and bulk actions.
- [Powering the technical veracity of AI with a Center of Excellence](https://www.microsoft.com/insidetrack/blog/powering-the-technical-veracity-of-ai-at-microsoft-with-a-center-of-excellence/) (Inside Track) · 📅 4/16/26
  - A CoE was formed after inconsistent standards and manual reporting spread across teams building agents.
- [Picking the right Copilot for the job](https://www.microsoft.com/insidetrack/blog/picking-the-right-copilot-for-the-job-tips-from-our-experience-at-microsoft/) (Inside Track) · 📅 2/12/26
  - Copilot Notebooks for project work: gather files, references, and notes, let Copilot reason over all of them, share with the team.

## Netflix

- [How Netflix's Commerce team rebuilt its SDLC around AI coding agents](https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/) (InfoQ) · 📅 11/23/26
  - 45 architecture decision records written for both people and agents.
  - The review agent posts only verified blockers, each with evidence, a fix, and the rule it breaks.
  - No Sev 1 incidents in 2026 on a core service, 32% more pull requests year over year, developer NPS from -3 to +25.

## Notion

- [How Notion uses Custom Agents](https://www.notion.com/blog/how-notion-uses-custom-agents) · 📅 2/24/26
  - Product Operations' "Feedback Router" agent reads the #all-feedback Slack channel, finds the product area, and creates tasks for the right team.

## NVIDIA

- [NVIDIA gives its staff Perplexity's AI agent after a 2M-session pilot](https://thenextweb.com/news/nvidia-perplexity-computer-employees-rollout) (The Next Web) · 📅 12/8/26
  - Field operations, GeForce business planning, AV engineering, and IT use it to automate research and reporting.
  - One team cut its weekly strategy report from over an hour to minutes.
- [GPT-5.5 powers Codex on NVIDIA infrastructure](https://blogs.nvidia.com/blog/openai-codex-gpt-5-5-ai-agents/) · 📅 4/23/26
  - 10,000+ NVIDIANs across engineering, product, legal, marketing, finance, sales, HR, and operations use Codex.
  - Each employee gets a cloud VM; zero data retention; agents get read-only production access.

## Okta

- [Does AI increase engineering productivity? Okta study](https://www.okta.com/blog/industry-insights/ai-engineering-productivity-okta-study/) · 📅 10/29/26
  - After Claude Code rolled out in early 2026, monthly pull requests per engineer rose 37% (295 engineers).
  - In 18 months with Copilot before that, output per engineer did not improve; communication and waiting on decisions and dependencies took over half of engineers' time.

## OpenAI

- [Research acceleration: a view inside OpenAI](https://openai.com/index/research-acceleration-view-inside-openai/) · 📅 9/6/26
  - The research org uses 3.1 agent-workdays for every human workday.
- [The shift to agentic AI: evidence from Codex (PDF)](https://cdn.openai.com/pdf/5d1e1489-21c0-43e4-9d42-f87efdbf0082/the-shift-to-agentic-ai-evidence-from-codex.pdf) · 📅 6/25/26
  - 97.9% of employees use Codex, up from about 40% in August 2025.
  - Non-developer users grew 137x since August 2025, faster than developers.
  - Self-reported; [The Register](https://www.theregister.com/ai-and-ml/2026/06/25/openai-says-979-percent-of-its-employees-are-now-using-agents/5262499) notes output tokens measure volume, not productivity.
- [How agents are transforming work](https://openai.com/index/how-agents-are-transforming-work/) · 📅 6/25/26
  - Legal, Finance, and Recruiting made Codex their primary AI tool around April 2026.
- [Harness engineering](https://openai.com/index/harness-engineering/) · 📅 2/11/26
  - About 1,500 pull requests merged by three engineers driving Codex.
  - "Give Codex a map, not a 1,000-page instruction manual."
- [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) · 📅 1/29/26
  - Used by Engineering, Data Science, Go-To-Market, Finance, and Research for data questions.
- [How OpenAI uses Codex](https://openai.com/business/guides-and-resources/how-openai-uses-codex/) · 📅 1/14/26
  - Works best on well-scoped tasks of about an hour.
  - "I was in meetings all day and still merged 4 PRs because Codex was working in the background."

## Oracle

- [Oracle got AI working on itself only this year](https://thenextweb.com/news/oracle-internal-ai-rollout-town-hall) (The Next Web) · 📅 9/18/26
  - ChatGPT Enterprise and Codex rolled out company-wide in April and May 2026; 80% of staff used them within three months.
  - Developers produce in a week what took a team two to three quarters, which creates new bottlenecks in testing, validation, deployment, and release management.

## PayPal

- [PayPal raised its AI assistant's accuracy from 43% to 95% without changing the LLM](https://tech.yahoo.com/ai/deals/articles/paypal-raised-ai-assistant-accuracy-194335371.html) (Yahoo) · 📅 11/13/26
  - Adding an organizational-context knowledge layer took accuracy from 43% to 95%; 1,600 hours saved over 10 weeks.
- [PayPal at Google Cloud Next '26](https://newsroom.paypal-corp.com/2026-04-23-PayPal-Showcases-AI-Powered-Innovation-at-Google-Cloud-Next-26-Built-on-the-Foundation-of-One-of-the-Largest-Data-Migrations-in-History) · 📅 4/23/26
  - A natural-language data agent lets thousands of employees query data without SQL, dashboards, or a data team in between.

## Ramp

- [How Ramp's internal AI agents crossed a million sessions](https://www.getdbt.com/blog/ramp-internal-ai-agents-million-sessions) (dbt Labs) · 📅 10/27/26
  - Inspect, Ramp's internal coding-agent platform, passed a million sessions.
  - ROI is not measured rigorously: "black boxes and vibes."

## Salesforce

- [How Salesforce runs IT operations by going headless](https://www.salesforce.com/blog/salesforce-headless-it-operations/) · 📅 6/8/26
  - IT cases sync with engineering backlogs through the Linear MCP: no manual handoffs, 14,000+ engineering hours saved a year.
- Per-role monthly AI budgets: see [Token budgets per person](#token-budgets-per-person).

## ServiceNow

- [Q3 2026 earnings call](https://www.fool.com/earnings/call-transcripts/2026/10/29/servicenow-now-q3-2026-earnings-call-transcript/) (The Motley Fool transcript) · 📅 10/28/26
  - Internal AI use generates more than $1 billion in annualized value, more than double the end of 2025.
  - Sales-operations work that took about 100 people moving information by email now runs autonomously.

## Shopify

- [Under the River](https://shopify.engineering/under-the-river) · 📅 5/28/26
  - River: an AI agent in Shopify's public Slack channels that reads code, runs tests, opens pull requests, and queries the data warehouse; coauthors one in eight merged pull requests.
- [Inside Shopify's AI-first engineering playbook](https://www.bvp.com/atlas/inside-shopifys-ai-first-engineering-playbook) (Bessemer Venture Partners) · 📅 4/2/26
  - One LLM proxy routes all AI requests, so cost, usage, and model choice stay central.
  - AI tools reach the wiki, the GSD project tool, and the data warehouse through MCP servers.
- Unlimited token policy: see [Token budgets per person](#token-budgets-per-person).

## Snowflake

- [Building a context layer for AI agents](https://www.snowflake.com/en/blog/snowflake-internal-context-layer-for-ai-agents/) · 📅 8/17/26
  - 5,600+ employees in sales, HR, support, and other functions ran 320,000+ queries through an agent over an internal semantic layer.

## Stripe

- [Meet Stripe's Knowledge AI Platform](https://stripe.dev/blog/meet-stripes-knowledge-ai-platform) · 📅 7/30/26
  - Kai: an agent for non-coding work (sales, finance, account management), from quick questions to multi-day projects.
  - 83% of employees use it weekly; connected to 1,000+ skills and tools.
- [Minions: one-shot, end-to-end coding agents, part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) · 📅 2/19/26
  - 1,300+ pull requests a week are fully agent-written and human-reviewed.
  - Toolshed: one internal MCP server with nearly 500 tools; each agent gets only the subset it needs.

## Tesla

- [Musk tells Tesla staff to switch to Grok](https://electrek.co/2026/07/10/musk-tells-tesla-staff-switch-grok/) (Electrek) · 📅 7/10/26
  - An internal memo asked staff to use Grok "when possible" for cost; engineers reportedly still prefer Claude for daily development.
  - Musk later: "I just asked Tesla & SpaceX to try out Grok 4.5 to see if it solves their task, not use it no matter what!"
- [Tesla caps employee AI spending at $200 a week](https://electrek.co/2026/07/02/tesla-caps-employee-ai-spending-200-week/) (Electrek) · 📅 7/2/26
  - After six months of pushing usage, including dashboards ranking employees by token use, Tesla capped spend.
  - Internal AI platforms: Bottle Rocket and Nova (trained on company data).

## Uber

- [From prompt to solution: the platform behind 30,000 AI-built apps](https://www.uber.com/us/en/blog/ai-vibe-coding/) · 📅 12/10/26
  - Vibe: employees describe an internal app or agentic workflow and an agent plans, builds, tests, and deploys it.
  - Built on an MCP server plus skills, connected to data queries, Slack, Google Docs, and Uber's other MCP servers; most builders are outside engineering.
- [Lessons from building a first-pass AI PRD reviewer](https://www.uber.com/us/en/blog/first-pass-prd/) · 📅 5/12/26
  - PRD Evaluator reads the PRD plus linked docs, decks, meeting notes, and prior experiments before human review.
  - Output: launch-readiness rating, per-dimension assessment, a "start here" pointer, and ready-to-paste fixes for each gap.
- Spending cap: see [Token budgets per person](#token-budgets-per-person).

## Zapier

- [Raising the AI fluency bar for every Zapier hire](https://zapier.com/blog/raising-ai-fluency-bar-in-hiring/) · 📅 3/31/26
  - Top fluency tier includes "unlocking PMs or Designers shipping code in production."
  - "With AI, you can delegate the work, but not the accountability."

[Back to index](README.md)
