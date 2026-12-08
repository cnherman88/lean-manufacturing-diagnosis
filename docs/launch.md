# 发布清单

## 当前状态（v0.1.0 已发布）

- 仓库：https://github.com/cnherman88/lean-manufacturing-diagnosis （public，默认分支 `main`）
- 作者 / 版权人：刘建华（深圳明烜咨询）· cnherman@hotmail.com
- Description、11 个 topics、MIT 许可证识别均已就位
- `examples/` 全部为示例数据，无真实客户名

## 以后换作者或改仓库时要同步的地方

- [ ] `README.md` 的 `## 作者` 一节
- [ ] `LICENSE` 版权行
- [ ] 本文件上面的仓库地址
- [ ] 确认 `examples/` 里的数据是示例，不含真实客户名

## GitHub

仓库名建议：`lean-manufacturing-diagnosis`（和文件夹同名，skill 才认）

```bash
cd lean-manufacturing-diagnosis
git init
git add .
git commit -m "feat: lean manufacturing diagnosis skill (VSM -> wastes -> A3 -> tracker)"
git branch -M main
git remote add origin https://github.com/<你的用户名>/lean-manufacturing-diagnosis.git
git push -u origin main
```

仓库设置：

- Description（英文，搜索用）：`A lean manufacturing diagnosis agent skill: VSM mapping, seven wastes, A3 kaizen proposals, follow-up tracker. Plain markdown, no code.`
- Topics（已设置 11 个）：`a3` `agent-skill` `continuous-improvement` `kaizen` `lean` `lean-manufacturing` `manufacturing` `manufacturing-consulting` `prompt-engineering` `seven-wastes` `value-stream-mapping`
- 勾选 Issues（收案例、收行业包）
- Release 打 `v0.1.0`，附上 `SKILL.md` 压缩包，方便不会 git 的人下载

## 扣子

按 `coze/setup.md` 走，发布后把 Agent 链接加到 README 顶部。

## 传播文案

### 朋友圈（短）

> 把二十年的精益诊断流程，压成了一个 8KB 的文本文件。
> 进厂门先走四站：门卫、老板、两个仓库、不良品区——十分钟，红线先锁死。然后 测现场 → 识浪费 → 出提案 → 建跟进表，四步走完，文件夹就是报告。
> 不写代码，扔进任何 AI 都能用。开源了，自取。
> https://github.com/cnherman88/lean-manufacturing-diagnosis

### 知乎 / 公众号（长）

标题：**我把精益诊断做成了一个 AI 技能，8KB，开源**

结构：
1. 一个场景：走一天现场，写三天报告，老板只看第一页
2. 为什么是"技能"而不是"提示词"：四步有出口检查，缺数据会标"待补"而不是编
3. 三个我加的硬规矩：证据链、一次三个、双口径收益
4. 怎么用：Claude / 扣子 / 网页版
5. 边界：它不替代现场
6. 结尾：仓库地址 + 欢迎提行业包

### LinkedIn（英）

> I turned 20+ years of lean diagnosis into an 8KB text skill.
> VSM → seven wastes → A3 → tracker. No code, works in any agent that reads SKILL.md.
> The three rules that make it different: evidence chain, three proposals max, dual-basis savings.
> Open source. Link in comments.

## 发布后 7 天

- 每天回一次 Issues，哪怕只说"收到，下周补"
- 把真实使用中的问题记成 `docs/faq.md`，比写十篇推文有用
- 观察：star 不是目的，**私信咨询**才是。README 里留一个能直接点开的联系方式

## 后续版本（v0.2 想法）

- 行业包：电子装配、汽车零部件、食品、化工，每个包里换术语和示例
- 案例库：脱敏案例，一页一个，按浪费类型索引
- 双人版：诊断 + 内容（一人跑现场，一人做传播物料）
