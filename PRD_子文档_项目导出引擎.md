# 产品需求文档：项目导出引擎

**文档状态**：V1.6 FINAL — 已同步总PRD V5.0  
**来源**：从《PRD_主文档_AI驱动的双角色低代码开发生态系统.md》V2.2 提取  
**关联文档**：《PRD_子文档_可视化画布核心.md》《PRD_子文档_组件系统与市场.md》

---

## 目录

1. 概述
2. 导出流程
3. 生成的代码结构
4. 代码生成详解
5. 组件代码获取
6. 导出前校验
7. 导出限制与使用场景
8. 应用管理与部署
9. MVP 范围

---

## 1. 概述

> 这是实现"平台不锁定"承诺的核心模块。导出的项目为标准前端工程，不含平台运行时依赖，可独立部署和二次开发。

### 1.1 一句话定位

> Builder 搭建完成应用后，一键导出为完整的 Vite + React + TypeScript 前端项目。导出后 `npm install && npm run dev` 即可启动。

### 1.2 技术选型

| 组件 | 方案 | 理由 |
|------|------|------|
| 代码生成 | 模板引擎 | JSON 树 + 模板映射为源码文件 |
| 依赖管理 | 自动生成 package.json | 含 React、组件依赖 |
| 构建 | Vite | 与开发环境统一 |
| 打包下载 | JSZip + FileSaver | 浏览器端直接生成 ZIP |

---

## 2. 导出流程

```
Builder 点击「导出项目」
    │
    ├─ 1. 收集导出上下文（仅 AppDefinition 层）
    │     ├─ 画布 JSON 树（组件引用 + props 默认值）
    │     ├─ 连接配置
    │     ├─ 依赖清单 (dependencies.json)
    │     └─ 全局设置（布局模式、主题变量）
    │     ❌ 不导出：EditorState、RuntimeState
    │
    ├─ 2. 代码生成
    │     ├─ App.tsx（主组件：递归渲染节点树 + 多页面 display:none 切换）
    │     ├─ PageSwitcher.tsx（多页应用：底部标签栏，页面 > 1 时自动生成）
    │     ├─ connections.ts（连接配置 → 事件总线订阅）
    │     ├─ eventBus.ts（发布-订阅 + runtimeBehavior 处理）
    │     ├─ componentMeta.ts（聚合组件 metadata）
    │     ├─ componentMap.ts（组件导入映射）
    │     └─ 配置文件（vite/ts/tailwind/postcss）
    │
    ├─ 3. 组件代码收集
    │     ├─ MVP：从组件源码存储目录提取（ComponentRegistry 仅存编译后的渲染函数，
    │     │        无法从其反推源码。预置组件的 .tsx 源文件需独立存储在 src/ 目录中）
    │     ├─ V1.1：从 CDN 下载组件源码（或从组件仓库的 source/ 目录提取）
    │     └─ 放入 src/components/{componentId}/
    │
    ├─ 4. 打包为 ZIP
    │     └─ JSZip 打包 → 浏览器触发下载
    │
    └─ 下载完成
```

---

## 3. 生成的代码结构

```
my-app/
├── package.json              # 自动生成，含所有依赖
├── tsconfig.json
├── vite.config.ts
├── tailwind.config.js
├── postcss.config.js
├── index.html
├── src/
│   ├── main.tsx              # ReactDOM.createRoot 入口
│   ├── App.tsx               # 主应用（绝对定位 + 递归容器渲染 + 页面切换）
│   ├── PageSwitcher.tsx      # 页面切换标签栏（多页应用自动生成）
│   ├── connections.ts        # 连接配置 → 事件总线订阅
│   ├── eventBus.ts           # 发布-订阅 + runtimeBehavior 处理 (~3KB)
│   ├── componentMeta.ts      # 组件元数据聚合（供 eventBus 查询）
│   ├── componentMap.ts       # 组件导入映射
│   ├── types.ts              # 基础类型声明
│   ├── components/           # 组件源文件
│   │   ├── builtin-button/
│   │   │   ├── index.tsx
│   │   │   └── metadata.ts
│   │   └── ...
│   └── styles/
│       └── globals.css
└── README.md
```

---

## 4. 代码生成详解

### 4.1 App.tsx

> ⚠️ **重要设计决策**：导出应用使用**全部页面渲染 + display:none 控制**策略。与编辑器的幽灵模式不同，导出应用将所有页面的组件都渲染到 DOM 中，但只有当前活跃页是可见的（`display: block`），其他页面隐藏（`display: none`）。这种方法保障了：
> 1. **跨页面连接有效**：目标组件存在于 DOM 树中，事件总线可正常写入 props
> 2. **页面切换即时**：切换页面不需要重新挂载组件，保持运行时状态
> 3. **容器-子组件关系正确**：容器组件递归包裹子组件，React Context 正常工作
>
> 性能权衡：所有页面同时存在于 DOM 中会增加内存开销。对于 MVP 的页面数量（通常 ≤ 5 页）影响可忽略。V1.1 可加入懒加载优化。

```tsx
// === AppDefinition（仅关键字段示意） ===
const appDefinition = {
  pages: [
    {
      id: 'page-1', name: '首页',
      nodes: [
        { id: 'node-1', componentId: 'builtin-button', props: { label: '提交' }, position: { x: 100, y: 200 } },
        { id: 'node-2', componentId: 'builtin-input', props: { placeholder: '输入内容' }, position: { x: 100, y: 300 } }
      ],
      connections: [
        { sourceNodeId: 'node-1', sourceEvent: 'onClick', targetNodeId: 'node-3', targetProp: 'open' }
      ]
    },
    {
      id: 'page-2', name: '详情页',
      nodes: [
        { id: 'node-3', componentId: 'builtin-modal', props: { title: '详情' }, position: { x: 50, y: 50 } }
      ],
      connections: []
    }
  ],
  homePageId: 'page-1'
}

// === 递归渲染节点树（支持容器-子组件） ===
function RenderNode({ nodeId, nodes }: { nodeId: string; nodes: Record<string, PageNode> }) {
  const node = nodes[nodeId]
  if (!node) return null

  const Comp = componentMap[node.componentId]
  const pos = node.position ?? { x: 100, y: 100 }
  // 容器组件的子节点由容器的 children 数组定义（非 parentId）
  const childNodes = node.children?.map(childId => (
    <RenderNode key={childId} nodeId={childId} nodes={nodes} />
  ))

  return (
    <div style={{ position: 'absolute', left: pos.x, top: pos.y }}>
      <Comp {...node.props}>
        {children}
      </Comp>
    </div>
  )
}

// === 主应用 ===
export default function App() {
  const [currentPageId, setCurrentPageId] = React.useState(appDefinition.homePageId)
  const nodesMap = Object.fromEntries(
    appDefinition.pages.flatMap(p => p.nodes).map(n => [n.id, n])
  )

  return (
    <>
      {appDefinition.pages.map(page => (
        <div
          key={page.id}
          style={{
            display: page.id === currentPageId ? 'block' : 'none',
            position: 'relative',
            width: 4000,
            height: 3000,
          }}
        >
          {page.nodes
            .filter(n => !page.nodes.some(other => other.children?.includes(n.id)))  // 仅渲染顶层节点（不在任何容器的 children 中）
            .map(node => (
              <RenderNode key={node.id} nodeId={node.id} nodes={nodesMap} />
            ))}
        </div>
      ))}

      {appDefinition.pages.length > 1 && (
        <PageSwitcher
          pages={appDefinition.pages}
          currentPageId={currentPageId}
          onSwitch={setCurrentPageId}
        />
      )}
    </>
  )
}
```

> **`homePageId` 字段说明**（MVP 新增）：AppDefinition 中新增 `homePageId` 字段，表示应用公开访问时的起始页面。它与编辑器的 `activePageId` 分离——后者仅记录 Builder 上次编辑的页面，不随导出带入生产环境。
>
> **`PageSwitcher` 组件**（MVP 内联实现）：导出项目自动生成一个轻量页面标签栏组件，渲染在应用底部固定位置。MVP 阶段使用简洁的标签式切换（无动画过渡），V1.1 升级为 TabBar/NavLink 导航组件。Developer 可自行替换为自定义导航。
>
> **`children` 节点关系**：容器组件的子节点通过容器节点上的 `children` 数组（存储子节点 ID 列表）关联。顶层节点不在任何容器的 `children` 数组中。递归渲染时过滤出顶层节点，容器内部通过其 `children` 数组递归渲染子节点。此结构与主文档 F1.3.1.1 和可视化画布核心的 AppDefinition 数据模型一致。

### 4.2 eventBus.ts

导出的 eventBus 包含完整的 `runtimeBehavior` 处理：
- `controlled`：直接写入
- `initialOnly`：仅首次写入
- `withAnimation`：带锁的动画队列

通过 `registerMeta(nodeId, componentId, propsSchema)` 注册元数据供 runtimeBehavior 查询。

### 4.3 componentMeta.ts

```typescript
import { buttonMeta } from './components/builtin-button/metadata'  // metadata.ts 文件
import { inputMeta } from './components/builtin-input/metadata'
// ...

export const componentMetaMap = {
  'builtin-button': buttonMeta,
  'builtin-input': inputMeta,
  // ...
}

export function getMeta(componentId: string): ComponentMeta | null {
  return componentMetaMap[componentId] ?? null
}
```

### 4.4 connections.ts

```typescript
export function initializeConnections(eventBus, refs) {
  eventBus.on('node-1:onClick', (payload) => {
    const value = payload?.timestamp
    eventBus.setProp('node-2', 'open', value, () => refs.get('node-2')?.props || {})
  })
}
```

### 4.5 Form↔Input Context 在导出代码中的实现

导出的 Form 和 Input 组件保留与平台编辑器一致的 React Context 集成行为：

- Form 组件导出时包含 `FormContext.Provider` 实现（`src/components/builtin-form/context.tsx`）
- Input 组件导出时包含 `useOptionalFormContext()` hook（`src/components/builtin-input/useFormContext.ts`）
- 导出引擎生成 `componentMeta.ts` 时确保 Form 和 Input 的元数据中包含各自的 `lifecycleEvents` 和 Context 依赖声明
- 若应用中包含 Form 但无 Input 子组件（或反之），导出代码中的 Context 仍正常工作（`useOptionalFormContext()` 返回 null 时 Input 独立运行）

### 4.6 生成原则

- 代码可读性优先于最小化体积
- 所有代码为标准 TypeScript，无"平台黑盒"
- README.md 包含启动/构建/修改指南

---

## 5. 组件代码获取

| 组件类型 | 导出时的代码来源 |
|---------|--------------|
| 平台预置组件 | 从本地 ComponentRegistry 直接提取源码 (MVP) |
| 第三方开源组件 | 从组件 CDN 提取源码 (V1.1) |
| 第三方闭源组件 | 导出编译后的 ESM bundle (V1.1) |
| 付费组件 | Builder 必须先购买才能导出 |

---

## 6. 导出前校验

| 校验项 | 不通过的提示 |
|--------|------------|
| 画布为空 | "画布中无组件，请先搭建设计" |
| 组件已被下架 | "组件 xxx 已下架，请替换后再导出" |
| 付费组件未购买 | "请先购买组件 xxx" |
| 依赖冲突 | 列出冲突详情 |

### 6.1 发布前检查清单 🟡 P1

点击"发布"时弹出检查清单：

- 是否有未命名的页面？（默认"页面 N"）
- 是否有孤立组件（无任何连接）？
- 是否有连接指向不存在的组件？
- 是否有未配置的必填属性？
- 全部通过 → 绿色 ✅ 可以发布

### 6.2 应用版本对比 🟢 P2

选择两个快照后可视化展示差异：

- 新增的组件（绿色高亮）
- 删除的组件（红色高亮）
- 修改的属性（黄色高亮，并排对比旧值→新值）
- 新增/删除的连接

### 6.3 应用使用统计 🟢 P2

### 6.4 已发布应用移动端适配 🟡 P1

Builder 在应用设置中声明目标平台，发布时自动注入适配：

- 应用设置提供平台选择：桌面 / 平板 / 手机 / 响应式
- 选择"手机"或"平板"时，导出的 HTML 注入对应 viewport meta 标签
- 选择"响应式"时，导出项目包含基础 CSS media query 框架
- 已发布应用的 CDN 版本同样生效

### 6.5 应用使用统计 🟢 P2

已发布应用的基本分析数据：

- PV/UV（页面浏览量/独立访客）
- 表单提交量（按天聚合）
- 组件交互热力图（哪些按钮被点击最多，需要前端埋点）
- 数据保留 30 天

---

## 7. 导出限制与使用场景

### 7.1 免费版限制

- 每次导出间隔 ≥ 1 小时
- 单次导出组件上限：10 个

### 7.2 导出后使用场景

| 场景 | 操作 |
|------|------|
| 自行部署 | `npm run build` → 部署到 Vercel/Netlify/Nginx |
| 桌面 App | `npm run desktop:build` → Windows .exe / macOS .dmg / Linux .AppImage |
| 移动 App | `npm run app:build` → Android APK / iOS IPA |
| PWA 安装 | 浏览器打开 → 添加到主屏幕 |
| 二次开发 | 添加自定义页面、路由、后端 API |
| 团队协作 | 推送 GitHub，Git 工作流 |
| 回归平台 | V1.1 支持外部修改后重新导入 |

### 7.3 平台部署矩阵（V3.4）

| 平台 | 构建命令 | 产物 | 技术栈 |
|------|---------|------|--------|
| Web | `npm run build` | 静态文件 (dist/) | Vite + React |
| Windows | `npm run desktop:build` | .exe 便携版 | Electron + electron-builder |
| macOS | `npm run desktop:build` | .dmg | Electron + electron-builder |
| Linux | `npm run desktop:build` | .AppImage | Electron + electron-builder |
| Android | `npm run app:build` | APK | Capacitor |
| iOS | `npm run app:build` | IPA | Capacitor |

**一套代码，六平台输出**。前端 React 代码不变，Electron/Capacitor 仅作为原生壳加载 Web 内容。

---

## 8. 应用管理与部署

> 注：应用管理的完整细节见主 PRD F5 及《PRD_Canvas_Core.md》。此处仅列与导出引擎直接相关的部分。

### 8.1 应用生命周期

| 状态 | 含义 | 访问方式 |
|------|------|---------|
| 草稿 | 编辑中 | 仅创建者 |
| 已发布 | 部署到生产 | 公开 URL |
| 已下线 | 移除 | 不可访问，可重新发布 |
| 已归档 | 不再使用 | 保留数据 |

### 8.2 序列化与存储

- 仅序列化 AppDefinition（不含 EditorState/RuntimeState）
- 存储位置：PostgreSQL JSONB 字段
- 自动保存：停止操作 3 秒后
- 版本快照：每 30 分钟或手动触发

### 8.3 发布快照与回滚

- 每次发布自动创建快照（含完整 AppDefinition + 依赖清单）
- 最多保留 50 个快照
- 支持回滚到任意历史版本

### 8.4 数据持久化

| 方案 | MVP |
|------|-----|
| Webhook 转发（3 次指数退避重试） | ✅ |
| 平台内置存储（app_submissions 表，JSONB，保留 90 天） | ✅ |

**平台内置存储表结构**：
```sql
CREATE TABLE app_submissions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  app_id UUID NOT NULL REFERENCES apps(id),
  data JSONB NOT NULL,
  submitted_at TIMESTAMPTZ DEFAULT now(),
  webhook_status VARCHAR(20) DEFAULT 'pending'  -- pending/success/failed
);
```
- `data` 字段存储 Builder 提交的任意 JSON 数据
- `webhook_status` 追踪 Webhook 转发状态（pending → success/failed）
- 免费版限制：每个应用最多 1000 条记录
- 90 天后自动清理
| Google Sheets / Airtable | ❌ V1.1 |

### 8.5 访问控制

| 级别 | MVP |
|------|-----|
| 公开 | ✅ |
| 仅创建者 | ✅ |
| 组织内 / 密码保护 | ❌ V1.1 |

---

## 9. MVP 范围

| 功能 | MVP | V1.1+ |
|------|-----|-------|
| 一键导出 ZIP | ✅ | — |
| App.tsx / connections.ts / eventBus.ts 生成 | ✅ | — |
| componentMeta.ts 生成 | ✅ | — |
| eventBus 含 runtimeBehavior | ✅ | — |
| package.json + 配置文件 | ✅ | — |
| 平台预置组件源码导出 | ✅ | — |
| README.md 生成 | ✅ | — |
| 应用生命周期管理 | ✅ | — |
| 自动保存 + 快照 | ✅ | — |
| 发布与平台内托管 | ✅ | — |
| 发布快照回滚 | ✅ | — |
| Webhook + 内置存储 | ✅ | — |
| 第三方闭源组件导出 | ❌ | V1.1 |
| 外部修改后重新导入 | ❌ | V1.1 |
| 服务端构建 (npm build) | ❌ | V1.1 |
| 自定义域名 | ❌ | V1.1 |
| 组织内访问控制 | ❌ | V1.1 |

---

## 版本历史

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| V1.0 | 2026-05-01 | 从主 PRD V1.8 提取项目导出引擎与应用管理相关内容，独立成文 |
| V1.1 | 2026-05-01 | 审查修订：生成 App.tsx 支持多页面（pages 数组 + 幽灵模式）；componentMeta 导入路径加注释；应用管理章节标注来源归属 |
| V1.2 | 2026-05-01 | 第五轮审查修订：与主 PRD V1.9 同步 |
| V1.3 | 2026-05-01 | 第六轮审查修订：补充 app_submissions 表结构 |
| V1.4 | 2026-05-01 | 第九轮功能补充：新增发布前检查清单/应用版本对比/应用使用统计章节 |
| V1.5 | 2026-05-01 | 第十轮功能补充：新增已发布应用移动端适配章节 |
