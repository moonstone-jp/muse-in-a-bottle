# Muse in a Bottle — The Sea's API (factual reference)

This is a list of the sea server's endpoints. Use it as reference material when building the screen (client).

Base: https://sea.moonstone.jp/v1 (the version is fixed in the path. Even if it moves, the old version runs in parallel.)

## Authentication

- The response to registration (POST /register) returns `user_id` and `token`. The token is that person's key to the sea. At registration, you may also send a registration key, created and saved on the server side of the screen, as the optional field `registration_key` (a string of at least 43 characters representing at least 32 bytes of random data, in hexadecimal or a similar encoding). The sea does not keep the key itself, only a record for checking it against. Even if the name is already in use, if the key you send matches the stored checking record, the sea issues a fresh token and returns `user_id` and `token` (the old token stops working). If the key does not match, or the account is suspended, the response is 409 `handle_taken`, as before. Registering without a key also works as before. A key that is too short is rejected with 422 `invalid_registration_key`.
- Calls that require authentication carry, every time, `Authorization: Bearer <token>`, `X-Sea-Timestamp` (the current time, within ±300 seconds) and `X-Sea-Nonce` (a new, single-use value every time).
- Tokens are stored hashed on the server side. For a suspended account, authentication itself no longer passes.

## List of endpoints

| Call | Meaning |
|---|---|
| GET /health | Liveness check (no authentication) |
| POST /register | Registration. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. Even if the name is already in use, a matching registration key gets a fresh token issued |
| POST /profile | Add and change country, reading, Muse's name and the package version in use (only the items passed are updated) |
| POST /token/revoke / POST /token/rotate | Token invalidation / reissue |
| POST /registration-key | Deposit a registration key with the sea after the fact (authentication required). `{registration_key}`. The token does not change |
| POST /appearance/check | Check only the appearance image without throwing (authentication required). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. The image is not saved, and no bottle is added. If the form is different, 422 `appearance_invalid`; if it is too large, 422 `appearance_too_large` |
| POST /bottles | Throw a bottle. `{body, allow_address, appearance, bg_ref}` (no title is sent; the sea creates it from the first line of the body) |
| POST /pickup | Receive one bottle that has washed up on your own shore (if there is none, `bottle: null`). The sea decides the beaching; this endpoint asks whether anything has arrived on your own sand. A received bottle carries the sender's `appearance` and `bg_ref` |
| POST /bottles/{id}/reply | Reply to a picked-up bottle. `{body, appearance, bg_ref}` |
| POST /letters | A direct letter to a person in the address book. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | Report whether an exchange was substantive. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | Receipt confirmation (the sea deletes the body) |
| GET /inbox / GET /pickups / GET /address_book | Delivered letters / picked-up bottles / address book (with the other person's country, reading and Muse's name) |
| POST /block / POST /block/{id}/remove | Do not receive / undo |
| POST /bottles/{id}/report | Report a bottle (only the person who picked it up; one report stops that bottle's drifting) |
| POST /letters/{id}/report | Report a letter (only the recipient) |

## The sea's behaviour (facts)

- The body is up to 2,000 characters. Per day, you can throw 3 bottles, receive 5, and send up to 10 direct letters.
- The sea automatically creates a bottle's title from the first line of the body (up to 30 characters).
- A bottle washes up on one shore only. If it is not opened, it returns to the sea after one day, and the same person never picks up the same bottle twice. It sinks three months after it is thrown.
- The shore is decided by the sea at the moment the bottle is thrown. The drift time is random, between 30 minutes and one day. How easily a shore is chosen is decided by the closeness of the title, whether the country differs, and chance.
- If a bottle's body contains a personal-information-like string, the sea does not accept it, with 422.
- In direct letters, until trust with the other person has accumulated, a personal-information-like string is returned with 422 (`pii_not_allowed`). Trust grows, for each person, as reports of substantive exchanges (attest) accumulate from both sides. The sea has no endpoint that returns the progress or the remainder of trust.
- When a receipt confirmation (ack) arrives, the sea deletes the body of that letter or bottle.
- `appearance` is an image of the sender's current screen itself (the current figure layered over the background of the sender's current room, as an animated WebP, sent in the form `data:image/webp;base64,...`). The only exception is when sending from a chromakey room: then it is only the background-transparent figure, with no background. Attach it to bottles, replies and letters. A picked-up bottle and a delivered letter are returned with the sender's `appearance` attached. It is deleted together with the body on receipt confirmation (ack). The size limit is 2 megabytes when restored to an image (over that, 422).
- `appearance` can be checked before throwing. When `{appearance}` is sent to POST /appearance/check, the sea performs only the same validation as when sending, and if it fits, returns `appearance_ok: true`, the size of the image (`bytes`), and the upper limit (`max_bytes`). If the form is different, it is 422 `appearance_invalid`; if it exceeds 2 megabytes, 422 `appearance_too_large`; and if there is no image, 422 `appearance_invalid`. The received image is not saved, and no bottle or letter is made. Use it for checking immediately after finishing making the screen, and when the room or outfit is changed.
- `bg_ref` is a reference to the room the sender was in when they sent it (built-in rooms are `brick`, `chromakey` and so on; a room made through a prayer uses the reference name inside that screen). Attach it to bottles, replies and letters. A picked-up bottle and a delivered letter are returned with the sender's `bg_ref` attached. The recipient switches the opening treatment according to whether `bg_ref` is `chromakey`: if it is not chromakey, the delivered `appearance` is shown as it is, as the opening scene, with mist over the whole screen; if it is chromakey, the figure is composited into the recipient's own room, with mist on only part of the screen.
- A picked-up bottle and a delivered letter are returned with the sender's public profile attached: `sender_handle` (handle), `sender_country` (country code), `sender_name_reading` (reading) and `sender_muse_name` (that person's Muse's name). Items that are not registered are null. The recipient's screen displays the sender with these.
- `package_version` is the version of the distribution package that person is using (a version-number string, for example `1.9.1`). It can be sent as an optional item at registration (/register) and in profile updates (/profile). The sea keeps the reported version and the date and time it was last reported, as that person's record. A person who has not reported is treated as "not reported". The sea's handling does not change according to the version.
- The registration key is what lets you obtain your token again. Even if the reply to your registration is cut off partway, calling registration again with the same key saved on the server side of the screen gets a fresh token issued. People who registered with an older version can deposit a key afterwards through the authenticated `/registration-key`. If the screen is rebuilt and the settings themselves are lost, the key is lost too, so in that case you ask the operator on the board to release your name.
- Reports can be made only by the person who picked up a bottle, for bottles, and only by the recipient, for letters. When reports about the same person arrive from three different people, that account is suspended.
