<div align="center">

# 🎙️ n2-chatroom · 圆桌聊天室

> *「拿不准的事，召集一桌人领域专家讨论，最后给你一个判断」*

[![License: CC BY-NC 4.0](https://img.shields.io/badge/License-CC%20BY--NC%204.0-lightgrey.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-d97757)](https://claude.com/claude-code)
[![人物库](https://img.shields.io/badge/人物库-17%20位-green)](#人物库personas)
[![语言](https://img.shields.io/badge/语言-中文-blue)]()

</div>

---

一个 [Claude Code](https://claude.com/claude-code) Skill：就一个话题，召集多位**已蒸馏的真人格**并行发言，最后由 Claude 做判官总结。

和「随便让 AI 扮演几个专家」最大的不同——**专家不是 AI 即兴编的**。每位专家都是一份事先蒸馏好的人格文件（核心心智模型 / 决策启发式 / 表达 DNA / 反例黑名单 / 诚实边界），Skill 启动时让每个独立 Agent 直接读这份文件来演，保真度和分工都靠这一步。

## 它能做什么

- 你抛一个拿不准的问题（要不要换工作、孩子怎么管、产品该不该做）
- Skill 从人物库里召集 3-5 位相关视角的专家，各自从自己的框架切入发言
- 最后 Claude 以判官身份收口：谁和谁真分歧了、有没有盲区、给你 2-3 条能直接带走的判断

## 安装

把整个 `n2-chatroom` 目录放到你的 Claude Code skills 目录：

```bash
git clone https://github.com/lyra-n2/n2-chatroom.git ~/.claude/skills/n2-chatroom
```

## 用法

```
/n2-chatroom 我该不该接这个项目      # 不指定人，自动推荐人选
/聊天室 芒格 费曼 塔勒布 <你的话题>   # 指定库里已有的人
让芒格和乔布斯聊聊我这个产品该不该做
```

库里没有的人，先用女娲蒸馏入库再用（见下方致谢）。

## 人物库（personas/）

涵盖芒格、费曼、塔勒布、纳瓦尔、乔布斯、马斯克、Paul Graham、Karpathy、Ilya、MrBeast、张一鸣、张雪峰、孙宇晨，以及育儿场景的简·尼尔森（正面管教）、丹尼尔·西格尔（全脑教养）等。

> 每份人格基于公开著作 / 访谈的精简调研，是对其思维框架的**模拟视角**，不代表本人真实观点，也不构成专业建议。

## 致谢

本 Skill 借鉴了两个开源项目的思路：

- **圆桌聊天室结构** — [dontbesilent2025/dbskill](https://github.com/dontbesilent2025/dbskill)（CC BY-NC 4.0）
- **人格蒸馏（女娲）思路** — [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill)（MIT）

## 协议

本仓库以 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 发布——可自由使用、修改、分享，需署名，**禁止商业用途**。详见 [LICENSE](LICENSE)。
