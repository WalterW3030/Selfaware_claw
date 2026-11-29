# Kimi Code 执行 Prompt · 任务N4-G10 · 2026-11-29

> 适用：Walter 本机 Kimi Code 手动执行。代码基线 Good2Eat main @ b4a46b0。
> 任务契约共两处修复，只许改这两个文件的两处，契约外一律不动。
> 铁律：禁可选链 `?.` / `??`；注释带标记 `[任务N4-G10]`；不 force-push。

---

## 修复一：order.js 接收处对 opt.fileID / opt.image 安全解码

文件：`miniprogram/pages/order/order.js`，onLoad 内（当前 L351-356）：

当前代码：

```js
    const opt = options || {}
    if (opt.recognize === '1' && typeof opt.fileID === 'string' && opt.fileID !== '') {
      this.openW3({ fileID: opt.fileID, image: typeof opt.image === 'string' ? opt.image : '' })
    }
  },
```

改为：

```js
    const opt = options || {}
    if (opt.recognize === '1' && typeof opt.fileID === 'string' && opt.fileID !== '') {
      // [任务N4-G10] index.js L76 以 encodeURIComponent 发出 fileID/image（含 cloud:// 与 wxfile:// 特殊字符），
      // 接收处先安全解码再进 W3：含 % 才尝试 decodeURIComponent，try 兜底失败回原值，不含 % 原样。
      this.openW3({ fileID: safeDecodeUrlParam(opt.fileID), image: safeDecodeUrlParam(typeof opt.image === 'string' ? opt.image : '') })
    }
  },
```

并在该 Page 的模块级工具区（与相邻纯函数同处，建议紧挨 onLoad 所在 Page 定义之前）新增：

```js
// [任务N4-G10] URL 参数安全解码：仅含 % 的字符串尝试 decodeURIComponent，异常/不含 % 原样返回（禁抛）
function safeDecodeUrlParam(s) {
  if (typeof s !== 'string' || s === '') return s
  if (s.indexOf('%') === -1) return s
  try { return decodeURIComponent(s) } catch (e) { return s }
}
```

要求：
- 不改正则以外的任何下游函数；openW3、runW3Recognize 一律不动。
- 不改 `miniprogram/pages/index/index.js`（发送侧编码合法）。
- 函数命名就用 `safeDecodeUrlParam`，禁改名。

## 修复二：aiGateway taskSubmit 对 ai_tasks 的 -502005 自愈

文件：`miniprogram/cloudfunctions/aiGateway/index.js`，taskSubmit（当前 L297-320）。

当前代码核心段：

```js
  const db = cloud.database()
  const addRes = await db.collection(TASK_COLLECTION).add({
    data: {
      kind: TASK_KIND,
      status: 'pending',
      mode: mode,
      messages: messages,
      model: (typeof event.model === 'string' && event.model.trim()) ? event.model.trim() : '',
      createdAt: Date.now(),
      updatedAt: Date.now()
    }
  })
  const taskId = addRes && addRes._id
  console.log('[任务N4-G9] task_submit: taskId=' + taskId + ' mode=' + mode)
  return { taskId: taskId }
```

改为（把 add 抽成一次函数、首调失败按 -502005 自愈重试一次，仍失败重抛走原外层 catch）：

```js
  const db = cloud.database()
  // [任务N4-G10] ai_tasks 集合缺失自愈：首调 add 抛 -502005 时建集合并仅重试一次；
  // 重试仍失败或自愈不适用 → 原错误继续上抛，外层 catch 出口与行为不变（报错保因）。
  const addOnce = function () {
    return db.collection(TASK_COLLECTION).add({
      data: {
        kind: TASK_KIND,
        status: 'pending',
        mode: mode,
        messages: messages,
        model: (typeof event.model === 'string' && event.model.trim()) ? event.model.trim() : '',
        createdAt: Date.now(),
        updatedAt: Date.now()
      }
    })
  }
  let addRes
  try {
    addRes = await addOnce()
  } catch (e) {
    const _msg = String((e && e.message) || e)
    const _isNoTable = (e && (e.errCode === -502005 || e.errorCode === -502005)) ||
      _msg.indexOf('-502005') !== -1 ||
      _msg.indexOf('ResourceNotFound') !== -1 ||
      _msg.indexOf('Db or Table not exist') !== -1
    if (!_isNoTable) throw e
    try {
      await db.createCollection(TASK_COLLECTION)
    } catch (e2) {
      console.warn('[任务N4-G10] task_submit 自愈失败: createCollection 抛错 ' + String((e2 && e2.message) || e2))
      throw e
    }
    try {
      addRes = await addOnce()
      console.log('[任务N4-G10] task_submit 自愈成功: ai_tasks 已建集合并重试写入成功')
    } catch (e3) {
      console.warn('[任务N4-G10] task_submit 自愈失败: 重试 add 仍抛 ' + String((e3 && e3.message) || e3))
      throw e
    }
  }
  const taskId = addRes && addRes._id
  console.log('[任务N4-G9] task_submit: taskId=' + taskId + ' mode=' + mode)
  return { taskId: taskId }
```

要求：
- 只动 taskSubmit 这一段；taskPoll、taskWorker、main 外层 catch 一律不动。
- 自愈失败必须 `throw e`（原错误对象），禁止自吞或换错误语义。
- 不 initDb、不加安全规则。

## 执行后自报（按完工汇报格式）

1. commit 号（直落 main，禁 force-push）。
2. 改动文件清单与增删行数。
3. `node --check miniprogram/pages/order/order.js miniprogram/cloudfunctions/aiGateway/index.js` 结果。
4. `grep -rn "?\.\|??" miniprogram/ --include="*.js"` 零命中复查结果。
5. `node tests/unit.test.js` 断言通过数。
6. skill 使用清单与未实测声明（云函数重部署与真机拍照链由你侧执行后实测）。

完成后由你按《Walter云端配合清单_第三轮_20261125.md》口径重部署 aiGateway。
