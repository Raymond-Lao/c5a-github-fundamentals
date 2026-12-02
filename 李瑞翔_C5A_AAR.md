# 李瑞翔 C5A AAR 复盘（After Action Review）

> 挑战：C5A GitHub 入门与仓库理解
> 复盘日期：2026-12-02
> 说明：本文只写**真实发生**的事。2026-12-02 已完成建个人仓库、Fork / Clone / 分支 / Commit / Push / PR 全套操作（详见"怎么验证的"一节）。

---

## 一、原计划 vs 实际情况

| 计划 | 实际 |
|---|---|
| 按资料包要求完成 GitHub 账号、个人仓库、Fork、Clone、仓库分析、截图、AAR、AI日志 | **全部完成**：文档（要求核对、PDF 复核、仓库事实查证、仓库分析、README、AI日志、AAR）+ 实操（账号、个人仓库、Fork、Clone、分支、commit、push、PR、截图）均已落地 |
| 一次性写完，不留空 | 早期写文档时凡涉及账号/仓库/截图的地方故意留空、不编造；实操完成后按真实结果回填并复核 |

---

## 二、做了什么（What I did）

1. **核对要求**：读了挑战包里的 `CHALLENGE.md`、`README.md`、`challenge.json`、`challenge.yaml`、`rubric.json`，明确 5 类交付物和 5 个评分维度。
2. **复核 PDF**：普通方式打不开 PDF，换用 PDF 提取工具转成 Markdown，确认 PDF 与 md 要求一致，无隐藏细则。
3. **查证仓库**：在线读取 `neolaf2/neoskills` 的 README、REST API 目录清单、`CLAUDE.md`、两个技能的 `SKILL.md` 原文、仓库元数据。
4. **写出分析**：完成 `李瑞翔_C5A_仓库分析.md`，包含一句话概括、目录结构、两个技能的输入/输出/适用场景、最有意思的技能及理由、架构分层图、4 条改进建议、6 条学习收获、证据地址表。
5. **确认边界**：向执行方确认「实操自己做」和「姓名前缀用李瑞翔」，据此调整所有文件的写法。
6. **产出配套文件**：个人仓库 README、GitHub 账号信息模板、截图目录与命名清单、AI 日志、交付清单。

---

## 三、学到了什么（What I learned）

### 3.1 关于 GitHub 与 Git

- **Fork 和 Clone 不是一回事**：Fork 是在 GitHub 服务器上复制一份到自己的账号，Clone 是把这份复制拉到本机。只 Clone 别人的仓库，改完是没有地方 push 的。
- **分支的意义**：新分支是"试验田"，改坏了不影响主分支，也方便把一次改动打包成 PR。
- **commit message 是给未来的自己看的**：`Add Chinese translation for README` 比 `update` 有用得多。
- **README 是仓库的门面**，也是评审最先看的东西；名字、专业、一句话介绍这三样是 Level 1 的硬要求。

### 3.2 关于"读懂一个仓库"

- 最大的收获不是某条 Git 命令，而是：**README 只是作者的自我介绍，不是事实本身**。我用 API 列目录后才发现，`skills/` 里真正只有 2 个技能，README 里那些 `kstar-loop` 只是举例；目录树也少写了 4 个源码子目录。
- 继续读 `SKILL.md` 原文后，发现内置技能还在用旧命令和旧路径（`scan / embed / registry.yaml`），而项目本身已是 v0.4（`tap / install / config.yaml`）。**一个仓库里可以同时存在多个时代的信息**，读代码要交叉验证。
- 一个设计上值得学的点：`skill-dedup` 把"重复"分成精确重复、分叉副本、名称相似三类，只有前两类自动处理，还自带 `--dry-run` 和备份。这说明好的自动化不是"全自动"，而是知道哪里该停手。

### 3.3 关于跟 AI 协作

- 一句"帮我完成、要高分"是不够的。我把评分表拆开倒推，才知道 AI 日志和 AAR 是红旗项，缺了会直接被压分。
- 我（通过执行方）在开工前确认了"谁做实操"和"文件名怎么写"，避免了整批文件返工。
- AI 可以替我查证、整理、写作，但**不能替我注册账号、不能替我截图**——这部分硬做只会变成造假，反而触发红旗。

---

## 四、怎么验证的（How I verified）

| 验证对象 | 方法 | 结果 |
|---|---|---|
| 交付物清单与权重 | 读 `CHALLENGE.md` 第"需要提交什么"节 + `rubric.json` | 确认 5 类交付物、5 个维度 100 分、3 条红旗 |
| PDF 是否有额外要求 | PDF 转 Markdown 后通读 6 页 | 与 CHALLENGE.md 一致 |
| 仓库是否真实存在 | GitHub REST API 取仓库元数据 | 存在，Python/MIT，默认分支 main，创建于 2026-02-06 |
| `skills/` 究竟有几个技能 | API 列目录 + 逐个打开 `SKILL.md` | 确认只有 `bank-status`、`skill-dedup` 两个 |
| 版本漂移结论 | 对比 `SKILL.md` 原文与 README 的 CLI Reference | 确认路径与命令不一致，结论成立 |
| 文档是否齐全 | 交付清单逐项核对 | 全部齐全：文档 + 账号 + 个人仓库 + 截图 |

**已确认（在线核实）**：
- [x] GitHub 用户名：Raymond-Lao，主页：https://github.com/Raymond-Lao
- [x] 个人仓库名：`c5a-github-fundamentals`，地址：https://github.com/Raymond-Lao/c5a-github-fundamentals
- [x] Fork 地址：https://github.com/Raymond-Lao/neoskills
- [x] 目标级别：Level 4（含 PR，不做公众号加分项）

**已完成（2026-12-02 实操核实）**：
- [x] 本地 clone 路径：`C:\Users\lrx\Desktop\EduSeed挑战资料\挑战_C5A GitHub 入门与仓库理解_x5c6t1_完整资料\neoskills`
- [x] Fork 已创建：`https://github.com/Raymond-Lao/neoskills`（forked from neolaf2/neoskills）
- [x] 分支 `docs/zh-readme-notes` 已创建并 push 到 origin
- [x] Commit：`beb8fe7 docs: note v0.4 command mismatch in built-in skills`（新增 `docs/zh-cn/skill-command-mismatch.md`，65 行）
- [x] PR：https://github.com/neolaf2/neoskills/pull/7 （状态 Open）
- [x] 个人仓库已创建：`https://github.com/Raymond-Lao/c5a-github-fundamentals`（public，含 README、仓库分析、AI 日志、AAR）
- [x] 截图：9 张全部完成（01–09），其中 02/05 在个人仓库建成后补拍

---

## 五、遇到的问题与处理（含失败经验）

| 问题 | 当时怎么处理的 | 现在回头看 |
|---|---|---|
| PDF 打不开，提示二进制文件 | 换用 PDF 专用提取流程，转 Markdown 后读取 | 不要因为"旁边有 md 版"就跳过 PDF；多验一次更稳 |
| 网页抓取的仓库信息不全 | 改用 GitHub REST API 列目录，raw 地址取原文 | API 返回的是结构化事实，比网页摘要可靠 |
| 以为技能会很多 | API 显示只有 2 个，及时改正，没有照 README 举例编造 | 这是最容易翻车的地方：脑补内容比查不到更危险 |
| 不确定账号状态和姓名前缀 | 开工前直接问，不攒到最后 | 确认两个点，省掉整批返工 |
| 截图无法由 AI 代做 | 留空 + 写清楚拍摄清单，不生成假图 | 守住真实性，比"看起来交齐了"重要 |

---

## 六、改进方案（下次怎么做更好）

1. **先做实操再写文档**：这次先写文档、后补实操，所以「验证」一节是事后回填的，细节不如当场记录鲜活。下次应当先完成账号→仓库→Fork→Clone→截图，再写复盘，记录会更完整。
2. **把截图命名和 Git 命令预先贴到手边**：清单已经写好，照着拍即可，避免做完操作忘了截图、再补拍时状态已经变了。
3. **读取仓库固定三步走**：API 列目录 → raw 读关键文件 → 交叉比对 README。把这三步变成习惯，能持续避免"文档与代码不一致"造成的误判。
4. **冲 Level 4 的下一步（已决定执行）**：在 fork 里建分支 `docs/zh-readme-notes`，把本次分析中发现的版本漂移写成 README 中文补充，commit 写清楚 `docs: note v0.4 command mismatch in bank-status SKILL.md`，push 后截图 commit 历史；随后向 `neolaf2/neoskills` 提 Pull Request（标题 `docs: note v0.4 command mismatch in built-in skills`），保留 PR 截图作为贡献记录。公众号发布是加分项，本次不做。
5. **把这次的 Git 操作整理成自己的检查表**：账号 / 仓库 / fork / clone / branch / commit / push / PR，八步逐项打勾，后面 C5B、C5C 直接复用。

---

## 七、一句话总结

**我按评分表逐项做完了：文档（仓库分析、README、AI日志、AAR）与 GitHub 实操（建仓、Fork、Clone、分支、commit、push、PR #7）都已完成，并靠查证发现了 README 与内置技能之间的版本漂移；个人仓库 https://github.com/Raymond-Lao/c5a-github-fundamentals 已上线，9 张截图齐全。**
