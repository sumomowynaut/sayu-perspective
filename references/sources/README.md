# 语料来源说明（sources）

本目录保存蒸馏早柚所用的**原始中文语料**，供审计与复核。所有游戏文本版权归 **HoYoverse / 米哈游** 所有；本仓库仅作非商业的角色研究，不主张这些文本的版权。

## 文件清单

| 文件 | 内容 | 主要来源 |
|---|---|---|
| `voice-lines-cn.md` | 78 条官方中文语音台词（不含日/英/韩） | biligame wiki「早柚语音」页 |
| `event-lines-cn.md` | 206 条活动/任务剧情中早柚的发言 | biligame wiki 各任务页 |
| `character-profile-cn.md` | 基本资料、官方介绍、角色故事 1–5、冒险笔记、神之眼、天赋/命座 | biligame wiki「早柚」页 |
| `hangout-cn.md` | 邀约「呜呼流·生长之术」：6 结局与分支关键对话 | biligame wiki「邀约事件·早柚」「呜呼流·生长之术」；米游社·观测枢 content/3192（经 genshin-lore-db 导出） |
| `teapot-and-npc-cn.md` | 壶中洞天对话；巫女姐姐（鹿野奈奈）视角 | biligame wiki「早柚/家园」「鹿野奈奈」页 |
| `appearances-cn.md` | 剧情/活动出场表 | biligame wiki「早柚」页「剧情相关 / 活动相关」 |

## 抓取方式

- 通过 biligame wiki 的 MediaWiki API 获取原始 wikitext：
  `https://wiki.biligame.com/ys/api.php?action=parse&page=<页面名>&prop=wikitext&format=json&formatversion=2`
- 语音表按 `{{角色/语音1}}` 模板解析，只保留中文 `语音内容`。
- 剧情台词按 `早柚：` 发言行抽取；保留原始标点与口癖，不润色。
- 邀约的完整逐字脚本没有公开的单一来源；本目录保留的是分支关键句与结局文案，均可在上述页面核对。

## 使用纪律

1. **原话与推演分开**：`voice.md` 只放原文；`casebook.md` 把"她做了什么"与"能推出什么"分开写。
2. **不要把旁白当口吻**：角色故事、神之眼故事是第三人称叙述，不是早柚说话的风格。
3. **中文版没有「拙」**：语料中「拙」出现 0 次；日文版用「拙者」，中文版用「我」。这是本仓库 v2 修正的核心问题之一。
4. **版本会更新**：语料截至 2026-12；后续版本若新增早柚剧情/语音，需要补录。

## 版权与许可

- 游戏文本：© HoYoverse。此处引用用于评论、研究与角色分析。
- wiki 文本：biligame wiki 内容按其站点许可使用；本仓库不重新授权这些文本。
- 本仓库自己的分析、代码与文档：MIT（见根目录 `LICENSE`）。