<h1 align="center">
  <img src="./assets/yz-code.png" width="52" alt="" valign="middle" /> YZ Code
</h1>

<p align="center"><strong>多智能体 AI 编程工作台 · macOS / Windows</strong></p>

<p align="center">
  <a href="./README.md">English</a> ·
  <a href="https://github.com/liningbest/yzcode-releases/releases/latest">下载最新版</a> ·
  <a href="#隐私与权限">隐私</a> ·
  <a href="https://github.com/liningbest/yzcode-releases/issues">反馈</a>
</p>

**YZ Code** 让你在同一个桌面应用里使用 Codex、Claude Code、DeepSeek Harness、WorkBuddy 和 OpenCode，也可以通过 ACP 协议接入其他编程智能体。

比如，让 Codex 修复一个问题，再输入 `@` 选中 Claude 模型，指定它复查改动。你可以在主会话旁边跟进审查，查看 Git 差异，再用内置终端跑一遍测试。

![YZ Code 中文工作台，左侧是项目会话，中间是周报日期修复和回归用例，右侧是 Git 面板](./assets/screenshots/workbench-zh-CN.png)

_截图使用演示项目，展示了从发现周报漏单到检查日期边界的过程。_

## 第一次使用

1. **[下载最新版](https://github.com/liningbest/yzcode-releases/releases/latest)**。使用 Apple 芯片的 Mac 请选择 `arm64.dmg`，打开后将 YZ Code 拖入「应用程序」。Windows x64 请选择 `x64.exe` 安装包。安装后，桌面端会自动检查更新。
2. **接入智能体**。打开「设置 → 智能体提供方」，用已有账号登录，或按提供方要求配置 API Key。可用模型、额度和费用由对应服务决定。界面默认使用简体中文，可在「设置 → 通用 → 语言」中切换。
3. **打开项目文件夹**，新建会话，选择模型和权限模式。第一次可以先让智能体读代码，确认它找对了地方。

> 帮我看看周报是怎么筛选订单日期的。周日的订单可能在哪里被漏掉了？指出相关代码，给出一个能复现的测试用例，先别改文件。

## 从定位问题到验收改动

| 想做什么 | 在 YZ Code 里怎么做 |
| --- | --- |
| 请另一个模型复查 | 输入 `@`，从列表选一个可用模型，让它单独检查这次修复。主会话继续使用原模型，点击子任务卡片就能在侧栏跟进复查。 |
| 同时做几件事 | 给不同任务分配独立的 Git 工作树，避免同时修改同一份文件。一个需求涉及前后端时，也可以把多个仓库放进同一个项目。 |
| 自己验收 | 按对话轮次、文件或分支查看差异，直接针对某行代码提意见。在内置终端运行测试，在内置浏览器预览页面，圈出需要修改的区域。 |
| 发起合并请求 | 在会话中提交、推送改动并创建 PR，跟进自动检查结果和审查意见。 |
| 中途换模型 | 在原会话切换提供方，YZ Code 会按新模型的上下文容量带入部分历史。需要继续用到的附件，请重新附上。 |
| 看进度和用量 | 输入框下方的状态栏显示轮次、工具调用和耗时。模型提供相应数据时，还能查看 Token、缓存命中率和上下文占用。支持压缩的智能体可通过上下文圆环压缩长对话。「用量」页面里的费用按 API 价格估算，实际扣费以提供方账单为准。 |

沿用上面的周报例子，如果已接入 Opus，可以在输入框用 `@` 选中它，指定复查范围。

> 请让 `@opus` 复查日期筛选逻辑，重点看零点附近的订单会不会漏算或重复计算。也检查一下测试是否覆盖了这些情况。只反馈问题，不改文件。

## 接入常用智能体

![智能体提供方设置中的 DeepSeek Harness、WorkBuddy、Codex 和 Claude](./assets/screenshots/providers-zh-CN.png)

- **DeepSeek Harness**。YZ Code 会识别 DeepSeek Harness 桌面版自带的 `dsh` 和通过 npm 安装的命令行版本。本机环境满足条件时，可直接在设置中安装或更新 `dsh`。选择 `deepseek-account` 使用账号额度，选择 `deepseek-official` 则通过 `DEEPSEEK_API_KEY` 按量计费。可以隐藏不用的模型分组，也可以同步兼容 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 或 Google Generative AI 的第三方 API 配置。
- **WorkBuddy** 通过腾讯官方 CodeBuddy CLI 中国版接入，需要 Node.js 和 npm。在运行 YZ Code 的电脑上选择 **Login with WeChat**，用微信单独登录一次，使用 WorkBuddy 账号额度。
- **更多选择** 包括 Codex、Claude Code、Cursor、OpenCode、Antigravity、Grok Build、Kiro、Pi、Muse Code、fx，以及支持 ACP 协议的其他智能体。授权读取用量后，可在「用量 → 限制」查看 Antigravity 官方 CLI 返回的剩余额度。

如果本地 ACP 连接突然只返回一个默认模型，YZ Code 可以暂时保留上次的模型列表，等待再次探测。即使列表里还能看到模型，任务能否执行仍取决于上游服务。

## 团队协作与自动化

打开「设置 → 通用」，在插件中心安装代码审查、故障定位、单元测试等技能，也可以添加团队自己的插件。启用的技能可以同步到 Codex、OpenCode、Claude Code、Cursor 和 Antigravity。导出团队预设后，成员可以复用插件选择和通知开关，群机器人地址由各自单独配置。

| 插件中心与技能同步 | 团队通知 |
| --- | --- |
| ![插件中心的技能同步状态和团队插件市场](./assets/screenshots/plugins.png) | ![飞书、钉钉和企业微信群机器人的通知设置](./assets/screenshots/webhooks.png) |

- **群机器人通知**。任务完成、执行失败、需要审批或等待输入时，可以通知飞书、钉钉或企业微信群。
- **定时任务与工作流**。每天汇总最近的提交，用定时任务就够了。要把排查、修复、人工审批串起来，可在「设置 → 实验功能」中开启工作流。工作流会保存已完成的步骤，服务重启后可以接着运行。
- **跨设备协作**。连接另一台电脑，在当前窗口跟进远程项目。执行任务的主机需要保持运行。

## 隐私与权限

YZ Code 已关闭内置产品行为统计。会话历史和工作区数据保存在运行服务的主机上。所接入的智能体可能向其服务发送提示词、代码、附件和工具输出。检查更新、使用插件或启用外部集成也可能产生网络请求。开启群通知后，消息中可能包含项目名和会话标题。

请根据项目选择合适的权限模式，启用插件前核对来源。[提交问题](https://github.com/liningbest/yzcode-releases/issues)时，请附上操作系统、YZ Code 版本、所用智能体和复现步骤。分享日志或截图前，请移除密钥、群机器人地址和私有代码。

## 关于 YZ Code

YZ Code 是基于 [T3 Code](https://github.com/pingdotgg/t3code) 独立开发的分支，与 T3 Tools, Inc. 没有隶属关系。T3 Tools, Inc. 不参与本项目的维护，也未为本项目背书。详见 [MIT 许可证](./LICENSE)。

[English README](./README.md)
