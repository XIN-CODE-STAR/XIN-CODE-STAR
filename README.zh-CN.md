<h1 align="center">xin</h1>

<p align="center"><em>从裸机固件到 Agent 编排<br>具身智能 · 嵌入式系统 · 全栈软件</em></p>

<p align="center"><a href="README.md">English</a></p>

---

六层链路，每一层都跑过真机，不是仿真，也不是概念验证。

## 01 — 具身智能

感知、决策、执行闭环在物理设备上成立。

| 闭环环节 | 实现 |
|---|---|
| **感知** | I²S 麦克风采集 · VAD 切分 · SenseVoice 语音识别 |
| **决策** | 意图分类 → 任务派发 → 持久化状态机 |
| **执行** | 震动执行器（成功/失败两套节奏）· ST7789 结果渲染 |
| **回传** | 设备 → 热点 → HTTPS 网关 → Agent → 结果回到屏幕 |

固件 **4,238 行**：ST7789 驱动、点阵中文字库、带 CA 校验的 TLS 客户端、分块上传、PSRAM 支撑的 20 秒录音缓冲。

验收：**20 多条带日期的实机记录**，每条写明 commit 哈希、烧录校验是否通过、哪里坏了、以及拿设备的人确认在屏幕上看到了什么。

## 02 — 嵌入式与单片机

`ESP32-S3` · `PlatformIO` · `Arduino` · `FreeRTOS` · `C/C++`

| 方向 | 具体 |
|---|---|
| 目标平台 | ESP32-S3，16 MB Flash / 8 MB PSRAM，双核，原生 USB |
| 外设 | SPI 驱动 ST7789 · I²S 数字麦克风 · GPIO 震动驱动 · UART · I²C 传感器总线 |
| 通信 | CA 固定校验的 TLS、分块 multipart 上传、热点掉线退避重连 |
| 诊断 | 板载电压探针固件、串口 trace 抓取、掉电与白屏问题隔离 |
| 工具链 | 参数化字模生成器、双配置构建矩阵、离线 UI 预览工装 |

## 03 — 硬件设计

`KiCad` · `pcbnew` 脚本 · `FPC` · `Gerber`

- 板子由**参数化 Python 脚本生成**，不是手工拖出来的——改参数、重跑、重新导出
- FPC 5 键触摸板，含半孔工艺、guard ring 与阻抗考量布线
- **13 项 DRC 违规逐条论证为设计意图**，不是批量豁免
- Gerber 与钻孔文件导出后对照工厂工艺上限逐项校核再下单

## 04 — Agent 运行时与系统软件

`Rust` · `Go` · `Python` · `TypeScript` · `SQLite`

### OpenPanda — 第二贡献者
`上游 157 次提交`，仅次于项目作者的 1,260 次。

| 模块 | 做了什么 |
|---|---|
| Windows 沙箱 | Agent 子进程的原生沙箱；并发读者下仍然安全的文件写入 |
| fail-closed 授权 | 权限与沙箱检查在语义模糊时拒绝，而不是往下放行 |
| 执行租约 | 运行时租约保证共享工作树只有一个属主；运行死掉时自己报告原因 |
| Web 控制台 | 以验收结论为先的报告、会话轨、首次运行引导、附件选择器 |

### agentOS — Agent 原生 Linux 运行时
**91,626 行**，Rust / Python / TypeScript。217 个测试全绿、5 篇 ADR、一套身份与特权架构，以及「Agent 永远没有最终批准权」的会话批准模型。

## 05 — 全栈产品

`Tauri 2` · `Spring Boot` · `Vue 3` · `React 19` · `Astro` · `微信小程序` · `PostgreSQL` · `Redis`

### open-aigc — 本地优先的 AI 创作工作台
**114k 行**（Rust 76k + Vue 38k）。六边形架构，资产写入走 staging → SHA-256 → 原子落库，长任务重启可续。完整门禁：`eslint --max-warnings 0`、`vue-tsc`、Vitest、`cargo fmt`、`clippy -D warnings`。94 次提交，MIT。

### crab — 已交付的全栈产品
**67k 行**：Spring Boot API（22k）、微信小程序（27k）、Astro 博客（16k）、Python 视觉服务。systemd + nginx + PostgreSQL 备份计划 + 预发布测试计划 + 软件著作权材料。

## 06 — 视觉、自动化与攻防

`OpenCV` · `dxcam` · `Playwright` · `PaddleOCR` · `Python`

| 能力 | 结果 |
|---|---|
| 桌面视觉轮询 | 扫描 **142 ms → 7 ms**；`dxcam` 抓帧约 0.8 ms；空闲轮询约 139 圈/秒 |
| 两段式匹配 | 先用 1/3 缩略图粗筛，再跑完整模板匹配；点击是验证过的，不是打完就算 |
| 本地 MCP 服务器 | **7 个 stdio server**：Obsidian 仓库、联网搜索、摄像头、SQL、MongoDB、Redis、微信 + pgvector |
| 授权安全评估 | 信息收集、端口扫描、DNS 枚举、凭据泄露验证、漏洞验证，然后打 HSTS 与加固补丁复测 |

## 项目索引

| 项目 | 层 | 规模 | 可见性 |
|---|---|---|---|
| OpenPanda | Agent 运行时 | 上游 157 commits | 公开 |
| open-aigc | 桌面端 | 114k 行 | 公开 |
| wechat-red-packet-cv-helper | 视觉 | 142→7 ms | 公开 |
| agentOS | 运行时 / OS | 91,626 行 | 私有 |
| crab | 全栈产品 | 67k 行 | 私有 |
| ESP32-S3 语音控制台 | 固件 | 4,238 行 | 私有 |
| FPC 触摸板 | 硬件 | Gerber 已出 | 私有 |
| MCP 服务器 | 工具链 | 7 个 | 私有 |

## 工程基线

- **决策落纸。** agentOS 有 5 篇 ADR，覆盖运行时、computer-use、模型网关、UI 框架、权限引擎。
- **测试是合并门槛。** agentOS 217 个；open-aigc 有完整前端 + Rust 门禁；小工具也有单元测试。
- **动硬件必须留证据。** 每次烧录都有带日期的记录：commit、校验结果、人的确认。
- **安全默认拒绝。** 默认拒绝，由 Agent 之外的机制批准，而不是靠提示词让模型「注意安全」。

## 正在做

- 收紧 Agent 与宿主机器之间的边界：沙箱逃逸面、租约过期、一次被拒绝的授权在对话记录里应该长什么样
- 语音控制台的弱网生存能力：重连目标、热点掉线、静置状态下那个尚未定位根因的白屏
