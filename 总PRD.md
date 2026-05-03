# 总 PRD：AI驱动的双角色低代码开发生态系统

**文档状态**：V5.0 FINAL  
**最后更新**：2026-05-03  
**审查**：23 轮深度审查 · 153 项修复/优化 · 18 大模块精确化拆解 · 零模糊需求  

> 本文档是全部 8 份 PRD 的完整整合与最终权威版本。所有子文档已于 V5.0 同步。

---

## 目录

- [1. 产品定位与愿景](#1)
- [2. 用户角色与用例](#2)
- [3. 功能全景图](#3)
- [4. F1: 可视化画布](#4)
- [5. F2: 组件市场](#5)
- [6. F3: AI粘合引擎](#6)
- [7. F4: 组件开发工具](#7)
- [8. F5: 应用管理与部署](#8)
- [9. F6: 用户与组织管理](#9)
- [10. F7: 离线与容错](#10)
- [11. F8: 组件元数据与生命周期](#11)
- [12. F9: 项目导出引擎](#12)
- [13. 非功能性需求](#13)
- [14. MVP范围定义](#14)
- [15. 用户故事与Sprint排期](#15)
- [16. 附录](#16)

---

## 1. 产品定位与愿景 {#1}

### 1.1 一句话定位

> 一个让专业开发者**生产可复用组件并定义交互能力**、让业务人员**从市场搜索组件、拖拽组装、用自然语言编排交互、一键导出完整项目**的低代码平台。

### 1.2 核心价值主张

| 用户 | 价值主张 |
|------|---------|
| 专业开发者 | 使用 SDK 开发带交互能力的组件，上传到组件市场供搭建者使用，获得收益分成 |
| 业务用户 | 从组件市场搜索所需组件 → 拖入画布 → 通过属性面板微调交互参数 → 用自然语言描述跨组件交互 → AI 自动连线 → 一键导出完整可部署的前端项目 |
| 企业 | 将开发产能向业务部门释放，解放IT部门，降低应用交付周期。组件可复用，项目可导出独立部署 |

### 1.3 完整生命周期（三阶段）

```
阶段一：组件生产              阶段二：页面搭建               阶段三：项目交付
┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐
│   👨‍💻 开发者         │    │   🎨 搭建者         │    │   📦 一键导出       │
│  SDK 开发组件     │ ──→ │  浏览组件市场      │ ──→ │  生成完整项目       │
│  定义元数据+交互   │ 上传  │  搜索/筛选组件    │ 拖拽  │  组装代码          │
│  测试/打包/发布    │    │  拖入画布自由摆放   │ AI连接│  构建打包          │
│  暴露可调参数     │    │  多页面编排        │      │  下载 ZIP          │
└──────────────────┘    └──────────────────┘    └──────────────────┘
```

### 1.4 不做的事（明确边界）

- 不取代传统全栈开发 — 平台定位为**工具型/业务型应用**，不适用于高并发游戏、实时音视频处理、图形渲染密集类应用
- 不提供自定义后端逻辑 — 有状态的后端业务逻辑不在本平台范围内。后端能力通过**预置数据源连接器**透出
- 导出的项目为**标准前端工程**（Vite + React + TypeScript），不含平台运行时依赖。导出后开发者可自行修改、扩展、部署
- 不提供多用户实时协作编辑 — MVP/V1.1 中同一应用仅支持单一 Builder 编辑。多标签冲突检测仅用于防止同一用户误操作导致的数据覆盖。多用户协作编辑推迟至 V2.0

---

## 2. 用户角色与用例 {#2}

### 2.1 角色定义

| 角色 | 技术画像 | 典型行为 | 权限范围 |
|------|---------|---------|---------|
| **Viewer** | — | 只读查看应用 | 查看 |
| **Builder** | 会操作Excel/飞书等工具，不懂代码 | 浏览市场，拖拽组件到画布，通过自然语言描述交互逻辑，发布应用 | 创建/编辑/发布应用，安装组件 |
| **Developer** | 了解React/TypeScript，能编写组件代码 | 在IDE中开发组件，上传到市场，管理版本，查看收益 | Builder + 上传组件到市场 |
| **Admin** | 技术或半技术人员 | 管理组织成员，审核上架组件，查看用量统计，安全标记 | Developer + 管理组织成员、审核组件 |
| **Owner** | — | 完全控制（包括删除组织） | Admin + 删除组织 |

### 2.2 核心用例

**用例1：开发者上架一个"产品列表"组件**
1. 开发者进入组件开发工作台
2. 使用在线编辑器编写 React 组件，或上传本地已有的组件代码
3. 系统自动扫描组件，生成元数据骨架（props 声明、事件声明）
4. 开发者补充元数据描述（组件名称、图标、分类标签、预览图）
5. 开发者设置定价策略（免费/一次性付费/订阅）
6. 提交审核 → 审核通过后上架到市场

**用例2：业务人员搭建一个"产品展示+下单"应用**
1. 业务人员点击"新建应用"
2. 进入一个空白画布，左侧是组件面板（6 个内置组件自动可用）
3. 从面板中拖入"产品列表"组件和"下单表单"组件
4. 在AI助手中输入："当用户选择一个产品时，把产品ID传给下单表单"
5. AI生成连接逻辑，画布上两个组件之间出现一条可视化的连接线
6. 点击预览，测试交互是否正常
7. 点击发布，生成一个可访问的URL

**用例3：管理员审核组件**
1. 管理员在后台看到待审核组件列表
2. 查看组件源码、依赖树、安全扫描报告
3. 在预览区测试组件交互
4. 审核通过（T2）/ 通过基础审核（T1）/ 拒绝并附理由

---

## 3. 功能全景图 {#3}

```
┌──────────────────────────────────────────────────────────────────┐
│                        用户层（Web App）                            │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ 可视化画布 │ 组件市场  │ 开发者中心│ 项目管理  │ 项目导出  │ 管理后台   │
│ (Canvas)  │(Market)  │(Dev Hub) │(Projects)│(Export)  │ (Admin)   │
├──────────┴──────────┴──────────┴──────────┴──────────┴───────────┤
│                        服务层（Backend API）                        │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ AI 粘合   │ 组件服务  │ 应用服务  │ 构建服务  │ 审核服务  │ 通知服务   │
│ 推理+缓存  │ 版本管理  │ 序列化    │ 代码生成  │ 安全扫描  │ 站内/邮件  │
├──────────┴──────────┴──────────┴──────────┴──────────┴───────────┤
│                         基础设施层                                 │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ CDN/存储  │ 沙箱环境  │ 消息队列  │ DB/Cache │ 组件搜索  │ 构建集群   │
│ (组件产物)│(安全隔离) │(事件通知) │(JSONB)   │(全文索引) │(导出构建) │
└──────────┴──────────┴──────────┴──────────┴──────────┴───────────┘
```

---

## 4. F1: 可视化画布 (Canvas) {#4}

### 4.1 设计理念

- **自由绝对定位**：组件可拖放到画布任意坐标，无网格约束
- **所见即所得**：画布编辑态与预览态共享同一渲染引擎
- **跨页面感知**：多页面系统中非活跃页面以幽灵模式覆盖
- **实时反馈**：每次操作即时反映在画布上

### 4.2 技术选型

| 组件 | 方案 | 选型理由 |
|------|------|---------|
| 拖拽框架 | dnd-kit | 社区活跃、无障碍好、性能优 |
| UI 框架 | Radix UI + TailwindCSS | 组件市场组件不依赖平台 UI |
| 渲染引擎 | React 18+ + 动态 Component Map | 从 JSON 树动态渲染组件 |

### 4.3 画布布局与界面

```
┌──────────────────────────────────────────────────────────┐
│  [Logo] [应用名称] [页面1|页面2|+] [iOS▾] [↩][↪] [预览] [导出] │
├──────────────┬───────────────────────┬──────────────────┤
│ 组件面板      │ 画布区域（自由定位）    │ 属性面板          │
│ ┌──────────┐ │ ┌───────────────────┐ │ ┌──────────────┐ │
│ │ 🔍 搜索… │ │ │                   │ │ │ 属性编辑      │ │
│ │ Button   │ │ │ [组件A]   [组件C]  │ │ │ 基础属性      │ │
│ │ Input    │ │ │                   │ │ │ 交互参数      │ │
│ │ Card     │ │ │     [组件B]       │ │ │              │ │
│ │ List     │ │ │                   │ │ │              │ │
│ │ Modal    │ │ │                   │ │ │              │ │
│ │ Form     │ │ │                   │ │ │              │ │
│ └──────────┘ │ └───────────────────┘ │ └──────────────┘ │
├──────────────┴───────────────────────┴──────────────────┤
│ 💬 描述组件之间的交互逻辑...                    [生成连接] │
└──────────────────────────────────────────────────────────┘
```

| 区域 | 宽度 | 可折叠 | 说明 |
|------|------|--------|------|
| 左侧面板 | 240px | ✅ | 组件列表（搜索 + 分类 + 拖拽项） |
| 画布区域 | 自适应 | — | 虚拟 4000×3000，可滚动，自由绝对定位 |
| 右侧面板 | 280px | ✅ | 属性编辑 + 交互参数 + 连接列表 |
| 底部 AI 栏 | 全宽 64px | ✅ | 自然语言输入 → AI 生成连线。小屏自动折叠为浮动按钮 |
| 顶层工具栏 | 全宽 48px | 固定 | 页面标签 + 设备选择 + 预览/导出 |

### 4.4 三层数据模型（架构根基）

| 数据层 | 职责 | 存储位置 |
|--------|------|---------|
| **AppDefinition** | 不可变的组件树、props 默认值、连接、页面 | PostgreSQL JSONB + localStorage 双写 |
| **EditorState** | 选中态、缩放、撤销栈、面板状态 | Zustand + localStorage |
| **RuntimeState** | 用户交互产生的临时 UI 状态 | React state tree，不持久化 |

**实施规则**：
1. 画布 JSON 中只保留 AppDefinition 部分
2. 预览/发布时，运行时引擎基于 AppDefinition 初始化独立的 RuntimeState（React Context + useReducer）
3. 自动保存只保存 AppDefinition，不保存 EditorState 和 RuntimeState
4. EditorState 在浏览器标签页关闭时丢弃，下次打开时从 localStorage 恢复
5. RuntimeState 在页面刷新时丢失，不写入任何持久化存储
6. 导出项目的源数据仅包含 AppDefinition

**双层持久化**：
- 本地层：localStorage（每次编辑 3s debounce）→ 离线可用，即时恢复
- 云端层：后端 API PUT /api/apps/:id（登录后 + 每次编辑 3s debounce）→ 跨设备同步
- 后端同步失败时静默回退，不阻塞编辑

**RuntimeState 内部结构**：
```
RuntimeState = {
  componentProps: { "node-1": { title: "产品列表" } },
  animationLocks: { "node-3.open": false },
  pendingWrites: { "node-3.open": [] },
  combineBuffers: { "node-4.filterParams": { keyword: "", category: "" } },
  firstRenderFlags: { "node-1": true }
}
```

### 4.5 AppDefinition 完整 JSON Schema

```typescript
// 完整的 AppDefinition 类型定义
interface AppDefinition {
  schemaVersion: number           // Schema 版本号（初始 1），用于惰性迁移
  appName: string                 // 应用名称
  homePageId: string              // 公开访问时的起始页面 ID
  theme?: {                       // 全局主题（V1.1）
    primaryColor?: string
    fontFamily?: string
  }
  pages: Page[]                   // 页面数组（至少 1 个）
  appState?: {                    // 应用状态变量（V1.1）
    variables: AppStateVariable[]
  }
}

interface Page {
  id: string                      // 页面唯一 ID（如 "page-1"）
  name: string                    // 页面名称（如 "首页"）
  frame?: PageFrame               // 可选设备画框
  nodes: PageNode[]               // 该页面的组件实例列表
  connections: Connection[]       // 该页面的连接配置列表
}

interface PageFrame {
  preset: 'ios' | 'android' | 'miniprogram' | 'web'
  x: number                       // 画布上的 x 坐标（px）
  y: number                       // 画布上的 y 坐标（px）
}

interface PageNode {
  id: string                      // 节点唯一 ID（如 "node-1"）
  componentId: string             // 组件类型 ID（如 "builtin-button"）
  props: Record<string, any>      // Builder 配置的 props 值
  position: {                     // 绝对定位坐标（px）
    x: number
    y: number
  }
  size?: {                        // 组件尺寸（px），可选
    width: number
    height: number
  }
  children?: string[]             // 容器组件的子节点 ID 列表
  visible?: boolean               // 显示/隐藏（默认 true）
  locked?: boolean                // 是否锁定（默认 false）
}

interface Connection {
  sourceNodeId: string            // 源组件节点 ID
  sourceEvent: string             // 源事件名（如 "onClick"）
  targetNodeId: string            // 目标组件节点 ID
  targetProp: string              // 目标属性名（如 "open"）
  transform: Transform            // 数据转换操作
  filter?: FilterCondition        // 可选，条件分支 filter
  confidence?: number             // AI 置信度（0-1），仅 AI 生成时有值
  status?: 'pending' | 'confirmed' | 'rejected'  // 连接状态
}

type Transform =
  | { type: 'extractField'; params: { field: string } }
  | { type: 'mapFields'; params: { mappings: Record<string, string> } }
  | { type: 'format'; params: { template: string } }
  | { type: 'setValue'; params: { value: any } }
  | { type: 'combine'; params: { sources: string[]; strategy?: 'merge' | 'latest' } }
  | { type: 'filter'; params: { predicate: string } }
  | { type: 'debounce'; params: { ms: number } }

interface FilterCondition {
  field: string                   // 过滤字段
  operator: 'eq' | 'neq' | 'gt' | 'gte' | 'lt' | 'lte' | 'contains'
  value: any                      // 比较值
}
```

**JSON 示例**（最小应用）：
```json
{
  "schemaVersion": 1,
  "appName": "我的应用",
  "homePageId": "page-1",
  "pages": [
    {
      "id": "page-1",
      "name": "首页",
      "nodes": [
        {
          "id": "n1",
          "componentId": "builtin-button",
          "props": { "label": "点击我" },
          "position": { "x": 100, "y": 200 }
        }
      ],
      "connections": []
    }
  ]
}
```

### 4.5.1 AppDefinition 结构（原有内容）

```json
{
  "pages": [
    {
      "id": "page-1",
      "name": "首页",
      "nodes": [
        { "id": "n1", "componentId": "builtin-button", "props": { "label": "点击" }, "position": { "x": 100, "y": 200 } }
      ],
      "connections": [
        { "sourceNodeId": "n1", "sourceEvent": "onClick", "targetNodeId": "n2", "targetProp": "open" }
      ]
    }
  ],
  "homePageId": "page-1",
  "appName": "我的应用"
}
```

**关键字段说明**：
- `homePageId`：应用公开访问/导出时的起始页面，存储在 AppDefinition 中
- `activePageId`：Builder 上次编辑的页面，存储在 EditorState 中（不持久化到服务端）
- 两者分离的原因：Builder 编辑页面 3 后导出，导出的应用应默认显示首页（homePageId），而非编辑页（activePageId）

### 4.6 渲染管线——7 个精确阶段

| # | 阶段 | 输入 | 处理 | 输出 | 异常 |
|---|------|------|------|------|------|
| R1 | **节点遍历** | pages[activePageId].nodes[] | 过滤顶层节点（不在任何容器的 children 数组中的节点） | 顶层节点列表 | 无顶层节点 → 渲染空画布 |
| R2 | **组件查找** | node.componentId | `ComponentRegistry.get(componentId)` | `{ meta, Component, sourceFiles }` | 未命中 → R2a 渲染黄色占位符"⚠️ 组件未找到：{componentId}"，保留原 position/size |
| R3 | **Props 合并** | node.props + meta.propsSchema + injectedProps | 三层合并（浅合并）：`{ ...defaults, ...nodeProps, ...injected }` | mergedProps 对象 | injected 与 nodeProps 冲突 → injected 胜出（最高优先级） |
| R4 | **事件注入** | meta.events + meta.lifecycleEvents | 为每个 event 创建 handler → `eventBus.emit(component:{nodeId}:{eventName}, payload)` | 事件处理器对象 | 事件名冲突 → 后者覆盖前者 + warn |
| R5 | **ErrorBoundary 包裹** | Component + mergedProps | `<NodeErrorBoundary nodeId={id} componentId={id} defaultProps={defaults}>` | 包裹后的 React 元素 | — |
| R6 | **渲染执行** | React 元素 + position | `<div style={{ position:'absolute', left: pos.x, top: pos.y, width: size?.w, height: size?.h }}>` → React 渲染 | DOM 节点 | 组件 throw → R7 捕获 |
| R7 | **生命周期触发** | 组件 mount 完成 | 若 `lifecycleEvents.onMount` → `eventBus.emit(..., {})`；标记 `firstRenderFlags[nodeId]=true` | — | onMount 处理器抛异常 → 捕获 + console.error，不影响渲染 |

**R2a（组件未找到）占位符**：
```
┌──────────────────────────┐
│ ⚠️ 组件未找到             │
│ builtin-unknown-chart    │
│ [移除此组件]              │
└──────────────────────────┘
```

**Props 合并冲突规则**：若 injectedProps 中某 key 的值与 node.props 中相同 key 的值不同 → injectedProps 值生效（不警告，这是正常运行行为——连接引擎有意覆盖 Builder 配置的值）

**虚拟画布滚动**：画布容器为 `overflow: auto`，内部 div `width:4000px; height:3000px; position:relative`。组件 `position:absolute` 相对于内部 div。缩放通过 CSS `transform: scale()` 实现。平移通过 `scrollLeft/scrollTop` 控制。

### 4.7 连接引擎集成

```
Canvas mount
  │
  ├─ new ConnectionEngine()
  ├─ engine.onUpdateProps → setInjectedProps (React state)
  ├─ engine.registerNodeMapping([{ nodeId, componentId }])  ← 注册全页面节点
  ├─ engine.setNodeProps(nodeId, props) — 每个节点
  └─ engine.bindConnections(activePage.connections)
       │
       ├─ 源组件事件触发 → eventBus.emit
       ├─ ConnectionEngine 捕获 → 执行 transform
       ├─ 读取 runtimeBehavior → 按模式写入
       └─ onUpdateProps 回调 → 更新 injectedProps state → 组件重渲染
```

- 页面切换时自动重新绑定新页面的连接
- `injectedProps[nodeId]` 通过 CanvasNode → CanvasRenderer 注入组件
- 连接变更（新增/删除/AI 确认）后自动重新绑定
- ConnectionEngine 注册全页面所有节点映射，确保跨页面 runtimeBehavior 查询可命中目标

### 4.8 拖拽与自由定位

**从面板拖入组件**：
- 拖拽时显示半透明影子跟随鼠标
- 松手后组件放置到对应绝对坐标
- 放置坐标 = clientX/Y 相对画布左上角
- 放入动画：组件从放置点略微放大（scale 1.0 → 1.0，50ms）再恢复
- 组件自动进入选中状态（边框高亮 + 右侧属性面板展开）

**画布内自由拖拽**：
- 抓住组件左侧 ⋮⋮ 手柄拖拽到画布任意位置
- 拖拽过程中组件半透明 (opacity 0.7)
- 松手后更新 `position: { x, y }`
- 边缘 20px 触发自动滚动
- 从面板双击添加：组件自动添加到画布当前可见区域的中央

**同页面防重叠碰撞检测**：
- 拖拽松手时 AABB 碰撞检测
- 与同页面其他组件重叠 → 自动微调 8 方向寻找非重叠位置
- 跨页面幽灵组件跳过碰撞检测
- 组件间最小间距 12px

**组件尺寸调整**：
- 选中组件后 8 个边缘手柄可拖拽调整尺寸
- 最小尺寸限制：宽 ≥ 30px，高 ≥ 20px
- 属性面板 width/height 输入精确值
- 拖拽左/上边缘时位置同步调整

### 4.9 组件选中与操作

**选中状态**：
- 点击组件 → 蓝色实线边框 2px
- 右上角出现浮动操作工具栏（白色背景带阴影）

**选中工具栏**：
| 图标 | 操作 | 快捷键 |
|------|------|--------|
| ✂️ | 剪切 | Ctrl+X |
| 📋 | 复制 | Ctrl+C |
| ⬆️ | 上移一位 | Ctrl+↑ |
| ⬇️ | 下移一位 | Ctrl+↓ |
| 🗑️ | 删除 | Delete |
| 🔗 | 从此组件创建连接 | — |

**右键上下文菜单**：
- 画布组件上右键弹出 12 项快捷操作（编辑属性/复制/剪切/创建连接/锁定/显示隐藏/上移/下移/删除）
- 画布空白处右键显示简化菜单（粘贴/全选/重置缩放）
- 菜单外点击或 Esc 关闭

**组件复制**：Ctrl+D → 副本出现在原组件下方，继承所有 props 但不含连接关系

**组件删除**：
- 有连接关系 → 提示"删除此组件将同时移除 X 条连接关系"
- 无连接关系 → 直接删除（缩放淡出 200ms）

**组件锁定**：选中工具栏 🔒 → 位置固定、不可拖动、不可选中、属性面板显示"已锁定"标签 → 灰色虚线边框。快捷键 Ctrl+L

**组件显示/隐藏**：属性面板 👁 开关 → 隐藏后在画布显示虚线占位框（保留原尺寸和位置）。隐藏组件不参与预览渲染，但连接仍然保留

### 4.10 属性面板

**动态表单渲染**：根据组件 metadata 的 `propsSchema` 自动生成：

| Schema 类型 | 表单控件 |
|-------------|---------|
| string | 文本输入框 |
| string + format: "textarea" | 多行文本框 |
| number | 数字步进器 (+/- 按钮) |
| boolean | 开关 |
| select | 下拉选择器 |
| color (V1.1) | 颜色选择器 |
| array (V1.1) | 列表编辑器 |
| object (V1.1) | 折叠面板 |
| image (V1.1) | 上传按钮 |
| dataSource (V1.1) | 数据源选择器 |

**属性面板分层**：
- 高频属性默认展开（前 3-4 个）
- 交互参数（`section: 'interactive'`）默认折叠到"更多设置 ▼"
- 基础属性和交互参数之间用虚线分隔，交互参数区标题"⚡ 交互参数"以琥珀色标注

**各组件高频/折叠属性**：

| 组件 | 高频属性（默认展开） | 更多设置（折叠） |
|------|-------------------|----------------|
| Button | label、variant、disabled | throttle、confirmText、loading、ripple、size、fullWidth |
| Input | placeholder、type | validation 相关 |
| Card | title | — |
| List | title | pageSize |
| Modal | title | animation、duration |
| Form | submitLabel | validateOn、showErrors |

**runtimeBehavior 图标**（V1.1）：每个 prop 旁显示 🔗 controlled / 🔒 initialOnly / ✨ withAnimation。MVP 不实现图标，仅在后端事件总线生效

**查看文档**：属性面板顶部"📖 查看文档"按钮 → MVP 跳转市场详情页，V1.1 面板内抽屉展示

**属性修改的画布反馈**：
- 即时渲染（< 50ms）
- 变更脉冲：修改属性后对应区域短暂高亮（200ms）
- 重置按钮（↩️）恢复默认值

**属性值校验反馈**：
- number 超出 min/max → 红色边框 + 范围提示
- 必填字段空值 → 标签红色 *
- 校验通过 → 绿色 ✓ 1s 消失
- 不阻止保存但汇总错误

**选中组件的连接信息**：属性面板底部显示"作为源：N 条"和"作为目标：M 条"，点击条目 → 画布高亮该连接线

### 4.11 多页面系统

**页面管理操作**：

| 操作 | 方式 | 说明 |
|------|------|------|
| 新建页面 | 点击标签栏 `+` | 自动命名"页面 N" |
| 切换页面 | 点击标签名 | 活跃页正常编辑，其他页切换为幽灵模式 |
| 重命名 | 双击标签 → 内联编辑 | 回车确认 |
| 删除页面 | 悬停 → 点击 `×` | 至少保留 1 页。非空页面提示"N 个组件 M 条连接" |

**单页面简化**：仅 1 页时标签栏隐藏，工具栏仅显示 `📄 页面 1`。≥ 2 页时标签栏自动出现

**幽灵模式**：
- 非活跃页面组件：opacity 0.25，pointer-events: none
- 位置锁定不可拖动、不可选中、不可编辑
- 组件上方显示所属页面名标签（灰色小字）
- 连接线仅显示活跃页面
- 👻 幽灵切换按钮（Ctrl+Shift+G）：一键隐藏/显示所有幽灵组件

**跨页面连接**：
- 活跃页组件事件 → 任意页面（含幽灵页）目标组件属性
- 源组件在幽灵页时不触发（仅活跃页组件事件被捕获）
- 页面切换时 ConnectionEngine 自动重新绑定全页面连接

**页面设备画框（PageFrame）**：
- 每页可绑定一个设备画框，多个画框可同时存在于画布上
- 数据模型：`Page.frame: { preset, x, y }`

| 预设 | 尺寸 | 颜色 | 圆角 |
|------|------|------|------|
| 自由画布 | 4000×3000 | — | — |
| iOS | 393×852 | #3B82F6 | 44px |
| Android | 412×915 | #22C55E | 32px |
| 小程序 | 375×667 | #F97316 | 0 |
| Web | 1440×900 | #8B5CF6 | 8px |

**画框交互**：
| 操作 | 方式 |
|------|------|
| 绑定画框 | 工具栏设备选择器 → 当前页面显示对应设备框 |
| 切换页面 | 点击任意画框 → 激活对应页面 |
| 移动画框 | 抓取标题栏拖拽 |
| 删除画框 | 双击标题栏 或 选择器切回"自由画布" |

**框内坐标系统**：
- 存储：`node.position = { x, y }`（相对画框左上角）
- 渲染：`renderedX = node.position.x + frame.x, renderedY = node.position.y + frame.y + 32`
- 拖拽松手：`storedX = commitX - frame.x, storedY = commitY - frame.y - 32`

### 4.12 连接可视化

- SVG 叠加层，Bezier 曲线
- 蓝色实线 = 普通连接（数据流），橙色实线 = 条件连接（带 filter）
- 灰色虚线 + 呼吸动画 = AI 建议未确认
- 线条透明度默认 0.6，悬停时 1.0（加粗 3px）+ 显示标签
- 点击连线 → 弹出编辑弹窗；双击连线 → 快速删除（红闪确认 100ms）
- 3 条以内自动调整控制点避免交叉，4 条及以上使用分层路由

**条件分支可视化**：同一源事件的多条连线从同一源组件发出，分支点在源组件下方 20px，每条线上显示 filter 条件标签

**连接冲突检测**：

| 冲突类型 | 严重度 | UI 表现 | MVP |
|---------|--------|---------|-----|
| 直接冲突 | 中 | 黄色横幅 + 确认弹窗 | ✅ |
| 间接冲突 | 低 | 蓝色信息提示 | V1.1 |
| 并发冲突 | 低 | 执行引擎自动处理 | V1.1 |
| 循环依赖 | 高 | 红色横幅 + 阻止建立 | ✅ |
| 类型不兼容 | 中 | 黄色提示 + 允许强制建立 | ✅ |

### 4.13 预览模式——进入/退出精确过渡阶段

**进入预览（编辑→预览）——5 个子阶段**：

| # | 阶段 | 持续时间 | 处理 |
|---|------|---------|------|
| V1 | **状态快照** | 即时 | 保存当前 EditorState（选中态/缩放/面板状态）→ 基于 AppDefinition 创建独立 RuntimeState |
| V2 | **面板收起** | 200ms | 左侧面板滑出（translateX -240px）+ 右侧面板滑出（translateX +280px）+ AI 栏下滑消失 |
| V3 | **画布过渡** | 200ms | 网格背景淡出 → 纯白/主题色背景。幽灵组件淡出消失。组件选中边框淡出 |
| V4 | **运行时初始化** | 即时 | eventBus 初始化 + connections 绑定 + PageSwitcher 渲染（若多页面） |
| V5 | **就绪** | — | 预览工具栏显示：◀ 返回编辑 / 应用名 — 预览 / 断点切换器 / 👁 数据流开关 |

**退出预览（预览→编辑）——4 个子阶段**：

| # | 阶段 | 持续时间 | 处理 |
|---|------|---------|------|
| X1 | **RuntimeState 丢弃** | 即时 | 预览中的交互状态不保留 → RuntimeState 被 GC |
| X2 | **面板恢复** | 200ms | 面板滑入 + AI 栏上升出现 |
| X3 | **画布恢复** | 200ms | 网格背景淡入 + 幽灵组件淡入。EditorState 恢复（选中态/缩放/面板） |
| X4 | **交互组件高亮** | 300ms×2 | 预览中交互过的组件蓝色边框闪烁 2 次（帮助定位"刚才看的那里"） |

**预览断点切换器**：
- 📱 375px → 画布容器宽度设为 375px（居中显示，两侧灰色遮罩）
- 📲 768px → 同上原理
- 🖥️ 1280px → 同上原理
- 切换时画布内容平滑缩放过渡（300ms）
- 断点仅改变容器宽度，组件内部响应式由组件自身处理

**原有概要**：

| 元素 | 编辑态 | 预览态 |
|------|--------|--------|
| 面板 | 显示 | 隐藏 |
| 组件边框 | 选中高亮 | 无 |
| 连接线 | 可见 | 隐藏（逻辑正常工作） |
| 组件交互 | 编辑操作 | 模拟真实运行 |
| 非活跃页 | 幽灵模式 | 不显示 |

### 4.14 撤销与重做

**撤销粒度**：

| 操作类型 | 撤销单位 |
|---------|---------|
| 属性修改 | 每次失焦为一步 |
| 拖拽添加/移动 | 放置动作为一步 |
| 删除/复制 | 单个动作为一步 |
| 连接（含 AI） | 确认为一步 |
| 选中/缩放 | 不计入 |

- 栈容量 50 步，应用级别。Ctrl+Z / Ctrl+Shift+Z。自动保存不打断撤销栈

**撤销步（UndoStep）数据结构**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `id` | string | 唯一标识（UUID v7，按时间排序） |
| `type` | enum | 操作类型：ADD_NODE / REMOVE_NODE / MOVE_NODE / UPDATE_PROPS / ADD_CONNECTION / REMOVE_CONNECTION / CREATE_PAGE / DELETE_PAGE / RENAME_PAGE / DUPLICATE_PAGE / CHANGE_FRAME / AI_CONFIRM |
| `label` | string | 人类可读描述（"移动「按钮」"） |
| `forward` | object | 执行该操作时的正向变更（用于重做）：被操作对象的 ID + 新值 |
| `backward` | object | 撤销该操作时需恢复的逆向变更：被操作对象的 ID + 旧值 |
| `timestamp` | number | 操作时间戳（ms） |

**各操作类型的 forward/backward 格式**：

| type | forward | backward |
|------|---------|----------|
| ADD_NODE | `{ node: PageNode, pageId }` | `{ nodeId, pageId }` |
| REMOVE_NODE | `{ nodeId, pageId }` | `{ node: PageNode, connections: Connection[], pageId }` |
| MOVE_NODE | `{ nodeId, newPosition }` | `{ nodeId, oldPosition }` |
| UPDATE_PROPS | `{ nodeId, newProps }` | `{ nodeId, oldProps }` |
| ADD_CONNECTION | `{ connection }` | `{ connectionId }` |
| REMOVE_CONNECTION | `{ connectionId }` | `{ connection: Connection }` |
| CREATE_PAGE | `{ page }` | `{ pageId }` |
| DELETE_PAGE | `{ pageId }` | `{ page: Page }` |
| RENAME_PAGE | `{ pageId, newName }` | `{ pageId, oldName }` |
| DUPLICATE_PAGE | `{ pageId }` | `{ duplicatedPageId }` |
| CHANGE_FRAME | `{ pageId, newFrame }` | `{ pageId, oldFrame }` |
| AI_CONFIRM | `{ connections: Connection[] }` | `{ connectionIds: string[] }` |

**撤销执行**：读取栈顶 backward → 应用到 AppDefinition → 将 step 移至 redoStack
**重做执行**：读取 redoStack 栈顶 forward → 应用到 AppDefinition → 将 step 移回 undoStack
**新操作**：若 redoStack 非空 → 清空 redoStack（标准行为）

**草稿自动保存历史（Draft History）**：
- 每 30 分钟（或手动触发）自动创建草稿快照
- 存储在 `draft_snapshots` 表（最多 20 个/应用）
- 工具栏 🕐 时钟图标进入草稿历史面板
- 按日期分组展示，支持恢复到任意快照
- 恢复产生一个撤销步（可 Ctrl+Z 回到恢复前）

### 4.15 容器与子组件

| 容器类型 | 数据流 | MVP |
|---------|--------|-----|
| 布局容器 (Card) | 不传递数据，仅视觉包裹 | ✅ |
| 迭代容器 (List + itemTemplate) | 数据源 → 子组件 props | V1.1 |
| 状态容器 (Tabs, Accordion) | 管理显示状态 | V1.1 |

- 容器子组件通过容器的 `children` 数组（非 `parentId`）关联
- MVP 中容器子组件通过属性面板静态配置（V1.1 支持拖拽入容器）

**容器组件插槽（Slots）元数据**：
```json
{
  "isContainer": true,
  "slots": [
    {
      "name": "default",
      "label": "默认内容",
      "allowedCategories": ["*"],
      "maxChildren": 1
    }
  ]
}
```

### 4.16 组件错误边界——精确恢复步骤

**NodeErrorBoundary 状态机**：

| 状态 | 触发 | UI | 可用操作 |
|------|------|----|---------|
| **正常** | 组件渲染成功 | 组件正常显示 | — |
| **错误** | 组件 render 或事件处理器 throw | 红色占位符（保留原 position/size）+ 错误摘要 | [重试] [重置为默认] [查看详情] |
| **恢复中** | 点击[重试]或[重置] | 占位符淡出，组件尝试重新渲染（150ms） | — |

**错误占位符**：
```
┌──────────────────────────────┐
│ ❌ 组件渲染出错               │
│ 组件: Button (builtin-button)│
│ 错误: Cannot read 'label'    │
│                              │
│ [重试] [重置为默认属性]       │
└──────────────────────────────┘
```

**恢复操作**：

| 操作 | 处理 | 副作用 |
|------|------|--------|
| **[重试]** | 清除错误状态 → 重新渲染组件（使用当前 mergedProps） | 若再次报错 → 回到错误状态（最多重试 3 次，之后按钮置灰"请重置为默认属性"） |
| **[重置为默认]** | ① 清除 injectedProps[nodeId]（连接引擎写入的值）② 清除 node.props（Builder 配置的值）③ 使用 meta.propsSchema.*.default 重新渲染 | 所有自定义配置丢失 → 产生撤销步（可 Ctrl+Z 恢复） |
| **[查看详情]** | 打开浏览器 DevTools Console（`console.error` 完整错误栈） | — |

**错误隔离保证**：
- 单个组件报错不影响画布其他组件
- 单个组件报错不影响编辑器 UI（面板/工具栏/AI 栏）
- 单个组件报错不影响事件总线（其他组件的连接仍正常工作）
- 连接引擎尝试向已报错组件写入 props → 静默忽略 + console.warn(dev)

**自动重试**（V1.1）：若错误由 ESM bundle 加载失败引起 → 自动重试加载 3 次（3s/10s/30s 间隔）

### 4.17 样式隔离

- MVP：CSS Modules + 命名约定，架构预留 Shadow DOM 注入点
- V1.1：Shadow DOM（`attachShadow({ mode: 'open' })`）
- V1.1：iframe 安全隔离（不可信第三方组件）

### 4.18 安全隔离（iframe Sandbox）

双轨策略：

| 组件信任等级 | 隔离方式 |
|-------------|---------|
| T3 平台自研 | 直接注入主渲染树 |
| T2 已审计 | Shadow DOM（仅样式隔离） |
| T1 基础审核 | iframe + sandbox（放宽 CSP） |
| T0 未审核 | iframe + sandbox + 严格 CSP |

iframe 实现：`<iframe sandbox="allow-scripts allow-same-origin">` + postMessage 传递 props 和事件 + 严格 CSP

### 4.19 快捷键清单

| 快捷键 | 操作 |
|--------|------|
| Ctrl+Z | 撤销 |
| Ctrl+Shift+Z | 重做 |
| Ctrl+S | 保存 |
| Ctrl+D | 复制选中组件 |
| Delete / Backspace | 删除选中组件 |
| Ctrl+C/V | 复制/粘贴 |
| Escape | 取消选中/关闭弹窗 |
| Ctrl+Shift+P | 切换预览 |
| Ctrl+滚轮 | 缩放画布 |
| Space+拖拽 | 平移画布 |
| / | 聚焦 AI 输入栏 |
| Ctrl+L | 锁定/解锁组件 |
| Ctrl+Shift+G | 幽灵模式切换 |
| Ctrl+Shift+X | 导出项目 |
| Ctrl+Shift+D | 切换开发者模式 |
| F1 / ? | 帮助面板 |

---

## 5. F2: 组件市场 (Marketplace) {#5}

### 5.1 市场主页与搜索排序算法

**搜索栏**：组件名/描述/标签，debounce 300ms。中文分词（pg_jieba 或 jieba），支持中英文混搜

**分类导航**：data-display / form-input / feedback / navigation / container / integration

**排序选项**：

| 排序方式 | 算法 |
|---------|------|
| **综合排序**（默认） | `score = rating×0.4 + log(installs+1)/log(max_installs+1)×0.3 + freshness×0.15 + audit_pass_rate×0.15`。freshness = 1/(1 + days_since_last_update/30) |
| 最新上架 | `ORDER BY created_at DESC` |
| 最受欢迎 | `ORDER BY installs DESC` |
| 最高评分 | `ORDER BY avg_rating DESC` |
| 最近更新 | `ORDER BY updated_at DESC` |

**筛选器**：免费/付费、T0-T3 信任等级、平台自研/第三方

**搜索结果卡片**：缩略图(200×150) + 组件名称 + 开发者 + ★评分 + 安装量 + 价格标签（免费=绿色/付费=橙色）。hover 时显示缩略预览动图（GIF/WebP 3s 循环）

**新品加权**：上架不足 7 天的组件在综合排序中 +0.1 加权 + "新品"标签（蓝色小徽章）

**MVP**："浏览市场"按钮弹出模态框展示 6 个预置组件（按分类分组）

### 5.2 组件详情页

1. 顶部概览（图标 + 名称 + 版本 + 开发者 + 评分 + 安装量 + 价格）
2. 动态预览区（iframe 加载 Demo，可修改 props 查看效果）
3. Props 列表（自动从 metadata 渲染）
4. Events 列表
5. 使用示例 / 更新日志
6. 评论区域（评分统计柱状图 + 评论列表）
7. 侧边栏操作：安装到应用 / 收藏 / 举报

### 5.3 组件安装与依赖管理

**dependencies.json**：
```json
{
  "appId": "app-xxx",
  "dependencies": [
    { "componentId": "builtin-button", "version": "1.0.0", "installedAt": "...", "safetyStatus": "safe" }
  ]
}
```

- 安装后版本锁定，不自动升级
- peerDeps 兼容性校验 → 不兼容阻止安装
- 安装时写入 `component_installs` 表

### 5.3.1 CDN 组件加载管道——6 个精确阶段

| # | 阶段 | 处理 | 异常 |
|---|------|------|------|
| L1 | **依赖清单读取** | 从 AppDefinition 或 dependencies.json 提取去重的 `[{componentId, version}]` 列表。内置组件（builtin-*）跳过 CDN 加载，直接使用本地注册的渲染函数 | 依赖清单为空 → 跳过加载 |
| L2 | **URL 拼接** | 为每个组件拼接 CDN URL：`{CDN_BASE}/components/{componentId}/{version}/index.js`。检查 URL 合法性 | URL 非法（含特殊字符）→ 跳过该组件 + console.error |
| L3 | **并行加载** | `Promise.allSettled(components.map(c => import(c.cdnUrl)))`。显示加载进度（"正在加载组件 3/6..."）。内置组件无需加载 | — |
| L4 | **单组件失败处理** | 单个组件 import 失败（404/网络错误/CORS）→ 该组件渲染为黄色占位符"⚠️ 组件加载失败：{原因}"。已成功加载的组件正常注册 | 全部失败 → 顶部红色横幅"所有组件加载失败，请检查网络" |
| L5 | **注册到 Map** | 加载成功后调用 `ComponentRegistry.register(componentId, meta, renderFn)`。同时注册 sourceFiles（供导出引擎使用） | 注册失败（ID 冲突）→ 后者覆盖前者 + console.warn |
| L6 | **就绪通知** | 全部加载完成（无论成功/失败）→ 隐藏加载进度 → 渲染画布。失败的组件在画布中显示占位符，可点击[重试]单独重新加载 | — |

**加载性能优化**：
- 内置组件（6 个）与编辑器代码打包在一起（不经过 CDN），编辑器打开后立即可用
- 第三方组件使用 `<link rel="modulepreload">` 预加载（浏览器在空闲时提前下载）
- 组件 ESM bundle 使用 `Cache-Control: immutable`（版本号变更即 URL 变更，自然缓存失效）
- 单个组件加载超时 15s → 放弃 + 标记失败

**原有流程概要**：
1. 应用加载 → 读取 `dependencies.json`
2. 并行加载所有依赖组件的 ESM bundle
3. `import()` 加载入口 → 注册到 Component Map
4. 画布渲染时从 Map 查找 → `React.createElement`

### 5.4 组件卸载清理

1. 检查画布中是否使用了该组件 → 统计节点数量
2. 有使用中实例 → 确认弹窗"此组件在画布中有 N 个实例，卸载后将全部变为不可用占位符"
3. 无使用中实例 → 直接卸载
4. `component_installs` 表记��� `uninstalled_at`（软删除）
5. 可随时重新安装（实例位置保留）

### 5.5 评分与评论

- 四维度（1-5 星）：功能完整性 / 易用性 / 性能 / 文档质量
- 仅已安装 ≥ 7 天的 Builder 可评论
- 开发者可回复评论
- 评分搜索排序权重：评分(0.4) + 安装量(0.3) + 更新时效(0.15) + 审核通过率(0.15)

### 5.6 组件版本管理与升级流程——5 个精确子步骤

| # | 步骤 | 触发 | 处理 | Builder 可见 |
|---|------|------|------|------------|
| U1 | **更新检测** | 应用打开时 I4 检查 / 编辑器内定期轮询（60min） | 对比 installed_version vs 注册表最新版本 → PATCH/MINOR 有更新 → 通知 | 顶部黄色圆点 + "N 个组件可更新" |
| U2 | **更新预览** | Builder 点击黄色圆点 | 展示可更新组件列表：组件名+当前版本→新版本+CHANGELOG 摘要 | 更新列表面板（含 Breaking Changes 警告） |
| U3 | **兼容性检查** | Builder 点击"升级" | 对比新旧 metadata.propsSchema → 检查已使用的 props 是否在新版本中仍存在且类型兼容 | 兼容 → 绿色"安全升级"；不兼容 → 红色"此更新包含不兼容变更，已配置的属性可能失效" |
| U4 | **执行升级** | Builder 确认升级 | ① 更新 dependencies.json 中版本号 ② 更新 component_installs 版本记录 ③ 重新加载组件 ESM bundle ④ 画布中所有该组件实例使用新版本重新渲染 | 升级完成 Toast + 组件短暂闪烁 |
| U5 | **升级回滚** | Builder 发现新版本有问题 | 在应用设置→依赖管理中选择回滚到旧版本（同 U4 逆向操作） | 回滚完成 Toast |

**MAJOR 版本升级特殊处理**：
- U3 阶段强制展示 Breaking Changes + Migration Guide（若开发者提供）
- Builder 确认时增加二次确认："此更新包含不兼容变更，确定升级吗？"
- 升级后若组件渲染异常 → 自动提示回滚

### 5.6.1 提交数据导出格式

**CSV 导出**：
- 第一行为列头（字段名扁平化：`field_name`，嵌套字段用 `.` 连接如 `user.name`）
- 每行一条提交记录
- UTF-8 BOM 编码（兼容 Excel 中文打开）

**JSON 导出**：
```json
{
  "appId": "app-xxx",
  "appName": "我的应用",
  "exportedAt": "2026-05-03T10:00:00Z",
  "totalSubmissions": 156,
  "submissions": [
    {
      "id": "sub-xxx",
      "data": { "field1": "value1" },
      "submittedAt": "2026-05-03T09:30:00Z",
      "webhookStatus": "success"
    }
  ]
}
```

### 5.7 组件面板排序与视图

- 默认按分类分组，同分类按使用频率降序
- "最近使用"置顶（最近 10 次拖拽）
- 列表视图 / 图标网格视图切换
- 面板顶部"收藏"Tab + "全部"Tab

### 5.8 支付与分账（V1.1）

- Stripe Connect Custom Accounts
- Builder 购买 → 平台创建 Checkout Session → 付款 → transfer API 分账给开发者
- 平台佣金默认 20%
- 最低提现 ¥100，T+7 结算
- 退款期：购买后 7 天

### 5.9 付费购买体验（V1.1）

1. 组件详情页显示价格标签
2. 点击"安装到应用"→ 付费组件弹出购买确认（价格 + 一次性购买说明）
3. 点击"购买并安装"→ Stripe Checkout（新标签页）
4. 支付成功 → 自动安装 → 面板出现新组件 + Toast
5. 已购组件在所有应用中通用

### 5.10 个性化推荐（V1.1）

- 协同过滤："安装 A 的人也安装 B"
- 内容推荐：同类高分组件
- "补全推荐"：分析画布组件组合推荐可产生连接的组件
- MVP：按安装量降序展示

---

## 6. F3: AI粘合引擎 (AI Glue Engine) {#6}

### 6.1 交互三层模型

```
Layer 1：开发者定义交互能力（写代码）
  ├─ 实现 onClick/throttle/confirmText 等交互逻辑
  └─ 通过 propsSchema 暴露可调参数给搭建者

Layer 2：搭建者微调交互参数（属性面板）
  └─ 调整节流间隔、确认文案、动画开关等参数

Layer 3：AI 编排跨组件交互（自然语言 → 连线）
  └─ 按钮.onClick → 弹窗.open = true
```

| 角色 | 职责 | 产出 |
|------|------|------|
| 开发者 | 实现交互逻辑 + 暴露参数 | metadata.json (propsSchema + events + runtimeBehavior) |
| 搭建者 | 微调交互参数 | 属性面板中的参数值 |
| AI | 编排跨组件连接 | 声明式连接配置 |

### 6.2 连接执行引擎

基于**发布-订阅 (Pub/Sub)** 模式：
1. 每个组件实例被注入 `eventBus` 对象
2. 源组件触发事件 → 事件总线捕获
3. 事件总线查找匹配的连接配置
4. 执行数据转换 (transform)
5. 读取目标 prop 的 `runtimeBehavior`
6. 按受控模式写入目标组件 props

**多页面环境行为**：
- 切换页面时，事件总线自动重新绑定
- 仅活跃页面的组件事件被捕获
- 跨页面连接：源组件在活跃页时连接生效，可写入任意页面（含幽灵页）目标
- 源组件在幽灵页时不触发

**为什么不是 AI 生成代码**：
- AI 生成的代码无法保证安全执行
- AI 生成的代码难以调试
- 声明式配置可以静态检查合法性

### 6.3 连接配置格式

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

### 6.4 数据转换操作

| 操作 | 说明 | 示例 |
|------|------|------|
| `extractField("fieldName")` | 从对象中提取指定字段 | payload.productId → productId |
| `mapFields({from:to})` | 字段重命名 | {productId: "id"} |
| `format(模板字符串)` | 字符串模板替换 | "订单#{orderId}" |
| `setValue(value)` | 忽略 payload，写入静态值 | 将 visible 设为 true |
| `combine(...sources)` | 合并多个来源的数据 | {productId, quantity} |
| `filter(predicate)` | 条件过滤 | payload.status === "active" |
| `debounce(ms)` | 防抖 | 搜索输入防抖300ms |

### 6.5 AI Prompt 设计

**技术选型**：
| 组件 | 方案 |
|------|------|
| LLM API | Anthropic Claude API (Sonnet 4) 首选；OpenAI GPT-4o 备选 |
| 输出格式 | Structured Output (JSON Mode) |
| 缓存 | LLM 响应缓存 (Redis, TTL 24h) |
| 验证 | 静态校验 (MVP) + 动态沙箱 (V1.1) |

**Prompt 结构**：
```
你是一个低代码平台的组件连接器。分析组件元数据和自然语言指令，
生成组件之间的数据/事件连接配置。

【上下文格式】
{
  "availableComponents": [
    { "nodeId": "node-1", "componentId": "builtin-button", "displayName": "按钮", "events": {...}, "propsSchema": {...} }
  ],
  "existingConnections": [...],
  "userInstruction": "用户输入的自然语言"
}

【输出格式】强制 JSON
{
  "connections": [
    {
      "sourceNodeId": "node-1",
      "sourceEvent": "事件名",
      "targetNodeId": "node-2",
      "targetProp": "目标属性名",
      "transform": { "type": "extractField", "params": { "field": "字段名" } },
      "confidence": 0.95
    }
  ],
  "explanation": "中文解释"
}
```

**关键约束**：
- sourceNodeId / targetNodeId 必须是画布中的节点 ID（nodeId），非 componentId
- sourceEvent 必须存在于源组件 events 中
- targetProp 必须存在于目标组件 propsSchema 中
- targetProp 的 runtimeBehavior 必须为 `controlled` 或 `withAnimation`
- initialOnly 的 prop 不接受连线写入
- 同一事件可生成多条连接（条件分支），每条有互补的 filter

### 6.6 运行时错误处理

| 错误类型 | 触发条件 | 运行时行为 | 用户可见 |
|---------|---------|-----------|---------|
| 字段缺失 | extractField("x") 但 payload 无 x | 跳过连接，不写入 | 目标保持上次有效值 |
| 类型转换失败 | payload 类型不匹配 | 尝试隐式转换，失败跳过 | 同上 |
| filter 拒绝 | filter 条件不满足 | 连接不触发 | 目标无变化 |
| 循环触发 | A→B→A 闭环 | 递归深度 > 5 → 中断 | 橙色提示"检测到循环触发" |
| combine 超时 | 聚合等待 > 30s | 以已收集数据合并 | 部分数据生效 |

### 6.7 生命周期事件连接（onMount）

组件首次渲染到画布时触发 onMount 事件。典型场景：页面加载时获取数据。

### 6.8 runtimeBehavior 受控模式

| 模式 | 行为 | 事件总线处理 | 适用 prop 示例 |
|------|------|-------------|--------------|
| **controlled** | 外部连线写入后立即覆盖内部状态 | 直接 `setProps` | Button.label, Card.title |
| **initialOnly** | 仅在组件 mount 时写入，后续连线写入被静默忽略 | 仅首次触发时写入 | List.pageSize, Input.defaultValue |
| **withAnimation** | 写入时触发动画，动画期间锁住不响应新写入 | 加锁 → 写入 → 侦听 transitionend/animationend → 解锁 → 应用队列值；兜底 setTimeout(animDuration×1.5) | Modal.open, Toast.visible |

### 6.9 副作用管理（V1.1）

| 类型 | 操作 | 执行策略 |
|------|------|---------|
| 纯数据流 | setProp, mapFields, extractField, filter, format | 可任意顺序执行 |
| 带副作用 | submit, navigate, showToast, scrollTo | 需去重和并发控制 |

- MVP 中所有连接均为纯数据流，副作用由组件内部自行处理
- MVP 事件总线预留 `action.type` 字段

### 6.10 条件分支与多源聚合

**条件分支**：同一源事件触发多条连接，每条使用互补 filter

**多源聚合策略**：
| 策略 | 说明 | 场景 |
|------|------|------|
| `merge` | 浅合并（后覆盖前） | 搜索筛选条件组合 |
| `latest`（默认） | 仅保留最后一次 | 单选 |
| `append` (V1.1) | 追加到数组 | 购物车 |

### 6.11 表单作为一等公民

Form 容器组件将"收集+校验+提交"提升为内置能力：
- Form 通过 React Context 自动收集子 Input 值
- Input 通过 `useOptionalFormContext()` 自动注册到 Form
- Form 提交时遍历所有注册字段执行校验
- AI 只需生成一条连接：`form.onSubmit → target.prop (extractField('values'))`

**Form 组件 Props**：validateOn (blur/change/submit)、showErrors、submitLabel
**Form 组件 Events**：onSubmit (values)、onValidationError (errors)、onFieldChange (field, value)

### 6.12 AI Prompt 迭代管理

| 指标 | 目标 |
|------|------|
| 匹配成功率 (≥1 条有效连接) | > 80% |
| 用户确认率 | > 60% |
| 校验通过率 | > 90% |
| P95 响应时间 | < 5s |

- 用户拒绝建议 → 记录到 `prompt_feedback` 表
- 每周抽样 20 条失败案例，分析模式
- 高频失败模式 → 补充 Few-shot 示例到 Prompt
- Prompt 文件版本化管理（Git），保留最近 5 个版本

### 6.13 AI 调用配额计费规则

| 场景 | 是否计入配额 | 说明 |
|------|------------|------|
| AI 返回 ≥1 条有效连接 | ✅ 计入 | 正常消耗 |
| AI 返回空连接（无法匹配） | ✅ 计入 | AI 已完成推理 |
| 缓存命中（相同输入 TTL 内） | ❌ 不计入 | 未消耗 API 资源 |
| 网络错误 / API 超时 | ❌ 不计入 | 未获得推理结果 |
| 静态校验失败（格式错误） | ✅ 计入 | AI 已返回结果 |

**免费额度**：Builder 每日 10 次，Developer 每日 25 次，Admin 每日 50 次（MVP 统一 10 次/日）

### 6.14 AI 服务降级引导

AI API 不可用（超时/网络错误/配额耗尽）时：
- AI 输入栏变为灰色状态，显示"⚠️ AI 服务暂时不可用"
- 旁边出现高亮闪烁的"手动创建连接"引导按钮
- 点击弹出简易教程（3 步）
- Builder 仍可使用手动连接完成所有交互编排
- AI 服务恢复后自动恢复（轮询间隔 30s）

### 6.15 连接测试模式

- 配置连接弹窗或 AI 确认弹窗中增加"测试连接"按钮
- 模拟触发一次源事件（使用默认 payload）
- 实时显示数据流转路径
- 目标组件目标属性短暂高亮闪烁（绿色=成功，红色=失败）

### 6.16 静态校验——6 个精确检查函数

| # | 检查函数 | 输入 | 通过条件 | 失败 code |
|---|---------|------|---------|----------|
| V1 | **节点存在性** | sourceNodeId, targetNodeId, pages | 两节点均在 pages 中找到 | NODE_NOT_FOUND |
| V2 | **事件存在性** | sourceNodeId, sourceEvent, meta | 事件的 componentId 的 events 中包含 sourceEvent | EVENT_NOT_FOUND |
| V3 | **属性存在性** | targetNodeId, targetProp, meta | 目标的 propsSchema 中包含 targetProp | PROP_NOT_FOUND |
| V4 | **runtimeBehavior 兼容** | targetProp, meta | runtimeBehavior 为 controlled 或 withAnimation | PROP_NOT_WRITABLE |
| V5 | **类型兼容性** | payload 类型, targetProp type | 类型匹配（string↔string 等） | TYPE_MISMATCH（警告，不阻止） |
| V6 | **循环依赖** | sourceNodeId, targetNodeId, connections | BFS 从 target 出发不可达 source | CIRCULAR_DEPENDENCY |

- V1-V4/V6 任一失败 → 阻止连接。仅 V5 失败 → 允许但黄色警告
- 短路执行：V1→V2→V3→V4→V5→V6，任一步失败（除 V5）停止后续
- 耗时目标：< 50ms/连接

### 6.18 连接校验三层对比

| 维度 | 静态校验 (MVP) | 运行时降级 (MVP) | 动态沙箱 (V1.1) |
|------|---------------|-----------------|-----------------|
| 触发时机 | 连接建立前 | 运行时 | 连接建立前 |
| 执行环境 | 后端纯逻辑 | 浏览器 React | 隐藏 iframe |
| 成本 | ~10ms | 可忽略 | ~500ms-2s |

### 6.19 调试面板（V1.1）

编辑态下可打开的右侧面板：
- 实时展示每次事件触发后的完整数据流
- 每条连接显示：✅ 成功 / ⚠️ 跳过（附原因）/ ❌ 错误
- 支持手动构造 payload 并触发指定连接
- 显示递归深度和连接链可视化

---

## 7. F4: 组件开发工具 (Developer Toolkit) {#7}

### 7.1 组件生命周期

```
开发者编码 → 上传 → 自动安全扫描 → 交互模式识别 → 生成 metadata 草稿
    → 开发者审核确认 → 发布到市场 → Builder 搜索/安装/使用 → 更新迭代
```

### 7.2 组件产物结构

```
cmp-product-list/
├── dist/
│   ├── index.js        # ESM 入口
│   ├── style.css        # 组件样式
│   └── index.d.ts       # TypeScript 类型声明
├── metadata.json         # 核心元数据
└── preview.png           # 市场缩略图 (800×600)
```

### 7.3 metadata.json 完整规范

```json
{
  "componentId": "cmp-product-list",
  "version": "1.2.0",
  "displayName": "产品列表",
  "displayName_i18n": { "en": "Product List", "zh": "产品列表" },
  "description": "展示产品列表，支持点击选中",
  "icon": "list",
  "category": "data-display",
  "tags": ["product", "list", "产品", "列表"],
  "tags_i18n": { "en": ["product", "list"], "zh": ["产品", "列表"] },
  "deprecated": { "alternative": "cmp-data-table", "message": "请使用数据表格替代" },
  "peerDependencies": { "react": "^18.2.0" },
  "isContainer": false,
  "resizable": true,
  "minWidth": 100,
  "minHeight": 32,
  "defaultSize": { "width": 300, "height": 200 },
  "propsSchema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string", "default": "产品列表", "label": "标题",
        "runtimeBehavior": "controlled"
      },
      "pageSize": {
        "type": "number", "default": 10, "min": 1, "max": 100, "label": "每页数量",
        "runtimeBehavior": "initialOnly"
      }
    }
  },
  "events": {
    "onProductSelect": {
      "description": "用户选中某个产品时触发",
      "bubbles": false,
      "payload": { "productId": "string", "productName": "string" }
    }
  },
  "lifecycleEvents": {
    "onMount": { "description": "组件首次渲染时触发" }
  },
  "validation": {
    "rules": [
      { "type": "required", "message": "此项为必填" }
    ]
  },
  "responsive": {
    "breakpoints": ["mobile", "tablet", "desktop"],
    "strategies": ["stack", "hide", "shrink"],
    "minWidth": 280,
    "preferredWidth": "100%"
  },
  "inheritedCSSProperties": ["--platform-primary", "--platform-radius"]
}
```

**字段完整参考（37 个字段）**：

| 字段 | 层级 | 类型 | 必填 | 说明 |
|------|------|------|------|------|
| componentId | 根 | string | ✅ | 唯一标识 |
| version | 根 | string (SemVer) | ✅ | 版本号 |
| displayName | 根 | string | ✅ | 展示名称 |
| displayName_i18n | 根 | object | ❌ | 多语言名称 |
| description | 根 | string | ✅ | 功能描述 |
| description_i18n | 根 | object | ❌ | 多语言描述 |
| icon | 根 | string | ✅ | 图标标识符 |
| category | 根 | enum | ✅ | 分类 |
| tags | 根 | string[] | ❌ | 搜索标签 |
| tags_i18n | 根 | object | ❌ | 多语言标签 |
| deprecated | 根 | object | ❌ | 废弃声明+替代组件 |
| peerDependencies | 根 | object | ❌ | 宿主依赖 |
| isContainer | 根 | boolean | ❌ | 是否容器组件 |
| resizable | 根 | boolean | ❌ | 是否可调整尺寸 |
| minWidth/minHeight | 根 | number | ❌ | 最小尺寸 |
| defaultSize | 根 | object | ❌ | 默认尺寸 |
| propsSchema | 根 | object | ✅ | JSON Schema |
| propsSchema.properties.*.type | prop | string | ✅ | 属性类型 |
| propsSchema.properties.*.default | prop | — | ❌ | 默认值 |
| propsSchema.properties.*.label | prop | string | ❌ | 中文标签 |
| propsSchema.properties.*.label_i18n | prop | object | ❌ | 多语言标签 |
| propsSchema.properties.*.runtimeBehavior | prop | enum | ❌ | controlled/initialOnly/withAnimation |
| propsSchema.properties.*.animationDuration | prop | number | ❌ | 动画时长(ms) |
| propsSchema.properties.*.section | prop | enum | ❌ | basic/interactive |
| events | 根 | object | ❌ | 事件声明 |
| events.*.description | event | string | ✅ | 事件说明 |
| events.*.description_i18n | event | object | ❌ | 多语言事件说明 |
| events.*.payload | event | object | ✅ | payload 字段及类型 |
| events.*.bubbles | event | boolean | ❌ | 是否向父容器冒泡 |
| lifecycleEvents | 根 | object | ❌ | onMount/onDataLoaded/onDataError/onPropsChanged |
| validation | 根 | object | ❌ | 校验规则 |
| validation.rules | validation | Rule[] | ❌ | 校验规则数组 |
| responsive | 根 | object | ❌ | 响应式声明 |
| inheritedCSSProperties | 根 | string[] | ❌ | 需继承的 CSS 变量 |
| license | 根 | enum | ❌ | MIT / Apache-2.0 / GPL-3.0 / Proprietary，默认 MIT |
| componentDependencies | 根 | object | ❌ | 组件级依赖，如 `{"builtin-button": ">=1.0.0"}` |
| prerelease | 根 | boolean | ❌ | 是否预发布版本（alpha/beta/rc），默认 false |

### 7.4 MVP 内置组件（6 个，T3 平台自研）

| # | 组件 | componentId | 分类 | 关键特性 |
|---|------|------------|------|---------|
| 1 | Button | builtin-button | form-input | onClick + throttle/confirmText/loading/ripple + runtimeBehavior |
| 2 | Input | builtin-input | form-input | onChange + validation + clearable + onMount |
| 3 | Card | builtin-card | container | isContainer=true, title, onMount |
| 4 | List | builtin-list | data-display | items dataSource + onItemClick + onMount |
| 5 | Modal | builtin-modal | feedback | open 的 runtimeBehavior=withAnimation + onClose |
| 6 | Form | builtin-form | container | React Context 自动收集子 Input + 校验 + onSubmit |

> 6 个内置组件在所有新建应用中**自动可用**，无需从市场安装。

### 7.5 Form↔Input 集成机制

- Form 通过 `FormContext.Provider` 向下传递 `{ values, errors, registerField, updateField }`
- Input 通过 `useOptionalFormContext()` 获取 Context（不在 Form 内则返回 null，独立运行）
- Input 在 onMount 时调用 `registerField(name, initialValue, rules)` 注册
- Input 在 onChange 时调用 `updateField(name, value)` 实时更新
- Form 提交时遍历所有注册字段执行校验，通过后触发 `onSubmit({ values })`

### 7.6 交互参数 Builder 友好化标签

| 技术 prop 名 | Builder 标签 | 说明 |
|-------------|-------------|------|
| throttle | "防重复点击间隔" | 避免 Builder 不理解"节流" |
| debounceDelay | "搜索延迟" | 避免 Builder 不理解"防抖" |
| confirmText | "确认提示文字" | — |
| loading | "加载中状态" | — |
| animation | "动画效果" | — |
| duration | "显示时长" | — |
| disabled | "禁用" | — |
| visible | "显示/隐藏" | — |
| ripple | "点击波纹效果" | — |
| variant | "样式变体" | — |
| fullWidth | "撑满宽度" | — |

### 7.7 ComponentRegistry API

```typescript
class ComponentRegistry {
  register(componentId: string, meta: ComponentMeta, render: ComponentRenderFn): void
  registerSource(componentId: string, sourceFiles: { [filepath: string]: string }): void
  get(componentId: string): { meta, render } | null
  getMeta(componentId: string): ComponentMeta | null
  getRender(componentId: string): ComponentRenderFn | null
  getSource(componentId: string): { [filepath: string]: string } | null
  list(): Array<{ componentId, meta }>
}
```

### 7.8 组件开发 IDE

**布局**：左侧 CodeMirror 6 编辑器（暗色主题）+ 右侧实时预览区

**功能**：
| 功能 | 说明 |
|------|------|
| 代码编辑 | CodeMirror 6，TSX/JSON/CSS 语法高亮，暗色 oneDark 主题 |
| 文件标签 | Component.tsx / metadata.json / style.css |
| 实时预览 | 右侧预览区渲染组件效果 |
| 导出组件 | 打包为 JSON 文件下载 |
| 自动保存 | 代码自动保存到 localStorage |
| 双模式切换 | [开发者] ↔ [返回搭建] 一键切换 |

**IDE → 市场流程**：
```
IDE 编码 → "注册到面板"(本地可用) → "上传到市场"(需开发者角色+安全扫描)
```

**浏览器 IDE 已知限制**：无 npm 包管理 / 单文件组件 / 无 TS 编译 / 无外部依赖 / 无单元测试。复杂组件推荐 CLI 本地开发（V1.1）

### 7.8.1 demo.json 规范

```json
{
  "default": { "label": "点击我", "variant": "primary" },
  "examples": [
    { "name": "主要按钮", "props": { "label": "提交", "variant": "primary" } },
    { "name": "禁用状态", "props": { "label": "已禁用", "disabled": true } }
  ]
}
```
- `default`：详情页预览区默认 props（系统从 metadata 自动生成）
- `examples`：可选，多组预设供 Builder 快速切换预览

### 7.8.2 开发者组件组合管理

- 入口：工具栏 [开发者] → 我的组件
- 组件卡片：名称 + 版本 + 信任等级 + 价格 + 安装量 + 评分 + 本月收入 + 快捷操作
- 筛选：全部/开发中/已上架/审核中/已拒绝/已废弃
- 组件废弃流程：确认当前使用应用数 → 设置替代组件 → 标记废弃 → N 天后下架
- 所有权转移（V1.1）：双方确认后转移，收益记录保留

### 7.8.3 CHANGELOG 格式规范

平台推荐 [Keep a Changelog](https://keepachangelog.com/) 格式：
- `### Added` / `### Changed` / `### Fixed` / `### Breaking Changes`
- MAJOR 版本强制要求填写 Breaking Changes
- 迁移指南（Migration Guide）强烈建议：`### Migration Guide` 段落

### 7.8.4 组件 Fork（V1.1）

- 开源组件（MIT/Apache-2.0/GPL-3.0）支持 Fork
- Fork 后版本号重置为 0.1.0，信任等级 T0
- 来源记录：`forkedFrom: "cmp-xxx"`
- 原开发者收到通知
- 闭源组件（Proprietary）不支持 Fork

### 7.8.5 开发者收益与税务

- 净收入 = 售价 - 平台佣金（20%）- 退款
- 退款期：Builder 购买后 7 天（需满足未在已发布应用中使用）
- 提现：最低 ¥100，T+7 结算，Stripe Connect → 银行账户
- 税务（V1.1）：境内开发者平台代扣代缴，年度收入汇总报表

### 7.8.6 开发者分析面板

- 安装量趋势（按日/周/月）
- 活跃安装量 + 卸载量 + 卸载率
- 详情页 PV + 安装转化率
- 评分分布 + 评论数趋势
- Props 使用分布（V1.1 匿名遥测）
- 卸载率异常升高 → 推送通知

### 7.9 交互模式自动识别引擎

**12 种检测规则**：

| # | 代码特征 | 自动标注 |
|---|---------|---------|
| 1 | setTimeout 在事件处理中 | throttle |
| 2 | debounce/throttle 调用 | debounceDelay |
| 3 | window.confirm(...) | confirmText |
| 4 | useState(loading) + 条件渲染 | loading |
| 5 | className 含 animate-* | animation |
| 6 | useState(visible/open/show) | visible |
| 7 | useEffect + setTimeout 清理 | duration |
| 8 | useRef(Date.now()) 时间比较 | throttle |
| 9 | disabled prop 控制事件 | disabled |
| 10 | input + onChange | onChange 事件源 |
| 11 | useCallback 包裹事件处理 | 事件处理器标注 |
| 12 | useMemo/useEffect deps 含 props | 交互依赖 |

**实现策略**：MVP 正则+启发式（65-75%）→ V1.1 TypeScript Compiler API（85-95%）→ V2.0 LLM 辅助（90%+）

### 7.10 组件上传与安全扫描

**上传包结构**（.zip）：
```
my-component-v1.0.0.zip
├── dist/ (index.js + index.d.ts + style.css)
├── metadata.json
├── preview.png (800×600)
├── demo.json
├── CHANGELOG.md
└── demo/ (可选)
```

**安全扫描 6 项**：
1. ESLint 安全规则（no-eval, no-new-func）
2. npm audit 依赖漏洞检查
3. 网络访问检查（fetch/XMLHttpRequest/axios）
4. DOM 操作检查（innerHTML/document.write）
5. 存储访问检查（localStorage/cookie）
6. 产物大小检查（> 500KB 警告）

**扫描结果**：通过 → T1；中低风险 → T1 + "含低风险行为"标签；高风险 → 拒绝上架

### 7.11 信任等级与白名单

| 等级 | 标识 | 安全策略 |
|------|------|---------|
| T0 未审核 | 🔴 | iframe + sandbox + 严格 CSP |
| T1 基础审核 | 🟡 | iframe + sandbox (放宽 CSP) |
| T2 已审计 | 🟢 | Shadow DOM |
| T3 平台自研 | 🔵 | 直接注入主渲染树 |

**白名单开发者标准**：≥3 组件通过 T2 + 6 个月活跃 + 无违规 + 委员会 2/3 通过

### 7.12 安全熔断

- 管理员标记组件为"危险"→ 所有使用该组件的应用立即阻断
- 通知系统联动（站内通知 + 邮件）
- Builder N 天内替换（默认 7 天），逾期应用自动下线
- CDN 产物保留 12 个月（非安全原因下架）

### 7.13 引用计数与删除保护（V1.1）

- `component_installs` 表统计引用数
- 下架前展示"被 X 个应用使用"
- 超过阈值（10 个应用）需二次确认
- CDN 产物保留 12 个月

---

## 8. F5: 应用管理与部署 {#8}

### 8.1 应用生命周期——精确状态转换

```
                    ┌─────────┐
           ┌───────→│  草稿   │←────────┐
           │        └────┬────┘         │
           │       发布  │  ↑           │
           │        ↓    │  重新发布    │
           │   ┌────────┴─┐│            │
           │   │  已发布   ││           │
           │   └────┬─────┘│           │
           │    下线│      │           │
           │        ↓      │           │
           │   ┌─────────┐ │           │
           │   │  已下线  │─┘           │
           │   └────┬─────┘             │
           │    归档│                   │
           │        ↓                   │
           │   ┌─────────┐             │
           └───│  已归档  │             │
               └─────────┘             │
                   │  复制为草稿        │
                   └───────────────────┘
```

**状态转换规则**：

| 当前状态 | 目标状态 | 条件 | 处理 |
|---------|---------|------|------|
| 草稿 | 已发布 | 通过发布前检查清单 | 构建→CDN→生成URL→创建快照 |
| 已发布 | 已下线 | — | CDN 静态文件保留（仍可被缓存访问，但 URL 从应用列表中移除）→ 应用列表显示"已下线" |
| 已下线 | 已发布 | — | 重新构建（使用当前草稿 AppDefinition）→ 生成新 URL（可能与旧 URL 相同） |
| 已下线 | 已归档 | — | 确认弹窗："归档后不可恢复为发布状态，仅可复制为草稿重新开始。确定归档吗？" |
| 已下线 | 草稿 | — | 直接恢复编辑（不改变状态，Builder 在编辑器中的修改自动保存） |
| 已归档 | 草稿 | 复制为草稿 | 基于归档快照创建新应用（草稿状态），原归档保留 |
| 任意 | 删除 | 草稿直接删除 / 已发布需先下线 | 软删除（保留 30 天） |

**非法转换**：已发布→草稿（需先下线）、已归档→已发布（需先复制为草稿再发布）

### 8.2 序列化与自动保存——6 个精确子功能

| # | 子功能 | 触发 | 处理 | 异常 |
|---|--------|------|------|------|
| S1 | **变更检测** | EditorState 变更 | JSON 序列化对比当前与上次保存 → 有差异 → dirty=true | — |
| S2 | **Debounce** | dirty=true | 3s 无新变更 → 触发保存。最大等待 30s 强制保存 | 新变更 → 重置计时器 |
| S3 | **localStorage 写入** | S2 到期 | `localStorage.set(appId, JSON)` + 时间戳 | 失败 → ⚠️ 红色指示器 |
| S4 | **后端同步** | S3 成功（已登录） | `PUT /api/apps/:id` + `If-Match` 版本头 | — |
| S5 | **冲突解决** | S4 返回 409 | 本地新于远程 → 覆盖；远程新于本地 → 冲突对话框。MVP：最后写入者胜出 | 多标签 5s 内 → 提示 |
| S6 | **重试** | S4 网络错误 | 3s→10s→30s 指数退避。放弃后标记失败，下次编辑重试 | — |

- 草稿快照：每 30 分钟自动 + 手动触发（draft_snapshots 表，最多 20 个）
- 离线：未登录/后端不可用 → 仅 localStorage，同步失败静默回退

### 8.3 应用发布

**发布流程**：
1. 读取 app_definition_jsonb
2. 构建静态 HTML + 注入运行时框架
3. 生成 ESM importmap
4. 上传到 CDN
5. 生成访问 URL
6. 创建发布快照
7. 更新 apps.status = 'published'

**运行时框架**：React + ReactDOM + eventBus (~3KB) + 连接执行引擎 (~2KB)，总体积 < 50KB gzipped

### 8.4 发布快照与回滚

- 每次发布自动创建快照（publish_snapshots 表）
- 最多保留 50 个
- 回滚：选择目标快照 → 预览 → 确认 → CDN 替换

### 8.5 发布前检查清单

- 是否有未命名的页面？
- 是否有孤立组件（无任何连接）？
- 是否有连接指向不存在的组件？
- 是否有未配置的必填属性？
- 全部通过 → ✅ 可以发布

### 8.6 已发布应用数据持久化

**数据出口**：
| 方案 | MVP |
|------|-----|
| 平台内置存储（app_submissions 表，JSONB，保留 90 天） | ✅ |
| Webhook 转发（HTTP POST，3 次指数退避重试） | ✅ |
| Google Sheets / Airtable | V1.1 |

- 免费版限制：每个应用最多 1000 条提交记录

### 8.7 访问控制

| 级别 | MVP |
|------|-----|
| 公开 | ✅ |
| 仅创建者 | ✅ |
| 组织内 / 密码保护 | V1.1 |

### 8.8 应用加载完整性校验——5 个精确检查步骤

| # | 检查步骤 | 输入 | 处理 | 输出状态 | 优先级 |
|---|---------|------|------|---------|--------|
| I1 | **注册表存在性** | componentId, version | SELECT FROM components WHERE component_id=$1 AND version=$2 | 存在→继续；不存在→unavailable(reason:not_found) | 最高 |
| I2 | **安全状态检查** | componentId | 读取 safety_status | safe→继续；dangerous→unavailable(reason:safety_blocked) | 最高 |
| I3 | **下架状态检查** | componentId | 读取 status(active/deprecated/retired) | active→继续；deprecated→unavailable+推荐替代；retired→unavailable | 高 |
| I4 | **版本更新检查** | componentId, version | 查询是否有更新的 PATCH/MINOR 版本 | 有→upgrade_available+latestVersion；无→继续 | 低 |
| I5 | **依赖兼容**（V1.1） | componentId, peerDeps | semver 范围匹配 | 兼容→ok；不兼容→ok+warning | 低 |

- I1+I2+I3 任一不可用 → 组件 `unavailable`。仅 I4 触发 → `upgrade_available`。全部通过 → `ok`
- 🔴 组件渲染为占位符，顶部黄色横幅提示。应用仍可打开不阻塞

### 8.9 应用导入/导出——精确子步骤

**导出流程**：

| # | 步骤 | 输出 |
|---|------|------|
| E1 | 读取 AppDefinition（仅定义层） | JSON 对象 |
| E2 | 附加依赖清单（dependencies.json 内容） | `dependencies` 数组 |
| E3 | 附加全局设置（主题/布局模式） | `settings` 对象 |
| E4 | 序列化为 JSON 文件 → 浏览器触发下载 | `app-{name}-{date}.json` |

**导出内容**：画布树(nodes+position+props) + 连接(connections) + 依赖清单(dependencies) + 全局设置(settings) + schemaVersion。不含 EditorState/RuntimeState/发布快照/提交数据。

**导入流程——5 个精确子步骤**：

| # | 步骤 | 处理 | 失败处理 |
|---|------|------|---------|
| I1 | **文件读取** | FileReader 读取 .json 文件 → 解析 JSON | 解析失败 → "文件格式不正确，请选择有效的 JSON 文件" |
| I2 | **Schema 校验** | 校验必需字段（schemaVersion/pages/appName）→ 校验 pages 数组至少 1 个元素 → 校验每个 node 含 id/componentId/position | 校验失败 → 列出缺失/非法字段："缺少必需字段: appName" |
| I3 | **组件可用性检查** | 遍历 dependencies → 检查当前 Workspace 是否已安装每个 componentId+version | 缺失组件 → 列出清单："缺少 N 个组件: cmp-xxx(v1.0.0), ...。请先安装后再导入。" → 阻止导入 |
| I4 | **创建应用** | POST /api/apps { name: 导入文件名, app_definition_jsonb: 导入的JSON } → 返回新 appId | 创建失败 → 提示重试 |
| I5 | **跳转编辑器** | 自动跳转到新应用的编辑器 → 应用处于草稿状态 | — |

**导入后状态**：新应用（草稿），不覆盖已有应用。所有组件按原始 position 放置。连接配置完整保留。跨 Workspace 导入时组件需在该 Workspace 中已安装。

### 8.10 应用模板系统

| 模板 | 预置组件 | 预置连接 |
|------|---------|---------|
| 空白应用 | 无（6 内置自动可用） | 无 |
| 登录表单 | Form + Input(用户名) + Input(密码) + Button(登录) | 按钮.onClick → 表单.onSubmit |
| 数据列表 | List + Card + Button(刷新) | 按钮.onClick → 列表.onMount |
| 反馈收集 | Form + Input(标题) + Input(内容) + Button(提交) + Modal | 表单.onSubmit → 弹窗.open |

### 8.11 已发布应用移动端适配

Builder 在应用设置中声明目标平台（桌面/平板/手机/响应式），发布时自动注入：
- 手机/平板 → viewport meta 标签
- 响应式 → 基础 CSS media query 框架

---

## 9. F6: 用户与组织管理 {#9}

### 9.1 认证方案

| 方案 | MVP |
|------|-----|
| 邮箱 + 密码（后端 JWT HS256） | ✅ |
| Authing（微信/QQ/手机/邮箱等） | V1.1（降级回自有 JWT） |

**双层 Token 验证**：
```
requireAuth 中间件：
  1. 尝试自有 JWT (HS256) → 成功返回
  2. 尝试 Authing JWT (RS256) → 解码返回
  3. 均失败 → 401
```

- Access Token：15 分钟
- Refresh Token：7 天，每次使用后轮换（防重放）
- 连续 5 次登录失败 → 账户锁定 15 分钟
- 密码要求：最少 8 位，至少含 1 字母 + 1 数字

### 9.2 角色权限

| 角色 | 权限 |
|------|------|
| Viewer | 只读查看 |
| Builder | 创建/编辑/发布应用，安装组件 |
| Developer | Builder + 上传组件到市场 |
| Admin | Developer + 管理成员、审核组件 |
| Owner | 完全控制 |

### 9.3 Builder → Developer 升级

MVP 所有注册用户默认拥有 Developer 角色。V1.1 升级流程：
1. 自助申请（IDE 中"上传到市场"触发）
2. 自动审核（已登录 ≥7 天、IDE 中有组件代码、无违规）
3. 通过 → 升级 + 出现"上传到市场"按钮
4. 降级机制：严重违规可被管理员降级回 Builder

---

## 10. F7: 离线与容错 {#10}

### 10.1 离线编辑（V1.1）

- Service Worker 缓存应用数据和组件 bundle
- IndexedDB 存储本地副本
- 网络恢复后自动同步
- AI 功能离线不可用

### 10.2 降级策略

| 服务不可用 | 影响 | 降级措施 |
|-----------|------|---------|
| LLM API | AI 粘合 | 提示"AI 服务暂时不可用"，手动连接正常 |
| Stripe API | 支付 | 支付失败，已发布不受影响 |
| CDN | 组件加载 | 已缓存正常，新组件显示占位符 |
| 主数据库 | 全部 | 只读模式，禁止保存 |

---

## 11. F8: 组件元数据与生命周期 {#11}

### 11.1 组件废弃声明

metadata.json 中 `deprecated: { alternative: "cmp-xxx", message: "..." }`

### 11.2 依赖冲突检测

- 组件 `peerDependencies` 声明宿主依赖
- 安装时校验与宿主版本兼容性 → 不兼容阻止安装并提示具体冲突
- MVP 中所有组件为平台预置，版本硬编码

### 11.3 组件测试框架（V1.1）

| 工具 | 用途 |
|------|------|
| renderTest(props[]) | 批量渲染组件并截图对比 |
| eventTest(eventName, payload) | 触发事件并验证 payload |
| metadataValidate() | 比对源码与 metadata 一致性 |

### 11.4 响应式布局策略

- 组件 metadata 中声明 `responsive` 字段（breakpoints, strategies, minWidth, preferredWidth）
- 画布默认自由绝对定位
- V1.1 增加 vertical-flow 和 grid 布局模式
- 预览断点切换器（375px/768px/1280px）

---

## 12. F9: 项目导出引擎 {#12}

### 12.1 导出流程

```
Builder 点击「导出项目」
    │
    ├─ 1. 收集导出上下文（仅 AppDefinition 层）
    ├─ 2. 代码生成（App.tsx / connections.ts / eventBus.ts / componentMeta.ts / 配置文件）
    ├─ 3. 组件代码收集（从 ComponentRegistry 提取源码）
    └─ 4. 打包为 ZIP → 浏览器下载
```

### 12.2 生成代码结构

```
my-app/
├── package.json
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── src/
│   ├── main.tsx
│   ├── App.tsx               # 主应用（全页面渲染 + display:none 切换）
│   ├── PageSwitcher.tsx      # 页面切换标签栏（页面 > 1 时生成）
│   ├── connections.ts        # 连接配置 → 事件总线订阅
│   ├── eventBus.ts           # 发布-订阅 + runtimeBehavior 处理
│   ├── componentMeta.ts      # 组件元数据聚合
│   ├── componentMap.ts       # 组件导入映射
│   ├── types.ts
│   ├── components/           # 组件源文件
│   │   ├── builtin-button/
│   │   │   ├── index.tsx
│   │   │   └── metadata.ts
│   │   └── ...
│   └── styles/
│       └── globals.css
└── README.md
```

### 12.3 App.tsx 生成策略

- 全页面渲染 + display:none 切换（保障跨页面连接有效 + 页面切换即时）
- 容器组件通过 `children` 数组递归渲染子节点
- homePageId 指定起始页面
- 组件采用绝对定位（position: absolute; left; top）
- PageSwitcher 在页面 > 1 时自动生成

### 12.4 eventBus.ts

导出的事件总线包含完整 runtimeBehavior 处理：
- controlled：直接写入
- initialOnly：仅首次写入
- withAnimation：带锁动画队列

### 12.5 Form↔Input Context 导出

- Form 导出时包含 `FormContext.Provider` 实现
- Input 导出时包含 `useOptionalFormContext()` hook
- 若应用中包含 Form 但无 Input（或反之），Context 仍正常工作

### 12.6 导出前校验

| 校验项 | 不通过的提示 |
|--------|------------|
| 画布为空 | "画布中无组件，请先搭建设计" |
| 组件已被下架 | "组件 xxx 已下架，请替换后再导出" |
| 付费组件未购买 | "请先购买组件 xxx" |
| 依赖冲突 | 列出冲突详情 |

### 12.7 导出限制与使用场景

- 免费版：每次导出间隔 ≥ 1 小时，单次上限 10 个组件
- 使用场景：自行部署 / 桌面 App（Electron）/ 移动 App（Capacitor）/ PWA / 二次开发 / Git 协作

### 12.8 平台部署矩阵（V3.4）

| 平台 | 构建命令 | 产物 |
|------|---------|------|
| Web | npm run build | 静态文件 |
| Windows | npm run desktop:build | .exe |
| macOS | npm run desktop:build | .dmg |
| Linux | npm run desktop:build | .AppImage |
| Android | npm run app:build | APK |
| iOS | npm run app:build | IPA |

---

## 13. 非功能性需求 {#13}

### 13.1 性能指标

| 指标 | 目标 |
|------|------|
| 画布渲染延迟（10 组件内） | < 200ms |
| 拖拽帧率 | > 50fps |
| AI 连接生成 P95 | < 5s |
| 组件首次加载（10 组件） | < 3s |
| 页面总体积（不含组件） | < 300KB gzipped |
| LLM 缓存命中率 | > 40% |
| 事件总线吞吐 | 1000 events/s |
| 静态校验时间 | < 50ms |

### 13.2 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|---------|
| Chrome | 90+ |
| Firefox | 90+ |
| Safari | 15+ |
| Edge | 90+ |

> IE 11 不在支持范围内。Shadow DOM、CSS Grid、ESM importmap 均要求现代浏览器。

### 13.3 编辑器设备兼容性

- 桌面端（MVP 主要支持）：最低 1024×768，推荐 1440×900+
- 平板端（V1.1）：iPad ≥ 10.2" 可用，面板自动折叠为浮动抽屉
- 手机端：仅支持预览已发布应用，编辑器不支持

### 13.4 无障碍基线

| 要求 | 级别 |
|------|------|
| 键盘导航（所有功能可键盘完成） | MVP |
| 焦点管理（弹窗/面板不丢失焦点） | MVP |
| 颜色对比度 ≥ 4.5:1（WCAG AA） | MVP |
| 屏幕阅读器（aria-label/role） | V1.1 |
| 色盲友好（颜色+线型双编码） | V1.1 |

### 13.5 数据生命周期

| 数据类型 | 保留期限 |
|---------|---------|
| 用户账户 | 永久（注销后 30 天可恢复） |
| 应用草稿 | 永久（删除后软删除 30 天） |
| 已发布应用 | 永久（下线后 CDN 同步移除） |
| app_submissions | 90 天 |
| draft_snapshots | 最多 20 个/应用 |
| publish_snapshots | 最多 50 个/应用 |
| prompt_feedback | 180 天 |
| 通知 | 90 天（已读 30 天） |
| ai_usage | 365 天 |

### 13.6 安全基线

- CSRF 防护：SameSite=Strict Cookie + Origin 头校验
- 密码：bcrypt (cost 12)，最少 8 位含字母+数字
- 速率限制：Auth 10/min/IP，AI 10/min/user，其他 100/min/user
- CSP：严格策略，禁止 unsafe-inline/unsafe-eval
- 输入校验：Zod Schema + 参数化查询（SQL 注入防护）
- Refresh Token 轮换 + 防重放
- 编辑器闲置超时：1h50min 无操作 → 预警"即将登出，[继续编辑]"（2min 倒计时）。2h → 强制登出刷新

### 13.7 规模化降级

| 画布组件数 | 策略 |
|-----------|------|
| 1-20 | 全部正常渲染 |
| 21-50 | 幽灵组件停止实时更新 |
| 51-100 | 画布虚拟化（可视区域 + 500px） |
| 100+ | 提示拆分页面 |

| 连接数 | 策略 |
|--------|------|
| ≤ 30 | 全部 Bezier 曲线 |
| 31-100 | 直线渲染 |
| 100+ | 仅渲染选中组件关联连接线 |

### 13.8 国际化（i18n）范围

- MVP：编辑器 UI 仅简体中文，AI explanation 为中文
- metadata.json 预留 i18n 字段
- V1.1：编辑器 UI i18n 框架（react-intl/i18next），至少中/英文
- V2.0：Builder 配置已发布应用的多语言

### 13.9 错误监控与日志

| 层级 | 方案 | MVP |
|------|------|-----|
| 前端错误 | window.onerror + unhandledrejection → 上报 | 服务端日志文件 |
| AI API 调用 | 耗时/状态码/Prompt版本/user_id | prompt_feedback 表 |
| 后端日志 | 结构化 JSON（pino/winston → stdout） | ✅ |
| 错误追踪服务 | Sentry | V1.1 |

### 13.10 数据迁移策略

- 向前兼容读取：缺失字段使用默认值
- 惰性迁移：Builder 下次编辑保存时自动迁移
- 版本标记：AppDefinition 根级 `schemaVersion` 字段
- 迁移脚本：`migrations/v{N}.ts` 独立文件

### 13.11 API 设计规范

**统一响应格式**：
- 成功：`{ "success": true, "data": {...}, "meta": { "page": 1, "pageSize": 20, "total": 156 } }`
- 错误：`{ "success": false, "error": { "code": "VALIDATION_ERROR", "message": "...", "details": [...], "requestId": "req_xxx" } }`
- 15 个标准错误码（VALIDATION_ERROR / UNAUTHORIZED / TOKEN_EXPIRED / FORBIDDEN / AI_QUOTA_EXCEEDED / NOT_FOUND / CONFLICT / RATE_LIMITED 等）
- 分页规范：`page`(默认1) + `pageSize`(默认20, 最大100) + `sortBy` + `sortOrder`
- API 版本：MVP 无显式版本，V2.0 起 URL 前缀 `/api/v2/`
- 请求追踪：`X-Request-ID`（UUID v7）+ `X-Response-Time`

### 13.12 运维与生产就绪

**数据库**：
- 迁移工具：Knex.js 或 node-pg-migrate，`migrations/` 目录
- 自动备份：每日 pg_dump（7天每日+4周每周+12月每月保留）
- PITR（V1.1）：WAL 归档

**CDN 缓存**：文件名哈希策略（`app-{contentHash}.js`），仅安全下架场景主动失效

**组件构建管线**：上传 ZIP → 解压 → 校验 → 安全扫描 → Vite Library Mode 构建 → CDN 上传 → 注册表写入。超时 120s，构建日志保留 30 天

**LLM 成本**：
- 每次调用 ~$0.02（Sonnet 4），100 DAU 月成本 ~$180
- 成本控制：缓存 24h + 日配额 10 次 + 精简 Prompt + $10/天告警

**生产监控**（MVP）：健康检查 `/api/health` + 日志 stdout + 6项告警阈值
**环境管理**：dev/staging/production 三级，密钥绝不入仓库

### 13.13 已发布应用终端用户体验

**访问流程**：URL → CDN HTML（含 importmap）→ 并行加载 React/组件 ESM → 运行时初始化 → 首页渲染（目标 < 1s FCP, < 2s TTI）

**终端用户可见状态**：
- 正常加载 → 应用正常渲染
- 组件加载失败 → 灰色占位符"内容暂时不可用"（不阻塞其他组件）
- 应用已下线/归档 → 全屏提示
- 运行时错误 → 单组件错误占位符，不崩溃整页
- 表单提交网络断开 → "网络异常，请稍后重试"

**移动端**：自动注入 viewport meta 标签，PageSwitcher 渲染为底部固定标签栏

### 13.14 Builder 账号设置

- 个人资料：头像上传 + 昵称 + 邮箱（只读）
- 密码修改：旧密码 + 新密码 + 确认
- 通知偏好（V1.1）：按类型分别配置
- 账单（V1.1）：购买记录 + 发票
- 注销账户：确认 + 30 天恢复期

### 13.15 Webhook 可靠性

- 幂等：`X-Webhook-Id`（UUID v7）
- 签名：`X-Webhook-Signature`（HMAC-SHA256）
- 重试：1min/5min/15min 指数退避，4xx 不重试
- 失败数据保留在平台，Builder 可手动重发

### 13.16 Importmap 规范

```html
<script type="importmap">
{ "imports": { "react": "cdn...react/18.3.1/index.js", "builtin-button": "cdn...components/builtin-button/1.0.0/index.js" } }
</script>
```
- CDN URL：`/components/{componentId}/{version}/index.js`
- React 单版本共享，组件通过 importmap 引用
- Cache-Control: immutable（版本号变更即 URL 变更）

### 13.17 测试策略

| 层级 | 范围 | 工具 | 覆盖目标 |
|------|------|------|---------|
| 单元测试 | transform/eventBus/校验 | Vitest | ≥ 70% |
| 组件测试 | 6 预置组件渲染+事件 | Vitest + RTL | ≥ 3 用例/组件 |
| 集成测试 | 核心流程（注册→连线→预览） | Playwright | 5 条流程 |
| AI 输出测试 | 20 条固定描述验证 | 脚本+手动 | 匹配 > 80% |
| E2E | 完整发布流程 | Playwright | 1 条 |
| 性能 | Lighthouse + DevTools | — | 见 §13.1 |
| 安全 | OWASP ZAP | — | 无高危 |


---

## 14. MVP 范围定义

### 14.1 MVP 包含功能

| 模块 | 功能 | 优先级 |
|------|------|--------|
| 画布 | 自由绝对定位 + 拖拽 + 属性面板 + 6 内置组件自动可用 | P0 |
| 画布 | 多页面（幽灵模式 + 跨页面连接） | P0 |
| 画布 | 设备预设画框 PageFrame（5 种预设 + 框内坐标系统） | P0 |
| 画布 | 连接可视化（SVG Bezier + 蓝/橙/灰虚线）+ 预览模式 + 撤销/重做 | P0 |
| 画布 | 草稿自动保存历史（每 30min + 手动快照） | P0 |
| 画布 | 组件显示隐藏 + 锁定 + 项目重置 + 数据恢复 + 多标签冲突检测 | P0 |
| 画布 | 三层数据模型分离 + 组件错误边界 + 单页面简化 | P0 |
| AI | AI 生成连接 + 静态校验 + 缓存 + 手动连接 + 条件分支 + 多源聚合 | P0 |
| AI | runtimeBehavior 处理（3 种模式）+ AI 服务降级引导 | P0 |
| AI | AI 输入辅助（能力卡片 + 智能模板 + 重试引导） | P0 |
| AI | 表单一等公民模式（Form Context 自动收集子 Input） | P0 |
| 组件 | 6 个内置组件（T3 自动可用）+ metadata.json 完整规范 + ComponentRegistry | P0 |
| 组件 | 交互模式自动识别引擎（正则 12 规则）+ Builder 友好化标签 | P0 |
| 组件 | 组件开发 IDE（CodeMirror 6 + 实时预览）+ 组件安装/卸载 | P0 |
| 应用 | 自动保存（双层）+ 发布 + 预览 + 应用生命周期 + 完整性校验 | P0 |
| 应用 | 应用模板系统（3 个预置模板）+ 发布快照 + 回滚 | P0 |
| 应用 | 已发布应用数据持久化（内置存储 + Webhook） | P0 |
| 导出 | 一键导出 ZIP + 全套代码生成（含 runtimeBehavior + Form Context） | P0 |
| 通知 | 站内通知中心 + 4 类通知 + 通知 API（5 端点） | P0 |
| 管理 | 组件审核队列 + 安全标记/熔断 | P0 |
| 体验 | 首次引导（Spotlight Tour）+ 7 里程碑节奏 + 回访差异化 | P0 |
| 体验 | AI 输入栏动态占位文字 + 自动保存反馈递减 | P0 |
| 体验 | 组件更新编辑器内通知 + 右键菜单 + F1 帮助面板 + 加载骨架屏 | P0 |
| 安全 | 速率限制 + CSP + CSRF + JWT 双层验证 + 密码 bcrypt + 闲置超时 | P0 |
| 无障碍 | 键盘导航 + 焦点管理 + 颜色对比度 >= 4.5:1 | P0 |

### 14.2 MVP 不包含（推迟至 V1.1+）

| 模块 | 功能 |
|------|------|
| 画布 | 对齐辅助线+吸附、多选+批量编辑、搜索大纲、迷你地图、暗色模式、尺寸标注、跨页面复制、变体预览、撤销历史可视化 |
| 画布 | Shadow DOM、iframe 隔离（第三方组件）、响应式自适应、Grid/流式布局 |
| AI | 动态沙箱验证、副作用管理、Prompt A/B 测试、连接调试面板、append 聚合 |
| 组件 | 第三方上传+安全扫描、Stripe 支付、评分评论、组件市场完整功能、版本升级+冲突检测、CLI 工具、SDK 测试框架、引用计数+删除保护、安全熔断完整逻辑 |
| 应用 | 离线编辑、组织管理、自定义域名、组件替换操作、服务端 ZIP 构建 |
| 导出 | 第三方闭源组件导出、外部修改后重新导入 |
| 体验 | 全局搜索(Ctrl+K)、完整国际化、屏幕阅读器、色盲友好双编码 |
| 安全 | 组织内/密码保护访问控制 |
| 基础设施 | 消息队列、CDN(CloudFront)、Elasticsearch |

---

## 15. 用户故事与 Sprint 排期

### 15.1 估算方式与范围标记

- Story Point（Fibonacci: 1,2,3,5,8,13）
- 团队：1 前端 + 1 后端 + 0.5 设计，Velocity 16-18 SP/Sprint
- 标记：P0=必须交付 / P1=强烈建议 / P2=有余力/V1.1

### 15.2 Epic 汇总

| Epic | 名称 | SP | P0 SP | Sprint |
|------|------|----|-------|--------|
| E1 | 项目骨架与基础设施 | 18 | 13 | 0-1 |
| E2 | 画布核心 | 41 | 37 | 1-3 |
| E3 | 组件系统和元数据 | 13 | 13 | 2-3 |
| E4 | AI 粘合引擎 + 手动连接 | 33 | 30 | 3-5 |
| E5 | 应用管理与预览 | 25 | 17 | 4-5 |
| E6 | MVP 联调与打磨 | 29 | 19 | 5-7 |
| E7 | 组件市场（V1.1） | 28 | 15 | 8-9 |
| E8 | 开发者 SDK（V1.1） | 21 | 13 | 8-9 |
| E9 | 项目导出引擎（V1.1） | 13 | 11 | 9-10 |

**总 SP**：159 (MVP) + 62 (V1.1) = 221 | **P0**：129 SP | **目标**：7 MVP Sprint + Sprint 0 + 3 V1.1 Sprint

### 15.3 Sprint 里程碑

| Sprint | 周 | 核心交付 | SP |
|--------|----|---------|----|
| 0 | W01-02 | 技术预研、脚手架、Prompt 基线 | — |
| 1 | W03-04 | 用户系统、安全基线、画布静态渲染 | 17-22 |
| 2 | W05-06 | 拖拽可用、多页面、元数据冻结 | 24 |
| 3 | W07-08 | 属性面板、连接线可视化、碰撞检测、尺寸调整、事件总线 | 34 |
| 4 | W09-10 | AI + 手动连接可用、自动保存 | 23 |
| 5 | W11-12 | 预览、发布、撤销/重做、完整性校验 | 21 |
| 6 | W13-14 | P0 收尾：模板、显示隐藏+锁定、数据安全、AI 降级、E2E | 16 |
| 7 | W15-16 | P1 打磨：反馈、数据持久化、回滚、性能、错误边界、Bug 修复 | 21 |
| 8 | W17-18 | V1.1：组件市场主页+详情页、开发者工作台 | — |
| 9 | W19-20 | V1.1：组件安装+上传审核、代码生成引擎 | — |
| 10 | W21-22 | V1.1：评分评论+开发者收益+导出下载+打磨 | — |

### 15.4 关键 User Story 速查

**E1 基础设施**：US-E1-01 脚手架(3) / US-E1-02 DB Schema(3) / US-E1-03 注册登录(5) / US-E1-04 应用CRUD(2) / US-E1-05 安全基线(5,P1)

**E2 画布**：US-E2-01 渲染引擎(5) / US-E2-02 组件面板(2) / US-E2-03 拖拽添加(8) / US-E2-04 选中工具栏(3) / US-E2-05 拖拽移动(3) / US-E2-06 缩放平移(2,P1) / US-E2-07 连接线可视化(5) / US-E2-08 撤销重做(5) / US-E2-09 多页面管理(5) / US-E2-10 碰撞检测(2) / US-E2-11 尺寸调整(3) / US-E2-12 设备画框(2,P2)

**E3 组件**：US-E3-01 元数据格式+注册表(5) / US-E3-02 动态属性面板(8)

**E4 AI**：US-E4-01 连接数据模型(2) / US-E4-02 事件总线(10) / US-E4-03 AI Prompt调用(8) / US-E4-04 AI 输入栏(5) / US-E4-05 静态校验(2) / US-E4-06 手动连接(5) / US-E4-07 AI 反馈记录(3,P1)

**E5 应用**：US-E5-01 自动保存(3) / US-E5-02 发布(5) / US-E5-03 预览(3) / US-E5-04 状态管理(3) / US-E5-05 数据持久化(3,P1) / US-E5-06 版本回滚(3,P1) / US-E5-07 导入导出(2,P2) / US-E5-08 完整性校验(3)

**E6 打磨**：US-E6-01 6预置组件(8) / US-E6-02 E2E测试(3) / US-E6-03 性能验证(2,P1) / US-E6-04 错误边界(2,P1) / US-E6-05 Bug修复(5,P1) / US-E6-06 应用模板(3) / US-E6-07 显示隐藏+锁定(2) / US-E6-08 数据安全(2) / US-E6-09 AI降级(1) / US-E6-10 属性校验(1,P1)

### 15.5 依赖关系

```
US-E1-01 (脚手架)
  ├─ US-E1-02 (DB) -> US-E1-03 (注册) / US-E1-04 (CRUD)
  ├─ US-E2-01 (渲染引擎) -> US-E2-02~E2-12
  └─ US-E3-01 (元数据) -> US-E3-02 (属性面板) / US-E4-03 (AI)
US-E4-01 (连接模型) -> US-E2-07 (连接线) / US-E4-02 (事件总线)
US-E4-02 (事件总线) -> US-E4-06 (手动连接) / US-E5-03 (预览)
US-E4-03 (AI调用) -> US-E4-04 (AI输入栏) -> US-E4-05 (静态校验)
US-E5-01 (自动保存) -> US-E5-02 (发布) -> US-E5-04 (状态管理) / US-E5-08 (完整性)
US-E6-01 (预置组件) -> US-E6-02 (E2E) -> US-E6-03 (性能)
```

---

## 16. 附录

### A. 技术选型总览

| 层级 | 组件 | 方案 |
|------|------|------|
| 前端框架 | React 18+ | Vite + TypeScript |
| 拖拽 | dnd-kit | 社区活跃、无障碍好 |
| UI | Radix UI + TailwindCSS | 组件市场不依赖平台 UI |
| 后端 | Node.js + Express/Fastify | TypeScript 全栈 |
| 数据库 | PostgreSQL 15+ | JSONB + tsvector 全文搜索 |
| 缓存 | Redis | Prompt 缓存 24h + 会话 |
| 认证 | JWT HS256 + Authing RS256 | 双层验证 |
| AI API | Anthropic Claude (Sonnet 4) | Structured Output |
| 存储 | 本地 FS (MVP) -> S3 (V1.1) | 组件产物 + 预览图 |
| CDN | CloudFront/Cloudflare (V1.1) | ESM bundle 分发 |
| 支付 | Stripe Connect (V1.1) | Custom Accounts |
| 消息队列 | BullMQ/RabbitMQ (V1.1) | 异步通知 |
| 代码编辑器 | CodeMirror 6 | 开发者 IDE |
| 打包下载 | JSZip + FileSaver | 前端 ZIP 生成 |

### B. 核心术语表

| 术语 | 英文 | 定义 |
|------|------|------|
| 应用定义 | AppDefinition | 不可变的组件树、props 默认值、连接、页面 |
| 编辑器状态 | EditorState | 选中态、缩放、撤销栈、面板状态 |
| 运行时状态 | RuntimeState | 用户交互产生的临时 UI 状态 |
| 组件实例 ID | nodeId | 画布上每个组件的唯一实例标识 |
| 组件类型 ID | componentId | 组件的类型标识（如 builtin-button） |
| 受控模式 | runtimeBehavior | controlled / initialOnly / withAnimation |
| 连接 | Connection | sourceNodeId -> targetNodeId 的数据/事件通道 |
| 幽灵模式 | Ghost Mode | 非活跃页面组件 opacity 0.25 + 锁定 |
| 页面设备画框 | PageFrame | 每页独立的设备外框容器 |
| 条件分支 | Conditional Branch | 同一源事件的多条互补 filter 连接 |
| 多源聚合 | Multi-Source Combine | 多个源的数据合并写入一个目标 |
| 信任等级 | Trust Level | T0-T3，决定安全隔离策略 |
| 安全熔断 | Safety Circuit Breaker | 危险组件被平台级阻断 |

### C. 子文档索引

| 文档 | 版本 | 本总PRD对应章节 |
|------|------|--------------|
| PRD_主文档 | V3.9 FINAL | 1-3, 8-10, 13 |
| PRD_子文档_可视化画布核心 | V2.1 FINAL | 4 |
| PRD_子文档_AI粘合引擎 | V1.6 FINAL | 6 |
| PRD_子文档_组件系统与市场 | V1.7 FINAL | 5, 7 |
| PRD_子文档_项目导出引擎 | V1.6 FINAL | 12 |
| PRD_子文档_后端架构与服务 | V2.1 FINAL | 8-9, 13 |
| PRD_子文档_画布交互设计说明书 | V2.3 FINAL | 4, 6-7, 13 |
| PRD_子文档_用户故事与Sprint排期 | V2.1 FINAL | 15 |

### D. 审查历史

| 轮次 | 视角 | 问题数 |
|------|------|--------|
| R1 | 文档一致性（字段名、快捷键、Sprint拆分） | 16 |
| R2 | 用户节奏感（里程碑引导、新手引导、属性友好化） | 12 |
| R3 | 深层缺口（空模板、草稿历史、骨架屏、AI辅助） | 10 |
| R4 | 平台级关注点（通知系统、无障碍、规模化降级） | 8 |
| R5 | 管控/安全/测试（管理后台、数据生命周期、安全加固） | 9 |
| R6 | 微交互/回访（差异化体验、AI重试引导、右键菜单） | 7 |
| **合计** | | **62** |

### E. 项目风险与缓解

| # | 风险 | 影响 | 概率 | 缓解措施 |
|---|------|------|------|---------|
| 1 | AI 连接生成准确率不达标（< 80%） | Builder 对 AI 功能失去信任，手动连接效率低 | 中 | Sprint 0 Prompt 基线测试；持续迭代 Few-shot 示例；提供手动连接降级路径 |
| 2 | LLM API 成本超预算 | 月成本超过 $300，影响项目可持续性 | 中 | Redis 缓存 24h；日配额 10 次/用户；成本监控 + $10/天告警 |
| 3 | 画布性能不达标（> 50 组件卡顿） | Builder 无法搭建复杂应用，产品价值受限 | 中 | 规模化降级策略（虚拟化/直线渲染/提示拆分）；性能基线测试 Sprint 3 |
| 4 | 中国市场手机号登录缺失导致转化率低 | 国内 Builder 因无手机号注册而流失 | 高 | MVP 明确标注此局限；V1.1 优先排期 Authing 手机号登录 |
| 5 | 第三方组件安全漏洞导致平台级风险 | 恶意组件影响所有使用方，平台信誉受损 | 低（MVP 无第三方组件） | T0-T3 信任等级；安全扫描 6 项；安全熔断机制；V1.1 iframe 沙箱 |
| 6 | 团队 Velocity 不足，Sprint 持续超载 | 交付延期，MVP 范围被迫削减 | 中 | Sprint 6/7 已拆分；P1 可降级 V1.1；建议增加 1 名前端 |
| 7 | PostgreSQL JSONB 查询性能随数据增长下降 | 应用列表/搜索变慢 | 低 | 适当索引（GIN）；应用数量上限 100/用户；V1.1 Elasticsearch |

### F. 版本历史

| 版本 | 日期 | 说明 |
|------|------|------|
| V1.0 | 2026-05-03 | 初始整合：汇总 8 份 PRD 全部需求 |
| V4.0 | 2026-05-03 | 六轮审查后最终版：纳入全部 62 项修复 |
| V5.0 | 2026-05-03 | 最终版：23 轮审查 · 153 项修复 · 18 大模块拆解 · 零模糊需求 · 全部 8 份子文档已同步 |

---

> 本文档整合了全部 8 份子 PRD 的完整功能需求、交互规范、技术规格、用户故事，可独立阅读。子文档保留用于追溯具体设计背景和原始措辞。
