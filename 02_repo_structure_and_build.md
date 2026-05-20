# 02 仓库结构与构建：IsaacLab 不是一个包，而是一组运行时扩展

## 本章目标

- 理解 IsaacLab 仓库如何同时服务 extension、standalone scripts、正式文档三条构建线。
- 理解 `extension.toml`、`setup.py`、`pyproject.toml` 各自声明了什么层级的事实。
- 理解为什么 IsaacLab 必须被组织成多个 extension，而不是一个巨型 Python 包。

## 本章要回答的问题

- `source/isaaclab`、`source/isaaclab_assets`、`source/isaaclab_tasks`、`source/isaaclab_rl`、`source/isaaclab_mimic` 为什么必须拆开？
- Kit extension 元数据、Python 包安装信息、仓库级开发工具配置之间是什么关系？
- `scripts/` 与 `source/` 为什么是“应用层”和“能力层”的关系，而不是主从仓库关系？

## 官方文档入口

- 仓库结构： [repo_structure.rst](../docs/source/overview/developer-guide/repo_structure.rst)
- 文档构建： [docs/README.md](../docs/README.md)
- 参考架构： [reference_architecture/index.rst](../docs/source/refs/reference_architecture/index.rst)

## 源码锚点表

| 知识点 | 文件跳转 | 关键行号 | 为什么看这里 | 与前后章节关系 |
| --- | --- | --- | --- | --- |
| extension 体系在文档中的定义 | [repo_structure.rst](../docs/source/overview/developer-guide/repo_structure.rst) | 35-52 | 官方明确说明 IsaacLab 由 extensions 组成 | 是本章总纲 |
| standalone scripts 的角色 | [repo_structure.rst](../docs/source/overview/developer-guide/repo_structure.rst) | 55-69 | 明确 `scripts/` 是应用层，不是核心实现层 | 连接 03 章 |
| core extension 元数据 | [source/isaaclab/config/extension.toml](../source/isaaclab/config/extension.toml) | 1-39 | 显示 Kit extension 的 package/reload/module 声明 | 是 runtime 扩展层事实 |
| Python 安装脚本 | [source/isaaclab/setup.py](../source/isaaclab/setup.py) | 14-75 | 说明 extension 元数据如何被转译为 Python 包安装信息 | 是构建桥接核心 |
| 仓库级开发配置 | [pyproject.toml](../pyproject.toml) | 1-62 | isort / pyright 等全仓规则定义在这里 | 说明 repo 是开发工作区 |
| 文档构建系统 | [docs/README.md](../docs/README.md) | 1-46 | 说明文档是正式发布资产，不是零散 Markdown | 连接知识组织层 |
| 核心包版本载入 | [source/isaaclab/isaaclab/__init__.py](../source/isaaclab/isaaclab/__init__.py) | 1-19 | 说明运行时包版本来自 extension metadata | 连接 runtime 与 packaging |
| 安装模式差异 | [docs/source/setup/installation/index.rst](../docs/source/setup/installation/index.rst) | 41-57 | 解释 repo clone 与 pip 安装为什么语义不同 | 说明为何教程必须以 repo 视角组织 |

## 系统边界

IsaacLab 的仓库结构至少同时服务三类构建目标：

```text
1. Kit / Omniverse extension runtime
2. Python package installation and dependency resolution
3. Standalone application scripts and documentation publishing
```

因此不能用单一“Python 项目”视角理解它。更准确的结构是：

```text
source/
  -> runtime capabilities grouped as extensions
scripts/
  -> standalone apps orchestrating those capabilities
docs/
  -> published knowledge and reference structure
```

## 运行时数据流

从构建角度看，IsaacLab 的一个典型能力从声明到被执行，大致经历：

```text
extension.toml
  ->
setup.py packages extension as installable Python module
  ->
source/<ext>/<module> provides runtime classes
  ->
scripts import those classes after app startup
  ->
docs explain how those layers are intended to interact
```

也就是说，构建元数据、源码、脚本、文档并不是平行碎片，而是同一系统的四个投影。

## 构建主线

### 1. 为什么是多个 extension

当前仓库最重要的五个 extension 分工很明确：

- `isaaclab`：runtime core
- `isaaclab_assets`：资产定义
- `isaaclab_tasks`：任务注册与配置
- `isaaclab_rl`：训练库桥接
- `isaaclab_mimic`：示教与数据生成

这不是“按目录喜好拆分”，而是按系统边界拆分：

- runtime core 不应依赖某个具体任务族
- 任务定义不应反向污染 core 抽象
- RL backend 桥接不应内嵌进 env runtime
- Mimic 工作流不应挤进 RL extension

这种拆分直接提高了：

- 职责清晰度
- 可维护性
- 依赖边界稳定性
- 用户二次组合能力

### 2. `extension.toml` 与 `setup.py` 分别在说什么

`extension.toml` 主要描述的是 Kit / extension 世界里的事实：

- 标题、描述、版本、关键词
- pip requirements
- 可加载 Python module
- reloadability

`setup.py` 则做另一件事：把 extension 元数据和 Python 依赖组装成可以安装的 Python 包。

因此二者关系不是替代，而是：

```text
extension.toml = runtime extension identity
setup.py       = Python packaging bridge
```

IsaacLab 之所以保留两层，是因为它既是 Omniverse/Kit 世界中的 extension，又是 Python 开发者世界中的可安装模块。

### 3. `pyproject.toml` 为什么在仓库根，而不是各子包内部

因为它服务的是“仓库级开发工作区”，而不是单个 extension 的运行时声明。

这里定义的内容像：

- `isort`
- `pyright`
- import sections
- 全仓类型检查与格式化规则

这说明 IsaacLab 的推荐开发视角是：

```text
repo workspace first
site-packages consumer second
```

这与安装文档中“推荐 clone repo”的说法完全一致。

### 4. `scripts/` 不是“代码示例目录”

仓库结构文档把它们叫 standalone applications，这很重要。

这意味着：

- `source/` 提供能力
- `scripts/` 组织能力的调用方式
- `scripts/` 的训练、推理、工具、教程都是应用工作流实例

因此当你想理解系统构建思想时，必须先读 `source/` 的边界，再回头看 `scripts/` 如何消费这些边界。

### 5. docs 也是构建系统的一部分

`docs/README.md` 表明官方文档用 Sphinx/book theme 构建，还支持 current-docs 与 multi-docs。

这意味着：

- 文档不只是开发笔记
- 文档结构本身表达了官方允许用户如何理解系统
- 文档的章节树，实际上是系统“公开语义结构”的一部分

这也是为什么本教程在深度化重写时必须显式对齐：

- `ecosystem`
- `reference_architecture`
- `task_workflows`
- `api`

而不能只看脚本名。

## 设计思想与权衡

| 设计点 | 收益 | 代价 |
| --- | --- | --- |
| 多 extension 分层 | 系统边界稳定，职责清晰 | 上手时上下文切换更多 |
| extension metadata 与 Python packaging 并存 | 兼容 Kit runtime 与 Python 开发生态 | 构建链更复杂 |
| repo 作为首要开发单位 | 适合源码调试、扩展与统一开发规则 | 安装心智比单包工程更复杂 |
| standalone apps 独立成层 | 工作流清楚，不污染 core | 新手容易误以为脚本层就是系统本体 |

## 性能与代价模型

从构建层面看，IsaacLab 的核心代价不是运行时算力，而是“系统组织复杂度”：

- 要同时兼容 Kit/Omniverse 扩展语义
- 要兼容 Python 包和依赖管理
- 要服务训练脚本、工具脚本、文档发布

但这种结构性成本换来的，是一个可以在更大范围内复用和演进的框架层，而不是一次性的训练工程。

## 常见误区

- 误区 1：`source/isaaclab_tasks` 就是系统主体。
  它只是任务层，核心 runtime 在 `source/isaaclab/isaaclab`。

- 误区 2：`setup.py` 就完整描述了 IsaacLab 的构建方式。
  实际上还要同时看 `extension.toml`、`pyproject.toml` 和 `docs/`。

- 误区 3：`scripts/` 是核心实现的“简写版”。
  它们是应用入口层，核心抽象在 `source/`。

## 本章小结

IsaacLab 的仓库不是普通 Python 工程，而是一个同时服务 Kit extension runtime、Python packaging、standalone apps 和正式文档发布的多层构建系统。

## 延伸阅读

- [03_launch_chain_and_runtime_entry.md](./03_launch_chain_and_runtime_entry.md)
- [04_simulation_context_and_rendering.md](./04_simulation_context_and_rendering.md)
- [11_task_registration_config_and_gym_bridge.md](./11_task_registration_config_and_gym_bridge.md)
