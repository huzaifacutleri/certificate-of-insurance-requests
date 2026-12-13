# Mission

## Purpose

Give independent insurance agencies their hours back by automating certificate-of-insurance (COI)
request handling, without ever letting software certify something the policy does not support.

## The problem

Agencies spend hours every week answering emails like *"Please send a certificate for Summit
Roofing, with Harbor Property Group as additional insured."* Each one means finding the client,
checking policies, confirming endorsements and limits, building the certificate, and sending it.
The work is repetitive, interrupt-driven, and easy to get subtly wrong.

## What COI Assistant does

Reads the request, checks it against the policies on file, drafts the certificate, and puts it in
front of a CSR for one-click approval.

```
raw email → ingest → extract → match client → validate → draft → CSR approval → PDF
```

## Who it is for

- **Primary user:** the CSR (customer service representative) who handles certificate requests daily.
- **Buyer:** the agency principal or operations manager of an independent agency.

## Principles (the constitution)

These are non-negotiable. They mirror the rules in `CLAUDE.md` and take precedence over
convenience, speed, or feature requests.

1. **Certificates are built from policy data only.** An email can ask for a waiver of
   subrogation; if the policy lacks it, the request is blocked, not certified. Email text never
   flows into certificate content or coverage claims.
2. **A human approves every certificate.** Nothing is sent or finalized automatically. There is
   no code path around `Workflow.approve`.
3. **Never guess a client.** Ambiguous or unknown insured names are routed to a human.
4. **Validation is pure and tested.** `validation.py` has no I/O and no clock, and every rule has
   a test.
5. **Tenants are isolated.** Every query is scoped by `agency_id` through `Repository`.
6. **LLM output is untrusted.** It is schema-validated and can never add coverage to a certificate.
7. **Examples stay synthetic.** No real client names, policy numbers, or emails in the repo.

## Success looks like

- A clean request goes from email received to approved certificate in minutes, not hours.
- CSRs agree with the blockers the system raises (high blocker agreement rate).
- Most requests reach review with no CSR edits.
- Zero certificates issued that overstate coverage.

## Non-goals

Mobile app, multi-language support, workers' comp audit workflows, other insurance lines, and a
generic workflow builder. See [roadmap.md](roadmap.md).

## Related documents

- [tech-stack.md](tech-stack.md)
- [roadmap.md](roadmap.md)
- [../MVP.md](../MVP.md), [../ARCHITECTURE.md](../ARCHITECTURE.md),
  [../RISKS_AND_COMPLIANCE.md](../RISKS_AND_COMPLIANCE.md)
