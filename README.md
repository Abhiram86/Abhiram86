# Abhiram Alla

Systems & full-stack engineer (B.Tech CSE, IIIT Naya Raipur '27).  
I build engines from scratch, profile them until the bottlenecks stop lying, and ship them.

**Currently:**
- Designing a single-model C++/CUDA inference engine targeting `LFM3-1.7B` (`Q4_0`) on a 4 GB VRAM budget—chasing hybrid prefix-cache hits and batch throughput over generic frameworks.
- Open to **Jan–Jun 2027 6-month SDE / Systems internships** and **2027 New Grad** roles.

---

### Selected Work

| Project | What it actually does | Stack |
| :--- | :--- | :--- |
| **[ledger_engine](https://github.com/Abhiram86/ledger_engine)** | ACID double-entry financial ledger in 1-statement CTE SQL. Sustains **3,778 req/s @ 54 ms p95** in **340 MB RAM** (`synchronous_commit=on`), 0 deadlocks/overdrafts, 5s checkpoint reconcile. | `Go` `PostgreSQL` `k6` `Docker` |
| **[errand](https://github.com/Abhiram86/errand)** | Zero-root autonomous Android AI agent: 17 system intents, sandboxed shell with destructive-op gates, in-app browser agent, local SQLite memory, and atomic OTA self-updates. | `Flutter` `Kotlin` `SQLite/Drift` |
| **[datarover](https://github.com/Abhiram86/datarover)** · [live](https://datarover.vercel.app) | Zero-server AI data workspace executing full SQL and Python entirely in-browser over CSV/Excel with persistent Postgres sessions. | `Next.js` `DuckDB-WASM` `Pyodide` `Drizzle` |
| **[transnet](https://github.com/Abhiram86/transnet)** | Router-free, offline P2P file transfer: Go UDP discovery + TCP streaming engine bridged to React Native via `gomobile` and a custom Kotlin Expo module. | `Go` `Kotlin` `React Native` |
| **[echotune](https://github.com/Abhiram86/echotune)** | Terminal YouTube music player with concurrent search and `mpv`/`yt-dlp` streaming running at **<3% CPU**. | `Go` `Bubble Tea` `mpv` |

---

### Toolbox

- **Languages:** `Go` · `TypeScript` · `Python` · `C++` · `SQL` · `Kotlin` · `Dart` · `Bash`
- **Backend & Systems:** `PostgreSQL` · `Redis` · `SQLite` · `Node.js` · `Express` · `Flask` · `GraphQL` · `WebSockets` · `TCP/UDP` · `Docker` · `Linux` · `k6`
- **Frontend & Mobile:** `React` · `Next.js` · `React Native` · `Flutter` · `TanStack` · `Drizzle`
- **AI & Data:** `LLM Agents` · `DuckDB-WASM` · `Pyodide` · `PyTorch` · `Vercel AI SDK`

---

### Research & Links

- **Publications:** 3 peer-reviewed papers — latest accepted at **LION 20 (Springer LNCS)**, Milan (Jun 2026).
- **Links:** [Portfolio](https://abhiram-alla.vercel.app) · [LinkedIn](https://linkedin.com/in/alla-abhiram-0684512ab) · [Email](mailto:abhiramalla86@gmail.com)
