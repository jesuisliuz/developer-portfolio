# Domain business-process audit

> Reconstructing a product's real customer journey from screen-recorded evidence, then producing a prioritised change plan with owners and a 90-day path.
> **Scope:** 63 functional points audited across three systems. 12 metric conflicts surfaced. 47 items triaged.

---

## The problem

A product was managed across three separate systems, and nobody had an authoritative picture of what the customer actually goes through or where the gaps were.

The written process and the shipped process had drifted apart, and both were incomplete: the documentation described intent, the systems recorded only what each system happened to know.

## What I built

An audit that reconstructed both the customer-facing journey and the internal fulfilment side **from screen-recorded evidence rather than from documentation**, then compared all of it against the three systems.

The source material was **657 seconds of screen recording**, read frame by frame to extract 63 functional points with their URLs, actions, and permissions.

### Separating three things that are usually conflated

The audit deliberately kept apart what the process *claims*, what the systems *can actually do*, and where a function point sits in the customer lifecycle. That separation is what produced the useful findings:

- Of 63 functional points, **52 exist in at least one system, but only 10 exist in all three** — so no single system is the customer's entry point.
- Across renewal and termination, **12 functional points have no self-service entry at all**, and **52.9% of operational work orders are executed by hand**.
- **12 places where two systems report the same metric differently** surfaced only because the sources were kept separate instead of merged early.

### The output

A change plan with 47 items sorted into five priority bands, 14 re-classifications, named owners, and a 90-day sequencing. It also cut ten commitments that should not have been made.

## A second pass: the money rather than the workflow

The interesting part of this pass was the **measurement definition**.

The obvious field on an order was not transaction value: discounts are applied at both policy and order level, so summing that field understates revenue. The real figure required splitting order structures by type, and the resulting rule was validated against an independent revenue table — a **98.72% agreement rate** that became the standing baseline for every later figure.

## Production scope

Delivered as an auditable report plus a machine-readable inventory. The self-service export that replaced manual data pulls, and the product-id dictionary that made suffix-level analysis possible, both came out of this work and are still in use.

---

Back to [the portfolio index](../README.md).
