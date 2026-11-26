# Tiago Alves

\[[tiago@kalschatzi.com](mailto:tiago@kalschatzi.com)] • \[+351 915718324] • [LinkedIn](https://linkedin.com/in/tmcalves) • [GitHub](https://github.com/tmcalves) • [Website](https://learn.kalschatzi.com)

---

## 🧑‍💻 Summary

Staff Software Engineer with 15 years in software, specialising in AI agent platforms, cloud-native platform architecture and security. At Snyk I was one of the first two engineers in the AI Pentest department and am the principal architect of its AI-powered penetration testing service: autonomous offensive-security agents with guardrails, evals, prompt-injection handling and gVisor sandboxes. Before that, at CECG, I was principal architect, product owner and people manager for a ~15-engineer team building Tesco Bank's Internal Developer Platform. It grew from one tenant to ~50 tenant teams (250+ engineers), with security standards defined alongside the bank's security department. At Sky I helped design and scale a multi-region, active-active platform serving 60M concurrent users. Active mentor and teacher.

---

## 🛠️ Key Skills

**Architecture & Leadership:** Distributed systems, multi-tenant Internal Developer Platforms, event-driven and asynchronous architectures, build-vs-buy decisions, product ownership and roadmaps, managing through team leads, performance and salary reviews, hiring (screening, pairing and system-design interviews), mentoring

**AI & Security:** LLM agents and orchestration, MCP and tool integration, guardrails and evals, agent sandboxing (gVisor under rootless Podman, seccomp, two-layer egress control; Firecracker evaluated), prompt-injection handling, threat modelling, AppSec, penetration testing tooling, security standards and governance

**Languages:** Go, Rust, Python, Java, Groovy

**Cloud & Platform:** AWS (multi-account), GCP, Kubernetes (EKS, GKE, multi-region), Terraform and OpenTofu (Terragrunt), Argo CD (multi-cluster), Crossplane, Config Connector, Cilium, Envoy, GitHub Actions, Jenkins

**Data:** PostgreSQL, Redis, Cassandra, Apache Kafka

**Reliability & Observability:** SLOs, on-call and incident management, DR testing, Prometheus, Grafana, ELK, Datadog

---

## 💼 Experience

<img src="images/snyk.png" height="30" style="vertical-align: middle;"> • Snyk • **Staff Software Engineer**

*November 2025 – Present*

* One of the first two engineers in Snyk's AI Pentest department, helping scale it up.
* Principal architect for the AI-powered penetration testing service: an API server and async worker orchestrating autonomous security assessments of web applications.
* Took the service from design to general availability with paying customers in ~6 months end to end, using agentic development.
* Building autonomous offensive-security agents on production LLM APIs, with guardrails, evals and MCP-based tool integrations.
* Led threat modelling for the service and designed its agent controls: prompt-injection handling for untrusted content from target applications, tool-misuse limits, and an audit trail of agent decisions and tool calls.
* Built a hardened sandbox for running AI agents safely: gVisor pods under rootless Podman with no network of their own, seccomp, and two-layer egress control that rejects private and metadata addresses.
* Tech stack: Go, Rust, Python, PostgreSQL, Redis, Docker, Kubernetes, Envoy

---

<img src="images/cecg.jpg" height="30" style="vertical-align: middle;"> • CECG • **Lead Software Engineer** — Principal Architect, Product Owner & People Manager

*November 2021 – October 2025*

* Principal architect, product owner and people manager for ~15 engineers, half of them through team leads, building a Kubernetes-based Internal Developer Platform on AWS for Tesco Bank.
* Ran performance reviews, reviewed salaries over two review cycles and pushed for raises and promotions to senior engineer and team lead; interviewed for teams across CECG at screening, pairing and system-design stages.
* Designed around a single tenant's needs, the platform's success and purpose-built tooling led ~50 tenant teams (250+ engineers) across the bank to onboard.
* Partnered with the bank's security department to define new security standards for cloud-native applications and built them into the platform: default-deny networking, admission policies rejecting non-compliant workloads, image scanning at build, deploy and run time, and log forwarding to the bank's SIEM. Drove the fixes from the platform's penetration test.
* Owned the platform roadmap and build-vs-buy decisions, integrating the bank's existing identity, secrets, vulnerability management and SIEM tooling rather than rebuilding it.
* Led the 6-person team that designed and built CECG's first product, the Core Platform, from its first version; two client companies beta-tested it.
* Built an out-of-the-box, containerised Developer Platform deployable in days.
* As principal engineer on Sky's company-wide CRM monolith, changed how the team shipped: a rebuilt CI/CD path to production, automated PR compliance checks, unit, integration and load tests, trunk-based development, and breaking the monolith into independently deployable services, taking it from two releases a year to production deploys every day.

---

<img src="images/toptal.svg" height="30" style="vertical-align: middle;"> • Toptal • **Lead Software Engineer**

*February 2018 – January 2022 — freelance, alongside full-time roles*

* **Aviation maintenance app:** led mobile development and managed a team of 4 engineers, delivering the full application from design specs (Node.js, Flutter, GCP, Serverless).
* **Reinsurance company:** co-designed a modern service-oriented architecture across legacy and new systems (Nest.js, Java, Spring Boot, AWS, PostgreSQL).

---

::: {style="break-inside: avoid"}
<img src="images/reachdesk.png" height="30" style="vertical-align: middle;"> • Reachdesk • **Senior Software Engineer**

*January 2021 – October 2021*

* Fourth engineer at the company; helped scale to 40+ people, focusing on platform reliability and resilience with functional, integration and load test coverage.
:::

---

<img src="images/sky.jpg" height="30" style="vertical-align: middle;"> • Sky PLC • **Senior Software Engineer**

*January 2016 – December 2020*

* Helped design and scale the platform to support 60M concurrent users, running active-active across regions on multiple clusters, each hosting hundreds of tenants and thousands of applications.
* Led and improved an internal Kubernetes-based PaaS, built highly available REST APIs following Domain-Driven Design, and maintained CI/CD pipelines on Kubernetes for microservices.
* Migrated legacy databases, delivered zero-downtime database and API performance optimisations, and built observability dashboards in Kibana and Grafana.

---

**Earlier:** Airnav Systems, Senior Software Engineer (2012–2015): RadarBox24 flight-tracking apps (web and Android), a high-throughput Java data processing server and Redis-backed REST services. Quidgest, Software Developer (2011): PDF reporting and code-generator tooling.

---

## 🧾 Online Writing / Public Contributions

* [MVP Security for a Bank Developer Platform](https://www.cecg.io/blog/security-for-mvp/)
* [Security for a Large International Media Provider's IDP](https://www.cecg.io/blog/case-study-security-media-providers-internal-developer-platform/)
* [Supporting GCP's Private Service Access](https://www.cecg.io/blog/intra-account-connectivity/)
* [Computer Network Fundamentals](https://learn.kalschatzi.com/module2/) and [Java and OOP](https://learn.kalschatzi.com/module1/) (mentoring course material)

---

## 📂 Projects

**Market Analyser** – Self-hosted quantitative trading research platform in Go: backtesting, walk-forward validation and paper trading via Interactive Brokers.

<img src="images/kalschatzi.jpg" height="30" style="vertical-align: middle;"> • **Kalschatzi's Learning Platform** – [GitHub](https://github.com/Kalschatzi) | [Site](https://learn.kalschatzi.com)

* Platform and content for a free mentorship project supporting junior engineers: six mentees so far, three of whom have gone on to new jobs.

---

## 🎓 Education

* **Universidade Nova de Lisboa - Master's in Computer Science** — *2011–2016*
* **Wrocław University of Science and Technology - Bachelor in Computer Science (ERASMUS program)** - *2013-2014*
