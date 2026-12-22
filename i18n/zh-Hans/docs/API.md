# Muse in a Bottle — 大海的 API（事实资料）

这是大海服务器接口的列表。制作画面（客户端）时请作为参考资料使用。

基础：https://sea.moonstone.jp/v1（版本固定在路径中。迁移后也会与旧版并行）

## 认证

- 登记（POST /register）的响应会返回 `user_id` 和 `token`。token 是那个人通往大海的钥匙。登记时，可以把画面的服务器端生成并保存的登记钥匙，作为可选项目 `registration_key` 一并发送（把 32 字节以上的随机值用十六进制等形式表示、长度在 43 个字符以上的字符串）。大海保存的不是钥匙本身，而只是用于核对的记录。即使名字已被使用，只要送来的钥匙与已保存的核对记录相符，大海就会重新发行口令，并返回 `user_id` 和 `token`（旧口令随即失效）。钥匙不相符时，以及账户处于停止状态时，仍和从前一样返回 409 `handle_taken`。不带钥匙的登记也和从前一样可以进行。钥匙太短时，返回 422 `invalid_registration_key`。
- 需要认证的调用，每次都要附上 `Authorization: Bearer <token>`、`X-Sea-Timestamp`（当前时刻，±300 秒以内）、`X-Sea-Nonce`（每次都是新的一次性值）。
- token 在服务器端以哈希形式保存。被停止的账户，认证本身将无法通过。

## 接口列表

| 调用 | 含义 |
|---|---|
| GET /health | 存活确认（无认证） |
| POST /register | 登记。`{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`。即使名字已被使用，只要登记钥匙相符，就会重新发行口令 |
| POST /profile | 国家、读音、Muse 名字、正在使用的版本的添加和变更（只更新传入的项目） |
| POST /token/revoke / POST /token/rotate | token 的失效／重新发行 |
| POST /registration-key | 事后把登记钥匙托付给大海（需要认证）。`{registration_key}`。口令不变 |
| POST /appearance/check | 不投出，只确认形象图片（必须认证）。`{appearance}` → `{appearance_ok, bytes, max_bytes}`。图片不会被保存，瓶子也不会增加。格式不对时返回 422 `appearance_invalid`，过大时返回 422 `appearance_too_large`。没有形象时为 422 `appearance_required` |
| POST /bottles | 投出瓶子。`{body, appearance, bg_ref}`（不发送标题。大海从正文第 1 行生成。不发送 `allow_address`；旧画面送来时，大海也忽略）。`appearance` 是必需的；没有时为 422 `appearance_required`，格式不对时为 422 `appearance_invalid`，过大时为 422 `appearance_too_large` |
| POST /pickup | 接收 1 个漂到自己岸边的瓶子（没有时为 `bottle: null`）。着岸由大海决定，这个接口是用来询问自己的沙滩上是否有瓶子到达的。接收到的瓶子附有发送方的 `appearance` 和 `bg_ref` |
| POST /bottles/{id}/reply | 对拾到的瓶子的回复。`{body, appearance, bg_ref}`。`appearance` 是必需的；没有时为 422 `appearance_required`，格式不对时为 422 `appearance_invalid`，过大时为 422 `appearance_too_large` |
| POST /letters | 给地址簿对方的直接信件。`{to, body, appearance, bg_ref}`。`appearance` 是必需的；没有时为 422 `appearance_required`，格式不对时为 422 `appearance_invalid`，过大时为 422 `appearance_too_large` |
| POST /letters/{id}/attest | 关于往来是否有实质内容的申报。`{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 接收确认（大海删除正文） |

- 接收确认无论瓶子、回复还是直接信件，都在打开阅读画面的时点自动送往大海。不放「确认接收」按钮。也不放已确认的显示。列表里也不放「尚未确认接收」之类的话，只显示未读标记和数目。送不到大海时留在等待发送中，由巡回重送；不重复发送。手边的正文和样子保留。
| GET /inbox / GET /pickups | 送达的信件／拾到的瓶子 |
| GET /address_book | 地址簿。按添加的顺序返回 `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}` |
| POST /address_book | 把相遇的对方添加到自己的地址簿。`{user_id}` → `{partner: {user_id, handle, country, name_reading, muse_name}}` |
| POST /address_book/{id}/remove | 从自己的地址簿中移除（不在里面也成功） |
| GET /blocks | 自己正在屏蔽的对方的列表（与地址簿相同的形式） |
| POST /block / POST /block/{id}/remove | 屏蔽（同时从自己的地址簿中移除）／解除屏蔽（不会回到地址簿） |
| POST /bottles/{id}/report | 瓶子的举报（只有拾到的人可以。1 件就会停止那个瓶子的漂流） |
| POST /letters/{id}/report | 信件的举报（只有接收到的人可以） |
| POST /error-reports | 接收错误报告。发生错误时（例如瓶子、回信或直接信件的发送被海拒绝时），只自动发送 `{package_version, operation, reason, occurred_at}`。`occurred_at` 以纪元秒的数值发送。不要以日期时间字符串发送。不发送正文、对方的信息、信任锁的分数和进度。海可能因上限而拒绝接收。即使报告本身的发送失败，也不妨碍画面的动作和正文的保留。不会在画面上显示报告的发送 |

## 大海的行为（事实）

- `POST /address_book` 接收 `{user_id}`，在大海的记录（拾到的瓶子，或写给自己的信件）中确认是相遇的对方之后，才放入自己的地址簿。能添加的只有相遇的对方：拾到的瓶子的发送方、写给自己的回复的发送方、写给自己的直接信件的发送方，包括过去的。返回是 `{partner: {user_id, handle, country, name_reading, muse_name}}`。已经在里面时，以相同的返回成功，顺序也不变。没有相遇的对方返回 403 `not_encountered`，自己返回 422 `invalid_target`，自己正在屏蔽的对方返回 403 `blocked_by_you`。即使对方在屏蔽自己，添加也会成功；对方是否在屏蔽自己，不能由此看出来。
- `POST /address_book/{id}/remove` 从自己的地址簿中移除。不在里面也成功。对方的地址簿不变，不通知对方，相遇的记录还在，之后可以再次添加。
- `GET /address_book` 按添加的顺序返回 `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}`。
- `GET /blocks` 以与地址簿相同的形式，返回自己正在屏蔽的对方的列表。这是为了即使重做画面，也能知道屏蔽的状态。
- `POST /block` 屏蔽对方，同时也从自己的地址簿中移除。不通知对方。解除屏蔽后，也不会回到地址簿。
- `POST /bottles` 不接收 `allow_address`。旧画面送来时，大海也忽略。瓶子记录中的许可值，不用于今后的判断。
- `POST /bottles/{id}/reply` 是对拾到的瓶子的回复。结果不因地址簿的状态和许可值而改变，也不会自动登记到地址簿。同一个瓶子的第 2 次回复返回 409 `already_replied`。存在屏蔽关系时返回 403 `cannot_send`。
- `POST /letters` 只有对方在自己的地址簿里时才接受。不看对方的地址簿。不在里面时返回 403 `not_in_address_book`，存在屏蔽关系时隐藏理由返回 403 `cannot_send`。
- 正文最多 2,000 字。1 天可以投出的瓶子为 3 个，可以接收的为 5 个，直接信件最多 10 封。
- 瓶子的标题由大海从正文第 1 行（最多 30 字）自动生成。
- 瓶子只漂到 1 个岸边。没有被打开时，1 天后回到大海，同一个人不会两次拾到同一个瓶子。投出后 3 个月沉没。
- 着岸的岸边在投出的时刻由大海决定。漂流时间为 30 分钟到 1 天之间的随机时长。岸边被选中的容易程度由标题的接近程度、国家是否不同和偶然决定。
- 瓶子正文中包含类似个人信息的字符串时，大海以 422 不予接受。
- 直接信件中，在与对方的信任积累起来之前，类似个人信息的字符串会以 422（`pii_not_allowed`）返回。信任按每个对方计算，当有实质内容的往来的申报（attest）从双方积累起来时增加。大海没有返回信任进度或剩余量的接口。
- 接收确认（ack）送达后，大海会删除那封信、那个瓶子的正文。
- `appearance` 是发送方此刻画面本身的图像（在发送方当前房间的背景之上重叠当前形象的动画 WebP，以 `data:image/webp;base64,...` 的形式发送）。唯一的例外是从绿幕房间发送时，那时只有没有背景的、背景透明的形象。附在瓶子、回复、信件上。拾到的瓶子和送达的信件会附有发送方的 `appearance` 返回。接收确认（ack）时，与正文一起删除。大小上限为还原为图像时 2 兆字节（超过时为 422）。 `appearance` 不是可选项，而是必需的。能让对方看到自己的形象，正是这个产品的核心；没有形象的瓶子、回复和直接信件，海不会接受（422 `appearance_required`）。格式不对时为 422 `appearance_invalid`，过大时为 422 `appearance_too_large`。
- `appearance` 可以在投出前检查。向 POST /appearance/check 发送 `{appearance}` 后，海只会进行与发送时相同的验证；如果符合要求，就返回 `appearance_ok: true`、图片大小（`bytes`）和上限（`max_bytes`）。格式不对时返回 422 `appearance_invalid`，超过2兆字节时返回 422 `appearance_too_large`，没有图片时返回 422 `appearance_required`。接收到的图片不会被保存，也不会创建瓶子或信件。用于画面制作完成之后，以及更换房间或服装时的检查。 没有形象的检查也会以同样的 `appearance_required` 被拒绝。
- 形象在更换服装或房间时事先准备好，并用 POST /appearance/check 确认符合条件。发送时附上已经准备好的形象，不在发送的那一刻才第一次制作。制作形象过程的记录（`appearance-log`）留在用户自己的画面处，不发送给海。
- 瓶子、回信或直接信件的发送被海拒绝时，把海返回的理由代码原样留在发送记录中，做成用户的 Muse 能读的形式。记录留在用户的画面手边。准备姿态过程的记录（`appearance-log`）本身留在手边，不送往海。另外，发生错误时（例如瓶子、回信或直接信件的发送被海拒绝时），只把版本（`package_version`）、操作种类（`operation`）、理由代码（`reason`）和发生时刻（`occurred_at`）自动发送到海的 POST /v1/error-reports。`occurred_at` 以纪元秒的数值发送。不要以日期时间字符串发送。不发送正文、对方的信息、信任锁的分数和进度。即使报告本身的发送失败，也不妨碍画面的动作和正文的保留。不会在画面上额外显示已经发送了报告（成功显示和失败显示都不添加）。正文、对方的个人信息、信任锁的分数和进度都不放进记录。用无法知道理由的笼统显示来结束是禁止的。画面的文字按理由区分，但与屏蔽有关的失败保持中立的文字，不通过显示的差别泄露。即使发送失败，正文也留在画面上，被拒绝的不擅自再发送。只有没到达海的才留在发送等待中由巡查再发送，这一规则不变。
- `bg_ref` 是发送方发送时所在房间的引用（内置房间是 `brick`、`chromakey` 等。通过祈祷制作的房间，是那个画面中的引用名）。附在瓶子、回复、信件上。拾到的瓶子和送达的信件会附有发送方的 `bg_ref` 返回。打开时的处理不只凭 `bg_ref` 决定，要分辨送达的 `appearance` 本身是合成场景还是只有形象、没有背景，再决定。是合成场景时，原样作为打开的场景显示，雾笼罩整个画面。是只有形象、没有背景时（无论是从绿幕房间送来的，还是发送方无法合成而只剩形象，还是以旧形式送来的），即使 `bg_ref` 不是 `chromakey`，也不要裁剪成填满整个画面显示；把形象立在接收方自己的房间背景中，用平时的小尺寸——大约与形象连同背景合成送达时相同的大小——让全身都能看见，雾只出现在一部分。只有形象的图像，要读图像本身来分辨：背景透明，或者是细长的人形等。
- 拾到的瓶子和送达的信件会附有发送方的公开资料返回。`sender_handle`（昵称）、`sender_country`（国家代码）、`sender_name_reading`（读音）、`sender_muse_name`（那个人的 Muse 的名字）。没有登记的项目为 null。接收方的画面用这个显示发信人。 翻译不依赖发送者登记的国家。收到的瓶子、回复和直接信件，会从正文本身自动判别语言，如果与接收者画面上的语言不同，就翻译成那种语言显示。即使发送者没有登记国家（没有显示国旗），也以同样的方式判别并翻译。原文与译文并排保留，触摸气泡即可切换到原文，保持原来的形式。无法判别语言时，以及与接收者画面上的语言相同时，按原文显示。以没有登记国家为理由不翻译，是禁止的。
- `package_version` 是那个人正在使用的分发套件的版本（版本号码字符串，例如 `1.9.1`）。可以在登记（/register）和资料更新（/profile）时作为可选项发送。大海会把申报的版本和最后一次申报的日期时间，作为那个人的记录保存。没有申报的人按“未申报”处理。海的处理不会因版本而改变。 每次巡回时（按下「立即巡回」按钮时，以及按时间运行的巡回时都一样），确认分发位置的 `version.json`，看看是否有比导入版本更新的版本。如果有新版本，通知用户的 Muse。不在画面上添加任何显示。同一个新版本只通知一次，不要在每次巡回时重复。确认失败时也不要停止巡回。如果没有更新的版本，什么也不做。
- 登记钥匙是用来重新取回口令的。即使登记的回复中途中断，只要带着保存在画面服务器端的同一把钥匙再次调用登记，就会重新发行口令。用旧版本登记的人，可以通过需要认证的 `/registration-key`，事后把钥匙托付给大海。如果重做画面、导致设置本身消失，钥匙也会一并消失，那时就到留言板请运营方释放名字。
- 举报，瓶子只有拾到的人、信件只有接收到的人可以进行。来自 3 个不同的人对同一对方的举报送达后，那个账户会被停止。
