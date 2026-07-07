# key2door-lite

一个极简强化学习项目，用于在可控的 GridWorld 环境中学习并比较经典强化学习算法。

`key2door-lite` 被设计为一个小型、完全可复现的项目，用来展示完整的强化学习工作流：

```text
环境设计
→ 状态与动作建模
→ 奖励设计
→ 智能体训练
→ 评估
→ 泛化分析
```

任务很简单：

```text
智能体 → 钥匙 → 门
```

智能体必须先收集钥匙，然后到达并打开目标门。

---

## 动机

本项目的目标并不是比 BFS 或 A* 更高效地解决迷宫问题。

目标是用一个紧凑的任务来研究：

- 马尔可夫决策过程（Markov Decision Processes）
- 探索与利用
- 稀疏奖励与塑形奖励
- 时序差分学习
- 基于价值的方法
- 策略梯度方法
- 部分可观测性
- 样本效率
- 对未见地图的泛化能力

本项目刻意避免使用大型强化学习框架，使完整的训练与评估流水线都易于检查和理解。

---

## 环境

环境是一个程序化生成的二维 GridWorld。

示例：

```text
#########
#A......#
#..###..#
#..K....#
#.....D.#
#########
```

符号说明：

| 符号 | 含义 |
|---|---|
| `A` | 智能体 |
| `K` | 钥匙 |
| `D` | 门 |
| `#` | 墙 |
| `.` | 空单元格 |

只有当智能体完成以下步骤时，回合才算成功：

1. 到达钥匙；
2. 拾取钥匙；
3. 到达门；
4. 打开门。

---

## 动作空间

默认的离散动作空间包含：

```text
0: UP
1: DOWN
2: LEFT
3: RIGHT
4: PICKUP
5: OPEN
```

允许执行无效动作，并且可以选择性地对其施加惩罚。

示例：

- 撞墙；
- 在当前位置没有钥匙时调用 `PICKUP`；
- 未持有钥匙时调用 `OPEN`；
- 门不相邻时调用 `OPEN`。

---

## 观测模式

### 完全可观测

智能体接收整张地图。

```text
observation.shape = [channels, height, width]
```

推荐通道：

```text
channel 0: walls
channel 1: agent
channel 2: key
channel 3: door
channel 4: inventory state
```

### 状态向量

用于表格型算法：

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

### 部分可观测

智能体只接收其当前位置周围的局部裁剪视野。

示例：

```text
observation_radius = 1
local_view.shape = [channels, 3, 3]
```

该模式用于比较前馈策略与循环策略。

---

## 奖励设计

### 稀疏奖励

```text
open target door: +1.0
all other actions: 0.0
```

### 塑形奖励

```text
pick up key:       +0.2
open target door:  +1.0
invalid action:    -0.05
each step:         -0.01
timeout:           -0.2
```

本项目应比较稀疏奖励与塑形奖励，而不是假设某一种奖励形式总是更好。

重要问题：

- 奖励塑形是否能提升样本效率？
- 它是否会改变最终策略？
- 它是否会降低泛化能力？
- 智能体是否可能利用塑形奖励中的漏洞？

---

## 算法

### 随机智能体

一个非学习基线，随机选择合法动作或随机选择不受限制的动作。

### BFS 智能体

一个确定性规划器，用作：

- 上界基线；
- 最优路径计算器；
- 轨迹生成器；
- 环境正确性检查器。

### 表格型 Q-Learning

从零实现：

```text
Q table
epsilon-greedy exploration
TD target
Q-value update
epsilon schedule
```

更新规则：

```text
Q(s, a) ← Q(s, a)
          + α [r + γ max_a' Q(s', a') - Q(s, a)]
```

### Deep Q-Network

从零实现，包含：

- 经验回放缓冲区；
- 目标网络；
- epsilon 衰减；
- 小批量更新；
- 梯度裁剪；
- 周期性目标网络同步。

### PPO

从零实现，包含：

- actor 网络；
- critic 网络；
- rollout 缓冲区；
- 广义优势估计（GAE）；
- 裁剪策略目标；
- 熵正则化；
- 价值损失；
- 优势归一化。

### GRU 智能体

用于部分可观测性的可选扩展。

智能体在预测 Q 值或策略 logits 之前，使用 GRU 编码观测序列。

---

## 项目范围

推荐的初始范围被有意控制得较小。

### 必需

- 程序化 GridWorld；
- 随机智能体；
- BFS 基线；
- 表格型 Q-learning；
- DQN；
- PPO；
- 训练脚本；
- 评估脚本；
- 实验配置；
- 单元测试。

### 可选

- 部分可观测性；
- GRU-DQN；
- 循环 PPO；
- 课程学习；
- 优先经验回放；
- Double DQN；
- Dueling DQN。

---

## 评估指标

仅依赖训练奖励是不够的。

### 成功率

```text
success_rate = successful_episodes / total_episodes
```

### 平均回报

```text
mean_episode_return
```

### 成功回合的平均步数

仅在成功回合上计算。

### 路径效率

```text
path_efficiency = optimal_steps / agent_steps
```

接近 `1.0` 的值表示轨迹接近最优。

### 无效动作率

```text
invalid_action_rate = invalid_actions / total_actions
```

### 样本效率

衡量达到以下成功率所需的环境交互次数：

```text
80% success rate
90% success rate
```

### 泛化能力

分别在以下地图上评估：

- 已见地图；
- 未见地图；
- 更大的地图；
- 更密集的地图；
- 更长最优路径的地图；
- 部分观测地图。

---

## 实验问题

本项目应回答以下问题：

1. 随着状态空间增大，表格型 Q-learning 会多快失效？
2. DQN 是否能泛化到未见地图？
3. 奖励塑形能在多大程度上提升样本效率？
4. PPO 是否比 DQN 训练更稳定？
5. 训练成功率很高的智能体是否真的学到了“先拿钥匙再开门”的规则？
6. 部分可观测性是否需要循环记忆？
7. 地图大小如何影响性能？
8. 哪种算法能产生最高效的轨迹？

---

## 仓库结构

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

## 安装

```bash
git clone https://github.com/your-name/key2door-lite.git
cd key2door-lite

python -m venv .venv
source .venv/bin/activate

pip install -e .
```

Windows：

```bash
.venv\Scripts\activate
pip install -e .
```

---

## 快速开始

训练表格型 Q-learning：

```bash
python scripts/train.py \
  --algorithm q_learning \
  --config configs/q_learning.yaml
```

训练 DQN：

```bash
python scripts/train.py \
  --algorithm dqn \
  --config configs/dqn.yaml
```

训练 PPO：

```bash
python scripts/train.py \
  --algorithm ppo \
  --config configs/ppo.yaml
```

评估 checkpoint：

```bash
python scripts/evaluate.py \
  --checkpoint outputs/dqn/best.pt \
  --split test
```

渲染一个回合：

```bash
python scripts/evaluate.py \
  --checkpoint outputs/ppo/best.pt \
  --render
```

---

## 可复现性

每个实验都应记录：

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

推荐协议：

- 至少使用三个随机种子；
- 报告均值和标准差；
- 保持训练地图和测试地图互不重叠；
- 评估时关闭探索；
- 在相同环境交互预算下比较智能体。

---

## 建议里程碑

### 里程碑 1：环境

- 实现 `reset`；
- 实现 `step`；
- 验证合法转移；
- 生成可解地图；
- 渲染回合；
- 测试确定性。

### 里程碑 2：基线

- 随机智能体；
- BFS 规划器；
- 最优路径指标。

### 里程碑 3：Q-Learning

- 表格型状态编码；
- epsilon-greedy 策略；
- 在固定地图上收敛；
- 在生成地图上收敛。

### 里程碑 4：DQN

- 经验回放缓冲区；
- 目标网络；
- 小批量学习；
- 未见地图评估。

### 里程碑 5：PPO

- rollout 收集；
- GAE；
- 裁剪目标；
- 稳定性比较。

### 里程碑 6：部分可观测性

- 局部观测；
- GRU 策略；
- 记忆消融实验。

---

## 预期结果

最终报告应包含：

- 学习曲线；
- 成功率曲线；
- 奖励对比；
- 路径效率对比；
- 无效动作统计；
- 样本效率表格；
- 泛化结果；
- 失败案例可视化。

示例对比表：

| Agent | Seen Success | Unseen Success | Path Efficiency | Invalid Rate |
|---|---:|---:|---:|---:|
| Random | — | — | — | — |
| BFS | — | — | — | — |
| Q-Learning | — | — | — | — |
| DQN | — | — | — | — |
| PPO | — | — | — | — |

---

## 约束

- 学习算法仅使用 Python 和 PyTorch。
- 不使用 Stable-Baselines3。
- 不使用 Ray RLlib。
- 不使用预构建强化学习训练器。
- 不使用预训练策略。
- 搜索算法只能作为基线或评估器使用。
- 训练地图和测试地图必须保持分离。

---

## 职业价值

本项目旨在展示：

- 正确的强化学习问题建模；
- 对基于价值和基于策略方法的理解；
- 奖励工程；
- 可复现实验；
- 环境与缓冲区实现；
- 训练循环调试；
- 泛化分析；
- 工程纪律。

它刻意比主 Agent RL 项目更小，使每个组件都能够被清晰地实现、测试和解释。

---

## 许可证

MIT
