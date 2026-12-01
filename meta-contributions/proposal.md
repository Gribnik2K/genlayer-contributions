# Meta Contribution: New Validator Contribution Types and Program Improvements

**Category:** Meta Contributions (Validator)
**Date:** 2026-12-01

## Summary

- **Part A** proposes three new validator contribution types that no current type covers: incident postmortems, release canary reports, and an automatic reward for LLM model diversity.
- **Part B** proposes seven changes to how the program runs. Each one starts from how the portal works today, according to its public API and docs.

Everything here was checked against the contribution types listed in the public API on 2026-12-01. Ideas that turned out to duplicate an existing type were dropped or turned into description fixes (see "Considered and dropped" and B1).

---

## Part A. New validator contribution types

Each type was checked against the 22 submittable validator types, the non-submittable Node Upgrade, Uptime and Geographic Distribution types, and the Builder types. The "Not covered by" line under each type marks the boundary with the nearest existing types.

### A1. Incident Postmortems

- **What:** A public write-up of a real incident on the contributor's own validator, such as downtime, missed duties, a desync, an LLM provider outage, or a near-slashing event. It covers the timeline, root cause, fix and prevention.
- **Evidence:** The postmortem URL, the validator address, and linked logs or dashboard snapshots for the incident window.
- **Suggested points:** 1-10, by depth and by how reusable the lessons are for other operators.
- **Not covered by:**
  - Bug Report, which is for software defects. Most incidents come from configuration, hosting or provider problems. If a postmortem uncovers a software bug, that bug is still filed as a Bug Report.
  - Documentation, which improves the official docs. A postmortem records one real incident, and its lessons can feed the docs later.
- **Why:** Operators already learn these lessons, but the lessons stay in private chats. Publishing them lowers the incident rate across the validator set.

### A2. Release Canary Reports

- **What:** Running a new node release within 48 hours of publication and filing a structured report. The report covers the upgrade steps followed, time taken, resource use before and after, regressions, and compatibility notes. Any regression it finds is also filed as a Bug Report.
- **Evidence:** A report URL or GitHub issue, the validator address, the node version, and the upgrade time.
- **Suggested points:** 1-5 per release. The first three complete reports for each release get the top of the range.
- **Not covered by:**
  - Node Upgrade, which is not submittable and rewards the upgrade itself. A2 rewards an early written report that the rest of the validator set can act on.
  - Replicate Labs Testnet tests, which reruns the Labs test suites instead of reporting on a node upgrade.
- **Why:** Problems in a release surface before every validator has upgraded.

### A3. Model Diversity (automatic)

- **What:** Points for validators whose LLM provider and model are used by few others in the active set. Like Uptime and Geographic Distribution, it is not submittable. Points are awarded from network data.
- **Requirements:** Nodes need to report their configured provider and model in telemetry. Only models that meet a quality bar should count, for example models that do well in Benchmarks results, so that nobody switches to a weak model just for points.
- **Suggested points:** 1-10, scaled by how rare the model is in the active set, on the same schedule as Geographic Distribution.
- **Not covered by:** Geographic Distribution, which rewards diversity of location only.
- **Why:** GenLayer consensus is stronger when validators run different models. If most of the set runs the same model, one model's outage or bias affects most votes at once.

### Considered and dropped

- **Validator ops automation and monitoring:** These are covered by Tooling for running a Validator, Validator failover and Network Dashboard. The Foundation's own dashboards and alert rules in `genlayer-foundation/monitoring` cover them too.
- **LLM model and provider comparisons:** These fit Benchmarks. B1 proposes widening that type's description instead of adding a new type.
- **Security hardening guides and disclosures:** These are covered by Research & Analysis, Adversarial Testing and Bug Report.

---

## Part B. Program improvements

### Basis

On 2026-12-01 the public API listed 22 submittable validator types. Their effective maximum (max points × current multiplier) ranges from 100 to 2,000 points, but submissions do not follow it.

- Research & Analysis can pay up to 2,000 and has 1 submission.
- 3rd party integrations, Gas Fees Simulator Tests and Grayboxing can pay up to 1,000 each and have 0, 1 and 1 submissions.
- Blog Post and Community outreach can pay up to 200 each and have 36 and 23 submissions.

Effort seems to follow familiar work and predictable criteria more than reward. The changes below are aimed at that.

### B1. Clean up type descriptions and overlaps

- **Today:** Some types are barely described or hard to tell apart.
  - The validator Bug Report type has an empty description. Blog Post says only "Points assigned based on novelty, complexity and impact."
  - Technical blog posts fit both Blog Post and Educational Content.
  - Documentation work fits both Documentation and Resource Creation.
  - Attack-vector work fits both Research & Analysis and Adversarial Testing.
  - Monitoring work fits Network Dashboard, Explorer and Tooling for running a Validator.
  - Research & Analysis, Documentation and Educational Content exist in both the Validator and Builder categories with different point ranges, and nothing says which one a piece of work belongs in.
- **Proposal:**
  - Give every submittable type a description that says what it covers and what belongs elsewhere.
  - When a type exists in both categories, state which category a piece of work goes in.
  - Widen the Benchmarks description to cover LLM model and provider comparisons: latency, cost, error rates, and how often models agree.
- **Benefit:** Contributors pick the right type the first time. "Doesn't match contribution type", one of the common rejection reasons in the docs, comes up less often.

### B2. Scoring rubric for each type

- **Today:** The docs give stewards one generic rule for every type. Stewards weigh scope, quality, impact, completeness and effort. They award the minimum for meeting the basic requirements, the midpoint for good work and the maximum for exceptional work.
- **Proposal:** For each submittable type, publish 3-4 criteria with point bands, plus one or two annotated accepted submissions that show why they scored where they did.
- **Benefit:** Contributors can judge whether a type is worth the effort before starting, fewer submissions get rejected, and scores stay consistent across stewards.

### B3. Tie the multiplier to a verifiable date

- **Today:** According to the docs, the contributor picks the contribution date in the submission form, and that date decides which multiplier applies. Nothing in the docs limits how far back the date can go. If a type's multiplier was higher in an earlier period, a backdated submission earns more points unless a steward catches it.
- **Proposal:**
  - Take the date from the evidence where it can be read automatically, such as commit, release or publication timestamps.
  - Otherwise, limit how far back the date can go, for example to 30 days before submission.
  - Flag any submission whose claimed date falls in a different multiplier period from the day it was submitted.
- **Benefit:** This closes a cheap way to game multipliers and removes one manual check from steward review.

### B4. Effective maximum on each type card, and a published multiplier rule

- **Today:** Multipliers are set per type, and the docs say they "can change over time". No rule for when or why they change is published. Point ranges differ too: Gas Fees Simulator Tests is 1-2 points at ×500, and Research & Analysis is 1-20 at ×100. The multiplier alone says little about what a type is worth.
- **Proposal:**
  - Show each type's effective maximum on its card.
  - Publish the rule for changing multipliers and announce changes in advance. For example, a type's multiplier could step up while it has few accepted submissions in the last 30 days and step down when it is saturated. It would be recalculated weekly within 0.5×-2× of its base.
- **Benefit:** Contributors can compare types at a glance and plan their work, and incentives balance themselves with less manual tuning.

### B5. Duplicate check at submission time

- **Today:** "Plagiarism or duplicate" is one of the common rejection reasons. The docs only advise contributors to check their own submissions first, so duplicates reach stewards and are caught during review.
- **Proposal:** When someone submits, compare the evidence URLs and text with earlier submissions of the same type. If there is a close match, show it and require a "what is new" field. When a steward rejects a submission as a duplicate, link to the original.
- **Benefit:** Steward time goes to original work, and the first contributor keeps the credit.

### B6. Optional intent-to-work board

- **Today:** Missions let the Foundation spotlight a type for a limited time, but contributors have no way to signal what they are working on. Effort piles up in popular types. Empty types stay empty because nobody can tell whether someone else has already started.
- **Proposal:** Let contributors post an optional intent for a type: a one-line title that expires after 14 days unless a submission follows. An intent gives no exclusivity and no points. Show the number of active intents next to the submission count.
- **Benefit:** Less duplicated work, less wasted review time, and gaps that everyone can see.

### B7. Public read-only portal

- **Today:** `/validators/contributions` silently redirects logged-out visitors to the home page. The public API shows each type's settings and submission count, but highlights, top contributors and statistics need a login.
- **Proposal:** Show logged-out visitors a read-only list of types that can be sorted by effective maximum, submission count and acceptance rate. For each type, show the median points awarded, the date of the last accepted submission, and accepted examples where the contributor agrees.
- **Benefit:** Newcomers can size up the program before connecting a wallet, and visible gaps draw contributors to empty types.

### Suggested rollout

- **Quick wins:** B1, B2, B3 and B7.
- **Medium effort:** B5 and B6.
- **Needs data and a policy decision:** the multiplier rule in B4 (showing the effective maximum can ship right away), and A3, which also needs node telemetry.
