---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - MATLAB
  - 工程计算
status: 待验证
updated: 2026-12-19
---

# MATLAB工程工具

## 定位与适用场景

MATLAB 在电力电子与控制中的典型用途：建立小信号/平均模型传递函数，画 Bode 图并读相位裕度/增益裕度，仿真闭环阶跃与线性时不变响应，做参数扫描、FFT 与实验数据导入导出。适合控制环路初设计、补偿器对比、给 Simulink 模型定参数；不替代开关级瞬态仿真（需 Simulink/PLECS/SPICE）与实测。

## 环境与依赖

- MATLAB 基础环境 + Control System Toolbox（`tf`、`feedback`、`margin`、`step`、`dcgain`、`evalfr`、`bode`）；`fft`、`readtable`/`writetable` 属基础功能。具体函数行为以所用版本帮助文档为准。
- 开源替代：Python `scipy.signal`（`lti`、`bode`、`step`、`freqresp`）与 `python-control`（`control.tf`、`bode`、`margin`、`step_response`、`feedback`）；GNU Octave + control 包；Julia ControlSystems.jl。函数名与返回顺序以对应版本文档为准。

## 核心思路与数据流

```text
物理参数(Vin/L/C/R) → 小信号模型 Gvd(s) → 补偿器 Gc(s) → 开环 T=Gc·Gvd → margin/bode → 闭环 feedback(T,1) → step/lsim → 参数扫描与导出
```

| 任务 | 常用函数 | 要点 |
|------|----------|------|
| 建模 | `s = tf('s'); G = num/den` | 统一 SI 单位；`tf` 可自动约分，`minreal` 可去零极点对消 |
| 频域分析 | `bode(T)`、`margin(T)`、`allmargin(T)` | `[Gm,Pm,Wcg,Wcp]=margin(T)`：`Gm` 为绝对值比，dB 需 `20*log10(Gm)`；`Wcg/Wcp` 为 rad/s |
| 时域仿真 | `step(Tcl)`、`lsim(sys,u,t)`、`impulse` | `step(sys,t)` 指定时间向量；`lsim` 用于任意输入波形 |
| 参数扫描 | `for` 循环 + 单元记录 | 每次修改参数后重新计算 `K` 等，避免变量污染 |
| FFT | `fft`、`abs`、`fft` 单边谱 | 除以 `N`、除直流外乘 2、频率轴 `(0:N/2)*fs/N` |
| 数据 I/O | `readtable`/`writetable`、`readmatrix`/`writematrix` | 列名与单位写入表头注释；旧版本可用 `csvread`/`xlswrite` |

## 示例代码：buck_small_signal.m

Buck CCM（理想、忽略 ESR）占空比到输出的传递函数：`Gvd(s) = Vin / (1 + s·L/R + s²·L·C)`，ω0 = 1/√(LC)，Q = R·√(C/L)。

```matlab
%% buck_small_signal.m — Buck CCM 小信号模型、环路裕度、闭环阶跃与参数扫描
% 依赖: Control System Toolbox；参数: Vin=24 V, Vout=5 V, R=2.5 Ω(2 A), L=15 uH, C=22 uF
clear; clc;
Vin = 24; Vout = 5; R = 2.5; L = 15e-6; C = 22e-6;
s = tf('s');
Gvd = Vin / (1 + s*L/R + s^2*L*C);                    % 占空比 -> Vout 的小信号传递函数
f0 = 1/(2*pi*sqrt(L*C)); Q = R*sqrt(C/L);
fprintf('f0 = %.1f Hz, Q = %.3f, 直流增益 = %.2f dB\n', f0, Q, 20*log10(dcgain(Gvd)));

%% 1) 纯积分补偿器 Gc = K/s：K 使 fc 处 |Gc*Gvd| = 1
fc = 2e3;                                             % 目标穿越频率 2 kHz（低于 f0）
K  = 2*pi*fc / abs(evalfr(Gvd, 1i*2*pi*fc));
Gc = K/s;
T  = Gc*Gvd;                                          % 开环环路增益（单位反馈）
[Gm, Pm, Wcg, Wcp] = margin(T);                       % Gm: 绝对比值；Wcg/Wcp: rad/s
fprintf('K = %.2f, fc = %.1f Hz, PM = %.1f deg, GM = %.2f dB @ %.1f Hz\n', ...
        K, Wcp/(2*pi), Pm, 20*log10(Gm), Wcg/(2*pi));

%% 2) 闭环阶跃响应（单位反馈；参考与输出均为 V）
Tcl = feedback(T, 1);
t = 0:2e-6:1e-3;
[y, t] = step(Tcl, t);
[ypeak, ipk] = max(y);
fprintf('闭环阶跃: 峰值 = %.3f @ %.3f ms, 终值 = %.3f（明显振铃）\n', ypeak, t(ipk)*1e3, y(end));
figure(1); bode(T); grid on; title('开环环路增益 T(s)');
figure(2); plot(t*1e3, y, 'LineWidth', 1.2); grid on;
xlabel('时间 / ms'); ylabel('输出 / V（单位参考阶跃）'); title('闭环阶跃响应');

%% 3) 参数扫描：固定穿越频率 fc，改变电感 L，比较 f0、PM、GM
L_list = [10 15 22]*1e-6;
fprintf('\n  L/uH    f0/Hz    fc/Hz   PM/deg   GM/dB\n');
for Lk = L_list
    Gk = Vin / (1 + s*Lk/R + s^2*Lk*C);
    Kk = 2*pi*fc / abs(evalfr(Gk, 1i*2*pi*fc));
    [Gmk, Pmk, ~, Wcpk] = margin(Kk*Gk/s);
    fprintf('%6.0f  %7.1f  %6.1f  %7.2f  %6.2f\n', Lk*1e6, ...
            1/(2*pi*sqrt(Lk*C)), Wcpk/(2*pi), Pmk, 20*log10(Gmk));
end

%% 4) FFT（1 kHz、0.5 V 峰值、fs = 10 kHz、1 s）与数据导入导出
y1 = 0.5*sin(2*pi*1000*(0:1/10000:0.9999));
N = numel(y1); Y = fft(y1);
P1 = 2*abs(Y(1:N/2+1))/N; P1(1) = P1(1)/2;            % 单边峰值谱：直流不乘 2
f_axis = (0:N/2)*10000/N;
[~, idx] = max(P1);
fprintf('\nFFT 峰值频率 = %.1f Hz, 幅值 = %.3f\n', f_axis(idx), P1(idx));
% T1 = readtable('wave.csv');   % 导入带表头 CSV；数值矩阵用 readmatrix
% writetable(T1, 'out.csv');    % 导出表格；数值矩阵用 writematrix
```

独立函数文件示例（函数名与文件名一致，如 `rc_cutoff.m`）：

```matlab
function [fc, tau] = rc_cutoff(R, C)
% RC_CUTOFF 一阶 RC 截止频率 [Hz] 与时间常数 [s]；R [Ω]，C [F]，支持向量输入
tau = R .* C;
fc  = 1 ./ (2*pi*tau);
end
```

## 使用方法与输出说明

在 MATLAB 当前文件夹运行 `buck_small_signal`，预期数值输出（`fprintf`）：

```text
f0 = 8761.2 Hz, Q = 3.028, 直流增益 = 27.60 dB
K = 497.89, fc = 2000.0 Hz, PM = 85.5 deg, GM = 3.65 dB @ 8761.2 Hz
```

参数扫描输出（`L` 改变时按各自 `Kk` 保持 fc = 2 kHz）：

| L (µH) | f0 (Hz) | fc (Hz) | PM (°) | GM (dB) | 解读 |
|--------|---------|---------|--------|---------|------|
| 10 | 10730.3 | 2000.0 | 87.02 | 3.50 | 谐振更靠近穿过频率，GM 最小 |
| 15 | 8761.2 | 2000.0 | 85.45 | 3.65 | 基准设计 |
| 22 | 7234.3 | 2000.0 | 83.17 | 3.84 | LC 谐振下移，GM 略增 |

FFT 输出 `1000.0 Hz, 幅值 0.500`。闭环阶跃曲线会明显过冲并振铃，说明“PM 85° 看起来很高，但 GM 仅 3.65 dB”——纯积分补偿器在高 Q 的 LC 谐振处环路增益仍达 0.657（1/0.657 = 1.522 → 3.65 dB），闭环在 f0 附近谐振尖峰约 5.7 dB。改进方向：采用 Type II/III 补偿器（在 f0 附近放零点提升相位、高频极点衰减开关纹波），或增大 Cout 使 f0 远离穿越频率并利用 ESR 零点阻尼。

## 验证方法

- 手算对照：LC = 15e-6×22e-6 = 3.3e-10，√LC = 18.166 µs → f0 = 8.761 kHz；Q = 2.5×√(22/15) = 3.028；20log10(24) = 27.60 dB。
- 裕度核对：u = fc/f0 = 0.2282，Gvd 在 fc 处相移 −atan[(u/Q)/(1−u²)] = −4.55°；积分器 −90° → PM = 85.45°。GM 处 |T(jω0)| = K·Vin·Q/ω0 = 497.89×24×3.028/55048 = 0.657 → GM = 20log10(1.522) = 3.65 dB。
- 与 Simulink/开关级模型对比：用相同的 Vin、L、C、R、fsw 搭平均模型或开关模型，检查 f0 处谐振峰与穿越频率偏差；开关纹波与采样延迟会进一步降低真实 GM。
- 与 Python 交叉校核：用 `python-control` 或 [[Python电路计算器]] 复算 f0、Q 与裕度，数值应一致（差异仅来自浮点与算法）。

## 注意事项与常见陷阱

- `margin` 返回的 `Gm` 是绝对比值，不是 dB；`Wcg`（相位 −180° 处）与 `Wcp`（增益 0 dB 处）都是 rad/s，画图标注或与数据手册对比时要换算 Hz。
- `s = tf('s')` 只在 Control System Toolbox 可用；`evalfr` 的频率单位是 rad/s，不是 Hz。
- 理想平均模型不含 PWM 采样（数字控制延时约 1.5 个开关周期）、ESR 零点与开关管损耗；开关频率附近结论必须以开关级仿真与实测波德图为准。
- 脚本开头 `clear` 会清空工作区变量；与别人共享脚本时避免依赖工作区残留变量，显式定义全部参数。
- 向量运算区分 `*` 与 `.*`、`/` 与 `./`；FFT 单边谱除直流（以及偶数点 Nyquist）外要乘 2，漏乘或重乘是最常见错误。
- AI 生成的 MATLAB 代码常混用 Python 习惯（如 0 起始索引、`end` 语义、函数名与本文件同名问题），逐行核对后再运行，见 [[代码审查与调试]]。

## 关联笔记

- [[AI编程总索引]]
- [[Python工程工具]]
- [[Python电路计算器]]
- [[传递函数]]
- [[伯德图]]
- [[相位裕度与增益裕度]]
- [[补偿网络设计]]
- [[MATLAB与Simulink调试]]
