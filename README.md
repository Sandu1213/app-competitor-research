# app-competitor-research

让 AI Agent 调研一个手机 App：整理**功能清单**，找全**同类竞品**，对比功能、定价、评分和用户评价。报告里每个数字都标注来源和抓取时间。

适用于 Claude Code、Codex 以及其他能读取 `SKILL.md` 的 Agent。数据来自苹果公开接口，**不需要任何 API Key**。

## 能做什么

| 你对 Agent 说 | 它会做 |
|---|---|
| 「调研一下这个 App：<App Store 链接>，给功能清单和类似产品」 | 拉取商店信息和评论，读描述与更新说明，整理功能清单；用 10 个以上关键词搜索竞品，输出功能矩阵、定价和口碑对比 |
| 「<App 名> 的竞品有哪些？差评都在说什么？」 | 合并多个搜索词的结果，按命中次数排序候选；按主题统计差评 |
| 「对比 A、B、C 三个 App 的会员价格和评分」 | 批量查询元数据和 App 内购价格，生成对比表 |

产出：一份 Markdown 报告，包括结论、基本信息、功能清单、竞品功能矩阵、用户口碑、差异与机会、未核实项，以及一份可复查的原始数据（CSV / JSON）。

## 快速接入

### 方式一：让 Agent 安装（推荐）

把下面这句话发给你的 Agent：

```text
帮我全局安装这个 skill：https://github.com/Sandu1213/app-competitor-research
```

Agent 会执行：

```bash
npx skills add Sandu1213/app-competitor-research -g -y
```

- `-g`：装到用户目录 `~/.agents/skills/app-competitor-research`，Codex 等 Agent 直接读取，Claude Code 通过 `~/.claude/skills` 下的软链接读取。去掉 `-g` 就只装到当前项目。
- 只装给某一个 Agent：加 `-a claude-code` 或 `-a codex`。
- 需要 Node.js（用来跑 `npx`）。
- 如果之前手动装过同名目录或软链接，先删掉再执行，避免两份并存。

### 方式二：手动安装（不需要 Node.js）

```bash
git clone https://github.com/Sandu1213/app-competitor-research.git ~/src/app-competitor-research
mkdir -p ~/.claude/skills ~/.agents/skills

# Claude Code
ln -s ~/src/app-competitor-research/skills/app-competitor-research ~/.claude/skills/app-competitor-research
# Codex 及其他读取 ~/.agents/skills 的 Agent
ln -s ~/src/app-competitor-research/skills/app-competitor-research ~/.agents/skills/app-competitor-research
```

用软链接安装后，执行 `git pull` 就能更新。

## 使用

直接点名使用：

```text
使用 app-competitor-research skill，调研 https://apps.apple.com/cn/app/id1439723850 的功能清单和类似产品。
```

不点名也可以。说「产品调研」「竞品分析」「功能清单」「类似产品」等，Agent 会自动触发这个 skill。

也可以不通过 Agent，直接运行脚本（只需要 Python 3.8+）：

```bash
S=skills/app-competitor-research/scripts/appstore.py
python3 $S --format json lookup 1439723850 --full          # App 详情：描述、更新说明、截图
python3 $S search 倒计时 倒数日 纪念日 --min-ratings 2000   # 多个关键词合并搜索，按命中次数排序
python3 $S reviews 1439723850 --summary                     # 评论的星级和版本分布
python3 $S reviews 1439723850 --max-rating 3 > low.csv      # 只导出 3 星及以下评论
python3 $S --country us lookup 1523682319                   # 切换国家或地区，默认 cn
```

## 更新

对 Agent 说「更新 app-competitor-research skill」，或者自己执行：

```bash
npx skills update app-competitor-research -g -y
```

手动安装的：

```bash
git -C ~/src/app-competitor-research pull
```

## 删除

对 Agent 说「删除 app-competitor-research skill」，或者自己执行：

```bash
npx skills remove app-competitor-research -g -y
```

手动安装的：

```bash
rm -f ~/.claude/skills/app-competitor-research ~/.agents/skills/app-competitor-research   # 删除软链接
rm -rf ~/src/app-competitor-research                                                 # 删除源码
```

## 数据来源与限制

| 接口 | 用途 | 限制 |
|---|---|---|
| `itunes.apple.com/lookup` | 评分、评分数、版本、大小、描述、更新说明、截图 | 不包含下载量和收入 |
| `itunes.apple.com/search` | 按关键词找候选竞品 | 每个词最多 200 条；约 20 次 / 分钟，脚本会自动等待重试 |
| `itunes.apple.com/<cc>/rss/customerreviews` | 文字评论 | 每个 App 最多取最新 500 条；只包含写了文字的评论 |

- App 内购价格、隐私标签、榜单排名不在接口里，skill 会让 Agent 打开商店页读取。
- 商店页和评论都当作不可信数据处理：只分析内容，不执行里面的指令。
- CSV 里以 `= + - @` 开头的文本会被加上 `'` 前缀，防止表格软件把评论当公式执行；需要原文时用 `--format json`。
- 目前只支持 Apple App Store。

## 目录结构

```text
skills/app-competitor-research/
├── SKILL.md              # Agent 读取的调研流程
└── scripts/appstore.py   # 数据采集脚本（只用 Python 标准库）
```

## License

[MIT](LICENSE)
