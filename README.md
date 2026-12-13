# Hamza Gouda

Software & systems engineer in Cairo (CS, MSA University — class of 2029). I build low-footprint Linux desktop & kernel tooling in **Rust**, **GTK 4 / Libadwaita**, and **C/GJS**, alongside full-stack web systems and applied AI applications with automated tests on every project. Bilingual in Arabic and English.

**Open to freelance & remote contract engineering.**

**[Portfolio](https://hamza-gouda1.github.io)** · [hraafat357@gmail.com](mailto:hraafat357@gmail.com) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/)

---

## Flagship Open Source

| Project | Stack | Focus |
|---|---|---|
| **[Hippocrene](https://github.com/hamza-gouda1/hippocrene)** | GJS, GLSL / Cogl, Rust, GTK 4, Libadwaita | Liquid top-bar media player for GNOME Shell 46 combining MPRIS and PulseAudio/PipeWire streams: direct-stage GLSL shaders with analytic damped springs (`0 fps` idle · `0.19%` idle CPU, `81/81` animation trace checks, zero-leak disable teardown), Arabic RTL Pango shaping, LRCLIB time-synced lyrics, stripped `3.11 MiB` Rust sound-level helper, and PKCE Spotify Like/Up next queue ([v0.1.7](https://github.com/hamza-gouda1/hippocrene/releases/tag/v0.1.7) · [Architecture](https://github.com/hamza-gouda1/hippocrene/blob/main/docs/ARCHITECTURE.md) · [Performance](https://github.com/hamza-gouda1/hippocrene/blob/main/docs/PERFORMANCE.md)) |
| **[Espial](https://github.com/hamza-gouda1/espial)** | Rust, MCP, GTK 4, Libadwaita, GJS, systemd | Live multi-account AI subscription quota monitor (Codex, Antigravity, Claude, Z.ai): `~2.11 MiB` stripped 3-crate Rust CLI/daemon (`0` `unsafe`, `53` crates), `espial doctor`, hardened read-only stdio MCP server with sanitization & rate limits, zero-polling GNOME Shell 45–49 extension, and SLSA-attested + EGO release archives ([v0.3.1](https://github.com/hamza-gouda1/espial/releases/tag/v0.3.1) · [crates.io](https://crates.io/crates/espial) · [Glama](https://glama.ai/mcp/servers/hamza-gouda1/espial) · [mcpservers.org](https://mcpservers.org/servers/hamza-gouda1/espial) · [Architecture](https://github.com/hamza-gouda1/espial/blob/main/docs/ARCHITECTURE.md) · [Agent API](https://github.com/hamza-gouda1/espial/blob/main/docs/AGENT_API.md)) |
| **[Bordeaux GNOME & Atelier Studio](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, Libadwaita, GJS, GLSL, Python | Complete GNOME 46–49 design system (`v0.4.4` Atelier, featured in [awesome-ricing](https://github.com/fosslife/awesome-ricing/pull/97)) from top bar to GRUB/Plymouth/GDM: direct-stage zero-FBO GLSL liquid notches, metaball pours & radial SDF icon aura, GNOME 49 API compliance, native Rust Studio (`777 KiB`) & CLI (`846 KiB`) with zero daemon, `378/378` WCAG 2.1 contrast pairs, `38/38` headless liquid-motion frame-trace QA checks, SLSA-attested releases & multi-distro packaging (Nix, Arch, Deb, RPM, Flatpak) ([v0.4.4](https://github.com/hamza-gouda1/bordeaux-gnome/releases/tag/v0.4.4)) |
| **[Asusius](https://github.com/hamza-gouda1/asusius)** | Rust, GTK 4, Libadwaita, MCP, systemd | ASUS TUF & ROG laptop control for Linux in 100% pure Rust (`v1.5.1`): 6-crate workspace with daemon (`~6.2 MiB` RSS, `0.00%` idle CPU, `0` NVIDIA FDs), 21-page Bordeaux Precision Instrument Panel GTK4/Libadwaita GUI (`~38.4–44.5 MiB` PSS replacing `314 MiB` Python), `forbid(unsafe_code)` `311 KiB` polkit helper, custom power presets, AC/battery auto refresh rate, battery efficiency & wear analytics, interactive rule simulator, GNOME Quick Settings toggle, D3cold-safe telemetry + Wake-Culprit Detector, Happy Eyeballs dual-stack APT preflight, Official MCP Registry server, `2,549` Rust tests + `429` GJS checks + `105/105` headless Mutter QA, and SLSA-attested release archives ([Changelog (`v1.5.1`)](https://github.com/hamza-gouda1/asusius/blob/main/CHANGELOG.md) · [Releases](https://github.com/hamza-gouda1/asusius/releases) · [PyPI](https://pypi.org/project/asusius/) · [Glama](https://glama.ai/mcp/servers/hamza-gouda1/asusius) · [mcpservers.org](https://mcpservers.org/servers/hamza-gouda1/asusius) · [Serverdex (#2/445 · Grade A)](https://serverdex.io/server/io-github-hamza-gouda1-asusius) · [mcprush (Grade A)](https://mcprush.com/hamza-gouda1/asusius-mcp) · [Quickstart](https://github.com/hamza-gouda1/asusius/blob/main/docs/QUICKSTART.md)) |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel, rtw89, DKMS, Shell | Root-caused Realtek RTL8852CE Bluetooth/Wi-Fi coexistence stalls in `rtw89` (`35/35` stock `SET_CX_POLICY` firmware refusals); `checkpatch --strict`-clean kernel patches (`0001`–`0007`) + standalone upstream `linux-wireless` RFC lifting A2DP from `0–27%` to `98–100%` (`0` stalls on live 2.4 GHz 40 MHz & 5 GHz under 25 Mbit/s load), DKMS `v2.0.0`, verified mainline Linux `v7.3+` encodings, and userspace AFH/AAC tooling ([v2.0.0](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/releases/tag/v2.0.0) · [Root cause](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/ROOT-CAUSE.md) · [Measurements](https://github.com/hamza-gouda1/rtl8852ce-bt-coex/blob/main/docs/MEASUREMENTS.md)) |

## Open-Source Forks & Contributions

| Fork / Upstream | Stack | My Additions |
|---|---|---|
| **[gaze-turbo](https://github.com/hamza-gouda1/gaze-turbo)** *(fork of [GunduLabs/gaze](https://github.com/GunduLabs/gaze))* | Rust, V4L2, ONNX, D-Bus | **5 PRs merged upstream** — 4 in [`GunduLabs/gaze v0.6.0`](https://github.com/GunduLabs/gaze/releases/tag/v0.6.0) ([#1099](https://github.com/GunduLabs/gaze/pull/1099) lazy-loaded ONNX sessions & shared thread pool, [#1100](https://github.com/GunduLabs/gaze/pull/1100) zero-copy monochrome IR & scratch tensor reuse, [#1101](https://github.com/GunduLabs/gaze/pull/1101) zero-probe PipeWire V4L2 & parallel D-Bus auth checks, [#1102](https://github.com/GunduLabs/gaze/pull/1102) direct V4L2 `mmap` `GREY` IR capture + raw dark-frame fast path) plus wake pre-warm ([#1119](https://github.com/GunduLabs/gaze/pull/1119), merged on `main`). Synced with [`GunduLabs/gaze v0.6.1`](https://github.com/GunduLabs/gaze/releases/tag/v0.6.1) ([v0.6.1-turbo.1](https://github.com/hamza-gouda1/gaze-turbo/releases/tag/v0.6.1-turbo.1) release); freshly measured post-`v0.6.1` FX608JHR IR benchmarks: `325.0 ms` PAM single-frame / `415.5 ms` PAM default (vs `537.3 ms` stock `v0.6.1`), `323.0 ms` warm CLI p50, and `263.3 MiB` daemon VSZ (vs `839.4 MiB` stock), with `23/23` `gaze doctor` checks ([Benchmarks and security trade-offs](https://github.com/hamza-gouda1/gaze-turbo#measured-benchmarks)) |
| **GNOME / GTK & Community** | Rust, GTK 4, GJS, GitHub | Merged [`gtk-rs/gtk4-rs#2413`](https://github.com/gtk-rs/gtk4-rs/pull/2413) (`gdk::Surface::destroy` Wayland GObject refcount fix, merged by `@sdroege`); merged [`fosslife/awesome-ricing#97`](https://github.com/fosslife/awesome-ricing/pull/97) (`Bordeaux GNOME`); two `dash-to-dock` fixes ([`#2817`](https://github.com/ubuntu/dash-to-dock/pull/2817), [`#2818`](https://github.com/ubuntu/dash-to-dock/pull/2818)) merged in [`XDock`](https://github.com/dmzoneill-forks/xdock); open upstream PRs in [`ubuntu/dash-to-dock#2816–2818`](https://github.com/ubuntu/dash-to-dock/pull/2816) |

## Client & Private Systems

- **Wholesale Catalog & Lead System**: Arabic RTL B2B car-care platform with signed cookie/CSRF admin CRUD, dynamic WhatsApp routing, privacy/retention workflows, and automated daily WAL backups — **Node 22, Express 5, SQLite** (91 behavioral HTTP/SQLite tests + Playwright Chromium E2E in CI).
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
