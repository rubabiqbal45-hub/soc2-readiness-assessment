# SOC 2 Readiness Assessment

A SOC 2 readiness assessment of a fictional 50-person B2B SaaS company ("Brightloop" — same company as the Policy Pack, Risk Register, ISO 27001 Gap Assessment, Vendor Risk Assessment, and Business Impact Analysis), scoped to Security, Availability, and Confidentiality, rated Ready / Partially Ready / Not Ready, with a staged path to an actual SOC 2 Type I and Type II report.

This is the 14th project in my security portfolio, extending the GRC series to cover SOC 2 — the single most commonly requested compliance framework in B2B SaaS GRC job postings.

## Why this project matters

SOC 2 is what most mid-market and enterprise B2B buyers actually ask for before signing a contract. A readiness assessment is the standard first step before engaging a CPA firm for a real audit — it answers "would we pass right now?" honestly, before paying for an audit that might fail.

## Scope decision

Rather than assessing all 5 Trust Services Criteria by default, this project makes a deliberate scoping call: **Security (mandatory) + Availability + Confidentiality** are in scope; **Processing Integrity** and **Privacy** are explicitly excluded, with reasoning, since Brightloop doesn't perform complex transaction processing or handle sensitive personal data at a scale that would justify them.

## Readiness summary (full detail and reasoning in [`REPORT.md`](REPORT.md))

| Status | Count |
|---|---|
| ✅ Ready | 2 of 11 |
| ⚠️ Partially Ready | 6 of 11 |
| ❌ Not Ready | 3 of 11 |

**The pattern:** this assessment overlaps heavily with the earlier ISO 27001 Gap Assessment (monitoring, change management, and vendor risk show up as gaps in both) — which is realistic, not a coincidence, since the two frameworks cover substantially the same ground. The genuinely new gaps SOC 2 surfaces are around **Availability** (no uptime SLA or tested disaster recovery) and ongoing **vulnerability/patch management**, which SOC 2's Common Criteria weigh more heavily than ISO 27001 does.

## Path to an actual report

1. Close the "Not Ready" gaps (log alerting, patch management, uptime SLA/DR testing)
2. Formalize "Partially Ready" controls into documented, evidenced, recurring processes
3. Engage a CPA firm for a **Type I** report (controls designed correctly at a point in time)
4. Operate controls for 6–12 months, then pursue a **Type II** report (controls proven to operate effectively over time) — what most enterprise buyers actually require

## Skills demonstrated

- Making a deliberate, justified scope decision instead of defaulting to "assess everything"
- Understanding and explaining the real difference between SOC 2 Type I and Type II
- Recognizing framework overlap between SOC 2 and ISO 27001 — real GRC work, since companies routinely need to satisfy multiple compliance obligations without duplicating effort
- Honest readiness rating that separates "exists on paper" from "has evidence an auditor could sample"

## Running it yourself

Pick 10–12 SOC 2 Common Criteria areas (CC1–CC9) plus any additional Trust Services Criteria relevant to your company's service (Availability, Confidentiality, Processing Integrity, Privacy), and for each: does the control exist, is it consistently evidenced, and would it survive an auditor sampling it? Rate readiness honestly, then sequence a path from "not ready" to an actual Type I and eventually Type II report.
