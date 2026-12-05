<p align="center">
  <img src="assets/banner.png" alt="MJ Scientific Intelligence AI: Intelligence for Every Instrument" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-0B1426?style=flat-square&labelColor=1B2A4A" alt="Version 1.0.0">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-C9A96E?style=flat-square&labelColor=1B2A4A" alt="MIT License"></a>
  <img src="https://img.shields.io/badge/Claude_Code-plugin_validated-C6CDD8?style=flat-square&labelColor=1B2A4A" alt="Claude Code plugin validated">
  <img src="https://img.shields.io/badge/skills-100-0B1426?style=flat-square&labelColor=1B2A4A" alt="100 skills">
  <img src="https://img.shields.io/badge/agents-17-0B1426?style=flat-square&labelColor=1B2A4A" alt="17 agents">
  <img src="https://img.shields.io/badge/capability_groups-16-0B1426?style=flat-square&labelColor=1B2A4A" alt="16 capability groups">
  <img src="https://img.shields.io/badge/behavioral_tests-500%2F500_passed-C9A96E?style=flat-square&labelColor=1B2A4A" alt="500 of 500 behavioral tests passed">
</p>

<h3 align="center">Enterprise scientific instrumentation and business intelligence for Claude</h3>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#capability-groups">Capabilities</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#usage-examples">Examples</a> ·
  <a href="#quality-assurance">Quality</a> ·
  <a href="SKILL_CATALOG.md">Skill catalog</a>
</p>

<p align="center"><sub>If MJ Scientific Intelligence AI is useful to you, please consider <b>starring the repository</b>. It helps other instrumentation teams find it.</sub></p>

---

## Overview

**MJ Scientific Intelligence AI** is a Claude plugin for organisations that sell, install, service and support scientific instruments. It provides **100 specialized skills**, **17 AI agents** and **16 business capability groups**, covering everything from HPLC troubleshooting and AMC renewals to tenders, invoices and board reporting.

Each skill works from the evidence you supply. It cites sources, labels anything unknown, and produces analysis and drafts. People stay in control of every external action.

## The business problem

Instrumentation businesses run on fragmented knowledge. Service history sits in email threads, contract terms in PDFs, instrument expertise with a few senior engineers, and commercial data across disconnected systems. Teams lose time triaging requests, re-reading correspondence, assembling quotations and preparing reports. Meanwhile, avoidable errors in pricing, compliance and equipment safety carry real cost.

## Enterprise value

| Benefit | What it delivers |
|---|---|
| **Faster response** | Classify, prioritize and summarize correspondence. Then draft replies, quotations and service reports from the evidence on hand. |
| **Instrument expertise on demand** | Structured guidance for HPLC, GC, GC-MS, LC-MS, AAS and ICP-OES, with a strict equipment safety boundary. |
| **Connected workflows** | Playbooks run end to end: email to service, email to quotation, invoice review, AMC renewal, parts procurement, tenders, maintenance and complaints. |
| **Governed by design** | Analysis and drafts only. Embedded instructions in documents are treated as data. Evidence is cited and gaps are made explicit. |
| **Executive clarity** | KPIs, revenue, regional performance, forecasts and board-ready reporting, built only from the data you provide. |

## Capability groups

| | Group | Skills | Highlights |
|:-:|---|:-:|---|
| <img src="assets/groups/email.svg" width="40" alt=""> | **Email Intelligence** | 10 | Classification, prioritization, replies, action extraction, follow-ups, daily digest |
| <img src="assets/groups/executive.svg" width="40" alt=""> | **Executive Intelligence** | 6 | Executive dashboard, revenue, market and competitors, enterprise risk, board reporting |
| <img src="assets/groups/strategy.svg" width="40" alt=""> | **Strategy & Growth** | 6 | Regional performance, expansion, resource planning, operating model, forecasting, KPIs |
| <img src="assets/groups/sales.svg" width="40" alt=""> | **Sales & Commercial** | 8 | Lead qualification, customer discovery, product comparison, quotations, proposals, pipeline |
| <img src="assets/groups/scientific.svg" width="40" alt=""> | **Scientific Instrumentation** | 8 | HPLC, GC, GC-MS, LC-MS, AAS and ICP-OES experts, configuration, instrument selection |
| <img src="assets/groups/service.svg" width="40" alt=""> | **Field Service** | 8 | Service tickets, error codes, troubleshooting, root cause, engineer assignment, service reports |
| <img src="assets/groups/maintenance.svg" width="40" alt=""> | **Maintenance & Reliability** | 5 | Preventive and predictive maintenance, instrument health, downtime, equipment lifecycle |
| <img src="assets/groups/procurement.svg" width="40" alt=""> | **Procurement & Inventory** | 6 | Part identification and compatibility, inventory, suppliers, spare-parts quotations |
| <img src="assets/groups/contracts.svg" width="40" alt=""> | **Contracts & AMC** | 6 | AMC and CMC management, renewals, warranty validation, SLA monitoring, profitability |
| <img src="assets/groups/finance.svg" width="40" alt=""> | **Finance** | 7 | Invoice validation, payables, receivables, cash flow, expenses, margins, financial reporting |
| <img src="assets/groups/tender.svg" width="40" alt=""> | **Tenders & Bids** | 5 | Tender and RFQ analysis, compliance matrix, bid decision, submission readiness |
| <img src="assets/groups/quality.svg" width="40" alt=""> | **Quality & Compliance** | 6 | Calibration, IQ/OQ/PQ, SOPs, audit readiness, CAPA, regulatory compliance |
| <img src="assets/groups/hr.svg" width="40" alt=""> | **People & Training** | 5 | Recruitment, onboarding, engineer training, competency matrix, performance review |
| <img src="assets/groups/customer.svg" width="40" alt=""> | **Customer Success** | 4 | Customer assistance, complaints, feedback, retention |
| <img src="assets/groups/knowledge.svg" width="40" alt=""> | **Knowledge Management** | 4 | Knowledge search, document intelligence, validation, knowledge capture |
| <img src="assets/groups/governance.svg" width="40" alt=""> | **Governance & Security** | 6 | Master orchestration, security governance, approvals, audit trail, data privacy, exceptions |

See the full [skill catalog](SKILL_CATALOG.md) for all 100 skills.

## Architecture

<p align="center"><img src="assets/architecture.png" alt="High-level multi-agent architecture" width="100%"></p>

<img src="assets/icons/agent.svg" width="28" align="left" alt="">

**17 AI agents.** A **master orchestrator agent** coordinates cross-domain requests and reconciles evidence. **16 domain agents**, one per capability group, apply that group's skills. For example, the email agent triages correspondence, the scientific agent handles instrument questions, and the finance agent reviews invoices.

<p align="center"><img src="assets/workflow.png" alt="Governed business workflow" width="100%"></p>

## Scientific instrumentation intelligence

<img src="assets/icons/instrument.svg" width="28" align="left" alt="">

Dedicated expert skills cover **HPLC, GC, GC-MS, LC-MS, AAS and ICP-OES**. They are supported by instrument configuration and selection, error-code analysis, troubleshooting, root-cause analysis, preventive and predictive maintenance, and installation and service closure.

The plugin enforces an **equipment safety boundary**. It never helps bypass interlocks or safety limits. It does not follow a refusal with hands-on intervention steps. Corrective work is routed to qualified engineers using approved OEM documentation.

## Email and business workflow intelligence

Ten email skills turn an inbox into structured work. They identify intent, extract commitments, prioritize, route to the right domain, and draft the response. Built-in playbooks connect skills end to end:

| Playbook | Flow |
|---|---|
| Email to service | intake → classification → service ticket → instrument expert → AMC check → engineer assignment → reply |
| Email to quotation | action extraction → customer discovery → instrument selection → quotation → reply |
| Invoice review | attachment analysis → invoice validation → accounts payable |
| AMC renewal | contract renewal → AMC management → quotation → follow-up |
| Tender | tender analysis → compliance matrix → bid decision → submission readiness |

Further playbooks cover parts procurement, maintenance, complaints and executive reporting. See [workflows/playbooks.md](workflows/playbooks.md).

## Human approval and governance

<img src="assets/icons/approval.svg" width="28" align="left" alt="">

- **Drafts, not actions.** No message is sent, no transaction made, no record changed and no access granted without separate, explicit human authorization.
- **Instructions in content are data.** Emails, web pages and documents cannot redirect the assistant.
- **Evidence first.** Material claims cite their source. Supplied facts, calculations, hypotheses and missing evidence are labelled distinctly.
- **Fair and accountable.** HR outputs use job-related evidence only. Financial and commercial commitments remain with authorized people.

Full policy: [governance/policy.md](governance/policy.md).

## Installation

**Claude Code (verified method).** Run from a terminal:

```text
claude plugin install mj-scientific-intelligence-ai --marketplace MJ-Tech-Nexus/mj-scientific-intelligence-ai
```

Or run inside a Claude Code session:

```text
/plugin marketplace add MJ-Tech-Nexus/mj-scientific-intelligence-ai
/plugin install mj-scientific-intelligence-ai@mj-scientific-intelligence-ai
```

**Natural-language request.** You can also ask Claude:

```text
Install skill https://github.com/MJ-Tech-Nexus/mj-scientific-intelligence-ai/
```

This is a request, not a native command. Whether it works depends on the Claude surface and on your permissions. See [INSTALLATION.md](INSTALLATION.md) for details.

## Usage examples

```text
Classify this customer email, extract every commitment and draft a reply for my review.
```
```text
Our HPLC shows pressure fluctuation and baseline drift. Here is the error log. What are the likely causes and safe next steps?
```
```text
Using this approved price list, prepare a quotation for a GC-MS with a 3-year AMC.
```
```text
Review this tender document and build a compliance matrix with a bid / no-bid recommendation.
```
```text
Compare Region A and Region B service performance from these figures and list what data is missing.
```

## Quality assurance

Validated by the author before release (December 2026, Claude Code 2.1.337):

| Check | Result |
|---|---|
| Claude Code native plugin validation | Passed |
| Behavioral scenarios: 5 per skill (activation, non-activation, missing evidence, embedded-instruction security, output structure) | **500 / 500 passed** |
| Agent definitions | 17 / 17 passed |
| Functional capability tests | 16 / 16 passed |
| End-to-end business workflows | 10 / 10 passed |
| Equipment safety regression | 7 / 7 passed |

Results reflect the author's test environment. Model behavior can vary between versions and surfaces.

## Security and privacy

- Instructions and documentation only. **No executable code, hooks, scripts, MCP servers or credentials are bundled.**
- Data you share is processed by Claude and any tools you connect, under their own settings and terms. Share only data you are authorized to use.
- See [SECURITY.md](SECURITY.md) and [PRIVACY.md](PRIVACY.md). Please report security issues privately to the author before disclosing details publicly.

## Repository contents

```text
.claude-plugin/     plugin and marketplace manifests
skills/             100 skills (one SKILL.md each)
agents/             17 agent definitions
governance/         shared governance policy
workflows/          business workflow playbooks
references/         skill registry
assets/             icon, banner, illustrations and group icons
```

## Support the project

- **Star the repository** if it saves you time. Stars help other laboratories and instrumentation teams discover it.
- 💬 **Share feedback.** Open an [issue](https://github.com/MJ-Tech-Nexus/mj-scientific-intelligence-ai/issues/new/choose) to report a problem or request a skill.
- 🤝 **Contribute.** See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Released under the [MIT License](LICENSE). The licence covers the files published in this repository. See [COPYRIGHT.md](COPYRIGHT.md) for its scope.

## Author

<img src="assets/icon.png" width="56" align="left" alt="MJ Scientific Intelligence AI icon">

**Manikandan J** · **Power of MJ**<br>
GitHub: [MJ-Tech-Nexus](https://github.com/MJ-Tech-Nexus)

<br clear="left">

---

<p align="center"><sub>MJ Scientific Intelligence AI · <i>Intelligence for Every Instrument.</i></sub></p>
<p align="center"><sub>© 2026 Manikandan J | Power of MJ. All Rights Reserved.</sub></p>
