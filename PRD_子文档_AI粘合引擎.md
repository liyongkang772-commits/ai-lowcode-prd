# 产品需求文档：AI 粘合引擎

**文档状态**：V1.6 FINAL — 已同步总PRD V5.0  
**来源**：从《PRD_主文档_AI驱动的双角色低代码开发生态系统.md》V2.2 提取  
**关联文档**：《PRD_子文档_可视化画布核心.md》《PRD_子文档_组件系统与市场.md》《PRD_子文档_项目导出引擎.md》

---

## 目录

1. 概述与产品定位
2. 交互三层模型
3. 连接执行引擎
4. 数据转换操作
5. AI Prompt 设计
6. 运行时错误处理
7. 受控模式规范 (runtimeBehavior)
8. 副作用管理
9. AI Prompt 迭代管理
10. 条件分支与多源聚合
11. 沙箱验证与静态校验
12. 非功能性需求
13. MVP 范围

---

## 1. 概述与产品定位

AI 粘合引擎是本平台的**核心差异化功能**。它让不懂代码的 Builder 通过自然语言描述跨组件交互，AI 自动生成声明式的连接配置，由平台内置的执行引擎转换为实际运行时行为。

### 1.1 一句话定位

> Builder 用自然语言描述"当 A 发生什么时，B 应该怎样"，AI 自动生成组件间的数据/事件连接配置。

### 1.2 核心价值

| 对比 | 传统低代码 | AI 粘合引擎 |
|------|----------|------------|
| 连接方式 | 手动拖拽连线、配置事件/属性映射 | 自然语言 → AI 自动生成 |
| 学习成本 | Builder 需理解事件模型和数据流 | 说人话即可 |
| 复杂场景 | 条件分支需手动配置多条连线 | AI 一次生成完整的分支逻辑 |

---

## 2. 交互三层模型

```
┌──────────────────────────────────────────────────────────┐
│                     交 互 体 系                            │
│                                                            │
│  Layer 1：开发者定义交互能力（写代码）                       │
│  ┌──────────────────────────────────────────────────┐    │
│  │  实现 onClick/throttle/confirmText 等交互逻辑      │    │
│  │  通过 propsSchema 暴露可调参数给搭建者              │    │
│  └──────────────────────────────────────────────────┘    │
│                       ↑ 上传到市场                          │
│  Layer 2：搭建者微调交互参数（属性面板）                    │
│  ┌──────────────────────────────────────────────────┐    │
│  │  调整节流间隔、确认文案、动画开关等参数             │    │
│  └──────────────────────────────────────────────────┘    │
│                                                            │
│  Layer 3：AI 编排跨组件交互（自然语言 → 连线）              │
│  ┌──────────────────────────────────────────────────┐    │
│  │  按钮.onClick → 弹窗.open = true                  │    │
│  │  输入框.onChange → 卡片.title = payload.value      │    │
│  └──────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────┘
```

**三层分工**：

| 角色 | 职责 | 产出 |
|------|------|------|
| 开发者 | 实现交互逻辑 + 暴露参数 | metadata.json (propsSchema + events + runtimeBehavior) |
| 搭建者 | 微调交互参数 | 属性面板中的参数值 |
| AI | 编排跨组件连接 | 声明式连接配置 |

---

## 3. 连接执行引擎

### 3.1 事件总线执行管道——7 个精确阶段

```
组件事件触发
  │
  ├─ [S1] 事件捕获 ──────────────────────────────────────────────
  │   输入: componentInstance.onClick() 调用
  │   处理: eventBus.emit(`component:{nodeId}:{eventName}`, payload)
  │   输出: 标准化事件对象 { nodeId, eventName, payload, timestamp }
  │   异常: 若 nodeId 未注册 → 静默丢弃 + console.warn(dev)
  │
  ├─ [S2] 连接查找 ──────────────────────────────────────────────
  │   输入: 标准化事件对象
  │   处理: 从当前活跃页的 connections 数组中过滤 sourceNodeId + sourceEvent 匹配的连接
  │   输出: 匹配的连接数组（可能 0-N 条），按 connection 在数组中的顺序排列
  │   异常: 0 条匹配 → 静默结束（无目标需要更新）
  │
  ├─ [S3] 并发串行化 ────────────────────────────────────────────
  │   输入: 匹配的连接数组
  │   处理: 若同一事件在 < 50ms 内再次触发 → 排队，逐条执行（前一条完成后再执行下一条）
  │   输出: 去重后的有序连接队列
  │   异常: 队列积压 > 100 → 丢弃最旧的事件 + console.warn
  │
  ├─ [S4] Transform 执行 ───────────────────────────────────────
  │   输入: 单条连接 + payload
  │   处理: 根据 transform.type 调用对应转换函数（extractField/mapFields/format/setValue/combine/filter/debounce）
  │   输出: 转换后的值 transformedValue
  │   异常分支:
  │     S4a-extractField 字段缺失 → 跳过连接，不写入。console.warn(dev)
  │     S4b-类型转换失败 → 尝试 Number()/String() 隐式转换。全部失败 → 跳过
  │     S4c-filter 拒绝 → 连接不触发，正常行为（非错误）
  │     S4d-debounce → 延迟执行（setTimeout），期间新事件到达 → 取消旧定时器重新计时
  │     S4e-combine 超时 > 30s → 以已收集数据合并，不阻塞
  │
  ├─ [S5] runtimeBehavior 查询 ──────────────────────────────────
  │   输入: targetNodeId, targetProp
  │   处理: 从 ConnectionEngine 的 nodeMapping 找到 componentId → 查询 componentMeta → 读取 propsSchema[targetProp].runtimeBehavior
  │   输出: behavior 值（'controlled' | 'initialOnly' | 'withAnimation'），默认 'controlled'
  │   异常: componentMeta 未找到 → 默认 'controlled' + console.error
  │
  ├─ [S6] 受控写入 ──────────────────────────────────────────────
  │   输入: transformedValue, behavior, runtimeState
  │   处理: 按 behavior 分支执行：
  │     S6a-controlled: 直接 setProps({ [targetProp]: transformedValue }) → 组件重渲染
  │     S6b-initialOnly: 若 runtimeState.firstRenderFlags[nodeId]===true → 执行写入；否则静默忽略
  │     S6c-withAnimation: 检查 animationLocks[lockKey]
  │       → 未锁: 加锁 → setProps → 侦听 transitionend/animationend → 解锁 → 应用队列值
  │       → 已锁: 值入队 pendingWrites[lockKey].push(value)
  │       兜底: setTimeout(() => unlockAndApplyNext, animDuration × 1.5)
  │   输出: 组件收到新 props 并重渲染
  │   异常: setProps 抛异常 → 捕获 + console.error + 不阻塞其他连接
  │
  ├─ [S7] 循环检测 ──────────────────────────────────────────────
  │   输入: 当前连接链深度计数器 depth
  │   处理: 每次 S6 触发目标重渲染后若目标组件事件再次触发源组件 → depth++；depth > 5 → 中断
  │   输出: 正常结束 或 中断 + 橙色提示"检测到循环触发"
  │   异常: 中断后 3s 内同一连接链不再触发
  │
  └─ 完成
```

### 3.1.1 工作原理概要（原有内容）

基于**发布-订阅 (Pub/Sub)** 模式：

1. 每个组件实例被注入 `eventBus` 对象
2. 源组件触发事件 → 事件总线捕获
3. 事件总线查找匹配的连接配置
4. 执行数据转换 (transform)
5. 读取目标 prop 的 `runtimeBehavior`
6. 按受控模式写入目标组件 props

**多页面环境行为**：
- 切换页面时，事件总线自动重新绑定（解绑旧页面连接，绑定新页面连接）
- 幽灵模式（非活跃页面）的连接不触发——仅活跃页面的组件事件被捕获
- 跨页面连接：源组件所在页面为活跃页时连接生效，可写入任意页面（含幽灵页面）的目标组件
  - 例：页面1（活跃）的按钮.onClick → 页面2（幽灵）的弹窗.open = true ✅ 正常触发
  - 例：页面2（幽灵）的按钮.onClick → 页面1（活跃）的列表.title ❌ 不触发（源在幽灵页）

### 3.2 为什么不是 AI 生成代码

- AI 生成的代码无法保证安全执行（XSS、循环引用、无限递归）
- AI 生成的代码难以调试（Builder 看不懂）
- 声明式配置可以静态检查合法性（类型匹配、无循环依赖）

### 3.3 连接配置格式

```json
{
  "sourceNodeId": "node-1",
  "sourceEvent": "onProductSelect",
  "targetNodeId": "node-2",
  "targetProp": "productId",
  "transform": { "type": "extractField", "params": { "field": "productId" } },
  "confidence": 0.95,
  "status": "pending"
}
```

---

## 4. 数据转换操作

平台提供一组**预定义的转换操作**，AI 的任务是选择合适的操作：

| 操作 | 说明 | 示例 |
|------|------|------|
| `extractField("fieldName")` | 从对象中提取指定字段 | payload.productId → productId |
| `mapFields({from:to})` | 字段重命名 | {productId: "id"} |
| `format(模板字符串)` | 字符串模板替换 | "订单#{orderId}" |
| `setValue(value)` | 忽略 payload，写入静态值 | 将 visible 设为 true |
| `combine(...sources)` | 合并多个来源的数据 | {productId, quantity} |
| `filter(predicate)` | 条件过滤 | payload.status === "active" |
| `debounce(ms)` | 防抖 | 搜索输入防抖300ms |

> 以上为函数式简写。实际存储使用结构化对象：`{ type: "extractField", params: { field: "productId" } }`。

---

## 5. AI Prompt 设计

### 5.1 技术选型

| 组件 | 方案 |
|------|------|
| LLM API | Anthropic Claude API (Sonnet 4) 首选；OpenAI GPT-4o 备选 |
| 输出格式 | Structured Output (JSON Mode) |
| 缓存 | LLM 响应缓存 (Redis, TTL 24h) |
| 验证 | 静态校验 (MVP) + 动态沙箱 (V1.1) |

### 5.2 Prompt 结构

```
你是一个低代码平台的组件连接器。分析组件元数据和自然语言指令，
生成组件之间的数据/事件连接配置。

【上下文格式】
{
  "availableComponents": [
    { "nodeId": "...", "componentId": "...", "events": {...}, "propsSchema": {...} }
  ],
  "existingConnections": [...],
  "userInstruction": "用户输入的自然语言"
}

【输出格式】强制 JSON
{
  "connections": [
    {
      "sourceNodeId": "源 nodeId",
      "sourceEvent": "事件名",
      "targetNodeId": "目标 nodeId",
      "targetProp": "目标属性名（runtimeBehavior 必须为 controlled 或 withAnimation）",
      "transform": { "type": "extractField", "params": { "field": "字段名" } },
      "confidence": 0.95
    }
  ],
  "explanation": "中文解释"
}
```

### 5.3 关键约束

- `sourceNodeId` / `targetNodeId` 必须是画布中的 nodeId
- `sourceEvent` 必须存在于源组件 events 中
- `targetProp` 必须存在于目标组件 propsSchema 中
- **`targetProp` 的 `runtimeBehavior` 必须为 `controlled` 或 `withAnimation`**（`initialOnly` 的 prop 不接受连线写入）
- 同一事件可生成多条连接（条件分支），每条有互补的 filter

### 5.4 AI 调用配额计费规则

| 场景 | 是否计入配额 | 说明 |
|------|------------|------|
| AI 返回 ≥1 条有效连接 | ✅ 计入 | 正常消耗一次配额 |
| AI 返回空连接（无法匹配） | ✅ 计入 | AI 已完成推理，消耗了 API 成本 |
| 缓存命中（相同输入 TTL 内） | ❌ 不计入 | 未消耗 AI API 资源 |
| 网络错误 / API 超时 | ❌ 不计入 | 未获得推理结果，自动重试或降级 |
| 静态校验失败（格式错误） | ✅ 计入 | AI 已返回结果，但格式不符合 Schema |

---

## 6. 运行时错误处理

| 错误类型 | 触发条件 | 运行时行为 | 用户可见 |
|---------|---------|-----------|---------|
| 字段缺失 | `extractField("x")` 但 payload 无 `x` | 跳过连接，不写入 | 目标保持上次有效值 |
| 类型转换失败 | payload 类型不匹配 | 尝试隐式转换，失败跳过 | 同上 |
| filter 拒绝 | filter 条件不满足 | 连接不触发 | 目标无变化（正常行为） |
| 循环触发 | A→B→A 闭环 | 递归深度 > 5 → 中断 | 橙色提示"检测到循环触发" |
| combine 超时 | 聚合等待 > 30s | 以已收集数据合并 | 部分数据生效 |

### 6.1 生命周期事件连接（onMount 模式）

每个组件的 `lifecycleEvents` 中可声明 `onMount` 事件——组件首次渲染到画布时触发。

**典型场景：页面加载时获取数据**

```
Builder 描述："页面加载时，把产品列表数据加载到列表组件"

AI 生成连接：
{
  sourceNodeId: "node-list",
  sourceEvent: "onMount",
  targetNodeId: "node-list",
  targetProp: "items",
  transform: { type: "setValue", params: { value: "产品A\n产品B\n产品C" } }
}
```

> `onMount` 的连接方向是"源组件自身的事件 → 自身或其他组件的 prop"。AI 可利用此模式生成"初始化数据加载""默认状态设置"等连接。

---

## 7. 受控模式规范 (runtimeBehavior)

### 7.1 三种模式

| 模式 | 行为 | 事件总线处理 | 适用 prop 示例 |
|------|------|-------------|--------------|
| **controlled** | 外部连线写入后立即覆盖内部状态 | 直接 `setProps` | Button.label, Card.title |
| **initialOnly** | 仅在组件 mount 时写入，后续连线写入被静默忽略 | 仅首次触发时写入 | List.pageSize, Input.defaultValue |
| **withAnimation** | 写入时触发动画，动画期间锁住不响应新写入 | 加锁 → 写入 → 侦听 transitionend/animationend → 解锁 → 应用队列值；兜底 setTimeout(animDuration×1.5) | Modal.open, Toast.visible |

### 7.2 事件总线伪代码

```
function writeTargetProp(connection, payload, meta, runtimeState) {
  const behavior = meta.propsSchema.properties[targetProp].runtimeBehavior ?? 'controlled'
  
  switch (behavior) {
    case 'controlled':
      componentRef.setProps({ [targetProp]: value })
      break
    case 'initialOnly':
      if (runtimeState.firstRenderFlags[nodeId]) {
        componentRef.setProps({ [targetProp]: value })
      }
      break
    case 'withAnimation':
      if (runtimeState.animationLocks[lockKey]) {
        runtimeState.pendingWrites[lockKey].push(value)
      } else {
        lock → setProps
        // 通过 onTransitionEnd / onAnimationEnd 侦听动画实际结束
        // 兜底：animDuration×1.5 后强制释放锁（防止回调丢失）
        const animDuration = meta.propsSchema.properties[targetProp].animationDuration ?? 200
        element.addEventListener('transitionend', unlockAndApplyNext, { once: true })
        element.addEventListener('animationend', unlockAndApplyNext, { once: true })
        setTimeout(unlockAndApplyNext, animDuration * 1.5)  // 兜底
      }
      break
  }
}
```

---

## 8. 副作用管理 🔵 V1.1

> MVP 中所有连接均为纯数据流（setProp, mapFields, extractField, filter, format），副作用（网络请求、Toast、导航）由组件内部自行处理。MVP 事件总线预留 `action.type` 字段。

### 8.1 动作类型分类

| 类型 | 操作 | 执行策略 |
|------|------|---------|
| **纯数据流** | setProp, mapFields, extractField, filter, format | 可任意顺序执行 |
| **带副作用** | submit, navigate, showToast, scrollTo | 需去重和并发控制 |

### 8.2 执行规则

1. 先执行所有纯数据流 → 批量更新 → 再按优先级执行副作用
2. 优先级：submit > navigate > showToast > scrollTo
3. 同一事务内相同目标组件的相同副作用自动去重

---

## 9. AI Prompt 迭代管理

### 9.1 效果度量

| 指标 | 目标 |
|------|------|
| 匹配成功率 (≥1 条有效连接) | > 80% |
| 用户确认率 | > 60% |
| 校验通过率 | > 90% |
| P95 响应时间 | < 5s |

### 9.2 反馈闭环

- 用户拒绝建议 → 记录到 `prompt_feedback` 表
- 每周抽样 20 条失败案例，分析模式
- 高频失败模式 → 补充 Few-shot 示例到 Prompt

---

## 10. 条件分支与多源聚合

### 10.1 条件分支

同一源事件触发多条连接，每条使用互补 filter：

```
提交按钮.onSubmit
  ├─ filter: status=success → 成功 Toast.visible = true
  └─ filter: status=error   → 错误 Toast.visible = true
```

### 10.2 多源聚合

多个源合并后写入一个目标：

| 策略 | 说明 | 场景 |
|------|------|------|
| `merge` | 浅合并（后覆盖前） | 搜索筛选条件组合 |
| `latest`（默认） | 仅保留最后一次 | 单选 |
| `append` 🔵 V1.1 | 追加到数组 | 购物车 |

---

## 11. 沙箱验证与静态校验

### 连接校验三层对比

| 维度 | 静态校验 (MVP) | 运行时降级 (MVP) | 动态沙箱 (V1.1) |
|------|---------------|-----------------|-----------------|
| 触发时机 | 连接建立前 | 运行时 | 连接建立前 |
| 执行环境 | 后端纯逻辑 | 浏览器 React | 隐藏 iframe |
| 成本 | ~10ms | 可忽略 | ~500ms-2s |

---

## 12. 非功能性需求

| 指标 | 目标 |
|------|------|
| AI 连接生成延迟 (P95) | < 5s |
| 静态校验时间 | < 50ms |
| LLM 缓存命中率 | > 40% |
| 事件总线吞吐 | 1000 events/s |

---

## 13. MVP 范围

| 模块 | MVP | V1.1+ |
|------|-----|-------|
| AI 生成连接 | ✅ | — |
| 静态校验 | ✅ | — |
| 运行时错误降级 | ✅ | — |
| runtimeBehavior 处理 | ✅ | — |
| 条件分支 (filter) | ✅ | — |
| 多源聚合 (merge/latest) | ✅ | — |
| 表单验证 (Form 一等公民) | ✅ | — |

### 表单作为一等公民

Form 容器组件将"收集+校验+提交"提升为内置能力（详见 PRD F3.3.7）。AI 不需要为每个 Input 单独生成连接，只需生成一条连接：

```
form.onSubmit → target.prop  （extractField('values')）
```

这大幅降低了连接复杂度和 AI 出错概率。
| 动态沙箱验证 | ❌ | V1.1 |
| 副作用管理 (action types) | ❌ | V1.1 |
| Prompt A/B 测试 | ❌ | V1.1 |
| 连接调试面板 | ❌ | V1.1 |
| AI 服务降级引导 | ✅ | — |
| 连接测试（模拟触发） | 🔵 P1 | 手动连接/AI 确认前 |
| 多源聚合 (append) | ❌ | V1.1 |

### AI 服务降级引导 🔴 MVP

AI API 不可用（超时/网络错误/配额耗尽）时的降级策略：

- AI 输入栏变为灰色状态，显示"⚠️ AI 服务暂时不可用"
- 旁边自动出现高亮闪烁的"手动创建连接"引导按钮
- 点击引导按钮 → 弹出简易教程（3 步：选中源组件 → 点击 🔗 → 点击目标组件）
- Builder 仍可正常使用手动连接完成所有交互编排
- AI 服务恢复后自动恢复（轮询间隔 30s，或 Builder 手动点击重试）

### 连接测试模式 🔵 P1

在"配置连接"弹窗或 AI 确认弹窗中增加"测试连接"按钮：

- 模拟触发一次源事件（使用默认 payload）
- 实时显示数据流转路径：源事件 → transform → 目标 prop
- 目标组件的目标属性短暂高亮闪烁（绿色=成功，红色=失败）
- 不实际修改 RuntimeState（仅展示效果）
- Builder 可手动输入测试 payload 值

### 调试面板 🔵 V1.1

编辑态下可打开的右侧面板：

- 实时展示每次事件触发后的完整数据流
- 每条连接显示：✅ 成功 / ⚠️ 跳过（附原因）/ ❌ 错误
- 支持手动构造 payload 并触发指定连接
- 显示递归深度和连接链可视化

---

## 版本历史

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| V1.0 | 2026-05-01 | 从主 PRD V1.8 提取 AI 粘合引擎相关内容，独立成文 |
| V1.1 | 2026-05-01 | 审查修订：Prompt 字段名统一为 sourceNodeId/targetNodeId；补充表单一等公民模式说明；副作用管理增加 MVP 替代方案；新增多页面环境事件总线行为 |
| V1.2 | 2026-05-01 | 第五轮审查修订：与主 PRD V1.9 同步 |
| V1.3 | 2026-05-01 | 第六轮审查修订：新增生命周期事件连接模式（onMount 连接） |
| V1.4 | 2026-05-01 | 第九轮功能补充：新增连接测试模式（模拟触发+数据流可视化）；MVP 范围表增加连接测试条目 |
| V1.5 | 2026-05-01 | 第十轮功能补充：新增 AI 服务降级引导章节（手动连接引导+自动恢复） |
