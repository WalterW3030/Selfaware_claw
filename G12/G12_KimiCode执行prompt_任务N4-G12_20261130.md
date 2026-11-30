# Kimi Code 执行 Prompt · 任务N4-G12 · 2026-11-30

> Walter 本机执行。基线 Good2Eat main@511fdd1d（先 git pull 对齐）。
> 铁律：禁 `?.`/`??`；注释带 `[任务N4-G12]`；只许改下面点名的文件与块；禁 force-push。
> 派单更正声明：原文"recommend.js 里 visionAiCall 的 timeout:180000"全树 grep 零命中，实际超时链=aiGateway cloud.init({timeout:60000}) + 平台硬顶60s（config.json timeout:900 无效）。本 prompt 按实证链施工。
> 配套设计文档：《G12_架构设计_任务N4-G12_20261130.md》（同目录）。

---

## 改动 1：弹窗打开时隐藏人数/菜数行（修复一）

文件：`miniprogram/pages/order/order.wxss` **不改**；只改 `miniprogram/pages/order/order.wxml`。

定位 L33（`<!-- [任务N4-G5]① ...` 注释下方）：

```xml
    <view class="headcount-row">
```

改为：

```xml
    <!-- [任务N4-G12] 弹窗打开时隐藏本行：G11 z-index:200 实测压不住原生 input 层；
         不用 hidden（.headcount-row{display:flex} 会覆盖 [hidden] UA 样式）；三弹窗全覆盖 -->
    <view class="headcount-row" wx:if="{{!(w3.visible || showDietPanel || showVoicePanel)}}">
```

只许这一处。不动 z-index、不动 input、不动弹窗。

---

## 改动 2：recognize 强制同步（修复二）

文件：`miniprogram/common/recommend.js`

定位 recognizeImages 内（约 L637-639）：

```js
    const res = (gateway.invokeTask && typeof gateway.invokeTask === 'function')
      ? await gateway.invokeTask({ mode: 'recognize', messages: recognizeMessages }, _invokeOpts)
      : await gateway.invoke({ mode: 'recognize', messages: recognizeMessages }, _invokeOpts)
```

改为：

```js
    // [任务N4-G12] 识图强制同步：函数60s硬顶下异步 taskWorker 同顶，无预算增益且失败=轮询空转150s更差；
    // 超时治理=aiGateway recognize 专用 50s 结构化超时（见改动 7）。触发器就位+硬顶放宽前异步识图挂账
    const res = await gateway.invoke({ mode: 'recognize', messages: recognizeMessages }, _invokeOpts)
```

---

## 改动 3：aiGateway recognize 50s 结构化超时（修复二，云侧，需重部署云函数）

文件：`miniprogram/cloudfunctions/aiGateway/index.js`

**3a.** 文件顶部 `cloud.init(...)` 之后任意空行处加辅助函数：

```js
// [任务N4-G12] recognize 50s 结构化超时竞速辅助
function sleepMs(ms) {
  return new Promise((resolve) => { setTimeout(resolve, ms) })
}
```

**3b.** 定位 `exports.main` 内（约 L456 起）：

```js
  let res
  const _dispatchT0 = Date.now()
  try {
    res = await dispatch(cfg, msgs)
  } catch (err) {
```

`try {` 与 `res = await dispatch(cfg, msgs)` 之间改为：

```js
  let res
  const _dispatchT0 = Date.now()
  try {
    // [任务N4-G12] recognize 模式 50s 结构化超时：平台函数硬顶60s（官方FAQ实证，config.json timeout:900无效），
    // AI预算60s与硬顶同刻相杀会拿到平台kill的脏错误；race在50s先返回干净结构化timeout。
    // 不动cloud.init全局预算（压50s会涟漪同步推荐链）。竞速失败侧挂空catch防unhandledRejection。
    if (mode === 'recognize') {
      const _disp = dispatch(cfg, msgs)
      _disp.catch(function () {})
      res = await Promise.race([
        _disp,
        sleepMs(50000).then(function () { return { __timeout: true } })
      ])
      if (res && res.__timeout) {
        return { error: 'timeout', mode: mode, detail: '识别超时（>50s），请重试' }
      }
    } else {
      res = await dispatch(cfg, msgs)
    }
  } catch (err) {
```

catch 块其余原样保留。`?.` 禁用故用 `function(){}` 与 `&&` 短路。

---

## 改动 4：W3 attempt 令牌 + 写后失效防护（修复三）

文件：`miniprogram/pages/order/order.js`

**4a.** 三处 w3 初始结构补两个字段：

- data 区 w3 初始（约 L310-321）：`'menuEdited: false` 行后加 `, attempt: 0` 与 `menuNoDish: false`（并入对象字面量）；
- `openW3` 内 w3 字面量（约 L684）：`editMode: false` 后加 `, attempt: 0, menuNoDish: false`；
- `emptyW3()`（约 L986-990）：`editMode: false` 后加 `, attempt: 0, menuNoDish: false`。

**4b.** `onW3PickMode`（约 L696-706）整体替换：

```js
  // [任务N4-G8] 双模式选择：用户显式选 菜单(menu)/识图(food)，带入选发起识别
  // [任务N4-G12] attempt+1：识别在途期间取消/重试/切换的写后失效防护令牌
  onW3PickMode(e) {
    const mode = e.currentTarget.dataset.mode
    const w3 = this.data.w3
    if (!w3.fileID || w3.recognizing) return
    const attempt = (w3.attempt || 0) + 1
    this.setData({
      w3: Object.assign({}, w3, {
        type: mode, recognizing: true, failed: false, failText: '',
        recordText: '', entries: [], menuText: '', menuEdited: false, editMode: false,
        menuNoDish: false, attempt: attempt
      })
    })
    this.runW3Recognize(w3.fileID, mode, attempt)
  },
```

**4c.** `runW3Recognize` 签名行 `async runW3Recognize(fileID, mode) {` 改为 `async runW3Recognize(fileID, mode, attempt) {`；函数体内两处防护：

成功路径——`const record = await rec.recognizeImages(...)` 之后、`const type = this.resolveRecognizeType(...)` 之前插入：

```js
      // [任务N4-G12] 写后失效防护：取消/重拍/重试后 attempt 或 recognizing 已变 → 丢弃本次结果
      const _curW3 = this.data.w3
      if (_curW3.attempt !== attempt || !_curW3.recognizing) {
        console.log('[任务N4-G12] 识图结果丢弃（窗口已关闭或已发起新识别）attempt=' + attempt)
        return
      }
```

异常路径——`catch (e) {` 之后第一行插入：

```js
      const _curW3 = this.data.w3
      if (_curW3.attempt !== attempt || !_curW3.recognizing) {
        console.log('[任务N4-G12] 识图异常丢弃（窗口已关闭或已发起新识别）attempt=' + attempt)
        return
      }
```

**4d.** `onW3SwitchMode`（约 L709-717）的 Object.assign 里补 `menuNoDish: false,`（与 recordText 等同列）。

**4e.** `onTapDraft` 的 w3 字面量（约 L970-979）补 `attempt: 0, menuNoDish: false,`。

**4f.** 新增 `onW3Retry`（放在 `onW3SwitchMode` 之后即可）：

```js
  // [任务N4-G12] 失败态同照片重试：attempt+1 防写后失效，免重拍
  onW3Retry() {
    const w3 = this.data.w3
    if (w3.recognizing || !w3.fileID || !w3.type) return
    const attempt = (w3.attempt || 0) + 1
    this.setData({
      w3: Object.assign({}, w3, {
        recognizing: true, failed: false, failText: '',
        recordText: '', entries: [], menuText: '', menuEdited: false, menuNoDish: false,
        attempt: attempt
      })
    })
    this.runW3Recognize(w3.fileID, w3.type, attempt)
  },
```

---

## 改动 5：W3 失败态加重试/切换入口（修复三）

文件：`miniprogram/pages/order/order.wxml`

定位失败块（约 L258-260）：

```xml
      <block wx:elif="{{w3.failed}}">
        <view class="w3-status">{{w3.failText || langPack['order.w3.failed']}}</view>
      </block>
```

改为：

```xml
      <block wx:elif="{{w3.failed}}">
        <view class="w3-status">{{w3.failText || langPack['order.w3.failed']}}</view>
        <!-- [任务N4-G12] 失败态同照片重试/切换模式入口：异常后免重拍重试（Walter"异常需重试"实测） -->
        <view class="w3-mode-row">
          <view class="w3-mode-item" bindtap="onW3Retry">{{langPack['order.w3.retry']}}</view>
          <view class="w3-mode-item" bindtap="onW3SwitchMode">{{langPack['order.w3.switchMode']}}</view>
        </view>
      </block>
```

---

## 改动 6：退化输出过滤 + 菜单近空如实提示（修复四）

文件：`miniprogram/pages/order/order.js`

**6a.** `parseRecognizeRows` 内，定位（约 L870 附近）：

```js
      if (_isHeader || fields[0].indexOf('图') === 0 && fields.length < 3) continue
      const _rest = fields.slice(2)
```

两行之间插入：

```js
      // [任务N4-G12] 退化输出过滤：位置标注行/纯序号名/价格充当菜名 → 残渣不入选（模型高难度图波动兜底）
      const _nameRaw = String(fields[1] || '').trim()
      const _isPosOnly = /^图\s*\d+[-—–]\s*[①-⑳0-9]+[.、]?$/.test(_nameRaw) ||
        /^(左上|左中|左下|右上|右中|右下|中央|正中|上方|下方|左侧|右侧)$/.test(_nameRaw)
      const _isSeqOnly = /^[①-⑳㊀-㉟0-9]{1,3}[.、]?$/.test(_nameRaw)
      const _isPriceAsName = /^[¥￥]?\s*\d+(\.\d+)?\s*元?$/.test(_nameRaw)
      if (!_nameRaw || _isPosOnly || _isSeqOnly || _isPriceAsName) continue
```

**6b.** `parseRecognizeRecord` 内，定位 `const entries = itemEntries.length ? itemEntries : menuEntries` 之后插入：

```js
    // [任务N4-G12] 菜单近空退化判定：段标记存在 + 过滤后零条目 + 段内有非空行 → 残渣态如实提示
    const menuDegraded = sec.hasMenuSection && menuEntries.length === 0 &&
      sec.menuLines.some(function (l) { return String(l || '').trim() })
```

return 语句改为：

```js
    return { entries: entries, menuText: menuText, hasMenuSection: sec.hasMenuSection, itemEntries: itemEntries, menuEntries: menuEntries, menuDegraded: menuDegraded }
```

**6c.** `runW3Recognize` 成功路径的 `this.setData({...})` 内两处：

- `'w3.menuText': parsed.menuText || (type === 'menu' ? (record.text || '') : ''),` 改为
  `'w3.menuText': parsed.menuText || (type === 'menu' && !parsed.menuDegraded ? (record.text || '') : ''),`
  （G8 回退收紧：退化态不再原文直填——残渣正是本 bug 来源；非退化路径行为字节级不变）
- `'w3.menuEdited': false` 行后加一行：`'w3.menuNoDish': !!parsed.menuDegraded,`

**6d.** `miniprogram/pages/order/order.wxml` 菜单类块（`wx:else` 内，约 L288-292）`{{langPack['order.w3.menuHint']}}` 行后加：

```xml
          <!-- [任务N4-G12] 菜单近空退化如实提示：残渣不入编辑框 -->
          <view class="w3-hint" wx:if="{{w3.menuNoDish && !w3.menuText}}">{{langPack['order.w3.menuNoDish']}}</view>
```

图文类菜单区（`wx:if="{{w3.menuText}}"` 块，约 L272-278）`{{langPack['order.w3.foodMenuHint']}}` 行后加同一行。

---

## 改动 7：locale 两个新键（修复三/四，三语）

文件：`miniprogram/locale/zh-Hans.js`、`zh-Hant.js`、`en.js`

`'order.w3.retake'` 行附近各加两条：

- zh-Hans：`'order.w3.retry': '重试',` 与 `'order.w3.menuNoDish': '未识别到菜名，请重拍或手动输入',`
- zh-Hant：`'order.w3.retry': '重試',` 与 `'order.w3.menuNoDish': '未識別到菜名，請重拍或手動輸入',`
- en：`'order.w3.retry': 'Retry',` 与 `'order.w3.menuNoDish': 'No dish names recognized. Please retake or type manually.',`

（关键词唯一来源=locale 清单文件，零硬编码照旧。）

---

## 改动 8：新增 D 组单测（修复四）

文件：`tests/unit.test.js`（文件尾 C 组之后追加）

```js
// ── D. [任务N4-G12] 退化输出过滤与菜单近空判定 ─────────────────────
test('D1 菜单段位置标注行/价格残行被过滤，真菜名保留', () => {
  const text = ['【识图记录】', '- 图1：菜单', '  - 【菜单记录】',
    '    - 图1-① | 左上 | 无 | 模糊',
    '    - 2 | ¥38 | 无 | 模糊',
    '    - 1 | 宫保鸡丁 | ¥28 | 无 | 清晰'].join('\n')
  const r = ctx.parseRecognizeRecord.call(ctx, text)
  assert.equal(r.menuEntries.length, 1)
  assert.equal(r.menuEntries[0].name, '宫保鸡丁')
  assert.equal(r.menuDegraded, false)
})

test('D2 菜单段全残渣 → menuDegraded=true（如实提示路径）', () => {
  const text = ['【识图记录】', '- 图1：菜单', '  - 【菜单记录】',
    '    - 图1-① | 左上 | 无 | 模糊',
    '    - 图1-② | 中央 | 无 | 模糊'].join('\n')
  const r = ctx.parseRecognizeRecord.call(ctx, text)
  assert.equal(r.menuEntries.length, 0)
  assert.equal(r.menuDegraded, true)
})

test('D3 无段标记旧格式不受退化判定误伤', () => {
  const text = '【识图记录】\n- 图1：菜单\n  - 1 | 宫保鸡丁 | ¥28 | 无 | 清晰'
  const r = ctx.parseRecognizeRecord.call(ctx, text)
  assert.equal(r.hasMenuSection, false)
  assert.equal(r.menuDegraded, false)
})

test('D4 对象段位置标注行被过滤', () => {
  const text = ['【识图记录】', '- 图1：餐桌', '  - 【对象记录】',
    '    - 图1-① | 左上 | 无 | 模糊',
    '    - 中央 | 红烧肉 | 🌶×2 | 清晰'].join('\n')
  const r = ctx.parseRecognizeRecord.call(ctx, text)
  assert.equal(r.itemEntries.length, 1)
  assert.equal(r.entries.length, 1)
  assert.equal(r.entries[0].name, '红烧肉')
})
```

---

## 验收（老规矩）

1. `node --check` 改动 JS 全过（order.js / recommend.js / aiGateway/index.js / locale 三文件 / unit.test.js）。
2. 全仓 `?.`/`??` 零命中保持。
3. 单测全绿（现有 19 项 + 新增 D 组 4 项）。
4. 注释带 `[任务N4-G12]`。
5. 直落 main，禁 force-push，报 commit 号。
6. **云函数 aiGateway 需微信开发者工具重新上传部署**，改动 3 才生效（本侧无云环境未实测，Walter 实测）。
7. 完工自报附**一次退化输入的原文日志样例 + 解析前后对照**（G11 promptVersion 回显取样）。
8. 异步识图挂账声明：本轮未启用 invokeTask 识图路由；解冻条件=触发器控制台就位 + 平台硬顶放宽，详见设计文档修复二。
