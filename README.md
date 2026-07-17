# VASP-Input-Forge 🛠️
**A structured toolkit and practical guide for building VASP input files.**
**一套结构化、基于规则的 VASP 输入文件构建框架。**

---

## 🎯 Project Goal | 项目目标

**EN**: The long-term vision of VASP-Input-Forge is to build a **human-readable, machine-checkable, version-aware, and reproducible** VASP input preparation framework. It is designed to assist manual calculation setups while providing a reliable, rule-based foundation for automated validators, workflow generators, AI computational chemists, and scientific agents.

**CN**: VASP-Input-Forge 的长期目标是建立一套**人类可读、机器可检、版本感知且可复现**的 VASP 输入准备框架。在辅助人工制作输入文件的同时，为自动化验证器、工作流生成器、AI 计算化学家和科学智能体（Scientific Agents）提供可靠的规则基础。

## 💡 Overview | 项目简介

**EN**: This project is designed for VASP users and computational materials workflow developers. It consolidates scattered VASP parameter heuristics into structured rules to guide users in creating, checking, and iterating `POSCAR`, `POTCAR`, `INCAR`, and `KPOINTS` / `KSPACING` from scratch. More than just an input guide, it serves as the knowledge base for automated chemistry skills.

**CN**: 本项目面向 VASP 用户和计算材料工作流开发者。它将分散的 VASP 参数经验整理为结构化规则，指导用户从零开始创建、检查和迭代 `POSCAR`、`POTCAR`、`INCAR` 以及 `KPOINTS` / `KSPACING`。它不仅是一份准备指南，更是自动化计算化学工具的底层知识库。

### Core Problems Solved | 主要解决的问题
- **File Organization**: How to organize VASP input files based on specific task types. / *如何根据具体计算任务组织 VASP 输入文件。*
- **Parameter Selection**: How to choose the correct `INCAR` configurations for different tasks. / *如何为不同任务选择正确的 `INCAR` 配置。*
- **Convergence Design**: How to design convergence tests for `ENCUT`, k-points, smearing, vacuum, etc. / *如何设计截断能、K 点、展宽、真空层等参数的收敛测试。*
- **Rule-based Knowledge**: How to provide structured knowledge for downstream automation tools and AI-based VASP assistants. / *如何为后续自动化工具和基于 AI 的 VASP 助手提供规则化知识。*

---

## 🧩 Core Modules | 核心模块

### 1. Task-Oriented Templates | 任务导向模板
**EN**: Provides input design rules for various calculation tasks. *Note: All examples are **input skeletons** that require modification based on your specific system, VASP version, and convergence tests, rather than plug-and-play production templates.*
**CN**: 提供不同计算任务的输入设计规则。*注：所有示例均为**输入骨架 (input skeletons)**，需要根据具体体系、VASP 版本和收敛测试进行修改，并非直接用于生产计算的固定模板。*

- Static calculations (静态计算)
- Ionic relaxation & Cell optimization (离子弛豫与晶胞优化)
- DOS and projected DOS (态密度与投影态密度)
- Band structure (能带结构)
- Bader charge preparation (Bader 电荷分析准备)
- Work-function calculations (功函数计算)
- Finite-difference phonons (有限差分声子谱)
- AIMD (从头算分子动力学)
- NEB / VTST CI-NEB / Improved Dimer Method (过渡态搜索)

### 2. Physical Model Modules | 物理模型模块
**EN**: Compiles common advanced physical settings. These modules should be **actively selected** based on your research scheme, rather than unconditionally added to a default `INCAR`.
**CN**: 整理了常见的附加物理设置。这些模块需要根据研究方案**主动选择**，而不是无条件加入默认 `INCAR` 中。

- Spin polarization and magnetic initialization (自旋极化与磁矩初始化)
- DFT+U 
- Charged systems (带电体系)
- DFT-D3 and nonlocal vdW methods (色散校正与非局域范德华方法)
- Dipole corrections (偶极校正)
- Implicit solvent via VASPsol++ (隐式溶剂模型)
- Restarting from WAVECAR or CHGCAR (波函数/电荷密度续算)

### 3. Convergence & Validation Workflow | 收敛与验证工作流
**EN**: A systematic convergence strategy to validate calculation accuracy and stability:
**CN**: 提供系统化的收敛策略，用于检查计算精度与稳定性：

- Plane-wave cutoff energy (`ENCUT`) / *平面波截断能*
- k-point density / *K 点密度*
- Smearing parameters / *展宽参数*
- Vacuum thickness / *真空层厚度*
- Force and stress accuracy / *受力与应力精度*
- FFT-grid and phonon force noise / *FFT 网格与声子受力噪声*
- Magnetic states / *磁基态*
- NEB path forces / *NEB 路径受力*
- AIMD stability / *AIMD 稳定性*

---

## 👥 Intended Users | 适用人群

- **VASP beginners** who need a structured starting point. (需要结构化起点的初学者)
- **Experienced users** maintaining reusable input protocols. (维护可复用输入协议的资深用户)
- **Computational materials science research groups**. (计算材料科学课题组)
- **Developers** building VASP workflow automation. (VASP 自动化工作流开发者)
- **AI Agent** and scientific Skill developers. (AI 智能体与科学计算技能开发者)
- **Users reviewing or migrating** legacy VASP inputs. (审查或迁移旧版 VASP 输入文件的用户)
- **Researchers** seeking reproducible calculation settings. (追求计算设置可复现性的科研人员)

---

## ⚠️ Repository Scope | 项目边界

**EN**: This project focuses strictly on **input preparation**. It does **NOT**:
1. Distribute VASP software.
2. Provide or expose `POTCAR` files.
3. Replace the official VASP documentation.
4. Guarantee templates are directly ready for production calculations.
5. Automatically prove the correctness of computational models or results.
6. Cover all advanced electronic-structure methods. *(Tasks like Hybrid functionals, meta-GGA, SOC, noncollinear magnetism, GW, and RPA require independent, version-matched calculation protocols).*

**CN**: 本项目专注于**输入文件准备**。它**不负责**：
1. 分发 VASP 软件；
2. 提供或公开 `POTCAR`；
3. 替代 VASP 官方文档；
4. 保证模板可直接（不经修改）用于生产计算；
5. 自动证明计算模型或结果的正确性；
6. 完整覆盖所有高级电子结构方法。*（Hybrid functionals、meta-GGA、SOC、noncollinear magnetism、GW、RPA 等高级任务应建立独立的、版本匹配的计算协议）。*

---

## 🚫 Important Notice: POTCAR License | 重要声明

**EN**: `POTCAR` and PAW datasets are subject to the proprietary VASP license. **This repository does not contain, reproduce, or publicly distribute any `POTCAR` files.** Users must strictly obtain the corresponding PAW datasets from an authorized and properly licensed VASP distribution.

**CN**: `POTCAR` 和 PAW 赝势数据集受 VASP 商业许可协议保护。**本仓库不包含、不复制，也不公开传播任何 `POTCAR` 正文内容。** 用户必须自行从获得合法授权的 VASP 发行版中获取对应的 PAW 数据集。
