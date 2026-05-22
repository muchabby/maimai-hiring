---
domain: maimai.cn
aliases: [脉脉, 脉脉招聘]
updated: 2026-04-29
verified: true
note: 以下路径均经 2026-04-29 实际操作验证
---

## 平台特征（待验证）

- 脉脉招聘 HR 端入口：`https://maimai.cn/` 登录后进入招聘管理
- 人才搜索页可能位于：`https://maimai.cn/talent/search` 或导航菜单中的「人才搜索」
- 前端框架：React（推测）
- 候选人资料可能部分脱敏（姓名显示为「林**」）

## 平台特征

- HR 端入口：`https://maimai.cn/ent/v41/recruit/talents?tab=2`（人才银行页面）
- 前端框架：React + Ant Design（class 名带 hash，如 `___3rPz3`）
- 中文字符无法通过 `innerHTML.indexOf()` 直接搜索，需用 `innerText` 或 `String.fromCharCode()` 构造目标字符串

## 已验证模式

### 职位选择器（左上角「不限职位」）

```js
// 点击打开下拉
document.querySelector('.positionName___1YP3f').click()  // 或用 /click 接口

// 读取所有职位选项
document.querySelectorAll('[class*=itemStyle___]')
// 每项 innerText 格式：「职位名 金牌? N待处理 公司 城市 负责人 日期」

// 点击目标职位（如索引2）
document.querySelectorAll('[class*=itemStyle___]')[2].click()

// 确认已选中
document.querySelector('.positionNameText___2_S9J').innerText  // 返回职位名
```

### Tab 切换（推荐/AI招聘/搜索/待处理投递等）

```js
// 列出所有 tab
document.querySelectorAll('.tabContent___3rPz3')
// 2026-05-22 实测顺序：0=推荐, 1=AI招聘, 2=搜索, 3=待处理投递, 4=跟进中, 5=我发起, 6=不合适, 7=职位访客, 8=员工推广

// 切换到搜索 tab —— 不要写死索引，用文本匹配更稳
var tabs = document.querySelectorAll('.tabContent___3rPz3');
for (var i=0; i<tabs.length; i++){
  if (tabs[i].innerText.trim() === String.fromCharCode(25628,32034)){ // 搜索
    tabs[i].click(); break;
  }
}
```

**注意：**
- `.tabContent___3rPz3` 不能用 `/click` 接口（返回错误），必须用 eval 中的 `.click()`
- 脉脉 2026 年新增了「AI招聘」tab，把"搜索"从 index 1 挤到 index 2；后续可能继续变。**不要写死索引**，按 `innerText` 匹配中文名

### 搜索条件面板

搜索 tab 下，左侧条件面板结构：

```js
// 所有条件行（城市/学历/工作年限等）
document.querySelectorAll('[class*=header___4eAyg]')
// index: 0=城市地区, 1=学历要求, 2=工作年限, 3=就职公司, 4=职位名称, 5=行业方向...

// 点击展开某条件（如工作年限）
document.querySelectorAll('[class*=header___4eAyg]')[2].click()

// 展开后的选项（工作年限）
document.querySelectorAll('.content___6LPBl')
// index: 0=在校/应届, 1=1年以内, 2=1-3年, 3=3-5年, 4=5-10年, 5=10年以上
// 已选中的带 class: selected___whuYx

// 点击选项
document.querySelectorAll('.content___6LPBl')[4].click()  // 选5-10年
```

**注意：** 点击选项后面板会收起，`.content___6LPBl` 消失，需重新展开才能继续操作。

### 关键词输入框

```js
// 关键词输入框（index 1，placeholder 含「搜索提示」）
var inp = document.querySelectorAll('input')[1]

// 清空
inp.focus(); inp.select(); document.execCommand('selectAll'); document.execCommand('delete')

// 输入（只能输入英文/数字，中文会乱码）
var setter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set
setter.call(inp, 'UE Gameplay')
inp.dispatchEvent(new Event('input', {bubbles: true}))

// 触发搜索
inp.dispatchEvent(new KeyboardEvent('keydown', {key:'Enter', keyCode:13, bubbles:true}))
inp.dispatchEvent(new KeyboardEvent('keyup', {key:'Enter', keyCode:13, bubbles:true}))
```

### 读取候选人列表

搜索结果直接在 `document.body.innerText` 中，无需点击卡片。每个候选人信息包含：
姓名、活跃状态、年龄、工作年限、学历、城市、期望薪资/职位、职业标签、工作经历摘要。

结果数量：`document.body.innerText` 中搜索「共找到 N 人才」。

### 「立即沟通」按钮

```js
// 找所有「立即沟通」叶子按钮（用 charCode 避免中文编码问题）
var target = String.fromCharCode(31435,21363,27807,36890)  // 立即沟通
var all = document.querySelectorAll('*')
var found = []
for(var i=0;i<all.length;i++){
  if(all[i].textContent.trim()===target && all[i].childElementCount===0){
    found.push(all[i])
  }
}
// found[N] 对应第 N 个候选人的按钮

// 确认按钮对应的候选人姓名（通过 directChatButtonPanel 向上找）
found.forEach(function(btn, idx){
  var panel = btn.closest('[class*=directChatButtonPanel]')
  var card = panel
  for(var j=0;j<15;j++){
    card = card.parentElement
    if(!card) break
    var nameEl = card.querySelector('[class*=name],[class*=Name]')
    if(nameEl){ console.log(idx+':'+nameEl.innerText.trim()); break; }
  }
})
```

**注意：** 发送成功后候选人从列表消失，按钮索引会变化，每次点击前需重新确认索引。

### 发送弹窗

点击「立即沟通」后弹出对话框，结构：
- 候选人姓名 + 当前职位
- 「加入职位」已自动关联当前选中的职位
- 默认模板（39/300字）
- 「发送后继续沟通」/ 「发送后留在此页」两个按钮

```js
// 点击「发送后留在此页」
var target = String.fromCharCode(21457,36865,21518,30041,22312,27492,39029)  // 发送后留在此页
var all = document.querySelectorAll('*')
for(var i=0;i<all.length;i++){
  if(all[i].textContent.trim()===target && all[i].childElementCount===0){
    all[i].click(); break;
  }
}

// 确认发送成功（弹窗消失）
var modal = document.querySelector('[class*=modal],[class*=Modal],[class*=dialog],[class*=Dialog]')
// modal === null 表示发送成功
```

### 工作年限自定义范围（2年-8年）

年限条件只支持单选，无法多选。要设置范围需用「自定义」：

```js
// 1. 展开工作年限面板
document.querySelectorAll('[class*=header___4eAyg]')[2].click()
// 等待 0.8s

// 2. 点击「自定义」选项（charCode 避免中文编码问题）
var target = String.fromCharCode(33258,23450,20041)  // 自定义
var all = document.querySelectorAll('*')
for(var i=0;i<all.length;i++){
  if(all[i].textContent.trim()===target && all[i].childElementCount===0){ all[i].click(); break; }
}
// 等待 0.5s

// 3. 触发最低年限 combobox 展开（index 1）
var inp = document.querySelectorAll('input[role=combobox]')[1]
inp.click(); inp.dispatchEvent(new MouseEvent('mousedown', {bubbles:true}))
// 等待 0.5s

// 4. 选择最低年限（选项在 aria-owns 对应的 listbox 里）
var listId = inp.getAttribute('aria-owns')
var items = document.getElementById(listId).parentElement.querySelectorAll('[class*=option]')
// 选项格式：0:不限 1:不限 2:空 3:在校/应届 4:在校/应届 5:1年 6:1年 7:2年 8:2年 ...（每个值有两个节点）
items[7].click()  // 2年

// 5. 触发最高年限 combobox 展开（index 2）
var inp2 = document.querySelectorAll('input[role=combobox]')[2]
inp2.click(); inp2.dispatchEvent(new MouseEvent('mousedown', {bubbles:true}))
// 等待 0.5s

// 6. 选择最高年限
var listId2 = inp2.getAttribute('aria-owns')
var items2 = document.getElementById(listId2).parentElement.querySelectorAll('[class*=option]')
// 选项从2年开始：0:不限 1:不限 2:空 3:2年 4:2年 5:3年 6:3年 ... 15:8年 16:8年
items2[15].click()  // 8年

// 7. 点击「确定」
var confirm = String.fromCharCode(30830,23450)  // 确定
for(var i=0;i<all.length;i++){
  if(all[i].textContent.trim()===confirm && all[i].childElementCount===0){ all[i].click(); break; }
}
```

**注意：** 年限条件不支持多选（选第二个会覆盖第一个），必须用自定义范围。

### 关键词与「职位名称」筛选项的区别

搜索 tab 有两个文本输入：

| input 索引 | 用途 | placeholder | 中文输入 |
|---|---|---|---|
| `input[1]` | 顶部关键词框 | 「输入带双引号的完整词组…」 | CDP 写 ASCII 安全，写中文也不乱码（用 `String.fromCharCode` 拼） |
| `input[3]`（需先展开「职位名称」筛选项才出现） | 按职位名缩窄 | 「请输入职位名称」 | 同上，写中文不乱码 |

**实测结论（2026-05-22）：**
- 单写 `IT`：命中"IT工程师/桌面运维/IT技术支持"，IT 经理岗匹配率低
- 单写 `AI`：命中算法/AI产品经理，跑题
- 组合 `IT经理 AI`：命中"IT背景+AI项目"候选人，PASS 率最高
- **完全不填关键词，靠脉脉默认推荐**：对管理岗反而最准
- 「职位名称: IT经理」是模糊拆词匹配，会把"IT"和"经理"分开命中，效果差

### 搜索条件「清空」按钮的副作用

搜索条件区右上角的「清空」按钮会**把选职位时自动预填的默认条件一起清掉**（城市、学历、工作年限）。

恢复默认条件的最简方式：**重新在左上角职位下拉里选一遍该职位**，脉脉会重新预填。

```js
// 重选职位 → 自动恢复城市/学历/年限默认条件
document.querySelector('.positionName___1YP3f').click()
// 等 1s 后从下拉里点目标职位
```

不要试图手动重设这三项，城市选择器结构复杂、容易选错。

## 已知陷阱

- `innerHTML.indexOf('中文')` 始终返回 -1，必须用 `innerText` 或 `String.fromCharCode()` 搜索中文
- `.tabContent___3rPz3` 的 `.click()` 在 eval 中有效，但 `/click` 接口会点到错误元素
- 工作年限选项点击后面板立即收起，不能连续点多个选项（需重新展开）
- 「立即沟通」按钮发送成功后候选人从列表消失，剩余按钮索引重新排列
- 弹窗中职位会自动关联左上角当前选中的职位，打招呼前必须先选好职位
- 「清空」按钮会把职位预填的城市/学历/年限一起清掉，要重选职位才能恢复
- Tab 索引会随脉脉版本变化（2026 新增 AI招聘 tab 后已变过一次），按文本匹配而非索引
- 候选人姓名 charCode 别凭印象拼，从 `document.body.innerText.indexOf(...)` 取实际值再用

## 更新记录

- 2026-04-29：首次实际操作验证，记录所有已验证路径
- 2026-05-22：tab 顺序更新（新增 AI招聘）；补「清空」副作用、关键词组合实测、职位名称 input[3] 可输中文
