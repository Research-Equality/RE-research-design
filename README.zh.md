# RE-research-design

[English](README.md) | [简体中文](README.zh.md)

这是一个面向研究设计、方法形式化、实验规划与评测协议起草的权威技能仓库。

本仓库只保留研究设计上游阶段需要的能力：想法生成、创新性评估、研究规划、方法拆解、算法形式化、实验设计与统计分析。它不是一个覆盖论文写作到投稿答辩全流程的通用学术工具箱，而是 Research-Equality 体系下专门负责“研究什么、怎么研究、如何评估”的 curated skills 仓库。

## 仓库定位

- 只保留和研究选题、方法设计、实验规划、评测设计直接相关的 skills
- 统一整理为可移植的仓库结构，不依赖作者本地绝对路径
- 作为 Research-Equality 中研究设计类 skills 的权威归档位置
- 文献发现类能力放到 `RE-literature-discovery`，论文写作与投稿类能力不放在这里

## 已收录技能

技能集合位于 [skills/](skills/)。

### 策略与规划

- `brainstorming-research-ideas`：用结构化 brainstorming 框架扩展研究方向空间
- `creative-thinking-for-research`：用创造力与类比推理框架生成更跳跃的新想法
- `idea-generation`：生成并筛选研究方向候选
- `scientific-brainstorming`：以对话式方式做科学问题发散和问题重构
- `trend-grounded-opportunity-finding`：从趋势、方法迁移与缺口信号中提炼优先机会
- `template-grounded-idea-generation`：在既有实验模板和代码约束下生成可实现的研究想法
- `hypothesis-generation`：把观察、初步证据和机制猜想整理成可检验假设
- `novelty-assessment`：对候选方向做严格创新性核查
- `research-planning`：把方向落成完整研究与交付计划
- `success-signal-experiment-planning`：把研究方向写成带 success signals 的阶段化执行计划
- `research-template-design`：把某类问题整理成稳定、可复用的实验模板
- `research-memory-evolution`：把 ideation 和 experiment 循环中的经验沉淀成可复用记忆

### 方法形式化

- `atomic-decomposition`：把方法拆成可追踪的原子概念
- `math-reasoning`：整理假设、记号、推导和统计检验
- `algorithm-design`：产出伪代码与结构图

### 评测设计

- `experiment-design`：规划实验阶段、消融、指标与超参搜索
- `condition-role-experiment-design`：用 reference / proposed / variant 条件结构表达通用实验计划
- `baseline-anchored-experiment-design`：围绕既有 baseline 和固定接口规划有限实验序列
- `data-analysis`：做统计汇总、显著性检验与结果校验
- `scientific-critical-thinking`：审视证据质量、偏差风险和设计有效性
- `stage-reflection-plan-updates`：在关键 checkpoint 后根据结果更新剩余计划
- `pivot-refine-research-decision`：基于实验结果决定继续、细化还是转向

更详细的目录说明见 [skills/README.md](skills/README.md)。

## 路由规则

为避免技能边界重叠，仓库现在使用“一条主链 + 少量显式分支”：

1. 先选一个 ideation 入口：
   `scientific-brainstorming` 适合模糊探索
   `brainstorming-research-ideas` 适合结构化发散
   `creative-thinking-for-research` 适合强制跳出局部最优
   `trend-grounded-opportunity-finding` 适合基于趋势和缺口排序
   `template-grounded-idea-generation` 适合受现有 harness 约束的想法生成
2. 用 `idea-generation` 把候选方向收敛、打包和排序
3. `novelty-assessment`
4. 只有在已有观察需要变成可检验主张时才用 `hypothesis-generation`
5. `research-planning`
6. `success-signal-experiment-planning`
7. 只有在要做可复用研究脚手架时才用 `research-template-design`
8. 当方法需要形式化时，用 `atomic-decomposition` 与 / 或 `math-reasoning`，再到 `algorithm-design`
9. `experiment-design`
10. 如有需要，再二选一实验专用分支：
   `condition-role-experiment-design` 适合可移植 schema
   `baseline-anchored-experiment-design` 适合固定 harness 和有限预算
11. `scientific-critical-thinking`
12. `data-analysis`
13. `stage-reflection-plan-updates`
14. `pivot-refine-research-decision`
15. `research-memory-evolution`

去冗余规则：

- ideation 默认只选一个入口 skill，然后统一收敛到 `idea-generation`，不要把多个相近 skill 串起来全跑一遍。
- `research-planning` 是顶层研究计划；`success-signal-experiment-planning` 是把它细化成可执行阶段，不替代前者。
- `research-template-design` 是可选支线，只在要做可复用 harness 时使用。
- `experiment-design` 是默认实验规划器；两个 experiment specialization 是按约束触发的分支，不是默认后续步骤。
- `stage-reflection-plan-updates` 负责局部计划修订；`pivot-refine-research-decision` 负责全局继续 / 细化 / 转向决策。

共享产物约定：

- `outputs/<project-slug>/idea_candidates.json`
- `outputs/<project-slug>/opportunity_map.json`
- `outputs/<project-slug>/novelty_report.json`
- `outputs/<project-slug>/hypotheses.md` 或 `hypotheses.json`
- `outputs/<project-slug>/research_plan.json`
- `outputs/<project-slug>/success_criteria.md`
- `outputs/<project-slug>/template_spec.md`
- `outputs/<project-slug>/method_atoms.json`
- `outputs/<project-slug>/algorithm_spec.md`
- `outputs/<project-slug>/experiment_design.json`
- `outputs/<project-slug>/condition_plan.yaml`
- `outputs/<project-slug>/run_plan.md`
- `outputs/<project-slug>/critical_review.md`
- `outputs/<project-slug>/analysis/`
- `outputs/<project-slug>/plan_update.json`
- `outputs/<project-slug>/research_decision.md`
- `outputs/<project-slug>/memory/`

## 仓库结构

```text
skills/
  algorithm-design/
  atomic-decomposition/
  brainstorming-research-ideas/
  creative-thinking-for-research/
  data-analysis/
  experiment-design/
  condition-role-experiment-design/
  baseline-anchored-experiment-design/
  hypothesis-generation/
  idea-generation/
  math-reasoning/
  novelty-assessment/
  pivot-refine-research-decision/
  research-memory-evolution/
  research-planning/
  research-template-design/
  scientific-brainstorming/
  scientific-critical-thinking/
  stage-reflection-plan-updates/
  success-signal-experiment-planning/
  template-grounded-idea-generation/
  trend-grounded-opportunity-finding/
```

## 使用方式

默认从仓库根目录执行命令。

```bash
python skills/idea-generation/scripts/novelty_check.py \
  --idea "Adaptive attention head pruning via gradient-guided importance" \
  --max-rounds 5

python skills/experiment-design/scripts/design_experiments.py \
  --method "contrastive learning with curriculum negatives" \
  --task classification \
  --format markdown

python skills/data-analysis/scripts/stat_summary.py \
  --input results.csv \
  --compare method \
  --metric accuracy \
  --output outputs/demo/analysis/summary.json
```

推荐环境：

- Python 3.10+
- 可选环境变量：`SEMANTIC_SCHOLAR_API_KEY`
- 可选依赖：`numpy`、`scipy`

## 收录规则

- 一个 skill 必须直接服务于研究想法生成、方法形式化、实验规划或评测设计
- 文献发现、引文管理、综述写作应放在 `RE-literature-discovery`
- 代码实现、论文排版、编译、rebuttal、slides 等能力不应放在这里
- 优先保留可脚本化、可复用、可审计的 skills

## 来源说明

当前技能集主要从本地快照 `agent-research-skills/`、`AI-research-SKILLs/`、`claude-scientific-skills/`、`ai-scientist/`、`AutoResearchClaw/` 和 `EvoScientist/` 中筛选整理而来。

这里只保留“研究设计”相关能力。其他重叠但更偏下游的能力被有意排除，以保证仓库始终聚焦在研究设计本身。最终权威版本以 [skills/](skills/) 目录为准。
