<div align="center">

# PolyFlux

**自研 C++20 / MPI 分布式非结构多面体有限体积 CFD 求解器**

[English](README.md) · [简体中文](README_zh.md)

[![Status](https://img.shields.io/badge/status-Public%20Technical%20Preview-2563eb.svg)](docs/benchmarks.md)
[![Kernel](https://img.shields.io/badge/kernel-C%2B%2B20%20%2F%20MPI-0f766e.svg)](docs/architecture.md)
[![Method](https://img.shields.io/badge/method-Polyhedral%20FVM-0f766e.svg)](docs/architecture.md)
[![Tests](https://img.shields.io/badge/CTest-233%2F233%20passed-16a34a.svg)](docs/benchmarks.md)
[![Version](https://img.shields.io/badge/version-v13.4-64748b.svg)](docs/benchmarks.md)
[![Core Solver](https://img.shields.io/badge/core%20solver-proprietary%20(closed--source)-334155.svg)](#已知边界)

</div>

> **公开技术展示仓库** — 本仓库展示 **PolyFlux v13.4** 的整体架构、数值方法、工程实测基准与仿真结果图集。核心求解器保持闭源，本仓库暂不分发源码与预编译二进制包。

---

PolyFlux 是一个基于 C++20 与 MPI 开发的分布式非结构多面体有限体积（FVM）通用 CFD 求解器。支持任意非结构多面体与 Poly-Hexcore 网格，提供稳态与瞬态 `4x4` 压力-速度块耦合求解器以及传统分离式 SIMPLE/PISO/PIMPLE 族，覆盖旋转机械（MRF、非共形 AMI、刚体滑移网格、混合平面）、多区域共形流固共轭传热（CHT，含固-固接触热阻与 Boussinesq 浮升力）以及两相 VOF。

[![159 万单元液冷散热器三维冷却液流线](assets/coolant-paths.webp)](assets/polyflux-cover.png)

如需离线播放全部 MP4 视频及查看高分辨率原图，可在本地打开 [`assets/index.html`](assets/index.html)。

---

## 核心能力矩阵

| 领域 | 已实现能力 | 适用边界说明 |
|---|---|---|
| 稳态块耦合（`steadyCoupled`） | `4x4` 压力-速度块系统 + `CPR-AMG` / `Block-DILU` 预处理 + `FGMRES` + 质量预算自适应内解 | 支持层流与 `k-omega SST`、静止共形等温与传热、MRF（隐式 `3x3` Coriolis）及已验证内流静态 `plane` / `coaxialCylinder` AMI |
| 瞬态块耦合（`transientBlock`） | `transientPimple` 下的 `4x4` 块耦合 BDF2 / Euler 时间积分 | 支持共形域与刚体旋转滑移网格（含动态 GCL）；当前限定单相等温 |
| 分离式基线求解族 | `steadySimple`（含点耦合、伪时间推进、坏单元压力保护）、`transientPiso`、`transientPimple` | 跨版本保持逐字节零回归检查 |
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

`v13.4` 核心代码约 78,400 行 C++20，划分为 46 份自包含公开头文件与 38 个静态库，并在 `-Wall -Wextra -Werror` 严格编译下通过 233/233 项 CTest。各层职责、块耦合求解流程、接触热导公式与检查点契约见 [`docs/architecture.md`](docs/architecture.md)。

---

## 仿真结果图集

以下全部图像与动画均直接由 PolyFlux 已保存的真实计算场生成。着色表面由相邻单元值插值至网格节点，截面图在各材料域内插值，流线与示踪粒子由保存的速度场积分得到。

### 液冷微通道散热器（159 万单元，共形 CHT）

1,586,921 单元全正交六面体网格（冷却液与铝固体域，底面热流 `250 kW/m^2`，入口 `300 K` / `0.25 m/s`）。扫描动画沿流向遍历 `120 mm` 长度，速度图中固体区域以灰色掩膜显示。

![液冷散热器横截面扫描动画](assets/cooling-scan.webp)

链接：[封面 PNG](assets/polyflux-cover.png) | [封面 MP4](assets/coolant-paths.mp4) | [横截面 PNG](assets/liquid-cooling.png) | [扫描 MP4](assets/cooling-scan.mp4)

### NREL Phase VI 风力机（165 万单元，三 AMI 滑移网格）

整圈 72 步非定常滑移（`5 deg/step`，来流 `7 m/s`，转速约 `72 rpm`，`1,648,601` 单元，三道非共形 AMI 交界面）。推力与扭矩曲线采用真实的 72 步历史记录，叶片表面着色采用 `360 deg` 终态压力快照。

![NREL Phase VI 整圈旋转与气动载荷历史](assets/rotor-loads.webp)

![稳态 MRF 与整圈滑移网格的轴向速度尾流对比](assets/rotor-wake.png)

链接：[载荷 PNG](assets/wind-turbine.png) | [载荷 MP4](assets/rotor-loads.mp4) | [尾流对比 PNG](assets/rotor-wake.png)

### 自然对流与混合对流

左图：`Ra = 1e6` 封闭方腔自然对流（`96 x 96`，壁面平均 `Nu = 8.8334`，示踪粒子按 `8x` 仿真速度推进）。右图：`Ri = 1` 混合对流 CHT 通道（底面加热固体域与上方流体耦合）。

![方腔自然对流循环动画](assets/buoyant-flow.webp)

![混合对流共轭传热通道](assets/mixed-convection.png)

链接：[自然对流 PNG](assets/natural-convection.png) | [循环 MP4](assets/buoyant-flow.mp4) | [混合对流 PNG](assets/mixed-convection.png)

### 固-固接触热阻与五域双芯片封装

左图：三域冷板理想接触（`R" = 0`）与有限接触热阻（`R" = 2e-4 m^2 K/W`）对照，界面面积加权温跳由 `0` 升至 `5.32 K`，铝-铜界面热流量由 `32.21 W` 降至 `3.19 W`。右图：五域双芯片封装爆炸图，两颗热源芯片最高温度分别为 `320.49 K` 和 `319.65 K`。

![固-固接触热阻对照图](assets/thermal-contact.png)

![五域双芯片封装爆炸图](assets/dual-chip.png)

---

## 数值验证与定量对比曲线

以下定量验证曲线直接取自已封存的真实计算验证结果，涵盖 `4x4` 块耦合（`CPR-AMG` / `Block-DILU`）与分离式 `SIMPLE`/`PIMPLE` 对比、时间收敛阶、商业软件对拍及实验测压站位验证。

### CPR-AMG 预处理网格无关性扩展

方腔网格加密测试（`8 x 8` 至 `64 x 64`，`MPI-4`，内迭代相对容差 `1e-6`）。`P2`（`CPR + Block-DILU`）平均 `FGMRES` 迭代次数保持平缓（`13.2` 至 `19.8`），而仅使用 `Block-DILU` 的 `P1` 在 `64 x 64` 网格上触及 `120` 步上限。

![MPI-4 下 CPR-AMG 与 Block-DILU 网格加密扩展曲线](assets/validation-cpr-amg-scaling.png)

### 稳态气动与壁面摩阻基准

**NASA TMR 2DZP 湍流平板**：两套网格（`G2`、`G4`）的当地摩阻系数（`Cf x 1000`）与积分阻力（`Cd x 1000`）收敛历程。块耦合（`P1`、`P2`）与分离式 `SIMPLE` 终态曲线完全重合（相对差 `<= 3.93e-7`），外迭代步数显著减少。

![湍流平板当地摩阻与积分阻力收敛对比](assets/validation-flat-plate-cf.png)

**NACA 0012 翼型（`10 deg`，`k-omega SST`）**：两套网格（`G1`、`G3`）冷启动下的升力（`Cl`）、阻力（`Cd`）与俯仰力矩（`Cm`）收敛对比（`SIMPLE`、`Block-DILU` `P1`、`CPR + Block-DILU` `P2`）。

![NACA 0012 10 度攻角升阻力与力矩收敛曲线](assets/validation-naca0012-loads.png)

### 瞬态时间精度阶与滑移网格块耦合

**旋转圆环时间步加密验证（`MPI-4`）**：以 `dt = 0.0025 s` 为参考轨迹，在 `dt = 0.04, 0.02, 0.01 s` 下统计转子体加权速度 RMS 误差。分离式 `PIMPLE` 与 `4x4` 块耦合曲线完全重合，一阶 `Euler` 实测阶 `1.010 / 1.005`，二阶 `Backward (BDF2)` 实测阶 `1.939 / 2.005`。

![旋转圆环 Euler 与 BDF2 时间步加密收敛阶曲线](assets/validation-temporal-order.png)

**瞬态离心泵滑移网格（`5 deg` 至 `60 deg`）**：按转子相位对比分离式 `PIMPLE` 与 `4x4` 块耦合的总压升、转子轴矩、单步外校正次数（`20` 降至 `6`）及单步墙钟耗时。图中单次原型轨迹加速比为 `3.39x`（峰值 RSS `1.27x`），生产三对中位加速比达 `3.67x`（峰值 RSS `1.24x`）。

![离心泵滑移网格 PIMPLE 与 4x4 块耦合瞬态对比曲线](assets/validation-pump-sliding.png)

### 自然对流方腔定量剖面（`Ra = 10^3` 至 `10^6`）

`48 x 48` 拉伸网格（`Pr = 0.71`，`MPI-4`）下的热壁面局部 Nusselt 数（`Nu`）与方腔中心无量纲竖向速度（`vL/alpha`）剖面，耦合求解与分离式 `SIMPLE` 在三个数量级 Rayleigh 数下高度一致（平均 `Nu` 分别为 `1.11740`、`4.52219`、`8.85907`；加密至 `96 x 96` 后 `Ra = 10^6` 达 `Nu = 8.8334`，与 de Vahl Davis 基准 `8.817` 相差 `0.186%`）。

![封闭方腔自然对流热壁 Nusselt 数与竖向速度剖面对比](assets/validation-natural-convection-profiles.png)

### NREL Phase VI 叶片 110 测压孔压力分布与外校正敏感性

**五主站展向压力系数（`r/R = 30.0%` 至 `95.0%`）**：110 个 NREL Table B-1 测压孔位上的弦向 `Cp` 分布，对比 PolyFlux 稳态 MRF、`360 deg` 滑移快照与 Fluent 稳态结果。

![NREL Phase VI 五个展向截面 110 测压孔压力系数对比](assets/validation-nrel-cp-taps.png)

**前 `35 deg` 滑移外校正次数敏感性 vs Fluent**：同源 MRF 初场下的推力、轴矩、末步真实残差及 `L1` 质量缺陷（`S0`：`5 deg`/20 次外校正，`S1`：`5 deg`/60 次外校正，`S2b`：调整松弛/20 次，`S3`：`2.5 deg`/20 次，`A5`：Fluent 参照）。提高外校正次数（`S1`）可将 `35 deg` 轴矩恢复至 `759.66 N m`（Fluent 为 `766.40 N m`，相对差 `-0.88%`）。

![NREL Phase VI 前 35 度滑移外校正敏感性与 Fluent 对比曲线](assets/validation-nrel-phase-sweeps.png)

---

## 代表性基准验证摘要

完整表格、收敛判据、内存比及验证边界说明见 [`docs/benchmarks.md`](docs/benchmarks.md)。

### 稳态块耦合 vs 分离式 SIMPLE

| 算例 | 网格与并行 | 墙钟加速比 | 峰值 RSS 倍率 | 关键精度与守恒指标 |
|---|---|---:|---:|---|
| 液冷微通道散热器（CHT） | 159 万六面体，MPI-16 | `3.03x`（`5,630 -> 1,861 s`） | `1.25x` | `dT_max = 0.016 K`，`dPt = +0.056%`，界面不平衡 `3.29e-15` |
| 液冷散热器粗网（CHT） | 35.7 万多面体，MPI-16 | `5.35x`（`1,762 -> 329 s`） | `1.22x` | `dT_max = 0.006 K`，`dPt = -0.111%`，界面不平衡 `2.72e-15` |
| 高导热比散热器（CHT） | 1.4 万多面体，MPI-4 | `5.90x-6.09x` | `1.00x-1.01x` | `dT_max = 1.57e-5 K`，界面不平衡 `9.43e-16` |
| 液冷散热器等温流体域 | 118 万六面体，MPI-16 | `2.85x`（`2,362 -> 829 s`） | `1.54x` | 压降与 `y+` 最大相对偏差 `<= 0.089%` |
| NASA TMR 2DZP 平板（两档） | 2D SST，MPI-4 | `4.58x` / `2.94x` | `1.18x` / `1.22x` | `Cf / Cd / y+` 最大相对差 `<= 3.84e-7` |
| NACA 0012 翼型（10 deg，两档） | 2D SST，MPI-4 | `3.44x` / `7.76x` | `1.18x` / `1.15x` | 同深度固定点 `Cm` 相对差 `0.00778%` |
| 方腔自然对流（`Ra = 1e6`） | `96 x 96`，MPI-1 / MPI-4 | `2.50x` / `1.79x` | `1.15x` / `1.03x` | 平均 `Nu = 8.8334`（较 de Vahl Davis `8.817` 差 `0.186%`） |
| 双 AMI 轴流风扇（MRF） | 13.9 万单元，MPI-8 | `1.95x`（`1,963 -> 1,006 s`） | - | 载荷最大偏差 `0.445%`，AMI 净误差 `7.11e-15 kg/s` |
| 高静压离心泵（MRF） | 14.4 万单元，MPI-8 | `1.56x` 等步 / `3.08x` 辅助窗 | - | 539 步收敛（分离式达到 1,500 步上限） |

### 瞬态块耦合 BDF2 vs 分离式 PIMPLE

| 算例 | 并行 | 三对中位加速比 | 最坏 RSS 倍率 | 关键指标 |
|---|---|---:|---:|---|
| 旋转参考壳时间阶验证 | MPI-4 | - | - | Euler `1.005-1.010`，BDF2 `1.939-2.005`，`GCL = 3.29e-15` |
| 方腔瞬态（36 步） | MPI-1 / MPI-4 | `2.13x` / `2.04x` | `1.18x` / `1.07x` | 平均外校正 `8 -> 3.14`，`uL2 <= 0.094%` |
| 离心泵滑移（12 步） | MPI-8 | `3.67x`（严格档 `2.30x`） | `1.24x` | `dPt = 0.085%`，轴矩 `0.325%`，AMI `3.55e-15 kg/s`，`GCL = 2.06e-16` |
| 三 AMI 风机滑移（12 步） | MPI-8 | `1.81x`（严格档 `1.45x`） | `1.25x` | 推力 `0.188%`，轴矩 `0.487%`，AMI `1.78e-15 kg/s`，`GCL = 3.24e-16` |

### 与商业软件及公开实验的对拍

- **159 万液冷散热器 vs Fluent 22.1（同网同物性）**：出口质量加权温升相对差 `0.00027%`（`1.437254 K` vs `1.437250 K`），壁面 `y+` P95 相对差 `0.03%`（`1.37965` vs `1.37919`）。底面峰温相差 `+7.421 K`（`408.119 K` vs `400.698 K`），单因子归因表明 `90.1%`（`+6.686 K`）源自近壁 `k-omega SST` 的 `omega` 处理差异导致的湍流热扩散差异。
- **NREL Phase VI 整圈 72 步滑移 vs Fluent / 实验**：`72/72` 步全部接受且零拒步，最大动态 `GCL = 7.87e-16`，三道 AMI 最大净质量通量误差 `<= 1.14e-13 kg/s`。在 `35 deg` 相位对照中，将外校正次数从 `20` 增至 `60` 可使轴矩从 `683.92` 恢复至 `759.66 N m`（Fluent 为 `766.40 N m`，差 `-0.88%`）。首圈尚未进入周期稳态（整圈平均推力 `996.9 N`，实验 `1,150.0 N`）。

---

## 已知边界

- **能力边界**：开放外流大型风轮的稳态块耦合（`steadyCoupled`）、旋转域 CHT、非共形热块耦合、辐射换热、变物性与可压缩流动暂不在当前签发范围内。
- **极限高静压泵等预算说明**：在 25.9 万单元极端静压离心泵算例上，块耦合与分离式在 1,500 步等预算下主窗压升与轴矩偏差分别为 `1.34%` 与 `1.27%`，但局部峰值 `k` 与涡黏度裁剪占比仍偏高，与宏观载荷结果分开列示。
