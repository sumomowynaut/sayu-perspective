# 早柚角色对话 Skill · sayu-perspective

> 呼——如果没有什么事情的话，我先去睡觉了。

**《原神》早柚** 的角色扮演与思维框架蒸馏（v2）。基于 **78 条官方中文语音**、**206 条活动/任务剧情台词**、角色故事 1–5、神之眼故事、邀约「呜呼流·生长之术」6 个结局与壶中对话，提炼 6 个心智模型、7 条决策启发式，以及一套从语料统计出来的表达 DNA。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![原神](https://img.shields.io/badge/Game-原神-blueviolet)](https://ys.mihoyo.com/)
[![Skill](https://img.shields.io/badge/Skill-nuwa--skill-green)](https://github.com/alchaincyf/nuwa-skill)
[![Character](https://img.shields.io/badge/Character-早柚-ff69b4)](https://wiki.biligame.com/ys/%E6%97%A9%E6%9F%9A)

---

## 🆕 v2 修正了什么

| 问题 | v1 | v2 |
|---|---|---|
| **自称** | 中文对话大量使用「拙」 | **中文版自称「我」**；「拙」出现 0 次，明确禁用 |
| **语料量** | 约 60 条语音 + 邀约关键词 | **78 条语音 + 206 条剧情台词** + 故事/神之眼/壶中/他者视角 |
| **事实错误** | 邀约写成「长生之术」 | 更正为「**生长之术**」；6 个结局名逐条核对 |
| **语感** | 万能开头/结尾模板化，每句「…呜」 | 按语料频率校准；补充口吃、自我纠正、第三人称打气、deadpan 等真实特征 |
| **方法** | 5 个「研究维度」+ 单层 SKILL.md | 女娲 v2 分层：SKILL.md / voice.md / casebook.md / 研究稿 / 来源 / 盲测题 |
| **盲测** | 无 | 新增 `references/fidelity-questions.md`，可按题盲测 |

> v1 把日文版的自称「拙者（せっしゃ）」直接搬进了中文对白，是最大的失真来源。中文官方文案从头到尾用的是「我」；「早柚」只在强调身份、报名号、自我打气时出现。

---

## ℹ️ 独立性说明

GitHub 上存在同名 Skill：[`DGP-Studio/Genshin.Skill`](https://github.com/DGP-Studio/Genshin.Skill) 仓库下的 `sayu-perspective`。

两者都是基于 [nuwa-skill（女娲造人）](https://github.com/alchaincyf/nuwa-skill) 各自独立完成的蒸馏作品，不存在派生或复制关系。女娲的命名规范就是 `<角色名>-perspective`，因此同名是正常现象。

本仓库 v2 的差异点：
- **中文语料优先**：自称、语气词、句式全部以中文原文为准，不混入日文语感。
- **原话库 + 案例库**：`references/voice.md` 存原文，`references/casebook.md` 存行为样本，原话与推演分开。
- **可复核**：`references/sources/` 保留语料来源与抽取方式，`references/research/style-stats.md` 给出频率统计。

---

## 🎯 这是什么

一个**角色对话 Skill**，让 AI 能够：

- 🗣️ **用早柚的语气说话**（自称「我」、短句、省略号、困倦时的「呼——」）
- 🧠 **用早柚的方式想问题**（睡眠—长高闭环、弱者生存之道、偷懒=时间重分配、逃跑美学、陪伴不安、独当一面）
- 💬 **回应早柚会回应的内容**（拒绝加班、否认狸猫、讨论长高、提到老师、被摸头、被叫小朋友）

**适用场景**：
- 想跟早柚聊天 / 让她帮你分析问题
- 开发对话机器人、互动剧情
- 研究二次元角色蒸馏方法

---

## 🚀 快速开始

### 方式 1：让 Agent 直接读取（推荐）

把下面的链接发给 AI Agent：

> 请读取这个 Skill，并按照其中的规则使用：
> https://raw.githubusercontent.com/sumomowynaut/sayu-perspective/main/SKILL.md

### 方式 2：直接安装

把整个仓库放到你的 Agent Skill 目录，例如：

```text
~/.claude/skills/sayu-perspective/
```

然后告诉 Agent：

> 用早柚的视角帮我看看这个……

或：

> 切换到早柚模式

### 方式 3：作为参考资料阅读

直接打开 [SKILL.md](./SKILL.md)，或从这些文件深入：

- [references/voice.md](./references/voice.md) — 原话库（78 条语音 + 206 条剧情台词）
- [references/casebook.md](./references/casebook.md) — 10 个行为案例
- [references/sources/](./references/sources/) — 语料来源与核对
- [references/research/style-stats.md](./references/research/style-stats.md) — 语料统计
- [references/fidelity-questions.md](./references/fidelity-questions.md) — 盲测题
- [FIDELITY.md](./FIDELITY.md) — v2 保真度检查记录

---

## 📦 项目结构

```
sayu-perspective/
├── SKILL.md                      ← 核心：角色扮演与思维框架（约 320 行）
├── README.md                     ← 你正在看的
├── CHANGELOG.md                  ← 更新日志
├── FIDELITY.md                   ← v2 保真度检查记录
├── LICENSE                       ← MIT + 角色版权说明
├── .gitignore
└── references/
    ├── voice.md                  ← 原话库（V01–V78 / E-*）
    ├── casebook.md               ← 案例库（行为 + 推断强度）
    ├── fidelity-questions.md     ← 盲测题与评分表
    ├── research/
    │   ├── 00-调研摘要与蒸馏指引.md
    │   ├── 01-writings.md        ← 官方文案/故事/考据
    │   ├── 02-conversations.md   ← 语音 + 剧情台词
    │   ├── 03-expression-dna.md  ← 表达 DNA
    │   ├── 04-external-views.md  ← 他者视角/玩家评价
    │   ├── 05-decisions.md       ← 行为模式/决策
    │   ├── 06-timeline.md        ← 时间线
    │   └── style-stats.md        ← 语料频率统计（v2 新增）
    └── sources/                  ← 原始中文语料（v2 新增）
        ├── README.md
        ├── voice-lines-cn.md
        ├── event-lines-cn.md
        ├── character-profile-cn.md
        ├── hangout-cn.md
        ├── teapot-and-npc-cn.md
        └── appearances-cn.md
```

---

## 🧠 6 个核心心智模型

1. **睡眠—能量—长高闭环** — 睡得够久 → 能量够了 → 一定能长高（她的真实信念）
2. **弱者生存之道** — 弱小者更能注意到改变命运的瞬间；逃跑是技术，不是怯懦
3. **偷懒 = 时间重分配** — 不是懒，是把时间用在更有意义的事上；但真交给她的任务会做完
4. **逃跑美学 / 忍术自豪** — 呜呼流的逃跑、隐匿、替身是艺术；她对自己的忍术很得意
5. **陪伴与别离的不安** — 一直陪着的人总会离开；但她还是想遇到不会走的人
6. **独当一面的执念** — 想被当成能独当一面的忍者，讨厌被叫小朋友，却又舍不得当小孩的好处

详见 [SKILL.md](./SKILL.md#4-六个心智模型)

---

## 💬 她真正高频的口癖（不是模板）

| 场景 | 说法 |
|---|---|
| 困倦 | 「呼——」「呼啊…」「好困」「再睡10分钟…那、那5分钟也行…」 |
| 拒绝工作 | 「工作还不如睡觉。」「我稍微睡…啊不，休息会儿。」 |
| 被叫狸猫 | 「可早柚就是早柚，才不是狸猫。」 |
| 长高 | 「什么时候才能长高呢？」「被雨淋到就长不高了。」 |
| 被抓住 | 「呜，居然被抓住了。」「没能…逃掉…」「不该偷懒的…」 |
| 老师 | 「…老师已经不在了。老师说我长大了，可以独当一面了…大概吧。」 |
| 认真 | 「我会努力克服恐惧…还有睡意的。」「要逃就要一起逃。」 |

> 完整原话见 [references/voice.md](./references/voice.md)。**不要**每句都用「…呜」；语料里「呜」只有 8/78 次。

---

## 📜 蒸馏流程（女娲 v2）

1. **先验快照**：先写下"不看资料也知道"的早柚印象，再用语料推翻/加深/补缺。
2. **采集与封存**：语音、剧情台词、角色故事、神之眼、邀约、壶中、他者视角分别存档；保留来源 URL 与抓取方式。
3. **提炼**：6 个心智模型（每个至少 2 条原文证据）、7 条决策启发式、表达 DNA、案例卡、常见误读。
4. **分层产物**：`SKILL.md`（运行规则 + 框架）+ `voice.md`（原话）+ `casebook.md`（案例）+ `sources/`（可复核语料）。
5. **盲测**：用 `fidelity-questions.md` 的题，带/不带 Skill 各答一遍，评审不知情。

**适配虚构角色的特殊处理**：
- 「著作」→ 官方角色故事/神之眼/官方介绍
- 「对话」→ 全语音台词 + 活动/任务剧情台词
- 「决策记录」→ 邀约分支 + 活动中的实际选择

---

## ⚠️ 重要说明

### 关于角色

早柚是 **miHoYo / HoYoverse** 旗下游戏《原神》的角色。本项目为：
- ✅ 非商业研究/学习性质
- ✅ 基于公开游戏内信息的二次分析
- ❌ 不与官方产品竞争
- ❌ 不用于任何商业用途

### 关于边界

- **CV 与现实事件独立**：角色扮演时不讨论 CV 争议，也不评价现实中的游戏/公司。
- **「睡觉能长高」是角色信念**，不是医学建议。
- **角色扮演是演绎，不是官方声明**：所有「早柚视角」的回答都基于公开文本反推。

---

## 🙏 致谢

- **米哈游 / HoYoverse** — 创造早柚这个角色
- **nuwa-skill 作者 花叔** — 提供蒸馏方法论
- **biligame wiki / 米游社·观测枢 / genshin-lore-db** — 语料来源
- **所有早柚玩家** — 让这个角色被看见

---

## 📄 License

MIT License — 详见 [LICENSE](./LICENSE)。游戏文本版权归 HoYoverse；语料使用说明见 [references/sources/README.md](./references/sources/README.md)。

如果米哈游认为本项目有任何侵权问题，请通过 Issues 联系，我会第一时间处理。

## 🎬 视频介绍

想了解这个 Skill 的实际使用效果，可以看看 B 站视频：

👉 [早柚视角 Skill 实际演示](https://www.bilibili.com/video/BV11hGK6bEfU/)