# Jenna OS — Production Multi-Agent AI System

**One owner. Three agents. A live knowledge base that compounds across every session.**

---

## What This Is

Jenna OS is a personal AI operating system built on Claude Code — not a chatbot, not a tutorial project. It is a production multi-agent system that has been running continuously since early 2026 to manage research, automation, knowledge compounding, and business operations for a solo engineer in Bangkok.

The system runs two entry points (Claude Code CLI + Telegram bot), three specialized agents with distinct roles, a 184-page living wiki with semantic search, an automated ingest pipeline, and ~15 connected MCP tools. Every session adds to knowledge that does not reset.

Built and maintained by one person as a real working tool — not a demo.

---

## Architecture

```mermaid
flowchart TD
    OWNER([MADMURDOCK\nOwner])

    subgraph INTERFACES["Interfaces"]
        CLI["Claude Code CLI\njenna-kb/ project"]
        TG["Telegram Bot\nbot.js · Claude API"]
    end

    OWNER --> CLI
    OWNER --> TG

    subgraph AGENTS["Agent Council"]
        JENNA["Jenna\nOrchestrator · Strategist\nResearch · Wiki · Analysis"]
        VEC["Vec\nTech Lead\nCode · Build · Automate"]
        VERA["VERA\nFinance Lead\nFinance · Cash Flow"]
    end

    CLI --> JENNA
    TG --> JENNA
    JENNA -->|brief + delegate| VEC
    JENNA -->|brief + delegate| VERA

    subgraph KNOWLEDGE["Knowledge System"]
        RAW["raw/\ndaily-inbox · ideas-inbox\nbook-inbox · content-inbox"]
        WIKI["wiki/\n184 pages · English only\nindex · log · all domains"]
        SEARCH["wiki_search.py\nSemantic RAG · 277 chunks\nparaphrase-MiniLM"]
    end

    RAW -->|"/ingest (CLAUDE.md op)"| WIKI
    WIKI --> SEARCH
    SEARCH -->|retrieval| JENNA

    subgraph AUTOMATION["Automation Layer"]
        N8N["n8n\nlocalhost:5678 · PM2\nmorning ingest · study reminders"]
        HOOK["check-ingest.ps1\nStop hook — detects new raw/ files\n→ creates .ingest-pending flag"]
        MEM["MEMORY.md index\n~67 persistent fact files"]
    end

    HOOK -->|".ingest-pending flag"| JENNA
    N8N -->|cron triggers| JENNA
    MEM --> JENNA

    subgraph EXTERNAL["External Services"]
        NOTION["Notion\nTask Queue · Session Reports\nKPI Dashboard · Study Pages"]
        GITHUB["GitHub\npolyp-detect · ruurobnkrung\npublic repos"]
        HF["HuggingFace Spaces\npolyp-detect Gradio demo"]
        MCP["MCP Fleet ~15 tools\nTavily · Serper · Playwright\nYouTube · n8n · Supabase · Neon"]
    end

    JENNA --> NOTION
    VEC --> GITHUB
    VEC --> HF
    JENNA --> MCP
    VEC --> MCP

    OWNER -.->|reads results| NOTION

    style OWNER fill:#1a1a2e,color:#e0e0e0,stroke:#4fc3f7,stroke-width:2px
    style JENNA fill:#0d47a1,color:#ffffff,stroke:#42a5f5,stroke-width:2px
    style VEC fill:#1b5e20,color:#ffffff,stroke:#66bb6a,stroke-width:2px
    style VERA fill:#4a148c,color:#ffffff,stroke:#ab47bc,stroke-width:2px
    style AGENTS fill:#111827,color:#e0e0e0,stroke:#374151
    style KNOWLEDGE fill:#0f2027,color:#e0e0e0,stroke:#374151
    style AUTOMATION fill:#1a1200,color:#e0e0e0,stroke:#374151
    style EXTERNAL fill:#1a0a00,color:#e0e0e0,stroke:#374151
    style INTERFACES fill:#0a1a0a,color:#e0e0e0,stroke:#374151
```

### Reading the Diagram

**Two entry points, one brain.** Owner talks to Jenna through either Claude Code CLI (for deep work, building, analysis) or Telegram (quick queries, mobile). Both converge on the same agent council.

**The knowledge flywheel.** Raw notes drop into `raw/` → a stop hook detects new files → Jenna ingests and compresses them into the 158-page English wiki → semantic RAG makes the wiki queryable in milliseconds. Every session adds to a system that gets smarter over time.

**The MCP fleet is the hands.** Jenna and Vec don't just think — they act through ~15 connected tools (Notion, GitHub, Supabase, Playwright, Serper, Tavily, n8n, YouTube Transcript, and more). This is what makes it a production operating system, not just a chat assistant.

---

## How It Works — The Ingest Cycle

```mermaid
sequenceDiagram
    participant Owner as MADMURDOCK
    participant Raw as raw/ folder
    participant Hook as check-ingest.ps1<br/>(Stop Hook)
    participant Jenna as Jenna<br/>(Orchestrator)
    participant Wiki as wiki/ (184 pages)
    participant RAG as wiki_search.py<br/>(Semantic RAG)
    participant Notion as Notion

    Owner->>Raw: drops note, article, idea,<br/>or book highlight into raw/

    Note over Hook: fires after every Claude Code session ends
    Hook->>Hook: check: is raw/ newer than wiki/log.md?
    Hook->>Raw: yes → create .ingest-pending flag

    Owner->>Jenna: starts new session
    Jenna->>Raw: reads .ingest-pending — flag exists
    Jenna->>Raw: reads all new raw/ files

    Note over Jenna: runs /ingest operation
    Jenna->>Wiki: synthesizes + appends new knowledge<br/>to relevant wiki pages
    Jenna->>Wiki: updates index.md (page count, summaries)
    Jenna->>Wiki: appends INGEST entry to log.md
    Jenna->>Raw: deletes .ingest-pending flag

    Owner->>Jenna: asks a question or gives a task
    Jenna->>RAG: semantic search against 277 wiki chunks
    RAG-->>Jenna: top-k relevant passages
    Jenna-->>Owner: answers from wiki knowledge

    Note over Jenna: before session closes
    Jenna->>Notion: writes Session Report<br/>(Built / Decisions / Learnings / Next Steps)
    Jenna->>Wiki: logs SESSION entry to log.md
```

---

## Agent Team Structure

```mermaid
graph TD
    OWNER(["MADMURDOCK\nOwner · Vision · Decisions"])

    JENNA(["Jenna\nOrchestrator · Strategist\nResearch · Wiki · Analysis\n18 Analytical Protocols"])

    VEC(["Vec\nTech Lead\nCode · Build · Scripts\nGit · Deploy · Automate"])

    VERA(["VERA\nFinance Lead\nCosting · Business Ops\nCash Flow · Financial Analysis"])

    OWNER -->|"primary interface\nClaude Code CLI + Telegram"| JENNA
    JENNA -->|"technical brief\ncode · build · execute"| VEC
    JENNA -->|"financial brief\ncosting · analysis"| VERA
    VEC -.->|"results → wiki"| JENNA
    VERA -.->|"results → wiki"| JENNA
    JENNA -.->|"synthesized report"| OWNER

    subgraph KB_JENNA["Jenna's Domain"]
        JENNA
        J1["wiki/ — 184 pages"]
        J2["MEMORY.md — 50+ facts"]
        J3["Notion — Task Queue + Reports"]
    end

    subgraph KB_VEC["Vec's Domain"]
        VEC
        V1["GitHub repos"]
        V2["HuggingFace Spaces"]
        V3["Scripts + Automation"]
    end

    subgraph KB_VERA["VERA's Domain"]
        VERA
        R1["finance-kb/"]
        R2["Business & Finance data"]
    end

    style OWNER fill:#1a1a2e,color:#e0e0e0,stroke:#4fc3f7,stroke-width:3px
    style JENNA fill:#0d47a1,color:#ffffff,stroke:#42a5f5,stroke-width:2px
    style VEC fill:#1b5e20,color:#ffffff,stroke:#66bb6a,stroke-width:2px
    style VERA fill:#4a148c,color:#ffffff,stroke:#ab47bc,stroke-width:2px
    style KB_JENNA fill:#050d1a,color:#9ecbff,stroke:#1e3a5f
    style KB_VEC fill:#051a0a,color:#9ecbff,stroke:#1e5f2a
    style KB_VERA fill:#150520,color:#9ecbff,stroke:#3a1e5f
```

---

## Stack

| Layer | Technology |
|---|---|
| Agent framework | Claude Code (Anthropic) |
| Primary LLM | Claude Sonnet 4.6 / Opus 4.8 |
| Telegram bot | Node.js + `@anthropic-ai/sdk` |
| Semantic search | `sentence-transformers` (paraphrase-multilingual-MiniLM-L12-v2) |
| Knowledge base | Markdown wiki (184 pages, English only) |
| Memory persistence | Flat JSON facts + MEMORY.md index (~67 entries) |
| Automation / scheduling | n8n (self-hosted, PM2) |
| Stop hook | PowerShell (`check-ingest.ps1`) |
| Task orchestration | Notion MCP (Task Queue + Session Reports DB) |
| External tools (MCP) | Tavily · Serper · Playwright · YouTube Transcript · n8n · Supabase · Neon · HuggingFace |
| Code / deploy | GitHub · HuggingFace Spaces (Gradio) |

---

## Key Design Decisions

**Two-layer knowledge architecture (raw/ → wiki/).** Raw inputs are immutable inboxes — Jenna never modifies them. The wiki is the curated, synthesized, always-English knowledge layer. This separation means the quality of the knowledge base improves over time without corrupting source material.

**English-only wiki, Thai-English mixed communication.** The wiki is an exportable, searchable, long-term knowledge asset. Keeping it in English makes it portable, searchable across sessions, and useful to the system even when the owner communicates in Thai. Language separation is enforced by the CLAUDE.md protocol.

**Session reports are mandatory.** Every session (including autonomous overnight sessions) writes a structured report to Notion before closing: what was built, key decisions and why, bugs found, learnings, next steps, and a quality score. Owner reads these to understand the system's state and to learn from it — the reports are a second-order knowledge layer about the system itself.

**Agent specialization over monolithic agents.** Jenna (orchestrator) never writes code. Vec (tech lead) never writes financial analysis. VERA (finance) never touches the wiki. This forces clean interfaces and prevents the "one agent tries to do everything poorly" failure mode. Owner is the bridge — tasks flow through him until direct Jenna→Vec delegation is implemented.

---

## Built By

MADMURDOCK (Stark) — Automation Engineering graduate, building toward Data/AI Engineering. Bangkok, TH.  
This system is running production workloads daily, not sitting in a tutorial repo.

*murdock.builds@gmail.com*

---

*cross-ref: [[jenna-os-blueprint-product]], [[jenna-jarvis-roadmap-2026]], [[jenna-os-architecture-diagrams]], [[revenue-learning-plan-2026-06-13]]*
