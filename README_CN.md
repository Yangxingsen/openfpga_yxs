# OpenFPGA 中文指南 <img src="./docs/source/overview/figures/OpenFPGA_logo.png" width="200" align="right">

[![Test](https://github.com/lnis-uofu/OpenFPGA/actions/workflows/build.yml/badge.svg)](https://github.com/lnis-uofu/OpenFPGA/actions/workflows/build.yml)
[![Cell Library Tests](https://github.com/lnis-uofu/OpenFPGA/actions/workflows/cell_lib_test.yml/badge.svg)](https://github.com/lnis-uofu/OpenFPGA/actions/workflows/cell_lib_test.yml)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)
[![Documentation Status](https://readthedocs.org/projects/openfpga/badge/?version=master)](https://openfpga.readthedocs.io/en/master/?badge=master)

版本信息：见 [`VERSION.md`](VERSION.md)

## 项目简介

OpenFPGA 是**首个具有硅验证的开源 FPGA IP 生成器框架**，支持高度可定制的 FPGA 架构。OpenFPGA 为定制化 FPGA 提供完整的 EDA 支持，包括从 Verilog 到比特流的生成以及自测试验证。OpenFPGA 通过敏捷原型开发方法和不断演进的 EDA 工具，为芯片设计师和研究人员打开了 FPGA 技术和 EDA 技术民主化的大门。

> [!TIP]
> 如果这是您第一次接触 OpenFPGA，我们强烈建议您观看 [OpenFPGA 介绍视频](https://youtu.be/ocODUGcYGqo)

OpenFPGA 工具的快速概览可以在[**这里**](https://openfpga.readthedocs.io/en/master/tutorials/getting_started/tools/)找到。
我们还建议潜在用户在编译前查看[**技术能力总结**](https://openfpga.readthedocs.io/en/master/overview/tech_highlights/#)。

> [!TIP]
> 在寻求帮助之前，请查看[常见问题解答](https://github.com/lnis-uofu/OpenFPGA/discussions/937)

## 快速开始

### 系统要求

OpenFPGA 在以下操作系统上持续测试：
- Ubuntu 22.04
- Ubuntu 24.04
- CentOS 9

社区用户还在以下系统上成功测试：
- CentOS 7.8/7.9/8
- Ubuntu 18.04/20.04/21.04

**编译器要求：**
- GCC/G++ >= 11 或 Clang >= 17
- CMake >= 3.16（推荐 3.12+ 用于 GUI 支持）
- Python 3

**可选依赖：**
- SWIG 3.0+（用于 Tcl/Python 接口）
- TCL（用于 SWIG 接口）
- GTK-3（用于 VPR GUI）

### 编译安装

> [!NOTE]
> 编译教程视频可以在[这里](https://youtu.be/F9sMRmDewM0)找到

#### 基本编译步骤

```bash
# 克隆仓库
git clone https://github.com/lnis-uofu/OpenFPGA.git
cd OpenFPGA

# 初始化并更新所有子模块
make checkout

# 编译（推荐使用 -j 参数加速编译）
make all -j8
```

#### 快速验证编译

编译完成后，可以运行以下命令快速验证工具是否正确编译：

```bash
python3 openfpga_flow/scripts/run_fpga_task.py compilation_verification --debug --show_thread_logs
```

#### 高级编译选项

**调试模式编译：**
```bash
make BUILD_TYPE=debug
```

**自定义 CMake 选项：**
```bash
# 禁用 Yosys 构建
make CMAKE_FLAGS="-DOPENFPGA_WITH_YOSYS=OFF"

# 启用 VPR GUI
make CMAKE_FLAGS="-DVPR_USE_EZGL=on"

# 禁用测试构建
make CMAKE_FLAGS="-DOPENFPGA_WITH_TEST=OFF"
```

**查看所有可用构建目标：**
```bash
make help
```

**创建安装包：**
```bash
# 创建默认安装包（STGZ 格式）
make installer

# 创建 DEB 包
make installer INSTALLER_TYPE=DEB

# 创建带 GUI 的安装包
make installer INSTALLER_TYPE=IFW
```

### 使用 Docker

如果您不想在本地编译，可以使用预构建的 Docker 镜像：

```bash
# 拉取 Docker 镜像
docker pull ghcr.io/lnis-uofu/openfpga-master:latest

# 运行容器
docker run -it ghcr.io/lnis-uofu/openfpga-master:latest
```

## 核心功能

### 工具链组件

OpenFPGA 集成了以下核心工具：

1. **Yosys**：开源综合工具，将 Verilog/SystemVerilog 转换为网表
2. **VPR (Versatile Place and Route)**：FPGA 布局布线工具
3. **OpenFPGA 核心**：
   - FPGA 架构生成器
   - 比特流生成器
   - Verilog/SPICE 网表生成器
   - SDC 时序约束生成器
   - 验证框架

### 主要特性

- **高度可定制的 FPGA 架构**：支持自定义查找表（LUT）大小、布线架构、硬核模块等
- **完整的设计流程**：从 RTL 到比特流的一站式解决方案
- **自动验证**：生成测试平台和验证脚本
- **多种输出格式**：Verilog、SPICE、比特流、SDC 约束
- **硅验证支持**：已在多个工艺节点上流片验证

## 使用指南

### 工作流脚本

OpenFPGA 提供了便捷的 Shell 函数来简化常见操作。首先加载环境：

```bash
source openfpga.sh
```

#### 任务管理

```bash
# 列出所有可用任务
list-tasks

# 运行指定任务
run-task <task_name>

# 重新运行任务（清除之前的运行结果）
rerun-task <task_name>

# 清除所有任务的运行结果
clear-task-run <task_name>

# 切换到任务目录
goto-task <task_name>

# 创建新任务（基于模板）
create-task <new_task_name> <template_name>
```

#### 可用的任务模板

- `fabric_netlist_gen`：FPGA 结构网表生成
- `fabric_verification`：FPGA 结构验证
- `frac-lut-arch-explore`：分数 LUT 架构探索
- `vtr_benchmarks`：VTR 基准测试

#### 运行流程

```bash
# 运行完整的 FPGA 流程
run-flow <flow_config>

# 使用 ModelSim 进行仿真验证
run-modelsim <task_name>

# 运行任务并使用 ModelSim 验证
run-task-with-modelsim <task_name> --maxthreads <num_threads>
```

### 项目结构

```
OpenFPGA/
├── openfpga/                    # OpenFPGA 核心源代码
│   └── src/                     # 源代码目录
│       ├── base/                # 基础数据结构
│       ├── fabric/              # FPGA 结构生成
│       ├── fpga_bitstream/      # 比特流生成
│       ├── fpga_verilog/        # Verilog 网表生成
│       ├── fpga_spice/          # SPICE 网表生成
│       └── fpga_sdc/            # SDC 约束生成
├── libs/                        # 独立库模块
│   ├── libarchopenfpga/         # FPGA 架构解析
│   ├── libfpgabitstream/        # 比特流数据结构
│   ├── libopenfpgashell/        # Shell 命令接口
│   └── ...                      # 其他专用库
├── openfpga_flow/               # 工作流和配置
│   ├── scripts/                 # Python 脚本
│   ├── tasks/                   # 预定义任务
│   ├── benchmarks/              # 测试基准电路
│   ├── openfpga_arch/           # FPGA 架构 XML
│   ├── vpr_arch/                # VPR 架构文件
│   └── openfpga_shell_scripts/  # Shell 脚本示例
├── vtr-verilog-to-routing/      # VTR 工具套件（子模块）
├── yosys/                       # Yosys 综合工具（子模块）
└── yosys-slang/                 # Yosys Slang 插件（子模块）
```

### 典型工作流程

1. **定义 FPGA 架构**：创建或修改 XML 架构文件（`openfpga_flow/openfpga_arch/`）
2. **准备设计**：准备 Verilog/SystemVerilog 设计文件
3. **配置任务**：创建任务配置文件（`task.conf`）
4. **运行流程**：使用 `run-task` 执行完整流程
5. **分析结果**：查看生成的网表、比特流和报告

### 示例：运行基本任务

```bash
# 加载环境
source openfpga.sh

# 运行一个简单的验证任务
run-task basic_tests/full_testbench/configuration_chain

# 查看结果
goto-task basic_tests/full_testbench/configuration_chain
```

## 开发指南

### 代码风格

OpenFPGA 使用自动化工具确保代码风格一致：

```bash
# 格式化 C++ 代码（使用 clang-format-14）
make format-cpp

# 格式化 XML 文件（使用 xmllint）
make format-xml

# 格式化 Python 代码（使用 black）
make format-py

# 格式化所有代码
make format-all
```

### 运行测试

```bash
# 运行单元测试
cd build
make test

# 运行回归测试
run-regression-local
```

### 贡献代码

如果您想为 OpenFPGA 做出贡献，请阅读[贡献者指南](https://openfpga.readthedocs.io/en/master/dev_manual/contributor_guide/)。

主要步骤：
1. Fork 仓库
2. 创建功能分支
3. 编写代码并确保通过测试
4. 运行代码格式化工具
5. 提交 Pull Request

## 文档资源

### 官方文档

OpenFPGA 的[完整文档](https://openfpga.readthedocs.io/en/master/)包括：
- 入门教程
- 设计流程说明
- 工具选项参考
- API 文档
- 架构规范

### 教程

您可以在[教程页面](https://openfpga.readthedocs.io/en/master/tutorials/)找到一系列教程，帮助您：
- 熟悉工具
- 创建自定义 FPGA 架构
- 运行设计流程
- 进行性能优化

### 视频资源

- [OpenFPGA 介绍](https://youtu.be/ocODUGcYGqo)
- [如何编译](https://youtu.be/F9sMRmDewM0)

## 常见问题

### 编译问题

**Q: 编译时出现 "gcc version too old" 错误**
A: OpenFPGA 需要 GCC >= 11。在 Ubuntu 上可以使用：
```bash
sudo apt install gcc-11 g++-11
export CC=gcc-11
export CXX=g++-11
```

**Q: 子模块未正确初始化**
A: 运行 `make checkout` 确保所有子模块都已初始化和更新。

**Q: CMake 找不到依赖**
A: 确保安装了所有必需的依赖。详细的依赖列表请参考[编译指南](https://openfpga.readthedocs.io/en/master/tutorials/getting_started/compile/)。

### 使用问题

**Q: 如何创建自定义 FPGA 架构？**
A: 参考 `openfpga_flow/openfpga_arch/` 中的示例 XML 文件，并查看[架构文档](https://openfpga.readthedocs.io/en/master/)。

**Q: 任务运行失败怎么办？**
A: 使用 `--debug --show_thread_logs` 选项查看详细日志：
```bash
run-task <task_name> --debug --show_thread_logs
```

**Q: 如何添加自定义基准电路？**
A: 将 Verilog 文件放入 `openfpga_flow/benchmarks/` 目录，并在任务配置中引用。

## 版本兼容性

如果您使用的是旧版本的 OpenFPGA 并希望迁移到最新版本，请查看[向后兼容性指南](https://openfpga.readthedocs.io/en/master/dev_manual/back_compatible/)。

## 许可证

所有代码均采用 MIT 许可证，子模块（如 VTR、Yosys 和 Yosys-plugin）除外，它们按照各自的（宽松）条款分发。详情请参阅各自的完整许可证。

## 引用

如果您在研究中使用 OpenFPGA，请引用以下论文：

X. Tang, E. Giacomin, B. Chauviere, A. Alacchi and P. -E. Gaillardon, "OpenFPGA: An Open-Source Framework for Agile Prototyping Customizable FPGAs," in IEEE Micro, vol. 40, no. 4, pp. 41-48, 1 July-Aug. 2020, doi: 10.1109/MM.2020.2995854.

BibTeX:
```bibtex
@ARTICLE{9098028,
  author={Tang, Xifan and Giacomin, Edouard and Chauviere, Baudouin and Alacchi, Aurélien and Gaillardon, Pierre-Emmanuel},
  journal={IEEE Micro},
  title={OpenFPGA: An Open-Source Framework for Agile Prototyping Customizable FPGAs},
  year={2020},
  volume={40},
  number={4},
  pages={41-48},
  doi={10.1109/MM.2020.2995854}
}
```

更多相关论文列表可以在[这里](https://openfpga.readthedocs.io/en/master/appendix/reference/)找到。

## 社区与支持

- **GitHub Issues**：报告 bug 或请求新功能
- **GitHub Discussions**：提问和讨论
- **文档**：https://openfpga.readthedocs.io/
- **常见问题**：https://github.com/lnis-uofu/OpenFPGA/discussions/937

## 致谢

OpenFPGA 项目由犹他大学 LNIS 实验室开发和维护，感谢所有贡献者和社区成员的支持。

---

**开始使用 OpenFPGA，探索定制化 FPGA 设计的无限可能！**
