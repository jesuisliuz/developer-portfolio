# Case studies

Each case study is a self-contained write-up. Start with the one you care about, or read the [index](../README.md) for the full list.

Most of the production work here is built on **WeCom (Enterprise WeChat)** — the collaboration suite my company runs on for documents, spreadsheets, messaging, meetings, and approvals.

| Case study | What it demonstrates | Scope |
| --- | --- | --- |
| [Opportunity Manager](opportunity-manager.md) | Designing a trust boundary between a model and a human in a live sales workflow | **Flagship** — in daily production use; collected by Tencent for its WeCom AI practice archive, Sept 2026 |
| [Multi-machine agent collaboration](multi-agent-collaboration.md) | Driving assistants across separate machines, and verifying their output instead of trusting it | In daily use |
| [Shared memory layer for a three-node agent fleet](shared-memory-layer.md) | Making a shared memory service worth having — measured, not assumed | One shared scope across three nodes |
| [Model allowance routing and billing attribution](model-allowance-routing.md) | Routing calls to the right billing bucket and proving it by measurement | Running as a provider plugin |
| [Domain business-process audit](domain-process-audit.md) | Auditing a product's real journey from evidence rather than documentation | 63 functional points, 47-item plan |

---

## How these are written

Every entry keeps the same discipline:

- **The problem first**, in terms of what actually broke or was missing — not what technology was available.
- **What I built**, including the parts that are deliberately boring. The architecture choices that make a tool operable by one person matter more than the impressive ones.
- **The limits stated plainly.** Where something is asynchronous, flaky, or not yet proven, the write-up says so. Several entries here exist because the honest version is more useful than the impressive version.
- **No business data, company names, or internal system names.** The level of detail is the problem and the mechanism, never the data.
