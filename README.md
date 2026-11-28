# Hamza Gouda

Software & systems engineer in Cairo (CS, MSA University — class of 2029). I build low-footprint Linux desktop & kernel tooling in **Rust**, **GTK 4 / Libadwaita**, and **C/GJS**, alongside full-stack web systems and applied AI applications with automated tests on every project. Bilingual in Arabic and English.

**Open to freelance & remote contract engineering.**  
[hraafat357@gmail.com](mailto:hraafat357@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/)

---

## Flagship Open Source

| Project | Stack | Focus |
|---|---|---|
| **[Bordeaux GNOME & Atelier Studio](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, Libadwaita, GJS, Python | Complete GNOME 46–49 design system from top bar to GRUB/Plymouth/GDM: native Rust Studio control center (`~809 KB`), CLI, PyCairo cursors, architectural icons, acoustic soundscape, WCAG-tested tokens |
| **[Asusius](https://github.com/hamza-gouda1/asusius)** | Python, GTK 4, Libadwaita, systemd | ASUS TUF & ROG laptop control for Linux: GUI, CLI, GNOME Quick Settings toggle, and MCP server ([Latest release](https://github.com/hamza-gouda1/asusius/releases/latest) · [Quickstart](https://github.com/hamza-gouda1/asusius/blob/main/docs/QUICKSTART.md)) |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel, rtw89, Shell | Instrumented `rtw89` to resolve Bluetooth audio stalls under heavy Wi-Fi (488 stalls / 10 min across 37,149 packets) with zero kernel rebuild ([Write-up](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/SOLUTION.md) · [Measurements](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/MEASUREMENTS.md)) |
| **[terminal3-adk-deployment](https://github.com/hamza-gouda1/terminal3-adk-deployment)** | Rust, WASM / WASI | Confidential-TEE agent budget guard smart contract compiled to WASM/WASI and verified on testnet |

## Open-Source Forks & Contributions

| Fork / Upstream | Stack | My Additions |
|---|---|---|
| **[gaze-turbo](https://github.com/hamza-gouda1/gaze-turbo)** *(fork of [GunduLabs/gaze](https://github.com/GunduLabs/gaze))* | Rust, V4L2, ONNX, D-Bus | Direct V4L2 `mmap` GREY capture, zero-probe PipeWire resolution, zero-alloc raw-GREY dark-frame polling, active-IR strobe liveness, event-driven `PrepareForSleep` wake pre-warm (with anti-replay stale-frame drain), boot-persistent `uvcvideo` USB wake, and bounded thread/memory pools — cut IR unlock latency from `777–4988 ms` to `310–318 ms` cold-open PAM (`431–452 ms` default 2-frame strobe) and **`165.8 ms` suspend/wake unlock**, while shrinking daemon footprint from 65 threads / 4.56 GiB VSZ to 8 threads / 261 MiB VSZ / `47.4 MB` idle RAM (`0 B` swap) ([Exact diff vs. upstream v0.5.3](https://github.com/hamza-gouda1/gaze-turbo/compare/v0.5.3...main) · [Benchmarks](https://github.com/hamza-gouda1/gaze-turbo#measured-benchmarks)) |

## Client Systems (Private)

- **Wholesale Catalog & Lead System**: Arabic RTL B2B car-care platform with privacy/retention workflows and automated daily backups — **Node 22, Express 5, SQLite** (207 automated tests).
- **School Operations Dashboard**: Workflow & deadline platform managing 25 teachers across 6 departments with AI-drafted reminders — **Next.js 16, Prisma, PostgreSQL, OpenAI API**.
- **Church Attendance Platform**: Bilingual Arabic/English QR check-in and Excel import/export portal (volunteer, with Kirlos Ashraf) — **Next.js, React 19**.

## Research & Applied ML (Private, Active)

- **BirdSeye**: Automated essay scoring built on LoRA fine-tuned **Qwen3-4B** with a pre-registered 225-essay benchmark and a full-provenance human review interface.
- **Lex Suprema**: Arabic legal research over Egyptian legislation backed by a **Neo4j** knowledge graph, hybrid vector + keyword retrieval, reranking, and an article-citation validator that rejects fabricated citations.

## Engineering Stack

- **Systems & Desktop**: Rust · GTK 4 · Libadwaita · GNOME Shell / GJS · Linux / systemd · Bash
- **Web & Data**: TypeScript · Next.js · Node.js · PostgreSQL · SQLite · Neo4j
- **AI & Tooling**: Python · PyTorch / LoRA · LLM APIs · GraphRAG · Java (Android)
