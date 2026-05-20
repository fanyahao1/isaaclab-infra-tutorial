# 12 RL 后端与训练脚本：IsaacLab 如何把环境接到 RSL-RL、RL-Games、SKRL、SB3

## 本章目标

- 理解 `scripts/reinforcement_learning/` 目录在系统中的位置。
- 理解环境如何被 wrapper 适配到不同 RL 库。
- 重点理解 RSL-RL 训练脚本与 `RslRlVecEnvWrapper` 的接缝。

## 本章要回答的问题

- 为什么 wrapper 是 contract adapter，而不是可选语法糖？
- 不同 RL backend 真正关心的 observation/state/device/done 差异在哪里？
- 训练脚本为什么必须同时知道 app、cfg、env、wrapper、runner？

## 前置知识

- 已读 [11_task_registration_config_and_gym_bridge.md](./11_task_registration_config_and_gym_bridge.md)

## 官方文档入口

- RL 脚本总览： [rl_existing_scripts.rst](../docs/source/overview/reinforcement-learning/rl_existing_scripts.rst)
- RL 库对比： [rl_frameworks.rst](../docs/source/overview/reinforcement-learning/rl_frameworks.rst)
- 调参与排障： [training_guide.rst](../docs/source/overview/reinforcement-learning/training_guide.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| RSL-RL 训练入口 | [train.py](../scripts/reinforcement_learning/rsl_rl/train.py) | 20-46, 103-184 | 展示 CLI、AppLauncher、Hydra、env、wrapper、runner 全链路 | 本章主线 |
| RSL-RL play 入口 | [play.py](../scripts/reinforcement_learning/rsl_rl/play.py) | 67-163 | 展示 parse_env_cfg、checkpoint、export、推理循环 | 训练之外的另一半工作流 |
| `RslRlVecEnvWrapper` 说明 | [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py) | 14-31 | 说明为什么需要 wrapper，以及它在链中必须靠后 | 是环境到算法的桥 |
| `RslRlVecEnvWrapper.__init__` | [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py) | 33-86 | 说明维度、device、privileged obs、reset 策略 | 是适配细节核心 |
| `RslRlVecEnvWrapper.step()` | [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py) | 171-188 | 说明如何把 IsaacLab step 语义转成 RSL-RL 语义 | 最重要的适配点 |
| RL-Games wrapper 对照 | [rl_games.py](../source/isaaclab_rl/isaaclab_rl/rl_games.py) | 51-80, 82-166 | 展示不同后端对 obs/action/state 契约的差异 | 有助于理解 wrapper 层必要性 |

## 系统边界

这一章位于：

```text
task/env contract
  与
external RL backend contract
之间
```

IsaacLab 不实现这些 RL 库本身，而是实现：

- env contract
- wrapper adaptation
- workflow orchestration

## 运行时数据流

```text
IsaacLab env emits batched observations/rewards/dones/extras
  ->
wrapper rewrites shapes/names/device/done semantics
  ->
backend runner consumes adapted contract
  ->
runner outputs actions/checkpoints/export artifacts
```

## 构建主线

### 1. `scripts/reinforcement_learning/` 的角色

这个目录不是训练逻辑本身，而是“官方推荐工作流入口层”。它负责把四类东西串起来：

- 启动 Isaac Sim / IsaacLab runtime
- 加载 task config 和 agent config
- 创建环境
- 用特定 RL backend 的 wrapper / runner 驱动训练或推理

因此这里的脚本本质上是：

```text
workflow orchestrators
```

### 2. 为什么必须有 wrapper 层

虽然 IsaacLab env 已经兼容 Gymnasium 风格，但不同 RL 库真正期待的接口并不一致。例如：

- 是否要求自己的 `VecEnv`
- privileged observation 如何命名
- `done` 与 `terminated/truncated` 如何表示
- action / observation 是否需要 clip
- device 和 buffer 放在哪

wrapper 层就是把“IsaacLab 的环境契约”翻译成“特定训练库能直接消费的契约”。

### 3. 以 RSL-RL 为例看完整链路

训练脚本的大致流程是：

1. 解析 CLI 和 AppLauncher 参数
2. 启动 `SimulationApp`
3. 通过 `hydra_task_config(..., "rsl_rl_cfg_entry_point")` 解析 env / agent cfg
4. 创建 `gym.make(task, cfg=env_cfg, ...)`
5. 如有需要把 Direct MARL 转成 single-agent
6. 可选包 video wrapper
7. 包一层 `RslRlVecEnvWrapper`
8. 创建 `OnPolicyRunner`
9. 训练、恢复、导出、关闭

这一整套流程说明：训练脚本不是一个“大训练函数”，而是一个多层桥接器。

### 4. `RslRlVecEnvWrapper` 做了什么

它至少承担了六件事：

- 校验 env 类型必须是 `ManagerBasedRLEnv` 或 `DirectRLEnv`
- 读取 `num_envs`、`device`、`max_episode_length`
- 推断 `num_actions`、`num_obs`、`num_privileged_obs`
- 修改 action space clip 范围
- 主动在初始化时调用 `reset()`，因为 RSL-RL runner 不会先 reset
- 在 `step()` 中把 IsaacLab 的 `(obs, rew, terminated, truncated, extras)` 翻译为 RSL-RL 的 `(obs, rew, dones, extras)`

这说明 wrapper 不是语法糖，而是训练库兼容层。

### 5. privileged observations 的处理非常说明问题

Wrapper 里明确检查：

- manager-based 时看 `observation_manager.group_obs_dim["critic"]`
- direct env 时看 `single_observation_space["critic"]`

这意味着 IsaacLab 平台层已经内建了“策略观测”和“评论家观测”可分离的设计，而 wrapper 则把这种能力映射给训练库。

这也是为什么前面我们说 `ObservationManager` 是 agent interface compiler。

### 6. 不同 RL backend 的 wrapper 会长得不一样

对比 [rl_games.py](../source/isaaclab_rl/isaaclab_rl/rl_games.py) 你会发现：

- 不同库要求的 observation space 结构不同
- 状态空间和 privileged obs 的叫法不同
- device 放置和 vector env 接口不同

这进一步证明：IsaacLab 没有试图把所有后端强行约束成同一内部 runner，而是通过 wrapper 进行外部适配。

### 7. play 脚本说明训练并不是唯一工作流

[play.py](../scripts/reinforcement_learning/rsl_rl/play.py) 同样重要，因为它说明：

- 训练后的 checkpoint 如何被定位
- 推理时如何选择 `use_fabric`
- 如何导出 JIT / ONNX
- 如何在循环里直接用 policy 进行动作推理

也就是说，RL backend 集成不只是“训练时能跑”，还包括：

- 恢复
- 导出
- 视频录制
- 实时推理

## 关联脚本 / 命令

```bash
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-Cartpole-v0 --headless
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/play.py --task Isaac-Cartpole-v0 --num_envs 32
```

## 设计思想与权衡

| 设计点 | 好处 | 代价 |
| --- | --- | --- |
| wrapper 适配外部 RL 库 | 平台兼容多个训练生态 | 需要维护多套桥接代码 |
| 脚本层做 workflow orchestration | 入口清楚、工作流稳定 | 配置与调用链变长 |
| 保留 backend 特有能力 | 尊重不同训练库契约 | 不同库行为差异需要理解 |

## 性能与代价模型

wrapper 层本身通常不是主要 FPS 瓶颈，但它决定：

- 是否发生额外 device movement
- done / privileged obs / extras 的语义是否会触发额外存储和转换
- rollout 与推理链是否足够短

因此它的系统代价更多是 **契约错配风险**，而不是单纯算力成本。

## 常见误区

- 误区 1：IsaacLab env 既然是 Gym env，就能直接喂给任何训练库。
  真正训练时通常仍需要 backend-specific wrapper。

- 误区 2：wrapper 只是改几个名字。
  实际上它常常改的是 step 语义、空间、device 和 privileged obs 处理。

- 误区 3：训练脚本只负责调用 runner。
  实际上它要串起 app、cfg、env、wrapper、checkpoint、logging 等完整链路。

## 本章小结

IsaacLab 对 RL 后端的支持，本质上是通过“平台环境 + 任务注册 + wrapper 适配 + backend runner”这条链路实现的。理解这条链，才能真正知道训练脚本为什么能工作。

## 延伸阅读

- [13_mimic_and_imitation_pipeline.md](./13_mimic_and_imitation_pipeline.md)
- [14_deployment_export_multi_gpu_ray_docker.md](./14_deployment_export_multi_gpu_ray_docker.md)
