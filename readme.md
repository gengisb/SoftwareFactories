# Software factory links

A software factory, in this list, is a system of autonomous or background coding agents that takes a ticket, a chat message, an event or a schedule, does the work in a sandbox, and opens a pull request for a human to review. Every link below was opened on 2 December 2026 and returned the page described; titles and dates are taken from the pages themselves, and no date is given when the page shows none.

## Contents

- [Start here](#start-here)
- [Factories in production](#factories-in-production)
- [Reference implementations and open source](#reference-implementations-and-open-source)
- [Sandboxing and the brain/sandbox split](#sandboxing-and-the-brainsandbox-split)
- [Credentials, identity and network egress for agents](#credentials-identity-and-network-egress-for-agents)
- [Harness and context engineering](#harness-and-context-engineering)
- [Triggers, scheduling and review workflow](#triggers-scheduling-and-review-workflow)
- [Evaluation, cost and measuring results](#evaluation-cost-and-measuring-results)
- [Talks and videos](#talks-and-videos)
- [Collections](#collections)
- [How this list is maintained](#how-this-list-is-maintained)

## Start here

Read these in order. Each one is listed again, with more detail, in its topic section.

1. [Strands Factory: how we build software with autonomous agents](https://strandsagents.com/blog/introducing-strands-factory/) — gives a short definition of a software factory and one complete architecture (ingress, agent runtime, separate sandbox runtime, durable sessions) with the code published.
2. [Minions: Stripe's one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) — shows the developer experience of an unattended agent that goes from a Slack message to a pull request that passes CI, at more than a thousand merged pull requests a week.
3. [Minions: Stripe's one-shot, end-to-end coding agents—Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) — explains the parts underneath: pre-warmed devboxes, blueprints that mix deterministic steps with agent loops, a shared MCP tool server, and a cap on CI rounds.
4. [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) — names the session, harness and sandbox as separate components and explains why credentials should never be reachable from the place where generated code runs.
5. [Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3)](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) — describes the verification loop (deterministic verifiers plus an LLM judge) that makes unattended changes mergeable.
6. [Agentic SDLC at Uber - Building Blocks for Uber's Software Factory](https://ai.engineer/talks/17-YSUHo6Lk-agentic-sdlc-at-uber-building-blocks-ubers) — walks through the platform layers a large company put under its agents: governed model access, shared tools, ready-to-run environments and validation before CI.
7. [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/) — covers what comes after adoption: a cost equation for agent sessions and how each term is measured and reduced.

## Factories in production

### Uber

- [Running a Software Factory Efficiently at Uber Scale](https://www.uber.com/us/en/blog/efficient-software-factory/) — Uber Engineering, Uday Kiran Medisetty, 27 August 2026. Organizes agent usage into four layers and decomposes total spend into six multiplying terms. Reports weekly active users up 7x and agent requests up 9.4x from February to August 2026, with cost per 1,000 model requests down almost 34% from its peak at a fixed model.
- [Using AI to Delete Code: Agentic Tech Debt Cleanup at Uber](https://www.uber.com/us/en/blog/ai-code-cleanup/) — Uber Engineering, 20 October 2026. Describes AutoClean, which detects stale feature flags and produces tested diffs for human review by combining deterministic rewrites, agents, CI repair and validation checks. Notes that focused reviewer sub-agents worked better than one agent reviewing a diff end to end.
- [Uber's AI infra, from the inside](https://newsletter.pragmaticengineer.com/p/ubers-ai-infra-from-the-inside) — The Pragmatic Engineer, Gergely Orosz, 14 October 2026. Podcast episode with Uday Kiran Medisetty covering DevPods, the MCP gateway, the skills repository, the context graph, Minion, and testing and code review. One stated takeaway: the agent tooling was built on a decade of developer tooling investment.

Uber's posts on its MCP gateway, agent identity, agent security, skills and code review are listed in the topic sections below; its talks are under [Talks and videos](#talks-and-videos).

### Stripe

- [Minions: Stripe's one-shot, end-to-end coding agents](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) — Stripe, Alistair Gray, 9 February 2026. Minions are unattended agents, most often started from Slack, that end in a pull request with no interaction in between; more than a thousand merged pull requests a week contain no human-written code. The agent loop runs on a fork of Block's goose, with deterministic steps for git, linters and tests interleaved.
- [Minions: Stripe's one-shot, end-to-end coding agents—Part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) — Stripe, Alistair Gray, 19 February 2026. Implementation details: devboxes (EC2 instances from a warm pool, ready within 10 seconds), blueprints, a central MCP server called Toolshed with nearly 500 tools of which each agent gets a subset, and at most two CI rounds before the branch goes back to a human.

### Spotify

- [1,500+ PRs Later: Spotify's Journey with Our Background Coding Agent (Honk, Part 1)](https://engineering.atspotify.com/2025/11/spotifys-background-coding-agent-part-1) — Spotify Engineering, Max Charas and Marc Bruggmann, 6 November 2025. How the existing Fleet Management system, which already automated about half of Spotify's pull requests, was extended with a background coding agent for migrations that scripts could not express.
- [Background Coding Agents: Context Engineering (Honk, Part 2)](https://engineering.atspotify.com/2025/11/context-engineering-background-coding-agents-part-2) — Spotify Engineering, 24 November 2025. Compares open source agents, a homegrown loop and Claude Code for migration work, and gives guidance on writing migration prompts and limiting tools. Claude Code had been applied to about 50 migrations at the time of writing.
- [Background Coding Agents: Predictable Results Through Strong Feedback Loops (Honk, Part 3)](https://engineering.atspotify.com/2025/12/feedback-loops-background-coding-agents-part-3) — Spotify Engineering, 9 December 2025. Lists three failure modes (no pull request, a pull request that fails CI, a pull request that passes CI but is wrong) and the verification loop built against them. The LLM judge vetoes about a quarter of sessions, and the agent corrects course about half the time.
- [Background Coding Agents: Supercharging Downstream Consumer Dataset Migrations (Honk, Part 4)](https://engineering.atspotify.com/2026/4/background-coding-agents-dataset-migrations-honk-part-4) — Spotify Engineering, Devon Edwards Joseph, 22 April 2026. Case study of one team using the agent with Backstage and Fleet Management to migrate dataset consumers: 240 automated migration pull requests and an estimated 10 engineering weeks saved.

### Netflix

- [How Netflix Retrofitted Its SDLC for AI Coding Agents](https://qconsf.com/presentation/nov2026/how-netflix-retrofitted-its-sdlc-ai-coding-agents) — QCon San Francisco 2026 session page, Mark Khuzam, 18 November 2026. Abstract of the talk: agents amplify what is already in the codebase, work well when there is one canonical way to do something, and drift when there are five.
- [Netflix at QConSF 2026: Retrofitting the SDLC for AI Coding Agents](https://www.infoq.com/news/2026/11/netflix-sdlc-ai-coding-agents/) — InfoQ, Andrew Hoblitzell, 23 November 2026. News report of the same talk with the details: 45 architecture decision records written for people and agents, a review agent that posts only verified blockers with evidence, and a label that asks an agent to push a fix to the same pull request. Reported results include developer NPS moving from -3 to +25.
- [How Netflix Made AI Coding Agents More Efficient with JetBrains IDE Intelligence](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/) — The JetBrains Blog, Anastasia Kazakova. Netflix connected a headless Java code-intelligence engine to Claude Code and Codex and benchmarked it; the post reports agents typically 20 to 30% more efficient in tokens and time.

A Netflix talk on performance agents is under [Talks and videos](#talks-and-videos), and a Netflix research repository on tool optimization is under [Evaluation, cost and measuring results](#evaluation-cost-and-measuring-results).

### Ramp

- [Why We Built Our Own Background Agent](https://builders.ramp.com/post/why-we-built-our-background-agent) — Ramp Builders. Describes Inspect: each session runs in a sandboxed VM on Modal started from a repository image that is rebuilt every 30 minutes, with OpenCode as the agent and Cloudflare Durable Objects for session state. Clients include Slack, a web interface and a Chrome extension; the post reports about 30% of merged pull requests in its frontend and backend repositories.

### Shopify

- [Under the River](https://shopify.engineering/under-the-river) — Shopify Engineering, Burke Libbey, Javier Moreno and River, 28 May 2026. River is a Slack agent that coauthors one in eight merged pull requests; it runs on a platform that separates a durable session (an append-only event log), a disposable harness and a disposable sandbox, with the harness outside the sandbox. Also explains the earlier monorepo and Nix decisions that the agent depends on.

### Cloudflare

- [How we built a software factory to drive Astro's GitHub issue count to zero](https://blog.cloudflare.com/astro-issue-triage/) — The Cloudflare Blog, 4 August 2026. A triage pipeline of isolated subagents in GitHub Actions that reproduces bug reports in sandboxes, diagnoses them and ships a preview release for the reporter to verify before a pull request is opened. Open issues went from over 200 to about 30.

### Meta

- [How Meta Built Forum With AI-Native Engineering](https://engineering.fb.com/2026/10/15/ml-applications/how-meta-built-forum-ai-native-engineering/) — Engineering at Meta, 15 October 2026. Describes moving from human-in-the-loop to human-on-the-loop by putting pass/fail signals (build status, unit tests, UI spec matching) inside the agent loop, and the skills, commands and hooks used. Success was measured as changes that build, pass tests and survive review.

### Airbnb and Google: large migrations with LLMs

- [Accelerating large-scale test migration with LLMs](https://airbnb.tech/infrastructure/accelerating-large-scale-test-migration-with-llms/) — Airbnb Tech Blog, Charles Covey-Brandt. Nearly 3,500 test files migrated from Enzyme to React Testing Library in six weeks against an estimate of 1.5 years by hand, with a description of the migration tooling.
- [Accelerating code migrations with AI](https://research.google/blog/accelerating-code-migrations-with-ai/) — Google Research, Stoyan Nikolov and Siddharth Taneja, 18 July 2024. For the migration described, 80% of code modifications in landed changes were AI-authored and engineers estimated a 50% reduction in total time.

### StrongDM, Cognition and Kiro

- [StrongDM Software Factory](https://factory.strongdm.ai/) — StrongDM, Justin McCarthy. A deliberately extreme position: code neither written nor reviewed by humans, with specs and scenarios driving agents. Introduces scenarios held outside the codebase and a "Digital Twin Universe" of behavioral clones of third-party services for validation.
- [Devin's 2025 Performance Review: Learnings From 18 Months of Agents At Work](https://cognition.com/blog/devin-annual-performance-review-2025) — Cognition, 14 November 2025. A vendor's assessment of where an autonomous agent is strong (tasks with clear requirements and verifiable outcomes, run in parallel) and weak, with customer examples.
- [Tackling technical debt at scale with autonomous mode in Kiro Web](https://kiro.dev/blog/tackling-technical-debt-at-scale-with-autonomous-mode/) — Kiro, 14 September 2026. Case study on two open source verification tools: issues assigned by label or comment, work in an isolated sandbox, pull requests under the same approval rules as human code. Reports 183 merged pull requests out of more than 400 submitted, and names review as the bottleneck.

## Reference implementations and open source

- [Strands Factory: how we build software with autonomous agents](https://strandsagents.com/blog/introducing-strands-factory/) — Strands Agents blog, Arron Bailiss and Murat Kaan Meral, 30 November 2026. Open source reference architecture for a factory that reviews pull requests, reproduces bugs, triages issues and runs scheduled work. The agent runtime holds the credentials and has no shell; every command runs in a separate sandbox runtime.
- [strands-factory](https://github.com/strands-agents/devtools/tree/main/strands-factory) — GitHub, strands-agents/devtools. The code and documentation: ingress per surface (web, terminal, editor, MCP client, Slack, GitHub mention), a profile file plus AWS CDK stacks, and architecture and operations pages. A fresh deployment has no GitHub write access until repositories and people are listed in the profile.
- [Coding Agents on AgentCore Runtime](https://github.com/awslabs/agentcore-samples/tree/main/01-features/02-host-your-agent/01-runtime/04-coding-agents) — GitHub, awslabs/agentcore-samples. Eight samples that deploy coding agents (Claude Code, Codex and others) with persistent storage, MCP tool access through a gateway, and governed model access.
- [Autonomous Coding Agent — Durable Orchestration on AgentCore Runtime](https://github.com/awslabs/agentcore-samples/tree/main/01-features/02-host-your-agent/01-runtime/04-coding-agents/05-autonomous-coding-agent-durable) — GitHub, awslabs/agentcore-samples. An event-driven backend that receives a ticket, clones a repository, writes code, runs tests in a separate sandbox, gets a verdict from a read-only evaluator agent and retries, with policies on the sandbox and memory across tickets.
- [Extend Claude Code to remote sessions on Amazon Bedrock AgentCore with security controls](https://aws.amazon.com/blogs/machine-learning/extend-claude-code-to-remote-sessions-on-amazon-bedrock-agentcore-with-security-controls/) — AWS Artificial Intelligence Blog, 6 November 2026. Walkthrough of a sample where each task runs in its own session: plan, code, verify, review, up to three attempts, then a pull request that is a draft unless verification passed. The agent gets a short-lived GitHub token and never merges.
- [It's safe to close your laptop now: Hosting coding agents on Amazon Bedrock AgentCore](https://aws.amazon.com/blogs/machine-learning/its-safe-to-close-your-laptop-now-hosting-coding-agents-on-amazon-bedrock-agentcore/) — AWS Artificial Intelligence Blog, 8 June 2026. Explains why a laptop is the wrong host for a coding agent and hands the same GitHub issue to several coding agents, each in its own environment, with tools behind one MCP endpoint and tokens held outside the agent.
- [Background Agents: Open-Inspect](https://github.com/open-inspect/background-agents) — GitHub, open-inspect/background-agents. Open source background agent system inspired by Ramp's Inspect: web, Slack, GitHub, Linear and webhook entry points, multiplayer sessions, pull requests attributed to the prompting user, and scheduled or event-driven automations.

## Sandboxing and the brain/sandbox split

### Design rationale

- [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/research/managed-agents) — Anthropic Engineering, 8 April 2026. Virtualizes an agent into a session (append-only log), a harness (the loop) and a sandbox (where code runs), and keeps tokens unreachable from the sandbox through a vault and a proxy. Reports that provisioning containers only when needed cut p50 time-to-first-token by roughly 60%.
- [Making Claude Code safer with sandboxing](https://www.anthropic.com/research/claude-code-sandboxing) — Anthropic Engineering, 20 October 2025. Filesystem isolation plus network isolation through a proxy outside the sandbox, built on OS primitives; in Anthropic's internal use sandboxing reduced permission prompts by 84%.
- [Inside the Codex sandbox](https://openai.com/index/inside-the-codex-sandbox/) — OpenAI, Michael Bolin, 18 November 2026. How the Codex harness applies permission profiles and a network proxy to commands through OS-specific mechanisms on macOS, Linux and Windows.
- [Introducing Strands Box: AI agent sandboxes powered by Dogwood](https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/) — AWS Open Source Blog, 7 October 2026. Argues that isolation alone does not enforce contextual rules, and combines operating-system isolation with a policy engine that evaluates each requested action against the agent's recorded history.

### Documentation and code

- [Configure the sandboxed Bash tool](https://code.claude.com/docs/en/sandboxing) — Claude Code Docs. The OS-enforced boundary around shell commands, with file and network domain settings. States its limit plainly: file tools, MCP servers and hooks run outside the sandbox.
- [sandbox-runtime](https://github.com/anthropics/sandbox-runtime) — GitHub, anthropics/sandbox-runtime. The standalone sandboxing tool (sandbox-exec on macOS, bubblewrap on Linux, proxy-based network filtering) for arbitrary processes, without a container; a research preview.
- [Self-hosted Claude Managed Agents](https://platform.claude.com/docs/en/managed-agents/self-hosted) — Claude Platform Docs. Describes the two parts that can be hosted by the customer, the sandboxes and the service (API, agent loop, session storage); access is requested through an Anthropic account team.
- [Self-hosted sandboxes](https://developers.openai.com/api/docs/guides/agents-api/environments/self-hosted) — OpenAI API docs. The same split from OpenAI: OpenAI runs the harness, the customer runs an executor in its own environment that connects outbound over WebSocket and runs commands at the harness's request.
- [Get started with Strands Box on AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-box.html) — Amazon Bedrock AgentCore Developer Guide. Tutorial (preview) that deploys an agent with the sandbox, allows one more host, shows what was blocked, and runs in a private VPC.
- [Execute shell commands in AgentCore Runtime sessions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-execute-command.html) — Amazon Bedrock AgentCore Developer Guide. An API to run shell commands inside a running session and stream the output, with a coding agent workflow example, design choices and security considerations.
- [Build a coding agent runner](https://developers.cloudflare.com/sandbox/get-started/build-a-coding-agent-runner/) — Cloudflare Sandboxes docs. Tutorial that runs Claude Code on a repository in a sandbox that can reach only a model gateway and github.com; the gateway token is added outside the sandbox.
- [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) — Docker Docs. Runs coding agents in isolated environments locally or on Docker-managed cloud infrastructure, with organization policies for network, filesystem and MCP.
- [E2B Documentation](https://docs.e2b.dev/) — E2B. SDK documentation for starting and managing isolated sandboxes in which agents execute code.
- [Sandboxes](https://modal.com/docs/guide/sandboxes) — Modal Docs. Guide to sandboxes, with pages on running commands, networking and security, file access and snapshots.
- [Daytona Documentation](https://www.daytona.io/docs/) — Daytona. Documentation for sandboxes with a dedicated kernel, filesystem and network stack.

## Credentials, identity and network egress for agents

- [Solving the Identity Crisis for AI Agents](https://www.uber.com/us/en/blog/solving-the-agent-identity-crisis/) — Uber Engineering, 21 May 2026. Each workload gets a SPIRE-backed credential and exchanges it at a central token service for short-lived, destination-specific tokens that carry the full actor chain (engineer, then each agent). The goal is to answer who did what, when and why for every tool call.
- [Securing AI Agents: Lessons From Real-World Deployment](https://www.uber.com/us/en/blog/securing-ai-agents/) — Uber Engineering, 6 November 2026. A defense-in-depth framework: an agent registry with personas, permitted intents and constraints, tool and MCP validation, context-aware guardrails, red teaming, and prompt provenance that ties privileged actions back to what the user requested.
- [Designing MCP Gateway Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/) — Uber Engineering, 1 October 2026. One gateway between agents and back-end services: a proxy layer that translates MCP to existing protocols, a registry with API crawling, and a control plane. Hosts over 800 MCP servers and over 5,000 tools.
- [Amazon Bedrock AgentCore Gateway: A secure AI gateway for agents, tools, and models](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html) — Amazon Bedrock AgentCore Developer Guide. A managed single entry point that connects agents to tools, other agents and models.
- [Provide identity and credential management for agent applications with Amazon Bedrock AgentCore Identity](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/identity.html) — Amazon Bedrock AgentCore Developer Guide. Identity and credential management for agents and automated workloads.
- [Policy in Amazon Bedrock AgentCore: Control Agent Interactions](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/policy.html) — Amazon Bedrock AgentCore Developer Guide. Defining and enforcing controls on agent-to-tool interactions at a boundary outside the agent.
- [Configure cloud environments](https://code.claude.com/docs/en/cloud-environments) — Claude Code Docs. For hosted sessions: allow or deny network access, environment variables, network secrets that sessions use without seeing them, and a setup script.
- [Customizing or disabling the firewall for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall) — GitHub Docs. The default internet restriction for the Copilot cloud agent, how to configure allowed domains, and the documented limitations of the firewall.
- [Running Codex safely at OpenAI](https://openai.com/index/running-codex-safely/) — OpenAI, 8 May 2026. How OpenAI deploys its own coding agent internally: managed configuration, sandbox and approval policy, network policies, command rules and agent-native logs.

## Harness and context engineering

- [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents) — Anthropic, 19 December 2024. Distinguishes workflows (predefined code paths) from agents (model-directed) and describes the common patterns, starting with prompt chaining with programmatic gates.
- [Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents) — Anthropic Engineering, 29 September 2025. Techniques for long tasks: compaction, structured note-taking, sub-agents and loading context just in time through tools.
- [Effective harnesses for long-running agents](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents) — Anthropic Engineering, 26 November 2025. An initializer agent plus a coding agent that makes incremental progress and leaves clear artifacts for the next session, for work that spans many context windows.
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) — OpenAI, Ryan Lopopolo, 11 February 2026. A team that shipped a product with no manually written code describes the environment work this required: repository structure, feedback loops, agent-to-agent review, and giving the agent access to the running app and its observability data.
- [Don't Build Multi-Agents](https://cognition.com/blog/dont-build-multi-agents) — Cognition, 12 June 2025. Two principles for agent architecture: share full context and traces between agents, and treat every action as carrying implicit decisions that can conflict.
- [How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) — Uber Engineering, 23 November 2026. A skills marketplace kept in a Git repository that grew to more than 5,000 skills, loaded in three stages so each costs about 100 tokens until used, with tiers and an eval system for graduating a skill.
- [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) — Claude Code Docs. Practical guidance on giving a coding agent verification targets, project instructions and scoped tasks.

## Triggers, scheduling and review workflow

- [GitHub Agentic Workflows](https://github.github.com/gh-aw/) — GitHub. Workflows written in Markdown that run coding agents in GitHub Actions on a schedule or event. The security model is the part to study: an agent firewall, a separate threat detection job, and "safe outputs" where only declared writes are applied by a separate job with its own permissions.
- [Claude Code GitHub Actions](https://code.claude.com/docs/en/github-actions) — Claude Code Docs. Running Claude Code in repository workflows: mention in a pull request or issue comment, or a prompt on any GitHub event, to turn issues into pull requests.
- [Codex Cloud](https://learn.chatgpt.com/docs/cloud) — OpenAI. Hosted coding tasks, each with its own workspace, in an environment that defines repositories, secrets, network access and an install script.
- [Introducing automations in Kiro on the web](https://kiro.dev/blog/introducing-automations/) — Kiro, 18 June 2026. Recurring tasks on a schedule or cron expression; each run gets its own sandbox, clones the repositories and opens a pull request.
- [uReview: Scalable, Trustworthy GenAI for Code Review at Uber](https://www.uber.com/us/en/blog/ureview/) — Uber Engineering, 12 August 2025. A multi-stage review system built to keep false positives low; it analyzes over 90% of about 65,000 weekly diffs, and engineers mark 75% of its comments as useful. Its first lesson: precision matters more than volume.

## Evaluation, cost and measuring results

Most of the measurement material sits inside the production write-ups above. Three are worth reading for this topic alone: Uber's cost post (a cost equation per agent session, and benchmarks built from real pull requests with known bugs, scored on precision, recall, cost per review and latency), Spotify's Part 3 (judge veto and recovery rates over thousands of sessions), and Cognition's performance review (agent performance described by task type and customer metrics instead of one benchmark number).

- [agent-tool-opt-core](https://github.com/Netflix-Skunkworks/agent-tool-opt-core) — GitHub, Netflix-Skunkworks. Pre-release research code for optimizing the tool definitions an agent sees and comparing the same agent on frozen training and test tasks, with usage and cost metadata.

## Talks and videos

- [The Infinite Improbability of Factory Engineering at Uber | Adam Huda and Ty Smith at PortCon](https://www.youtube.com/watch?v=EBh4TtQi7Qs) — Port (YouTube), published 25 November 2026, 37 minutes. Uber's factory as nested feedback loops: in-session validation with autofix, getting to a green pull request, agentic review on a lightweight custom harness, risk-based approval, and a merge queue split into a floating main and a verified main. Also covers what breaks at scale (CI, merge queue, review load), spend tiers, and an internal benchmark built from real pull requests; 15% of Uber's monthly pull requests go through its Minion agent.
- [Agentic SDLC at Uber - Building Blocks for Uber's Software Factory](https://ai.engineer/talks/17-YSUHo6Lk-agentic-sdlc-at-uber-building-blocks-ubers) — AI Engineer, Uday Kiran Medisetty and Adam Huda. Talk page with transcript and slides: model gateway, shared tools, ready-to-run environments, operational knowledge, and a feature workflow that validates changes before CI. States that more than 70% of pull requests involve local or cloud agents. [Video](https://www.youtube.com/watch?v=17-YSUHo6Lk) published 21 August 2026.
- [Building uReview, Uber's Multi-Agent Code Review Engine — Will Bond & Ameya Ketkar, Uber](https://ai.engineer/talks/EL123UNokkI-building-ureview-ubers-multi-agent-code-review) — AI Engineer. How code changes are routed through several reviewers, how candidate comments are rated, filtered and deduplicated, and how the system learns from developer behavior. [Video](https://www.youtube.com/watch?v=EL123UNokkI) published 28 August 2026.
- [Inside Uber's agent-ready platform behind 11% of merged PRs](https://background-agents.com/summit/sessions/nikhil-ramakrishnan/) — Background Agents Summit, Nikhil Ramakrishnan, recorded 7 May 2026. Traces the line from remote development environments to Minion, and connects it to migration tooling and review routing; the argument is that agent readiness is the result of earlier platform investment.
- [AI Agents for Performance: Ship Faster, Pay Less](https://ai.engineer/talks/CgsWxRUY5Eo-ai-agents-performance-ship-faster-pay-less) — AI Engineer, Rajat Shah, Netflix. Production profiles guide coding agents toward costly code patterns; a shared catalog, tests and canaries turn individual fixes into a repeatable workflow. [Video](https://www.youtube.com/watch?v=CgsWxRUY5Eo) published 27 July 2026.

## Collections

- [How engineering teams build software factories](https://software-factories.port.io/) — Port. A vendor-maintained set of company profiles (Ramp, Shopify, Uber, Cloudflare and others) that summarize public sources with citations. Secondary material; useful for finding the primary posts of companies not covered here.

## How this list is maintained

Every link was checked on 2 December 2026. A link is included only if the page opens without a login and contains what the entry says; entries are written from the page content, with the page's own title and date.

To propose an addition or a correction, open a pull request that adds one entry in the same format (`- [Exact title](url) — publisher or author, date if shown. One or two sentences on what a builder gets from it.`) under the section that fits. Primary sources are preferred: the company's own engineering blog, documentation, repository or conference talk. Please state in the pull request the date on which you opened the link.
