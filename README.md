![Awesome Incident Response Management](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚨 Awesome Incident Response Management

## 🌐 Top Incident Response Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on On-Call Scheduling & Escalations, Slack/Teams War-Room Orchestration, Alert Deduplication, Public Status Pages & Blameless Postmortems*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Incident Response Management**. These systems coordinate engineering and security teams during critical outages—automating on-call duty rotations, multi-channel paging (SMS, voice, push, Slack/Teams), alert deduplication, automated war-room channel and video bridge creation, real-time timeline capture, public status page updates, and AI-assisted blameless postmortems.

**Examples** include Dynatrace Incident Management, PagerDuty, Incident.io, Rootly, Opsgenie, FireHydrant, Blameless, Squadcast, Datadog Incident Management, and Better Stack (the category leaders).

**Open-source emphasis**: This section is heavily expanded with major active projects for full-lifecycle incident & on-call platforms (`OneUptime`, `Grafana OnCall OSS`, `Dispatch`, `GoAlert`, `Incidental`), AIOps alert correlation & deduplication (`Keep`, `Prometheus Alertmanager`, `Alerta`), AI root-cause investigation agents (`HolmesGPT`, `Aurora`), security incident response platforms (`TheHive`, `DFIR-IRIS`), and open-source status pages (`Uptime Kuma`, `Gatus`, `Cachet`, `Checkmate`).

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [💖 Support](#-support)
- [📈 Star History](#-star-history)

## 📊 Sector Overview & Market Dynamics

The dedicated incident response and management software market is valued at roughly **$2.5B–$9.8B** in 2025–2026 (growing ~8–10% CAGR), while the broader incident response ecosystem—including SOAR, managed services, and retainers—reaches **$40B–$49.7B** in 2026 (~15–20% CAGR). The sector is **moderately fragmented** rather than winner-take-all: observability/ITSM giants (Atlassian, Datadog, Dynatrace) compete alongside dedicated incident leaders (PagerDuty, Incident.io, Rootly) and open-source alternatives, with ongoing M&A consolidation (e.g., Freshworks acquiring FireHydrant, SolarWinds acquiring Squadcast).

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)** | Alerting and on-call management service providing flexible routing rules, escalation policies, maintenance windows, and tight Jira Service Management integration. | **$21.50/agent/mo** (JSM Standard, monthly) | **Free Forever:** Up to 3 agents, unlimited customer users, core on-call & basic routing (no high-volume SMS/voice). | **$6.57B** FY26 revenue / **~$41B–$50B** market cap (Atlassian) |
| **[Datadog Incident Management](https://datadoghq.com)** | Observability-integrated incident response suite allowing teams to declare incidents directly from monitors, logs, or dashboards with automated timeline and notebook generation. | **$30/user/mo** (Incident Management; On-Call $20/user/mo) | **Free Forever (Platform):** Up to 5 hosts, 1-day metric retention, core dashboards (Incident Management requires paid seats). | **$4.52B** FY26 est. revenue / **~$40B–$60B+** market cap |
| **[Dynatrace Incident Management (Davis AI)](https://dynatrace.com)** | AI-driven incident detection and automated response platform correlating topology, logs, and traces to pinpoint root causes and trigger self-healing remediation workflows. | **$7/host/mo** (Foundation & Discovery; Full-Stack ~$58/8 GiB host/mo) | **15-day Free Trial:** Full platform evaluation with OneAgent & Davis AI caps (no permanent free tier). | **$2.02B** annual revenue / **~$14B–$15B** market cap |
| **[PagerDuty](https://pagerduty.com)** | Industry-standard digital operations and incident response platform offering multi-tier on-call schedules, voice/SMS/push paging, AIOps noise reduction, and automated runbooks. | **$21/user/mo** (Professional, billed annually) | **Free Tier (Legacy/Limited):** Up to 5 users, 1 on-call schedule, 1 escalation policy, 100 SMS/phone alerts/mo. | **$493M** FY26 revenue / **~$1.2B–$1.3B** market cap |
| **[Incident.io](https://incident.io)** | Slack-native incident response and on-call platform streamlining war-room creation, escalation schedules, stakeholder status updates, and AI-generated post-incident reviews. | **$15/user/mo** (Team, billed annually; On-Call add-on ~$10–$12/user/mo) | **Free Forever (Basic):** Slack/Teams integration, 1 on-call rotation, 1 status page, 1 workflow, 2 integrations, no API. | **~$10M–$27M** est. ARR / **~$250M–$400M** valuation |
| **[Blameless](https://blameless.com)** | Site Reliability Engineering (SRE) and incident response platform combining automated incident workflows, error-budget/SLO tracking, and blameless postmortem analytics. | **$10–$20/user/mo** (Base paid tiers) | **Free Trial Only:** Time-limited trial via cloud marketplaces or direct request (no permanent free tier). | **~$5M–$7.5M** est. ARR / **~$120M** Series B valuation (acq. by FireHydrant) |
| **[FireHydrant](https://firehydrant.com)** | End-to-end incident management platform uniting on-call alerting, Service Catalog dependency mapping, automated Slack runbooks, and structured retrospectives. | **$25/responder/mo** (Pro, billed annually) | **Free Forever:** Up to 10 responders, 2 runbooks, Slack/Teams bot, 1 status page, 3 integrations. | **$88.7M** acquisition valuation (Freshworks, Jan 2026) |
| **[Better Stack (Uptime & Incident Management)](https://betterstack.com)** | Unified uptime monitoring, on-call scheduling, and incident response platform featuring phone/SMS escalations, Slack war rooms, and branded public status pages. | **$29/mo** (or **$24–$29/responder/mo**) | **Free Forever:** 10 monitors/heartbeats, 3-min checks, 1 branded status page, 3 GB log retention (3 days). | **~$3.4M–$3.8M** est. ARR / **~$74M–$93M** valuation |
| **[Rootly](https://rootly.com)** | Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, automated timelines, retrospective templates, and Jira/Linear ticket sync. | **$20/user/mo** (Incident Response Essentials or On-Call Essentials) | **14-day Free Trial:** Full platform trial (no permanent free tier; Pay-What-You-Can from $1 for <25 employees). | **~$51M** Series A valuation ($15.2M raised) |
| **[Squadcast](https://squadcast.com)** | Reliability automation and incident response platform offering on-call scheduling, alert deduplication, Slack/Teams war rooms, and integrated status pages. | **$15–$24/user/mo** (Pro, billed annually) | **14-day Free Trial:** Full-featured trial of paid incident response tiers (no permanent free tier). | **~$8M–$10M** raised / mid-single-digit $M est. ARR (acq. by SolarWinds, Mar 2025) |

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com/louislam/uptime-kuma)** [![GitHub Repo stars](https://img.shields.io/github/stars/louislam/uptime-kuma?style=social&color=white)](https://github.com/louislam/uptime-kuma/stargazers)  
  MIT-licensed self-hosted monitoring and status page tool supporting HTTP(s)/TCP/DNS/Docker health checks and 90+ notification integrations (Slack, Telegram, Discord, webhooks).

- **[Mattermost Playbooks (`mattermost/mattermost`)](https://github.com/mattermost/mattermost)** [![GitHub Repo stars](https://img.shields.io/github/stars/mattermost/mattermost?style=social&color=white)](https://github.com/mattermost/mattermost/stargazers)  
  Open-source self-hosted messaging platform featuring built-in Incident Collaboration Playbooks with automated war-room channels, checklists, status updates, and retrospectives.

- **[ntfy (`binwiederhier/ntfy`)](https://github.com/binwiederhier/ntfy)** [![GitHub Repo stars](https://img.shields.io/github/stars/binwiederhier/ntfy?style=social&color=white)](https://github.com/binwiederhier/ntfy/stargazers)  
  Apache-2.0 self-hosted push notification server with native Android and iOS apps capable of bypassing Do-Not-Disturb for critical P1 incident alerts.

- **[SigNoz (`SigNoz/signoz`)](https://github.com/SigNoz/signoz)** [![GitHub Repo stars](https://img.shields.io/github/stars/SigNoz/signoz?style=social&color=white)](https://github.com/SigNoz/signoz/stargazers)  
  OpenTelemetry-native observability and APM platform with unified logs, metrics, traces, and alert rules for rapid incident triage and root-cause analysis.

- **[Upptime (`upptime/upptime`)](https://github.com/upptime/upptime)** [![GitHub Repo stars](https://img.shields.io/github/stars/upptime/upptime?style=social&color=white)](https://github.com/upptime/upptime/stargazers)  
  MIT-licensed GitHub-powered uptime monitor and static status page using GitHub Actions, Issues, and Pages with zero server hosting.

- **[Gotify (`gotify/server`)](https://github.com/gotify/server)** [![GitHub Repo stars](https://img.shields.io/github/stars/gotify/server?style=social&color=white)](https://github.com/gotify/server/stargazers)  
  MIT-licensed self-hosted server for sending and receiving real-time incident alert messages via WebSockets and mobile push clients.

- **[Cachet (`cachethq/cachet`)](https://github.com/cachethq/cachet)** [![GitHub Repo stars](https://img.shields.io/github/stars/cachethq/cachet?style=social&color=white)](https://github.com/cachethq/cachet/stargazers)  
  BSD-3-Clause open-source status page system built on Laravel enabling teams to communicate real-time service degradation, incident updates, and scheduled maintenance.

- **[Gatus (`TwiN/gatus`)](https://github.com/TwiN/gatus)** [![GitHub Repo stars](https://img.shields.io/github/stars/TwiN/gatus?style=social&color=white)](https://github.com/TwiN/gatus/stargazers)  
  Apache-2.0 automated developer-oriented health dashboard and status page written in Go evaluating HTTP, ICMP, TCP, and DNS endpoints with configurable alerting.

- **[Keep (`keephq/keep`)](https://github.com/keephq/keep)** [![GitHub Repo stars](https://img.shields.io/github/stars/keephq/keep?style=social&color=white)](https://github.com/keephq/keep/stargazers)  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Prometheus, Datadog, Sentry, and PagerDuty into YAML workflows.

- **[Checkmate (`bluewave-labs/Checkmate`)](https://github.com/bluewave-labs/Checkmate)** [![GitHub Repo stars](https://img.shields.io/github/stars/bluewave-labs/Checkmate?style=social&color=white)](https://github.com/bluewave-labs/Checkmate/stargazers)  
  AGPL-3.0 open-source server and infrastructure monitoring platform with real-time incident tracking, status pages, and multi-channel alerting.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com/prometheus/alertmanager)** [![GitHub Repo stars](https://img.shields.io/github/stars/prometheus/alertmanager?style=social&color=white)](https://github.com/prometheus/alertmanager/stargazers)  
  Apache-2.0 CNCF foundational alert router handling grouping, deduplication, inhibition, silencing, and webhook dispatch across Kubernetes and cloud infrastructure.

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com/oneuptime/oneuptime)** [![GitHub Repo stars](https://img.shields.io/github/stars/oneuptime/oneuptime?style=social&color=white)](https://github.com/oneuptime/oneuptime/stargazers)  
  Apache-2.0 all-in-one open-source observability, on-call duty rotation, multi-channel paging (SMS/call/email/Slack), incident management, and public status page platform.

- **[Dispatch (`Netflix/dispatch`)](https://github.com/Netflix/dispatch)** [![GitHub Repo stars](https://img.shields.io/github/stars/Netflix/dispatch?style=social&color=white)](https://github.com/Netflix/dispatch/stargazers)  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack war-room channels, Jira tickets, Google Docs, Zoom bridges, and on-call paging.

- **[Rundeck Community (`rundeck/rundeck`)](https://github.com/rundeck/rundeck)** [![GitHub Repo stars](https://img.shields.io/github/stars/rundeck/rundeck?style=social&color=white)](https://github.com/rundeck/rundeck/stargazers)  
  Apache-2.0 self-service runbook automation allowing on-call responders to execute diagnostic and remediation scripts safely during incidents.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com/robusta-dev/holmesgpt)** [![GitHub Repo stars](https://img.shields.io/github/stars/robusta-dev/holmesgpt?style=social&color=white)](https://github.com/robusta-dev/holmesgpt/stargazers)  
  MIT-licensed open-source AI troubleshooting agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack war rooms.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com/TheHive-Project/TheHive)** [![GitHub Repo stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Open-source scalable Security Incident Response Platform (SIRP) enabling SOC and CSIRT teams to collaborate on security cases, observables, tasks, and Cortex analyzers.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com/grafana/oncall)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/oncall?style=social&color=white)](https://github.com/grafana/oncall/stargazers)  
  AGPL-3.0 developer-friendly incident response and on-call management platform featuring alert grouping, escalation chains, Slack/Telegram/phone notifications, and mobile apps.

- **[Robusta (`robusta-dev/robusta`)](https://github.com/robusta-dev/robusta)** [![GitHub Repo stars](https://img.shields.io/github/stars/robusta-dev/robusta?style=social&color=white)](https://github.com/robusta-dev/robusta/stargazers)  
  MIT-licensed Kubernetes alert enrichment and automated remediation runbooks triggered directly by Prometheus alerts.

- **[GoAlert (`target/goalert`)](https://github.com/target/goalert)** [![GitHub Repo stars](https://img.shields.io/github/stars/target/goalert?style=social&color=white)](https://github.com/target/goalert/stargazers)  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel notification platform (voice, SMS, Slack, webhooks) built in Go by Target.

- **[cState (`cstate/cstate`)](https://github.com/cstate/cstate)** [![GitHub Repo stars](https://img.shields.io/github/stars/cstate/cstate?style=social&color=white)](https://github.com/cstate/cstate/stargazers)  
  Lightweight, hyper-fast Hugo-based static status page resilient against underlying cloud infrastructure outages.

- **[Karma (`prymitive/karma`)](https://github.com/prymitive/karma)** [![GitHub Repo stars](https://img.shields.io/github/stars/prymitive/karma?style=social&color=white)](https://github.com/prymitive/karma/stargazers)  
  Apache-2.0 alert dashboard aggregating multiple Alertmanager instances with smart label grouping and silence management.

- **[Alerta (`alerta/alerta`)](https://github.com/alerta/alerta)** [![GitHub Repo stars](https://img.shields.io/github/stars/alerta/alerta?style=social&color=white)](https://github.com/alerta/alerta/stargazers)  
  Apache-2.0 distributed monitoring alert aggregator consolidating and deduplicating events from Nagios, Zabbix, Prometheus, Sentry, and webhooks into a single console.

- **[Statping-ng (`statping-ng/statping-ng`)](https://github.com/statping-ng/statping-ng)** [![GitHub Repo stars](https://img.shields.io/github/stars/statping-ng/statping-ng?style=social&color=white)](https://github.com/statping-ng/statping-ng/stargazers)  
  GPL-3.0 lightweight status page and monitoring server for websites and applications with Prometheus exporter and notification integrations.

- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com/dfir-iris/iris-web)** [![GitHub Repo stars](https://img.shields.io/github/stars/dfir-iris/iris-web?style=social&color=white)](https://github.com/dfir-iris/iris-web/stargazers)  
  LGPL-3.0 collaborative Digital Forensics and Incident Response (DFIR) platform featuring shared investigation timelines, IOC tracking, evidence management, and automated reports.

- **[Incidental (`incidentalhq/incidental`)](https://github.com/incidentalhq/incidental)** [![GitHub Repo stars](https://img.shields.io/github/stars/incidentalhq/incidental?style=social&color=white)](https://github.com/incidentalhq/incidental/stargazers)  
  Open-source incident management and response platform built with Python and React integrating directly with Slack war rooms and structured event timelines.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com/Arvo-AI/aurora)** [![GitHub Repo stars](https://img.shields.io/github/stars/Arvo-AI/aurora?style=social&color=white)](https://github.com/Arvo-AI/aurora/stargazers)  
  Open-source AI-powered agentic incident response and root-cause analysis platform using LangGraph agents to investigate AWS, Azure, GCP, and Kubernetes outages.

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request to add new SaaS platforms, open-source incident response tools, or update pricing and project details. Please keep descriptions factual and link to official sites or GitHub repositories.

## 💖 Support

Thank you for exploring **Awesome Incident Response Management**! If you found this curated list helpful:

- ⭐ **Star** this repository to bookmark it and help others discover it.
- 🍴 **Fork** and contribute your favorite incident response tools.
- 📢 **Share** it with your SRE, DevOps, and security engineering teams.
- ☕ **Buy me a coffee** via the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007).

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Incident-Response-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Incident-Response-Management&type=date&legend=top-left)
