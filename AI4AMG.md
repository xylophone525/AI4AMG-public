# AI4AMG 项目记录

## 2026-12-02

- 决定开展 AI4AMG 项目。
- 项目主要使用强化学习 PPO 算法优化 AMG solver。
- PPO 在 AMG solver 运行过程中，为每个 cycle 决定使用 V-cycle、W-cycle 或 F-cycle。
- PPO 还需要决定每个 cycle 使用的 smoother 等配置。

## 强化学习的三个要素

### Action

Action 分为两大类：

1. 当前 cycle 类型。
2. Smoother 配置，包括 SOR、雅可比和切比雪夫。

每个 action 由一种 cycle 类型和一种 smoother 组成，共 9 种组合。

目前，单个 cycle 内统一使用同一种 smoother。

| Cycle × Smoother | SOR | Jacobi | Chebyshev |
| --- | --- | --- | --- |
| V | V + SOR | V + Jacobi | V + Chebyshev |
| W | W + SOR | W + Jacobi | W + Chebyshev |
| F | F + SOR | F + Jacobi | F + Chebyshev |

### State

- 收敛率取单个 cycle 后的残差范数与该 cycle 前的残差范数之比。

  $$
  \rho_t = \frac{\|r_{t+1}\|}{\|r_t\|}
  $$

- 单步时间，即执行一个 cycle 的耗时。

矩阵特征暂定如下。

| 特征 | 计算成本 | 第一版是否保留 |
| --- | --- | --- |
| 矩阵阶数 $n$ | 极低 | 保留 |
| 平均每行非零元 | 极低 | 保留 |
| 对称性 | 较低 | 保留 |
| 对角占优程度 | 待定 | 保留 |

### Reward

- 奖励主要可以使用时间来衡量。
- 可以考虑设置中途奖励。
