<h1 align="center">xin</h1>

<p align="center"><em>Bare metal to agent orchestration.<br>Embodied AI · Embedded systems · Full-stack software</em></p>

<p align="center"><a href="README.zh-CN.md">简体中文</a></p>

---

Six layers. All of them shipped, all of them running on hardware I can point at.

## 01 — Embodied AI

Perception, decision and action closed on a physical device. Not a simulation, not a demo reel.

| Loop stage | Implementation |
|---|---|
| **Sense** | I²S microphone capture · VAD segmentation · SenseVoice ASR |
| **Decide** | Intent classification → agent dispatch → persistent task state machine |
| **Act** | Haptic actuator with distinct confirm / failure rhythms · on-device LCD result rendering |
| **Report** | Device → hotspot → HTTPS gateway → agent → result back on screen |

Firmware: **4,238 lines** — display driver, dot-matrix CJK font renderer, TLS client with CA validation, chunked upload, external-memory-backed 20-second audio buffer.

Verification: **20+ dated acceptance records**, each naming the commit hash, whether flash verification passed, what broke, and what the person holding the device confirmed on screen.

## 02 — Embedded & MCU

`MCU / SoC` · `C/C++` · `RTOS` · `bare metal` · `HAL`

| Area | Detail |
|---|---|
| Platform | Multi-core MCU / SoC with external flash and PSRAM, native USB, real-time constraints |
| Drivers | Register-level through HAL: SPI display, I²S digital microphone, GPIO actuators, UART, I²C sensor bus |
| Comms | CA-pinned TLS, chunked multipart upload, backoff reconnect, custom framed serial protocol |
| Real-time | Task priority partitioning, double-buffered audio queues, interrupt and DMA coordination |
| Reliability | Watchdog, power-loss recovery, layer-by-layer isolation of blank-screen and display-corruption faults |
| Tooling | Parametric font bitmap generation, dual-config build matrix, offline UI preview harness |

## 03 — Hardware

`KiCad` · `pcbnew scripting` · `FPC` · `Gerber`

- Boards generated from **parametric Python scripts**, not hand-drawn — change a parameter, regenerate, re-export
- FPC 5-key touch panel with half-hole process, guard ring and impedance-aware routing
- **13 DRC violations argued one by one as design intent**, not waived in bulk
- Gerber and drill files exported and verified against fab capability limits before ordering

## 04 — Agent Runtime & Systems

`Rust` · `Go` · `Python` · `TypeScript` · `SQLite`

### OpenPanda — second-largest contributor
`157 commits upstream`, behind only the project author's 1,260.

| Module | Contribution |
|---|---|
| Windows sandbox | Native sandbox for agent-spawned processes; file writes safe under concurrent readers |
| Fail-closed consent | Permission and sandbox gates that deny on ambiguity rather than fall through |
| Execution leases | Runtime leases enforcing a single owner per shared working tree; dead runs self-report cause |
| Web console | Verdict-first reporting, session rail, first-run tour, attachment picker |

### agentOS — agent-native Linux runtime
**91,626 lines** across Rust, Python and TypeScript. 217 tests green, 5 ADRs, identity-and-privilege architecture, session approval model where the agent never holds final authority.

## 05 — Full-stack Product

`Tauri 2` · `Spring Boot` · `Vue 3` · `React 19` · `Astro` · `WeChat mini program` · `PostgreSQL` · `Redis`

### open-aigc — local-first AI creation workbench
**114k lines** (76k Rust + 38k Vue). Hexagonal architecture, asset writes through staging → SHA-256 → atomic commit, long-running generations that survive restart. Full gate: `eslint --max-warnings 0`, `vue-tsc`, Vitest, `cargo fmt`, `clippy -D warnings`. 94 commits, MIT.

### crab — shipped full-stack product
**67k lines**: Spring Boot API (22k), WeChat mini program (27k), Astro blog (16k), Python vision service. systemd + nginx + PostgreSQL backup plan + pre-release test plan + software copyright filing.

## 06 — Vision, Automation & Security

`OpenCV` · `dxcam` · `Playwright` · `PaddleOCR` · `Python`

| Capability | Result |
|---|---|
| Desktop vision loop | Scan **142 ms → 7 ms**; `dxcam` capture ~0.8 ms; idle polling ~139 loops/s |
| Two-stage matching | Coarse 1/3-downscale gate before full template match; clicks verified, not fired blind |
| Local MCP servers | **7 stdio servers**: Obsidian vault, live search, camera, SQL, MongoDB, Redis, WeChat + pgvector |
| Authorized assessment | Recon, port scan, DNS enumeration, credential-leak verification, exploit validation, then HSTS and hardening patches re-tested |

## Project index

| Project | Layer | Scale | Visibility |
|---|---|---|---|
| OpenPanda | Agent runtime | 157 commits upstream | public |
| open-aigc | Desktop | 114k lines | public |
| wechat-red-packet-cv-helper | Vision | 142→7 ms | public |
| agentOS | Runtime / OS | 91,626 lines | private |
| crab | Full-stack product | 67k lines | private |
| Embodied voice terminal | Firmware | 4,238 lines | private |
| FPC touch panel | Hardware | Gerber ready | private |
| MCP servers | Tooling | 7 servers | private |

## Engineering baseline

- **Decisions are written down.** 5 ADRs in agentOS covering runtime, computer-use, model gateway, UI framework, permission engine.
- **Tests gate the merge.** 217 in agentOS; full frontend + Rust gate in open-aigc; unit tests in the smaller tools.
- **Physical changes carry evidence.** Every firmware flash gets a dated record with commit, verification result and human confirmation.
- **Security fails closed.** Denied by default, approved from outside the agent, never by asking the model to behave.

## Currently

- Hardening the agent-to-machine boundary: sandbox escape surfaces, lease expiry, how a denied consent should read in the transcript
- Network resilience on the voice console: reconnect targets, hotspot drops, an unresolved white-screen under static load
