#########################################################################  
### VASP 计算输入文件制作手册
### 本手册基于:
### UNIST在读博士Guo Hengquan的个人计算脚本, 
### vasp wiki,  
### LVASPTHW(https://lvaspthw.readthedocs.io/en/latest/)
### AICC (https://github.com/JCLiuGroup/AI-Computational-Chemist)
######################################################################### 
### 制作目的：方法整理汇总， AI agent开发， Skill开发
######################################################################### 


| 字段 | 内容 |
|---|---|
| 软件 | VASP |
| 语言 | 中文（文件名、命令和关键词保留英文） |
| 适用范围 | 从零制作、检查和迭代 VASP 输入文件 |
| 版本策略 | 主体版本中立；版本敏感标签以实际安装版本的官方 Wiki 为准 |
| 官方资料核验日期 | 2026-07-16 |
| 示例状态 | 均为需要改写和验证的骨架，不宣称可直接用于生产计算 |

> 本手册专门回答“怎样制作输入文件”。`POTCAR` 受 VASP 许可约束，本手册不复制其内容。

推荐使用顺序：先在第 2 节冻结计算方案，再按第 3—5 节制作结构、PAW 和 k 点输入；第 6 节只选择一个主任务，第 7 节按需叠加跨任务模块；随后执行第 8 节预检查并用第 10 节验收。只有出现异常时再按第 9 节的顺序诊断。

## 1. 输入文件组成

常规 VASP 计算围绕四类输入组织：

| 文件或设置 | 作用 | 制作时最重要的约束 |
|---|---|---|
| `POSCAR` | 晶格、元素、原子数、坐标和可选固定标志 | 元素顺序必须与 `POTCAR` 一致 |
| `POTCAR` | PAW 数据集及相关默认参数 | 只能从授权分发取得；拼接顺序必须与 `POSCAR` 一致 |
| `INCAR` | 电子结构、离子运动、输出和算法控制 | 按任务最小化设置；避免不理解的历史标签 |
| `KPOINTS` 或 `KSPACING` | 布里渊区采样 | 二选一形成明确方案，并针对目标物理量收敛 |

某些任务还会读取 `WAVECAR`、`CHGCAR`、`ICONST` 或多图像目录，但它们不能替代上述建模决策。官方说明指出：若在 `INCAR` 中使用 `KSPACING`，可不提供 `KPOINTS`；具体行为仍应按安装版本核对。

## 2. 写文件之前先确定什么

### 2.1 建模与计算决策

先完成以下决策，再开始复制模板：

1. **任务**：单点能、离子弛豫、晶胞弛豫、DOS、能带、Bader/功函数前置静态、AIMD、振动、NEB/CI-NEB 还是 Improved Dimer。
2. **周期性模型**：体相、薄膜/表面、线状体系或孤立分子；真空厚度和偶极处理是否需要收敛。
3. **方法协议**：泛函、色散、PAW 数据集、`ENCUT`、k 点、展宽、自旋、DFT+U 和对称性。
4. **比较协议**：参与能量差的计算必须使用一致且可比的设置。
5. **计算环境**：VASP 版本、`vasp_std`/`vasp_gam`/`vasp_ncl`、授权赝势库和站点启动方式。

### 2.2 输入装配规则

一份任务专用 `INCAR` 应按以下方式组成：

```text
共同电子结构块
+ 一个任务块（静态 / 弛豫 / DOS或能带 / 密度或局域势输出 / 声子 / AIMD / NEB或Dimer）
+ 必要的物理模块（磁性、DFT+U、色散、偶极、溶剂等）
+ 新算或续算与输出策略
+ 经目标机器基准验证的性能设置
```

| 选择层 | 规则 | 典型冲突 |
|---|---|---|
| 主任务 | 每个运行目录只选择一个 | 普通弛豫、AIMD、声子、NEB 和 Dimer 不能共享同一个离子更新块 |
| 启动方式 | 新算、`WAVECAR` 续算或 `CHGCAR` 初始化三者择一 | 不要把 `ISTART=1, ICHARG=1` 写成所有任务的固定默认 |
| 色散方法 | 每个方法协议通常只选择一种 | 不要无依据同时启用 `IVDW` 和 `LUSE_VDW` |
| 电荷与静电 | 仅在物理模型需要时加入 | `NELECT`、偶极修正、带电有限尺寸和隐式溶剂必须相互协调 |
| 性能设置 | 最后加入 | `NPAR`/`NCORE`、`KPAR`、`NSIM` 不应改变科学方法定义 |

同一关键词在最终 `INCAR` 中只保留一处。若从多个片段装配后出现两个不同的 `IBRION`、`ISIF`、`POTIM`、`ISMEAR` 或 `GGA`，说明任务块尚未正确拆分，不能直接提交。

### 2.3 计算协议记录

建议为每组计算写一份简短方案表：

| 项目 | 填写内容 |
|---|---|
| 目标物理量 | `<energy / forces / stress / DOS / barrier / ...>` |
| VASP 版本与构建 | `<version, CPU/GPU, standard/noncollinear>` |
| 结构来源 | `<database / experiment / previous calculation>` |
| PAW 映射 | `<element -> POTCAR label>` |
| 泛函与修正 | `<PBE / SCAN / hybrid / D3 / +U / ...>` |
| 收敛变量 | `<ENCUT, k mesh, vacuum, smearing, ...>` |
| 验收量 | `<energy/atom, force, stress, gap, ...>` |

## 3. 制作 `POSCAR`

### 3.1 通用骨架

```text
<comment identifying system and revision>
1.0
  <a1x> <a1y> <a1z>
  <a2x> <a2y> <a2z>
  <a3x> <a3y> <a3z>
<Element_1> <Element_2> ...
<N_1>       <N_2>       ...
Selective dynamics
Direct
  <s1> <s2> <s3>  T T T
  <s1> <s2> <s3>  F F F
  ...
```

制作步骤：

1. 将三个晶格矢量按行写入，并检查长度、夹角、右手性和单位。为避免对称性识别受舍入误差影响，晶格和坐标建议至少保留 7 位有效数字。
2. 写元素符号及每种元素数量；坐标行必须按相同的元素分组顺序排列。
3. `Direct` 表示分数坐标，`Cartesian` 表示笛卡尔坐标；不要只改关键词而不变换数值。
4. 仅在需要固定自由度时保留 `Selective dynamics`。`T` 表示该方向允许移动，`F` 表示固定；这些标志始终对应直接晶格矢量方向，即使坐标以 `Cartesian` 输入。
5. 用可视化工具检查周期边界、短接触、重复原子、薄膜法向和固定层。

### 3.2 常见模型注意事项

- **体相**：原胞和常规胞的 k 点密度不能用相同网格数字直接比较，应比较倒空间密度。
- **薄膜/表面**：通常将真空放在一个晶格方向；对应 k 网格应为 1。需要弛豫原子但保持真空时，通常不要直接使用会改变全部晶胞自由度的设置。在 `Direct` 坐标下单独拉长真空方向晶格矢量会同时改变原子的笛卡尔位置；改真空后必须重新居中并检查层间距，或先转换到受控的笛卡尔建模流程。
- **分子/团簇**：使用足够大的晶胞和 Γ 点，并针对带电体系、偶极与有限尺寸效应选择专门方案。
- **NEB**：所有图像必须具有相同晶格、元素、原子数和原子顺序；端点先分别收敛。

### 3.3 `POSCAR` 自检

- 元素数之和等于坐标行数。
- 最近邻距离符合化学常识，没有跨周期边界的意外重叠。
- 选择性动力学标志确实作用于预期原子和方向。
- 晶格和坐标精度足以稳定识别预期对称性，改真空后原子笛卡尔位置仍正确。
- 元素顺序已冻结，并将用于后续 `POTCAR`、`MAGMOM` 和 DFT+U 数组。

## 4. 制作 `POTCAR`

`POTCAR` 必须从单位或个人获准使用的 VASP 赝势分发中取得。不要从论文附件、公共仓库或他人的计算目录复制来源不明的文件。

制作原则：

1. 为每种元素选择与研究协议一致的 PAW 标签，例如是否采用半芯态版本。
2. 严格按 `POSCAR` 的 species 顺序拼接。若同一元素在元素行中作为两个独立 species 重复出现，对应 `POTCAR` 段也必须按相同顺序重复；原子数量增加本身不要求重复赝势段。
3. 记录每段的 `TITEL`、`ENMAX`、`ZVAL`、发布日期/库版本以及校验值；不要修改内容。
4. 用最大 `ENMAX` 设计 `ENCUT` 收敛测试；用 `ZVAL` 核对电子数及后续 Bader 价电子参考，而不是把某个历史值当作永久默认值。

概念性命令如下；其中路径只是占位符：

```bash
cat <licensed_paw_root>/<set_for_Element_1>/POTCAR \
    <licensed_paw_root>/<set_for_Element_2>/POTCAR \
    > POTCAR
```

随后检查拼接顺序和元数据：

```bash
grep 'TITEL' POTCAR
grep 'ENMAX' POTCAR
grep 'ZVAL' POTCAR
```

不要在公开数据库中保存或传播 `POTCAR` 正文。

## 5. 制作 k 点输入

### 5.1 显式 `KPOINTS`

Γ 中心自动网格骨架：

```text
Automatic mesh; replace after convergence test
0
Gamma
<kx> <ky> <kz>
0 0 0
```

常见起点仅用于设计测试：

- 孤立分子的大真空盒：`1 1 1`。
- 薄膜：`<kx> <ky> 1`，其中 1 必须对应非周期/真空方向。
- 体相：三方向按倒易晶格长度设计近似均匀密度。

逐步加密网格，并观察目标量而不只是总能。金属、应力、力、DOS 和能垒可能要求不同密度。

### 5.2 使用 `KSPACING`

也可在 `INCAR` 中使用：

```ini
KSPACING = <converged reciprocal-space spacing in Angstrom^-1>
KGAMMA   = .TRUE.
```

此时通常不放置 `KPOINTS`，以避免团队成员误判哪个设置生效。记录实际生成的网格，并确认不同晶胞间的采样可比。`KSPACING` 的定义和版本行为应查阅当前 VASP Wiki。

### 5.3 k 点收敛记录

使用固定结构、`POTCAR`、`ENCUT`、磁态、展宽和其他参数，按一个方向逐级提高采样密度。例如薄膜可从 `<3 3 1>`、`<5 5 1>`、`<7 7 1>` 设计候选，但非真空方向的具体数字必须根据倒易晶格重新确定。每个候选至少记录：

- 网格或 `KSPACING`、Γ-centered/Monkhorst 方式及不可约 k 点数；
- 展宽设置、每原子能量、最大力、应力和实际计算时间；
- 与前一级相比的目标量变化，以及最终选取理由。

一次只改变 k 点设置，并以研究目标决定容差。局部操作资料曾以`N_i×|a_i|≈45 Angstrom` 作为结构优化/静态计算网络、 `N_i×|a_i|≈45 Angstrom` 作为 DOS 网格的经验候选；这不是 VASP 官方规则，对非正交晶胞也不充分，只能用于生成首轮候选，不能替代上述收敛测试。

## 6. 制作 `INCAR`

实际文件按“第 6.1 节共同块 + 第 6.2 节启动/输出策略 + 第 6.3—6.9 节中的一个主任务 + 第 7 节必要附加模块”装配。任务片段中的值应替换共同块或默认值，而不是让同一关键词在最终 `INCAR` 中重复出现。

### 6.1 共同电子结构块

先建立不包含离子更新方式的共同块，再叠加本节后面的一个任务块：

```ini
SYSTEM = <system-and-stage-id>

# Method: add only the tags required by the selected functional
# GGA = PE              # example: PBE only

ENCUT  = <converged value in eV>
PREC   = <precision selected for the target property>
ALGO   = <electronic minimizer verified for this system and version>
LREAL  = <.FALSE. or tested Auto>
EDIFF  = <electronic convergence threshold>

ISMEAR = <occupation method>
SIGMA  = <smearing width in eV when applicable>

ISPIN  = <1 or 2>
# MAGMOM = <deliberate initial moments when ISPIN=2>

ISYM   = <task-appropriate symmetry mode>
```

这里不写固定的 `ENCUT=450`、`ISPIN=2`、`NELM=200` 或 `ISYM=0`。这些值分别取决于 PAW/目标性质、磁态、SCF 行为和任务。选择依据统一放在第 7.1 节，避免在每个任务模板中重复解释。

### 6.2 新算、续算与输出策略

新计算通常从原子电荷密度开始：

```ini
ISTART = 0
ICHARG = 2
```

从兼容 `WAVECAR` 继续轨道：

```ini
ISTART = 1
ICHARG = 0
```

从 `CHGCAR` 初始化可用 `ICHARG=1`。固定电荷的能带或 DOS 常用 `ICHARG=11`，但必须先完成覆盖整个布里渊区的自洽计算，并检查 `LMAXMIX` 等条件。`ISTART=2` 维持旧基组，主要用于需要一致基组的特定续算；它不等于简单的“相同 ENCUT”。

`CONTCAR` 是输出，下一次 VASP 运行仍读取 `POSCAR`。续算前先确认 `CONTCAR` 完整合理，再显式复制为下一阶段的 `POSCAR`；`ISTART=1` 不会自动切换结构文件。

```ini
LWAVE  = <.TRUE. if WAVECAR is needed>
LCHARG = <.TRUE. if CHGCAR is needed>
NWRITE = <normal verbosity or a deliberate diagnostic level>
```

关闭 `LWAVE` 或 `LCHARG` 可以节省磁盘，但会失去对应的续算或后处理文件。`LPETIM` 等详细计时只在性能诊断时加入。

### 6.3 静态计算

在共同电子结构块后加入：

```ini
IBRION = -1
NSW    = 0
```

最终能量、DOS 前置基态、电子密度或后处理静态计算可能需要更严格的 `EDIFF`、更密的 k 点和特定输出。不要把弛豫阶段的展宽方案不加验证地当作最终静态方案。

### 6.4 结构与晶胞优化

优化器应按结构离极小值的距离选择：`IBRION=2`（CG）是稳健起点；自由度较多且已接近极小值时可测试 `IBRION=1`（RMM-DIIS）；初始结构较差时可先用 `IBRION=3`（damped MD）预优化。普通 `IBRION=1/2/3` 都使用 `POTIM` 缩放步长，官方给出的常见最优量级约为 `0.5`，但实际值应通过短测试确定。对 `IBRION=2`，可读取输出中的 `trialstep`，用“当前 `POTIM×trialstep`”估计下一轮更合适的步长。

负 `EDIFFG` 按全部原子的力范数停止，通常比正值的相邻离子步能量判据更直观。可按目标精度测试 `-0.05`、`-0.03`、`-0.02` 和 `-0.01 eV/Angstrom`，但这些只是测试梯度；最终阈值应由目标能差、几何、频率或能垒精度决定。`EDIFFG` 不适用于 AIMD。

#### 6.4.1 固定晶胞的离子弛豫

```ini
IBRION = <ionic optimizer; 2 is a robust common starting choice>
NSW    = <maximum ionic steps>
ISIF   = 2
EDIFFG = <negative force threshold in eV/Angstrom>
# POTIM = <only when deliberately overriding the optimizer step scale>
```

`EDIFFG<0` 表示所有原子的力范数都必须小于其绝对值。薄膜、界面和分子盒通常保持晶胞不变，并通过 `Selective dynamics` 控制固定层或方向。

普通 `IBRION=1/2/3` 优化不能照搬 VTST 的 `POTIM=0`；此时 `POTIM` 控制步长尺度，零值可能使结构不移动。

#### 6.4.2 体相晶胞弛豫

```ini
IBRION = <ionic optimizer>
NSW    = <maximum ionic steps>
ISIF   = 3
EDIFFG = <negative force threshold in eV/Angstrom>
```

晶胞优化对 Pulay stress、`ENCUT`、k 点和 `PREC` 更敏感。官方 `ISIF` 页面以 `ENCUT=1.3×max(ENMAX)` 作为体积变化时的保守示例；它仍只是收敛测试起点，最终值应按目标应力、体积和能量差确定。含真空模型不能直接套用全自由度 `ISIF=3`。

### 6.5 DOS 与能带输入

#### 6.5.1 DOS

从收敛结构开始，先决定进行更密 k 网格的自洽 DOS，还是从已收敛 `CHGCAR` 固定电荷。两种工作流不能通过在同一模板中注释/取消注释 `ICHARG` 来含混表示。

一步自洽 DOS：

```ini
IBRION = -1
NSW    = 0
LORBIT = <projection mode verified for the installed version>
NEDOS  = <energy-grid points>
EMIN   = <lower energy bound>
EMAX   = <upper energy bound>
```

两步固定电荷 DOS 的第一步使用覆盖整个布里渊区的规则网格完成自洽，并显式保留电荷密度：

```ini
IBRION = -1
NSW    = 0
LCHARG = .TRUE.
```

第二步在独立目录使用相同结构、`POTCAR`、泛函和 `ENCUT`，复制已收敛 `CHGCAR`，并加入：

```ini
IBRION = -1
NSW    = 0
ICHARG = 11
LORBIT = <projection mode verified for the installed version>
NEDOS  = <energy-grid points>
EMIN   = <lower energy bound>
EMAX   = <upper energy bound>
```

`LORBIT` 和 `NEDOS` 的适用值取决于投影分辨率、输出格式和安装版本，不能把 `LORBIT=11, NEDOS=3000` 当作所有项目的固定组合。`ISMEAR=-5` 可用于具有足够 k 点、并采用 Γ-centered 网格的最终静态四面体积分，不应用于离子弛豫。小网格、孤立分子或特殊占据问题需采用其他方案。

#### 6.5.2 能带

先用覆盖整个布里渊区的规则网格得到自洽 `CHGCAR`，再在独立目录使用同一结构、`POTCAR`、泛函和 `ENCUT`，加入：

```ini
IBRION = -1
NSW    = 0
ICHARG = 11
LORBIT = <projection mode if projected bands are needed>
```

传统 line-mode `KPOINTS` 骨架：

```text
Band path; verify against the relaxed cell symmetry
<points per segment>
Line-mode
Reciprocal
<kx1> <ky1> <kz1> ! <label-1>
<kx2> <ky2> <kz2> ! <label-2>

<kx2> <ky2> <kz2> ! <label-2>
<kx3> <ky3> <kz3> ! <label-3>
```

路径必须匹配弛豫后晶胞的对称性。DFT+U 或含 d/f 轨道的固定电荷步骤要检查 `LMAXMIX`，否则从 `CHGCAR` 读取的能量或轨道可能与原自洽计算不一致。

VASP 6.3.0 起可使用 `KPOINTS_OPT`：先由普通 `KPOINTS` 中的均匀网格完成自洽，再在同一次运行末尾对 `KPOINTS_OPT` 指定的附加 k 点做 one-shot 计算。它不是“省略自洽网格”的替代方案；文件格式、并行限制和输出行为应按实际安装版本核对。

### 6.6 电荷密度与局域势输出

本节任务均从已收敛结构进行静态计算。它们与 DOS、结构优化或 NEB 不是同一个主任务；只加入目标后处理确实需要的输出标签。

#### 6.6.1 Bader 分析的前置密度

用于生成 Bader 常见参考密度的任务片段：

```ini
IBRION = -1
NSW    = 0
LAECHG = .TRUE.
LCHARG = .TRUE.
```

`LAECHG=.TRUE.` 会在 fine FFT grid 上重建 PAW all-electron density，并写出 `AECCAR0`、`AECCAR1` 和 `AECCAR2`；`LCHARG=.TRUE.` 保留自洽价电子密度 `CHGCAR`。这里的“all-electron”是 PAW 重建含义，不表示 `POTCAR` 冻结芯电子被作为独立价电子计算。后处理必须使用同一次计算的密度文件，并按第 4 节记录的 `ZVAL` 定义净电荷参考；Bader 程序输出的区域电子数本身不等于带符号净原子电荷。

#### 6.6.2 功函数的局域势

在已收敛 slab 上进行静态计算，并加入：

```ini
IBRION = -1
NSW    = 0
PREC   = Accurate
LVHAR  = .TRUE.

# For an asymmetric slab, only after verifying the surface-normal direction:
# LDIPOL = .TRUE.
# IDIPOL = <1, 2 or 3>
# DIPOL  = <fractional-x> <fractional-y> <fractional-z>
```

`LVHAR=.TRUE.` 使 `LOCPOT` 包含 ionic + Hartree potential，避免把真空中缓慢衰减的 exchange-correlation potential 混入功函数参考。模型必须在表面法向具有足够宽、charge-density-free 且 field-free 的真空区；非对称 slab 才按第 7.4 节验证偶极修正，不能仅因计算功函数就无条件开启。

VASP 6.4.3 之后可另外使用：

```ini
IDIPOL    = <surface-normal axis: 1, 2 or 3>
LVACPOTAV = .TRUE.
```

这里的 `IDIPOL` 用于指定真空势搜索方向，并不自动意味着开启 `LDIPOL`。`LVACPOTAV` 沿该方向搜索场为零且电荷密度近零的区域，并在 `OUTCAR` 报告两侧真空势。VASP 6.4.3 及更早版本不提供当前实现，应从 `LOCPOT` 做二维平面平均；支持 HDF5 输出的新版本也可按官方说明使用 `WRT_POTENTIAL`。输入完成后仍需分别收敛真空、slab 厚度、k 点、偶极处理和电子精度。

### 6.7 声子与 Γ 点频率

有限差分基础片段：

```ini
IBRION = 6
NFREE  = 2
POTIM  = <verified displacement; 0.015 Angstrom is the current common default>
EDIFF  = <tight threshold, normally 1E-6 or tighter after testing>
PREC   = Accurate
```

`IBRION=5/6` 是有限差分，`7/8` 是 DFPT；当前官方说明优先采用能利用对称性的 6 或 8。`NFREE=2` 使用 ±`POTIM` 中心差分。不要把“频率计算 `NSW=0`”写成跨版本规则，应确认运行确实生成预期位移。

`ADDGRID=.TRUE.` 可能降低部分力噪声，也可能改变数值行为。位移幅度、`ENCUT`、FFT 网格、k 点、超胞和残余力必须作为一个整体收敛；Γ 点频率不能替代完整声子色散。

只有在需要为第 6.9.3 节 Improved Dimer 提取除以 `sqrt(mass)` 后的不稳定模方向时，才额外使用 `NWRITE=3` 并从 `OUTCAR` 读取对应 eigenvector。它不是普通频率计算的必需标签。

### 6.8 AIMD

在共同电子结构块后加入：

```ini
IBRION = 0
NSW    = <number of MD steps>
POTIM  = <time step in fs>
TEBEG  = <initial temperature in K>
TEEND  = <final temperature in K>
MDALGO = <thermostat/integrator choice verified for installed version>
ISIF   = <cell degrees of freedom consistent with the target ensemble>
ISYM   = 0
```

温控器相关标签随算法和版本而变，必须查当前官方页。先做短轨迹，检查能量漂移、温度、电子收敛和异常近接触，再延长生产轨迹。

常见映射是：`MDALGO=1` 为 Andersen，`2` 为 Nosé–Hoover，`3` 为 Langevin，`4` 为 Nosé–Hoover chain，`5` 为 CSVR；其中 `MDALGO=5` 从 VASP 6.4.3 起提供。每种算法还需要自己的耦合参数。`SMASS=-3/-1` 等旧式写法属于已弃用的 `MDALGO=0` 工作流，不能作为所有 MD 算法的通用系综开关。

### 6.9 NEB、CI-NEB 与 Improved Dimer

NEB、VTST CI-NEB 和 VASP 内建 Improved Dimer 是三种不同任务。NEB 用多图像逼近路径；VTST CI-NEB 依赖扩展补丁；Improved Dimer 从单个过渡态候选和初始不稳定方向搜索鞍点。最终 `INCAR` 只能选择其中一种离子更新方式。

#### 6.9.1 VASP 内建 NEB

目录结构通常为：

```text
neb-run/
├── INCAR
├── KPOINTS
├── POTCAR
├── 00/POSCAR
├── 01/POSCAR
├── ...
└── <last>/POSCAR
```

若 `IMAGES=n`，应准备 `n+2` 个两位编号目录：`00` 和最后一个目录放已分别优化的端点，中间 `n` 个目录放插值图像。所有图像必须保持相同晶格、元素、原子数和原子顺序。

使用 VASP 内建 NEB 时，任务片段为：

```ini
IMAGES = <number of intermediate images>
SPRING = -5
IBRION = <built-in NEB-compatible optimizer, commonly 1 or 3>
POTIM  = <nonzero optimizer step parameter>
NSW    = <maximum ionic steps>
EDIFFG = <negative path-force threshold>
```

不要仅凭旧目录复制；先确认端点、插值、原子映射、k 点以及所有图像的结构顺序。`SPRING=-5` 是官方常用 NEB 设置，但优化器和步长仍需对路径进行验证。

#### 6.9.2 VTST CI-NEB

在本手册中，`IOPT`、`ICHAIN`、`LCLIMB`、`LTANGENTOLD` 和 `LDNEB` 按 VTST 扩展处理。只有明确使用已链接的 VTST `IOPT` 优化器时，才采用以下组合：

```ini
IBRION = 3
POTIM  = 0
IOPT   = <VTST optimizer verified for this build>
ICHAIN = 0
IMAGES = <number of intermediate images>
SPRING = -5
LCLIMB = <.FALSE. for an initial NEB stage; .TRUE. for a deliberate CI stage>
NSW    = <maximum ionic steps>
EDIFFG = <negative path-force threshold>
```

运行后必须在 `OUTCAR` 中确认 VTST 版本/标识以及 NEB 参数确实被识别。没有 VTST 的可执行文件若配合 `IBRION=3, POTIM=0`，可能完全不移动图像。`LTANGENTOLD`、`LDNEB` 等高级 VTST 标签通常保持默认并从输入中省略，除非正在复现实验方案或诊断具体问题。

#### 6.9.3 VASP 内建 Improved Dimer

Improved Dimer 使用单个过渡态候选，不使用 `IMAGES`、`SPRING`、`IOPT` 或 VTST `LCLIMB`。最小任务片段为：

```ini
IBRION = 44
NSW    = <maximum ionic steps>
ISIF   = 2
EDIFFG = <negative force threshold selected for the saddle-point search>
```

在 `POSCAR` 原子坐标之后留一个空行，再按完全相同的原子顺序提供 `3N` 个 dimer-axis 分量：

```text
<normal POSCAR through the last atomic coordinate>

<dx1> <dy1> <dz1>
<dx2> <dy2> <dz2>
...
<dxN> <dyN> <dzN>
```

VASP 会归一化该方向，因此向量范数不重要，但方向必须对应目标反应坐标。可从第 6.7 节 `NWRITE=3` 的振动输出取得除以 `sqrt(mass)` 后的主要不稳定模；也可使用有物理依据的初始方向。当前实现不支持 `ISIF>2` 的晶格优化。`FINDIFF`、`DIMER_DIST`、`MINROT`、`STEP_SIZE` 和 `STEP_MAX` 采用官方默认值起步，只有诊断明确问题时才覆盖；不从本地旧模板继承 `POTIM=0.05`。

收敛后检查 `OUTCAR` 的 `DIMER METHOD`、曲率和力，再以更严格频率计算确认只有一个与目标反应坐标一致的主要虚频。最高能 NEB 图像只能作为 Dimer 初猜，不能自动视为已验证过渡态。

## 7. 跨任务参数、物理模块与版本兼容性

第 6 节回答“本次运行要做什么”，本节回答“跨任务参数和附加物理模型怎样选”。只加入研究方案真正需要的模块。

### 7.1 共同电子参数的具体设定

本节用于填写第 6.1 节共同块中的占位符。以下数值是普通 PAW/GGA 基态计算的稳健起点，不是跨体系的最终答案；杂化泛函、meta-GGA、SOC、非共线磁性、GW/RPA 和响应函数应采用各自的官方流程。k 点不在本节重复设定，应按第 5 节独立收敛。

#### 7.1.1 普通体系的稳健基线

对于尚未确认金属或绝缘性质的体系，可先用：

```ini
ENCUT  = <converged numeric value in eV>
PREC   = Accurate
ALGO   = Normal
LREAL  = .FALSE.
EDIFF  = 1E-6
NELM   = 60

ISMEAR = 0
SIGMA  = 0.05

# NELMIN = 4    # add for ionic relaxation or MD when needed
# ISYM   = 2    # ordinary symmetry-preserving PAW calculation only
```

`SIGMA=0.05` 位于当前官方建议的未知体系 Gaussian 范围 `0.03–0.10 eV` 内。`NELM=60` 是默认上限，写出它只是为了使协议显式；它不是“必须跑满 60 步”。`ISYM=2` 仅适用于希望保持空间对称性的普通计算，薄膜吸附、缺陷、NEB、AIMD 或预期发生对称性破缺时应按第 7.1.5 节调整。

#### 7.1.2 `ENCUT`、`PREC`、`ALGO` 与 `LREAL`

先从所有 `POTCAR` 段读取最大的 `ENMAX`，记为 `E0`。推荐测试 `E0`、`1.1×E0`、`1.2×E0` 和 `1.3×E0`；应把选定后的数值写入 `INCAR`，不能写成 `ENCUT=1.3*ENMAX` 之类表达式。

| 参数 | 具体起点 | 何时调整 | 验证内容 |
|---|---|---|---|
| `ENCUT` | 先测试 `E0` 至 `1.3×E0`；晶胞、应力和声子至少应覆盖高端测试点 | PAW 标签变化、目标量变化或应力不稳定时重新扫描 | 能量差、最大力、应力、晶格常数或能垒 |
| `PREC` | 几何优化、最终静态、应力和声子用 `Accurate`；低成本预筛可测试 `Normal` | 仅在目标量与 `Accurate` 一致时采用 `Normal` | FFT 网格引起的能量、力和应力变化 |
| `ALGO` | 大多数体系从 `Normal` 开始 | 大体系或 AIMD 可在稳定后测试 `Fast`；磁性、DFT+U、meta-GGA 或杂化体系可按当前官方建议测试 `All` 与 `ISEARCH=1` | 每步是否达到 `EDIFF`、磁态是否稳定、力和应力是否一致 |
| `LREAL` | 小体系和参考计算用 `.FALSE.` | 约 30 个以上原子可测试 `Auto`；不要使用旧式 `On` 或 `.TRUE.` 作为新方案 | 与 `.FALSE.` 比较，建议先确认误差不超过项目容差，例如 `1 meV/atom` |

若采用 `LREAL=Auto`，同一能量比较中的所有成员应保持相同 `ENCUT/PREC/LREAL/ROPT`。结构可用 `Auto` 弛豫，但最终能量可统一改用 `.FALSE.` 重算。`Fast` 在 VASP 6.0 中更新过；复现 VASP 5 算法时应显式使用 `Old Fast`，而不是假设两个版本等价。

`ALGO=All, ISEARCH=1` 的建议针对具有一致能量泛函的相应方法；mBJ 等只提供势、没有一致总能量表达式的方法仍应使用 `ALGO=Normal`。旧版 VASP 使用 `ISEARCH` 前需按对应版本手册核对。

#### 7.1.3 `EDIFF`、`NELM` 与 `NELMIN`

| 任务 | `EDIFF` 起点 | `NELM` | `NELMIN` 起点 |
|---|---:|---:|---:|
| 普通静态、DOS 前置自洽 | `1E-6 eV` | `60` | 默认 `2` |
| 离子或晶胞优化 | `1E-6 eV` | `60` | `4` |
| NEB | `1E-6 eV` | `60` | `4` |
| AIMD 参考设置 | `1E-6 eV` | `60` | `4`；必要时测试至 `8` |
| 有限差分声子/频率 | `1E-7 eV` 起，并检查力噪声 | `60` | 通常保留默认 |

若 AIMD 体系很大，可对 `EDIFF=1E-5` 与 `1E-6` 做短轨迹比较；只有力、温度、能量漂移和统计量满足同一验收标准时，才在生产计算使用较松值。连续多步接近 `NELM` 或超过约 40 个电子步，通常应检查结构、占据、自旋、`ALGO` 和混合参数，而不是直接把 `NELM` 增至 200。

#### 7.1.4 `ISMEAR` 与 `SIGMA`

| 体系和任务 | 推荐输入起点 | 使用限制与检查 |
|---|---|---|
| 性质未知，或半导体/绝缘体弛豫 | `ISMEAR=0`, `SIGMA=0.05` | 对 `SIGMA=0.03–0.10 eV` 扫描；`ISMEAR>0` 不用于半导体和绝缘体 |
| 金属弛豫、金属力或金属声子 | `ISMEAR=1`, `SIGMA=0.20` | 调整 `SIGMA` 和 k 点，使 `OUTCAR` 中 entropy `T*S` 的影响小于约 `1 meV/atom` |
| 体相最终静态能量或 DOS | `ISMEAR=-5`，删除 `SIGMA` | 使用足够密的 Γ-centered 网格并确保可形成四面体；不要用于金属弛豫的力和应力 |
| 需要物理电子温度 | `ISMEAR=-1`, `SIGMA=<k_B T in eV>` | 只有明确需要 Fermi–Dirac 占据时使用，并记录电子温度 |

若采用 Gaussian 展宽，力和应力对应 free energy，而不是 `SIGMA→0` 外推能量；因此不能只看总能，还要对力和应力检查 `SIGMA` 收敛。

#### 7.1.5 按主任务覆盖基线

| 主任务 | 在第 7.1.1 节基线上覆盖或确认的设置 |
|---|---|
| 普通结构优化 | `PREC=Accurate`, `EDIFF=1E-6`, `NELMIN=4`；大体系可验证 `LREAL=Auto`；占据按第 7.1.4 节选择 |
| 晶胞/应力优化 | `PREC=Accurate`, `LREAL=.FALSE.` 优先，`EDIFF=1E-6`；`ENCUT` 扫描应包含 `1.3×E0` |
| 最终静态或 DOS | `PREC=Accurate`, `LREAL=.FALSE.`, `EDIFF=1E-6`；合适体相网格可改为 `ISMEAR=-5` |
| Bader/功函数前置静态 | 保持与被比较基态相同的科学参数；功函数使用 `PREC=Accurate`，再按第 6.6 节加入所需密度或局域势输出 |
| 声子/频率 | `PREC=Accurate`, `LREAL=.FALSE.`, `EDIFF=1E-7` 起；收敛位移、`ENCUT`、FFT 网格、k 点和超胞 |
| AIMD | `ISYM=0`, `NELMIN=4`；先用 `ALGO=Normal`, `PREC=Accurate`, `LREAL=.FALSE.` 做参考短轨迹，再分别验证 `Fast`、`Normal` 精度模式或 `LREAL=Auto` |
| NEB/CI-NEB | 各图像保持相同 `ENCUT/PREC/LREAL/ISMEAR/SIGMA`，常从 `PREC=Accurate`, `EDIFF=1E-6`, `NELMIN=4`, `ISYM=0` 开始 |
| Improved Dimer | 与过渡态候选及端点保持相同科学设置，使用 `IBRION=44`, `ISIF<=2` 和经过验证的 dimer axis；不加入 NEB/VTST 标签 |

`ISYM=0` 关闭空间对称性但仍利用时间反演，且是 AIMD 的官方选择；`ISYM=-1` 才完全关闭对称性。普通体相可保留 PAW 常见默认 `ISYM=2`，但必须检查 `OUTCAR` 识别出的对称性是否与结构、初始磁矩和研究目标一致。

### 7.2 磁性、DFT+U 与带电体系

```ini
ISPIN  = 2
MAGMOM = <initial moment for every atom, in POSCAR order>

LDAU     = .TRUE.
LDAUTYPE = <chosen formulation>
LDAUL    = <one entry per POSCAR element>
LDAUU    = <one entry per POSCAR element>
LDAUJ    = <one entry per POSCAR element>

# NELECT = <deliberately selected total electron count>
```

`ISPIN=2` 必须配合物理合理的初始 `MAGMOM`；Pt 或其他特定元素本身不能自动决定是否自旋极化。比较多个合理磁态，并检查最终总磁矩、局域磁矩和能量。

DFT+U 数组按 `POSCAR` 元素顺序排列。记录 `LDAUTYPE`、U/J 的数值、单位、来源和 PAW/泛函上下文。固定电荷的 DOS/能带若包含 d/f 轨道，还要按官方 `ICHARG` 说明检查 `LMAXMIX`。

改变 `NELECT` 会改变总电子数：增加 `NELECT` 表示加入电子，使体系电荷更负。带电周期体系还需要与维度、真空、偶极/有限尺寸修正或电解质补偿相容的静电方案；不能只修改 `NELECT` 就直接比较能量。

### 7.3 色散：只选一种协议

PBE-D3(BJ) 的最小方法片段是：

```ini
GGA  = PE
IVDW = 12
```

VASP 5.3.4 起 `IVDW=12` 表示带 Becke–Johnson 阻尼的 DFT-D3。`VDW_S6`、`VDW_S8`、`VDW_A1`、`VDW_A2`、`VDW_RADIUS` 等通常采用与泛函相配的实现默认值；只有复现明确发布的自定义参数时才覆盖，并将全部数值和来源归档。

非局域 vdW-DF 属于另一套方法族：

```ini
LUSE_VDW = .TRUE.
GGA      = <exact value required by the selected nonlocal functional>
AGGAC    = <official recipe value>
# PARAM1, PARAM2 or Zab_vdW only when required by that exact recipe
```

不同 optPBE/optB88/vdW-DF2 配方的 `GGA` 和参数不可互换，并受版本影响。不要把 `IVDW=12` 与 `LUSE_VDW=.TRUE.` 同时打开来重复计算色散，除非正在实现一个有明确理论依据并经过验证的组合方案。

### 7.4 偶极修正与静电边界

对于具有真空的非对称薄膜，可测试：

```ini
LDIPOL = .TRUE.
IDIPOL = 3
DIPOL  = <fractional-x> <fractional-y> <fractional-z>
```

`IDIPOL=3` 仅当第三晶格方向是表面法向/真空方向时成立。`DIPOL` 是直接晶格坐标，通常取离子质心附近，而不是 `0 0 10 Å` 形式。增加真空并比较有/无修正，检查平面平均势和能量是否稳定。`LMONO` 属于更专门的单极/偶极校正选择，不作为所有薄膜或 VASPsol++ 计算的默认标签。

隐式溶剂改变了静电边界和电势参考，因此不能把“VASPsol++ 一律开启 `LDIPOL`”当作规则；应使用所选补丁的验证案例，并比较能量、力、电势和 SCF 行为。

### 7.5 VASPsol++ 最小输入与兼容性

截至 2026-07-16，VASPsol++ 项目仓库列出的版本专用补丁是 VASP 5.4.4 和 6.3.2，并分别提供是否包含 VTST 的补丁。不能假设 VASP 5.2.x、5.3.x、6.5.1 或其他构建直接兼容；必须记录补丁版本并运行项目自带示例。

启用溶剂的最小骨架：

```ini
LSOL = .TRUE.
ISOL = <1 for linear/local or 2 for nonlinear/nonlocal>
EB_K = <bulk dielectric constant; 78.4 is the documented water default>
```

使用 VASPsol++ `ISOL=2` 的电解质骨架：

```ini
LSOL    = .TRUE.
ISOL    = 2
C_MOLAR = <electrolyte concentration in mol/L>
R_ION   = <documented ionic radius in Angstrom>
# EFERMI_ref = <calibrated electron chemical potential in eV; constant-potential only>
```

`LAMBDA_D_K` 表示 Debye screening length（Å），默认非正值关闭 ionic screening；在 `ISOL=2` 中它可作为 `C_MOLAR` 的替代描述，不能同时把两者当作独立浓度参数随意指定。`TAU` 在当前项目文档中的单位是 eV/Å²，且默认值依 `ISOL` 而变；不要把 `0.75 J/m²` 原数值直接写成 `TAU=0.75`。

复合模板中的 `LCHARGECOMP`、`CSOL` 和 `NSOLVENT` 不在此处核验的当前 VASPsol++ 输入列表中。它们可能来自其他分支或旧补丁；只有准确构建的随附文档明确支持时才使用。恒电位还要求存在 ionic screening、校准电势参考并验证输出的是 grand potential 还是固定电子数自由能。

### 7.6 性能设置与旧输入迁移

`NPAR` 从来不是 VASP 5/6 正确运行的必需标签。它是 legacy band parallelization 控制；现代版本优先使用 `NCORE`，且不要同时设置两者。OpenMP 或 GPU 路径会把 `NCORE` 重置为 1，因此以下内容只能在目标节点短基准后加入：

```ini
# NCORE = <CPU benchmark result>
# KPAR  = <compatible k-point parallelization>
# NSIM  = <benchmark result>
# LPLANE = <benchmark result for the exact build>
```

科学输入和性能输入最好分别记录。变更并行标签后应确认总能、力、应力和收敛判据在预期数值容差内不变。

迁移旧模板时还要注意：

- `VOSKOWN=1` 只在需要复现的历史 PW91 协议中考虑，不随 `GGA=PE` 的 PBE 输入携带。
- VASP 6 更新了 `ALGO=Fast`；只有 `Old Fast` 才选择 VASP 5 的旧算法。不要用模糊的版本注释替代实际版本核验。
- `NPAR`、`NSIM`、`LPLANE` 和 `LPETIM` 都不是计算正确性的必需条件；从其他机器复制这些值可能降低性能。
- 文件标题中列出多个 VASP 版本不代表其中所有标签、VTST 或 VASPsol++ 补丁都与这些版本兼容。

## 8. 目录组织、预检查与启动

### 8.1 建议目录

```text
project/
├── protocol.md
├── relax/
│   ├── INCAR
│   ├── POSCAR
│   ├── POTCAR
│   └── KPOINTS
├── static/
├── dos/
├── bands/
├── bader/
├── work-function/
├── phonon/
├── md/
├── neb/
└── dimer/
```

每个阶段保留实际使用的输入和关键输出。不要让多个作业同时写同一目录。

### 8.2 仓库预检

在本仓库根目录执行：

```bash
python3 vasp/scripts/check_inputs.py <run-directory>
```

只有在明确采用仓库原来的 CPU 性能策略时才加：

```bash
python3 vasp/scripts/check_inputs.py --strict-performance <run-directory>
```

`--strict-performance` 会执行仓库特定的旧 CPU/`NPAR` 策略检查，不代表现代 VASP、GPU 或其他集群的官方要求。脚本可以发现部分缺文件、元素映射和标签问题，但不能证明模型正确，也不能替代 VASP 自身的版本检查。发现 warning 时逐项解释。

同时人工核对授权 `POTCAR` 的段顺序和元数据：

```bash
grep 'TITEL' <run-directory>/POTCAR
grep 'ENMAX' <run-directory>/POTCAR
grep 'ZVAL'  <run-directory>/POTCAR
```

若任务在读取输入后立即退出，检查文本编码和换行符，而不是盲目修改科学参数：

```bash
file <run-directory>/INCAR <run-directory>/POSCAR <run-directory>/KPOINTS
LC_ALL=C grep -n $'\r' <run-directory>/INCAR <run-directory>/POSCAR <run-directory>/KPOINTS
```

使用 `KSPACING` 而没有 `KPOINTS` 时，从上述命令中删除不存在的文件。只有确认存在 CRLF 后才在备份副本上使用站点提供的换行符转换工具，并重新检查文件内容。

### 8.3 短试算和正式启动

按本地集群的 MPI/调度方式选择可执行文件：

```bash
<site-launcher> <vasp_std-or-other-build> > vasp.out
```

先在独立目录运行短试算，检查：

- VASP 识别的版本、构建和并行布局正确。
- `POSCAR` 元素与 `POTCAR` 标签一一对应。
- 最终 `INCAR` 只含一个主任务，没有重复关键词或遗留的替代方案。
- k 点、电子数、自旋、泛函、U/色散及对称性符合方案。
- `KPOINTS_OPT`、`LVACPOTAV`、`IBRION=44` 等版本敏感内建功能与 VTST、VASPsol++ 等扩展均符合实际版本，并在输出中识别相关标签。
- 第一个电子/离子步没有明显发散、极大力或原子重叠。
- 输出文件和重启策略符合磁盘配额。

## 9. 常见错误与修复顺序

### 9.1 元素、赝势或数组错位

症状：元素化学行为异常、电子数不符、`MAGMOM`/U 作用到错误元素。

修复：先冻结 `POSCAR` 元素顺序，再逐段核对 `POTCAR` 标签和所有逐元素/逐原子数组；不要先调收敛算法。

### 9.2 混入多个任务或启动块

症状：同一 `INCAR` 出现互相矛盾的 `IBRION`、`POTIM`、`ISIF`、`MDALGO`、`IMAGES`、声子或新算/续算标签，或者同一关键词出现多个值。

修复：回到第 2.2 节，从共同块重新装配，只保留一个主任务和一种启动方式。最终文件应删除无关方案，而不是把冲突值留作注释参数库。

### 9.3 版本、构建或补丁不兼容

先确认实际 VASP 版本、可执行文件类型和编译功能，再查对应版本的官方 Wiki。若输入依赖 `LVACPOTAV`、Improved Dimer 等版本敏感内建功能，或依赖弃用项、VTST、VASPsol++ 和外部库，必须在输出中确认标签/功能标识，不能只相信文件名。

### 9.4 电子不收敛

依次检查结构短接触、电子数/电荷、自旋初态、展宽、k 点、算法和混合设置。若结构或磁态错误，单纯增加 `NELM` 只会延长错误计算。

不要把 `NELM=200` 或 `ALGO=All` 当作第一步修复。先用第 7.1 节的稳健基线确认输入和物理状态；只有上游均正确、并且输出显示电子残差在可恢复地下降时，才临时增加 `NELM`。`ALGO=All, ISEARCH=1` 主要用于当前官方建议的磁性、DFT+U、相应 meta-GGA 或杂化泛函场景，mBJ 等只提供势的方法仍用 `ALGO=Normal`。任何恢复方案都必须重新检查最终能量、力、磁态和占据，而不能仅以“任务跑完”验收。

### 9.5 离子优化、NEB、Dimer 或 MD 不稳定

检查初始几何、固定标志、电子收敛、力精度、`POTIM`、优化器、晶胞自由度和温控参数。薄膜先确认没有压缩真空；VTST 先确认补丁实际生效；Dimer 检查 `3N` 方向、曲率及是否混入 NEB 标签；MD 先用短 NVE 或相应稳定性测试检查时间步。

### 9.6 结果可运行但不可比较

检查 PAW/泛函、`ENCUT`、k 密度、展宽、自旋、U、色散、偶极/电荷/溶剂修正和参考态是否一致。重新计算不一致的成员，而不是在表格中事后修补。

## 10. 完成输入后的验收清单

- [ ] 四类输入齐全，或明确记录以 `KSPACING` 取代 `KPOINTS`。
- [ ] `POSCAR` 已可视化，元素数、坐标模式、有效数字和固定标志正确；改真空后笛卡尔位置未被意外缩放。
- [ ] `POTCAR` 来自授权来源，species 顺序、`TITEL`、`ENMAX`、`ZVAL`、库版本和校验值已记录。
- [ ] 最终 `INCAR` 由共同块和一个主任务块组成，没有重复或互斥关键词。
- [ ] 新算/续算方式与实际存在的 `WAVECAR`、`CHGCAR`、`POSCAR` 相符。
- [ ] `ENCUT`、k 点、真空、展宽和其他敏感参数有收敛计划。
- [ ] 电荷、自旋、磁矩、DFT+U、色散、对称性和偶极处理均为主动选择。
- [ ] 任务标签与静态、弛豫、DOS/能带、Bader/功函数、声子、AIMD、NEB/CI-NEB 或 Improved Dimer 的目标一致。
- [ ] Bader、功函数和其他后处理所需输出已显式开启，并确认磁盘空间足够。
- [ ] Improved Dimer 的 `3N` 方向与原子顺序一致，且没有混入 NEB 或 VTST 标签。
- [ ] 若使用 VTST 或 VASPsol++，已核对可执行文件的实际补丁版本和功能标识。
- [ ] 仓库预检通过，所有 warning 已解释。
- [ ] 短试算已检查输入回显、电子/离子行为和输出体积。
- [ ] 生产目录、启动命令、软件版本和资源配置可复现。

## 11. 官方资料依据

- [VASP Wiki: Input](https://vasp.at/wiki/Input)
- [VASP Wiki: Input files](https://vasp.at/wiki/Input_files)
- [VASP Wiki: POSCAR](https://vasp.at/wiki/POSCAR)
- [VASP Wiki: POTCAR](https://vasp.at/wiki/POTCAR)
- [VASP Wiki: Preparing a POTCAR](https://vasp.at/wiki/Preparing_a_POTCAR)
- [VASP Wiki: Calculation setup](https://vasp.at/wiki/Calculation_setup)
- [VASP Wiki: KPOINTS](https://vasp.at/wiki/KPOINTS)、[KSPACING](https://vasp.at/wiki/KSPACING) 与 [KPOINTS_OPT](https://vasp.at/wiki/KPOINTS_OPT)
- [VASP Wiki: ENCUT](https://vasp.at/wiki/ENCUT)、[PREC](https://vasp.at/wiki/PREC) 与 [ALGO](https://vasp.at/wiki/ALGO)
- [VASP Wiki: EDIFF](https://vasp.at/wiki/EDIFF)、[NELM](https://vasp.at/wiki/NELM) 与 [NELMIN](https://vasp.at/wiki/NELMIN)
- [VASP Wiki: ISTART](https://vasp.at/wiki/ISTART) 与 [ICHARG](https://vasp.at/wiki/ICHARG)
- [VASP Wiki: IBRION](https://vasp.at/wiki/IBRION)、[POTIM](https://vasp.at/wiki/POTIM)、[EDIFFG](https://vasp.at/wiki/EDIFFG) 与 [Structure optimization](https://vasp.at/wiki/Structure_optimization)
- [VASP Wiki: Nudged elastic bands](https://vasp.at/wiki/Nudged_elastic_bands) 与 [Improved dimer method](https://vasp.at/wiki/Improved_dimer_method)
- [VASP Wiki: ISIF](https://vasp.at/wiki/ISIF)、[ISYM](https://vasp.at/wiki/ISYM) 与 [LREAL](https://vasp.at/wiki/LREAL)
- [VASP Wiki: ISMEAR](https://vasp.at/wiki/ISMEAR) 与 [Smearing technique](https://vasp.at/wiki/Smearing_technique)
- [VASP Wiki: LAECHG](https://vasp.at/wiki/LAECHG)
- [VASP Wiki: Computing the work function](https://vasp.at/wiki/Computing_the_work_function)、[LVHAR](https://vasp.at/wiki/LVHAR) 与 [LVACPOTAV](https://vasp.at/wiki/LVACPOTAV)
- [VASP Wiki: IVDW](https://vasp.at/wiki/IVDW) 与 [LUSE_VDW](https://vasp.at/wiki/LUSE_VDW)
- [VASP Wiki: DIPOL](https://vasp.at/wiki/DIPOL)
- [VASP Wiki: NPAR](https://vasp.at/wiki/NPAR) 与 [NCORE](https://vasp.at/wiki/NCORE)
- [VASP Wiki: MDALGO](https://vasp.at/wiki/MDALGO)
- [VASP Wiki: Phonons from finite differences](https://vasp.at/wiki/Phonons_from_finite_differences)
- [VASP tutorials](https://vasp.at/tutorials/latest/)
- [VASPsol++ 项目仓库与当前输入说明](https://github.com/VASPsol/VASPsol/)
- [VTST Tools](https://theory.cm.utexas.edu/vtsttools/) 与 [VTST optimizers](https://theory.cm.utexas.edu/vtsttools/optimizers.html)（项目站点可能拒绝自动抓取；需在普通浏览器中访问）


## 12. 版权与许可
MIT License

Copyright (c) 2026 guohq-1(Guo Hengquan)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
