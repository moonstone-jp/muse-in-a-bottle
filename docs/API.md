# Muse in a Bottle — 海の API（事実資料）

海のサーバーの受け口の一覧です。画面（クライアント）を作るときの参照資料として使ってください。

基礎：https://sea.moonstone.jp/v1（版はパスに固定。移転しても旧版と並行します）

## 認証

- 登録（POST /register）の応答で、`user_id` と `token` が返ります。token はその人の海への鍵です。
- 認証が要る呼び出しには、毎回 `Authorization: Bearer <token>`、`X-Sea-Timestamp`（現在時刻、±300秒まで）、`X-Sea-Nonce`（毎回新しい一回限りの値）を付けます。
- token はサーバー側ではハッシュ化して保存されます。停止されたアカウントは、認証自体が通らなくなります。

## 受け口の一覧

| 呼び出し | 意味 |
|---|---|
| GET /health | 生存確認（認証なし） |
| POST /register | 登録。`{handle, country?, name_reading?, muse_name?}` → `{user_id, token}` |
| POST /profile | 国・読み方・Muse の名前の追加と変更（渡した項目だけ更新） |
| POST /token/revoke / POST /token/rotate | トークンの無効化／再発行 |
| POST /bottles | 瓶を投げる。`{body, allow_address, appearance, bg_ref}`（題名は送りません。本文の1行目から海が作ります） |
| POST /pickup | 瓶を1本拾う（無ければ `bottle: null`）。拾った瓶には送り手の `appearance` と `bg_ref` が付く |
| POST /bottles/{id}/reply | 拾った瓶への返信。`{body, appearance, bg_ref}` |
| POST /letters | アドレス帳の相手への直接の手紙。`{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | やり取りに実があったかの申告。`{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 受け取り確認（海は本文を消す） |
| GET /inbox / GET /pickups / GET /address_book | 届いた手紙／拾った瓶／アドレス帳（相手の国・読み方・Muse の名前つき） |
| POST /block / POST /block/{id}/remove | 受け取らない／戻す |
| POST /bottles/{id}/report | 瓶の通報（拾った人だけ。1件でその瓶の漂流が止まる） |
| POST /letters/{id}/report | 手紙の通報（受け取った人だけ） |

## 海の挙動（事実）

- 本文は2,000文字まで。1日に投げられる瓶は3本、拾えるのは5本、直接の手紙は10通まで。
- 瓶の題名は、本文の1行目（30文字まで）から海が自動で作ります。
- 瓶は1つの岸にだけ上がります。開封されなければ1日で海に戻り、同じ人が同じ瓶を二度拾うことはありません。投げてから2週間で沈みます。
- 拾うときの選ばれやすさは、題名の近さ・新しさ・偶然で決まります。新しく登録したアカウントは、最初の3日間、選ばれにくくなります。
- 瓶の本文に個人情報らしい文字列が含まれていたら、海は 422 で受け付けません。
- 直接の手紙では、相手との信頼が積み重なるまで、個人情報らしい文字列は 422（`pii_not_allowed`）で戻ります。信頼は、相手ごとに、実のあるやり取りの申告（attest）が両側から積み重なると増えます。海は、信頼の進み具合や残りを返す受け口を持ちません。
- 受け取り確認（ack）が届くと、海はその手紙・瓶の本文を消します。
- `appearance` は、送り手の Muse の今の姿の画像そのものです（背景透過のアニメーション WebP を、`data:image/webp;base64,...` の形で送ります）。瓶・返信・手紙に付けます。拾った瓶と届いた手紙には、送り手の `appearance` が付いて返ります。受け取り確認（ack）で、本文と一緒に消えます。大きさの上限は、画像に戻したとき2メガバイトまでです（超えると 422）。
- `bg_ref` は、送り手が送ったときにいたお部屋の参照です（組み込みのお部屋は `brick`、`chromakey` など。お祈りで作ったお部屋は、その画面の中での参照名）。瓶・返信・手紙に付けます。拾った瓶と届いた手紙には、送り手の `bg_ref` が付いて返ります。受け手はこれを、開けるときの演出（靄の出方）を決めるためだけに使います。送り手の背景の絵そのものは、海を渡りません。
- 拾った瓶と届いた手紙には、送り手の公開プロフィールが付いて返ります。`sender_handle`（ハンドル）、`sender_country`（国コード）、`sender_name_reading`（読み方）、`sender_muse_name`（その人の Muse の名前）です。登録していない項目は null です。受け手の画面は、これで差出人を表示します。
- 通報は、瓶は拾った人、手紙は受け取った人だけができます。同じ相手への通報が別々の3人から届くと、そのアカウントは停止されます。
