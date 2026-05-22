# 脉脉招聘助手 · 通用版使用指南（USAGE）

本文档面向 **Claude Code 之外的 agent 环境**（codex / Cursor / 自建脚本等）。

如果你在 Claude Code 里用，请直接看 [SKILL.md](./SKILL.md)，由 Skill 协议自动加载。

---

## 这个文件是给 agent 读的

如果你是用户，看这一段就够了：

1. 按 [README.md](./README.md) 装好前置依赖（Node.js + web-access + Chrome remote-debugging）
2. 启动 web-access proxy（监听 `localhost:3456`）
3. 在浏览器打开并登录脉脉招聘 HR 端
4. 把这条 prompt 发给你的 agent：

   ```
   请读取并按 ~/.claude/skills/maimai-hiring/USAGE.md 的步骤执行，
   帮我在脉脉上主动搜候选人。岗位是 {你的岗位名}。
   ```

---

## Agent 执行步骤

### 0. 路径与 shell 自适配

执行任何命令之前，先确定两件事：

**(a) 用户主目录** —— 后续所有路径以这个为根：

| 平台 | 命令 |
|---|---|
| bash / macOS / Linux | `echo $HOME` |
| PowerShell (Windows) | `$env:USERPROFILE` |

下文用 `$HOME` 占位，PowerShell 下请替换成 `$env:USERPROFILE`。

**(b) 当前 shell 是 bash 还是 PowerShell** —— 影响命令写法：

| 操作 | bash | PowerShell |
|---|---|---|
| 等待 2 秒 | `sleep 2` | `Start-Sleep -Seconds 2` |
| HTTP 请求 | `curl -s ...` | `curl.exe -s ...`（避免 alias） |
| 环境变量 | `$HOME` | `$env:USERPROFILE` |
| 续行 | `\` | `` ` ``（反引号） |

**不要**用占位符或猜测路径，先实际探测。

### 1. health 探针

```bash
curl -s http://localhost:3456/health
```

返回 `ok` 即可继续；失败则告诉用户启动 web-access proxy 后再来，不要替用户启进程。

### 2. 列 tab 找已登录的脉脉

```bash
curl -s http://localhost:3456/targets
```

在 JSON 数组里找 `url` 包含 `maimai.cn` 的 target，记下 `targetId`。

找不到 → 提示用户手动打开 `https://maimai.cn/ent/v41/recruit/talents?tab=2` 并登录。

### 3. 登录态探针

```bash
curl -s -X POST "http://localhost:3456/eval?target=$TARGET_ID" \
  -H "Content-Type: text/plain; charset=utf-8" \
  --data-raw "document.title + ' | ' + location.href"
```

返回包含「脉脉」「人才银行」等中文标题 → 登录态正常。

### 4. 跟用户对画像

询问用户：

- 这次搜哪个岗位？
- 这个岗位的硬门槛是什么？（学历、年限、城市、公司背景、技能）

画像来源优先级：

1. 用户当场说明（最权威）
2. `$HOME/.claude/projects/{project-hash}/hiring/job-policies.json` 中已有条目
3. 用户的 memory（仅 Claude Code 环境有）
4. 在线读 JD 后生成草稿

确认后再开始搜，不要默认沿用旧标准。

### 5. 在脉脉页面选职位

> ⚠️ 必须先选职位再搜，打招呼时会自动关联当前选中的职位。

```js
// 点开左上角职位下拉
document.querySelector('.positionName___1YP3f').click()

// 等 1 秒后从 [class*=itemStyle___] 列表里点目标职位
// 用文本匹配，不要靠索引：
var items = document.querySelectorAll('[class*=itemStyle___]');
for (var i=0; i<items.length; i++){
  if (items[i].innerText.indexOf('IT经理/主管') >= 0){
    items[i].click(); break;
  }
}
```

确认已选中：读取 `.positionNameText___2_S9J` 的文本。

### 6. 切到「搜索」tab

```js
// 不要写死索引，按文本找。脉脉 2026 新增「AI招聘」tab 后顺序变过
var tabs = document.querySelectorAll('.tabContent___3rPz3');
for (var i=0; i<tabs.length; i++){
  if (tabs[i].innerText.trim() === '搜索'){ tabs[i].click(); break; }
}
```

注意：切换 tab 要用 eval 中的 `.click()`，不能走 `/click` 接口（会点错元素）。

### 7. 设置筛选条件

选完职位后，脉脉会自动预填城市/学历/年限。如果默认条件就符合画像，直接开搜；不够再加：

- **关键词**：input[1]，placeholder 含「搜索提示」。组合「岗位词 + AI」效果好于单写其一。CDP 写中文用 `String.fromCharCode(...)` 拼，避免 shell 编码乱码
- **职位名称**：要先点开「职位名称」筛选项，input[3] 出现后才能输入。模糊拆词匹配，效果一般，慎用
- **工作年限**：单选不支持多选，要范围请用「自定义」（详见 site-patterns/maimai.md）

⚠️ 不要点搜索条件区右上角的「清空」—— 它会把职位预填的城市/学历/年限一起清掉，恢复要重选职位。

### 8. 逐个候选人筛选

读 `document.body.innerText` 一次性看 25-30 个候选人摘要。按硬画像分类：

- `pass`：硬门槛全过 + 方向匹配 + 有 AI 痕迹 → 立即点立即沟通
- `maybe`：硬门槛过，但 AI 痕迹弱、或公司偏小、或第一学历未知 → 攒着汇报
- `reject`：任一硬门槛不过 → 跳过

判断为 pass 后**立即发**，不要先汇报再回头操作。

### 9. 点立即沟通 → 发送

```js
// 找按钮：用 charCode 拼"立即沟通"避免编码问题
var btnText = String.fromCharCode(31435,21363,27807,36890); // 立即沟通
var all = document.querySelectorAll('*');
var found = [];
for (var i=0; i<all.length; i++){
  if (all[i].textContent.trim() === btnText && all[i].childElementCount === 0){
    found.push(all[i]);
  }
}

// 按候选人姓名匹配（不要用索引）
var targetName = '王多睿'; // 用 String.fromCharCode 拼实际字符
for (var k=0; k<found.length; k++){
  var panel = found[k].closest('[class*=directChatButtonPanel]');
  var card = panel;
  for (var j=0; j<15; j++){
    card = card && card.parentElement;
    if (!card) break;
    var nameEl = card.querySelector('[class*=name],[class*=Name]');
    if (nameEl){
      if (nameEl.innerText.trim().indexOf(targetName) >= 0){
        found[k].click();
        return 'CLICKED';
      }
      break;
    }
  }
}
```

弹窗打开后（等 2s），点「发送后留在此页」：

```js
var t = String.fromCharCode(21457,36865,21518,30041,22312,27492,39029); // 发送后留在此页
var all = document.querySelectorAll('*');
for (var i=0; i<all.length; i++){
  if (all[i].textContent.trim() === t && all[i].childElementCount === 0){
    all[i].click(); break;
  }
}
```

3-5 秒后探测弹窗是否关闭，关闭=发送成功：

```js
var modal = document.querySelector('[class*=modal],[class*=Modal],[class*=dialog],[class*=Dialog]');
modal ? 'STILL_OPEN' : 'CLOSED';
```

### 10. 节奏与停止条件

- 相邻两次打招呼之间随机停顿 3-8 秒（用 `sleep` 或 `Start-Sleep` 视 shell）
- 当日累计 40 条 → 提醒用户
- 当日累计 50 条 → 强制停止
- 出现验证码/滑块/登录页/URL 跳出 maimai.cn → 立即停止，告诉用户当前处理到谁

---

## charCode 速查（中文 → unicode）

写代码时遇到中文优先用 `String.fromCharCode(...)`。如果 charCode 凭印象拼错（脉脉姓名很容易出现生僻字），从页面读出来再用：

```js
var t = document.body.innerText;
var idx = t.indexOf('胡渌栋'); // 直接写中文做 indexOf，文本字面量在 JS 里没问题
var seg = t.slice(idx, idx+3);
var codes = [];
for (var i=0; i<seg.length; i++) codes.push(seg.charCodeAt(i));
JSON.stringify(codes); // 拿到正确 charCode 后再用
```

注意：`innerHTML.indexOf('中文')` **始终返回 -1**，必须用 `innerText`。

---

## 与 Claude Code 版（SKILL.md）的差异

| 项 | SKILL.md | USAGE.md |
|---|---|---|
| 触发 | Claude Code Skill 协议自动加载 | 用户/agent 显式 Read |
| 路径 | 假设 `~/.claude/...` 解析正常 | 显式说明 `$HOME` / `$env:USERPROFILE` 探测 |
| shell | bash 风格示例 | bash + PowerShell 双版本 |
| 权限 | 依赖 settings.local.json 免弹窗 | 每条命令需用户手动允许 |
| 画像 | 优先读 memory | memory 不可用，靠用户/JD/job-policies |
| 会话授权 | 一次性会话级授权 | 无此概念，按需逐条 |

---

## 详细规则参考

下列文档跨版本通用，bug 修复会同步：

- [search-service.md](./references/search-service.md) — 搜索服务流程
- [browser-rules.md](./references/browser-rules.md) — CDP 浏览器操作规则
- [persistence.md](./references/persistence.md) — 候选人/统计/画像持久化
- [site-patterns/maimai.md](./references/site-patterns/maimai.md) — 脉脉 DOM 路径与坑
