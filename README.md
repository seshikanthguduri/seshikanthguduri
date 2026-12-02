### Hi, I'm Seshi 👋

I build the resilient, secure Kubernetes and PostgreSQL platforms that regulated FinTech engineering teams actually trust in production.

**Currently:** Staff-track Platform Engineer at Early Warning Services (Zelle · Paze · Certos) — Scottsdale, AZ.

**Portfolio:** [seshikanthguduri.github.io](https://seshikanthguduri.github.io/) — certifications, projects, and experience in one place.

**Certifications:** CNCF Kubestronaut (CKA · CKS · CKAD · KCNA · KCSA) · AWS Solutions Architect Professional. 

**Recently earned:** CGOA (Certified GitOps Associate) — passed Nov 2026.

**Working on:** PostgreSQL HA patterns, Go-based Kubernetes tooling, FinOps for regulated workloads

![Kubernetes](https://img.shields.io/badge/Kubernetes-CKA%20%C2%B7%20CKS-326CE5?logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-SA%20Professional-FF9900?logo=amazonwebservices&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-Associate-7B42BC?logo=terraform&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white) ![Go](https://img.shields.io/badge/Go-Tooling-00ADD8?logo=go&logoColor=white) ![GitLab](https://img.shields.io/badge/GitLab-Platform-FC6D26?logo=gitlab&logoColor=white)

![GitHub stats](https://github-readme-stats.vercel.app/api?username=seshikanthguduri&show_icons=true&theme=tokyonight)

---

#### What you'll find here

🐘 **[PostgreSQL + PgBouncer + Prometheus + Grafana](https://github.com/seshikanthguduri/Grafana-Prometheus-PGBouncer-PostgreSQL)** — production-grade PostgreSQL with sync replication, connection pooling, and full observability. Companion to my [Towards AWS deep-dive](https://towardsaws.com/production-postgresql-17-synchronous-replication-pgbouncer-connection-pooling-and-full-0809c1581016).

☸️ **Kubernetes tooling** — small Go CLIs and Helm charts I've extracted from real platform work.

📝 **Runbooks and ADRs** — sanitized playbooks from 7 years of platform engineering in regulated FinTech.

---

#### Latest projects

- 🧹 **[ci-container-host-cleanup](https://github.com/seshikanthguduri/ci-container-host-cleanup)** — automated cleanup of finished CI job containers on shared container hosts (Kubernetes CronJob reference implementation); the exit 137 / OOM fix pattern.
- 🔐 **[secrets-defense-in-depth](https://github.com/seshikanthguduri/secrets-defense-in-depth)** — two-layer secrets defense: push-time guardrail plus full-history scanning with incident payload flow (reference implementation).
- 🛤️ **[golden-path-scaffolder](https://github.com/seshikanthguduri/golden-path-scaffolder)** — golden-path scaffolder: generate a service repo with permissions, CI, and a Terraform AWS baseline (reference implementation).
- 🛡️ **[restoreproof](https://github.com/seshikanthguduri/restoreproof)** — restore-test evidence for cloud databases: a coverage ledger and auditor-ready evidence packs for SOC 2, ISO 27001, and HIPAA backup-testing controls. Read-only.

---

#### Find me elsewhere

- **Portfolio:** [seshikanthguduri.github.io](https://seshikanthguduri.github.io/) — full breakdown of certifications, projects, and experience
- **LinkedIn:** [linkedin.com/in/seshig](https://www.linkedin.com/in/seshig) — where I write about production K8s, Postgres HA, and the Staff engineer transition
- **Medium:** [Production PostgreSQL](https://towardsaws.com/production-postgresql-17-synchronous-replication-pgbouncer-connection-pooling-and-full-0809c1581016) on Towards AWS
- **X:** [@seshikanthg](https://x.com/seshikanthg)

---

#### Writing

- 📖 **[How I Cracked Every Major Kubernetes Certification — A Kubestronaut's Battle-Tested Guide](https://medium.com/@seshikanthguduri/how-i-cracked-every-major-kubernetes-certification-a-kubestronauts-battle-tested-guide-aec157134ee9)** — my Kubestronaut journey, on Medium.
- ✍️ A second Towards AWS deep-dive — on PgBouncer transaction pooling pitfalls — is submitted and in review.

---

#### What I care about

Documentation-first. Metric-honest. Boring, reliable infrastructure. Coaching the next SRE.

I write and build in the open — production Kubernetes, PostgreSQL HA, and platform reliability for teams that take it seriously.

---

#### Recent platform work

- Led an estate-wide secrets-detection rollout that pairs push-time guardrails with full-history scanning across all repositories and languages, wired into incident ticketing and paging so findings are fixed fast instead of sitting in a queue — a defense-in-depth model where the guardrail blocks what it recognizes and the scanner catches what it misses.
- Set up a self-service internal developer portal with golden-path templates: a team picks its stack and gets a ready repository with structure and access controls in place, plus infrastructure provisioned from code into its cloud account — a working stack the same day, with no prior platform knowledge needed.
- Root-caused recurring CI job failures (exit 137, OOM-killed containers) on shared container hosts and automated the fix — finished containers are closed out at job end so host memory and CPU stay available for the next jobs — eliminating a large backlog of requeued jobs and saving hundreds of engineer hours across a high-volume CI estate.
