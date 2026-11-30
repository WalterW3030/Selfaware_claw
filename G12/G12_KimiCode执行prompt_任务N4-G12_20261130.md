# Kimi Code 执行 Prompt · 任务N4-G12 · 2026-11-30（21:21 增补修订版）

> Walter 本机执行。基线 Good2Eat main@511fdd1d（先 git pull 对齐）。
> 铁律：禁 `?.`/`??`；注释带 `[任务N4-G12]`；只许改下面点名的文件与块；禁 force-push。
> 更正声明（不覆盖）：原文"recommend.js visionAiCall timeout:180000"全树 grep 零命中，实际超时链=cloud.init({timeout:60000})+平台硬顶60s（config.json timeout:900 无效），本 prompt 按实证链施工。
> 21:21 增补：改动 9=实证日志两实锤（草稿链路），改动 10=模式选择即时化，改动 11=菜单语言与完整性。配套设计文档同目录。

---

## 改动 1：弹窗打开时隐藏人数/菜数行（修复一）

文件：`miniprogram/pages/order/order.wxml`

定位 L33（`<!-- [任务N4-G5]① ...` 注释下方）`<view class="headcount-row">`，改为：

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
    // 超时治理=aiGateway recognize 专用 50s 结构化超时（改动 3）。触发器就位+硬顶放宽前异步识图挂账
    const res = await gateway.invoke({ mode: 'recognize', messages: recognizeMessages }, _invokeOpts)
```

---

## 改动 3：aiGateway recognize 50s 结构化超时（修复二，云侧，需重部署）

文件：`miniprogram/cloudfunctions/aiGateway/index.js`

**3a.** `cloud.init(...)` 之后加辅助函数：

```js
// [任务N4-G12] recognize 50s 结构化超时竞速辅助
function sleepMs(ms) {
  return new Promise((resolve) => { setTimeout(resolve, ms) })
}
```

**3b.** `exports.main` 内定位：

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

catch 块其余原样保留。

---

## 改动 4：W3 attempt 令牌 + 写后失效防护（修复三）

文件：`miniprogram/pages/order/order.js`

**4a.** 四处 w3 初始结构补字段（`uploading: false, attempt: 0, menuNoDish: false, itemRaw: '', hasMenuSection: false`）：

- data 区 w3 初始（约 L310-321）；
- `openW3` 内 w3 字面量（约 L684）；
- `emptyW3()`（约 L986-990）；
- `onTapDraft` 的 w3 字面量（约 L970-979）。

**4b.** `onW3PickMode` 整体替换：

```js
  // [任务N4-G8] 双模式选择：用户显式选 菜单(menu)/识图(food)，带入选发起识别
  // [任务N4-G12] attempt+1=写后失效防护令牌；fileID 未就绪=上传中，toast 后用户再点即发
  onW3PickMode(e) {
    const mode = e.currentTarget.dataset.mode
    const w3 = this.data.w3
    if (w3.recognizing) return
    if (!w3.fileID) {
      wx.showToast({ title: i18n.t('order.photo.uploadingToast'), icon: 'none' })
      return
    }
    const attempt = (w3.attempt || 0) + 1
    this.setData({
      w3: Object.assign({}, w3, {
        type: mode, recognizing: true, failed: false, failText: '',
        recordText: '', entries: [], menuText: '', menuEdited: false, editMode: false,
        menuNoDish: false, itemRaw: '', hasMenuSection: false, attempt: attempt
      })
    })
    this.runW3Recognize(w3.fileID, mode, attempt)
  },
```

**4c.** `runW3Recognize` 签名 `async runW3Recognize(fileID, mode, attempt) {`；成功路径 `const record = await rec.recognizeImages(...)` 之后插入：

```js
      // [任务N4-G12] 写后失效防护：取消/重拍/重试后 attempt 或 recognizing 已变 → 丢弃本次结果
      const _curW3 = this.data.w3
      if (_curW3.attempt !== attempt || !_curW3.recognizing) {
        console.log('[任务N4-G12] 识图结果丢弃（窗口已关闭或已发起新识别）attempt=' + attempt)
        return
      }
```

异常路径 `catch (e) {` 后第一行插入同款（日志文案"识图异常丢弃"）。

**4d.** `onW3SwitchMode` 的 Object.assign 里补 `menuNoDish: false, itemRaw: '', hasMenuSection: false,`。

**4e.** 新增 `onW3Retry`（放 `onW3SwitchMode` 之后）：

```js
  // [任务N4-G12] 失败态同照片重试：attempt+1 防写后失效，免重拍
  onW3Retry() {
    const w3 = this.data.w3
    if (w3.recognizing) return
    if (!w3.fileID) {
      wx.showToast({ title: i18n.t('order.photo.uploadingToast'), icon: 'none' })
      return
    }
    if (!w3.type) return
    const attempt = (w3.attempt || 0) + 1
    this.setData({
      w3: Object.assign({}, w3, {
        recognizing: true, failed: false, failText: '',
        recordText: '', entries: [], menuText: '', menuEdited: false,
        menuNoDish: false, itemRaw: '', hasMenuSection: false,
        attempt: attempt
      })
    })
    this.runW3Recognize(w3.fileID, w3.type, attempt)
  },
```

---

## 改动 5：W3 失败态加重试/切换入口（修复三）

文件：`miniprogram/pages/order/order.wxml`

定位失败块（约 L258-260）改为：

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

**6a.** `parseRecognizeRows` 内，定位：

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

**6b.** `parseRecognizeRecord` 内，`const entries = itemEntries.length ? itemEntries : menuEntries` 之后插入：

```js
    // [任务N4-G12] 对象段原文保留（itemRaw，写入链路用）+ 菜单近空退化判定
    const itemRaw = sec.itemLines.join('\n').trim()
    const menuDegraded = sec.hasMenuSection && menuEntries.length === 0 &&
      sec.menuLines.some(function (l) { return String(l || '').trim() })
```

return 改为：

```js
    return { entries: entries, menuText: menuText, hasMenuSection: sec.hasMenuSection, itemEntries: itemEntries, menuEntries: menuEntries, menuDegraded: menuDegraded, itemRaw: itemRaw }
```

**6c.** `runW3Recognize` 成功路径 setData 内三处：

- `'w3.menuText': parsed.menuText || (type === 'menu' ? (record.text || '') : ''),` 改为
  `'w3.menuText': parsed.menuText || (type === 'menu' && !parsed.menuDegraded ? (record.text || '') : ''),`
- `'w3.menuEdited': false` 行后加两行：
  `'w3.menuNoDish': !!parsed.menuDegraded,`
  `'w3.itemRaw': parsed.itemRaw || '', 'w3.hasMenuSection': !!parsed.hasMenuSection,`

**6d.** `miniprogram/pages/order/order.wxml` 两处菜单提示：

- 菜单类块（`wx:else` 内）`{{langPack['order.w3.menuHint']}}` 行后加：
  `<view class="w3-hint" wx:if="{{w3.menuNoDish && !w3.menuText}}">{{langPack['order.w3.menuNoDish']}}</view>`（带 6 行注释：`[任务N4-G12] 菜单近空退化如实提示：残渣不入编辑框`）
- 图文类菜单区（`wx:if="{{w3.menuText}}"` 块）`{{langPack['order.w3.foodMenuHint']}}` 行后加同一行。

---

## 改动 7：locale 新键（修复三/四/五，三语）

文件：`miniprogram/locale/zh-Hans.js`、`zh-Hant.js`、`en.js`

- zh-Hans：`'order.w3.retry': '重试',` / `'order.w3.menuNoDish': '未识别到菜名，请重拍或手动输入',` / `'order.photo.uploadingToast': '图片上传中，请稍候',`
- zh-Hant：`'重試',` / `'未識別到菜名，請重拍或手動輸入',` / `'圖片上傳中，請稍候',`
- en：`'Retry',` / `'No dish names recognized. Please retake or type manually.',` / `'Uploading image, please wait',`

---

## 改动 8：新增单测（修复四 + 实锤②）

文件：`tests/unit.test.js`（C 组之后追加 D 组，B 组之后追加 B9）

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

test('D5 itemRaw 保留对象段原文（实锤②修复的数据面）', () => {
  const text = ['【识图记录】', '- 图1：菜单', '  - 【菜单记录】',
    '    - 1 | 宫保鸡丁 | ¥28 | 无 | 清晰',
    '  - 【对象记录】',
    '    - 中央 | 红烧肉 | 🌶×2 | 清晰'].join('\n')
  const r = ctx.parseRecognizeRecord.call(ctx, text)
  assert.ok(r.itemRaw.indexOf('红烧肉') >= 0)
  assert.ok(r.itemRaw.indexOf('中央') >= 0)
})
```

B9（放 B8 之后）：

```js
test('B9 [任务N4-G12] 条目快照写入 read 原样返回', () => {
  const entries = [{ n: 1, name: '宫保鸡丁', price: '¥28', conf: '清晰', x: 50, y: 50 }]
  const w = recognizeDraft.confirmWrite({ menuText: '宫保鸡丁　¥28', itemText: '', type: 'menu', fileID: 'f1', source: 'camera', entries: entries })
  assert.equal(w.ok, true)
  const d = recognizeDraft.read()
  assert.equal(Array.isArray(d.entries), true)
  assert.equal(d.entries.length, 1)
  assert.equal(d.entries[0].name, '宫保鸡丁')
  recognizeDraft.clear('test_b9')
})
```

---

## 改动 9：草稿链路两实锤修复（修复三，实证日志定因）

**实锤①**：onTapDraft 对格式化存储文本二次 parse 得全零覆盖写入；**实锤②**：对象段 18 条写入时 itemText=0。

### 9a. recognize_draft.js 暂存 v3

文件：`miniprogram/common/recognize_draft.js`

confirmWrite 的 draft 对象构造中，`source: p.source || 'unknown'` 之前加 `entries: Array.isArray(p.entries) ? p.entries : [],`；`itemText: type === 'menu' ? '' : itemText,` 改为 `itemText: itemText,`（上方注释块加一行：`// [任务N4-G12] itemText 不再按 type 强制清空：菜单类云端双段输出时保留对象段原文（Walter 实证对象段丢失修复）；不传即为空`）。

read() 返回对象加 `entries: Array.isArray(d.entries) ? d.entries : [],`；migrateLegacy 两个 return 对象各加 `entries: [],`（上方加 [任务N4-G12] 注释：旧版无快照，按空数组，onTapDraft 回退原解析）。

### 9b. onW3Confirm 升级双段写入

文件：`miniprogram/pages/order/order.js`，`onW3Confirm` 整体替换：

```js
  // 确认 → 写 recognize_draft（④确认才写）
  // [任务N4-G12] 双段+快照写入升级：修实锤②（菜单类双段输出时对象段原文保留）与实锤①（条目快照随暂存往返，重开不再二次解析）
  onW3Confirm() {
    const w3 = this.data.w3
    if (w3.type === 'menu' && !(w3.menuText || '').trim()) {
      console.error('[任务N4] W3菜单类确认被门禁拦截：文本为空')
      return
    }
    const p = { fileID: w3.fileID, type: w3.type, source: w3.source, entries: w3.entries || [] }
    if (w3.type === 'menu') {
      p.menuText = w3.menuText.trim()
      p.itemText = w3.hasMenuSection ? (w3.itemRaw || '') : ''
    } else {
      p.menuText = (w3.menuText || '').trim()
      p.itemText = w3.itemRaw || this.buildItemText(w3.entries)
    }
    const r = recognizeDraft.confirmWrite(p)
    if (!r.ok) {
      wx.showToast({ title: '写入失败，请重试', icon: 'none' })
      return
    }
    this.setData({ recognizeDraft: r.draft, w3: this.emptyW3() })
  },
```

### 9c. onW3SaveMenu 带快照

`onW3SaveMenu` 的 confirmWrite 入参加 `entries: w3.entries || [],`。

### 9d. onTapDraft 快照优先

`onTapDraft` 整体替换：

```js
  // [任务N4-F4]④ 参考块→W3 回退路径：点按 draft 参考块重开 W3，预填暂存内容可改；
  // 暂存保留到 确认覆盖/手动删除/发送成功 三者之一
  // [任务N4-G12] 实锤①修复：条目恢复优先用确认时快照——原实现对格式化存储文本二次 parseRecognizeRecord
  // 必得 0/0 且覆盖写入（Walter 实证日志）；旧暂存（无快照）回退原解析兼容
  onTapDraft() {
    const draft = this.data.recognizeDraft
    if (!draft) return
    let entries = []
    if (Array.isArray(draft.entries) && draft.entries.length) {
      entries = draft.entries
    } else if (draft.type === 'food' && draft.itemText) {
      entries = this.parseRecognizeRecord(draft.itemText).entries
    } else if (draft.menuText) {
      entries = this.parseRecognizeRecord(draft.menuText).menuEntries
      console.log('[任务N4-G12] 旧版暂存无条目快照，回退原文解析: entries=' + entries.length)
    }
    this.setData({
      w3: {
        visible: true, recognizing: false, failed: false, failText: '',
        type: draft.type, image: draft.fileID || '', fileID: draft.fileID || '',
        source: draft.source || 'unknown',
        recordText: draft.itemText || draft.menuText,
        entries: entries,
        menuText: draft.menuText || '',
        menuEdited: true, editMode: true,
        uploading: false, attempt: 0, menuNoDish: false, itemRaw: draft.itemText || '', hasMenuSection: !!draft.itemText
      }
    })
  },
```

---

## 改动 10：模式选择提到所有云调用之前（修复五）

**实证**：点餐页链 onTapPhoto=chooseImage→**uploadFile(云)**→openW3；首页链 index handleCapture=chooseImage→**uploadFile(云)**→navigate→order onLoad 才 openW3。两条链模式选择都被上传阻塞；draft.read=本地 storage 非瓶颈。改并行上传：

### 10a. order.js 新增 startW3Upload + onTapPhoto 即时开窗

`onTapPhoto`（约 L651-667）整体替换：

```js
  // ③W2照片输入口：选图→【任务N4-G12】立即开窗（模式选择即时出现）+ 并行上传云存储
  onTapPhoto() {
    wx.chooseImage({
      count: 1,
      sourceType: ['camera', 'album'],
      success: (res) => {
        const filePath = res.tempFilePaths && res.tempFilePaths[0]
        if (!filePath) return
        // [任务N4-G12] 先开窗（模式选择零延迟），上传与模式阅读并行
        this.openW3({ fileID: '', image: filePath })
        this.startW3Upload(filePath)
      }
    })
  },

  // [任务N4-G12] W3 并行上传：fileID 就绪前模式项不可发起（onW3PickMode 护栏）；
  // 护栏=w3.visible && w3.image===filePath 防取消后脏写；取消中上传完成=孤儿文件，可忽略
  startW3Upload(filePath) {
    const ctxImage = filePath
    this.setData({ 'w3.uploading': true })
    wx.cloud.uploadFile({
      cloudPath: 'recognize/' + Date.now() + '.jpg',
      filePath: filePath,
      success: (upRes) => {
        const fileID = upRes && upRes.fileID
        const w3 = this.data.w3
        if (typeof fileID !== 'string' || fileID === '') {
          console.error('[任务N4-G12] 上传成功未返回 fileID', upRes)
          if (w3.visible && w3.image === ctxImage) {
            this.setData({ 'w3.uploading': false, 'w3.failed': true, 'w3.failText': i18n.t('order.photo.uploadFailToast') })
          }
          return
        }
        if (w3.visible && w3.image === ctxImage) {
          this.setData({ 'w3.fileID': fileID, 'w3.uploading': false })
        } else {
          console.log('[任务N4-G12] 上传完成但窗口已关闭，fileID 丢弃（孤儿文件可忽略）')
        }
      },
      fail: (err) => {
        console.error('[任务N4-G12] 上传云存储失败', err)
        const w3 = this.data.w3
        if (w3.visible && w3.image === ctxImage) {
          this.setData({ 'w3.uploading': false, 'w3.failed': true, 'w3.failText': i18n.t('order.photo.uploadFailToast') })
        }
      }
    })
  },
```

### 10b. order.js onLoad 首页链带参分支替换

定位（约 L363-367）：

```js
    const opt = options || {}
    if (opt.recognize === '1' && typeof opt.fileID === 'string' && opt.fileID !== '') {
      this.openW3({ fileID: safeDecodeUrlParam(opt.fileID), image: safeDecodeUrlParam(typeof opt.image === 'string' ? opt.image : '') })
    }
```

改为：

```js
    const opt = options || {}
    if (opt.recognize === '1') {
      const _img = safeDecodeUrlParam(typeof opt.image === 'string' ? opt.image : '')
      const _fid = safeDecodeUrlParam(typeof opt.fileID === 'string' ? opt.fileID : '')
      if (_fid) {
        // 旧版 index 构建带 fileID 路径：直接开窗（兼容回退）
        this.openW3({ fileID: _fid, image: _img })
      } else if (_img) {
        // [任务N4-G12] 首页链改并行上传：不再等 index 上传完才跳页，模式选择即时出现
        this.openW3({ fileID: '', image: _img })
        this.startW3Upload(_img)
      }
    }
```

### 10c. index.js 删上传、立即跳页

文件：`miniprogram/pages/index/index.js`，`handleCapture` 的 `success` 回调整体替换：

```js
      success: (res) => {
        const filePath = res.tempFilePaths[0]
        if (!filePath) return
        // [任务N4-G12] 上传挪到 order 页并行（W3 模式选择即时出现，不再等上传）；只带 image 参数
        wx.navigateTo({ url: '/pages/order/order?newMeal=1&recognize=1&image=' + encodeURIComponent(filePath) })
      }
```

### 10d. order.wxml 模式选择块加上传中提示

定位模式选择块（约 L248-254）：

```xml
      <block wx:if="{{!w3.type && !w3.recognizing}}">
        <view class="w3-mode-row">
          <view class="w3-mode-item" data-mode="menu" bindtap="onW3PickMode">{{langPack['order.w3.modeMenu']}}</view>
          <view class="w3-mode-item" data-mode="food" bindtap="onW3PickMode">{{langPack['order.w3.modeVision']}}</view>
        </view>
        <view class="w3-hint">{{langPack['order.w3.modePickHint']}}</view>
      </block>
```

`modePickHint` 行后加：

```xml
        <!-- [任务N4-G12] 并行上传中提示：fileID 就绪前点模式项 toast 请稍候 -->
        <view class="w3-hint" wx:if="{{w3.uploading}}">{{langPack['order.photo.uploadingToast']}}</view>
```

---

## 改动 11：菜单语言与完整性（分析项六结论=卡110 prompt 约束）

### 11a. 卡110 两模式核对规则增约束

文件：`文档/执行卡_108-112/识图任务执行卡_110.md`

文字识别模式"**核对规则**"段末追加：

```
[任务N4-G12] 菜名列先照录菜单原文，其后附目标语言译文括注（目标语言=小程序当前语言，经识别模式前缀动态传入；原文即目标语言时省略括注）；每行菜名+价格双列齐备，禁止只输出译文或只输出价格（无价格填"无"）；禁止凭读音或常识臆造原文不存在的菜名（菜单无目标语言文本时照录原文）。
```

图文识别模式"**核对规则**"段末追加同句（`[任务N4-G12]` 起同样全文）。

### 11b. recommend.js lang 入参 + 语言指令

recognizeImages 签名行改为：

```js
async function recognizeImages({ session, userInput, gateway, db, modeHint = '', lang = '' } = {}) {
```

`_modePrefix` 构造（约 L626-631）整体替换：

```js
    // [任务N4-G9] 双模式口径（Walter 2026-11-19 + 第三轮改名裁决 2026-11-25）+ [任务N4-G12] 语言指令（分析项六）：
    // 菜名列照录原文+目标语言译文括注；每行菜名+价格双列齐备；禁止臆造原文不存在的菜名
    const _langNames = { 'zh-Hans': '中文', 'zh-Hant': '繁體中文', 'en': 'English' }
    const _langName = _langNames[lang] || ''
    const _langRule = _langName
      ? '输出语言要求：菜名列先照录菜单原文，其后附' + _langName + '译文括注（原文即' + _langName + '时省略括注）；每行菜名+价格双列齐备，无价格填"无"；禁止凭读音或常识臆造原文不存在的菜名。'
      : ''
    const _modePrefix = modeHint === 'menu'
      ? '【识别模式：菜单】只识别菜单中的文字，逐项输出菜品与价格。' + _langRule
      : (modeHint === 'food'
        ? '【识别模式：识图】输出识别到的菜单（如有）与每个识别对象的成分识别。' + _langRule
        : _langRule)
```

### 11c. order.js runW3Recognize 传 lang

recognizeImages 调用行改为：

```js
      const record = await rec.recognizeImages({ session, userInput: { text: '', images: [fileID] }, gateway, db, modeHint: mode, lang: i18n.getLang() })
```

（`i18n.getLang()` 现有用法同 L342 `LANG_BTN_TEXT[i18n.getLang()]`，无新依赖。）

---

## 验收（老规矩）

1. `node --check` 改动 JS 全过（order.js / recommend.js / recognize_draft.js / aiGateway/index.js / index.js / locale×3 / unit.test.js）。
2. 全仓 `?.`/`??` 零命中保持。
3. 单测全绿（现有 19 项 + B9 + D 组 5 项 = 25 项）。
4. 注释带 `[任务N4-G12]`。
5. 直落 main，禁 force-push，报 commit 号。
6. **aiGateway 需微信开发者工具重新上传部署云函数**；卡110 语言规则生效需云端 prompt_assets 同步（客户端前缀先行，云卡未同步时静默不生效）。
7. 完工自报附**一次退化输入的原文日志样例 + 解析前后对照**。
8. 异步识图挂账声明照旧（改动 2 注释内）。
