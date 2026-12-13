# Roadmap

Summary of the phased plan for a solo founder. The detailed version, with time estimates and
decision gates, is [../ROADMAP.md](../ROADMAP.md). Every phase must respect the principles in
[mission.md](mission.md).

**Current status:** working MVP core (CLI, tested pipeline, API wrapper). No review UI yet.

## Phase 0: Validate before building more (weeks 1 to 2)

- [ ] Interview 10 agency principals / ops managers.
- [ ] Collect 30 real, anonymized request emails from each of three agencies (the evaluation set).
- [ ] Secure 3 verbal pilot commitments with a stated price.
- **Decision gate:** fewer than 3 commitments after 15 conversations means stop or change niche.

## Phase 1: Usable pilot (weeks 3 to 6)

- [x] Core pipeline, CLI, API, tests
- [ ] Extraction evaluation harness with field-level accuracy reporting
- [ ] Review UI (FastAPI + Jinja + HTMX): queue, detail page, Approve / Reject
- [ ] Policy import from CSV/JSON export
- [ ] Forwarding inbox with inbound email webhook
- [ ] Deploy: small VM or PaaS, Postgres, backups, HTTPS

## Phase 2: Pilot to paid (weeks 7 to 12)

- [ ] Per-user login with roles (CSR, principal)
- [ ] Send approved certificates by email from within the product, with CSR confirmation
- [ ] First management-system integration, chosen by pilot usage
- [ ] Editable draft fields with re-validation
- [ ] Billing (Stripe)
- [ ] Documented security posture and one-page security overview

## Phase 3: Widen the moat (months 4 to 8)

- [ ] Extract requirements from attached contracts / insurance-requirement PDFs
- [ ] Licensed ACORD 25 output, if pilots require it
- [ ] Renewal workflow (re-issued certificates are still approved by a human)
- [ ] Holder tracking
- [ ] Direct Gmail / Microsoft 365 connectors
- [ ] SOC 2 only when a customer or deal requires it

## Metrics to watch

- Extraction accuracy per field on the real-email set
- % of requests reaching READY_FOR_REVIEW with no CSR edits
- Minutes from email received to certificate approved
- Blocker agreement rate
- Weekly active agencies; pilot to paid conversion

## Explicitly not now

Mobile app, multi-language, workers' comp audit workflows, other insurance lines, a generic
workflow builder. Revisit only after Phase 2 revenue exists.

## Related documents

- [mission.md](mission.md)
- [tech-stack.md](tech-stack.md)
