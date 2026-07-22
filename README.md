<<<<<<< HEAD
# MLARM — Adaptive Reward Mixing in MARL for Traffic Signal Control

## Project Overview
This project implements a Meta-Learning Adaptive Reward Mixing (MLARM)
system for Multi-Agent Reinforcement Learning based traffic signal control.

## Key Contribution
An alpha-network that automatically discovers the optimal reward mixing
ratio between local and global rewards, eliminating manual hyperparameter
tuning.

## System Architecture
- 4 DQN agents (one per traffic light intersection)
- 1 Alpha-Network (meta-learner)
- SUMO traffic simulator
- 2x2 grid road network

## Reward Mixing Formula
R_mixed = alpha x R_local + (1-alpha) x R_global
where alpha is learned automatically by the alpha-network

## Results
| Method           | Avg Queue | Avg Wait | vs Baseline |
|------------------|-----------|----------|-------------|
| Baseline         | 13.24     | 201.5s   | reference   |
| DQN (alpha=0.5)  |  6.99     | 119.5s   | 47% better  |
| MLARM (dynamic)  |  7.34     |  86.9s   | 57% better  |

## Alpha Discovery
The alpha-network converged to alpha=0.122, empirically discovering
that 88% global reward coordination is optimal for this network.

## Technologies
- Python 3.10
- SUMO Traffic Simulator
- PyTorch
- TraCI
- NumPy, Matplotlib

## Project Structure
MLARM_Project/
- MLARM_Project.ipynb    Main notebook
- sumo_files/            SUMO network files
- results/               Generated plots

## How to Run
1. Install SUMO from https://sumo.dlr.de
2. Install dependencies: pip install torch traci numpy matplotlib
3. Open MLARM_Project.ipynb in VS Code
4. Run cells in order

## Reference Paper
Olusanya et al. (2025) — Multi-agent reinforcement learning framework
for autonomous traffic signal control in smart cities.
DOI: 10.3389/fmech.2025.1650918
=======
# MLARM-Traffic-Signal-Control
Adaptive Reward Mixing in MARL for Traffic Signal Control
>>>>>>> d73acea960325b0fb4d79ac7a67c2fe1d3b57ce2
