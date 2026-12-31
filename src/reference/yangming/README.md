# 王阳明心学系列：索引与研究参考

本目录是《王阳明心学深度研读》系列的**索引、蓝图、研究档案与参考资料区**，不是 Astro Content Collection，不会生成站点页面，也不替代 `src/content/posts/` 中的正文权威稿。

## 目录结构

- `series-blueprint.md`：系列总目、进度、全局引文/案例台账、风格基线与工作日志。
- `research/`：每篇写前研究档案，记录检索词、来源 URL、原典核读、版本争议、交叉验证与遗留待核项。
  - `01-儒家.sources.md`
  - `02-道家.sources.md`

## 正文位置

| 篇号 | 正文权威稿 | 状态 | 研究档案 |
|---|---|---|---|
| 01 | `src/content/posts/2026-12-31-儒家：当礼崩乐坏，人靠什么重新成为人.md` | `draft: false`（本地预览可见） | `research/01-儒家.sources.md` |
| 02 | `src/content/posts/2026-12-31-道家与道教：当仁义成了止痛片，为什么有人转身走向自然.md` | `draft: false`（本地预览可见） | `research/02-道家.sources.md` |

## 使用规则

1. 正文只维护 `src/content/posts/` 下的唯一权威版本；本目录不放正文工作稿，避免双稿漂移。
2. 新篇动笔前先读 `series-blueprint.md`，再按篇号建立 `research/NN-*.sources.md`。
3. 文章间的引用关系通过 posts 正文里的「上篇 / 下篇 / 正文承接段 / 系列导航 / 相关阅读」维护；当前 01↔02 已建立双向引用。文章默认 `draft: false` 以便本地预览；若临时设为 `draft: true`，详情页不会生成，恢复 `false` 后需用 `pnpm build` 核对 `dist/posts/` 实际 slug。
4. 不擅自执行 git commit/push；是否部署/上线以用户明确指令和远端流程为准。
