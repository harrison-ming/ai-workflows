# Claude Code 当总指挥, Codex 干活

视频里的搭法: Claude Code 负责计划, 派活, 验收, 记录; Codex 负责写代码和出图; 每个阶段结束再交给另一个模型只读挑错.

## 需要什么

- Claude Code 和 Codex, 都能在你的电脑上正常使用.
- 一个让 Claude Code 能把任务交给 Codex 的工具: [claude-codex-bridge](https://github.com/harrison-ming/claude-codex-bridge). 它是一个 MCP 服务, 让 Claude Code 把任务交给 Codex, 并且每个项目保持持续的会话. 安装和配置方法见该仓库的 README.

## 搭建步骤

1. **安装 bridge**: 按该仓库的 [AI-INSTALL.md](https://github.com/harrison-ming/claude-codex-bridge/blob/main/AI-INSTALL.md) (可以直接交给你的 AI 助手) 或 [README](https://github.com/harrison-ming/claude-codex-bridge) 安装, 并确认 Claude Code 里能看到它提供的工具.
2. **放总指挥规则**: 把 [commander-rules.md](../commander-rules.md) 的总指挥规则块粘贴进项目根目录的 `CLAUDE.md` (Claude Code 会读取它). 在规则里补一句: "派活一律通过 MCP 服务 `<名字>` 的 `codex_execute` 交给 Codex, 只读分析用 `codex_analyze`; 名字以 `claude mcp list` 里显示的为准." 把 `<名字>` 换成你实际看到的服务名.
3. **放执行者规则**: 把同一文件里的 [执行者规则](../commander-rules.md#执行者规则) 粘贴进项目根目录的 `AGENTS.md` (Codex 会读取它). 总指挥规则不要放进 `AGENTS.md`, 否则 Codex 可能按总指挥的身份行事, 不肯写代码.
4. **放计划文件**: 复制 [plan-template.md](../templates/plan-template.md) 到 `docs/plan.md`, 填上你自己的阶段, 任务和验收标准. 有设计稿就放进项目.
5. **填第一张交接单**: 复制 [handoff-form.md](../templates/handoff-form.md) 的空白模板到 `docs/handoff.md`, 填上第一个任务. 总指挥规则要求每次会话开始先读它, 文件不存在的话第一步就会卡住. 之后每个任务由总指挥更新这份文件.
6. **开工**: 在 Claude Code 里说 "读 docs/plan.md 和 docs/handoff.md, 按总指挥规则开始下一个任务". 它会确认交接单, 通过 bridge 派给 Codex, 交活后跑测试和过页面, 再更新计划文件.

## 一个任务的完整流程

```
Claude Code: 读计划 -> 写交接单 -> 通过 bridge 派给 Codex
Codex:       按交接单改代码 -> 报告改了什么
Claude Code: 跑测试 -> 在模拟器过页面 -> 对照验收标准
             不过 -> 退回 Codex
             通过 -> 更新 docs/plan.md -> 下一个任务
阶段结束:    把本阶段改动按 review-request.md 交给另一个模型只读审查
             Claude Code 核实结果 -> 属实的派给 Codex 修 -> 复验
```

## 出图

如果执行者的会话里有出图工具, 就把出图任务派给它, 不用另找生图服务. 需要图标, 宣传图, 原型图时, 让 Claude Code 把要求写进交接单 (用途, 尺寸, 风格, 图上文字, 保存位置), 当作普通任务派出去. Claude Code 负责检查出来的图是否符合要求.

## 小提示

- 连续工作很久时, Claude Code 的上下文会变长. 阶段之间可以开新会话, 新会话先读计划文件和交接单, 规则里已经要求这一点.
- bridge 会按项目保持 Codex 会话, 同一个项目的连续任务能接上之前的上下文; 但不要依赖它记住所有事, 交接单里该写的照样写.
- 挑错这一轮用 Claude Code 和 Codex 以外的模型效果更好, 至少不要让写这段代码的那个模型审自己.
