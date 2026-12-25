# Awesome-Incident-Response-Management

# Top Incident Response Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on On-Call Scheduling & Escalations, Slack/Teams War-Room Orchestration, Alert Deduplication, Public Status Pages & Blameless Postmortems*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Incident Response Management**. These systems coordinate engineering and security teams during critical outages—automating on-call duty rotations, multi-channel paging (SMS, voice, push, Slack/Teams), alert deduplication, automated war-room channel and video bridge creation, real-time timeline capture, public status page updates, and AI-assisted blameless postmortems.

**Examples** include Dynatrace Incident Management, PagerDuty, Incident.io, Rootly, Opsgenie, FireHydrant, Blameless, Squadcast, Datadog Incident Management, and Better Stack (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for full-lifecycle incident & on-call platforms (`OneUptime`, `Grafana OnCall OSS`, `Dispatch`, `GoAlert`, `Incidental`), AIOps alert correlation & deduplication (`Keep`, `Prometheus Alertmanager`, `Alerta`), AI root-cause investigation agents (`HolmesGPT`, `Aurora`), security incident response platforms (`TheHive`, `DFIR-IRIS`), and open-source status pages (`Cachet`, `Gatus`, `Uptime Kuma`) — ideal for SREs, DevOps engineers, SOC responders, and platform teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Incident Management (Davis AI)](https://dynatrace.com)**  
  AI-driven incident detection and automated response platform correlating topology, logs, and traces to pinpoint root causes and trigger self-healing remediation workflows.

- **[PagerDuty](https://pagerduty.com)**  
  Industry-standard digital operations and incident response platform offering multi-tier on-call schedules, voice/SMS/push paging, AIOps noise reduction, and automated runbooks.

- **[Incident.io](https://incident.io)**  
  Slack-native incident response and on-call platform streamlining war-room creation, escalation schedules, stakeholder status updates, and AI-generated post-incident reviews.

- **[Rootly](https://rootly.com)**  
  Modern incident management and on-call automation platform orchestrating Slack/Teams war rooms, automated timelines, retrospective templates, and Jira/Linear ticket sync.

- **[Opsgenie (Atlassian / Jira Service Management)](https://atlassian.com)**  
  Alerting and on-call management service providing flexible routing rules, escalation policies, maintenance windows, and tight Jira Service Management integration.

- **[FireHydrant](https://firehydrant.com)**  
  End-to-end incident management platform uniting on-call alerting, Service Catalog dependency mapping, automated Slack runbooks, and structured retrospectives.

- **[Blameless](https://blameless.com)**  
  Site Reliability Engineering (SRE) and incident response platform combining automated incident workflows, error-budget/SLO tracking, and blameless postmortem analytics.

- **[Squadcast](https://squadcast.com)**  
  Reliability automation and incident response platform offering on-call scheduling, alert deduplication, Slack/Teams war rooms, and integrated status pages.

- **[Datadog Incident Management](https://datadoghq.com)**  
  Observability-integrated incident response suite allowing teams to declare incidents directly from monitors, logs, or dashboards with automated timeline and notebook generation.

- **[Better Stack (Uptime & Incident Management)](https://betterstack.com)**  
  Unified uptime monitoring, on-call scheduling, and incident response platform featuring phone/SMS escalations, Slack war rooms, and branded public status pages.

## Open-Source GitHub Projects

- **[OneUptime (`oneuptime/oneuptime`)](https://github.com)**  
  Apache-2.0 all-in-one open-source observability, on-call duty rotation, multi-channel paging (SMS/call/email/Slack), incident management, and public status page platform.

- **[Grafana OnCall OSS (`grafana/oncall`)](https://github.com)**  
  AGPL-3.0 developer-friendly incident response and on-call management platform featuring alert grouping, escalation chains, Slack/Telegram/phone notifications, and mobile apps.

- **[Dispatch (`Netflix/dispatch`)](https://github.com)**  
  Apache-2.0 crisis and incident management orchestration framework created by Netflix automating Slack war-room channels, Jira tickets, Google Docs, Zoom bridges, and on-call paging.

- **[GoAlert (`target/goalert`)](https://github.com)**  
  Apache-2.0 open-source on-call scheduling, automated escalation, and multi-channel notification platform (voice, SMS, Slack, webhooks) built in Go by Target.

- **[Keep (`keephq/keep`)](https://github.com)**  
  Apache-2.0 open-source AIOps and alert management platform deduplicating, correlating, and enriching alerts across Prometheus, Datadog, Sentry, and PagerDuty into YAML workflows.

- **[Incidental (`incidentalhq/incidental`)](https://github.com)**  
  Open-source incident management and response platform built with Python and React integrating directly with Slack war rooms and structured event timelines.

- **[Prometheus Alertmanager (`prometheus/alertmanager`)](https://github.com)**  
  Apache-2.0 CNCF foundational alert router handling grouping, deduplication, inhibition, silencing, and webhook dispatch across Kubernetes and cloud infrastructure.

- **[HolmesGPT (`robusta-dev/holmesgpt`)](https://github.com)**  
  MIT-licensed open-source AI troubleshooting agent investigating Prometheus alerts, Kubernetes events, and cloud logs to deliver automated root-cause analysis inside Slack war rooms.

- **[Aurora (`Arvo-AI/aurora`)](https://github.com)**  
  Open-source AI-powered agentic incident response and root-cause analysis platform using LangGraph agents to investigate AWS, Azure, GCP, and Kubernetes outages.

- **[Alerta (`alerta/alerta`)](https://github.com)**  
  Apache-2.0 distributed monitoring alert aggregator consolidating and deduplicating events from Nagios, Zabbix, Prometheus, Sentry, and webhooks into a single console.

- **[TheHive (`TheHive-Project/TheHive`)](https://github.com)**  
  Open-source scalable Security Incident Response Platform (SIRP) enabling SOC and CSIRT teams to collaborate on security cases, observables, tasks, and Cortex analyzers.

- **[DFIR-IRIS (`dfir-iris/iris-web`)](https://github.com)**  
  LGPL-3.0 collaborative Digital Forensics and Incident Response (DFIR) platform featuring shared investigation timelines, IOC tracking, evidence management, and automated reports.

- **[Uptime Kuma (`louislam/uptime-kuma`)](https://github.com)**  
  MIT-licensed self-hosted monitoring and status page tool supporting HTTP(s)/TCP/DNS/Docker health checks and 90+ notification integrations (Slack, Telegram, Discord, webhooks).

- **[Gatus (`TwiN/gatus`)](https://github.com)**  
  Apache-2.0 automated developer-oriented health dashboard and status page written in Go evaluating HTTP, ICMP, TCP, and DNS endpoints with configurable alerting.

- **[Cachet (`cachethq/cachet`)](https://github.com)**  
  BSD-3-Clause open-source status page system built on Laravel enabling teams to communicate real-time service degradation, incident updates, and scheduled maintenance.

- **[Mattermost Playbooks (`mattermost/mattermost`)](https://github.com)**  
  Open-source self-hosted messaging platform featuring built-in Incident Collaboration Playbooks with automated war-room channels, checklists, status updates, and retrospectives.

- **[ntfy (`binwiederhier/ntfy`) & Gotify (`gotify/server`)](https://github.com)**  
  Apache-2.0 / MIT self-hosted push notification servers with native Android and iOS apps capable of bypassing Do-Not-Disturb for critical P1 incident alerts.

### Additional Strong Open-Source Options

- **[Rundeck Community (`rundeck/rundeck`)](https://github.com)** for Apache-2.0 self-service runbook automation allowing on-call responders to execute diagnostic and remediation scripts safely during incidents.
- **[Robusta (`robusta-dev/robusta`)](https://github.com)** for MIT-licensed Kubernetes alert enrichment and automated remediation runbooks triggered directly by Prometheus alerts.
- **[Upptime (`upptime/upptime`)](https://github.com)** for an MIT-licensed GitHub-powered uptime monitor and static status page using GitHub Actions, Issues, and Pages with zero server hosting.
- **[cState (`cstate/cstate`)](https://github.com)** for a lightweight, hyper-fast Hugo-based static status page resilient against underlying cloud infrastructure outages.
- **[Karma (`prymitive/karma`)](https://github.com)** for an Apache-2.0 alert dashboard aggregating multiple Alertmanager instances with smart label grouping and silence management.
