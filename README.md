# IsaacLab 构建与设计思想教程

## 教程定位

- 解释 IsaacLab 为什么存在，以及它在 Isaac Gym、Isaac Sim、Omniverse 体系中的位置。
- 解释 IsaacLab 的核心构建链：runtime、physics、scene、asset、sensor、env、wrapper、training bridge 是怎样连在一起的。
- 解释 IsaacLab 为什么采用当前的抽象边界，以及这些边界和 GPU 并行、PhysX、渲染、向量化环境之间的关系。

因此，本教程优先回答的问题不是：

- “怎么训练一个 Cartpole”
- “哪个脚本可以直接跑”

而是：

- “为什么 `SimulationContext` 必须这样组织”
- “为什么 `InteractiveScene` 是并行 runtime builder，而不是普通 scene container”
- “为什么 `Articulation` 要把物理状态和控制命令张量化”
- “为什么 Camera 和 RayCaster 代表两条不同的感知计算路径”
- “为什么 manager-based 和 direct 两种 workflow 都必须保留”

## 版本基线

- 仓库版本文件： [VERSION](../VERSION)
- 顶层文档入口： [docs/index.rst](../docs/index.rst)
- Isaac 生态定位入口： [ecosystem.rst](../docs/source/setup/ecosystem.rst)

本教程默认以当前工作区源码为准，不假设线上主分支或外部资料一定与本地一致。

## 教程基线与新版提示

当前教程的本地基线按仓库事实理解：

- IsaacLab：`2.1.0`，见 [VERSION](../VERSION)
- 本地文档语义：以 Isaac Sim `4.5.0` 时代文档链为主

这意味着本教程正文在解释架构、类、配置和工作流时，默认先讲清 **当前仓库实际具备的能力**。

与此同时，官方线上已经出现一些明显新于本地基线的重要特性。它们不应被误写成“当前仓库已有事实”，但值得作为前瞻性参考纳入理解框架。后文会统一放在附录与迁移章节中，重点包括：

- 官方 Release 总入口：
  GitHub Releases: https://github.com/isaac-sim/IsaacLab/releases
- 当前已确认的高价值新版本线：
  `v3.0.0-beta`: https://github.com/isaac-sim/IsaacLab/releases/tag/v3.0.0-beta

将重点关注的新特性主题有：

- Multi-Backend Physics Architecture
- Newton Physics Backend / kit-less mode
- Pluggable Renderer System
- Pluggable Visualizer System
- Warp-Native Data Pipeline
- Preset System
- Lazy Exporting & Resolvable Strings
- Quaternion format / data return type / write method breaking changes

阅读原则：

- 当前仓库事实，以本地源码和本地文档为准。
- 新版架构变化，只放在“新版参考”小节中，并显式标注“新于当前基线”。

## 主线阅读图

```text
Isaac Gym / Isaac Sim / Omniverse / PhysX
    ->
IsaacLab 为什么存在
    ->
仓库与 extension 构建方式
    ->
启动链与 runtime 载入
    ->
SimulationContext / PhysX / RenderCfg / Decimation
    ->
Articulation / ArticulationData / Tensorized state
    ->
InteractiveScene / USD namespace / replication
    ->
Camera RTX path / RayCaster Warp path / observation 接缝
    ->
Manager-based / Direct / Direct MARL 三类架构边界
    ->
Registry / Hydra / Wrapper / RL backend contract
    ->
性能、显存、GPU buffer、多 GPU
    ->
附录：Mimic / Ray / Docker / export / API / 排障
```

## 章节依赖图

```text
01 生态与存在理由
-> 02 仓库、extension 与构建边界
-> 03 启动链与应用载入
-> 04 SimulationContext / PhysX / Render runtime
-> 05 Articulation / ArticulationData / tensor pipeline
-> 06 InteractiveScene / env replication
-> 07 Sensor pipelines / RTX / Warp / observation seam
-> 08 为什么必须保留三类 task workflow
-> 09 Manager-based runtime
-> 10 Direct runtime
-> 11 Registry / Hydra / config loading
-> 12 Wrapper / backend contracts
-> 13 GPU 性能、显存与规模化运行
-> 14 外层工作流附录
-> 15 API / migration / troubleshooting
-> 99 术语与源码反查
```

## 主题覆盖矩阵

| 主题 | 主要章节 |
| --- | --- |
| IsaacLab 为何存在 | 01 |
| Omniverse / Isaac Sim / PhysX 边界 | 01, 04 |
| extension 与包构建 | 02 |
| AppLauncher / SimulationApp / experience files | 03 |
| SimulationCfg / PhysxCfg / RenderCfg | 04 |
| batched articulation / zero-copy / lazy buffers | 05 |
| scene replication / USD namespace / collision filtering | 06 |
| RTX camera / Warp ray casting / rendering 成本 | 07 |
| manager-based / direct / direct marl 边界 | 08, 09, 10 |
| task registration / entry point / Hydra | 11 |
| backend abstraction / wrapper contracts | 12 |
| GPU throughput / memory / multi-GPU / GPU buffer failure | 13 |
| Mimic / Ray / Docker / export / deployment 边界 | 14 |
| migration / troubleshooting / API 阅读法 | 15, 99 |

## 推荐阅读顺序

### 第一轮：建立系统图

1. [01_isaaclab_positioning.md](./01_isaaclab_positioning.md)
2. [02_repo_structure_and_build.md](./02_repo_structure_and_build.md)
3. [03_launch_chain_and_runtime_entry.md](./03_launch_chain_and_runtime_entry.md)
4. [04_simulation_context_and_rendering.md](./04_simulation_context_and_rendering.md)

### 第二轮：建立 runtime 与数据流

5. [05_assets_and_articulation.md](./05_assets_and_articulation.md)
6. [06_scene_and_env_cloning.md](./06_scene_and_env_cloning.md)
7. [07_sensors_and_data_flow.md](./07_sensors_and_data_flow.md)

### 第三轮：建立环境与训练抽象边界

8. [08_task_workflows_manager_direct_marl.md](./08_task_workflows_manager_direct_marl.md)
9. [09_manager_based_env_and_managers.md](./09_manager_based_env_and_managers.md)
10. [10_direct_env_design.md](./10_direct_env_design.md)
11. [11_task_registration_config_and_gym_bridge.md](./11_task_registration_config_and_gym_bridge.md)
12. [12_rl_backends_and_training_scripts.md](./12_rl_backends_and_training_scripts.md)

### 第四轮：性能、规模化与外层系统

13. [13_mimic_and_imitation_pipeline.md](./13_mimic_and_imitation_pipeline.md)
14. [14_deployment_export_multi_gpu_ray_docker.md](./14_deployment_export_multi_gpu_ray_docker.md)
15. [15_migration_troubleshooting_and_api_reading.md](./15_migration_troubleshooting_and_api_reading.md)
16. [99_source_index_and_glossary.md](./99_source_index_and_glossary.md)

## 当前教程的阅读原则

- 先看系统边界，再看类和函数。
- 先看数据如何流动，再看 API 如何调用。
- 先看为什么要有某层抽象，再看该层抽象的配置与脚本入口。
- 命令和脚本只作为验证上下文，不是主角。

## 入口索引

- runtime 核心： [04_simulation_context_and_rendering.md](./04_simulation_context_and_rendering.md)
- batched 物理状态： [05_assets_and_articulation.md](./05_assets_and_articulation.md)
- 向量化 world builder： [06_scene_and_env_cloning.md](./06_scene_and_env_cloning.md)
- 感知与渲染管线： [07_sensors_and_data_flow.md](./07_sensors_and_data_flow.md)
- manager-based 主循环： [09_manager_based_env_and_managers.md](./09_manager_based_env_and_managers.md)
- wrapper 与训练后端边界： [12_rl_backends_and_training_scripts.md](./12_rl_backends_and_training_scripts.md)
- 术语与源码反查： [99_source_index_and_glossary.md](./99_source_index_and_glossary.md)
- 新版重要特性参考： [14_deployment_export_multi_gpu_ray_docker.md](./14_deployment_export_multi_gpu_ray_docker.md)、[15_migration_troubleshooting_and_api_reading.md](./15_migration_troubleshooting_and_api_reading.md)
