# SettleSafe

A UPI-style payment-settlement service with a delivery pipeline that is allowed to say no.

Two release controls are the point of the project:

1. **Risk-adaptive delivery** — an ML commit-risk model plus payment-specific guardrails put each commit
   into a low / medium / high tier, and the tier decides how many tests run and how carefully the change
   rolls out.
2. **Reconciliation-aware settlement canary** — new code settles a small slice of merchants with the
   payouts held, and the previous stable version independently re-checks the money before anything is
   released.

**Planned stack:** FastAPI + PostgreSQL 16, Docker, k3s, Jenkins, Ansible, Vault, ELK, scikit-learn.


**Team goldbergs (CSE 816):**
- Nirbhay Sharma (IMT2023103)
- Aaryan Antala (IMT2023548)
