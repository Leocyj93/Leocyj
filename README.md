# 芒果和奶盖 · 视频制作技能（整理版 2026-12-15）

做视频只要两个技能：

| 步骤 | 技能 | 作用 |
|---|---|---|
| 1 剧本 | `pet-vlog-plot-ideas` | 一次给 3 个剧情创意 |
| 2 视频提示词 | `pet-vlog-video-prompt` | 把选定的剧情写成 LibTV 能粘贴的提示词（Seedance 2.5 默认，MAGI-2 也支持） |

## 从 4 个合并成 2 个

- `mango-naigai-magi2-prompt`：旧版，已自己标了停用，规则早已并入 video-prompt → **删除**。
- `ksr-seedance-prompt`：并入 video-prompt，变成 `references/ksr-structure.md`（Seedance 架构）+ 实例、实测记录、两份教程笔记；和 video-prompt 重复的通用表演规则（嘴要空着、打断抢话、预备动作、难动作、改稿）已去掉，只留一份在 SKILL.md → **删除**。
- `pet-vlog-plot-ideas`：只改了引用，原来指向已停用的 `mango-naigai-magi2-prompt` 和不存在的 `seedance-25-prompt`，现在指向 `pet-vlog-video-prompt`。
- `pet-vlog-video-prompt`：描述里不再提不存在的 `seedance-25-prompt`；新增“用哪种结构”：Seedance 用 Ksr 架构，MAGI-2 或你自己的格式用原来的【全局】+ 时间轴。

## 你要在 Claude 里做的（我这边改不了你账号里的上传）

1. 删除（或停用）`mango-naigai-magi2-prompt`、`ksr-seedance-prompt`。
2. 把本目录的 `pet-vlog-plot-ideas/`、`pet-vlog-video-prompt/` 重新上传，替换旧版。
