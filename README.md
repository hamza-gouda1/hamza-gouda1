# Hamza Gouda

Systems & Rust engineer in Cairo (CS, MSA University '29). I build low-footprint tools in **Rust**, **C**, **GTK 4 / Libadwaita**, and **GJS**, work on database internals, Linux kernel hardware bugs, and AI inference kernels, and ship tested full-stack web software. **Available for scoped remote contracts.**

[Portfolio](https://hamza-gouda1.github.io) · [1-Page CV (PDF)](https://hamza-gouda1.github.io/assets/Hamza_Gouda_CV.pdf) · [Upwork](https://www.upwork.com/freelancers/~012b3a81e8673146b8) · [Postmortems](https://hamza-gouda1.github.io/#writing) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/) · [hraafat357@gmail.com](mailto:hraafat357@gmail.com)

## Upstream Open-Source Contributions

### Merged (11 Code PRs + 1 Directory Listing)

- **[GunduLabs/gaze](https://github.com/GunduLabs/gaze)** (Rust, V4L2, ONNX, D-Bus) — 7 merged PRs: lazy ONNX sessions ([#1099](https://github.com/GunduLabs/gaze/pull/1099)), zero-copy IR buffers ([#1100](https://github.com/GunduLabs/gaze/pull/1100)), parallel D-Bus probes ([#1101](https://github.com/GunduLabs/gaze/pull/1101)), direct V4L2 `mmap` ([#1102](https://github.com/GunduLabs/gaze/pull/1102)), wake pre-warm ([#1119](https://github.com/GunduLabs/gaze/pull/1119)), Rust `1.101` clippy ([#1317](https://github.com/GunduLabs/gaze/pull/1317)), and zero-alloc dim IR skipping ([#1318](https://github.com/GunduLabs/gaze/pull/1318)).
- **[dreamshiftdev/dreamshift#8238](https://github.com/dreamshiftdev/dreamshift/pull/8238)** — Fixed fork undo blocking under folded chat turns via unfolded event check (`@janik-sauerbier`).
- **[gtk-rs/gtk4-rs#2413](https://github.com/gtk-rs/gtk4-rs/pull/2413)** — Preserved GObject refcount in Wayland `gdk::Surface::destroy` (`@sdroege`).
- **[gtk-rs/gtk-rs-core#2135](https://github.com/gtk-rs/gtk-rs-core/pull/2135)** — Validated D-Bus registration and subscription preconditions in `gio` (`@sdroege`).
- **[ubuntu/dash-to-dock#2817](https://github.com/ubuntu/dash-to-dock/pull/2817)** — Aligned horizontal dock-scroll workspace direction with GNOME Shell RTL (`@3v1n0`).
- **Curated Listing:** [fosslife/awesome-ricing#97](https://github.com/fosslife/awesome-ricing/pull/97) (merged).

### Active Open PRs (10 Engineering PRs)

- **WASM/JS, Coreutils & Desktop:** [wasmerio/edgejs#201](https://github.com/wasmerio/edgejs/pull/201) *(WASIX `fs` flags, V8 CI green)* · [uutils/coreutils#17553](https://github.com/uutils/coreutils/pull/17553) *(rebased by maintainer)* · [ubuntu/dash-to-dock#2818](https://github.com/ubuntu/dash-to-dock/pull/2818) *(2/2 CI)*.
- **Databases & Storage:** [valkey-io/valkey#6117](https://github.com/valkey-io/valkey/pull/6117), [#6118](https://github.com/valkey-io/valkey/pull/6118), [#6119](https://github.com/valkey-io/valkey/pull/6119) *(3 C PRs, cleared for human review)* · [tursodatabase/turso#14110](https://github.com/tursodatabase/turso/pull/14110), [#14316](https://github.com/tursodatabase/turso/pull/14316) *(Rust SQL VM & `pg_tables`, CI green)*.
- **AI Inference & Networking:** [huggingface/candle#4300](https://github.com/huggingface/candle/pull/4300) *(x86 Q5K AVX-VNNI/AVX2 matmul, LGTM)* · [seanmonstar/reqwest#3164](https://github.com/seanmonstar/reqwest/pull/3164) *(HTTP/3 0-RTT)*.
- **Directory Listings:** [Kazhnuz/awesome-gnome#229](https://github.com/Kazhnuz/awesome-gnome/pull/229) · [punkpeye/awesome-mcp-servers#22147](https://github.com/punkpeye/awesome-mcp-servers/pull/22147).

## Flagship Systems & Kernel Work

| Repository | Stack | Verified Outcome |
|---|---|---|
| **[asusius](https://github.com/hamza-gouda1/asusius)** | Rust, GTK 4, polkit, MCP | `v1.7.0`: direct `/sys` + USB HID Aura + expanded `asus-armoury` (`321 KiB` `forbid(unsafe_code)` helper, `asusd` optional), `5.55 MiB` live daemon `VmRSS` (`0` `/dev/nvidia*` FDs, `24.1–35.8 ms` PPD switch, v1.6.0 baseline), `cardwire` + legacy `supergfxd`, APT/`dnf`/`pacman`/`zypper` updates, attested `.deb`, `2,689` Rust tests, `1,025` GJS assertions, `105/105` Mutter QA ([Performance](https://github.com/hamza-gouda1/asusius/blob/main/docs/PERFORMANCE.md)). |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel (`rtw89`), DKMS | Traced `35/35` stock `SET_CX_POLICY` FW refusals; under `25 Mbit/s` Wi-Fi load lifted 5 GHz campus A2DP `0–7%` → `100%` and 2.4 GHz hotspot (TDMA override) `27%` → `98–100%` (`0` stalls; 2.4 GHz campus AP retest pending) ([Postmortem](https://hamza-gouda1.github.io/writing/rtw89-coex/)). |
| **[gaze-turbo](https://github.com/hamza-gouda1/gaze-turbo)** | Rust, V4L2, ONNX, PAM | Rebased on `v0.7.0` (`1,118` Rust tests, `0` advisories, `+11 KiB` delta); live FX608JHR `v0.7.0` 1-frame `10/10` pass, `p50 324.0 ms`, `74.0 MB` cgroup (`74.1 MB` peak), `269.7 MiB` VSZ; historical `v0.6.1` PAM default `537.3 ms` → `415.5 ms` ([Benchmarks](https://github.com/hamza-gouda1/gaze-turbo#live-on-hardware-v070-benchmark-fx608jhr-2026-12-26)). |
| **[espial](https://github.com/hamza-gouda1/espial)** | Rust, MCP, GNOME Shell | `v0.4.0` ([Release](https://github.com/hamza-gouda1/espial/releases/tag/v0.4.0) · [crates.io](https://crates.io/crates/espial)): `2.21 MiB` stripped (`0 unsafe`, `53` crates), 8 providers (Codex, Antigravity, Claude, Z.ai, OpenRouter, DeepSeek, Kimi, custom HTTPS), `97` Rust tests, read-only stdio MCP, zero timer polling. |
| **[bordeaux-gnome](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, GLSL | `v0.4.8`: `844 KiB` Studio, direct-stage GLSL (`0 fps` idle, `114/114` traces), `399/399` WCAG 2.1 contrast pairs, `31/31` repo checks + autohide dock FBO & DateMenu/scrollbar/joined-notch QA. |
| **[hippocrene](https://github.com/hamza-gouda1/hippocrene)** | GJS, GLSL, Rust PipeWire | `v0.1.8` (GNOME 46): paused `0 fps` / `0.19%` i915 render at `165 Hz` (`1.30%` whole-Shell CPU), `3.11 MiB` PipeWire helper, bounded pipe cleanup (`22/22` suites), RTL Arabic Pango lyrics. |

## Client Work & Private Research

- **Commercial Web (private):** **Fabrika v2.0** (Arabic RTL B2B catalog; Node 22, Express 5, SQLite schema v4, daily `06:00` WAL backups, 91 integration + 2 Playwright E2E tests) and **Stage Hub** (25-teacher workflow SaaS; Next.js 16, Prisma, PostgreSQL, 300 tests).
- **Applied ML / Retrieval (private):** **BirdSeye** (`Qwen3-4B` SFT/KTO LoRA essay scoring, 225-essay benchmark) and **Lex Suprema** (`Neo4j` Egyptian legal graph + hybrid vector/BM25 + indexed article-ID checks).
