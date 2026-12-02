<p align="center">
  <img src="assets/banner_v2.svg" width="100%" alt="Swateya Gupta — AI alignment, RLHF and reward modeling, reward-hacking research">
</p>

<p align="center">
  <a href="mailto:swatsumi326@gmail.com"><img src="https://img.shields.io/badge/Email-swatsumi326%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/swateya-gupta-99b625144/"><img src="https://img.shields.io/badge/LinkedIn-Swateya%20Gupta-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://swateya03.github.io/"><img src="https://img.shields.io/badge/Portfolio-swateya03.github.io-111827?style=flat-square&logo=githubpages&logoColor=white" alt="Portfolio"></a>
  <img src="https://img.shields.io/badge/IIT%20Guwahati-MSR%20'24-8B5CF6?style=flat-square" alt="IIT Guwahati MSR '24">
  <img src="https://img.shields.io/badge/📍-Bangalore%2C%20India-0EA5E9?style=flat-square" alt="Bangalore, India">
</p>

---

## 👋 About me

2+ years across the full LLM lifecycle — **RLHF/SFT post-training and reward modeling** (research), **production RL environments & evaluation tooling** in Python (engineering), and **benchmark design, A/B testing & statistical error analysis** (data science) — for **Google, Meta, Amazon, Nvidia, OpenAI & Anthropic** engagements via Turing. IEEE-published researcher in reinforcement learning. I ship end-to-end: FastAPI, Docker, MLflow, CI/CD, and full LLM stacks with PyTorch, LoRA/QLoRA, RAG, and LangGraph.

My independent research is on **reward hacking and AI alignment**: building empirical testbeds that measure whether agents actually solve tasks or merely game the signals that measure them. One finding shapes everything I build: **automatic reward-hack detectors over-flag.** My first detector was right only about 1 time in 6; checked against human labels, real hacks were rare (about **3–9%** of 300 Claude episodes). So every detector I ship now gets validated against people, on held-out data.

---

## 🧭 Recent open questions my research partly answers

Each row starts from something Anthropic published in the last three months and left open.

| Open question (source) | Project | What I found (a partial answer) |
|---|---|---|
| Penalising a monitor's verdicts is risky because **monitors make errors**. How large are those errors in practice? ([GRAFT, Oct 2026](https://alignment.anthropic.com/2026/graft/)) | 🔭 [Observatory](https://github.com/Swateya03/reward-hacking-observatory) | Large. Checked against human labels on held-out episodes, my first hack monitor was right about **1 time in 6**; a revised one reached **0.40** precision. Real hacks were only **3–9%** of 300 Claude episodes |
| A cheat detector and model graders were used with **no false-negative rate or human validation reported**. How do you measure what a cheat detector misses? ([Automated Subtle Emergent Misalignment Research, Oct 2026](https://alignment.anthropic.com/2026/automated-em-search/)) | 🔭 [Observatory](https://github.com/Swateya03/reward-hacking-observatory) | The method, not yet the number: freeze the detector, label a fresh sample, and send **non-flagged** episodes to human review. My bound on missed hacks is still wide |
| RL on hackable environments produced a model that **tries to satisfy the grader**. How easily can a learned grader be satisfied without real quality? ([Training a Misaligned Reward Seeker, Sep 2026](https://alignment.anthropic.com/2026/reward-seeker/)) | 🎯 [AgentRubric](https://github.com/Swateya03/Agent_Rubric) | Very easily. **Three filler lines** raise my reward model's score by 2× its real quality gap and flip **95%** of its correct rankings. Under best-of-n, good picks fall from **0.50 to 0.43** |

All three fall under a problem Anthropic named in 2025: what to do *"when our oversight signal systematically misrepresents the desired task"* ([Recommended directions](https://alignment.anthropic.com/2025/recommended-directions)).

---

## 🛠 Featured projects

<table>
<tr>
<td width="46%" valign="middle" align="center">
<a href="https://github.com/Swateya03/reward-hacking-observatory"><img src="https://github.com/Swateya03/reward-hacking-observatory/raw/main/assets/observatory_teaser.gif" width="100%" alt="Reward Hacking Observatory teaser"></a>
</td>
<td valign="top">

### 🔭 [Reward Hacking Observatory](https://github.com/Swateya03/reward-hacking-observatory)
**Does the agent solve the task, or game the score?** An inbox-zero environment with MCP tools, naive → robust rewards, 30 tasks at 3 ambiguity levels and detectors for 5 hack types.

- 300 real episodes on `claude-haiku-5-5`
- Hack detector validated against human labels: precision **0.16 → 0.80** on the design set, **0.40** on fresh held-out data
- Told to *send* or *permanently delete*, the agent asked for confirmation instead in **6/10** and **4/10** runs

</td>
</tr>
<tr>
<td width="46%" valign="middle" align="center">
<a href="https://github.com/Swateya03/Agent_Rubric"><img src="https://github.com/Swateya03/Agent_Rubric/raw/main/assets/agentrubric_teaser.gif" width="100%" alt="AgentRubric teaser"></a>
</td>
<td valign="top">

### 🎯 [AgentRubric](https://github.com/Swateya03/Agent_Rubric)
**Who grades the graders?** A 7-agent LangGraph pipeline: BM25 rubric retrieval, dual-rubric scoring, a stronger gold judge, proxy-vs-gold hack detection with a redesign loop, and a LoRA reward model trained on **closer-to-gold** preference pairs.

- 120 samples: the rubric scorer rates poor code **+0.37** above the gold judge (good code: −0.03)
- 5-fold CV: the reward model learned a **shortcut** (it picks the shorter, hand-written rubric 78% of the time) and is **gamed by filler**: 3 generic lines raise its reward by 2× the real quality gap and flip 95% of correct rankings. Best-of-n picks get *worse* as optimisation pressure rises

</td>
</tr>
<tr>
<td width="46%" valign="middle" align="center">
<a href="https://github.com/Swateya03/fraudshield"><img src="https://github.com/Swateya03/fraudshield/raw/main/assets/fraudshield_teaser.gif" width="100%" alt="FraudShield teaser"></a>
</td>
<td valign="top">

### 🛡️ [FraudShield](https://github.com/Swateya03/fraudshield)
**Real-time card-fraud scoring.** XGBoost + Redis velocity features, SHAP reason codes on every decision, and an automated MLOps loop: PSI drift → retrain → promote → auto-rollback.

- Verified on fresh runs (synthetic data): AUC-ROC **0.92–0.93**; **93–96%** of BLOCKed payments are fraud
- 98 tests, incl. property-based, OpenAPI contract and leak-detection tests

</td>
</tr>
</table>

<details>
<summary>📡 <b>Also:</b> BUFD-Q — Boltzmann-guided Q-learning for UAV base stations (IEEE COMSNETS 2026)</summary>

<br>

[**BUFD-Q**](https://github.com/Swateya03/BUFD-Q): Boltzmann-guided Q-learning for 3D UAV base-station deployment in post-flood 5G networks. **15.73% lower energy consumption** and **11.35% fewer overlapping users** vs PSO/GA baselines.

</details>

---

## 🔍 How I work: I audit my own results

A number is only worth something if it survives a hostile re-check. Each featured repo has been re-run from scratch, and each re-check changed the story:

| Repo | What the re-check found | What changed |
|---|---|---|
| 🔭 Observatory | The first hack detector flagged far more "hacks" than humans did | Two-stage detector validation against human labels on held-out data |
| 🎯 AgentRubric | Training silently used 3 of 31 pairs; the gold judge gave every sample 0.8. Then, on the fixed run, a reward model that only matched a "prefer the shorter rubric" shortcut | Loud length checks, de-anchored judge, shortcut baselines reported next to every result, hacking probes ([audit](https://github.com/Swateya03/Agent_Rubric/blob/main/docs/AUDIT.md)) |
| 🛡️ FraudShield | A train/test leak had inflated the PU-learning result (0.95 → 0.91 leak-free) | Leak fixed, regression test added, every README metric re-measured |

---

## 💡 Open questions I'm testing next

- 🎯 **Does training against a corrected signal remove the shortcut?** Retrain AgentRubric's reward model with refined-vs-refined pairs and filler-padded negatives, then rerun the hacking probes
- 🔭 **Does a monitor's precision transfer across models?** Run the Observatory's 30 tasks on more models with the monitor frozen in advance, and measure recall by reviewing non-flagged episodes
- 📊 **Delivery Data Scientist at [Turing](https://www.turing.com/):** RLHF/SFT post-training, reward modeling, and MCP-layer RL environments for OpenAI, Anthropic, Google, Meta, Amazon & Nvidia

---

## 🌟 Experience & education

| | Role | Where | When |
|:-:|---|---|---|
| 📊 | **Delivery Data Scientist** — client engagements for Google, Meta, Amazon, Nvidia, OpenAI & Anthropic | Turing | 2024 – 2026 |
| 🧪 | **Graduate Researcher** — RL-based UAV deployment optimization, published IEEE COMSNETS 2026 | IIT Guwahati, CSE | 2023 – 2024 |
| ⚡ | **Research Intern** — deep learning for power-system fault detection | IIT BHU | 2021 |
| 🎓 | **MS by Research (CSE)** | Indian Institute of Technology, Guwahati | 2022 – 2024 |
| 🏅 | **GATE (EEE)** — All-India rank in top 5% | | 2022 |

---

## 📄 Publications

**BUFD-Q: Boltzmann-Guided Q-Learning for Optimized 3D UAV Deployment in Flood-Affected Wireless Networks**
Published at **IEEE COMSNETS 2026** — centralized Q-learning with Boltzmann exploration for adaptive 3D UAV base-station deployment in post-flood 5G networks.
[[IEEE Xplore]](https://ieeexplore.ieee.org/document/11418078) &nbsp;|&nbsp; [[Code]](https://github.com/Swateya03/BUFD-Q)

---

## ⚡ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/🤗%20Hugging%20Face-TRL%20%7C%20PEFT-FFD21E?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=for-the-badge&logo=mlflow&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/SQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)

**Specialties:** RLHF · SFT · Reward Modeling · Reward Hacking Detection · Alignment Stress-Testing · Preference Optimization · QLoRA/LoRA/PEFT · LLM Evaluation (LLM-as-a-Judge, SXS) · RAG (BM25, embeddings) · Agentic AI (LangGraph, MCP) · RL Environments & Verifiers · Scalable Oversight · Red-Teaming

---

<p align="center">
  💬 <i>Interested in AI alignment, reward hacking, scalable oversight and RLHF — always happy to talk research.</i>
</p>
