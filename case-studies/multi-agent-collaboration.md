# Multi-machine agent collaboration

> A dispatch-and-collect harness that drives three assistants on three separate machines, and refuses to treat a delivered message as a completed task.
> **Scope:** in daily use. One session drove 18 rounds, 384 tool calls, and 13 decision records.

---

## The problem

I run three assistants on three separate machines — a home server, a laptop, and a tablet — and I want one place to hand them work and collect verifiable answers.

The obvious approach is a remote tool server, so I checked the assistant's own MCP server mode first. It could not carry the weight, for two hard reasons:

| Constraint | Detail |
|---|---|
| **stdio only** | A client must spawn it as a local subprocess. One server process serves exactly one client, there is no authentication layer, and remote transport existed only as an unmerged proposal. |
| **no execution surface** | It deliberately never exposes terminal or file execution, because giving an MCP client a shell outside the assistant's approval prompts is a security boundary the upstream treats as non-negotiable. |

So the coordination layer had to be built outside the assistant.

## What I built

A dispatch-and-collect harness that talks to the chat platform's open API directly.

| Script | Role |
|---|---|
| **dispatch** | The only entry point for handing out work. Addresses a named target, sends a task file, returns a message id. |
| **collector** | Polls group history and harvests replies by task number. |
| **continuous poll** | Substitutes for the platform's event push, which silently never fired for message events. |

### The hard part: verification

The verification design came directly out of a failed drill. Three assumptions that looked reasonable turned out to be wrong.

**"Dispatch succeeded" is not "result received."** The API accepted the message, but the far end could reply with a summary and no payload. My first collector counted that as silence and would have re-dispatched forever. It now distinguishes three states:

| State | Signal | Action |
|---|---|---|
| Not received | no activity on the task number at all | check gateway, re-dispatch |
| **Replied but not pasted** | a mention or "done" message with no payload | **re-dispatch once, with a format example** |
| Completed | payload present and checkable | book it |

**A mention has to be a real mention.** Wrapping the target in an angle-bracket tag in a plain-text message renders as a placeholder and fails the assistant's mention check. The dispatch path uses the platform's rich-post format with an explicit mention node instead.

**An agent's self-report is not proof.** A reply that quotes a message id can be checked against the actual message id recorded in the log. Where that check passed, the round trip was accepted; where it did not, it was not.

### Also worth recording

- The sender field in history is flat (`{"id","id_type"}`), not nested — a detail that cost a cycle to discover.
- The dispatch path uses only the standard library, so it runs on any Python 3 without installing anything.

## Why this mattered

The harness is the easy part. The value was in refusing to treat a delivered message as a completed task — an assistant that says "done" without attaching the output is a failure mode that only shows up when you insist on checking.

## Production scope

In daily use. The dispatch entry point, the collector, and the polling loop are the stable parts; the verification rules were rewritten once, after the drill exposed them.

---

Back to [the portfolio index](../README.md).
