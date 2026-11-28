<div align="center">

<img src="assets/banner.svg" width="100%" alt="xin — agent runtimes, desktop software, computer vision, embedded systems" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2600&pause=900&color=58A6FF&center=true&vCenter=true&width=660&height=36&lines=Agent+runtime+engineering;Tauri+%2F+Rust+%2F+Vue+desktop+apps;Computer+vision+at+millisecond+latency;Embedded+and+embodied+systems" alt="Focus areas" />

<img src="https://skillicons.dev/icons?i=rust,go,ts,vue,react,python,java,postgres,redis,docker,linux,git&theme=dark" alt="Stack" />

<table>
  <tr>
    <td align="center" width="25%"><h3>157</h3><sub>commits upstream</sub></td>
    <td align="center" width="25%"><h3>#2</h3><sub>contributor rank</sub></td>
    <td align="center" width="25%"><h3>114k</h3><sub>lines shipped</sub></td>
    <td align="center" width="25%"><h3>20×</h3><sub>latency gain</sub></td>
  </tr>
</table>

<a href="README.zh-CN.md">简体中文</a>

</div>

---

## 01 — Agent Runtime

### [OpenPanda](https://github.com/Xustalis/OpenPanda) — second-largest contributor

`Go` · `Preact` · `TypeScript` · `Python` · `SQLite`

<img src="https://img.shields.io/github/stars/Xustalis/OpenPanda?style=flat-square&label=stars&color=58a6ff" alt="stars" /> <img src="https://img.shields.io/badge/commits-157-3fb950?style=flat-square" alt="157 commits" /> <img src="https://img.shields.io/badge/rank-2nd%20of%206-8957e5?style=flat-square" alt="rank" />

A self-hosted P2P mesh that dispatches work across agent CLIs and edge devices. **157 commits upstream** — second only to the project author's 1,260.

| Module | Contribution |
|---|---|
| **Windows sandbox** | Native sandbox for agent-spawned processes; file writes that stay safe under concurrent readers |
| **Fail-closed consent** | Permission and sandbox gates that deny on ambiguity rather than fall through |
| **Execution leases** | Runtime leases enforcing a single owner per shared working tree; dead runs report their own cause |
| **Web console** | Verdict-first reporting, session rail, first-run tour, attachment picker |

Also authored the 44 KB technical defence document behind it — 15 chapters tracing a single request from intent classification through the task state machine to delivery.

## 02 — Desktop Software

### [open-aigc](https://github.com/XIN-CODE-STAR/open-aigc) — local-first AI creation workbench

`Tauri 2` · `Rust` · `Vue 3` · `TypeScript` · `SQLite`

<img src="https://img.shields.io/github/stars/XIN-CODE-STAR/open-aigc?style=flat-square&label=stars&color=58a6ff" alt="stars" /> <img src="https://img.shields.io/github/last-commit/XIN-CODE-STAR/open-aigc?style=flat-square&label=last%20commit" alt="last commit" /> <img src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square" alt="MIT" />

**114k lines** — 76k Rust, 38k Vue. Chat, image generation, an infinite canvas and a prompt library in one desktop app, with every generated file landing in a managed local asset store instead of an opaque cache.

- Hexagonal layout — `domain` / `application` / `ports` / `adapters` / `ipc` — so provider adapters and SQLite repositories swap without touching the agent core
- Asset writes go **staging → SHA-256 verification → atomic commit**, with a quarantine path when verification fails
- Long-running generations persist their state; a restart resumes instead of dropping the task
- The gate is real: `eslint --max-warnings 0`, `vue-tsc --noEmit`, Vitest, `cargo fmt --check`, `clippy -D warnings`

## 03 — Computer Vision

### [wechat-red-packet-cv-helper](https://github.com/XIN-CODE-STAR/wechat-red-packet-cv-helper) — a 20× faster desktop vision loop

`Python` · `OpenCV` · `dxcam` · `PyAutoGUI`

<img src="https://img.shields.io/badge/scan-142ms%20%E2%86%92%207ms-3fb950?style=flat-square" alt="142 to 7 ms" /> <img src="https://img.shields.io/badge/polling-139%20loops%2Fs-58a6ff?style=flat-square" alt="polling rate" /> <img src="https://img.shields.io/github/last-commit/XIN-CODE-STAR/wechat-red-packet-cv-helper?style=flat-square&label=last%20commit" alt="last commit" />

| | naive version | current |
|---|---|---|
| one scan | 142 ms | **7 ms** |
| frame capture | `mss` screenshot | `dxcam` background grab, ~0.8 ms |
| idle polling rate | ~7 loops/s | **~139 loops/s** |

Two-stage coarse-to-fine matching — a 1/3-downscale gate rejects empty frames before the full template match runs. Clicks are verified rather than fired and forgotten, and an explicit `IDLE → OPENING → CLICKING → OPENED` state machine prints its own per-stage latency breakdown.

## 04 — Embedded & Hardware

`MCU / SoC` · `C/C++` · `RTOS` · `bare metal` · `HAL` · `KiCad`

| Area | Detail |
|---|---|
| **Drivers** | Register-level through HAL: SPI displays, I²S digital microphones, GPIO actuators, UART, I²C sensor buses |
| **Comms** | CA-pinned TLS, chunked multipart upload, backoff reconnect, custom framed serial protocols |
| **Real-time** | Task priority partitioning, double-buffered audio queues, interrupt and DMA coordination |
| **Reliability** | Watchdog, power-loss recovery, layer-by-layer isolation of blank-screen and display-corruption faults |
| **Hardware** | Boards generated from parametric scripts rather than hand-drawn; FPC and half-hole processes; Gerber and drill export checked against fab limits before ordering |

## 05 — Embodied AI

Perception, decision and action closed on a physical device — not a simulation.

| Loop stage | Implementation |
|---|---|
| **Sense** | Audio capture → VAD segmentation → speech recognition |
| **Decide** | Intent classification → agent dispatch → persistent task state machine |
| **Act** | Haptic actuator with distinct confirm and failure rhythms; on-device screen rendering |
| **Report** | Device → network → HTTPS gateway → agent → result back on the screen |

The hard part is not the model call. It is making the loop survive a dropped hotspot, a power loss mid-task, and a display that fails without telling you why.

## Engineering baseline

- **Decisions are written down.** Architecture decision records covering runtime, computer-use, model gateway, UI framework and the permission engine.
- **Tests gate the merge.** A full frontend and Rust gate on the desktop app; unit tests on the smaller tools.
- **Security fails closed.** Denied by default, approved from outside the agent, never by asking the model to behave.

## Currently

- Hardening the agent-to-machine boundary: sandbox escape surfaces, lease expiry, how a denied consent should read in the transcript
- Extending the same runtime down to embedded devices, where the network is unreliable and the failure mode is physical

<div align="center">

<img src="https://komarev.com/ghpvc/?username=XIN-CODE-STAR&style=flat-square&color=58a6ff&label=profile+views" alt="profile views" />

</div>
