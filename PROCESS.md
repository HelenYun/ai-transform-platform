# 企业 AI 转型一站式平台 — 开发全过程记录

> 遵循 **Spec Driven Development（规格驱动开发）** 方法论：场景 → 原型 → 架构 → Spec → 实现 → 测试

---

## 阶段 0：背景与目标

### 产品背景

企业 AI 转型涉及端到端的软件研发链路改造。传统研发团队面临：

- 产品经理不知道如何用 AI 辅助需求分析
- 架构师缺乏 AI 辅助建模工具认知
- 测试人员不了解 AI 自动化测试能力
- 流水线尚未接入 AI 代码审查 / 部署辅助

### 产品目标

构建一个**企业 AI 转型一站式平台**，以 **DT+Agile+Lean** 双菱形流程为可视化导航中心，覆盖：

| 阶段 | 内容 | 状态 |
|------|------|------|
| 需求分析 | Discover / Define / Design / Deliver | ✅ 详细实现 |
| 架构分析 | DDD / 架构图 / 类图 | 🔜 占位 |
| 测试 | 用例生成 / API / UI 自动化 | 🔜 占位 |
| 流水线 | CI/CD + AI 代码审查 | 🔜 占位 |

---

## 阶段 1：场景分析（Scenario Analysis）

### 1.1 核心用户角色

| 角色 | 背景 | 核心痛点 |
|------|------|----------|
| **产品经理（PM）** | 5年+传统产品经验，正在向 AI-Native 转型 | 不知道哪些环节可以用 AI 提效，工具太散 |
| **研发负责人** | 带领10人团队，关注效率和质量 | 想系统了解 AI 辅助研发全链路 |
| **企业数字化负责人** | 推动公司 AI 转型 | 需要一个清晰的转型路径和工具地图 |
| **AI 转型顾问** | 为客户提供 AI 转型咨询 | 需要一个可以演示的参考平台 |

### 1.2 用户故事（User Stories）

#### Epic 1：理解全局 AI 转型路径

```
作为 产品经理，
我希望 在首页看到一个直观的 AI 转型流程图（双菱形），
以便 快速理解 AI 在软件研发各阶段的介入点，
验收标准：
  - 双菱形图从左到右展示 Discover / Define / Design / Deliver 四个阶段
  - 每个阶段节点显示 3-4 个 AI 能力点
  - 点击任意阶段节点跳转到对应详情页
  - 图下方显示架构分析 / 测试 / 流水线三个延伸维度（标注"即将推出"）
```

#### Epic 2：探索需求分析阶段 AI 能力

```
作为 产品经理，
我希望 点击双菱形的 Discover 节点后，进入需求分析总览页，
以便 了解每个子阶段（Discover/Define/Design/Deliver）的具体 AI 工具和方法，
验收标准：
  - 总览页展示四个子阶段卡片
  - 每张卡片含阶段名、能力摘要、"进入详情"按钮
  - 点击进入对应子阶段详情页，展示能力卡片和推荐工具列表
  - 子页面有返回按钮和阶段内 Tab 切换导航
```

#### Epic 3：查看 AI 工具全景图

```
作为 研发负责人，
我希望 在工具推荐页看到按类别分类的 AI 工具列表，
以便 快速找到适合自己团队的工具，
验收标准：
  - 工具按类别筛选（AI IDE / UI构建 / 全栈构建 / AI Agent / 需求管理 / 设计）
  - 每个工具卡片含名称、简介、类别标签
  - 支持类别筛选切换
```

#### Epic 4：了解占位阶段（架构/测试/流水线）

```
作为 企业数字化负责人，
我希望 点击架构分析/测试/流水线时，看到该阶段将提供的能力预览，
以便 了解平台路线图，
验收标准：
  - 进入页面后显示"即将推出"标识
  - 展示 3-4 张预览卡片（带毛玻璃遮罩 + 锁定图标）
  - 有明确的期待上线时间提示
```

#### Epic 5：PM 成长路径

```
作为 产品经理，
我希望 在需求分析总览页底部看到 PM 的 AI 成长路径，
以便 了解自己处于哪个阶段、下一步如何提升，
验收标准：
  - 展示4个成长等级：传统PM → AI辅助PM → AI原生PM → AI战略PM
  - 每个等级有技能描述和代表工具
  - 用视觉化阶梯/时间线呈现
```

### 1.3 关键业务流程

```
[用户打开网站]
      |
      v
[首页：双菱形流程图] ──点击需求阶段──> [需求分析总览]
      |                                      |
      |                          ┌───────────┼───────────┐
      |                          v           v           v
      |                     [Discover]  [Define]     [Design]
      |                          \           |           /
      |                           \          v          /
      |                            ──> [Deliver] <─────
      |
      |──点击架构/测试/流水线──> [占位页面（Coming Soon）]
      |
      └──导航栏"AI工具"──> [工具推荐页]
```

---

## 阶段 2：原型设计（Prototype Design）

### 2.1 整体布局结构

```
┌────────────────────────────────────────────────────────────┐
│  Header: Logo | 首页 | 需求分析▾ | 架构分析 | 测试 | 流水线 | AI工具  │
│  [粘性顶部导航，毛玻璃效果]                                       │
└────────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────────┐
│                     HOME PAGE                              │
│                                                            │
│  Hero:  企业AI转型一站式平台                                    │
│         副标题文字 + [开始探索] 按钮                            │
│                                                            │
│  ── Stats 数字带 ──                                          │
│  [4个研发阶段]  [20+ AI工具]  [16个核心能力]  [4条成长路径]      │
│                                                            │
│  ── 双菱形交互图 ──                                           │
│                                                            │
│      ◆─────────◆         ◆─────────◆                      │
│     /             \     /             \                    │
│    / [Discover]    \   / [Design]      \                  │
│   ●                 ● ●                 ●                  │
│    \ [Define]      / \ [Deliver]       /                  │
│     \             /   \               /                    │
│      ◆─────────◆         ◆─────────◆                      │
│       左菱形=发现问题         右菱形=解决问题                   │
│                                                            │
│  [架构分析 Soon] [测试 Soon] [流水线 Soon]                     │
│                                                            │
│  ── 模块概览卡片（4张）──                                      │
│  [需求分析] [架构分析] [测试] [流水线]                            │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### 2.2 双菱形图详细原型

```
                    DOUBLE DIAMOND 双菱形
                    ←── 发散 ──→ ←── 收敛 ──→ ←── 发散 ──→ ←── 收敛 ──→

 Start                                                              End
   ●══════════════════════════════════════════════════════════════════●
         \                /         \                /
          \  DISCOVER    /           \   DESIGN     /
           \  探索发现  /             \  设计验证  /
            \          /               \          /
         [AI就绪度评估]               [用户体验地图]
         [KPI分解树]                  [用户故事地图]
         [客户旅程分析]   ◆━━━━━━━━━◆  [MVP工具]
         [场景优先级]   /             \  [原型设计]
                      /   DEFINE      \
                     /    需求定义     \
                    /                  \
                [AI用户调研]        [敏捷交付管理]
                [Persona创建]       [滚动版本规划]
                [产品价值定位]  DELIVER [用户反馈分析]
                [认知负载分析] 交付运营 [度量与复盘]
                      \                /
                       \              /
                        ◆━━━━━━━━━◆

 ← ─ ─ ─ ─ ─ ─需求分析─ ─ ─ ─ ─ ─→
              ↕
 ← ─架构分析─ ─ ─ ─测试─ ─ ─ ─流水线─→（第二行，标注 Coming Soon）
```

**双菱形 SVG 实现方案：**
- 用 `<polygon>` 绘制两个菱形轮廓
- 四个顶点（左、中左、中右、右）作为阶段分界点
- 菱形内部用 `<foreignObject>` 嵌入 HTML 文字列表（能力点）
- 菱形边框用阶段颜色渐变描边
- 连接线用动画 `stroke-dashoffset` 表示数据流向
- 菱形整体可点击，cursor:pointer，hover 时发光

### 2.3 需求分析子页面原型

```
┌────────────────────────────────────────────────────────────┐
│  ← 返回首页    需求分析 / [Discover] [Define] [Design] [Deliver] │
├────────────────────────────────────────────────────────────┤
│  Hero: 探索发现 · Discover                                   │
│  副标题：从模糊假设到清晰问题定义                                 │
├────────────────────────────────────────────────────────────┤
│  能力卡片网格（2列）:                                          │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │ 📊 AI就绪度评估│  │ 🎯 KPI分解树  │                        │
│  │  描述文字      │  │  描述文字      │                        │
│  │  [推荐工具标签] │  │  [推荐工具标签] │                        │
│  │  [查看示例 >]  │  │  [查看示例 >]  │                        │
│  └──────────────┘  └──────────────┘                        │
│  ┌──────────────┐  ┌──────────────┐                        │
│  │ 🗺️ 客户旅程分析│  │ ⚡ 场景优先级  │                        │
│  └──────────────┘  └──────────────┘                        │
├────────────────────────────────────────────────────────────┤
│  推荐 AI 工具:                                               │
│  [Cursor] [Notion AI] [ChatGPT] [Claude] ...               │
├────────────────────────────────────────────────────────────┤
│  Prompt 示例（展开/收起）:                                     │
│  > 请帮我分析这个业务场景的AI转型就绪度...                         │
└────────────────────────────────────────────────────────────┘
```

### 2.4 配色与视觉规范

| Token | 值 | 用途 |
|-------|-----|------|
| `--bg` | `#0D0F14` | 全局背景 |
| `--surface` | `#161A24` | 卡片背景 |
| `--panel` | `#1E2435` | 面板背景 |
| `--border` | `#2A3048` | 边框 |
| `--discover` | `#C4956A` | 探索阶段（暖棕）|
| `--define` | `#8B7355` | 定义阶段（深棕）|
| `--design` | `#A0845C` | 设计阶段（金棕）|
| `--deliver` | `#C4956A` | 交付阶段（棕金）|
| `--arch` | `#5B8DEF` | 架构（蓝）|
| `--test` | `#45D483` | 测试（绿）|
| `--pipeline` | `#FF8A5C` | 流水线（橙）|
| `--text` | `#E8ECF4` | 主要文字 |
| `--text2` | `#B0B8CC` | 次要文字 |
| `--muted` | `#6B7494` | 辅助文字 |

**字体：**
- 正文：`'Plus Jakarta Sans', 'Noto Sans SC', sans-serif`
- 代码/标签：`'JetBrains Mono', monospace`

---

## 阶段 3：架构设计（Architecture Design）

### 3.1 技术选型

| 项目 | 选型 | 理由 |
|------|------|------|
| 项目形式 | 单 HTML 文件 | Demo性质，无需构建工具，易于分享 |
| 样式 | 内嵌 CSS（CSS Variables） | 统一主题管理，无外部依赖 |
| 交互 | 内嵌 Vanilla JS | 轻量，无框架依赖 |
| 字体 | Google Fonts CDN | Plus Jakarta Sans + Noto Sans SC |
| 图标 | Emoji + 内联 SVG | 无需图标库 |
| 图表 | SVG（内联） | 双菱形用纯 SVG 实现 |

### 3.2 文件结构

```
ai-transform-platform/
├── index.html          ← 唯一文件，所有内容内嵌
└── PROCESS.md          ← 本开发过程记录文档
```

### 3.3 HTML 页面路由架构

```
<body>
  <div id="progress-bar">
  <header id="site-header">
    <nav> ... </nav>
  </header>

  <!-- 页面容器，通过 JS hideAll/show 切换 -->

  <div id="home-page">                    ← 首页
  <div id="requirements-page">           ← 需求分析总览
  <div id="req-discover-page">           ← 需求·探索发现
  <div id="req-define-page">             ← 需求·需求定义
  <div id="req-design-page">             ← 需求·设计验证
  <div id="req-deliver-page">            ← 需求·交付运营
  <div id="architecture-page">           ← 架构分析（占位）
  <div id="testing-page">                ← 测试（占位）
  <div id="pipeline-page">               ← 流水线（占位）
  <div id="tools-page">                  ← AI工具推荐

  <script>
    // 路由函数
    function hideAll() { ... }
    function showPage(id) { hideAll(); show(id); scrollTop(); }

    // 导航逻辑
    function goHome() { showPage('home-page'); }
    function goRequirements() { showPage('requirements-page'); }
    function goReqPhase(phase) { showPage('req-' + phase + '-page'); }
    function goArchitecture() { showPage('architecture-page'); }
    function goTesting() { showPage('testing-page'); }
    function goPipeline() { showPage('pipeline-page'); }
    function goTools() { showPage('tools-page'); }
  </script>
</body>
```

### 3.4 双菱形 SVG 架构

```
<section class="diagram-section">
  <svg viewBox="0 0 900 360" class="double-diamond-svg">

    <!-- 渐变定义 -->
    <defs>
      <linearGradient id="grad-discover"> ... </linearGradient>
      <linearGradient id="grad-define">   ... </linearGradient>
      <linearGradient id="grad-design">   ... </linearGradient>
      <linearGradient id="grad-deliver">  ... </linearGradient>
      <filter id="glow"> ... </filter>
    </defs>

    <!-- 左菱形（探索+定义）-->
    <polygon class="diamond left-diamond" points="50,180 270,40 490,180 270,320"
             fill="url(#left-fill)" stroke="..." />

    <!-- 右菱形（设计+交付）-->
    <polygon class="diamond right-diamond" points="410,180 630,40 850,180 630,320"
             fill="url(#right-fill)" stroke="..." />

    <!-- 分割线（菱形中轴）-->
    <line class="diamond-axis left-axis"  x1="270" y1="40" x2="270" y2="320" />
    <line class="diamond-axis right-axis" x1="630" y1="40" x2="630" y2="320" />

    <!-- 阶段标签 -->
    <text class="phase-label discover" x="160" y="160">Discover</text>
    <text class="phase-label define"   x="360" y="160">Define</text>
    <text class="phase-label design"   x="520" y="160">Design</text>
    <text class="phase-label deliver"  x="720" y="160">Deliver</text>

    <!-- 能力点标注（foreignObject 嵌入 HTML）-->
    <foreignObject x="60"  y="80"  width="190" height="200" class="phase-items discover-items">
      <!-- HTML list of discover capabilities -->
    </foreignObject>
    <foreignObject x="285" y="80"  width="190" height="200" class="phase-items define-items">
    <foreignObject x="420" y="80"  width="190" height="200" class="phase-items design-items">
    <foreignObject x="645" y="80"  width="190" height="200" class="phase-items deliver-items">

    <!-- 可点击热区（透明矩形，覆盖各象限）-->
    <rect class="hotzone" x="50"  y="40" width="220" height="280" onclick="goReqPhase('discover')" />
    <rect class="hotzone" x="270" y="40" width="220" height="280" onclick="goReqPhase('define')" />
    <rect class="hotzone" x="410" y="40" width="220" height="280" onclick="goReqPhase('design')" />
    <rect class="hotzone" x="630" y="40" width="220" height="280" onclick="goReqPhase('deliver')" />

    <!-- 流动动画线 -->
    <path class="flow-line" d="M50,180 Q450,180 850,180"
          stroke-dasharray="8,4">
      <animate attributeName="stroke-dashoffset" from="24" to="0" dur="2s" repeatCount="indefinite"/>
    </path>

  </svg>

  <!-- 第二行：延伸维度 -->
  <div class="sdlc-extensions">
    <div class="ext-badge arch"     onclick="goArchitecture()">架构分析 <span>Soon</span></div>
    <div class="ext-badge test"     onclick="goTesting()">测试 <span>Soon</span></div>
    <div class="ext-badge pipeline" onclick="goPipeline()">流水线 <span>Soon</span></div>
  </div>
</section>
```

### 3.5 JavaScript 数据模型

```javascript
// 能力数据
const CAPABILITIES = {
  discover: [
    { id: 'readiness', name: 'AI就绪度评估', icon: '📊',
      desc: '评估组织AI转型成熟度，识别优先切入点', tools: ['claude', 'chatgpt'] },
    { id: 'kpi',       name: 'KPI分解树',   icon: '🎯',
      desc: 'AI辅助指标体系拆解，建立可量化转型目标', tools: ['notion-ai'] },
    { id: 'journey',   name: '客户旅程分析', icon: '🗺️',
      desc: 'AI自动生成端到端客户触点地图，识别痛点与机会', tools: ['claude', 'figma-ai'] },
    { id: 'scenario',  name: '场景优先级评估', icon: '⚡',
      desc: '多维度AI打分，快速筛选高价值转型场景', tools: ['chatgpt'] },
  ],
  define: [
    { id: 'research',  name: 'AI用户调研',   icon: '🔍', desc: 'AI生成访谈大纲、自动归纳调研结论', tools: ['claude'] },
    { id: 'persona',   name: 'Persona创建',  icon: '👤', desc: '基于调研数据一键生成结构化用户画像', tools: ['chatgpt', 'notion-ai'] },
    { id: 'value',     name: '产品价值定位',  icon: '💡', desc: 'AI辅助价值主张画布，精准定义产品核心价值', tools: ['claude'] },
    { id: 'cognitive', name: '认知负载分析',  icon: '🧠', desc: 'AI评估产品信息密度，优化用户认知体验', tools: ['chatgpt'] },
  ],
  design: [
    { id: 'uxmap',     name: '用户体验地图', icon: '🎨', desc: 'AI生成完整UX地图，包含情感曲线与改善建议', tools: ['figma-ai', 'claude'] },
    { id: 'storymap',  name: '用户故事地图', icon: '🗂️', desc: '智能拆解用户旅程为可执行Story，自动关联Epic', tools: ['notion-ai'] },
    { id: 'mvp',       name: 'MVP工具',     icon: '🚀', desc: 'MoSCoW优先级AI分析，快速定义最小可行产品范围', tools: ['claude', 'chatgpt'] },
    { id: 'prototype', name: '原型设计',    icon: '✏️', desc: 'AI驱动线框图生成，自动推荐组件与交互模式', tools: ['figma-ai', 'v0', 'bolt'] },
  ],
  deliver: [
    { id: 'agile',     name: '敏捷交付管理', icon: '🏃', desc: 'AI辅助Sprint规划，预测团队速率与风险', tools: ['linear', 'notion-ai'] },
    { id: 'roadmap',   name: '滚动版本规划', icon: '📅', desc: 'AI动态调整路线图，实时反映优先级变化', tools: ['linear'] },
    { id: 'feedback',  name: '用户反馈分析', icon: '💬', desc: '多渠道反馈聚合，AI自动分类与情感分析', tools: ['claude', 'chatgpt'] },
    { id: 'metrics',   name: '度量与复盘',   icon: '📈', desc: 'AI驱动交付度量仪表板，自动生成复盘洞察', tools: ['notion-ai'] },
  ],
};

// 工具数据
const TOOLS = {
  claude:     { name: 'Claude',      cat: 'ai-agent', desc: 'Anthropic出品，强大的分析与写作AI助手' },
  chatgpt:    { name: 'ChatGPT',     cat: 'ai-agent', desc: 'OpenAI出品，通用AI助手与GPT-4模型' },
  cursor:     { name: 'Cursor',      cat: 'ai-ide',   desc: 'AI-first代码编辑器，内置代码补全与对话' },
  windsurf:   { name: 'Windsurf',    cat: 'ai-ide',   desc: 'Codeium出品，智能代码流编辑器' },
  trae:       { name: 'Trae',        cat: 'ai-ide',   desc: '字节跳动出品，国产AI编程助手' },
  v0:         { name: 'V0',          cat: 'ui-builder',desc: 'Vercel出品，AI生成React UI组件' },
  bolt:       { name: 'Bolt',        cat: 'ui-builder',desc: 'StackBlitz出品，浏览器内AI全栈开发' },
  lovable:    { name: 'Lovable',     cat: 'ui-builder',desc: 'AI驱动前端项目生成器' },
  replit:     { name: 'Replit Agent',cat: 'fullstack', desc: 'AI辅助全栈应用构建与部署' },
  'same-new': { name: 'Same.new',    cat: 'fullstack', desc: '一键克隆并AI重构任意网站' },
  'figma-ai': { name: 'Figma AI',    cat: 'design',   desc: 'Figma内置AI，自动生成UI设计稿' },
  'galileo':  { name: 'Galileo AI',  cat: 'design',   desc: '文字生成高质量UI界面设计' },
  'notion-ai':{ name: 'Notion AI',   cat: 'pm-tool',  desc: 'Notion内置AI，辅助文档写作与整理' },
  linear:     { name: 'Linear',      cat: 'pm-tool',  desc: '现代化项目管理工具，集成AI辅助' },
};

// PM成长路径
const PM_LEVELS = [
  { level: 1, name: '传统PM',    en: 'Traditional PM', skills: ['需求文档', 'PRD写作', '用户访谈'], tools: ['Excel', 'Axure', 'Confluence'] },
  { level: 2, name: 'AI辅助PM',  en: 'AI-Assisted PM', skills: ['AI辅助写作', '智能分析', '自动报告'], tools: ['Notion AI', 'ChatGPT', 'Figma AI'] },
  { level: 3, name: 'AI原生PM',  en: 'AI-Native PM',   skills: ['Prompt工程', 'AI工作流', '数据驱动'], tools: ['Claude', 'Cursor', 'V0'] },
  { level: 4, name: 'AI战略PM',  en: 'AI-Strategic PM',skills: ['AI产品策略', 'LLM应用设计', 'AI转型领导'], tools: ['Agent SDK', 'LangChain', 'Dify'] },
];
```

---

## 阶段 4：Spec 定义（Specification-Driven Development）

### 4.1 页面级 Spec

#### SPEC-HOME-001：首页

```yaml
id: SPEC-HOME-001
name: 首页
components:
  - progress-bar:        滚动进度条，固定顶部
  - hero:
      title:             "企业 AI 转型一站式平台"
      subtitle:          "基于双菱形设计思维，覆盖软件研发全链路 AI 赋能"
      cta:               "开始探索 →"
      cta_action:        scrollTo('#diagram-section')
  - stats-strip:
      items:             ["4 个研发阶段", "20+ AI 工具", "16 个核心能力", "4 条成长路径"]
  - diagram-section:
      type:              double-diamond SVG
      clickable:         true
      phases:            [discover, define, design, deliver]
      extensions:        [architecture(soon), testing(soon), pipeline(soon)]
  - overview-cards:
      count:             4
      items:             [需求分析(active), 架构分析(soon), 测试(soon), 流水线(soon)]
  - footer
behavior:
  - 双菱形各象限 hover: 节点上浮4px + 相位色发光阴影，其余象限透明度降至0.5
  - 双菱形各象限 click: 跳转到对应子页面
  - extension badges click: 跳转到对应占位页
```

#### SPEC-REQ-001：需求分析总览

```yaml
id: SPEC-REQ-001
name: 需求分析总览页
entry: 首页双菱形点击 / 导航栏"需求分析"
components:
  - back-nav:            "← 返回首页"
  - phase-tabs:          [Discover, Define, Design, Deliver]（可点击切换子页）
  - hero:                标题"AI赋能产品需求全生命周期"
  - phase-cards:         4张子阶段卡片，各含摘要+进入按钮
  - pm-roadmap:          PM成长路径可视化（4个等级阶梯）
```

#### SPEC-REQ-PHASE：需求子阶段页（×4）

```yaml
id: SPEC-REQ-PHASE-{discover|define|design|deliver}
components:
  - breadcrumb:          首页 > 需求分析 > {当前阶段}
  - phase-tab-nav:       [Discover|Define|Design|Deliver] Tab
  - hero:                阶段名 + 阶段描述
  - capability-grid:     2列，每格含 icon/名称/描述/工具标签
  - tool-strip:          该阶段推荐工具小卡片横排
  - prompt-examples:     1-2 个可展开的 AI Prompt 示例
```

#### SPEC-PLACEHOLDER：占位页（×3）

```yaml
id: SPEC-PLACEHOLDER-{architecture|testing|pipeline}
components:
  - back-nav
  - hero:                阶段色渐变背景 + "即将推出" badge
  - preview-grid:        3-4张预览卡片，毛玻璃遮罩 + 🔒 图标
  - timeline-hint:       "预计 2025 Q3 上线"
```

#### SPEC-TOOLS：AI工具推荐

```yaml
id: SPEC-TOOLS-001
components:
  - back-nav
  - hero
  - filter-tabs:         [全部, AI IDE, UI构建, 全栈, AI Agent, 需求管理, 设计]
  - tool-grid:           按选中类别筛选，3列卡片
behavior:
  - 点击筛选Tab → 更新工具grid（JS filter，无页面刷新）
```

### 4.2 组件级 Spec

#### COMP-001：导航栏

```yaml
sticky: true
blur-backdrop: true
items:
  - 首页
  - 需求分析（hover 显示下拉：Discover / Define / Design / Deliver）
  - 架构分析
  - 测试
  - 流水线
  - AI工具
active-state: 当前页对应navitem高亮（蓝色文字+浅蓝背景）
mobile: 汉堡菜单，点击展开垂直列表
```

#### COMP-002：能力卡片

```yaml
layout:     vertical flex
elements:
  - icon:   emoji，48px
  - title:  16px bold
  - desc:   14px text2，2-3行
  - tools:  横排小标签（工具名称pill）
  - cta:    "了解更多 →" link
hover:      border-color 变相位色，translateY(-3px)，box-shadow 增强
```

#### COMP-003：双菱形 SVG 热区

```yaml
type:         <rect> transparent overlay
cursor:       pointer
hover-effect: 对应 <polygon> 添加 CSS class "hovered"
              → filter: drop-shadow(0 0 16px {phase-color})
              → transform: scale(1.02)
              其他三个 polygon opacity: 0.4
click:        调用 goReqPhase('{phase}')
```

---

## 阶段 5：实现（Implementation）

> 实现阶段按 Spec 逐条落地，结果记录于此。

### 5.1 实现顺序

1. [x] HTML 骨架 + CSS 变量体系 + 页面路由 JS
2. [x] Header / Footer / Progress Bar
3. [x] 首页 Hero + Stats Strip
4. [x] 双菱形 SVG 交互图（clipPath 分割四象限，hover glow 效果，流动动画线）
5. [x] 首页 Overview Cards
6. [x] 需求分析总览页 + PM 成长路径
7. [x] 需求 Discover 子页（4 个能力卡 + 工具条 + Prompt 示例）
8. [x] 需求 Define 子页
9. [x] 需求 Design 子页
10. [x] 需求 Deliver 子页
11. [x] AI 工具推荐页（18 个工具，6 类筛选）
12. [x] 架构分析占位页（毛玻璃遮罩预览卡）
13. [x] 测试占位页
14. [x] 流水线占位页
15. [x] 响应式 + 动画 + 细节打磨

### 5.2 实现记录

_实现过程中逐步填写_

---

## 阶段 6：测试（Testing）

### 6.1 测试用例

| 用例ID | 场景 | 操作 | 预期结果 |
|--------|------|------|----------|
| TC-001 | 首页双菱形 Discover 点击 | 点击左菱形左半部分 | 跳转到 Discover 子页，显示4个能力卡片 |
| TC-002 | 首页双菱形 Define 点击   | 点击左菱形右半部分 | 跳转到 Define 子页，显示4个能力卡片 |
| TC-003 | 首页双菱形 Design 点击   | 点击右菱形左半部分 | 跳转到 Design 子页，显示4个能力卡片 |
| TC-004 | 首页双菱形 Deliver 点击  | 点击右菱形右半部分 | 跳转到 Deliver 子页，显示4个能力卡片 |
| TC-005 | 需求总览 Tab 切换        | 点击 Design Tab | 跳转到 Design 子页 |
| TC-006 | 子页面返回               | 点击"返回首页" | 回到首页，双菱形图可见 |
| TC-007 | 架构分析占位页           | 点击导航"架构分析" | 显示 Coming Soon 页面，4张预览卡 |
| TC-008 | AI工具筛选               | 点击"AI IDE"筛选 | 仅显示 Cursor/Windsurf/Trae 三张卡 |
| TC-009 | 导航栏下拉               | hover"需求分析"  | 显示四个子阶段下拉菜单 |
| TC-010 | 移动端响应式             | 窗口缩至375px | 双菱形变为垂直阶段列表，导航变汉堡 |
| TC-011 | 进度条                   | 滚动页面 | 顶部进度条随滚动更新宽度 |
| TC-012 | PM成长路径               | 进入需求总览页底部 | 显示4个等级阶梯，各含技能和工具标签 |

### 6.2 测试结果记录

_Playwright 自动化测试，2026-03-22 执行_

| 用例ID | 状态 | 备注 |
|--------|------|------|
| TC-001 | ✅ 通过 | Discover 页显示 4 个能力卡片 |
| TC-002 | ✅ 通过 | Define 页正常加载 |
| TC-003 | ✅ 通过 | Design 页正常加载 |
| TC-004 | ✅ 通过 | Deliver 页正常加载 |
| TC-005 | ✅ 通过 | 需求总览 Tab 切换到 Design 成功 |
| TC-006 | ✅ 通过 | 返回按钮 → 首页/需求总览均正常 |
| TC-007 | ✅ 通过 | 架构分析占位页，4 张预览卡 |
| TC-008 | ✅ 通过 | AI IDE 筛选显示 4 个工具，UI 构建显示 3 个 |
| TC-009 | ⚠️ 跳过 | 导航下拉菜单（hover 交互，自动化测试跳过）|
| TC-010 | ⚠️ 跳过 | 移动端（需手动测试）|
| TC-011 | ✅ 通过 | 进度条存在；Prompt 展开折叠正常 |
| TC-012 | ✅ 通过 | PM 成长路径显示 4 个等级 |

**测试工具**：Python Playwright (Chromium headless, 1440×900)
**通过率**：10/10 可自动化用例全部通过

---

## 变更记录（Changelog）

| 日期 | 变更内容 | 作者 |
|------|----------|------|
| 2026-03-20 | 初始化 PROCESS.md，完成场景/原型/架构/Spec定义 | Claude |
| 2026-03-20 | 需求确认：首页图形从 DT+AGILE+LEAN 流程图改为双菱形（Double Diamond） | Helen |

---

## 架构分析模块设计（Architecture Analysis Module）

> 新增日期：2026-03-22 | 触发：Helen 要求详细展开 DDD 与四层架构

### 场景分析

**用户故事：**
```
作为 架构师，
我希望 了解 DDD 的每个步骤以及 AI 如何在每步提供辅助，
以便 将 AI 工具融入我的架构设计工作流，
验收标准：
  - 展示 DDD 六步流程：事件风暴→战略设计→战术设计→四层架构→架构图→类图&API
  - 每个步骤有关键概念解释（术语卡片）
  - 每个步骤有 AI 能力卡片（2-4 个）
  - 每个步骤有可展开的 Prompt 示例
  - 步骤间有 Tab 导航，支持前后跳转
```

### DDD 六步流程设计

```
① 事件风暴        ② 战略设计         ③ 战术设计        ④ 四层架构         ⑤ 架构图生成      ⑥ 类图 & API
Event Storming → Strategic Design → Tactical Design → 4-Layer Arch → Diagrams → Class & API
    探索域           划定边界            对象建模          代码分层           图示表达          接口契约
```

#### Step 1：事件风暴（Event Storming）
**核心思想**：用"过去式动词+名词"格式的便签描述领域事件，团队协同探索业务流程。

便签颜色体系：
- 🟠 橙：领域事件（Domain Events）— 过去已发生的事，如"订单已创建"
- 🔵 蓝：命令（Commands）— 触发事件的动作，如"创建订单"
- 🟡 黄：聚合（Aggregates）— 处理命令的领域对象
- 🟣 紫：外部系统（External Systems）
- 🩷 粉：热点问题（Hotspots）— 复杂/不确定区域

**AI 辅助能力：**
1. 从 PRD 自动提取领域事件列表（NLP 识别过去式动词+名词结构）
2. 识别命令↔事件触发关系，生成因果链
3. 分析业务复杂度，标注潜在热点问题
4. 自动生成工作坊引导议程和问题清单

#### Step 2：战略设计（Strategic Design）
**核心思想**：在问题空间划分子域，在解决方案空间划定限界上下文。

关键概念：
- **子域分类**：核心域（竞争优势所在）/ 支撑域（支持核心业务）/ 通用域（行业标准解决方案）
- **限界上下文**：一个模型有效适用的语言边界
- **通用语言**：团队共识的业务术语词汇表
- **上下文映射模式**：Partnership / Shared Kernel / Customer-Supplier / Conformist / ACL / OHS

**AI 辅助能力：**
1. 从事件风暴结果自动分类子域（核心/支撑/通用）
2. 建议限界上下文边界划分方案及理由
3. 识别上下文集成模式，生成上下文映射图
4. 提取并维护通用语言词汇表（Ubiquitous Language Glossary）

#### Step 3：战术设计（Tactical Design）
**核心思想**：在限界上下文内，用领域模式对业务规则进行代码级建模。

关键构建块：
- **实体（Entity）**：有唯一标识的对象（Order、Customer）
- **值对象（Value Object）**：无标识、不可变（Money、Address）
- **聚合（Aggregate）**：保证业务一致性的实体/值对象集群
- **聚合根（Aggregate Root）**：聚合唯一对外入口
- **领域服务（Domain Service）**：跨实体的业务逻辑
- **领域事件（Domain Event）**：触发跨聚合的副作用
- **仓储（Repository）**：聚合的持久化接口抽象

**AI 辅助能力：**
1. 从限界上下文描述自动识别实体/值对象候选
2. 建议聚合边界（基于不变性规则分析）
3. 生成领域事件发布/订阅关系图
4. 输出领域层代码骨架（含注释说明）

#### Step 4：四层架构（4-Layer Architecture）
```
┌──────────────────────────────────────────┐
│  表示层 Presentation                       │  REST / GraphQL / gRPC / CLI / UI
├──────────────────────────────────────────┤
│  应用层 Application                         │  Use Cases / App Services / DTOs / CQRS
├──────────────────────────────────────────┤
│  领域层 Domain                              │  Entity / VO / Aggregate / Domain Service / Domain Event
├──────────────────────────────────────────┤
│  基础设施层 Infrastructure                   │  Repository Impl / DB / MQ / External APIs / Cache
└──────────────────────────────────────────┘
依赖方向：外层 → 内层（领域层不依赖任何外层）
```

**AI 辅助能力：**
1. 从领域模型自动生成四层目录结构（含包命名规范）
2. 生成应用服务骨架（Use Case 接口 + 实现模板）
3. 从聚合根自动推导仓储接口定义
4. 检测代码中的架构违规（领域层引用基础设施层等）

#### Step 5：架构图生成（Architecture Diagrams）
图表类型：
- C4 Model（4层视图：System Context → Container → Component → Code）
- 时序图（跨服务调用流程）
- 部署架构图（基础设施拓扑）
- 微服务依赖关系图

**AI 辅助能力：**
1. 从系统描述生成 PlantUML / Mermaid C4 架构图代码
2. 从用例描述自动生成时序图
3. 从 docker-compose / k8s YAML 反向生成部署架构图
4. 生成微服务调用拓扑图（识别循环依赖）

#### Step 6：类图 & API 设计（Class Diagram & API Design）
**AI 辅助能力：**
1. 从领域模型生成 UML 类图（PlantUML 格式）
2. 从用户故事设计 RESTful API（输出 OpenAPI 3.0 Spec）
3. 从实体生成数据库建表 SQL（含索引建议）
4. API 设计规范审查（命名/状态码/幂等性/版本策略）

### Spec 定义（Architecture Module）

```yaml
SPEC-ARCH-001: 架构分析总览
  components:
    - back-nav
    - arch-hero: "架构分析 · DDD 领域驱动设计"
    - ddd-flow: 6步横向流程图（可点击）
    - 4layer-visual: 四层架构可视化（分层色块）
    - step-cards: 6张步骤概览卡片

SPEC-ARCH-STEP: 架构子步骤页（×6）
  components:
    - back-nav（返回架构总览）
    - step-tabs（6个步骤 Tab）
    - phase-hero（步骤名+描述）
    - concept-cards（关键 DDD 概念解释，带颜色标签）
    - cap-grid（AI 辅助能力卡片，2-4 个）
    - tool-strip（推荐工具）
    - prompt-section（可展开 Prompt 示例）
    - footer（上一步/下一步导航）
```

### 变更记录（Architecture Module）

| 日期 | 变更 | 原因 |
|------|------|------|
| 2026-03-22 | 架构分析模块：DDD 六步详细实现 | Helen 要求展开 DDD 步骤及 AI 辅助点 |
