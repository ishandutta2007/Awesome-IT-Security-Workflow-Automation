![Awesome IT & Security Workflow Automation](assets/banner.svg)

<p align="left">
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a> <a href="https://github.com/ishandutt22007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-IT-Security-Workflow-Automation

## 🚀 Top IT & Security Workflow Automation Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on SOAR (Security Orchestration, Automation & Response), Automated Incident Remediation, No-Code/Low-Code Runbooks & SecOps/ITOps Pipelines*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **IT & Security Workflow Automation**. These platforms connect SIEMs, EDRs, cloud infrastructure, identity providers, ticketing tools, and chatops—automating alert enrichment, phishing triage, user onboarding/offboarding, vulnerability patching, and self-healing incident remediation runbooks without repetitive manual toil.



**Examples** include Dynatrace Workflows, Tines, Torq, Shoreline.io, Datadog Workflow Automation, PagerDuty Automation (Rundeck), Workato, Zapier, n8n, and ServiceNow Flow Designer (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source SOAR and SecOps playbooks (Shuffle, Tracecat, TheHive + Cortex, DFIR-IRIS, IntelOwl), self-hosted IT/developer workflow engines (n8n, Windmill, Node-RED, Activepieces, Kestra, StackStorm), and automated runbook/remediation runners (Rundeck, Robusta, Keep) — ideal for SOC analysts, SecOps engineers, SREs, and IT automation architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## Sector Overview & Market Dynamics

The global **IT & Enterprise Workflow Automation** market is valued at **$26B–$34B in 2026** (growing at ~9–11% CAGR), while the specialized **SOAR (Security Orchestration, Automation, and Response)** segment accounts for **$2.3B–$2.4B** (~11–17% CAGR). The broader IT automation market is **moderately concentrated** at the top—with horizontal giants like ServiceNow and Microsoft holding significant share—while remaining **fragmented** across specialized low-code, iPaaS, and open-source niches; meanwhile, the pure-play SOAR market is **moderately to highly concentrated and consolidating** as major security platforms absorb standalone vendors.

## SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[ServiceNow Flow Designer](https://servicenow.com)** | Low-code enterprise process automation platform uniting ITSM incident workflows, SecOps playbooks, CMDB updates, and automated approvals. | Core Flow Designer included in platform licenses; standalone *Flow by ServiceNow* starts at **$2/conversation + $1/automation run** ($10,000/yr minimum). | **Free Personal Developer Instance (PDI)** forever for developers/admins (sandboxed environment); **30-day free trial** for *Flow by ServiceNow*. | **~$80B–$140B** Market Cap (NYSE: NOW) |
| **[Datadog Workflow Automation](https://datadoghq.com)** | Event-driven automation platform linking Datadog monitors, Cloud SIEM signals, and security alerts directly to automated cloud rollbacks, restarts, and approvals. | **$10 per 100 workflow executions** (annual/committed plans); native Incident Management & Cloud SIEM triggers included free. | **14-day free trial** of full platform & automation; permanent **Free Tier** covers up to 5 hosts (1-day metric retention, no advanced automation). | **~$70B–$76B** Market Cap / **$4.27B** TTM Revenue |
| **[Dynatrace Workflows](https://dynatrace.com)** | AI-driven automation engine reacting to Davis AI root-cause problems and security events to trigger self-healing cloud remediation, Jira tickets, and Slack notifications. | **$0.03 per workflow-hour** (~$21.90/workflow/mo if active 24/7) + $0.001 per AppEngine invocation + $0.10 per AI unit. | **15-day free trial** of full platform (capped by host memory GiB, log/trace ingestion volume, and synthetic run quotas); no permanent free tier. | **~$14B–$16B** Market Cap / **$2.02B** FY26 Revenue |
| **[Workato](https://workato.com)** | Enterprise iPaaS and workflow automation platform connecting IT, HR, security, and cloud applications with low-code recipes and governance controls. | Pro Plan starts at **$75/month** (up to 3 users/workspace, scales by credit volume up to $1,275+/mo). | **Free Plan ($0)** includes a one-time **50,000-credit** sandbox allocation to build and test recipes; custom enterprise trials via sales. | **~$5.7B** Valuation / **~$150M** Est. ARR |
| **[n8n Cloud](https://n8n.io)** | Managed cloud hosting for the fair-code n8n workflow engine offering visual node-based automation, AI agent orchestration, and 400+ integrations. | Starter Plan starts at **$20–$24/month** for 2,500 workflow executions/mo; Pro Plan starts at **$50–$60/month** for 10,000 executions/mo. | **14-day free trial** capped at **1,000–1,100 workflow executions**, ~5 concurrent executions, and 180s timeout (or free self-hosted Community Edition). | **~$5.2B** Valuation / **>$100M** ARR |
| **[Zapier](https://zapier.com)** | No-code workflow automation and AI orchestration platform connecting 7,000+ SaaS tools for rapid IT operations, ticketing, and alert routing. | Professional Plan starts at **$19.99/month** (billed annually; $29.99/mo monthly) for 750 tasks/mo; Team starts at **$69/month** (2,000 tasks). | **Free Forever Plan ($0/mo)** limited to **100 tasks/month**, two-step Zaps only (1 trigger + 1 action), 15-min polling interval, and 1 user. | **~$5.0B** Valuation / **~$310M** Est. ARR |
| **[PagerDuty Automation (Rundeck)](https://pagerduty.com)** | Self-service runbook automation platform allowing on-call responders and automated triggers to execute diagnostic and remediation actions safely. | PagerDuty platform starts at **$2,800/year** (Starter) / **$12,000/year** (Essential) with Runbook Automation as a quote-based add-on. | **14-day free trial** of Runbook Automation for eligible customers; core PagerDuty **Free Tier** covers up to 5 users (excludes full process automation). | **~$1.1B–$1.3B** Market Cap / **$492.6M** FY26 Revenue |
| **[Torq](https://torq.io)** | Hyperautomation platform built for security operations uniting no-code visual workflows, AI-assisted alert triage, and deep cloud/EDR/SIEM integrations. | Enterprise deployments start at **~$3,000/month** ($36,000+/year) via quote-based subscription scaling by daily automation volume. | **Guided Proof-of-Concept (PoC) / pilot** via sales or cloud marketplaces (e.g., CrowdStrike Marketplace); no self-service free tier or trial. | **~$1.2B** Valuation (Series D Jan 2026) / **$24M+** ARR |
| **[Tines](https://tines.com)** | No-code/low-code security and IT workflow automation platform enabling SOC and SecOps teams to orchestrate complex API playbooks, AI agents, and human-in-the-loop approvals. | Starter Edition begins at **~$500/month** (billed annually) for lean teams (2–5 builders). | **Community Edition (Free Forever)** capped at **3 active/live workflows (stories)**, ~25K events/mo, unlimited users/spaces, and a one-time **$50 AI allowance**. | **~$1.125B** Valuation / **~$54M–$85M** Est. ARR |
| **[Shoreline.io (NVIDIA)](https://shoreline.io)** | Real-time incident automation and fleet-wide debugging platform allowing SREs to execute automated remediation scripts across thousands of Linux and Kubernetes nodes. | Historical enterprise SaaS contracts scaled by cloud fleet/node footprint (now integrated into NVIDIA enterprise data center & GPU fleet offerings). | **14-day (2-week) guided PoC/trial** for SRE & DevOps teams via sales; no self-service free tier post-acquisition. | **~$100M** Acquisition Valuation (acquired by NVIDIA, June 2024) |



## 🔓 Open-Source GitHub Projects

- **[n8n (`n8n-io/n8n`)](https://github.com/n8n-io/n8n)** [![GitHub_Stars](https://img.shields.io/github/stars/n8n-io/n8n?style=social&color=white)](https://github.com/n8n-io/n8n/stargazers)  
  Self-hostable fair-code workflow automation platform widely adopted for IT and security automation with 400+ integrations, webhook triggers, custom Python/JS code nodes, and AI agents.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub_Stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Apache-2.0 declarative YAML workflow and event-driven orchestrator with a built-in low-code UI and hundreds of plugins for cloud infrastructure, security scans, and data pipelines.

- **[Activepieces (`activepieces/activepieces`)](https://github.com/activepieces/activepieces)** [![GitHub_Stars](https://img.shields.io/github/stars/activepieces/activepieces?style=social&color=white)](https://github.com/activepieces/activepieces/stargazers)  
  MIT-licensed open-source no-code business and IT automation platform (Zapier alternative) featuring a clean visual builder, TypeScript pieces, and AI workflow nodes.

- **[Node-RED (`node-red/node-red`)](https://github.com/node-red/node-red)** [![GitHub_Stars](https://img.shields.io/github/stars/node-red/node-red?style=social&color=white)](https://github.com/node-red/node-red/stargazers)  
  Apache-2.0 flow-based programming tool for wiring together hardware devices, APIs, and online services—widely used for lightweight event-driven IT and IoT/security automation.

- **[Windmill (`windmill-labs/windmill`)](https://github.com/windmill-labs/windmill)** [![GitHub_Stars](https://img.shields.io/github/stars/windmill-labs/windmill?style=social&color=white)](https://github.com/windmill-labs/windmill/stargazers)  
  AGPL-3.0 open-source developer platform turning Python, TypeScript, Go, Bash, and SQL scripts into high-speed DAG runbooks, approval flows, and internal IT self-service UIs.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub_Stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  MIT-licensed open-source AIOps and alert management/automation platform correlating alerts from monitoring and security tools into deduplicated, automated remediation workflows.

- **[StackStorm (`StackStorm/st2`)](https://github.com/StackStorm/st2)** [![GitHub_Stars](https://img.shields.io/github/stars/StackStorm/st2?style=social&color=white)](https://github.com/StackStorm/st2/stargazers)  
  Apache-2.0 event-driven automation platform ("IFTTT for Ops") wiring infrastructure sensors and security triggers to automated remediation rules and workflows.

- **[Rundeck Community (`rundeck/rundeck`)](https://github.com/rundeck/rundeck)** [![GitHub_Stars](https://img.shields.io/github/stars/rundeck/rundeck?style=social&color=white)](https://github.com/rundeck/rundeck/stargazers)  
  Apache-2.0 open-source runbook automation and job scheduler enabling teams to turn complex CLI/Ansible/Python operational procedures into self-service RBAC-controlled workflows.

- **[IntelOwl (`intelowlproject/IntelOwl`)](https://github.com/intelowlproject/IntelOwl)** [![GitHub_Stars](https://img.shields.io/github/stars/intelowlproject/IntelOwl?style=social&color=white)](https://github.com/intelowlproject/IntelOwl/stargazers)  
  AGPL-3.0 open-source threat intelligence and malware analysis solution that automates OSINT and IOC enrichment at scale via a unified API for SOAR pipelines.

- **[Tracecat (`TracecatHQ/tracecat`)](https://github.com/TracecatHQ/tracecat)** [![GitHub_Stars](https://img.shields.io/github/stars/TracecatHQ/tracecat?style=social&color=white)](https://github.com/TracecatHQ/tracecat/stargazers)  
  AGPL-3.0 modern open-source Tines alternative designed for security engineers and IT teams with visual YAML/UI workflows, AI alert enrichment, and case management.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable open-source Security Incident Response Platform (SIRP) tightly integrated with Cortex analyzers and responders to automate SOC triage and investigation.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![GitHub_Stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed open-source Kubernetes observability and automation engine that enriches Prometheus alerts and triggers automated remediation playbooks.

- **[Shuffle (`Shuffle/Shuffle`)](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  AGPL-3.0 open-source SOAR (Security Orchestration, Automation, and Response) platform featuring visual drag-and-drop playbooks, OpenAPI app generation, and deep SIEM/EDR integrations.

- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com/dfir-iris/iris-web)** [![GitHub_Stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  LGPL-3.0 collaborative incident response platform enabling DFIR and SOC teams to manage cases, IOCs, and automated enrichment hooks.



- **[TheHive & Cortex (`TheHive-Project/Cortex`)](https://github.com)**  

  AGPL-3.0 open-source observable analysis and active response engine automating threat intelligence enrichment and containment actions across security incident cases.



- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com)**  

  LGPL-3.0 collaborative Incident Response platform with extensible Python modules automating IOC enrichment, timeline correlation, and MISP/threat-intel sync.



- **[IntelOwl (`intelowlproject/IntelOwl`)](https://github.com)**  

  AGPL-3.0 open-source Threat Intelligence and malware/IOC analysis orchestrator aggregating 150+ analyzers and connectors behind a unified REST API.



- **[Robusta (`robusta-dev/robusta`)](https://github.com)**  

  MIT-licensed Kubernetes troubleshooting and automated remediation platform listening to Prometheus alerts to capture diagnostics and execute auto-healing playbooks.



- **[Keep (`keephq/keep`)](https://github.com)**  

  Apache-2.0 open-source AIOps and alert management platform deduplicating, enriching, and routing alerts across SIEMs, Datadog, Prometheus, and PagerDuty into automated workflows.



- **[Node-RED (`node-red/node-red`)](https://github.com)**  

  Apache-2.0 low-code flow-based programming runtime for wiring hardware devices, APIs, webhooks, and IT/IoT security alerts together visually.



- **[Wazuh (`wazuh/wazuh`)](https://github.com)**  

  GPL-2.0 unified open-source XDR and SIEM platform featuring Active Response modules that automatically block malicious IPs, quarantine endpoints, and kill rogue processes.



- **[Semaphore UI (`semaphoreui/semaphore`)](https://github.com)**  

  MIT-licensed modern web UI and automation server for Ansible, OpenTofu/Terraform, and Bash playbooks enabling scheduled and webhook-triggered IT/security remediation.



- **[Velociraptor (`Velocidex/velociraptor`)](https://github.com)**  

  AGPL-3.0 advanced endpoint visibility and digital forensics platform using VQL (Velociraptor Query Language) to automate fleet-wide threat hunting and host quarantine.



### Additional Strong Open-Source Options



- **[MISP (`MISP/MISP`)](https://github.com)** for an AGPL-3.0 open-source threat intelligence sharing platform automating IOC correlation and STIX/TAXII feeds into SOAR playbooks.

- **[Automatisch (`automatisch/automatisch`)](https://github.com)** for an AGPL-3.0 self-hosted Zapier alternative automating webhooks and SaaS workflows inside private infrastructure.

- **[Falco + Falcosidekick (`falcosecurity/falcosidekick`)](https://github.com)** for real-time Kubernetes runtime threat detection forwarding security events directly to NATS, Kafka, Kubeless, and webhook runbooks.

- **[Argo Events & Argo Workflows (`argoproj/argo-events`)](https://github.com)** for an Apache-2.0 Kubernetes-native event-driven dependency manager triggering containerized security and ops pipelines.

- **[Ansible (`ansible/ansible`)](https://github.com)** for the foundational agentless IT and security configuration automation engine powering remediation playbooks across fleets.



**Frameworks for building custom systems**: Combine **Shuffle / Tracecat** (for SOC/SOAR playbooks) with **n8n / Windmill** (for general IT & API automation), **Cortex / IntelOwl** (for automated threat enrichment), **Rundeck / Semaphore UI** (for RBAC-gated runbooks), and **Wazuh / Falco** (for real-time security triggers) for a complete, self-hosted IT and security automation stack.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-IT-Security-Workflow-Automation&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-IT-Security-Workflow-Automation&type=date&legend=top-left)

## 💖 Support

Thank you for exploring this curated list! If you found it helpful, please consider **starring ⭐, forking 🍴, and sharing 🔗** this repository with your team and community.

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)

## ⚠️ Disclaimer

## Star History

<a href="https://star-history.com/#ishandutta2007/Awesome-IT-Security-Workflow-Automation&Timeline" align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ishandutta2007_Awesome-IT-Security-Workflow-Automation_growth.svg">
    <img alt="Star History Chart" src="assets/ishandutta2007_Awesome-IT-Security-Workflow-Automation_growth.svg">
  </picture>
</a>
