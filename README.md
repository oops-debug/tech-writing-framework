# tech-writing-framework

一个面向中文技术写作的 Skill，服务技术方案、项目规划、架构评审、工程复盘和领导汇报。

它的重点是把技术事实写清楚。文章保留原有证据、路径、版本、数字和边界，减少管理套话、硬翻术语和模板化句式。

## 面向人群

- 技术负责人、架构师和研发工程师
- 需要写项目规划、技术方案和架构评审的人
- 需要把技术进展讲给管理者或跨团队听的人
- 希望减少 AI 腔、长句和抽象套话的中文技术作者

## 主要写法

- 普通正文使用短句，一个句子只承担一个主要判断。
- 段落尽量控制在 1–2 行，并列的条件、结果和检查项可以一条一行。
- 从代码、配置、服务、设备和结果之间的执行链路写起。
- 把交付目标写成代码、配置、镜像、日志、测试记录和复现步骤。
- 把“能加载、能返回、通过固定条件测试”分开判断。
- 小众术语没有稳定中文译法时保留英文，或首次出现时补充英文原意。
- 不使用“先说结论”“分几步”“第一步/第二步”等元话语。
- 不使用“不是……而是……”句式。需要对比时拆成两句，直接写对象、条件和结果。
- 原句已经自然、准确时采用最小改动，避免把技术判断改成项目管理模板。

## 蒸馏方法与文风来源

本 Skill 使用 `nuwa-skill` 的主题 Skill 变体完成蒸馏。流程包括封存考题、提炼写作招式和心智模型、生成 Skill、机检、独立验收和真实任务测试。封存题不回写到 Skill，验证结果记录在 [`FIDELITY.md`](FIDELITY.md)。

蒸馏对象综合四位中文技术作者的写法，只提取信息组织方式、判断语气和句子节奏，不模仿个人口头禅或标志性句式。

- **阮一峰**。清楚、简洁、单线减法和文档规范。见 [`01-writings.md`](references/research/01-writings.md)。
- **陈皓 / 左耳朵耗子**。工程判断、问题模型、多方案权衡和评审协议。见 [`02-conversations.md`](references/research/02-conversations.md)。
- **刘未鹏**。显性推理链、前提暴露、最小反例、认知边界和公开勘误。见 [`03-expression-dna.md`](references/research/03-expression-dna.md)。
- **GeekPM / 孙浩**。硬件实证、数据和标准锚点、诚实复盘以及汇报分寸。见 [`05-decisions.md`](references/research/05-decisions.md)。

四种写法的组合边界和适配关系见 [`06-timeline.md`](references/research/06-timeline.md)。外部批评和失效边界见 [`04-external-views.md`](references/research/04-external-views.md)。

## 快速开始

### 1. 安装

把下面这句话直接发给 Agent，让它完成安装并确认结果。

```text
请把 https://github.com/oops-debug/tech-writing-framework 安装为我的 tech-writing-framework Skill，并确认安装路径和机检结果。
```

### 2. 最简提示词

```text
用 tech-writing-framework 改写原版 <原稿路径>。保留原版，生成一份去 AI 味的副本。
```

需要明确 Skill 文件时，可以写成：

```text
用 <Skill目录>/SKILL.md，改写原版 <原稿路径>。保留原版，生成一份去 AI 味的副本。
```

### 3. 独立验收

改写完成后另开一个对话，只读取 Skill、原版和副本，检查以下内容：

- 标题、段落、表格、链接、路径、数字和代码标记
- 小众术语和英文项目名是否被硬翻
- 句子是否通顺，段落是否过长
- 管理套话和模板句是否残留
- 技术范围、否定条件、失败边界和未测项目是否改变

文件生成不等于验收通过。任一项不满足，都要回到原文修正后再验收。

改写过程还应在每个阶段结束后做一次复核。环境支持子代理时，优先让独立子代理检查当前阶段，复核代理只读，不继承改写代理的自评。复核不通过就回到当前阶段重做，不能把问题留到最后一次检查。

## 目录结构

```text
SKILL.md                  Skill 主文件
references/casebook.md    案例索引
references/voice.md       语气样本
references/research/      六路研究底稿和封存题
FIDELITY.md               验证记录
```

## 机检

本 Skill 的完整机检由 `nuwa-skill` 提供。使用时把路径替换成你的本地目录：

```powershell
python <nuwa-skill>/scripts/quality_check.py <tech-writing-framework目录>
```

## 边界

这个 Skill 适合技术方案、项目规划、架构评审、工程复盘和领导汇报。它不替代项目数据、专业标准、安全审查或负责人判断，也不在一般性问题上自动触发。
