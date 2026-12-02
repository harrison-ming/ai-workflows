# ai-workflows

> 🤖 用 AI 助手安装: 让你的 AI 助手 (Claude Code, Codex, Cursor 等) 读 [AI-INSTALL.md](AI-INSTALL.md), 按里面的步骤检查, 询问并安装.
> Using an AI assistant? Ask it to read [AI-INSTALL.md](AI-INSTALL.md) and follow it.

这里收集视频里讲过的, 可以照着用的 AI 工作流. 每个工作流一个文件夹, 里面有方法说明, 可直接复制的规则和模板.

## 工作流列表

| 文件夹 | 一句话说明 |
|---|---|
| [`claude-codex-workflow/`](claude-codex-workflow/) | 一个 AI 负责指挥和验收, 一个 AI 干活, 再换一个 AI 挑错. 含总指挥规则, 计划文件, 交接单, 挑错请求模板, 以及国产模型的做法 |

让 Claude Code 把任务派给 Codex 的工具在单独的仓库: <https://github.com/harrison-ming/claude-codex-bridge>

## 怎么用

1. 先读对应文件夹的 `README.md`, 了解方法.
2. 把规则块复制进你自己的 AI 工具的规则文件 (例如 `CLAUDE.md`, `AGENTS.md`, 或者工具里的 "自定义指令").
3. 复制模板到你自己的项目里, 按项目情况改写.

模板里的示例 App 是虚构的, 只用来演示怎么填.

## 关于作者 / 关注

Harrison Ming, 温哥华.

- 抖音: 基本透明
- 视频号: 基本透明
- 小红书: 基本透明

加我微信交流:

<img src="assets/wechat-qr.jpg" alt="微信二维码" width="240">

## License

[MIT](LICENSE)

---

## English summary

A collection of practical AI workflows from the "基本透明" video channel, one folder per workflow. The first one, `claude-codex-workflow/`, describes a three-role setup: one AI plans, dispatches and verifies, another AI does the implementation, and a different model reviews each stage in read-only mode. It includes ready-to-paste commander and worker rules blocks (Chinese and English), a plan file template, a handoff form and a review request template. The tool that lets Claude Code hand tasks to Codex lives in [claude-codex-bridge](https://github.com/harrison-ming/claude-codex-bridge). MIT licensed.
