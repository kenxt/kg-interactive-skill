# kg-interactive-skill

从 Widget Visualizer 的 `interactive` 模块抽取的标准 Agent Skill 包，与本应用无关，可导入豆包、WorkBuddy 等支持 SKILL.md / Agent Skills 的宿主使用。当前输出协议为**通用 HTML artifact**：有文件工具时写入工作区 `.html` 文件并 present 为可预览产物；无文件工具时回退为单个 ```` ```html ```` 围栏内的完整自包含 HTML 文档。

## 目录结构

```
kg-interactive-skill/             <- 可安装的 skill 目录（目录名 = frontmatter name）
  ├── README.md 
  ├── SKILL.md                  # 触发描述 + 输出契约 + 核心规则 + 自检清单
  └── references/
      ├── ui-components.md       # HTML/JS 规则、Canvas 模式、Interaction Controls 契约、Chart.js
      ├── three-rules.md         # three.js CDN 运行时、强制设置、guard、回退
      ├── design-system.md       # 设计原则 + 可复制的 token/基础样式表
      ├── color-palette.md       # 色板 + 对比度规则
      └── examples.md            # 两个完整合规模板（2D 参数动画 + 3D 场景骨架）
```

## 安装 / 分发

- 将 `kg-interactive-skill/` 整个目录复制到宿主的 skills 目录，或打包为 zip 后导入（zip 根目录须为 `kg-interactive-skill/`，内含 `SKILL.md`）。
- 目录名与 `SKILL.md` frontmatter 的 `name: kg-interactive-skill` 保持一致。

## 宿主交付方式

SKILL.md 按宿主能力分两档交付（详见 `SKILL.md` 的 `Delivery` 一节）：

1. **文件产物（优先）**：宿主提供文件/产物工具（如 WorkBuddy 的 `Write` / `present_files`）时，把完整 HTML 写入当前工作区的 `<topic>.html` 并 present 为 artifact，聊天里只给一句摘要 + 文件名，不贴源码。WorkBuddy 的 artifact 索引由工作区写入（WorkspaceWatcher）或 `present_files` 产生；仅在聊天里输出 ```` ```html ```` 代码块不会渲染为可打开预览的产物。
2. **聊天代码块（回退）**：无文件/产物工具，或用户明确要求源码时，输出单个 ```` ```html ```` 完整文档围栏。

## 外链运行时（three.js / Chart.js）

- three.js 主地址（经典全局脚本，r187 IIFE，含 `THREE` + `THREE.OrbitControls`，约 750 KB）：
  `https://cdn.jsdelivr.net/npm/three@0.147.0/build/three.min.js`
  `https://cdn.jsdelivr.net/npm/three@0.147.0/examples/js/controls/OrbitControls.js`
- Chart.js 主地址（v4.5.1 UMD，约 204 KB）：
  `https://cdn.jsdelivr.net/npm/chart.js@4.5.1/dist/chart.umd.min.js`
- 注意：两个主地址均**无 CORS 响应头**，只能 `<script src>` 经典加载，不能 `import`/`type="module"`；且依赖该部署站点可达、宿主 CSP 放行 `oc.sjtu.edu.cn` 域名。

## 与原应用模块的差异

- 输出：`show-widget` JSON 围栏 -> 宿主文件产物（`.html` 文件 + present）或回退的完整 HTML 文档围栏。
- 样式：原应用注入的 CSS 变量 / 工具类 -> skill 自带 token 与基础样式表。
- 脚本：原应用 receiver 延迟注入 -> 自包含脚本，禁止依赖 `DOMContentLoaded`。
- 公式：原应用 KaTeX 注入 -> 不依赖 LaTeX，用 HTML/CSS/Canvas。
- 3D：原应用自动注入 -> 自行引入 CDN 经典脚本并加 `THREE` 存在性 guard。
- 意图识别：原应用 Embedding 路由 -> 宿主的 skill 触发机制（依赖 frontmatter description）。

## 验证

- WorkBuddy：文件产物预览（artifact viewer）内 `cdn.jsdelivr.net` 外链脚本是否可加载（CSP / sandbox），以及 `present_files` 调用后卡片预览是否正常。
- 豆包：HTML artifact 的围栏识别与外部脚本 CSP 放行、脚本执行与 sandbox 行为；SKILL.md 字段校验与 references 读取方式。
- 其他应用参照 WorkBuddy、豆包的验证过程，确认是否正常运行。

## 版权与开源协议

- 本项目以 [Apache License 2.0](LICENSE) 开源，完整条款见根目录 `LICENSE` 文件。
- Copyright (c) 2026 zhjian (zhjian@sjtu.edu.cn)。
- 第三方运行时依赖（仅通过 CDN 外链引用，未随本仓库分发）：
  - three.js — MIT License，Copyright © 2010-2026 three.js authors。
  - Chart.js — MIT License，Copyright © 2014-2026 Chart.js Contributors。
  - 引用或分发生成内容时，请保留上述依赖的版权与协议声明，并遵守其各自条款。
- 贡献：欢迎通过 Issue / Pull Request 提交问题与改进；提交即表示同意以 Apache-2.0 协议贡献你的修改。

## 免责声明

本项目按「现状」提供，不附带任何明示或默示的担保，包括但不限于适销性、特定用途适用性及非侵权保证。因使用或无法使用本项目（包括其生成的 HTML 产物及外链 CDN 脚本）所产生的任何直接或间接损失，版权方与贡献者均不承担责任。使用前请自行评估宿主环境的安全策略、外链可达性与内容合规性。
