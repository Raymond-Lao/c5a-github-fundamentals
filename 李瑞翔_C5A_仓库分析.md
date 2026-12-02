# 李瑞翔 C5A 仓库分析：neolaf2/neoskills

> 挑战：C5A GitHub 入门与仓库理解（ch-20260717031511-x5c6t1）
> 分析对象：https://github.com/neolaf2/neoskills
> 分析日期：2026-12-02
> 分析方式：在线读取 GitHub 网页、GitHub REST API 目录清单、仓库内 `README.md`、`CLAUDE.md`、两个内置技能的 `SKILL.md` 原文；未凭印象推测技能内容。

---

## 0. 先看结论：一句话概括

**neoskills 是一个给 AI 编程 Agent 用的「Homebrew 式技能管理器」：把分散在各处的技能目录集中成可移植的技能库，用软链接按需部署到 Claude Code / OpenCode / OpenClaw，并用一份放在技能旁边的 `ontology.yaml` 把技能之间的关系画成图。**

如果把 GitHub 比作图书馆，这个仓库不是"一本本书"（技能本身），而是"一套图书馆管理系统"：规定书怎么编号、怎么上架、怎么借给不同的读者。

---

## 1. 仓库基本信息（在线核实）

| 项目 | 实际值 | 来源 |
|---|---|---|
| 仓库全名 | `neolaf2/neoskills` | GitHub API |
| 一句话描述 | Cross-Agent Skill Bank, Transfer System, and Embedded Skill Substrate | GitHub API |
| 主要语言 | Python | GitHub API |
| 许可证 | MIT | `LICENSE` / GitHub API |
| 默认分支 | `main` | GitHub API |
| Star / Fork / 未关闭 Issue | 3 / 24 / 4（抓取时） | GitHub API |
| 创建时间 | 2026-02-06 | GitHub API |
| 最后一次 push | 2026-03-31 | GitHub API |
| 当前版本 | **0.4.2**（`pyproject.toml`、`src/neoskills/__init__.py` 均已更新；但 `CLAUDE.md` 里仍写 0.4.1——仓库自身也存在版本号不同步，见第 6 节建议 2） | 实际文件核对 |
| Python 要求 | 3.13+ | `README.md`、`CLAUDE.md` |
| 测试规模 | 172 个测试（12 个单元测试模块 + 集成测试） | `README.md`、`CLAUDE.md` |

> 注：Star 数很小但 Fork 数有 24，这在这个项目里更像是"课程/圈子内被大量练习 fork"的仓库，而不是大众明星项目；判断一个仓库的价值不能只看 Star。

---

## 2. 目录结构（GitHub API 实际返回，非想象）

### 2.1 根目录

```
neoskills/
├── .claude-plugin/        # Claude 插件清单（MCP 插件形态的入口配置）
├── .github/               # GitHub Actions 等工作流配置
├── .gitignore
├── .python-version        # 锁定 Python 版本
├── CLAUDE.md              # 给 AI 协作者看的"开发说明书"（架构、约定、已知问题）
├── Dockerfile
├── LICENSE                # MIT
├── README.md              # 项目主文档（13 KB），安装/快速上手/命令参考/架构
├── TASKS.md               # 任务清单
├── agents/                # Agent 相关定义
├── commands/              # 命令定义
├── docs/
│   ├── ontology-design.md # 本体层完整设计文档（31 KB）
│   └── plans/             # 设计计划
├── main.py                # 87 字节的极简入口
├── neoskills_v0_1.md      # 四个历史版本的设计稿
├── neoskills_v0_2.md      # （v0.1 / v0.2 / v0.21 / v0.3）
├── neoskills_v0_21.md
├── neoskills_v0_3.md
├── pyproject.toml         # 构建与版本（0.4.1，hatchling 后端）
├── skills/                # ★ 仓库内置的示例技能（只有 2 个，见第 3 节）
│   ├── bank-status/
│   └── skill-dedup/
├── src/neoskills/         # ★ 真正的 Python 源码
├── tests/                 # unit/ + integration/
└── uv.lock                # 依赖锁文件（172 KB，说明依赖被严格锁定）
```

### 2.2 源码 `src/neoskills/`（实际 API 返回，比 README 写的多）

```
src/neoskills/
├── __init__.py            # 版本号
├── cli/                   # Click 命令：main.py 入口 + 各子命令
├── core/                  # Cellar、config、checksum、frontmatter、linker
├── ontology/              # v0.4 的属性图层：models/graph/loader/writer/
│                          # engine/taxonomy/lifecycle/versioning/
│                          # composition/export/scaffold + templates/
├── runtime/               # Agent 运行时集成（claude/plugin.py，MCP 插件，12+ 工具）
├── plugin/                # 插件支持
├── adapters/              # 适配器
├── translators/           # 转换层
└── meta/                  # 元数据
```

**我注意到的一点**：`README.md` 的 "Project structure" 只列了 `cli / core / ontology / runtime` 四块，而实际目录还有 `plugin / adapters / translators / meta`。说明 README 的目录树是手写且滞后的——这不影响运行，但说明"读仓库要以实际文件为准，不能只读 README"。这个发现也成了我后面第 5 节改进建议的依据。

---

## 3. 技能清单（`skills/` 下实际只有 2 个）

> 重要澄清：README 快速上手里出现的 `kstar-loop`、`kstar-planner`、`source-text-to-markdown` 等是**文档举例**里的技能，并不在本仓库的 `skills/` 目录里。真正随仓库提供的技能只有下面两个。我逐一打开 `SKILL.md` 原文核对过。

### 技能一：`bank-status`（技能库体检表）

| 维度 | 内容 |
|---|---|
| 触发条件 | 用户问"技能库有多少技能 / 有哪些可用 / 状态怎么样" |
| 输入 | 读取 `~/.neoskills/registry.yaml`（技能目录）、`state.yaml`（当前嵌入状态）、`LTM/mappings/targets/`（目标定义） |
| 处理 | 统计技能总数、标签、最近更新时间；检查已嵌入（软链接）技能；读取已配置目标 |
| 输出 | 一份摘要：Bank（总数+更新时间）、Targets（各目标技能数）、Embedded（已软链接的技能）、Recent（最近 5 个导入及来源） |
| 附加快捷建议 | `neoskills scan`、`neoskills import from-target --all`、`neoskills embed --target` |
| 文件形态 | 仅一个 `SKILL.md`（1021 字节），无 `ontology.yaml`、无脚本 |
| 适用场景 | 导入或整理技能后，快速盘点"我到底装了什么" |

### 技能二：`skill-dedup`（技能去重工具）

| 维度 | 内容 |
|---|---|
| 触发条件 | 用户提到重复技能、想清理冗余、审计技能清单，或从别处导入技能前 |
| 输入 | 技能库 `~/.neoskills/LTM/bank/skills/`、`~/.claude/skills/`、`~/.config/opencode/skills/`、`~/.claude/plugins/*/skills/`；可选 `--repos` 指定 GitHub 仓库；阈值 `--threshold` 默认 0.80 |
| 处理 | 把"重复"分三类：① 精确重复（SHA256 完全一致）② 分叉副本（同 ID 内容不同，挑文件更全的那份）③ 名称相似组（不同 ID 但名字/描述接近，需人工判断） |
| 输出 | 默认人可读报告；`--json` 输出机器可读结果；`--resolve exact/diverged/all` 自动处理，处理前可用 `--dry-run` 预览，备份为 `..dedup-backup` |
| 附带文件 | `scripts/dedup_scan.py`（28,647 字节真正的可执行脚本）+ `SKILL.md`（3,313 字节） |
| 适用场景 | 多 Agent、多来源混用一段时间后，找出"同一个技能装了三份"的问题，且不想误删 |

### 两个技能放在一起看

| 对比 | bank-status | skill-dedup |
|---|---|---|
| 性质 | 只读盘点（观察） | 诊断 + 可选修复（行动） |
| 是否带脚本 | 否 | 是 |
| 风险 | 无 | 有，但提供 `--dry-run` 和备份兜底 |
| 元数据级别 | L0（只有 SKILL.md） | L0（只有 SKILL.md + scripts） |
| 共同点 | 都以 `SKILL.md` 的 frontmatter 写 name/description 作为"触发契约" | 同左 |

---

## 4. 架构分析：模块之间怎么协作

我把仓库理解成四层：

```
┌─────────────────────────────────────────────────────────┐
│ ① 入口层   CLI（cli/main.py，Click 懒加载注册）            │
│            neoskills init / tap / install / ontology ... │
│            也可被 Agent 调用，或以 MCP 插件形式嵌入         │
└───────────────────────┬─────────────────────────────────┘
                        │ 调用
┌───────────────────────▼─────────────────────────────────┐
│ ② 存储层   core/cellar.py 管理 ~/.neoskills/             │
│            config.yaml + taps/（git 克隆来的技能库）       │
│            + cache/；checksum 负责一致性                   │
└──────────────┬────────────────────────┬──────────────────┘
               │                        │
┌──────────────▼───────────┐  ┌──────────▼──────────────────┐
│ ③ 知识层  ontology/       │  │ ④ 部署层  core/linker.py     │
│  ontology.yaml 旁车文件   │  │  每个技能一个软链接          │
│  → 运行时构建 SkillGraph  │  │  ~/.claude/skills/xxx →     │
│  节点+类型化边，无需数据库 │  │  ~/.neoskills/taps/.../xxx  │
│  支持依赖/组合/生命周期    │  │  零拷贝、可瞬间撤销          │
└──────────────────────────┘  └─────────────────────────────┘
```

**一条完整的数据流**（以 `neoskills install kstar-loop` 为例）：
`init` 建好 `~/.neoskills/` → `tap <git URL>` 把别人的技能仓库克隆成 tap → `list/search` 跨 tap 检索 → `install` 找到技能、复制进 tap 并在 Agent 的技能目录建软链接 → Agent 直接按 `SKILL.md` 的 description 决定何时触发 → `ontology` 系列命令从各个 `ontology.yaml` 现场拼出技能关系图，可查依赖、查冲突、导出 Mermaid/JSON。

**三个关键设计决策**（来自 `CLAUDE.md`）：
1. `ontology.yaml` 是旁车文件，不放进 `SKILL.md` 里——保持技能说明干净，也避免元数据变动影响技能内容校验（checksum）。
2. `metadata.yaml` 已被 `ontology.yaml` 取代，后者字段完全覆盖前者。
3. 元数据采用**渐进式丰富**：L0 只有 `SKILL.md` 也能用 → L1 加类型/域/标签 → L2 加关系边 → L3 加生命周期/版本/能力清单。不要求一开始就填全。

---

## 5. 我觉得最有意思的技能，以及为什么

**最有意思的是 `skill-dedup`。**

理由有三层：

1. **它把"重复"这个模糊问题拆成了三种可操作类型**——SHA256 完全一致的精确重复、同 ID 不同内容分叉、名字相似但未必相关。很多工具只会做字符串比对，这个分类直接决定了后续能不能安全地自动处理。
2. **它知道什么时候该停下来让人判断**：只有前两类自动处理，第三类明确写"需要人工审查"。这是很成熟的工程判断——自动化不是越多越好，而是把确定性高的做完、把不确定的交给人。
3. **它有刹车和回滚**：`--dry-run` 先预览、`..dedup-backup` 留备份。对我这种正在学 QA 的人来说，这比"跑得快"更值得学：任何会改文件的操作，都要先能预览、后能撤销。

迁移到我自己身上：以后做测试用例或作业文件去重，也可以照这个思路——先按内容哈希找完全一样的，再按名字找可能重复的，最后人工确认，而不是上来就批量删。

---

## 6. 改进建议（4 条，均可落地）

### 建议 1：修复内置技能与 v0.4 命令体系之间的版本漂移（优先级最高）

**证据**：`skills/bank-status/SKILL.md` 让 Agent 去读 `~/.neoskills/registry.yaml`、`state.yaml`、`LTM/mappings/targets/`，并建议 `neoskills scan`、`import from-target`、`embed`；但 v0.4 的 `README.md` 实际结构是 `config.yaml` + `taps/`，CLI Reference 里已经没有 `scan / import / embed`，取而代之的是 `tap / install / link`。`skill-dedup` 里也写着 `~/.neoskills/LTM/bank/skills/` 这个旧路径。

**后果**：Agent 按技能说明执行时，会去找不存在的文件、敲不存在的命令，然后失败——这正是最难排查的一类 bug：代码没错，是说明书过期了。

**建议做法**：把两个技能的 `SKILL.md` 更新到 v0.4 路径和命令；再加一条 CI 检查，扫描 `SKILL.md` 里出现的 `neoskills xxx` 是否都在 `cli/main.py` 注册过，防止再次漂移。

### 建议 2：让 README 的目录树自动生成，而不是手写

**证据**：README 的 Project structure 只列 4 个源码子目录，实际有 8 个；README 说 `ontology_cmd.py` 有 17 个子命令，但正文 CLI Reference 的 Ontology 一节列了近 20 条。

**更直接的证据**：`CLAUDE.md` 里明确写着 "Version is stored in **two places** that must stay in sync: `pyproject.toml` 和 `src/neoskills/__init__.py`"，但 2026-12-02 实际核对时发现这两个文件都是 `0.4.2`，而 `CLAUDE.md` 开头的 "Current version: 0.4.1" 和 README 没同步——最近一次提交 `7c4dada chore: bump to 0.4.2 — fix version string in installed package` 只改了代码里的版本串，忘了改文档。

**建议做法**：在 CI 里用脚本从实际目录生成目录树注入 README（例如生成 `docs/generated-structure.md` 再让 README 引用），并把命令表也从 CLI 注册信息导出。版本检查也纳入 CI：比对 `pyproject.toml` 与 `CLAUDE.md` / README 中出现的版本号。文档与代码同源，才不会每次版本升级都漏改。

### 建议 3：给本体图加缓存/增量加载，并说明规模边界

**证据**：`CLAUDE.md` 明确写 "The in-memory `SkillGraph` rebuilds from filesystem on `ontology load`"，且有倒排索引实现 O(1) 查询。

**问题**：全量重建在小库上没问题，但技能数量上千后，每次 `ontology load` 都要走一遍文件系统。建议基于文件 mtime 或内容哈希做增量更新，并在 `docs/ontology-design.md` 里写清"当前实现适合的技能规模量级"，让读者心里有数。

### 建议 4：自带技能应该 dogfooding，做出 L1/L2 示范

**证据**：`skills/` 下两个技能都只有 `SKILL.md`（`bank-status` 连脚本都没有），没有 `ontology.yaml`，按项目自己的分级标准都属于 L0；但 README 通篇在推荐 L1–L3 的渐进丰富。

**建议做法**：给这两个自带技能补上 `ontology.yaml`（type/domain/tags，再加一条 `skill-dedup requires bank-status` 之类的边），让"用本项目管理本项目"成为最直观的教程。这比多写十页文档更有说服力。

---

## 7. 学习收获：关于 Agent 技能设计，我学到什么

1. **技能首先是一份"触发契约"**：`SKILL.md` 的 frontmatter 里 `description` 写清楚什么时候该用，比正文写多少细节都重要。Agent 是先读描述决定用不用，再读正文的。
2. **目录约定比复杂框架更重要**：一个目录 = 一个技能，`SKILL.md` 是必需项，其余（scripts / references / assets / ontology.yaml）都是可选。约定简单，才能跨 Agent 移植。
3. **软链接是"部署"的优雅解法**：一份真实文件 + 多个 Agent 目录里的链接 = 单一事实来源、零拷贝、改一处全体生效、`unlink` 立刻撤销。
4. **渐进式元数据降低了启动门槛**：L0 也能跑，再按需要升到 L1/L2/L3。这比"必须先填完 20 个字段才能用"实用得多。
5. **可执行逻辑要和说明文档分开**：`skill-dedup` 把 28 KB 的扫描逻辑放进 `scripts/dedup_scan.py`，`SKILL.md` 只写调用方式和判据。说明归说明，代码归代码。
6. **读仓库不能只信 README**：这次我靠 API 列目录、打开 `SKILL.md` 原文，才发现"文档里的技能"和"仓库里的技能"不是一回事，也才发现版本漂移。这比学会任何一条 Git 命令都更接近"工程素养"。

---

## 8. 证据与复核方式（评审可自行验证）

| 结论 | 复核地址 |
|---|---|
| 根目录与 `skills/` 清单 | `https://api.github.com/repos/neolaf2/neoskills/contents` 与 `/contents/skills` |
| 项目定位、安装、CLI、架构图 | `https://github.com/neolaf2/neoskills` 的 `README.md` |
| 版本 0.4.1、已知问题、设计决策 | `https://raw.githubusercontent.com/neolaf2/neoskills/main/CLAUDE.md` |
| bank-status 的技能定义 | `https://raw.githubusercontent.com/neolaf2/neoskills/main/skills/bank-status/SKILL.md` |
| skill-dedup 的技能定义 | `https://raw.githubusercontent.com/neolaf2/neoskills/main/skills/skill-dedup/SKILL.md` |
| 去重脚本大小与存在性 | `https://api.github.com/repos/neolaf2/neoskills/contents/skills/skill-dedup/scripts` |
| 仓库元数据（Star/Fork/分支/时间） | `https://api.github.com/repos/neolaf2/neoskills` |

> 本分析文档已按任务要求放在个人仓库中（上传时把本文件复制到 `李瑞翔-elite20` 仓库根目录即可）。
