# Developer Portfolio

I build practical AI assistants, workflow automations, and tools that make small systems easier to operate. I initiated and carried out the work shown here independently. Several of the projects I initiated are now in active production use inside my company. I did not use any company-provided AI tokens or model API credits for the work in this portfolio.

The case studies below describe my contributions and the workflows they supported. Project details are summarized for public sharing. The [internal production projects](#internal-production-projects) section highlights tools used in day-to-day company operations.

## About

I work on the product side of a B2B SaaS company, where I own search advertising, sales-opportunity tooling, and a content-production service line. That job is mostly about finding the gap between what a process is documented to do and what it actually does, then closing it — sometimes with a spec, sometimes with a script.

I build the tools myself rather than filing requests for them. The projects here fall into three groups: internal operators that replace a spreadsheet or a person's memory, AI workflow integrations that make an assistant usable rather than merely installed, and small reliability fixes for jobs that failed quietly. Most started as something I needed on a Tuesday afternoon.

The internal production section is the honest centre of this portfolio. Those tools run in live business workflows, and I have kept the details at the level of the problem and the mechanism rather than the data.

| Project | My contribution | Scope |
| --- | --- | --- |
| [Opportunity Manager](#opportunity-manager) — **flagship** | Built an end-to-end opportunity workflow: detection with evidence, human confirmation, quotation, assignment | In daily production use by sales teams; Tencent collected the case in Sept 2026 for its WeCom AI practice archive |
| [MiniMax integration for a news-monitoring workflow](#minimax-integration-for-a-news-monitoring-workflow) | Maintained a customized TrendRadar setup and tuned its MiniMax integration | Structured analysis of collected news |
| [AI assistant for Bilibili live streams](#ai-assistant-for-bilibili-live-streams) | Extended Ayabot and maintained live-stream assistant deployments | Replies to live chat and streamer-side operations |
| [Local AI assistant and memory workflows](#local-ai-assistant-and-memory-workflows) | Configured Hermes with local inference and tested a memory-write prototype | One working local inference setup and a separate two-machine prototype validation |
| [Multi-machine agent collaboration](#multi-machine-agent-collaboration) | Built a dispatch-and-collect harness that drives three agents on separate machines | In daily use; one session drove 18 rounds, 384 tool calls, 13 decision records |
| [Shared memory layer for a three-node agent fleet](#shared-memory-layer-for-a-three-node-agent-fleet) | Integrated a partitioned memory service across three machines with a retrieval-quality baseline | One shared scope; measured retrieval accuracy 13/20 before and 3/3 after SOP upload |
| [Model allowance routing and billing attribution](#model-allowance-routing-and-billing-attribution) | Built a provider integration that routes calls to a subscription allowance and attributes billing by measurement | Every call verified to bill the intended bucket; weekly upstream protocol review |
| [Domain business-process audit](#domain-business-process-audit) | Reconciled three systems against screen-recorded evidence and produced a prioritised change plan | 63 functional points audited; 12 metric conflicts surfaced; 47 items triaged with owners and a 90-day path |
| [Compact status display](#compact-status-display) | Built a 480 × 480 browser prototype for an embedded display | At-a-glance monitoring and a reference for a future firmware port |
| [Domain portfolio anomaly monitoring](#domain-portfolio-anomaly-monitoring) | Built a detection and reconciliation pipeline over operation logs | In production use by operations and security review |
| [Domain renewal intervention tracker](#domain-renewal-intervention-tracker) | Built a daily collector and state machine for at-risk domain renewals | In production use as a daily follow-up table |
| [Certificate validation reconciliation](#certificate-validation-reconciliation) | Cross-checked thousands of CA validation records against customer records | One-off audit now used as a reusable reconciliation routine |
| [Meeting transcription and minutes pipeline](#meeting-transcription-and-minutes-pipeline) | Built a chunked transcription and minutes-generation pipeline | In daily personal use for work meetings |
| [Credential lifecycle console for a support team](#credential-lifecycle-console-for-a-support-team) | Built a QR-scan driven credential refresh service with verification | In production use by a support team |
| [Ticket triage automation](#ticket-triage-automation) | Built a staged dispatcher with dry-run, gating, and a concurrency lock | In production use for incoming work orders |
| [Expiry and quota digest](#expiry-and-quota-digest) | Built a scheduled digest with silent-on-success behaviour | In production, pushed to a team channel |
| [WeChat mini-program operations](#wechat-mini-program-operations) | Documented HTTPS maintenance and operational handoff for 致善武学 | Day-to-day maintenance for one mini-program deployment |

## MiniMax integration for a news-monitoring workflow

TrendRadar collects news and uses a model to generate structured analysis. I maintained a customized deployment and updated its MiniMax settings after upstream changes. I adjusted the response budget and request timeout so the model had enough room and time to produce the full JSON response. I also reviewed which reasoning settings the integration could pass through.

**Scope.** The changes targeted the analysis stage, where a truncated response can prevent the next step from consuming the result. My contribution was the integration and configuration work on top of TrendRadar.

## AI assistant for Bilibili live streams

I extended an existing Ayabot deployment to support Ollama as a model provider and configured live-chat replies to use the model's final response. I also fixed session restoration across service restarts and updated the bot's template import and export behavior to preserve scheduled messages and custom interactive content. I later documented the deployment and upgrade path for a separate Bilibili live-stream assistant.

**Scope.** The work covered viewer-facing replies and the operator's workflow for preserving settings, restarting the service, and upgrading it.

## Local AI assistant and memory workflows

I configured Hermes to run inference locally through Ollama and documented model selection, resource limits, and tool-use settings. In a separate personal memory project, I worked on a dashboard and validated an automated write prototype on two machines. I kept automatic writes disabled in the live environment while validating the prototype.

**Scope.** Local inference served an existing assistant setup. The memory-write work reached prototype validation on two machines.

## Multi-machine agent collaboration

**Problem.** I run three assistants on three separate machines — a home server, a laptop, and a tablet — and I want one place to hand them work and collect verifiable answers. The obvious approach is a remote tool server, but I checked the assistant's own MCP server mode and found it cannot carry the weight: it is stdio-only, so a client must spawn it as a local subprocess, one server process serves exactly one client, and it deliberately never exposes terminal or file execution because giving an MCP client a shell outside the assistant's approval prompts is a security boundary the upstream treats as non-negotiable. Remote transport existed only as an unmerged proposal. So the coordination layer had to be built outside the assistant.

**What I built.** A dispatch-and-collect harness that talks to the chat platform's open API directly. One script is the only entry point for handing out work — it addresses a named target, sends a task file, and returns a message id. A second script polls the group history and harvests replies by task number. A third maintains a continuous poll that substitutes for the platform's event push, which silently never fired for message events and had to be bypassed with REST polling.

The harder part was the verification design, which came directly out of a failed drill. Three assumptions that looked reasonable turned out to be wrong:

- **"Dispatch succeeded" is not "result received."** The API accepted the message, but the far end could reply with a summary and no payload. My first collector counted that as silence and would have re-dispatched forever. It now distinguishes three states — not received, replied but not pasted, and completed with verifiable data — and only the last is booked.
- **A mention has to be a real mention.** Wrapping the target in an angle-bracket tag in a plain-text message renders as a placeholder and fails the assistant's mention check. The dispatch path uses the platform's rich-post format with an explicit mention node instead.
- **An agent's self-report is not proof.** A reply that quotes a message id can be checked against the actual message id recorded in the log. Where that check passed, the round trip was accepted; where it did not, it was not.

**Production scope.** In daily use. The dispatch entry point, the reply collector, and the polling loop are the stable parts; the verification rules were rewritten once after the drill exposed them.

**What I learned.** The harness is the easy part. The value was in refusing to treat a delivered message as a completed task — an assistant that says "done" without attaching the output is a failure mode that only shows up when you insist on checking.

## Shared memory layer for a three-node agent fleet

**Problem.** Three assistants on three machines should share one memory, otherwise each one relearns what the others already know and the user becomes the only component that remembers anything.

**What I built.** A partitioned memory service shared across all three nodes under a single scope, with the official partition model rather than an invented one. The integration needed three things to actually work: a write path, a filter so scheduled jobs do not pollute the store with their own output, and a knowledge-search tool so an assistant can retrieve what the others wrote.

Getting it reliable was mostly about measuring it. The first retrieval baseline scored **13 out of 20**, and the failures were concentrated in parameterised queries — the assistant could recall a topic but not an answer that needed a specific value substituted. Uploading a procedure document that carried those values moved the same class of query to **3 out of 3**. That is a small number of documents deciding whether the shared memory is worth having.

Two honest limits are worth stating plainly. Indexing is asynchronous, so a write is not immediately retrievable — the correct way to verify a write is to wait for the index queue to drain or read the store directly, not to poll the retrieval API. And because files are continuously appended to, the reindex predicate kept re-queueing them; the queue drained in one to two minutes rather than immediately. I documented that as a dependency rather than a defect.

**Production scope.** All three nodes write to the same scope and can read each other's entries. Verification is done by attributing writes back to the originating machine, so a shared store does not become an unattributable one.

## Model allowance routing and billing attribution

**Problem.** A provider offers a model under a subscription allowance as well as under a metered API key. The two behave identically from the client's side but bill differently, and a mis-routed call is billed at the metered rate while still succeeding — so nothing fails and no alert fires.

**What I built.** An integration that routes calls to the allowance bucket and then **proves** which bucket was charged, rather than inferring it. The attribution has to come from counter deltas measured around a call, because a key prefix turned out to be a clue and not a rule: when the provider changed the prefix format, the prefix-based check would have silently mis-classified traffic.

The upstream integration is also allowed to change, so the protocol is stored as **data** — endpoints, field names, a state machine, poll parameters, and a host allow-list in one configuration file — and the adapter reads it. An upstream change becomes a configuration patch rather than a rewrite, and every patch is applied through an explicit approval step followed by an offline regression suite.

Reviewing upstream releases became a matter of watching a small set of file hashes instead of reading the whole tree. Across several releases, the files that define the sign-in protocol were **byte-for-byte identical**, while most of the diff touched paths our integration never touches. A release that changed 967 files still required no code change here.

**Two failure modes worth recording.** A signed approval window turned out to be served by the provider rather than fixed, and our hardcoded value was wrong by a factor of two; the approval window is now read from the server's own expiry field. And a network failure that returned a plausible-looking error turned out not to have come from the provider at all — a misresolved hostname had routed the request to an unrelated service. The distinguishing signal is whether the response carries a provider-issued request id: with one, the request genuinely reached the provider; without one, it went somewhere else. That single check turned an ambiguous error into a diagnosable one.

**Production scope.** Running as a provider plugin with unit tests and end-to-end billing checks. Every call in the end-to-end suite is verified to have billed the intended bucket, and the metered bucket's delta is asserted to be zero.

## Domain business-process audit

**Problem.** A product was managed across three separate systems, and nobody had an authoritative picture of what the customer actually goes through or where the gaps were. The written process and the shipped process had drifted apart.

**What I built.** An audit that reconstructed both the customer-facing journey and the internal fulfilment side from screen-recorded evidence rather than from documentation, then compared all of it against the three systems. The source material was **657 seconds of screen recording**, read frame by frame to extract 63 functional points with their URLs, actions, and permissions.

The audit deliberately separated three things that are usually conflated: what the process claims, what the systems can actually do, and where a function point sits in the customer lifecycle. That separation is what produced the useful findings:

- Of 63 functional points, 52 exist in at least one system, but only **10 exist in all three** — so no single system is the customer's entry point.
- Across renewal and termination, **12 functional points have no self-service entry at all**, and 52.9% of operational work orders are executed by hand.
- **12 places where two systems report the same metric differently** surfaced only because the audit kept the sources separate instead of merging them early.

The output was a change plan with 47 items sorted into five priority bands, 14 re-classifications, named owners, and a 90-day sequencing. It also cut ten commitments that should not have been made.

A second pass covered the money rather than the workflow, and the interesting part was the **measurement definition**. The obvious field on an order was not transaction value: discounts are applied at both policy and order level, so summing that field understates revenue. The real figure required splitting order structures by type, and the resulting rule was validated against an independent revenue table — a 98.72% agreement rate that became the standing baseline for every later figure.

**Production scope.** Delivered as an auditable report plus a machine-readable inventory. The self-service export that replaced manual data pulls, and the product-id dictionary that made suffix-level analysis possible, both came out of this work and are still in use.

## Compact status display

I built a 480 × 480 browser prototype that combines model quota status, service availability, and desk information. I implemented swipe navigation, automatic page rotation, and separate alert behavior for warnings and full-screen outages. I documented the data format and interaction behavior for a future embedded implementation.

**Scope.** The browser prototype demonstrates the interface and alert states for an embedded display.

## Internal production projects

Several tools I proposed and built independently are now used by colleagues in live business workflows. The first entry is the one I consider my strongest work and is written at greater length; the rest follow a shorter problem / what I built / where it runs structure. Company names, internal system names, links, and business data are intentionally omitted throughout.

## Opportunity Manager

This is the project I would point to first.

### The problem

Sales opportunities in my company did not arrive from a CRM. They arrived as a slow trickle of signals scattered across an advertising platform, a customer database, and the judgement of whoever happened to be looking that week. A lead could sit untouched for days not because anyone decided to ignore it, but because nobody had been assigned to notice it. The bottleneck was not sales capacity — it was that discovery was a manual act performed by busy people between other tasks.

The obvious fix is "automate lead discovery", and that fix fails for a predictable reason: a system that silently generates opportunities produces garbage, sales staff learn to distrust it within a week, and the tool becomes another dashboard nobody opens. The hard part was never detection. It was designing the trust boundary.

### What I built

A service that takes an opportunity from discovery through staff confirmation to quotation and assignment, deployed as a container on a small VPS and backed by a single-file database. The architecture is deliberately boring — one FastAPI application, one SQLite file, no queue, no message bus — because the system has to be operable by one person who is not a full-time engineer.

The design decision that made it work is that **the system proposes and a human disposes**. Detection surfaces a candidate with the evidence that produced it, then stops. Nothing is quoted, nothing is assigned, and nothing reaches a customer until a team member confirms the candidate is real. That confirmation step is not a formality — it is the product. It converts a machine guess into a human commitment, which is the only thing sales staff will act on.

Once confirmed, the opportunity moves into quotation and then to assignment for follow-up, so the workflow covers the whole handoff rather than stopping at "here is a lead".

Two engineering details mattered more than they look:

**Access without an integration contract.** One of the data sources offers no API for this use case. Rather than asking for a partnership that would take quarters, I built a credential refresh path that keeps an authenticated session alive and lets the service read what it is already entitled to see. I kept that credential handling isolated in one place, so it can be replaced the day a real API exists.

**Deploying where the deployment actually works.** The VPS cannot reach a public container registry. So the deploy path copies application code into the running container and restarts the process, with the previous release kept on disk. It is less elegant than a rebuild and it is the correct engineering choice for that constraint.

### Why I am proud of it

It runs. Colleagues use it in the live sales workflow every day, and the confirmation-to-quotation handoff that used to exist as a series of conversations now has a place to happen.

In September 2026 a Tencent team contacted me directly to collect information on this project, and the case was accepted into its reference archive of WeCom (Enterprise WeChat) deployments that combine AI capability with a concrete business requirement — filed as a documented practice rather than a product case study, because what it records is how the requirement was found and solved, not what was sold.

And it is the project where I learned the thing I now believe most strongly about internal tools: the model is the easy part, the workflow is the product, and the trust boundary between them is what decides whether anyone uses it.

## Domain portfolio anomaly monitoring

**Problem.** A large domain portfolio is operated on by many staff accounts. Risky patterns — one network address operating on an unusual number of customer accounts in a single day, operations spanning multiple branch regions within minutes, or a burst of DNS changes on one domain — were only noticed after customers complained.

**What I built.** A reconciliation pipeline that ingests the operation log, resolves each source address to its real administrative region through an authoritative lookup rather than defaulting to a coarse geolocation database, and then scores every day's activity under two independent rules: cross-region operations within a short window, and more than a small number of distinct customer accounts from one address. Both rules feed one risk score so a case that trips both is ranked above a case that trips one. Output is a workbook with per-address and per-day-group sheets plus a written rule explanation, so a reviewer can check any flagged row back to the raw record.

**Production scope.** Used by the operations and security review process to triage suspicious activity. The region-correction step alone fixed several hundred mis-attributed rows in the first run, which changed which cases ranked highest.

## Domain renewal intervention tracker

**Problem.** Renewals that need manual intervention were tracked in a spreadsheet that drifted out of date. Nothing told anyone whether a case had been open for three days or thirty, so aging cases silently fell off the list.

**What I built.** A daily collector that pulls the pending-intervention set, classifies each row, and runs it through a ten-day state machine so every case has an explicit stage and an owner-visible age. The output is a table built for daily stand-up use rather than for archival.

**Production scope.** Runs daily and is the working follow-up table for renewal interventions.

## Certificate validation reconciliation

**Problem.** A certificate authority's validation records and the company's own customer records had never been reconciled. Nobody could say how many validation attempts mapped to no customer, or how many customers had multiple records for the same domain within seconds of each other.

**What I built.** A cross-check over roughly 1,400 records and 680 distinct source addresses. It matches on customer identifier rather than on the staff-facing member code, because the two disagreed on a few dozen rows, and falls back to order-side data when a customer profile is missing. It separates three causes of mismatch: a channel that never configured validation records, duplicate counting of the same domain within one second, and a genuine mismatch between the platform-level operation log and the authority's record.

**Production scope.** Delivered as an audited workbook, and the reconciliation routine is reused when the same question comes up again.

## Meeting transcription and minutes pipeline

**Problem.** Work meetings produce long recordings. Manual note-taking loses decisions and action items, and generic transcription loses who said what when several people talk over each other.

**What I built.** A pipeline that uploads audio in parts, polls a speech-to-text service, verifies that the returned duration matches the source file so a truncated capture is caught rather than silently accepted, merges adjacent segments from the same speaker, then measures the speaker distribution before writing anything. When speaker separation has clearly failed, the minutes are written by role instead of pretending the diarisation is trustworthy. Output is one Markdown document with a conclusions section, an action list, a discussion section, and the full transcript preserved verbatim, since the transcript is the only unreproducible artefact.

**Production scope.** In daily personal use for work meetings; the verification steps exist because early runs accepted audio that had been cut short.

## Credential lifecycle console for a support team

**Problem.** A support workflow depended on a credential that expired silently, and refreshing it required a person to walk through a QR-code login at unpredictable times. When it lapsed, downstream work stopped with no clear signal.

**What I built.** A small service that exposes credential age and validity, generates the refresh QR code on demand, and confirms the refresh through both the service log and the downstream API rather than trusting a single success message. Deployment and troubleshooting notes are kept alongside the code.

**Production scope.** Used by a support team as the routine path for keeping that credential alive.

## Ticket triage automation

**Problem.** Incoming work orders were routed by hand from a shared queue. The routing rules lived in one person's head, and any attempt to automate it risked acting on the wrong ticket with no way to undo.

**What I built.** A dispatcher with three deliberate safety properties: a dry-run mode that prints what it would do without doing it, stage gating so routing can be released one stage at a time, and a concurrency lock so two runs cannot act on the same ticket. Every run leaves a process log for audit.

**Production scope.** In production for incoming work orders, released stage by stage.

## Expiry and quota digest

**Problem.** Two classes of silent failure: an account balance that runs down to zero mid-month, and a service quota that expires while everyone assumes it is still valid.

**What I built.** A scheduled check that queries the balance and quota endpoints and pushes a digest to a team channel. It stays silent when everything is healthy, so a message in the channel always means something needs a human.

**Production scope.** Runs on a weekday schedule and is the standing signal for both conditions.

## WeChat mini-program operations

For the WeChat mini-program **致善武学**, I prepared a maintenance handoff covering HTTPS certificate renewal, routine checks, and recovery from certificate alerts. The guide captures the steps an operator needs to verify the service and handle common maintenance events.

**Scope.** The documentation supports handoff and upkeep for a mini-program deployment.
