# 企业AI转型一站式平台 — 开发过程文档

> 项目路径：`/Users/helenzhang/Helen/claudecode/ai-transform-platform/`
> 创建日期：2026-03-20
> 开发方法论：Spec Driven Development (SDD)

---

## 目录

1. [Step 1: 场景分析 & 用户故事](#step-1-场景分析--用户故事)
2. [Step 2: 原型设计](#step-2-原型设计)
3. [Step 3: 技术架构设计](#step-3-技术架构设计)
4. [Step 4: 开发规格说明 (Spec)](#step-4-开发规格说明-spec)
5. [Step 5: 实现](#step-5-实现)
6. [Step 6: 测试](#step-6-测试)

---

## Step 1: 场景分析 & 用户故事

### 1.1 目标用户画像

| 角色 | 描述 | 核心需求 |
|------|------|----------|
| **产品经理 (PM)** | 正在经历AI转型的传统PM，希望了解AI如何赋能产品工作 | 了解AI工具、学习新工作流、找到成长路径 |
| **技术负责人 (Tech Lead)** | 关注AI如何融入研发全流程 | 全局视角看AI在各阶段的应用 |
| **企业管理者** | 评估AI转型的整体方案 | 端到端的AI转型路线图 |
| **开发工程师** | 关注架构、测试、流水线的AI辅助 | 具体AI工具推荐和实践指南 |

### 1.2 核心场景 (Scenarios)

#### 场景 S1：首页浏览 — 了解全局
```
作为一个 企业管理者，
我想要 在首页看到一张端到端的AI转型全景图，
以便于 快速理解AI转型覆盖的所有阶段和关键环节。

验收标准：
- 首页展示一张交互式流程图，包含 Discover → Define → Design → Deliver 四大阶段
- 流程图下方展示架构分析、测试、流水线等其他阶段
- 每个阶段节点可点击，跳转到对应详情页
- 节点 hover 时有高亮效果，引导用户点击
```

#### 场景 S2：需求分析探索 — 产品经理成长
```
作为一个 产品经理，
我想要 看到需求分析阶段中 AI 如何辅助每个子阶段（探索、定义、设计、交付），
以便于 了解我可以用哪些AI工具提升工作效率。

验收标准：
- 需求分析总览页展示4个子阶段卡片
- 每个子阶段有独立详情页，包含3-4个AI能力卡片
- 每个能力卡片描述功能、AI辅助方式、推荐工具
- 子阶段间可通过 Tab 导航快速切换
```

#### 场景 S3：探索发现阶段 — 深入了解
```
作为一个 产品经理，
我想要 了解"探索发现"阶段中 AI 就绪度评估、KPI分解、客户旅程分析等具体能力，
以便于 在实际项目中应用这些 AI 辅助方法。

验收标准：
- 展示 AI就绪度评估、KPI分解树、客户旅程分析、场景优先级评估 4个能力
- 每个能力有图标、标题、详细描述、AI辅助要点、推荐工具
- 页面有返回按钮和子阶段 Tab 导航
```

#### 场景 S4：定义阶段 — 用户研究与产品定位
```
作为一个 产品经理，
我想要 了解"定义"阶段中 AI 如何辅助用户调研、Persona创建和产品价值定位，
以便于 快速完成产品前期的用户研究工作。

验收标准：
- 展示 AI用户调研、Persona创建、产品价值定位、需求优先级 4个能力
- 每个能力卡片有完整的功能描述和AI应用场景
```

#### 场景 S5：设计阶段 — 体验设计与MVP
```
作为一个 产品经理，
我想要 了解"设计"阶段中 AI 如何辅助用户体验地图、故事地图和MVP工具选择，
以便于 快速完成产品设计和原型验证。

验收标准：
- 展示 用户体验地图、用户故事地图、MVP工具、原型设计 4个能力
- 提供具体的AI工具推荐
```

#### 场景 S6：交付阶段 — 敏捷管理
```
作为一个 产品经理/Tech Lead，
我想要 了解"交付"阶段中 AI 如何辅助敏捷管理、版本规划和用户反馈分析，
以便于 提升交付效率和质量。

验收标准：
- 展示 敏捷交付管理、滚动版本规划、用户反馈分析、度量与复盘 4个能力
```

#### 场景 S7：AI工具推荐 — 工具选型
```
作为一个 产品经理/开发者，
我想要 按类别浏览AI工具推荐（AI IDE、UI构建、全栈构建、AI Agent等），
以便于 根据自己的需求选择合适的AI工具。

验收标准：
- 工具按类别分组展示
- 每个工具有名称、类别标签、简介
- 支持按类别筛选
```

#### 场景 S8：占位页面 — 预览即将推出的内容
```
作为一个 用户，
我想要 在架构分析、测试、流水线页面看到即将推出的内容预览，
以便于 了解平台的完整愿景。

验收标准：
- 每个占位页面有 "即将推出" 标识
- 展示预览卡片（带模糊遮罩）列出即将包含的内容
- 可返回首页
```

#### 场景 S9：导航体验 — 全站浏览
```
作为一个 用户，
我想要 通过顶部导航栏快速跳转到任意页面，
以便于 高效浏览平台内容。

验收标准：
- 顶部固定导航栏，包含所有一级页面入口
- 当前页面对应的导航项高亮
- 需求分析导航支持下拉子菜单
- 所有页面都有返回首页的路径
```

### 1.3 用户旅程图

```
用户打开首页
    │
    ├─ 浏览 Hero 区域 → 了解平台定位
    │
    ├─ 查看交互式流程图
    │   │
    │   ├─ 点击 "探索 Discover" → 进入探索发现详情页
    │   │   ├─ 浏览 AI就绪度评估 / KPI分解 / 客户旅程 / 场景优先级
    │   │   ├─ 点击 Tab 切换到其他子阶段
    │   │   └─ 点击返回 → 回到需求分析总览 或 首页
    │   │
    │   ├─ 点击 "定义 Define" → 进入定义详情页
    │   ├─ 点击 "设计 Design" → 进入设计详情页
    │   ├─ 点击 "交付 Deliver" → 进入交付详情页
    │   │
    │   ├─ 点击 "架构分析" → 进入占位页（Coming Soon）
    │   ├─ 点击 "测试" → 进入占位页（Coming Soon）
    │   └─ 点击 "流水线" → 进入占位页（Coming Soon）
    │
    ├─ 通过顶部导航
    │   ├─ "需求分析" → 需求分析总览页 → 子阶段详情
    │   ├─ "AI工具" → 工具推荐页（分类浏览）
    │   └─ 其他导航项 → 对应页面
    │
    └─ 浏览 PM 成长路径 → 了解转型阶段
```

---

## Step 2: 原型设计

### 2.1 首页原型 (Home Page)

```
┌─────────────────────────────────────────────────────────────────┐
│ ▣ AI转型平台    首页  需求分析▾  架构分析  测试  流水线  AI工具  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│              ✦ 企业AI转型一站式平台                              │
│              从需求到交付，AI赋能软件研发全生命周期                │
│              [开始探索]   [了解更多]                              │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────┐    ┌──────┐    ┌──────┐    ┌──────┐                   │
│  │  4   │    │  20+ │    │  6   │    │  30+ │                   │
│  │ 核心  │    │ AI能力│    │ 阶段  │    │ AI工具│                  │
│  │ 阶段  │    │  项   │    │ 覆盖  │    │ 推荐  │                  │
│  └──────┘    └──────┘    └──────┘    └──────┘                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ─── AI 赋能软件研发全生命周期 ───                                │
│                                                                 │
│  需求分析阶段（DT + AGILE + LEAN）                               │
│                                                                 │
│  ┌──────────┐  ──→  ┌──────────┐  ──→  ┌──────────┐  ──→  ┌──────────┐
│  │ 探索      │       │ 定义      │       │ 设计      │       │ 交付      │
│  │ Discover  │       │ Define    │       │ Design    │       │ Deliver   │
│  │           │       │           │       │           │       │           │
│  │ ◉就绪评估 │       │ ◉用户调研 │       │ ◉体验地图 │       │ ◉敏捷管理 │
│  │ ◉KPI分解  │       │ ◉Persona │       │ ◉故事地图 │       │ ◉版本规划 │
│  │ ◉客户旅程 │       │ ◉价值定位 │       │ ◉MVP工具  │       │ ◉反馈分析 │
│  │ ◉场景评估 │       │ ◉需求优先 │       │ ◉原型设计 │       │ ◉度量复盘 │
│  └──────────┘       └──────────┘       └──────────┘       └──────────┘
│                                                                 │
│  其他阶段                                                       │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐    │
│  │ 🏗 架构分析     │  │ 🧪 测试        │  │ 🚀 流水线      │    │
│  │   Coming Soon  │  │   Coming Soon  │  │   Coming Soon  │    │
│  └────────────────┘  └────────────────┘  └────────────────┘    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  © 2026 AI转型一站式平台                                        │
└─────────────────────────────────────────────────────────────────┘
```

### 2.2 需求分析总览页原型

```
┌─────────────────────────────────────────────────────────────────┐
│ ▣ AI转型平台    首页  需求分析▾  架构分析  测试  流水线  AI工具  │
├─────────────────────────────────────────────────────────────────┤
│  ← 返回首页                                                     │
│                                                                 │
│              AI赋能产品需求全生命周期管理                         │
│              从探索发现到交付运营，AI助力每一步                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────┐      │
│  │ 🔍 探索发现 Discover     │  │ 🎯 定义 Define           │      │
│  │                         │  │                         │      │
│  │ • AI就绪度评估          │  │ • AI用户调研            │      │
│  │ • KPI分解树             │  │ • AI Persona创建        │      │
│  │ • 客户旅程分析          │  │ • 产品价值定位          │      │
│  │ • 场景优先级评估        │  │ • 需求优先级分析        │      │
│  │                         │  │                         │      │
│  │         [探索详情 →]     │  │         [探索详情 →]     │      │
│  └─────────────────────────┘  └─────────────────────────┘      │
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────┐      │
│  │ ✏️ 设计 Design           │  │ 🚀 交付 Deliver          │      │
│  │                         │  │                         │      │
│  │ • 用户体验地图          │  │ • 敏捷交付管理          │      │
│  │ • 用户故事地图          │  │ • 滚动版本规划          │      │
│  │ • MVP工具               │  │ • 用户反馈分析          │      │
│  │ • 原型设计              │  │ • 度量与复盘            │      │
│  │                         │  │                         │      │
│  │         [探索详情 →]     │  │         [探索详情 →]     │      │
│  └─────────────────────────┘  └─────────────────────────┘      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PM 成长路径                                                    │
│                                                                 │
│  ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐            │
│  │传统PM  │──→│AI辅助PM│──→│AI原生PM│──→│AI战略PM│            │
│  │        │   │        │   │        │   │        │            │
│  │需求文档│   │AI写PRD │   │AI驱动  │   │AI产品  │            │
│  │手动分析│   │AI分析  │   │自动化  │   │战略    │            │
│  └────────┘   └────────┘   └────────┘   └────────┘            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.3 需求子阶段详情页原型（以 Discover 为例）

```
┌─────────────────────────────────────────────────────────────────┐
│ ▣ AI转型平台    首页  需求分析▾  架构分析  测试  流水线  AI工具  │
├─────────────────────────────────────────────────────────────────┤
│  ← 返回需求分析                                                 │
│                                                                 │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐          │
│  │▌Discover │ │  Define  │ │  Design  │ │ Deliver  │          │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘          │
│                                                                 │
│  探索发现 Discover                                              │
│  AI帮助你发现真正的问题和机会                                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌────────────────────────────┐  ┌────────────────────────────┐│
│  │ 📊 AI就绪度评估            │  │ 🎯 KPI分解树               ││
│  │                            │  │                            ││
│  │ 评估组织的AI成熟度，        │  │ AI辅助将战略目标逐层分解    ││
│  │ 从数据、技术、人才、流程    │  │ 为可执行的KPI指标体系       ││
│  │ 等维度进行全面诊断          │  │                            ││
│  │                            │  │ AI辅助要点：               ││
│  │ AI辅助要点：               │  │ • 自动识别KPI关联关系       ││
│  │ • 自动生成评估问卷          │  │ • 智能建议指标权重          ││
│  │ • 智能分析评估结果          │  │ • 自动生成分解树图          ││
│  │ • 生成改进建议路线图        │  │                            ││
│  │                            │  │ 推荐工具:                  ││
│  │ 推荐工具:                  │  │ [Claude] [ChatGPT]         ││
│  │ [Claude] [Notion AI]       │  │                            ││
│  └────────────────────────────┘  └────────────────────────────┘│
│                                                                 │
│  ┌────────────────────────────┐  ┌────────────────────────────┐│
│  │ 🗺 客户旅程分析             │  │ ⚖ 场景优先级评估           ││
│  │                            │  │                            ││
│  │ AI映射客户全触点旅程，      │  │ 基于影响力和可行性对       ││
│  │ 识别痛点和改进机会          │  │ AI应用场景进行智能排序      ││
│  │                            │  │                            ││
│  │ AI辅助要点：               │  │ AI辅助要点：               ││
│  │ • 自动提取用户反馈中的      │  │ • 多维度评分矩阵           ││
│  │   触点和情感              │  │ • 自动计算ROI预估           ││
│  │ • 智能识别关键MOT          │  │ • 生成优先级排序建议        ││
│  │ • 生成旅程地图可视化        │  │                            ││
│  │                            │  │ 推荐工具:                  ││
│  │ 推荐工具:                  │  │ [Claude] [Miro AI]         ││
│  │ [Claude] [Figma AI]        │  │                            ││
│  └────────────────────────────┘  └────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.4 AI工具推荐页原型

```
┌─────────────────────────────────────────────────────────────────┐
│ ▣ AI转型平台    首页  需求分析▾  架构分析  测试  流水线  AI工具  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│              AI工具推荐                                          │
│              精选AI工具，赋能研发全流程                           │
│                                                                 │
│  [全部] [AI IDE] [UI构建] [全栈构建] [AI Agent] [需求] [设计]   │
│                                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ ⌨ Cursor     │ │ ⌨ Windsurf  │ │ ⌨ Trae       │            │
│  │ ┄┄┄┄┄┄┄┄┄┄  │ │ ┄┄┄┄┄┄┄┄┄┄  │ │ ┄┄┄┄┄┄┄┄┄┄  │            │
│  │ AI IDE       │ │ AI IDE       │ │ AI IDE       │            │
│  │ AI-first     │ │ Codeium的    │ │ 字节跳动的   │            │
│  │ 代码编辑器   │ │ AI编辑器     │ │ AI编辑器     │            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│                                                                 │
│  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐            │
│  │ 🎨 V0        │ │ ⚡ Bolt      │ │ ❤ Lovable    │            │
│  │ ┄┄┄┄┄┄┄┄┄┄  │ │ ┄┄┄┄┄┄┄┄┄┄  │ │ ┄┄┄┄┄┄┄┄┄┄  │            │
│  │ UI构建       │ │ UI构建       │ │ UI构建       │            │
│  │ Vercel的AI   │ │ StackBlitz   │ │ AI驱动的     │            │
│  │ UI生成器     │ │ AI全栈构建   │ │ 应用构建器   │            │
│  └──────────────┘ └──────────────┘ └──────────────┘            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### 2.5 占位页面原型（以架构分析为例）

```
┌─────────────────────────────────────────────────────────────────┐
│ ▣ AI转型平台    首页  需求分析▾  架构分析  测试  流水线  AI工具  │
├─────────────────────────────────────────────────────────────────┤
│  ← 返回首页                                                     │
│                                                                 │
│              🏗 架构分析                                         │
│              AI驱动的架构设计与分析                               │
│              ┌──────────────┐                                   │
│              │  即将推出 🔒  │                                   │
│              └──────────────┘                                   │
│                                                                 │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐         │
│  │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │         │
│  │ ░ DDD建模  ░░ │ │ ░ 架构图生成░░│ │ ░ 类图分析 ░░ │         │
│  │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │         │
│  │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │ │ ░░░░░░░░░░░░░ │         │
│  └───────────────┘ └───────────────┘ └───────────────┘         │
│                                                                 │
│  ┌───────────────┐                                              │
│  │ ░░░░░░░░░░░░░ │                                              │
│  │ ░ API设计  ░░ │                                              │
│  │ ░░░░░░░░░░░░░ │                                              │
│  │ ░░░░░░░░░░░░░ │                                              │
│  └───────────────┘                                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Step 3: 技术架构设计

### 3.1 整体架构

```
┌─────────────────────────────────────────────────────────┐
│                    index.html (单文件)                    │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │   <style>    │  │    <body>     │  │   <script>    │  │
│  │              │  │              │  │               │  │
│  │ CSS变量      │  │ Header/Nav   │  │ 数据常量      │  │
│  │ Reset        │  │ Page容器×10  │  │ 页面路由      │  │
│  │ 组件样式     │  │ Footer       │  │ 事件处理      │  │
│  │ 动画         │  │              │  │ 动画控制      │  │
│  │ 响应式       │  │              │  │               │  │
│  └─────────────┘  └──────────────┘  └───────────────┘  │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3.2 页面路由架构

```
路由系统：SPA 模式（基于 display:none/block 切换）

页面容器 ID 映射：
├── home-page                    ← 首页
├── requirements-page            ← 需求分析总览
├── requirements-discover-page   ← 探索发现
├── requirements-define-page     ← 定义
├── requirements-design-page     ← 设计
├── requirements-deliver-page    ← 交付
├── architecture-page            ← 架构分析（占位）
├── testing-page                 ← 测试（占位）
├── pipeline-page                ← 流水线（占位）
└── tools-page                   ← AI工具推荐

导航关系：
首页 ─→ 各阶段详情页
需求分析总览 ─→ 4个子阶段页
子阶段页 ─→ 彼此Tab切换
所有页 ─→ 首页（返回按钮/Logo）
```

### 3.3 组件树

```
App
├── ProgressBar          (滚动进度条)
├── Header
│   ├── Logo             (点击回首页)
│   ├── Nav
│   │   ├── NavItem      (普通导航项)
│   │   └── NavDropdown  (需求分析下拉菜单)
│   └── CTAButton        (开始探索)
├── HomePage
│   ├── HeroSection      (标题 + 描述 + CTA)
│   ├── StatsStrip       (数字统计)
│   ├── FlowDiagram      (交互式流程图 ★核心★)
│   │   ├── DiagramNode  ×4 (Discover/Define/Design/Deliver)
│   │   ├── SVGConnectors (连接线动画)
│   │   └── SDLCBadges   ×3 (架构/测试/流水线)
│   └── Footer
├── RequirementsPage
│   ├── PhaseHero
│   ├── PhaseCardGrid    ×4 卡片
│   └── PMRoadmap        (成长路径)
├── RequirementsSubPage  ×4 (Discover/Define/Design/Deliver)
│   ├── BackButton
│   ├── SubPhaseTabs     (4个Tab)
│   ├── SubPhaseHero
│   ├── CapabilityCardGrid
│   │   └── CapabilityCard ×4
│   │       ├── Icon + Title
│   │       ├── Description
│   │       ├── AIPoints (AI辅助要点)
│   │       └── ToolBadges (推荐工具)
│   └── Footer
├── ToolsPage
│   ├── ToolsHero
│   ├── CategoryFilter   (分类筛选)
│   └── ToolCardGrid
│       └── ToolCard     (名称/类别/描述)
├── PlaceholderPage      ×3 (架构/测试/流水线)
│   ├── PlaceholderHero  (阶段色渐变 + Coming Soon)
│   └── BlurredCardGrid  (模糊预览卡片)
└── Footer
```

### 3.4 数据模型

```javascript
// 阶段配色
PHASE_COLORS = {
  discover: { primary, light, gradient },
  define:   { primary, light, gradient },
  design:   { primary, light, gradient },
  deliver:  { primary, light, gradient }
}

// 能力数据
CAPABILITIES = {
  discover: [{ id, icon, title, description, aiPoints[], tools[] }],
  define:   [...],
  design:   [...],
  deliver:  [...]
}

// 工具数据
TOOLS = [{ name, category, description, icon }]

// PM成长路径
PM_PATHWAY = [{ level, title, skills[], tools[] }]
```

### 3.5 交互设计

```
1. 流程图节点交互：
   hover → translateY(-6px) + glow shadow + 其他节点 opacity:0.6
   click → hideAll() + showPage(targetPage)

2. Tab导航交互：
   click tab → 切换子阶段页面，Tab高亮更新

3. 工具筛选交互：
   click category → 过滤显示对应类别的工具卡片

4. 返回导航：
   子页面返回按钮 → 父级页面
   Logo点击 → 首页

5. 滚动动画：
   IntersectionObserver → 元素进入视口时 fadeInUp 动画

6. 导航高亮：
   showPage() 时更新 nav-link.active 状态
```

---

## Step 4: 开发规格说明 (Spec)

### Spec 4.1: CSS 设计系统

```
文件位置：index.html <style> 块

CSS变量定义：
  背景色：--bg (#0B0F1A), --surface (#141824), --panel (#1C2133)
  边框：--border (#2A3048)
  阶段色：--discover (#C4956A), --define (#8B7355), --design (#A0845C), --deliver (#6B5B4A)
  其他阶段：--arch (#5B8DEF), --test (#45D483), --pipeline (#FF8A5C)
  文字：--text (#E8ECF4), --text2 (#B0B8CC), --muted (#6B7494)

字体：
  主字体：'Plus Jakarta Sans', 'Noto Sans SC', sans-serif
  等宽：'JetBrains Mono', monospace

圆角：卡片 12px, 按钮 8px, 标签 100px
阴影：0 2px 16px rgba(0,0,0,0.3)
毛玻璃：backdrop-filter: blur(16px) saturate(160%)

动画：
  @keyframes fadeInUp: 0%{opacity:0;translateY(20px)} → 100%{opacity:1;translateY(0)}
  @keyframes pulse: 呼吸灯效果
  @keyframes flowDash: 连接线虚线流动
```

### Spec 4.2: Header 组件

```
结构：
  <header>
    <a class="logo" onclick="goHome()">
      <div class="logo-icon">AI</div>
      <div class="logo-text">
        <span class="logo-name">AI转型平台</span>
        <span class="logo-sub">ENTERPRISE AI TRANSFORMATION</span>
      </div>
    </a>
    <nav>
      <a class="nav-link active" onclick="goHome()">首页</a>
      <div class="nav-item has-dropdown">
        <a class="nav-link">需求分析</a>
        <div class="dropdown">
          <a onclick="showPage('requirements')">总览</a>
          <a onclick="showPage('requirements-discover')">探索发现</a>
          <a onclick="showPage('requirements-define')">定义</a>
          <a onclick="showPage('requirements-design')">设计</a>
          <a onclick="showPage('requirements-deliver')">交付</a>
        </div>
      </div>
      <a class="nav-link" onclick="showPage('architecture')">架构分析</a>
      <a class="nav-link" onclick="showPage('testing')">测试</a>
      <a class="nav-link" onclick="showPage('pipeline')">流水线</a>
      <a class="nav-link" onclick="showPage('tools')">AI工具</a>
    </nav>
  </header>

样式：
  sticky top:0, z-index:100
  背景: rgba(11,15,26,0.93) + backdrop-filter
  高度: 66px
  Logo-icon: 36x36, 渐变背景
  nav-link: hover变亮, active带底色
  dropdown: 绝对定位, 下方展开
```

### Spec 4.3: 首页流程图

```
结构：
  <section class="diagram-section">
    <h2>AI赋能软件研发全生命周期</h2>
    <p>点击各阶段节点，了解AI如何辅助实施</p>
    <div class="diagram-container">
      <div class="diagram-flow">
        <!-- 4个阶段节点 -->
        <div class="diagram-node" data-phase="discover" onclick="showPage('requirements-discover')">
          <div class="node-header" style="background:var(--discover)">
            <span>Discover</span>
          </div>
          <div class="node-title">探索发现</div>
          <ul class="node-items">
            <li><span class="ai-dot"></span>AI就绪度评估</li>
            <li><span class="ai-dot"></span>KPI分解树</li>
            <li><span class="ai-dot"></span>客户旅程分析</li>
            <li><span class="ai-dot"></span>场景优先级评估</li>
          </ul>
        </div>
        <!-- 连接箭头 (CSS ::after) -->
        <!-- Define, Design, Deliver 同构 -->
      </div>
      <!-- SDLC其他阶段 -->
      <div class="sdlc-row">
        <div class="sdlc-badge" onclick="showPage('architecture')">架构分析 <span class="soon">Soon</span></div>
        <div class="sdlc-badge" onclick="showPage('testing')">测试 <span class="soon">Soon</span></div>
        <div class="sdlc-badge" onclick="showPage('pipeline')">流水线 <span class="soon">Soon</span></div>
      </div>
    </div>
  </section>

交互规格：
  - 节点 hover: translateY(-6px), box-shadow加强（使用阶段色glow）
  - 节点间箭头: CSS伪元素绘制，或SVG path
  - 节点 click: 跳转到对应详情页
  - SDLC badge hover: 轻微上浮
```

### Spec 4.4: 需求分析子阶段详情页

```
通用结构（4个子页面共用模式）：
  <div id="requirements-{phase}-page" style="display:none">
    <!-- 返回 + Tab导航 -->
    <div class="sub-nav-bar">
      <button onclick="showPage('requirements')">← 返回需求分析</button>
      <div class="sub-tabs">
        <button class="{active if current}" onclick="showPage('requirements-discover')">探索发现</button>
        <button onclick="showPage('requirements-define')">定义</button>
        <button onclick="showPage('requirements-design')">设计</button>
        <button onclick="showPage('requirements-deliver')">交付</button>
      </div>
    </div>
    <!-- Hero -->
    <div class="sub-hero" style="border-color:var(--{phase})">
      <h1>{阶段中文名} {阶段英文名}</h1>
      <p>{阶段描述}</p>
    </div>
    <!-- 能力卡片网格 -->
    <div class="capability-grid">
      <div class="capability-card">
        <div class="cap-icon">{icon}</div>
        <h3>{能力名称}</h3>
        <p class="cap-desc">{详细描述}</p>
        <div class="cap-ai-points">
          <h4>AI辅助要点</h4>
          <ul>
            <li>{要点1}</li>
            <li>{要点2}</li>
            <li>{要点3}</li>
          </ul>
        </div>
        <div class="cap-tools">
          <span class="tool-badge">{工具名}</span>
          ...
        </div>
      </div>
      <!-- 重复4个卡片 -->
    </div>
  </div>

数据定义（每个子阶段4个能力卡片）：

Discover:
  1. AI就绪度评估 | 📊 | 评估组织AI成熟度... | [自动生成评估问卷, 智能分析评估结果, 生成改进建议路线图] | [Claude, Notion AI]
  2. KPI分解树 | 🎯 | AI辅助将战略目标逐层分解... | [自动识别KPI关联关系, 智能建议指标权重, 自动生成分解树图] | [Claude, ChatGPT]
  3. 客户旅程分析 | 🗺 | AI映射客户全触点旅程... | [自动提取用户反馈触点, 智能识别关键MOT, 生成旅程地图可视化] | [Claude, Figma AI, Miro AI]
  4. 场景优先级评估 | ⚖ | 基于影响力和可行性智能排序... | [多维度评分矩阵, 自动计算ROI预估, 生成优先级排序建议] | [Claude, Notion AI]

Define:
  1. AI用户调研 | 👥 | AI生成访谈指南和问卷... | [自动生成访谈提纲, 智能分析访谈记录, 提取关键洞察] | [Claude, 讯飞听见]
  2. AI Persona创建 | 🧑 | 基于调研数据自动生成用户画像... | [自动聚类用户特征, 生成可视化Persona, 识别用户行为模式] | [Claude, ChatGPT]
  3. 产品价值定位 | 💎 | AI辅助构建价值主张画布... | [竞品自动分析, 差异化要素识别, 价值主张文案生成] | [Claude, Perplexity]
  4. 需求优先级分析 | 📋 | AI辅助需求排序和取舍... | [RICE评分自动化, 需求依赖关系分析, 版本规划建议] | [Claude, Linear, Notion AI]

Design:
  1. 用户体验地图 | 🗺 | AI生成端到端用户体验地图... | [自动识别体验触点, 生成情感曲线, 标记改进机会点] | [Claude, Figma AI]
  2. 用户故事地图 | 📖 | AI辅助构建用户故事地图... | [自动生成用户活动分组, 智能拆分用户故事, 建议故事优先级] | [Claude, Miro AI]
  3. MVP工具推荐 | 🛠 | AI辅助功能优先级排序和MVP定义... | [MoSCoW分析自动化, 最小功能集建议, 快速验证方案] | [V0, Bolt, Lovable]
  4. 原型设计 | ✏ | AI辅助快速生成交互原型... | [自然语言生成UI, 智能组件推荐, 设计规范检查] | [V0, Figma AI, Galileo AI]

Deliver:
  1. 敏捷交付管理 | 🏃 | AI赋能敏捷开发流程... | [Sprint规划AI辅助, 智能任务分配, 风险预警] | [Jira AI, Linear]
  2. 滚动版本规划 | 📅 | AI辅助制定版本路线图... | [自动关联需求与版本, 智能调整发版节奏, 依赖冲突检测] | [Claude, Linear]
  3. 用户反馈分析 | 💬 | AI分析用户反馈数据... | [情感分析自动化, 需求聚类和趋势, 优先级建议] | [Claude, MonkeyLearn]
  4. 度量与复盘 | 📈 | AI驱动的交付度量和复盘... | [自动生成度量报告, 智能识别瓶颈, 改进建议] | [Claude, Notion AI]
```

### Spec 4.5: AI工具推荐页

```
结构：
  <div id="tools-page">
    <div class="tools-hero">
      <h1>AI工具推荐</h1>
      <p>精选AI工具，赋能研发全流程</p>
    </div>
    <div class="tools-filter">
      <button class="filter-btn active" data-cat="all">全部</button>
      <button class="filter-btn" data-cat="ai-ide">AI IDE</button>
      <button class="filter-btn" data-cat="ui-builder">UI构建</button>
      ...
    </div>
    <div class="tools-grid" id="toolsGrid">
      <!-- JS动态渲染 -->
    </div>
  </div>

工具数据：
  { name: 'Cursor',   cat: 'ai-ide',      desc: 'AI-first代码编辑器，深度集成AI辅助编程' }
  { name: 'Windsurf', cat: 'ai-ide',      desc: 'Codeium出品的AI编辑器，智能代码生成' }
  { name: 'Trae',     cat: 'ai-ide',      desc: '字节跳动的AI编辑器，中文友好' }
  { name: 'V0',       cat: 'ui-builder',  desc: 'Vercel出品的AI UI生成器' }
  { name: 'Bolt',     cat: 'ui-builder',  desc: 'StackBlitz的AI全栈构建工具' }
  { name: 'Lovable',  cat: 'ui-builder',  desc: 'AI驱动的应用构建器' }
  { name: 'Same.new', cat: 'fullstack',   desc: 'AI克隆和生成全栈应用' }
  { name: 'Replit',   cat: 'fullstack',   desc: 'AI Agent驱动的在线IDE' }
  { name: 'Claude',   cat: 'ai-agent',    desc: 'Anthropic的AI助手，强大的分析推理能力' }
  { name: 'ChatGPT',  cat: 'ai-agent',    desc: 'OpenAI的AI助手，广泛的应用场景' }
  { name: 'Notion AI',cat: 'pm-tool',     desc: 'AI增强的知识管理和项目管理' }
  { name: 'Linear',   cat: 'pm-tool',     desc: '现代化的项目管理工具' }
  { name: 'Figma AI', cat: 'design',      desc: 'AI增强的设计协作工具' }
  { name: 'Galileo AI',cat:'design',      desc: 'AI驱动的UI设计生成' }

筛选逻辑：
  click filter-btn → 遍历工具卡片 → 匹配 data-cat 则 display:flex, 否则 display:none
  'all' → 全部显示
```

### Spec 4.6: 占位页面

```
3个页面共用模板，区别在于：阶段色、标题、预览卡片内容

架构分析 (--arch #5B8DEF):
  预览卡片: [DDD领域建模, 架构图自动生成, 类图智能分析, API设计助手]

测试 (--test #45D483):
  预览卡片: [测试用例AI生成, API自动化测试, UI自动化测试, 性能测试分析]

流水线 (--pipeline #FF8A5C):
  预览卡片: [CI/CD智能配置, 部署策略优化, 监控告警AI, AI代码审查]

每个卡片结构：
  <div class="preview-card">
    <div class="preview-blur"></div>  <!-- 毛玻璃遮罩 -->
    <div class="preview-lock">🔒</div>
    <h3>{功能名称}</h3>
    <p>{简要描述}</p>
  </div>
```

### Spec 4.7: JavaScript 路由系统

```javascript
const PAGES = [
  'home', 'requirements',
  'requirements-discover', 'requirements-define',
  'requirements-design', 'requirements-deliver',
  'architecture', 'testing', 'pipeline', 'tools'
];

function showPage(pageId) {
  // 1. 隐藏所有页面
  PAGES.forEach(id => {
    document.getElementById(id + '-page').style.display = 'none';
  });
  // 2. 显示目标页面
  document.getElementById(pageId + '-page').style.display = '';
  // 3. 更新导航高亮
  updateNav(pageId);
  // 4. 滚动到顶部
  window.scrollTo({ top: 0, behavior: 'instant' });
}

function goHome() { showPage('home'); }

function updateNav(pageId) {
  // 移除所有active
  document.querySelectorAll('.nav-link').forEach(el => el.classList.remove('active'));
  // 根据pageId设置对应nav active
  const navMap = {
    'home': 0,
    'requirements': 1, 'requirements-discover': 1,
    'requirements-define': 1, 'requirements-design': 1, 'requirements-deliver': 1,
    'architecture': 2, 'testing': 3, 'pipeline': 4, 'tools': 5
  };
  const idx = navMap[pageId];
  document.querySelectorAll('.nav-link')[idx]?.classList.add('active');
}
```

### Spec 4.8: 响应式设计

```css
/* 平板 */
@media (max-width: 960px) {
  header { padding: 0 24px; }
  .diagram-flow { grid-template-columns: repeat(2, 1fr); }
  .capability-grid { grid-template-columns: 1fr; }
}

/* 手机 */
@media (max-width: 768px) {
  nav { display: none; }  /* 需要汉堡菜单 */
  .diagram-flow { grid-template-columns: 1fr; }
  .hero h1 { font-size: 28px; }
  .stats-strip { grid-template-columns: repeat(2, 1fr); }
}
```

---

## Step 5: 实现

> 实现记录将在编码过程中实时更新。

### 5.1 实现清单

- [ ] 创建 index.html 文件骨架
- [ ] 实现 CSS 设计系统（变量、Reset、基础样式）
- [ ] 实现 Header + 导航
- [ ] 实现首页 Hero + 统计数字
- [ ] 实现交互式流程图
- [ ] 实现需求分析总览页
- [ ] 实现 Discover 子阶段页
- [ ] 实现 Define 子阶段页
- [ ] 实现 Design 子阶段页
- [ ] 实现 Deliver 子阶段页
- [ ] 实现 PM 成长路径
- [ ] 实现 AI 工具推荐页
- [ ] 实现 架构分析占位页
- [ ] 实现 测试占位页
- [ ] 实现 流水线占位页
- [ ] 实现 JavaScript 路由 + 交互
- [ ] 实现响应式设计
- [ ] 实现动画效果

### 5.2 实现记录

*(编码过程中更新)*

---

## Step 6: 测试

### 6.1 测试用例

| ID | 场景 | 操作 | 预期结果 |
|----|------|------|----------|
| T1 | 首页加载 | 打开 index.html | 显示Hero、统计数字、流程图 |
| T2 | 流程图点击-Discover | 点击 Discover 节点 | 跳转到探索发现详情页 |
| T3 | 流程图点击-Define | 点击 Define 节点 | 跳转到定义详情页 |
| T4 | 流程图点击-Design | 点击 Design 节点 | 跳转到设计详情页 |
| T5 | 流程图点击-Deliver | 点击 Deliver 节点 | 跳转到交付详情页 |
| T6 | 流程图点击-架构 | 点击架构分析 badge | 跳转到架构占位页 |
| T7 | 流程图点击-测试 | 点击测试 badge | 跳转到测试占位页 |
| T8 | 流程图点击-流水线 | 点击流水线 badge | 跳转到流水线占位页 |
| T9 | 导航-需求分析下拉 | hover/click需求分析 | 显示下拉菜单 |
| T10 | Tab切换 | 在Discover页点击Define tab | 切换到定义详情页 |
| T11 | 返回按钮 | 在子页面点击返回 | 返回需求分析总览 |
| T12 | Logo返回 | 点击Logo | 返回首页 |
| T13 | AI工具筛选 | 点击"AI IDE"分类 | 仅显示AI IDE类工具 |
| T14 | 占位页显示 | 进入架构分析页 | 显示Coming Soon + 模糊卡片 |
| T15 | 响应式-平板 | 窗口960px | 流程图2列，卡片单列 |
| T16 | 响应式-手机 | 窗口768px | 流程图单列，导航收起 |
| T17 | 节点hover | hover流程图节点 | 节点上浮+发光 |
| T18 | 滚动进度条 | 页面滚动 | 顶部进度条更新 |

### 6.2 测试结果

*(测试过程中更新)*

---

## 附录

### A. 参考网站
- https://www.ai4pm.space/pathway — PM成长路径参考
- https://www.ai4pm.space/toolmap — AI工具地图参考
- https://www.ai4pm.space/mvptools — MVP工具参考
- https://www.ai4pm.xyz/ — AI4PM主站
- https://www.aipair.space/ — 产品经理AI搭子

### B. 配色参考
基于 DT+AGILE+LEAN 流程图的棕色/大地色调设计系统
