<div align="center">

<img src="assets/banner.svg" width="100%" alt="xin — Agent 运行时、桌面软件、计算机视觉、嵌入式系统" />

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=21&duration=2600&pause=900&color=58A6FF&center=true&vCenter=true&width=660&height=36&lines=Agent+runtime+engineering;Tauri+%2F+Rust+%2F+Vue+desktop+apps;Computer+vision+at+millisecond+latency;Embedded+and+embodied+systems" alt="Focus areas" />

<img src="https://skillicons.dev/icons?i=rust,go,ts,vue,react,python,java,postgres,redis,docker,linux,git&theme=dark" alt="Stack" />

<table>
  <tr>
    <td align="center" width="25%"><h3>157</h3><sub>上游提交</sub></td>
    <td align="center" width="25%"><h3>#2</h3><sub>贡献者排名</sub></td>
    <td align="center" width="25%"><h3>114k</h3><sub>交付代码行</sub></td>
    <td align="center" width="25%"><h3>20×</h3><sub>延迟优化</sub></td>
  </tr>
</table>

<a href="README.md">English</a>

</div>

---

## 01 — Agent 运行时

### [OpenPanda](https://github.com/Xustalis/OpenPanda) — 第二贡献者

`Go` · `Preact` · `TypeScript` · `Python` · `SQLite`

<img src="https://img.shields.io/github/stars/Xustalis/OpenPanda?style=flat-square&label=stars&color=58a6ff" alt="stars" /> <img src="https://img.shields.io/badge/commits-157-3fb950?style=flat-square" alt="157 commits" /> <img src="https://img.shields.io/badge/rank-2nd%20of%206-8957e5?style=flat-square" alt="rank" />

自托管的 P2P 网格，把任务派发给已有的 Agent CLI 和边缘设备。**上游 157 次提交**，仅次于项目作者的 1,260 次。

| 模块 | 做了什么 |
|---|---|
| **Windows 沙箱** | Agent 子进程的原生沙箱；并发读者下仍然安全的文件写入 |
| **fail-closed 授权** | 权限与沙箱检查在语义模糊时拒绝，而不是往下放行 |
| **执行租约** | 运行时租约保证共享工作树只有一个属主；运行死掉时自己报告原因 |
| **Web 控制台** | 以验收结论为先的报告、会话轨、首次运行引导、附件选择器 |

另写有配套的 44 KB 技术答辩文档——15 章，从意图分类一路追到任务状态机，再到最终交付。

## 02 — 桌面软件

### [open-aigc](https://github.com/XIN-CODE-STAR/open-aigc) — 本地优先的 AI 创作工作台

`Tauri 2` · `Rust` · `Vue 3` · `TypeScript` · `SQLite`

<img src="https://img.shields.io/github/stars/XIN-CODE-STAR/open-aigc?style=flat-square&label=stars&color=58a6ff" alt="stars" /> <img src="https://img.shields.io/github/last-commit/XIN-CODE-STAR/open-aigc?style=flat-square&label=last%20commit" alt="last commit" /> <img src="https://img.shields.io/badge/license-MIT-3fb950?style=flat-square" alt="MIT" />

**114k 行** —— Rust 76k，Vue 38k。把 Agent 对话、图片生成、无限画布和提示词库放进同一个桌面应用，所有生成结果落进受管的本地资产库，而不是一个说不清位置的缓存目录。

- 六边形分层 —— `domain` / `application` / `ports` / `adapters` / `ipc`，换模型供给方或换存储实现时不用碰 Agent 核心
- 资产写入走 **staging → SHA-256 校验 → 原子落库**，校验失败进隔离区，不污染主库
- 长任务状态持久化，重启后继续执行而不是丢掉
- 门禁是真的：`eslint --max-warnings 0`、`vue-tsc --noEmit`、Vitest、`cargo fmt --check`、`clippy -D warnings`

## 03 — 计算机视觉

### [wechat-red-packet-cv-helper](https://github.com/XIN-CODE-STAR/wechat-red-packet-cv-helper) — 快 20 倍的桌面视觉轮询

`Python` · `OpenCV` · `dxcam` · `PyAutoGUI`

<img src="https://img.shields.io/badge/scan-142ms%20%E2%86%92%207ms-3fb950?style=flat-square" alt="142 to 7 ms" /> <img src="https://img.shields.io/badge/polling-139%20loops%2Fs-58a6ff?style=flat-square" alt="polling rate" /> <img src="https://img.shields.io/github/last-commit/XIN-CODE-STAR/wechat-red-packet-cv-helper?style=flat-square&label=last%20commit" alt="last commit" />

| | 最初版本 | 现在 |
|---|---|---|
| 单次扫描 | 142 ms | **7 ms** |
| 抓帧 | `mss` 截屏 | `dxcam` 后台抓帧，约 0.8 ms |
| 空闲轮询 | 约 7 圈/秒 | **约 139 圈/秒** |

两段式由粗到细匹配——先用 1/3 缩略图挡掉空帧，再跑完整模板匹配。点击是验证过的，不是点完就算；状态机 `IDLE → OPENING → CLICKING → OPENED` 会自己打印每一段的耗时拆解。

## 04 — 嵌入式与硬件

`MCU / SoC` · `C/C++` · `RTOS` · `裸机` · `HAL` · `KiCad`

| 方向 | 具体 |
|---|---|
| **驱动** | 从寄存器级到 HAL 都能写：SPI 显示屏、I²S 数字麦克风、GPIO 执行器、UART、I²C 传感器总线 |
| **通信** | CA 固定校验的 TLS、分块 multipart 上传、掉线退避重连、自定义串口帧协议 |
| **实时性** | 任务优先级划分、双缓冲音频队列、中断与 DMA 协同 |
| **可靠性** | 看门狗、掉电恢复、白屏与花屏逐层隔离定位 |
| **硬件** | 板子由参数化脚本生成而非手工绘制；含 FPC 与半孔工艺；Gerber 与钻孔导出后对照工厂工艺上限逐项校核再下单 |

## 05 — 具身智能

感知、决策、执行闭环在物理设备上成立，不是仿真。

| 闭环环节 | 实现 |
|---|---|
| **感知** | 音频采集 → VAD 切分 → 语音识别 |
| **决策** | 意图分类 → 任务派发 → 持久化状态机 |
| **执行** | 震动执行器（成功/失败两套节奏）；板载屏幕渲染结果 |
| **回传** | 设备 → 网络 → HTTPS 网关 → Agent → 结果回到屏幕 |

难点不在调用模型，而在让这个闭环扛住热点掉线、任务中途断电，以及一块坏了却不会告诉你为什么的屏幕。

## 工程基线

- **决策落纸。** 用 ADR 记录运行时、computer-use、模型网关、UI 框架与权限引擎的选择。
- **测试是合并门槛。** 桌面应用有完整的前端与 Rust 门禁；小工具也有单元测试。
- **安全默认拒绝。** 默认拒绝，由 Agent 之外的机制批准，而不是靠提示词让模型「注意安全」。

## 正在做

- 收紧 Agent 与宿主机器之间的边界：沙箱逃逸面、租约过期、一次被拒绝的授权在对话记录里应该长什么样
- 把同一套运行时延伸到嵌入式设备上——那里网络不可靠，失败是物理的

<div align="center">

<img src="https://komarev.com/ghpvc/?username=XIN-CODE-STAR&style=flat-square&color=58a6ff&label=profile+views" alt="profile views" />

</div>
