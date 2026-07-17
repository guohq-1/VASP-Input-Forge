# VASP Input Handbook

**A Markdown-first handbook for building and reviewing reliable VASP input files.**

**一套用于构建和检查可靠 VASP 输入文件的 Markdown 优先手册。**


---

## Overview | 项目简介

VASP Input Handbook organizes practical VASP input knowledge into readable, reusable, and version-controllable Markdown documents.

It provides guidance for preparing and reviewing:

* `POSCAR`
* `POTCAR`
* `INCAR`
* `KPOINTS` or `KSPACING`

VASP Input Handbook 将 VASP 输入文件相关的实践经验整理为便于阅读、复用和版本管理的 Markdown 文档。

本项目主要用于指导以下文件的准备与检查：

* `POSCAR`
* `POTCAR`
* `INCAR`
* `KPOINTS` 或 `KSPACING`

> This repository is currently a documentation and knowledge-base project. It is not yet an automatic input generator or executable validation tool.
>
> 本仓库当前是一个文档与知识库项目，尚不是自动输入生成器或可执行验证工具。

---

## What It Covers | 主要内容

The handbook includes input-design guidance for:

* Static calculations
* Ionic and cell relaxation
* DOS and band structures
* Bader analysis preparation
* Work-function calculations
* Finite-difference phonons
* AIMD
* NEB, VTST CI-NEB, and Improved Dimer Method
* Spin polarization and magnetic initialization
* DFT+U, dispersion corrections, charged systems, dipole corrections, and VASPsol++
* Restart settings using `WAVECAR` and `CHGCAR`
* Convergence tests, input checks, and legacy-input migration

手册涵盖：

* 静态计算
* 离子弛豫与晶胞优化
* 态密度与能带结构
* Bader 分析准备
* 功函数计算
* 有限差分声子
* AIMD
* NEB、VTST CI-NEB 与 Improved Dimer Method
* 自旋极化与初始磁矩
* DFT+U、色散修正、带电体系、偶极修正及 VASPsol++
* 基于 `WAVECAR` 和 `CHGCAR` 的续算设置
* 收敛测试、输入检查与旧版输入迁移

---

## Markdown-First Design | Markdown 优先设计

The handbook is built with Markdown (`.md`) files so that its technical content remains:

* Human-readable
* Easy to edit and review
* Traceable through Git history
* Suitable for bilingual maintenance
* Reusable by documentation systems and knowledge tools

本手册使用 Markdown（`.md`）文件构建，使技术内容具备以下特点：

* 便于人类阅读
* 便于编辑和审查
* 可通过 Git 追踪修改历史
* 适合维护中英文版本
* 便于文档系统和知识工具复用

Markdown is the explanatory source of the project. Future structured rules may be derived from it, but the handbook should remain understandable without requiring additional software.

Markdown 是本项目的解释性知识来源。未来可从中提取结构化规则，但手册本身应始终保持独立可读。

---

## Skill-Ready Knowledge Base | 面向 Skill 的知识库

The project is designed to provide a foundation for future scientific Skills, AI agents, and VASP workflow tools.

Possible future applications include:

* Task-aware `INCAR` recommendations
* Input consistency and conflict checking
* VASP version compatibility warnings
* Calculation-directory review
* Preflight checklist generation
* Parameter explanations with traceable rules
* Integration with scientific-agent workflows

本项目可作为后续科研 Skill、AI 智能体和 VASP 工作流工具的知识基础，包括：

* 根据计算任务推荐 `INCAR` 设置
* 检查输入一致性与参数冲突
* 提供 VASP 版本兼容性提醒
* 审查已有计算目录
* 生成计算前检查清单
* 基于可追溯规则解释参数
* 集成科研智能体工作流

The intended development path is:

```text
Markdown handbook
        ↓
Standardized technical sections
        ↓
Structured YAML or JSON rules
        ↓
Validator, linter, or reusable Skill
```

计划中的开发路径为：

```text
Markdown 手册
      ↓
标准化技术章节
      ↓
YAML 或 JSON 结构化规则
      ↓
验证器、检查工具或可复用 Skill
```

Future automation should prioritize **traceability, explainability, and validation**, rather than unrestricted input generation.

后续自动化开发应优先保证**可追溯性、可解释性和可验证性**，而不是进行缺少约束的输入生成。

---

## Basic Usage | 基本使用方法

1. Open the handbook in your preferred language.
2. Define the calculation task, system type, VASP version, functional, and PAW datasets.
3. Select one primary calculation task.
4. Add only the physical-model modules required by the system.
5. Check file consistency and run convergence tests.
6. Review the final input before submitting the calculation.

使用步骤：

1. 阅读对应语言版本的手册。
2. 明确计算任务、体系类型、VASP 版本、泛函和 PAW 数据集。
3. 选择一个主要计算任务。
4. 仅添加体系实际需要的物理模型模块。
5. 检查文件一致性并完成收敛测试。
6. 提交计算前再次审查全部输入。

A recommended input design is:

```text
common electronic settings
+ one primary task
+ required physical-model modules
+ startup and output settings
+ tested performance settings
```

推荐的输入组织方式为：

```text
通用电子结构设置
+ 一个主要计算任务
+ 必要的物理模型模块
+ 启动与输出设置
+ 经测试的性能参数
```

---

## Important Notice | 重要说明

All examples are **input skeletons**, not universal production-ready templates.

Every setting must be checked against:

* The physical system
* The target observable
* The installed VASP version
* The selected PAW datasets
* Convergence-test results
* Available computing resources
  
* check_inputs.py is from https://github.com/JCLiuGroup/AI-Computational-Chemist


所有示例均为**输入骨架**，不是可以无条件用于正式计算的通用模板。

所有设置都必须结合以下条件重新确认：

* 具体物理体系
* 目标物理量
* 已安装的 VASP 版本
* 所选 PAW 数据集
* 收敛测试结果
* 实际计算资源

* check_inputs.py脚本来源于https://github.com/JCLiuGroup/AI-Computational-Chemist

---

## Project Scope | 项目边界

This repository does not:

* Distribute VASP
* Include or redistribute `POTCAR` files
* Replace the official VASP documentation
* Guarantee the correctness of a computational model
* Guarantee that examples are ready for production calculations
* Fully cover every advanced electronic-structure method

本仓库不会：

* 分发 VASP 软件
* 包含或传播 `POTCAR` 文件
* 替代 VASP 官方文档
* 自动保证计算模型正确
* 保证示例可直接用于正式计算
* 完整覆盖所有高级电子结构方法

`POTCAR` and PAW datasets must be obtained from an authorized VASP distribution.

`POTCAR` 和 PAW 数据集必须从获得合法授权的 VASP 发行版中获取。

---

## Contributing | 参与贡献

Issues and pull requests are welcome, especially for:

* Technical corrections
* Version-specific behavior
* Missing validation rules
* Reproducible examples
* Documentation improvements
* Machine-readable rule design

欢迎通过 Issue 或 Pull Request 提交：

* 技术内容修正
* 特定版本行为说明
* 缺失的验证规则
* 可复现示例
* 文档改进
* 机器可读规则设计

Technical changes should include the applicable VASP version and a reliable reference whenever possible.

技术修改应尽可能注明适用的 VASP 版本及可靠参考来源。

---

## License and Disclaimer | 许可与声明

This repository is released under the [MIT License](./LICENSE).

VASP Input Handbook is an independent community project and is not affiliated with or endorsed by the VASP developers.

本仓库采用 [MIT License](./LICENSE) 开源。

VASP Input Handbook 是独立的社区项目，与 VASP 官方开发团队不存在隶属或背书关系。
