# key2door-lite

A minimal reinforcement learning project for learning and comparing classical RL algorithms in a controllable GridWorld environment.

`key2door-lite` is designed as a small, fully reproducible project that demonstrates the complete reinforcement learning workflow:

```text
Environment Design
→ State and Action Modeling
→ Reward Design
→ Agent Training
→ Evaluation
→ Generalization Analysis
```

The task is simple:

```text
Agent → Key → Door
```

The agent must first collect the key and then reach and open the target door.

---

## Motivation

The goal of this project is not to solve a maze more efficiently than BFS or A*.

The goal is to use one compact task to study:

- Markov Decision Processes
- exploration and exploitation
- sparse and shaped rewards
- temporal-difference learning
- value-based methods
- policy-gradient methods
- partial observability
- sample efficiency
- generalization to unseen maps

The project intentionally avoids large RL frameworks so that the full training and evaluation pipeline remains easy to inspect.

---

## Environment

The environment is a procedurally generated 2D GridWorld.

Example:

```text
#########
#A......#
#..###..#
#..K....#
#.....D.#
#########
```

Symbols:

| Symbol | Meaning |
|---|---|
| `A` | Agent |
| `K` | Key |
| `D` | Door |
| `#` | Wall |
| `.` | Empty cell |

The episode is successful only when the agent:

1. reaches the key;
2. picks up the key;
3. reaches the door;
4. opens the door.

---

## Action Space

The default discrete action space contains:

```text
0: UP
1: DOWN
2: LEFT
3: RIGHT
4: PICKUP
5: OPEN
```

Invalid actions are allowed and can optionally receive a penalty.

Examples:

- moving into a wall;
- calling `PICKUP` when no key is present;
- calling `OPEN` without holding the key;
- calling `OPEN` when the door is not adjacent.

---

## Observation Modes

### Fully Observable

The agent receives the entire map.

```text
observation.shape = [channels, height, width]
```

Recommended channels:

```text
channel 0: walls
channel 1: agent
channel 2: key
channel 3: door
channel 4: inventory state
```

### State Vector

For tabular algorithms:

```text
state = (
    agent_x,
    agent_y,
    key_x,
    key_y,
    door_x,
    door_y,
    has_key
)
```

### Partially Observable

The agent receives only a local crop around its current position.

Example:

```text
observation_radius = 1
local_view.shape = [channels, 3, 3]
```

This mode is used to compare feed-forward policies with recurrent policies.

---

## Reward Design

### Sparse Reward

```text
open target door: +1.0
all other actions: 0.0
```

### Shaped Reward

```text
pick up key:       +0.2
open target door:  +1.0
invalid action:    -0.05
each step:         -0.01
timeout:           -0.2
```

The project should compare sparse and shaped rewards rather than assuming one is always better.

Important questions:

- Does reward shaping improve sample efficiency?
- Does it change the final policy?
- Does it reduce generalization?
- Can the agent exploit the shaped reward?

---

## Algorithms

### Random Agent

A non-learning baseline that selects random legal or random unrestricted actions.

### BFS Agent

A deterministic planner used as:

- an upper-bound baseline;
- an optimal path calculator;
- a trajectory generator;
- an environment correctness checker.

### Tabular Q-Learning

Implemented from scratch:

```text
Q table
epsilon-greedy exploration
TD target
Q-value update
epsilon schedule
```

Update rule:

```text
Q(s, a) ← Q(s, a)
          + α [r + γ max_a' Q(s', a') - Q(s, a)]
```

### Deep Q-Network

Implemented from scratch with:

- replay buffer;
- target network;
- epsilon decay;
- mini-batch updates;
- gradient clipping;
- periodic target synchronization.

### PPO

Implemented from scratch with:

- actor network;
- critic network;
- rollout buffer;
- generalized advantage estimation;
- clipped policy objective;
- entropy regularization;
- value loss;
- advantage normalization.

### GRU Agent

Optional extension for partial observability.

The agent encodes observation sequences with a GRU before predicting either Q-values or policy logits.

---

## Project Scope

The recommended initial scope is intentionally small.

### Required

- procedural GridWorld;
- random agent;
- BFS baseline;
- tabular Q-learning;
- DQN;
- PPO;
- training scripts;
- evaluation scripts;
- experiment configuration;
- unit tests.

### Optional

- partial observability;
- GRU-DQN;
- recurrent PPO;
- curriculum learning;
- prioritized replay;
- Double DQN;
- Dueling DQN.

---

## Evaluation Metrics

Training reward alone is not sufficient.

### Success Rate

```text
success_rate = successful_episodes / total_episodes
```

### Average Return

```text
mean_episode_return
```

### Average Steps to Success

Computed only on successful episodes.

### Path Efficiency

```text
path_efficiency = optimal_steps / agent_steps
```

A value close to `1.0` indicates a near-optimal trajectory.

### Invalid Action Rate

```text
invalid_action_rate = invalid_actions / total_actions
```

### Sample Efficiency

Measure the number of environment interactions required to reach:

```text
80% success rate
90% success rate
```

### Generalization

Evaluate separately on:

- seen maps;
- unseen maps;
- larger maps;
- denser maps;
- longer optimal paths;
- partial-observation maps.

---

## Experimental Questions

The project should answer the following:

1. How quickly does tabular Q-learning fail as the state space grows?
2. Does DQN generalize to unseen maps?
3. How much does reward shaping improve sample efficiency?
4. Does PPO train more stably than DQN?
5. Does an agent with high training success actually learn the key-door rule?
6. Does partial observability require recurrent memory?
7. How does map size affect performance?
8. Which algorithm produces the most efficient trajectories?

---

## Repository Structure

```text
key2door-lite/
├── README.md
├── pyproject.toml
├── configs/
│   ├── q_learning.yaml
│   ├── dqn.yaml
│   ├── ppo.yaml
│   └── recurrent.yaml
├── key2door/
│   ├── envs/
│   │   ├── grid_world.py
│   │   ├── generator.py
│   │   ├── objects.py
│   │   └── wrappers.py
│   ├── agents/
│   │   ├── random_agent.py
│   │   ├── bfs_agent.py
│   │   ├── q_learning.py
│   │   ├── dqn.py
│   │   └── ppo.py
│   ├── models/
│   │   ├── mlp.py
│   │   ├── cnn.py
│   │   ├── actor_critic.py
│   │   └── recurrent.py
│   ├── buffers/
│   │   ├── replay_buffer.py
│   │   └── rollout_buffer.py
│   ├── training/
│   │   ├── train_q_learning.py
│   │   ├── train_dqn.py
│   │   └── train_ppo.py
│   ├── evaluation/
│   │   ├── evaluate.py
│   │   ├── metrics.py
│   │   └── visualization.py
│   └── utils/
│       ├── seed.py
│       └── logging.py
├── scripts/
│   ├── train.py
│   ├── evaluate.py
│   ├── generate_maps.py
│   └── plot_results.py
├── tests/
│   ├── test_environment.py
│   ├── test_generator.py
│   ├── test_rewards.py
│   ├── test_q_learning.py
│   ├── test_replay_buffer.py
│   └── test_gae.py
└── reports/
    ├── experiments.md
    └── figures/
```

---

## Installation

```bash
git clone https://github.com/your-name/key2door-lite.git
cd key2door-lite

python -m venv .venv
source .venv/bin/activate

pip install -e .
```

Windows:

```bash
.venv\Scripts\activate
pip install -e .
```

---

## Quick Start

Train tabular Q-learning:

```bash
python scripts/train.py \
  --algorithm q_learning \
  --config configs/q_learning.yaml
```

Train DQN:

```bash
python scripts/train.py \
  --algorithm dqn \
  --config configs/dqn.yaml
```

Train PPO:

```bash
python scripts/train.py \
  --algorithm ppo \
  --config configs/ppo.yaml
```

Evaluate a checkpoint:

```bash
python scripts/evaluate.py \
  --checkpoint outputs/dqn/best.pt \
  --split test
```

Render an episode:

```bash
python scripts/evaluate.py \
  --checkpoint outputs/ppo/best.pt \
  --render
```

---

## Reproducibility

Every experiment should record:

```text
random seed
environment seed
configuration
git commit
training steps
evaluation split
checkpoint
metrics
```

Recommended protocol:

- use at least three random seeds;
- report mean and standard deviation;
- keep training and test maps disjoint;
- evaluate with exploration disabled;
- compare agents under the same environment budget.

---

## Suggested Milestones

### Milestone 1: Environment

- implement `reset`;
- implement `step`;
- validate legal transitions;
- generate solvable maps;
- render episodes;
- test determinism.

### Milestone 2: Baselines

- random agent;
- BFS planner;
- optimal path metric.

### Milestone 3: Q-Learning

- tabular state encoding;
- epsilon-greedy policy;
- convergence on fixed maps;
- convergence on generated maps.

### Milestone 4: DQN

- replay buffer;
- target network;
- mini-batch learning;
- unseen-map evaluation.

### Milestone 5: PPO

- rollout collection;
- GAE;
- clipped objective;
- stability comparison.

### Milestone 6: Partial Observability

- local observations;
- GRU policy;
- memory ablation.

---

## Expected Results

The final report should include:

- learning curves;
- success rate curves;
- reward comparison;
- path-efficiency comparison;
- invalid-action statistics;
- sample-efficiency tables;
- generalization results;
- failure-case visualizations.

Example comparison table:

| Agent | Seen Success | Unseen Success | Path Efficiency | Invalid Rate |
|---|---:|---:|---:|---:|
| Random | — | — | — | — |
| BFS | — | — | — | — |
| Q-Learning | — | — | — | — |
| DQN | — | — | — | — |
| PPO | — | — | — | — |

---

## Constraints

- Python and PyTorch only for learning algorithms.
- No Stable-Baselines3.
- No Ray RLlib.
- No prebuilt RL trainers.
- No pre-trained policies.
- Search algorithms may only be used as baselines or evaluators.
- Train and test maps must remain separate.

---

## Career Value

This project is designed to demonstrate:

- correct RL problem formulation;
- understanding of value-based and policy-based methods;
- reward engineering;
- reproducible experimentation;
- environment and buffer implementation;
- training-loop debugging;
- generalization analysis;
- engineering discipline.

It is intentionally smaller than the main Agent RL project so that every component can be implemented, tested, and explained clearly.

---

## License

MIT
