# Project: Ballistics — AI Agent 指令

本文档简要介绍项目架构，供 AI Agent 快速理解代码库。实际以具体代码为准。

## 项目概述

一款基于 HTML5 Canvas 的 2D 战术射击/塔防游戏。纯前端，无构建工具，使用 ES Modules。
部署目标为 GitHub Pages 子页面。

## 目录结构

```
├── index.html          入口 HTML
├── style.css           全局样式
├── src/                源代码
│   ├── main.js         JS 入口，模块组装与初始化
│   ├── core/           引擎核心
│   │   ├── game.js     Game（游戏循环）、World（世界状态）、Viewport（视口变换）
│   │   ├── config.js   全局常量
│   │   ├── utils.js    数学工具函数、FPS 队列、WeaponStat
│   │   ├── quadtree.js 四叉树空间索引
│   │   ├── logic.js    deal_damage / target_killed
│   │   ├── weapons.js  GunBasic / InstaWeapon / GunFactory
│   │   ├── effects.js  Effect / DOT
│   │   ├── wave.js     WaveManager（战役波次）
│   │   ├── btn_event.js 输入事件绑定
│   │   ├── database.js  武器数据展示 UI
│   │   ├── sound_manager.js 音效管理（对象池）
│   │   ├── rts_control.js   RTS 框选控制
│   │   ├── performance_counter.js 性能计数器
│   │   ├── CanvasTextPrompt.js    飘字/粒子/爆炸渲染
│   │   └── SpriteCache.js  精灵缓存
│   ├── entities/       游戏实体
│   │   ├── obj_basic.js    MoveableObject / EntityBasic / BulletBasic
│   │   ├── units.js        Unit / Fighter / Turret / Monster / Dummy
│   │   ├── projectiles.js  Bullet / BulletFactory
│   │   └── battalion.js    Battalion（单位预设工厂）
│   └── data/           数据配置
│       └── weapons_data.js  武器属性表（JSON 对象）
├── assets/sounds/      音效资源
└── doc/                开发文档
    ├── game_design/    游戏设计文档
    └── program_logic/  程序逻辑文档
```

## 代码规范

- 请你以资深软件开发者和架构师的水平，根据我的修改要求进行更新。
- 除了我的要求，不要修复、优化其他无关的部分
- 不要删减修改任何我的代码里的旧注释
- 你的注释应简洁精炼。不要注释说增删改了哪里，注释应仅仅解释当前代码
- 如果你需要更多信息，请告诉我怎么做，不要假设和瞎猜
- 修改完后，你不需要运行，我自己去运行
- 每次更新代码后，必须同步更新主界面（如 `index.html`）中的版本号和后缀。
  - 需要将 `VER 0.1.x ALPHA` 里的 `x` 进行自增（版本号更新）。
  - 需要将 `// SYSTEM READY` 或旧的日期，改为当天的更新日期（例如 `// 2026-06-16`，不带时间）。

## About this project

- **项目定位**：基于 HTML5 Canvas 的 2D 战术射击/塔防游戏（Ballistics），纯前端 ES Modules，部署目标为 GitHub Pages 子页面。
- **技术栈与运行环境**：原生 JavaScript（ES Modules）+ HTML5 Canvas，无前端构建工具；单元测试使用 Vitest + jsdom。
- **上线状态与数据安全**：纯前端项目，无服务端数据库；破坏性或大范围改动前先向开发者确认。
- **常用验证与构建命令**：
  - 定向快测：`npx vitest run tests/<测试文件>`
  - 完整测试：`npm test`（`vitest run`）
  - 慢速 / 禁自跑项：修改完后不需要自行启动运行游戏，由开发者亲自运行验收。
- **交付验收（DoD）**：相关 `npm test` 单测通过，且已按代码规范同步更新 `index.html` 中的版本号（`VER 0.1.x ALPHA` 自增）与当天日期。

## Doc Routing

- 目录分工：
  - `docs/`（本项目现有设计/逻辑文档位于 `doc/`）：长期设计决策与约束（用于按需逐级披露、节省上下文，**不记录执行过程和大段测试输出**）。
  - `reports/`：开发者主动要求产出的一次性任务结论报告（仅供人阅或留档，不作开发规范来源）。
  - `tmpfolder/`：所有临时文件、原始测试输出、日志与过程产物（入 `.gitignore`，勿放系统 `/tmp`）。
- 长期设计原则与约束以 `doc/` / `docs/` 为准；`README.md` 只给人类看（兼作 GitHub 首页），不作规范来源。
- 按任务影响范围读取相关文档和实际依赖。改完代码后检查对应文档；原因、边界、依赖或验收判据变了，就同步更新。
- 文档解释为什么这样做、边界在哪里；当前行为通过代码和运行结果确认。两者冲突时，以代码确认现状，再按适用约束判断应修实现还是文档。
- 原始开发计划保持只读。
- 某篇文档在多数无关改动中都要反复查阅时，记录并提示即可，等开发者提出优化后再按职责拆分。

### 查文档

- **索引优先、按需只读**：先从下方 `docs index` 命中对应文档的相关章节，不默认通读全目录；仅补读本次改动触及的跨模块契约、共享状态与安全判据，不递归展开全部引用。
- **明确影响面后即停**：能指出修改入口、受影响的调用方与契约、必须保留的约束和验证方式，且剩余未知不改变方案与安全判断后即停；实施中遇反例再补读，不为提前消除所有未知扫库。

### 写文档与索引

- **按子系统切分**：按子系统/链路拆（项目稍微大一点就至少应拆成 `前端.md`、`后端.md`），绝不按时序（`第一步.md`）；多数无关改动反复翻同一篇时再按职责拆细。
- **只写代码表达不了的结论**：文档目录用于逐级披露、减少上下文消耗，不是过程日志本。只写为什么选 A、前提、边界、排除方案与踩坑代价；**严禁写入执行过程、大段测试结果/日志、现状清单、目录树、模块/字段/函数清单、行号、普通流程或「下一步」**（过期状态断言比缺失更危险）；不把计划实现写成已存在。
- **实测只留精炼结论与标注**：实测结论必须带**样本量与日期**（`N 个样本 / YYYY-MM-DD`），小样本凑出的阈值显式标明未证明非过拟合。具体测试过程与大段输出放 `tmpfolder/`（需留档的放 `reports/`），长期文档只留结论。
- **单篇骨架**：首行 `入口：path/to/entry_module.ext`，正文用常数/开关/字段等稳定标识符作锚点，结尾留 `## 依赖别处的判据`（`<标识符> → docs/<other>.md`）与 `## 怎么离线复核`（用哪份数据、对比什么、什么算通过）；不维护中央模块清单。
- **索引写法**：回答「**什么时候必须翻开它**」，不是「里面有什么」（✅ `改推送/筛选前必读——谁能进池子、门槛为什么是这个值`；❌ `筛选与指标的决策边界`）；超过 ~8 条按子系统分组。

### docs index

- 游戏设计
  - `doc/game_design/weapon_design.md` — 武器设计：武器分类、战斗定位、距离/命中与后坐力参考。
  - `doc/game_design/recoil_reference.md` — 后坐力参考：不同后坐力下命中 SIZE=9 人类目标的射程数据表。
  - `doc/game_design/unit_design.md` — 单位设计：玩家单位、炮塔、敌军士兵、怪物与测试单位。
  - `doc/game_design/world_logic_design.md` — 世界逻辑设计：世界状态、索敌、移动、碰撞与空间划分规则。
  - `doc/game_design/campaign_design.md` — 战役设计：波次推进、稳定检查点、动态难度与敌人渐进。
  - `doc/game_design/other_design.md` — 其他设计：UI体验、沙盒体验与音效反馈。
  - `doc/game_design/update_plan.md` — 更新计划：武器、单位、战役、世界逻辑、性能和平台能力的未来更新方向。
- 程序逻辑
  - `doc/program_logic/frontend.md` — 前端程序逻辑：入口、主循环、世界实体、战斗、战役、UI输入、渲染性能与测试。
  - `doc/program_logic/backend.md` — 后端程序逻辑：当前无后端；记录本地存储约束和引入后端前的文档要求。
