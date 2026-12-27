# 🚗 MountainCar | Tabular Q-Learning

> **Can an underpowered car learn to reach the hilltop?** Sometimes the best way forward is to go backward first.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Gymnasium](https://img.shields.io/badge/Gymnasium-MountainCar--v0-2E8B57)
![Algorithm](https://img.shields.io/badge/Algorithm-Tabular%20Q--Learning-7C3AED)

A reinforcement learning homework project for **Artificial Intelligence · Fall 2026** at **K. N. Toosi University of Technology**. The goal is to implement tabular Q-learning from scratch and compare it with a uniformly random agent.

## 🏔️ The challenge

The car isn't powerful enough to drive straight up the right hill. It needs to move back and forth to build momentum before reaching the flag.

- **State:** position in $[-1.2, 0.6]$ and velocity in $[-0.07, 0.07]$.
- **Actions:** accelerate left, coast, or accelerate right.
- **Reward:** $-1$ per step, so reaching the goal sooner earns a higher return.
- **Goal:** reach position $x \ge 0.5$ within the 200-step episode limit.

## ⚙️ Quick start

```bash
git clone https://github.com/hawsn-nr/MountainCar.git
cd MountainCar
python -m venv .venv
source .venv/bin/activate
python -m pip install "gymnasium[classic-control]" numpy matplotlib imageio pillow jupyterlab
jupyter lab
```

Open the project notebook (`.ipynb`) in JupyterLab and run all cells in order. Use fixed random seeds for reproducibility. No GPU is required.

## 🧠 Training setup

Start with a zero-initialized **20 × 20 × 3 Q-table**: 20 equally spaced bins for each state dimension and one entry per action. Keep bin indices valid at the observation bounds.

| Setting | Default |
| :--- | ---: |
| Training episodes | 10,000 |
| Learning rate $\alpha$ | 0.1 |
| Discount factor $\gamma$ | 0.99 |
| Initial exploration $\epsilon$ | 1.0 |
| Exploration decay per episode | 0.9995 |
| Minimum exploration $\epsilon$ | 0.01 |

Use **ε-greedy** action selection and update the table directly, without prebuilt RL algorithms. End the episode on either `terminated` or `truncated`, but omit the next-state Q-value only on true termination. A time-limit truncation still uses the next-state value in the update.

## 📊 Experiments and evaluation

1. **Random baseline:** Run 100 episodes with uniformly random actions.
2. **Training:** Plot episode returns and their 100-episode moving average.
3. **Parameter sweeps:** Vary one setting at a time and retrain from scratch with the same episode budget. Compare learning rates `0.01, 0.1, 0.5`, discount factors `0.9, 0.95, 0.99`, and bin counts `10, 20, 40` per dimension. Use one moving-average comparison plot per sweep to discuss learning speed and final performance.
4. **Final comparison:** Run the best trained policy on 100 fresh episodes with no exploration and no Q-table updates. Use the same evaluation seeds for both agents and report **mean return**, **mean episode length**, and **success rate**.
5. **Visualizations:** Record a video or GIF of each agent and plot position and velocity over time for one successful episode.

## 📝 Notebook deliverable

Submit one reproducible notebook containing the implementation, metrics, plots, recordings, and discussion. Explain why moving backward helps, why exploration matters, what changes when $\gamma$ is near zero, whether finer bins always help, and why the step penalty rewards faster completion.

---

**Instructor:** Maryam Abdolali · [Gymnasium MountainCar documentation](https://gymnasium.farama.org/environments/classic_control/mountain_car/)
