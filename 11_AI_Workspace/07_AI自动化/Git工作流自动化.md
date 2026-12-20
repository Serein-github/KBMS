---
type: ai-automation
tags:
  - AI工作区
  - 自动化
  - Git工作流
status: 待验证
updated: 2026-12-19
---

# Git工作流自动化

## 目标与适用场景
知识库既是笔记仓库也是 Git 仓库，自动化脚本与人工批量修改都会改动大量文件。本方案建立“提交前检查 + 规范提交 + 定期快照 + 可回滚”的工作流：防止误提交大文件、临时文件或密钥，让每次批量修改都有清晰提交说明与回滚点，并为 [[自动化总索引]] 中所有写操作脚本提供统一备份基线。

## 当前仓库 .gitignore 规则解读
| 规则 | 含义 | 自动化注意 |
| --- | --- | --- |
| `.obsidian/workspace.json`、`workspace-mobile.json` | 本地界面布局，因设备而异 | 不同步；若文件已被跟踪，`.gitignore` 不会自动取消跟踪，需 `git rm --cached` 并保留本地文件 |
| `.trash/` | Obsidian 本地回收站 | 脚本扫描与提交检查均跳过 |
| `*.tmp`、`*.tmp.*`、`.DS_Store`、`Thumbs.db`、`desktop.ini` | 临时文件与系统文件 | 日志、JSONL、报告等临时输出不要写进 Vault |
| `# .obsidian/plugins/`（默认注释） | 默认提交插件代码（约 3.4 MB），取消注释可忽略 | 是否入库需明确取舍 |
| `.claude/` | Claude Code 本地配置 | 可能含本机设置，不应提交 |

**.obsidian/ 下其余文件默认被跟踪**（如 `app.json`、`community-plugins.json`、插件数据），提交前确认其中没有 token、同步凭据或代理配置等敏感信息。

## 提交前检查项与提交信息规范
| 检查 | 规则 / 阈值 | 级别 | 处理 |
| --- | --- | --- | --- |
| 敏感文件名 | `.env`、`*.pem`、`*.key`、`*.p12`、`*.pfx`、`*id_rsa*`、`*credentials*` | 阻断 | 移出仓库并加入 `.gitignore` |
| 疑似敏感内容 | 私钥头，或 `api_key/secret/password/token` 后跟引号包裹的 8 位以上字符串 | 阻断 | 删除或改占位符，必要时轮换密钥 |
| 大文件 | 单文件超过 5120 KB（5 MB） | 阻断 | 放 Vault 外，或另行评估 Git LFS |
| 空文件 / 临时文件 | 0 字节 `.md` 仅提示；`.trash/`、`*.tmp` 已由 `.gitignore` 排除 | 提示 / 阻断 | 混入临时文件说明规则被绕过，需检查 |
| 版权与隐私 | 受限数据手册、客户资料、个人敏感信息 | 提示 | 人工确认授权，不提交 NDA 内容 |

提交信息格式：`<type>(<scope>): <简述>`。`docs`（新增/修订笔记）、`feat`（新结构/模板/仪表盘）、`fix`（修正错误内容或失效链接）、`chore`（重命名、元数据、批量整理、快照）、`refactor`（目录重组、笔记拆分合并）。示例：`docs(ai自动化): 补全 12 篇自动化方案笔记`。

## 示例脚本：提交前检查（AUTO-010，Git Bash）
```bash
#!/usr/bin/env bash
# AUTO-010 Git 提交前检查（Git Bash + GNU grep）：敏感文件名、空文件、大文件、疑似敏感内容（只读）
set -uo pipefail
cd "$(git rev-parse --show-toplevel)" || exit 2
MAX_KB=5120
fail=0
pattern='(-----BEGIN [A-Z ]*PRIVATE KEY-----|(api[_-]?key|secret|password|passwd|token)\s*[:=]\s*["'"'"'][^"'"'"']{8,})'

while IFS= read -r -d '' f; do
  [ -f "$f" ] || continue
  case "$f" in  # 1) 敏感文件名
    .env|*.env|*.pem|*.key|*.p12|*.pfx|*id_rsa*|*credentials*) echo "[阻断-敏感文件] $f"; fail=1 ;;
  esac
  [ -s "$f" ] || echo "[提示-空文件] $f"  # 2) 0 字节文件仅提示
  size_kb=$(( $(wc -c < "$f") / 1024 ))   # 3) 大文件
  if [ "$size_kb" -gt "$MAX_KB" ]; then echo "[阻断-大文件 ${size_kb}KB] $f"; fail=1; fi
  # 4) 文本文件中的疑似私钥或口令赋值
  if grep -Iq . "$f" 2>/dev/null && grep -nEI "$pattern" "$f" >/dev/null 2>&1; then
    echo "[阻断-疑似敏感信息] $f"; fail=1
  fi
done < <(git ls-files -z --others --modified --exclude-standard)

if [ "$fail" -ne 0 ]; then echo "检查未通过：请先处理 [阻断] 项。"; exit 1; fi
echo "检查通过：未发现阻断项。"
```

PowerShell 7+ 快速预检（大文件与变更概览，示例）：
```powershell
$root = git rev-parse --show-toplevel; Set-Location $root
$changed = git status --porcelain=v1 --untracked-files=all
$changed | ForEach-Object { $_.Substring(3).Trim('"') } |
  Where-Object { Test-Path -LiteralPath $_ -PathType Leaf } |
  Where-Object { (Get-Item -LiteralPath $_).Length -gt 5MB } |
  ForEach-Object { Write-Warning "大文件：$_" }
"变更项数：$($changed.Count)"
```

## 预演、提交与定期快照（AUTO-011）
```bash
# dry-run：只列出将要纳入的变更与检查结果，不执行 add
git status --porcelain=v1 --untracked-files=all
bash git_check.sh

# 确认后暂存、复核并提交
git add -A
git diff --cached --stat
git commit -m "docs(ai自动化): 补全 12 篇自动化方案笔记"

# AUTO-011 定期快照：有改动才提交并打带日期的附注 tag（可由任务计划程序触发）
stamp=$(date +%Y%m%d-%H%M%S)
if [ -n "$(git status --porcelain)" ]; then
  git add -A
  git commit -m "chore(snapshot): 自动快照 $stamp"
  git tag -a "snapshot-$stamp" -m "自动快照 $stamp"
else
  echo "工作区干净，无需快照"
fi
```

## 分支、备份与冲突处理
1. **基线**：批量脚本运行前先提交或打快照 tag；回滚单文件用 `git checkout -- <路径>`，整库用 `git reset --hard <tag>`（先确认无未提交改动）。
2. **分支试验**：大规模重命名/重组前新建分支（如 `git switch -c auto/rename-20261219`），验证后再合回 `main`。
3. **远程备份**：`main` 保持可发布状态，用私有远程仓库或已安装的 GitHub Sync 插件同步；避免自动快照脚本与同步插件同时写入。
4. **冲突处理**：同步前 `git pull --rebase`；`workspace.json` 等本地状态文件冲突时不要手工合并 JSON，保留本地或重新生成；笔记正文冲突逐段合并后重跑 [[知识链接自动化]] 与 [[知识库自动化]]。
5. **误提交补救**：未推送可 `git reset --soft HEAD~1` 重做；已推送且含敏感信息需立即更换密钥并评估历史清理，不能只回退提交。

## 隐私保护检查清单
- [ ] 不提交 API Key、Token、密码、私钥、同步凭据、代理订阅链接
- [ ] 不提交客户资料、项目保密文档、受 NDA/版权限制的数据手册与付费资料
- [ ] `.claude/`、`.obsidian/workspace.json`、`.trash/`、`*.tmp` 保持被忽略
- [ ] 远程仓库使用私有可见性；提交前复核 `git diff --cached`

## 使用步骤与局限
- 使用：在 Git Bash 进入仓库根目录运行 `bash git_check.sh`（脚本保存为 Vault 外文件或手动复制执行；仓库目前没有脚本目录）；可选把调用写入 `.git/hooks/pre-commit`（该目录不随仓库版本化、仅本机生效）。批量写入后按“复核 diff → add → 检查 → commit”执行，定期快照交由任务计划程序。
- 局限：正则检查有漏报与误报（文档示例里形如 `password = "..."` 的文本可能被误判为阻断），加密或压缩内容无法靠文本 grep 发现；PowerShell 片段仅做快速预检，重命名行（`R old -> new`）不参与大文件判断。自动快照会产生较多 commit 与 tag，建议每日一次并定期清理；Git 行为以 `git help` 与官方文档为准。

## 关联笔记
- [[自动化总索引]]
- [[自动化脚本索引]]
- [[文件处理自动化]]
- [[Obsidian自动化]]
- [[知识库自动化]]
- [[知识链接自动化]]
- [[AI使用风险管理]]
- [[AI输出管理规范]]
