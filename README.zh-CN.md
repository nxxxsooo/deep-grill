<p align="right">
  <a href="./README.md"><img src="https://img.shields.io/badge/README-English-111418?style=flat-square" alt="Read in English"></a>
</p>

<p align="center">
  <img src="./assets/deep-grill-launch-cn-portrait.png" alt="deep-grill" width="560">
</p>

<h1 align="center">deep-grill</h1>

<p align="center"><strong>澄清想法，拷问答案。</strong></p>

<p align="center">
  一个由证据驱动的 Skill：既能把模糊想法变成产品简报，也能审查已经成形的方案。
</p>

## 一套方法，两种模式

| 输入 | 模式 | 输出 |
| --- | --- | --- |
| 原始想法、意图不清或归用户所有的决策树 | 探索模式 | 已确认的 Product Brief |
| 已成形的方案、设计、决定或隐含做法 | 审查模式 | 结论与修订建议 |

两种模式共用同一套分支循环：调查事实、暴露当前决策前沿、反驳暂定答案，并持续到产物获得确认。不再需要调用第二个拷问 Skill。

## 快速开始

全局安装：

```bash
npx skills@latest add nxxxsooo/deep-grill --skill deep-grill -g -y
```

然后说 `deep grill this idea` 或 `deep grill this plan`。首次调用后，普通回复会继续当前会话，不必再次点名 Skill。

在完整的 [`loop`](https://github.com/nxxxsooo/loop) 工作流中，`deep-grill` 负责想法澄清和对抗性审查；Product Brief 确认后会自动进入 `deep-design`。

## 原生问题工具

如果当前客户端提供原生问题界面，deep-grill 就使用它。如果工具存在但被客户端模式限制，deep-grill 会保留当前决策前沿，请你切换模式，然后等待。只有当客户端没有原生问题界面，或者你明确选择文字提问时，才使用编号文字问题。

## Product Brief

探索模式最终形成一份精炼且经过确认的契约，包括产品或服务、目标用户与场景、问题与目标结果、约束、非目标、已确认决定、证据与假设、成功场景和剩余风险。它不会直接进入设计或实现。

## 完整 Skill

以下是安装的完整 [`SKILL.md`](./SKILL.md) 正文：

<!-- deep-grill-skill-body:start -->
> # Deep Grill
>
> Run one evidence-driven branch loop in either **discovery mode** or **audit mode**. Facts belong to the agent; goals, priorities, risk tolerance, taste, and authority belong to the user.
>
> ## Select The Mode
>
> Use discovery mode when the input is a raw idea, the user asks to be interviewed or clarified, `loop` supplies work without a ready Product Brief, or materially different approaches depend on a user-owned decision tree. Its output is a confirmed Product Brief.
>
> Use audit mode when the user supplies a formed plan, design, decision, or implied approach and wants autonomous pressure-testing, a verdict, or revisions. Its output is an audit verdict.
>
> If the mode is initially unclear, state and audit the smallest plausible approach. Switch to discovery mode only when continuing would invent a material user-owned decision. Discovery mode may use audit passes between question rounds; the modes share one tree rather than handing work to another grilling skill.
>
> ## Keep The Session Active
>
> After deep-grill starts, treat each answer to its question round as a continuation of the same session. Reconstruct the current branch tree from the conversation and artifacts, apply the answer, and continue. The user does not need to invoke `deep-grill` or `loop` again.
>
> End the session when the user confirms the Product Brief or audit verdict, asks to stop, clearly changes tasks, or authorizes a separate next phase after deep-grill is complete.
>
> ## Work The Branches
>
> Map material branches in dependency order. The **frontier** is every branch whose prerequisites are settled.
>
> Investigate factual branches with the available environment, sources, tests, and bounded experiments. For each provisional answer, use the strongest objection and a concrete failure scenario to keep, revise, or reject it. Mark insufficient evidence and provide a validation path instead of inventing facts. An unresolved factual check blocks only dependent branches.
>
> Ask the user only about frontier decisions that the agent cannot own. Recompute the frontier after every answer or evidence change. Prioritize impact, uncertainty, and reversibility; stop at diminishing returns.
>
> ## Use Native Questions
>
> Before presenting the first user decision, determine from the active client's tool metadata whether its native question interface is callable now, unavailable in the current mode, or unsupported.
>
> - If callable, use one native question call for the round and include as many frontier decisions as the tool supports.
> - If unavailable in the current mode or unsupported, ask the same concise localized prose question immediately. Preserve the pending frontier and the recommended option, then continue from the ordinary reply.
> - If the user explicitly chooses prose, keep the same frontier and recommendation structure in concise numbered prose.
>
> Each native question and prose fallback asks one decision, offers two or three mutually exclusive options, puts and marks the recommended option first, explains its main tradeoff in one sentence, and preserves free-form input. Do not repeat a successful native question call in Markdown.
>
> ## Discovery Output
>
> When every material user-owned branch is settled, produce a concise Product Brief with the applicable fields:
>
> ```text
> Product / offer:
> Target user and context:
> Problem and desired outcome:
> Constraints and must-preserve behavior:
> Non-goals:
> Confirmed decisions:
> Evidence and assumptions:
> Success scenarios:
> Residual risks:
> ```
>
> Ask the user to confirm the brief through the native question interface when callable; otherwise use the same concise localized prose fallback under the same mode rules. The brief is ready for `deep-design` only after confirmation and when no root product decision remains open.
>
> ## Audit Output
>
> Report the target, verdict, recommended revisions, supporting evidence, strongest objections, failure scenarios, evidence limits, residual risks, unresolved items, and unexamined scope. Keep one or two bounded user choices inside the audit using the same native question and prose fallback rules. If a decision tree emerges, continue in discovery mode instead of recommending another grilling skill.
>
> Do not implement or otherwise act on a Product Brief or verdict until the user confirms it or separately authorizes the next phase.
>
> The upstream interactive-grilling contract incorporated into discovery mode is preserved in [references/grilling-upstream.md](references/grilling-upstream.md).
<!-- deep-grill-skill-body:end -->

## 更新

已安装副本是快照。更新全局安装：

```bash
npx skills@latest update deep-grill -g -y
```

## 归属与许可证

探索模式整合了 Matt Pocock 的 [`grilling`](https://github.com/mattpocock/skills/tree/8b36d4fb2635b3c21998dcd8144439c9e5ba7302/skills/productivity/grilling) 交互契约。未修改的上游源码与完整归属信息保存在 [`references/grilling-upstream.md`](./references/grilling-upstream.md)、[`NOTICE`](./NOTICE) 和 [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md) 中。

[MIT](./LICENSE)
