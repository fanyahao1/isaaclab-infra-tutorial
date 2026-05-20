# 10 Direct 环境设计：当你需要完全掌控环境逻辑时

## 本章目标

- 理解 `DirectRLEnv` 的控制方式和适用场景。
- 理解它与 manager-based 的根本区别。
- 理解 Direct workflow 的初始化、空间配置、噪声、reset/step 语义。

## 本章要回答的问题

- direct workflow 真正拿回了哪些 ownership？
- direct 为什么仍复用 `SimulationContext`、`InteractiveScene`、`EventManager`？
- direct marl 契约为什么不能被当成 single-agent direct 的小改动？

## 前置知识

- 已读 [09_manager_based_env_and_managers.md](./09_manager_based_env_and_managers.md)

## 官方文档入口

- 工作流总览： [task_workflows.rst](../docs/source/overview/core-concepts/task_workflows.rst)
- Direct 教程入口： [docs/source/tutorials/index.rst](../docs/source/tutorials/index.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| `DirectRLEnv` 类说明 | [direct_rl_env.py](../source/isaaclab/isaaclab/envs/direct_rl_env.py) | 38-61 | 说明 direct 的基本哲学 | 是本章核心入口 |
| `DirectRLEnv.__init__` | [direct_rl_env.py](../source/isaaclab/isaaclab/envs/direct_rl_env.py) | 71-215 | 涵盖 sim、scene、event、noise、spaces、UI 等初始化逻辑 | 必须逐段理解 |
| `DirectMARLEnv` 对照 | [direct_marl_env.py](../source/isaaclab/isaaclab/envs/direct_marl_env.py) | 65-207 | 展示 direct 多智能体也沿用类似骨架 | 说明 direct 家族的一致性 |
| 教程中的 manager-style 对照参考 | [create_cartpole_base_env.py](../scripts/tutorials/03_envs/create_cartpole_base_env.py) | 117-145 | 帮助和 manager-based 形成对照 | 对比视角 |
| 任务工作流文档中的设计判断 | [task_workflows.rst](../docs/source/overview/core-concepts/task_workflows.rst) | 79-107 | 官方明确强调 direct 的透明性与性能潜力 | 支撑本章权衡分析 |

## 系统边界

direct 的边界不是“丢掉平台抽象”，而是：

```text
保留平台底座
收回 MDP 逻辑所有权
```

它共享：

- SimulationContext
- InteractiveScene
- EventManager

但把 observation/reward/dones/reset/action 主逻辑集中回 env 类。

## 运行时数据流

```text
SimulationContext + InteractiveScene initialized
  ->
env class owns observation/reward/done/reset/action hooks
  ->
single env class defines emitted contract
  ->
wrapper/backend consumes that contract
```

## 构建主线

### 1. Direct 的核心哲学：不要把环境逻辑再拆给 manager

Direct workflow 的主张很简单：

- 环境逻辑就在环境类里
- 不额外引入 observation/reward/termination manager 作为主载体
- 用户直接实现环境各个关键钩子

这并不意味着 Direct 没有结构，而是说结构边界主要在 env 类内部，而不是多个 manager 之间。

### 2. `DirectRLEnv.__init__` 暗示了什么

初始化过程里其实仍然有很多与 manager-based 相同的基础设施：

- cfg 校验
- seed
- `SimulationContext`
- `InteractiveScene`
- `EventManager`
- UI / viewport controller
- 噪声模型
- Gym spaces

这说明 direct 和 manager-based 不是两套完全无关系统，而是共享同一个平台底盘。

真正不同的是：

- manager-based 把很多 MDP 逻辑外置到 manager
- direct 把 MDP 逻辑保留在 env 自己的方法里

### 3. Direct 为什么仍然使用 `InteractiveScene`

这是一个很容易忽略的点。Direct 并不等于“绕过一切抽象”，它只是绕过 manager-style 的 MDP 组织方式。

它仍然使用：

- `SimulationContext`
- `InteractiveScene`
- `EventManager`

因为这些层解决的是共性基础设施问题，而不是 manager-based 独有问题。

这说明 IsaacLab 的 direct 不是完全裸写，而是：

```text
共享底层平台
但把任务逻辑收回到 env 类中
```

### 4. Direct 的优势在哪里

最大的优势有三个：

- 逻辑透明：所有关键行为就在 env 类里
- 性能可控：更容易写大块紧耦合优化逻辑
- 复杂行为易表达：当某些逻辑难以自然拆成 manager term 时，直接写在 env 内部更自然

官方文档也明确提到，这种方式更贴近很多传统环境实现。

### 5. Direct 的代价是什么

代价同样明显：

- 复用性通常不如 manager-based
- 不同任务之间共享 observation/reward term 的方式较弱
- 随着任务变复杂，env 类容易膨胀

因此 Direct 不是“更强版本”，而是更偏向：

```text
集中控制 > 组合复用
```

### 6. Direct 与噪声、事件、调试可视化

即使在 direct 中，IsaacLab 仍保留：

- action noise model
- observation noise model
- event manager
- debug visualization 接口

这很说明问题：Direct workflow 要表达的不是“完全抛弃平台能力”，而是“平台能力仍在，但 MDP 主逻辑由 env 自己掌握”。

### 7. 如何决定什么时候选 Direct

一个比较实用的经验准则：

- 如果你发现自己为了用 manager-based 而强行拆分一堆本来就高度耦合的逻辑，那么 direct 很可能更合适。
- 如果你更关心“这一步究竟在哪里算出来的”，direct 会更容易追踪。
- 如果你计划做非常特殊的多智能体或高性能路径，也要优先考虑 direct / direct marl。

## 关联脚本 / 命令

```bash
./isaaclab.sh -p scripts/tutorials/03_envs/create_direct_rl_env.py
./isaaclab.sh -p scripts/tutorials/03_envs/modify_direct_rl_env.py
```

## 设计思想与权衡

| 设计点 | 好处 | 代价 |
| --- | --- | --- |
| 逻辑集中在 env 类 | 透明、易追踪 | 类可能变大 |
| 仍复用 scene/sim/event 等底层设施 | 不重复造底座 | 不是完全“裸写”，仍需理解平台层 |
| 更适合复杂紧耦合逻辑 | 优化空间更大 | 复用弱于 manager-style |

## 性能与代价模型

direct 的价值不在于自动更快，而在于：

- 逻辑更集中，便于手工优化
- 更容易对复杂耦合路径做端到端控制

代价在于：

- 可复用性变弱
- env 类更容易膨胀
- 局部清晰换来全局组合性下降

## 常见误区

- 误区 1：Direct 就是不使用任何 IsaacLab 抽象。
  实际上仍共享很多平台层能力。

- 误区 2：Direct 一定比 manager-based 更快。
  它只是更容易进行集中控制和潜在优化，不代表天然更快。

- 误区 3：复杂任务一定要用 manager-based。
  某些复杂耦合逻辑反而 direct 更自然。

## 本章小结

Direct workflow 的本质不是“更底层”，而是“把环境主逻辑集中回 env 类内部，同时继续复用 IsaacLab 的通用基础设施层”。

## 延伸阅读

- [11_task_registration_config_and_gym_bridge.md](./11_task_registration_config_and_gym_bridge.md)
- [12_rl_backends_and_training_scripts.md](./12_rl_backends_and_training_scripts.md)
