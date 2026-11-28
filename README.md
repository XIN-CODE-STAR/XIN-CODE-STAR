<h1 align="center">xin</h1>

<p align="center"><em>Local-first desktop software · Tauri + Rust + computer vision</em></p>

<p align="center"><a href="README.zh-CN.md">简体中文</a></p>

---

I build software that runs on the machine in front of you. Three concerns keep showing up in my work: apps that keep your data on your own disk instead of someone else's bucket, vision pipelines that have to answer in single-digit milliseconds, and automation that stops at the line where it would start taking something that isn't mine.

## Selected work

### [open-aigc](https://github.com/XIN-CODE-STAR/open-aigc) — a local-first AI creation workbench

`Tauri 2` · `Rust` · `Vue 3` · `TypeScript` · `SQLite`

Chat, image generation, an infinite canvas and a prompt library in one desktop app, with every generated file landing in a managed local asset store rather than an opaque cache.

- Hexagonal layout — `domain` / `application` / `ports` / `adapters` / `ipc` — so provider adapters and SQLite repositories can be swapped without touching the agent core
- Asset writes go **staging → SHA-256 verification → atomic commit**, with a quarantine path when verification fails
- Long-running generations persist their state; a restart resumes the task instead of dropping it
- The gate is real: `eslint --max-warnings 0`, `vue-tsc --noEmit`, Vitest, `cargo fmt --check`, `clippy -D warnings`

94 commits · MIT

### [wechat-red-packet-cv-helper](https://github.com/XIN-CODE-STAR/wechat-red-packet-cv-helper) — a 20× faster desktop vision loop

`Python` · `OpenCV` · `dxcam` · `PyAutoGUI`

A single-file Windows automation sample that finds a red packet on screen and opens it. The clicking is trivial; the latency budget is the actual problem.

| | naive version | current |
|---|---|---|
| one scan | 142 ms | **7 ms** |
| frame capture | `mss` screenshot | `dxcam` background grab, ~0.8 ms |
| idle polling rate | ~7 loops/s | **~139 loops/s** |

- Two-stage coarse-to-fine match: a 1/3 downscale gate rejects empty frames before the full template match runs
- Clicks are verified rather than fired and forgotten — the button is re-clicked until it disappears, because the client swallows clicks during the popup fade-in
- Explicit state machine `IDLE → OPENING → CLICKING → OPENED`, with the per-stage latency breakdown printed for every capture, so a slow loop names its own bottleneck

### [taobao](https://github.com/XIN-CODE-STAR/taobao) — a checkout assistant that refuses to go further

`Python` · `Playwright`

Reuses your existing local Chrome profile, waits for a target timestamp, submits the order — then stops on the payment page and hands control back to you.

- No captcha, slider, SMS or login bypass. No stored credentials. No automatic payment
- Two strategies: click the already-open confirm button, or refresh → select all → checkout → submit
- Logs steps and timings only — never cookies, tokens or page screenshots

## Stack

| Area | What I reach for |
|---|---|
| Desktop | Tauri 2, Rust, Vue 3, React 19, TypeScript |
| Backend | Spring Boot, Node.js, PostgreSQL, Redis |
| Vision & automation | OpenCV, dxcam, PyAutoGUI, Playwright, PaddleOCR |
| Infrastructure | Linux, systemd, nginx, Docker |
| Hardware | KiCad, ESP32-S3, FPC |

## Currently

- Making a self-hosted agent runtime trustworthy — every privileged action passes a security gate, and the agent never holds the final approval
- Running a full-stack product on my own server: API, admin console, mini program, blog and a Python vision service behind one nginx, with PostgreSQL backup and pre-release test plans
- Building a multimodal eldercare platform — camera streams, a digital-twin dashboard and a robot dog under one control plane

## Elsewhere

Following [OpenPanda](https://github.com/Xustalis/OpenPanda) — a self-hosted P2P mesh that dispatches work across agent CLIs and edge devices.
