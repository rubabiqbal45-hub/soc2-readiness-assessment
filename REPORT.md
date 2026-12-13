# SOC 2 Readiness Assessment — Brightloop (Fictional SaaS Company)

**Company:** Brightloop — 50-person B2B SaaS startup. Assets: customer database (business contact info + usage data only), AWS infrastructure, employee laptops, GitHub repositories, Google Workspace, Slack.
**Date:** 2026-12-13
**Standard referenced:** AICPA SOC 2, 2017 Trust Services Criteria (as revised) — readiness assessment only, not a CPA-conducted audit, and not an actual SOC 2 report

## 1. Purpose

Most B2B SaaS buyers — especially at mid-market and enterprise accounts — ask for a SOC 2 report before they'll sign a contract, because it's the standard third-party assurance that a vendor's security controls are real, not just claimed. A **readiness assessment** is the step every company does before engaging an actual CPA firm for a SOC 2 audit: walk through the Trust Services Criteria in scope, honestly rate where the company stands today, and fix what's missing before paying for (and risking failing) a real audit.

This project reuses the same Brightloop company and policy context as the rest of this GRC series — the Security Policy Pack, Risk Register, and ISO 27001 Gap Assessment all feed directly into this assessment, since SOC 2 and ISO 27001 cover substantially overlapping ground.

## 2. Key concepts used throughout

- **Trust Services Criteria (TSC)** — the 5 categories a SOC 2 report can cover: **Security** (mandatory — called the "Common Criteria"), **Availability**, **Processing Integrity**, **Confidentiality**, and **Privacy**. A company chooses which categories apply to its own service.
- **Type I vs. Type II report** — a **Type I** report assesses whether controls are suitably *designed* at a single point in time. A **Type II** report assesses whether those controls actually *operated effectively* over an observation period (typically 6–12 months). Type II is what most enterprise buyers actually want to see, but a company must pass Type I readiness first.
- **Common Criteria (CC1–CC9)** — the 9 required control categories under the Security criterion: Control Environment, Communication & Information, Risk Assessment, Monitoring Activities, Control Activities, Logical & Physical Access Controls, System Operations, Change Management, and Risk Mitigation.
- **Scope determination** — deciding which Trust Services Criteria beyond Security actually apply to a given company's service, rather than defaulting to "all five."
- **Readiness status** — rated per control area as:
  - **Ready** — control is designed and operating; would likely pass audit evidence review
  - **Partially Ready** — control exists but has a gap (inconsistent, undocumented, or unenforced) that would likely be flagged
  - **Not Ready** — control does not exist yet; would fail audit review entirely

## 3. Scope determination: which Trust Services Criteria apply

| Criterion | In Scope? | Reasoning |
|---|---|---|
| **Security** (Common Criteria) | **Yes — mandatory** | Required for every SOC 2 report regardless of service type |
| **Availability** | **Yes** | Brightloop is a SaaS product; customers depend on uptime as part of the core service |
| **Confidentiality** | **Yes** | Customer database holds business contact info and usage data under contractual confidentiality terms with B2B clients |
| **Processing Integrity** | **No** | Brightloop does not perform complex transaction processing, calculations, or data transformation that customers rely on for accuracy (e.g. billing engines, financial calculations) |
| **Privacy** | **No** | Customer data is limited to business contact info and usage data — no sensitive personal information (health, financial, biometric) is collected or processed at a scale that would justify this criterion |

**Scope decided:** Security + Availability + Confidentiality — a realistic, right-sized scope for an early-stage B2B SaaS company, not a maximalist "cover everything" approach that would slow down and inflate the cost of an eventual real audit.

## 4. Readiness assessment

| # | Criterion | Control Area | Current State | Readiness | Remediation Action |
|---|---|---|---|---|---|
| 1 | Security (CC1) | Control Environment | Security policies exist (Policy Pack) and define roles, but no formal security training or onboarding attestation process exists | **Partially Ready** | Require signed policy acknowledgment at onboarding; log attestations as audit evidence |
| 2 | Security (CC2) | Communication & Information | Policies are written and stored, but not centrally communicated or versioned in a way an auditor can verify staff actually received updates | **Partially Ready** | Move policies into a system that logs distribution/acknowledgment (not just a shared drive) |
| 3 | Security (CC3) | Risk Assessment | Risk Register exists and scores 8 risks by inherent/residual risk | **Ready** | Maintain; review and re-score quarterly to keep evidence current |
| 4 | Security (CC4) | Monitoring Activities | AWS CloudTrail logging enabled, but not actively reviewed or alerted on (same gap identified in ISO 27001 assessment) | **Not Ready** | Implement automated alerting and a defined log review cadence; this is a near-universal audit failure point if left as-is |
| 5 | Security (CC5) | Control Activities | Access Control and Password Policies define required controls | **Ready** | Maintain; confirm technical enforcement matches policy, not just the written rule |
| 6 | Security (CC6) | Logical & Physical Access Controls | MFA required by policy; least-privilege RBAC defined; access reviews not yet evidenced as actually performed on a cadence | **Partially Ready** | Run and document quarterly access reviews with sign-off — an auditor will sample these directly |
| 7 | Security (CC7) | System Operations | No formal vulnerability management or patch management process exists | **Not Ready** | Stand up a documented patch/vulnerability management process with defined SLAs by severity |
| 8 | Security (CC8) | Change Management | Code changes go through GitHub pull requests, but no formal review/approval process exists for production infrastructure changes | **Partially Ready** | Formalize a lightweight infrastructure change approval process (same gap as ISO 27001 #12) |
| 9 | Security (CC9) | Risk Mitigation (Vendor Risk) | Vendor Risk Assessment project scored 6 SaaS vendors, but this isn't yet a recurring, documented process for new vendor onboarding | **Partially Ready** | Formalize vendor risk review as a required step before adopting any new SaaS tool, with records retained |
| 10 | Availability (A1) | System Availability | AWS infrastructure has automated backups; no documented uptime SLA, incident communication plan, or tested disaster recovery process | **Not Ready** | Define an uptime SLA, build a customer-facing incident communication plan, and test recovery against the RTOs set in the Business Impact Analysis |
| 11 | Confidentiality (C1) | Confidential Information Handling | Data Classification Policy defines a 4-tier system; access to customer data is restricted by RBAC | **Partially Ready** | Add a data retention/disposal schedule for confidential data and evidence that it's actually followed — commonly requested audit evidence that's easy to overlook |

## 5. Readiness summary

- **Ready:** 2 of 11 (18%)
- **Partially Ready:** 6 of 11 (55%)
- **Not Ready:** 3 of 11 (27%)

**The pattern — and why it's not a coincidence:** this readiness assessment overlaps heavily with the ISO 27001 Gap Assessment's findings (monitoring/alerting, change management, vendor risk all show up as gaps in both). That's expected and realistic — SOC 2's Common Criteria and ISO 27001's Annex A controls cover much of the same ground, which is exactly why real companies often pursue both frameworks together rather than treating them as unrelated projects. The genuinely new gaps SOC 2 surfaces that ISO 27001 didn't emphasize as heavily are **Availability** (no uptime SLA or tested DR) and **vulnerability/patch management** (CC7) — SOC 2's Common Criteria are more explicit about ongoing operational hygiene than ISO 27001's control-design focus.

## 6. Path to an actual SOC 2 report

1. **Close the "Not Ready" gaps first** (log alerting, patch management, uptime SLA/DR testing) — these would be immediate audit failures.
2. **Formalize the "Partially Ready" items** into documented, evidenced, recurring processes — a SOC 2 auditor samples evidence over time, so a control that exists but isn't consistently evidenced will still fail.
3. **Engage a CPA firm for a Type I report** once the above is closed — this confirms controls are designed correctly at a point in time.
4. **Operate the controls for 6–12 months**, then pursue a **Type II report** — this is what most enterprise buyers actually require, since it proves the controls worked over time, not just on paper.

## 7. What this demonstrates

- Making a deliberate, justified **scope decision** (which Trust Services Criteria apply) rather than defaulting to covering everything
- Understanding the real difference between SOC 2 Type I and Type II, and sequencing a realistic path between them
- Recognizing and explaining **framework overlap** between SOC 2 and ISO 27001 — a skill real GRC analysts use constantly when a company needs to satisfy multiple compliance obligations without duplicating work
- Honest readiness rating that distinguishes a control that exists on paper from one with evidence an auditor could actually sample
