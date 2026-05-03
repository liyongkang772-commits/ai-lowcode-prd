# 产品需求文档：组件系统与市场

**文档状态**：V1.7 FINAL — 已同步总PRD V5.0  
**来源**：从《PRD_主文档_AI驱动的双角色低代码开发生态系统.md》V2.2 提取  
**关联文档**：《PRD_子文档_可视化画布核心.md》《PRD_子文档_AI粘合引擎.md》《PRD_子文档_项目导出引擎.md》

---

## 目录

1. 概述
2. 组件元数据规范 (metadata.json)
3. 内置组件（MVP 6 个）
4. 组件注册表 (ComponentRegistry)
5. 组件市场
6. 组件版本管理
7. 组件上传与安全审核
8. 交互模式自动识别引擎
9. 组件测试框架
10. 引用计数与删除保护
11. MVP 范围

---

## 1. 概述

组件系统是平台的基石。开发者生产可复用组件并上传到市场，Builder 从市场安装组件到应用。

### 1.1 完整生命周期

```
开发者编码 → 上传 → 自动安全扫描 → 交互模式识别 → 生成 metadata 草稿
    → 开发者审核确认 → 发布到市场 → Builder 搜索/安装/使用 → 更新迭代
```

---

## 2. 组件元数据规范 (metadata.json)

### 2.1 产物结构

```
cmp-product-list/
├── dist/
│   ├── index.js        # ESM 入口
│   ├── style.css        # 组件样式
│   └── index.d.ts       # TypeScript 类型声明
├── metadata.json         # 核心元数据
└── preview.png           # 市场缩略图 (800×600)
```

### 2.2 metadata.json 示例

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

### 2.3 字段完整参考

| 字段 | 层级 | 类型 | 必填 | 说明 |
|------|------|------|------|------|
| `componentId` | 根 | string | ✅ | 唯一标识 `cmp-{name}` |
| `version` | 根 | string (SemVer) | ✅ | 版本号 |
| `displayName` | 根 | string | ✅ | 展示名称 |
| `displayName_i18n` | 根 | object | ❌ | 多语言名称 |
| `description` | 根 | string | ✅ | 组件功能描述（之前遗漏） |
| `description_i18n` | 根 | object | ❌ | 多语言描述 |
| `icon` | 根 | string | ✅ | 图标标识符（平台图标库名称）（之前遗漏） |
| `category` | 根 | enum | ✅ | 分类 |
| `tags` | 根 | string[] | ❌ | 搜索标签 |
| `tags_i18n` | 根 | object | ❌ | 多语言标签 |
| `deprecated` | 根 | object | ❌ | 废弃声明 + 替代组件 |
| `peerDependencies` | 根 | object | ❌ | 宿主依赖 |
| `isContainer` | 根 | boolean | ❌ | 是否容器组件 |
| `resizable` | 根 | boolean | ❌ | 是否可自由调整尺寸 |
| `minWidth/minHeight` | 根 | number | ❌ | 最小尺寸 (px) |
| `propsSchema.properties.*.runtimeBehavior` | prop | enum | ❌ | controlled/initialOnly/withAnimation |
| `propsSchema.properties.*.animationDuration` | prop | number | ❌ | 动画时长 (ms)，默认 200 |
| `propsSchema.properties.*.section` | prop | enum | ❌ | basic / interactive |
| `events` | 根 | object | ❌ | 组件事件声明，格式 `{ [eventName]: EventDef }`（之前遗漏） |
| `events.*.bubbles` | event | boolean | ❌ | 是否向父容器冒泡 |
| `events.*.description_i18n` | event | object | ❌ | 多语言事件说明 |
| `lifecycleEvents` | 根 | object | ❌ | onMount/onDataLoaded/onDataError/onPropsChanged |
| `validation.rules` | 根 | Rule[] | ❌ | 校验规则（Input 类组件） |
| `propsSchema.properties.*.label_i18n` | prop | object | ❌ | 多语言属性标签 |
| `responsive` | 根 | object | ❌ | 响应式声明 {breakpoints, strategies, minWidth, preferredWidth} |
| `inheritedCSSProperties` | 根 | string[] | ❌ | Shadow DOM 场景下从宿主继承的 CSS 变量 |
| `defaultSize` | 根 | object | ❌ | 默认尺寸 {width, height} |
| `license` | 根 | enum | ❌ | 许可证类型：MIT / Apache-2.0 / GPL-3.0 / Proprietary（闭源），默认 MIT |
| `componentDependencies` | 根 | object | ❌ | 组件级依赖：`{ "builtin-button": ">=1.0.0" }`，声明本组件内部使用了哪些其他平台组件 |
| `prerelease` | 根 | boolean | ❌ | 是否为预发布版本（alpha/beta/rc），默认 false。预发布版本在市场中默认隐藏，仅通过直接链接可访问 |

**许可证字段说明**：
- `MIT`：最宽松，允许任意使用、修改、分发（平台默认推荐）
- `Apache-2.0`：含专利授权条款，适合企业级组件
- `GPL-3.0`：强传染性，要求使用该组件的项目也必须开源
- `Proprietary`：闭源专有，对应"闭源模式"，导出时仅提供编译产物
- 开发者上传时选择许可证，平台在组件详情页和导出项目中展示许可证信息

**组件级依赖（componentDependencies）**：
- 与 `peerDependencies`（宿主库依赖，如 React）区分
- 声明本组件内部使用了哪些其他平台组件作为构建块
- 安装本组件时，平台自动检查并提示安装其 `componentDependencies`
- 例：`{ "builtin-button": ">=1.0.0", "cmp-data-table": "^2.0.0" }`

---

### 2.4 容器组件插槽（Slots）元数据规范 🔴 MVP

**问题**：`isContainer: true` 仅标识"这是个容器"，但没有定义其子组件插槽的结构——Card 有几个插槽？允许哪些子组件类型？

**方案**：在 metadata.json 中增加 `slots` 字段声明容器的子组件插槽：

```json
{
  "isContainer": true,
  "slots": [
    {
      "name": "default",                    // 插槽名称
      "label": "默认内容",                   // 属性面板中展示的名称
      "description": "卡片主体内容区域",
      "allowedCategories": ["*"],           // 允许的子组件分类（"*"=全部，或 ["form-input", "data-display"]）
      "allowedComponentIds": [],             // 允许的特定组件 ID（空=不限制）
      "maxChildren": 1,                      // 最大子组件数（0=不限制）
      "visible": true                        // 此插槽是否在属性面板中可见
    },
    {
      "name": "header",
      "label": "头部区域",
      "description": "卡片标题栏插槽",
      "allowedCategories": ["navigation"],
      "maxChildren": 1
    }
  ]
}
```

**容器类型与插槽的对应关系**：

| 容器类型 | 插槽方案 | 示例 |
|---------|---------|------|
| 布局容器 (Card) | 1 个 `default` 插槽，不限子组件类型 | Card 包裹任意内容 |
| 表单容器 (Form) | 1 个 `default` 插槽，仅允许 `form-input` 分类的子组件 | Form 包含 Input/Select 等 |
| 迭代容器 (List) | 1 个 `item` 插槽，带 `propsMapping` 配置 | List 的每条数据渲染为 Card |
| 状态容器 (Tabs) | 多个 `tab-{name}` 插槽，每个对应一个 Tab 面板 | 每个 Tab 内容区域 |

**MVP 范围**：
- ✅ 布局容器的 `slots` 元数据声明
- ✅ 属性面板中根据 `slots` 渲染子组件选择器
- ❌ 迭代容器的 `propsMapping` — V1.1
- ❌ 子组件拖拽入容器插槽 — V1.1（MVP 通过属性面板静态配置）

---

## 3. 内置组件（MVP 6 个）

> **关键设计**：6 个内置组件为 T3（平台自研），**在所有新建应用中自动可用**，无需从市场安装。即使 Builder 选择"空白应用"模板，左侧组件面板仍显示全部 6 个组件，可直接拖拽使用。这确保 Builder 进入编辑器后立即可操作，不会遇到空面板死胡同。

| # | 组件 | componentId | 分类 | 说明 |
|---|------|------------|------|------|
| 1 | **Button** | builtin-button | form-input | 按钮，onClick 事件 + 节流/确认/加载态 |
| 2 | **Input** | builtin-input | form-input | 输入框，onChange 事件 + validation |
| 3 | **Card** | builtin-card | container | 卡片容器，isContainer=true |
| 4 | **List** | builtin-list | data-display | 静态列表，onItemClick 事件 |
| 5 | **Modal** | builtin-modal | feedback | 弹窗，open 的 runtimeBehavior=withAnimation |
| 6 | **Form** | builtin-form | container | 表单容器，通过 React Context 自动收集子 Input 的值 + 校验 + onSubmit；Input 通过 `useOptionalFormContext()` 自动注册 |

### 3.0.1 Form↔Input 集成——8 个精确子功能

| # | 子功能 | 触发时机 | 输入 | 输出 | 异常处理 |
|---|--------|---------|------|------|---------|
| F1 | **Context 注入** | Form mount | validateOn, showErrors, submitLabel | Provider 包裹子组件树 | Form 嵌套 → console.warn，内层覆盖外层 |
| F2 | **Input 上下文探测** | Input mount | — | 返回 Context 或 null | null → Input 独立运行 |
| F3 | **字段注册** | Input mount + Context 非 null | name, initialValue, rules | 写入 Form 的 fields Map | 同名覆盖 + console.warn |
| F4 | **字段注销** | Input unmount | name | 从 fields Map 移除 | 不存在 → 静默忽略 |
| F5 | **值实时更新** | Input onChange | name, newValue | 更新 fields Map；若 validateOn=change → 触发 F6 | — |
| F6 | **单字段校验** | F5(change模式) / Input blur(blur模式) / F7(submit模式) | name | 执行 validation.rules → 更新 error(null/msg) 和 touched=true | 校验函数抛异常 → 捕获，error="校验失败" |
| F7 | **全字段提交校验** | Form submit 事件 | — | 遍历所有字段执行 F6 → 全部通过则触发 onSubmit(values)；任一失败则触发 onValidationError(errors) | 无注册字段 → onSubmit({}) 不报错 |
| F8 | **外部值注入** | 事件总线连线写入 value | nodeId, value | 调用 updateField → 同步 Input state 和 Form Context；不触发 onChange（避免循环） | Input 不在 Form → 仅更新自身 |

**Input clearable 子功能**：clearable=true 且 value 非空 → 右侧显示 ✕。点击 ✕ → updateField(name, '') 清空值 + 保持焦点。

### 3.1 交互参数 Builder 友好化标签 🔴 MVP

> 开发者定义的 prop 名称往往是技术术语（如 `throttle`、`debounceDelay`），但 Builder 是业务人员。metadata.json 中 `label` 字段使用 Builder 能理解的平实中文，系统默认填充以下映射。开发者可在元数据编辑面板中覆盖。

| 技术 prop 名 | 默认 Builder 标签 | 说明 |
|-------------|------------------|------|
| `throttle` | "防重复点击间隔" | 避免 Builder 不理解"节流" |
| `debounceDelay` | "搜索延迟" | 避免 Builder 不理解"防抖" |
| `confirmText` | "确认提示文字" | 表达"点击后会弹出什么确认文字" |
| `loading` | "加载中状态" | 表达"操作进行中时按钮的表现" |
| `animation` | "动画效果" | 表达"组件出现/消失时的动效" |
| `duration` | "显示时长" | 表达"组件显示多久后自动消失" |
| `disabled` | "禁用" | 直接易懂 |
| `visible` | "显示/隐藏" | 直接易懂 |
| `ripple` | "点击波纹效果" | 表达"点击时是否有波纹扩散" |
| `variant` | "样式变体" | 表达"组件的外观风格" |
| `size` | "尺寸" | 直接易懂 |
| `fullWidth` | "撑满宽度" | 比"全宽"更口语化 |
| `placeholder` | "占位提示文字" | 比"占位符"更易懂 |

**标签设计原则**：
- 使用动词/短句而非单一名词（如"防重复点击间隔"而非"节流"）
- 疑问式 Tooltip：hover 时显示一句完整的解释，如"设置两次点击之间至少间隔多少毫秒，防止用户误点多次"
- 数值型 prop 显示单位（如 `500 ms`、`3 秒`），帮助 Builder 理解量级

### 3.2 属性面板按"使用频率"分层

属性面板默认只展示**高频属性**（前 3-4 个），其余折叠到"更多设置 ▼"区域：

| 组件 | 高频属性（默认展开） | 更多设置（折叠） |
|------|-------------------|----------------|
| Button | label、variant、disabled | throttle、confirmText、loading、ripple、size、fullWidth |
| Input | placeholder、type | validation 相关 |
| Card | title | — |
| List | title | pageSize |
| Modal | title | animation、duration |
| Form | submitLabel | validateOn、showErrors |

> 折叠/展开状态由每个 prop 的 `section: 'basic'` vs `section: 'interactive'` 控制——`section: 'interactive'` 的 prop 默认折叠。Builder 点击"更多设置 ▼"展开全部。

**Form↔Input 集成机制**：
- Form 通过 `FormContext.Provider` 向下传递 `{ values, errors, registerField, updateField }`
- Input 组件通过 `useOptionalFormContext()` 尝试获取 Context（若不在 Form 内则返回 null，正常独立运行）
- Input 在 `onMount` 时调用 `registerField(name, initialValue, rules)` 注册到 Form
- Input 在 `onChange` 时调用 `updateField(name, value)` 实时更新 Form 的值
- Form 提交时遍历所有注册字段执行校验，通过后触发 `onSubmit({ values })`

**Input clearable 交互**：
- 当 `clearable: true` 且输入框有内容时，右侧显示 ✕ 清除按钮
- 点击清除按钮将值设为空字符串并同步更新 Form 上下文

---

## 4. 组件注册表 (ComponentRegistry)

### 4.1 API

```typescript
class ComponentRegistry {
  register(componentId: string, meta: ComponentMeta, render: ComponentRenderFn): void
  registerSource(componentId: string, sourceFiles: { [filepath: string]: string }): void  // 注册 TSX/CSS/JSON 源文件，用于导出时提取源码
  get(componentId: string): { meta, render } | null
  getMeta(componentId: string): ComponentMeta | null
  getRender(componentId: string): ComponentRenderFn | null
  getSource(componentId: string): { [filepath: string]: string } | null  // 获取组件源文件（导出引擎使用）
  list(): Array<{ componentId, meta }>
}
```

### 4.2 运行时加载

1. 应用加载 → 读取 `dependencies.json`：
   ```json
   { "appId": "app-xxx", "dependencies": [
     { "componentId": "builtin-button", "version": "1.0.0", "installedAt": "...", "safetyStatus": "safe" }
   ]}
   ```
2. 并行加载所有依赖组件的 ESM bundle
3. `import()` 加载入口 → 注册到 Component Map
4. 画布渲染时从 Map 查找 → `React.createElement`

---

## 5. 组件市场

### 5.1 市场主页

- 搜索栏（组件名/描述/标签，debounce 300ms）
- 分类导航：data-display / form-input / feedback / navigation / container / integration
- 排序：最新 / 最受欢迎 / 最高评分 / 最近更新
- 筛选：免费/付费、信任等级 (T0-T3)

### 5.2 组件详情页

1. 顶部概览（图标 + 名称 + 版本 + 开发者 + 评分 + 价格）
2. 动态预览区（iframe Demo）
3. Props 列表（自动从 metadata 渲染）
4. Events 列表
5. 使用示例 / 更新日志
6. 评论区域（评分统计 + 评论列表）
7. 操作：安装到应用 / 收藏 / 举报

### 5.3 评分系统

- 四维度评分（1-5 星）：功能完整性 / 易用性 / 性能 / 文档质量
- 仅已安装 ≥ 7 天的 Builder 可评论
- 开发者可回复评论

### 5.4 组件面板排序与视图 🟡 P1

组件面板支持多种排序方式：

- 默认排序：按分类分组，同分类内按使用频率降序
- 最近使用置顶：最近 10 次拖拽的组件自动排在最前
- 按名称排序（A-Z）
- 视图切换：列表视图（默认）/ 图标网格视图
- 面板顶部"收藏"Tab + "全部"Tab 切换

### 5.5 组件面板悬停预览 🟢 P2

鼠标悬停组件面板中的组件项时显示大尺寸预览：

- 延迟 500ms 后在鼠标旁弹出 200×150 的组件渲染预览浮层
- 预览展示组件在默认 props 下的外观
- 快速移开鼠标后浮层消失（100ms 淡出）

### 5.6 组件收藏与最近使用 🟡 P1

> 原标记为 P2，审查后升级为 P1。原因：Builder 在 6 个内置组件中可能频繁使用其中 2-3 个。没有收藏/最近使用会导致每次拖拽都要在面板中定位，随着组件安装增多愈发低效。

Builder 可收藏常用组件，组件面板顶部显示"收藏"和"最近使用"分组：

- 组件详情页和面板中提供收藏 ⭐ 按钮
- 收藏的组件在面板顶部独立分组展示
- "最近使用"自动记录最近 10 次拖拽的组件
- 收藏数据存储在用户级别（跨应用）

### 5.5 组件安装前兼容性检查 🔵 V1.1

安装组件时自动执行兼容性检查：

- 检查 `peerDependencies` 与当前应用已安装组件的依赖冲突
- 不兼容时弹出具体冲突信息（"此组件需要 React 18，你的应用使用 React 19"）
- 提供"仍然安装"选项（标记为有风险）
- 检查组件 `minWidth/minHeight` 是否适配当前设备预设

**评分对搜索排序的影响**：
- 默认排序综合考虑：评分(0.4) + 安装量归一化(0.3) + 最近更新时效(0.15) + 审核通过率(0.15)
- 新上架组件获得 7 天"新品"标签和搜索加权

---

## 6. 组件版本管理

- 语义化版本（MAJOR.MINOR.PATCH）
- 平台自动对比新旧 metadata → 不兼容强制 MAJOR
- 安装时锁定版本，不自动升级
- Builder 手动选择升级，升级时检测 props 兼容性

### 6.1 依赖冲突检测

- `peerDependencies` 声明宿主依赖
- 安装时校验与宿主版本兼容性 → 不兼容阻止安装
- MVP 中所有组件为平台预置，版本硬编码

---

## 7. 组件上传与安全审核

### 7.1 上传包结构

```
my-component-v1.0.0.zip
├── dist/ (index.js + index.d.ts + style.css)
├── metadata.json
├── preview.png (800×600)
├── demo.json
├── CHANGELOG.md
└── demo/ (可选)
```

### 7.1.1 demo.json 规范

> `demo.json` 定义组件的示例 props，用于市场详情页的实时预览。每个组件上传时必填。

```json
{
  "default": {
    "label": "点击我",
    "variant": "primary",
    "disabled": false
  },
  "examples": [
    {
      "name": "主要按钮",
      "props": { "label": "提交", "variant": "primary" }
    },
    {
      "name": "禁用状态",
      "props": { "label": "已禁用", "disabled": true }
    },
    {
      "name": "危险操作",
      "props": { "label": "删除", "variant": "danger", "confirmText": "确定要删除吗？" }
    }
  ]
}
```

- `default`：组件在详情页预览区的默认 props
- `examples`：可选，多组预设供 Builder 在详情页快速切换预览
- `examples[].name`：预设名称，显示在下拉选择器中
- `examples[].props`：该预设对应的 props 值

**自动生成**：开发者上传组件时，系统从 metadata.json 的 `propsSchema.*.default` 自动生成 `demo.json` 的 `default` 部分。开发者可在元数据编辑面板中补充 `examples`。

### 7.2 安全扫描（6 项）

1. ESLint 安全规则（no-eval, no-new-func）
2. npm audit 依赖漏洞检查
3. 网络访问检查（fetch/XMLHttpRequest/axios）
4. DOM 操作检查（innerHTML/document.write）
5. 存储访问检查（localStorage/cookie）
6. 产物大小检查（> 500KB 警告）

### 7.3 信任等级

| 等级 | 标识 | 安全策略 |
|------|------|---------|
| T0 未审核 | 🔴 | iframe + sandbox + 严格 CSP |
| T1 基础审核 | 🟡 | iframe + sandbox (放宽 CSP) |
| T2 已审计 | 🟢 | Shadow DOM（仅样式隔离） |
| T3 平台自研 | 🔵 | 直接注入主渲染树 |

**白名单开发者标准**（免人工审计直接上架为 T2）：
- 已通过至少 3 个组件的 T2 审计
- 在平台累计至少 6 个月的活跃开发记录
- 无安全违规记录
- 平台审核委员会投票通过（2/3 多数）

### 7.4 安全熔断

- 管理员标记组件为"危险" → 所有使用该组件的应用立即阻断
- 通知系统联动（站内通知 + 邮件）
- 构建者 N 天内替换（默认 7 天），逾期应用自动下线

---

## 8. 交互模式自动识别引擎

### 8.1 12 种检测规则

系统扫描源码识别交互模式，自动标注 `section: 'interactive'`：

| # | 代码特征 | 自动标注 |
|---|---------|---------|
| 1 | `setTimeout` 在事件处理中 | throttle |
| 2 | `debounce`/`throttle` 调用 | debounceDelay |
| 3 | `window.confirm(...)` | confirmText |
| 4 | `useState(loading)` + 条件渲染 | loading |
| 5 | className 含 `animate-*` | animation |
| 6 | `useState(visible/open/show)` | visible |
| 7 | `useEffect` + `setTimeout` 清理 | duration |
| 8 | `useRef(Date.now())` 时间比较 | throttle |
| 9 | `disabled` prop 控制事件 | disabled |
| 10 | `<input>` + onChange | onChange 事件源 |
| 11 | `useCallback` 包裹事件处理 | 事件处理器标注 |
| 12 | `useMemo/useEffect` deps 含 props | 交互依赖 |

### 8.2 实现策略

| 阶段 | 方案 | 准确率 |
|------|------|--------|
| MVP | 正则 + 启发式规则 | 65-75% |
| V1.1 | TypeScript Compiler API (ts-morph) | 85-95% |
| V2.0 | LLM 辅助分析 | 90%+ |

---

## 9. 组件测试框架 🔵 V1.1

| 工具 | 用途 |
|------|------|
| `renderTest(props[])` | 批量渲染组件并截图对比 |
| `eventTest(eventName, payload)` | 触发事件并验证 payload |
| `metadataValidate()` | 比对源码与 metadata 一致性 |

---

## 10. 引用计数与删除保护 🔵 V1.1

- `component_installs` 表统计引用数
- 下架前展示"被 X 个应用使用"
- 超过阈值（10 个应用）需二次确认
- CDN 产物保留 12 个月（非安全原因下架）

## 11.5 开发者组件组合（Portfolio）管理 🔴 MVP

> 开发者可能拥有多个组件（5+），需要一个集中的管理视图。

**开发者组件列表**（入口：工具栏 [开发者] → 我的组件）：

```
┌──────────────────────────────────────────────────────────────┐
│ 🔧 我的组件                                    [+ 新建组件]   │
├──────────────────────────────────────────────────────────────┤
│  筛选：[全部 ▾] [开发中] [已上架] [审核中] [已拒绝] [已废弃]  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 🟢 数据表格 Pro  v2.1.0  ·  T2 已审计  ·  ¥29.9       │  │
│  │ 安装 1,234 · 评分 4.5 · 本月收入 ¥3,200               │  │
│  │ [编辑] [查看详情] [版本管理] [分析] [废弃]             │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 🟡 搜索框增强  v1.0.0  ·  T1 基础审核  ·  免费        │  │
│  │ 安装 89 · 评分 4.0 · 本月收入 —                       │  │
│  │ [编辑] [查看详情] [版本管理] [申请 T2 审计]            │  │
│  └────────────────────────────────────────────────────────┘  │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 📝 图表组件  v0.1.0  ·  开发中  ·  未上架              │  │
│  │ [继续编辑] [上传到市场] [删除]                         │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

**每个组件卡片信息**：组件名称 + 版本 + 信任等级 + 价格 + 安装量 + 评分 + 本月收入 + 快捷操作

**组件废弃流程**（开发者主动废弃）：
1. 开发者在组件管理页点击"废弃"
2. 弹出确认框：展示当前使用该组件的应用数量 + 替代组件输入框
3. 确认废弃 → 组件在市场中标记为"已废弃"（不主动下架，已安装应用不受影响）
4. metadata.json 中 `deprecated.alternative` 自动填充
5. 开发者可选择在 N 天后完全下架（N 默认 90 天，给 Builder 足够替换时间）
6. 下架后 CDN 产物保留 12 个月

**所有权转移**（V1.1）：开发者可将组件所有权转移给另一个开发者（需双方确认）。转移后：原开发者的收益记录保留，新产生的收益归属新开发者。

---

## 12. 组件开发 IDE（开发者模式）🔴 MVP

### 12.0 开发者首次使用引导

> 开发者（Developer）角色同样是平台的用户。从 Builder 视角切换到开发者视角时，需要清晰的路径指引。

**进入开发者模式**：
- 工具栏 [开发者] 按钮（Builder 编辑器的工具栏中）
- 首次点击 → 弹出简短引导：
  ```
  🔧 欢迎进入开发者模式
  在这里你可以编写和预览组件代码
  
  ┌─ 左边：代码编辑器 ──────────────────┐
  │ Component.tsx  ← 组件代码           │
  │ metadata.json  ← 组件元数据（属性/事件）│
  │ style.css      ← 组件样式           │
  └────────────────────────────────────┘
  ┌─ 右边：实时预览 ────────────────────┐
  │ 组件在画布中的实时渲染效果           │
  └────────────────────────────────────┘
  
  💡 写好组件后点击 [注册到面板] 即可在当前应用的搭建器中使用
     （仅 Builder 角色可见，如需上架市场需注册为开发者）
  
  [开始编码] [了解更多]
  ```
- 之后点击 [开发者] 直接进入 IDE，不再显示引导

**开发者 ↔ Builder 双模式切换**：
- [开发者] 按钮 → 进入 IDE 模式
- [返回搭建] 按钮 → 回到 Builder 画布
- 切换时保留各自的状态（IDE 中的代码不丢失，画布中的编辑不丢失）
- 快捷键 `Ctrl+Shift+D` 在两种模式间切换

### 12.1 概述

工具栏 [开发者] 按钮切换到 VS Code 式 IDE，提供组件编码和预览环境。

### 12.2 IDE 布局

```
┌──────────────────────────────────────────────────┐
│ [返回搭建] | 🔧 开发者模式 | [组件名] | 刷新预览 导出│
├────────────────────────────┬─────────────────────┤
│ [Component.tsx][metadata]  │                     │
│ [style.css]                │    实时预览区        │
│                            │                     │
│  CodeMirror 6 编辑器       │   组件渲染效果       │
│  暗色主题                  │                     │
│  TSX/JSON/CSS 语法高亮     │                     │
│                            │                     │
└────────────────────────────┴─────────────────────┘
```

### 12.3 功能

| 功能 | 说明 |
|------|------|
| 代码编辑 | CodeMirror 6，支持 TSX/JSON/CSS，暗色 oneDark 主题 |
| 文件标签 | 3 个标签：Component.tsx / metadata.json / style.css |
| 实时预览 | 右侧预览区渲染组件效果，"刷新预览"按钮更新 |
| 导出组件 | 打包为 JSON 文件下载（含全部源码和元数据） |
| 自动保存 | 代码自动保存到 localStorage，刷新不丢失 |
| 双模式切换 | [开发者] ↔ [返回搭建] 一键切换 |

**浏览器 IDE 已知限制（MVP）**：

| 限制 | 说明 | 解决方式 |
|------|------|---------|
| 无 npm 包管理 | CodeMirror 不提供包安装能力，组件仅可使用全局可用的 React API | CLI 工具（V1.1）支持 `platform-cli init` 在本地创建完整 npm 项目 |
| 单文件组件 | 组件代码须写在单个 Component.tsx 中，不支持拆分为多个文件 | V1.1 支持多文件标签；CLI 本地开发无此限制 |
| 无 TypeScript 编译 | CodeMirror 提供语法高亮但不编译 TS，`new Function()` 执行编译后的 JS | IDE 中勾选"编译检查"触发服务端 tsc 校验（V1.1） |
| 无外部依赖 | 不支持 `import` 非平台预置的 npm 包 | 组件在 `peerDependencies` 中声明、平台统一提供运行时依赖 |
| 无单元测试 | 浏览器环境不支持运行测试框架 | 通过"预览"手动验证；CLI `platform-cli test`（V1.1） |

> **建议**：简单组件（≤ 200 行、无外部依赖）适合在浏览器 IDE 中开发。复杂组件推荐使用 CLI 工具本地开发，然后上传到平台。

### 12.4 IDE → 市场上架流程

IDE 中开发的组件进入市场上架有明确的流程通道：

```
IDE 编码 → "注册到面板"(本地可用)
    │
    ├─ 当前用户为开发者角色 → 工具栏出现 [上传到市场] 按钮
    │    ├─ 点击 → 后端自动打包 ZIP（源码 + 产物 + metadata.json + 截图）
    │    ├─ 进入 F4.6 安全扫描流程（ESLint/npm audit/网络/DOM/存储检查 6 项）
    │    ├─ 扫描通过 → 组件以 T1 状态上架
    │    ├─ 扫描拒绝 → 列出问题，开发者修复后重试
    │    └─ T2 白名单开发者 → 可免扫描直接以 T2 上架
    │
    └─ 当前用户为 Builder 角色 → IDE 中的组件仅在本地可用，
       无法进入市场（需注册为开发者，见 F6 角色权限）
```

**"注册到面板"vs"上传到市场"的区别**：
| 动作 | 效果 | 范围 | 需要 |
|------|------|------|------|
| 注册到面板 | IDE 中的组件出现在当前应用的搭建器面板中 | 仅当前应用 | 无（IDE 内直接操作） |
| 上传到市场 | 组件上架到组件市场，所有 Builder 可搜索安装 | 全平台 | 开发者角色 + 安全扫描通过 |

### 12.5 "浏览市场"按钮 MVP 行为

> MVP 阶段组件市场（E7）尚未实现。左侧面板底部的"浏览市场"按钮在 MVP 中点击后弹出模态框，展示 6 个预置组件的列表（含名称、图标、描述），Builder 可一键安装到当前应用。V1.1 阶段按钮跳转到完整的组件市场主页。

| 功能 | MVP | V1.1+ |
|------|-----|-------|
| 6 个预置组件 (T3) | ✅ | — |
| metadata.json + ComponentRegistry | ✅ | — |
| Props 动态表单渲染 | ✅ | — |
| runtimeBehavior 声明 | ✅ | — |
| 交互模式自动识别 (正则) | ✅ | — |
| 组件安装（dependencies.json） | ✅ | — |
| 版本锁定 | ✅ | — |
| 市场浏览与搜索 | ✅ | — |
| 组件详情页 | ✅ | — |
| 第三方上传与安全扫描 | ❌ | V1.1 |
| 支付/分账 (Stripe Connect) | ❌ | V1.1 |
| 评分与评论 | ❌ | V1.1 |
| 版本升级 + 冲突检测 | ❌ | V1.1 |
| CLI 开发工具 | ❌ | V1.1 |
| SDK 测试框架 | ❌ | V1.1 |
| 引用计数 + 删除保护 | ❌ | V1.1 |
| 安全熔断 | ❌ | V1.1 |
| 组件卸载清理 | ✅ | — |

### 12.6 组件卸载清理流程 🔴 MVP

Builder 从应用的 `dependencies.json` 中卸载一个组件时：

1. 检查当前画布是否使用了该组件 → 统计使用该 `componentId` 的节点数量
2. 如果有使用中的实例：
   - 弹出确认弹窗："此组件在画布中有 N 个实例，卸载后将全部变为不可用占位符。确定卸载？"
   - 确认后：所有实例渲染为"组件已卸载"占位符（保留原位置和尺寸）
   - 所有涉及该组件的连接线变灰（显示"已断开"标签）
3. 如果无使用中的实例：
   - 直接卸载，无确认弹窗
   - 组件从左侧面板移除
4. 卸载后：`component_installs` 表记录 `uninstalled_at` 时间戳（软删除）
5. Builder 可随时重新安装（之前的实例位置保留，重新安装后恢复渲染）

| 安全熔断 | ❌ | V1.1 |

---

### 12.7 CHANGELOG 格式规范

开发者上传组件时可选附带 CHANGELOG.md。平台推荐使用 [Keep a Changelog](https://keepachangelog.com/) 格式：

```markdown
# Changelog

## [1.2.0] - 2026-05-01
### Added
- 新增 `pageSize` prop，支持分页控制
### Changed
- `onProductSelect` 事件的 payload 新增 `productName` 字段
### Fixed
- 修复首次渲染时列表为空的白屏问题

## [1.1.0] - 2026-04-15
### Added
- 新增 `loading` prop，支持加载状态
```

- 平台从 CHANGELOG.md 自动解析并渲染在组件详情页的"更新日志"区域
- MAJOR 版本升级时，开发者应额外提供**迁移指南**（Migration Guide）

### 12.8 MAJOR 版本迁移指南

当组件发布 MAJOR 版本（不兼容变更）时，开发者应在 CHANGELOG.md 中增加 `### Migration Guide` 段落：

```markdown
## [2.0.0] - 2026-06-01
### Breaking Changes
- `onSelect` 事件重命名为 `onProductSelect`
- `columns` prop 从 `string[]` 改为 `ColumnConfig[]`

### Migration Guide
#### 从 v1.x 升级到 v2.0.0
1. 将所有 `onSelect` 替换为 `onProductSelect`
2. `columns: ["名称", "价格"]` 改为 `columns: [{ key: "name", label: "名称" }, { key: "price", label: "价格" }]`
```

- MAJOR 版本发布时平台强制要求填写 `Breaking Changes`（否则无法发布）
- 迁移指南为可选项（强烈建议）
- Builder 在升级到 MAJOR 版本时，平台弹出迁移指南（如果开发者提供了）

### 12.9 预览图生成工具

`preview.png`（800×600）为上传必填项。开发者可通过以下方式创建：
- **平台截图工具**（MVP）：IDE 预览区提供"📸 截图"按钮 → 自动截取当前预览效果 → 裁剪为 800×600 → 下载
- **手动上传**：开发者自行设计并上传 PNG
- **自动生成**（V1.1）：上传时平台自动渲染组件默认 props → 截图 → 生成 preview.png

### 12.10 开发者收益与税务

**收益结构**：
- 组件售价 - 平台佣金（20%）= 开发者净收入
- 退款：Builder 购买后 7 天内可申请退款（需满足：未在已发布应用中使用该组件）
- 退款发生后，开发者收益中扣除对应金额

**提现规则**：
- 最低提现金额：¥100
- 结算周期：T+7（Stripe 标准结算）
- 提现方式：Stripe Connect → 开发者绑定的银行账户
- 提现记录：历史提现金额 / 时间 / 状态

**税务（V1.1）**：
- 中国境内开发者：平台代扣代缴增值税及附加（如适用）
- 境外开发者：通过 Stripe Connect 自行处理税务
- 平台提供年度收入汇总报表（V1.1）

### 12.11 开发者支持渠道

- **MVP**：平台文档中心（静态帮助文档）+ 开发者 FAQ
- **V1.1**：开发者社区论坛 + 工单系统
- **V1.1**：组件开发最佳实践指南 + 示例组件仓库

### 12.12 开发者分析面板

每个组件的分析页面提供：
- 安装量趋势（按日/周/月）
- 活跃安装量（过去 30 天在应用中被使用的安装）
- 卸载量 + 卸载率
- 详情页 PV + 安装转化率
- 评分分布 + 评论数趋势
- Props 使用分布（哪些 props 被 Builder 修改最多，V1.1 需要匿名遥测）
- 卸载率异常升高时平台推送通知

### 12.13 开发者与 Builder 沟通渠道（V1.1）

> 当前开发者与使用其组件的 Builder 之间缺乏直接沟通渠道。Builder 遇到问题只能通过评论反馈，开发者无法主动联系。

- **组件更新公告**：开发者发布新版本时，可附带更新公告（Release Notes），平台自动通知所有使用该组件的 Builder
- **问题反馈渠道**：Builder 在组件详情页可提交"使用问题"（非公开，仅开发者可见），开发者可在后台回复
- **邮件通知**（V1.1）：开发者可选择在 Builder 提交问题时接收邮件通知

### 12.14 组件灰度发布（V2.0）

> 开发者发布 MAJOR 新版本时可选择灰度发布——先让 5% 的 Builder 看到更新提示，验证无问题后再全量推送。

- 灰度比例可配置（5%/25%/50%/100%）
- 灰度期间监控新版本安装后的卸载率——若异常升高则自动暂停灰度
- 灰度 Builder 按应用 ID 哈希分配（确保同一应用始终在同一组）

### 12.15 组件 Fork（V1.1）

开源组件（MIT/Apache-2.0/GPL-3.0）支持 Fork：
- 开发者在组件详情页点击"Fork"→ 创建该组件的副本到自己名下
- Fork 后的组件独立管理（版本号重置为 0.1.0，信任等级重置为 T0）
- Fork 来源自动记录在 metadata.json 中（`forkedFrom: "cmp-xxx"`）
- 原开发者收到"你的组件被 Fork"通知
- 闭源组件（Proprietary）不支持 Fork

### 12.14 多开发者协作（V2.0）

> MVP/V1.1 中每个组件仅一个开发者（Owner）。V2.0 引入协作者机制。

---

## 版本历史

---

## 版本历史

| 版本 | 日期 | 修改内容 |
|------|------|---------|
| V1.0 | 2026-05-01 | 从主 PRD V1.8 提取组件系统与市场相关内容，独立成文 |
| V1.1 | 2026-05-01 | 审查修订：字段参考表补充 9 个缺失字段；dependencies.json 补充 safetyStatus；信任等级增加白名单开发者标准；评分增加搜索排序公式 |
| V1.2 | 2026-05-01 | 第五轮审查修订：与主 PRD V1.9 同步 |
| V1.3 | 2026-05-01 | 第六轮审查修订：Form↔Input 集成机制完善（React Context 自动注册）；Input clearable 交互说明 |
| V1.4 | 2026-05-01 | 第九轮功能补充：新增组件收藏与最近使用、组件安装前兼容性检查章节 |
| V1.5 | 2026-05-01 | 第十一轮功能补充：新增组件面板排序与视图、悬停预览章节 |
| V1.6 | 2026-05-02 | 第二十七轮开发者模式：新增 §12 组件开发 IDE（CodeMirror 编辑器+三文件标签+实时预览+导出组件 JSON）；工具栏 [开发者] 按钮切换双模式 |
