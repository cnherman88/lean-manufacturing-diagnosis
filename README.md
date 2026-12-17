# 测 · 识 · 改 · 跟 ｜精益诊断系统

**把一次车间走查，变成客户能签字、能复盘、能续费的诊断包。**

价值流测绘（VSM）→ 七大浪费 → 改善提案（A3）→ 跟进表。四步走完，文件夹就是报告。
不写代码——任何会读 `SKILL.md` 的 AI（Claude Code / Codex / Cursor / 扣子 / 网页版大模型）都能跑。

[![License: MIT（核心免费）](https://img.shields.io/badge/license-MIT%20核心免费-green.svg)](LICENSE)
[![Agent Skills](https://img.shields.io/badge/format-Agent%20Skills-blue.svg)](https://agentskills.io)
[![版本](https://img.shields.io/badge/version-v0.3.1-orange.svg)](CHANGELOG.md)
[![中文](https://img.shields.io/badge/lang-中文-red.svg)](README.md)

---

## 🎬 60 秒看懂：一份能签字的诊断包长什么样

方法说得再好，不如直接看交付物。下面这段 60 秒演示，把一份真实项目（脱敏）的诊断报告从封面翻到续约页——**这就是客户拿到的东西**。

![60秒看懂可签字诊断包](docs/samples/showcase-60s.gif)

> **门面样板**（真实项目脱敏，成果数字为真实数据）：
> [📄 PDF · 可直接发客户](docs/samples/diagnosis-package-showcase.pdf) ｜
> [🌐 HTML · 可在线看/改](docs/samples/diagnosis-package-showcase.html) ｜
> [📝 空白填写模板 PDF](assets/report-template-blank.pdf) ｜
> [🌐 空白模板 HTML](assets/report-template-blank.html)
>
> 含：封面 → 签字确认书（双方盖章）→ 一页纸摘要 → 任务书 → VSM → 七大浪费 → A3 ×2 → 跟进表 → 复盘续约。**每页都带证据、能签字、可复盘。**

---

## 谁在用这套东西

| 你是谁 | 用它干什么 | 省下的时间 |
|---|---|---|
| **精益/改善顾问** | 把每次现场诊断标准化，新人照着跑就是及格线 | 报告从 3 天 → 半天 |
| **厂长 / 生产经理** | 交期拖、库存高、换型慢时，先跑一遍找出真瓶颈 | 不用等顾问进场就能定位问题 |
| **质量 / 工程经理** | 把现场笔记整理成有证据、有数字的改善提案 | 提案从"加强管理"变成能算钱的动作 |
| **培训 / 咨询机构** | 做成客户可带走的诊断工具，作为项目交付物 | 交付物标准化，可复制 |

## 三个硬规矩（这是它和"随便一个提示词"的区别）

1. **证据链**——每条浪费 = 位置 + 现象 + 量化 + 来源，缺一条就只是印象，不进提案。
2. **一次三个**——提案最多 3 个，至少一个两周内能做完。一次报二十个问题，客户一个都不会做。
3. **双口径收益**——财务口径（能入账）和现场口径（能讲故事）分开写，不混着吹。

方法不是发明的，是公开的成熟工具：价值流图（Rother & Shook,《Learning to See》）、TIMWOODS、A3（丰田）。
这套系统只加了上面这三样，把"方法"变成"能执行的流程"。

## 60 秒看效果

> **你**：帮我诊断一条电机装配线，交期从 15 天拖到 25 天，客户已经在催。
>
> **它**：先确认五件事——① 哪个产品族？② 客户原话？③ 手上有啥数（节拍/库存/良率/换型/班次）？④ 能进车间计时拍照吗？⑤ 给谁看？
>
> 进门前先走四站：门卫、决策人、两个仓库、不良品区——十分钟锁死红线。
>
> 然后按 测 → 识 → 改 → 跟：倒着走出货口，填九个数据框，算交付周期和增值比；八类浪费逐条筛，只留有证据的；最多三张 A3，必须有一张快赢；最后落成跟进表和给老板的一页纸。

完整输出示例：[`examples/example-diagnosis.md`](examples/example-diagnosis.md)（示例数据，非真实客户）。

> **想先看真项目长什么样？**（附可直接发客户的 PDF）
>
> ① [生物制药一次性耗材 · 连续 5 期，年产值 4,500 万 → 1.1 亿](docs/samples/case-biopharma-5phases.md) ［[PDF](docs/samples/case-biopharma-5phases.pdf)］
> ② [牙科医疗器械 · 27 人做 4 万，13 人做 8 万](docs/samples/case-dental-device.md) ［[PDF](docs/samples/case-dental-device.pdf)］
> ③ [共享出行平台 · 给 10 家供应商打完分，只动了一家](docs/samples/case-supplier-mes.md) ［[PDF](docs/samples/case-supplier-mes.pdf)］
>
> 三个案例一页看完 → [**案例摘要（一页 PDF）**](docs/samples/three-cases-onepager.pdf)
> 12 家客户 / 16 个项目的完整案例库见 [案例库](docs/cases.md)（公开 5 个样本）。

## 四步流水线

| 阶段 | 做什么 | 出口检查 |
|---|---|---|
| **进门** | 门卫 → 决策人 → 两个仓库 → 不良品区，十分钟 | 红线 ≤3 条、库存天数、返工在制 |
| **测** | 倒着走产线，填九个数据框，画时间线 | 每道工序 ≥6/9 项有数 |
| **识** | TIMWOOD+S 过筛，每条写 位置/现象/量化/来源 | 无量化的进"观察项" |
| **改** | ≤3 张 A3，八格齐全，快赢优先 | 每个提案能算出省多少 |
| **跟** | 跟进表、状态机、周复盘、双口径收益 | 每个动作有名字和日期 |

## 免费核心 vs 付费增强

**核心方法永久免费、MIT 许可**——就是把诊断方法做成 AI 能执行的那部分（下面表格上半）。
真正省时间、能直接用在具体行业与客户场景的部分，是付费产品（下半）。详见 [定价与服务](docs/pricing.md)。

| | 内容 | 获取 |
|---|---|---|
| 🟢 免费核心 | `SKILL.md` 方法主文件 + 4 份 `references/` 细节 + `assets/` 模板 + 扣子版提示词 | 本仓库直接下载，永久免费 |
| 🟢 免费示例 | 1 份完整示例诊断（电机装配线） | 本仓库 `examples/` |
| 🟢 免费案例样本 | 3 个真实项目案例（附可发客户的 PDF）+ 一页摘要，覆盖生物制药、精密耗材、平台供应链 | [案例样本](docs/samples/) |
| 🔵 付费·行业包 | 按行业替换术语、判据、基线、示例：电子装配（v1.0 已发布） / 注塑机加 / 医疗 / 新能源化工 | [行业包](industry-packs/) |
| 🔵 付费·案例库 | 12 家客户 / 16 个项目完整版：判断过程、三张 A3 全文、三个月回看 | [案例库](docs/cases.md) |
| 🔵 付费·服务 | 顾问陪跑、企业内训、诊断报告评审 | [服务说明](docs/services.md) |
| 🔵 付费·企业版 | 装进企业微信/飞书/Coze，配专属知识库与术语 | [联系作者](docs/contact.md) |

> 为什么这样分：核心方法应该像精益本身一样开放；但把方法变成"你这个行业、你这个客户能直接用"的东西，是持续投入，靠这个收费才做得下去。

## 装进你的 AI

| 工具 | 怎么做 |
|---|---|
| **Claude Code** | 把 `lean-manufacturing-diagnosis/` 放进 `~/.claude/skills/` |
| **Codex / Gemini CLI** | 放进 `~/.agents/skills/`（一份两用） |
| **Cursor / Copilot** | 放进该客户端的 skills 目录 |
| **扣子 Coze** | 见 [`coze/`](coze/)：把 `agent-prompt.md` 粘进人设，3 分钟建一个 Agent |
| **网页版任意模型** | 直接把 `SKILL.md` 全文粘进对话，说"按这个流程给我做诊断" |

技能名必须与文件夹同名：`lean-manufacturing-diagnosis`。

## 目录结构

```
lean-manufacturing-diagnosis/
├─ SKILL.md                    # 方法与流程，先读它
├─ references/                 # 按需加载的细节
│  ├─ vsm.md                   # 走线、九个数据框、时间线
│  ├─ wastes.md                # 八类浪费的判据与误判
│  ├─ kaizen.md                # A3 八格、打分、常见套路
│  └─ tracker.md               # 字段、状态机、收益口径
├─ assets/                     # 空白模板，复制即用
│  ├─ a3.md
│  ├─ tracker.md
│  ├─ waste-list.md
│  └─ report-template-blank.*  # 完整诊断报告空白模板（html / pdf）
├─ coze/                       # 扣子版：人设提示词 + 搭建步骤
├─ examples/                   # 示例输出
├─ industry-packs/             # 行业包（付费；电子装配 v1.0 已发布）
├─ docs/                       # 定价、服务、案例库、FAQ、发布说明
│  └─ samples/                 # 案例样本 + 门面样板（md / html / pdf / gif）
│     ├─ diagnosis-package-showcase.* # 门面样板：能签字的完整诊断包
│     └─ showcase-60s.gif       # 60秒演示动图（README 顶部）
└─ CHANGELOG.md
```

## 边界（先说清楚，省得误会）

- **不替代现场**。没去过现场，它只会给带 `[假设]` 的清单——那也有用，但别拿去签合同。
- **不编数据**。数字必须能追到人、表或某次测量；缺就写"待补"。
- **不给行业平均值**。每个厂的数据只对自己的厂有效。
- **不碰安全/法规/环保**。这些找相应持证专业人员。

## 常见问题

见 [docs/faq.md](docs/faq.md)。没找到答案？[开 Issue](https://github.com/cnherman88/lean-manufacturing-diagnosis/issues) 或直接邮件。

---

## 关于作者

**刘建华**｜深圳明烜咨询

做了几十年精益诊断，主要打电子与设备装配、注塑与机加、医疗、新能源化工这几类厂的交期、库存、效率问题。长期在全国驻厂，知道车间里什么话能说、什么提案会被当场否掉。

- 商务合作 / 咨询 / 行业包定制：**cnherman@hotmail.com**
- 想约诊断、想做行业包、发现哪里不对：[开 Issue](https://github.com/cnherman88/lean-manufacturing-diagnosis/issues)

## 许可

核心方法（`SKILL.md`、`references/`、`assets/`、`coze/`）为 **MIT**：拿去用、改、商用都行，改了欢迎提 PR。
行业包、案例库、企业版为独立付费产品，**不在 MIT 许可范围内**，详见 [docs/pricing.md](docs/pricing.md)。
