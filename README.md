<picture>
  <source media="(prefers-color-scheme: dark)" srcset="github-header-dark.png">
  <img alt="Paul Southall. I build real systems. I share what actually works. AI adoption consultant, Sydney." src="github-header-image.png">
</picture>

---

### About Me

AI adoption consultant in Sydney. Engineering leader. Operator.

I lead a globally distributed team of ~175 engineers and architecture building high-performance platforms in fintech and trading where uptime and performance is non-negotiable.

AI-native decision making sits at the core of how I operate - keeping people risk, delivery health and compliance exposure in front of me, not behind me.

I work forward deployed: embedded with the team that has the problem, building the AI system inside their real workflow, data and controls, then staying until it runs in production and they own it. No slide decks handed over the fence.

- **Discover in the work:** sit with the people doing the job, find where the hours and the risk actually go.
- **Build in their stack:** their repos, their backlog, their identity provider and their compliance rules from day one.
- **Prove it with numbers:** measure before and after, including what the AI costs per change.
- **Hand over a system, not a demo:** runbooks, guardrails and a team that can run it without me.

I build real systems. I share what actually works.

Currently **Global Head of Architecture & Engineering at FDJ**.

[![LinkedIn](https://img.shields.io/badge/-Paul%20Southall-blue?style=flat&logo=Linkedin&logoColor=white)](https://www.linkedin.com/in/pauliosouthall/)

---

### AI Systems I've Built

Built forward deployed: inside the real workflow each one serves.


| System | What it does | Impact |
|---|---|---|
| **Throughline** | Engineering intelligence for teams of humans and agents: flow and DORA metrics, working agreements, cost forecasting and an agent-run ledger. Built by the agent pipeline it measures, with 11 agent roles, 22 Claude skills and 23 architecture decision records | 914 pull requests merged in eight weeks, 412 of them opened by agents, every one approved by me (Oct to Dec 2026) |
| **Jarvis** | AI orchestrator - the backbone of how I run my organisation | Shifted from instinct-led to signal-led leadership at scale |
| **Chief of Staff AI** | Weekly Pulse skill: turns anonymised voice notes into a leadership read across ~175 engineers | Earlier risk detection, better 1:1s, more proactive leadership |
| **Engineering Health Companion** | Weekly engineering health from GitLab: deterministic metrics, a Claude-written narrative and follow-up questions | Every number is checked against tool output, and names are pseudonymised before data leaves the laptop |
| **AI-governed software factory** | Five role-separated agents (spec, architect, dev, QA, security) with a human approval gate between every stage | A tamper-evident audit trail from intent to release |
| **Corporate Bingo** | Real-time multiplayer buzzword bingo, built as a vehicle for end-to-end AI orchestration. A requirements skill turns a plain-English brief into a ready GitHub issue | Live on Vercel |
| **Peckish** | A Claude skill plus an MCP server: photo of the fridge in, three dinners you can make tonight out | Built in public, weekend by weekend |
| **CornealScope** | Webcam computer vision that tracks how a ring pattern reflected off the cornea distorts over time, the shape change keratoconus causes. Runs entirely in the browser, with no data leaving the device | Scoring validated against synthetic eyes with known distortion. An engineering demo, not a medical device |
| **Morning brief** | Claude skill that renders my day as one page, on a weekday schedule | One read before the first meeting |
| **Andrew** | Property investment bot - shortlists and evaluates listings against personal investment goals | Replaced hours of manual weekend research with automated recommendations |

---

### How I build: loop engineering

Throughline is built by the loop it measures. Agents plan, test, build and review, each in its own lane. No agent approves its own work, no agent can edit a test to make it pass, and only I approve a merge.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TB
    issue["<b>Jira story</b><br/>ready: acceptance criteria, scope, flag"]
    plan["<b>Plan</b><br/>plan mode · committed with the change"]
    tests["<b>Tests first</b><br/>bugs: a separate test-author agent<br/>writes the failing test, then it is locked"]
    build["<b>Build</b><br/>builder agent in its own worktree<br/>hooks block edits to locked tests"]
    review["<b>Independent review</b><br/>a different agent · fresh context · read-only<br/>bugs · security and privacy · spec"]
    ci["<b>CI gates</b><br/>typecheck · tests · test lock · secret scan"]
    merge(["I approve and merge"])
    ship["<b>Deploy</b><br/>Vercel · Jira to Done"]
    measure["<b>Throughline measures it</b><br/>flow · DORA · cost · agent-run ledger"]

    issue --> plan --> tests --> build --> review
    review -. "sent back" .-> build
    review --> ci --> merge --> ship --> measure
    measure -. "closing the loop" .-> issue

    classDef default fill:transparent,stroke:#8E8E93,stroke-width:1px
    classDef human fill:transparent,stroke:#2563EB,stroke-width:2px
    classDef product fill:#2563EB,stroke:#2563EB,color:#FFFFFF
    class merge human
    class measure product
```

---

### How I lead: signals in front of me

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 320}}}%%
flowchart TB
    subgraph local["Stays on my laptop until pseudonymised"]
        direction TB
        health["<b>Engineering Health Companion</b><br/>GitLab delivery metrics"]
        notes["<b>Anonymised team notes</b><br/>voice notes, ~175 engineers"]
        risk["<b>Compliance exposure</b><br/>controls and audit evidence"]
    end
    jarvis("<b>Jarvis</b><br/>orchestrator")
    cos["<b>Chief of Staff AI</b><br/>patterns and people risk"]
    front["<b>In front of me, not behind me</b><br/>morning brief · 1:1 prep<br/>early risk flags"]
    me(["I decide and act"])
    andrew["<b>Andrew</b> · personal<br/>listings in, investment<br/>shortlists out"]

    health & notes & risk --> jarvis --> cos --> front
    front -- "signal-led, not instinct-led" --> me
    jarvis -.-> andrew

    classDef default fill:transparent,stroke:#8E8E93,stroke-width:1px
    classDef hub fill:#2563EB,stroke:#2563EB,color:#FFFFFF
    classDef human fill:transparent,stroke:#2563EB,stroke-width:2px
    classDef side fill:transparent,stroke:#8E8E93,stroke-width:1px,stroke-dasharray:4 4
    class jarvis hub
    class me human
    class andrew side
    style local fill:transparent,stroke:#8E8E93,stroke-dasharray:4 4
```

---

### Security by design

I run AI agents the way I'd run a regulated platform team: clear boundaries, least privilege, and evidence for every decision. Every control below is enforced in code or CI, not in a prompt.

```mermaid
%%{init: {"flowchart": {"wrappingWidth": 300}}}%%
flowchart LR
    subgraph agents["Agent zone"]
        direction TB
        a1["Builders · test author · reviewers"]
        a2["Cannot merge · cannot touch the pipeline<br/>no production secrets · never approves its own work"]
    end
    subgraph gate["CI gate"]
        direction TB
        g1["Test lock · secret scan<br/>required human-approval status"]
    end
    subgraph prod["Production"]
        direction TB
        p1["Signed webhooks only<br/>every table tenant-scoped<br/>public pages show aggregates only"]
    end
    me(["I approve"])
    agents --> gate --> me --> prod

    classDef default fill:transparent,stroke:#8E8E93,stroke-width:1px
    classDef human fill:transparent,stroke:#2563EB,stroke-width:2px
    class me human
    style agents fill:transparent,stroke:#2563EB,stroke-dasharray:6 4
    style gate fill:transparent,stroke:#8E8E93
    style prod fill:transparent,stroke:#8E8E93
```

- **Humans own the release.** A required approval status gates `main`. Agents open pull requests; only I merge or deploy.
- **No self-review.** The agent that builds a change never reviews it. A separate agent in a fresh, read-only context does, and a hook blocks a builder from approving itself.
- **Tests are sacred.** CI locks existing tests: a change that edits one fails until I sign off on that exact commit. Bug fixes start with a failing test written by a different agent.
- **Least privilege.** Pipeline permissions are granted per job. Secrets live only in environment variables, and every pull request runs a secret scan.
- **Verify everything inbound.** Every webhook is signature-checked before it is parsed. Device run capture is Ed25519-signed and rate-limited per key.
- **Privacy by default.** Every table is tenant-scoped, enforced by a test. Roles deny by default and sign-in is by invitation. Public pages show team aggregates, never per-person counts, and erasure is built in.
- **Evidence, not assurances.** Controls are mapped to ISO/IEC 27001, SOC 2 and ISO/IEC 42001 in a living controls matrix, with an AI impact assessment and decision records for every choice that is expensive to reverse.

---

### Where I share

Practical AI for leaders in the missing middle, between beginner tips and advanced builds: real systems, honest experiments and the simple stuff first.

[LinkedIn](https://www.linkedin.com/in/pauliosouthall/) · [psouthall.com](https://psouthall.com)

---

### How I build with AI

The layers behind Throughline, Jarvis and the rest, and what each one does.

| Layer | What I use | How I use it |
|---|---|---|
| **Models** | Claude: Fable, Opus, Sonnet | Tiered by job: Fable for foundational decisions, Opus for architecture and design critique, Sonnet for building and review |
| **Agent runtime** | Claude Code, subagents, plan mode | 11 role agents, including product, design, architect, security, QA, SRE, builder, test author and reviewer, each with its own tools and permissions. Every story starts in plan mode |
| **Know-how** | Claude skills | 22 playbooks (story, bug, spike, ADR, security spec, reviewer guide) so agents follow the same process every time |
| **Guardrails** | Claude Code hooks, CI checks | Deterministic rules, not prompts: block edits to locked tests, block self-approval, keep builders in their own worktree |
| **Tools and context** | MCP (Model Context Protocol) | A custom Jira MCP server plus GitHub, so agents read and update the real backlog |
| **Pipeline** | GitHub Actions, `claude-code-action` | Assign a Jira story to the agent and it plans, tests, builds and opens a pull request unattended. Alerts and cron start other playbooks |
| **Verification** | Vitest, Playwright, evals | Tests first, visual diffs and end-to-end runs on changed pages, and a regression eval suite for AI answers |
| **Measurement** | Throughline, capture hooks | Every agent run is captured with its cost, outcome and review loops, so I can see what agents cost per change against people |
| **Platform** | Next.js, Vercel, Neon Postgres, Drizzle, QStash, Sentry | Small, managed and cheap to run: preview per pull request, scheduled jobs on a managed queue, errors traced to the change |

Tools I actually use to operate:

![Claude](https://img.shields.io/badge/Claude-Anthropic-black?style=flat&logo=anthropic&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-Agents-black?style=flat&logo=claude&logoColor=white)
![Claude Skills](https://img.shields.io/badge/Claude-Skills-black?style=flat&logo=claude&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-black?style=flat&logo=modelcontextprotocol&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-Agent_pipeline-black?style=flat&logo=githubactions&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![OpenClaw](https://img.shields.io/badge/OpenClaw-Operator-blue?style=flat)
![StudioLLM](https://img.shields.io/badge/StudioLLM-AI-blue?style=flat)
![PaperClip](https://img.shields.io/badge/PaperClip-Orchestration-blue?style=flat)

---

### Technologies I've Led at Scale

<div>
  <img src="https://github.com/devicons/devicon/blob/master/icons/react/react-original-wordmark.svg" title="React" alt="React" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/materialui/materialui-original.svg" title="Material UI" alt="Material UI" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/redux/redux-original.svg" title="Redux" alt="Redux" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/css3/css3-plain-wordmark.svg" title="CSS3" alt="CSS" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/html5/html5-original.svg" title="HTML5" alt="HTML" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/javascript/javascript-original.svg" title="JavaScript" alt="JavaScript" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/mysql/mysql-original-wordmark.svg" title="MySQL" alt="MySQL" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/nodejs/nodejs-original-wordmark.svg" title="NodeJS" alt="NodeJS" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/amazonwebservices/amazonwebservices-plain-wordmark.svg" title="AWS" alt="AWS" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/git/git-original-wordmark.svg" title="Git" alt="Git" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/django/django-plain-wordmark.svg" title="Django" alt="Django" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/python/python-plain-wordmark.svg" title="Python" alt="Python" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/nextjs/nextjs-original.svg" title="NextJS" alt="NextJS" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/tailwindcss/tailwindcss-original.svg" title="Tailwind" alt="Tailwind" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/typescript/typescript-original.svg" title="TypeScript" alt="TypeScript" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/sentry/sentry-original.svg" title="Sentry" alt="Sentry" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/grafana/grafana-original.svg" title="Grafana" alt="Grafana" width="40" height="40"/>
</div>

#### Building with now

<div>
  <img src="https://github.com/devicons/devicon/blob/master/icons/githubactions/githubactions-original.svg" title="GitHub Actions" alt="GitHub Actions" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/vercel/vercel-original.svg" title="Vercel" alt="Vercel" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/postgresql/postgresql-original.svg" title="PostgreSQL" alt="PostgreSQL" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/supabase/supabase-original.svg" title="Supabase" alt="Supabase" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/playwright/playwright-original.svg" title="Playwright" alt="Playwright" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/vitest/vitest-original.svg" title="Vitest" alt="Vitest" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/jira/jira-original.svg" title="Jira" alt="Jira" width="40" height="40"/>&nbsp;
  <img src="https://github.com/devicons/devicon/blob/master/icons/opencv/opencv-original.svg" title="OpenCV" alt="OpenCV" width="40" height="40"/>
</div>

---

### GitHub Stats

[![GitHub Streak](https://streak-stats.demolab.com?user=paul-southall&hide_border=true&background=000000&stroke=2563EB&ring=2563EB&fire=2563EB&currStreakLabel=2563EB&sideLabels=ffffff&dates=ffffff&currStreakNum=ffffff&sideNums=ffffff)](https://git.io/streak-stats)
