# Hamza Gouda

Software & systems engineer in Cairo (CS, MSA University — class of 2029). I build low-footprint Linux desktop and kernel tooling in **Rust**, **GTK 4 / Libadwaita**, and **C / GJS**, alongside full-stack web systems and applied AI applications.

[Portfolio](https://hamza-gouda1.github.io) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/) · [hraafat357@gmail.com](mailto:hraafat357@gmail.com)

---

## Upstream Contributions

- **[GunduLabs/gaze](https://github.com/GunduLabs/gaze)** (Rust, V4L2, ONNX, D-Bus) — 5 PRs merged upstream (`v0.6.0` & `main`): lazy-loaded ONNX sessions & shared thread pool ([#1099](https://github.com/GunduLabs/gaze/pull/1099)), zero-copy monochrome IR & scratch tensor reuse ([#1100](https://github.com/GunduLabs/gaze/pull/1100)), zero-probe PipeWire V4L2 & parallel D-Bus auth checks ([#1101](https://github.com/GunduLabs/gaze/pull/1101)), direct V4L2 `mmap` `GREY` IR fast path ([#1102](https://github.com/GunduLabs/gaze/pull/1102)), and wake pre-warm ([#1119](https://github.com/GunduLabs/gaze/pull/1119)). Synced fork [`gaze-turbo`](https://github.com/hamza-gouda1/gaze-turbo) cuts warm PAM auth from `537.3 ms` to `325.0 ms` (single-frame) / `415.5 ms` (default) and daemon VSZ from `839.4 MiB` to `263.3 MiB` on FX608JHR ([benchmarks](https://github.com/hamza-gouda1/gaze-turbo#measured-benchmarks)).
- **[ubuntu/dash-to-dock](https://github.com/ubuntu/dash-to-dock)** (GJS, GNOME Shell) — Merged [#2817](https://github.com/ubuntu/dash-to-dock/pull/2817) fixing RTL dock-scroll workspace switching direction (`@3v1n0`); open [#2818](https://github.com/ubuntu/dash-to-dock/pull/2818) (`Fixes: #2809`) resolving overview scroll workspace direction; both merged into [XDock](https://github.com/dmzoneill-forks/xdock).
- **[gtk-rs/gtk4-rs](https://github.com/gtk-rs/gtk4-rs)** (Rust, GTK 4) — Merged [#2413](https://github.com/gtk-rs/gtk4-rs/pull/2413) fixing a Wayland `gdk::Surface::destroy` GObject refcount mismatch (`@sdroege`).
- **[fosslife/awesome-ricing](https://github.com/fosslife/awesome-ricing)** — Merged [#97](https://github.com/fosslife/awesome-ricing/pull/97) featuring Bordeaux GNOME.

## Selected Open Source

| Project | Stack | Engineering Summary |
|---|---|---|
| **[Asusius](https://github.com/hamza-gouda1/asusius)** | Rust, GTK 4, Libadwaita, systemd | Problem: legacy Python laptop control held `314 MiB` RSS and woke the dGPU from `D3cold`. Outcome: 6-crate pure-Rust rewrite (`v1.5.1`) with a `~6.2 MiB` daemon (`0.00%` idle CPU, `0` NVIDIA FDs), `38.4–44.5 MiB` PSS GUI, `forbid(unsafe_code)` `311 KiB` polkit helper, guarded MCP server, `2,549` cargo test cases (matrix & property tests) + `429` GJS checks + `105/105` headless Mutter QA ([Changelog](https://github.com/hamza-gouda1/asusius/blob/main/CHANGELOG.md) · [Releases](https://github.com/hamza-gouda1/asusius/releases)). |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel (`rtw89`), DKMS, Shell | Problem: Realtek RTL8852CE Bluetooth A2DP audio stalled under Wi-Fi load due to `35/35` stock `SET_CX_POLICY` firmware refusals. Outcome: `checkpatch --strict`-clean kernel patch series (`0001`–`0007`) and upstream `linux-wireless` RFC lifting A2DP delivery from `0–27%` to `98–100%` (`v2.0.0` DKMS, verified against mainline `v7.3+` encodings) ([Root cause](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/ROOT-CAUSE.md) · [Measurements](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/MEASUREMENTS.md)). |
| **[Bordeaux GNOME & Atelier Studio](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, Libadwaita, GJS, GLSL | Problem: theming GTK 4 / GNOME Shell 46–49 consistently across dark/light modes often breaks contrast or animation frame pacing. Outcome: `777 KiB` Rust Studio & `846 KiB` CLI with zero background daemon, direct-stage zero-FBO GLSL shaders, GNOME 49 compliance, and `378/378` WCAG 2.1 contrast pairs verified by [`tools/check.sh`](https://github.com/hamza-gouda1/bordeaux-gnome/blob/main/tools/check.sh) ([v0.4.4](https://github.com/hamza-gouda1/bordeaux-gnome/releases/tag/v0.4.4)). |
| **[Espial](https://github.com/hamza-gouda1/espial)** | Rust, MCP, GTK 4, GJS, systemd | Live multi-account AI quota monitor (`v0.3.1`): `~2.11 MiB` stripped 3-crate CLI/daemon (`0` `unsafe`, `53` crates), read-only stdio MCP server with rate limiting & sanitization, and zero-polling GNOME Shell 45–49 extension ([crates.io](https://crates.io/crates/espial) · [Architecture](https://github.com/hamza-gouda1/espial/blob/main/docs/ARCHITECTURE.md)). |
| **[Hippocrene](https://github.com/hamza-gouda1/hippocrene)** | GJS, GLSL / Cogl, Rust, GTK 4 | Liquid top-bar media player for GNOME Shell 46 (`v0.1.7`): direct-stage GLSL shaders with analytic damped springs (`0 fps` idle, `0.19%` idle CPU, `81/81` animation trace checks), Arabic RTL Pango shaping, LRCLIB synced lyrics, and `3.11 MiB` Rust audio-level helper ([Architecture](https://github.com/hamza-gouda1/hippocrene/blob/main/docs/ARCHITECTURE.md)). |

## Client & Research Systems

- **Wholesale Catalog & Lead System** *(private client)* — Arabic RTL B2B car-care platform with signed cookie/CSRF admin CRUD, dynamic WhatsApp routing, retention controls, and automated SQLite WAL backups (**Node 22, Express 5, SQLite**, 91 HTTP/SQLite tests + Playwright E2E).
- **School Operations Dashboard** *(private client)* — Workflow & deadline platform managing 25 teachers across 6 departments (**Next.js 16, Prisma, PostgreSQL, OpenAI API**).
- **Church Attendance Platform** *(private volunteer)* — Bilingual Arabic/English QR check-in and Excel import/export portal (**Next.js, React 19**).
- **K2501 Car Launcher** *(private)* — Custom Android head-unit launcher for Allwinner K2501 hardware (**Java, Android**).
- **BirdSeye** *(private research)* — Automated essay scoring on LoRA fine-tuned **Qwen3-4B** with a pre-registered 225-essay benchmark and human provenance review UI.
- **Lex Suprema** *(private research)* — Arabic legal research over Egyptian legislation combining a **Neo4j** knowledge graph, hybrid retrieval, reranking, and deterministic article-citation validation.

## Engineering Stack

- **Systems & Desktop:** Rust · GTK 4 · Libadwaita · GNOME Shell / GJS · GLSL / Cogl · Linux / `systemd` · Bash
- **Web & Data:** TypeScript · Next.js · Node.js · PostgreSQL · SQLite · Neo4j
- **AI & Tooling:** Python · PyTorch / LoRA · LLM APIs · MCP · GraphRAG · Java (Android)
