# Jordan Del Pilar

Technical & Escalation Support Engineer focused on root-cause troubleshooting, operational runbooks, and automation that cuts repetitive toil.
📍 **Lemoore, CA**

📄 **[Resume (PDF)](https://resume.delpilar.net)** • 💼 **[LinkedIn](https://linkedin.com/in/jordan-del-pilar)** • 📧 **jordan@delpilar.net** • 

---

### Core Strengths & Stack

* **Support & Operations:** Tier 1–3 Escalations, Root-Cause Analysis (RCA), Runbooks & SOPs, SLA Ownership, Incident Triage
* **Identity & Systems:** Linux (Ubuntu), Windows, Active Directory, Microsoft 365, RBAC/IAM
* **Scripting & Automation:** Python (FastAPI, Django, Pytest, Pydantic), PowerShell, Bash, Go (Working Knowledge)
* **Infra, Containers & Tooling:** Ansible, Podman (Rootless/Quadlets), Docker, systemd, Traefik, Restic, GCP, GitHub/Gitea Actions

---

### Relevant Projects

#### [Chiron-Relay](https://github.com/redjordan2539/Chiron-Relay)
Webhook middleware built with Python and FastAPI for debugging and routing SMS/API events reliably.
* Implemented HMAC-SHA1 signature verification and GCP Secret Manager integration for safer credential handling.
* Added structured validation and test coverage with Pydantic and Pytest to catch bad payloads and edge cases early.
* Containerized with a non-root user (`USER app`) for predictable deployments.

#### [johto-infra](https://github.com/redjordan2539/johto-infra)
Automated Linux/container infrastructure and backup setup managed via Ansible.
* Uses rootless Podman Quadlets, reverse proxying, and `systemd` timers for repeatable host configuration.
* Configured automated `restic` backups and CI pipelines via Gitea Actions (mirrored from [self-hosted Gitea](https://git.delpilar.net/jdelpilar/johto-infra)).

#### [sundown](https://github.com/redjordan2539/sundown)
Small, zero-dependency Go daemon for scheduled alerts and state tracking.
* Uses atomic file writes (`.tmp` to `rename`) to avoid corrupted state on unexpected restarts.
* Emits structured logs (`log/slog`) and pushes notifications to `ntfy`.
