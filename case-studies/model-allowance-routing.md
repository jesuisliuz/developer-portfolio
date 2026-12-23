# Model allowance routing and billing attribution

> A provider integration that routes calls to a subscription allowance and **proves** which bucket was charged, by measurement rather than inference.
> **Scope:** running as a provider plugin. Every call in the end-to-end suite is verified to have billed the intended bucket.

---

## The problem

A provider offers a model under a subscription allowance as well as under a metered API key. The two behave identically from the client's side but bill differently.

The failure mode is quiet: a mis-routed call is billed at the metered rate **while still succeeding**. Nothing errors, no alert fires, and the cost shows up later as an unexplained bill.

## What I built

### Attribution by measurement, not inference

The integration proves which bucket was charged by measuring counter deltas around a call.

This matters because **a key prefix is a clue, not a rule**. When the provider changed its prefix format, a prefix-based check would have silently mis-classified traffic — and the error would have looked like a billing bug rather than a stale assumption.

### The protocol is data

The upstream integration is allowed to change, so the protocol is stored as data — endpoints, field names, a state machine, poll parameters, and a host allow-list in a single configuration file — and the adapter reads it.

An upstream change becomes a configuration patch rather than a rewrite. Every patch goes through an explicit approval step, followed by an offline regression suite before it is allowed to take effect.

### Watching a small set of hashes instead of reading a whole tree

Reviewing upstream releases became a matter of watching a few file hashes rather than reading the source. Across several releases, the files defining the sign-in protocol were **byte-for-byte identical**, while most of the diff touched paths this integration never touches.

One release changed 967 files and still required no code change here.

## Two failure modes worth recording

**The approval window is served, not fixed.** A signed approval window is returned by the provider, and our hardcoded value was wrong by a factor of two. The window is now read from the server's own expiry field.

**A plausible error may not come from the provider at all.** A network failure returned an error that looked like the provider's, but a misresolved hostname had routed the request to an unrelated service running a different framework.

The distinguishing signal is whether the response carries a provider-issued request id:

| Response | Meaning |
|---|---|
| Carries a provider request id | the request genuinely reached the provider — the fault is in our request |
| No request id | it went somewhere else — check name resolution and proxying |

That single check turned an ambiguous error into a diagnosable one.

## Production scope

Running as a provider plugin with unit tests and end-to-end billing checks. Every call in the end-to-end suite is verified to have billed the intended bucket, and the metered bucket's delta is asserted to be zero.

---

Back to [the portfolio index](../README.md).
