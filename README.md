# 🤖 AI Agent Portfolio

A collection of AI agents I've designed, built, and tested — spanning voice, chat, and task-execution use cases across customer support, sales, and operations.

## 👋 About

I build production-grade AI agents on enterprise AI platforms. My work covers the full lifecycle: spec review, persona and tone design, knowledge base curation, multi-channel configuration (voice, messaging, email), integration with CRM and workflow tools, guardrail implementation, and end-to-end scenario testing.

This repo serves as a public showcase of the agents I've built. Source code and configurations remain proprietary to the platforms they were built on — what's documented here is the design, scope, and outcomes.

---

## 🎯 Skills Demonstrated

- **AI Agent Design** — persona engineering, conversational flow design, restriction and guardrail authoring
- **Multi-Channel Configuration** — voice (phone), text messaging, email, web chat
- **Knowledge Base Engineering** — curation, processing, RAG-style retrieval into agent responses
- **Tool & Integration Setup** — CRMs, ticketing systems, workflow automation, communication platforms
- **Prompt Engineering** — system prompts, persona text, restrictions, dynamic templating
- **Testing & QA** — scenario design, edge-case coverage, hallucination prevention, regression validation
- **Documentation** — SOP authoring, technical documentation, internal knowledge transfer
- **Platform QA & Bug Reporting** — discovered and documented platform issues with reproduction steps

---

## 🚀 Featured Projects

### Emma — Voice Support Agent

A voice-first AI support agent for inbound customer inquiries.

**What it does**
Handles inbound support calls and messages, classifies incoming issues by urgency, resolves common queries using a structured knowledge base, and escalates complex requests to human agents or downstream task-execution agents.

**Key features**
- Multi-channel support (voice + messaging on a single agent)
- Auto-prioritization of inbound issues
- Task hand-off to a downstream execution agent
- CRM and team-communication tool integrations
- Persona, tone, and scope guardrails

**Role**
End-to-end build — spec review, persona configuration, channel setup, integration, and scenario-based testing.

---

### Ava — Outbound Sales Agent

A voice-based sales agent for outbound lead qualification and meeting booking.

**What it does**
Conducts outbound sales calls following a structured script and discovery flow. Qualifies leads through 2–3 questions, handles common objections, and books 15-minute discovery meetings for the sales team.

**Key features**
- Configurable persona, AI model, and voice
- Inbound and outbound greeting messages
- Voicemail handling with custom messages
- Operating-hours scheduling
- Call quality controls (silence timeout, max duration, concurrent interactions)
- Reusable blueprint approach for fast replication across deployments

**Role**
Designed the agent blueprint from scratch with multiple production-grade improvements over the baseline template, then deployed and tested it end-to-end. Resolved multiple platform constraints during the build (validation rules, character limits, integration constraints) and documented findings for the platform team.

---

### Chat Support Agent — Knowledge Base-Backed

A web-chat support agent backed by a curated knowledge base of 100+ articles.

**What it does**
Handles inbound text-based customer inquiries through a web widget, answers questions from the knowledge base, segments customers by type, and escalates billing, cancellations, or complex cases to human agents.

**Key features**
- Knowledge base integration (100+ articles processed and tied to agent responses)
- Customer segmentation logic (different responses for different customer types)
- Escalation triggers (billing, cancellations, abusive language, complex requests)
- Hard guardrails (no upselling, no invented information)
- CRM ticket integration
- Iterative script refinement for tone and terminology accuracy

**Role**
Reviewed agent spec and tone & style guide, processed and uploaded the full KB, configured persona and restrictions per spec, set up CRM integration and messaging channel, ran 18 test scenarios (all passed with no hallucinations), and refined the channel script across multiple iterations.

---

### Voice Demo — Proof of Concept

A voice-based demo agent reusing an existing chat agent's knowledge base.

**What it does**
Showcases voice as an alternative channel for an existing chat-based support workflow. Answers customer questions from the knowledge base via spoken interaction. Built as a proof-of-concept to evaluate voice viability for an existing use case.

**Role**
Reused existing KB and agent configuration to demonstrate voice channel feasibility on the same backbone.

---

### Other Agents Built

- **Email Autoresponder Agent** — Outlook-integrated autoresponder for routine inbound email
- **Resume Screener Agent** — HR-persona agent for first-pass resume review
- **Computer Use Agent** — agent capable of logging into web platforms and fetching structured data
- **Lead Enrichment Agent** — multi-stage enrichment workflow with ICP tier classification and fallback data sources

---

## 🛠 Tools & Technologies

- Enterprise AI agent platforms with multi-step blueprint configurations
- LLM-backed conversational agents (GPT-4 class)
- Workflow automation (n8n)
- CRMs and ticketing systems (Freshdesk, Pipedrive, HubSpot)
- Voice telephony integrations
- Knowledge base / RAG-style document retrieval
- Communication tools (Slack, Outlook, SharePoint)

---

## 📬 Contact

- **LinkedIn:** [shahan-butt-aiengineer](https://www.linkedin.com/in/shahan-butt-aiengineer/)
- **Portfolio:** [shahanbutt07.github.io/portfolio.me](https://shahanbutt07.github.io/portfolio.me/)
- **Email:** shahansqb@gmail.com

---

*All work shown is described at a high level. Source code, configurations, client names, and proprietary platform details are not included to respect employer and client confidentiality.*
