# Awesome SRE [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

Site Reliability Engineering (SRE) is the practice of applying software engineering principles to build and operate reliable systems at scale. It covers reliability practices, monitoring and alerting, incident response, on-call, SLOs, automation, capacity planning and performance.

This repository is a curated list of SRE resources, tools, practices and learning references.

Related topics such as observability, chaos engineering, profiling and software engineering are maintained in separate repositories to avoid unnecessary duplication.

> "Hope is not a strategy."

## Contents

- [1. Site Reliability Engineering](#1-site-reliability-engineering)
- [2. Standards & Specifications](#2-standards--specifications)
- [3. SRE Culture](#3-sre-culture)
- [4. DevOps](#4-devops)
- [5. Monitoring and Observability](#5-monitoring-and-observability)
- [6. Alerting](#6-alerting)
- [7. Incident Response and Post-Mortem](#7-incident-response-and-post-mortem)
- [8. On-Call](#8-on-call)
- [9. Chaos Engineering](#9-chaos-engineering)
- [10. Automation and Toil Reduction](#10-automation-and-toil-reduction)
- [11. Capacity Planning](#11-capacity-planning)
- [12. Runbooks and Playbooks](#12-runbooks-and-playbooks)
- [13. Performance](#13-performance)
- [14. SLOs, SLIs and Error Budgets](#14-slos-slis-and-error-budgets)
- [15. Examples and Sandboxes](#15-examples-and-sandboxes)
- [16. Community and Forums](#16-community-and-forums)
- [17. Documentation](#17-documentation)
- [18. References](#18-references)
- [19. License](#19-license)
- [20. Contributing](#20-contributing)

## 1. Site Reliability Engineering

Foundational resources and references for site reliability engineering.

<!--lint disable double-link-->
- [What is Site Reliability Engineering?](https://landing.google.com/sre/) - Google's foundational page on SRE.
- [School of SRE - LinkedIn](https://github.com/linkedin/school-of-sre) - Comprehensive curriculum for onboarding new SREs, covering Linux, networking, databases, and more.
- [How They SRE](https://github.com/upgundecha/howtheysre) - Curated collection of publicly available resources on how technology and tech-savvy organizations practice Site Reliability Engineering.
- [SRE Interview Prep Guide](https://github.com/mxssl/sre-interview-prep-guide) - Comprehensive checklist of topics and resources to prepare for SRE interviews.
- [Awesome SRE Cheatsheets](https://github.com/michael-kehoe/awesome-sre-cheatsheets) - Collection of cheatsheets for various SRE tools and practices.
<!--lint enable double-link-->

## 2. Standards & Specifications

Specifications, frameworks and conventions that define interoperable reliability, monitoring and incident-management practices.

- [OpenSLO Specification](https://github.com/OpenSLO/OpenSLO) - Open specification for defining and interfacing with service level objectives.
- [OpenMetrics](https://openmetrics.io/) - Open standard for exposing metrics at scale.
- [OpenTelemetry Specification](https://opentelemetry.io/docs/specs/otel/) - Vendor-neutral APIs, SDKs and protocols for traces, metrics, logs and baggage.
- [OpenTelemetry Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/) - Standard names and attributes for common telemetry data.
- [W3C Trace Context](https://www.w3.org/TR/trace-context/) - Standard HTTP headers for propagating trace context across services.

## 3. SRE Culture

Resources on SRE culture, collaboration and blameless postmortem practices.

<!--lint disable double-link-->
- [SRE vs DevOps: What's the Difference?](https://cloud.google.com/blog/products/devops-sre/sre-vs-devops-competing-standards-or-close-friends) - Google Cloud blog post explaining the relationship between SRE and DevOps.
- [Building Reliable Systems with SRE - Google](https://sre.google/resources/) - Collection of talks, articles, and case studies about SRE culture and practices.
- [Blameless Post-Mortems](https://sre.google/sre-book/postmortem-culture/) - Chapter from the Google SRE book on creating a blameless post-mortem culture.
- [Love DevOps? Wait until you meet SRE](https://www.atlassian.com/it-unplugged/devops/site-reliability-engineering-sre) - Atlassian's take on the relationship between SRE and DevOps culture.
- [What is the role of a Site Reliability Engineer?](https://cloudacademy.com/blog/what-is-the-role-of-a-site-reliability-engineer/) - Overview of the SRE role and responsibilities.
<!--lint enable double-link-->

## 4. DevOps

Books, reports and roadmaps for DevOps practices and delivery performance.

- [The Phoenix Project](https://itrevolution.com/product/the-phoenix-project/) - A novel about IT, DevOps, and helping your business win.
- [DORA Metrics](https://dora.dev/) - Research program that identifies the capabilities that drive software delivery and operations performance.
- [DevOps Roadmap](https://roadmap.sh/devops) - Community-driven roadmap for DevOps practitioners.
- [Accelerate: State of DevOps](https://cloud.google.com/devops) - Google Cloud's annual State of DevOps report and resources.
- [The DevOps Handbook](https://itrevolution.com/product/the-devops-handbook-second-edition/) - Practical guide for implementing DevOps in any organization.

## 5. Monitoring and Observability

Resources for monitoring and understanding the state of systems and applications.

- [Awesome Observability](https://github.com/adriannovegil/awesome-observability) - Curated list of observability tools, platforms and resources.

## 6. Alerting

Tools and resources for alerting, notification and alert quality.

- [Lapilli](https://github.com/lapilli-project/lapilli) - Replays Prometheus alerting rules over past metrics and judges each alert against an incident record, showing which rules caught incidents and which only made noise.
- [Nightingale](https://github.com/ccfos/nightingale) - Self-hosted alerting engine for metrics, logs, and databases, including Prometheus, VictoriaMetrics, Elasticsearch, and ClickHouse.
- [Prometheus Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) - Handles alert routing, grouping, inhibition and silencing for Prometheus alerts.

## 7. Incident Response and Post-Mortem

Platforms, tools and templates for responding to incidents and writing postmortems.

- [A collection of post-mortems](https://github.com/danluu/post-mortems) - Curated collection of post-mortems from various companies and incidents.
- [A collection of postmortem templates](https://github.com/dastergon/postmortem-templates) - Collection of templates for writing effective post-mortems.
- [Our incident postmortem template](https://www.hostedgraphite.com/blog/incident-postmortem-template) - Hosted Graphite postmortem template.
- [Postmortem exercise](https://docs.google.com/document/d/1ob0dfG_gefr_gQ8kbKr0kS4XpaKbc0oVAk4Te9tbDqM/edit) - Google's postmortem exercise document.
- [November 2026 outage report](https://www.12hpy.com/blog/outages-november-2026) - Counts of the incidents 23 developer services published on their own status pages, by service, impact, weekday and hour, with median durations and a CSV of all 118 incidents.
- [incident.io](https://incident.io/) - Incident management platform that helps teams respond, communicate, and learn from incidents directly within Slack.
- [Squadcast](https://www.squadcast.com) - SRE platform for incident management, on-call scheduling, and reliability workflows.
- [PagerDuty](https://www.pagerduty.com/) - Digital operations management platform for real-time incident response.
- [Splunk On-Call](https://www.splunk.com/en_us/investor-relations/acquisitions/splunk-on-call.html) - On-call and incident response tool by Splunk, formerly known as VictorOps.
- [OpsGenie](https://www.opsgenie.com/) - On-call and alert management to keep services always on.
- [AlertOps](https://alertops.com/) - Transforms real-time operational intelligence into automated incident response.
- [Blameless](https://www.blameless.com/) - SRE platform for incident management, retrospectives, and reliability insights.
- [OnPage](https://www.onpage.com/) - Incident alert management system with a secure smartphone app for response teams.
- [PagerTree](https://pagertree.com/) - Intelligent alert routing for the modern team.
- [Cabot](https://cabotapp.com/) - Get alerted when services go down or metrics go crazy.
- [xMatters](https://www.xmatters.com/) - Service reliability platform to automate operations workflows.
- [Derdack Enterprise Alert](https://www.derdack.com/) - Enterprise alert notification software.
- [Bigpanda](https://www.bigpanda.io/) - AIOps event correlation and automation platform.
<!--lint ignore double-link-->
- [Geneos](https://www.itrsgroup.com/products/geneos) - Real-time monitoring for all your environments in one platform.
- [FireHydrant](https://www.firehydrant.com) - Tools for service catalogs, incident response, status pages, and retrospectives.
- [Rootly](https://www.rootly.io) - Incident management platform with automated workflows and Slack integration.
- [OpenSRE (swapnildahiphale)](https://github.com/swapnildahiphale/OpenSRE) - Self-hosted AI SRE agent that investigates incidents with episodic memory, service topology, and Slack/Teams integrations.
- [HauntOps](https://github.com/codzz/HauntOps) - Open-source, self-hosted incident investigator that opens incidents from Alertmanager and Grafana alerts, maps stack traces to source code and commits, runs the repository's tests before and after the suspect change, and links every root-cause hypothesis to stored evidence. Messages to Jira or Slack require human approval.
- [Akmatori](https://github.com/akmatori/akmatori) - Open source (Apache-2.0), self-hosted AIOps platform that receives alerts from Alertmanager, PagerDuty, Grafana, Datadog and Zabbix webhooks, runs an LLM agent investigation through tools such as SSH, Kubernetes and VictoriaMetrics, and puts risky remediation actions behind approval in the UI or Slack.
- [incident-postmortem-mcp](https://github.com/R7lab/incident-postmortem-mcp) - Zero-dependency offline Python MCP server (MIT) for log forensics, rolling z-score error spike detection, SLO burn-rate math, and blameless Markdown postmortem generation.
- [Mellonbot](https://www.mellonbot.app/) - AI SRE agent that investigates production outages across servers, cloud, and containers, finds the root cause, and walks you through the fix.

## 8. On-Call

Tools and guidance for on-call scheduling, escalation and sustainable rotations.

- [Grafana OnCall](https://grafana.com/oss/oncall/) - Open source on-call management tool with calendar integration, escalation chains, and ChatOps.
- [PagerDuty On-Call](https://www.pagerduty.com/platform/on-call-management/) - Automated scheduling, escalation policies, and on-call reporting.
- [TeamPager](https://www.teampager.io/) - Hosted on-call schedules, escalation and paging with a flat price per organization; accepts the Opsgenie Alert API format.
- [Being On-Call - Google SRE Book](https://sre.google/sre-book/being-on-call/) - Google's guide on on-call best practices and sustainable workloads.
<!--lint ignore double-link-->
- [Awesome On-Call](https://github.com/upgundecha/howtheysre#on-call) - Collection of articles on how companies handle on-call.

## 9. Chaos Engineering

Resources for practicing and learning chaos engineering.

- [Awesome Chaos Engineering](https://github.com/adriannovegil/awesome-chaos-engineering) - Curated list of chaos engineering tools, practices and case studies.
- [Chaos Mesh](https://chaos-mesh.org/) - Cloud-native chaos engineering platform for Kubernetes.
- [LitmusChaos](https://litmuschaos.io/) - Open-source chaos engineering platform for Kubernetes.
- [Chaos Toolkit](https://chaostoolkit.org/) - Open-source toolkit for building and running chaos experiments.
- [Gremlin](https://www.gremlin.com/) - Managed chaos engineering platform.
- [AWS Fault Injection Service](https://aws.amazon.com/fis/) - Managed fault injection service for AWS workloads.

## 10. Automation and Toil Reduction

Tools and practices for automating operations and reducing toil.

- [Eliminating Toil - Google SRE Book](https://sre.google/sre-book/eliminating-toil/) - Chapter on identifying and reducing toil in SRE practice.
<!--lint ignore double-link-->
- [Rundeck](https://www.rundeck.com/) - Open source runbook automation for incident management, business continuity, and self-service operations.
- [Ansible](https://www.ansible.com/) - Simple, agentless IT automation platform for configuration management, application deployment, and orchestration.
- [Terraform](https://www.terraform.io/) - Infrastructure as Code tool for building, changing, and versioning infrastructure safely and efficiently.
- [Pulumi](https://www.pulumi.com/) - Infrastructure as Code using familiar programming languages like Python, Go, JavaScript, TypeScript, and C#.
- [oxid](https://github.com/ops0-ai/oxid) - Terraform and OpenTofu engine with per-resource state, locks and a record of who ran each change.
- [StackStorm](https://stackstorm.com/) - Open source event-driven platform for runbook automation, ChatOps, and auto-remediation.
- [KnoxOps](https://knoxops.app) - Production-safe AI agent for SRE operations with human review gating and built-in knowledge graph.
- [Keploy](https://keploy.io/) - Open-source API regression testing tool that records API traffic and generates test cases and dependency mocks.
- [compose-check](https://github.com/motsell/compose-check) - Open-source (MIT), zero-dependency Node.js (>=22) ESM CLI and GitHub Action running an offline migration-readiness checklist on normalized Docker Compose JSON (review cues for volumes, host paths, images, dependencies, and external resources; exits 1 only on important cues, not a Compose validator or vulnerability scanner).

## 11. Capacity Planning

Resources and tools for capacity planning, scaling and resource sizing.

- [Capacity Planning - Google SRE Book](https://sre.google/sre-book/software-engineering-in-sre/) - Google's approach to capacity planning in SRE.
- [Kubernetes Vertical Pod Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler) - Automatically adjusts the amount of CPU and memory requested by pods.
- [Kubernetes Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) - Automatically scales the number of pods in a deployment based on observed metrics.
- [KEDA](https://keda.sh/) - Kubernetes Event-driven Autoscaling component that provides fine-grained autoscaling for any container workload.
- [KubeStellar Console](https://github.com/kubestellar/console) - Multi-cluster Kubernetes dashboard with AI-powered operations, real-time observability, and CNCF project integrations across edge and cloud clusters.

## 12. Runbooks and Playbooks

Templates, guides and tools for incident runbooks and operational playbooks.

<!--lint ignore double-link-->
- [Google SRE Workbook - Practical Alerting](https://sre.google/workbook/alerting-on-slos/) - Guidelines for writing actionable alerts with associated runbooks.
- [PagerDuty Incident Response Docs](https://response.pagerduty.com/) - Open source documentation covering PagerDuty's incident response process and runbook best practices.
- [Elastic Runbook Automation](https://www.elastic.co/guide/en/observability/current/create-alerts.html) - Guidelines for creating alerting rules with automated response actions.
- [RMM Incident Response Runbook Template](https://izikipizi.github.io/nizlo-msp-operations-resources/rmm-incident-response-runbook-template.html) - Source-dated, 30-control checklist for readiness, detection, containment, investigation, recovery, communications, and post-incident improvement.
- [Renewal is not deployment](https://blog.trstctl.com/renewal-is-not-deployment) - Explains how to verify the certificate a client receives after renewal across proxies, keystores and load balancers.

## 13. Performance

Resources and tools for performance analysis and optimization.

- [Awesome Profiling](https://github.com/adriannovegil/awesome-profiling) - Curated list of profilers and performance analysis tools.
- [k6](https://k6.io/) - Developer-centric load and performance testing tool.
- [Locust](https://locust.io/) - Open-source load testing tool written in Python.
- [Vegeta](https://github.com/tsenart/vegeta) - HTTP load testing tool and library.
- [Gatling](https://gatling.io/) - Load testing framework for web applications.
- [Apache JMeter](https://jmeter.apache.org/) - Open-source load testing and performance measurement tool.

## 14. SLOs, SLIs and Error Budgets

Tools for defining, calculating and tracking service level objectives, indicators and error budgets.

- [SLO Generator](https://github.com/google/slo-generator) - Tool by Google to compute and export Service Level Objectives, Error Budgets and Burn Rates using YAML configurations.
- [SLO Computer](https://github.com/last9/slo-computer) - Simplifies computing SLOs, error windows and alerts.
- [SLO Tracker](https://github.com/roshan8/slo-tracker) - A simple but effective way to track SLOs and Error budgets with webhook integration for alerting tools.
- [SLO exporter](https://github.com/seznam/slo-exporter) - Computes standardized SLI and SLO metrics based on events from various data sources.
- [Pyrra](https://github.com/pyrra-dev/pyrra) - Makes SLOs with Prometheus manageable, accessible, and easy to use for everyone.
- [Sloth](https://github.com/slok/sloth) - Easy and simple Prometheus SLO generator.
- [slo-burn-rate-alerts](https://github.com/oreondev/helm-charts/tree/main/charts/slo-burn-rate-alerts) - Helm chart that turns a list of SLOs into multi-window burn-rate alerts and recording rules for the Prometheus Operator.
- [Nobl9](https://www.nobl9.com/) - SLO platform that connects to any data source to provide reliability insights and error budget tracking at enterprise scale.
- [OpenSLO](https://openslo.com/) - Open specification for defining and interfacing with SLOs, allowing for a common, vendor-agnostic approach to reliability tracking.
- [NthLayer](https://github.com/rsionnach/nthlayer) - Reliability requirements as code, generating Grafana dashboards, Prometheus alerts, SLOs, and PagerDuty configs from service.yaml.

## 15. Examples and Sandboxes

Examples, labs and learning environments for practicing SRE.

<!--lint ignore double-link-->
- [Observability Sandbox](https://github.com/adriannovegil/observability-sandbox) - Get up and running with Prometheus, Thanos, Grafana, and more using Docker and Docker Compose.
<!--lint ignore double-link-->
<!--lint ignore double-link-->
- [SRE University](https://github.com/andrealmar/sre-university) - Curated list of courses and resources for learning SRE.
<!--lint ignore double-link-->
<!--lint ignore double-link-->
- [Operate First](https://github.com/operate-first/SRE) - Community-driven SRE practices for open source cloud operations.
- [SnowOps Labs](https://github.com/snowops-oss/snowopslabs) - Local Kubernetes lab with Prometheus, Grafana, Loki and Tempo installed, plus injected faults to diagnose from the metrics, logs and traces.
- [Observability in a Box (OIB)](https://github.com/matijazezelj/oib) - Docker Compose observability sandbox with Prometheus, Loki, Tempo, Alloy and Grafana, plus instrumented application examples.

## 16. Community and Forums

Communities, conferences and newsletters for SRE practitioners.

- [SREcon](https://www.usenix.org/srecon) - USENIX conference dedicated to Site Reliability Engineering.
- [CNCF TAG Observability](https://github.com/cncf/tag-observability) - CNCF Technical Advisory Group for observability topics.
<!--lint ignore double-link-->
- [SRE Weekly](https://sreweekly.com/) - Weekly newsletter curating the best SRE news and articles.
- [AI SRE Weekly](https://www.linkedin.com/company/ai-sre-weekly/) - Weekly newsletter tracking the AI SRE category: vendor launches, funding, incident-automation research and what changed for on-call teams.
<!--lint ignore double-link-->
- [Awesome SRE](https://github.com/dastergon/awesome-sre) - A curated list of awesome Site Reliability and Production Engineering resources.

## 17. Documentation

Books, papers, articles and talks for learning about SRE and related practices.

### Books

<!--lint ignore double-link-->
- [Site Reliability Engineering](https://sre.google/sre-book/table-of-contents/) - The original Google SRE book, free to read online.
- [The Site Reliability Workbook](https://sre.google/workbook/table-of-contents/) - Practical companion to the SRE book with actionable examples.
- [Building Secure and Reliable Systems](https://sre.google/books/building-secure-reliable-systems/) - Combines security and reliability practices for designing systems.
- [Implementing Service Level Objectives](https://www.oreilly.com/library/view/implementing-service-level/9781492076803/) - Step-by-step guide to creating SLIs, SLOs, and error budgets by Alex Hidalgo.
- [Seeking SRE](https://www.oreilly.com/library/view/seeking-sre/9781491978856/) - Conversations about running production systems at scale, edited by David N. Blank-Edelman.
- [Observability Engineering](https://www.oreilly.com/library/view/observability-engineering/9781492076438/) - Practical approach to achieving observability in distributed systems by Charity Majors, Liz Fong-Jones, and George Miranda.
- [Chaos Engineering](https://www.oreilly.com/library/view/chaos-engineering/9781492043850/) - System resiliency in practice by Casey Rosenthal and Nora Jones.

### Papers

- [The Tail at Scale](https://dl.acm.org/doi/10.1145/2408776.2408794) - CACM paper on managing latency variability in large-scale systems.
- [On Designing and Deploying Internet-Scale Services](https://www.usenix.org/legacy/events/lisa07/tech/full_papers/hamilton/hamilton.pdf) - LISA 2007 paper on operational practices for large-scale services.

### Articles

### Talks & Videos

- [Site Reliability Engineering - Rodolpho Eckhardt](https://www.youtube.com/watch?v=XI2zUFIsMwg)
- [Site Reliability Engineering at Dropbox](https://www.youtube.com/watch?v=ggizCjUCCqE)

## 18. References

External lists and resources related to site reliability engineering.

- https://github.com/awesome-sre/awesome-sre
- https://github.com/mterwill/awesome-sre
- https://github.com/SquadcastHub/awesome-sre-tools
- https://github.com/rishiloyola/SRE-Interviews
- https://github.com/unixorn/sysadmin-reading-list

## 19. License

This work is released under the CC0 1.0 Universal license.

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0)

## 20. Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

Thank you!
