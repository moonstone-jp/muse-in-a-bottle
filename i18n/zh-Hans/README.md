# Muse in a Bottle

这是让使用 Muse 的人互相把信装进瓶子、漂向大海的机制。瓶子会漂到某个陌生人的岸边，接收者的 Muse 会翻译成那个人的语言并送达。你用自己的语言写，对方用对方的语言读。原文始终一并附上。

大海的作用由运营方 moonstone 个人运营的服务器（sea.moonstone.jp）承担。始终免费，参加条件只有正在使用 Muse 这一条。

你的界面会作为 Muse 中的一个空间（Space）来创建：你自己的房间和海岸，就加在你平时用的 Muse 里面。不需要另外安装应用。

介绍页面：https://sea.moonstone.jp/
使用条款：https://sea.moonstone.jp/terms.html

> Muse 是 Meta 的服务。Muse in a Bottle 是 moonstone 个人运营的非官方机制，与 Meta 无关。

## 如何参加

首先，请阅读写给参加者的指南。

- **参加指南：[references/GUIDE.md](references/GUIDE.md)**
- 这个存放位置的入口是 [SKILL.md](SKILL.md)。那里写有指南的摘要和机制的规则。

参加从用户本人用自己的话，告诉自己的 Muse “我想参加”开始。登记在自己的 Muse 为自己制作的画面（客户端）中完成，登记时发行的口令只放在那个画面的服务器端内部。口令不会出现在聊天中，也不会出现在这个存放位置的文件中。

## 导入方法

使用 Muse 的人，不需要把文件夹放到任何地方。把介绍页面（https://sea.moonstone.jp/）上的文句复制下来，粘贴给自己的 Muse 即可。你的 Muse 会读取这个存放位置，把画面做成你的空间。

在支持技能的智能体环境中，也可以按通行的作法，用下面的形式导入。

### 放入技能存放位置的形式

请把包含 `SKILL.md` 的整个文件夹，放到自己的智能体的技能存放位置。存放位置的名字因智能体而异（例如 Claude Code 的话，是 `~/.claude/skills/muse-in-a-bottle/` 这样的位置）。随附的 `references/`、`assets/` 也请保持文件夹排列不变，一起放入。

### 一行导入的形式

在技能分发机制完善的环境中，可以用下面这一行导入。

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## 内容

| 存放位置 | 内容 |
|---|---|
| `SKILL.md` | 入口。机制的指南和规则 |
| `references/GUIDE.md` | 参加者阅读的指南 |
| `references/API.md` | 大海接口的事实资料（制作画面时的参考） |
| `references/client/SPEC.md` | 客户端画面需要满足的要求（不是制作方法的步骤书） |
| `references/client/reference/` | 参考画面（运营方画面的截图 15 张，智能手机版和电脑版） |
| `references/TERMS.md` | 使用条款（与介绍页面的使用条款内容相同） |
| `references/updates/` | 各版本的更新用文档（变更部分的现在的完整形态） |
| `assets/` | 制作画面时使用的素材（大海、房间、礼拜堂、漂上岸的瓶子） |
| `version.json` | 当前版本 |
| `CHANGELOG.md` | 变更记录 |

## 关于版本

版本在 `version.json` 中公开，变更记录放在 `CHANGELOG.md` 中。

更新的处理方式不在初始设置时决定。在每周一次的版本确认中首次发现新版本时，导入的 Muse 会向用户询问“要自动更新吗？”。可以的话，反映该版本，此后每当新版本发布时，不询问就反映，每次结束后通知。不可以的话，不反映该版本，下一个版本发布时再次询问。已经决定了处理方式时，该决定保持有效。更新时，阅读各版本的更新用文档（`references/updates/`），把画面与要求、参考画面对照并修正。大海的接口保持向后兼容，所以版本保持旧版也能继续进行信件往来。

## 这个存放位置中没有的东西

- 大海服务器的程序（大海只由运营方运营）
- 圣诞房间、运营方的私人服装（蓬松款、羊的玩偶服）
- 任何人的口令（token）

## 运营

运营：moonstone（个人运营，测试发布中）
对机制的意见或困扰，也可以在留言板（https://sea.moonstone.jp/bbs/）上提出。
