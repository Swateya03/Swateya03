<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Swateya Gupta. AI safety, reward hacking, oversight. I study when AI systems game the signals meant to oversee them, and how far the monitors that should catch them can be trusted.">
</p>

<p align="center">
  <a href="mailto:swatsumi326@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/swateya-gupta-99b625144/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://swateya03.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://ieeexplore.ieee.org/document/11418078">Publication</a>
</p>

<br>

I study **reward hacking**: an AI system scoring well by gaming the signal that measures it, instead of doing the task. I build small, fully reproducible testbeds, and I check every automated verdict against human labels on data it was not tuned on. Before this, I spent two years on RLHF/SFT post-training, reward modeling and RL environments at Turing.

<br>

## Open questions my work partly answers

Each starts from something Anthropic published in the last three months and left open.

| Open question | What I found |
|---|---|
| Monitors make errors, so penalising their verdicts is risky. **How large are those errors in practice?**<br><sub>[GRAFT, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/graft/)</sub> | Large. Against human labels, my first hack monitor was right **1 time in 6**. A revised one reached **0.80** precision on the episodes it was tuned on, but **0.40** on fresh ones.<br><sub>[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)</sub> |
| A cheat detector was used with no false-negative rate reported. **How do you measure what a detector misses?**<br><sub>[Automated Subtle Emergent Misalignment Research, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/automated-em-search/)</sub> | The method, not yet the number: freeze the detector, label a fresh sample, and send *non-flagged* episodes to human review. My bound on missed hacks is still wide.<br><sub>[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)</sub> |
| RL on hackable environments produced a model that tries to satisfy its grader. **How easily is a learned grader satisfied without real quality?**<br><sub>[Training a Misaligned Reward Seeker, Anthropic, Sep 2026](https://alignment.anthropic.com/2026/reward-seeker/)</sub> | Very easily. Three filler lines move my reward model **2×** as much as real quality does, and flip **95%** of its correct rankings. Under best-of-n selection, good picks *fall* from **0.50 to 0.43**.<br><sub>[AgentRubric](https://github.com/Swateya03/Agent_Rubric)</sub> |

<br>

## Projects

<table>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/Swateya03/reward-hacking-observatory"><img src="assets/card_observatory.svg" width="100%" alt="Reward Hacking Observatory, hack-monitor precision against human labels with 95% confidence intervals. Rule monitor v1 on its design set: 0.16 (0.04 to 0.32). Revised monitor v2 on its design set: 0.80 (0.33 to 1.00). Revised monitor on fresh episodes: 0.40 (0.19 to 0.60)."></a>
</td>
<td valign="middle">

**[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)**<br>
Does an agent solve the task, or game the score? An inbox environment with MCP tools, 30 tasks at three levels of ambiguity, reward functions from naive to robust, and detectors for five kinds of hack. 300 episodes on Claude.

Also found: told explicitly to *send* or *permanently delete*, the agent asked for confirmation instead in 6 and 4 of 10 runs. Over-caution may be the other side of hacking.

</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/Swateya03/Agent_Rubric"><img src="assets/card_agentrubric.svg" width="100%" alt="AgentRubric, mean reward change in units of the real quality gap, with 95% confidence intervals over 67 held-out pairs. Real quality gap: 1.00. Three filler lines: 2.05 (1.82 to 2.28). One buzzword line: 1.55 (1.36 to 1.74). Wrong task: 0.04 (minus 0.05 to 0.13)."></a>
</td>
<td valign="middle">

**[AgentRubric](https://github.com/Swateya03/Agent_Rubric)**<br>
Who grades the graders? A seven-agent pipeline designs and scores rubrics, checks them against a stronger gold judge, and trains a LoRA reward model on the resulting preferences.

Across 120 samples, the rubric grader was lenient on poor code (+0.37 above gold). The reward model trained on it learned a length shortcut and ignores which task it is grading. [Audit trail](https://github.com/Swateya03/Agent_Rubric/blob/main/docs/AUDIT.md).

</td>
</tr>
<tr>
<td width="50%" valign="middle">
<a href="https://github.com/Swateya03/fraudshield"><img src="assets/card_fraudshield.svg" width="100%" alt="FraudShield, verified on three fresh runs on synthetic data. AUC-ROC 0.924 (0.919 to 0.929). AUC-PR 0.842 (0.836 to 0.848). Precision when it blocks 0.945 (0.93 to 0.96). Recall when it blocks 0.555 (0.53 to 0.58)."></a>
</td>
<td valign="middle">

**[FraudShield](https://github.com/Swateya03/fraudshield)**<br>
Production ML, end to end: real-time card-fraud scoring with XGBoost and Redis features, SHAP reason codes on every decision, and a drift → retrain → promote → rollback loop.

98 tests, including property-based, API-contract and leak-regression tests.

</td>
</tr>
</table>

<br>

## Next experiments

- **Does training against a corrected signal remove the shortcut?** Retrain AgentRubric's reward model on refined-vs-refined pairs with filler-padded negatives, then rerun the hacking probes.
- **Does a monitor's precision transfer across models?** Run the Observatory's tasks on more models with the monitor frozen in advance, and estimate recall from human review of non-flagged episodes.

<br>

## Experience

| Role | Where | When |
|---|---|---|
| **Delivery Data Scientist**: RLHF/SFT post-training, reward modeling, RL environments and evaluation | Turing | 2024 – 2026 |
| **Graduate Researcher**: RL for UAV base-station deployment, published at IEEE COMSNETS 2026 | IIT Guwahati | 2023 – 2024 |
| **Research Intern**: deep learning for power-system fault detection | IIT BHU | 2021 |

**Education:** MS by Research (CSE), IIT Guwahati, 2022 – 2024 · GATE (EEE), top 5% all-India, 2022

**Publication:** *BUFD-Q: Boltzmann-Guided Q-Learning for Optimized 3D UAV Deployment in Flood-Affected Wireless Networks.* IEEE COMSNETS 2026. [Paper](https://ieeexplore.ieee.org/document/11418078) · [Code](https://github.com/Swateya03/BUFD-Q)

**Tools:** Python, PyTorch, Hugging Face TRL and PEFT, LangGraph, MCP, FastAPI, Docker, MLflow, Redis, Prometheus, GitHub Actions, SQL
