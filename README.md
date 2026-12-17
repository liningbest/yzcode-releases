<a id="english"></a>

<h1 align="center">
  <img src="./assets/yz-code.png" width="52" alt="" valign="middle" /> YZ Code
</h1>

<p align="center"><strong>Multi-agent AI coding for macOS and Windows</strong></p>

<p align="center">
  <a href="./README.zh-CN.md">简体中文</a> ·
  <a href="https://github.com/liningbest/yzcode-releases/releases/latest">Download</a> ·
  <a href="#privacy-and-permissions">Privacy</a> ·
  <a href="https://github.com/liningbest/yzcode-releases/issues">Issues</a>
</p>

**YZ Code** brings Codex, Claude Code, DeepSeek Harness, WorkBuddy, and OpenCode into one desktop app. It also connects to other coding agents through the Agent Client Protocol (ACP).

Ask Codex to fix a bug, then type `@` and select a Claude model to review the patch. Follow the review beside your main conversation, inspect the Git diff, and run the tests in the built-in terminal.

![YZ Code showing project threads, a TypeScript fix, regression cases, and the Git panel](./assets/screenshots/workbench.png)

_Sample project in YZ Code. The conversation and test results are illustrative._

## Get started

1. **[Download the latest release](https://github.com/liningbest/yzcode-releases/releases/latest).** On an Apple Silicon Mac, open the `arm64.dmg` and drag YZ Code to Applications. On Windows x64, run the `x64.exe` installer. The desktop app checks for updates.
2. **Connect an agent.** The interface starts in Simplified Chinese. To switch to English, go to **设置 → 通用 → 语言**. Open **Settings → Providers** and sign in with your existing account or configure an API key. Available models, quotas, and charges depend on the provider.
3. **Open a project folder.** Start a thread, choose a model and a permission mode, and describe a change. Try a read-only request first.

> Trace how the weekly report chooses its date range. Show me where it could drop Sunday orders and suggest a test. Leave the files unchanged.

## From a question to a reviewed patch

| What you want to do | How to do it in YZ Code |
| --- | --- |
| Get a second opinion | Type `@` and pick another available model. Ask your agent to delegate the review to that model. Open the subagent card to follow the review alongside the main conversation. |
| Work in parallel | Give independent tasks separate Git worktrees. For a change that spans an API and a frontend, group both repositories in one project. |
| Check the result | Review changes by turn, file, or branch. Send feedback on specific lines, run tests in the terminal, and annotate the running app in the built-in browser. |
| Prepare a pull request | Commit and push from the thread, open a pull request, and follow CI checks and review feedback. |
| Continue with another agent | Switch providers in the same thread. YZ Code passes along selected history within the new model's context limit. Reattach any files the next agent needs. |
| Track usage | The bar below the composer shows turns, tool calls, elapsed time, token usage, and cache hits when available. Open the context ring to compact a long conversation on supported agents. Open **Usage** for trends and supported account limits. API-equivalent costs are estimates. |

If you have access to Opus, try a focused review of the weekly report fix.

> `@opus` Review the date filter for missing or double-counted orders at midnight. Check the tests too. Report your findings here without editing files.

## Connect your agents

![Provider settings with DeepSeek Harness and WorkBuddy setup alongside Codex and Claude](./assets/screenshots/providers.png)

- **DeepSeek Harness**. YZ Code detects the `dsh` command bundled with DeepSeek Harness Desktop or installed via npm. Use the local setup card to install or update supported CLI installations. Choose `deepseek-account` for account quota or `deepseek-official` for metered requests using `DEEPSEEK_API_KEY`. You can hide unused groups and sync third-party API settings for OpenAI Chat Completions, OpenAI Responses, Anthropic Messages, or Google Generative AI.
- **WorkBuddy** uses Tencent's official CodeBuddy CLI (China edition). Setup requires Node.js and npm. Choose **Login with WeChat** on the host computer. This separate sign-in uses your WorkBuddy quota.
- **Other options** include Codex, Claude Code, Cursor, OpenCode, Antigravity, Grok Build, Kiro, Pi, Muse Code, fx, and agents that support the Agent Client Protocol (ACP). With usage access enabled, **Usage → Limits** can read Antigravity quota from its CLI.

If a local ACP connection suddenly reports only a fallback model, YZ Code can temporarily keep the last known list while it checks again. The provider still needs to accept the request for a task to run.

## Share tools and automate routine work

In **Settings → General**, use the Plugin Center to install review, debugging, and testing skills or add your team's own. Sync enabled skills across Codex, OpenCode, Claude Code, Cursor, and Antigravity. Export a team preset to share plugin choices and notification events. Each teammate configures their own webhook destinations.

| Plugin Center | Team notifications |
| --- | --- |
| ![Skill sync and starter plugins in the Chinese interface](./assets/screenshots/plugins.png) | ![Event and bot settings for Feishu, DingTalk, and WeCom in Chinese](./assets/screenshots/webhooks.png) |

- **Notify the team** in Feishu, DingTalk, or WeCom when a task finishes, fails, or needs approval or input.
- **Schedule a prompt** for recurring work such as a daily review of recent commits. For a sequence with a human approval step, enable **Settings → Labs → Workflows**. Experimental workflows save completed steps so runs can resume after a restart.
- **Connect a second machine** to follow work on a remote project. Keep the host running while its agents work.

## Privacy and permissions

YZ Code disables built-in product analytics. The host stores conversation history and workspace data. Connected agents can send prompts, code, attachments, and tool output to their services. Updates, plugins, and other integrations may also contact external services. Enabled team notifications can include project and thread names.

Choose a permission mode appropriate for the repository and review plugin sources before enabling them. When [reporting an issue](https://github.com/liningbest/yzcode-releases/issues), include your OS, YZ Code version, provider, and steps to reproduce. Remove credentials, webhook URLs, and private code from logs and screenshots.

## About YZ Code

YZ Code is an independent fork of [T3 Code](https://github.com/pingdotgg/t3code). It is not affiliated with, endorsed by, or maintained by T3 Tools, Inc. See the [MIT License](./LICENSE).

## 简体中文

YZ Code 是一款多智能体 AI 编程桌面工作台。你可以让一个模型修改代码，指定另一个模型复查，再在同一窗口查看差异、运行测试和预览页面。

**[阅读完整中文介绍与使用指南 →](./README.zh-CN.md)**
