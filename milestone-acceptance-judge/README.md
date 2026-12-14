# Milestone Acceptance Judge

Consensus-judged acceptance for freelance and grant milestones.

## Problem

Milestones are usually accepted or rejected by one interested party
reading a deliverable link. The payer can move the goalposts after
delivery; the worker can claim a half-finished page meets the brief.
There is no neutral record tying the *agreed criteria* to the *actual
delivered content*.

## What it does

1. A client registers a milestone — title plus explicit acceptance
   criteria — frozen on-chain at creation time.
2. Anyone (typically the worker) submits a deliverable URL. Validators
   independently fetch the live deliverable, and an LLM judges under
   GenLayer consensus whether the fetched content meets the frozen
   criteria: `PASS`, `FAIL`, or `INSUFFICIENT` (unreachable / too thin
   to judge).
3. Verdict, reasoning, deliverable URL, and submission count are stored
   on-chain. Escrows, grant programs, or marketplaces can read the
   verdict as a neutral acceptance signal before releasing payment;
   neither side can quietly rewrite criteria or verdicts.

Deliverable content is fenced as untrusted data in the prompt
(prompt-injection resistant, including "this passes" claims inside the
deliverable). Validators must agree on the verdict label. The contract
records acceptance; it deliberately does not custody funds, so it can
be composed with any escrow.

## Usage

- `create_milestone(title, criteria)` — write; returns milestone JSON
  with its id. Write criteria checkable from the deliverable content,
  e.g. "page lists three pricing tiers and a contact email".
- `submit_delivery(milestone_id, deliverable_url, notes)` — write;
  judged milestone JSON. Re-submission is allowed; every attempt is
  counted and the latest verdict kept.
- `get_milestone(milestone_id)`, `latest()`, `count()` — views.

## Deployment

- Network: GenLayer Studio Next (chain ID 61997)
- Address: `0xb532d526fFbceB6a17Bf7bdEeF66126E7AE3515f`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0xb532d526fFbceB6a17Bf7bdEeF66126E7AE3515f
- Deploy tx: `0x1fe3fdff92863771f8965e50a423f72b9addb550350791829195a74d29a1c06f`
- Verified end to end: milestone #1 judged `FAIL` (deliverable missed
  heading/link criteria, tx
  `0xc9b0859cab1e35d3c864881b58849fb8679a4e7c6686c39d55905a1b2e67c958`),
  milestone #2 judged `PASS` (tx
  `0x9d4ddb50d697c0bc33c7651eb87ce24b10fd4882bda865ca6fc6fbb20a9a9e2e`).

## Limits

The judge sees only fetched deliverable content (truncated), so
criteria must be content-checkable. JavaScript-only deliverables may
return `INSUFFICIENT` rather than a false pass — by design.
