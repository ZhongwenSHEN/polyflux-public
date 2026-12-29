<div align="center">

# PolyFlux

**自研 C++20 / MPI 分布式非结构多面体有限体积 CFD 求解器**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](#public-status)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20MPI-0f766e.svg)](docs/architecture.md)
[![Method](https://img.shields.io/badge/method-Polyhedral%20FVM-0f766e.svg)](#核心能力矩阵)
[![Tests](https://img.shields.io/badge/CTest-233%2F233%20passed-16a34a.svg)](docs/benchmarks.md#1-build-matrix-and-regression-integrity-v134)
[![Version](https://img.shields.io/badge/version-v13.4-64748b.svg)](#架构概览)
[![Core Solver](https://img.shields.io/badge/core%20solver-proprietary%20(closed--source)-334155.svg)](#public-status)

</div>

<a id="public-status"></a>

> **公开技术展示仓库** — 本仓库展示 **PolyFlux v13.4** 的整体架构、数值方法、工程基准测试与仿真结果图集。核心求解器保持闭源，本仓库暂不分发源码与预编译二进制包。

---

PolyFlux 是一个基于 C++20 与 MPI 开发的分布式非结构多面体有限体积（FVM）通用 CFD 求解器。支持任意非结构多面体与 Poly-Hexcore 网格，提供稳态与瞬态 `4x4` 压力-速度块耦合求解器以及传统分离式 SIMPLE/PISO/PIMPLE 族，覆盖旋转机械（MRF、非共形 AMI、刚体滑移网格、混合平面）、多区域共形流固共轭传热（CHT，含固-固接触热阻与 Boussinesq 浮升力）以及两相 VOF。

[![159 万单元液冷散热器三维冷却液流线](assets/coolant-paths.webp)](assets/polyflux-cover.png)

如需离线播放全部 MP4 视频并浏览全部高清仿真云图、几何网格图及定量验证曲线，请先克隆或下载完整仓库，然后在本地浏览器中打开 [`assets/index.html`](assets/index.html)。

---

## 核心能力矩阵

| 领域 | 已实现能力 | 适用边界说明 |
|---|---|---|
| 稳态块耦合（`steadyCoupled`） | `4x4` 压力-速度块系统 + `CPR-AMG` / `Block-DILU` 预处理 + `FGMRES` + 基于质量守恒误差的内迭代容差自适应控制 | 支持层流与 `k-omega SST`、静止共形等温与传热、MRF（隐式 `3x3` Coriolis）及已验证内流静态 `plane` / `coaxialCylinder` AMI |
| 瞬态块耦合（`transientBlock`） | `transientPimple` 下的 `4x4` 块耦合 BDF2 / Euler 时间积分 | 支持共形域与刚体旋转滑移网格（含动态 GCL）；当前限定单相等温 |
| 分离式基线求解族 | `steadySimple`（含点耦合、伪时间推进、坏单元压力保护）、`transientPiso`、`transientPimple` | 跨版本回归测试结果保持逐字节一致 |
| 旋转机械与非共形接口 | 冻结 MRF、静态非共形 AMI（平面 / 同轴圆柱）、刚体旋转滑移网格（ALE + 最小范数稀疏 GCL）、轴对称混合平面 | 动态 GCL 与 AMI 净质量通量误差达 `1e-16` 至 `1e-15` 舍入量级 |
| 传热与多相流 | 多区域共形 CHT（流-固、含有限接触热阻 `R"` 的固-固接触）、流体能量方程、Boussinesq 浮力、两相 VOF | 稳态热块限定静止单相常物性；旋转传热、辐射与非共形热块不在当前范围 |
| 湍流与离散格式 | `k-omega SST` + `y+` 自适应 `Automatic` 壁面处理、调和扩散插值、WLSQ 梯度、Venkatakrishnan / Barth-Jespersen 限制器、`linearUpwind` | 兼顾粘性底层与对数律壁面尺度 |
| 商业生态兼容与续算 | 原生直读 Fluent 22.1/22.2 ASCII `.msh`/`.cas`（XF）与 HDF5 `.msh.h5`/`.cas.h5`（CFF）、`strict` / `stabilised` 几何准入、`CFDRST1` 分布式二进制检查点 | 支持逐字节精确续算与跨模式 `warmStart`，绑定控制状态指纹 |

---

## 架构概览

PolyFlux 采用严格无环的 **L0-L12** 分层依赖结构：

```mermaid
flowchart LR
    L0["L0-L3<br/>基础类型、PolyMesh、<br/>场对象、LDU 矩阵"] --> L4["L4-L6<br/>SIMPLE/PISO/PIMPLE、<br/>WLSQ、高阶对流、<br/>k-omega SST"]
    L4 --> L7["L7<br/>MPI 网格、通讯、<br/>AMG/Krylov、VTK"]
    L7 --> L8["L8-L10<br/>MRF、能量/CHT、<br/>接触热阻、VOF"]
    L8 --> L11["L11-L12<br/>XF/CFF 导入、<br/>AMI/滑移、4x4 BSR<br/>CPR-AMG & FGMRES"]
```

`v13.4` 核心代码约 78,400 行 C++20，划分为 46 份可独立编译的公共接口头文件与 38 个静态库，并在 `-Wall -Wextra -Werror` 严格编译下通过 233/233 项 CTest。各层职责、块耦合求解流程、接触热导公式与检查点契约见 [`docs/architecture.md`](docs/architecture.md)。

---

## 仿真结果图集

以下全部图像与动画均直接由 PolyFlux 已保存的真实计算场生成。着色表面由相邻单元值插值至网格节点，截面图在各材料域内插值，流线与示踪粒子由保存的速度场积分得到。

### 液冷微通道散热器（159 万单元，共形 CHT）

1,586,921 单元全正交六面体网格（冷却液与铝固体域，底面热流 `250 kW/m^2`，入口 `300 K` / `0.25 m/s`）。扫描动画沿流向遍历 `120 mm` 长度，速度图中固体区域以灰色掩膜显示。

![液冷散热器横截面扫描动画](assets/cooling-scan.webp)

链接：[封面 PNG](assets/polyflux-cover.png) | [封面 MP4](assets/coolant-paths.mp4) | [横截面 PNG](assets/liquid-cooling.png) | [扫描 MP4](assets/cooling-scan.mp4)

网格由配套自研网格引擎 [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public) 生成：`1,176,678` 流体 + `410,243` 铝固体正交六面体单元，共享 `40,783` 张共形流固界面面片。

<details>
<summary>几何与共形正交六面体网格细节（PolyPrism）</summary>

![液冷微通道散热器几何与共形正交六面体网格](assets/mesh-microchannel-heat-sink.png)

</details>

### NREL Phase VI 风力机（165 万单元，三 AMI 滑移网格）

整圈 72 步非定常滑移（`5 deg/step`，来流 `7 m/s`，转速约 `72 rpm`，`1,648,601` 单元，三道非共形 AMI 交界面）。推力与扭矩曲线采用真实的 72 步历史记录，叶片表面着色采用 `360 deg` 终态压力快照。

![NREL Phase VI 整圈旋转与气动载荷历史](assets/rotor-loads.webp)

![稳态 MRF 与整圈滑移网格的轴向速度尾流对比](assets/rotor-wake.png)

链接：[载荷 PNG](assets/wind-turbine.png) | [载荷 MP4](assets/rotor-loads.mp4) | [尾流对比 PNG](assets/rotor-wake.png)

### 自然对流与混合对流

**封闭方腔自然对流（`Ra = 1e6`）**：`96 x 96` 拉伸网格，壁面平均 `Nu = 8.8334`，示踪粒子按 `8x` 仿真速度推进。

![方腔自然对流循环动画](assets/buoyant-flow.webp)

**混合对流共轭传热通道（`Ri = 1`）**：底面加热固体域与上方流体耦合的双区域算例（`1,920` 单元）。

![混合对流共轭传热通道](assets/mixed-convection.png)

链接：[自然对流 PNG](assets/natural-convection.png) | [循环 MP4](assets/buoyant-flow.mp4) | [混合对流 PNG](assets/mixed-convection.png)

### 固-固接触热阻与五域双芯片封装

**三域冷板接触热阻对比**：理想接触（`R" = 0`）与有限接触热阻（`R" = 2e-4 m^2 K/W`）对照，界面面积加权温跳由 `0` 升至 `5.32 K`，铝-铜界面热流量由 `32.21 W` 降至 `3.19 W`。

![固-固接触热阻对照图](assets/thermal-contact.png)

**五域双芯片封装**：爆炸图分离展示两颗热源芯片（`55` 与 `32 kW/m^2`）、塑封层、均热板及冷却液域（`3,456` 单元），两颗芯片最高温度分别为 `320.49 K` 和 `319.65 K`。

![五域双芯片封装爆炸图](assets/dual-chip.png)

---

## 数值验证与确认

以下定量结果直接取自已封存的真实计算记录，并明确区分验证性质：**数值方法验证**（时间收敛阶）、**预处理扩展性**、**求解器一致性对比验证**（`4x4` 块耦合与分离式 `SIMPLE`/`PIMPLE`）、**外部文献基准对比**与**商业软件交叉验证**（实验总载荷对照见下文交叉验证小节）。每个算例均已注明真实网格来源。

### CPR-AMG 预处理网格加密扩展性

*类别：预处理扩展性。* 方腔网格加密测试（`8 x 8` 至 `64 x 64`，`MPI-4`，内迭代相对容差 `1e-6`，结构笛卡尔方腔网格）。在该加密范围内，`P2`（`CPR + Block-DILU`）平均 `FGMRES` 迭代次数保持在 `13.2` 至 `19.8`，而仅使用 `Block-DILU` 的 `P1` 在 `64 x 64` 网格上触及 `120` 步上限。

![MPI-4 下 CPR-AMG 与 Block-DILU 网格加密扩展曲线](assets/validation-cpr-amg-scaling.png)

### 稳态气动与壁面摩阻基准 *(求解器一致性与近壁分辨率)*

**NASA TMR 2DZP 湍流平板** *(网格来源：由 NASA TMR 2DZP 公开二维结构基准网格派生；每档 `8,704` 单元，首层高度分别为 `0.12 mm` 与 `1.50 mm`，标称 `y+ ~ 11` / `~ 141`，实测面积平均 `y+ = 11.23` / `141.08`；该派生算例顶部采用 `pressureOutlet`、`p = 0`)*：对比两套网格（`G2`、`G4`）下沿平板的局部摩阻系数 `Cf` 分布（`Cf x 1000` 随 `x (m)` 变化）及积分阻力系数 `Cd` 的迭代收敛历程（`Cd x 1000` 随外迭代步变化；图中 `C2` 表示平板算例组，`P1` 为 `Block-DILU`，`P2` 为 `CPR + Block-DILU`）。在 `Cf`、`Cd` 与面积平均 `y+` 三项指标上，图中原型 `P1`/`P2` 与分离式 `SIMPLE` 的最大相对差 `<= 3.93e-7`（实测 `3.922e-7`），生产版 `steadyCoupled` 的最大相对差 `<= 3.84e-7`（实测 `3.838e-7`），同时在 `MPI-1` 下外迭代步数显著减少。

<details>
<summary>计算域、边界条件与近壁网格首层对比（NASA TMR 2DZP）</summary>

![NASA TMR 2DZP 湍流平板边界条件与近壁网格间距对比](assets/mesh-flat-plate.png)

</details>

![湍流平板局部摩阻系数 Cf 沿程分布与积分阻力 Cd 迭代收敛历程](assets/validation-flat-plate-cf.png)

**NACA 0012 翼型（`10 deg`，`k-omega SST`）** *(网格来源：由 NASA TMR 2DN00 公开二维结构 C 型网格派生；每档 `28,896` 单元，属于相同单元数下的近壁分辨率对照而非全局网格加密；标称细网 `y+ ~ 1` / 粗网 `~ 50`，`10 deg` 工况实测 `y+ = 0.94` / `46.52`)*：冷启动下的升力（`Cl`）、阻力（`Cd`）与俯仰力矩（`Cm`）收敛对比（`SIMPLE`、`Block-DILU` `P1`、`CPR + Block-DILU` `P2`；图中 `C3` 表示翼型算例组，`G1`/`G3` 分别为细/粗近壁网格）。

![NACA 0012 远场 C 型网格、尾迹拓扑及前尾缘局部放大](assets/mesh-naca-0012-domain.png)

<details>
<summary>同尺度前缘近壁网格首层高度对比（标称 y+ ~ 1 vs y+ ~ 50）</summary>

![NACA 0012 细网与粗网前缘近壁间距同尺度对比](assets/mesh-naca-0012-wall-spacing.png)

</details>

![NACA 0012 10 度攻角升阻力与力矩收敛曲线](assets/validation-naca0012-loads.png)

### 瞬态时间精度验证与滑移网格块耦合 *(数值方法验证与求解器一致性对比验证)*

**旋转圆环算例时间步加密验证（`MPI-4`，*数值方法验证*）**：以 `dt = 0.0025 s` 为参考轨迹，在 `dt = 0.04, 0.02, 0.01 s` 下统计转子体加权速度 RMS 误差（图题 `S1` 表示该瞬态验证组，与下文 NREL 敏感性试验 `S1` 无关）。分离式 `PIMPLE` 与 `4x4` 块耦合的 RMS 误差相差不超过 `2e-10 m/s`（相对差 `< 3e-6`），自由流保持误差 `<= 4.14e-14 m/s`，最大 `GCL <= 3.29e-15`，一阶 `Euler` 实测阶 `1.010 / 1.005`，二阶 `Backward (BDF2)` 实测阶 `1.939 / 2.005`。

![旋转圆环 Euler 与 BDF2 时间步加密收敛阶曲线](assets/validation-temporal-order.png)

**瞬态离心泵滑移网格（`5 deg` 至 `60 deg`，*求解器一致性对比验证*）** *(网格来源：由配套自研网格引擎 [PolyPrism](https://github.com/ZhongwenSHEN/polyprism-public) 生成；共 `144,227` 个多面体单元 — 叶轮 `78,650` + 蜗壳 `65,577` — 非共形圆柱 AMI 交界面叶轮侧 `2,443` 面、蜗壳侧 `2,802` 面；图题 `S3` 表示瞬态泵算例组，与下文 NREL 步长加密组 `S3` 无关)*：按转子相位对比分离式 `PIMPLE` 与 `4x4` 块耦合的总压升、转子轴矩、单步外校正次数（`20` 降至 `6`）及单步墙钟耗时。图中单次原型轨迹加速比为 `3.39x`（峰值 RSS `1.27x`），生产三对中位加速比达 `3.67x`（峰值 RSS `1.24x`）。

![离心泵三维流体域、叶轮蜗壳分区与 AMI 网格剖面](assets/mesh-centrifugal-pump.png)

<details>
<summary>非共形圆柱 AMI 交界面展开与网格叠加（PolyPrism）</summary>

![离心泵非共形圆柱 AMI 交界面展开与网格叠加](assets/mesh-centrifugal-pump-interface.png)

</details>

![离心泵滑移网格 PIMPLE 与 4x4 块耦合瞬态对比曲线](assets/validation-pump-sliding.png)

### 自然对流方腔定量剖面（`Ra = 10^3` 至 `10^6`） *(求解器一致性对比验证与外部基准)*

`48 x 48` 拉伸结构网格（`Pr = 0.71`，`MPI-4`）下的热壁面局部 Nusselt 数（`Nu`）与方腔中心无量纲竖向速度（`vL/alpha`）剖面。块耦合与同网 `SIMPLE` 的壁面平均 `Nu` 相对差不超过 `5.7e-7`（分别为 `+0.000057%`、`+0.000042%`、`+0.000025%`，平均 `Nu = 1.11740`、`4.52219`、`8.85907`）；在加密至 `96 x 96` 后，`Ra = 10^6` 平均 `Nu = 8.8334`，较外部 de Vahl Davis 基准（`8.817`）相对偏差 `+0.186%`。

![封闭方腔自然对流热壁 Nusselt 数与竖向速度剖面对比](assets/validation-natural-convection-profiles.png)

### NREL Phase VI 风力机：计算域、测压站位与商业软件交叉验证

*类别：商业软件交叉验证。* *(网格来源：由 ANSYS Fluent Meshing Watertight Geometry 工作流生成 — 共 `1,648,601` 单元，三道非共形 AMI 交界面转子侧分别为前盘 `3,355`、圆柱面 `3,401`、后盘 `3,379` 面片 — 由 PolyFlux 原生 HDF5 `.cas.h5` 直读。)*

![NREL Phase VI 整体计算域与三道 AMI 界面拆分图](assets/mesh-wind-turbine-domain.png)

![NREL Phase VI 叶片表面网格、五个径向测压站及前缘近壁网格](assets/mesh-wind-turbine-blade.png)

<details>
<summary>全部五个径向叶片截面与 110 个投影测压孔坐标（r/R = 30.0% 至 95.0%）</summary>

![NREL Phase VI 五个径向叶片截面与全部 110 个测压孔位置](assets/mesh-wind-turbine-pressure-stations.png)

</details>

**五个径向截面的弦向压力系数分布**：在 `110` 个实验测压孔坐标（`r/R = 30.0%, 46.6%, 63.3%, 80.0%, 95.0%`，NREL Table B-1 测压孔位）提取的三组数值计算结果：PolyFlux 稳态 MRF（`Native B1`）、PolyFlux `360 deg` 滑移快照与 Fluent 稳态参照。图中未叠加实验测量的 `Cp` 散点，不包含实验 `Cp` 曲线验证；实验总载荷对照见下文交叉验证小节。

![NREL Phase VI 五个径向截面 110 个测压孔位的弦向压力系数数值对比](assets/validation-nrel-cp-taps.png)

**前 `35 deg` 滑移外校正次数敏感性 vs Fluent**：各组 PolyFlux 敏感性试验（`S0`：`5 deg`/20 次外校正，`S1`：`5 deg`/60 次外校正，`S2b`：调整松弛/20 次，`S3`：`2.5 deg`/20 次）采用相同的 MRF 初始场（`G1915`，`0 deg: 1,236.1 N / 789.4 N m`），Fluent 参照算例（`A5`，`0 deg: 1,170.5 N / 732.8 N m`）采用其独立计算得到的 MRF 初始场。提高外校正次数（`S1`）时，`35 deg` 瞬时轴矩为 `759.66 N m`（Fluent 为 `766.40 N m`，相对差 `-0.88%`）。

![NREL Phase VI 前 35 度滑移外校正敏感性与 Fluent 对比曲线](assets/validation-nrel-phase-sweeps.png)

---

## 代表性基准验证摘要

完整基准表格、构建与回归汇总、内存倍率及验证披露说明见 [`docs/benchmarks.md`](docs/benchmarks.md)。

### 稳态块耦合 vs 分离式 SIMPLE

| 算例 | 网格与并行 | 墙钟加速比 | 峰值 RSS 倍率 | 关键精度与守恒指标 |
|---|---|---:|---:|---|
| 液冷微通道散热器（CHT） | 159 万六面体，MPI-16 | `3.03x`（`5,630 -> 1,861 s`） | `1.25x` | `dT_max = 0.016 K`，`dPt = +0.056%`，界面不平衡 `3.29e-15` |
| 液冷散热器粗网（CHT） | 35.7 万多面体，MPI-16 | `5.35x`（`1,762 -> 329 s`） | `1.22x` | `dT_max = 0.006 K`，`dPt = -0.111%`，界面不平衡 `2.72e-15` |
| 高导热比散热器（CHT） | 1.4 万多面体，MPI-4 | `5.90x-6.09x` | `1.00x-1.01x` | `dT_max = 1.57e-5 K`，界面不平衡 `9.43e-16` |
| 液冷散热器等温流体域 | 118 万六面体，MPI-16 | `2.85x`（`2,362 -> 829 s`） | `1.54x` | 压降与 `y+` 最大相对偏差 `<= 0.089%` |
| NASA TMR 2DZP 平板（两档） | 2D SST，MPI-1 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | `Cf / Cd / y+` 最大相对差 `<= 3.84e-7`（生产版） |
| NACA 0012 翼型（10 deg，两档） | 2D SST，MPI-4 | `3.44x` / `7.76x`（研究收敛门限） | `1.18x` / `1.15x` | 相近残差水平下（`Rk20 ~ 6e-7`）`Cm` 相对差 `0.00778%` |
| 方腔自然对流（`Ra = 1e6`） | `96 x 96`，MPI-1 / MPI-4 | `2.50x` / `1.79x` | `1.15x` / `1.03x` | 平均 `Nu = 8.8334`（较 de Vahl Davis `8.817` 偏差 `+0.186%`） |
| 双 AMI 轴流风扇（MRF） | 13.9 万单元，MPI-8 | `1.95x`（`1,963 -> 1,006 s`） | - | 载荷最大偏差 `0.445%`，AMI 净误差 `7.11e-15 kg/s` |
| 高静压离心泵（MRF） | 14.4 万单元，MPI-8 | `1.56x` 等步 / `3.08x` 辅助统计区间 | - | 539 步收敛（分离式达到 1,500 步上限） |

### 瞬态块耦合 BDF2 vs 分离式 PIMPLE

| 算例 | 并行 | 三对中位加速比 | 最坏 RSS 倍率 | 关键指标 |
|---|---|---:|---:|---|
| 旋转圆环算例时间阶验证 | MPI-4 | - | - | Euler `1.005-1.010`，BDF2 `1.939-2.005`，`GCL = 3.29e-15` |
| 方腔瞬态（36 步） | MPI-1 / MPI-4 | `2.13x` / `2.04x` | `1.18x` / `1.07x` | 平均外校正 `8 -> 3.14`，`uL2 <= 0.094%` |
| 离心泵滑移（12 步） | MPI-8 | `3.67x`（严格档 `2.30x`） | `1.24x` | `dPt = 0.085%`，轴矩 `0.325%`，AMI `3.55e-15 kg/s`，`GCL = 2.06e-16` |
| 三 AMI 风机滑移（12 步） | MPI-8 | `1.81x`（严格档 `1.45x`） | `1.25x` | 推力 `0.188%`，轴矩 `0.487%`，AMI `1.78e-15 kg/s`，`GCL = 3.24e-16` |

### 商业软件及公开实验交叉验证

- **159 万液冷散热器 vs Fluent 22.1（同网同物性）**：出口质量加权温升相对差约 `+0.000272%`（`1.437254 K` vs `1.437250 K`），通道壁面 `y+` P95 相对差约 `+0.033%`（`1.37965` vs `1.37919`）。底面峰温相差 `+7.421 K`（`408.119 K` vs `400.698 K`，相对于 `300 K` 温升 `100.698 K` 偏高 `+7.369%`），单因子归因表明 `90.1%`（`+6.686 K`）源自近壁 `k-omega SST` 的 `omega` 处理差异引起的流体内湍流热扩散差异。
- **NREL Phase VI 整圈 72 步滑移 vs Fluent / 实验**：`72/72` 步全部接受且零拒步，最大动态 `GCL = 7.87e-16`，三道 AMI 最大净质量通量误差 `<= 1.14e-13 kg/s`。以下三类对比指标须严格区分：
  1. *`35 deg` 相位瞬时轴矩 vs Fluent（各自独立 MRF 初场）*：将 PolyFlux 外校正次数从 `20` 增至 `60` 时，`35 deg` 轴矩为 `759.66 N m`（Fluent 为 `766.40 N m`，相对差 `-0.88%`）；该数值仅适用于该特定相位和设置，不代表整圈平均或实验预测误差。
  2. *PolyFlux 第一圈平均载荷（`5 deg`–`360 deg`）*：平均推力为 `996.85 N`，平均扭矩为 `473.30 N m`。
  3. *实验稳态载荷*：实测推力为 `1,150.0 N`（第一圈相对偏差约 `-13.32%`），实测扭矩为 `796.0 N m`（第一圈相对偏差约 `-40.54%`）。当前仅完成一圈计算，尚未建立周期稳定尾流状态，现有结果不足以确认周期平均气动载荷的实验预测精度；尚未达到周期稳定状态可能是偏差来源之一，但未经进一步验证不能将全部误差归因于此。

---

## 已知边界

- **能力边界**：开放外流大型风轮的稳态块耦合（`steadyCoupled`）、旋转域 CHT、非共形热块耦合、辐射换热、变物性与可压缩流动暂不在当前已验证的适用范围内。
- **极限高静压泵等预算说明**：在 25.9 万单元极端静压离心泵算例上，块耦合与分离式在 1,500 步等预算下主要统计区间的压升与轴矩偏差分别为 `1.34%` 与 `1.27%`，但局部峰值 `k` 与涡黏度裁剪占比仍偏高，与宏观载荷结果分开列示。
