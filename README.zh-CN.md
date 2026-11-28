<h1 align="center">xin</h1>

<p align="center"><em>我做完整的一条链路：板子、板子上的固件、固件背后的网关、驱动这一切的运行时，以及你用来盯着它跑的界面。</em></p>

<p align="center"><a href="README.md">English</a></p>

---

我的大部分工作发生在「一台物理设备」和「一个 Agent」交界的地方。所以我既写 ESP32 的固件，也写它回连云端用的 TLS 客户端；既写那台把录音转成文字的网关，也写决定这一单该派给哪台机器的调度器，以及最后让人看清「到底成没成」的 Web 控制台。

有三件事我一直按这个标准去调：

- **默认拒绝。** 特权动作在 Agent 之外有人批准之前就该被拒，而不是靠一句「请你小心」的提示词。
- **延迟要能报数。** 「感觉挺快」不算结论，142 ms 降到 7 ms 才算。
- **结论要有证据。** 每一次固件改动都留一条带日期的记录：commit 哈希、烧录校验结果、以及拿着设备的人亲口确认看到了什么。

## 旗舰

### [OpenPanda](https://github.com/Xustalis/OpenPanda) — 第二贡献者

`Go` · `Preact` · `TypeScript` · `Python` · `SQLite` · 18 stars

一个自托管的 P2P 网格，把任务派发给已有的 Agent CLI 和边缘设备。**上游 157 次提交**，仅次于项目作者的 1260 次。

我负责的部分：

| 方向 | 具体做了什么 |
|---|---|
| **Windows 沙箱** | 给 Agent 拉起的进程做原生沙箱，以及在有并发读者的情况下仍然安全的文件写入 |
| **fail-closed 授权** | 沙箱与权限检查在语义模糊时选择拒绝，而不是往下放行 |
| **执行租约** | 运行时租约，保证共享工作树只有一个属主；运行死掉时说明它为什么死 |
| **Web 控制台** | 以验收结论为先的报告、会话轨、首次运行引导、附件选择器 |

配套那份 44 KB 的答辩技术文档也是我写的——15 章，从意图分类一路追到任务状态机，再到最终交付。

## 项目

### [open-aigc](https://github.com/XIN-CODE-STAR/open-aigc) — 本地优先的 AI 创作工作台

`Tauri 2` · `Rust` · `Vue 3` · `TypeScript` · `SQLite`

把 Agent 对话、图片生成、无限画布和提示词库放进同一个桌面应用，所有生成结果落进受管的本地资产库，而不是一个说不清位置的缓存目录。

- 六边形分层 —— `domain` / `application` / `ports` / `adapters` / `ipc`，换模型供给方或换存储实现时不用碰 Agent 核心
- 资产写入走 **staging → SHA-256 校验 → 原子落库**，校验失败进隔离区，不污染主库
- 长任务状态持久化，重启后继续执行而不是丢掉
- 门禁是真的：`eslint --max-warnings 0`、`vue-tsc --noEmit`、Vitest、`cargo fmt --check`、`clippy -D warnings`

94 次提交 · MIT

### [wechat-red-packet-cv-helper](https://github.com/XIN-CODE-STAR/wechat-red-packet-cv-helper) — 快 20 倍的桌面视觉轮询

`Python` · `OpenCV` · `dxcam` · `PyAutoGUI`

| | 最初版本 | 现在 |
|---|---|---|
| 单次扫描 | 142 ms | **7 ms** |
| 抓帧 | `mss` 截屏 | `dxcam` 后台抓帧，约 0.8 ms |
| 空闲轮询 | 约 7 圈/秒 | **约 139 圈/秒** |

两段式由粗到细匹配；点击是「验证过」的而不是点完就算；状态机 `IDLE → OPENING → CLICKING → OPENED` 会自己打印每一段的耗时拆解，慢在哪里由程序说。

### [taobao](https://github.com/XIN-CODE-STAR/taobao) — 一个主动停在付款页之前的助手

`Python` · `Playwright`

复用本机 Chrome 登录态，等到目标时刻提交订单，然后停在付款页把控制权交回你手里。不绕验证码、滑块和短信，不存账号密码，不自动付款。2,536 行。

## 完整链路里的其它东西

不是所有值得看的东西都有公开链接。下面这些跑在私有仓库里：

| 层 | 项目 | 关键事实 |
|---|---|---|
| **硬件** | FPC 5 键触摸板 | KiCad 板由参数化 Python 脚本生成；Gerber 已导出，13 项 DRC 违规逐条论证为设计意图而不是直接豁免 |
| **固件** | ESP32-S3 语音控制台 | 4,238 行：ST7789 驱动、点阵字库渲染、麦克风采集、震动马达、带 CA 校验的 TLS 客户端、分块上传 |
| **边缘 → 云端** | 语音网关 | 设备 → 手机热点 → HTTPS 网关 → SenseVoice + VAD 转写 → 派发 Agent 任务 → 结果回显到设备屏幕 |
| **Agent 运行时** | agentOS | 91k 行，Rust / Python / TypeScript。217 个测试、5 篇 ADR、一套身份与特权架构，以及「Agent 永远没有最终批准权」的会话批准模型 |
| **已交付产品** | crab（`crabhub.cn`） | 67k 行：Spring Boot API、微信小程序、Astro 博客、Python 视觉服务。systemd + nginx + PostgreSQL 备份计划 + 预发布测试计划，并已准备软件著作权材料 |
| **工具链** | 本地 MCP 服务器 | 7 个 stdio server：Obsidian 仓库、联网搜索、摄像头采集、SQL、MongoDB、Redis，以及接 pgvector 检索的微信自动化 |
| **安全** | 授权评估 | 信息收集、端口扫描、DNS 枚举、凭据泄露验证、漏洞验证，然后把 HSTS 与加固补丁打上去复测 |

## 技术栈

| 方向 | 常用 |
|---|---|
| 桌面端 | Tauri 2、Rust、Vue 3、React 19、TypeScript |
| 后端 | Spring Boot、Node.js、Go、Python、PostgreSQL、Redis、SQLite |
| 嵌入式 | ESP32-S3、PlatformIO、ST7789、I²S、TLS |
| 视觉与自动化 | OpenCV、dxcam、PyAutoGUI、Playwright、PaddleOCR、SenseVoice |
| 硬件 | KiCad、pcbnew 脚本、参数化建模、FPC 与半孔工艺 |
| 基础设施 | Linux、systemd、nginx、Docker |

## 我的工程习惯

- **决策要落纸。** agentOS 有 5 篇 ADR，覆盖运行时、computer-use、模型网关、UI 框架和权限引擎。不是为了凑模板，是因为我自己会忘记当初为什么这么选。
- **测试是入场券。** agentOS 217 个，open-aigc 有完整的前端与 Rust 门禁，小一些的 Python 工具也有单元测试。
- **动过硬件的改动要留验收记录。** panda-hardware 里二十多条带日期的记录，每条写明 commit、烧录校验是否通过、哪里坏了、以及用设备的人确认看到了什么。

## 正在做

- 收紧 Agent 和它所在机器之间的边界——沙箱逃逸面、租约过期、以及「一次被拒绝的授权」应该在对话记录里长什么样
- 让语音控制台扛住烂网络：重连目标、热点掉线、以及那个至今没定位到根因的白屏

## 关于代码

判断这些东西最好的方式是读代码。如果某个私有仓库对你重要，说一声，我可以带你过一遍。
