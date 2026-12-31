<img src="cover.svg" width="100%" alt="gbrain. A cloud of documents as points; a query in the middle connects to its nearest neighbours.">

# GBrain at Unit: semantic search over company knowledge

[GBrain](https://github.com/garrytan/gbrain) is Garry Tan's open-source memory for AI agents. At Unit we run a modified version of it to search our documents, meeting transcripts, notes and code from LLM clients over MCP. You ask in plain language, and the model receives only the fragments that matter.

> Our copy runs on our own server and indexes internal material, so it is private. This repository explains what we changed and how we run it.

## What we changed

- **The tools.** Our server exposes four: `search`, `get_doc`, `list_projects` and `add_note`.
- **What goes in.** It loads our folders, the wiki, meeting transcripts, code, and voice notes transcribed with Whisper. The collection that holds secrets is left out by design.

## From a folder to an answer

```mermaid
---
title: Indexing and asking
config:
  theme: base
  themeVariables:
    primaryColor: "#f3f4f0"
    primaryBorderColor: "#b3301c"
    primaryTextColor: "#1b1816"
    lineColor: "#d4553f"
    useGradient: false
    dropShadow: "none"
    textColor: "#d4553f"
    nodeTextColor: "#1b1816"
---
flowchart TB
    A["Folders, the wiki<br>and voice notes<br>(Whisper)"] --> B["Embeddings<br>bge-m3, on an<br>RTX 2060"]
    E["LLM clients<br>like Claude Code"] <--> D["MCP server<br>HTTP, behind a<br>bearer token"]
    B --> C[("Postgres 17<br>pgvector with an<br>HNSW index")]
    D <--> C
```

- **Indexing stays at home.** Embeddings are computed with Ollama on a consumer GPU, so documents are indexed without leaving the server.
- **One database** keeps the text in chunks next to its vectors.

## It learns from each working session

When a Claude Code session ends, a hook distills it into three facts at most. Each one is compared by meaning with what is already stored: from a similarity of 0.93 up it is discarded as a repeat, and below that it is stored.

## What runs on top

A persistent agent backend on the Claude Agent SDK, with resumable sessions. It started from [Boop](https://github.com/raroque/boop-agent), Chris Raroque's open-source agent, and we adapted it to our server. I use it from a Windows tray assistant and from a chat bot on the phone.

```mermaid
---
title: The agent backend
config:
  theme: base
  themeVariables:
    primaryColor: "#f3f4f0"
    primaryBorderColor: "#b3301c"
    primaryTextColor: "#1b1816"
    lineColor: "#d4553f"
    useGradient: false
    dropShadow: "none"
    edgeLabelBackground: "#e6e6de"
    textColor: "#d4553f"
    nodeTextColor: "#1b1816"
---
flowchart TB
    T["Windows tray<br>assistant"] --> A["Agent backend<br>Claude Agent<br>SDK"]
    P["Chat bot on<br>the phone"] --> A
    A -->|"loopback"| G[("GBrain")]
```

- **Permissions live in code.** Tools go through an explicit read-only allowlist that the prompt cannot change.
- **One door.** The backend reaches GBrain over loopback, so only its authenticated endpoint is exposed.

**Stack:** Node.js, MCP SDK, PostgreSQL 17, pgvector, Ollama, bge-m3, Whisper, Docker Compose and systemd. The agent backend adds the Claude Agent SDK, Express, SQLite, Electron and Matrix.

[Portfolio](https://lucaspignataro.teamunit.dev) · [CV (PDF)](https://lucaspignataro.teamunit.dev/Lucas-Pignataro-CV.pdf) · [lucaspignataro@proton.me](mailto:lucaspignataro@proton.me)
