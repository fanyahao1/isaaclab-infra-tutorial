# 03 启动链路与运行时入口：脚本参数如何变成一个 IsaacLab 进程

## 本章目标

- 看清 IsaacLab 最常见的启动主线：命令行脚本 -> `AppLauncher` -> `SimulationApp` -> 后续框架层。
- 理解为什么几乎所有 standalone 脚本都先导入 `AppLauncher`，再导入真正的业务逻辑。
- 理解 IsaacLab 的“应用入口层”和“框架实现层”是如何分离的。

## 本章要回答的问题

- 为什么 `SimulationApp` 必须早于 `SimulationContext` 出现？
- 为什么脚本都采用“先启动 app，再导入真正逻辑”的两阶段模式？
- `AppLauncher` 解决的到底是参数解析，还是更深的 runtime 组织问题？

## 前置知识

- 已读 [02_repo_structure_and_build.md](./02_repo_structure_and_build.md)
- 知道 Python 脚本解析参数的基本方式

## 官方文档入口

- 教程入口： [docs/source/tutorials/index.rst](../docs/source/tutorials/index.rst)
- 启动示例： [docs/source/tutorials/00_sim/launch_app.rst](../docs/source/tutorials/00_sim/launch_app.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| `AppLauncher` 的职责定义 | [app_launcher.py](../source/isaaclab/isaaclab/app/app_launcher.py) | 43-61 | 类文档直接写了 env var、CLI、extension 加载顺序等职责 | 是启动链的中心 |
| `AppLauncher` 参数扩展接口 | [app_launcher.py](../source/isaaclab/isaaclab/app/app_launcher.py) | 179-229 | 解释为什么脚本都会先 `add_app_launcher_args` | 对应脚本侧调用模式 |
| 最小启动脚本 | [launch_app.py](../scripts/tutorials/00_sim/launch_app.py) | 19-40 | 展示“参数解析 -> AppLauncher -> app”最短路径 | 连接官方教程与源码 |
| 空场景脚本 | [create_empty.py](../scripts/tutorials/00_sim/create_empty.py) | 18-43 | 展示 App 启动后如何继续创建 SimulationContext | 是下一章入口 |
| RL 训练脚本的真实入口 | [scripts/reinforcement_learning/rsl_rl/train.py](../scripts/reinforcement_learning/rsl_rl/train.py) | 19-46 | 说明复杂脚本也遵循同一启动链 | 为 12 章埋伏笔 |

## 系统边界

这一章讨论的是 **应用启动边界**，不是仿真内部时间推进边界。

```text
AppLauncher / SimulationApp
  决定应用进程如何启动、加载哪些 experience、走什么 GUI/headless/camera 模式

SimulationContext
  决定 app 起来之后仿真如何被控制
```

因此它与 04 章的边界是：

- 03 章：应用如何被组织和加载
- 04 章：仿真 runtime 如何被推进和配置

## 运行时数据流

```text
shell command
  ->
argparse + env vars
  ->
AppLauncher resolves runtime mode
  ->
SimulationApp created with selected experience
  ->
Isaac Sim extensions loaded
  ->
business code imports env/sim/scene modules
  ->
SimulationContext / Env / Wrapper begin work
```

这里的关键不是 observation 或 action，而是 **加载顺序** 和 **依赖边界**。

## 构建主线

### 1. IsaacLab 脚本的共同前半段几乎是固定模板

你会在大量脚本里看到几乎同构的前半段：

1. 创建 `argparse.ArgumentParser`
2. 追加业务参数
3. 调 `AppLauncher.add_app_launcher_args(parser)`
4. `parse_args()`
5. `app_launcher = AppLauncher(args_cli)`
6. `simulation_app = app_launcher.app`
7. 之后才导入真正依赖 Omniverse runtime 的模块

这一模式在以下脚本里都能看到：

- [launch_app.py](../scripts/tutorials/00_sim/launch_app.py)
- [create_empty.py](../scripts/tutorials/00_sim/create_empty.py)
- [run_articulation.py](../scripts/tutorials/01_assets/run_articulation.py)
- [scripts/reinforcement_learning/rsl_rl/train.py](../scripts/reinforcement_learning/rsl_rl/train.py)
- [scripts/imitation_learning/isaaclab_mimic/generate_dataset.py](../scripts/imitation_learning/isaaclab_mimic/generate_dataset.py)

这说明启动链不是偶然写法，而是框架级模式。

### 2. 为什么 `AppLauncher` 要存在

从类文档看，`AppLauncher` 做的不是简单 `SimulationApp()` 包装，而是三类协调：

- 解析环境变量和 CLI 参数
- 决定 headless、livestream、camera、device、experience 等运行模式
- 处理某些 extension 的加载顺序，避免 runtime 层面的崩溃

也就是说，`AppLauncher` 的本质是：

```text
将“用户想怎么运行”解析成“Isaac Sim 应该如何被正确启动”
```

如果没有这一层，每个脚本都要自己处理：

- GUI / headless
- 是否启用 cameras
- 用哪个 GPU
- 该加载哪个 experience
- 远程流媒体相关设置

这会让所有脚本都带上大量重复且易错的运行时样板。

### 3. 启动链的真实形态

可以把常见启动流程画成下面这样：

```text
shell command
  ->
argparse parser
  ->
AppLauncher.add_app_launcher_args(...)
  ->
parse_args()
  ->
AppLauncher(args_cli)
  ->
resolve config from CLI/env vars
  ->
create SimulationApp
  ->
load Isaac Sim extensions
  ->
business code creates SimulationContext / Env / Wrappers
```

这条链里要特别注意一点：**`SimulationApp` 比 `SimulationContext` 更早出现。**

也就是说：

- `AppLauncher` 解决“应用进程如何启动”
- `SimulationContext` 解决“仿真如何被控制”

这两个层次不要混。

### 4. 为什么很多脚本把“真正逻辑”放到 `"""Rest everything follows."""` 之后

这不是风格问题，而是运行时边界问题。

像 `launch_app.py`、`create_empty.py`、`run_articulation.py` 都在拿到 `simulation_app` 之后，才导入：

- `isaaclab.sim`
- `isaaclab.assets`
- `isaaclab.scene`
- 其他可能触发 Isaac Sim runtime 依赖的模块

背后的原因很简单：很多底层功能要求 Isaac Sim app 已经起来，或者至少要求相应 runtime 环境已准备好。

因此最稳的顺序是：

```text
先启动 app
再使用依赖 app 的框架能力
```

### 5. 训练脚本与教程脚本的启动链其实是同一种东西

很多人第一次看训练脚本时，会觉得它和 tutorial 脚本不是一套系统。实际上不是。

例如 [scripts/reinforcement_learning/rsl_rl/train.py](../scripts/reinforcement_learning/rsl_rl/train.py) 前半段与 tutorial 几乎一致，只是多了：

- RL 相关 CLI
- Hydra 参数旁路
- video 参数导致 `enable_cameras = True`
- distributed 相关逻辑

但它的运行骨架仍然是：

1. 参数解析
2. `AppLauncher`
3. `SimulationApp`
4. 创建环境
5. 包装为训练后端需要的格式

所以你之后读训练脚本时，不要把它当成特殊世界；它只是同一启动链上的更复杂实例。

## 关联脚本 / 命令

```bash
./isaaclab.sh -p scripts/tutorials/00_sim/launch_app.py --headless
./isaaclab.sh -p scripts/tutorials/00_sim/create_empty.py
./isaaclab.sh -p scripts/reinforcement_learning/rsl_rl/train.py --task Isaac-Cartpole-v0 --headless
```

建议你把这三条命令当成同一条主线的三个层次：

- 只启动应用
- 启动后创建仿真
- 启动后创建仿真并进入训练工作流

## 设计思想与权衡

| 设计点 | 好处 | 代价 |
| --- | --- | --- |
| 用 `AppLauncher` 统一启动 | 脚本模板稳定，运行参数一致 | 需要先理解额外一层抽象 |
| 业务逻辑延后到 app 启动后 | 运行时更稳，减少初始化顺序问题 | 脚本看起来像分段式结构 |
| 启动参数统一走 CLI + env var | 自动化和批处理友好 | 参数来源的优先级需要额外理解 |

## 性能与代价模型

这一层的性能影响主要不在“每步更快”，而在于：

- 选择了什么 experience
- 是否启用了 cameras / livestream / viewport
- 是否让后续 runtime 多加载了昂贵的渲染或 GUI 路径

换句话说，03 章的性能含义是：

```text
启动配置决定后续 runtime 的可用能力和基础开销上界
```

## 常见误区

- 误区 1：`SimulationContext` 就是启动 IsaacLab 的第一步。
  不是，第一步通常是 `AppLauncher` 启动 `SimulationApp`。

- 误区 2：tutorial 脚本和训练脚本是两种不同系统。
  它们只是同一启动链在不同复杂度上的实例。

- 误区 3：`AppLauncher` 只是为了少写几行 argparse。
  实际上它还承担 runtime 配置决策和 extension 加载顺序协调。

## 本章小结

这一章要记住的核心句子是：

**IsaacLab 的 standalone 脚本几乎都遵循“先启动 app，再进入框架逻辑”的两阶段启动模式。**

下一章开始，我们就进入这个 app 启动之后最关键的第一层：`SimulationContext`。

## 延伸阅读

- [04_simulation_context_and_rendering.md](./04_simulation_context_and_rendering.md)
- [12_rl_backends_and_training_scripts.md](./12_rl_backends_and_training_scripts.md)
