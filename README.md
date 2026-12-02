### Hi, I'm Seshi 👋

I build the resilient, secure Kubernetes and PostgreSQL platforms that regulated FinTech engineering teams actually trust in production.

**Currently:** Staff-track Platform Engineer at Early Warning Services (Zelle · Paze · Certos) — Scottsdale, AZ.

**Portfolio:** [seshikanthguduri.github.io](https://seshikanthguduri.github.io/) — certifications, projects, and experience in one place.

**Certifications:** CNCF Kubestronaut (CKA · CKS · CKAD · KCNA · KCSA) · AWS Solutions Architect Professional. 

**Recently earned:** CGOA (Certified GitOps Associate) — passed Nov 2026.

**Working on:** PostgreSQL HA patterns, Go-based Kubernetes tooling, FinOps for regulated workloads

<p>
  <a href="https://www.credly.com/badges/a8c6c200-7e83-4da0-9d0e-7799cf86e060/public_url"><img src="https://images.credly.com/images/cd6c6449-6814-4613-a2d3-13cf4ac5be4f/image.png" alt="Kubestronaut" height="100"></a>
  <a href="https://www.credly.com/badges/4c29d4e8-031c-4f14-9bf6-2c8d2f9badc5/public_url"><img src="https://images.credly.com/images/8b8ed108-e77d-4396-ac59-2504583b9d54/cka_from_cncfsite__281_29.png" alt="CKA: Certified Kubernetes Administrator" height="100"></a>
  <a href="https://www.credly.com/badges/d6438905-e20c-4a4a-86b5-4305c5a5cb2a/public_url"><img src="https://images.credly.com/images/9945dfcb-1cca-4529-85e6-db1be3782210/kubernetes-security-specialist-logo2.png" alt="CKS: Certified Kubernetes Security Specialist" height="100"></a>
  <a href="https://www.credly.com/badges/a92407bd-382d-4965-9ef5-630315795da4/public_url"><img src="https://images.credly.com/images/2d84e428-9078-49b6-a804-13c15383d0de/image.png" alt="AWS Certified Solutions Architect - Professional" height="100"></a>
  <a href="https://www.credly.com/badges/99cd5e33-3401-48de-93bd-a40f916bdbfa/public_url"><img src="https://images.credly.com/images/0dc62494-dc94-469a-83af-e35309f27356/blob" alt="HashiCorp Certified: Terraform Associate (003)" height="100"></a>
  <a href="https://www.credly.com/badges/b3a2166a-6926-45db-9821-3729fd3fce94/public_url"><img src="https://images.credly.com/images/7219d055-4e97-439c-b244-8fbe885fa06b/image.png" alt="CGOA: Certified GitOps Associate" height="100"></a>
  <a href="https://www.credly.com/badges/12fb6675-9cf5-454b-9979-bfc8bee5fdbf/public_url"><img src="https://images.credly.com/images/bf3fc97e-a12c-4567-86ea-01639b9b15fb/blob" alt="CNPA: Certified Cloud Native Platform Engineering Associate" height="100"></a>
</p>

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
