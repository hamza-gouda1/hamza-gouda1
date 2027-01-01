# Hamza Gouda

Systems, Rust, and full-stack engineer in Cairo (CS, MSA University '29). I fix tough Linux, performance, and reliability bugs, build fast low-memory Rust tools, and ship tested bilingual web software for clients — from stopping Bluetooth audio dropouts under heavy Wi-Fi and cutting Linux face-unlock time by more than half, to shipping two paid web platforms (393 automated tests) and landing 11 merged fixes in upstream open-source projects. **Available for scoped remote contracts.**

**Core Tracks:** **Systems & Linux** (`Rust`, `C`, `rtw89`, `GTK 4`, `V4L2`) · **Databases & AI Infra** (`Valkey`, `Turso`, `PostgreSQL`, `SQLite`, `Candle`, `MCP`) · **Full-Stack Web** (`TypeScript`, `Next.js`, `Node`, `PostgreSQL`, `Playwright`)

[Portfolio](https://hamza-gouda1.github.io) · [1-Page CV (PDF)](https://hamza-gouda1.github.io/assets/Hamza_Gouda_CV.pdf) · [Upwork](https://www.upwork.com/freelancers/~012b3a81e8673146b8) · [Postmortems](https://hamza-gouda1.github.io/#writing) · [LinkedIn](https://www.linkedin.com/in/hamzagouda/) · [hraafat357@gmail.com](mailto:hraafat357@gmail.com)

## Upstream Open-Source Contributions

### Merged (11 Code PRs + 1 Directory Listing)

- **[GunduLabs/gaze](https://github.com/GunduLabs/gaze)** (Rust, V4L2, ONNX, D-Bus) — 7 merged PRs: lazy ONNX sessions ([#1099](https://github.com/GunduLabs/gaze/pull/1099)), zero-copy IR buffers ([#1100](https://github.com/GunduLabs/gaze/pull/1100)), parallel D-Bus probes ([#1101](https://github.com/GunduLabs/gaze/pull/1101)), direct V4L2 `mmap` ([#1102](https://github.com/GunduLabs/gaze/pull/1102)), wake pre-warm ([#1119](https://github.com/GunduLabs/gaze/pull/1119)), Rust `1.101` clippy ([#1317](https://github.com/GunduLabs/gaze/pull/1317)), and zero-alloc dim IR skipping ([#1318](https://github.com/GunduLabs/gaze/pull/1318)).
- **[dreamshiftdev/dreamshift#8238](https://github.com/dreamshiftdev/dreamshift/pull/8238)** — Fixed fork undo blocking under folded chat turns via unfolded event check (`@janik-sauerbier`).
- **[gtk-rs/gtk4-rs#2413](https://github.com/gtk-rs/gtk4-rs/pull/2413)** — Preserved GObject refcount in Wayland `gdk::Surface::destroy` (`@sdroege`).
- **[gtk-rs/gtk-rs-core#2135](https://github.com/gtk-rs/gtk-rs-core/pull/2135)** — Validated D-Bus registration and subscription preconditions in `gio` (`@sdroege`).
- **[ubuntu/dash-to-dock#2817](https://github.com/ubuntu/dash-to-dock/pull/2817)** — Aligned horizontal dock-scroll workspace direction with GNOME Shell RTL (`@3v1n0`).
- **Curated Listing:** [fosslife/awesome-ricing#97](https://github.com/fosslife/awesome-ricing/pull/97) (merged).

### Active Open PRs (11 Engineering PRs)

- **CLI, WASM/JS, Coreutils & Desktop:** [prooflinedev/cli#230](https://github.com/prooflinedev/cli/pull/230) *(Clerk refresh CAS/`flock` race, 706 tests)* · [wasmerio/edgejs#201](https://github.com/wasmerio/edgejs/pull/201) *(WASIX `fs` flags, V8 CI green)* · [uutils/coreutils#17553](https://github.com/uutils/coreutils/pull/17553) *(rebased, 102/102 CI green)* · [ubuntu/dash-to-dock#2818](https://github.com/ubuntu/dash-to-dock/pull/2818) *(2/2 CI)*.
- **Databases & Storage:** [valkey-io/valkey#6117](https://github.com/valkey-io/valkey/pull/6117), [#6118](https://github.com/valkey-io/valkey/pull/6118), [#6119](https://github.com/valkey-io/valkey/pull/6119) *(3 C PRs, cleared for human review)* · [tursodatabase/turso#14110](https://github.com/tursodatabase/turso/pull/14110), [#14316](https://github.com/tursodatabase/turso/pull/14316) *(Rust SQL VM & `pg_tables`, CI green)*.
- **AI Inference & Networking:** [huggingface/candle#4300](https://github.com/huggingface/candle/pull/4300) *(x86 Q5K AVX-VNNI/AVX2 matmul, LGTM)* · [seanmonstar/reqwest#3164](https://github.com/seanmonstar/reqwest/pull/3164) *(HTTP/3 0-RTT)*.
- **Directory Listings:** [Kazhnuz/awesome-gnome#229](https://github.com/Kazhnuz/awesome-gnome/pull/229) · [punkpeye/awesome-mcp-servers#22147](https://github.com/punkpeye/awesome-mcp-servers/pull/22147).

## Flagship Systems & Kernel Work

| Repository | Stack | Verified Outcome |
|---|---|---|
| **[asusius](https://github.com/hamza-gouda1/asusius)** | Rust, GTK 4, polkit, MCP | `v1.9.0`: `5.97 MiB` live daemon (`0` dGPU FDs) · `208.2 → 20.23 MiB` GUI heap · `2,734` Rust + `1,028` GJS tests ([Performance](https://github.com/hamza-gouda1/asusius/blob/main/docs/PERFORMANCE.md)) |
| **[rtl8852ce-bt-coex](https://github.com/hamza-gouda1/rtl8852ce-bt-coex)** | Linux Kernel (`rtw89`), DKMS | `35/35` FW refusals traced · `5 GHz` A2DP `0–7%` → `100%` ([Postmortem](https://hamza-gouda1.github.io/writing/rtw89-coex/)) |
| **[gaze-turbo](https://github.com/hamza-gouda1/gaze-turbo)** | Rust, V4L2, ONNX, PAM | `7` merged upstream PRs · `p50 327.1 ms` PAM / `323.0 ms` CLI (`406.3 ms` 2-frame; vs `806.7 ms` stock) · `66.5 MB` cgroup ([Benchmarks](https://github.com/hamza-gouda1/gaze-turbo#live-3-way-on-hardware-ab-v070-fx608jhr-2027-01-01)) |
| **[espial](https://github.com/hamza-gouda1/espial)** | Rust, MCP, GNOME Shell | `v0.5.0`: `2.51 MiB` (`0 unsafe`) · `8` providers, token analytics & MCP ([crates.io](https://crates.io/crates/espial)) |
| **[bordeaux-gnome](https://github.com/hamza-gouda1/bordeaux-gnome)** | Rust, GTK 4, GLSL | `v0.4.9`: `0 fps` idle GLSL · `399/399` WCAG AA pairs ([Release](https://github.com/hamza-gouda1/bordeaux-gnome/releases/tag/v0.4.9)) |
| **[hippocrene](https://github.com/hamza-gouda1/hippocrene)** | GJS, GLSL, Rust PipeWire | `v0.1.9`: `0.19%` i915 paused (`165 Hz`) · `287 KiB` Rust PipeWire helper (no FFT) ([Release](https://github.com/hamza-gouda1/hippocrene/releases/tag/v0.1.9)) |

## Client Work & Private Research

- **Commercial Web (private):** **Fabrika v2.0** (Arabic RTL B2B catalog; Node 22, Express 5, SQLite schema v4, daily `06:00` WAL backups, 91 integration + 2 Playwright E2E tests) and **Stage Hub** (school operations SaaS serving 25+ staff across 6 departments; Next.js 16, Prisma, Neon PostgreSQL, 300 Vitest tests).
- **Applied ML / Retrieval (private):** **BirdSeye** (pre-publication 8 GiB consumer-GPU essay-scoring architecture using frozen 4B/9B linear probing, GPG AES-256 sealed holdouts, 7 mutation-tested SQLite invariants, 4,129 passing tests) and **Lex Suprema** (Phase 3 local-first Arabic legal grounding workbench on single-PostgreSQL bitemporal evidence bundles + SQLite WAL, 9-stage SSE orchestrator, 7-tuple + Ed25519 gates, 1,312 Python tests).
