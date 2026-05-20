# 14 外层工作流附录：Mimic、Ray、Docker、导出与部署和 Core 的边界

## 本章目标

- 把当前仓库中与 Core 运行时相邻、但不属于主线构建逻辑的工作流归档整理。
- 说明 Mimic、Ray、Docker、policy export/deployment 与 Core 的边界，而不是把它们扩写成新的主线。

## 本章要回答的问题

- 哪些能力属于 IsaacLab Core 主线，哪些属于建立在其上的外层工作流？
- 为什么 Mimic、Ray、Docker、policy export 都很重要，但不应该挤占 runtime/physics/scene/sensor/env 主线？

## 官方文档入口

- Mimic / teleop： [teleop_imitation.rst](../docs/source/overview/teleop_imitation.rst)
- Ray： [ray.rst](../docs/source/features/ray.rst)
- Deployment： [deployment/index.rst](../docs/source/deployment/index.rst)
- Policy deployment： [policy_deployment/index.rst](../docs/source/policy_deployment/index.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| Mimic 工作流入口 | [teleop_imitation.rst](../docs/source/overview/teleop_imitation.rst) | 92-160 | 展示示教采集、标注、生成、训练的链路 | 属于 env 之上的数据工作流 |
| Mimic 生成器核心 | [data_generator.py](../source/isaaclab_mimic/isaaclab_mimic/datagen/data_generator.py) | 130-178 | 说明它建立在 env/runtime 之上 | 对应外层 extension |
| Ray 的工作流定位 | [ray.rst](../docs/source/features/ray.rst) | 23-47 | 明确 Ray 解决的是 job dispatch 与 tuning | 不属于 core runtime |
| Deployment 索引 | [deployment/index.rst](../docs/source/deployment/index.rst) | 1-22 | 说明容器与部署属于运行组织层 | 不属于 core env/runtime |
| Policy deployment 索引 | [policy_deployment/index.rst](../docs/source/policy_deployment/index.rst) | 1-11 | 说明导出与落地位于训练后链路 | 对应模型出站 |
| play 脚本导出逻辑 | [play.py](../scripts/reinforcement_learning/rsl_rl/play.py) | 130-135 | 展示 JIT/ONNX 导出点 | 属于 core 之后的 artifact path |

## 系统边界

这一章涉及的能力都很重要，但它们不属于 IsaacLab Core 主线本身。

更准确的层次是：

```text
Core 主线
  runtime / physics / scene / asset / sensor / env / registry / wrapper

外层工作流
  mimic data generation
  distributed job orchestration
  containerization
  checkpoint export and deployment
```

它们依赖 Core，但不定义 Core。

## 运行时数据流

```text
Core runtime
  ->
task/env execution
  ->
training or data generation workflow
  ->
checkpoint / dataset / logs / exported model
  ->
deployment or orchestration systems
```

这意味着：

- Mimic 消费 env/runtime 产生数据
- Ray 调度很多训练脚本实例
- Docker 打包整个运行环境
- policy deployment 消费训练产物

## 构建主线

### 1. Mimic：建立在 env/runtime 之上的数据工作流

Mimic 的重点是：

- 人类示教
- subtasks 结构化
- 数据生成与扩增

它依赖：

- scene
- sensor
- env reset/step
- action interface

所以它是 Core 的消费者，不是 Core 的定义者。

### 2. Ray：建立在训练脚本之上的 job orchestration

Ray 的价值在于：

- 批量派发实验
- 调参与资源隔离
- 本地与远端统一组织

它位于：

```text
training scripts 之上
cluster / resource orchestration 之下
```

因此研究 Ray 之前，应该先把 env / wrapper / backend contract 看懂。

### 3. Docker：打包运行环境，而不是重定义架构

Docker 解决的是：

- 可复现依赖
- 跨机器部署
- 远程运行环境复制

它不会改变：

- env step 语义
- physics pipeline
- scene abstraction

因此它是交付层而不是系统抽象层。

### 4. export / deployment：Core 的出站点

`play.py` 中的导出逻辑说明，JIT/ONNX 是训练产物的出站形式。

这意味着 deployment 关注的是：

- 模型输入输出契约能否稳定导出
- 推理 runtime 是否兼容
- 训练时 observation contract 是否在部署时可还原

这些都建立在前面 Core 主线已经稳定的前提下。

## 设计思想与权衡

| 外层工作流 | 价值 | 为什么不放主线中心 |
| --- | --- | --- |
| Mimic | 扩展到示教与数据生成 | 它依赖 env/runtime，而不定义 env/runtime |
| Ray | 扩展到多实验调度与调参 | 它组织训练脚本，不定义训练桥接契约 |
| Docker | 扩展到环境复制与部署 | 它打包系统，不重写系统边界 |
| Export / deployment | 扩展到模型落地 | 它消费训练结果，不定义训练数据平面 |

## 性能与代价模型

这些外层工作流的代价主要来自：

- 更多系统层次
- 更多部署依赖
- 更长的 artifact path

而不是来自对 Core runtime 逻辑的重新设计。

## 常见误区

- 误区 1：Ray、Docker、Mimic 也属于 IsaacLab Core。
  它们是依赖 Core 的上层工作流。

- 误区 2：理解部署导出就等于理解 IsaacLab 架构。
  部署看的是输出边界，不是内部构建逻辑。

- 误区 3：Mimic 比 runtime/scene/sensor 更接近“高级理解”。
  实际上不把底层 runtime 吃透，很难真正理解 Mimic 在消费什么。

## 本章小结

Mimic、Ray、Docker、policy export/deployment 都是 IsaacLab 体系里重要的外层能力，但它们应被理解为 Core runtime 的消费者和扩展面，而不是主教程的结构核心。

## 延伸阅读

- [13_mimic_and_imitation_pipeline.md](./13_mimic_and_imitation_pipeline.md)
- [15_migration_troubleshooting_and_api_reading.md](./15_migration_troubleshooting_and_api_reading.md)
