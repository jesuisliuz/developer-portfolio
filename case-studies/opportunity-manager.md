# Opportunity Manager

> An end-to-end sales opportunity workflow where the system proposes and a human disposes.
> **Scope:** in daily production use by sales teams. Tencent collected the case in Sept 2026 for its WeCom AI practice archive.

This is the project I would point to first.

It also runs on the platform my company works in — WeCom (Enterprise WeChat). The opportunity is detected, confirmed by a staff member, and handed off for quotation and follow-up inside that workflow, which is why it counts as a WeCom deployment rather than a standalone dashboard.

---

## The problem

Sales opportunities in my company did not arrive from a CRM. They arrived as a slow trickle of signals scattered across an advertising platform, a customer database, and the judgement of whoever happened to be looking that week. A lead could sit untouched for days not because anyone decided to ignore it, but because nobody had been assigned to notice it.

The bottleneck was not sales capacity — it was that discovery was a manual act performed by busy people between other tasks.

The obvious fix is "automate lead discovery", and that fix fails for a predictable reason: a system that silently generates opportunities produces garbage, sales staff learn to distrust it within a week, and the tool becomes another dashboard nobody opens.

**The hard part was never detection. It was designing the trust boundary.**

## What I built

A service that takes an opportunity from discovery through staff confirmation to quotation and assignment, deployed as a container on a small VPS and backed by a single-file database.

The architecture is deliberately boring — one FastAPI application, one SQLite file, no queue, no message bus — because the system has to be operable by one person who is not a full-time engineer.

The design decision that made it work is that **the system proposes and a human disposes**. Detection surfaces a candidate with the evidence that produced it, then stops. Nothing is quoted, nothing is assigned, and nothing reaches a customer until a team member confirms the candidate is real.

That confirmation step is not a formality — it is the product. It converts a machine guess into a human commitment, which is the only thing sales staff will act on.

Once confirmed, the opportunity moves into quotation and then to assignment for follow-up, so the workflow covers the whole handoff rather than stopping at "here is a lead".

### Two engineering details that mattered more than they look

**Access without an integration contract.** One of the data sources offers no API for this use case. Rather than asking for a partnership that would take quarters, I built a credential refresh path that keeps an authenticated session alive and lets the service read what it is already entitled to see. I kept that credential handling isolated in one place, so it can be replaced the day a real API exists.

**Deploying where the deployment actually works.** The VPS cannot reach a public container registry. So the deploy path copies application code into the running container and restarts the process, with the previous release kept on disk. It is less elegant than a rebuild and it is the correct engineering choice for that constraint.

## Why I am proud of it

It runs. Colleagues use it in the live sales workflow every day, and the confirmation-to-quotation handoff that used to exist as a series of conversations now has a place to happen.

In September 2026 a Tencent team contacted me directly to collect information on this project, and the case was accepted into its reference archive of WeCom (Enterprise WeChat) deployments that combine AI capability with a concrete business requirement — filed as a documented practice rather than a product case study, because what it records is how the requirement was found and solved, not what was sold.

And it is the project where I learned the thing I now believe most strongly about internal tools: **the model is the easy part, the workflow is the product, and the trust boundary between them is what decides whether anyone uses it.**

---

Back to [the portfolio index](../README.md).
