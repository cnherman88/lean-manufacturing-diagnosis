# 测 · 识 · 改 · 跟｜精益诊断 Skill

*A lean manufacturing diagnosis agent skill: VSM mapping → seven wastes → A3 kaizen → follow-up tracker. Plain markdown, no code.*

> 一个 6.5KB 的纯文本主文件（整个 skill 约 18KB，细节按需加载）：把一次车间走查，变成客户能签字、能复盘、能续费的诊断包。
> 价值流测绘（VSM）→ 七大浪费 → 改善提案（A3）→ 跟进表。不写代码，任何会读 `SKILL.md` 的 AI 都能跑。

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-blue.svg)](https://agentskills.io)
[![中文](https://img.shields.io/badge/lang-中文-red.svg)](README.md)

精益顾问最累的不是做诊断，是每次都要从头把方法讲一遍——讲给客户、讲给新人、讲给老板听。
这个 skill 把"讲方法"变成"跑流程"：四步走完，文件夹就是报告。

## 它解决什么

| 以前 | 现在 |
|---|---|
| 笔记散在手机、Excel 三个版本、拍照没标号 | 一句话启动，四步流程，输出一个结构化文件夹 |
| 报告写三天，老板只翻第一页 | `诊断摘要.md` 一页纸，剩下的按需翻 |
| 提案写完没人跟，三个月后原地踏步 | 跟进表 + 状态机 + 周复盘议程，超期自动升级 |
| 新人上手要跟三个项目 | 把方法写成规矩，照着填就是及格线 |

## 60 秒看效果

> **你**：帮我诊断一条电机装配线，交期从 15 天拖到 25 天，客户已经在催。
>
> **它**：先确认五件事——① 哪个产品族？② 客户原话是什么？③ 手上有哪些数（节拍/库存/良率/换型/班次）？④ 能进车间计时拍照吗？⑤ 这份东西给谁看？
>
> 进门前先走四站：门卫、决策人、两个仓库、不良品区——十分钟，把红线记下来（不裁人？不动布局？预算上限？）。
>
> 然后它按 测 → 识 → 改 → 跟 走：倒着走出货口，填九个数据框，算 `LT = Σ(WIP × CT)` 和增值比；八类浪费逐条筛，只留有证据的；最多三张 A3，必须有一张快赢；最后落成跟进表和一张给老板的一页纸。

完整的示例输出见 [`examples/example-diagnosis.md`](examples/example-diagnosis.md)（示例数据，非真实客户）。

## 四步流水线

| 阶段 | 做什么 | 出口检查 |
|---|---|---|
| **进门** | 门卫 → 决策人 → 两个仓库 → 不良品区，十分钟 | 红线 ≤3 条、库存天数、返工在制 |
| **测** | 倒着走产线，填九个数据框，画时间线 | 每道工序 ≥6/9 项有数 |
| **识** | TIMWOOD+S 过筛，每条写 位置/现象/量化/来源 | 无量化的进"观察项" |
| **改** | ≤3 张 A3，八格齐全，快赢优先 | 每个提案能算出省多少 |
| **跟** | 跟进表、状态机、周复盘、双口径收益 | 每个动作有名字和日期 |

## 装进你的 AI

| 工具 | 怎么做 |
|---|---|
| **Claude Code** | 把 `lean-manufacturing-diagnosis/` 放进 `~/.claude/skills/` |
| **Codex / Gemini CLI** | 放进 `~/.agents/skills/`（一份两用） |
| **Cursor / Copilot** | 放进该客户端的 skills 目录 |
| **扣子 Coze** | 见 [`coze/`](coze/)：把 `agent-prompt.md` 粘进人设，3 分钟建一个 Agent |
| **网页版任意模型** | 直接把 `SKILL.md` 全文粘进对话，说"按这个流程给我做诊断" |

技能名必须与文件夹同名：`lean-manufacturing-diagnosis`。

## 里面有什么

```
lean-manufacturing-diagnosis/
├─ SKILL.md              # 方法与流程，先读它
├─ references/           # 按需加载的细节
│  ├─ vsm.md             # 走线、九个数据框、时间线
│  ├─ wastes.md          # 八类浪费的判据与误判
│  ├─ kaizen.md          # A3 八格、打分、好/坏提案
│  └─ tracker.md         # 字段、状态机、收益口径
├─ assets/               # 空白模板，复制即用
│  ├─ a3.md
│  ├─ tracker.md
│  └─ waste-list.md
└─ coze/                 # 扣子版：人设提示词 + 搭建步骤
```

## 为什么可信

方法不是发明的，是公开的成熟工具：价值流图（Rother & Shook,《Learning to See》）、TIMWOODS、A3（丰田）。

这个 skill 只加了三样东西：

1. **证据链**——位置 + 现象 + 量化 + 来源，缺一条就是印象，不是发现。
2. **一次三个**——提案超过三个，客户一个都不做；三个里必须有一个快赢。
3. **双口径收益**——财务口径（能入账）和现场口径（能讲故事）分开写，不混着吹。

## 边界

- **不替代现场**。没去过现场，它只会给你一份带 `[假设]` 的清单——那也有用，但别拿去签合同。
- **不编数据**。数字必须能追到人、表或某次测量；缺就写"待补"。
- **不给行业平均值**。每个厂的数据只对自己的厂有效。

## 路线图

- [ ] 行业包：电子与设备装配（先做）→ 注塑与机加 → 医疗 → 新能源化工
- [ ] 脱敏案例库：真实案例陆续补入（欢迎 PR）
- [ ] 英文版

## 作者

**刘建华**｜深圳明烜咨询

做了几十年精益诊断，主要打电子与设备装配、注塑与机加、医疗、新能源化工这几类厂的交期、库存、效率问题。

- 邮件：**cnherman@hotmail.com**
- 想约诊断、想做行业包、发现哪里不对：[开 Issue](https://github.com/cnherman88/lean-manufacturing-diagnosis/issues) 或直接发邮件

真实案例正在脱敏，会陆续补进 [`examples/`](examples/)——都是现场跑出来的，不是编的。

## 许可

MIT。拿去用、改、商用都行；改了欢迎提 PR。
