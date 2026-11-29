# Kimi Code 执行 Prompt · 任务N4-G11 · 2026-11-30

> Walter 本机执行。基线 Good2Eat main@101a0ab（先 git pull 对齐）。
> 铁律：禁 `?.`/`??`；注释带 `[任务N4-G11]`；只许改下面点名的文件与块；禁 force-push。

## 修复一：弹窗层级（一处 wxss 改动）

文件：`miniprogram/pages/order/order.wxss`

定位 `.modal-mask` 块（约 L365-375）：

```css
.modal-mask {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  align-items: center;
  justify-content: center;
}
```

在 `position: fixed;` 之后加一行：

```css
  /* [任务N4-G11] 遮罩层级：压盖底部输入栏(z-index:100)与原生 input 默认渲染序，修"人数/菜数浮于弹窗上方" */
  z-index: 200;
```

只许这一处。不改 wxml、不改 input、不引入 cover-view。

## 修复二：识图链回显卡110 prompt 版本号

文件：`miniprogram/common/recommend.js`

**第1处** `loadPrompt`（约 L270-281），函数签名加可选出参，命中后回写 version：

```js
async function loadPrompt(db, promptId, info) {
  const r = await db.collection('prompt_assets')
    .where({ id: promptId, active: true })
    .orderBy('version', 'desc')
    .limit(1)
    .get()
  if (!r.data || !r.data.length) {
    throw new Error(`prompt 资产缺失: ${promptId}（禁止回退硬编码）`)
  }
  // [任务N4-G11] 版本回显出参：调用方可取实际生效 version（不传第三参的调用点行为不变）
  if (info && typeof info === 'object') {
    info.id = r.data[0].id
    info.version = r.data[0].version
  }
  return r.data[0].content
}
```

**第2处** `recognizeImages`（约 L600-602），声明出参并传入：

```js
  let record
  // [任务N4-G11] 卡110版本回显：读出实际生效 version 打进 record 与日志，供云端新旧 prompt 判别
  const promptInfo = {}
  let recognizePrompt = ''
  try {
    recognizePrompt = await loadPrompt(db, PROMPT_RECOGNIZE.id, promptInfo)
  } catch (e) {
    record = { failed: true, text: '【识图记录】识图卡缺失：' + (e && e.message ? e.message : String(e)) + '。按信息不足处理。', entries: 0, promptVersion: '' }
    session.recognition = record
    console.log('[识图前置链] 识图卡缺失，跳过识图调用: ' + (e && e.message ? e.message : String(e)) + ' promptVersion=(卡缺失)')
    return record
  }
```

**第3处** 成功分支 record（约 L658，`record = { failed: false, text, entries: countRecordEntries(text), type: cloudType }`）：

```js
      record = { failed: false, text, entries: countRecordEntries(text), type: cloudType, promptVersion: promptInfo.version || '' }
```

**第4处** 失败三分支（error/parse/empty 的 record）各加 `promptVersion: promptInfo.version || ''`（error 分支原有 `type: null`，parse/empty 分支原无 type 字段，都只在末尾追加 promptVersion，不动其他字段）。

**第5处** 识图完成日志（约 L673，`console.log('[识图前置链] 识图完成: ...')`）末尾追加：

```js
    + ' promptVersion=' + (record.promptVersion || '(无)')
```

要求：
- 装配器两处 loadPrompt 调用（initPrompt/cardPrompt）**不传第三参**，保持原行为。
- 不改卡110协议、不改云端、不改 wxml/locale、版本不进 UI 文案。

## 自报项（按完工汇报格式）

1. commit 号（直落 main，禁 force）。
2. 改动文件清单+增删行数。
3. `node --check miniprogram/common/recommend.js` 结果。
4. 可选链 grep 零命中复查（两改动文件）。
5. `node tests/unit.test.js` 断言通过数（应保持现有全绿）。
6. skill 清单与未实测声明（真机弹窗层级与识图版本回显由你侧实测）。

## 禁止清单

- 禁改 `miniprogram/pages/index/index.js`、禁动 `.git_backup`。
- 禁给 modal 加 transform/animation（会新增堆叠上下文，破坏 fixed 定位）。
- 任何一步与本文描述的现状对不上 → 停，贴原文，不猜不改。
