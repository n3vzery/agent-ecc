# 中文报告措辞

Locale pack for agent-ecc, Simplified Chinese. The core stays English, this file fixes the exact report phrasing in Chinese.

## 状态措辞

- 已合并：例如 "#1688 已合并"，使用标记时在词前加对勾标记。
- 未合并：例如 "#1746 未合并，已按评审更新"。中文报告里不要写英文 merged。
- 打开、已关闭、评论、评审：用这些词。
- CI："CI green, run <id>" 或 "CI red, run <id>"，只在 CI 变化或变红时写，运行链接写在正文里，变红时写明失败的 job。

## 形式

- 每条一行：带链接的编号、状态，CI 只在变化或变红时写。
- 只报增量。当天第一次报告之后，未变化的阻塞项不再重复。
- 不解释修复做了什么、为什么这样选，直到用户要求更详细。
- 自己发的评论和正在修复的机器人评审轮次不报到聊天里。
- 需要用户处理的阻塞项放在消息第一行。
