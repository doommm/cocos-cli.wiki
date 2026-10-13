我读了主线程「诊断 Prefab Scene 更新失效」的讨论，并核对了当前源码。你这次要掌握的核心是：

**`prefabWriteSession` 把原来“各个 Tab 自己编辑、自己保存”的流程，接入了一个项目级的协调协议：编辑前登记占用，写入时检查冲突，写入后按条件同步工作副本。**

它涉及三个不同动作：

```ts
edit(...)        // 保护当前工作副本的一段操作
commit(...)      // 校验并写入共享的 Prefab 源资源
synchronize(...) // 将新的源内容加载到当前工作副本
```

这三件事必须分开理解。下面的讲解以已接入的主要路径为准；主线程 review 找到的三个缺口仍存在，我会在后面标出来。

---

**一、先看原问题：同一个 Prefab，实际存在三份不同的数据**

假设有：

- 普通 Scene Tab：包含 `Enemy.prefab` 的实例，用户在这里添加了一个子节点。
- Prefab Tab：正在直接编辑 `Enemy.prefab`。
- 磁盘资源：`Enemy.prefab` 文件。

两个 Tab 的节点树并不共享内存。普通 Scene 中的实例发生变化，不会直接修改 Prefab Tab 的树。

```mermaid
flowchart LR
    subgraph A["普通 Scene runtime"]
        ATree["实例节点树 + overrides"]
        AS["prefabWriteSession A"]
        ATree --> AS
    end

    subgraph B["Prefab runtime"]
        BTree["Prefab 工作副本节点树"]
        BS["prefabWriteSession B"]
        BTree --> BS
    end

    subgraph H["项目 Host"]
        C["PrefabWriteCoordinator"]
        DB["Asset DB + 源文件"]
        C --> DB
    end

    AS -->|"RPC：登记、占用、提交"| C
    BS -->|"RPC：登记、占用、读源"| C
    DB -.->|"资源变化通知，经 PinK 转发"| BS
    BS -->|"允许同步时重建"| BTree
```

原来的 Apply 可以更新磁盘文件，但 Prefab Tab 仍持有旧树。Hierarchy 的 refresh 只是重新查询这棵树，因此仍得到旧数据。

同时，直接把新资源覆盖到 Prefab Tab 又不安全：它可能有未保存修改。

因此这次修复必须同时回答：

1. **什么时候允许写共享资源？**
2. **什么时候允许替换另一个 Tab 的工作副本？**

`prefabWriteSession` 参与这两个决策，但节点树的实际重建由 `PrefabEditor` 完成。

---

**二、`prefabWriteSession` 是什么？它保存的是什么？**

[write-session.ts:17](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/write-session.ts:17) 的核心只有这几行：

```ts
export const prefabWriteSession = new PrefabWriteRuntime(
    host,
    () => queryRegisteredService<{ isDirty(): boolean }>('Undo')
        ?.isDirty() ?? false,
);
```

这里装配了两个依赖：

- `host`：通过 RPC 调用项目 Host。
- `dirty()`：读取当前 runtime 的 Undo dirty 状态。

真正的状态和算法在 [PrefabWriteRuntime](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/write-runtime.ts:25) 中：

| 状态 | 含义 |
|---|---|
| `registration` | 当前编辑会话在 Host 上的登记凭据 |
| `lease` | 当前持有的编辑占用凭据 |
| `references` | 本地还有多少操作或 recording 在使用这份占用 |
| `exclusive` | 当前是否正在执行要求独占的操作 |
| `editVersion` | Host 为编辑占用分配的递增版本 |
| `sources` | 当前工作副本实际加载过的 Prefab 源内容及其指纹 |
| `idleCallbacks` / `cleanCallbacks` | 暂时无法处理的同步请求 |

这里的 **lease 可以理解为编辑占用凭据**。当前实现没有“过几秒自动过期”的含义。

另外，这个单例的作用域是**一份 Scene runtime 的模块环境**。PinK 不同 Scene Webview 各有自己的实例；它们共享的是 Host 仲裁器。当前并不支持在同一份模块环境中装配多套独立 Scene services。

---

**三、为什么修改节点之前就要 `edit()`？只在 Save 时检查 dirty 不行吗？**

看 [write-runtime.ts:85](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/write-runtime.ts:85)：

```ts
async edit<T>(
    operation: () => Promise<T>,
    exclusive = false,
): Promise<T> {
    const release = await this.acquire(exclusive);

    try {
        return await operation();
    } finally {
        await release();
    }
}
```

它建立了一个明确的顺序：

```text
Host 知道我正在操作
        ↓
开始执行操作
        ↓
操作结束，发布最终 dirty 状态
        ↓
Host 解除占用
```

**关键在于：操作正在进行时，dirty 不一定已经变成 true。**

例如 Gizmo 拖拽通常在开始时捕获 before，在结束时形成 Undo 记录。如果只看 dirty，中间可能出现：

```text
Prefab Tab 开始拖拽
→ 内存数据正在改变，但 Undo 尚未完成提交
→ 另一个 Tab 看到 dirty=false
→ Apply 覆盖资源或触发源同步
```

编辑占用补上了这个空隙。Host 不需要猜测 dirty 是否及时更新，只要目标有有效 `editId`，就知道它正在操作。

对应的 Host 逻辑在 [prefab-write-coordinator.ts:105](/Users/gin/cocos/github/cocos-cli/src/core/scene/main-process/prefab-write-coordinator.ts:105)：

```ts
// Excerpt
if (record.editId || record.reservation) {
    throw new PrefabWriteError('PREFAB_BUSY', ...);
}

record.editVersion++;
record.editId = randomUUID();
```

结束时再明确发布：

```ts
record.dirty = options.dirty;
record.editId = undefined;
```

所以 **`editing` 和 `dirty` 表达两种不同的事实**：

| 状态 | 表达的事实 |
|---|---|
| editing | 现在有操作尚未结束 |
| dirty | 已完成的编辑结果尚未保存 |

还有一个容易误解的地方：**`edit()` 不提供自动回滚。** 如果 `operation()` 已经改了一半数据后抛异常，`finally` 负责结束占用，不会自动恢复数据。因此 Apply 还需要后面讲的“隔离候选内容”。

---

**四、`acquire()`、`retain()` 和引用计数，如何保护一整次拖拽？**

`acquire()` 负责在必要时异步向 Host 获取占用；`retain()` 只同步增加本地引用，它要求占用已经存在。

[UndoService 的实现](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/undo.ts:63) 很适合用来理解这个区别：

```ts
async beginRecordingAsync(uuids, options) {
    const release = await prefabWriteSession.acquire();

    try {
        return this.beginRecording(uuids, options);
    } finally {
        await release();
    }
}

beginRecording(uuids, options) {
    const release = prefabWriteSession.retain();

    try {
        const id = this.captureRecording(uuids, options);
        this.recordingReleases.set(id, release);
        return id;
    } catch (error) {
        void release();
        throw error;
    }
}
```

下面是一次调用的引用计数变化：

| 时刻 | `references` | Host 占用 |
|---|---:|---|
| 尚未开始 | 0 | 无 |
| `beginRecordingAsync()` 执行 `acquire()` | 1 | 已取得 |
| 同步 `beginRecording()` 执行 `retain()` | 2 | 复用同一份 |
| Async 包装层退出，释放自己的引用 | 1 | **继续保留** |
| 用户持续拖拽 | 至少 1 | 继续保留 |
| `endRecording()` 完成最终快照并释放 | 0 | 发布 dirty 后结束 |

这回答了一个很重要的问题：

> 为什么 `beginRecordingAsync()` 返回后，保护不会立刻结束？

因为 recording 自己通过 `retain()` 持有了另一份本地引用，其释放函数保存到了 `recordingReleases` 中。

浏览器 Gizmo 使用的路径稍有不同，但原理相同：

```text
异步输入入口 acquire
    → 同步分发鼠标事件
    → Gizmo 同步 beginRecording
    → recording retain
    → 输入入口释放
    → recording 继续持有
```

因此原来的同步 `beginRecording(): string` 可以保留，before 快照仍同步捕获。**变化是调用前置条件：必须已有占用；否则使用 Async 入口。**

普通 `acquire(false)` 允许多个本地引用共用一份 lease；`acquire(true)` 要求没有其他本地占用。Apply、Save、Undo/Redo、源内容替换使用独占模式。

它并不意味着所有普通操作都被串行执行。`transition` 串行处理的是 acquire/release 的状态转换；浏览器输入的顺序另由 `OperationService.inputQueue` 保证。[operation.ts:33](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/operation.ts:33)

---

**五、一次 Apply，具体增加了哪些保护？**

主入口在 [prefab.ts:102](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab.ts:102)。下面是省略错误处理后的结构示意：

```ts
await softReload.waitForIdle();

return prefabWriteSession.edit(async () => {
    const before = captureSnapshot(node);

    // Prepare candidate, commit source, reconcile live overrides.
    const applyInfo = await nodeOperation.applyPrefab(node.uuid);

    await editor.reloadWithinPrefabEdit();

    const after = captureSnapshot(reloadedNode);
    pushApplyCommand(before, after, applyInfo);
}, true);
```

这里有两层不同的保护。

**第一层：保护发起 Apply 的 runtime。**

`edit(..., true)` 保证 Apply 执行期间，当前 runtime 不会同时开始另一个受保护的编辑操作。

但它**还没有检查其他 Tab 是否 dirty**。这个检查发生在 `commit()`。

**第二层：保护所有参与同一源资源写入的文档。**

[NodeOperation.applyPrefab](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/node.ts:1110) 的核心顺序是：

```ts
// Simplified: prepare using an isolated clone.
const content = withPrefabCandidate(node, candidate => {
    preparePrefabApply(candidate);
    return serializeCandidate(candidate);
});

// Validate and publish the shared source.
const receipt = await prefabWriteSession.commit(assetUuid, content);

// Only after publication succeeds, update the real instance.
preparePrefabApply(node);
```

这个顺序很关键：

- 候选内容准备失败：真实实例尚未被这条准备路径修改。
- Host 拒绝冲突：真实实例的 overrides 继续保留。
- 源写入成功：才允许处理真实实例的 overrides，并完成 reload 和 Undo 记录。

Host 的写入过程可概括为：

```mermaid
flowchart TD
    A["提交：lease + assetUuid + expectedFingerprint + content"] --> B["进入该 assetUuid 的队列"]
    B --> C["校验发起方 lease"]
    C --> D{"其他直接编辑该 Prefab 的文档<br/>是否 dirty、editing 或 unavailable？"}
    D -->|"是"| X["拒绝：不调用写入 Adapter"]
    D -->|"否"| E["预约参与者，阻止期间开始新编辑"]
    E --> F["读取当前源文件并再次校验"]
    F --> G{"当前指纹 = 预期指纹？"}
    G -->|"否"| X
    G -->|"是"| H["Asset DB 保存并等待导入"]
    H --> I["返回 before / after receipt"]
    I --> J["释放本次源写入的预约"]
```

[Coordinator.publish()](/Users/gin/cocos/github/cocos-cli/src/core/scene/main-process/prefab-write-coordinator.ts:205) 将以下对象视为参与者：

```ts
record === source || record.prefabUuid === options.assetUuid
```

因此：

- 发起保存的文档自己 dirty，是允许的。
- 另一个直接编辑同一 Prefab 的 dirty 文档，会阻止写入。
- 只是包含该 Prefab 实例的其他普通 Scene，不会因为自身 dirty 就阻止此次写入。

这也说明 **`@prefabEdit` 不等于“资源写入已得到冲突保护”**。真正的源写入还必须经过 `commit()`。

---

**六、指纹为什么必须表示“我加载过的版本”？**

考虑下面的例子：

```text
普通 Scene 的实例基于 H0
Prefab Tab 保存了新内容，磁盘变成 H1
普通 Scene 尚未完成同步，又发起 Apply
```

这次 Apply 必须携带：

```ts
expectedFingerprint = H0;
```

Host 读取磁盘得到 `H1`，发现不一致，拒绝写入。

如果在 Apply 前临时读取最新指纹，然后提交：

```ts
// Wrong baseline semantics:
const latest = await readSource(uuid);
await commit(uuid, staleContent, latest.fingerprint);
```

就相当于把“我知道磁盘现在是什么版本”误当成“我的内容基于这个版本”，旧数据仍可能覆盖新数据。

因此 `sources` 保存的是**工作副本实际加载过的源版本**，由 `loaded()` 更新。[write-runtime.ts:126](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/write-runtime.ts:126)

三个标识分别回答：

| 标识 | 回答的问题 |
|---|---|
| runtime 身份及 registration | 还是原来的编辑会话吗？ |
| `editVersion` / lease | 这次编辑占用还有效吗？ |
| 源内容 fingerprint | 工作副本所依据的内容还新鲜吗？ |

这些状态只保存在内存中，不写进 `.prefab`、`.meta` 或版本 sidecar。

---

**七、真正让 Prefab Tab 更新的是哪条链路？**

**`commit()` 成功只证明源资源写入成功，不证明其他 Tab 已经更新。**

源同步由另一条链路完成：

```mermaid
sequenceDiagram
    participant N as 资源变化通知
    participant P as PrefabService
    participant S as prefabWriteSession
    participant E as PrefabEditor
    participant U as Hierarchy

    N->>P: onAssetChanged(uuid)
    P->>S: whenClean(uuid, callback)

    alt 正在编辑或有未保存修改
        S->>S: 保留待同步回调
    else 当前可以尝试同步
        P->>S: synchronize(uuid, reload)
        S->>S: 读源，比较已加载指纹
        S->>S: 获取独占占用，再检查 dirty 和指纹
        S->>E: reloadFromSource()
        E->>E: 清缓存，加载资源，重建节点树
        E-->>S: 重建成功
        S->>S: 更新 baseline，释放占用
        P-->>U: editor:reload
        U->>E: 查询重建后的树
    end
```

当前代码分工如下：

- PinK 不再跳过“正在编辑该 Prefab 的 Tab”的资源通知。[通知转发](/Users/gin/cocos/github/PinK/src/vs/workbench/contrib/cocosSceneEditor/browser/cocosSceneEditorService.pink.ts:2315)
- `PrefabService.onAssetChanged()` 区分“源文档自身更新”和“普通实例更新”。[prefab.ts:415](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab.ts:415)
- `synchronize()` 负责是否允许替换、是否已有新版本，以及占用管理。
- `PrefabEditor.reloadFromSource()` 负责从源资源重建，按 Prefab file ID 恢复仍存活节点／组件的身份。
- `loadWithPrefabSources()` 清理相关 Prefab 缓存，比较加载前后的源指纹，避免把不一致的加载结果登记为新 baseline。[source-loader.ts:12](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/prefab/source-loader.ts:12)
- 成功替换后清理旧 Undo 历史，并在释放占用后广播 `editor:reload`。[editor.ts:464](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/editor.ts:464)

这里使用专门的 `reloadFromSource()`，是因为原有 soft reload 主要从当前工作副本重新构建，可能把旧内容重新建一遍。

还存在一个必须处理的时间窗口：

```text
Host 写入成功
→ 用户在 Prefab Tab 开始新编辑
→ 同步请求到达
```

此时同步要推迟，保留新编辑和旧 baseline。之后若保存旧基线上的内容，指纹检查会拒绝。写入和同步之间没有“把所有 Tab 一次性原子更新”的保证。

---

**八、它对原有逻辑产生了什么影响？**

| 原有入口 | 加入后的变化 |
|---|---|
| Node / Component 修改 | 通过原有 `Editor.lock()` 或新增 `@prefabEdit` 取得占用 |
| `Editor.lock()` | 除了阻止本地 reload，还会等待 Host 占用申请；可能因冲突而失败 |
| `Editor.unlock()` | 保持同步返回；异步发布最终 dirty，Host 在完成前仍保留占用 |
| `Undo.beginRecording()` | 保持同步，但要求已有占用 |
| `beginRecordingAsync()` | 新增，负责先申请占用，再同步捕获 before |
| 浏览器输入 | 异步申请占用后按顺序分发；Gizmo 核心回调仍可同步执行 |
| Apply / Save 主路径 | 从直接写 Asset DB，改为经 Host 校验并提交 |
| Apply Undo / Redo | 恢复历史内容前，也必须校验源指纹 |
| Prefab 源通知 | clean 才重建，dirty 时推迟；不再无条件覆盖工作副本 |

两个具体影响值得特别记住。

首先，`lock()` 现在可能失败，因此必须这样配对：

```ts
await Service.Editor.lock();

try {
    await mutate();
} finally {
    Service.Editor.unlock();
}
```

不能让申请失败的调用也执行 `unlock()`。[editor.ts:47](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/editor.ts:47)

其次，Apply 已经持有独占占用，后续 reload 使用的是：

```ts
reloadWithinPrefabEdit()
```

它复用已有保护。如果再次进入普通 `reload()` 并申请独占占用，就会与自己持有的占用冲突。

这次接入也扩大了一些既有入口的语义：例如原本使用 `Editor.lock()` 的查询入口，现在也会经过占用申请。不能简单认为“只有真正修改数据的方法才产生这项开销”；当前改动的覆盖范围与既有 lock 调用位置有关。

---

**九、Undo/Redo 为什么也必须走同一套检查？**

一次 Apply 的历史不只包含节点快照，还包含 Prefab 源资源写入前后的内容。

假设：

```text
Apply：H0 → H1
Prefab Tab 随后保存：H1 → H2
用户回到普通 Scene，Undo 旧 Apply
```

旧 Undo 不能直接把文件恢复成 H0，否则会覆盖 H2。

[PrefabApplyCommand](/Users/gin/cocos/github/cocos-cli/src/core/scene/scene-process/service/undo/commands/prefab-apply-command.ts:48) 保存 `expectedFingerprint`：

```ts
const receipt = await prefabWriteSession.commit(
    this.assetUuid,
    assetContent,
    this.expectedFingerprint,
);

this.expectedFingerprint = receipt.after.fingerprint;
```

因此预期 H1、实际 H2 时，会拒绝恢复；成功 Undo 后，则将下一次 Redo 的预期更新为刚产生的版本。

---

**十、当前代码还有哪些地方不能当作已完成的保证？**

主线程最新 review 的三个发现与上面的职责划分直接对应：

| 当前缺口 | 它说明了什么 |
|---|---|
| “应用已删除组件”仍直接覆盖 Asset DB | 只有 `edit()` 不够，源写入必须经过 `commit()` |
| 同步失败标记 unavailable 后，关闭也因无法申请占用而失败 | 编辑权限检查与故障清理不能完全共用同一前置条件 |
| Apply Undo 写入成功、后续读源失败时仍可能返回 `not-committed` | 操作失败与资源未写入是两件不同的事 |

最后一个问题涉及这三个结果：

```ts
'not-committed' // 尚未调用写入 Adapter
'unknown'       // 保存/导入失败，无法断言文件未变化
'committed'     // 写入已成功，后续确认或同步失败
```

所以目前应把它理解为：**主要协调机制和主路径已经接入，但这些 review 缺口仍需修复，才能完整落实约定。**

最值得你接着阅读的是 [prefab-write-runtime.test.ts](/Users/gin/cocos/github/cocos-cli/src/core/scene/test/prefab-write-runtime.test.ts:17)：它在同一个测试里创建两个 runtime，共享一个 Host，能直接看到“目标正在录制”“目标 dirty”“源版本过期”分别如何阻止操作。

你可以先用一个问题检验理解：**为什么 `beginRecordingAsync()` 的 `finally` 已经调用 `release()`，拖拽仍然受到保护，而仅给一个资源写入方法加 `@prefabEdit` 却还不能阻止覆盖 dirty Tab？** 这两个答案分别对应 `retain()` 和 `commit()`，也是这套实现最重要的两处分工。