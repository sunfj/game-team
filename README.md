# 游戏团队预设 / Game team presets

八个 Agent 预设，组成一个扁平、由制作人单点路由的小型游戏开发团队。每个席位是一份独立的组合，所以在**创建会话时**选择席位即可；制作人是根会话，向其余七位派活。

Eight agent presets that staff a small game-development studio in one flat, producer-routed team. Each seat is its own composition, so a seat is chosen when a session starts; the producer is the root session and delegates to the other seven.

## 安装 / Install

侧栏 **插件** → **添加插件** 旁箭头 → **安装第三方插件** → 填入本包目录的绝对路径 → **安装** → **立即启用**。

Plugins → the arrow beside Add plugin → Install third-party plugin → enter this package's absolute directory → Install → Enable now.

装好后新建任务，在预设选择器里就能看到下面 8 个席位。安装即对整个 profile 生效，重启后保留。

After installing, create a new task and the eight seats appear in the preset picker. Installation applies to the whole profile and survives restart.

## 席位 / Roster

| # | 预设 id | 席位 | 负责 | 不做 |
|---|---|---|---|---|
| 1 | `gt-producer` | 制作人 Producer | 阶段计划、派活、质量门禁、冲突升级 | 不写文档、不写代码、不画图、不定技术选型、不排期 |
| 2 | `gt-designer` | 策划 Designer | 核心循环、规则、数值、关卡目标、可测试验收标准 | 不定美术风格、不定交互流程、不指定技术实现 |
| 3 | `gt-tech-lead` | 技术主程 Tech Lead | 架构、可行性评估、代码规范与审查、技术裁决 | 不承担主要编码量、不改已确认的策划方向 |
| 4 | `gt-programmer` | 程序 Programmer | 玩法系统、UI 逻辑、数据、按 Bug 单返工 | 不改规则数值、不引入未批准依赖、不自己关 Bug |
| 5 | `gt-artist` | 美术 Artist | 风格指南、色彩、资产规格、占位资产 | 不定交互流程、UX 线框前不出高保真稿 |
| 6 | `gt-ux` | UX 设计师 | 交互流程、线框、输入映射、新手引导、可访问性 | 不定核心机制、不写数值、不自己判合格 |
| 7 | `gt-qa` | QA | 按验收标准写用例、执行、出可复现缺陷报告 | 不改代码/文档、不降标准、不自己修 |
| 8 | `gt-pm` | PM | 任务拆解、工时、依赖、风险、进度 | 不做专业判断、不越过制作人下指令 |

三条分离是结构性的，不是建议：制作人对 PM（方向对进度）、技术主程对程序（裁决对实现）、策划对 QA（生成对验证）。

The three separations are structural, not advisory: producer versus PM (direction vs progress), tech lead versus programmer (ruling vs implementation), designer versus QA (generation vs verification).

## 用法 / Use it

1. 新建任务，在预设菜单选 **制作人** 来跑项目；或直接选某个专业席位（例如 **策划**）只产出单份交付物。
2. 在制作人会话里用一两句话描述游戏。制作人会把 `team/CONTRACT.md` 与 `team/STATUS.md` 写进工作区，然后按阶段派活：概念 → 设计 → 架构 → 实现 → 验证 → 交付。
3. 制作人用 `subagent` 启动各席位，子会话把结果回报给它；由它汇总、卡门禁，真正的冲突再升级给你。

Create a session and pick a seat; start with the producer to run a project. Describe the game in one or two sentences. The producer writes the team contract and status files, then dispatches each stage.

派活深度固定为 1 层：制作人可以启动全部七位席位，任何席位都不能再启动下级。这个上限写死在配置里（`maxDepth: 1`），不受 Host 全局设置影响——能让专业席位再派活，单一路由规则当场失效。

A delegation depth of 1 covers the whole team: the producer starts all seven specialists, and none of them can start another agent. The cap is pinned in this bundle's configuration, so lowering the Host setting does not change it.

## 模型 / Models

预设**不绑定模型**。八个席位默认全部继承根会话（制作人）的模型；在主会话里切一次模型，等于切了整个团队的模型。

Presets do not bind a model. All eight seats inherit the root session's model; switching it in the producer session switches it for the whole team.

需要按席位分模型时，改动本包的 `cordis.patch.yml`：把制作人 `tool-subagent` 的 `modelSelection` 打开，并在 设置 → 插件 → 子智能体 → 模型选择 里授权路由；或给每个席位单独挂一个 `@deepseek-ai/dsh-tool-subagent` 实例，用 `agentOptions` 把模型钉死。两种改法都只对新会话生效。

To give seats different models, edit `cordis.patch.yml`: enable `modelSelection` on the producer's `tool-subagent` and authorize routes in Settings → Plugins → Subagents → Model selection, or mount a separate `@deepseek-ai/dsh-tool-subagent` instance per seat with `agentOptions`. Either change affects new sessions only.

## 三条固化规则 / Three baked-in rules

- **单一路由 / Single routing** —— 任务只从制作人来，结果只回制作人。席位之间可咨询，但不得互相派活。
- **生成与验证分离 / Generation is not verification** —— 做的人不验收。主程评估策划可行性、QA 验代码、制作人或策划确认 UX 流程、主程或程序确认资产可集成。
- **边界优先 / State the boundary** —— 每个席位都写明"不做什么"，因为不写明边界的 Agent 会漂到别人的决策上。

## 已知限制 / Limitations

- **预设不是沙箱**：所有席位共享同一个工作区，两个席位写同一个文件会冲突。制作人负责错开写入范围并检查最终 diff。
- **制作人只看到子会话回传的内容**：子会话的中间推理不会自动进入制作人上下文，除非写进文件或明确报告。
- **任务板需手动开启**：共享任务板工具随包提供，但"启用智能体团队协作"是按会话的开关，默认关闭，需要在主会话里打开。
- **不附带游戏引擎**：本包只提供流程与角色。引擎选型、项目脚手架、构建工具由技术主程在你指定的工作区里决定。
- **关掉本包**只影响新任务；已存在的会话保留其启动时的组合。
# game-team
