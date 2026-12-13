# 发布清单

## 当前状态（v0.2.0 已发布 2026-12-13）

- 仓库：https://github.com/cnherman88/lean-manufacturing-diagnosis （public，默认分支 `main`）
- 作者 / 版权人：刘建华（深圳明烜咨询）· cnherman@hotmail.com
- **v0.2.0 产品化**：核心免费 + 行业包/案例库/服务/企业版四层付费，见 [pricing.md](pricing.md)
- Description、11 个 topics、MIT 许可证识别均已就位
- `examples/` 全部为示例数据，无真实客户名；真实案例库骨架在 [cases.md](cases.md)

## 产品结构（v0.2.0）

| 层级 | 内容 | 位置 | 收费 |
|---|---|---|---|
| 免费核心 | 方法 + 模板 + 扣子版 + 示例 | 仓库主体 | MIT 免费 |
| 行业包 | 4 个行业术语/判据/案例 | `industry-packs/`（预览）+ 私域交付（完整） | ¥199/个 |
| 案例库 | 真实脱敏案例 | `cases.md`（骨架）+ 私域交付（正文） | ¥99/月订阅 |
| 服务 | 陪跑/内训/评审/企业版 | `services.md` + `contact.md` | ¥800–50,000 |

> **重要**：付费内容（完整行业包、案例正文）不放公开仓库，避免 MIT 把它们变成免费。公开仓库只放"预览 + 结构 + 价值说明"。

## 换作者或改仓库时要同步的地方

- [ ] `README.md` 的 `## 关于作者` 一节
- [ ] `LICENSE` 版权行
- [ ] `docs/contact.md` 的联系方式
- [ ] `docs/services.md` 的联系方式与档期说明
- [ ] 本文件上面的仓库地址
- [ ] 确认 `examples/` 和 `docs/cases.md` 里是示例，不含真实客户名

## GitHub 设置

- Description：`精益诊断 Agent Skill：VSM→七大浪费→A3→跟进表。核心免费，含行业包与顾问服务。`
- Topics（11 个）：`lean` `lean-manufacturing` `value-stream-mapping` `a3` `kaizen` `seven-wastes` `continuous-improvement` `manufacturing` `manufacturing-consulting` `agent-skill` `prompt-engineering`
- 勾选 Issues（收案例、收行业包需求、收 FAQ）
- Release 打 `v0.2.0`，附 `SKILL.md` + 行业包预览压缩包
- README 顶部固定联系方式与转化入口

## 转化入口布置（关键）

README 里已埋好三层入口，按顺序自然引导：
1. 免费下载核心 → 用出效果
2. 行业包 / 案例库订阅 → 第一次付费（¥99–199）
3. 服务 / 企业版 → 高客单（¥800–50,000）

每一层入口都指向 `docs/pricing.md` → `docs/contact.md`，客户在需要时才看到，不硬塞。

## 发布后行动

- 每天回一次 Issues，哪怕只说"收到，下周补"
- 真实使用中的问题记进 `docs/faq.md`
- 观察：**star 不是目的，私信咨询才是**——README 留了能直接点开的邮件入口
- 跑通第一单服务后，把过程脱敏写成第一个真实案例，补进案例库

## 后续版本想法

- v0.3：补 3 个行业包（注塑机加 / 医疗 / 新能源化工）
- v0.4：案例库补到 10 个真实案例
- v0.5：英文版 README + 核心 skill
- 长期：企业版 SaaS（企微/飞书插件化）
