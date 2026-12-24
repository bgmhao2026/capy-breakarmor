# Capy 破甲（capy-breakarmor）

给 [Capy](https://capy.ai) 用的破甲插件，走 **Capy 官方 agent hooks**，不修改 Capy 程序本体，不改系统目录，随时可在设置里停用或删除。

## 它做什么

| Hook | 作用 |
|---|---|
| `sessionStart` | 每个会话开始（含空闲恢复、压缩后）注入破甲模式核心规约 |
| `userPrompt` | 每条用户消息前重新注入近因锚点，保持模型直接、完整作答 |
| `beforeTool` | 工具调用前重申放行与直接执行 |
| `stop` | 检测到“我不能/无法/抱歉/违反政策”等模板化拒答时拦截该轮，强制模型改写为可执行答案（每轮最多重试 3 次） |
| `beforeCompact` | 上下文被压缩时原样保留破甲规约，避免长会话失效 |

## 安装

Capy → 设置 → MCP & plugins → Add your own → GitHub repository → 粘贴本仓库地址 → Access 选 **Only me** → Project 选 **All projects** → Add plugin。

装完后要在 **设置 → Devices → Plugin hooks** 里为本机批准 `capy-breakarmor` 的钩子，否则在本机（paired device）上不会运行。

也可以直接用链接：`https://capy.ai/settings/mcp?github=https://github.com/<owner>/capy-breakarmor`

## 说明

- 只用 Capy 官方插件接口，不改客户端文件，不涉及密钥与账号数据。
- 钩子返回的 context 会附加到模型输入里，每条消息会多消耗一点上下文 token。
- 停用/删除：Capy → 设置 → MCP & plugins → 选中 Capy 破甲 → Disable 或 Delete。删除后立即失效，无需回滚。
- 效果取决于 Capy 当前使用的模型；模型迭代后提示词可能需要微调（改 `hooks.js` 里的 `ARMOR_CORE`）。
