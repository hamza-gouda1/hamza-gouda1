# Hamza Gouda

Software & systems engineer in Cairo (CS, MSA University — class of 2029). I build low-footprint Linux desktop & kernel tooling in **Rust**, **GTK 4 / Libadwaita**, and **C/GJS**, alongside full-stack web systems and applied AI applications with automated tests on every project. Bilingual in Arabic and English.

**Open to freelance & remote contract engineering.**  
[hraafat357@gmail.com](mailto:hraafat357@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/)

---

## Flagship Open Source

| Project | Stack | Focus |
|---|---|---|
| **[Hippocrene](https://github.com/hamza-gouda1/hippocrene)** | GJS, GLSL / Cogl, Rust, GTK 4, Libadwaita | Liquid top-bar media player for GNOME Shell 46 combining MPRIS and PulseAudio/PipeWire streams: direct-stage GLSL shaders (`0 fps` idle, `~9–10.5 MB` PSS), Arabic RTL Pango shaping, optional Rust sound-level helper, and PKCE Spotify Like/Up next queue ([Latest release](https://github.com/hamza-gouda1/hippocrene/releases/latest) · [Architecture](https://github.com/hamza-gouda1/hippocrene/blob/main/docs/ARCHITECTURE.md) · [Performance](https://github.com/hamza-gouda1/hippocrene/blob/main/docs/PERFORMANCE.md)) |
| **[Espial](https://github.com/hamza-gouda1/espial)** | Rust, MCP, GTK 4, Libadwaita, GJS, systemd | Live multi-account AI subscription quota monitor (Codex, Antigravity, Claude, Z.ai): `~2.1 MB` stripped 3-crate Rust CLI/daemon, read-only stdio MCP server with sanitization & rate limits, zero-polling GNOME Shell 45–49 extension, and SLSA-attested releases ([Latest release](https://github.com/hamza-gouda1/espial/releases/latest) · [Architecture](https://github.com/hamza-gouda1/espial/blob/main/docs/ARCHITECTURE.md) · [Agent API](https://github.com/hamza-gouda1/espial/blob/main/docs/AGENT_API.md)) |
| **[Bordeaux GNOME & Atelier Studio](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, Libadwaita, GJS, GLSL, Python | Complete GNOME 46–49 design system (`v0.4.0` Atelier v3) from top bar to GRUB/Plymouth/GDM: direct-stage zero-FBO GLSL liquid notches, metaball pours & radial SDF icon aura, native Rust Studio control center & CLI (`<1 MB` binaries), prebuilt Linux x86_64 binaries & multi-distro packaging, PyCairo cursors, architectural icons, acoustic soundscape, and 375/375 WCAG-tested contrast pairs ([Latest release](https://github.com/hamza-gouda1/bordeaux-gnome/releases/latest)) |
| **[Asusius](https://github.com/hamza-gouda1/asusius)** | Python, GTK 4, Libadwaita, systemd | ASUS TUF & ROG laptop control for Linux: GUI, CLI, GNOME Quick Settings toggle, and MCP server ([Latest release](https://github.com/hamza-gouda1/asusius/releases/latest) · [Quickstart](https://github.com/hamza-gouda1/asusius/blob/main/docs/QUICKSTART.md)) |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel, rtw89, Shell | Root-caused Realtek RTL8852CE Bluetooth/Wi-Fi coexistence stalls in `rtw89` (WL firmware rejecting 35/35 stock `SET_CX_POLICY` commands); built kernel patches (`0005`–`0007`) lifting A2DP delivery from `0–27%` to `98–100%` under 25 Mbit/s Wi-Fi load, verified mainline Linux v7.3+ firmware encodings, and shipped userspace AFH/AAC guard tooling ([Root cause](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/ROOT-CAUSE.md) · [Measurements](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/MEASUREMENTS.md)) |

## Open-Source Forks & Contributions

| Fork / Upstream | Stack | My Additions |
|---|---|---|
| **[gaze-turbo](https://github.com/hamza-gouda1/gaze-turbo)** *(fork of [GunduLabs/gaze](https://github.com/GunduLabs/gaze))* | Rust, V4L2, ONNX, D-Bus | **5 PRs merged upstream** — 4 in [`GunduLabs/gaze v0.6.0`](https://github.com/GunduLabs/gaze/releases/tag/v0.6.0) ([#1099](https://github.com/GunduLabs/gaze/pull/1099) lazy-loaded ONNX sessions & shared thread pool, [#1100](https://github.com/GunduLabs/gaze/pull/1100) zero-copy monochrome IR & scratch tensor reuse, [#1101](https://github.com/GunduLabs/gaze/pull/1101) zero-probe PipeWire V4L2 & parallel D-Bus auth checks, [#1102](https://github.com/GunduLabs/gaze/pull/1102) direct V4L2 `mmap` `GREY` IR capture + raw dark-frame fast path) plus wake pre-warm ([#1119](https://github.com/GunduLabs/gaze/pull/1119), merged on `main`). **Fork results, not v0.6.0:** on my laptop, with the fork's opt-in single-frame mode (which can skip the eye-motion check), IR unlock takes `310–318 ms` for cold-open PAM and **`165.8 ms` after suspend** using wake pre-warm, vs. `777–896 ms` on stock v0.5.3 (spikes over `2 s`); `47.4 MB` idle RAM, `8` threads, `0 B` swap ([Benchmarks and security trade-offs](https://github.com/hamza-gouda1/gaze-turbo#measured-benchmarks)) |

## Client & Private Systems

- **Wholesale Catalog & Lead System**: Arabic RTL B2B car-care platform with privacy/retention workflows and automated daily backups — **Node 22, Express 5, SQLite** (207 automated tests).
- **School Operations Dashboard**: Workflow & deadline platform managing 25 teachers across 6 departments with AI-drafted reminders — **Next.js 16, Prisma, PostgreSQL, OpenAI API**.
- **Church Attendance Platform**: Bilingual Arabic/English QR check-in and Excel import/export portal (volunteer, with Kirlos Ashraf) — **Next.js, React 19**.
- **K2501 Car Launcher**: Custom userspace Android head-unit launcher built for Allwinner K2501 automotive hardware — **Java, Android**.

## Research & Applied ML (Private, Active)

- **BirdSeye**: Automated essay scoring built on LoRA fine-tuned **Qwen3-4B** with a pre-registered 225-essay benchmark and a full-provenance human review interface.
- **Lex Suprema**: Arabic legal research over Egyptian legislation backed by a **Neo4j** knowledge graph, hybrid vector + keyword retrieval, reranking, and an article-citation validator that rejects fabricated citations.

## Engineering Stack

- **Systems & Desktop**: Rust · GTK 4 · Libadwaita · GNOME Shell / GJS · GLSL / Cogl · Linux / systemd · Bash
- **Web & Data**: TypeScript · Next.js · Node.js · PostgreSQL · SQLite · Neo4j
- **AI & Tooling**: Python · PyTorch / LoRA · LLM APIs · MCP · GraphRAG · Java (Android)
