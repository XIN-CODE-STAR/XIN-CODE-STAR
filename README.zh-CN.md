<h1 align="center">xin</h1>

<p align="center"><em>本地优先的桌面软件 · Tauri + Rust + 计算机视觉</em></p>

<p align="center"><a href="README.md">English</a></p>

---

我做的软件跑在你自己的机器上。三件事反复出现：数据留在本地磁盘而不是别人的对象存储里；视觉链路要在个位数毫秒内给出答案；自动化止步于「这本来不属于我能操作的东西」那条线之前。

## 项目

### [open-aigc](https://github.com/XIN-CODE-STAR/open-aigc) — 本地优先的 AI 创作工作台

`Tauri 2` · `Rust` · `Vue 3` · `TypeScript` · `SQLite`

把 Agent 对话、图片生成、无限画布和提示词库放进同一个桌面应用，所有生成结果落进受管的本地资产库，而不是一个说不清位置的缓存目录。

- 六边形分层 —— `domain` / `application` / `ports` / `adapters` / `ipc`，换模型供给方或换存储实现时不用碰 Agent 核心
- 资产写入走 **staging → SHA-256 校验 → 原子落库**，校验失败进隔离区，不污染主库
- 长任务状态持久化，重启后继续执行而不是丢掉
- 质量门禁是真的：`eslint --max-warnings 0`、`vue-tsc --noEmit`、Vitest、`cargo fmt --check`、`clippy -D warnings`

94 次提交 · MIT

### [wechat-red-packet-cv-helper](https://github.com/XIN-CODE-STAR/wechat-red-packet-cv-helper) — 快 20 倍的桌面视觉轮询

`Python` · `OpenCV` · `dxcam` · `PyAutoGUI`

一个单文件 Windows 自动化示例：在屏幕上找到红包并点开。点击本身没什么难度，真正的题目是延迟预算。

| | 最初版本 | 现在 |
|---|---|---|
| 单次扫描 | 142 ms | **7 ms** |
| 抓帧 | `mss` 截屏 | `dxcam` 后台抓帧，约 0.8 ms |
| 空闲轮询 | 约 7 圈/秒 | **约 139 圈/秒** |

- 两段式由粗到细匹配：先用 1/3 缩略图挡掉空帧，再跑完整模板匹配
- 点击是「验证过」的，不是点完就算 —— 弹窗淡入期间客户端会吞掉点击，所以只要按钮还在就再点一次
- 状态机 `IDLE → OPENING → CLICKING → OPENED`，每次抢到都打印分段耗时，慢在哪一段由程序自己说

### [taobao](https://github.com/XIN-CODE-STAR/taobao) — 一个主动停在付款页之前的助手

`Python` · `Playwright`

复用本机已有的 Chrome 登录态，等到目标时刻提交订单，然后停在付款页把控制权交回你手里。

- 不绕验证码、滑块、短信和登录，不保存账号密码，不自动付款
- 两种策略：只点已经打开好的「提交订单」，或刷新 → 全选 → 结算 → 提交
- 日志只记步骤和耗时，不记 cookie、token，默认关闭截图

## 技术栈

| 方向 | 常用 |
|---|---|
| 桌面端 | Tauri 2、Rust、Vue 3、React 19、TypeScript |
| 后端 | Spring Boot、Node.js、PostgreSQL、Redis |
| 视觉与自动化 | OpenCV、dxcam、PyAutoGUI、Playwright、PaddleOCR |
| 基础设施 | Linux、systemd、nginx、Docker |
| 硬件 | KiCad、ESP32-S3、FPC |

## 正在做

- 让自托管的 Agent 运行时值得信任：每个特权动作都过安全门禁，Agent 永远拿不到最终批准权
- 在自己服务器上跑一个完整的全栈产品：API、管理后台、小程序、博客和 Python 视觉服务统一在一个 nginx 后面，配 PostgreSQL 备份计划和预发布测试计划
- 做一个多模态养老照护平台：相机流、数字孪生大屏和机器狗归到同一个控制面

## 关注

[OpenPanda](https://github.com/Xustalis/OpenPanda) —— 自托管的 P2P 网格，把任务派发到多台设备的 Agent CLI 和边缘硬件上。
