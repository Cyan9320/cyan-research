# Cyan Research

面向 Codex 的统一科研与学术写作技能，从研究问题、文献调研、实验分析到论文写作、科研绘图和审稿修订。适用于自然科学、计算机科学以及人文社科，根据学科和任务阶段选择流程。

## 安装

Windows PowerShell：

```powershell
$skillRoot = if ($env:CODEX_HOME) { Join-Path $env:CODEX_HOME 'skills' } else { Join-Path $HOME '.codex/skills' }
New-Item -ItemType Directory -Path $skillRoot -Force | Out-Null
git clone https://github.com/Cyan9320/cyan-research.git (Join-Path $skillRoot 'cyan-research')
```

macOS / Linux：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
git clone https://github.com/Cyan9320/cyan-research.git "${CODEX_HOME:-$HOME/.codex}/skills/cyan-research"
```

确保 `SKILL.md` 在技能目录根部。以上命令适用于首次安装；目录已存在时请先检查本地修改再选择更新方式。私有仓库需要 GitHub 访问权限。安装后开启新的 Codex 会话。

## 调用示例

```text
$cyan-research 围绕我的研究方向，帮我收敛研究问题，评估需要哪些证据。
```

```text
$cyan-research 精读我提供的论文，整理文献证据表，核对关键结论与原文。
```

```text
$cyan-research 根据真实实验结果撰写结果与讨论，生成可复现的科研图表。
```

```text
$cyan-research 预审这篇论文，重点检查方法、结果、引用和论证是否一致。
```

## 工作流程

| 阶段 | 能力 |
| --- | --- |
| [研究设计](references/question-and-design.md) | 选题、研究问题、创新点与证据缺口 |
| [文献与证据](references/literature-and-evidence.md) | 检索、精读、Zotero、引用核验与综述 |
| [实验与分析](references/experiments-and-analysis.md) | 数据质量、统计分析、可复现计算与自动实验迭代 |
| [写作与绘图](references/writing-and-figures.md) | 文章结构、起草、润色、图表和汇报 |
| [审稿与交付](references/review-and-delivery.md) | 模拟评审、修订、返修回复与稿件一致性检查 |

核心入口是 [SKILL.md](SKILL.md)。自动匹配合适的科研任务，按需读取专项流程。技能可独立使用，Zotero、科研计算库、专业数据库和额外工具按实际可用情况接入。需要数据库权限、受限全文或外部实验资源时，须单独配置实际访问能力。

## 设计原则

重要结论可追溯到真实来源或实际研究结果；区分摘要和全文证据、已观察结果和拟议实验；保留原始数据、可复现分析过程及必要的不确定性。科研判断与论文责任由研究者承担。

## 灵感与来源

- [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)
- [Nature Skills](https://github.com/Yuan1z0825/nature-skills)
- [Academic Research Skills for Codex](https://github.com/Imbad0202/academic-research-skills-codex)
- [Codex Autoresearch](https://github.com/leo-lilinxiao/codex-autoresearch)
- [Codex Claude Academic Skills](https://github.com/zLanqing/codex-claude-academic-skills)

Cyan Research 是针对 Codex 独立编写的工作流整合。专项文件包含各阶段的参考来源，未将外部技能库打包进本仓库。
