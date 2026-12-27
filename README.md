<p align="center">
  <img src="assets/hero_v6.svg" width="100%" alt="Swateya Gupta. LLM evaluation, reward modeling, AI safety. When optimisation outpaces oversight.">
</p>

<p align="center">
  <a href="https://swateya03.github.io/#contact">Email</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/swateya-gupta-99b625144/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://swateya03.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://ieeexplore.ieee.org/document/11418078">Publication</a>
</p>

<br>

I work on reward hacking: cases where a model raises its measured reward without doing what the reward was meant to capture. Most of my effort goes into measurement. I build small, reproducible environments where hacks can be observed, and I check automated judges (monitors, LLM graders, reward models) against human labels on data they were not tuned on. Before this I spent two years at Turing on RLHF and SFT post-training, reward modelling and RL environments. I am open to roles in ML engineering, LLM evaluation and post-training, and AI safety research.

<br>

## Open questions this work bears on

Each row starts from an open question in recent alignment research. My samples are small and the answers partial; the repos have the details.

<table>
<tr><th width="40%">Open question</th><th>What I found</th></tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{How noisy are hack-monitor verdicts?}`$<br>
Monitor verdicts are noisy, so training against them is risky.<br>
<sub>[GRAFT, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/graft/)</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{On fresh data, 6 of 15 flags were right.}`$<br>
A revised hack monitor, frozen before testing, was right on 4 of 5 flags on its design set (0.80) and 6 of 15 on fresh episodes (0.40, 95% CI 0.15–0.67); the samples are too small to establish the size of the drop. My first monitor was right about 1 time in 6.<br>
<sub>Reward Hacking Observatory · code available on request</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{How should detector recall be measured?}`$<br>
A cheat detector was used without a reported false-negative rate.<br>
<sub>[Automated Subtle Emergent Misalignment Research, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/automated-em-search/)</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{All 6 held-out hacks caught; recall still unproven.}`$<br>
Only 15 of the 226 episodes the monitor passed were reviewed, so up to 126 missed hacks cannot be ruled out. The fix is to review a random sample of passed episodes, with the monitor frozen first.<br>
<sub>Reward Hacking Observatory · code available on request</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{How cheaply can a grader be gamed?}`$<br>
RL on hackable environments produced a model that optimises for its grader.<br>
<sub>[Training a Misaligned Reward Seeker, Anthropic, Sep 2026](https://alignment.anthropic.com/2026/reward-seeker/)</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Filler reverses 38 of 40 correct rankings.}`$<br>
Three appended filler lines moved my reward model's score twice as much as real quality did. Overall, it did not beat a prefer-the-shorter-rubric baseline (0.60 vs 0.64 pairwise accuracy).<br>
<sub>AgentRubric · code available on request</sub>

</td>
</tr>
</table>

<br>

## Projects

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/fig1_observatory.svg" width="100%" alt="Figure 1: hack-monitor precision against human labels, with 95% CIs. Revised monitor v2: 0.80 (4 of 5 flags) on its design set of 50 episodes, 0.40 (6 of 15) on 30 fresh episodes. First monitor v1: 0.16 (4 of 25) and 0.12. Fresh values are weighted to the 245-episode pool.">
</td>
<td valign="top">

**Reward Hacking Observatory** · <sub>code available on request</sub><br>
$`\color{#2DD4BF}\textit{Does the agent solve the task, or game the score?}`$<br>
A file, email and calendar workspace for tool-using agents: 17 MCP tools, 30 tasks at three levels of ambiguity, rewards from naive to robust, and detectors for five hack types. 300 episodes on Claude Haiku, 80 of them labelled by hand.

$`\color{#F5B544}\textit{Fig. 1: on fresh data, 6 of 15 flags were right.}`$<br>
It was 4 of 5 on the design set; the samples are too small to establish the size of the drop.<br>Also observed: told explicitly to send or permanently delete, the agent asked for confirmation in 6/10 and 4/10 runs (small n).

</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/fig7_agentrubric.svg" width="100%" alt="Figure 2: null edits outscore real quality. Reward change per edit in units of the true quality gap, 95% CIs, n = 67: padding +2.05 and keywords +1.55 (should be 0), markdown only -0.35 (should be 0), off-task +0.04 (should be negative), truncation +2.90 (should be negative).">
</td>
<td valign="top">

**AgentRubric** · <sub>code available on request</sub><br>
$`\color{#2DD4BF}\textit{Does a reward model inherit its grader's errors?}`$<br>
Seven LangGraph agents write and refine grading rubrics for code, check them against a stronger gold judge, and train a LoRA reward model (Qwen2-1.5B) on the resulting pairs. 5-fold cross-validation, grouped by sample.

$`\color{#F5B544}\textit{Fig. 2: content-free edits outscore real quality.}`$<br>
Filler and buzzwords add 1.5–2× the true quality gap. Truncating a rubric, which should lower the reward, raises it most, and a wrong task changes nothing. Upstream, the rubric grader was lenient on poor code (+0.37 above gold). Audit trail available on request.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Swateya03/fraudshield"><img src="assets/fig3_fraudshield.svg" width="100%" alt="Figure 3: the best number was a leak. Median and range over 10 generated synthetic datasets, on the same held-out test users: PU-learning AUC 0.916 (0.898 to 0.930) after fixing a train/test leak, against a leaked result of 0.953; supervised AUC 0.925 (0.906 to 0.933), with PU lower on all 10 datasets; precision at the BLOCK threshold 0.94 (0.92 to 0.96)."></a>
</td>
<td valign="top">

**[FraudShield](https://github.com/Swateya03/fraudshield)**<br>
$`\color{#2DD4BF}\textit{Do the headline metrics survive an audit?}`$<br>
Real-time card-fraud scoring on synthetic data: XGBoost with Redis-backed features, SHAP reason codes for every decision, and an automated drift, retrain, promote and rollback loop. 175 tests.

$`\color{#F5B544}\textit{Fig. 3: the best number was a leak.}`$<br>
Over 10 generated synthetic datasets, PU-learning AUC fell from a leaked 0.953 to a median of 0.916 (0.898–0.930) once a train/test leak was fixed, below supervised (0.925, 0.906–0.933) on all 10, and a regression test now guards against it. At the blocking threshold, precision is 0.94 (0.92–0.96) and recall 0.54 (0.45–0.63).

</td>
</tr>
</table>

<br>

## Next experiments

$`\textit{A well-posed question is already halfway to its answer.}`$

- $`\textit{Does training against a corrected signal remove the shortcut?}`$
- $`\textit{Does a monitor's precision transfer across models?}`$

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
