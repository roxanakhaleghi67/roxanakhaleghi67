# Research Statement — Roxana Khaleghi

## Area

Safe reinforcement learning · exact and differentiable optimization in the loop · digital twins for
shared mobility and fleet systems.

## Motivation

Shared-mobility operators must allocate and rebalance a fleet across a city under demand
uncertainty, capacity limits and fairness constraints. Two toolboxes each solve half of the problem:

- **Reinforcement learning** adapts to uncertainty but is brittle — an unconstrained policy can
  violate hard constraints.
- **Mathematical optimization** respects the constraints but is too slow to re-solve at every step.

The question I want to work on is how to **couple them**: let a learning policy propose actions, and
let a fast exact or differentiable optimizer project them onto the feasible set, so that hard
constraints hold by construction while the policy keeps adapting.

## Research questions

1. Does an uncertainty-aware environment (digital twin) improve policy robustness over a
   deterministic one?
2. Does optimization-in-the-loop beat pure RL and pure MILP on feasibility and cost?
3. Can state-wise safety constraints deliver equitable service without a large efficiency loss?
4. How far can differentiable optimization layers replace an explicit solver without losing
   feasibility guarantees?

## Method

- **Environment:** a small rebalancing simulator built on open mobility data (for example NYC TLC /
  Chicago taxi), later SUMO / CityFlow.
- **Policy:** a constrained-MDP agent (PPO / DQN) with a state-wise safety layer.
- **Optimization layer:** a fast solver (`cvxpylayers` or a post-decision-state decomposition) that
  projects the proposed action onto the feasible set.
- **Baselines:** greedy rebalancing · pure MILP · unconstrained RL · RL with soft penalties.
- **Metrics:** total cost · served demand · maximum wait time · constraint-violation rate ·
  fairness (Gini) · inference time.

## Current state

This is a planned programme. A repository scaffold and the research questions above are drafted;
**no experimental results exist yet**, and none are claimed. The applied skills that support it are
already in place and demonstrated in other repositories: deep learning (CNN-BiGRU with attention,
GAN augmentation), supervised evaluation, reproducible backtesting, pytest/CI, and data tooling.

## Fit

The direction maps to groups working on reinforcement learning, optimization and control for
mobility and multi-agent systems — for example transport & planning and interactive-intelligence
groups (TU Delft), control-systems groups (TU/e), systems-and-control (Groningen), and machine
learning / multi-agent RL centres (SDU).

## Contact

roxana.khaleghi@uok.ac.ir · <https://github.com/roxanakhaleghi67>
