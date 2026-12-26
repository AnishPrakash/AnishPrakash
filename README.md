<h1 align="center">Anish Prakash</h1>

<p align="center">
  B.Tech CSE (AI &amp; ML) · VIT Chennai · CGPA 9.20/10<br/>
  Low-latency systems · Quantitative development · Applied AI<br/>
  Cloud &amp; DevOps Team · GDG on Campus VIT Chennai (2026–27)
</p>

<p align="center">
  <a href="mailto:anish1.prakash@gmail.com">Email</a> ·
  <a href="https://www.linkedin.com/in/anish-prakash-6b3725385/">LinkedIn</a> ·
  <a href="https://www.skills.google/public_profiles/b1f8fbdb-4aba-4956-8c43-c63b3d20d05c">Google Cloud Skills</a> ·
  <a href="https://drive.google.com/drive/folders/13XjBYf-_9nAo_K3IAtbnNzpW9NB5xFTi">Certificates</a> ·
  <a href="https://anishprakash.dev">Portfolio</a>
</p>

---

### About

Second-year CS (AI &amp; ML) student. S grades in Java, Data Structures &amp; Algorithms, and Object-Oriented Programming in C/C++. I work in C, C++, Python and Java, and I'm drawn to problems where correctness and latency can be measured, not argued about.

I design the architecture, specs and tests for my projects and build them with AI coding tools. Every number below comes from a benchmark, test suite or log that lives in the repo.

### Projects

**Systems and quant**

| Project | What it is | Evidence |
|---|---|---|
| **[lob-engine](https://github.com/AnishPrakash/lob-engine)** · C++20 | Limit order book and matching engine. Price-time priority, NASDAQ ITCH 5.0 parser, FIX 4.2 execution reports, preallocated order pool with intrusive lists, bitset price-level index, gRPC metrics sidecar | Google Benchmark suite · GitHub Actions CI |
| **[arena](https://github.com/AnishPrakash/arena)** · Go | Sandboxed remote code-execution judge, built for the GDG Cloud &amp; DevOps selection round. Control and execution planes split over Redis Streams; containers with no network, read-only rootfs, dropped capabilities, cgroups v2 and seccomp | 27.4 ms p95 submission latency under a 7,371-job backlog, zero 5xx · 9.03% CPU-time CV on pinned cores · 18-program golden verdict suite |
| **[vecdb](https://github.com/AnishPrakash/vecdb)** · Rust | Vector database. HNSW index, AVX2/FMA distance kernels, SQ8 and product quantization, CRC32 write-ahead log, mmap storage, Axum REST API, Python SDK with a RAG demo | GitHub Actions CI |
| **[stranger](https://github.com/AnishPrakash/stranger)** · Rust | Offline lockfile auditor with zero dependencies (empty Cargo manifest). Its own JSON, Cargo.lock and PEP 508 parsers, npm resolution graph, Damerau-Levenshtein typosquat detection, 9 risk rules | 58 tests · byte-identical reproducible builds on Linux and Windows · Zero Dependency Hackathon 2026 |
| **[qoi-rust](https://github.com/AnishPrakash/qoi-rust)** · Rust | Port of the QOI image codec with zero `unsafe` | Byte-for-byte identical to the C reference · 22 tests · ~28M differential-fuzz iterations, zero panics |

**AI and data**

| Project | What it is | Evidence |
|---|---|---|
| **[sutradhara](https://github.com/AnishPrakash/sutradhara)** · Python | Static analysis of Pāṇini's 3,983-rule Sanskrit grammar as a Neo4j Relate graph. 1.37M derivations traced into 101K words and 1.66M edges; Cypher queries for hotspots, dead rules and blast radius; int8 vector index for "built-alike" words; the graph runs in the browser through Relate WASM; MCP server so agents cite real derivations | 8 store invariants under pytest · Relate by Neo4j Hackathon |
| **[airlock](https://github.com/AnishPrakash/airlock)** · TypeScript | Privacy firewall between your data and cloud AI. Gemini Nano scrubs identifiers on-device, checksum detectors (Verhoeff, Luhn) catch IDs, the cloud model only sees placeholders, and a leak check re-scans every outgoing payload. Chrome side panel plus web app | 51 tests · #BuildHybridAI 2026 (Firebase AI Logic) |
| **[specter](https://github.com/AnishPrakash/specter)** ★ · TypeScript | Supply-chain threat intelligence. Five parallel scanners (OSV.dev CVEs, commit secrets, Dockerfiles, API surface, env leaks), 0–100 threat score, LLM remediation briefs, n8n alerts, 3D attack graph | **3rd place, Vibeathon (Microsoft Innovations Club, VIT Chennai)** · [live demo](https://specter-seven.vercel.app/) |
| **[podium](https://github.com/AnishPrakash/podium)** · TypeScript | AMA host copilot for Even Realities G2 smart glasses. Telegram questions are clustered and ranked on the lens; answer out loud, Whisper and an LLM draft the reply, and everyone who asked gets it | Unit-tested clustering, ranking and screen layout · Heads Up: Even Realities Hackathon |

### Patent

**Adaptive Smart Cane**, an edge-AI navigation aid for visually impaired users. I'm a co-inventor, with the patent filing in progress through VIT IP &amp; Sponsored Research (Yukti ID IR2026-1025003). It runs YOLOv8n and EfficientNet-Lite1 on the device, tracks with ByteTrack, and routes over a GPS stress map.

### Research

- **MoViT: Optimizing Brain MRI Classification of Brain Tumours**, with Prof. Rajesh R. In submission with Springer Nature. I reimplemented the MobileNetV3 + ViT model in PyTorch and ran ablations, Grad-CAM, t-SNE and Monte Carlo dropout uncertainty.
- **Calibrated selective code generation for small language models**, in development with Dr. Brindha S. A methods paper on making small code models know when to answer; training and ablations on Kaggle GPUs.
- **Speech LLM**, with Dr. Brindha S's research team, starting January 2027.

### Stack

```text
Languages     C · C++20 · Python · Java · SQL      (projects in Rust, Go, TypeScript)
Systems       Order books · ITCH/FIX · SIMD · multithreading · Linux · gRPC · CMake
AI / ML       Computer vision · edge AI · on-device LLMs · vector search (HNSW) · RAG · MCP · agents
Data          Neo4j / Cypher · PostgreSQL · Redis Streams · Firebase (AI Logic, Firestore)
Infra         Docker · Kubernetes · Prometheus · Grafana · GCP · CI/CD
```
