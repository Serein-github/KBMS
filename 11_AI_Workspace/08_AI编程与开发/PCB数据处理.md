---
type: ai-dev
tags:
  - AI工作区
  - 编程
  - PCB
  - 数据处理
status: 待验证
updated: 2026-12-19
---

# PCB数据处理

## 定位与适用场景

处理 EDA/CAM 导出的文本类工程文件：Gerber（RS-274X）、Excellon 钻孔、BOM、坐标文件（CPL/Pick&Place）。常见任务：BOM 归并汇总、BOM 与坐标文件双向核对、Gerber 层统计与完整性体检、为贴片/采购准备数据。定位是“交付前自动体检 + 清单核对”，不替代 CAM 工具（CAM350、GerbView、KiCad Gerber Viewer）的图形级检查与 DRC。

## 数据文件类型与要点

| 文件 | 常见扩展名 | 格式要点 |
|------|------------|----------|
| Gerber 铜层 | `.GTL/.GBL`、`*-F_Cu.gbr/*-B_Cu.gbr` | RS-274X：`%FSLAX46Y46*%`（前导零省略、绝对坐标、X 4 位整数 + 6 位小数）、`%MOMM*%`/`%MOIN*%`、`%ADD10C,0.25*%` 光圈定义、`%LPD*%`/`%LPC*%` 极性、`G01` 直线、`G02/G03` 圆弧、`G75` 多象限、`D01` 画线、`D02` 移动、`D03` 闪光、`M02*` 结束 |
| 阻焊/钢网/丝印/板框 | `.GTS/.GBS/.GTP/.GBP/.GTO/.GKO`、`*_Mask/*_Paste/*_Silkscreen/*_Edge_Cuts.gbr` | 结构同 Gerber；板框用于估算外形尺寸与坐标越界检查 |
| Excellon 钻孔 | `.drl`、`*-PTH.drl/*-NPTH.drl` | `M48` 头、`METRIC,TZ`/`INCH,LZ`、`T1C0.300` 刀具直径、`%` 头结束、`T1` 选刀、`X…Y…` 坐标、`M30` 结束；PTH 与 NPTH 通常分开 |
| BOM | `.csv/.xlsx` | 列名随工具与模板变化（如 `Designator/Ref`、`Comment/Value`、`Footprint/Package`、`Quantity`、`MPN`），按列名映射而非列序读取 |
| 坐标文件 CPL | `.csv/.txt`（Altium/KiCad/JLCPCB 格式） | 列如 `Designator/Ref`、`Mid X/PosX`、`Mid Y/PosY`、`Layer/Side`、`Rotation/Rot`；单位与原点随导出设置变化 |

Gerber 坐标是**模态**的：某行省略 X 或 Y 表示沿用上一坐标；`%ADD11R,1.5X1.2*%` 这类矩形光圈定义里也含 `X`，所以做文本统计必须先剥离 `%…%` 扩展命令再找坐标。完整解析还涉及 G36/G37 区域填充、负极性、宏光圈与 Step & Repeat，工程上优先使用成熟解析库（如 gerbonara、pcb-tools）或 CAM 工具。

## 常见分析任务

1. **BOM 汇总**：按 `Value + Footprint` 归并，统计每类数量、SMT 总点数；检查重复位号与 `Quantity` 字段是否等于位号个数。
2. **BOM ↔ CPL 双向对比**：`BOM − CPL` 通常是 DNP、插件、手焊或测试点；`CPL − BOM` 通常是 BOM 漏项或位号笔误；同时核对层别（Top/Bottom）。
3. **层统计与完整性**：逐层统计光圈数、显式 D03 闪光数、D01 绘制数与坐标跨度；核对文件集合是否覆盖顶/底层铜、阻焊、钢网、丝印、板框、PTH/NPTH 钻孔。
4. **阻焊开窗/焊盘检查思路**：正常情况下铜层焊盘（D03）与阻焊层开窗一一对应，阻焊开窗单边通常比焊盘大 0.05–0.1 mm；但两层光圈尺寸/形状不同、散热焊盘可能用区域填充或开窗分割，因此文本统计只能给出“数量级异常”提示，判定必须回到 CAM/Gerber 查看器或 EDA 的 DRC 与制造输出检查。

## 示例代码：pcb_check.py

```python
"""pcb_check.py — BOM 汇总、BOM/CPL 对比与 Gerber 文本统计（仅标准库，Python 3.9+）"""
from __future__ import annotations
import csv, re
from collections import defaultdict
from pathlib import Path

def split_refs(text: str) -> list[str]:
    """'R1, R2 R5; C1-C3' -> ['R1','R2','R5','C1','C2','C3']（支持逗号/空格/分号与范围）。"""
    refs: list[str] = []
    for part in re.split(r"[,;\s]+", text.strip()):
        if not part:
            continue
        m = re.fullmatch(r"([A-Za-z_]+)(\d+)\s*[-~]\s*(?:[A-Za-z_]+)?(\d+)", part)
        if m:
            pre, a, b = m.group(1).upper(), int(m.group(2)), int(m.group(3))
            refs.extend(f"{pre}{i}" for i in range(a, b + 1))
        else:
            refs.append(part.upper())
    return refs

def load_bom(path: str | Path, cols: dict[str, str]) -> dict:
    """cols 映射列名 {'ref','value','footprint'}（可选 'qty'）；返回位号集合、重复位号与按值归并结果。"""
    rows, seen, dup = [], set(), set()
    with open(path, newline="", encoding="utf-8-sig") as f:
        for r in csv.DictReader(f):
            refs = split_refs(r[cols["ref"]])
            q = (r.get(cols.get("qty", "")) or "").strip()
            if q.isdigit() and int(q) != len(refs):
                print(f"[警告] {r[cols['ref']]!r} 数量={q} 与位号数={len(refs)} 不符")
            rows.append({"refs": refs, "value": r[cols["value"]].strip(), "fp": r[cols["footprint"]].strip()})
            for ref in refs:
                if ref in seen:
                    dup.add(ref)
                seen.add(ref)
    groups = defaultdict(list)
    for r in rows:
        groups[(r["value"], r["fp"])].extend(r["refs"])
    merged = sorted(({"value": v, "footprint": fp, "qty": len(rs), "refs": ",".join(rs)}
                     for (v, fp), rs in groups.items()), key=lambda d: (-d["qty"], d["value"]))
    return {"refs": seen, "duplicates": sorted(dup), "merged": merged}

def load_cpl(path: str | Path, cols: dict[str, str]) -> dict[str, dict]:
    """读取坐标文件；cols 映射 {'ref','x','y','layer','rot'}，返回 {位号: {x, y, layer, rot}}。"""
    out = {}
    with open(path, newline="", encoding="utf-8-sig") as f:
        for r in csv.DictReader(f):
            out[r[cols["ref"]].strip().upper()] = {
                "x": float(r[cols["x"]]), "y": float(r[cols["y"]]),
                "layer": r[cols["layer"]].strip(), "rot": float(r[cols["rot"]] or 0)}
    return out

def cross_check(bom_refs: set[str], cpl: dict) -> dict[str, list[str]]:
    return {"bom_only": sorted(bom_refs - set(cpl)), "cpl_only": sorted(set(cpl) - bom_refs)}

def gerber_stats(path: str | Path) -> dict:
    """Gerber RS-274X 文本级统计：单位、小数位、光圈数、显式 D03/D01 次数、坐标跨度。
    仅做快速体检：模态坐标、G36/G37 区域与圆弧 I/J 会带来偏差；精确解析请用 gerbonara/pcb-tools。"""
    text = Path(path).read_text(encoding="ascii", errors="replace")
    m = re.search(r"%FSLAX(\d)(\d)Y(\d)(\d)\*%", text)
    dec = int(m.group(2)) if m else None
    unit = "mm" if "%MOMM*%" in text else ("inch" if "%MOIN*%" in text else "?")
    apertures = re.findall(r"%ADD(\d+)([A-Za-z]),([^*]+)\*%", text)
    body = re.sub(r"%[^%]*%", "", text)                 # 先剥离扩展命令（光圈定义里也含 X）
    xs = [int(v) for v in re.findall(r"X(-?\d+)", body)]
    ys = [int(v) for v in re.findall(r"Y(-?\d+)", body)]
    scale = 10 ** (-dec) if dec is not None else 1.0
    span = (round((max(xs) - min(xs)) * scale, 3), round((max(ys) - min(ys)) * scale, 3)) if xs and ys else None
    return {"file": Path(path).name, "unit": unit, "decimals": dec, "apertures": len(apertures),
            "flashes_D03": len(re.findall(r"D0?3\*", body)),
            "draws_D01": len(re.findall(r"D0?1\*", body)), "span": span}

if __name__ == "__main__":
    p = Path("bom_demo.csv")
    p.write_text("Ref,Value,Footprint\nR1;R2,10k,R0402\nR3,10k,R0402\nC1-C3,100n,C0402\n", encoding="utf-8")
    bom = load_bom(p, {"ref": "Ref", "value": "Value", "footprint": "Footprint"})
    print("位号数:", len(bom["refs"]), "重复:", bom["duplicates"])
    for g in bom["merged"]:
        print(f"{g['value']:6s} {g['footprint']:6s} x{g['qty']}  {g['refs']}")
    p.unlink()
```

## 使用方法与输出说明

- BOM 与 CPL 对比：`bom = load_bom("bom.csv", {"ref": "Designator", "value": "Value", "footprint": "Footprint", "qty": "Quantity"})`；`cpl = load_cpl("cpl.csv", {"ref": "Designator", "x": "Mid X", "y": "Mid Y", "layer": "Layer", "rot": "Rotation"})`；`cross_check(bom["refs"], cpl)`。列名以实际导出文件表头为准。
- 演示输出：`位号数: 6 重复: []`，随后两行 `100n C0402 x3 C1,C2,C3` 与 `10k R0402 x3 R1,R2,R3`。
- Gerber：`gerber_stats("board-F_Cu.gbr")` 返回如 `{"unit": "mm", "decimals": 6, "apertures": 12, "flashes_D03": 486, "draws_D01": 2310, "span": (60.0, 45.0)}`；`flashes_D03` 接近贴片/插件焊盘数，可用于与 BOM/CPL 数量级粗略对照。

## 数据验证清单

- [ ] Gerber 头含 `%FSLA…*%` 与 `%MOMM*%`（或 `%MOIN*%`），各层单位一致；Excellon 头含 `METRIC`/`INCH` 与零抑制格式。
- [ ] 层文件齐全：顶层/底层铜、阻焊、钢网、丝印、板框、钻孔（PTH 与 NPTH 分开），文件非空且来自同一版次与导出时间。
- [ ] Gerber 坐标跨度与板框尺寸一致（允许拼板/工艺边偏移），无坐标明显越界。
- [ ] BOM：位号唯一、`Quantity` 与位号数一致、DNP 有明确标注、封装列与坐标文件匹配。
- [ ] CPL：与 BOM 双向差集为空或每项有解释；层别 Top/Bottom 与位号前缀/封装一致；旋转角度单位与贴片厂约定一致。
- [ ] CSV 编码为 UTF-8/UTF-8-BOM，小数点分隔符为 `.`，列名无隐藏空格或 BOM 残留。

## 注意事项与常见陷阱

- Gerber 文本统计只是“体检”不是“DRC”：模态省略坐标、G36/G37 区域填充的散热焊盘、负极性开窗、圆弧与宏光圈都可能让计数偏离真实图形；关键判定用 CAM 工具或成熟解析库。
- Excellon 坐标可能是隐式小数（如 `X012345Y067890` 按 3.3 格式解释）也可能是显式小数点，必须先看头部与样例；钻孔只统计数量时注意刀具更换与重复钻孔（G85 槽孔）。
- 坐标文件原点和轴向：Board Origin 与全局原点可能不同；Protel/Altium 与部分贴片机 Y 轴方向相反；Altium 与贴片厂对 0° 的定义可能不同（需旋转校正表或首件确认）。
- 旋转角 `None`/空字符串、位号大小写、BOM 中的替代料分组（`R1|R2`）都要在列映射层处理，不要直接 `float()` 崩溃。
- CSV 用 `newline=""` 与 `utf-8-sig` 读取；给 Excel 的结果用 `utf-8-sig` 写出。AI 生成的 Gerber 解析代码常忽略 `%…%` 扩展命令与模态坐标，务必用真实文件抽检。

## 关联笔记

- [[AI编程总索引]]
- [[Python工程工具]]
- [[BOM管理]]
- [[文件处理自动化]]
