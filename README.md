# maimai-hiring

脉脉招聘助手，基于 web-access CDP 接管浏览器，支持主动搜索候选人并发送打招呼消息。

## 前置依赖

与 leiting-hiring 相同，需要完成以下三项安装（每台电脑只需装一次）：

### 1. Node.js 22+

下载地址：https://nodejs.org/

### 2. web-access skill

```bash
git clone https://github.com/eze-is/web-access ~/.claude/skills/web-access
```

### 3. Chrome 开启远程调试

在 Chrome 地址栏打开 `chrome://inspect/#remote-debugging`，勾选 **Allow remote debugging for this browser instance**。

> 每次重启 Chrome 后需要重新勾选。

---

## 快速开始

1. 完成上方三项前置依赖
2. 打开并登录脉脉招聘 HR 端（`https://maimai.cn/`）
3. 导航到人才搜索页
4. 对 Claude 说：「帮我在脉脉搜候选人」

---

## 在 codex / 其他 agent 上使用

本 skill 默认按 Claude Code 的 Skill 协议加载。其他 agent（codex、Cursor 自定义 agent 等）没有这套协议，需要用 [USAGE.md](./USAGE.md) 手工触发。

### 使用方式

启 web-access proxy 并登录脉脉后，把这条 prompt 发给 agent：

```
请读取 ~/.claude/skills/maimai-hiring/USAGE.md，按里面的步骤帮我在脉脉搜候选人。
岗位：{你的岗位名}
```

### USAGE.md 与 SKILL.md 的差异

| 项 | SKILL.md（Claude Code） | USAGE.md（通用） |
|---|---|---|
| 触发方式 | Skill 协议自动加载 | 用户/agent 显式读取 |
| 路径 | 假设 `~/.claude/...` 自动解析 | 显式 `$HOME` / `$env:USERPROFILE` 探测 |
| shell 命令 | bash 风格 | bash + PowerShell 双版本说明 |
| 权限弹窗 | 依赖 `settings.local.json` 免弹窗 | 每条命令需用户手动允许 |
| 画像来源 | 优先读 memory | 用户当场说明 / `job-policies.json` / 拉 JD |
| 会话授权 | 一次性授权 | 无此概念 |

`references/` 下的子文档（search-service、browser-rules、persistence、site-patterns/maimai）两个版本共用，bug 修复同步。

### codex 上常见问题

| 现象 | 原因 | 解决 |
|---|---|---|
| 所有 curl 都 connection refused | web-access proxy 未启动 | 在另一个终端跑 `node ~/.claude/skills/web-access/server.mjs` |
| `~` 没展开成路径 | PowerShell 不解析 `~` | 用 `$env:USERPROFILE` |
| `curl` 行为奇怪（参数不识别） | PowerShell 把 curl alias 到 Invoke-WebRequest | 显式写 `curl.exe` |
| eval 中文乱码 | shell 编码经多层传递后失真 | 改用 `String.fromCharCode(...)` 拼中文 |
| 每条命令都要点「允许」 | codex 没有 Claude Code 的 allowlist | 按 codex 自己的方式配 allowlist；或接受弹窗 |

---

## 文件结构

```
maimai-hiring/
  SKILL.md                          # Claude Code 主入口（Skill 协议加载）
  USAGE.md                          # 通用主入口（codex 等其他 agent）
  README.md                         # 本文件
  references/                       # 跨版本共用的细则
    search-service.md               # 主动搜人服务
    browser-rules.md                # 浏览器操作规则
    persistence.md                  # 持久化记录结构
    site-patterns/
      maimai.md                     # 脉脉 DOM 路径（首次使用后验证更新）
```

## 核心设计原则

- **防封号**：消息只走页面按钮、安全验证立即停、每日打招呼上限 50 条
- **不重复**：打过招呼的候选人跨会话记录，不重复打扰
- **边看边发**：判断合适后立即打招呼，不二次操作
- **站点经验积累**：首次操作后将验证过的 DOM 路径记录到 site-patterns/maimai.md

## 触发词

- 「帮我在脉脉搜候选人」「脉脉搜人」→ 进入 search 服务
