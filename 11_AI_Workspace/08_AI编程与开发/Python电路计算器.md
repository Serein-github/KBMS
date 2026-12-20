---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - Python
  - 电路计算
status: 待验证
updated: 2026-12-19
---

# Python电路计算器

## 定位与适用场景

把电路设计中的高频手算（分压、RC/RL 截止、RLC 谐振、复阻抗、运放增益、Buck 电感电容、线路线损）写成带单位注释和自检断言的 Python 函数。适合方案初算、参数扫描、WCCA 前级筛选、把计算结果贴进设计笔记；不替代 SPICE 瞬态仿真与实测，也不覆盖器件非线性、寄生与热耦合。

## 环境与依赖

- Python 3.10+（使用 `X | None` 与 `dict[str, float]` 新式标注），只用标准库 `dataclasses`、`math`；可选 `numpy` 做数组化参数扫描，`PySpice`（需本机安装 ngspice）把同一组参数送入仿真器复核，版本以 `pip freeze` 为准。

## 核心思路与数据流

```text
需求 → 明确假设(理想器件/CCM/深度负反馈) → 输入归一化到 SI → 函数计算 → frozen dataclass 返回 → assert/手算校核 → 写入设计笔记
```

| 模块 | 核心公式 | 适用假设 |
|------|----------|----------|
| 分压器 | Vout = Vin·R_low/(R1+R_low)，R_low = R2∥RL | 电阻线性、忽略漏电 |
| RC/RL 截止 | fc = 1/(2πRC)，τ = RC；fc = R/(2πL) | 一阶、输出空载 |
| RLC 谐振 | f0 = 1/(2π√(LC))，Z0 = √(L/C)，Q 串=Z0/R，并=Rp/Z0，BW = f0/Q | 线性、并联高 Q 近似 |
| 复阻抗 | Z = R + j(ωL − 1/(ωC)) | 正弦稳态 |
| 运放 | 反相 −Rf/Rin；同相 1+Rf/Rg | 理想运放、深度负反馈、未饱和 |
| Buck | D = Vout/Vin，ΔIL = (Vin−Vout)D/(L·fsw)，ΔVout = ΔIL(ESR + 1/(8·fsw·Cout)) | CCM、理想开关、小纹波近似 |
| 线损 | R_loop = ρ(T)·2L/A，ΔV = I·R_loop，P = I·ΔV | 铜导体、直流、忽略趋肤效应 |

## 示例代码：circuit_calc.py

```python
"""circuit_calc.py — 常用电路设计计算（SI 单位：V/A/Ω/F/H/Hz；Python 3.10+）"""
from dataclasses import dataclass
from math import atan2, degrees, pi, sqrt
@dataclass(frozen=True)
class DividerResult:
    vout: float; i_branch: float; p_r1: float; p_r2: float          # V / A / W / W
def divider(vin: float, r1: float, r2: float, rload: float | None = None) -> DividerResult:
    """R1 上臂、R2 下臂；rload 与 R2 并联（None=空载）。"""
    if vin < 0 or r1 <= 0 or r2 <= 0 or (rload is not None and rload <= 0):
        raise ValueError("电压非负、电阻必须为正")
    r_low = r2 if rload is None else r2 * rload / (r2 + rload)
    i = vin / (r1 + r_low)
    return DividerResult(i * r_low, i, i * i * r1, (i * r_low) ** 2 / r2)
def rc_cutoff(r: float, c: float) -> tuple[float, float]:
    """RC 一阶滤波：返回 (fc [Hz], τ [s])，fc = 1/(2πRC)，低通/高通同式。"""
    if r <= 0 or c <= 0: raise ValueError("R、C 必须为正")
    return 1.0 / (2 * pi * r * c), r * c
@dataclass(frozen=True)
class RlcResult:
    f0: float; z0: float; q: float; bw: float                        # Hz / Ω / - / Hz
def rlc_resonance(l: float, c: float, r: float, parallel: bool = False) -> RlcResult:
    """串联（默认）：Q = Z0/R；并联（损耗全在 r=Rp，高 Q 近似）：Q = Rp/Z0；BW = f0/Q。"""
    f0 = 1.0 / (2 * pi * sqrt(l * c)); z0 = sqrt(l / c)
    q = r / z0 if parallel else z0 / r
    return RlcResult(f0, z0, q, f0 / q)
def z_series_rlc(f: float, r: float, l: float, c: float) -> complex:
    """串联 RLC 复阻抗 Z = R + j(ωL - 1/(ωC)) [Ω]。"""
    w = 2 * pi * f
    return complex(r, w * l - 1.0 / (w * c))
def opamp_gain_inverting(rf: float, rin: float) -> float:
    """反相比例 Av = -Rf/Rin（理想运放、深度负反馈）。"""
    return -rf / rin
def opamp_gain_noninverting(rf: float, rg: float) -> float:
    """同相比例 Av = 1 + Rf/Rg（Rf 反馈电阻，Rg 接地电阻）。"""
    return 1.0 + rf / rg
@dataclass(frozen=True)
class BuckResult:
    duty: float; d_il: float; i_peak: float; i_rms_l: float; d_vout: float   # - / A / A / A / V
def buck_inductor(vin: float, vout: float, iout: float, fsw: float, ripple_ratio: float = 0.3) -> float:
    """CCM 临界电感 L = (Vin-Vout)·D/(ΔIL·fsw)，ΔIL = ripple_ratio·Iout [H]。"""
    if not (0 < vout < vin): raise ValueError("Buck 要求 0 < Vout < Vin")
    d = vout / vin
    return (vin - vout) * d / (ripple_ratio * iout * fsw)
def buck_result(vin: float, vout: float, iout: float, fsw: float,
                l: float, cout: float, esr: float = 0.0) -> BuckResult:
    """理想 CCM Buck：占空比、ΔIL、峰值/有效值电流、输出纹波（ESR + 容性）。"""
    if not (0 < vout < vin): raise ValueError("Buck 要求 0 < Vout < Vin")
    d = vout / vin
    d_il = (vin - vout) * d / (l * fsw)
    return BuckResult(d, d_il, iout + d_il / 2, sqrt(iout**2 + d_il**2 / 12),
                      d_il * (esr + 1.0 / (8 * fsw * cout)))
def cable_drop(i: float, length_one_way: float, area_mm2: float,
               rho20: float = 1.72e-8, temp_c: float = 20.0) -> dict[str, float]:
    """两线往返线损：单程长 [m]、截面积 [mm²]、铜 20°C 电阻率 [Ω·m]、温度 [°C]；返回 r_loop/dv/p_loss。"""
    rho_t = rho20 * (1 + 0.00393 * (temp_c - 20.0))      # 铜温度系数 ≈ 0.00393 /K
    r_loop = rho_t * 2 * length_one_way / (area_mm2 * 1e-6)
    return {"r_loop": r_loop, "dv": i * r_loop, "p_loss": i * i * r_loop}
if __name__ == "__main__":
    d = divider(12.0, 10e3, 10e3);           assert abs(d.vout - 6.0) < 1e-12
    fc, tau = rc_cutoff(10e3, 100e-9);       assert abs(fc - 159.1549) < 1e-3
    s = rlc_resonance(10e-6, 10e-6, 0.5);    z0 = z_series_rlc(s.f0, 0.5, 10e-6, 10e-6)
    z10 = z_series_rlc(10e3, 0.5, 10e-6, 10e-6)
    assert abs(z0.imag) < 1e-9 and abs(abs(z10) - 1.0853) < 1e-3
    av = opamp_gain_noninverting(49.9e3, 10e3); assert abs(av - 5.99) < 1e-12
    l = buck_inductor(24, 5, 2, 500e3, 0.3); b = buck_result(24, 5, 2, 500e3, 15e-6, 22e-6, 5e-3)
    cd = cable_drop(5, 10, 1.5); cd85 = cable_drop(5, 10, 1.5, temp_c=85)
    print(f"分压: Vout={d.vout:.3f} V, I={d.i_branch*1e3:.3f} mA, P_R1={d.p_r1*1e3:.3f} mW")
    print(f"RC: tau={tau*1e3:.3f} ms, fc={fc:.2f} Hz | RLC: f0={s.f0/1e3:.3f} kHz, Z0={s.z0:.3f} Ω, Q={s.q:.3f}, BW={s.bw/1e3:.3f} kHz")
    print(f"Z(10kHz)={z10.real:.3f}{z10.imag:+.3f}j Ω, |Z|={abs(z10):.4f} Ω, ∠={degrees(atan2(z10.imag, z10.real)):.2f}° | 运放: 同相 {av:.3f}, 反相 {opamp_gain_inverting(10e3, 2.2e3):.3f} V/V")
    print(f"Buck: L_min={l*1e6:.2f} uH; 15uH: D={b.duty:.4f}, ΔIL={b.d_il:.3f} A, Ipk={b.i_peak:.3f} A, Irms={b.i_rms_l:.4f} A, ΔVout={b.d_vout*1e3:.2f} mV")
    print(f"线损: 20°C Rloop={cd['r_loop']*1e3:.2f} mΩ, ΔV={cd['dv']:.3f} V, P={cd['p_loss']:.2f} W; 85°C ΔV={cd85['dv']:.3f} V")
```

## 使用方法与输出说明

`python circuit_calc.py` 直接运行自检与示例；作为模块复用：`from circuit_calc import divider, rc_cutoff, buck_result, cable_drop`。所有输入输出均为 SI 单位，结果对象为 frozen dataclass（不可变）。预期输出：

```text
分压: Vout=6.000 V, I=0.600 mA, P_R1=3.600 mW
RC: tau=1.000 ms, fc=159.15 Hz | RLC: f0=15.915 kHz, Z0=1.000 Ω, Q=2.000, BW=7.958 kHz
Z(10kHz)=0.500-0.963j Ω, |Z|=1.0853 Ω, ∠=-62.57° | 运放: 同相 5.990, 反相 -4.545 V/V
Buck: L_min=13.19 uH; 15uH: D=0.2083, ΔIL=0.528 A, Ipk=2.264 A, Irms=2.0058 A, ΔVout=8.64 mV
线损: 20°C Rloop=229.33 mΩ, ΔV=1.147 V, P=5.73 W; 85°C ΔV=1.440 V
```

## 验证方法

| 项目 | 手算/独立推导 | 程序输出 |
|------|---------------|----------|
| 分压 12 V、10 kΩ/10 kΩ | Vout = 6 V；I = 12/20 kΩ = 0.6 mA；P_R1 = I²R1 = 3.6 mW | 一致 |
| RC 10 kΩ、100 nF；RLC 10 µH、10 µF、0.5 Ω；f = 10 kHz | RC：τ = 1 ms，fc = 159.155 Hz。RLC：√LC = 10 µs → f0 = 15.915 kHz，Z0 = 1 Ω，Q = 2，BW = 7.958 kHz；ω = 62831.9 rad/s，XL = 0.6283，XC = 1.5915，X = −0.9632 Ω，\|Z\| = √(0.25+0.9278) = 1.0853 Ω，∠ = −62.57° | 一致 |
| Buck 24→5 V、2 A、500 kHz | D = 0.2083；L = 19×0.2083/(0.6×5e5) = 13.19 µH；取 15 µH：ΔIL = 0.528 A，Ipk = 2.264 A；1/(8·5e5·22µ) = 11.36 mΩ，ΔV = 0.528×16.36 mΩ = 8.64 mV | 一致 |
| 线损 5 A、10 m、1.5 mm²；CCM 条件 | R = 1.72e-8×20/1.5e-6 = 0.2293 Ω，ΔV = 1.147 V，P = 5.73 W；85°C ×1.2555 → 1.440 V；Iout = 2 A > ΔIL/2 = 0.264 A，CCM 成立 | 一致 |

交叉校核：RC/RLC 参数送入 LTspice `.ac` 扫描核对 −3 dB 点与谐振峰；Buck 参数送入 [[LTspice自动化]] 开环网表核对 ΔIL 与 ΔVout；分压结果交 [[WCCA工具与仿真]] 复核（见 [[仿真结果验证]]）。

## 注意事项与常见陷阱

- 公式都是理想化结果：Buck 忽略开关管压降与死区，输出纹波用线性近似；工程定型须按最坏输入电压、最大负载与器件容差复算。
- 运放增益只是低频值：实际受 GBW（闭环 −3 dB 带宽 ≈ GBW/噪声增益）、压摆率与输出摆幅限制。
- 并联 RLC 的 `Q = Rp/Z0` 与 `BW = f0/Q` 仅在高 Q 时准确，低 Q（Q < 2）应直接用复阻抗求解；线损只计直流铜阻（ρ=1.72e-8 Ω·m，20°C），趋肤效应与接触电阻另计。
- 输入前统一换算为 SI；`assert` 只做自检，对外部输入校验必须用 `raise ValueError`（`python -O` 会移除 assert）。

## 关联笔记

- [[AI编程总索引]]
- [[Python工程工具]]
- [[Buck设计工具]]
- [[公式与单位验证]]
