## Hi, I'm Ilyas 👋

### 🔭 Current project

[**triforge**](https://github.com/ilyasmukiev/triforge) — *one install, three dimensions of intelligence for Claude Code in any project.*

| Layer | Project | Role |
|---|---|---|
| 🧠 Conversation memory | HippoRAG-style graph (in-house) | Per-project memory with multi-hop retrieval. New chats start with auto-prelude; `rag_search` MCP tool. |
| 🔍 Code understanding | [semble](https://github.com/MinishLab/semble) (MIT, MinishLab) | BM25 + semantic code search across 19 languages. |
| 🗄 Backend | [InsForge](https://github.com/InsForge/InsForge) (Apache-2.0) | PostgreSQL + pgvector + S3 + Deno functions via MCP. |

```bash
pipx install triforge
triforge install
```

→ [Docs site](https://ilyasmukiev.github.io/triforge/) · [Releases](https://github.com/ilyasmukiev/triforge/releases) · [Apache-2.0](https://github.com/ilyasmukiev/triforge/blob/main/LICENSE)
