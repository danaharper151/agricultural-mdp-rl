# Agricultural Resource Management using Markov Decision Processes

A comprehensive implementation and comparative analysis of MDP solution algorithms (Value Iteration, Policy Iteration, Q-Learning) applied to agricultural resource management optimization.


---

##  Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Technologies](#technologies)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Future Work](#future-work)
- [References](#references)
- [License](#license)
- [Contact](#contact)

---

##  Overview

This project addresses the challenge of agricultural resource management through a Markov Decision Process (MDP) framework. Farmers must make sequential decisions about irrigation, fertilization, and harvesting under uncertainty (weather variability) while balancing multiple objectives: maximizing crop yield, minimizing resource costs, and maintaining long-term soil sustainability.

### Problem Formulation

**State Space (108 states = 3 × 4 × 3 × 3):**
- Soil Moisture: {dry, moderate, wet}
- Crop Stage: {seedling, vegetative, flowering, mature}
- Nutrients: {depleted, adequate, rich}
- Water Reserves: {low, medium, high}

**Action Space:**
- Irrigate (raise soil moisture, uses water reserves)
- Fertilize (raise nutrients)
- Harvest (collect a mature crop; ends the episode)
- Conserve (do nothing; moisture falls, rain may refill reserves)

**Reward Function:**
```
R(s, a) = R_yield(s) - R_cost(a) + R_sustainability(s)
```
Multi-objective design balancing yield, cost efficiency, and environmental sustainability.

---

##  Features

### Algorithms Implemented

1. **Value Iteration** (Dynamic Programming)
   - Iterative Bellman optimality updates
   - Guaranteed convergence to optimal policy
   - Full model knowledge required

2. **Policy Iteration** (Dynamic Programming)
   - Alternating policy evaluation and improvement
   - Often faster convergence than Value Iteration
   - Provably optimal solutions

3. **Q-Learning** (Model-Free Reinforcement Learning)
   - Learns from experience without transition model
   - Off-policy temporal difference learning
   - Systematic hyperparameter optimization

### Comprehensive Experimentation

- **Discount Factor Analysis:** Tested γ ∈ {0.5, 0.7, 0.9, 0.95, 0.99}
- **Learning Rate Optimization:** Tested α ∈ {0.01, 0.05, 0.1, 0.3, 0.5}
- **Exploration Strategy Comparison:** Fixed ε vs. Linear Decay vs. Exponential Decay
- **Reward Sensitivity Analysis:** Varying harvest reward magnitudes
- **Statistical Validation:** Confidence intervals, t-tests, effect size analysis

### Visualizations

- 6-panel comprehensive parameter tuning dashboard
- 4-panel statistical validation plots
- Learning curves and convergence analysis
- Policy heatmaps and state-value visualizations

---

##  Key Findings

> **Revised December 2026.** The first version of the experiments trained each Q-learning setting once, ranked settings by the reward earned while still exploring, and built some confidence intervals from randomly generated numbers. The notebook now trains every setting with 20 seeds, scores the policy each run learned, and computes all intervals and tests from measured results. The findings below are the corrected ones. `docs/final_report.pdf` was written before this revision and still reports the original numbers.

### Exploration strategy has the largest effect

Greedy policy reward after 5,000 training episodes, mean of 20 seeds (optimal policy ≈ 145.1):

| Strategy | Mean reward | 95% CI | Runs within 1% of optimal |
|---|---|---|---|
| Fixed ε = 0.01 | 112.6 | 112.0 – 113.3 | 0 of 20 |
| Fixed ε = 0.1 (baseline) | 140.0 | 138.0 – 142.1 | 4 of 20 |
| Fixed ε = 0.3 | 144.0 | 142.9 – 145.0 | 16 of 20 |
| **Linear decay** (1.0 → 0.01 over 2,000 episodes) | **144.7** | **144.2 – 145.1** | **19 of 20** |
| Exponential decay (×0.995 per episode) | 139.1 | 136.5 – 141.8 | 6 of 20 |

- **Linear decay beat the fixed ε = 0.1 baseline** by 4.6 reward (bootstrap 95% CI 2.8 to 6.6; Cohen's d = 1.48; Holm-corrected p < 0.001).
- **Exponential decay was not significantly different from the baseline** (−0.9, CI −4.0 to +2.1; p = 0.56). At 0.995 per episode it reaches its ε = 0.01 floor by episode 919 and stops exploring. A slower decay rate was not tested.
- **Fixed ε = 0.3 learns a near-optimal policy** even though its training reward is low, because 30% of its training actions are random.
- **Fixed ε = 0.01 settles on a worse routine** in every run.

### Other findings

1. **Discount factor:** every γ from 0.5 to 0.99 earned the same reward (about 145, within the confidence intervals), because the best route to harvest takes only 4-5 steps. γ changed the cost of planning: Value Iteration took 17 sweeps at γ = 0.5 and 205 at γ = 0.95, and hit its 1,000-sweep cap at γ = 0.99.
2. **Learning rate** (at ε = 0.1): α = 0.3 and 0.5 came within about 1 reward of optimal; α = 0.1 averaged 140.0 and α = 0.01 averaged 112.3.
3. **Harvest value:** raising the harvest reward from 50 to 200 raises total reward by exactly that amount and leaves the optimal routine unchanged.
4. **Planning vs learning:** Value and Policy Iteration find the same optimal policy (Policy Iteration in 7 iterations). Q-learning at the Part 5 settings reaches about 96.5% of optimal reward, and with linear ε-decay about 99.7%.

---

##  Installation

### Prerequisites

- Python 3.7+
- Jupyter Notebook or Google Colab

### Setup

1. **Clone the repository:**
```bash
git clone https://github.com/YOUR_USERNAME/agricultural-mdp-rl.git
cd agricultural-mdp-rl
```

2. **Install dependencies:**
```bash
pip install -r requirements.txt
```

### Dependencies

```
numpy>=1.21.0
matplotlib>=3.4.0
scipy>=1.7.0
pandas>=1.3.0
jupyter>=1.0.0
```

---

##  Usage

### Option 1: Google Colab (Recommended)

1. Upload `Agricultural_MDP_Complete.ipynb` to Google Colab
2. Click "Runtime" → "Run all"
3. Results generate automatically (dashboard, statistics, visualizations)

### Option 2: Local Jupyter Notebook

1. Open Jupyter Notebook:
```bash
jupyter notebook
```

2. Navigate to `Agricultural_MDP_Complete.ipynb`
3. Run all cells sequentially

### Running Specific Experiments

The notebook is organized into parts:

- **Parts 1-4:** Environment setup and baseline algorithms (VI, PI, Q-Learning)
- **Parts 5-7:** Algorithm comparison and visualization
- **Parts 8.1-8.4:** Parameter tuning experiments (γ, α, ε, reward)
- **Part 8.5:** Comprehensive dashboard
- **Part 8.6:** Statistical analysis
- **Part 9:** Conclusions and insights

**To run specific experiments:** Execute cells in the corresponding section.

**To regenerate dashboard:** Run Part 8.5 after experiments complete.

---

##  Results

### Performance Comparison

| Method | Mean reward per episode | Convergence | Notes |
|-----------|-------------|-------------|-------|
| Value Iteration | 145.1 (optimal) | 205 sweeps (γ = 0.95) | Needs the transition model |
| Policy Iteration | 145.1 (optimal) | 7 iterations | Same policy as Value Iteration |
| Q-learning, fixed ε = 0.1 | 140.0 (95% CI 138.0 – 142.1) | 5,000 episodes | Mean of 20 seeds |
| **Q-learning, linear ε-decay** | **144.7 (144.2 – 145.1)** | **5,000 episodes** | **Mean of 20 seeds** |

### Exploration Strategy Results

![Comprehensive Dashboard](results/dashboard.png)
*Six panels, all from measured results: discount factor, learning rate, exploration strategy (learned policy vs training reward), harvest value, measured run time, and learning curves.*

### Statistical Analysis

![Statistical Analysis](results/stats.png)
*Left: each dot is one training run's greedy-policy reward, with the mean and 95% CI. Right: planned comparisons with bootstrap 95% CIs (green = significant after Holm correction).*

### Key Metrics

- **Best settings found** (each tested one at a time): linear ε-decay, α = 0.3–0.5; γ made no measurable difference to reward
- **Improvement over the fixed ε = 0.1 baseline:** +4.6 reward (about 3.3%), statistically significant
- **Model-free effectiveness:** Q-learning with linear decay reaches about 99.7% of the optimal reward

---

##  Technologies

**Core Libraries:**
- **NumPy:** Numerical computations, array operations, probability distributions
- **Matplotlib:** Visualization of learning curves, policy heatmaps, dashboards
- **SciPy:** Statistical hypothesis testing (t-tests, confidence intervals)
- **Pandas:** Data organization and results tabulation

**Development Environment:**
- **Google Colab / Jupyter Notebook:** Interactive development and experimentation
- **Python 3.x:** Primary implementation language

**Version Control:**
- **Git & GitHub:** Code versioning and collaboration

---

##  Project Structure

```
agricultural-mdp-rl/
│
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── LICENSE                             # MIT License
│
├── Agricultural_MDP_Complete.ipynb     # Complete implementation notebook
│
├── results/                            # Experimental results and visualizations
│   ├── dashboard.png     # 6-panel parameter tuning dashboard
│   ├── stats.png         # Statistical analysis plots
│   ├── mdp.png           # Decision-cycle diagram
│   └── summary.png
│
└── docs/                               # Additional documentation
    └── final_report.pdf                # Project report (written before the December 2026 revision)
```

---

##  Methodology

### MDP Formulation

1. **State Space Design:** Discretization of continuous agricultural variables into 108 states
2. **Reward Engineering:** Multi-objective function balancing yield, cost, and sustainability
3. **Transition Dynamics:** Stochastic state evolution modeling irrigation effects and weather uncertainty

### Solution Approaches

**Planning (Model-Based):**
- Value Iteration: Bellman optimality equation solved iteratively
- Policy Iteration: Alternating evaluation and improvement

**Learning (Model-Free):**
- Q-Learning: Temporal difference updates with ε-greedy exploration
- Systematic experiments across 19 configurations, 20 seeds per Q-learning setting

### Evaluation Framework

**Experimental design:**
- 20 random seeds (one full training run each) for every Q-learning setting
- 5,000 training episodes per run
- Each run is scored by its greedy policy (no exploration) over 200 evaluation episodes; reward during training is reported separately
- The Value Iteration policy, scored the same way, is the optimal reference
- Settings changed one at a time from the Part 5 baseline (α = 0.1, γ = 0.95, ε = 0.1)

**Statistics:**
- 95% t-based confidence intervals over seeds (or over evaluation episodes for a single fixed policy)
- Two-sided Welch t-tests for five planned exploration comparisons, Holm-corrected
- Bootstrap 95% confidence intervals for differences in means
- Cohen's d effect sizes

---

##  Experimental Results Summary

### Discount Factor (γ) Experiments
Value Iteration policy for each γ, scored over 200 episodes:

| γ | Mean reward | 95% CI | VI sweeps |
|---|-------------|--------|-----------|
| 0.5 | 144.7 | 144.1 – 145.4 | 17 |
| 0.7 | 145.0 | 144.8 – 145.2 | 31 |
| 0.9 | 145.0 | 144.8 – 145.2 | 100 |
| 0.95 | 145.0 | 144.8 – 145.2 | 205 |
| 0.99 | 145.0 | 144.8 – 145.2 | 1,000 (cap; not converged) |

**Conclusion:** no measurable effect on reward; higher γ costs more planning sweeps.

### Learning Rate (α) Experiments
Q-learning at ε = 0.1, γ = 0.95, 20 seeds per α:

| α | Greedy policy reward | 95% CI | Training reward (last 100 episodes) |
|---|--------------|--------|-----|
| 0.01 | 112.3 | 112.0 – 112.6 | 108.0 |
| 0.05 | 130.9 | 129.6 – 132.2 | 121.9 |
| 0.1 | 140.0 | 138.0 – 142.1 | 130.7 |
| 0.3 | 144.3 | 143.9 – 144.8 | 134.9 |
| **0.5** | **144.8** | **144.6 – 145.0** | 134.8 |

**Conclusion:** larger learning rates reached near-optimal policies within 5,000 episodes in this small environment.

### Exploration Strategy Experiments
See the table under [Key Findings](#key-findings). Planned comparisons (two-sided Welch t-tests, Holm-corrected):

| Comparison | Difference | Bootstrap 95% CI | Cohen's d | Holm p |
|---|---|---|---|---|
| Fixed 0.01 vs Fixed 0.1 | −27.4 | −29.2 to −25.4 | −8.58 | < 0.001 |
| Fixed 0.3 vs Fixed 0.1 | +3.9 | +2.0 to +6.1 | +1.14 | 0.002 |
| Linear decay vs Fixed 0.1 | +4.6 | +2.8 to +6.6 | +1.48 | < 0.001 |
| Exponential decay vs Fixed 0.1 | −0.9 | −4.0 to +2.1 | −0.19 | 0.56 |
| Linear decay vs Exponential decay | +5.5 | +3.2 to +8.0 | +1.37 | < 0.001 |

---

##  Future Work

### Realistic Environmental Modeling
- **Continuous State Spaces:** Function approximation (deep Q-networks) for high-dimensional states
- **Partial Observability:** POMDP formulation accounting for sensor noise and imperfect information
- **Seasonal Dynamics:** Incorporating temperature, rainfall patterns, and daylight variation
- **Real Data Integration:** Training on historical agricultural datasets

### Advanced RL Techniques
- **Deep Reinforcement Learning:** DQN, A3C for complex state spaces
- **Actor-Critic Methods:** Policy gradients for continuous action spaces
- **Model-Based RL:** Learning transition models for improved sample efficiency
- **Hierarchical RL:** Multi-timescale decision-making (strategic vs. tactical)

### Multi-Agent Systems
- **Cooperative Agents:** Water resource sharing among multiple farmers
- **Competitive Dynamics:** Market-driven decision-making
- **Multi-Crop Optimization:** Rotation planning and companion planting

### Deployment Considerations
- **Safe Exploration:** Constrained RL to avoid catastrophic actions
- **Explainability:** Generating human-interpretable policies
- **Real-Time Adaptation:** Online learning for changing environmental conditions
- **Field Validation:** Testing learned policies in actual agricultural settings

---

##  References

1. Sutton, R. S., & Barto, A. G. (2018). *Reinforcement Learning: An Introduction* (2nd ed.). MIT Press.

2. Bellman, R. (1957). *Dynamic Programming*. Princeton University Press.

3. Watkins, C. J., & Dayan, P. (1992). Q-learning. *Machine Learning, 8*(3-4), 279-292.

4. Cohen, J. (1988). *Statistical Power Analysis for the Behavioral Sciences* (2nd ed.). Routledge.

---

##  License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**MIT License Summary:**
-  Commercial use
-  Modification
-  Distribution
-  Private use

---

##  Contact

**Dana Harper**
- **GitHub:** danaharper151(https://github.com/danaharper151)

---

##  Acknowledgments

- **Professor Reza Abdolee:** For guidance and support throughout the project
- **Anthropic Claude Sonnet 4.5:** For build assistance, and debugging
- **Open Source Community:** NumPy, Matplotlib, SciPy, and Jupyter teams for excellent tools

---

##  Project Statistics

- **Experimental configurations:** 19 (5 discount factors, 5 learning rates, 5 exploration strategies, 4 harvest values)
- **Q-learning training runs in Part 8:** 200 (20 seeds × 10 settings; fixed ε = 0.1 at α = 0.1 appears in both experiments), about 1,000,000 training episodes
- **Statistical tests:** 5 planned comparisons, Holm-corrected
- **Development Time:** 50+ hours

---

##  Project Highlights

- **Best exploration strategy:** linear ε-decay, 19 of 20 runs within 1% of the optimal reward
- **Honest comparison:** learned policies scored over 20 seeds, with confidence intervals and corrected significance tests
- **Planning vs learning:** model-free Q-learning reaches about 99.7% of the optimal reward without the transition model

---

##  Academic Context

This project demonstrates:
-  **MDP Formulation:** Complete problem definition with states, actions, transitions, rewards
-  **Dynamic Programming:** Value Iteration and Policy Iteration implementation
-  **Reinforcement Learning:** Q-learning with systematic hyperparameter optimization
-  **Statistical Validation:** Rigorous hypothesis testing and confidence interval analysis
-  **Scientific Communication:** Comprehensive documentation, visualization, and reporting

---

##  Citation

If you use this work, please cite:

```bibtex
@misc{agricultural_mdp_2024,
  author = {Dana Harper},
  title = {Agricultural Resource Management using Markov Decision Processes},
  year = {2024},
  publisher = {GitHub},
  journal = {GitHub Repository},
  howpublished = {\url{https://github.com/danaharper151/agricultural-mdp-rl}}
}
```

---

*Last Updated: May 2026*
*Version: 1.0*

---
