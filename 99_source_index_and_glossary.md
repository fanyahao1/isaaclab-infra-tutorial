# 99 源码索引与术语表

## 本章目标

- 提供一个反查式附录。
- 当你知道“我想看某个概念”，但不知道该看哪个文件时，从这里反查。

## 前置知识

- 无。可独立查阅。

## 官方文档入口

- API 总索引： [docs/source/api/index.rst](../docs/source/api/index.rst)
- 仓库结构： [repo_structure.rst](../docs/source/overview/developer-guide/repo_structure.rst)
- 新版本官方 Release： https://github.com/isaac-sim/IsaacLab/releases

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| app 启动 | [app_launcher.py](../source/isaaclab/isaaclab/app/app_launcher.py) | 43-61 | 启动链总入口 | 对应 03 章 |
| 仿真上下文 | [simulation_context.py](../source/isaaclab/isaaclab/sim/simulation_context.py) | 34-73 | 仿真控制核心 | 对应 04 章 |
| 机器人资产 | [articulation.py](../source/isaaclab/isaaclab/assets/articulation/articulation.py) | 35-79 | 机器人数据与控制入口 | 对应 05 章 |
| 世界组织 | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) | 34-101 | 多环境场景与克隆 | 对应 06 章 |
| 视觉传感器 | [camera.py](../source/isaaclab/isaaclab/sensors/camera/camera.py) | 39-72 | Camera 总入口 | 对应 07 章 |
| 几何传感器 | [ray_caster.py](../source/isaaclab/isaaclab/sensors/ray_caster/ray_caster.py) | 34-48 | RayCaster 总入口 | 对应 07 章 |
| manager-based 基座 | [manager_based_env.py](../source/isaaclab/isaaclab/envs/manager_based_env.py) | 26-65 | manager-style 结构入口 | 对应 08、09 章 |
| RL manager-based 主循环 | [manager_based_rl_env.py](../source/isaaclab/isaaclab/envs/manager_based_rl_env.py) | 153-242 | 最重要的 step 主线 | 对应 09 章 |
| direct env 基座 | [direct_rl_env.py](../source/isaaclab/isaaclab/envs/direct_rl_env.py) | 38-61 | direct 工作流入口 | 对应 10 章 |
| direct 多智能体 | [direct_marl_env.py](../source/isaaclab/isaaclab/envs/direct_marl_env.py) | 37-57 | 多智能体 direct 入口 | 对应 08、10 章 |
| observation manager | [observation_manager.py](../source/isaaclab/isaaclab/managers/observation_manager.py) | 27-63 | obs groups/history 核心 | 对应 09 章 |
| action manager | [action_manager.py](../source/isaaclab/isaaclab/managers/action_manager.py) | 164-177 | action term 与 apply 流程 | 对应 09 章 |
| command manager | [command_manager.py](../source/isaaclab/isaaclab/managers/command_manager.py) | 225-260 | goal-conditioned command | 对应 09 章 |
| reward manager | [reward_manager.py](../source/isaaclab/isaaclab/managers/reward_manager.py) | 22-38 | reward term 总语义 | 对应 09 章 |
| termination manager | [termination_manager.py](../source/isaaclab/isaaclab/managers/termination_manager.py) | 22-44 | timeout/terminated 分离 | 对应 09 章 |
| event manager | [event_manager.py](../source/isaaclab/isaaclab/managers/event_manager.py) | 25-56 | randomization / event 调度 | 对应 09 章 |
| curriculum manager | [curriculum_manager.py](../source/isaaclab/isaaclab/managers/curriculum_manager.py) | 22-31 | curriculum 语义 | 对应 09 章 |
| 任务注册 | [cartpole __init__.py](../source/isaaclab_tasks/isaaclab_tasks/manager_based/classic/cartpole/__init__.py) | 18-68 | Gym registry 模板 | 对应 11 章 |
| 配置解析 | [parse_cfg.py](../source/isaaclab_tasks/isaaclab_tasks/utils/parse_cfg.py) | 19-96 | registry -> cfg 对象 | 对应 11 章 |
| Hydra 桥接 | [hydra.py](../source/isaaclab_tasks/isaaclab_tasks/utils/hydra.py) | 63-105 | train CLI -> cfg 更新 | 对应 11 章 |
| RSL-RL wrapper | [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py) | 14-31 | env -> runner 契约桥梁 | 对应 12 章 |
| RSL-RL train | [train.py](../scripts/reinforcement_learning/rsl_rl/train.py) | 103-184 | 训练主入口 | 对应 12、14 章 |
| Mimic 生成器 | [data_generator.py](../source/isaaclab_mimic/isaaclab_mimic/datagen/data_generator.py) | 130-140 | Mimic 核心思路 | 对应 13 章 |

## 常用术语表

| 术语 | 含义 | 优先阅读位置 |
| --- | --- | --- |
| `SimulationApp` | Isaac Sim 应用级 runtime 实例 | [app_launcher.py](../source/isaaclab/isaaclab/app/app_launcher.py) |
| `SimulationContext` | IsaacLab 的仿真控制层 | [simulation_context.py](../source/isaaclab/isaaclab/sim/simulation_context.py) |
| `InteractiveScene` | 多资产、多环境世界组织层 | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) |
| `ManagerBasedEnv` | manager 风格的基础环境 | [manager_based_env.py](../source/isaaclab/isaaclab/envs/manager_based_env.py) |
| `ManagerBasedRLEnv` | manager 风格的 RL 环境 | [manager_based_rl_env.py](../source/isaaclab/isaaclab/envs/manager_based_rl_env.py) |
| `DirectRLEnv` | direct 风格 RL 环境 | [direct_rl_env.py](../source/isaaclab/isaaclab/envs/direct_rl_env.py) |
| `DirectMARLEnv` | direct 风格多智能体环境 | [direct_marl_env.py](../source/isaaclab/isaaclab/envs/direct_marl_env.py) |
| `ObservationGroup` | 一组供某类消费者使用的 observation term 集合 | [observation_manager.py](../source/isaaclab/isaaclab/managers/observation_manager.py) |
| `Term` | manager 中最小的功能单元，例如 reward term、obs term | [manager_term_cfg.py](../source/isaaclab/isaaclab/managers/manager_term_cfg.py) |
| `Cfg` | 配置对象，通常是 `configclass` 风格 | [create_scene.py](../scripts/tutorials/02_scene/create_scene.py) |
| `Wrapper` | 环境到外部训练库的适配层 | [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py) |
| `entry_point` | registry 中的配置或环境解析入口 | [parse_cfg.py](../source/isaaclab_tasks/isaaclab_tasks/utils/parse_cfg.py) |
| `PhysX` | 当前本地基线下最核心的底层物理求解与 GPU physics pipeline | [simulation_cfg.py](../source/isaaclab/isaaclab/sim/simulation_cfg.py) |
| `USD namespace` | cloned env 在同一 stage 中的路径命名空间，例如 `/World/envs/env_0/...` | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) |
| `Warp` | 当前本地基线中 RayCaster 等几何查询路径依赖的 device-side 计算库 | [ray_caster.py](../source/isaaclab/isaaclab/sensors/ray_caster/ray_caster.py) |
| `fabric` | 影响仿真数据读写是否走 USD/fabric 的运行时开关与路径 | [parse_cfg.py](../source/isaaclab_tasks/isaaclab_tasks/utils/parse_cfg.py) |
| `decimation` | policy/control 频率相对 physics dt 的降采样倍数 | [manager_based_env_cfg.py](../source/isaaclab/isaaclab/envs/manager_based_env_cfg.py) |
| `batched articulation` | 用批量张量表示所有 env 中机器人状态的组织方式 | [articulation_data.py](../source/isaaclab/isaaclab/assets/articulation/articulation_data.py) |
| `zero-copy pipeline` | 近似指 physics state 保持 GPU resident 并以张量形式进入学习链 | [ecosystem.rst](../docs/source/setup/ecosystem.rst) |
| `multi-backend physics` | 新于当前基线的架构方向，表示物理 backend 可插拔而非只围绕 PhysX | 官方 release `v3.0.0-beta` |
| `Newton backend` | 新于当前基线的 physics backend 方向 | 官方 release `v3.0.0-beta` |
| `wp.array` | 新版 Warp-native data pipeline 中更显式的 Warp 数据平面概念 | 官方 release `v3.0.0-beta` |
| `visualizer backend` | 新于当前基线的可插拔可视化系统方向 | 官方 release `v3.0.0-beta` |
| `preset cfg` | 新于当前基线的配置组织方式，用于复用预设 | 官方 release `v3.0.0-beta` |

## 新版重要特性参考

以下条目都 **新于当前本地教程基线**，用于帮助你建立后续版本演进心智，不代表当前仓库已经具备：

- `v3.0.0-beta` Release：
  https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0-beta
- 重点关注：
  - Multi-Backend Physics Architecture
  - Newton Physics Backend / kit-less mode
  - Pluggable Renderer System
  - Pluggable Visualizer System
  - Warp-Native Data Pipeline
  - Preset System
  - Lazy Exporting & Resolvable Strings
  - Quaternion format / data return type / write method breaking changes

这些变化会分别影响本教程的：

- 04：runtime 与 backend 假设
- 05：数据平面与写回语义
- 07：渲染/感知路径组织
- 11：配置与导出系统
- 13：性能和 backend capacity 模型

## 按问题反查

### 我想看“IsaacLab 是怎么启动的”

- [03_launch_chain_and_runtime_entry.md](./03_launch_chain_and_runtime_entry.md)
- [app_launcher.py](../source/isaaclab/isaaclab/app/app_launcher.py)

### 我想看“为什么 observation 是 group 结构”

- [09_manager_based_env_and_managers.md](./09_manager_based_env_and_managers.md)
- [observation_manager.py](../source/isaaclab/isaaclab/managers/observation_manager.py)

### 我想看“训练脚本是怎么找到任务配置的”

- [11_task_registration_config_and_gym_bridge.md](./11_task_registration_config_and_gym_bridge.md)
- [parse_cfg.py](../source/isaaclab_tasks/isaaclab_tasks/utils/parse_cfg.py)
- [hydra.py](../source/isaaclab_tasks/isaaclab_tasks/utils/hydra.py)

### 我想看“RSL-RL 为什么需要 wrapper”

- [12_rl_backends_and_training_scripts.md](./12_rl_backends_and_training_scripts.md)
- [vecenv_wrapper.py](../source/isaaclab_rl/isaaclab_rl/rsl_rl/vecenv_wrapper.py)

### 我想看“IsaacLab 怎样做 Mimic”

- [13_mimic_and_imitation_pipeline.md](./13_mimic_and_imitation_pipeline.md)
- [data_generator.py](../source/isaaclab_mimic/isaaclab_mimic/datagen/data_generator.py)

## 本章小结

把这一页当作整套教程的“反向导航”。当你忘了某个概念在哪一层时，不要盲搜整个仓库，先从这里按系统边界定位，再回到对应章节和源码。
