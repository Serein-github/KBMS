---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - SPICE
  - 器件模型
status: 待验证
updated: 2026-12-19
---

# SPICE模型处理

## 定位与适用场景

描述 SPICE 模型文件（`.model`、`.subckt`、`.lib`）的结构、二极管与 MOSFET 关键参数含义、寄生参数与体二极管、厂商模型的获取与使用边界，以及如何用静态曲线和动态开关仿真对照数据手册验证模型。适用于器件建模入门、仿真结果异常时排查“是模型问题还是电路问题”、给 AI 提供模型参数时核对定义。

## 环境与依赖

- 仿真器类别：LTspice（免费，VDMOS 模型便于功率器件）、ngspice（开源，BSIM/Level 模型）、PSpice/Simetrix 等（厂商加密模型常绑定其中）。通用 SPICE 语法一致，但 `.lib` 分段、`.probe`、行为源与厂商扩展存在方言差异，“以所用版本帮助文档为准”。
- 模型文件通常为 ASCII 文本；加密模型为二进制/受限文本，不可编辑。

## SPICE 模型文件结构

| 结构 | 作用 | 示例 |
|------|------|------|
| `*` 注释 / `+` 续行 | 行首 `*` 为注释；`+` 续接上一行 | `+ CJO=4p` |
| `.model 名 类型 (参数=值 …)` | 定义本征器件模型（D、NMOS、PMOS、VDMOS 等） | `.model DMOD D (IS=2.5n N=1.75)` |
| `.subckt 名 端口…` … `.ends [名]` | 子电路：器件 + 寄生 + 内部节点，供 `X` 实例调用 | `.subckt D_PKG A K` |
| `.param 名=值` | 参数化，供元件值与表达式 `{…}` 使用 | `.param Ron=10m` |
| `.include 文件`（`.inc`） | 原样包含模型文件，路径相对当前网表或工作目录 | `.include nmos_pkg.lib` |
| `.lib 文件 [节]` | 库包含；部分仿真器支持按工艺节（TT/SS/FF）选择，语法看方言 | `.lib vendor.lib TT` |
| `.temp 值` / `.options` | 仿真温度与求解器选项（收敛、步长） | `.temp 25` |

`.subckt` 中端口顺序必须与调用网表一致（`Xdut 漏 栅 源 模型名`）；子电路内 `.model` 的作用域与嵌套规则各仿真器略有差别，稳妥做法是模型定义放在顶层 `.include` 文件中。

## 关键模型参数

二极管（`.model D`）：

| 参数 | 含义 | 影响 |
|------|------|------|
| IS / N | 饱和电流 / 理想因子（发射系数） | 正向压降与斜率（室温约 60·N mV/dec）、反向漏电 |
| RS | 串联欧姆电阻 | 大电流区压降与导通损耗 |
| BV / IBV | 反向击穿电压 / 击穿测试电流 | 雪崩钳位电压 |
| CJO (CJ0) / VJ / M | 零偏结电容 / 内建电势 / 梯度系数 | 结电容随反压变化、容性开关损耗 |
| TT | 渡越时间 | 反向恢复（Qrr 与 di/dt、IF 相关） |
| EG / XTI | 带隙 / IS 温度指数 | 温度特性；KF/AF 为闪烁噪声系数 |

MOSFET（先区分模型类型，参数名不可混用）：

| 参数 | 模型类型 | 含义 |
|------|----------|------|
| VTO | Level 1/3 | 阈值电压（体效应与温度另计） |
| KP | Level 1/3 | 跨导参数 µ·Cox [A/V²]，与 W/L 共同决定导通能力 |
| LAMBDA | Level 1 | 沟道长度调制系数，影响输出电阻与饱和区斜率 |
| RD / RS | 通用 | 漏/源串联电阻，直接叠加到 Rds(on) |
| CGSO / CGDO / CGBO、CBD / CBS | Level 1–3 | 单位沟道宽度的交叠电容、体二极管结电容 |
| Vto / Kp / Rs / Rd / Rds / Ron | VDMOS（LTspice） | 阈值、跨导、各串联电阻与标称导通电阻 |
| Cgs / Cgdmax / Cgdmin / Cjo | VDMOS | 栅源电容、栅漏（米勒）电容上下限、体二极管结电容——用于拟合 Qg 与 Coss 非线性 |
| IS / N / Vj / M / tt / Vds / Qg | VDMOS | 体二极管参数、耐压与总栅电荷标注（用于模型选取/拟合） |

要点：任务中常见的 `CGS/CGD` 是 LTspice VDMOS 的参数名；标准 SPICE Level 1–3 写成 `CGSO/CGDO`（单位宽度）配合 `CBD/CBS`；BSIM 系列使用 `VTH0/U0/TOX/…` 等大量参数。厂家给的 `.model` 必须连同模型类型一起读。

## 最小 `.subckt` 与调用网表示例

```spice
* nmos_pkg.lib — 带封装电感的功率 N-MOSFET（LTspice VDMOS 核心；参数仅示意，非具体器件）
.model Si_EX_VDMOS VDMOS(Rg=1.5 Vto=2.8 Kp=6.5 Rs=2m Rd=2m Rds=10Meg
+ Cgs=900p Cgdmax=420p Cgdmin=15p Cjo=350p Is=1e-12 N=1.05 Vj=0.8 M=0.4
+ tt=30n Ron=4.5m Qg=22n Vds=60 mfg=Example)
.subckt Si_EX_PKG D G S
Ld  D  D1  2n
Lg  G  G1  1n
Ls  S  S1  1.5n
M1  D1 G1 S1 S1 Si_EX_VDMOS
.ends Si_EX_PKG
```

```spice
* test_dut.cir — 调用子电路：低边开关 + 电感负载（双脉冲测试思路）
.include nmos_pkg.lib
Vdc   Vbus 0 24
Lload Vbus SW 100u
Rg    Gdrv G 10
* Vdrv: 1 us 起、脉宽 2 us、周期 10 us，幅值 0->10 V
Vdrv  Gdrv 0 PULSE(0 10 1u 10n 10n 2u 10u)
* Xdut 端口顺序 D G S，漏极接开关节点 SW
Xdut  SW G 0 Si_EX_PKG
* Dfree 续流二极管：阳极 0，阴极 SW
Dfree 0 SW DFREE
.model DFREE D (IS=1e-9 N=1.2 RS=0.01 BV=100 CJO=100p TT=20n)
.temp 25
.tran 0 8u 0 1n
.end
```

导通 2 µs 期间电感电流上升 ΔI = 24 V×2 µs/100 µH = 0.48 A；关断后电流经 DFREE 续流，SW 节点出现由封装电感与 Coss 引起的振铃。VDMOS 自带体二极管；改用 ngspice 时需换成 LEVEL=1/3 或 BSIM 模型并用 `CGSO/CGDO/CBD` 写电容。各仿真器保存波形的方式不同（LTspice 默认保存全部节点电流，SPICE3 用 `.print`/`.plot`），以所用版本帮助文档为准。

## 模型验证方法

| 验证项 | 仿真设置 | 对照数据手册 | 判据/说明 |
|--------|----------|--------------|-----------|
| 阈值电压 | 漏栅短接扫描，取规定 Id（如 250 µA）对应的 Vgs | VGS(th) min/typ/max | 必须用与手册相同的测试条件；偏差落在规格内 |
| 导通电阻 | Vgs = 10 V（或 4.5 V），Id 为额定测试电流，短脉冲避免自热 | RDS(on) @ VGS, ID | 偏差通常 10%–20% 内可接受；注意 Rd+Rs 贡献 |
| 输出特性 | Vds 扫描、Vgs 阶梯 | Id–Vds 曲线 | 线性区斜率与饱和区电流趋势一致 |
| 体二极管 | 栅源短接或负压，正向扫描 If | VSD | 偏差数十 mV 量级；注意温度 |
| 电容特性 | 小信号 AC 或电荷法扫 Vds | Ciss/Coss/Crss–Vds | VDMOS 为分段/拟合模型，只保证趋势与量级 |
| 动态开关 | 双脉冲：Vds、Id、Vgs、Rg、温度与手册一致 | Eon/Eoff、tr/tf、Qrr、dv/dt | 偏差大时判断模型是否覆盖该工况 |
| 温度 | `.temp -40`、`25`、`125` 或 `.step temp` | 各温度参数表 | 确认 TNOM 与参数测量温度，不把 25°C 模型当全温 |

## 注意事项与常见陷阱

- **收敛性**：浮空节点、无直流通路、理想开关/理想电压源与电感构成回路、突变边沿都会导致不收敛。依次尝试：加节点初值 `.nodeset`/`.ic`、给电感/电容加小串联电阻、放宽为 `.options gmin=1e-12 abstol=1e-12 reltol=0.001 vntol=1e-6 method=gear`、增大最大步长或启用备用求解器（LTspice 的 Alternate solver）。
- **步长与压缩**：最大步长（如 `.tran` 的 `1n`）必须远小于开关边沿；仿真波形压缩会抹掉峰值，做损耗/振铃分析时关闭压缩（如 `.options plotwinsize=0`）。
- **温度参数**：SPICE 标称温度默认 27°C（TNOM 默认值以仿真器文档为准）；`.temp` 改变工作温度，但模型是否随温度正确变化取决于 IS、EG、XTI、VTO 温度系数等参数，Level 1 的温度行为很粗糙。
- **模型精度边界**：VDMOS/Level 1 属于行为拟合模型，非线性 Coss、米勒平台、跨导随电流变化、雪崩、自热、EMI 高频振铃均不精确；SiC/GaN 必须使用厂商提供的专用模型（并核对仿真器兼容性）。
- **加密与方言**：厂商 `.lib` 可能是加密模型（仅能在指定仿真器中运行、不可查看参数），PSpice 行为源/查表语法在 ngspice/LTspice 中未必支持；记录模型来源、版本日期、对应数据手册版本与封装条件。
- **AI 风险**：AI 可能编造模型参数或把 VDMOS 参数名写进 Level 1 模型；任何 AI 给出的模型必须先跑阈值、Rds(on) 与体二极管三项静态校核。

## 关联笔记

- [[AI编程总索引]]
- [[LTspice自动化]]
- [[SPICE仿真调试]]
- [[LTspice调试]]
- [[SPICE模型库]]
- [[MOSFET开关仿真]]
- [[模型精度与局限性]]
- [[仿真结果验证]]
