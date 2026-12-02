# sylva-papers

从 `TOE-SYLVA` 拆出的 **论文 / 投稿 / 审计 corpus**：`papers/`(201 子目录)、`sylva_papers/`、`academic/`。
含 qec_ftqc、SYK-cMERA、AdS-CFT、Amplituhedron 等系列，以及 AI 幻觉审计、盲登记、CrossRef 完整性审计。

## 为什么单独成仓
`DEVELOPMENT_DIRECTIONS.md` §1.4.2 指出"papers 与 Lean 两张皮"：论文侧与形式化侧无机器可追对应。
拆出后论文侧独立版本化，配 **papers↔Lean 血缘 JSON**（§5.3），孤儿率成为方向二知识超图输入。

## 状态
仓库已建，内容待 `git filter-repo` 抽取（`--subdirectory-filter papers` 等），属较大操作，待授权。
