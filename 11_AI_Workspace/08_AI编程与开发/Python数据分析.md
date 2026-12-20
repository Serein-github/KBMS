---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - Python
  - 数据分析
status: 待验证
updated: 2026-12-19
---

# Python数据分析

## 定位与适用场景

面向测试与仿真数据：示波器/功率分析仪导出的波形 CSV、温升记录、效率扫描表。目标是把“读入 → 清洗 → 统计 → 拟合 → 异常检测 → 出图与导出报告”固化为可重复脚本，避免手工在 Excel 中删点、拟合口径不一致。不适用于需要严格计量溯源的正式报告（仍需原始数据与仪器校准记录）。

## 环境与依赖

- Python 3.10+；`numpy`、`pandas`、`scipy`、`matplotlib`（版本以 `requirements.txt` 锁定）。
- 输入约定：CSV 首行为表头，Windows 导出可能是 `utf-8`、`utf-8-sig` 或 `gbk`，读入失败时依次尝试并记录所用编码。

## 核心思路与数据流

```text
CSV/JSON/仪器导出 → 编码与列名规范化 → 类型转换与排序 → 缺失/异常清洗 → 统计量 → 拟合(回归/温升/效率) → 3σ/滑动窗口异常检测 → CSV + JSON + PNG
```

| 步骤 | 关键做法 | 常见错误 |
|------|----------|----------|
| 读取 | `pd.read_csv(path, encoding=...)`，列名 `strip()` | 直接假定列顺序；忽略 BOM 导致首列名带 `﻿` |
| 清洗 | `to_numeric(errors="coerce")`，按时间去重排序，只对短缺口插值 | 对长段丢数做插值，制造虚假趋势 |
| 统计 | 均值、标准差（`ddof=1`）、极值、峰峰值、有效值 | 均值/有效值混用；样本与总体标准差混用 |
| 线性回归 | `np.polyfit(x, y, 1)`，报告 k、b、R²、残差 | 只报 R² 不看残差图；外推到数据范围外 |
| 温升拟合 | ΔT(t) = ΔTmax(1 − e^(−t/τ))，`curve_fit` 初值取 63.2% 点 | 用线性化 `ln(1−ΔT/ΔTmax)` 时对 ΔTmax 噪声极敏感 |
| 效率拟合 | P_loss = Pin − Pout，拟合 P_loss(P) = aP² + bP + c，η = P/(P + P_loss) | 把效率直接做低阶多项式拟合，物理意义差 |
| 异常检测 | 3σ（近似正态、去趋势后）或滑动中位数 + MAD 残差 | 对带趋势的温升直接 3σ，把正常上升段当异常 |
| 导出 | 清洗后 CSV（`utf-8-sig`）、`summary.json`、PNG（`Agg`） | 脚本里硬编码输出路径，覆盖原始数据 |

## 示例代码：test_analysis.py

```python
"""test_analysis.py — 测试数据清洗、拟合、异常检测与报告导出（Python 3.10+）
依赖: numpy pandas scipy matplotlib；运行: python test_analysis.py → out/clean.csv, summary.json, temp_rise.png"""
from __future__ import annotations
import json
from pathlib import Path
import numpy as np
import pandas as pd
import matplotlib
matplotlib.use("Agg")                                    # 无界面批量出图
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit
plt.rcParams["font.sans-serif"] = ["Microsoft YaHei", "SimHei", "DejaVu Sans"]
plt.rcParams["axes.unicode_minus"] = False

def load_waveform_csv(path: str | Path, t_col: str = "time_s", y_col: str = "value") -> pd.DataFrame:
    """读取两列 CSV：去空白、转数值、丢弃无效时间戳、按时间排序去重、仅对 ≤5 点短缺口插值。"""
    df = pd.read_csv(path, encoding="utf-8-sig")
    df.columns = [c.strip() for c in df.columns]
    df[t_col] = pd.to_numeric(df[t_col], errors="coerce")
    df[y_col] = pd.to_numeric(df[y_col], errors="coerce")
    df = df.dropna(subset=[t_col]).drop_duplicates(subset=[t_col]).sort_values(t_col)
    df[y_col] = df[y_col].interpolate(method="linear", limit=5)
    return df.reset_index(drop=True)

def linfit(x, y) -> tuple[float, float, float]:
    """线性回归 y = kx + b，返回 (k, b, R²)。"""
    x = np.asarray(x, float); y = np.asarray(y, float)
    k, b = np.polyfit(x, y, 1)
    y_hat = k * x + b
    ss_res = float(np.sum((y - y_hat) ** 2))
    ss_tot = float(np.sum((y - y.mean()) ** 2))
    return float(k), float(b), 1.0 - ss_res / ss_tot if ss_tot > 0 else float("nan")

def fit_temp_rise(t_s, dt_c) -> tuple[float, float]:
    """温升模型 ΔT(t) = ΔTmax·(1 - exp(-t/τ))，返回 (ΔTmax [°C], τ [s])。"""
    t = np.asarray(t_s, float) - float(t_s[0]); y = np.asarray(dt_c, float)
    def model(t, dmax, tau): return dmax * (1.0 - np.exp(-t / tau))
    tau0 = float(t[np.argmax(y >= 0.632 * y.max())] or 1.0)      # 63.2% 点作 τ 初值
    popt, _ = curve_fit(model, t, y, p0=(float(y.max()) * 1.05, max(tau0, 1e-6)), maxfev=10000)
    return float(popt[0]), float(popt[1])

def rolling_flags(x, win: int = 11, k: float = 4.0) -> np.ndarray:
    """滑动窗口中位数 + MAD 残差检测离群点（适合带趋势的数据，比全局 3σ 更稳健）。"""
    s = pd.Series(np.asarray(x, float))
    med = s.rolling(win, center=True, min_periods=win // 2 + 1).median()
    resid = (s - med).abs()
    scale = resid.rolling(win, center=True, min_periods=win // 2 + 1).median() * 1.4826
    scale = scale.replace(0.0, np.nan).fillna(resid.median() or 1e-12)
    return (resid > k * scale).to_numpy()

def demo(outdir: str = "out") -> dict:
    out = Path(outdir); out.mkdir(parents=True, exist_ok=True)
    rng = np.random.default_rng(42)                          # 固定种子，结果可复现
    t = np.arange(0, 601, 1.0)                               # 0~600 s
    dt = 40.0 * (1 - np.exp(-t / 120.0)) + rng.normal(0, 0.25, t.size)
    dt[350] += 18.0                                          # 注入一个离群点
    df = pd.DataFrame({"time_s": t, "dT_c": dt})
    bad = rolling_flags(df["dT_c"], win=11, k=4.0)
    clean = df.loc[~bad].copy()
    dmax, tau = fit_temp_rise(clean["time_s"], clean["dT_c"])
    summary = {"n_samples": int(len(df)), "outliers": int(bad.sum()),
               "dT_max_c": round(dmax, 2), "tau_s": round(tau, 1)}
    clean.to_csv(out / "clean.csv", index=False, encoding="utf-8-sig")
    (out / "summary.json").write_text(json.dumps(summary, ensure_ascii=False, indent=2), encoding="utf-8")
    tt = clean["time_s"].to_numpy() - clean["time_s"].iloc[0]
    fig, ax = plt.subplots(figsize=(7, 4))
    ax.plot(df["time_s"], df["dT_c"], ".", ms=3, label="原始数据")
    ax.plot(clean["time_s"], dmax * (1 - np.exp(-tt / tau)), "-", lw=1.5, label="拟合曲线")
    ax.set_xlabel("时间 t / s"); ax.set_ylabel("温升 ΔT / °C"); ax.grid(alpha=0.3); ax.legend()
    fig.tight_layout(); fig.savefig(out / "temp_rise.png", dpi=150); plt.close(fig)
    return summary

if __name__ == "__main__":
    print(demo())
```

## 使用方法与输出说明

- 实际数据：把仪器导出的 CSV 整理为 `time_s,value` 两列（或传 `t_col`/`y_col`），`df = load_waveform_csv("wave.csv")`；时间戳日志先用 `pd.to_datetime(s, errors="coerce")` 转时间列，再检查单调递增与重复时间。
- 运行 `python test_analysis.py` 生成 `out/summary.json`，字段 `n_samples`=601、`outliers`=1、`dT_max_c`≈40.0、`tau_s`≈120.0（受噪声影响约 ±0.1 °C、±1 s）；`out/clean.csv` 为剔除离群点后的数据；`out/temp_rise.png` 为原始点与拟合曲线。
- 线性回归示例：`linfit([0,1,2,3,4], [1.1,2.9,5.2,6.8,9.1])` → `k=1.99, b=1.04, R²=0.99731`。
- 效率曲线：`P_loss = Pin - Pout`，`a, b, c = np.polyfit(Pout, P_loss, 2)`；例 `P_loss = 1 + 0.02P + 0.0004P²` 在 P = 100 W 时 P_loss = 7 W、η = 100/107 = 93.46%。

## 验证方法

- 合成数据回归：注入已知 ΔTmax=40 °C、τ=120 s、σ=0.25 °C 噪声，拟合回收值应在 40.0±0.2 °C、120±2 s 内；若不剔除注入的离群点直接拟合，`dT_max_c` 与 `tau_s` 会明显偏离设定值，说明检测步骤有效。
- 手算对照：`linfit` 用上例手算 k = Sxy/Sxx = 19.9/10 = 1.99，b = 5.02 − 1.99×2 = 1.04，R² = 1 − 0.107/39.708 = 0.99731。
- 异常检测：全局 3σ 找离群点（`|x − mean| > 3*std(ddof=1)`）作对照；对带趋势数据先差分或去趋势，再比较标志位。
- 清洗规则单测：构造含 `NaN`、重复时间、乱序、非数字文本的小 CSV，断言输出行数、排序与插值上限符合预期。

## 注意事项与常见陷阱

- 仪器导出常含元数据行、千分位逗号、逗号小数点（部分欧洲仪器）；`read_csv` 前先 `skiprows`/`decimal=","`，否则整列变字符串。
- 3σ 假设近似正态且独立同分布；样本 < 20 或明显偏态时用 MAD（`scale = 1.4826×MAD`）或滑动窗口残差；阈值 k 需在误报与漏报间权衡。
- 拟合前剔除毛刺，但不要用拟合结果“删除不喜欢的点”；异常点要可追溯（保存掩码或原因列）。
- 温升时间常数应取数据覆盖 ≥ 3τ–5τ 的区段；未到稳态时拟合的 ΔTmax 与 τ 强相关，置信区间很宽。
- 浮点时间不要直接等值比较；CSV 导出加 `encoding="utf-8-sig"` 避免 Excel 中文乱码。

## 关联笔记

- [[AI编程总索引]]
- [[Python工程工具]]
- [[Python电路计算器]]
- [[波形分析]]
- [[波形导出与分析]]
- [[热测试模板]]
- [[公式与单位验证]]
