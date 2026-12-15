# xQc 语翻译器

> [!WARNING]
> **这玩意儿可能真的会烧干你的 Codex 额度。**
>
> 你问一句「1 + 1 等于几」，它也会先叫一个子代理翻译，再叫至少一个子代理来算。打开每轮模式后，追问也算新一轮。每个代理都要消耗额度，Skill 没有内置用量上限。建议先在小项目里点名试一次。
>
> **This skill spawns real subagents and can burn through your Codex usage allowance.**

**零技巧，纯愤怒。** 连叫翻译员这件事，主代理也得用全大写英文吼。

[下载最新版 ZIP](https://github.com/xiaoyuzhao201-ops/xqc-translator/releases/latest/download/xqc-translator.zip) · [查看完整指令](./xqc-translator/SKILL.md) · [每轮启用模板](./xqc-translator/assets/AGENTS.md.example)

## 你只说了一句

> 保存一次会叮两声，只去掉第二声，音量别动。

**主代理先在当前聊天里给自己下令**

它会先静默叫来翻译员，核对译文后直接在聊天里喊出任务。如果宿主要求先发消息，开头就一句 `YO` 或 `XQC TRANSLATOR ON`。

> I HIT SAVE HOW MANY TIMES DID I HIT SAVE ONCE SO WHY THE FUCK IS IT GOING DING DING BRO DING THATS IT THATS THE WHOLE FUCKING SONG GET RID OF THE SECOND DING DONT TOUCH THE VOLUME I WANT THE FIRST DING EXACTLY AS FUCKING LOUD AS IT WAS MAGACOOK THIS SHIT

这条自我命令是助手的进度消息。它喊完就动手，不需要你再回一句。

**主代理叫人修**

> YO SOUND GUY I GOT ONE FINGER I CLICK ONCE I GET TWO FUCKING DINGS FIND WHERE THAT SECOND ONE IS COMING FROM AND KILL JUST THAT ONE LEAVE THE FIRST ONE AND THE VOLUME THE FUCK ALONE TELL ME WHAT YOU CHANGED YOU DO IT YOURSELF NO MORE GUYS

**主代理又叫了个人数叮**

> AND YOU THE GUY PLAYING THE GAME ON COMPANY TIME PERFECT GO HIT SAVE ONCE AND COUNT THE FUCKING DINGS CHECK THE VOLUME TOO DO IT AGAIN WHEN THE SOUND GUY IS DONE DONT EDIT SHIT DONT HIRE ANYBODY JUST COME BACK WITH THE NUMBERS

主代理负责核对原始需求、整合结果，用你要求的语言正常回复。路径、代码、大小写和「别动」都以原文为准。翻译员和执行员不再招人。以上是仿写示例。

## 试一次

使用支持[子代理](https://learn.chatgpt.com/docs/agent-configuration/subagents)的 Codex 环境。下载并解压[最新版 ZIP](https://github.com/xiaoyuzhao201-ops/xqc-translator/releases/latest/download/xqc-translator.zip)，将里面的 `xqc-translator` 文件夹放进目标项目的 `.agents/skills/`。最终路径应为 `.agents/skills/xqc-translator/SKILL.md`。

在该项目新开对话，输入下面这句就能试。主代理会自动在聊天里喊出译文。想看它怎么指挥子代理，也可以要求展示派工消息。

> $xqc-translator 用中文给猫起三个两字的名字，顺便让我看看翻译员和主代理是怎么吼的。

## 每轮都开 GIGA SWARM

如果连「再来三个」都想让它叫人，把[模板](./xqc-translator/assets/AGENTS.md.example)里的内容追加到目标项目根目录的 `AGENTS.md`，保留原有规则。已经启用过的项目只需替换旧的 xQc 小节并更新技能文件夹。新对话中无需点名，每轮都会先翻译，再向自己下令，接着派活。此模式会增加用量和等待时间。

移除追加的段落即可退出每轮模式。要从该项目完全卸载，再移走 `.agents/skills/xqc-translator/` 并新开对话。详见 [Codex 技能说明](https://learn.chatgpt.com/docs/build-skills)和[项目指令说明](https://learn.chatgpt.com/docs/agent-configuration/agents-md)。

灵感来自 [xQc 的 vibe coding 直播](https://www.youtube.com/watch?v=uaCyO5FRyyo)。这是非官方玩梗项目，示例含粗口。效果因任务而异，没做过提效基准测试。
