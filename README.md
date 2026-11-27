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
  <a href="https://drive.google.com/drive/folders/13XjBYf-_9nAo_K3IAtbnNzpW9NB5xFTi">Certificates</a>
</p>

---

### About

Second-year CS (AI &amp; ML) student. S grades in Data Structures &amp; Algorithms and Object-Oriented Programming in C/C++. I work in C, C++, Python and Java, and I'm drawn to problems where correctness and latency can be measured, not argued about.

I design the architecture, specs and tests for my projects and build them with AI coding tools. Every number below comes from a benchmark, test suite or log that lives in the repo.

### Projects

| Project | What it is | Evidence |
|---|---|---|
| **[lob-engine](https://github.com/AnishPrakash/lob-engine)** · C++20 | Limit order book and matching engine. Price-time priority, NASDAQ ITCH 5.0 parser, FIX 4.2 execution reports, preallocated order pool with intrusive lists, bitset price-level index, gRPC metrics sidecar | Google Benchmark suite · GitHub Actions CI |
| **[arena](https://github.com/AnishPrakash/arena)** · Go | Sandboxed remote code-execution judge, built for the GDG Cloud &amp; DevOps selection round. Control and execution planes split over Redis Streams; containers with no network, read-only rootfs, dropped capabilities, cgroups v2 and seccomp | 27.4 ms p95 submission latency under a 7,371-job backlog, zero 5xx · 9.03% CPU-time CV on pinned cores · 18-program golden verdict suite |
| **[vecdb](https://github.com/AnishPrakash/vecdb)** · Rust | Vector database. HNSW index, AVX2/FMA distance kernels, SQ8 and product quantization, CRC32 write-ahead log, mmap storage, Axum REST API, Python SDK with a RAG demo | GitHub Actions CI |
| **[specter](https://github.com/AnishPrakash/specter)** ★ · TypeScript | Supply-chain threat intelligence. Five parallel scanners (OSV.dev CVEs, commit secrets, Dockerfiles, API surface, env leaks), 0–100 threat score, LLM remediation briefs, n8n alerts, 3D attack graph | **Winner, VibeAthon 6.0** · [live demo](https://specter-seven.vercel.app/) |
| **[stranger](https://github.com/AnishPrakash/stranger)** · Rust | Offline lockfile auditor with zero dependencies (empty Cargo manifest). Its own JSON, Cargo.lock and PEP 508 parsers, npm resolution graph, Damerau-Levenshtein typosquat detection, 9 risk rules | 58 tests · byte-identical reproducible builds on Linux and Windows · Zero Dependency Hackathon 2026 |
| **[qoi-rust](https://github.com/AnishPrakash/qoi-rust)** · Rust | Port of the QOI image codec with zero `unsafe` | Byte-for-byte identical to the C reference · 22 tests · ~28M differential-fuzz iterations, zero panics |

### Patent

**Adaptive Smart Cane**, an edge-AI navigation aid for visually impaired users. I'm a co-inventor, with the patent filing in progress through VIT IP &amp; Sponsored Research (Yukti ID IR2026-1025003). It runs YOLOv8n and EfficientNet-Lite1 on the device, tracks with ByteTrack, and routes over a GPS stress map.

### Research

- **MoViT: Optimizing Brain MRI Classification of Brain Tumours**, with Prof. Rajesh R. In submission with Springer Nature. I reimplemented the MobileNetV3 + ViT model in PyTorch and ran ablations, Grad-CAM, t-SNE and Monte Carlo dropout uncertainty.
- **Multi-agent small language models for code generation**, in development. I'm writing the methodology: architect, implementer, debugger and breaker agents on Qwen2.5-Coder 3B, built with LangGraph.
- **Speech LLM**, in ideation with Dr. Brindha S's research team.

### Stack

```text
Languages     C · C++20 · Python · Java · SQL      (projects in Rust, Go, TypeScript)
Systems       Order books · ITCH/FIX · SIMD · multithreading · Linux · gRPC · CMake
AI / ML       Computer vision · edge AI · vector search (HNSW) · RAG · LLMs · prompt engineering
Infra         Docker · Kubernetes · Redis Streams · PostgreSQL · Prometheus · Grafana · GCP · CI/CD
```

DSA practice syncs to [LeetCode](https://github.com/AnishPrakash/LeetCode) and [Codeforces](https://github.com/AnishPrakash/Codeforces).
