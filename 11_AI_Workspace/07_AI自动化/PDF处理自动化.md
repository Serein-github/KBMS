---
type: ai-automation
tags:
  - AI工作区
  - 自动化
  - PDF处理
status: 待验证
updated: 2026-12-19
---

# PDF处理自动化

## 目标与适用场景
数据手册、应用笔记、标准与论文多以 PDF 进入知识库。本方案用脚本批量完成元数据提取、文本提取、拆分合并、扫描件 OCR 与初步 Markdown 导出，把“打开—复制—粘贴—改格式”的重复劳动压缩成一条命令，再交给 [[PDF知识提取]] 与人工校对。

## 工具选型
| 工具 | 安装 | 适用任务 | 说明 |
| --- | --- | --- | --- |
| PyMuPDF（`pymupdf`，旧导入名 `fitz`） | `pip install pymupdf` | 元数据、书签、逐页文本、拆分合并、页面渲染 | 速度快，本页主示例；API 以官方文档为准 |
| pdfplumber | `pip install pdfplumber` | 表格抽取、按坐标取字 | 表格密集文档更合适，速度较慢 |
| Tesseract / ocrmypdf | 单独安装并加语言包 | 扫描件 OCR、生成可搜索 PDF | 中文需 `chi_sim` 语言包，效果取决于扫描质量 |
| Pandoc / PyMuPDF4LLM 等 | 各自官方方式 | PDF → Markdown 等格式转换 | 复杂版式效果有限，必须人工校对 |

## 批量流程
1. **入库登记**：新 PDF 放入 Vault 外暂存目录，可先记录文件大小与 SHA-256。
2. **判断文本层**：导出文本去空白后字符数远小于“页数 × 50”时，基本可判定为扫描件，转 OCR。
3. **批量提取**：PyMuPDF 导出 `meta.json`、书签数与逐页文本；需要时拆分/合并页面。
4. **整理草稿**：按下方目录规范输出，复杂文档再转 Markdown 草稿，人工校对后写入 `09_References` 或 `00_Inbox`。

## 输出命名与目录规范
| 输出项 | 约定 | 示例 |
| --- | --- | --- |
| 子目录 | 每个 PDF 一个同名子目录，位于 Vault 外暂存区 | `<out>/<stem>/` |
| 元数据 | `meta.json`：文件名、页数、加密标志、书签数、PDF 元数据 | `<out>/<stem>/meta.json` |
| 文本 | `<stem>.txt`，逐页以 `<!-- page N -->` 标记分页 | `<out>/<stem>/<stem>.txt` |
| 渲染图 / OCR | `<stem>-p001.png`，页号对齐便于回查 | `<out>/<stem>/<stem>-p001.png` |
| Markdown 草稿 | 头部保留原文件名、页码、提取工具与日期 | 校对后再入库 |

## 示例脚本：批量元数据与文本提取（AUTO-005，依赖 `pip install pymupdf`）
```python
#!/usr/bin/env python3
"""AUTO-005 批量提取 PDF 元数据与文本（依赖 pip install pymupdf；默认跳过已有输出）。"""
import argparse, json
from pathlib import Path

def main() -> int:
    ap = argparse.ArgumentParser(description="批量提取 PDF 元数据/文本")
    ap.add_argument("--input", type=Path, required=True, help="PDF 目录（递归查找）")
    ap.add_argument("--out", type=Path, required=True, help="输出目录，每个 PDF 一个子目录")
    ap.add_argument("--text", action="store_true", help="同时导出逐页文本 <stem>.txt")
    ap.add_argument("--overwrite", action="store_true", help="覆盖已存在的输出")
    args = ap.parse_args()
    try:
        import pymupdf as fitz  # PyMuPDF 新版导入名
    except ImportError:
        try:
            import fitz  # 兼容旧版
        except ImportError:
            print("缺少依赖，请先执行：pip install pymupdf"); return 2
    pdfs = sorted(p for p in args.input.rglob("*") if p.suffix.lower() == ".pdf")
    if not pdfs:
        print(f"未找到 PDF：{args.input}"); return 1
    done = skipped = failed = 0
    for pdf in pdfs:
        target_dir = args.out / pdf.stem
        meta_path = target_dir / "meta.json"
        if meta_path.exists() and not args.overwrite:
            print(f"[跳过] {pdf.name}：输出已存在"); skipped += 1; continue
        try:
            with fitz.open(str(pdf)) as doc:
                if doc.needs_pass:
                    print(f"[加密跳过] {pdf.name}"); skipped += 1; continue
                target_dir.mkdir(parents=True, exist_ok=True)
                info = {"file": pdf.name, "pages": doc.page_count, "encrypted": doc.is_encrypted,
                        "toc_entries": len(doc.get_toc()), "metadata": dict(doc.metadata or {})}
                if args.text:
                    parts = [f"\n\n<!-- page {i} -->\n\n" + pg.get_text("text") for i, pg in enumerate(doc, 1)]
                    (target_dir / f"{pdf.stem}.txt").write_text("".join(parts), encoding="utf-8")
                meta_path.write_text(json.dumps(info, ensure_ascii=False, indent=2), encoding="utf-8")
                print(f"[OK] {pdf.name}：{info['pages']} 页，书签 {info['toc_entries']} 条"); done += 1
        except Exception as exc:  # 单个文件损坏或异常不阻断整批
            print(f"[失败] {pdf.name}：{exc}"); failed += 1
    print(f"完成：成功 {done}，跳过 {skipped}，失败 {failed}，输出目录 {args.out}")
    return 1 if failed else 0

if __name__ == "__main__":
    raise SystemExit(main())
```

## 拆分、合并与 OCR 片段
```python
import pymupdf  # 合并 a.pdf、b.pdf，并把 big.pdf 按页拆成单页文件

with pymupdf.open() as out:
    for name in ["a.pdf", "b.pdf"]:
        with pymupdf.open(name) as src:
            out.insert_pdf(src)
    out.save("merged.pdf")
with pymupdf.open("big.pdf") as doc:
    for i in range(doc.page_count):
        part = pymupdf.open()
        part.insert_pdf(doc, from_page=i, to_page=i)
        part.save(f"big_p{i + 1:03d}.pdf")
        part.close()
```
```bash
# 扫描件 OCR（需安装 Tesseract 与 chi_sim/eng 语言包，参数以 tesseract --help 为准）
tesseract "scan_p001.png" "scan_p001" -l chi_sim+eng --psm 6
# 已安装 ocrmypdf 时可直接给扫描 PDF 加文本层（先小样本验证）
ocrmypdf -l chi_sim+eng input.pdf output.pdf
```

## 使用步骤
1. 安装依赖 `pip install pymupdf`（OCR 另装 Tesseract；表格抽取可加 `pdfplumber`）。
2. 先提取：`python auto_005_pdf_batch.py --input "d:/pdf_in" --out "d:/pdf_out" --text`，抽查页数、标题与前言文本。
3. 需要 Markdown 时用转换工具生成草稿，按 [[PDF知识提取]] 校对后入库；可按页分块并检索关键词（如“Absolute Maximum Ratings”“Electrical Characteristics”），避免整本塞进 AI 上下文。

## 人工检查点与质量门禁
- [ ] **表格**：列对齐、单位、脚注与 min/typ/max 是否错位
- [ ] **公式**：上下标、希腊字母（µ/Ω/℃）等特殊符号是否乱码
- [ ] **图与波形**：曲线、封装图、时序图不会进入纯文本，需单独截图并标注页码
- [ ] **阅读顺序**：双栏排版、页眉页脚、侧边栏是否混入正文；扫描件是否倾斜、遮挡、漏识别
- [ ] 自动提取内容均标注来源文件名与页码，核对后再写入结论性笔记

## 安全、备份与回滚
脚本对源 PDF 只读，输出写入独立目录；不加 `--overwrite` 时重复运行不覆盖已有结果，天然幂等。回滚只需删除输出目录中的对应子目录。仅处理合法获取、个人学习用途的资料；受版权或 NDA 限制的 PDF 不提交 Git，也不上传外部 AI 服务。

## 局限与注意事项
- PyMuPDF 文本提取不还原版式；复杂表格用 pdfplumber 或人工录入更可靠；加密、损坏文件需单独处理。
- 第三方库的导入名、接口与命令行参数随版本变化，安装前查阅官方文档；Markdown 转换没有“一键完美”方案。

## 关联笔记
- [[自动化总索引]]
- [[自动化脚本索引]]
- [[PDF知识提取]]
- [[数据手册知识提取]]
- [[数据手册分析工作流]]
- [[文件处理自动化]]
- [[数据手册来源验证]]
- [[知识笔记生成]]
