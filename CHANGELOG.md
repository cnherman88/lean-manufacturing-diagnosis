# 更新日志

## v0.3.0 (2026-12-13) — 第一个完整行业包（电子装配）

### 新增
- `industry-packs/electronic-assembly/` 升级为 v1.0：
  - `glossary.md`：术语对照 + 现场黑话 + 三句现场话术
  - `judgment.md`：八大浪费判据增强（沿用三段式）+ 电子装配五大红线
  - `data-frames.md`：必加六项数据框 + 场景化加记 + 口径统一 + 无 MES 小厂拿数法
  - `deep-dives.md`：三大专项（SMT 换线 / 测试瓶颈 / 齐套）
  - `quick-card.md` + `quick-card.html` + `quick-card.pdf`：一页 A4 打印速查卡
  - `cases/README.md`：行业案例索引（3 个公开样本对照 + 模板 + 待补项）

### 变更
- `industry-packs/electronic-assembly/README.md`：从"预览版"升级为 v1.0 完整门面
- `industry-packs/README.md`：电子装配状态改为"v1.0 已发布"
- `README.md`：行业包状态标注电子装配已发布

### 说明
- 判据沿用核心 `references/wastes.md` 三段式，行业包是"加深层"不是另起炉灶
- 标 `【待你补】` 的 4 处为作者现场经验位，交付客户前清除

## v0.2.3 (2026-12-13) — 第三个案例 + 一页摘要

### 新增
- `docs/samples/case-supplier-mes.md` / `.html` / `.pdf`：供应商智能制造（10 家评估、样板 +160%、复制 +30%）
- `docs/samples/three-cases-onepager.html` / `.pdf`：三个案例一页 A4 摘要

### 变更
- `docs/cases.md`：C-009 改为公开样本 5（现公开 5 个，其中 3 个附成品页）
- `README.md`：案例入口列出三个样本 + 摘要直链

### 说明
供应商案例的核心不是 +160%，而是"样板与复制的落差"——顾问在场 +160%、顾问撤离 +30%，
这个预期差写在正文里，作为对客户的诚实提示。

## v0.2.2 (2026-12-13) — 第二个案例样本

新增牙科医疗器械案例，行文改为顾问口吻（拆解式，不复用时间轴模板）。

### 新增
- `docs/samples/case-dental-device.md` / `.html` / `.pdf`：27 人做 4 万、13 人做 8 万（2020.07–2021.01）
- 内含"账不准 → 排产靠猜 → 缺料插单 → 仓库更堵"闭环图示（SVG）
- 主动标注 +117.9% 为期末峰值周、非全年均值

### 变更
- `docs/cases.md`：C-004 由付费索引改为公开样本 4（现公开 4 个）
- `README.md`：案例入口列出两个样本，附各自 PDF 直链

## v0.2.1 (2026-12-13) — 案例上线

把真实项目案例做成可交付、可引流的产品资产。**公开 3 个样本，其余 9 个锁为付费内容。**

### 新增
- `docs/samples/case-biopharma-5phases.md`：第一个案例样本——生物制药一次性耗材 5 期连载（从 9.4 天到 4.2 天，年产值 2.28 亿）
- `docs/samples/case-biopharma-5phases.html`：同内容的排版版，A4 打印友好
- `docs/samples/case-biopharma-5phases.pdf`：可直接发客户的 PDF（6 页）
- `docs/cases.md` 重构：公开 3 个完整样本（C-001 / C-005 / C-008）+ 其余 9 个仅开放索引

### 变更
- `README.md`：「60 秒看效果」后新增案例样本入口（含 PDF 直链）；免费层表格增加"免费案例样本"一行
- 修正 C-005 二期 VPPH 增幅笔误：1,800→2,600 应为 **+44%**（原写 +29%）

### 不变
- 核心方法（SKILL.md / references/ / assets/ / coze/）内容与 MIT 许可完全不变

## v0.2.0 (2026-12-13) — 产品化

把"开源作品"升级为"有清晰变现路径的产品"。**核心方法不变、继续 MIT 免费**；补齐商业化门面。

### 新增
- `docs/pricing.md`：四层定价方案（免费核心 / 行业包 / 订阅 / 服务 / 企业版）+ 转化路径 + 90 天目标
- `docs/services.md`：四类服务产品化描述（诊断陪跑 / 企业内训 / 报告评审 / 企业版部署）
- `docs/faq.md`：常见问题（分产品、效果、付费、合作四类）
- `docs/contact.md`：统一联系方式
- `docs/cases.md`：案例库骨架 + 脱敏规范（案例正文待补）
- `industry-packs/`：行业包体系 + 电子装配预览版
- `CHANGELOG.md`：本文件

### 变更
- `README.md`：重定位为产品门面——价值主张、目标用户、免费 vs 付费分层、成交入口
- `docs/launch.md`：发布清单同步 v0.2.0 结构

### 不变
- 核心方法（SKILL.md / references/ / assets/ / coze/）内容与 MIT 许可完全不变

## v0.1.0 (2026-12-08)

- 首个版本：VSM → 七大浪费 → A3 → 跟进表四步流水线
- 三条硬规矩：证据链、一次三个、双口径收益
- 扣子 Coze 版提示词与搭建步骤
- 完整示例诊断（电机装配线）
