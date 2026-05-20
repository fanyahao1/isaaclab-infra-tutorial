# 06 Scene 与环境克隆：IsaacLab 如何管理成百上千个并行世界

## 本章目标

- 理解 `InteractiveScene` 为什么存在。
- 理解环境克隆、`replicate_physics`、`env_origins`、collision filtering 等核心概念。
- 理解为什么 scene 管“共同世界组织”，但不直接管任务逻辑。

## 本章要回答的问题

- 为什么 `InteractiveScene` 不只是 scene container，而是 vectorized runtime builder？
- `replicate_physics`、namespace、collision filtering 分别在解决什么层次的问题？
- 为什么并行 env 通常表现为一个 stage 中的多份克隆，而不是多进程世界？

## 前置知识

- 已读 [05_assets_and_articulation.md](./05_assets_and_articulation.md)

## 官方文档入口

- 教程入口： [docs/source/tutorials/index.rst](../docs/source/tutorials/index.rst)
- 仓库结构中的 scene 语境： [repo_structure.rst](../docs/source/overview/developer-guide/repo_structure.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| `InteractiveScene` 类说明 | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) | 34-101 | 类文档解释了 scene 负责什么、不负责什么 | 是环境层之前的世界组织层 |
| scene 初始化与 clone 准备 | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) | 103-170 | 这里能看到 env path、cloner、replicate_physics 的分支 | 并行环境的核心 |
| clone 逻辑 | [interactive_scene.py](../source/isaaclab/isaaclab/scene/interactive_scene.py) | 171-210 | 展示环境复制的具体过程 | 连接多 env 并行训练 |
| 教程里的 declarative scene config | [create_scene.py](../scripts/tutorials/02_scene/create_scene.py) | 50-64 | 展示如何用配置类声明 scene | 连接 config 风格与 scene |
| 教程里的 scene 驱动主循环 | [create_scene.py](../scripts/tutorials/02_scene/create_scene.py) | 66-107 | 展示 `scene.write_data_to_sim()` / `scene.update()` | 说明 scene 是资产批处理层 |

## 系统边界

`InteractiveScene` 的边界在于：

```text
它负责构建和管理“并行世界”
但不负责定义 MDP 语义
```

因此它位于：

- `Articulation / Sensor / Terrain` 之上
- `ManagerBasedEnv / DirectRLEnv` 之下

它处理的是：

- 世界组织
- env namespace
- cloning
- common write/update/reset

而不是 reward / observation semantics 本身。

## 运行时数据流

```text
InteractiveSceneCfg
  ->
base env prim path + env namespaces generated
  ->
assets/sensors/terrain attached under env_0
  ->
cloner replicates env graph across env_i
  ->
env origins and collision filtering established
  ->
scene.write_data_to_sim() / scene.update(dt) service all cloned entities
```

## 构建主线

### 1. 为什么要有 `InteractiveScene`

如果没有 scene，最朴素的做法是：

- 手动创建地面、灯光、机器人、传感器
- 手动为每个 env 复制 prim
- 手动维护每个对象的引用
- 手动处理 collision filter 和 env origin

这样写一两个 demo 还可以，但一旦进入并行 RL 任务，维护成本会非常高。

`InteractiveScene` 的作用，就是把“一个由多类资产构成、可被批量复制的世界”组织起来。

### 2. 它负责什么，不负责什么

类文档里有一句非常关键的话：scene 只做共同操作，不做 task-specific 操作。

它负责：

- 根据 cfg 创建实体
- 按 env 数量复制环境
- 管理各类资产、sensor、terrain 的集合
- 提供 reset / write / update 这样的共同行为

它不负责：

- 计算 reward
- 计算 observation
- 应用 task-specific action 逻辑
- 决定终止条件

也就是说，scene 是 **world organization layer**，不是 MDP layer。

### 3. `replicate_physics` 的真正意义

`InteractiveScene` 初始化时最重要的分支之一就是 `replicate_physics`。

大意可以理解为：

- 如果所有 env 里的资产拓扑一致，可以使用更高效的复制方式
- 如果每个 env 可能有异构资产，就不能走同样的高性能复制路径

所以这不是一个“普通布尔开关”，而是：

```text
同质并行环境优化开关
```

它的含义既是性能层面的，也是结构层面的：

- `True` 更适合同构任务大规模并行
- `False` 更适合异构 env 或更灵活的环境构成

### 4. `env_origins` 和“并行世界坐标展开”

并行 env 并不是多个完全独立进程，而往往是在同一大世界坐标中被平铺展开。

这就是为什么脚本和 scene 都会涉及：

- `env_spacing`
- `env_origins`
- root state 写入时要加 origin offset

例如 [create_scene.py](../scripts/tutorials/02_scene/create_scene.py) 里就明确对 root state 加了 `scene.env_origins`。

这说明：

- 逻辑上你在看多个 environment
- 物理上它们往往是一个大 stage 里的多个克隆实例

### 5. scene 的读写协议

和资产层一样，scene 也有非常明确的协议：

- `scene.write_data_to_sim()`
- `sim.step()`
- `scene.update(dt)`

区别在于：

- 资产层管理单个或一类资产
- scene 层把多个资产的共同读写整合起来

这让 env 不需要逐个资产手工写，而可以通过 scene 做批处理式更新。

### 6. 为什么 scene 配置类很重要

[create_scene.py](../scripts/tutorials/02_scene/create_scene.py) 用 `InteractiveSceneCfg` 的子类来声明：

- ground
- lights
- articulation

这种写法的意义是：

- scene 变成可声明、可复用、可替换的配置对象
- env cfg 可以把 scene 作为一个可组合部分嵌入

这正是 IsaacLab 后面大量 manager-based task config 能够大规模复用的原因之一。

## 关联脚本 / 命令

```bash
./isaaclab.sh -p scripts/tutorials/02_scene/create_scene.py --num_envs 32
```

## 设计思想与权衡

| 设计点 | 好处 | 代价 |
| --- | --- | --- |
| scene 独立成层 | 世界组织与任务逻辑解耦 | 阅读链路更长 |
| env cloning 内建 | 并行环境更易管理 | 需要理解坐标复制与 collision 过滤 |
| `replicate_physics` 分支化 | 同构任务性能更好 | 异构任务需要更仔细配置 |

## 性能与代价模型

scene 层的性能收益来自：

- 同构 env 的批量复制
- 统一的 common write/update phase
- 明确的 collision filtering 与 namespace 约束

scene 层的代价来自：

- 对 USD namespace 和 clone 机制的理解门槛
- `replicate_physics=False` 时更高的启动与组织成本
- 当场景异构时，复制优化空间显著缩小

## 常见误区

- 误区 1：scene 就是 env。
  scene 是 env 的下层世界组织器，不包含完整 MDP 逻辑。

- 误区 2：并行 env 是多个完全隔离进程。
  在 IsaacLab 中，常见实现是一个 stage 中复制多个 env 实例。

- 误区 3：`replicate_physics=True` 永远更好。
  它只适合同构环境假设成立时。

## 本章小结

`InteractiveScene` 是 IsaacLab 用来承载“多资产、多环境、可复制世界”的基础层。它让上层 env 可以专注在交互与 MDP，而不必亲自管理大规模世界复制细节。

## 延伸阅读

- [07_sensors_and_data_flow.md](./07_sensors_and_data_flow.md)
- [09_manager_based_env_and_managers.md](./09_manager_based_env_and_managers.md)
