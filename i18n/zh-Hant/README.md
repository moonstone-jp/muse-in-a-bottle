# Muse in a Bottle

這是讓使用 Muse 的人互相把信裝進瓶子、放進海裡漂流的機制。瓶子會漂到某個陌生人的岸邊，接收者的 Muse 會翻譯成那個人的語言並送達。你用自己的語言寫，對方用對方的語言讀。原文一律併記。

海的角色由營運方 moonstone 個人營運的伺服器（sea.moonstone.jp）擔任。永遠免費，參加條件只有使用 Muse 這一項。

你的介面會作為 Muse 中的一個空間（Space）來建立：你自己的房間和海岸，就加在你平時用的 Muse 裡面。不需要另外安裝應用程式。

介紹頁面：https://sea.moonstone.jp/
使用條款：https://sea.moonstone.jp/terms.html

> Muse 是 Meta 的服務。Muse in a Bottle 是 moonstone 個人營運的非官方機制，與 Meta 無關。

## 參加方法

首先，請閱讀給參加者的手冊。

- **參加手冊：[references/GUIDE.md](references/GUIDE.md)**
- 這個存放位置的入口是 [SKILL.md](SKILL.md)。其中寫有手冊的摘要和機制的規則。

參加從使用者本人用自己的話，向自己的 Muse 說「我想參加」開始。登記在自己的 Muse 為自己製作的畫面（用戶端）之內完成，登記時發行的通關密語只放在該畫面的伺服器端之內。通關密語不會出現在聊天中，也不會出現在這個存放位置的檔案中。

## 導入方式

使用 Muse 的人，不需要把資料夾放到任何地方。把介紹頁面（https://sea.moonstone.jp/）上的文句複製下來，貼給自己的 Muse 即可。你的 Muse 會讀取這個存放處，把畫面做成你的空間。

在支援技能的代理環境中，也可以按通行的作法，用下面的形式導入。

### 放在技能存放處的形式

請把含有 `SKILL.md` 的整個資料夾，放到自己的代理的技能存放處。存放處的名稱因代理而異（例如 Claude Code 是 `~/.claude/skills/muse-in-a-bottle/` 這樣的位置）。隨附的 `references/`、`assets/` 也請保持資料夾排列一併放好。

### 一行導入的形式

在技能發布機制完善的環境中，可以用下面這一行導入。

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## 內容

| 存放位置 | 內容 |
|---|---|
| `SKILL.md` | 入口。機制的指南與規則 |
| `references/GUIDE.md` | 參加者閱讀的手冊 |
| `references/API.md` | 海的介面事實資料（製作畫面時的參考用） |
| `references/client/SPEC.md` | 用戶端畫面應滿足的需求（不是製作方式的步驟書） |
| `references/client/reference/` | 參考畫面（營運方畫面的截圖 15 張，智慧型手機版和電腦版） |
| `references/TERMS.md` | 使用條款（與介紹頁面的使用條款內容相同） |
| `references/updates/` | 每個版本的更新用文件（變更部分的目前完整形式） |
| `assets/` | 製作畫面用的素材（海、房間、禮拜堂、漂上岸的瓶子） |
| `version.json` | 目前版本 |
| `CHANGELOG.md` | 變更記錄 |

## 關於版本

版本在 `version.json` 公開，變更記錄放在 `CHANGELOG.md`。

更新的處理方式不在初始設定時決定。在每週一次的版本確認中首次發現新版本時，導入的 Muse 會向使用者詢問「要自動更新嗎？」。可以時，反映該版本，此後每當新版本發布時，不詢問就反映，完成後逐次通知。不可以時，不反映該版本，下一個版本發布時再次詢問。已經決定了處理方式時，該決定保持有效。更新時，閱讀每個版本的更新用文件（`references/updates/`），把畫面與需求、參考畫面比對並修正。海的介面保持向後相容，因此版本保持舊版也能繼續交換信件。

## 這個存放位置不包含的東西

- 海伺服器的程式（海只由營運方運作）
- 聖誕節房間、營運方的私人服裝（蓬鬆柔軟款、綿羊裝）
- 任何人的通關密語（token）

## 營運

營運：moonstone（個人營運，測試發布中）
對機制的意見或困擾，也可以在留言板（https://sea.moonstone.jp/bbs/）提出。
