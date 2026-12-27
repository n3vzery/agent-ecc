# 中文报告措辞

Locale pack for agent-ecc, Simplified Chinese. The core stays English, this file fixes the exact report phrasing in Chinese.

## 行格式

每条一行，顺序固定：标记在最前，然后是仓库名、带链接的编号、状态词，当仅看编号看不出内容时可加一个 3 到 5 个词的简短主题，最后只写重要的增量。仓库名在每一行重复，不用按仓库分组的标题，多条内容绝不挤在同一行。按严重程度排序：阻塞项和 🔴 在最前，然后是 ❌，然后是 ✅ 和其余条目。

`- <标记> <仓库> [#<编号>](<链接>) <状态>[，<主题>][，<增量>]`

标记，固定集合：✅ 已合并，❌ 未合并或未合并即关闭，🔴 CI red，🟢 CI green 仅在变化时写，💬 评论，👀 评审，🆕 已打开。

## 状态措辞

- 已合并："已合并"。未合并："未合并"，当重点是改动没有落地时，不要简写成单独的"已关闭"。中文报告里不要写英文 merged。
- 已打开、已关闭、评论、评审：用这些词。
- CI 单独一行：`- 🔴 <仓库> CI red, run [<run id>](<链接>), job <失败的 job>`。CI green 只在变化时写，形式相同，标记换成 🟢。

示例，仓库和编号均为虚构：

- 🔴 api-server CI red, run [12345678901](https://example.com/api-server/actions/runs/12345678901), job build-windows
- ❌ widgets [#415](https://example.com/widgets/pull/415) 未合并，导出对话框焦点修复，已按评审更新
- ✅ widgets [#412](https://example.com/widgets/pull/412) 已合并
- 💬 parser [#87](https://example.com/parser/pull/87) 评论

## 形式规则

- 只报增量。当天第一次报告之后，未变化的阻塞项不再重复。
- 不解释修复做了什么、为什么这样选，直到用户要求更详细。
- 自己发的评论和正在修复的机器人评审轮次不报到聊天里。
- 需要用户处理的阻塞项放在消息第一行，在各条内容之上。
