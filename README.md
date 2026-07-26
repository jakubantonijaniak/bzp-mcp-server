# BZP MCP Server

**Ask an AI assistant about Polish public tenders in plain language, and get real, linked answers.**

---

## The problem

Poland's Public Procurement Bulletin (Biuletyn Zamówień Publicznych) publishes thousands of
tender notices a month, but its public API is built for systems integrators, not for people —
every query needs an exact notice type, a date window, a page size, and dictionary codes you
have to look up first. So a contractor who simply wants to know what work is out there ends up
clicking through a search portal instead of asking a question.

This project closes that gap. It connects an MCP-capable assistant to the bulletin so a plain
Polish sentence — *"pokaż mi przetargi dla firmy budowlanej w Warszawie"* — comes back as a
short, ranked list of live tenders, each with a deep link straight to the official notice.

## Demo

https://github.com/user-attachments/assets/de17ac97-3081-4c2f-bcf0-07d8c70eb954

> **Hosted instance coming soon.** A public endpoint you'll be able to connect to
> Claude or ChatGPT and query in natural language is on the way. The recording above
> shows it running end to end; the [architecture overview](docs/ARCHITECTURE.md)
> covers how it works underneath.

Ask, in plain Polish — for example:

> *"pokaż mi przetargi dla firmy budowlanej w Warszawie"*

The server interprets the request, queries the BZP notice API, filters out expired
tenders, and returns a ranked list — each with a deep link to the full notice on the
e-Zamówienia portal.

## Architecture

```mermaid
flowchart LR
    User(["User, in plain Polish:<br/>'pokaż mi przetargi dla firmy<br/>budowlanej w Warszawie'"])

    subgraph Client["LLM Client"]
        Claude["Claude / ChatGPT<br/>(MCP host)"]
    end

    subgraph Server["BZP MCP Server — FastMCP v3 · stdio + streamable HTTP"]
        direction TB
        RQ["resolve_query<br/>plain-language request<br/>to structured filters"]
        SN["search_notices<br/>curated filters, pagination"]
        ST["get_notice_stats<br/>counts by notice type"]
        Post["Result shaping<br/>- remove expired tenders (only_open)<br/>- compact projection<br/>- deep links to full notices"]
    end

    subgraph API["BZP / e-Zamówienia REST API · free, public, unauthenticated"]
        N["GET /notice"]
        S["GET /notice/stats"]
    end

    Out(["Ranked notices +<br/>deep links to full notice pages"])

    User --> Claude
    Claude -->|"1. interpret request"| RQ
    RQ -->|"structured filters"| SN
    Claude -.->|"stats queries"| ST
    SN --> N
    ST --> S
    N --> Post
    Post -->|"clean, linked results"| Claude
    Claude --> Out

    classDef tool stroke:#2563eb,stroke-width:2px;
    classDef highlight stroke:#d97706,stroke-width:2px;
    class RQ,SN,ST tool;
    class Post highlight;
```

## What made this non-trivial

The interesting work here wasn't wiring up an HTTP client. It was discovering that the API does
not behave the way its documentation says it does, and then designing around that so the
assistant never shows a user something wrong.

**The written spec and the live API disagreed — repeatedly.** Every deviation below was found by
probing the real service, not by reading the integration guide. The notice endpoint returns a
bare JSON array with no envelope, sorted *ascending* by publication date. It carries a field the
documentation never mentions. The CPV field arrives not as a code but as a comma-joined string of
codes with their Polish labels inline. The contractors list is null rather than empty on contract
notices, which quietly breaks any consumer that assumes a list. The statistics endpoint returns a
bare array with no total at all, despite the spec describing one — the total has to be summed
client-side. And the province filter accepts only TERYT codes: pass the human name of a
voivodeship and the API answers HTTP 400. Building against the document alone would have produced
a server that looked correct and failed in production.

**A filter that looked like a prefix match was actually a substring match.** Filtering by CPV
division "72" also returns notices whose codes merely *contain* those digits — 42113172, for
instance, which is a completely unrelated category. Nothing in the response signals this, so the
assistant would confidently present unrelated tenders as matches. The fix is a post-filter that
enforces true prefix semantics after the fetch, and reports how many results it removed rather
than silently shrinking the list. In one live test it dropped 65 false positives out of 100
returned records.

**A Polish-language edge case broke accent handling silently.** Normalising diacritics so that
user input matches official names is standard practice, and Unicode decomposition handles most of
it. It does not handle *ł* — the stroked L has no canonical decomposition, so it survives the fold
untouched. Voivodeships like *małopolskie* and *łódzkie* therefore failed to resolve while every
other name worked, with no error to point at the cause. It needed an explicit character mapping,
and it is the kind of bug that only surfaces if you test in the language your users actually
speak.

**Ascending sort meant the default answer was the most out-of-date one.** Because results come
back oldest-first, the first page of a wide date window is the *stalest* set of notices in it —
precisely the opposite of what someone asking for current tenders wants, and a good way to send a
contractor toward a deadline that passed weeks ago. The answer was two coordinated defaults: a
deliberately short lookback window, and an "only open" filter that removes notices whose
submission deadline has already passed while preserving notices that legitimately have no
deadline. Across a June test window, it correctly removed all 40 expired notices.

**The tool surface is designed, not mirrored.** It would have been faster to expose the two REST
endpoints one-to-one and let the model figure out the parameters. Instead the server presents
three task-shaped tools that match how people actually ask, with the required-but-tedious
parameters given sensible defaults. Results come back as compact projections carrying a deep link
to the official notice rather than raw notice HTML, which keeps token usage low and puts the
authoritative source one click away instead of paraphrasing it. Pagination captures its cursor
from the last *unfiltered* record, so the post-filters above can never cause a page to skip
records — a subtle failure mode that would have shown up as silently missing tenders.

## Tech highlights

- **Python** with **FastMCP v3**
- **Two transports** — stdio for local desktop clients, streamable HTTP for hosting
- **Curated tool design** — task-shaped tools with defaults, not a 1:1 endpoint mirror
- **Token-cheap responses** — compact projections and deep links instead of raw HTML payloads
- **Resilient upstream client** — retry with backoff, and upstream validation errors translated
  into messages the model can act on
- **Tested against recorded API behaviour**, including the deviations described above

## Connecting (once hosted)

Add it as a remote connector in Claude or ChatGPT, pointing at your deployed URL:

```json
{
  "mcpServers": {
    "bzp": {
      "url": "https://your-server.example.com/mcp"
    }
  }
}
```

Replace `your-server.example.com` with your host after deploying.

## Roadmap

- **Hosted instance** — a public endpoint so no local install is needed
- **Tender alerts** — subscribe to a query and get notified when new matching notices publish
- **Richer enrichment** — full CPV vocabulary beyond division level, and human-readable labels
  for the remaining dictionary codes

---

Full source is private — happy to walk through the implementation on request.
[janiak.dev](https://janiak.dev)
