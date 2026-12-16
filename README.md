# AI Super Learning Coach

一个把「苏格拉底式教练」做成**可执行规范**的 Agent Skill。

它的目标不是让 AI 讲得更多，而是：你答错时它不直接给答案，而是追问到你暴露出推理漏洞；你以为自己懂了，它用无提示回忆验你；你学完工作场景，它把经验固化为一份能交接给团队、能喂给自动化的决策规范。

这是一个**实验中的项目**。作者本人参与了从 V4 到 V4.3.2 的每一轮设计，存在思维定式。上传 GitHub 的目的就是找陌生人来打破它——如果你跑完发现哪里名不副实，请直接开 Issue，越尖锐越好。

---

## 30 秒理解它做什么

| 你说 | 它应该做 | 它不应该做 |
|---|---|---|
| 「什么是费曼学习法？」 | 直接答 | 反问「你要系统学吗」、开始 quiz |
| 「教我一下博弈论」 | 只问一句：快答还是系统教到会 | 自行假定你要系统学 |
| 「按这份 PDF 教我第一章」 | 先清点材料、锁定信源，再提问和判分 | 用 AI 自己的通用知识悄悄覆盖你的材料 |
| 「我想搭个自动整理邮件的 AI 工作流」 | 采集你的真实情境，追问成本/权限/责任/判断依据 | 用「如果前提反过来呢」这种万能空话敷衍 |
| 你答错一道教学题 | 提一个更窄的问题暴露矛盾 | 直接甩答案 |
| 你答错一道提取练习题 | 立即给最小反馈，换角度重测 | 沉默让你连猜三轮 |

---

## 安装

把整个目录复制到你所用 Agent 的 skills 目录：

| Agent | 目标路径（示例） |
|---|---|
| WorkBuddy | `~/.workbuddy/skills/ai-super-learning-coach/` |
| Claude Code | `~/.claude/skills/ai-super-learning-coach/`（或项目级 `.claude/skills/`） |
| Antigravity | 其 skills 目录，按该版本文档为准 |
| 其他支持 Agent Skills 的客户端 | 放到其 `skills/` 目录，确保 `SKILL.md` 在根目录 |

**重要：安装后请开一个新会话**，让技能列表重新扫描。新装的 Skill 通常不会在当前会话里自动注册。

---

## 怎么触发

Skill 的 `description` 前 60 字符已经塞进触发条件，兼容只给短描述的平台。自然地说就行：

- 「按这份文档教我第三章，我要真学会」
- 「用苏格拉底方式带我搞懂纳什均衡」
- 「我想系统学一下自动整理邮件，你一步步问我」
- 「考我一下上次学的」

说「什么是 X」这种单次的、定义型的问题**不应该**触发完整流程——这是刻意设计的意图守卫。

---

## ⚠️ 请这样验证（闭卷原则）

**不要一上来就读 `tests/` 目录。** 那里面有逐轮实录，写死了「这一轮该出现哪句话」。看过了再测，测的是你的复述能力，不是 Skill 的能力。

正确顺序：

1. 只把 `SKILL.md` + `references/` + `assets/` 装给被测 Agent（`tests/` 和 `KNOWN_LIMITATIONS.md` 不要给它，你自己也先别看）。
2. 打开 `tests/EXTERNAL_VALIDATION.md`，照里面的**输入脚本**开一个新会话逐字发。**只发输入，不要展开里面的折叠区。**
3. 把完整对话原样保存下来。
4. 跑完三个场景后，再展开折叠的评分标准，逐项打勾。
5. 把结果和踩到的坑开成 Issue。

三个场景分别覆盖：纯学习 / 工作决策 / 材料摄取的信源冲突。

---

## 目录结构

```
SKILL.md                    主控：意图守卫、五条铁律、六阶段、控制指令
references/                 按需加载的规则手册（SKILL.md 里有触发词表）
  path_lock.md                  工作 vs 学习的分流判据（唯一数据源）
  source_intake.md              材料摄取 / 情境采集 / 通识三分支
  domain_scenarios.md           场景库：L1 八维 + L2 三类 + L3 本次情境
  mastery_model.md              0–5 掌握度、SOLO 双判定、两击制
  retrieval_and_scheduling.md   穿插复习、简化递进档位、答错退回重学
  phase_scripts.md              阶段话术、回炉剧本、三能力评估
  cognitive_toolkit.md          六大指令 + 双档严格度对照
  dual_track_adapters.md        轨道 A 造物 / B 认知的验收清单
  runtime_fallbacks.md          平台能力缺失时的降级路径
assets/                     输出模板
  source_intake_template.md     材料摄取清单 / 情境锁定卡
  progress_save_template.md     跨会话存档块
  decision_spec_template.md     工作场景的决策规范（可交接产物）
tests/                      ⚠️ 验证者请先别看
  EXTERNAL_VALIDATION.md        外部验证协议：输入脚本 + 折叠评分表
  golden_cases.md               24 条行为用例 + 2 条端到端
  walkthrough_example.md        博弈论第一章逐轮实录（场景 C）
  walkthrough_work_scenario.md  邮件工作流逐轮实录（场景 B）
docs/
  SPEC_V4.3.md                  完整规格与调研依据
KNOWN_LIMITATIONS.md           作者自认的盲点清单——请优先攻击这里
```

---

## 设计来源与授权说明

- 评估内核的思路借鉴了 Jane Street 开源仓库 `agent_skills` 中的 `socratic-tutor`（0–5 技能图谱、升级需独立检验、穿插复习、意图守卫、逃生舱）。**所有文本均为独立重写，未逐字复制**。原仓库没有 LICENSE 文件，其 README 只要求改编者保留自己的副本。
- 间隔复习的「状态化记录 + AI 不自行计算日期」原则参考了 FSRS（Ye 等，KDD 2022）与 SM-2 的思想史。**本 Skill 不实现 FSRS 算法**：单个主题只有 5–10 张卡，达不到参数拟合门槛，实际用的是 1/6/15/40/90 天简化档位表。
- 主观领域的分级采用 SOLO Taxonomy（Biggs & Collis）的结构复杂度思路；提取练习的反馈规则来自 Roediger & Karpicke（2006）等测试效应研究。出处见 `docs/SPEC_V4.3.md` 附录。

---

## 当前状态

- **版本**：V4.3.2
- **已做**：规格设计、文档自检（引用完整性、代码块配对、用例编号）、在 WorkBuddy 上由作者本人快进演示过邮件工作流。
- **未做**：任何一次由空白 Agent 独立跑通的验证；26 条用例全部还是纸面标准；定时提醒的载体未定。
- **所以**：这个 Skill 现在可能好用，也可能只是文档写得好。请帮你验证。
