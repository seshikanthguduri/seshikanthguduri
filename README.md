### Hi, I'm Seshi 👋

I build the resilient, secure Kubernetes and PostgreSQL platforms that regulated FinTech engineering teams actually trust in production.

**Currently:** Staff-track Platform Engineer at Early Warning Services (Zelle · Paze · Certos) — Scottsdale, AZ.

**Portfolio:** [seshikanthguduri.github.io](https://seshikanthguduri.github.io/) — certifications, projects, and experience in one place.

**Certifications:** CNCF Kubestronaut (CKA · CKS · CKAD · KCNA · KCSA) · AWS Solutions Architect Professional. 

**Working on:** PostgreSQL HA patterns, Go-based Kubernetes tooling, FinOps for regulated workloads

---

#### What you'll find here

🐘 **[PostgreSQL + PgBouncer + Prometheus + Grafana](https://github.com/seshikanthguduri/Grafana-Prometheus-PGBouncer-PostgreSQL)** — production-grade PostgreSQL with sync replication, connection pooling, and full observability. Companion to my [Towards AWS deep-dive](https://towardsaws.com/production-postgresql-17-synchronous-replication-pgbouncer-connection-pooling-and-full-0809c1581016).

☸️ **Kubernetes tooling** — small Go CLIs and Helm charts I've extracted from real platform work.

📝 **Runbooks and ADRs** — sanitized playbooks from 7 years of platform engineering in regulated FinTech.

---

#### Find me elsewhere

- **Portfolio:** [seshikanthguduri.github.io](https://seshikanthguduri.github.io/) — full breakdown of certifications, projects, and experience
- **LinkedIn:** [linkedin.com/in/seshig](https://www.linkedin.com/in/seshig) — where I write about production K8s, Postgres HA, and the Staff engineer transition
- **Medium:** [Production PostgreSQL](https://towardsaws.com/production-postgresql-17-synchronous-replication-pgbouncer-connection-pooling-and-full-0809c1581016) on Towards AWS
- **X:** [@seshikanthg](https://x.com/seshikanthg)

---

#### What I care about

Documentation-first. Metric-honest. Boring, reliable infrastructure. Coaching the next SRE.

I write and build in the open — production Kubernetes, PostgreSQL HA, and platform reliability for teams that take it seriously.

---

#### Recent platform work

- Led an estate-wide secrets-detection rollout that pairs push-time guardrails with full-history scanning across all repositories and languages, wired into incident ticketing and paging so findings are fixed fast instead of sitting in a queue — a defense-in-depth model where the guardrail blocks what it recognizes and the scanner catches what it misses.
- Set up a self-service internal developer portal with golden-path templates: a team picks its stack and gets a ready repository with structure and access controls in place, plus infrastructure provisioned from code into its cloud account — a working stack the same day, with no prior platform knowledge needed.
- Root-caused recurring CI job failures (exit 137, OOM-killed containers) on shared container hosts and automated the fix — finished containers are closed out at job end so host memory and CPU stay available for the next jobs — eliminating a large backlog of requeued jobs and saving hundreds of engineer hours across a high-volume CI estate.
