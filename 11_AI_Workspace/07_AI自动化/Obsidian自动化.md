---
type: ai-automation
tags:
  - AI工作区
  - 自动化
  - Obsidian
status: 待验证
updated: 2026-12-19
---

# Obsidian自动化

## 目标与适用场景
解决手工重复维护 Obsidian 笔记元数据的劳动：新笔记 frontmatter 不统一、字段缺失、标签写法各异、仪表盘靠肉眼统计。适用于模板预设属性、建立只读查询仪表盘、规范命名，以及确认后由外部 Python 脚本统一修正大量笔记的 YAML 头。

## 当前仓库现状
| 项目 | 现状 | 说明 |
| --- | --- | --- |
| 核心插件 | `templates`、`properties`、`bases`、`daily-notes`、`workspaces` 等已启用 | 可直接用模板与属性视图 |
| 社区插件 | 已安装 Claudian、Global Proxy、Outliner、GitHub Sync | 见 `.obsidian/community-plugins.json` |
| Templater / QuickAdd / Dataview | **未安装** | 下文为概念与示例，安装配置以官方文档为准 |
| 链接与回收站 | `alwaysUpdateLinks: true`，`newLinkFormat: "absolute"`，`trashOption: "local"` | 内部重命名自动更新双链；删除进入 `.trash/` |

## 实现方案
### 1. 模板与属性规范
- 核心 **Templates** 插件在模板中预设 frontmatter，插入时替换 `{{date:YYYY-MM-DD}}`、`{{time}}`、`{{title}}` 等变量；**Templater**（可选，未安装）支持更强变量、日期格式化与脚本；**QuickAdd**（可选，未安装）用于一键捕获到 `00_Inbox`。
- 统一字段约定：`type`（`ai-automation` / `ai-index` / `note` / `moc` / `template` 等）、`tags`（块列表，每行 `- 标签`）、`status`（`待验证` / `已整理` / `归档` 等）、`updated`（`YYYY-MM-DD`）；自动化笔记 `status` 一律 `待验证`。

### 2. Dataview 查询仪表盘（示例，需安装 Dataview；失效/孤立检测需脚本或插件支持）
```dataview
TABLE WITHOUT ID key AS "status", length(rows) AS "数量"
FROM "11_AI_Workspace"
GROUP BY status
SORT length(rows) DESC
```
失效链接与孤立笔记不在核心 Obsidian 的能力范围内：优先用标准库 Python 审计脚本（见 [[知识链接自动化]]），或在 [[失效链接检查]]、[[孤立笔记检查]] 仪表盘页手工维护。

### 3. 命名与重命名规则
- **文件名唯一**：Obsidian 以文件名（不含 `.md`）作为双链解析基准，同名会造成裸双链歧义；在 Obsidian 内新建/移动同名笔记时会提示冲突或自动改名。
- **已知同名冲突**：`功率半导体研究`、`磁性器件研究`、`汽车电子研究` 同时存在于 `09_References` 与 `11_AI_Workspace`，引用时必须带完整路径，例如 `[[11_AI_Workspace/04_AI技术研究与分析/功率半导体研究|功率半导体研究]]`。
- **Wikilink 自动更新**：本库开启 `alwaysUpdateLinks`，在 Obsidian 内重命名/移动会自动改写指向它的双链；**外部脚本重命名不会触发**，需先建立“旧名 → 新名”映射并由 [[知识链接自动化]] 协同处理。

### 4. 外部脚本批量检查/补全 frontmatter（AUTO-001）
```python
#!/usr/bin/env python3
"""AUTO-001 批量检查/补全 Obsidian 笔记 frontmatter（默认 dry-run，仅依赖标准库）。"""
import argparse, re
from datetime import date
from pathlib import Path

SKIP = {".obsidian", ".trash", ".git", ".claude", ".claudian"}
FM_RE = re.compile(r"\A---(\r?\n)(.*?)\r?\n---\r?\n?", re.S)
REQUIRED = ("type", "tags", "status", "updated")

def guess_type(rel: Path) -> str:
    table = {"11_AI_Workspace": "ai", "12_Templates": "template", "13_Dashboard": "dashboard"}
    return "moc" if rel.name == "MOC.md" else table.get(rel.parts[0], "note")

def main() -> int:
    ap = argparse.ArgumentParser(description="检查/补全 frontmatter（默认 dry-run）")
    ap.add_argument("--vault", type=Path, default=Path("."))
    ap.add_argument("--root", type=str, default="", help="仅处理子目录，如 11_AI_Workspace")
    ap.add_argument("--fix", action="store_true", help="为已有 frontmatter 补全缺失字段")
    ap.add_argument("--init", action="store_true", help="为缺少 frontmatter 的笔记新建头部（隐含 --fix）")
    ap.add_argument("--today", default=date.today().isoformat(), help="updated 默认日期")
    args = ap.parse_args()
    args.fix = args.fix or args.init
    vault = args.vault.resolve()
    defaults = {"tags": "[]", "status": "待验证", "updated": args.today}
    stats = {"scanned": 0, "no_fm": 0, "missing": 0, "changed": 0}
    for md in sorted((vault / args.root if args.root else vault).rglob("*.md")):
        rel = md.relative_to(vault)
        if any(p in SKIP for p in rel.parts):
            continue
        stats["scanned"] += 1
        with md.open("r", encoding="utf-8-sig", newline="") as f:
            raw = f.read()
        m = FM_RE.match(raw)
        if not m:  # 情况 A：没有 frontmatter
            stats["no_fm"] += 1
            if not args.init:
                print(f"[缺 frontmatter] {rel.as_posix()}"); continue
            nl = "\r\n" if "\r\n" in raw else "\n"
            header = [f"type: {guess_type(rel)}", "tags: []", "status: 待验证", f"updated: {args.today}"]
            new = "---" + nl + nl.join(header) + nl + "---" + nl + nl + raw
        else:  # 情况 B：已有 frontmatter，检查缺失字段
            nl, lines = m.group(1), m.group(2).splitlines()
            keys = {ln.split(":", 1)[0].strip() for ln in lines if ":" in ln and not ln[:1].isspace()}
            missing = [k for k in REQUIRED if k not in keys]
            if not missing:
                continue
            stats["missing"] += 1
            print(f"[缺字段 {','.join(missing)}] {rel.as_posix()}")
            if not args.fix:
                continue
            for k in missing:
                lines.append(f"{k}: {guess_type(rel) if k == 'type' else defaults[k]}")
            new = "---" + nl + nl.join(lines) + nl + "---" + nl + raw[m.end():]
        stats["changed"] += 1
        if args.fix:
            with md.open("w", encoding="utf-8", newline="") as f:
                f.write(new)
    mode = "APPLY" if args.fix else "DRY-RUN"
    print(f"[{mode}] 扫描 {stats['scanned']} 篇；缺 frontmatter {stats['no_fm']}；缺字段 {stats['missing']}；"
          f"{'已写入' if args.fix else '将修改'} {stats['changed']} 篇")
    return 0

if __name__ == "__main__":
    raise SystemExit(main())
```

## 使用步骤
1. 确认 Vault 已提交或已备份；脚本保存到 Vault 之外（仓库目前没有脚本目录），仅依赖 Python 3.10+ 标准库；如需完整 YAML 校验可另装 `pyyaml`（本示例只处理简单单行字段）。
2. 只读试跑：`python auto_001_frontmatter.py --vault "d:/KBMS" --root "11_AI_Workspace"`。
3. 小范围写入验证：追加 `--fix`（或 `--init` 为无头部笔记新建），检查 `git diff` 只有 frontmatter 变化、正文未动，再扩大范围。

## 人工检查点与质量门禁
- [ ] dry-run 文件数与预期一致，未把 `.obsidian`、`.trash` 计入
- [ ] `git diff` 中正文、代码块、表格未变，仅 frontmatter 有增改
- [ ] `type` 推断结果抽查 10 篇是否合理；`tags: []` 留给 [[知识标签自动化]] 处理

## 安全、备份与回滚
运行前 `git add -A && git commit` 或打快照 tag；回滚用 `git checkout -- <路径>` 或 `git reset --hard <tag>`。脚本不删除文件、不改名；带 BOM 的 UTF-8 文件会被规范为无 BOM UTF-8。

## 局限与注意事项
- 行式解析不是完整 YAML 解析器，不处理多行块标量与嵌套对象；复杂 frontmatter 会按“已有字段”跳过。
- 对空文件使用 `--init` 只新增 frontmatter，正文仍为空，之后会进入 [[知识库自动化]] 的“待验证”统计，请谨慎批量使用。
- 插件安装、命令与查询语法随版本变化，以 Obsidian 及各插件官方文档为准。

## 关联笔记
- [[自动化总索引]]
- [[自动化脚本索引]]
- [[知识标签自动化]]
- [[知识链接自动化]]
- [[知识库自动化]]
- [[文件处理自动化]]
- [[Git工作流自动化]]
- [[AI输出管理规范]]
