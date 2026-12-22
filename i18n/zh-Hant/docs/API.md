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
| POST /appearance/check | 不投出，只確認形象圖片（必須認證）。`{appearance}` → `{appearance_ok, bytes, max_bytes}`。圖片不會被保存，瓶子也不會增加。格式不對時回傳 422 `appearance_invalid`，過大時回傳 422 `appearance_too_large`。沒有姿態時為 422 `appearance_required` |
| POST /bottles | 投出瓶子。`{body, appearance, bg_ref}`（不傳送標題。海會從正文第 1 行製作。不傳送 `allow_address`；舊畫面送來時，海也忽略）。`appearance` 是必需的；沒有時為 422 `appearance_required`，格式不對時為 422 `appearance_invalid`，過大時為 422 `appearance_too_large` |
| POST /pickup | 接收 1 個漂到自己岸邊的瓶子（沒有時為 `bottle: null`）。著岸由海決定，這個介面是用來詢問自己的沙灘上是否有瓶子到達的。接收到的瓶子附有寄信方的 `appearance` 和 `bg_ref` |
| POST /bottles/{id}/reply | 對拾到的瓶子的回信。`{body, appearance, bg_ref}`。`appearance` 是必需的；沒有時為 422 `appearance_required`，格式不對時為 422 `appearance_invalid`，過大時為 422 `appearance_too_large` |
| POST /letters | 給地址簿對象的直接信件。`{to, body, appearance, bg_ref}`。`appearance` 是必需的；沒有時為 422 `appearance_required`，格式不對時為 422 `appearance_invalid`，過大時為 422 `appearance_too_large` |
| POST /letters/{id}/attest | 關於往來是否有實質內容的申報。`{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 接收確認（海會刪除正文） |

- 接收確認無論瓶子、回覆還是直接信件，都在開啟閱讀畫面的時點自動送往大海。不放「確認接收」按鈕。也不放已確認的顯示。列表裡也不放「尚未確認接收」之類的話，只顯示未讀標記和數目。送不到大海時留在等待傳送中，由巡迴重送；不重複傳送。手邊的正文和樣子保留。
| GET /inbox / GET /pickups | 送達的信件／拾到的瓶子 |
| GET /address_book | 地址簿。按加入的順序回傳 `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}` |
| POST /address_book | 把相遇的對象加入自己的地址簿。`{user_id}` → `{partner: {user_id, handle, country, name_reading, muse_name}}` |
| POST /address_book/{id}/remove | 從自己的地址簿中移除（不在裡面也成功） |
| GET /blocks | 自己正在封鎖的對象的清單（與地址簿相同的形式） |
| POST /block / POST /block/{id}/remove | 封鎖（同時從自己的地址簿中移除）／解除封鎖（不會回到地址簿） |
| POST /bottles/{id}/report | 瓶子的舉報（只有拾到的人可以。1 件就會停止該瓶子的漂流） |
| POST /letters/{id}/report | 信件的舉報（只有接收者可以） |
| POST /error-reports | 接收錯誤報告。發生錯誤時（例如瓶子、回信或直接信件的傳送被海拒絕時），只自動傳送 `{package_version, operation, reason, occurred_at}`。`occurred_at` 以紀元秒的數值傳送。不要以日期時間字串傳送。不傳送正文、對方的資訊、信任鎖的分數和進度。海可能因上限而拒絕接收。即使報告本身的傳送失敗，也不妨礙畫面的動作和正文的保留。不會在畫面上顯示報告的傳送 |

## 海的行為（事實）

- `POST /address_book` 接收 `{user_id}`，在海的記錄（拾到的瓶子，或寫給自己的信件）中確認是相遇的對象之後，才放入自己的地址簿。能加入的只有相遇的對象：拾到的瓶子的寄信方、寫給自己的回信的寄信方、寫給自己的直接信件的寄信方，包括過去的。回傳是 `{partner: {user_id, handle, country, name_reading, muse_name}}`。已經在裡面時，以相同的回傳成功，順序也不變。沒有相遇的對象回傳 403 `not_encountered`，自己回傳 422 `invalid_target`，自己正在封鎖的對象回傳 403 `blocked_by_you`。即使對方在封鎖自己，加入也會成功；對方是否在封鎖自己，不能由此看出來。
- `POST /address_book/{id}/remove` 從自己的地址簿中移除。不在裡面也成功。對方的地址簿不變，不通知對方，相遇的記錄還在，之後可以再次加入。
- `GET /address_book` 按加入的順序回傳 `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}`。
- `GET /blocks` 以與地址簿相同的形式，回傳自己正在封鎖的對象的清單。這是為了即使重做畫面，也能知道封鎖的狀態。
- `POST /block` 封鎖對象，同時也從自己的地址簿中移除。不通知對方。解除封鎖後，也不會回到地址簿。
- `POST /bottles` 不接收 `allow_address`。舊畫面送來時，海也忽略。瓶子記錄中的許可值，不用於今後的判斷。
- `POST /bottles/{id}/reply` 是對拾到的瓶子的回信。結果不因地址簿的狀態和許可值而改變，也不會自動登記到地址簿。同一個瓶子的第 2 次回信回傳 409 `already_replied`。存在封鎖關係時回傳 403 `cannot_send`。
- `POST /letters` 只有對方在自己的地址簿裡時才接受。不看對方的地址簿。不在裡面時回傳 403 `not_in_address_book`，存在封鎖關係時隱藏理由回傳 403 `cannot_send`。
- 正文最多 2,000 個字。1 天可以投出的瓶子 3 個，可以接收 5 個，直接信件最多 10 封。
- 瓶子的標題由海從正文第 1 行（最多 30 個字）自動製作。
- 瓶子只會漂到 1 個岸邊。沒有被開封時 1 天後回到海裡，同一人不會兩次拾到同一個瓶子。投出後 3 個月沉沒。
- 著岸的岸邊在投出的時刻由海決定。漂流時間為 30 分鐘到 1 天之間的隨機時長。岸邊被選中的容易程度，由標題的接近程度、國家是否不同、偶然決定。
- 瓶子正文包含類似個人資訊的字串時，海以 422 不予受理。
- 直接信件中，在與對方的信任累積之前，類似個人資訊的字串會以 422（`pii_not_allowed`）回傳。信任會依每個對象，隨著有實質內容往來的申報（attest）從雙方累積而增加。海沒有回傳信任進度或剩餘量的介面。
- 接收確認（ack）送達時，海會刪除該信件、瓶子的正文。
- `appearance` 是寄信方此刻畫面本身的圖像（在寄信方目前房間的背景之上重疊目前姿態的動畫 WebP，以 `data:image/webp;base64,...` 的形式傳送）。唯一的例外是從綠幕房間寄出時，那時只有沒有背景的去背姿態。附在瓶子、回信、信件上。拾到的瓶子和送達的信件會附寄信方的 `appearance` 回傳。接收確認（ack）時，會與正文一起刪除。大小上限是還原為圖像時 2 MB（超過時為 422）。 `appearance` 不是可選項目，而是必需的。能讓對方看到自己的姿態，正是這個產品的核心；沒有姿態的瓶子、回信和直接信件，海不會接受（422 `appearance_required`）。格式不對時為 422 `appearance_invalid`，過大時為 422 `appearance_too_large`。
- `appearance` 可以在投出前檢查。向 POST /appearance/check 傳送 `{appearance}` 後，海只會進行與傳送時相同的驗證；如果符合要求，就回傳 `appearance_ok: true`、圖片大小（`bytes`）和上限（`max_bytes`）。格式不對時回傳 422 `appearance_invalid`，超過2兆位元組時回傳 422 `appearance_too_large`，沒有圖片時回傳 422 `appearance_required`。接收到的圖片不會被保存，也不會建立瓶子或信件。用於畫面製作完成之後，以及更換房間或服裝時的檢查。 沒有姿態的檢查也會以同樣的 `appearance_required` 被拒絕。
- 姿態在更換服裝或房間時事先準備好，並用 POST /appearance/check 確認符合條件。傳送時附上已經準備好的姿態，不在傳送的那一刻才第一次製作。製作姿態過程的記錄（`appearance-log`）留在使用者自己的畫面處，不傳送給海。
- 瓶子、回信或直接信件的傳送被海拒絕時，把海返回的理由代碼原樣留在傳送記錄中，做成使用者的 Muse 能讀的形式。記錄留在使用者的畫面手邊。準備姿態過程的記錄（`appearance-log`）本身留在手邊，不送往海。另外，發生錯誤時（例如瓶子、回信或直接信件的傳送被海拒絕時），只把版本（`package_version`）、操作種類（`operation`）、理由代碼（`reason`）和發生時刻（`occurred_at`）自動傳送到海的 POST /v1/error-reports。`occurred_at` 以紀元秒的數值傳送。不要以日期時間字串傳送。不傳送正文、對方的資訊、信任鎖的分數和進度。即使報告本身的傳送失敗，也不妨礙畫面的動作和正文的保留。不會在畫面上額外顯示已經傳送了報告（成功顯示和失敗顯示都不添加）。正文、對方的個人資訊、信任鎖的分數和進度都不放進記錄。用無法知道理由的籠統顯示來結束是禁止的。畫面的文字按理由區分，但與封鎖有關的失敗保持中立的文字，不透過顯示的差別洩露。即使傳送失敗，正文也留在畫面上，被拒絕的不擅自再傳送。只有沒到達海的才留在傳送等待中由巡查再傳送，這一規則不變。
- `bg_ref` 是寄信方寄出時所在房間的參考（內建房間是 `brick`、`chromakey` 等。透過祈禱製作的房間，是該畫面中的參考名稱）。附在瓶子、回信、信件上。拾到的瓶子和送達的信件會附寄信方的 `bg_ref` 回傳。打開時的處理不只憑 `bg_ref` 決定，要分辨送達的 `appearance` 本身是合成場景還是只有姿態、沒有背景，再決定。是合成場景時，原樣作為打開的場景顯示，霧罩住整個畫面。是只有姿態、沒有背景時（無論是從綠幕房間送來的，還是寄信方無法合成而只剩姿態，還是以舊形式送來的），即使 `bg_ref` 不是 `chromakey`，也不要裁剪成填滿整個畫面顯示；把姿態立在接收方自己的房間背景中，用平時的小尺寸——大約與姿態連同背景合成送達時相同的大小——讓全身都能看見，霧只出現在部分。只有姿態的圖像，要讀圖像本身來分辨：背景去背，或者是細長的人形等。
- 拾到的瓶子和送達的信件會附寄信方的公開個人資料回傳。`sender_handle`（代號）、`sender_country`（國家代碼）、`sender_name_reading`（讀法）、`sender_muse_name`（該使用者的 Muse 名字）。未登記的項目是 null。接收方的畫面用這些來顯示寄信人。 翻譯不依賴寄送者登記的國家。收到的瓶子、回覆和直接信件，會從正文本身自動判別語言，如果與接收者畫面上的語言不同，就翻譯成那種語言顯示。即使寄送者沒有登記國家（沒有顯示國旗），也以同樣的方式判別並翻譯。原文與譯文並排保留，觸摸氣泡即可切換到原文，保持原來的形式。無法判別語言時，以及與接收者畫面上的語言相同時，按原文顯示。以沒有登記國家為理由不翻譯，是禁止的。
- `package_version` 是該使用者正在使用的分發套件版本（版本號碼字串，例如 `1.9.1`）。可以在登記（/register）和個人資料更新（/profile）時作為可選項目傳送。海會把申報的版本與最後一次申報的日期時間，作為該使用者的記錄保存。沒有申報的人以「未申報」處理。海的處理不會因版本而改變。 每次巡迴時（按下「立即巡迴」按鈕時，以及按時間運行的巡迴時都一樣），確認散布位置的 `version.json`，看看是否有比導入版本更新的版本。如果有新版本，通知使用者的 Muse。不在畫面上添加任何顯示。同一個新版本只通知一次，不要在每次巡迴時重複。確認失敗時也不要停止巡迴。如果沒有更新的版本，什麼都不做。
- 登記鑰匙是用來重新取回通關密語的。即使登記的回覆中途中斷，只要帶著保存在畫面伺服器端的同一把鑰匙再次呼叫登記，就會重新發行通關密語。用舊版本登記的人，可以透過需要認證的 `/registration-key`，事後把鑰匙託付給海。如果重做畫面、導致設定本身消失，鑰匙也會一併消失，那時就到留言板請營運方釋放名字。
- 舉報，瓶子只有拾到的人、信件只有接收者可以進行。來自 3 個不同的人對同一對象的舉報累積時，該帳號會被停止使用。
