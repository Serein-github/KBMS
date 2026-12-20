---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - Python
  - 工程工具
status: 待验证
updated: 2026-12-19
---

# Python工程工具

## 定位与适用场景

Python 在硬件工程中承担“胶水 + 计算器 + 数据处理”的角色：把单位换算、选型计算、测试数据拟合、FFT 频谱、批量文件处理写成可复用脚本。适合脚本化重复劳动、验证手算、给 LTspice/MATLAB 做前后处理；不适合实时控制、依赖商业 EDA 模型的版图级仿真。

## 环境与依赖

- Python 3.9+（下方主示例只用标准库）；第三方库按需：`numpy`（数组/FFT/拟合）、`scipy`（插值/曲线拟合）、`pandas`（表格）、`matplotlib`（绘图），版本以本机 `pip freeze` 记录为准。
- 虚拟环境（Windows）：

```bat
py -m venv .venv && .venv\Scripts\activate
pip install numpy scipy pandas matplotlib && pip freeze > requirements.txt
```

约定：`requirements.txt` 提交到代码仓库，`.venv/` 不提交；项目之间不共用全局环境；数学函数先用 `math`，需要数组/矩阵再引入 numpy。

## 核心思路与数据流

```text
原始输入(文本/CSV/仪器导出) → SI 单位归一化 → 计算/拟合/变换 → 输出(终端表/CSV/JSON/PNG) → 手算或交叉校核
```

| 任务 | 推荐工具 | 工程要点 |
|------|----------|----------|
| SI 前缀解析 | `re` + 前缀字典 | 区分 `m`(毫) 与 `M`(兆)；SPICE 中 `M`=毫、`MEG`=兆，规则相反 |
| CSV/JSON 读写 | `csv.DictReader/DictWriter`、`json` | Windows 下给 Excel 用 `encoding="utf-8-sig"`、`newline=""` |
| 绘图 | `matplotlib` | 批处理设 `Agg` 后端；中文字体 `Microsoft YaHei`；`axes.unicode_minus=False` |
| 最小二乘拟合 | `numpy.polyfit`、`scipy.optimize.curve_fit` | 同时报告斜率、截距、R² 与残差，不能只看拟合线 |
| 插值 | `scipy.interpolate.interp1d`、`PchipInterpolator` | 明确是否允许外推；单调数据用 PCHIP 避免过冲 |
| FFT | `numpy.fft.rfft/rfftfreq` | 单边幅值 `2|X|/Σw`；非整周期采样必须加窗；采样率满足采样定理 |
| 批处理 | `pathlib.Path.glob/iterdir` | 先 `sorted()` 保证顺序稳定；输入只读、输出独立目录 |

## 示例代码：SI 前缀解析与 E24 分压选型小工具

```python
"""hw_units.py — SI 前缀解析 + E24 分压电阻选型（仅标准库，Python 3.9+）"""
from __future__ import annotations
import argparse, re
PREFIX = {"p": 1e-12, "n": 1e-9, "u": 1e-6, "µ": 1e-6, "μ": 1e-6, "m": 1e-3,
          "": 1.0, "k": 1e3, "M": 1e6, "G": 1e9}
_UNIT_OK = {"", "V", "A", "W", "Ω", "Ohm", "F", "H", "Hz", "s", "C", "dB", "%", "V/V"}
_SI_RE = re.compile(r"^\s*([+-]?\d+(?:\.\d+)?(?:[eE][+-]?\d+)?)\s*([pnuµμmkMG]?)\s*([A-Za-zΩ%]*)\s*$")
E24 = [1.0, 1.1, 1.2, 1.3, 1.5, 1.6, 1.8, 2.0, 2.2, 2.4, 2.7, 3.0,
       3.3, 3.6, 3.9, 4.3, 4.7, 5.1, 5.6, 6.2, 6.8, 7.5, 8.2, 9.1]
def parse_si(text: str) -> float:
    """'4.7k'->4700.0；'100n'->1e-7；'2.2uF'->2.2e-6；'500mA'->0.5。
    区分大小写：m=毫(1e-3)，M=兆(1e6)；未知单位（如 'KV'）抛 ValueError。"""
    m = _SI_RE.match(text)
    if not m:
        raise ValueError(f"无法解析带前缀数值: {text!r}")
    num, prefix, unit = m.groups()
    if unit not in _UNIT_OK:
        raise ValueError(f"未知单位 {unit!r}（来自 {text!r}）")
    return float(num) * PREFIX[prefix]
def e24_values(r_min: float, r_max: float) -> list[float]:
    """列出 [r_min, r_max] 内的 E24 标称阻值（覆盖 0.1 Ω ~ 9.1 MΩ），单位 Ω。"""
    out = [round(b * 10.0 ** d, 6) for d in range(-1, 7) for b in E24]
    return sorted(v for v in out if r_min <= v <= r_max)
def pick_divider(vin: float, vout: float, r_total: float = 100e3,
                 r_min: float = 1e3, r_max: float = 1e6) -> tuple[float, float, float, float]:
    """从 E24 选 R1(上臂)/R2(下臂)：Vout 相对误差最小，总阻值在 [0.5, 2]×r_total 内。
    返回 (r1, r2, vout_actual, rel_err)，单位 Ω/V。"""
    if not (0.0 < vout < vin):
        raise ValueError("要求 0 < Vout < Vin")
    cands = e24_values(r_min, r_max)
    best = None
    for r1 in cands:
        for r2 in cands:
            if not (0.5 * r_total <= r1 + r2 <= 2.0 * r_total):
                continue
            v = vin * r2 / (r1 + r2)
            err = abs(v - vout) / vout
            key = (round(err, 6), abs(r1 + r2 - r_total))   # 误差优先，总阻值接近度次之
            if best is None or key < best[0]:
                best = (key, r1, r2, v, err)
    if best is None:
        raise ValueError("约束范围内无解，放宽 r_total 或阻值范围")
    _, r1, r2, v, err = best
    return r1, r2, v, err
def main() -> None:
    ap = argparse.ArgumentParser(description="SI 前缀换算与 E24 分压选型")
    sub = ap.add_subparsers(dest="cmd", required=True)
    p1 = sub.add_parser("parse", help="解析带 SI 前缀的数值"); p1.add_argument("text")
    p2 = sub.add_parser("divider", help="E24 分压电阻选型")
    p2.add_argument("--vin", required=True); p2.add_argument("--vout", required=True)
    p2.add_argument("--rtotal", default="100k", help="期望总阻值，默认 100k")
    args = ap.parse_args()
    if args.cmd == "parse":
        print(f"{args.text} = {parse_si(args.text):.6g}")
    else:
        r1, r2, v, err = pick_divider(parse_si(args.vin), parse_si(args.vout), parse_si(args.rtotal))
        print(f"R1(上臂) = {r1/1e3:.4g} kΩ, R2(下臂) = {r2/1e3:.4g} kΩ")
        print(f"Vout = {v:.4f} V, 相对误差 = {err*100:.2f}%")
if __name__ == "__main__":
    main()
```

FFT 要点：`rfft(y - y.mean())` 后单边峰值谱 `amp = 2*abs(spec)/w.sum()`（`w` 为所用窗，矩形窗 `w.sum()=n`，Hann 窗 `w.sum()≈n/2`），频率轴 `rfftfreq(n, 1/fs)`；仅当信号含整数周期且不加窗时幅值精确，否则加 Hann 窗并接受扇贝损失。例：`fs=10 kHz, n=10000, y=0.5*sin(2π·1000t)` 峰值在 1000 Hz、幅值 0.5。

## 使用方法与输出说明

```bat
python hw_units.py parse 4.7k
python hw_units.py divider --vin 12 --vout 3.3
python hw_units.py divider --vin 24V --vout 3.3V --rtotal 10k
```

```text
4.7k = 4700
R1(上臂) = 47 kΩ, R2(下臂) = 18 kΩ
Vout = 3.3231 V, 相对误差 = 0.70%
```

说明：`divider` 在总阻值 50–200 kΩ 内穷举 E24 组合（96² 次），误差小时优先总阻值接近 `--rtotal`。总阻值越小静态功耗越大，越大抗干扰越差，应按后级输入阻抗选择。

## 验证方法

- 单元测试：`parse_si("4.7k") == 4700`、`parse_si("1m") == 1e-3`、`parse_si("1M") == 1e6`、`parse_si("500mA") == 0.5`、`parse_si("2.2uF") == 2.2e-6`；`parse_si("1KV")`、`pick_divider(5, 6)` 应抛 `ValueError`。
- 手算校核：R1=47 kΩ、R2=18 kΩ 时 Vout = 12×18/65 = 3.3231 V，相对误差 (3.3231−3.3)/3.3 = 0.70%。
- FFT：1 kHz 分量幅值应为 0.5；改幅值为 0.8 后结果同步变化；去均值后直流分量应接近零。

## 注意事项与常见陷阱

- `m`/`M` 混淆与 SPICE 规则相反；词头 `µ`(U+00B5) 与 `μ`(U+03BC) 都要兼容；数值先归一化到 SI 再比较或计算。
- Windows 默认编码可能是 GBK：读写文本明确 `encoding="utf-8"`，给 Excel 的 CSV 用 `utf-8-sig`。
- 不要把脚本命名为 `csv.py`、`json.py`、`math.py`，会遮蔽标准库导致导入失败。
- 浮点比较用容差；`matplotlib` 批处理务必 `matplotlib.use("Agg")`，否则无显示环境会报错或阻塞。
- AI 生成的库调用（参数顺序、返回字段、弃用函数）先查版本对应文档并跑最小样例，见 [[代码审查与调试]]。

## 关联笔记

- [[AI编程总索引]]
- [[Python电路计算器]]
- [[Python数据分析]]
- [[代码审查与调试]]
- [[公式与单位验证]]
- [[电阻选型与计算]]
