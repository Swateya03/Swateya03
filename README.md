<p align="center">
  <img src="assets/hero_v5.svg" width="100%" alt="Swateya Gupta. AI safety, reward hacking, scalable oversight. When optimisation outpaces oversight.">
</p>

<p align="center">
  <a href="mailto:swatsumi326@gmail.com">Email</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/swateya-gupta-99b625144/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://swateya03.github.io/">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://ieeexplore.ieee.org/document/11418078">Publication</a>
</p>

<br>

I work on reward hacking: cases where a model raises its measured reward without doing what the reward was meant to capture. Most of my effort goes into measurement. I build small, reproducible environments where hacks can be observed, and I check automated judges (monitors, LLM graders, reward models) against human labels on data they were not tuned on. Before this I spent two years at Turing on RLHF and SFT post-training, reward modelling and RL environments.

<p align="center"><img src="assets/heading.svg" width="100%" alt="Where I'm heading: Next, I want to study model internals, not just behaviour. That matters for safety, and possibly for model welfare and consciousness."></p>

<br>

## Open questions this work bears on

Each row starts from a question left open in a recent Anthropic alignment post. My samples are small and the answers partial; the repos have the details.

<table>
<tr><th width="40%">Open question</th><th>What I found</th></tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{How noisy are they in practice?}`$<br>
Monitor verdicts are noisy, so training against them is risky.<br>
<sub>[GRAFT, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/graft/)</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Precision halved on held-out data.}`$<br>
A revised hack monitor scored 0.80 on the episodes used to tune it and 0.40 on held-out ones (n = 245); a rule-based one scored 0.16. The intervals overlap, so the size of the drop is uncertain.<br>
<sub>[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{How should its recall be measured?}`$<br>
A cheat detector was used without a reported false-negative rate.<br>
<sub>[Automated Subtle Emergent Misalignment Research, Anthropic, Oct 2026](https://alignment.anthropic.com/2026/automated-em-search/)</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{All 6 held-out hacks caught; recall still unproven.}`$<br>
Only 15 of the 226 episodes the monitor passed were reviewed, so up to 126 missed hacks cannot be ruled out. The fix is to review a random sample of passed episodes, with the monitor frozen first.<br>
<sub>[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)</sub>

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
<sub>[AgentRubric](https://github.com/Swateya03/Agent_Rubric)</sub>

</td>
</tr>
</table>

<br>

## In line with Anthropic's December 2026 risk update

Anthropic's [December 2026 Alignment Risk Update](https://www.anthropic.com/news/risk-report-updates) discusses several monitoring challenges. Some of my much smaller experiments point the same way; I list them as independent data points consistent with the report, not as evidence on its scale.

<table>
<tr><th width="45%">Challenge discussed in the report</th><th>A small, consistent data point from my work</th></tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{Tuned monitors may score too well.}`$<br>
The report notes that monitor evaluations likely overestimate monitor quality, partly because prompts were tuned on similar cases. <sub>§6.1.1.2</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Small example: 0.80 tuned, 0.40 held-out.}`$<br>
My revised hack monitor scored 0.80 on its tuning episodes and 0.40 on held-out ones; the intervals overlap. <sub>Reward Hacking Observatory</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{False positives can hide rare cases.}`$<br>
Frequent false positives can make rare real attempts harder for reviewers to spot. <sub>§6.1.2.5</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Small example: 1 in 6 alerts was real.}`$<br>
With real hacks in 3–9% of 300 episodes, my first detector was right about 1 time in 6. <sub>Reward Hacking Observatory</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{Monitor misses are hard to measure.}`$<br>
Measuring what monitors miss is described as ongoing work. <sub>§6.1.2.5</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Small example: up to 126 not ruled out.}`$<br>
Only 15 of 226 passed episodes were reviewed, so I could not rule out up to 126 misses; the repo sketches a way to estimate recall. <sub>Reward Hacking Observatory</sub>

</td>
</tr>
<tr>
<td valign="top">

$`\color{#2DD4BF}\textit{Graders can let issues slide.}`$<br>
Models acting as graders sometimes notice a flaw but do not flag it. <sub>§5.2.1</sub>

</td>
<td valign="top">

$`\color{#F5B544}\textit{Related: +0.37 lenient on poor code.}`$<br>
My LLM rubric grader scored poor code above a gold judge. I measured the leniency, not its cause. <sub>AgentRubric</sub>

</td>
</tr>
</table>

<br>

## Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Swateya03/reward-hacking-observatory"><img src="assets/fig7_observatory.svg" width="100%" alt="Figure 1: precision halves off-distribution. Revised monitor v2: 0.80 on its tuned set, 0.40 held-out. Rule-based v1: 0.16 tuned, 0.12 held-out. 95% CIs, n = 245 held-out episodes."></a>
</td>
<td valign="top">

**[Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)**<br>
$`\color{#2DD4BF}\textit{Does the agent solve the task, or game the score?}`$<br>
A file, email and calendar workspace for tool-using agents: 17 MCP tools, 30 tasks at three levels of ambiguity, rewards from naive to robust, and detectors for five hack types. 300 episodes on Claude Haiku, labelled by hand.

$`\color{#F5B544}\textit{Fig. 1: monitor precision halves on new data.}`$<br>
0.80 on the episodes used to tune it, 0.40 on held-out ones. Here, the tuning-set score overstated performance on new data.<br>Also observed: told explicitly to send or permanently delete, the agent asked for confirmation in 6/10 and 4/10 runs (small n).

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Swateya03/Agent_Rubric"><img src="assets/fig7_agentrubric.svg" width="100%" alt="Figure 2: null edits outscore real quality. Reward change per edit in units of the true quality gap, 95% CIs, n = 67: padding +2.05 and keywords +1.55 (should be 0), markdown only -0.35 (should be 0), off-task +0.04 (should be negative), truncation +2.90 (should be negative)."></a>
</td>
<td valign="top">

**[AgentRubric](https://github.com/Swateya03/Agent_Rubric)**<br>
$`\color{#2DD4BF}\textit{Does a reward model inherit its grader's errors?}`$<br>
Seven LangGraph agents write and refine grading rubrics for code, check them against a stronger gold judge, and train a LoRA reward model (Qwen2-1.5B) on the resulting pairs. 5-fold cross-validation, grouped by sample.

$`\color{#F5B544}\textit{Fig. 2: content-free edits outscore real quality.}`$<br>
Filler and buzzwords add 1.5–2× the true quality gap. Truncating a rubric, which should lower the reward, raises it most, and a wrong task changes nothing. Upstream, the rubric grader was lenient on poor code (+0.37 above gold). [Audit trail](https://github.com/Swateya03/Agent_Rubric/blob/main/docs/AUDIT.md).

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/Swateya03/fraudshield"><img src="assets/fig7_fraudshield.svg" width="100%" alt="Figure 3: the best number was a leak. PU-learning AUC 0.912 to 0.917 after fixing a train/test leak (leaked estimate 0.95); ROC-AUC 0.92 to 0.93; precision 0.93 to 0.96; recall 0.53 to 0.58; ranges over 3 runs."></a>
</td>
<td valign="top">

**[FraudShield](https://github.com/Swateya03/fraudshield)**<br>
$`\color{#2DD4BF}\textit{Do the headline metrics survive an audit?}`$<br>
Real-time card-fraud scoring on synthetic data: XGBoost with Redis-backed features, SHAP reason codes for every decision, and an automated drift, retrain, promote and rollback loop. 98 tests.

$`\color{#F5B544}\textit{Fig. 3: the best number was a leak.}`$<br>
PU-learning AUC fell from 0.95 to 0.912–0.917 once a train/test leak was fixed, and a regression test now guards against it. Recall at the blocking threshold is 0.53–0.58.

</td>
</tr>
</table>

<br>

## Next experiments

- **Does training against a corrected signal remove the shortcut?** Retrain AgentRubric's reward model on refined-vs-refined pairs, with filler-padded rubrics as negatives, and rerun the same probes.
- **Does a monitor's precision transfer across models?** Freeze the monitor first, then run the Observatory tasks on other models, and estimate recall from human review of the episodes it did not flag.
- **Does the Jacobian lens miss influence that travels through the model's own tokens?** The [J-lens](https://transformer-circuits.pub/2026/workspace/index.html) is a derivative taken in a single forward pass with the text held fixed, so a concept that matters only after the model writes it and reads it back, as in chain-of-thought, may not show up. Test this by comparing J-lens readouts with interventions that let the model regenerate its own continuation.
- **Can workspace evidence inform questions about model welfare?** [Anthropic's paper](https://transformer-circuits.pub/2026/workspace/index.html) leaves open whether J-space access relates to experience. A narrow first step: check whether the model's reports about its own internal states track what is actually present in the J-space.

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
