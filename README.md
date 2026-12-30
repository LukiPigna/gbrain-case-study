<img src="cover.svg" width="100%" alt="gbrain. A cloud of documents as points; a query in the middle connects to its nearest neighbours.">

# gbrain: semantic search over company knowledge

Self-hosted search over Unit's documents, meeting transcripts, notes and code, served to LLM clients as an MCP server. You ask in plain language, and the model receives only the fragments that matter.

> gbrain runs on our own server and indexes internal material, so its code is private. This repository explains how it works.

## From a folder to an answer

```mermaid
flowchart LR
    subgraph ONE["One machine"]
        direction LR
        A["Sources<br>folders, the wiki,<br>voice notes transcribed<br>with Whisper"] --> B["Embeddings<br>bge-m3, 1024 dimensions,<br>on an RTX 2060"]
        B --> C[("Postgres 17<br>pgvector with<br>an HNSW index")]
        C --> D["MCP server<br>HTTP, behind a<br>bearer token"]
    end
    D <--> E["LLM clients<br>such as Claude Code"]
```

The server exposes four tools: `search`, `get_doc`, `list_projects` and `add_note`.

- **Indexing stays at home.** Embeddings are computed with Ollama on a consumer GPU, so documents are indexed without leaving the server.
- **Secrets never get in.** The collection that holds them is excluded from ingestion by design.
- **One database** keeps the text in chunks next to its vectors.

## It learns from each working session

When a Claude Code session ends, a hook distills it into durable facts. Each fact is compared by meaning with what is already stored, so the base grows without repeating itself.

```mermaid
flowchart LR
    A["A session<br>ends"] --> B["Distill<br>3 facts at most"]
    B --> C{"Similarity with<br>stored facts"}
    C -->|"0.93 or more"| D["Discard<br>as a repeat"]
    C -->|"less"| E[("Store")]
```

## What runs on top

A persistent agent backend on the Claude Agent SDK, with resumable sessions. I use it from a Windows tray assistant and from a chat bot on the phone.

```mermaid
flowchart LR
    T["Windows tray<br>assistant"] --> A
    P["Chat bot on<br>the phone"] --> A
    A["Agent backend<br>Claude Agent SDK"] -->|"loopback"| G["gbrain"]
    A --> S[("SQLite<br>sessions")]
```

- **Permissions live in code.** Tools go through an explicit read-only allowlist that the prompt cannot change.
- **One door.** The backend reaches gbrain over loopback, so only its authenticated endpoint is exposed.

**Stack:** Node.js, MCP SDK, PostgreSQL 17, pgvector, Ollama, bge-m3, Whisper, Docker Compose and systemd. The agent backend adds the Claude Agent SDK, Express, SQLite, Electron and Matrix.

[Portfolio](https://lucaspignataro.teamunit.dev) · [CV (PDF)](https://lucaspignataro.teamunit.dev/Lucas-Pignataro-CV.pdf) · [lucaspignataro@proton.me](mailto:lucaspignataro@proton.me)
