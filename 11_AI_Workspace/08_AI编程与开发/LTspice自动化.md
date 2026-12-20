---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - LTspice
  - 仿真自动化
status: 待验证
updated: 2026-12-19
---

# LTspice自动化

## 定位与适用场景

用文本网表 + `.param`/`.step`/`.meas` + 命令行批处理，把 LTspice 从“手工点仿真、肉眼看波形”变成可重复、可版本管理的参数扫描流水线：Python 生成 `.cir`、调用 LTspice 批处理运行、从 `.log` 解析测量值、再交给 Python 做汇总与绘图。适合环路参数扫描、电感/电容选型对比、损耗与纹波统计；不替代电磁/热耦合仿真，也不建议用脚本精确复刻复杂 GUI 原理图。

## 环境与依赖

- LTspice（Windows 桌面版）：命令行开关、`.asc` 格式细节与输出文件名随版本略有差异，**以所用版本帮助文档（Command Line Switches、Schematic Capture 等章节）为准**。
- Python 3.9+（示例只用标准库 `re`、`subprocess`、`string.Template`、`pathlib`）；可选用 numpy/matplotlib 导出波形后处理。

## `.asc` 原理图、网表与关键指令

`.asc` 是纯文本原理图：`Version 4`、`SHEET` 头，`SYMBOL <符号> x y 方向` 与 `SYMATTR InstName/Value` 放置器件，`WIRE x1 y1 x2 y2` 连线，`FLAG x y 0` 接地，`TEXT ... !.tran ...` 中以 `!` 开头的文本是 SPICE 指令。坐标是内部单位，手改易错乱；自动化优先直接写 `.cir` 网表（可读、可 diff、可由模板生成），确需从 `.asc` 转网表时再用 GUI 或命令行导出并核对。

| 指令 | 作用 | 示例 |
|------|------|------|
| `.param` | 定义参数与表达式 `{…}` | `.param Vin=24 Vout=5 duty={Vout/Vin}` |
| `.step param` | 参数扫描（`list`/`lin`/`dec`/`oct`） | `.step param L list 10u 15u 22u` |
| `.tran Tstep Tstop Tstart Tmax uic` | 瞬态仿真；`Tmax` 限制最大步长 | `.tran 0 4m 2m 20n uic` |
| `.meas tran 名 量 ...` | 自动测量：`AVG/RMS/PP/MAX/MIN/WHEN/FIND`，支持 `FROM…TO` | `.meas tran Vout_avg AVG V(out) FROM 3m TO 4m` |
| `.include` / `.lib` | 引入模型或子电路文件 | `.include mosfet.lib` |
| `.options` | 求解与保存选项 | `.options plotwinsize=0`（关闭波形压缩） |
| `.save` | 只保存关心的信号，减小 `.raw` 体积 | `.save V(out) I(L1)` |

## 示例网表：buck_openloop.cir

```spice
* buck_openloop.cir — 开环 Buck 稳态仿真：.param + .step + .meas
.param Vin=24 Vout=5 fsw=500k duty={Vout/Vin}
.param L=15u C=22u Rload=2.5
.step param L list 10u 15u 22u
.options plotwinsize=0
V1  pwm 0 PULSE(0 1 0 10n 10n {duty/fsw} {1/fsw})
S1  in sw pwm 0 SW1
D1  0 sw DFREE
L1  sw out {L} Rser=10m
C1  out 0 {C} Rser=5m
R1  out 0 {Rload}
.model SW1 SW(Ron=10m Roff=1Meg Vt=0.5)
.model DFREE D(Is=1e-7 Rs=5m N=1.1)
.tran 0 4m 2m 20n uic
.meas tran Vout_avg AVG V(out) FROM 3m TO 4m
.meas tran Vout_pp  PP  V(out) FROM 3m TO 4m
.meas tran IL_max   MAX I(L1) FROM 3m TO 4m
.end
```

说明：`L1`/`C1` 的 `Rser` 是 LTspice 元件串联电阻属性（分别模拟 DCR 与 ESR）；`PULSE` 时序为 `(V1 V2 Tdelay Trise Tfall Ton Tperiod)`；`.tran` 第 3 个参数 `2m` 只从 2 ms 开始保存数据，配合 3–4 ms 的测量窗口避开启动过程。

## Python 流程：生成网表 → 批处理运行 → 解析 .log

```python
"""ltspice_run.py — 生成 Buck 开环网表、批处理运行、解析 .meas 结果（Python 3.9+）
运行前把 LTSPICE 改为本机可执行文件路径；输出: sim/buck_auto.cir、sim/buck_auto.log"""
from __future__ import annotations
import re, subprocess
from pathlib import Path
from string import Template

LTSPICE = r"C:\Program Files\ADI\LTspice\LTspice.exe"      # 按实际安装路径/版本修改
NETLIST = Template(r"""* buck_auto.cir — 由 Python 生成的开环 Buck 稳态仿真
.param Vin=$vin Vout=$vout fsw=$fsw duty={Vout/Vin}
.param L=$l C=$c Rload=$rload
.step param L list $l_list
.options plotwinsize=0
V1  pwm 0 PULSE(0 1 0 10n 10n {duty/fsw} {1/fsw})
S1  in sw pwm 0 SW1
D1  0 sw DFREE
L1  sw out {L} Rser=10m
C1  out 0 {C} Rser=5m
R1  out 0 {Rload}
.model SW1 SW(Ron=10m Roff=1Meg Vt=0.5)
.model DFREE D(Is=1e-7 Rs=5m N=1.1)
.tran 0 4m 2m 20n uic
.meas tran Vout_avg AVG V(out) FROM 3m TO 4m
.meas tran Vout_pp  PP  V(out) FROM 3m TO 4m
.meas tran IL_max   MAX I(L1) FROM 3m TO 4m
.end
""")
MEAS_RE = re.compile(r"^\s*([A-Za-z_]\w*)\s*:\s+.*?=\s*([-+]?\d*\.?\d+(?:[eE][-+]?\d+)?)", re.M)

def run_batch(cir: Path, exe: str = LTSPICE, timeout: int = 300) -> str:
    """批处理运行 .cir 并返回 .log 文本。常用开关: -b 批处理、-run 立即运行；组合以版本帮助为准。"""
    subprocess.run([exe, "-b", "-run", str(cir)], check=True, timeout=timeout)
    log = cir.with_suffix(".log")
    if not log.exists():
        raise FileNotFoundError(f"未生成 {log}：检查安装路径、命令行开关与网表错误")
    return log.read_text(encoding="utf-8", errors="replace")

def parse_meas(log_text: str) -> list[tuple[str, float]]:
    """提取 .meas 的 (名称, 数值)；多步扫描时同一名称会按步重复出现，调用方按顺序分组。"""
    return [(name.lower(), float(val)) for name, val in MEAS_RE.findall(log_text)]

def main(outdir: str = "sim") -> None:
    out = Path(outdir); out.mkdir(exist_ok=True)
    cir = out / "buck_auto.cir"
    cir.write_text(NETLIST.substitute(vin=24, vout=5, fsw="500k", l="15u", c="22u",
                                      rload=2.5, l_list="10u 15u 22u"), encoding="ascii")
    for name, val in parse_meas(run_batch(cir)):
        print(f"{name:10s} = {val:.6g}")

if __name__ == "__main__":
    main()
```

## 使用方法与输出说明

1. 修改 `LTSPICE` 路径，运行 `python ltspice_run.py`；脚本在 `sim/` 生成 `buck_auto.cir` 并调用 LTspice 批处理。
2. `.meas` 结果写入 `sim/buck_auto.log`（GUI 中为 SPICE Error Log）；日志中每步出现一组 `vout_avg`、`vout_pp`、`il_max`（顺序对应 L = 10u、15u、22u）。
3. 预期量级：`vout_avg ≈ 4.6 V`，低于理想 `D·Vin = 5 V`，差值来自 D1 续流压降（约 0.49 V×0.79）与 S1 `Ron`、L1 `Rser` 压降；`vout_pp` 约 9–10 mV；`il_max ≈ Iout + ΔIL/2`（15 µH 时 ΔIL = 0.528 A，见 [[Python电路计算器]]）。
4. 需要完整波形时：在 GUI 中右键波形 → Export data as text，再用 `numpy.loadtxt` 或 `pandas.read_csv` 处理；`.raw` 是二进制（默认压缩），头部含变量表、数据区为按时间点交错的浮点数组，不同版本压缩标志会变化，非必要不建议手写解析器（可借助第三方转换工具）。

## 验证方法

- 极限校核：把 `SW1` 改为 `Ron=1u Roff=1G`、D1 改为理想二极管（极小 `Rs`、极小 `N`），`vout_avg` 应趋近 `D·Vin = 5 V`；恢复参数后压降应可手算复现。
- 步长收敛：比较 `.tran` 的 `Tmax` 取 `20n` 与 `2n` 时 `vout_pp`、`il_max` 的变化，偏差应小于设计关心的精度（纹波通常 < 5%）。
- 与解析计算对照：记录 `vout_pp` 并与 `ΔIL·(ESR + 1/(8·fsw·C))` 比较；看 `il_max` 是否等于 `Iout + ΔIL/2` 量级。
- 网表检查：生成后先人工打开 `sim/buck_auto.cir` 确认无残留 `$` 占位符、`.step` 列表与测量窗口正确；单步调试可先去掉 `.step`。
- 日志异常检查：`parse_meas` 返回条数应等于 3×3=9；条数不足时检查 `.log` 是否报 “Could not find …” 测量失败或收敛错误。

## 注意事项与常见陷阱

- 命令行开关（`-b`、`-run`、`-netlist` 等）与输出文件名随版本/安装路径变化；批处理出错时可能弹窗或直接返回，务必设置 `timeout` 并检查 `.log`。
- SPICE 词头里 `M` = 毫（1e-3）、`MEG` = 兆（1e6），与工程习惯的 `M` = 兆相反；`1Meg` 不是 `1M`。
- `uic` 跳过直流工作点，从零状态启动；若去掉 `uic`，带 LC 的理想回路可能找不到工作点而报错。启动阶段数据不要用于稳态测量。
- `.step` 会成倍增加日志测量条目与运行时间；扫描多维参数时优先用 `list` 控制规模，并保证日志解析顺序与扫描顺序一致。
- `.meas` 的 `FROM/TO` 必须在已保存时间段内；关闭波形压缩（`plotwinsize=0`）避免峰值被抹平。
- 路径含空格/中文时用 `subprocess` 列表参数而非拼接字符串；网表与模型文件建议用 ASCII 文件名，内容用 `encoding="ascii"` 写出。

## 关联笔记

- [[AI编程总索引]]
- [[SPICE模型处理]]
- [[LTspice调试]]
- [[LTspice电源变换器仿真]]
- [[SPICE仿真调试]]
- [[仿真结果验证]]
