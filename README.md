# NaturalChineseDialogue

中文对话去 AI 味：让台词像真人在说话，而不是模型在组织答案。

对话的 AI 味不在辞藻，在"人为什么这样说话"。书面文案的去味清单（二分对照、宣传词、加粗装饰）在对话里几乎全部失效；对话的假来自别处：谁都把目的直说、每个人都同样礼貌、每句话都得到完整回答、情绪用形容词贴在脸上。

## 三种模式

| 模式 | 你说 | 交付 |
|---|---|---|
| rewrite（默认） | "这段对话太假了""帮我去下 AI 味" | 改后的对话正文 |
| write | "写一段吵架""他们久别重逢" | 可直接使用的对话正文 |
| diagnose | "看看哪里不对""为什么读着假" | 问题清单 + 引原句 + 一句改法，不动稿 |

## 它管什么

- **四层模型**：动机 → 关系 → 行为 → 语言，假在哪一层就在哪一层修，只改措辞等于给假话换衣服。
- **三条铁律**：情绪不直说、不圆满（答非所问 / 半句 / 改口 / 沉默）、不许表演鲜活。
- **鱼八股禁令**：DeepSeek 腔的露馅清单，分短句层（单字硬切、认账官腔、借体代答、标志物刷存在……）和长文层（动作流水线、对仗流水句、情绪代币、氛围句糊尾……）。
- **关系决定语域**：同一句话对朋友、上司、恋人说法不同，不分关系地统一礼貌或统一随便都是错的。
- **19 条对话痕迹清单**：每条带表现、为什么假、改前改后、判据。
- **人设卡格式**：8 个必填字段，重点讲知识边界、类比域、口癖触发条件。

## 适用范围

| 文体 | 适用度 |
|---|---|
| 游戏对话 / 剧本台词 / 角色扮演台本 | 完全适用 |
| 小说对话 | 适用 |
| QQ / 微信等 IM 聊天拟稿 | **不适用**（真人在 IM 里不打括号动作、不写旁白） |

## 安装

把整个目录放进 skills 目录（DeepSeek Harness 为 `~/.dsh/skills/`），保持 `SKILL.md` 在根：

```
~/.dsh/skills/dialogue-voice-zh/
├── SKILL.md
├── LICENSE
├── README.md
└── references/
    ├── ai-dialogue-traces.md
    ├── character-card-format.md
    ├── emotion-and-subtext.md
    ├── registers.md
    └── spoken-chinese.md
```

其他 Agent 技能体系（如 Claude Code 的 `~/.claude/skills/`）若支持 `SKILL.md` 格式，放法相同，未逐一验证。

## 许可

MIT，见 [LICENSE](LICENSE)。本 skill 重组了 [zh-novel-writing-toolkit](https://github.com/Yan-W-u/zh-novel-writing-toolkit) 与 [campus-relations](https://github.com/lushuiqing1/campus-relations)（均为 MIT）的对话相关内容，完整来源清单见 `SKILL.md` 末尾「来源与改写范围」。
