# 产品需求文档：AI驱动的双角色低代码开发生态系统

**文档状态**：V3.9 FINAL — 已同步总PRD V5.0（23轮审查/153项修复）  
**产品经理**：待定  
**目标读者**：研发团队、架构师、UI/UX设计团队  
**关联文档**：《技术选型评估报告》《市场竞品分析》《安全架构设计说明书》  
**子 PRD**：《PRD_子文档_可视化画布核心.md》《PRD_子文档_AI粘合引擎.md》《PRD_子文档_组件系统与市场.md》《PRD_子文档_项目导出引擎.md》《PRD_子文档_后端架构与服务.md》《PRD_子文档_画布交互设计说明书.md》《PRD_子文档_用户故事与Sprint排期.md》

---

## 目录

1. 产品定位与愿景
2. 用户角色与用例
3. 功能全景图（Feature Map）
4. 功能模块详细需求
   - F1: 可视化画布（Canvas）
     - F1.3.1.2 三层数据模型分离
     - F1.3.4.1 设备预设画框
     - F1.3.7.1 组件审核与信任等级评定
     - F1.3.7.2 平台级安全熔断机制
     - F1.3.11 多页面系统
   - F2: 组件市场（Marketplace）
     - F2.3.1 runtimeBehavior 字段规范
     - F2.3.10 组件引用计数与删除保护
   - F3: AI粘合引擎（AI Glue Engine）
     - F3.3.4.3 副作用动作类型
     - F3.3.7 表单验证与提交流程
     - F3.3.8 组件受控模式规范
   - F4: 组件开发工具（Developer Toolkit）
     - F4.1.1 交互模式自动识别引擎
     - F4.5.1 SDK 内置测试框架
   - F5: 应用管理与部署
     - F5.1.1 应用加载完整性校验
   - F6: 用户与组织管理
   - F7: 离线与容错
   - F8: 组件生命周期与元数据扩展
   - F9: 项目导出引擎
5. 非功能性需求
6. MVP范围定义
7. 附录
   - 附录 A：参考资料与技术索引
   - 附录 B：核心术语表
   - 附录 C：核心概念关系图

---

## 1. 产品定位与愿景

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
│                  │    │                  │    │                  │
│  SDK 开发组件     │ ──→ │  浏览组件市场      │ ──→ │  生成完整项目       │
│  定义元数据+交互   │ 上传  │  搜索/筛选组件    │ 拖拽  │  组装代码          │
│  测试/打包/发布    │    │  拖入画布自由摆放   │ AI连接│  构建打包          │
│  暴露可调参数     │    │  多页面编排        │      │  下载 ZIP          │
│                  │    │  微调交互参数      │      │  可独立部署        │
└──────────────────┘    └──────────────────┘    └──────────────────┘
```

### 1.4 不做的事（明确边界）

- 不取代传统全栈开发 — 平台定位为**工具型/业务型应用**，不适用于高并发游戏、实时音视频处理、图形渲染密集类应用
- 不提供自定义后端逻辑 — 有状态的后端业务逻辑（如定时任务、消息队列消费）不在本平台范围内。后端能力通过**预置数据源连接器**透出
- 导出的项目为**标准前端工程**（Vite + React + TypeScript），不含平台运行时依赖。导出后开发者可自行修改、扩展、部署
- 不提供多用户实时协作编辑 — MVP/V1.1 中同一应用仅支持单一 Builder 编辑。多标签冲突检测（F1.3.11/US-E6-08）仅用于防止同一用户误操作导致的数据覆盖。多用户协作编辑推迟至 V2.0

---

## 2. 用户角色与用例

### 2.1 角色定义

| 角色 | 技术画像 | 典型行为 |
|------|---------|---------|
| **开发者（Developer）** | 了解React/TypeScript，能编写组件代码 | 在IDE中开发组件，上传到市场，管理版本，查看收益 |
| **业务构建者（Builder）** | 会操作Excel/飞书等工具，不懂代码 | 浏览市场，拖拽组件到画布，通过自然语言描述交互逻辑，发布应用 |
| **平台管理员（Admin）** | 技术或半技术人员 | 管理组织成员，审核上架组件，查看用量统计 |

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
2. 进入一个空白画布，右侧是组件面板
3. 从面板中拖入"产品列表"组件和"下单表单"组件
4. 在AI助手中输入："当用户选择一个产品时，把产品ID传给下单表单，并滚动到表单位置"
5. AI生成连接逻辑，画布上两个组件之间出现一条可视化的连接线
6. 点击预览，测试交互是否正常
7. 点击发布，生成一个可访问的URL

---

## 3. 功能全景图

```
┌──────────────────────────────────────────────────────────────────┐
│                        用户层（Web App）                            │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ 可视化画布 │ 组件市场  │ 开发者中心│ 项目管理  │ 项目导出  │ 管理中心   │
│ (Canvas)  │(Market)  │(Dev Hub) │(Projects)│(Export)  │ (Admin)   │
├──────────┴──────────┴──────────┴──────────┴──────────┴───────────┤
│                        服务层（Backend API）                        │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ AI 粘合   │ 组件服务  │ 应用服务  │ 构建服务  │ 审核服务  │ 支付/计费  │
│ 推理+缓存  │ 版本管理  │ 序列化    │ 代码生成  │ 安全扫描  │ Stripe    │
├──────────┴──────────┴──────────┴──────────┴──────────┴───────────┤
│                         基础设施层                                 │
├──────────┬──────────┬──────────┬──────────┬──────────┬───────────┤
│ CDN/存储  │ 沙箱环境  │ 消息队列  │ DB/Cache │ 组件搜索  │ 构建集群   │
│ (组件产物)│(安全隔离) │(事件通知) │(JSONB)   │(全文索引) │(导出构建) │
└──────────┴──────────┴──────────┴──────────┴──────────┴───────────┘
```

---

## 4. 功能模块详细需求

---

### F1: 可视化画布 (Canvas)

#### F1.1 概述

Builder 用户拖拽组件、编排布局、配置属性、预览应用的界面。是整个平台面向业务用户的核心交互界面。

#### F1.2 技术选型

| 选项 | 方案 | 选型理由 |
|------|------|---------|
| 拖拽框架 | **dnd-kit**（优先） >  Craft.js | dnd-kit 社区更活跃、无障碍更好、性能更优。Craft.js 虽然序列化能力强但项目维护周期不稳定。**详见参考资料[1]** |
| UI框架 | **Radix UI** 原语层 + TailwindCSS | 组件市场中的组件不依赖平台UI框架，Builder界面和组件应解耦 |
| 渲染引擎 | **React 18+** + 动态Component Map | 从JSON树动态解析并渲染组件 |

**为什么不是Craft.js**：截至2026年，dnd-kit已成为React生态中拖拽的事实标准（年下载量超dnd-core 10倍），而Craft.js核心维护者活跃度下降。我们可以在dnd-kit上层自行构建序列化层，灵活性反而更高。

#### F1.3 功能细节

##### F1.3.1 画布渲染引擎

**功能描述**：将 JSON 表示的组件树渲染为可视界面。画布使用**自由绝对定位**——每个组件实例存储 `position: { x, y }` 坐标，渲染为 `position: absolute; left; top`。拖拽组件到新位置时更新坐标，JSON 树更新后画布重新渲染。

**实现要点**：
- 维护一个全局的组件状态树（即 AppDefinition 层，详见 F1.3.1.2 三层数据模型分离），格式如下（示意，非代码）：

```
AppDefinition = {
  root: { type: "ROOT", props: { style: { padding: "20px" } } },
  nodes: {
    "node-1": { type: "ComponentRef", componentId: "cmp-product-list", props: { category: "electronics" }, children: [] },
    "node-2": { type: "ComponentRef", componentId: "cmp-checkout-form", props: {}, children: [] },
  },
  // AI生成或手动添加的连接关系（sourceNodeId/targetNodeId 引用 node ID，非 componentId）
  connections: [
    {
      sourceNodeId: "node-1",
      sourceEvent: "onProductSelect",
      targetNodeId: "node-2",
      targetProp: "productId",
      transform: { type: "extractField", params: { field: "productId" } }
    }
  ]
}
```

- 运行时通过 `React.createElement` 动态渲染 Component Map 中的组件
- 画布编辑态和预览态共享同一渲染引擎，但使用**不同的运行时状态容器**：
  - **编辑态**：渲染引擎从 AppDefinition 初始化 RuntimeState，用户交互产生的状态变更记录在 RuntimeState 中，不写回 AppDefinition
  - **预览态**：渲染引擎从 AppDefinition 新建一个独立的 RuntimeState 实例，事件总线以完整功能运行（包含 runtimeBehavior 处理），退出预览时 RuntimeState 被丢弃
  - **已发布应用**：加载 AppDefinition → 初始化 RuntimeState → 事件总线完整运行。页面刷新时 RuntimeState 丢失（符合 Web 应用标准行为）

**关键决策**：画布JSON树（AppDefinition）应**不包含**组件内部实现细节——它只引用组件ID和传入的props默认值。组件实际代码从市场按需加载。

##### F1.3.1.1 容器与子组件的数据流

> **核心设计决策**：容器组件（Card、List、Tabs 等）通过 **`children` 占位符** 在 JSON 树中声明子组件插槽。数据从容器流向子组件的方式取决于容器类型。

**容器类型分类**：

| 容器类型 | 示例 | 数据流方式 | 典型场景 |
|---------|------|-----------|---------|
| **布局容器** | Card, Panel, Section | 不传递数据，仅提供视觉包裹和布局 | 将表单字段分组放入 Card |
| **迭代容器** | List, Table, Grid | 通过 `itemTemplate` 将容器数据源的每条记录映射到子组件 props | 产品列表中的每一项渲染为 Card |
| **条件容器** | ConditionalBlock | 根据条件显示/隐藏不同的子组件分支 | 登录前显示登录表单，登录后显示欢迎页 |
| **状态容器** | Tabs, Accordion | 管理子组件的显示状态（激活/折叠），不转换数据 | Tab 切换显示不同内容面板 |

**迭代容器的数据流（最复杂的模式）**：

```
JSON 树结构（示意）：
{
  "node-1": {
    "type": "ComponentRef",
    "componentId": "cmp-product-list",
    "props": { "dataSource": "/api/products" },
    "children": [
      {
        "type": "ITEM_TEMPLATE",
        "componentId": "cmp-product-card",
        "propsMapping": {
          // 将容器数据源的字段映射到子组件 props
          "title": "{{item.name}}",
          "price": "{{item.price}}",
          "imageUrl": "{{item.thumbnail}}"
        }
      }
    ]
  }
}
```

**运行时行为**：
1. 迭代容器组件（如 List）接收 `dataSource` prop，获取数据数组
2. 平台运行时识别 `type: "ITEM_TEMPLATE"` 的 children，对数据数组的每一项：
   - 创建子组件的实例
   - 使用 `propsMapping` 将当前 item 的字段映射到子组件的 props
   - 子组件在该实例中正常渲染，可以触发自己的事件
3. 子组件的事件（如 `onClick`）可以连接回父容器或其他组件

**嵌套容器的事件冒泡**：
- 子组件触发的事件默认不向父容器传播（避免意外连接）
- 如果需要在父容器层面捕获子组件事件，通过 metadata 中的 `bubbles: true` 标记

**MVP 范围**：
- ✅ 布局容器（Card 包含子组件）— MVP 实现
- ❌ 布局容器的子组件通过画布拖拽安置 — V1.1 实现。MVP 中通过双击组件面板添加子组件，或通过属性面板为容器分配子组件
- ❌ 迭代容器（List + itemTemplate）— V1.1 实现。MVP 中 List 组件使用静态 props 渲染
- ❌ 条件容器 — V1.1 实现

##### F1.3.1.2 三层数据模型分离 🔴 架构根基

> **核心设计决策**：`canvasState` JSON 当前同时承载了三重职责——编辑态状态、应用逻辑定义、运行时状态。在 MVP 阶段（10 个组件以内）这种简化可行，但会在系统生长过程中成为致命瓶颈。必须在 MVP 阶段就严格分离三层数据模型。

**问题根源**：
- 编辑时"选中一个组件"的操作如果被序列化进应用 JSON，会污染应用的运行态数据
- 运行时用户填写的表单数据，如果在编辑器自动保存时被序列化回数据库，会导致数据泄漏
- 导出的应用无法区分"初始 props"和"用户运行时产生的临时状态"

**三层分离方案**：

| 数据层 | 职责 | 存储位置 | 示例 |
|--------|------|---------|------|
| **应用定义 (AppDefinition)** | 不可变的组件树结构、props 默认值、连接关系、全局设置 | `apps` 表的 `app_definition_jsonb` 字段，导出时的源数据 | `{ nodes: [...], connections: [...], theme: {...} }` |
| **编辑器状态 (EditorState)** | 选中态、缩放比例、撤销栈、面板折叠状态 | 前端内存 (Zustand store) + browser localStorage | `{ selectedNodeId: "x", zoom: 0.8, undoStack: [...] }` |
| **运行时状态 (RuntimeState)** | 用户交互产生的临时 UI 状态 | 发布后应用的 React state tree，不持久化 | `{ "modal-1": { open: true }, "form-1": { values: {...} } }` |

**具体实施规则**：
1. 画布 JSON 中只保留"应用定义 (AppDefinition)"部分
2. 预览/发布时，运行时引擎基于 AppDefinition 初始化一个独立的运行时状态容器（React Context + useReducer）
3. 自动保存只保存 AppDefinition，不保存 EditorState 和 RuntimeState
4. EditorState 在浏览器标签页关闭时丢弃，下次打开时从 localStorage 恢复选中态/缩放比例等非敏感编辑状态
5. RuntimeState 在页面刷新时丢失，不写入任何持久化存储
6. 导出项目 (`F9`) 的源数据仅包含 AppDefinition

**RuntimeState 内部结构**（由事件总线管理，开发者不可见）：
```
RuntimeState = {
  // 每个组件实例的运行时 props（初始值从 AppDefinition 复制）
  componentProps: {
    "node-1": { title: "产品列表", pageSize: 10 },
    "node-2": { productId: null }
  },
  // withAnimation 模式的动画锁（key = "nodeId.propName"）
  animationLocks: {
    "node-3.open": false
  },
  // 动画期间排队的待写入值
  pendingWrites: {
    "node-3.open": []
  },
  // 多源聚合缓冲区（key = "nodeId.propName"）
  combineBuffers: {
    "node-4.filterParams": { keyword: "", category: "" }
  },
  // 组件是否已完成首次渲染
  firstRenderFlags: {
    "node-1": true,
    "node-2": false
  }
}
```

**对已有模块的影响**：
- `F5.2.2` 序列化与存储：明确仅序列化 AppDefinition
- `F9.3` 导出流程：导出上下文仅包含 AppDefinition
- `F1.3.3` 属性面板：修改 props 时更新的是 AppDefinition 中的 node props 默认值
- `F8.1` 生命周期事件：`onPropsChanged` 监听的是 AppDefinition 层的 props 变更，非 RuntimeState

**MVP 实现策略**：
- MVP 阶段即按此三层模型实现，不采用"先合并再拆分"的妥协方案
- 前端使用 Zustand 管理 EditorState，使用 React Context 管理 RuntimeState
- AppDefinition 存储在 Zustand 的一个独立 slice 中，与 EditorState 物理隔离
- 预估额外工作量：约 1-2 天（相比合并方案）

##### F1.3.2 拖拽添加组件

**功能描述**：Builder从右侧组件面板拖拽组件到画布指定位置。

**实现要点**：
- 使用 dnd-kit 的 `DndContext` + `SortableContext` 实现
- 组件面板列出已安装到当前应用的组件（从市场"安装"的组件）
- 拖拽时组件显示半透明影子跟随鼠标，松手后组件放置到对应坐标
- 放置位置由 `clientX/clientY` 相对画布计算得出，存储为 `position: { x, y }`
- 组件面板支持搜索和分类过滤

**验收标准**：
- 拖拽过程中保持60fps的视觉反馈
- 放置位置精确到像素级
- 每个组件独立定位，无网格吸附（MVP 保持绝对自由）

##### F1.3.3 组件属性面板

**功能描述**：选中画布上的组件后，右侧属性面板显示该组件的可配置属性，Builder可在此修改。

**实现要点**：
- 属性面板**动态渲染** — 根据组件元数据中的 `propsSchema` 自动生成表单控件
- 支持的字段类型（由元数据schema定义）：
  - `string` → 文本输入框
  - `number` → 数字输入框（可设 min/max/step）
  - `boolean` → 开关
  - `select` → 下拉选择（options由组件定义）
  - `color` → 颜色选择器
  - `image` → 图片上传
  - `dataSource` → 数据源绑定（特殊类型，稍后详述）
  - `code` → 短代码片段输入（仅限高级Builder）
- 组件属性的修改实时反映在画布上（不刷新页面）

**数据来源**：组件的元数据JSON中的 `propsSchema` 字段（详见 F4.2）。

**组件文档快速访问**：
- 属性面板的组件名称旁，显示一个 **"📖 查看文档"** 链接
- 点击后在面板内以抽屉/浮层形式直接展示该组件的 Props 说明、Events 说明、使用示例
- **不跳转**到市场详情页，不打断搭建流程
- MVP 阶段：点击后跳转到市场详情页（成本低）；V1.1 阶段：面板内抽屉展示
- 数据来源：组件的 metadata.json（propsSchema 描述 + events 描述 + 开发者上传的使用示例）

**与交互三层模型的关系**（详见 F3.0）：
- **Layer 1（开发者）**：在组件代码中实现交互逻辑，通过 propsSchema 暴露可调参数（如节流间隔、延迟时间、动画开关、确认文案）
- **Layer 2（搭建者 → 属性面板）**：Builder 在此调整这些参数的值，微调交互行为——"多快""什么效果""什么文案"
- **Layer 3（AI 连线）**：跨组件的事件→属性数据流由 AI 生成，与属性面板的手动配置互补

**示例 — Button 组件的属性面板与交互分层**：

```
┌──────────────────────────────────────────────┐
│  属性面板 — Button 组件                       │
│                                              │
│  基础属性（Layer 1 开发者定义 → Layer 2 搭建者配置）│
│  ┌────────────────────────────────────────┐  │
│  │ label:        [提交订单          ]      │  │
│  │ variant:      [primary ▾        ]      │  │
│  │ size:         [md ▾            ]       │  │
│  │ color:        [#3B82F6] [   ]          │  │
│  │ icon:         [none ▾          ]       │  │
│  │ fullWidth:    [========○]              │  │
│  │ disabled:     [========○]              │  │
│  │ borderRadius: [8            ] px       │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  交互参数（Layer 1 开发者暴露 → Layer 2 搭建者微调）│
│  ┌────────────────────────────────────────┐  │
│  │ throttle:     [500          ] ms        │  │
│  │ loading:      [========●]              │  │
│  │ confirmText:  [确定要删除吗？    ]       │  │
│  │ ripple:       [========●]              │  │
│  └────────────────────────────────────────┘  │
│                                              │
│  Layer 3（AI 连线）— 由 AI 编排，非手动配置    │
│  ┌────────────────────────────────────────┐  │
│  │ Button.onClick → Modal.open = true      │  │
│  │ （由 AI 根据 Builder 的自然语言生成）      │  │
│  └────────────────────────────────────────┘  │
└──────────────────────────────────────────────┘
```

##### F1.3.4 画布缩放与导航

**功能描述**：Builder可缩放画布视图、平移查看大画布。

**实现要点**：
- 快捷键：`Ctrl + 滚轮` 缩放，`空格 + 拖拽` 平移
- 缩放范围：25% ~ 200%
- 显示当前缩放百分比
- 一键"适应画布"按钮

##### F1.3.4.1 页面设备画框（PageFrame）🔴 MVP

> **核心设计决策**：设备画框从"视觉覆盖层"升级为"独立页面容器"。每页可绑定一个设备画框，多个画框可同时存在于自由画布上，构成完整应用流程的视觉编排。

**架构变更（V2.8）**：
- 旧方案：单一全局设备框，仅视觉参考，`EditorState.devicePreset` 存储
- 新方案：每页独立画框，可拖拽移动，`Page.frame: { preset, x, y }` 持久化存储

**功能描述**：
- 工具栏设备选择器选择预设 → 当前页面立即显示对应设备画框
- 画框为可拖拽的独立容器（顶部标题栏可拖动）
- 画框内组件坐标相对画框左上角偏移
- 多个页面可各自拥有画框，同时显示在画布上
- 活跃页画框蓝色高亮，非活跃页画框灰色半透明

**画框交互**：

| 操作 | 方式 |
|------|------|
| 绑定画框 | 工具栏设备选择器选择 iOS/Android/小程序/Web |
| 切换页面 | 点击任意画框 → 自动激活对应页面 |
| 移动画框 | 抓取画框顶部标题栏拖拽到画布任意位置 |
| 删除画框 | 双击画框标题栏，或选择器切回"自由画布" |
| 框内编辑 | 组件拖入框内 → 坐标自动偏移到框内 |

**预设规格**：

| 预设 | 尺寸 | 颜色 | 说明 |
|------|------|------|------|
| 自由画布（默认） | 4000×3000 | — | 无设备框，完全自由布局 |
| iOS | 393×852 | 蓝色 #3B82F6 | iPhone 15 Pro 标准尺寸，灵动岛装饰 |
| Android | 412×915 | 绿色 #22C55E | Pixel 7 标准尺寸 |
| 小程序 | 375×667 | 橙色 #F97316 | 微信小程序标准视口 |
| Web | 1440×900 | 紫色 #8B5CF6 | 桌面端标准视口 |

**多画框场景示例**：
```
自由画布 (4000×3000)
  ├── [iOS 画框] 页面 1 — 登录页    (x: 100, y: 100)
  ├── [iOS 画框] 页面 2 — 首页      (x: 550, y: 100)
  └── [iOS 画框] 页面 3 — 详情页    (x: 1000, y: 100)
```
> Builder 可在同一画布上看到完整的 3 页 iOS 应用流程。

**MVP 范围**：
- ✅ 页面绑定设备画框（持久化到 Page.frame）
- ✅ 画框拖拽移动 + 双击删除
- ✅ 多画框共存 + 点击切换页面
- ✅ 框内组件坐标自动偏移
- ❌ 设备框内自动吸附对齐 — V1.1
- ❌ 自定义设备尺寸 — V1.1

##### F1.3.5 组件间连接可视化

**功能描述**：当AI生成或手动建立组件间的数据/事件连接后，画布上以可视化连线展示。

**实现要点**：
- 使用 SVG 叠加层绘制连接线（覆盖在画布DOM之上，指针事件穿透）
- 连接线从源组件的底部中央到目标组件的顶部中央，基于组件的绝对坐标计算
- 使用 **bezier曲线** 避免线与线重叠难辨
- 线条颜色编码：蓝色 = 普通连接（数据流），橙色 = 条件连接（带 filter 条件）
- 悬停在连线上时高亮并显示连接信息（"onProductSelect → productId"）
- 支持删除连接

**参考实现**：[React Flow](https://reactflow.dev/) 的边渲染逻辑可参考，但我们不需要完整的节点图编辑器，只需要连线可视化层。

##### F1.3.6 Shadow DOM 样式隔离

**功能描述**：第三方组件渲染时，其样式不泄漏到编辑器UI，也不被编辑器UI样式污染。

**实现要点**：

> **重要设计决策**：Shadow DOM 仅用于**样式隔离**。安全隔离通过 **iframe + sandbox** 实现（详见 F1.3.7）。

> **MVP 范围**：MVP 不实现 Shadow DOM，使用 **CSS 命名约定 + CSS Modules** 隔离样式。MVP 中所有组件为平台自研（T3），样式隔离不是硬需求。架构上预留 Shadow DOM 注入点（每个组件实例包裹在一个 `<div data-component-id>` 容器中），以便 V1.1 平滑升级。

- 每个组件实例包裹在一个独立的 Shadow DOM 中（通过 `attachShadow({ mode: 'open' })`）
- 组件本身的 CSS-in-JS / CSS Modules 正常打包，注入到 Shadow DOM 内部
- 平台向 Shadow DOM 内部注入一份**重置样式表**（normalize.css + 平台设计令牌），确保组件在不同宿主环境下视觉一致
- **不**向 Shadow DOM 注入全局样式（如 Tailwind 的 preflight），避免污染

**已知限制及应对**：
- Shadow DOM 内的组件无法响应外部 CSS 变量 → 通过 `inheritedCSSProperties` 元数据字段声明需要继承的 CSS 变量，平台在渲染时显式传递
- Shadow DOM 内的事件冒泡被隔离 → React 17+ 已支持跨 Shadow boundary 的事件委托

---

#### F1.3.7 安全隔离（iframe Sandbox）

**功能描述**：对**不可信**的第三方组件（市场下载的非白名单组件）提供运行时安全隔离，防止XSS、恶意数据访问等。

**实现要点**：

采用**双轨安全策略**：

| 组件信任等级 | 隔离方式 | 判断依据 |
|-------------|---------|---------|
| 可信 | Shadow DOM（仅样式隔离） | 平台自研 / 经过代码审计的白名单开发者 |
| 不可信 | iframe + sandbox | 新注册开发者的组件 / 未审计的第三方组件 |

**iframe 沙箱实现**：
- 使用 `<iframe sandbox="allow-scripts allow-same-origin">` — 注意 `allow-same-origin` 是为了让 React 的事件代理机制正常工作，但配合以下措施控制：
  - iframe 的 `src` 指向一个**独立的、无敏感数据**的空白页面（同域但无cookie）
  - iframe 内无法访问 `parent` 的 DOM
  - 通过 `postMessage` 在 iframe 和宿主之间传递 props 和事件
  - **CSP（Content-Security-Policy）**：在 iframe 返回的 HTML 中设置严格的 CSP，禁止内联脚本执行、禁止 `eval()`、禁止 `connect-src` 指向非白名单域名

**性能考量**：
- iframe 隔离有额外的性能开销（每个 iframe 约 1-5ms 的渲染延迟 + 额外内存 1-3MB）
- Builder 编辑状态下，默认对**所有第三方组件**使用 iframe 隔离（安全优先）
- 已审核通过的组件可降级为 Shadow DOM 隔离
- 预览/生产模式下，经过审核的组件可合并到主渲染树

**参考资料**：
- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN: iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe#attr-sandbox)
- [CSP Specification](https://www.w3.org/TR/CSP3/)

##### F1.3.7.1 组件审核与信任等级评定

**功能描述**：定义组件从"不可信"升级为"可信"的审核流程与评定标准。

**信任等级定义**：

| 等级 | 标识 | 含义 | 安全策略 |
|------|------|------|---------|
| T0 — 未审核 | 红色盾牌 🛡️ | 新注册开发者首次提交的组件，或从未通过审核的组件 | iframe + sandbox + 严格 CSP |
| T1 — 基础审核 | 黄色盾牌 🛡️ | 通过自动化安全扫描，未通过人工代码审计 | iframe + sandbox（放宽 CSP） |
| T2 — 已审计 | 绿色盾牌 🛡️ | 通过完整人工代码审计，或来自平台认证的白名单开发者 | Shadow DOM（仅样式隔离） |
| T3 — 平台自研 | 蓝色徽章 ◆ | 平台核心团队开发维护的组件 | 直接注入主渲染树 |

**审核流程**：

```
开发者提交组件
  │
  ├─→ 自动扫描（必过）
  │    ├─ 静态分析：ESLint 安全规则集（no-eval, no-implied-eval, no-new-func）
  │    ├─ 依赖检查：是否引用了已知漏洞的 npm 包（npm audit）
  │    ├─ 网络访问检查：源码中是否包含 fetch/XMLHttpRequest/axios 调用
  │    ├─ DOM 操作检查：是否包含 document.write / innerHTML / insertAdjacentHTML
  │    └─ 不通过 → 拒绝上架，向开发者列出具体问题和修复建议
  │
  ├─→ 人工审计（平台管理员触发）
  │    ├─ 审查范围：组件源码 + 依赖树 + 数据流图
  │    ├─ 重点审查：网络请求目标、localStorage/sessionStorage 访问、Cookie 操作
  │    └─ 通过 → 升级为 T2
  │
  └─→ 定期复审
       ├─ T1/T2 组件每 6 个月或每次 MAJOR 版本升级时重新审计
       └─ 发现安全漏洞 → 立即降级为 T0，通知已安装该组件的应用 Builder
```

**白名单开发者标准**：
- 已通过至少 3 个组件的 T2 审计
- 在平台累计至少 6 个月的活跃开发记录
- 无安全违规记录
- 平台审核委员会投票通过（2/3 多数）

**MVP 阶段简化**：
- MVP 中 6 个预置组件均为 T3（平台自研），不涉及审核流程
- 审核流程在组件市场上线时（V1.1）同步启用

##### F1.3.7.2 平台级安全熔断机制 🔵 V1.1

> **设计建议**：当一个已上架组件被发现存在严重安全漏洞（如 XSS），平台需要立刻阻止所有使用该组件的应用继续运行。此机制与 V1.1 的审核系统联动，但架构上需在 MVP 阶段预留接口。

**功能描述**：
1. 平台管理员可将某组件标记为"危险 (Dangerous)"
2. 所有已发布应用在下次加载时，平台注入的运行时框架检测到此标记
3. 危险组件在画布和已发布应用中渲染为"组件已禁用"占位符
4. 应用构建者收到紧急通知，要求替换组件

**实现要点**：
- 应用加载时，运行时框架并行请求 `GET /api/component-safety/check?ids=cmp-a,cmp-b`
- 后端返回危险组件 ID 列表（基于组件的 `safetyStatus` 字段）
- 前端运行时拒绝渲染危险组件，显示占位符："⚠️ 此组件因安全原因已被平台禁用"
- 通知系统联动：一旦标记为危险，立即向所有安装了该组件的应用 Builder 推送通知（站内通知 + 邮件）
- 构建者必须在 N 天内替换危险组件（N 由平台管理员设定，默认 7 天），逾期后应用自动下线

**MVP 预留**：
- 组件表预留 `safety_status` 字段（默认 `"safe"`）
- `dependencies.json` 中每个依赖项预留 `safetyStatus` 字段（MVP 中始终为 `"safe"`，应用加载时从组件表的 `safety_status` 同步）
- 同步机制：应用打开时，`GET /api/apps/{id}/integrity-check` 查询组件表获取最新 `safety_status`，若与 `dependencies.json` 中的缓存值不一致，以组件表为准并更新 `dependencies.json`
- 运行时框架预留 `safetyCheck()` 调用点
- 完整熔断逻辑在 V1.1 实现

##### F1.3.8 数据源绑定

> **MVP 范围说明**：MVP 阶段组件使用静态 props，数据源绑定推迟到 V1.1。本节描述完整产品设计，供架构评审参考。

**功能描述**：Builder 可将组件属性绑定到外部数据源（REST API、GraphQL，或同一个应用中其他组件的输出）。

**实现要点**：
- 数据类型 `dataSource` 在属性面板中渲染为"选择数据源"下拉框
- 数据源类型：
  - **静态数据**：手动输入 JSON
  - **API 数据源**：配置 URL + 请求方式 + 鉴权（平台预置的连接器管理）
  - **组件数据**：引用应用中其他组件暴露的数据（如"产品列表组件的选中项"）
- 绑定后，属性面板显示取值路径表达式（如 `{{api.products.data.items}}`）
- 平台维护数据流图，确保不会产生循环依赖

##### F1.3.9 应用级共享状态

> **核心设计决策**：点对点连接模型覆盖 80% 的组件间通信场景。对于需要多个组件共享读写同一份数据的场景，引入轻量级的**应用状态变量（App State Variables）**机制，而非引入完整的状态管理库。

**功能描述**：Builder 可定义应用级别的状态变量，多个组件可以读取和写入这些变量。这补充了连接模型的短板——连接模型适合"A 的事件 → B 的属性"，但无法优雅处理"多个消费者读取同一个数据"。

**状态变量定义**（在应用设置中管理）：

```json
{
  "appState": {
    "variables": [
      { "key": "cartItems", "type": "array", "default": [] },
      { "key": "currentUser", "type": "object", "default": null },
      { "key": "selectedProductId", "type": "string", "default": null }
    ]
  }
}
```

**组件与状态变量的交互**：
- 组件的 prop 可以绑定到状态变量 → 状态变化时组件自动重渲染
- 组件的 event 可以写入状态变量 → 通过连接配置中的 `target: "appState"` 声明
- 属性面板中 `dataSource` 类型的字段可以直接选择状态变量

**与连接模型的关系**：
| 场景 | 推荐方案 |
|------|---------|
| A 组件事件触发 B 组件更新 | 连接（Event → Prop） |
| 多个组件需要读取同一个值 | 应用状态变量 |
| 复杂的数据转换和条件路由 | 连接 + 应用状态变量组合 |

**实现要点**：
- 状态变量存储在画布 JSON 的 `appState` 字段中
- 前端运行时使用 React Context（或简单的 `useReducer`）管理状态
- 写入状态变量时触发所有绑定该变量的组件重渲染
- 循环依赖检测：状态变量 A → 组件读取 A → 组件事件写入 B → 组件读取 B → 写入 A（检测到循环则阻止）

**MVP 范围**：应用状态变量放在 V1.1。MVP 中所有跨组件数据传递通过连接模型完成。对于 MVP 中的 6 个预置组件，连接模型可以覆盖它们之间的典型交互。团队需注意：当预置组件增加或 Builder 尝试构建复杂应用时，缺少共享状态会成为瓶颈。

##### F1.3.10 已发布应用的响应式布局策略

> **核心设计决策**：平台不为组件提供自动响应式布局引擎。响应式行为由组件开发者声明，平台提供断点感知的预览环境。

**组件层面的响应式**：
- 组件的 metadata.json 中可声明 `responsive` 字段，描述组件在不同断点下的行为：

```json
{
  "responsive": {
    "breakpoints": ["mobile", "tablet", "desktop"],
    "strategies": ["stack", "hide", "shrink", "reflow"],
    "minWidth": 280,
    "preferredWidth": "100%"
  }
}
```

**画布层面的响应式**：
- 画布默认布局为**自由绝对定位**（组件可拖放到画布任意位置，无网格/流式约束）
- Builder 可在画布全局设置中选择布局模式：
  - `absolute`（默认）：自由绝对定位，Builder 可拖拽组件到画布任意坐标，适合设计工具式自由布局
  - `vertical-flow`（V1.1）：垂直流式，组件自动换行
  - `grid`（V1.1）：CSS Grid 布局，Builder 可配置列数和间距

**预览时的响应式模拟**：
- 预览模式工具栏提供断点切换器：📱 移动端 (375px) / 📲 平板 (768px) / 🖥️ 桌面 (1280px)
- 切换断点时画布实时反映组件在不同宽度下的表现
- 如果组件未声明 `responsive`，平台不做额外处理（以原始宽度渲染，可能溢出）

**MVP 范围**：
- ✅ 画布自由绝对定位布局（组件可拖拽到画布任意坐标，虚拟画布 4000×3000）
- ✅ 预览模式断点切换器（仅视觉预览，改变预览 iframe 宽度）
- ✅ 布局容器（Card）的子组件通过属性面板静态配置（如 Card 的 `children` prop 选择画布中的其他组件 ID），非拖拽安置
- ❌ Grid 布局编辑器 — V1.1
- ❌ 垂直流式布局模式 — V1.1
- ❌ 组件级别的 responsive metadata 自动适配 — V1.1（MVP 中组件开发者自行处理响应式）

**参考资料**：
- [CSS Container Queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_container_queries) — 组件级响应式的未来方向
- [Responsive Design Patterns](https://web.dev/responsible-web-design/) — Google 响应式设计指南

##### F1.3.11 多页面系统 🔴 MVP

> **核心设计决策**：支持应用内创建多个页面（Page），每页独立管理组件和连接。页面间通过标签栏切换，非活跃页面的组件以半透明幽灵模式叠加在画布上，Builder 可在同一视图中感知所有页面的布局。

**页面数据模型**：

```
AppDefinition = {
  pages: [
    {
      id: "page-1",
      name: "首页",
      nodes: [...],        // 该页面的组件实例
      connections: [...]   // 该页面的组件间连接
    },
    {
      id: "page-2", 
      name: "详情页",
      nodes: [...],
      connections: [...]
    }
  ],
  homePageId: "page-1",  // 应用公开访问时的起始页（不同于编辑器的 activePageId）
  appName: "我的应用"
}
```

**页面管理操作**：

| 操作 | 方式 | 说明 |
|------|------|------|
| 新建页面 | 点击标签栏 `+` 按钮 | 自动命名"页面 N"，可双击重命名 |
| 切换页面 | 点击标签栏的页面名称 | 活跃页正常编辑，其他页切换为幽灵模式 |
| 重命名页面 | 双击标签栏的页面名称 | 内联编辑，回车确认 |
| 删除页面 | 悬停页面标签 → 点击 `×` | 至少保留 1 个页面 |

**单页面简化**：应用仅 1 页时，页面标签栏隐藏（减少视觉干扰），工具栏仅显示当前页面名（`📄 页面 1`）。≥ 2 页时标签栏自动出现。当 Builder 拖入第 5 个组件时，工具栏 `+新建页面` 旁显示温和提示，引导利用多页面组织内容。

**幽灵模式（Ghost Mode）**—— 非活跃页面组件的显示规则：
- 透明度 25%（`opacity: 0.25`）
- 位置固定不可拖动（`pointer-events: none`）
- 不可选中、不可编辑属性、不可创建连接
- 组件上方显示所属页面名称标签（灰色小字）
- 连接线仅显示活跃页面的连接
- 工具栏提供 👻 **幽灵模式切换按钮**：点击可隐藏所有非活跃页面的幽灵组件
  - 收起后画布仅显示当前活跃页组件，大幅降低多页面场景的视觉干扰
  - 再次点击恢复幽灵组件显示
  - 状态存储在 EditorState 中（不持久化到 AppDefinition）

**跨页面连接**：
- 页面 1 的组件事件可以连接到页面 2 的组件属性
- 跨页面连接在活跃页面和被连接的非活跃页面组件之间建立
- 典型的跨页面交互：按钮点击 → 切换页面 + 传递数据

**`activePageId` 与 `homePageId` 分离（MVP 设计决策）**：

- `activePageId` 存储在 **EditorState** 中（浏览器 localStorage，不持久化到服务端），记录 Builder 上次编辑的页面
- `homePageId` 存储在 **AppDefinition** 中（随应用持久化），表示应用公开访问/导出时的起始页面
- 新建应用时两个值初始化为同一页面（第 1 页）
- 进入应用时 EditorState 中若无 `activePageId`，回退到 AppDefinition 的 `homePageId`

> ⚠️ **为什么要分离**：如果不分离，Builder 编辑页面 3 后导出，导出的应用也默认显示页面 3（而非首页），这是不符合直觉的。`activePageId` 是编辑态概念，`homePageId` 是应用定义的一部分。

**MVP 范围**：
- ✅ 多页面创建、切换、重命名、删除
- ✅ 幽灵模式（非活跃页面半透明锁定）
- ✅ 幽灵模式切换按钮（Ctrl+Shift+G，隐藏/显示非活跃页组件）
- ✅ 跨页面连接（页面间组件事件 → 属性）
- ❌ 页面间导航组件（TabBar, NavLink）— V1.1
- ❌ 页面路由系统 — V1.1
- ❌ 页面间数据持久化（切换页面后保持运行时状态）— V1.1

---

### F2: 组件市场（Marketplace）

#### F2.1 概述

组件市场是开发者和 Builder 之间的桥梁。开发者上架组件，Builder 浏览、安装、使用组件。

#### F2.2 技术选型

| 组件 | 方案 | 理由 |
|------|------|------|
| 支付 | Stripe Connect（Custom Accounts） | 唯一支持多租户分账的开箱方案 |
| 组件打包 | Vite Library Mode + 输出ESM | Vite > Webpack：更快的构建速度，ESM输出天然支持 tree-shaking |
| 运行时加载 | **Importmap** 或 Vite Module Federation | Importmap 更轻量，适合 V1 |
| CDN | 自建 + CloudFront/Cloudflare | 组件包不可变，适合 CDN 缓存 |

#### F2.3 功能细节

##### F2.3.0 组件市场发现与搜索

**功能描述**：Builder 浏览组件市场，通过搜索、分类筛选、排序等方式找到需要组件。

**实现要点**：

**市场主页布局**：
- 顶部搜索栏：支持按组件名称、描述、标签（tag）搜索，实时建议（debounce 300ms）
- 左侧分类导航：
  - `data-display`（数据展示）：列表、表格、图表、卡片
  - `form-input`（表单输入）：输入框、选择器、开关、上传
  - `feedback`（反馈提示）：弹窗、Toast、通知、进度条
  - `navigation`（导航布局）：标签页、面包屑、侧边栏、步骤条
  - `container`（容器布局）：卡片容器、折叠面板、分栏
  - `integration`（数据集成）：API连接器、数据源绑定
- 排序选项：`最新上架` / `最受欢迎`（安装量） / `最高评分` / `最近更新`
- 筛选器：免费 / 付费、T0-T3 信任等级、平台自研 / 第三方

**搜索结果展示**：
- 每张组件卡片显示：缩略图预览、组件名称、开发者名称、评分（★）、安装量、价格标签（免费/¥XX）
- 悬停时显示缩略预览动图（GIF/WebP 3秒循环）
- 点击进入组件详情页

**搜索实现**：
- 全文搜索基于 PostgreSQL `tsvector` 或 Elasticsearch
- 索引字段：`displayName`, `description`, `tags`, `category`, `propsSchema.*.label`
- 中文分词：使用 jieba 或 pg_jieba 插件

##### F2.3.1 组件打包与产物规范

**功能描述**：开发者上传或通过工作台编写的组件，系统构建为标准化的可分发产物。

**产物结构（每个组件一个npm风格的包，但托管在平台CDN）**：

```
cmp-product-list/
├── dist/
│   ├── index.js          # ESM 格式的组件入口
│   ├── style.css          # 组件样式（可选）
│   └── index.d.ts        # TypeScript 类型声明（用于IDE自动补全）
├── metadata.json          # 组件的元数据声明（核心！）
└── preview.png            # 市场展示缩略图
```

**metadata.json 格式**（参考 JSON Schema 规范）：

```json
{
  "componentId": "cmp-product-list",
  "version": "1.2.0",
  "displayName": "产品列表",
  "displayName_i18n": {
    "en": "Product List",
    "zh": "产品列表"
  },
  "description": "展示产品列表，支持点击选中",
  "description_i18n": {
    "en": "Displays a list of products with click-to-select support",
    "zh": "展示产品列表，支持点击选中"
  },
  "icon": "list",
  "category": "data-display",
  "tags": ["product", "list", "e-commerce", "产品", "列表", "电商"],
  "tags_i18n": {
    "en": ["product", "list", "e-commerce"],
    "zh": ["产品", "列表", "电商"]
  },
  "propsSchema": {
    "type": "object",
    "properties": {
      "title": {
        "type": "string",
        "default": "产品列表",
        "label": "标题",
        "label_i18n": { "en": "Title", "zh": "标题" },
        "runtimeBehavior": "controlled"
      },
      "items": {
        "type": "array",
        "items": { "type": "object" },
        "label": "数据源",
        "runtimeBehavior": "controlled"
      },
      "pageSize": {
        "type": "number",
        "default": 10,
        "min": 1,
        "max": 100,
        "label": "每页数量",
        "runtimeBehavior": "initialOnly"
      }
    }
  },
  "events": {
    "onProductSelect": {
      "description": "用户选中某个产品时触发",
      "description_i18n": {
        "en": "Fires when the user selects a product",
        "zh": "用户选中某个产品时触发"
      },
      "payload": { "productId": "string", "productName": "string" }
    }
  }
}
```

**参考资料**：
- [JSON Schema](https://json-schema.org/) — 用于propsSchema定义
- [OpenAPI 3.0 Component Schema](https://spec.openapis.org/oas/v3.0.3#schema-object) — 参考其定义风格
- Bit.dev 的 Component Schema 设计

**`runtimeBehavior` 字段规范**（定义组件 props 对外部连线写入的响应模式）：

| 模式 | 行为 | 适用场景 | 示例 |
|------|------|---------|------|
| `controlled` | 外部连线写入后覆盖组件内部状态，组件无条件接受并重新渲染 | 需要被其他组件事件驱动的 prop | Input 的 value、Card 的 title |
| `initialOnly` | 仅在组件首次渲染 (mount) 时作为初始值，后续连线写入被忽略 | 组件需要在运行中自行管理的 prop | 分页器当前的 pageSize、搜索框的默认排序 |
| `withAnimation` | 外部写入时触发入场/出场动画，动画期间不响应新的写入 | 需要过渡效果的 UI 状态 prop | Modal 的 open、Toast 的 visible、Drawer 的 expanded |

**事件总线如何处理 `runtimeBehavior`**（详见 F3.3.3）：
- 写入 targetProp 前，读取目标组件的 metadata 中该 prop 的 `runtimeBehavior`
- `controlled`：直接写入 → 组件重渲染
- `initialOnly`：仅在组件 `onMount` 生命周期阶段写入，运行期间的连线写入被静默忽略
- `withAnimation`：写入时设置 `animationLock`（默认 200ms），锁定期内的新写入排队，动画完成后按序应用

**开发者责任**：
- 必须在 metadata.json 中为每个 prop 声明 `runtimeBehavior`（默认为 `controlled` 如果不声明）
- 对于 `withAnimation` 的 prop，需在组件代码中实现动画过渡逻辑
- 对于 `initialOnly` 的 prop，组件内部需要自行管理该状态（通过 `useState` + 连线不可覆盖）

**metadata.json 字段完整参考**：

| 字段 | 层级 | 类型 | 必填 | 说明 | 定义位置 |
|------|------|------|------|------|---------|
| `componentId` | 根 | `string` | ✅ | 组件唯一标识符，格式 `cmp-{name}` | F2.3.1 |
| `version` | 根 | `string` (SemVer) | ✅ | 组件版本号 | F2.3.1, F2.3.3 |
| `displayName` | 根 | `string` | ✅ | 组件展示名称（默认语言） | F2.3.1 |
| `displayName_i18n` | 根 | `{ [lang]: string }` | ❌ | 多语言展示名称，V1 至少提供 `en` | F2.3.1 (本次修订) |
| `description` | 根 | `string` | ✅ | 组件功能描述 | F2.3.1 |
| `description_i18n` | 根 | `{ [lang]: string }` | ❌ | 多语言描述 | F2.3.1 (本次修订) |
| `icon` | 根 | `string` | ✅ | 图标标识符（平台图标库名称） | F2.3.1 |
| `category` | 根 | `string` (enum) | ✅ | 分类：`data-display` / `form-input` / `feedback` / `navigation` / `container` / `integration` | F2.3.0 |
| `tags` | 根 | `string[]` | ❌ | 搜索标签 | F2.3.0 |
| `tags_i18n` | 根 | `{ [lang]: string[] }` | ❌ | 多语言标签 | F2.3.1 (本次修订) |
| `deprecated` | 根 | `object` | ❌ | 废弃声明：`{ alternative: "cmp-xxx", message: "..." }` | F2.3.10, F5.1.1 |
| `peerDependencies` | 根 | `{ [pkg]: semver }` | ❌ | 宿主依赖声明，如 `{ "react": "^18.2.0" }` | F2.3.4 |
| `propsSchema` | 根 | `object` (JSON Schema) | ✅ | 组件可配置属性的 JSON Schema 定义 | F2.3.1 |
| `propsSchema.properties.*.type` | prop | `string` | ✅ | 属性类型 | F1.3.3 |
| `propsSchema.properties.*.default` | prop | — | ❌ | 默认值 | F1.3.3 |
| `propsSchema.properties.*.label` | prop | `string` | ❌ | 属性中文标签 | F1.3.3 |
| `propsSchema.properties.*.label_i18n` | prop | `{ [lang]: string }` | ❌ | 多语言标签 | F2.3.1 (本次修订) |
| `propsSchema.properties.*.runtimeBehavior` | prop | `"controlled"` / `"initialOnly"` / `"withAnimation"` | ❌ | 受控模式（默认 `"controlled"`） | F2.3.1, F3.3.8 |
| `propsSchema.properties.*.animationDuration` | prop | `number` (ms) | ❌ | 仅当 `runtimeBehavior: "withAnimation"` 时有效，默认 200 | F3.3.8 |
| `events` | 根 | `{ [eventName]: EventDef }` | ❌ | 组件事件声明 | F2.3.1 |
| `events.*.description` | event | `string` | ✅ | 事件说明 | F2.3.1 |
| `events.*.description_i18n` | event | `{ [lang]: string }` | ❌ | 多语言事件说明 | F2.3.1 (本次修订) |
| `events.*.payload` | event | `{ [field]: type }` | ✅ | 事件携带的 payload 字段及类型 | F2.3.1, F3.3.4 |
| `events.*.bubbles` | event | `boolean` | ❌ | 事件是否向父容器冒泡，默认 `false` | F1.3.1.1 |
| `lifecycleEvents` | 根 | `object` | ❌ | 生命周期事件声明：`onMount` / `onDataLoaded` / `onDataError` / `onPropsChanged` | F8.1, US-E3-01 |
| `validation` | 根 | `object` | ❌ | 仅 Input 类组件：校验规则声明 | F3.3.7 |
| `validation.rules` | validation | `Rule[]` | ❌ | 校验规则数组 | F3.3.7 |
| `resizable` | 根 | `boolean` | ❌ | 组件是否支持自由调整大小，默认 `false` | Interaction 4.4 |
| `minWidth` / `minHeight` | 根 | `number` (px) | ❌ | 组件最小尺寸（仅当 `resizable: true` 时有效） | Interaction 4.4 |
| `responsive` | 根 | `object` | ❌ | 响应式行为声明：`{ breakpoints, strategies, minWidth, preferredWidth }` | F1.3.10 |
| `inheritedCSSProperties` | 根 | `string[]` | ❌ | 需要从宿主继承的 CSS 变量列表（Shadow DOM 场景） | F1.3.6 |
| `section` | prop | `"basic"` / `"interactive"` | ❌ | 属性面板分区标注（由 F4.1.1 自动识别引擎填充） | F4.1.1 |

##### F2.3.2 组件安装到应用

**功能描述**：Builder 在市场中找到心仪组件，点击"安装到应用"，该组件即出现在画布的组件面板中。

**实现要点**：
- 安装操作在**应用级别** — 每个应用维护一个 `dependencies.json`：
  ```json
  {
    "appId": "app-xxx",
    "dependencies": [
      {
        "componentId": "cmp-product-list",
        "version": "1.2.0",
        "installedAt": "2026-04-27T...",
        "safetyStatus": "safe"
      },
      {
        "componentId": "cmp-checkout-form",
        "version": "2.0.1",
        "installedAt": "2026-04-27T...",
        "safetyStatus": "safe"
      }
    ]
  }
  ```
  > `safetyStatus` 字段取值：`"safe"` | `"dangerous"`。MVP 中始终为 `"safe"`，V1.1 安全熔断机制启用后由平台动态更新。
- 安装后，该组件的所有版本信息被锁定 — Builder 使用版本 `1.2.0`，即使市场上有 `1.3.0` 也不会自动升级（除非手动升级）
- V1 限定：免费组件可直接安装，付费组件需先购买再安装。不处理"按用量付费"等复杂定价
- 安装时写入 `component_installs` 表（componentId + appId + installedAt），用于后续的引用计数统计和完整性校验

**运行时加载**：
- 画布编辑时，通过 `<script type="importmap">` 动态注册组件入口 URL
- 加载过程：
  1. 应用加载 → 读取 `dependencies.json`
  2. 从 CDN 并行加载所有依赖组件的 ESM bundle
  3. 通过 `import()` 加载入口，注册到全局 Component Map
  4. 画布渲染时从 Map 中查找组件

**为什么不是 Module Federation**：Module Federation 适合微前端场景——多个独立团队开发并部署的子应用在同一容器中运行。我们的场景是"多个独立组件拼装成一个应用"，Importmap + ESM 更轻量，开发者在构建组件时无需关心 Federation 配置。

##### F2.3.3 组件版本管理

**功能描述**：开发者可以发布组件的新版本，Builder 按需更新应用中的组件版本。

**实现要点**：
- 遵循语义化版本（SemVer）：`MAJOR.MINOR.PATCH`
  - PATCH：bug修复，propsSchema 不变
  - MINOR：新增 props/events，向后兼容
  - MAJOR：破坏性变更（props/events 删除或改名）
- 平台自动检查版本变更类型 — 对比新旧 metadata.json 的 propsSchema 和 events，如果不兼容则强制 MAJOR
- Builder 在应用设置中看到"可用更新"，手动选择是否升级
- 升级时，平台自动检测 Builder 当前画布中使用的 props 是否在新版本中仍然合法（不合法则标红提示）

##### F2.3.4 组件依赖冲突检测

> **V1.1 必须解决的核心技术风险。MVP 阶段因所有组件为平台预置且版本硬编码，暂不涉及此问题。**

**功能描述**：两个组件可能依赖同一库的不同版本，平台需要在安装/构建时检测并解决冲突。

**实现要点**：
- 每个组件的 metadata.json 中包含 `peerDependencies` 字段：
  ```json
  {
    "peerDependencies": {
      "react": "^18.2.0",
      "lodash": "^4.17.0"
    }
  }
  ```
- **宿主平台提供**一组运行时依赖（React、ReactDOM、dayjs 等），版本固定
- 组件只能声明 `peerDependencies`（不允许自己打包 React 等宿主库，否则会导致多个 React 实例冲突）
- 安装时校验：组件声明的 peerDeps 范围与宿主版本是否兼容 → **不兼容则阻止安装并提示具体冲突**
- 如果组件 A 和 B 同时依赖 `lodash` 但版本范围不重叠 → 需要组件开发者修复，平台不负责运行时解决版本冲突

##### F2.3.5 支付与分账（Stripe Connect）

**功能描述**：付费组件的购买支付、平台佣金扣除、开发者收益提现。

**实现要点**：
- 开发者入驻时，通过 Stripe Connect 的 **Custom Account** 流程完成 KYC 和银行账户绑定
- 组件价格以分为单位存储，支持 0.99 ~ 999.99 美元定价
- 交易流程：
  1. Builder 点击购买 → 平台创建 Stripe Checkout Session
  2. Builder 付款 → Stripe 将全额资金结算到**平台 Stripe 账户**
  3. 平台记录交易 → 调用 Stripe Connect 的 `transfer` API 将开发者分成（扣除平台佣金后）转入开发者 Stripe 账户
  4. 可提现周期：Stripe 标准 T+2 或 T+7 结算
- 平台佣金比例：可配置，默认 20%

**参考资料**：
- [Stripe Connect Custom Account 文档](https://stripe.com/docs/connect/custom-accounts)
- [Stripe Connect 分账模式最佳实践](https://stripe.com/docs/connect/charges-transfers)

##### F2.3.6 评分与评论系统

**功能描述**：Builder 可对已安装并使用的组件进行评分和评论，为其他 Builder 提供参考。

**实现要点**：
- 评分维度（1-5 星）：
  - 功能完整性（是否满足描述）
  - 易用性（属性面板配置是否直观）
  - 性能表现（是否影响应用加载速度）
  - 文档质量（组件描述和参数说明是否清晰）
- 评论支持 Markdown 格式，附带代码示例
- 只有**已安装该组件且至少使用 7 天**的 Builder 才能评论（防止水军刷评）
- 开发者可回复评论（公开可见）
- 评论排序：`最有帮助`（点赞数） / `最新` / `最高评分` / `最低评分`
- 平台定期清理明显违规评论（人身攻击、广告）

**评分对搜索排序的影响**：
- 搜索结果的默认排序综合考虑：评分 × 0.4 + 安装量归一化 × 0.3 + 最近更新时效 × 0.15 + 审核通过率 × 0.15
- 新上架组件获得 7 天"新品"标签和搜索加权，避免冷启动问题

##### F2.3.7 组件详情页

**功能描述**：Builder 点击组件卡片后进入的详情展示页面，帮助 Builder 做安装决策。

**页面结构**：
1. **顶部概览**：组件图标 + 名称 + 版本号 + 开发者 + 总评分 + 安装量 + 价格
2. **预览展示区**：组件的动态预览（iframe 嵌入组件 Demo 页面），支持交互操作
3. **Props 列表**（自动从 metadata.json 渲染）：每个 prop 的名称、类型、默认值、中文说明
4. **Events 列表**：每个 event 的名称、触发时机、payload 字段说明
5. **使用示例**：开发者上传的示例代码/截图/视频
6. **更新日志**（Changelog）：从组件的 CHANGELOG.md 自动解析
7. **评论区域**：评分统计柱状图 + 评论列表（分页）
8. **侧边栏操作**：
   - `安装到应用` 按钮（选择目标应用 → 确认版本 → 安装）
   - `收藏` 按钮（收藏到个人组件库）
   - `举报` 按钮（举报违规组件）

**组件 Demo 预览**：
- 每个组件上传时需附带一个 `demo.json`（定义组件的示例 props）
- 详情页内嵌 iframe 加载组件 Demo，Builder 可在此尝试修改 props 实时查看效果
- Demo 页面同时作为"测试沙箱"——Builder 可在安装前体验组件交互

##### F2.3.8 开发者主页与组件集合

**功能描述**：每个开发者拥有个人主页，展示其所有上架组件和统计数据。

**开发者主页内容**：
- 开发者头像、名称、简介、入驻时间
- 统计数据：总组件数、总安装量、平均评分、审核通过率
- 所有上架组件列表（可按分类筛选、排序）
- 白名单/认证标识（T2+ 开发者获得"认证开发者"徽章）
- Builder 可"关注"开发者，有新组件上架时收到通知

**组件集合（Bundle）**：
- 开发者可将多个相关组件打包为"组件集合"（如"电商工具包"包含产品列表 + 购物车 + 下单表单）
- Builder 可一键安装整个集合
- 集合价格 ≤ 单独购买总价的 80%（打包折扣由开发者设定）

##### F2.3.9 组件市场主页个性化推荐

**功能描述**：根据 Builder 的历史行为和当前应用上下文，个性化推荐组件。

**推荐策略（V1.1）**：
- 基于协同过滤："安装了组件 A 的 Builder 也安装了 B"
- 基于内容的推荐：当前应用中已安装组件的 category → 推荐同类高分组件
- "补全推荐"：分析当前应用画布中的组件组合，推荐能与之产生有价值连接的组件（如应用中有 Input + Button 但无 Toast，推荐 Toast）
- MVP 阶段：按安装量降序展示，不使用个性化推荐算法



---

### F3: AI粘合引擎（AI Glue Engine）+ 交互三层模型

> **这是产品的核心差异化功能。AI 负责跨组件的连接编排，而组件内的交互逻辑由开发者定义、搭建者通过属性面板微调。三层模型完整覆盖了交互的复杂度。**

#### F3.0 交互三层模型

```
┌──────────────────────────────────────────────────────────────────┐
│                        交 互 体 系                                │
│                                                                    │
│  Layer 1：开发者定义交互能力（写代码）                              │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  开发 Button 组件时：                                       │    │
│  │    · 实现 onClick 事件触发逻辑                              │    │
│  │    · 暴露 throttle（节流间隔毫秒）给搭建者调                  │    │
│  │    · 暴露 loading（加载态行为）给搭建者调                    │    │
│  │    · 暴露 confirmText（点击前二次确认文案）给搭建者调         │    │
│  │    · 暴露 ripple（点击波纹效果开关）给搭建者调                │    │
│  │                                                              │    │
│  │  开发 SearchBox 组件时：                                     │    │
│  │    · 写完整的搜索交互逻辑（debounce、loading、empty state）   │    │
│  │    · 暴露 debounceDelay / maxSuggestions / showHistory      │    │
│  │    · 搭建者在属性面板微调这些交互参数                          │    │
│  └──────────────────────────────────────────────────────────┘    │
│                           ↑ 上传到市场                             │
│  Layer 2：搭建者微调交互参数（属性面板）                           │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  搭建者选中画布上的 Button → 右侧属性面板：                   │    │
│  │    · 按钮文字          ← 改为"提交"                          │    │
│  │    · 点击节流间隔       ← 300ms 调到 500ms                    │    │
│  │    · 加载状态           ← 提交中显示 spinner                  │    │
│  │    · 二次确认           ← "确定要删除吗？"                    │    │
│  │    · 波纹效果           ← 开启/关闭                           │    │
│  │                                                              │    │
│  │  → 开发者写好交互逻辑，搭建者通过属性决定"多快""什么效果"     │    │
│  └──────────────────────────────────────────────────────────┘    │
│                                                                    │
│  Layer 3：搭建者用自然语言编排跨组件交互（AI 连线）                 │
│  ┌──────────────────────────────────────────────────────────┐    │
│  │  AI 根据自然语言描述生成组件间连接：                         │    │
│  │    按钮.onClick ──→ 弹窗.open = true                       │    │
│  │    输入框.onChange ──→ 卡片.title = payload.value          │    │
│  │    开关.onChange ──→ 输入框.disabled = !payload.checked    │    │
│  │    搜索框.onSelect ──→ 产品卡片.title = payload.item.name  │    │
│  │                                                              │    │
│  │  → 跨组件的交互由搭建者用自然语言/AI生成连线来编排           │    │
│  └──────────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

**三层分工总结**：

| 角色 | 做什么 | 交互层面的分工 |
|------|--------|---------------|
| **开发者** | 写代码实现组件交互逻辑 | 实现交互逻辑 + 上传后系统自动识别交互模式标注 `section: 'interactive'`（详见 F4.1.1），开发者审核确认 |
| **系统（自动识别）** | 静态分析源码中的 12 种交互模式 | 自动将 props 分为"基础属性"和"交互参数"，生成 metadata.json 草稿 |
| **搭建者** | 在属性面板微调交互参数 | 调整节流、延迟、动画、开关、阈值、文案等（由系统识别 + 开发者确认的参数列表） |
| **AI** | 生成跨组件连线配置 | 编排组件间的事件→属性数据流，连接多个组件 |

**一个完整示例 — 搜索框组件**：

```
开发者发布了一个「搜索框」组件：
  · 内置交互逻辑（开发者写的，搭建者看不到）
    - 输入后 debounce 500ms 才触发搜索
    - 搜索中显示 loading 图标
    - 无结果显示 empty 状态
    - 输入框聚焦时展开下拉

  · 暴露给搭建者的可调参数（通过 propsSchema，属性面板可见）：
    debounceDelay: number (100-2000ms)
    placeholder: string
    showHistory: boolean
    maxSuggestions: number (0-20)
    autoFocus: boolean

  · 暴露给 AI 连接的事件/属性：
    onChange → 携带 { value, timestamp }
    onSelect → 携带 { item, index }
    suggestions → 可被外部数据源写入

搭建者使用：
  1. 从组件市场搜到「搜索框」，拖入画布
  2. 属性面板把 debounceDelay 从 500 调到 300
  3. AI 连线：搜索框.onSelect → 卡片.title = payload.item.name
  4. 一键导出 → 完整的可运行前端项目
```

---

#### F3.2 技术选型

| 组件 | 方案 | 理由 |
|------|------|------|
| LLM API | **Anthropic Claude API** (Sonnet 4) | 首选：代码生成与结构化输出能力最强。备选：OpenAI GPT-4o |
| 输出格式 | **Structured Output**（JSON Mode） | 强制LLM输出结构化连接配置，而非自由文本 |
| 提示词框架 | 自定义 Chain-of-Thought + Few-shot | 见下方prompt设计 |
| 沙箱验证 | **iframe + 精简 React 运行时** | 实际运行AI输出的连接逻辑，捕获运行时报错 |
| 缓存 | LLM响应缓存（Redis，TTL 24h） | 相同输入不重复调用API，控制成本 |

#### F3.3 功能细节

##### F3.3.1 用户交互流程

1. Builder 在画布上至少放置了两个组件
2. Builder 在画布底部的AI输入框中输入自然语言指令，例如：
   - "用户点击产品列表中的某个产品时，把产品ID传给下单表单"
   - "当表单提交成功后，显示一个成功提示"
3. 系统收集上下文：当前画布中的所有组件、它们的metadata.json、已经在使用的连接
4. 将上下文组装为Prompt → 调用LLM → 获取结构化的连接配置
5. 在画布上**预览**AI生成的连接效果（灰色虚线展示建议的连接）
6. Builder 点击"确认" → 连接生效；点击"修改" → 调整描述后再次生成

##### F3.3.2 Prompt 设计概览

> Prompt 是 AI 粘合引擎的核心资产。这里给出结构而非完整内容，以便研发团队在此基础上迭代。

**Prompt 结构**（System Prompt）：

```
你是一个低代码平台的组件连接器。你的任务是分析用户提供的组件元数据和自然语言指令，
生成组件之间的数据/事件连接配置。

【上下文格式】
{
  "availableComponents": [
    {
      "nodeId": "node-1",
      "componentId": "builtin-button",
      "displayName": "按钮",
      "events": [...],
      "propsSchema": {
        "properties": {
          "label": { "type": "string", "runtimeBehavior": "controlled" },
          "disabled": { "type": "boolean", "runtimeBehavior": "controlled" },
          "open": { "type": "boolean", "runtimeBehavior": "withAnimation" }
        }
      }
    }
  ],
  "existingConnections": [...],
  "userInstruction": "用户输入的自然语言"
}

【输出格式】（强制 JSON）
{
  "connections": [
    {
      "sourceNodeId": "node-1",             // 事件源组件实例
      "sourceEvent": "onProductSelect",     // 源事件名
      "targetNodeId": "node-2",            // 目标组件实例
      "targetProp": "productId",           // 目标组件属性（必须是 runtimeBehavior: "controlled" 或 "withAnimation" 的 prop）
      "transform": { "type": "extractField", "params": { "field": "productId" } },
      "confidence": 0.95                   // AI自信度
    }
  ],
  "explanation": "简短的中文解释"           // 向用户说明生成了什么
}

【约束】
- sourceNodeId / targetNodeId 必须是画布中存在的组件实例 ID（nodeId），非 componentId
- sourceEvent 必须存在于源组件的 events 中
- targetProp 必须存在于目标组件的 propsSchema 中
- **targetProp 的 runtimeBehavior 必须为 "controlled" 或 "withAnimation"**（`initialOnly` 的 prop 不接受连线写入，AI 不得将其作为 targetProp；如需设置初始值，使用 `setValue` 且仅在 onMount 连接中使用）
- 如果无法匹配，在 explanation 中说明，connections 返回空数组
```

**Few-shot 示例**（作为 Conversation History 注入）：
提供 3-5 个典型示例，涵盖"数据传递""事件触发""条件显示"等常见模式。

**参考资料**：
- [Claude API: Tool Use (Function Calling)](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Claude API: Prompt Engineering](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [Anthropic 官方：生成结构化的 JSON 输出](https://docs.anthropic.com/en/docs/build-with-claude/json-output)

##### F3.3.3 AI输出的"连接配置"如何生效

AI输出的不是一个独立的JS文件，而是一组**声明式的连接配置**，平台内置的执行引擎负责将其转换为实际的运行时行为。

**连接执行引擎**（平台内置，非AI生成）：
- 原理：基于 **发布-订阅（Pub/Sub）** 模式
- 每个组件实例在渲染时，被注入一个 `eventBus` 对象
- 当源组件触发事件（如 `onProductSelect`），事件总线捕获该事件
- 事件总线查找所有关联的连接配置，执行数据转换（如 `extractField("productId")`），然后将转换后的数据写入目标组件的 props
- 目标组件收到新 props 后自动重渲染

**为什么不是AI生成代码**：
- AI生成的代码无法保证安全执行（可能有XSS、循环引用、无限递归）
- AI生成的代码难以调试（用户看不懂AI写的代码）
- 如果使用声明式配置，平台可以检查连接合法性（类型匹配、无循环依赖）

**运行时错误处理策略**：

> 声明式连接虽然经过静态校验，但在运行时仍可能因数据不匹配、转换失败等原因出错。平台需要定义明确的降级行为，避免"静默失败"导致的用户体验黑洞。

| 错误类型 | 触发条件 | 运行时行为 | 用户可见表现 |
|---------|---------|-----------|------------|
| 字段缺失 | `extractField("x")` 但 payload 无 `x` 字段 | 跳过该连接，不写入目标组件 | 目标组件保持上一次的有效值或默认值 |
| 类型转换失败 | payload 为 string 但目标 prop 期望 number | 尝试隐式转换（`Number()`），失败则跳过 | 同上 |
| filter 拒绝 | filter 条件不满足 | 该连接不触发，不写入目标组件 | 目标无变化（这是正常的条件分支行为） |
| 循环触发 | 连接链 A→B→A 在运行时形成闭环 | 检测到递归深度 > 5 → 中断连接链 | 画布顶部短暂显示橙色提示"检测到循环触发，已中断" |
| combine 超时 | 聚合连接等待超 30s 未收集齐数据 | 以当前已收集的数据执行合并 | 部分数据生效，不阻塞 UI |

**调试模式（V1.1）**：
- Builder 在编辑态下打开"连接调试面板"，实时查看每次事件触发后的数据流
- 每条连接的执行结果显示：✅ 成功 / ⚠️ 跳过（附原因）/ ❌ 错误
- 模拟触发：手动发送测试 payload 到连接入口，观察流转结果

**MVP 阶段**：
- 实现上述降级策略
- 连接调试面板推迟到 V1.1
- MVP 中通过浏览器 console.log 输出连接执行日志（开发模式）

**连接校验三层对比**（静态校验 vs 运行时降级 vs 动态沙箱）：

| 维度 | 静态校验 (MVP) | 运行时降级 (MVP) | 动态沙箱 (V1.1) |
|------|---------------|-----------------|-----------------|
| **触发时机** | 连接建立前（AI 返回后、用户确认前） | 已发布/预览应用运行时 | 连接建立前（AI 返回后、用户确认前） |
| **执行环境** | 后端（纯逻辑检查） | 前端运行时（真实 React 环境） | 隐藏 iframe（精简 React 运行时 + 组件 stub） |
| **检查内容** | 组件 ID 存在性、事件/属性匹配、类型兼容、循环依赖 | 字段缺失跳过、类型转换试错、递归深度检测、聚合超时 | 实际触发事件、检查目标组件是否收到正确数据 |
| **能捕获的问题** | Schema 不匹配、循环依赖 | 运行时数据异常、边界 case | 组件内部逻辑错误、时序问题 |
| **不能捕获的问题** | 运行时数据异常、组件内部 bug | 连接组合爆炸、深层次逻辑错误 | 生产环境才暴露的极边缘 case |
| **成本** | ~10ms/连接 | 运行时开销可忽略 | ~500ms-2s/验证（iframe 启动 + stub 执行） |

##### F3.3.4 数据转换操作预定义

AI 不需要生成任意 JavaScript 逻辑。平台提供一组**预定义的转换操作**，AI 的任务是**选择**合适的操作或操作序列：

| 操作 | 说明 | 示例 |
|------|------|------|
| `extractField("fieldName")` | 从对象中提取指定字段 | payload.productId → productId |
| `mapFields({from:to})` | 字段重命名 | {productId: "id"} |
| `format(模板字符串)` | 字符串模板替换 | "订单#{orderId}" |
| `setValue(value)` | 忽略 payload，写入静态值 | 将 visible 设为 true |
| `combine(...sources)` | 合并多个来源的数据 | {productId, quantity} |
| `filter(predicate)` | 条件过滤（保留或丢弃） | payload.status === "active" |
| `debounce(ms)` | 防抖 | 搜索输入防抖300ms |

> **注意**：以上为函数式简写，便于阅读。实际存储和传输使用结构化对象格式：`{ type: "extractField", params: { field: "productId" } }`。AI Prompt 中可使用简写形式（如 `"extractId"`），由系统在静态校验阶段转换为结构化对象。

如果用户的指令需要以上操作之外的复杂转换（例如："把数组按价格从高到低排序再取前5个"），AI 输出 `confidence: "low"` 并建议用户使用"高级模式"（见后续版本）。

##### F3.3.4.1 条件分支路由

> **核心设计决策**：平台不引入独立的"条件/分支"连接类型。条件路由通过**同一源事件的多条连接 + 互补 filter** 实现。这种设计的优势在于复用已有的连接模型，不增加架构复杂度。

**原理**：同一个源事件可以触发多条连接，每条连接使用 `filter` 操作定义通过条件。运行时，事件总线按顺序执行所有匹配的连接，只有满足 filter 条件的数据才会写入目标组件。

**示例：表单提交的成功/失败分支**

```
连接配置：
[
  {
    sourceEvent: "onSubmit",
    targetComponentId: "cmp-success-toast",
    targetProp: "visible",
    transform: "filter(payload.status === 'success') | mapFields({ visible: true })"
  },
  {
    sourceEvent: "onSubmit",
    targetComponentId: "cmp-error-toast",
    targetProp: "visible", 
    transform: "filter(payload.status === 'error') | mapFields({ visible: true })"
  }
]
```

**AI Prompt 中的处理**：
- Prompt 的 Few-shot 示例中补充"提交后根据结果分流"的典型场景
- AI 被允许为同一 `sourceEvent` 生成多条连接，前提是每条连接有互补的 filter 条件
- 静态校验检查：同一事件的多个连接不应有完全重叠的 filter（会产生数据重复写入）

**用户交互**：
- 条件分支在画布上表现为多条连接线从同一源组件发出，目标不同
- 每条连接线上显示 filter 条件（如 `filter: status=success`）
- Builder 可在连接编辑弹窗中修改 filter 条件

**MVP 范围**：`filter` 操作已在预定义转换列表中，多条连接的支持也已在事件总线中实现。MVP 只需确保 AI Prompt 能生成此模式，以及画布能正确渲染多条连线。

##### F3.3.4.2 多源聚合（Combine）

**功能描述**：多个源组件的数据合并后写入一个目标组件属性。这是表单收集、搜索筛选等场景的基础能力。

**实现要点**：
- 事件总线维护一个**聚合缓冲区**，以目标组件+目标属性为 Key
- 当连接标记了 `combine` 操作时，事件总线将数据写入缓冲区而非直接写入目标组件
- 当聚合条件满足时（所有源都已触发、或超时、或 Builder 显式触发），将缓冲区中的数据合并写入目标

**配置示例**（AI 生成的连接配置）：
```json
{
  "connections": [
    {
      "sourceComponentId": "cmp-search-input",
      "sourceEvent": "onChange",
      "targetComponentId": "cmp-product-list",
      "targetProp": "filterParams",
      "transform": "mapFields({ keyword: payload.value })"
    },
    {
      "sourceComponentId": "cmp-category-dropdown",
      "sourceEvent": "onChange",
      "targetComponentId": "cmp-product-list",
      "targetProp": "filterParams",
      "transform": "mapFields({ category: payload.value })"
    }
  ]
}
```

**聚合策略**：
| 策略 | 说明 | 适用场景 |
|------|------|---------|
| `merge` | 浅合并多个源的数据（后写入覆盖同名字段） | 搜索筛选条件组合 |
| `append` | 追加到数组 | 购物车添加商品 |
| `latest`（默认） | 仅保留最后一次写入 | 单选场景 |

**MVP 范围**：MVP 实现 `merge` 和 `latest` 策略。`append` 放在 V1.1。聚合缓冲区在连接执行引擎中实现，约 2 SP 额外工作量。

##### F3.3.4.3 副作用动作类型 🔵 V1.1

> **设计建议**：除了纯数据流的 `setProp` / `mapFields` 等操作，完整的交互链可能包含副作用（网络请求、Toast 显示、DOM 操作）。需要将动作类型分为两类，并在事件总线中实现并发去重。

**动作类型分类**：

| 类型 | 操作 | 说明 | 执行策略 |
|------|------|------|---------|
| **纯数据流** | `setProp`, `mapFields`, `extractField`, `filter`, `format` | 无副作用，仅修改组件 props | 可任意顺序执行 |
| **带副作用** | `submit`（表单提交/API调用）, `navigate`（页面跳转）, `showToast`（显示提示）, `scrollTo`（滚动定位） | 涉及网络、DOM、计时器 | 需去重和并发控制 |

**事件总线的副作用处理规则**：
1. 处理一批连接时，先执行所有纯数据流 → 批量更新组件 → 再按优先级执行副作用
2. 副作用优先级：`submit` > `navigate` > `showToast` > `scrollTo`
3. 同一事务内（同一次事件触发），相同目标组件的相同副作用自动去重——如多个连接都触发了同一个 `showToast`，只执行一次
4. 副作用执行失败（如 API 调用超时）→ 不影响纯数据流的执行结果

**配置示例**（AI 生成的连接配置中包含副作用）：
```json
{
  "connections": [
    {
      "sourceComponentId": "cmp-form",
      "sourceEvent": "onSubmit",
      "action": { "type": "submit", "priority": 1 },
      "targetComponentId": "cmp-api",
      "targetProp": "requestBody",
      "transform": "extractField('values')"
    },
    {
      "sourceComponentId": "cmp-form",
      "sourceEvent": "onSubmit",
      "action": { "type": "showToast", "priority": 3 },
      "targetComponentId": "cmp-toast",
      "targetProp": "visible",
      "transform": "setValue(true)"
    }
  ]
}
```

**MVP 范围**：❌ V1.1。MVP 中所有连接均为纯数据流，副作用由组件内部自行处理。US-E4-02 事件总线实现中预留 `action.type` 字段。

##### F3.3.5 自动沙箱验证

**功能描述**：AI生成的连接配置在向用户展示之前，先在一个隔离环境中运行验证。

**实现要点**：
- 创建一个不可见的 iframe，内部加载一个精简版 React 运行时
- iframe 内模拟组件的桩（stub）版本 — 只实现事件触发和 props 接收，不做实际UI渲染
- 注入AI生成的连接配置，自动触发源事件，检查目标组件是否按预期接收到数据
- 验证通过 → 输出 "verified: true"；验证失败 → 捕获错误信息，提示用户"AI生成的连接未能通过验证，请修改描述后重试"

**MVP阶段简化**：V1 的沙箱验证可以进一步简化为**静态校验**：
- 检查 `sourceNodeId` / `targetNodeId` 是否在画布中
- 检查 `sourceEvent` 是否在元数据中存在
- 检查 `targetProp` 是否在元数据中存在
- 检查类型是否匹配（payload 中的字段类型与 targetProp 声明的类型）
- 检查是否会产生循环依赖

动态沙箱放在 V1.1 或 V2 实现。

##### F3.3.6 AI Prompt 迭代管理策略

> **Prompt 是 AI 粘合引擎的核心资产，需要版本化管理、效果度量和持续迭代。**

**Prompt 版本管理**：
- 每个 Prompt 版本存储为独立文件（如 `prompts/v1.2.0/connector-system.txt`），纳入 Git 版本控制
- 后端启动时加载指定版本的 Prompt，支持通过配置切换版本（无需重新部署）
- 每次 Prompt 修改需附带：修改原因、预期效果、回滚条件
- 保留最近 5 个版本的 Prompt 快照，支持一键回滚

**效果度量指标**：

| 指标 | 定义 | 目标 |
|------|------|------|
| 匹配成功率 | AI 返回至少 1 条有效连接 / 总请求数 | > 80% |
| 用户确认率 | 用户点击"确认生效" / AI 返回连接的请求数 | > 60% |
| 用户修改率 | 用户点击"修改描述"后重试的次数 / 总请求数 | < 30% |
| 校验通过率 | 静态校验通过 / AI 返回的连接总数 | > 90% |
| P95 响应时间 | AI API 调用 + 校验总耗时 | < 5s |

**用户反馈闭环**：
- 用户点击"取消"（拒绝 AI 建议）时，记录原始描述 + AI 输出 + 画布上下文，存入 `prompt_feedback` 表
- 用户手动修改描述后重试，记录修改前后描述的差异
- 每周从 `prompt_feedback` 中抽样 20 条失败案例，分析失败模式（事件名误匹配 / 类型不兼容 / 描述过于模糊），据此迭代 Prompt
- 对高频失败模式（如某类描述反复无法匹配），补充 Few-shot 示例到 Prompt 中

**A/B 测试框架（V1.1+）**：
- 支持多个 Prompt 版本同时在线，按用户哈希分流
- 对比不同 Prompt 版本的用户确认率，以确定最优版本
- V1 MVP 阶段：单版本运行 + 手动分析反馈日志

**参考资料**：
- [Anthropic: Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [LangSmith](https://www.langchain.com/langsmith) — LLM 应用的追踪与评估平台（可选引入）
- [PromptHub](https://www.prompthub.us/) — Prompt 管理工具参考

##### F3.3.7 表单验证与提交流程

> **核心设计决策**：表单是业务应用中最常见的交互模式。平台将"表单验证 + 提交"提升为**一等公民模式**，而非让 Builder 通过零散的连接手动拼凑。这降低了 Builder 的学习成本，也减少了连接配置出错的可能性。

**背景**：在多输入 + 一提交按钮的场景中，纯连接模型有天然短板：
- 每个 Input 组件的 `onChange` → 需要连接到某个"收集器"
- 需要验证所有输入的合法性
- 需要为每个字段显示独立的错误提示
- 提交按钮需要知道"所有字段都合法"才能触发提交

如果全部通过连接实现，至少需要 N×3 条连接（N 个输入 × 收集/验证/错误提示），对 Builder 极不友好。

**平台的表单模式**：

Builder 在画布中放置一个 **Form 容器组件**（平台预置），将 Input 组件拖入 Form 内部。Form 组件自动：
1. 收集所有子 Input 的当前值（通过 React Context，不经过连接）
2. 根据每个子 Input 的元数据中的 `validation` 规则执行校验
3. 在每个子 Input 旁渲染错误提示（如果有）
4. 暴露 `onSubmit` 事件（payload 包含所有字段值）
5. 暴露 `onValidationError` 事件（payload 包含校验失败信息）

**Input 组件的校验规则声明**（在 metadata.json 中）：

```json
{
  "propsSchema": {
    "properties": {
      "value": { "type": "string" },
      "placeholder": { "type": "string" }
    }
  },
  "validation": {
    "rules": [
      { "type": "required", "message": "此项为必填" },
      { "type": "minLength", "value": 2, "message": "至少输入 2 个字符" },
      { "type": "pattern", "value": "^[a-zA-Z0-9]+$", "message": "仅允许字母和数字" },
      { "type": "custom", "validator": "validateEmail", "message": "邮箱格式不正确" }
    ]
  }
}
```

**Form 组件的 Props**：

| Prop | 类型 | 说明 |
|------|------|------|
| `validateOn` | `"blur" \| "change" \| "submit"` | 校验触发时机（默认 blur） |
| `showErrors` | `boolean` | 是否显示字段级错误提示 |
| `submitLabel` | `string` | 提交按钮文字（默认"提交"） |

**Form 组件的 Events**：

| Event | Payload | 说明 |
|------|---------|------|
| `onSubmit` | `{ values: Record<string, any> }` | 所有校验通过时触发（此时 isValid 恒为 true，故省略该字段） |
| `onValidationError` | `{ errors: Array<{ field: string, message: string }> }` | 提交时存在校验失败时触发 |
| `onFieldChange` | `{ field: string, value: any }` | 任意子 Input 值变更时触发 |

**连接示例**：

```
用户自然语言："当用户提交表单且数据合法时，把表单数据传给结果展示组件"

AI 生成的连接：
{
  sourceComponentId: "cmp-form",
  sourceEvent: "onSubmit",
  targetComponentId: "cmp-result-display",
  targetProp: "formData",
  transform: "extractField('values')"
}
```

**与普通连接模型的共存**：
- Form 容器内的 Input 组件**仍然可以**通过连接与其他组件交互（如搜索框的实时过滤）
- Form 容器自动处理的"收集+校验+提交"是**最简路径**，Builder 不需要理解连接模型即可使用
- 高级 Builder 可以绕过 Form 容器，手动用连接拼凑自定义表单逻辑

**MVP 范围**：
- ✅ Form 容器组件（预置组件之一）
- ✅ Input 组件支持 `validation` 元数据声明
- ✅ `onSubmit` / `onFieldChange` 事件
- ❌ 自定义校验函数（`custom` validator）— V1.1（MVP 使用内置规则：required / minLength / maxLength / pattern / min / max）

---

##### F3.3.8 组件受控模式规范（Component Controlled Mode Specification）🔴 核心架构

> **核心设计决策**：AI 粘合引擎和事件总线的设计隐含了一个强假设——所有组件的所有 props 都是"完全受控"的（外部通过连线写入 props 时，组件必须无条件接受并重新渲染）。这与 React 社区中许多优秀组件的实践存在矛盾（如 Input 的输入光标、Modal 的动画中间态）。必须在元数据层面明确声明每个 prop 的受控模式，事件总线引擎据此做差异化处理。

**背景与动机**：

| 场景 | 问题 |
|------|------|
| Input 组件的 `value` 被连线强制覆盖 | 用户正在输入时被打断，光标位置丢失 |
| Modal 的 `open` 被强制写入 `false` | 关闭动画被跳过，用户体验突兀 |
| List 的 `pageSize` 在运行时被连线修改 | 用户手动切换每页数量后又被覆盖 |

**三种受控模式**（与 F2.3.1 `runtimeBehavior` 字段对应）：

| 模式 | 行为 | 事件总线处理 | 适用 prop 示例 |
|------|------|-------------|--------------|
| **`controlled`** | 完全由外部 props 驱动。连线写入后立即覆盖组件的内部状态 | 直接调用 `setProps({ [targetProp]: value })` | Input 的 `value`、Card 的 `title`、Switch 的 `checked` |
| **`initialOnly`** | 仅在组件首次渲染（mount）时作为初始值。后续连线写入被静默忽略，组件自行管理该状态 | 仅在 `onMount` 生命周期阶段写入；运行期间的写入 → console.warn（开发模式）→ 不执行 | List 的 `pageSize`、Dropdown 的 `defaultValue` |
| **`withAnimation`** | 外部写入时触发入场/出场动画。动画期间不响应新的写入 | 写入前检查 `animationLock`；若锁占用 → 新值入队；动画完成后（默认 200ms 或由 `animationDuration` 指定）→ 释放锁 → 应用队列中的下一个值 | Modal 的 `open`、Toast 的 `visible`、Drawer 的 `expanded` |

**事件总线执行流程**（伪代码）：

```
function writeTargetProp(connection, payload, componentMeta, runtimeState) {
  const targetProp = connection.targetProp
  const behavior = componentMeta.propsSchema.properties[targetProp].runtimeBehavior ?? 'controlled'
  
  switch (behavior) {
    case 'controlled':
      componentRef.setProps({ [targetProp]: transformedValue })
      break
      
    case 'initialOnly':
      if (runtimeState.isFirstRender) {
        componentRef.setProps({ [targetProp]: transformedValue })
      }
      // 否则静默忽略
      break
      
    case 'withAnimation':
      const lockKey = `${connection.targetComponentId}.${targetProp}`
      if (runtimeState.animationLocks[lockKey]) {
        runtimeState.pendingWrites[lockKey].push(transformedValue)
      } else {
        runtimeState.animationLocks[lockKey] = true
        componentRef.setProps({ [targetProp]: transformedValue })
        setTimeout(() => {
          runtimeState.animationLocks[lockKey] = false
          // 应用队列中的下一个值
          const next = runtimeState.pendingWrites[lockKey]?.shift()
          if (next !== undefined) componentRef.setProps({ [targetProp]: next })
        }, componentMeta.propsSchema.properties[targetProp].animationDuration ?? 200)
      }
      break
  }
}
```

**开发者指导**：
1. 开发组件时，必须在 metadata.json 中为每个 prop 声明 `runtimeBehavior`
2. 默认值（如果未声明）为 `"controlled"` —— 这意味着组件必须接受外部写入
3. 对于 `withAnimation` 的 prop，组件代码中需要实现动画过渡逻辑（如 CSS transition + `onTransitionEnd`）
4. 对于 `initialOnly` 的 prop，组件内部需要使用 `useState` 自行管理状态

**对已有模块的影响**：
- `F2.3.1` metadata.json：propsSchema 每个 property 增加 `runtimeBehavior` 字段
- `F3.3.3` 事件总线：写入 props 前读取 `runtimeBehavior` 并执行对应逻辑
- `F4.1.1` 交互模式自动识别：增加检测规则识别 prop 的推荐 `runtimeBehavior`（如 Modal 的 `open` prop 自动推荐 `withAnimation`）
- `US-E4-02` 事件总线实现：需要增加 `runtimeBehavior` 处理逻辑（约额外 2 SP）

---

### F4: 组件开发工具（Developer Toolkit）

#### F4.1 概述

面向专业开发者的组件开发环境。与市面上组件开发工具（Bit、Storybook）核心区别在于：本平台的组件输出是直接面向低代码画布的，产物中包含机器可读的元数据。

**完整开发者工作流**：

```
开发者注册 → 创建组件项目 → 本地开发 & 预览
    ↓
编写组件代码（含交互逻辑：节流、确认、动画等）
    ↓
上传到平台（组件源码 + 产物 + preview.png）
    ↓
平台自动静态分析
    ├─ 安全扫描（ESLint + npm audit + 网络/ DOM/存储检查）
    └─ 交互模式识别（12 条规则 → 自动标注 section: 'interactive' → 详见 F4.1.1）
    ↓
系统自动生成 metadata.json 草稿（propsSchema + events + section 标注）
    ↓
开发者审核 metadata → 修正/补充 → 确认
    ↓
┌─ 扫描不通过 → 拒绝上架，列出具体问题和修复建议
│
└─ 扫描通过 → T1 基础审核状态 → 可选提交人工审计
       ↓
   人工审计通过 → T2 已审计（获得绿色盾牌）
       ↓
   发布到市场 → Builder 可搜索、安装、使用
       ↓
   Builder 在属性面板中看到：
     · 基础属性（开发者定义的视觉/结构参数）
     · ⚡ 交互参数（系统自动识别 + 开发者确认的可微调参数）
       ↓
   开发者持续跟踪：安装量、评分、收益、版本更新
```

**开发者角色与权限**：

| 操作 | 新注册开发者 | T1 审核通过 | T2 白名单开发者 |
|------|-----------|-----------|--------------|
| 创建组件 | ✅ | ✅ | ✅ |
| 上传未审核组件 | ✅ (T0) | ✅ (至少T1) | ✅ (至少T1) |
| 更新已有组件 | ✅ | ✅ | ✅ |
| 定价组件 | ✅ | ✅ | ✅ |
| 免人工审计上架 | ❌ | ❌ | ✅ |
| 查看收益仪表盘 | ✅ | ✅ | ✅ |
| 提现收益 | ✅ (≥¥100) | ✅ (≥¥100) | ✅ (≥¥100) |

#### F4.1.1 交互模式自动识别引擎

> **核心能力**：开发者上传组件源码后，系统自动扫描代码中的交互模式，识别哪些参数应该是搭建者可微调的"交互参数"，并自动在 metadata.json 中标注 `section: 'interactive'`。开发者无需手写元数据分类，系统帮你做。

**设计目标**：

将"开发者定义交互 → 暴露可调参数"这个 Layer 1 工作流中的**参数分类**步骤自动化。传统低代码平台要求开发者手动在 metadata 中标注每个属性的分组和用途。本平台通过对源码做静态分析，自动推断哪些属性是交互参数。

**分析流水线**：

```
开发者上传组件源码（TSX + 类型声明）
    │
    ├─ 1. Props 提取
    │     ├─ 解析 interface/type 声明 → 提取所有 props 名称和类型
    │     └─ 通过 JSDoc 注释提取中文标签
    │
    ├─ 2. 交互模式检测
    │     ├─ 扫描组件函数体（事件处理函数、useEffect、useRef）→ 匹配 12 种交互模式
    │     └─ 输出：每条交互模式的 prop 名称 + 推荐 section 标注
    │
    ├─ 3. Metadata 自动生成
    │     ├─ 基础属性 (section: 'basic')：没有匹配到交互模式的 props
    │     ├─ 交互参数 (section: 'interactive')：匹配到交互模式的 props
    │     └─ 自动填充推荐值：default 值从源码提取，label 从 JSDoc 提取
    │
    └─ 4. 开发者审核
          └─ 开发者确认/修正自动标注结果 → 补充手动描述 → 提交发布
```

**12 种交互模式检测规则**：

| # | 代码特征 | 检测方式 | 自动标注 | 自动生成的交互参数 |
|---|---------|---------|---------|-------------------|
| 1 | `setTimeout(() => {...}, ms)` 在事件处理函数中 | AST 匹配 `CallExpression(callee='setTimeout')` 嵌套在事件函数内 | `section: 'interactive'` | `throttle: number`，默认值从 setTimeout 第二个参数提取 |
| 2 | `debounce(fn, ms)` / `throttle(fn, ms)` 调用 | AST 匹配 callee 名称含 `debounce`/`throttle` | `section: 'interactive'` | `debounceDelay: number`，默认值从 ms 参数提取 |
| 3 | `window.confirm(...)` / `confirm(...)` | AST 匹配 `CallExpression(callee='confirm')` | `section: 'interactive'` | `confirmText: string`，默认值从 confirm 的第一个字符串参数提取 |
| 4 | `useState(false)` + 条件 JSX 渲染 loading 态 | React hook 名称含 `loading`/`isPending`/`isSubmitting`，且控制条件渲染 | `section: 'interactive'` | `loading: boolean`，默认 `false` |
| 5 | className 含 `animate-*` / `transition-*` / `ripple` | 字符串/模板字符串中匹配 Tailwind 动画类名 | `section: 'interactive'` | `animation: select`，options 从 className 变量中提取动画名列表 |
| 6 | `useState` 管理 visible/open/show 状态 | 状态变量名匹配 `/^(is|has|show|visible|open)/`，且存在 `setXxx` 调用 | `section: 'basic'` | `visible: boolean`（可见性为基础属性，但会上报供开发者确认） |
| 7 | `useEffect` 中有 `setTimeout` 清理（自动消失） | useEffect cleanup 中调用 `clearTimeout` | `section: 'interactive'` | `duration: number`，默认值从 setTimeout 延迟提取 |
| 8 | `useRef` 追踪上一次点击时间（节流） | `useRef(Date.now())` 或 `useRef(0)` 在事件处理中用于时间比较 | `section: 'interactive'` | `throttle: number`，默认 0（不节流） |
| 9 | `disabled` prop 分支控制事件处理 | Props 接口中有 `disabled` prop，且事件处理函数中检查此 prop | `section: 'basic'` | `disabled: boolean`（状态属性为基础属性） |
| 10 | `onChange` 回调在输入框中 | 组件 render 中有 `<input>`，且 onChange 调用外部传入的 `onXxx` | 标注为事件源 | `onChange` 事件声明（含 payload 字段类型推断） |
| 11 | `useCallback` 包裹的事件处理函数 | 函数被 `useCallback(fn, [deps])` 包裹 | 标注该函数为事件处理器 | 事件声明 + deps 列表中的 prop 标注为交互依赖 |
| 12 | `useMemo` / `useEffect` 依赖列表含 props | deps 数组中包含组件 props | 依赖的 prop 标注为"触发重计算" | `section: 'interactive'`（值变化触发副作用/重计算） |

**检测示例 — Button 组件**：

```
输入源码：
  const Button = ({ label, variant, disabled, onClick }) => {
    const lastClick = useRef(0)
    const handleClick = () => {
      if (Date.now() - lastClick.current < 300) return   // ← 规则 8：节流模式
      lastClick.current = Date.now()
      if (!window.confirm('确定要删除吗？')) return        // ← 规则 3：confirm 模式
      onClick?.()
    }
    return <button onClick={handleClick} disabled={disabled}>...</button>
  }

分析结果：
  label         → section: 'basic'     (无匹配模式)
  variant       → section: 'basic'     (无匹配模式)
  disabled      → section: 'basic'     (规则 9：disabled 模式)
  throttle      → section: 'interactive', default: 300  (规则 8：useRef 节流)
  confirmText   → section: 'interactive', default: '确定要删除吗？' (规则 3：confirm)
```

**检测示例 — Toast 组件**：

```
输入源码：
  const Toast = ({ message, visible, duration = 3000 }) => {
    useEffect(() => {
      const timer = setTimeout(() => setShow(false), duration)  // ← 规则 7：自动消失
      return () => clearTimeout(timer)
    }, [visible, duration])
    ...
  }

分析结果：
  message       → section: 'basic'
  visible       → section: 'basic'     (规则 6：visible/open 模式)
  duration      → section: 'interactive', default: 3000 (规则 7：自动消失)
```

**置信度与开发者审核**：

系统对每条标注输出置信度（0~1）：

| 置信度 | 含义 | UI 表现 |
|--------|------|---------|
| ≥ 0.9 | 高置信，几乎确定 | 绿色标记，开发者通常无需修改 |
| 0.7~0.9 | 中置信，建议确认 | 黄色标记，开发者应确认 |
| < 0.7 | 低置信，开发者必须确认 | 红色标记，系统可能误判 |

置信度计算因子：模式匹配的精确度（AST 精确匹配 vs 正则近似）× 上下文一致性（该 prop 是否在多个检测规则中一致出现）。

**开发者审核 UI**：

```
┌────────────────────────────────────────────────┐
│  🔍 系统已自动分析你的组件                        │
│                                                │
│  发现 3 个基础属性，2 个交互参数，1 个事件        │
│                                                │
│  ┌─ 基础属性 ──────────────────────────┐        │
│  │  label       string   标签文字   ✅  │        │
│  │  variant     select   样式       ✅  │        │
│  │  disabled    boolean  禁用       ✅  │        │
│  └────────────────────────────────────┘        │
│                                                │
│  ┌─ ⚡ 交互参数 ──────────────────────┐        │
│  │  throttle    number   节流间隔   ✅  🟢 0.95│
│  │  confirmText string   确认文案    ⚠️  🟡 0.82│
│  └────────────────────────────────────┘        │
│                                                │
│  [✏️ 手动调整]  [✅ 确认全部，生成 metadata]     │
└────────────────────────────────────────────────┘
```

**MVP 实现策略**：

完整的 TypeScript Compiler API 太重（需要 Node.js 环境编译 TS 源码），且在前端浏览器中不可用。平台采用**双轨策略**：

| 阶段 | 实现方式 | 准确率 | 适用场景 |
|------|---------|--------|---------|
| **V1 MVP（浏览器端）** | 正则 + 启发式规则（12 条规则用正则匹配实现） | 约 65-75% | 组件上传时的即时反馈 |
| **V1.1（服务端）** | TypeScript Compiler API (ts-morph) → AST 精确分析 | 约 85-95% | 组件审核前的深度分析 |
| **V2.0（AI 辅助）** | LLM 分析源码 + 自动生成 metadata 描述 | 约 90%+ | 自动生成中文描述和使用示例 |

**MVP 正则检测实现要点**（前端轻量方案）：

```
规则 1 (setTimeout 节流)：
  /setTimeout\s*\(\s*[^,]+,\s*(\d+)\s*\)/g → 提取毫秒数 → throttle

规则 3 (confirm)：
  /(?:window\.)?confirm\s*\(\s*['"]([^'"]+)['"]\s*\)/ → 提取文案 → confirmText

规则 7 (自动消失)：
  /useEffect\s*\([^)]*setTimeout\s*\([^,]+,\s*(\d+)\s*\)/ → 提取毫秒数 → duration

规则 5 (动画)：
  /className[^=]*=[^}]*animate-(\w+)/ → 提取动画名 → animation
```

**参考资料**：
- [ts-morph](https://ts-morph.com/) — TypeScript Compiler API 的友好封装（V1.1 使用）
- [react-docgen](https://github.com/reactjs/react-docgen) — React 组件 props 提取
- [AST Explorer](https://astexplorer.net/) — 在线 AST 分析工具，用于开发检测规则
- [esprima](https://esprima.org/) — 轻量 JS 解析器（MVP 备选方案，比正则更准但比 TS API 轻）

#### F4.2 元数据提取与交互标注

**功能描述**：分析组件源码，自动生成 metadata.json 的初始版本。

**实现要点**：
- 使用 TypeScript Compiler API（`ts.createProgram` + `ts.getSourceFile`）解析组件源码
- 提取内容：
  - **props 声明**：从组件函数的参数类型声明中提取（支持 interface / type / JSDoc）
  - **事件声明**：通过约定的 `export const events = [...]` 或命名规范（`on*` 前缀的 props 被视为事件）
  - **组件名称**：从函数名或 default export 中提取
- **自动化率**：约60-70%。剩余部分（中文标签、默认值、取值范围）需要开发者手动补充
- IDE中通过 **Code Lens**（代码透镜）在 props 声明上方显示"补充元数据"入口，方便开发者快速跳转到 metadata 编辑面板

**参考资料**：
- [TypeScript Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API)
- [react-docgen](https://github.com/reactjs/react-docgen) — 用于提取 React 组件 props 的成熟库

#### F4.3 元数据编辑面板

**功能描述**：开发者以表单方式补充和修正 metadata.json，不需要手写 JSON。

**实现要素**：
- 在IDE中右侧面板展示 metadata 的可视化编辑器
- 自动生成的部分以灰色显示，开发者可以覆盖
- 必填字段：displayName（中文名称）、description（描述）、category（分类）
- 每个 prop 可编辑：label（中文标签）、description（说明）、default（默认值）
- 每个 event 可编辑：description（说明）、payload 字段声明
- 校验：所有字段符合 JSON Schema 格式

#### F4.4 组件预览与调试

**功能描述**：开发者在组件开发过程中实时预览组件在低代码画布中的表现。

**实现要点**：
- IDE 内置一个缩小版画布（iframe），加载当前开发中的组件
- 自动生成的 mock props 数据供组件渲染
- 调试模式：可以在预览中触发组件的事件，查看事件 payload 的实时输出
- Props 修改面板和 Builder 侧的属性面板一致，确保开发者和 Builder 看到的配置界面统一

#### F4.5 组件本地测试

**功能描述**：开发者可以在本地运行组件进行完整测试，再上传到平台。

**实现要点**：
- 平台提供一个**CLI工具**（`platform-cli dev`），开发者在自己的机器上运行
- CLI 启动一个本地 Vite 开发服务器，模拟平台的画布环境
- 包含所有平台注入的上下文（eventBus、数据源模拟等）
- 平台提供一组**测试桩组件**（Test Stubs），用于模拟低代码画布中的交互场景
- CLI 命令 `platform-cli test` 运行预定义的测试用例

**MVP简化**：V1 的 CLI 可以是一份**文档 + 配置示例**，开发者手动搭建本地测试环境。CLI 自动化放在 V1.1。

##### F4.5.1 SDK 内置测试框架 🔵 V1.1

> **设计建议**：作为允许第三方上传代码的平台，必须在 SDK 中提供测试工具，帮助开发者验证组件在大批量 props 组合下的正确性。

**测试工具清单**：

| 工具函数 | 用途 | 示例 |
|---------|------|------|
| `renderTest(props[])` | 批量渲染组件并截图对比 | 传入 20 组不同的 props，验证组件均正常渲染不崩溃 |
| `eventTest(eventName, mockPayload)` | 触发事件并验证 payload 结构 | 验证 `onSubmit` 的 payload 包含 `{ values }` |
| `metadataValidate()` | 自动比对组件源码与 metadata 声明的一致性 | 检查 propsSchema 中声明的 prop 是否都在组件代码中使用 |

**组件沙盒测试环境**：
- 开发者上传前，可在平台的 Web 容器中以真实的画布运行时环境测试组件
- 验证样式隔离（CSS 不泄漏到编辑器）、事件通信（eventBus 正常收发）
- 沙盒环境模拟真实的画布状态（有 2-3 个相邻组件，测试连线交互）

**导出项目 CI 兼容性测试（V1.1+）**：
- 平台提供 GitHub Action 配置示例（`.github/workflows/component-ci.yml`）
- 在导出项目中运行 `npm run build` 验证构建成功
- 可选：运行 `npm test` 验证组件逻辑

**MVP 范围**：❌ V1.1。MVP 中 6 个预置组件由平台团队手动测试，不涉及第三方组件。

#### F4.6 组件上传与发布流程

**功能描述**：开发者将完成开发的组件上传到平台，经过安全扫描和（可选）人工审计后发布到市场。

**上传方式**：

1. **Web 上传**（V1 MVP）：在开发者中心的组件管理页面，上传组件文件包（`.zip`）
2. **CLI 上传**（V1.1）：`platform-cli publish` 一键上传

**上传包结构**（打包为 `.zip`）：

```
my-component-v1.0.0.zip
├── dist/
│   ├── index.js          # ESM 入口
│   ├── index.d.ts        # TypeScript 类型声明
│   └── style.css         # 组件样式（可选）
├── metadata.json         # 组件元数据声明
├── preview.png           # 市场展示缩略图（必填，800×600）
├── demo.json             # Demo props 示例（必填）
├── CHANGELOG.md          # 更新日志（可选）
└── demo/                 # 可选：完整 Demo 页面文件
    ├── index.html
    ├── demo.tsx
    └── demo.css
```

**上传后处理流程**：

1. **文件校验**：检查包结构完整性（metadata.json 存在且格式合法、preview.png 存在且尺寸符合）
2. **静态安全扫描**（自动化，约 30s）：
   - ESLint 安全规则集：`no-eval` / `no-implied-eval` / `no-new-func`
   - 依赖检查：npm audit 是否有已知漏洞
   - 网络访问检查：源码中是否包含 `fetch` / `XMLHttpRequest` / `axios` / `WebSocket` 调用
   - DOM 操作检查：是否包含 `document.write` / `innerHTML` / `insertAdjacentHTML` / `dangerouslySetInnerHTML`
   - 存储访问检查：`localStorage` / `sessionStorage` / `indexedDB` / `document.cookie` 调用
3. **版本号冲突检查**：如果该 `componentId` 已有相同版本号 → 拒绝（要求修改版本号）
4. **Props兼容性检查**（仅更新时）：新版本的 propsSchema 相比旧版本是否有破坏性变更 → 如有，强制要求 MAJOR 版本升级
5. **产物大小检查**：组件产物 > 500KB（不含依赖）→ 警告但仍允许上传

**安全扫描结果处理**：
- 全部通过 → 组件状态为 T1（基础审核），可发布到市场
- 存在中低风险项（如访问 localStorage）→ 标记为 T1，但在市场中显示"含低风险行为"标签
- 存在高风险项（如 eval、fetch 到未知域名）→ 拒绝上架，向开发者列出具体问题
- 白名单开发者（T2+）的组件自动通过基础审核

**人工审计流程**（可选，升级至 T2 必须）：
- 开发者在组件管理页点击"申请人工审计"
- 平台审核人员审查：组件源码 + 依赖树 + 数据流 + 网络请求目标 + 存储访问
- 审计周期：3-5 个工作日
- 通过 → 升级为 T2（绿色盾牌 + "已审计"徽章）
- 不通过 → 列出具体问题，开发者修复后可重新申请

#### F4.7 组件分析与使用统计

**功能描述**：为开发者提供组件的使用数据，帮助优化组件和决策版本迭代方向。

**统计指标**：

| 指标 | 说明 | 更新频率 |
|------|------|---------|
| 安装量（总计） | 累计安装次数 | 实时 |
| 活跃安装量 | 过去30天内在应用中被使用的安装 | 每日 |
| 卸载量 | 过去30天内卸载次数 | 每日 |
| 卸载率 | 卸载量 / 总安装量 | 每日 |
| 页面浏览量 | 组件详情页 PV | 实时 |
| 安装转化率 | 安装量 / 详情页 PV | 每日 |
| 评分分布 | 1-5 星各有多少 | 实时 |
| 平均评分 | 加权平均 | 每日 |
| 评论数 | 总评论数 | 实时 |
| Props 使用分布 | 每个 prop 被 Builder 修改的频率（需要匿名遥测） | 每周（V1.1） |

**开发者操作**：
- 在"组件管理 → 分析"页查看仪表盘
- 按时间范围筛选（7天/30天/90天/全部）
- 卸载率异常升高时，平台推送通知（"你的组件 xxx 近期卸载率上升了 15%，查看原因"）

#### F4.8 开发者收益仪表盘

**功能描述**：开发者查看所有付费组件的销售数据和收益情况。

**仪表盘内容**：
- 收入总览：本月收入 / 上月收入 / 累计收入 / 待提现金额
- 收入趋势图（按日/周/月聚合）
- 每组件收入明细：
  - 累计销售份数
  - 累计收入（扣除平台佣金前）
  - 平台佣金（默认 20%）
  - 净收入
  - 退款数 / 退款金额
- 交易记录列表（分页）：购买时间 / Builder 名称 / 组件 / 金额 / 佣金 / 净收入
- 提现操作：
  - 最低提现金额：¥100
  - 提现周期：T+7（Stripe 标准结算）
  - 提现记录：历史提现金额 / 时间 / 状态

**MVP 范围**：
- ✅ 收入总览 + 交易记录列表（基础版本）
- ❌ 收入趋势图 → V1.1
- ❌ Props 使用分布遥测 → V1.1（需要前端匿名遥测基础设施）

---

### F5: 应用管理与部署

#### F5.1 概述

Builder 创建的应用从草稿 → 预览 → 发布的全生命周期管理。

**MVP 范围限定：多页面应用**：
- V1 MVP 支持多页面应用。每个应用可创建多个页面（Page），每页有独立的组件树和连接配置
- 页面间通过 PageSwitcher 标签栏切换，活跃页面组件正常编辑，非活跃页面组件以 25% 透明度半透明显示且位置锁定
- 跨页面连接：页面 1 的组件事件可连接到页面 2 的组件属性（如按钮点击 → 切换到页面 2 + 传递数据）
- V1.1 增强：页面间导航组件（TabBar、NavLink）、路由系统、页面间数据持久化

#### F5.2 功能细节

##### F5.1.1 应用加载时的完整性校验 🔴 MVP

> **核心设计决策**：当 Builder 打开一个已保存的应用时，平台必须校验其依赖的所有组件是否仍然可用。这是平台从 MVP 走向真实用户的第一道防线。

**功能描述**：
应用打开时，后端逐一校验其 `dependencies.json` 中每个组件的可用性，返回三类状态的组件清单。

**校验流程**：
1. Builder 打开应用 → 前端请求 `GET /api/apps/{appId}/integrity-check`
2. 后端遍历 `dependencies.json` 中每个依赖项，检查：
   - `componentId + version` 是否在组件注册表中存在
   - 该版本是否被标记为 `safetyStatus: "dangerous"`（安全熔断）
   - 该组件是否被开发者删除/下架
   - 是否有更新的 PATCH 或 MINOR 版本可用
3. 返回三类状态的组件清单：

| 状态 | 含义 | UI 表现 |
|------|------|---------|
| ✅ 正常 | 组件可用 | 正常渲染 |
| ⚠️ 可升级 | 有新 PATCH/MINOR 版本 | 组件正常渲染，属性面板顶部显示"有新版本 vX.Y.Z 可用"提示 + [升级] 按钮 |
| 🔴 不可用 | 已下架 / 版本被删除 / 安全强制下架 | 画布中渲染为"组件不可用"占位符 |

**🔴 组件的占位符 UI**：
```
┌──────────────────────────────────┐
│  ⚠️ 组件不可用                    │
│  名称: 产品列表 (v1.2.0)          │
│  原因: 该版本已被开发者下架        │
│  推荐替代: 数据表格 (v2.0.0)      │
│                                  │
│  [替换组件] [移除此组件] [了解更多] │
└──────────────────────────────────┘
```

- 占位符尺寸 = 原组件在画布中的尺寸（保留布局不塌陷）
- 如果开发者设置了 `deprecated.alternative`，自动展示推荐替代组件
- 应用仍可打开（不阻塞），但顶部显示黄色横幅："⚠️ 应用中有 N 个组件不可用，可能影响功能"

**后端接口**：
```
GET /api/apps/{appId}/integrity-check
Response:
{
  "components": [
    { "componentId": "cmp-a", "version": "1.0.0", "status": "ok" },
    { "componentId": "cmp-b", "version": "1.0.0", "status": "upgrade_available", "latestVersion": "1.2.0" },
    { "componentId": "cmp-c", "version": "2.0.0", "status": "unavailable", "reason": "deprecated", "alternative": "cmp-d" }
  ],
  "hasIssues": true,
  "unavailableCount": 1
}
```

**MVP 实现范围**：
- ✅ 完整性校验 API
- ✅ 画布中"组件不可用"占位符渲染
- ✅ 顶部黄色横幅提示
- ❌ "替换组件"操作入口 → V1.1（依赖组件市场完整的替换流程）
- ❌ 自动推荐替代组件 → V1.1（依赖 `deprecated.alternative` 元数据）

**对 User Stories 的影响**：
- 新增 US-E5-08：应用加载完整性校验（3 SP, 🔴 P0）

---

##### F5.2.1 应用生命周期

| 状态 | 含义 | 访问方式 |
|------|------|---------|
| 草稿 | 正在编辑中，未发布 | 仅创建者可访问 |
| 已发布 | 已部署到生产环境 | 通过公开URL或组织内访问 |
| 已下线 | 从生产环境移除 | 无法访问，可重新发布 |
| 已归档 | 不再使用 | 数据保留但不可恢复为发布状态 |

##### F5.2.2 序列化与存储

**功能描述**：保存应用时，将画布状态（组件树 + 连接配置）序列化为 JSON 存储。

**实现要点**：
- 序列化内容仅包含**应用定义层 (AppDefinition)**（详见 F1.3.1.2 三层数据模型分离）：
  - 画布 JSON 树（组件引用 + props 默认值）
  - 组件间连接配置
  - 应用依赖清单（`dependencies.json`）
  - 全局设置（主题、布局参数）
- 明确**不序列化**的内容：
  - 编辑器状态（选中态、缩放比例、撤销栈、面板折叠状态）→ 存储在浏览器 localStorage
  - 运行时状态（用户交互产生的临时 UI 状态，如 Modal 开/关、Input 输入值）→ 仅存在于运行时内存
- 存储位置：PostgreSQL 的 JSONB 字段（或 MongoDB）
- 每次编辑操作后自动保存（Debounce 3秒），并增加**草稿快照**（每30分钟自动 + 手动触发，最多 20 个，存储在 `draft_snapshots` 表）
- 草稿快照与发布快照独立管理：草稿快照用于"回到昨天的编辑状态"，发布快照用于"回滚已发布的线上版本"
- 恢复草稿快照会产生一个撤销步，Builder 可 Ctrl+Z 回到恢复前状态
- 详细交互见《画布交互设计说明书》§10.4

**前端 ↔ 后端持久化架构（V3.1）**：

前端采用**双层存储**策略：

| 层级 | 存储 | 触发 | 用途 |
|------|------|------|------|
| 本地层 | localStorage | 每次编辑 3s debounce | 离线可用，即时恢复 |
| 云端层 | 后端 API (PUT /api/apps/:id) | 登录后 + 每次编辑 3s debounce | 跨设备同步，数据安全 |

**持久化流程**：
```
Builder 编辑 → 3s debounce
  ├─ localStorage.set(AppDefinition)    ← 始终执行
  └─ 已登录? → PUT /api/apps/:id        ← 并发执行
       └─ 失败? → 静默回退，下次重试
```

**登录同步流程**：
```
Builder 登录
  ├─ GET /api/apps → 检查历史应用
  │   ├─ 有历史 → 加载最新应用 ID（不覆盖本地数据）
  │   └─ 无历史 → POST /api/apps 创建新应用 → 同步当前状态
  └─ 后续编辑 → 自动双写
```

**离线处理**：
- 未登录或后端不可用时，仅使用 localStorage
- 后端同步失败时静默回退，不阻塞编辑
- 下次成功同步时覆盖后端版本

##### F5.2.3 应用发布

**功能描述**：将应用从编辑状态部署为可访问的 Web 应用。

**实现要点**：
- 发布流程：
  1. 构建应用 JSON → 生成一个包含所有必要 HTML/CSS/JS 的**静态包**
  2. 静态包的入口是一个 HTML 文件，加载应用 JSON + 运行时框架 + 所有依赖组件的 ESM bundle
  3. 将静态包上传到 CDN
  4. 生成访问 URL：`https://{workspace}.platform.com/app/{appId}`
- 运行时框架（约 50KB gzipped）包含：
  - React + ReactDOM
  - 事件总线实现
  - 数据源请求层
  - 连接执行引擎
  - 如果是受限环境，需要构建时生成独立bundle，无需运行时从网络额外加载组件（但需要平台侧构建支持）

**MVP阶段简化**：
- V1 只支持**平台内托管**（不提供独立部署）
- 静态包直接托管在平台的 CDN 上
- 每个已发布的应用对应一个永久 URL
- 不提供自定义域名（放在 V2）

##### F5.2.4 已发布应用的访问控制

**功能描述**：Builder 可控制已发布应用的访问权限。

| 访问级别 | 说明 | 适用场景 |
|---------|------|---------|
| 公开 | 任何知道 URL 的人都可以访问 | 公开工具页面 |
| 组织内 | 仅同一 Workspace 的成员可访问 | 内部业务工具 |
| 密码保护 | 访问时需要输入密码（Builder 设置） | 半公开的工具 |
| 仅创建者 | 只有创建者可访问 | 个人工具 / 开发中验证 |

**MVP 范围**：V1 仅支持"公开"和"仅创建者"两种模式。"组织内"和"密码保护"放在 V1.1（依赖组织管理功能）。

##### F5.2.5 应用复制与模板

**功能描述**：Builder 可复制已有应用（包括所有配置、连接、组件树），在新应用中继续编辑。

**实现要点**：
- 复制操作在应用列表触发（每个应用卡片上的"..."菜单 → 复制）
- 复制品自动命名为"原应用名 (副本)"
- 复制内容：画布 JSON 树、连接配置、依赖清单、全局设置
- **不复制**：已发布状态、发布 URL（复制品处于草稿状态）
- V1.1 探索：将应用保存为模板，供同一 Workspace 成员复用

**MVP 范围**：应用模板在 MVP 中提供 3 个预置模板，V1.1 支持用户自定义模板。

##### F5.2.5.1 应用模板系统 🔴 MVP

**功能描述**：预置应用模板帮助 Builder 快速启动。新建应用时可选"空白应用"或从模板创建。

**MVP 预置模板（3 个）**：

| 模板 | 预置组件 | 预置连接 | 适用场景 |
|------|---------|---------|---------|
| 空白应用 | 无（6 个内置组件自动可用，面板显示全部） | 无 | 自由搭建，从零开始 |
| 登录表单 | Form + Input(label="用户名") + Input(label="密码", type="password") + Button(label="登录") | 按钮.onClick → 表单.onSubmit | 登录页 |
| 数据列表 | List + Card + Button(label="刷新") | 按钮.onClick → 列表.onMount | 数据展示页 |
| 反馈收集 | Form + Input(label="标题") + Input(label="内容", format="textarea") + Button(label="提交") + Modal(title="提交成功") | 表单.onSubmit → 弹窗.open = true | 反馈/问卷 |

**实现要点**：
- 模板存储为 AppDefinition JSON 预设
- 新建应用时弹出模板选择器（卡片式，显示截图+名称+说明）
- 选中模板 → 自动创建应用并加载预置组件和连接
- 模板应用处于草稿状态，Builder 可自由修改

**MVP 范围**：✅ 3 个预置模板。❌ 用户自定义模板 → V1.1。

##### F5.2.6 已发布应用的数据持久化

**功能描述**：定义已发布应用中用户输入数据的存储策略。

**背景**：已发布的应用中可能包含表单、输入框等交互组件。用户在应用中的输入（如提交订单、填写反馈）需要被存储和后续访问。但平台不提供自定义后端逻辑，因此数据持久化通过**预置连接器**实现。

**数据出口选项**：

| 方案 | 说明 | Builder 配置 | MVP |
|------|------|-------------|-----|
| **Webhook 转发** | 表单提交数据以 HTTP POST 转发到 Builder 指定的 URL | 在应用设置中配置 Webhook URL + 鉴权头 | ✅ |
| **平台内置存储** | 数据存储在平台的 `app_submissions` 表中 | 无需配置，默认开启 | ✅ |
| **Google Sheets** | 表单数据追加到指定 Google Sheet | 配置 Sheet URL + OAuth 授权 | ❌ V1.1 |
| **Airtable / Notion** | 数据写入外部数据库 | 配置 API Key + Base/Table ID | ❌ V1.1 |
| **自定义 API 连接器** | Builder 配置任意 REST/GraphQL 端点 | 配置 URL / Method / Headers / Body 模板 | ❌ V1.1 |

**平台内置存储**：
- 每个已发布应用自动附带一个数据接收端点
- 表单提交数据存储到 `app_submissions` 表，JSONB 格式，保留 90 天
- Builder 在应用管理后台可查看、搜索、导出（CSV/JSON）提交数据
- 免费版限制：每个应用最多保留 1000 条提交记录

**Webhook 转发可靠性**：
- 首次转发失败 → 重试 3 次（指数退避：1min / 5min / 15min）
- 3 次重试全部失败 → 数据保留在平台内置存储中，标记"转发失败"
- Builder 在应用后台看到转发失败记录，可手动重发

**MVP 范围**：平台内置存储 + Webhook 转发。外部连接器放在 V1.1。

##### F5.2.7 已发布应用版本回滚

**功能描述**：每次发布应用时，系统保存发布快照。Builder 可将已发布应用回滚到任意历史版本。

**实现要点**：
- 每次点击"发布"时，系统自动创建发布快照（含完整的画布 JSON、连接配置、依赖清单）
- 快照列表：展示版本号、发布时间、发布人、快照说明（可选）
- 回滚操作：选择目标快照 → 预览该快照的渲染效果 → 确认回滚 → CDN 上的静态包替换为目标版本的产物
- 当前版本不在快照列表中消失（回滚不是删除，而是将旧快照提升为当前版本）
- 最多保留 50 个发布快照（超过则删除最旧的）

**MVP 范围**：V1 每次发布自动创建快照，支持从快照列表中选择并回滚。快照说明字段为可选。

##### F5.2.8 应用导入/导出

**功能描述**：Builder 可导出应用为 JSON 文件，在另一个 Workspace 或账户中导入。

**导出内容**：
- 画布 JSON 树（组件引用 + props + 连接配置）
- 依赖清单（`dependencies.json`）
- 全局设置（布局模式、主题变量）
- 应用状态变量定义（V1.1）
- **不导出**：发布快照、提交数据、访问统计

**导入行为**：
- 导入后创建新应用（草稿状态），不覆盖已有应用
- 若导入的 JSON 引用了当前 Workspace 未安装的组件 → 提示"缺少 X 个组件"，阻止导入或允许导入但缺失组件显示为占位符
- 导入时进行 JSON Schema 校验，格式非法则拒绝

**MVP 范围**：V1 支持导出/导入 JSON 文件。跨 Workspace 导入需要组件已安装在该 Workspace 中。

---

##### F2.3.10 组件引用计数与删除保护 🔵 V1.1

> **设计建议**：当组件被广泛使用后，开发者或管理员不能随意删除/下架组件。需要引用计数机制保护已安装应用。

**实现要点**：
1. **引用计数统计**：每次 Builder 安装组件到应用时，`component_installs` 表计数 +1；卸载时计数 -1（软删除，保留记录）
2. **下架保护**：管理员在后台删除/下架组件前，必须看到"此组件被 X 个应用使用"的明确提示
3. **阈值保护**：超过引用阈值（默认 10 个应用）的下架操作需要二次确认 + 输入组件名称
4. **CDN 产物保留**：组件下架（非安全原因）后，其所有已发布版本的产物至少在 CDN 保留 **12 个月**，确保已安装应用不受影响。安全原因下架的组件，产物保留期由平台管理员设定
5. **下架通知**：组件被下架时，自动通知所有安装了该组件的应用 Builder（站内通知 + 邮件）
6. **替代组件推荐**：开发者在 metadata.json 中可声明 `deprecated.alternative`（推荐替代组件的 componentId），平台在下架通知中展示替代方案

**MVP 预留**：
- `component_installs` 表在 MVP 中创建并记录安装关系
- 引用计数查询接口在 MVP 中可用
- 下架保护逻辑在 V1.1 组件市场上线时启用

---

### F9: 项目导出引擎（Export Engine）

> **这是实现"平台不锁定"承诺的核心模块。导出的项目为标准前端工程，不含平台运行时依赖，可独立部署和二次开发。**

#### F9.1 概述

Builder 搭建完成应用后，一键导出为完整的 Vite + React + TypeScript 前端项目。导出产物为标准工程结构，可直接 `npm install && npm run dev` 启动开发，或 `npm run build` 构建生产包后部署到任意静态托管服务。

#### F9.2 技术选型

| 组件 | 方案 | 理由 |
|------|------|------|
| 代码生成 | 模板引擎（EJS / Handlebars） | 将 JSON 树 + 模板映射为源码文件 |
| 组件代码提取 | 从 CDN 产物反查源码（或开发者开源） | 导出时需要组件实际代码 |
| 依赖管理 | 自动生成 `package.json` | 包含 React、组件依赖等 |
| 构建 | Vite | 与开发环境统一 |
| 打包下载 | **JSZip** + FileSaver | 前端直接生成 ZIP 并触发下载 |

#### F9.3 导出流程

```
Builder 点击「导出项目」
    │
    ├─ 1. 收集导出上下文（仅 AppDefinition 层，详见 F1.3.1.2）
    │     ├─ 画布 JSON 树（组件引用 + props 默认值 + 连接配置）
    │     ├─ 依赖清单（dependencies.json）
    │     ├─ 全局设置（布局模式、主题变量）
    │     └─ 应用状态变量定义（V1.1）
    │     ❌ 不导出：EditorState（选中态/缩放/撤销栈）、RuntimeState（用户交互临时状态）
    │
    ├─ 2. 代码生成
    │     ├─ 生成 App.tsx（主组件：渲染画布 JSON 树）
    │     ├─ 生成 index.tsx（入口文件）
    │     ├─ 生成 package.json（依赖声明）
    │     ├─ 生成 connections.ts（连接配置 → 事件总线初始化代码）
    │     ├─ 生成 componentMap.ts（组件导入映射）
    │     └─ 生成各种配置文件（vite.config.ts, tsconfig.json, tailwind.config.js）
    │
    ├─ 3. 组件代码收集
    │     ├─ MVP：从本地 ComponentRegistry 直接提取组件源码（6 个预置组件源码在仓库中）
    │     ├─ V1.1：遍历依赖清单，从 CDN 下载每个组件的源码（或从平台组件仓库提取）
    │     ├─ 放入 src/components/{componentId}/ 目录
    │     └─ 每个组件保留其 metadata.json（用于文档参考）
    │
    ├─ 4. 打包为 ZIP
    │     ├─ 使用 JSZip 在浏览器中打包
    │     └─ 触发浏览器下载
    │
    └─ 下载完成
```

#### F9.4 生成的代码结构

```
my-app/
├── package.json              # 自动生成，含所有依赖
├── tsconfig.json             # 标准 TS 配置
├── vite.config.ts            # Vite 构建配置
├── tailwind.config.js        # Tailwind CSS 配置
├── postcss.config.js
├── index.html                # 入口 HTML
├── src/
│   ├── main.tsx              # ReactDOM.createRoot 入口
│   ├── App.tsx               # 主应用组件（AppDefinition 的运行时渲染）
│   ├── connections.ts        # 连接配置 → 事件总线订阅初始化
│   ├── eventBus.ts           # 发布-订阅事件总线实现（~3KB，含 runtimeBehavior 处理）
│   ├── componentMeta.ts      # 聚合所有组件的 metadata.json，供 eventBus 查询
│   ├── components/           # 安装的第三方组件
│   │   ├── cmp-product-list/
│   │   │   ├── index.tsx
│   │   │   ├── style.css
│   │   │   └── metadata.json
│   │   └── cmp-checkout-form/
│   │       ├── index.tsx
│   │       └── metadata.json
│   └── styles/
│       └── globals.css       # 全局样式
└── README.md                 # 自动生成的说明文档
```

#### F9.5 代码生成详解

**生成的 App.tsx 核心逻辑**：

```tsx
// 自动生成的 App.tsx（示意）
import React from 'react'
import { EventBusProvider } from './eventBus'
import { componentMap } from './componentMap'
import { initializeConnections } from './connections'

const appDefinition = {
  nodes: [
    { id: 'node-1', componentId: 'cmp-product-list', props: { title: '产品列表' } },
    { id: 'node-2', componentId: 'cmp-checkout-form', props: {} },
  ],
  connections: [
    {
      sourceNodeId: 'node-1',
      sourceEvent: 'onProductSelect',
      targetNodeId: 'node-2',
      targetProp: 'productId',
      transform: { type: 'extractField', params: { field: 'productId' } }
    }
  ]
}

export default function App() {
  return (
    <EventBusProvider connections={appDefinition.connections}>
      <div className="relative" style={{ width: 4000, height: 3000 }}>
        {appDefinition.nodes.map(node => {
          const Component = componentMap[node.componentId]
          const pos = node.position ?? { x: 100, y: 100 }
          return Component ? (
            <div key={node.id} style={{ position: 'absolute', left: pos.x, top: pos.y }}>
              <Component {...node.props} />
            </div>
          ) : null
        })}
      </div>
    </EventBusProvider>
  )
}
```

**生成的 connections.ts 核心逻辑**：

```tsx
// 自动生成的 connections.ts（示意）
import type { EventBus } from './eventBus'

export function initializeConnections(eventBus: EventBus, componentRefs: Map<string, any>) {
  // 连接 1: 产品列表.onProductSelect → 下单表单.productId
  eventBus.subscribe('node-1', 'onProductSelect', (payload) => {
    const productId = payload?.productId
    componentRefs.get('node-2')?.setProps({ productId })
  })
}
```

**生成原则**：
- 代码可读性优先于最小化体积 → 变量名有意义、结构清晰
- 所有生成的代码均为标准 TypeScript，无 "平台黑盒"
- 导出项目中的 `eventBus.ts` **包含 `runtimeBehavior` 处理逻辑**（`controlled` / `initialOnly` / `withAnimation` 三种模式的完整实现），确保导出项目的连线行为与平台预览一致
- 导出项目自动生成 **`componentMeta.ts`** 文件，聚合所有组件的 metadata.json 内容，提供 `getMeta(componentId)` 查询函数。eventBus 在写入 props 前通过此函数读取 `runtimeBehavior`
- 导出项目包含 `README.md` 说明：
  - 如何启动开发服务器
  - 如何构建生产包
  - 组件目录结构说明
  - 如何替换或移除某个组件
  - connections.ts 的连接逻辑如何修改
  - eventBus.ts 中 runtimeBehavior 的处理方式
  - componentMeta.ts 的作用（为 eventBus 提供组件元数据）

#### F9.6 组件代码的获取

> **核心设计决策**：导出时组件代码的来源取决于组件的许可类型和开发者设置。

| 组件类型 | 导出时的代码来源 | 说明 |
|---------|--------------|------|
| 平台预置组件 | 从平台 CDN 直接提取源码 | 预置组件源码始终可用 |
| 第三方开源组件 | 从组件 CDN 提取（开发者上传时附带源码） | 开发者上传组件时选择"开放源码" |
| 第三方闭源组件 | 导出为**编译后的 ESM bundle**，不包含源码 | 开发者上传时选择"仅编译产物" |
| 付费组件 | Builder 必须已购买才能导出 | 导出包含编译产物 |

**开源 vs 闭源的权衡**：
- 开源组件：导出项目包含完整源码 → Builder 可自由修改
- 闭源组件：导出项目仅包含编译产物 → Builder 不可修改内部逻辑，但可替换为其他组件
- 默认策略：平台上架组件默认开源。开发者可在上传时选择"闭源模式"（编译产物仅包含混淆后的 bundle）

#### F9.7 导出限制与校验

**导出前检查**：
- 画布中所有组件是否可用（未被下架、未被删除）
- 付费组件是否已购买
- 依赖版本冲突检查
- 画布 JSON 结构合法性校验

**无法导出的情况**：
| 情况 | 处理 |
|------|------|
| 组件已被开发者下架 | 提示 Builder "组件 xxx 已下架，请替换后再导出" |
| 付费组件未购买 | 提示 "请先购买组件 xxx" |
| 依赖冲突无法解决 | 列出冲突详情，建议 Builder 手动处理或联系开发者 |
| 画布为空 | 提示 "画布中无组件，请先搭建设计" |

**导出限制（免费版）**：
- 每次导出间隔 ≥ 1 小时
- 单次导出组件上限：10 个
- 超出限制 → 提示升级到付费版

#### F9.8 导出后的使用场景

| 场景 | Builder 操作 | 后续 |
|------|------------|------|
| 自行部署 | `npm run build` → 将 `dist/` 部署到 Vercel / Netlify / Nginx | 完全脱离平台 |
| 二次开发 | 在导出项目基础上添加自定义页面、路由、后端 API 调用 | 开发者接手改造 |
| 团队协作 | 将导出项目推送到 GitHub，团队成员 clone 后协作开发 | Git 工作流 |
| 回归平台 | 在外部修改后，可重新导入平台继续编辑（V1.1 支持导入） | 平台 ↔ 外部双向流动 |

**MVP 范围**：
- ✅ 导出为完整 Vite + React + TS 项目
- ✅ 自动生成 App.tsx / connections.ts / eventBus.ts / componentMap.ts
- ✅ 自动生成 package.json + 配置文件
- ✅ JSZip 打包 + 浏览器下载
- ✅ 平台预置组件源码导出
- ❌ 第三方闭源组件的编译产物提取 → V1.1
- ❌ 外部修改后重新导入平台 → V1.1
- ❌ 导出时自动 npm install + npm run build（在服务端完成构建再下载）→ V1.1（MVP 在浏览器端打包）

---

#### F8.1 组件生命周期事件

> **设计建议**：组件在 metadata.json 中除了声明用户交互事件（onClick、onChange），还应声明生命周期事件，使 AI 能够生成涉及组件生命周期的连接。

**建议的生命周期事件**：

| 事件 | 触发时机 | 用途 |
|------|---------|------|
| `onMount` | 组件首次渲染到画布 | AI 可生成"页面加载时获取数据"连接 |
| `onUnmount` | 组件从 DOM 移除 | 清理资源 |
| `onDataLoaded` | 组件完成数据加载（如 API 数据源返回） | 显示/隐藏加载状态 |
| `onDataError` | 组件数据加载失败 | 显示错误提示 |
| `onPropsChanged` | 组件 props 发生变更 | 追踪属性变化 |

**MVP 范围**：6 个预置组件至少实现 `onMount`（用于页面初始化时的数据加载场景）。其他生命周期事件在 V1.1 随组件市场同步推出。

---

### F6: 用户与组织管理

#### F6.1 概述

用户注册、登录、组织空间、权限管理等基础能力。

#### F6.2 功能细节

**认证方案**：

| 方案 | 适用场景 | MVP |
|------|---------|-----|
| 邮箱 + 密码 | 全球用户基础登录 | ✅ 后端 JWT |
| 邮箱 + 验证码 | 免密码快捷登录 | ⏳ 需 Authing |
| 手机号 + 短信验证码 | 国内用户主流登录 | ⏳ 需 Authing + 短信服务 |
| 微信开放平台 | 微信 OAuth / 扫码 | ⏳ 需 Authing + 微信认证（¥300/年） |
| QQ 互联 | QQ OAuth / 扫码 | ⏳ 需 Authing + QQ 互联 |
| Google / GitHub | 国际社交登录 | ⏳ 需 Authing |

**推荐认证服务：Authing（国产替代 Auth0/Clerk）**

Authing 优势：
- 内置微信/QQ/支付宝/手机号/邮箱等全部国内登录方式
- 预置登录 UI 组件，1 天集成
- 免费 5000 MAU，付费 ¥850/月起
- 国内访问速度快，支持私有部署

**降级策略**：Authing 未配置时，自动降级为后端自有 JWT（邮箱+密码），确保 MVP 立即可用。

**双层 Token 验证**：
```
后端 requireAuth 中间件：
  1. 尝试自有 JWT（HS256）→ 成功返回
  2. 尝试 Authing JWT（RS256）→ 解码 payload 返回
  3. 均失败 → 401
```

**实现要点**：
- 组织空间：每个应用属于一个组织（Workspace），个人用户默认拥有个人空间
- 角色：
  - Owner：完全控制
  - Admin：管理成员、审核组件
  - Developer：开发组件、上传市场
  - Builder：创建和编辑应用
  - Viewer：只读查看应用
- 免费版限制：每个 workspace 最多 3 个应用、10 个组件

**Builder → Developer 升级流程**：

Builder 角色用户通过 IDE 开发组件后，需升级为 Developer 角色才能上传到市场。升级流程：

1. **自助申请**：用户在 IDE 中点击"上传到市场"时，若当前角色非 Developer，弹出升级引导：
   - 弹窗说明开发者权益（上架组件获得收益、版本管理、使用统计）
   - 点击"申请成为开发者" → 提交申请
2. **自动审核**（MVP 简化）：提交申请后系统自动完成以下检查：
   - 用户已登录满 7 天（防滥用）
   - 用户在 IDE 中至少完成过一个组件的编码（有已保存的组件代码）
   - 无安全违规记录
   - 通过 → 角色升级为 Developer（即时生效）
3. **人工审核**（V1.1）：后台管理员审核，1-3 个工作日
4. **升级后权限变更**：
   - IDE 中出现"上传到市场"按钮（之前仅显示"注册到面板"）
   - 可管理已上架的组件版本
   - 可查看收益仪表盘（V1.1）
5. **降级机制**（V1.1）：存在严重违规（恶意组件、版权侵权）可被管理员降级回 Builder
6. **MVP 简化**：MVP 期间所有注册用户默认拥有 Developer 角色（6 个预置组件为平台自研，无第三方上传），升级流程在 V1.1 市场上线时启用

**参考资料**：[Authing](https://authing.cn/) / [Auth0](https://auth0.com/) / [Clerk](https://clerk.com/)

---

### F7: 离线与容错（V1.1 范围）

#### F7.1 离线编辑

**功能描述**：Builder 在网络断开时仍可编辑画布。

**实现要点**：
- 使用 Service Worker 缓存应用数据和已安装的组件 bundle
- IndexedDB 存储画布 JSON 的本地副本
- 网络恢复后自动同步（Conflict-Free Replicated Data Sets 算法或简单的"最后写入者胜出"）
- AI功能在离线时不可用（本地不运行LLM）

#### F7.2 降级策略

| 服务不可用 | 影响范围 | 降级措施 |
|-----------|---------|---------|
| LLM API 不可用 | AI粘合引擎 | 提示"AI服务暂时不可用，请稍后再试"，手动连接功能正常工作 |
| Stripe API 不可用 | 支付流程 | 支付失败，已发布的组件/应用不受影响 |
| CDN 不可用 | 组件加载 | 已缓存的组件正常显示，新组件加载失败，显示占位符 |
| 主数据库不可用 | 全部 | 只读模式，允许编辑但禁止保存，提示用户 |

---

## 5. 非功能性需求

### 5.1 性能指标

| 指标 | 目标 | 测量方式 |
|------|------|---------|
| 画布渲染延迟（10个组件内） | < 200ms 首屏 | Lighthouse / Web Vitals |
| 拖拽操作帧率 | > 50fps | Chrome DevTools Performance |
| AI连接生成延迟 | < 5s（P95） | 后端日志 |
| 组件加载（首次，10个组件） | < 3s | 应用加载时间 |
| 应用序列化保存 | < 1s | 后端API响应时间 |
| 页面总体积（不含组件） | < 300KB gzipped | Webpack Bundle Analyzer |

### 5.2 安全需求

| 需求 | 实现方式 |
|------|---------|
| 第三方组件XSS防护 | iframe + sandbox + CSP（详见F1.3.7） |
| API鉴权 | JWT（短期Token）+ Refresh Token |
| 数据存储加密 | 数据库 TDE + 敏感字段应用层加密 |
| 速率限制 | API Gateway 层（100 req/min per user） |
| CSP策略 | 严格CSP，禁止 `unsafe-inline` / `unsafe-eval` |

### 5.3 无障碍与可用性

| 要求 | 级别 | 说明 |
|------|------|------|
| 键盘导航 | MVP | 所有编辑器功能可通过键盘完成：Tab 切换焦点、Enter/Space 确认、Esc 取消、方向键移动。画布拖拽提供键盘替代方案（方向键微调 ±1px，Shift+方向键 ±10px） |
| 焦点管理 | MVP | 弹窗打开时焦点移入弹窗第一个可交互元素，关闭后焦点回到触发元素；面板折叠/展开后焦点不丢失 |
| 颜色对比度 | MVP | 所有文本与背景的对比度 ≥ 4.5:1（WCAG AA），交互状态（选中/悬停/禁用）不仅有颜色区分，还有图标或文字辅助 |
| 屏幕阅读器 | V1.1 | 关键 UI 元素添加 `aria-label`、`role` 属性；画布组件提供替代文本描述 |
| 色盲友好 | V1.1 | 连接线颜色编码（蓝/橙）同时使用线型区分（实线/虚线）；状态指示同时使用颜色和文字 |

> MVP 阶段聚焦键盘可用性和颜色对比度——这是保证基本可用性的最低要求。完整 WCAG 2.1 AA 合规放在 V1.1。

### 5.4 浏览器兼容性

| 浏览器 | 最低版本 | 说明 |
|--------|---------|------|
| Chrome | 90+ | 主要开发和测试平台 |
| Firefox | 90+ | 完整支持（Shadow DOM / iframe sandbox 兼容） |
| Safari | 15+ | 完整支持（macOS / iOS） |
| Edge | 90+ | Chromium 内核，与 Chrome 行为一致 |

> IE 11 及旧版 Edge（EdgeHTML）不在支持范围内。Shadow DOM、CSS Grid、ESM importmap 等核心依赖特性均要求现代浏览器。

### 5.5 错误监控与日志

| 层级 | 方案 | 说明 |
|------|------|------|
| 前端错误 | 全局 `window.onerror` + `unhandledrejection` → 上报后端 `/api/telemetry/errors` | MVP 阶段记录到服务端日志文件 |
| AI API 调用 | 每次 API 调用记录：耗时、状态码、Prompt 版本、user_id | 存储于 `prompt_feedback` 表（复用已有表结构） |
| 后端日志 | 结构化 JSON 日志（timestamp + level + message + traceId） | MVP 使用 pino 或 winston 输出到 stdout |
| 错误追踪服务 | Sentry（V1.1） | MVP 阶段通过日志文件排查 |

> MVP 阶段不引入第三方错误追踪服务，通过结构化日志满足调试需求。V1.1 集成 Sentry 或类似服务实现生产级错误监控。

### 5.6 数据迁移策略

MVP 阶段 schema 变更频繁（AppDefinition JSONB 内部结构可能随迭代调整）。迁移策略：

- **向前兼容读取**：后端读取 `app_definition_jsonb` 时，对缺失字段使用默认值，不报错
- **惰性迁移**：Builder 下次编辑并保存应用时，自动迁移为最新 schema 版本
- **版本标记**：AppDefinition JSONB 根级包含 `schemaVersion` 字段（整数，初始值 1），用于判断是否需要迁移
- **迁移脚本**：每次 schema 变更提供独立的迁移脚本（`migrations/v{N}.ts`），可按需重放

### 5.6.1 国际化（i18n）范围

- **MVP**：编辑器 UI 仅支持简体中文；AI 生成的 `explanation` 字段为中文
- **metadata.json 预留**：`displayName_i18n`、`description_i18n`、`tags_i18n`、`label_i18n` 字段已在 metadata 规范中定义，但 MVP 阶段不实现多语言切换 UI
- **V1.1**：编辑器 UI i18n 框架（react-intl 或 i18next），至少支持中文/英文；组件市场搜索支持多语言
- **V2.0**：Builder 可配置已发布应用的多语言支持

### 5.7 数据生命周期与隐私

| 数据类型 | 保留期限 | 删除方式 | 说明 |
|---------|---------|---------|------|
| 用户账户 | 永久（直至主动注销） | 用户可随时注销账户 | 注销后 30 天内可恢复，之后永久删除 |
| 应用草稿 | 永久（直至删除） | 用户手动删除或账户注销时级联删除 | 软删除保留 30 天 |
| 已发布应用 | 永久（直至下线/删除） | Builder 下线或删除应用 | 下线后 CDN 静态包同步移除 |
| `app_submissions`（表单提交数据） | **90 天** | 自动过期清理 | Builder 可随时手动导出 |
| `draft_snapshots`（草稿快照） | 最多 20 个/应用 | 超出后自动删除最旧 | 账户注销时全部删除 |
| `publish_snapshots`（发布快照） | 最多 50 个/应用 | 超出后自动删除最旧 | 账户注销时全部删除 |
| `prompt_feedback`（AI 反馈） | 180 天 | 自动过期清理 | 用于 AI Prompt 迭代分析 |
| `ai_usage`（AI 用量） | 按日聚合，保留 365 天 | 自动过期清理 | 用于计费和配额管理 |
| 通知 | 90 天 | 自动过期清理 | 已读通知 30 天后清理 |

**用户数据导出**（V1.1）：
- Builder 可在账户设置中请求导出所有个人数据（JSON 格式）
- 包含：个人资料、所有应用 AppDefinition、已购组件列表
- 不含：AI 使用日志、匿名遥测数据

** Cookie 与追踪**：
- MVP 仅使用必要的认证 Cookie（JWT Token）
- 不使用第三方追踪脚本
- V1.1 可选择性开启匿名使用统计（需用户同意）

### 5.8 测试策略

| 层级 | 范围 | 工具 | 覆盖目标 | MVP |
|------|------|------|---------|-----|
| 单元测试 | 工具函数（transform、eventBus、校验逻辑） | Vitest | ≥ 70% | ✅ |
| 组件测试 | 6 个预置组件渲染 + 事件触发 | Vitest + React Testing Library | 每个组件 ≥ 3 个用例 | ✅ |
| 集成测试 | 关键用户流程（注册→创建→拖拽→连线→预览） | Playwright | 5 条核心流程 | ✅ |
| AI 输出测试 | 用 20 条固定描述验证 AI 连接生成准确性 | 脚本 + 手动验证 | 匹配成功率 > 80% | ✅ (Sprint 0) |
| E2E 测试 | 完整发布流程（编辑→预览→发布→访问 URL） | Playwright | 1 条完整流程 | ✅ |
| 无障碍测试 | 键盘导航、颜色对比度 | axe-core + 手动 | 关键页面 | V1.1 |
| 性能测试 | 画布渲染、拖拽帧率、AI 延迟 | Lighthouse + Chrome DevTools | 见 §5.1 | ✅ |
| 安全测试 | OWASP ZAP 基础扫描、SQL 注入、XSS | ZAP + 手动 | 无高危漏洞 | ✅ |

> MVP 测试聚焦：① 核心流程不阻断（E2E）② 组件渲染正确（组件测试）③ AI 输出可靠（Prompt 基线测试）。完整测试套件随 V1.1 逐步建立。

### 5.9 编辑器设备兼容性

**桌面端**（MVP 主要支持平台）：
- 最小分辨率：1024×768
- 推荐分辨率：1440×900 及以上
- 浏览器：Chrome/Firefox/Safari/Edge 90+

**平板端**（V1.1 优化）：
- iPad（≥ 10.2"）：编辑器可打开，左右面板自动折叠为浮动抽屉，画布支持触摸拖拽
- 小尺寸平板（≤ 9"）：显示提示"建议在桌面端打开编辑器以获得最佳体验"，仍可选择继续使用

**手机端**（V1.1）：
- 仅支持预览已发布应用（非编辑器）
- 编辑器不支持手机端（屏幕过小，无法有效操作）

### 5.10 安全加固

**CSRF 防护**：
- 所有状态变更 API（POST/PUT/DELETE）要求 `X-CSRF-Token` 请求头
- Token 由前端在应用初始化时从 `/api/auth/csrf-token` 获取，存储在内存中（非 Cookie）
- 或使用 `SameSite=Strict` Cookie + `Origin` 头校验双重防护（MVP 推荐方案，更简单）

**会话管理**：
- Access Token 有效期：15 分钟
- Refresh Token 有效期：7 天，每次使用后轮换（Rotation）
- Refresh Token 重复使用检测：若同一 Refresh Token 被使用两次 → 立即作废该用户所有 Refresh Token（防重放攻击）
- **编辑器闲置超时**：连续 2 小时无操作 → 前端显示"会话已过期"遮罩 + 刷新页面重新登录（不自动保存未保存的更改，但 3s auto-save 已确保最多丢失 3s 编辑）

**登录安全**：
- 连续 5 次登录失败 → 账户临时锁定 15 分钟
- 密码要求：最少 8 位，至少含 1 个字母 + 1 个数字
- 注册时邮箱验证（发送验证链接，点击后激活账户）→ MVP 可简化为注册即激活
- 密码重置：发送重置链接到注册邮箱，链接有效期 1 小时

**API 密钥管理**（V1.1）：
- 开发者可生成 Personal Access Token 用于 CLI 工具和 API 调用
- Token 仅在创建时显示一次，后端存储 SHA-256 哈希
- Token 可随时作废

### 5.11 可扩展性与规模化降级

- 组件数量：支持单 workspace 安装 50+ 组件
- 应用数量：单 workspace 支持 100+ 应用
- 并发用户：MVP 阶段目标 100 DAU，架构设计可水平扩展至 10,000 DAU
- 组件包大小限制：每个组件产物 < 500KB（不含依赖）

**画布规模化降级**（详见画布交互设计说明书 §0.7）：

| 画布组件数 | 策略 |
|-----------|------|
| 1-20 | 全部正常渲染 |
| 21-50 | 幽灵组件停止实时更新 |
| 51-100 | 画布虚拟化（仅渲染可视区域 + 500px） |
| 100+ | 提示拆分页面 |

**连接线规模化降级**：

| 连接数 | 策略 |
|--------|------|
| ≤ 30 | 全部 Bezier 曲线 |
| 31-100 | 降级为直线 |
| 100+ | 仅渲染选中组件关联的连接线 |

---

## 6. MVP 范围定义

### 6.1 MVP 目标

在 3 个月内构建一个**功能闭环**的产品，验证"拖拽组件 + AI粘合"的核心假设。

### 6.2 MVP 包含的功能

| 模块 | 包含 | 说明 |
|------|------|------|
| **画布** | ✅ 拖拽添加组件 | 从组件面板拖入画布，自由绝对定位 |
| 画布 | ✅ 属性面板（交互参数微调） | 支持string/number/boolean/select；搭建者通过属性面板微调交互参数（Layer 2） |
| 画布 | ✅ 组件间连接可视化 | SVG Bezier 曲线，蓝色=普通连接，橙色=条件连接 |
| 画布 | ✅ 预览模式 | 编辑态/预览态切换 |
| 画布 | ✅ 撤销/重做 (Ctrl+Z) | 覆盖添加/删除/移动/属性修改/连接，50步栈深度 |
| 画布 | ✅ 三层数据模型分离 | F1.3.1.2：AppDefinition / EditorState / RuntimeState 严格分离 |
| 画布 | ✅ 多页面系统 | F1.3.11：页面标签切换/新建/重命名/删除，幽灵模式（非活跃页半透明锁定），跨页面连接 |
| 画布 | ✅ 设备预设画框 | F1.3.4.1：iOS/Android/小程序/Web 四种设备外框 + 自由画布，框外半透明遮罩 |
| 画布 | ❌ Shadow DOM隔离 | MVP中用 CSS Modules + 命名约定隔离，架构预留 Shadow DOM 注入点 |
| 画布 | ❌ iframe安全隔离 | MVP中所有组件为平台自研，无可信问题 |
| 画布 | ❌ 数据源绑定 | MVP中组件使用静态props |
| 画布 | ❌ 容器子组件拖拽 | V1.1（MVP 中容器组件的子组件通过属性面板静态配置） |
| **组件市场** | ✅ 市场浏览与搜索 | 分类筛选、搜索框、组件卡片列表 |
| 组件市场 | ✅ 组件详情页 | props/events 展示、Demo预览、安装按钮 |
| 组件市场 | ✅ 组件安装到应用 | 一键安装，锁定版本 |
| 组件市场 | ✅ 6个预置组件（平台自研 T3） | Button, Input, Card, List, Modal, Form |
| 组件市场 | ✅ 组件注册表 | 动态加载组件到画布面板 |
| 组件市场 | ✅ 应用加载完整性校验 | 打开应用时校验依赖组件可用性，不可用组件渲染为占位符 |
| 组件市场 | ❌ 第三方开发者上传 | V1.1 — MVP中组件为平台预置 |
| 组件市场 | ❌ 支付/分账 | MVP所有组件免费 |
| 组件市场 | ❌ 评分与评论 | V1.1 |
| 组件市场 | ❌ 版本管理与冲突检测 | MVP中组件版本硬编码 |
| **AI引擎** | ✅ AI生成连接配置（声明式） | 三层模型 Layer 3：自然语言 → 连接配置 |
| AI引擎 | ✅ 静态校验 | 类型检查、循环依赖检测 |
| AI引擎 | ✅ 交互三层模型（核心架构） | Layer 1 开发定义 + Layer 2 搭建微调 + Layer 3 AI编排 |
| AI引擎 | ❌ 沙箱验证 | V1.1 |
| AI引擎 | ❌ Prompt A/B测试 | V1.1 |
| **开发者工具** | ✅ 组件元数据编辑面板 | 补充 propsSchema、events 等 |
| 开发者工具 | ✅ 组件在线代码编辑 | CodeMirror 6（非 Theia IDE） |
| 开发者工具 | ❌ CLI工具 | V1.1 |
| 开发者工具 | ❌ 第三方上传与审核 | V1.1 |
| 开发者工具 | ❌ 收益仪表盘 | V1.1 |
| **项目导出** | ✅ 一键导出为 Vite + React + TS 项目 | 代码生成 + JSZip 打包 + 浏览器下载 |
| 项目导出 | ✅ 自动生成 App.tsx / connections.ts | 标准工程，不含平台运行时依赖 |
| 项目导出 | ❌ 第三方闭源组件导出 | V1.1（MVP 组件均为平台自研，源码可用） |
| 项目导出 | ❌ 外部修改后重新导入 | V1.1 |
| **部署** | ✅ 平台内托管预览 | 预览模式下的应用交互验证 |
| 部署 | ❌ 独立部署/自定义域名 | MVP通过导出项目后自行部署 |
| **离线** | ❌ 全部 | V1.1 |
| **管理** | ✅ 自动保存（AppDefinition → 后端 API） | AppDefinition 保存到 PostgreSQL JSONB；EditorState 存 localStorage |
| 管理 | ✅ 用户注册登录 | MVP 为完整前后端应用，需用户系统 |
| 管理 | ✅ 应用 CRUD（服务端） | 创建/列表/查询/删除应用 |
| 管理 | ❌ 组织管理 | MVP为单人模式，无多成员协作 |

### 6.3 MVP 技术栈精简

| 层 | MVP方案 | 生产方案 |
|----|---------|---------|
| 编辑器 | CodeMirror 6 | Eclipse Theia |
| 拖拽 | dnd-kit | dnd-kit |
| 组件加载 | 本地 ComponentRegistry + 动态 import（支持扩展） | Importmap + CDN |
| 组件市场 | 6个预置组件 + 注册表架构（可新增组件） | 完整市场（搜索/评分/支付/审核） |
| AI | **Anthropic Claude API (Sonnet 4)** + Vite proxy（MVP 单 Provider） | 多Provider自动切换（DeepSeek/GPT-4o 备选）、缓存、Prompt管理 |
| 交互 | 三层模型（Layer 1/2/3 完整实现） | 增加条件分支、多源聚合、调试面板 |
| 序列化 | CanvasContext + localStorage 自动保存 | PostgreSQL JSONB + 版本快照 |
| 部署 | 预览模式 → 一键导出 ZIP（标准 Vite 项目） | CDN托管 + 自定义域名 + 导出 |
| 构建 | 浏览器端 JSZip 打包 | 服务端构建集群 + Docker 镜像

---

## 7. 附录：参考资料与技术索引

### 已确认参考资源

| 用途 | 资源 | 类型 |
|------|------|------|
| 拖拽框架 | [dnd-kit 官方文档](https://docs.dndkit.com/) | 框架文档 |
| 流程图渲染参考 | [React Flow 文档](https://reactflow.dev/) | 框架文档 |
| 样式隔离 | [MDN: Shadow DOM](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM) | MDN |
| 安全隔离 | [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | 安全指南 |
| iframe sandbox | [MDN: iframe sandbox](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/iframe) | MDN |
| 支付分账 | [Stripe Connect Custom Accounts](https://stripe.com/docs/connect/custom-accounts) | API文档 |
| LLM结构化输出 | [Claude API JSON Output Guide](https://docs.anthropic.com/en/docs/build-with-claude/json-output) | API指南 |
| TypeScript元数据提取 | [TypeScript Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API) | GitHub Wiki |
| React props提取参考 | [react-docgen](https://github.com/reactjs/react-docgen) | 开源库 |
| JSON Schema | [JSON Schema 规范](https://json-schema.org/) | 规范文档 |
| 用户认证 | [Auth0](https://auth0.com/) / [Clerk](https://clerk.com/) | 服务文档 |
| ESM运行时加载 | [Import Map 规范](https://github.com/WICG/import-maps) | Web规范 |
| 存量低代码平台参考 | [Retool](https://retool.com/) / [OutSystems](https://www.outsystems.com/) / [Appsmith](https://www.appsmith.com/) | 竞品 |

### 建议团队提前阅读的资料

1. **《低代码平台的技术架构》**（Martin Fowler 博客, 2021）— 讨论了 low-code 平台的内在技术挑战
2. **《Building Low-Code Platforms with React》**（O'Reilly, 2023待确认）— 如果存在则值得参考
3. **《AI for Software Engineering》** 相关论文 — 了解LLM在代码生成任务中的能力边界
4. **Review 现有低代码平台**：Appsmith（开源）、Tooljet（开源）、Retool（商业）、OutSystems（商业）的实际使用体验

---

## 附录 B：核心术语表

> 三份文档合计超过数万字，核心概念散落各处。此术语表统一定义所有核心概念，避免"组件"和"组件实例"混用、"连接"被多处描述但无统一定义等问题。

### 构建单元

| 术语 | English | 定义 |
|------|---------|------|
| **组件 (Component)** | Component | 一个可复用的 UI 单元，由开发者编写并上传到组件市场。包含源码、产物 (ESM bundle)、元数据 (metadata.json) |
| **组件实例 (Component Instance)** | Component Instance | 组件在画布中的一次具体使用。每个实例有独立的 ID (nodeId)、独立的 props 配置、独立的连接关系。同一个组件可以在同一应用中创建多个实例 |
| **预置组件 (Built-in Component)** | Built-in Component | 平台核心团队开发维护的 T3 组件，MVP 阶段共 6 个：Button, Input, Card, List, Modal, Form |
| **组件版本 (Component Version)** | Component Version | 遵循 SemVer 的组件发布版本。格式：MAJOR.MINOR.PATCH |
| **容器组件 (Container Component)** | Container Component | 可包含子组件实例的组件。分为布局容器（Card）、迭代容器（List, Table）、条件容器（ConditionalBlock）、状态容器（Tabs, Accordion） |

### 应用与项目

| 术语 | English | 定义 |
|------|---------|------|
| **应用 (App)** | App / Application | Builder 在平台内搭建的一个完整页面/产品。由组件实例 + 连接配置 + 依赖清单组成。生命周期：草稿 → 已发布 → 已下线 → 已归档 |
| **项目 (Project)** | Project / Exported Project | 从应用一键导出的标准前端工程（Vite + React + TypeScript），可独立部署和二次开发 |
| **应用定义 (AppDefinition)** | App Definition | 不可变的应用结构描述：组件树 + props 默认值 + 连接关系 + 全局设置。是三层数据模型的核心层 |
| **应用状态变量 (App State Variable)** | App State Variable | 应用级别的共享状态，多个组件实例可读写。补充连接模型的短板——连接模型适合"A 的事件 → B 的属性"，但无法优雅处理"多个消费者读取同一个数据" |

### 画布与编辑器

| 术语 | English | 定义 |
|------|---------|------|
| **画布 (Canvas)** | Canvas | Builder 拖拽组件、编排布局、配置属性的可视工作区。是编辑器的核心区域 |
| **编辑器 (Editor)** | Editor | Builder 进行应用搭建的完整界面，包含画布 + 组件面板 + 属性面板 + AI 输入栏 + 工具栏 |
| **编辑器状态 (EditorState)** | Editor State | 编辑器的临时 UI 状态：组件选中态、缩放比例、撤销栈、面板折叠状态。存储在浏览器 localStorage，不持久化到服务端 |
| **运行时状态 (RuntimeState)** | Runtime State | 用户交互产生的临时 UI 状态：Modal 开/关、Input 输入值、动画中间态。仅存在于运行时内存，页面刷新即丢失 |
| **预览模式 (Preview Mode)** | Preview Mode | 编辑器内的应用运行态模拟。组件交互以运行态执行，隐藏编辑 UI（面板、选中边框、连接线） |
| **画布 JSON (Canvas JSON)** | Canvas JSON | 应用定义的 JSON 表示，等价于 AppDefinition。包含 `{ nodes, connections, settings }` |

### 连接与交互

| 术语 | English | 定义 |
|------|---------|------|
| **连接 (Connection)** | Connection | 两个组件实例之间的数据/事件通道。源组件触发事件 → 事件总线捕获 → 执行数据转换 → 写入目标组件 props。由 `{ sourceNodeId, sourceEvent, targetNodeId, targetProp, transform }` 定义 |
| **数据流 (Data Flow)** | Data Flow | 从源组件事件携带的 payload 数据，经过转换后流向目标组件 props 的过程。画布中以蓝色连线表示 |
| **条件流 (Conditional Flow)** | Conditional Flow | 带有 filter 条件的数据流。仅当 filter 条件满足时才写入目标组件。画布中以橙色连线表示 |
| **事件总线 (Event Bus)** | Event Bus | 平台内置的发布-订阅通信机制。负责捕获源组件事件、查找匹配的连接配置、执行数据转换、写入目标组件 props |
| **数据转换 (Transform)** | Transform | 连接中对 payload 数据的处理操作。预定义操作：`extractField`, `mapFields`, `format`, `combine`, `filter`, `debounce` |
| **受控模式 (runtimeBehavior)** | Runtime Behavior | 组件 prop 对外部连线写入的响应模式。三种模式：`controlled`（完全受控）、`initialOnly`（仅首次渲染）、`withAnimation`（带动画过渡） |

### Props 与 Events

| 术语 | English | 定义 |
|------|---------|------|
| **Props** | Component Props | 组件的可配置属性。由 metadata.json 的 `propsSchema` 声明类型、默认值、受控模式 |
| **Events** | Component Events | 组件可触发的命名事件。由 metadata.json 的 `events` 声明事件名、触发时机、payload 结构 |
| **基础属性** | Basic Props | 组件的视觉/结构参数（如 label, variant, size）。在属性面板的"基础属性"区域展示 |
| **交互参数** | Interactive Props | 组件的行为微调参数（如 throttle, debounceDelay, confirmText）。由交互模式自动识别引擎（F4.1.1）自动分类并标注 `section: 'interactive'` |
| **数据源 (DataSource)** | Data Source | 组件属性的数据来源：静态数据、API 数据源、组件数据、应用状态变量。通过属性面板绑定 |
| **Slots** | Slots / Children | 组件的子组件插槽。容器组件通过 `children` 占位符在 JSON 树中声明子组件插槽 |

### 角色与权限

| 术语 | English | 定义 |
|------|---------|------|
| **开发者 (Developer)** | Developer | 使用 SDK 开发可复用组件并上传到市场的技术人员 |
| **构建者/搭建者 (Builder)** | Builder | 从市场安装组件、拖入画布搭建应用、使用自然语言编排交互的业务人员 |
| **平台管理员 (Admin)** | Platform Admin | 管理组织成员、审核上架组件、查看用量统计的平台运营人员 |
| **信任等级 (Trust Level)** | Trust Level | 组件的安全审核等级。T0 (未审核) → T1 (基础审核) → T2 (已审计) → T3 (平台自研) |

---

## 附录 C：核心概念关系图

```
┌─────────────────────────────────────────────────────────────────────┐
│                         组件生命周期                                   │
│                                                                       │
│    👨‍💻 开发者                      🎨 搭建者                      📦 交付  │
│  ┌──────────┐   上传到市场    ┌──────────┐   一键导出    ┌──────────┐  │
│  │ 组件开发  │ ────────────→ │ 应用搭建  │ ───────────→ │ 项目导出  │  │
│  │ (Component)│              │  (App)    │              │ (Project) │  │
│  └──────────┘               └──────────┘              └──────────┘  │
│       │                          │                           │        │
│       │ 生成                     │ 创建                      │ 生成    │
│       ▼                          ▼                           ▼        │
│  metadata.json             画布 JSON 树              标准前端工程     │
│  + ESM bundle               + 连接配置               Vite+React+TS   │
│                              + 依赖清单                                │
│                                                                       │
│  组件 = 可复用的 UI 单元                                              │
│  组件实例 = 组件在画布中的一次使用 (有独立 ID + props)                  │
│  应用 = 多个组件实例 + 连接 + 依赖                                     │
│  项目 = 从应用导出的独立前端工程                                        │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                         三层数据模型                                   │
│                                                                       │
│  ┌──────────────────┐                                                │
│  │  AppDefinition   │ ← 数据库持久化 + 导出源数据                       │
│  │  (应用定义)       │    nodes, connections, settings                 │
│  └──────────────────┘                                                │
│           │                                                           │
│           │ 预览/发布时初始化                                          │
│           ▼                                                           │
│  ┌──────────────────┐                                                │
│  │  RuntimeState    │ ← 运行时内存，不持久化                            │
│  │  (运行时状态)     │    Modal.open, Input.value, 动画中间态           │
│  └──────────────────┘                                                │
│                                                                       │
│  ┌──────────────────┐                                                │
│  │  EditorState     │ ← localStorage，不持久化到服务端                  │
│  │  (编辑器状态)     │    selectedNodeId, zoom, undoStack              │
│  └──────────────────┘                                                │
│                                                                       │
│  ⚠️ 三层严格隔离：自动保存仅保存 AppDefinition                          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│                     交互三层模型 + 受控模式                             │
│                                                                       │
│  Layer 1: 开发者定义           Layer 2: 搭建者微调                      │
│  ┌──────────────────┐       ┌──────────────────┐                     │
│  │ 编写组件交互逻辑   │       │ 属性面板调整参数   │                     │
│  │ 声明 runtimeBehavior│     │ throttle: 500ms  │                     │
│  │ 暴露可调参数      │       │ confirmText: ... │                     │
│  └──────────────────┘       └──────────────────┘                     │
│              │                        │                               │
│              └────────┬───────────────┘                               │
│                       ▼                                               │
│  Layer 3: AI 编排                                                    │
│  ┌──────────────────────────────────────────────┐                    │
│  │  自然语言 → LLM → 结构化连接配置                │                    │
│  │  "点击搜索 → 列表过滤"                          │                    │
│  │  → { sourceEvent: onClick, targetProp: filter }│                    │
│  └──────────────────────────────────────────────┘                    │
│                       │                                               │
│                       ▼                                               │
│              事件总线执行引擎                                          │
│         ┌─────────────┬─────────────┐                                │
│         │ controlled  │ initialOnly │  withAnimation                  │
│         │ 直接写入    │ 仅首次写入   │  动画过渡写入                    │
│         └─────────────┴─────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 版本历史

| 版本 | 日期 | 修改内容 | 修改人 |
|------|------|---------|--------|
| V0.1 | 2026-04-27 | 初始草稿 | |
| V1.0 | 2026-04-27 | 根据技术审查意见修订：优化安全架构、AI方案由代码生成改为声明式配置、MVP范围缩减 | |
| V1.1 | 2026-05-01 | 深度架构审查修订：增加三层数据模型分离(F1.3.1.2)、组件受控模式规范(F3.3.8)、应用完整性校验(F5.1.1)、术语表(附录B)、概念关系图(附录C)；修正五处文档矛盾；预置组件数统一为6；撤销/重做升级为MVP | |
| V1.2 | 2026-05-01 | 第二轮审查修订：新增 metadata.json 字段完整参考表（27个字段）；F1.3.1.1 容器子组件拖拽与 Interaction 3.3 统一为 V1.1；补充 RuntimeState 内部结构文档；dependencies.json 增加 safetyStatus 字段；F9 导出引擎增加 runtimeBehavior 处理要求和 AppDefinition 范围说明；F1.3.1 canvasState 示例更新为三层模型命名 | |
| V1.3 | 2026-05-01 | 第三轮审查修订：修正 F1.3.5 连线颜色定义（与 Interaction 6.4.1 统一）；MVP 范围表修正为完整前后端应用；AI Prompt 上下文增加 runtimeBehavior 约束；F3.3.3 增加连接校验三层对比表；F3.3.7.2 safetyStatus 同步机制明确；F1.3.10 明确 MVP 容器子组件为静态配置；F9.3 组件代码收集区分 MVP/V1.1 路径 | |
| V1.4 | 2026-05-01 | 第四轮审查修订：F3.3.4 预定义转换增加 `setValue` 并补充三种表示形式说明；F1.3.1 AppDefinition 连接格式统一为 `sourceNodeId`/`targetNodeId`；F9.5 `canvasConfig` 重命名为 `appDefinition`；F1.3.1.2 数据库表名修正；F2.3.2 安装流程增加 `component_installs` 写入步骤；F9.4/F9.5 新增 `componentMeta.ts` 解决导出 eventBus 元数据来源问题；F3.3.3 `extractId` 修正为 `extractField` | |
| V1.5 | 2026-05-01 | 布局模式调整：画布从垂直流式布局改为自由绝对定位（absolute），组件可拖拽到画布任意坐标，虚拟画布 4000×3000；垂直流式和 Grid 布局推迟至 V1.1；F1.3.10、F9.5 代码示例、Interaction 1.1 布局图、Interaction 3.3 拖拽行为同步更新 | |
| V1.6 | 2026-05-01 | 多页面系统：F5.1 MVP 范围从单页面改为多页面；新增 F1.3.11 多页面系统（页面数据模型、PageSwitcher、幽灵模式、跨页面连接）；MVP 范围表增加多页面条目；Interaction 1.1 布局图增加页面标签栏；Interaction 3.6 新增多页面管理与幽灵模式；US-E2-09 新增页面管理 Story（5 SP, P0）；SP 汇总更新（MVP: 143, P0: 116, 总计: 205） | |
| V1.7 | 2026-05-01 | 设备预设画框：新增 F1.3.4.1 设备预设画框（iOS/Android/小程序/Web + 自由画布）；MVP 范围表增加设备预设行；Interaction 1.1 布局图工具栏增加设备选择器；Interaction 1.4 新增设备预设画框章节（含视觉规范表） | |
| V1.8 | 2026-05-01 | 文档拆分：提取 4 个核心功能模块为独立 PRD（画布核心 / AI 粘合引擎 / 组件系统与市场 / 项目导出引擎），主 PRD 首部增加子 PRD 引用 | |
| V1.9 | 2026-05-01 | 第五轮审查修订：文档状态更新为 V1.8；目录补全所有新增章节（F1.3.1.2/F1.3.4.1/F1.3.7.2/F1.3.11/F2.3.10/F3.3.4.3/F3.3.7/F3.3.8/F4.5.1/F5.1.1/附录B/附录C）；生命周期图补充多页面编排描述 | |
| V2.0 | 2026-05-01 | 第六轮审查修订：Form↔Input 集成机制完善（React Context 自动注册）；Canvas Core 新增渲染管线/错误边界/容器渲染章节；AI Glue Engine 新增 onMount 生命周期连接模式；Export Engine 补充 app_submissions 表结构；Component Marketplace 补充 Form-Input 集成说明 | |
| V2.1 | 2026-05-01 | 第七轮审查修订：发现并修复 ConnectionEngine 未被集成（死代码）——Canvas+PreviewMode 挂载时初始化引擎、绑定活跃页连接、injectedProps 通过 CanvasNode→CanvasRenderer 注入；PreviewMode 布局从 flex-col 修复为绝对定位（position 被忽略的 bug）；Canvas Core 新增连接引擎集成章节；User Stories 新增 E2-10/11/12 三个 Story | |
| V2.2 | 2026-05-01 | 第八轮审查修订（全量 PRD→代码审计）：新增画布缩放平移（Ctrl+滚轮缩放 25%-200%，Space+拖拽平移，底部缩放控件+适应画布按钮）；连接线点击弹出详情弹窗；ErrorBoundary 增加"重置为默认属性"按钮 | |
| V2.3 | 2026-05-01 | 第九轮功能补充：新增 F5.2.5.1 应用模板系统（MVP 3 个预置模板）；Canvas Core 新增对齐辅助线/组件搜索大纲/迷你地图/暗色模式/批量属性编辑；AI Glue Engine 新增连接测试模式；Export Engine 新增发布检查清单/版本对比/应用统计；Component Marketplace 新增收藏最近使用/安装兼容性检查；Interaction Design 新增快捷键帮助面板 | |
| V2.4 | 2026-05-01 | 第十轮功能补充：Canvas Core 新增组件显示隐藏/组件锁定/localStorage 数据恢复/实时尺寸标注/跨页面复制/变体预览；AI Glue Engine 新增 AI 服务降级引导；Export Engine 新增已发布应用移动端适配 | |
| V2.5 | 2026-05-01 | 第十一轮功能补充：Canvas Core 新增多标签冲突检测；Interaction Design 新增页面删除确认/通用确认弹窗规范/选中组件连接信息面板/属性值校验反馈；Component Marketplace 新增组件面板排序视图/悬停预览 | |
| V2.6 | 2026-05-01 | 第十二轮完善：User Stories 新增 5 个 Story（E6-06~E6-10）覆盖模板/显示隐藏/锁定/数据安全/AI 降级/属性校验；SP 全面重算（MVP: 159, P0: 129, 总计: 221）；User Stories 版本升级至 V2.0 | |
| V2.7 | 2026-05-01 | 第十三轮代码实施：CanvasNode 增加显示隐藏（👁/EyeOff）+ 锁定（🔒/Lock）+ Ctrl+L；CanvasContext 增加保存状态跟踪+localStorage 损坏恢复+自动备份+多标签冲突检测；App.tsx 增加保存失败指示器+数据损坏横幅+快捷键帮助（?）；Canvas Core MVP 范围同步更新 | |
| V2.8 | 2026-05-01 | 第十四轮架构升级：设备画框从视觉覆盖 → PageFrame 独立画布容器；Page 类型增加 `frame: {preset, x, y}`；每个页面可独立绑定设备画框；页框支持拖拽移动+双击删除；设备选择器改为设置当前页 frame；跨页面连接修复（目标可跨页）；Canvas 移除旧 DeviceFrame 覆盖 | |
| V2.9 | 2026-05-01 | 第十五轮：新增项目重置功能（工具栏红色重置按钮+确认对话框）；Canvas Core 新增 §11.14 项目重置；Interaction Design 确认弹窗表增加应用重置条目 | |
| V3.0 | 2026-05-01 | 第十六轮查缺补漏：修复框内节点拖拽位置漂移（commitPosition 扣除 frameOffset）；修复框内新组件放置坐标错误；修复跨页面连接运行时失效（ConnectionEngine 注册全页面节点）；PreviewMode 同步全页面节点注册；Canvas Core §7 补充框内坐标系统说明 | |
| V3.1 | 2026-05-01 | 第二十三轮前后端持久化：F5.2.2 增加前端↔后端双层存储架构（localStorage + API 双写）；Canvas Core §3.1 更新存储层描述；新增 AuthContext + LoginModal 前端认证模块；修复登录后 Token 不更新导致同步失效的 Bug | |
| V3.2 | 2026-05-01 | 第二十四轮认证升级：F6 重写为 Authing 认证方案；后端 JWT 双层验证；AuthContext 重构；LoginModal 三 Tab | |
| V3.3 | 2026-05-01 | 第二十五轮商业化：AI 每日免费 10 次；后端 usageMap 按用户/IP 追踪；超限返回 429+upgrade 标志；前端显示剩余次数（生成连接(N)）；超限禁用按钮+充值提示；GET /api/ai/usage | |
| V3.4 | 2026-05-02 | 第二十六轮桌面 App：Electron 桌面壳；electron-builder 打包；PWA+Service Worker；Capacitor 移动端；六平台统一构建 | |
| V3.5 | 2026-05-02 | 第二十七轮开发者模式：工具栏 [开发者] 按钮切换；DeveloperIDE（CodeMirror 6 + 文件标签 + 实时预览）；组件模板；导出 JSON | |
| V3.6 | 2026-05-02 | 第二十八轮开发者→搭建者联通：new Function() 动态编译组件代码；ComponentRegistry 注册 IDE 组件；编译预览实时渲染；"注册到面板"使 IDE 组件出现在搭建器面板 | |
| V3.7 | 2026-05-02 | 第二十九轮组件市场上传：POST /api/components 上传端点；memoryStore.uploadComponent 存储；DeveloperIDE 增加定价选择（免费/付费/PRO）+ 上传到市场按钮；ComponentPanel 增加定价标签显示（¥付费/PRO标识）；组件市场全用户通用 | |
| V3.8 | 2026-05-02 | 第三十一~三十四轮后端完善：28 API 端点（发布/快照回滚/提交导出/组件管理/AI 反馈/安全检测/归档）；请求日志中间件+Request ID；Auth 防爆破 10次/分；分页搜索标准化；Backend Architecture V2.0 里程碑 | |
