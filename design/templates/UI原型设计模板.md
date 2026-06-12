# [模块/页面名称] — UI 原型与界面设计文档

> **版本**: v1.0
> **编写人**: [作者]
> **审核人**: [审核人]
> **日期**: [YYYY-MM-DD]
> **状态**: 草稿 / 评审中 / 已批准

---

## 0. 方法论说明（团队约定）

本模板采用 **「可交接原型（图片或 HTML）+ 设计 token + 规格说明」** 的 AI 辅助界面设计方式。
这是当前（2025–2026）在 Spec-Driven Development（规格驱动开发）+ AI 编码代理（如 Claude Code）
场景下最主流的做法。原型既可以是设计师产出的 **PNG/设计稿**，也可以是 **自包含单文件 HTML**——
两者都作为可交接的事实来源入库。

核心理念：**原型本身就是可执行、可交接的产物**，与代码、规格放在同一仓库中演进，而不是
停留在静态设计稿或外部工具里。设计交接不是「文件传递」，而是「关于布局逻辑与交互行为的沟通」。

> 当前业界主流工具/工作流对比见第 2 节；本项目默认走「HTML 原型 → AI 编码代理实现」这条
> 零工具依赖的路径，团队已具备 `brainstorming` skill 中的可视化原型能力可直接复用。

---

## 1. 引言

### 1.1 编写目的

定义 [模块/页面名称] 的界面布局、交互流程、视觉规范与可交接原型，作为前端开发与设计评审的依据。

### 1.2 背景与范围

| 项目 | 说明 |
|------|------|
| 模块名称 | |
| 涉及页面 | |
| 目标用户 | |
| 技术栈 | React 18 + Ant Design 5 / Vue 3 + Element Plus |
| 关联文档 | PRD、前端详细设计、API 契约 |

### 1.3 参考文档

| 文档 | 说明 |
|------|------|
| PRD | 产品需求文档 |
| 前端详细设计 | 组件/状态/路由设计 |
| 后端 API 契约 | 接口字段与数据结构 |

---

## 2. 业界主流方式对比（选型参考）

> 内容综合自公开资料并经改写以符合授权要求。Content was rephrased for compliance with licensing restrictions.

| 工具 / 方式 | 定位 | 适用场景 | 说明 |
|------------|------|----------|------|
| [Claude Design](https://www.animaapp.com/blog/ai-design-en/claude-design-review-features-pros-cons-and-best-alternatives/) | 对话式生成原型/设计系统 | 从想法到可交接设计 | 填补「有想法」到「有可让工程师/AI 实现的设计」之间的空档 |
| [v0 (Vercel)](https://www.figma.com/resource-library/vibe-coding-tools/) | 文本生成可运行前端 | 想要真实可跑的应用而非静态稿 | 直接产出 React/Tailwind 代码 |
| Lovable / Bolt | AI 优先的应用构建器 | 实时生成可工作原型 | 适合快速验证完整流程 |
| [Figma Make](https://www.headway.io/blog/building-prototypes-faster-with-ai-tools-for-designers) | 设计稿转交互原型 | 团队已重度使用 Figma | 自然语言驱动，设计师可控性强 |
| Google Stitch / Uizard | 低保真线框与流程 | 早期线框、信息架构 | 快速出框架，不追求精细视觉 |
| **单文件 HTML 原型（本项目默认）** | 零依赖、可交接、随代码演进 | 规格驱动 + AI 编码代理 | 原型即产物，直接交给编码代理实现 |

**结论与本项目推荐：**

- 早期发散、概念选择 → 用 `brainstorming` skill 的可视化原型（HTML 片段，浏览器内对比选项）
- 正式模块设计 → 产出**单文件自包含 HTML 原型**（见第 4 节），随本文档入库
- 实现阶段 → 由 AI 编码代理（Claude Code）将 HTML 原型映射到 AntD/Element Plus 组件

---

## 3. 信息架构与页面流

### 3.1 页面清单

| 页面 | 路由 | 说明 | 权限 |
|------|------|------|------|
| 列表页 | /xxx | 数据列表 | 登录用户 |
| 详情页 | /xxx/:id | 查看详情 | 登录用户 |
| 表单页 | /xxx/edit | 新建/编辑 | 管理员 |

### 3.2 页面跳转流

```mermaid
flowchart LR
    List[列表页] -->|点击行| Detail[详情页]
    List -->|新建| Form[表单页]
    Detail -->|编辑| Form
    Form -->|保存成功| List
```

---

## 4. 界面原型

### 4.1 低保真线框（ASCII，快速沟通用）

```
┌─────────────────────────────────────────────┐
│ 页面标题                          [+ 新建]    │
├─────────────────────────────────────────────┤
│ [关键词____] [状态 ▾] [查询] [重置]            │
├─────────────────────────────────────────────┤
│ | 名称   | 状态 | 创建时间   | 操作        |  │
│ | xxxxx  | 启用 | 2026-01-01 | 编辑 · 删除 |  │
│ | xxxxx  | 停用 | 2026-01-02 | 编辑 · 删除 |  │
├─────────────────────────────────────────────┤
│              共 100 条   < 1 2 3 … 10 >       │
└─────────────────────────────────────────────┘
```

### 4.2 高保真原型（可交接产物）

> **原型来源有两种，二选一即可：**
> - **A. 已有原型图**：直接使用设计稿/Figma 导出的 **PNG/JPG** 等图片。归档到 `prototypes/` 即可，无需再写 HTML。
> - **B. 无现成原型**：用**自包含单文件 HTML**（内联 CSS，双击可开）作为交接事实来源。
>
> 两种都需入库，作为与 AI 编码代理交接的「事实来源」。

**原型文件位置**：`design/prototypes/[模块名].<html|png|jpg>`（多图时建子目录 `prototypes/[模块名]/`）

**若选 B，最小 HTML 骨架示例**（复制到 `.html` 文件即可）：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <title>[模块名] 原型</title>
  <style>
    :root {
      --color-primary: #1677ff;      /* 主色，对应 AntD/Element 主题色 */
      --color-success: #52c41a;
      --color-danger:  #ff4d4f;
      --color-border:  #d9d9d9;
      --color-text:    #1f1f1f;
      --color-text-2:  #8c8c8c;
      --space:         8px;          /* 间距基准，倍数使用 */
      --radius:        6px;
      --font: -apple-system, "Segoe UI", "Microsoft YaHei", sans-serif;
    }
    body { font-family: var(--font); color: var(--color-text); margin: 0; padding: 24px; background:#f5f5f5; }
    .page { background:#fff; border-radius: var(--radius); padding: 24px; max-width: 1080px; margin: 0 auto; }
    .toolbar { display:flex; gap: var(--space); align-items:center; margin-bottom: 16px; }
    .toolbar .spacer { flex:1; }
    input, select { padding: 6px 10px; border:1px solid var(--color-border); border-radius: var(--radius); }
    button { padding: 6px 14px; border:none; border-radius: var(--radius); cursor:pointer; }
    .btn-primary { background: var(--color-primary); color:#fff; }
    .btn-default { background:#fff; border:1px solid var(--color-border); }
    table { width:100%; border-collapse: collapse; }
    th, td { text-align:left; padding: 10px 12px; border-bottom:1px solid #f0f0f0; }
    th { color: var(--color-text-2); font-weight:500; }
    .tag { padding:2px 8px; border-radius: 10px; font-size:12px; }
    .tag-on  { background:#f6ffed; color:var(--color-success); }
    .tag-off { background:#fff1f0; color:var(--color-danger); }
    .pager { text-align:right; margin-top:16px; color: var(--color-text-2); }
  </style>
</head>
<body>
  <div class="page">
    <div class="toolbar">
      <h2 style="margin:0;">示例列表</h2>
      <span class="spacer"></span>
      <button class="btn-primary">+ 新建</button>
    </div>
    <div class="toolbar">
      <input placeholder="关键词" />
      <select><option>全部状态</option><option>启用</option><option>停用</option></select>
      <button class="btn-primary">查询</button>
      <button class="btn-default">重置</button>
    </div>
    <table>
      <thead><tr><th>名称</th><th>状态</th><th>创建时间</th><th>操作</th></tr></thead>
      <tbody>
        <tr><td>示例数据 A</td><td><span class="tag tag-on">启用</span></td><td>2026-01-01</td><td>编辑 · 删除</td></tr>
        <tr><td>示例数据 B</td><td><span class="tag tag-off">停用</span></td><td>2026-01-02</td><td>编辑 · 删除</td></tr>
      </tbody>
    </table>
    <div class="pager">共 100 条　&lt; 1 2 3 … 10 &gt;</div>
  </div>
</body>
</html>
```

> 提示：原型只表达**布局、结构、状态与交互意图**，不追求像素级精确。视觉细节由设计 token
> （第 5 节）统一约束，由编码代理映射到组件库主题。

---

## 5. 设计规范（Design Tokens）

以 token 形式定义，前端实现时映射到 Ant Design `theme.token` 或 Element Plus CSS 变量。

> **说明：下表为默认值，不是强制标准，可被覆盖。** 取值优先级：
> 1. **已有设计稿/PNG** — 从原型中提取真实色值、间距、字号，**不套用下表**
> 2. **项目已有主题配置** — 若前端已定义 AntD `theme.token` 或 Element Plus 变量覆盖，以项目配置为准
> 3. **以上都没有** — 才回退到下表默认值（即 Ant Design 5 默认主题）

### 5.1 颜色

| Token | 值 | 用途 |
|-------|-----|------|
| `color-primary` | #1677ff | 主色/主按钮/链接 |
| `color-success` | #52c41a | 成功/启用状态 |
| `color-warning` | #faad14 | 警告 |
| `color-danger` | #ff4d4f | 错误/删除/停用 |
| `color-text` | #1f1f1f | 正文 |
| `color-text-2` | #8c8c8c | 次要文字/占位 |
| `color-border` | #d9d9d9 | 边框/分隔线 |

### 5.2 间距与圆角

| Token | 值 | 说明 |
|-------|-----|------|
| `space` | 8px | 间距基准，使用其 1×/2×/3× 倍数 |
| `radius` | 6px | 通用圆角 |

### 5.3 字体与字号

| 场景 | 字号 | 字重 |
|------|------|------|
| 页面标题 | 20px | 600 |
| 区块标题 | 16px | 500 |
| 正文 | 14px | 400 |
| 辅助文字 | 12px | 400 |

---

## 6. 交互与状态设计

### 6.1 关键交互

| 交互 | 触发 | 反馈 |
|------|------|------|
| 查询 | 点击查询/回车 | 表格 loading → 刷新数据 |
| 删除 | 点击删除 | 二次确认弹窗 → 成功 toast |
| 提交表单 | 点击保存 | 字段校验 → 成功后关闭并刷新列表 |

### 6.2 页面状态清单（必须覆盖）

| 状态 | 设计要求 |
|------|----------|
| 加载中 | 骨架屏 / loading 指示 |
| 空数据 | 空状态插画 + 引导操作 |
| 加载失败 | 错误提示 + 重试按钮 |
| 无权限 | 跳转 403 或隐藏入口 |
| 表单校验失败 | 字段级标红 + 提示文案 |

---

## 7. 响应式与可访问性

- **断点**：桌面优先；≥1200 标准布局，<768 折叠侧边栏/表格横向滚动
- **可访问性（A11y）**：
  - [ ] 交互元素有可聚焦状态与键盘可达性
  - [ ] 颜色对比度满足 WCAG AA（正文 ≥ 4.5:1）
  - [ ] 表单控件有关联 `label`
  - [ ] 图标按钮提供 `aria-label`

> 注：完整的 WCAG 合规需通过辅助技术实测与专家评审，本清单仅为开发自查项。

---

## 8. 交付与验收

### 8.1 交付物清单

| 交付物 | 路径 |
|--------|------|
| 本设计文档 | `design/frontend/[模块名]UI设计.md` |
| 原型（HTML 或 PNG/JPG 图片） | `design/prototypes/[模块名].<html\|png\|jpg>` |
| 设计 token | 见第 5 节（或抽取为 `tokens.json`） |

### 8.2 验收标准

- [ ] 原型覆盖所有页面与第 6.2 节全部状态
- [ ] token 与组件库主题映射明确
- [ ] 交互流与 PRD 用例一致
- [ ] 通过设计评审（PR 评论确认）

---

## 附录：与 AI 编码代理的交接提示词（模板）

```
请基于以下产物实现 [模块名] 前端页面：
- 原型：design/prototypes/[模块名].html 或 [模块名].png（布局与交互的事实来源）
- 设计 token：见 UI 设计文档第 5 节，映射到 [Ant Design theme.token / Element Plus CSS 变量]
- API 契约：[接口文档路径]

要求：
1. 严格还原原型的布局结构与交互流程（图片原型按视觉还原，HTML 原型按结构还原）
2. 用 [Ant Design 5 / Element Plus] 组件实现，不要手写已有组件能覆盖的 UI
3. 覆盖全部页面状态（加载/空/错误/无权限/校验失败）
4. 遵循前端详细设计文档的目录结构与命名规范
```

### 变更记录

| 版本 | 日期 | 修改人 | 修改内容 | 审核人 |
|------|------|--------|----------|--------|
| v1.0 | | | 初始版本 | |
