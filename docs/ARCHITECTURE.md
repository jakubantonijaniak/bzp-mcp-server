# Architecture

A conceptual walkthrough of how the BZP MCP Server is put together and why. No implementation
detail is reproduced here — this describes the shape of the system and the reasoning behind it.

---

## 1. Where this sits

The Model Context Protocol lets an AI assistant call external tools through a standard interface.
This project is the server side of that contract: it advertises a small set of tools, and the
assistant decides when to call them.

```
User (plain Polish)
  → MCP host (Claude, ChatGPT, any MCP client)
    → BZP MCP Server        ← this project
      → BZP / e-Zamówienia public REST API
```

The server holds no user data, has no database, and requires no credentials — the upstream API is
free and unauthenticated. Every request is self-contained, which is what makes it cheap to host
and straightforward to secure later.

## 2. Data flow

A typical question travels through five stages.

**Interpretation.** The assistant reads the user's sentence and decides which tool to call. This
is where tool descriptions earn their keep: because the protocol exposes tool documentation to the
model, the descriptions are written as operating instructions rather than API reference text. They
state explicitly when to call a tool, what order to call them in, and what not to do — most
importantly, not to guess classification codes from memory.

**Resolution.** Industry and sector language ("firma budowlana", "catering", "IT") has to become a
Common Procurement Vocabulary code before it can be used as a filter. This is a lookup step
against a curated table of CPV divisions with Polish and English aliases, deliberately kept as a
separate tool call so the model resolves terms explicitly instead of hallucinating codes.

**Retrieval.** The search tool assembles a well-formed upstream request: notice type, a date
window, page size, and whichever optional filters the assistant supplied. Parameters the API
demands but users never think about are given defaults.

**Shaping.** Raw upstream results are not fit to return directly. This stage removes expired
tenders, enforces correct filter semantics the API does not enforce itself, drops heavyweight
fields, and computes a deep link for every notice. It also records what it removed and why, so the
reduction is visible rather than mysterious.

**Presentation.** The assistant receives a compact structured result and renders it as titles plus
links. The authoritative document stays on the government portal; the assistant points at it
rather than paraphrasing it.

## 3. Tool design

Three tools, each shaped around a task rather than an endpoint.

| Tool | Purpose | Design note |
|---|---|---|
| Vocabulary lookup | Industry term → classification code | Separate call, so resolution is explicit and auditable |
| Notice search | The main query surface | Required-but-tedious parameters defaulted; optional filters exposed by intent |
| Statistics | Volume questions and window sizing | Kept distinct because the answer shape is completely different |

Three principles drove this.

**Task-shaped, not endpoint-shaped.** A 1:1 REST mirror would have been faster to build and worse
to use. It pushes every awkward requirement of the upstream contract onto the model, and each one
is a chance to get it wrong. Absorbing that complexity in the server is the entire value being
added.

**Descriptions are part of the interface.** In a conventional API, documentation is for humans and
the schema is for machines. Here the model reads both, so the description text is a functional
component. It carries workflow ordering, warnings about ambiguous parameters, and explicit
statements of what a field does *not* mean.

**Return shape is a cost decision.** Every field returned is spent context. The default projection
carries what a person needs to triage a tender — title, buyer, location, deadline, link — and
omits the full notice body unless it is explicitly requested. The deep link does the work the
payload otherwise would.

## 4. Design decisions worth explaining

**Verify the API, don't trust the spec.** The integration document described response shapes,
field presence, and a filter semantic that the live service does not implement. Several of those
gaps were invisible in normal use and would only have surfaced as wrong answers. Probing the real
endpoint before writing the client changed the design in half a dozen places. Where the live
behaviour and the document disagree, the code follows the live behaviour but tolerates the
documented shape too, so a future upstream correction does not break anything.

**Correct the upstream where it is silently wrong.** The classification filter matches substrings
rather than prefixes, which returns confidently irrelevant results. Rather than pass that through,
the server enforces the intended semantic itself and reports the correction in the result. The
alternative — documenting the quirk and leaving it to the model — would have made the assistant's
answers unreliable in a way no user could detect.

**Defaults are a safety feature.** Two upstream characteristics combine badly: results are sorted
oldest-first, and expired tenders are returned alongside live ones. A naive default would answer
"what tenders are open?" with a page of tenders that closed weeks ago. A short lookback window
plus an active "only open" filter makes the common question safe by default, while both remain
adjustable for deliberate historical queries.

**Filter after fetching, paginate before filtering.** Because filtering happens after retrieval,
the pagination cursor is taken from the last record the upstream returned, not the last record
that survived. Deriving it from the filtered set would cause pages to skip records — a silent data
loss bug that looks like nothing at all until someone notices a missing tender.

**Fail with a usable message.** Upstream validation errors arrive as structured Polish-language
field errors. These are flattened into a single readable message and surfaced through the
protocol's error channel, so the assistant can correct its own call. Everything else is masked:
internal failures never leak stack traces or infrastructure detail to the client.

## 5. Transports and hosting

The server runs over stdio for local desktop clients and over streamable HTTP for hosted use, from
the same codebase. Logging is confined to stderr, because in stdio mode stdout carries the
protocol stream and a stray print statement corrupts the session.

Because the server is stateless and holds no per-user context, adding authentication later is an
edge concern rather than a refactor: it wraps the HTTP transport, either in-process or behind a
gateway, without touching tool logic.

---

*Full source is private. This document describes the system conceptually for reviewers and
collaborators.*
