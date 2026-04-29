# 浏览器操作规则

## 唯一路径

所有脉脉页面操作统一通过 `web-access` CDP Proxy 执行。

Proxy 地址：`http://localhost:3456`

---

## 点击优先级

所有点击操作按以下顺序尝试，成功后立即停止：

1. `POST /clickAt?target=ID` — 模拟真实鼠标事件，首选
2. `POST /click?target=ID` — JS click，次选
3. eval 中 `element.click()` — 一次性兜底，不作默认路径

批量打招呼时禁止用 `element.click()` 作为主路径。

---

## eval 使用规则

复杂脚本前必须先做最小探针：

```bash
# 探针示例
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.title'
```

探针通过后再提交复杂逻辑。探针失败时优先排查：请求体编码、Content-Type、转义方式。

---

## tab 复用规则

- 只复用用户已登录的脉脉 tab，记录其 `targetId`
- 不新开 tab，不新建浏览器上下文
- `targetId` 变化时，自动重新绑定（重新调 `/targets` 找 maimai.cn 的 tab）
- 只有找不到任何脉脉 tab 时，才提示用户重新打开

---

## 截图规则

截图默认禁止。

只有同时满足以下条件才允许：
1. DOM 路径已尝试失败 2 次以上
2. 向用户说明了截图的额外风险（token 消耗、风控风险）
3. 用户明确同意

---

## 子代理限制

以下操作必须由主执行流完成，不起子代理：
- 找已登录 tab
- 读取候选人列表
- 点击候选人卡片
- 发送打招呼

---

## 登录态探针

低成本登录态检查：

```bash
curl -s -X POST "http://localhost:3456/eval?target=ID" --data-raw 'document.title'
```

返回包含「脉脉」的标题 → 登录态正常。
返回登录页相关内容 → 提示用户重新登录。

---

## DOM 路径未知时的探索规则

脉脉的 DOM 路径尚未完全验证，遇到未知路径时：

1. 先用 `document.title` 和 `location.href` 确认当前页面
2. 用 `document.body.innerText.substring(0, 500)` 快速了解页面结构
3. 尝试常见的按钮选择器（见 site-patterns/maimai.md）
4. 如果 2 次尝试失败，向用户说明情况，请用户截图或描述页面状态
5. 将成功的路径记录到 site-patterns/maimai.md，供后续复用
