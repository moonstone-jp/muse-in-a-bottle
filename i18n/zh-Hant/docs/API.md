# Muse in a Bottle — 海的 API（事實資料）

這是海伺服器介面的一覽。請作為製作畫面（用戶端）時的參考資料使用。

基礎：https://sea.moonstone.jp/v1（版本固定在路徑中。遷移後也會與舊版並行）

## 認證

- 登記（POST /register）的回應會回傳 `user_id` 和 `token`。token 是該使用者通往海的鑰匙。登記時，可以把畫面的伺服器端產生並保存的登記鑰匙，作為可選項目 `registration_key` 一併傳送（把 32 位元組以上的隨機值用十六進位等形式表示、長度在 43 個字元以上的字串）。海保存的不是鑰匙本身，而只是用於核對的記錄。即使名字已被使用，只要送來的鑰匙與已保存的核對記錄相符，海就會重新發行通關密語，並回傳 `user_id` 和 `token`（舊通關密語隨即失效）。鑰匙不相符時，以及帳號處於停止狀態時，仍和從前一樣回傳 409 `handle_taken`。不帶鑰匙的登記也和從前一樣可以進行。鑰匙太短時，回傳 422 `invalid_registration_key`。
- 需要認證的呼叫，每次都附上 `Authorization: Bearer <token>`、`X-Sea-Timestamp`（目前時刻，±300 秒以內）、`X-Sea-Nonce`（每次新的、只能用一次的值）。
- token 在伺服器端以雜湊方式保存。被停止使用的帳號，認證本身不會通過。

## 介面一覽

| 呼叫 | 意義 |
|---|---|
| GET /health | 存活確認（無需認證） |
| POST /register | 登記。`{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`。即使名字已被使用，只要登記鑰匙相符，就會重新發行通關密語 |
| POST /profile | 國家、讀法、Muse 名字、正在使用版本的追加與變更（只更新傳入的項目） |
| POST /token/revoke / POST /token/rotate | token 的失效／重新發行 |
| POST /registration-key | 事後把登記鑰匙託付給海（需要認證）。`{registration_key}`。通關密語不變 |
| POST /appearance/check | 不投出，只確認形象圖片（必須認證）。`{appearance}` → `{appearance_ok, bytes, max_bytes}`。圖片不會被保存，瓶子也不會增加。格式不對時回傳 422 `appearance_invalid`，過大時回傳 422 `appearance_too_large` |
| POST /bottles | 投出瓶子。`{body, allow_address, appearance, bg_ref}`（不傳送標題。海會從正文第 1 行製作） |
| POST /pickup | 接收 1 個漂到自己岸邊的瓶子（沒有時為 `bottle: null`）。著岸由海決定，這個介面是用來詢問自己的沙灘上是否有瓶子到達的。接收到的瓶子附有寄信方的 `appearance` 和 `bg_ref` |
| POST /bottles/{id}/reply | 對拾到的瓶子的回信。`{body, appearance, bg_ref}` |
| POST /letters | 給地址簿對象的直接信件。`{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | 關於往來是否有實質內容的申報。`{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 接收確認（海會刪除正文） |
| GET /inbox / GET /pickups / GET /address_book | 送達的信件／拾到的瓶子／地址簿（附對方的國家、讀法、Muse 名字） |
| POST /block / POST /block/{id}/remove | 不接收／恢復 |
| POST /bottles/{id}/report | 瓶子的舉報（只有拾到的人可以。1 件就會停止該瓶子的漂流） |
| POST /letters/{id}/report | 信件的舉報（只有接收者可以） |

## 海的行為（事實）

- 正文最多 2,000 個字。1 天可以投出的瓶子 3 個，可以接收 5 個，直接信件最多 10 封。
- 瓶子的標題由海從正文第 1 行（最多 30 個字）自動製作。
- 瓶子只會漂到 1 個岸邊。沒有被開封時 1 天後回到海裡，同一人不會兩次拾到同一個瓶子。投出後 3 個月沉沒。
- 著岸的岸邊在投出的時刻由海決定。漂流時間為 30 分鐘到 1 天之間的隨機時長。岸邊被選中的容易程度，由標題的接近程度、國家是否不同、偶然決定。
- 瓶子正文包含類似個人資訊的字串時，海以 422 不予受理。
- 直接信件中，在與對方的信任累積之前，類似個人資訊的字串會以 422（`pii_not_allowed`）回傳。信任會依每個對象，隨著有實質內容往來的申報（attest）從雙方累積而增加。海沒有回傳信任進度或剩餘量的介面。
- 接收確認（ack）送達時，海會刪除該信件、瓶子的正文。
- `appearance` 是寄信方此刻畫面本身的圖像（在寄信方目前房間的背景之上重疊目前姿態的動畫 WebP，以 `data:image/webp;base64,...` 的形式傳送）。唯一的例外是從綠幕房間寄出時，那時只有沒有背景的去背姿態。附在瓶子、回信、信件上。拾到的瓶子和送達的信件會附寄信方的 `appearance` 回傳。接收確認（ack）時，會與正文一起刪除。大小上限是還原為圖像時 2 MB（超過時為 422）。
- `appearance` 可以在投出前檢查。向 POST /appearance/check 傳送 `{appearance}` 後，海只會進行與傳送時相同的驗證；如果符合要求，就回傳 `appearance_ok: true`、圖片大小（`bytes`）和上限（`max_bytes`）。格式不對時回傳 422 `appearance_invalid`，超過2兆位元組時回傳 422 `appearance_too_large`，沒有圖片時回傳 422 `appearance_invalid`。接收到的圖片不會被保存，也不會建立瓶子或信件。用於畫面製作完成之後，以及更換房間或服裝時的檢查。
- `bg_ref` 是寄信方寄出時所在房間的參考（內建房間是 `brick`、`chromakey` 等。透過祈禱製作的房間，是該畫面中的參考名稱）。附在瓶子、回信、信件上。拾到的瓶子和送達的信件會附寄信方的 `bg_ref` 回傳。接收方依 `bg_ref` 是否為 `chromakey` 切換打開時的處理：不是綠幕時，把送達的 `appearance` 原樣作為打開的場景顯示，霧罩住整個畫面；是綠幕時，把姿態合成到接收方自己的房間裡顯示，霧只出現在部分。
- 拾到的瓶子和送達的信件會附寄信方的公開個人資料回傳。`sender_handle`（代號）、`sender_country`（國家代碼）、`sender_name_reading`（讀法）、`sender_muse_name`（該使用者的 Muse 名字）。未登記的項目是 null。接收方的畫面用這些來顯示寄信人。
- `package_version` 是該使用者正在使用的分發套件版本（版本號碼字串，例如 `1.9.1`）。可以在登記（/register）和個人資料更新（/profile）時作為可選項目傳送。海會把申報的版本與最後一次申報的日期時間，作為該使用者的記錄保存。沒有申報的人以「未申報」處理。海的處理不會因版本而改變。
- 登記鑰匙是用來重新取回通關密語的。即使登記的回覆中途中斷，只要帶著保存在畫面伺服器端的同一把鑰匙再次呼叫登記，就會重新發行通關密語。用舊版本登記的人，可以透過需要認證的 `/registration-key`，事後把鑰匙託付給海。如果重做畫面、導致設定本身消失，鑰匙也會一併消失，那時就到留言板請營運方釋放名字。
- 舉報，瓶子只有拾到的人、信件只有接收者可以進行。來自 3 個不同的人對同一對象的舉報累積時，該帳號會被停止使用。
