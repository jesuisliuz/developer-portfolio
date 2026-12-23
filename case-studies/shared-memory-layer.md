# Shared memory layer for a three-node agent fleet

> Three assistants on three machines sharing one partitioned memory service, with a measured retrieval baseline and two honestly-stated limits.
> **Scope:** one shared scope across all three nodes. Retrieval accuracy moved from 13/20 to 3/3 on the class of query that matters.

---

## The problem

Three assistants on three machines should share one memory. Otherwise each one relearns what the others already know, and the user becomes the only component that remembers anything.

## What I built

A partitioned memory service shared across all three nodes under a single scope, using the official partition model rather than an invented one.

The integration needed three things to actually work:

1. **A write path** — assistants could persist what they learned.
2. **A filter** — scheduled jobs do not pollute the store with their own output.
3. **A knowledge-search tool** — an assistant can retrieve what the others wrote.

### Getting it reliable was mostly about measuring it

The first retrieval baseline scored **13 out of 20**. The failures were concentrated in parameterised queries — the assistant could recall a topic but not an answer that needed a specific value substituted.

Uploading a procedure document that carried those values moved the same class of query to **3 out of 3**.

That is a small number of documents deciding whether the shared memory is worth having.

### Two honest limits

**Indexing is asynchronous.** A write is not immediately retrievable. The correct way to verify a write is to wait for the index queue to drain, or to read the store directly — not to poll the retrieval API and conclude the write failed.

**Continuously-appended files never settle.** The reindex predicate kept re-queueing them, so the queue drained in one to two minutes rather than immediately. I documented that as a dependency rather than a defect.

### Attribution

A shared store must not become an unattributable one. Writes are verified by attributing them back to the originating machine, so it is always possible to say which node wrote what.

## Production scope

All three nodes write to the same scope and can read each other's entries, with per-node attribution retained.

---

Back to [the portfolio index](../README.md).
