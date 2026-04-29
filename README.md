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

## 文件结构

```
maimai-hiring/
  SKILL.md                          # 主入口，启动流程和防封号规则
  references/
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
