# BZP MCP Server

**Ask an AI assistant about Polish public tenders in plain language, and get real, linked answers.**

![Demo](docs/assets/demo.gif)

> **Try it:** `<LIVE_DEMO_URL>` — *(placeholder: add your hosted endpoint or add-to-Claude link here)*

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

## Architecture

```mermaid
flowchart LR
    User(["User, in plain Polish:<br/>'pokaż mi przetargi dla firmy<br/>budowlanej w Warszawie'"])

    subgraph Client["LLM Client"]
        Claude["Claude / ChatGPT<br/>(MCP host)"]
    end

    subgraph Server["BZP MCP Server — FastMCP v3<br/>stdio + streamable HTTP"]
        direction TB
        RQ["resolve_query<br/>plain-language request<br/>to structured filters"]
        SN["search_notices<br/>curated filters, pagination"]
        ST["get_notice_stats<br/>counts by notice type"]
        Post["Result shaping<br/>- remove expired tenders (only_open)<br/>- compact projection<br/>- deep links to full notices"]
    end

    subgraph API["BZP / e-Zamówienia REST API<br/>free, public, unauthenticated"]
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
