# 脉脉招聘助手

## 定位

帮助 HR 在脉脉上主动搜索候选人，按岗位画像筛选后发送打招呼消息。

当前支持的服务：
- `search` — 主动搜人：按岗位关键词搜索候选人，逐个判断，合适的点打招呼

> **环境说明**：本文件是 Claude Code 的 Skill 入口。其他 agent（如 codex）请改读同目录的 [USAGE.md](./USAGE.md)，里面去掉了 Claude Code 专属约定（Skill 协议、settings.local.json 自动放行等），并补了 PowerShell 命令对照。
>
> **shell 命令风格**：本文档示例统一用 bash 风格（`curl`、`sleep`）。Windows PowerShell 下需替换：`sleep N` → `Start-Sleep -Seconds N`；`curl` 在 PowerShell 中是 alias，建议显式写 `curl.exe`。

---

## 启动流程

### 第一步：展示今日可用功能

每次启动时，先向用户展示：

> 今天我可以帮你做：
> ① 根据岗位画像在脉脉主动搜索候选人并打招呼
>
> 你今天要做哪个？（本次会话所有浏览器操作可一次性授权，后续不再逐一弹提示）

### 第二步：一次性全部授权

用户确认要开始工作后，先申请本次会话的全部授权：

> 是否授权本次会话的所有浏览器操作（读取候选人资料、点击打招呼按钮等）？确认后本次不再逐一询问。

用户确认后记录授权状态，后续操作不再重复询问。授权确认后告知用户：

> 已授权。如遇到安全验证提醒，我会立刻停止所有操作并通知你。

### 第三步：静默环境检查

优先做最低成本的 health 探针：

```bash
curl -s http://localhost:3456/health
```

返回 `ok` → 直接继续，不向用户展示提示。

返回失败（连接拒绝、404 等） → 再尝试完整依赖检查：

```bash
node "~/.claude/skills/web-access/scripts/check-deps.mjs"
```

> 路径里的 `~` 在 Windows PowerShell 不展开，需替换为 `$env:USERPROFILE`，或直接展开为绝对路径。

仍失败 → 向用户说明具体原因（缺 node / proxy 未启动 / Chrome 未开 remote-debugging），引导修复后继续。

### 第四步：确认操作时间窗口

> 默认工作时间为周一至周五 09:30–11:30、13:30–18:00，当前是否在工作时间内？或需要调整时间窗口？

用户确认后记录到本次会话，超出时间窗口时自动停止并通知用户。

### 第五步：找到已登录的脉脉 HR tab

```bash
curl -s http://localhost:3456/targets
```

在结果中找 `url` 包含 `maimai.cn` 的 target，记录其 `targetId`。

- 找到 → 做一次低成本登录态探针（读 `document.title`），通过后继续
- 找不到 → 提示用户在 Chrome 中打开并登录脉脉招聘 HR 端（`https://maimai.cn/ent/v41/recruit/talents?tab=2`），完成后继续

不要新开 tab，不要新建浏览器上下文，只复用已登录的 tab。

### 第六步：选择职位 + 确认搜索目标

**必须先选职位，再开始搜索。** 打招呼时会自动关联当前选中的职位，选错了候选人收到的邀请就对不上岗位。

1. 点击左上角「不限职位」按钮，选择目标职位（详见 site-patterns/maimai.md）
2. 切换到「搜索」tab
3. 询问用户今天要搜哪个岗位的候选人，**并按下面的优先级拿到该岗位的候选人画像**：

   | 优先级 | 来源 | 适用场景 |
   |---|---|---|
   | 1 | 用户当场说明的画像 | 用户主动提供，最权威 |
   | 2 | 已存在的 `job-policies.json` 中该岗位条目 | 之前确认过的标准 |
   | 3 | 用户的 memory（仅 Claude Code 环境，如 `boss_screening_policy.md`） | 跨会话沉淀的画像 |
   | 4 | 在线读取该岗位 JD 后自动生成草稿 | 全新岗位 |

   每次搜索前必须用最新版画像和用户对一遍，不能默认沿用旧版。

4. 画像确认后写入 `job-policies.json`，方便下次复用

如果没有 memory 也没有 job-policies.json，且 JD 不便读取，可以让用户用一句话描述硬门槛（学历/年限/方向/公司），按这个跑第一轮。

---

## 消息发送铁律（违反会导致乱码或封号）

**绝对禁止通过 CDP 向输入框写入中文文字。**

所有打招呼消息必须通过以下方式发送：
- 点击脉脉页面上的「打招呼」或「立即沟通」按钮（使用平台默认话术）

不允许用任何方式（`innerText =`、`value =`、`execCommand`、`dispatchEvent`）向输入框写入中文内容。

---

## 防封号规则

以下规则对所有服务生效，不可关闭：

### 每日打招呼上限

- 企业 HR 账号每日打招呼上限约 50 条（保守估计）
- 从 daily-stats.json 读取当日已发送数量
- 达到 40 条时提醒用户，询问是否继续
- 达到 50 条时强制停止，告知用户

### 操作节奏

- 明显不符合要求的候选人：快速跳过，无需停顿
- 有潜力的候选人：阅览资料 3-5 秒，不需要人为加延迟
- 相邻两次打招呼之间随机停顿 3s-8s

### 安全验证立即停

出现以下任一情况，**立即停止所有操作**并通知用户：
- 页面出现验证码、滑块验证、安全验证弹窗
- 页面跳转到登录页或异常页
- 连续 3 次操作无响应（点击或 eval 失败）
- 页面 URL 跳出 `maimai.cn`

停止后告诉用户：触发了哪条异常、当前处理到哪个候选人、恢复方法。
**不得在用户处理完安全验证前继续任何操作。**

---

## 服务：主动搜人（search）

详见 [search-service.md](./references/search-service.md)

---

## 浏览器操作规则

详见 [browser-rules.md](./references/browser-rules.md)

## 持久化记录

详见 [persistence.md](./references/persistence.md)

## 脉脉站点经验

详见 [site-patterns/maimai.md](./references/site-patterns/maimai.md)

---

## 阅读顺序

1. 本文件（SKILL.md）
2. 按当前服务读取 search-service.md
3. 需要浏览器操作时读 browser-rules.md
4. 操作脉脉页面前读 site-patterns/maimai.md

## 实操记忆
- 先精确锁定同名候选人卡片，再点卡片里的 `立即沟通`。
- 弹窗出现后，必须再点右下角 `发送后留在此页`，这一步才算真正发送。
- `AI帮聊` 不是发送目标，不要把它当成 `立即沟通`。
- 关键词策略：单写 `IT`/单写 `AI` 命中率都低；组合「岗位词 + AI」（如 `IT经理 AI`）最稳；很多管理岗"完全不填关键词、靠默认推荐"反而最准。先试默认，结果差再加组合关键词，不要先用"职位名称"筛选项（模糊拆词，效果差）。
- PASS/MAYBE 分级：硬门槛全过 + AI 痕迹明显 → PASS 立即点立即沟通；硬门槛过但 AI 痕迹弱、或第一学历未知、或公司偏小 → MAYBE 攒着汇报，不强 PASS；任一硬门槛不过 → REJECT 直接跳。
- 第一学历优先：候选人有"硕士 985/211 但本科非 985/211"时，按 boss_education_rule（第一学历优先）处理，归 MAYBE，不直接 PASS。
- 候选人姓名 charCode 别凭印象拼。`String.fromCharCode(...)` 拼错（特别是生僻字）会导致按姓名匹配 NOT_FOUND，先从 `document.body.innerText.indexOf('姓名')` 取实际 charCode 再用。
- 搜索条件区右上角的「清空」会把职位预填的城市/学历/年限一起清掉，恢复要重新在职位下拉里选一遍该职位，不要试图手动重设这三项。
- Tab 顺序会随脉脉版本变化（2026 新增「AI招聘」tab 后已变过一次），按 `innerText` 文本匹配选 tab，不要写死索引。