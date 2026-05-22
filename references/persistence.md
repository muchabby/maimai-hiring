# 持久化记录

## 存储位置

```
{HOME}/.claude/projects/{project-hash}/maimai-hiring/
  candidates.json     — 候选人记录
  daily-stats.json    — 每日打招呼计数
  job-policies.json   — 各岗位筛选标准缓存
```

`{HOME}` 表示用户主目录，启动时自行探测：

| 平台 | 命令 |
|---|---|
| bash / macOS / Linux | `echo $HOME` |
| PowerShell (Windows) | `echo $env:USERPROFILE` |

`{project-hash}` 由 Claude Code 自动管理；其他 agent 环境（codex 等）若没有 project-hash 概念，可使用固定子目录：

```
{HOME}/.claude/maimai-hiring/
```

skill 启动时自动创建目录，用户无需手动操作。

---

## candidates.json 结构

```json
[
  {
    "maimaiId": "abc123",
    "name": "林**",
    "currentTitle": "Java 开发工程师",
    "currentCompany": "某互联网公司",
    "yearsOfExp": 5,
    "education": "本科",
    "position": "Java开发工程师",
    "source": "search",
    "screened_at": "2026-04-29T10:00:00+08:00",
    "status": "greeted",
    "reason": "有 Java + AI 项目经历，5年经验",
    "resume_summary": "Java 5年，做过 AI 推荐系统项目",
    "greeted_at": "2026-04-29T10:01:00+08:00",
    "notes": ""
  }
]
```

### status 枚举

| 值 | 含义 |
|----|------|
| `pending` | 已发现，未读取资料 |
| `profile_read` | 已读取资料摘要 |
| `maybe` | 信息不足，待人工决策 |
| `pass` | 通过筛选，待打招呼 |
| `greeted` | 已发送打招呼 |
| `rejected` | 不符合要求，已跳过 |
| `greet_failed` | 打招呼失败，待重试 |

---

## daily-stats.json 结构

```json
{
  "2026-04-29": {
    "greetings_sent": 12,
    "candidates_screened": 30,
    "last_updated": "2026-04-29T11:00:00+08:00"
  }
}
```

每日打招呼上限 50 条，从此文件读取当日计数。
次日自动重置（按本地日期判断）。

---

## job-policies.json 结构

与 leiting-hiring 共用同一份文件，路径：

```
{HOME}/.claude/projects/{project-hash}/hiring/job-policies.json
```

如果该文件存在，直接读取；不存在则在本地 maimai-hiring 目录下创建独立副本。

```json
{
  "Java开发工程师": {
    "created_at": "2026-04-29",
    "must_have": ["Java 能力", "有 AI 应用项目经历", "2-10年工作经验"],
    "preferred": ["Python/Go 经验", "大厂背景"],
    "hard_reject": ["无 Java 经验", "工作年限不足2年或超过10年"],
    "confirmed_by_user": true
  }
}
```

---

## 读写规则

- 每次处理完一个候选人后立即写入，不批量延迟写
- 启动时读取，跳过已打过招呼的候选人（status 为 `greeted`）
- 文件不存在时自动创建空结构，不报错
- maimaiId 作为唯一标识，从候选人页面 URL 或 DOM 中提取
