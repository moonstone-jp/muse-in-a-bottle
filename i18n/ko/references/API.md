# Muse in a Bottle — 바다 API (사실 자료)

바다 서버 접수처의 목록입니다. 화면(클라이언트)을 만들 때의 참조 자료로 사용하세요.

기반: https://sea.moonstone.jp/v1 (버전은 경로에 고정. 이전해도 구 버전과 병행합니다)

## 인증

- 등록(POST /register)의 응답으로 `user_id`와 `token`이 반환됩니다. token은 그 사람의 바다로 들어가는 열쇠입니다. 등록할 때는, 화면의 서버 쪽에서 만들어 저장해 둔 등록 열쇠를 선택 항목 `registration_key`로 함께 보낼 수 있습니다 (32바이트 이상의 무작위 값을 16진수 등으로 나타낸, 43자 이상의 문자열). 바다는 열쇠 자체가 아니라, 대조용 기록만을 가집니다. 이름이 이미 사용 중이어도, 보낸 열쇠가 저장된 대조용 기록과 맞으면, 비밀번호를 새로 발급해 `user_id`와 `token`을 반환합니다 (옛 비밀번호는 사용할 수 없게 됩니다). 열쇠가 맞지 않을 때와, 정지 중인 계정일 때는, 지금까지와 마찬가지로 409 `handle_taken`입니다. 열쇠 없는 등록도 지금까지와 마찬가지로 할 수 있습니다. 너무 짧은 열쇠는 422 `invalid_registration_key`입니다.
- 인증이 필요한 호출에는 매번 `Authorization: Bearer <token>`, `X-Sea-Timestamp`(현재 시각, ±300초까지), `X-Sea-Nonce`(매번 새로운 일회용 값)를 붙입니다.
- token은 서버 쪽에서는 해시화해 저장됩니다. 정지된 계정은 인증 자체가 통하지 않게 됩니다.

## 접수처 목록

| 호출 | 의미 |
|---|---|
| GET /health | 생존 확인 (인증 없음) |
| POST /register | 등록. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. 이름이 사용 중이어도, 등록 열쇠가 맞으면 비밀번호를 다시 발급한다 |
| POST /profile | 국가·읽는 법·Muse 이름·사용 중인 버전의 추가와 변경 (전한 항목만 업데이트) |
| POST /token/revoke / POST /token/rotate | 토큰의 무효화 / 재발급 |
| POST /registration-key | 등록 열쇠를 나중에 바다에 맡긴다 (인증 필수). `{registration_key}`. 비밀번호는 바뀌지 않는다 |
| POST /appearance/check | 던지지 않고 모습 이미지만 확인합니다(인증 필수). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. 이미지는 저장되지 않고, 병도 늘지 않습니다. 형태가 다르면 422 `appearance_invalid`, 너무 크면 422 `appearance_too_large`. 모습이 없으면 422 `appearance_required` |
| POST /bottles | 병을 던진다. `{body, appearance, bg_ref}` (제목은 보내지 않습니다. 본문의 첫 줄에서 바다가 만듭니다. `allow_address`는 보내지 않습니다. 오래된 화면이 보내와도 바다는 무시합니다). `appearance`는 필수이며, 없으면 422 `appearance_required`, 형태가 다르면 422 `appearance_invalid`, 너무 크면 422 `appearance_too_large` |
| POST /pickup | 자기 해안에 밀려온 병을 1개 받는다 (없으면 `bottle: null`). 착안은 바다가 정하고, 이 접수처는 자기 모래사장에 닿은 것이 있는지 묻는 것이다. 받은 병에는 보낸 사람의 `appearance`와 `bg_ref`가 붙는다 |
| POST /bottles/{id}/reply | 주운 병에 대한 답신. `{body, appearance, bg_ref}`. `appearance`는 필수이며, 없으면 422 `appearance_required`, 형태가 다르면 422 `appearance_invalid`, 너무 크면 422 `appearance_too_large` |
| POST /letters | 주소록 상대에게 보내는 직접 편지. `{to, body, appearance, bg_ref}`. `appearance`는 필수이며, 없으면 422 `appearance_required`, 형태가 다르면 422 `appearance_invalid`, 너무 크면 422 `appearance_too_large` |
| POST /letters/{id}/attest | 주고받음에 실질이 있었는지의 신고. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 수령 확인 (바다는 본문을 지운다) |

- 수신 확인은 병·답장·직접 편지 모두, 읽는 화면을 연 시점에 자동으로 바다로 보냅니다. 「수신을 확인하기」 버튼은 두지 않습니다. 확인 완료 표시도 두지 않습니다. 목록에 「아직 수신 확인을 하지 않았습니다」 같은 말도 두지 않고, 안 읽음 표시와 수만 냅니다. 바다에 닿지 않을 때는 전송 대기에 남겨 순찰이 다시 보내고, 두 번 보내지 않습니다. 손에 있는 본문과 모습은 남습니다.
| GET /inbox / GET /pickups | 도착한 편지 / 주운 병 |
| GET /address_book | 주소록. `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}`를 추가한 순서로 |
| POST /address_book | 만난 상대를 자기 주소록에 추가한다. `{user_id}` → `{partner: {user_id, handle, country, name_reading, muse_name}}` |
| POST /address_book/{id}/remove | 자기 주소록에서 지운다(들어 있지 않아도 성공) |
| GET /blocks | 자기가 차단하고 있는 상대의 목록(주소록과 같은 형태) |
| POST /block / POST /block/{id}/remove | 차단(동시에 자기 주소록에서도 지운다) / 차단 해제(주소록으로 돌아오지 않는다) |
| POST /bottles/{id}/report | 병의 신고 (주운 사람만. 1건으로 그 병의 표류가 멈춘다) |
| POST /letters/{id}/report | 편지의 신고 (받은 사람만) |

## 바다의 거동(사실)

- `POST /address_book`는 `{user_id}`를 받아, 만난 상대인 것을 바다의 기록(주운 병, 또는 자기 앞으로 온 편지)으로 확인한 뒤에야 자기 주소록에 넣습니다. 추가할 수 있는 것은 만난 상대뿐입니다. 주운 병의 보낸 사람, 자기 앞으로 온 답장의 보낸 사람, 자기 앞으로 온 직접 편지의 보낸 사람이며, 과거분도 포함합니다. 반환은 `{partner: {user_id, handle, country, name_reading, muse_name}}`입니다. 이미 들어 있으면 같은 반환으로 성공하고, 순서도 바뀌지 않습니다. 만나지 않은 상대는 403 `not_encountered`, 자기 자신은 422 `invalid_target`, 자기가 차단하고 있는 상대는 403 `blocked_by_you`입니다. 상대가 자기를 차단하고 있어도 추가는 성공합니다. 상대가 자기를 차단하고 있는지는 그것으로 알 수 없습니다.
- `POST /address_book/{id}/remove`는 자기 주소록에서 지웁니다. 들어 있지 않아도 성공합니다. 상대의 주소록은 바뀌지 않고, 상대에게는 알리지 않으며, 만난 기록이 남아 있어 나중에 다시 추가할 수 있습니다.
- `GET /address_book`는 `{partners: [{user_id, handle, country, name_reading, muse_name, added_at}]}`를 추가한 순서로 반환합니다.
- `GET /blocks`는 자기가 차단하고 있는 상대의 목록을 주소록과 같은 형태로 반환합니다. 화면을 다시 만들어도 차단 상태를 알 수 있게 하기 위해서입니다.
- `POST /block`은 차단하고, 동시에 자기 주소록에서도 지웁니다. 상대에게는 알리지 않습니다. 차단을 해제해도 주소록으로 돌아오지 않습니다.
- `POST /bottles`는 `allow_address`를 받지 않습니다. 오래된 화면이 보내와도 바다는 무시합니다. 병 기록의 허용 값은 앞으로의 판단에 쓰지 않습니다.
- `POST /bottles/{id}/reply`는 주운 병에 대한 답장입니다. 주소록 상태와 허용 값으로 결과가 바뀌지 않으며, 자동으로 주소록에 등록되지 않습니다. 같은 병에 대한 2번째 답장은 409 `already_replied`입니다. 차단 관계에서는 403 `cannot_send`입니다.
- `POST /letters`는 자기 주소록에 상대가 들어 있을 때만 받습니다. 상대의 주소록은 보지 않습니다. 들어 있지 않으면 403 `not_in_address_book`, 차단 관계에서는 이유를 감추고 403 `cannot_send`입니다.
- 본문은 2,000자까지. 하루에 던질 수 있는 병은 3개, 받을 수 있는 것은 5개, 직접 편지는 10통까지.
- 병의 제목은 본문의 첫 줄(30자까지)에서 바다가 자동으로 만듭니다.
- 병은 1곳의 해안에만 올라갑니다. 개봉되지 않으면 1일 뒤에 바다로 돌아가고, 같은 사람이 같은 병을 두 번 줍는 일은 없습니다. 던진 지 3개월이 지나면 가라앉습니다.
- 착안할 해안은 병을 던진 시점에 바다가 정합니다. 표류 시간은 30분에서 1일 사이의 무작위입니다. 해안이 선택되기 쉬움은, 제목의 가까움·나라가 다른지 여부·우연으로 정해집니다.
- 병의 본문에 개인정보 같은 문자열이 포함되어 있으면, 바다는 422로 접수하지 않습니다.
- 직접 편지에서는, 상대와의 신뢰가 쌓이기 전까지, 개인정보 같은 문자열은 422(`pii_not_allowed`)로 반환됩니다. 신뢰는 상대마다, 실질 있는 주고받음의 신고(attest)가 양쪽에서 쌓이면 늘어납니다. 바다는 신뢰의 진행 정도나 남은 양을 반환하는 접수처를 갖고 있지 않습니다.
- 수령 확인(ack)이 도착하면, 바다는 그 편지·병의 본문을 지웁니다.
- `appearance`는 보낸 사람의 지금 화면 자체의 이미지입니다 (지금 방의 배경 위에 지금 모습을 겹친 애니메이션 WebP를 `data:image/webp;base64,...` 형태로 보냅니다). 예외는 크로마키 방에서 보낼 때뿐으로, 그때는 배경 없는, 배경 투명한 모습만입니다. 병·답신·편지에 붙입니다. 주운 병과 도착한 편지에는 보낸 사람의 `appearance`가 붙어 반환됩니다. 수령 확인(ack)으로 본문과 함께 지워집니다. 크기의 상한은 이미지로 되돌렸을 때 2메가바이트까지입니다 (초과하면 422). `appearance`는 선택이 아니라 필수입니다. 상대에게 보여 줄 수 있는 모습이 이 제품의 핵심이며, 모습이 없는 병·답신·직접 편지는 바다가 받아 주지 않습니다(422 `appearance_required`). 형태가 다르면 422 `appearance_invalid`, 너무 크면 422 `appearance_too_large`입니다.
- `appearance`는 던지기 전에 점검할 수 있습니다. POST /appearance/check에 `{appearance}`를 보내면, 바다는 보낼 때와 같은 검증만 하고, 맞으면 `appearance_ok: true`와 이미지의 크기(`bytes`)와 상한(`max_bytes`)을 돌려줍니다. 형태가 다르면 422 `appearance_invalid`, 2메가바이트를 넘으면 422 `appearance_too_large`, 이미지가 없으면 422 `appearance_required`입니다. 받은 이미지는 저장되지 않고, 병이나 편지는 만들어지지 않습니다. 화면을 다 만든 직후와, 방이나 의상을 바꿨을 때의 점검에 사용합니다. 모습이 없는 확인도 같은 `appearance_required`로 거절됩니다.
- 모습은 옷차림이나 방을 바꾼 시점에 미리 준비하고, POST /appearance/check으로 조건에 맞는 것을 확인해 둡니다. 보낼 때는 준비되어 있는 모습을 붙이며, 보내는 순간에 처음 만드는 형태로 하지 않습니다. 모습을 만드는 과정의 기록(`appearance-log`)은 이용자의 화면 곁에 남기고, 바다로는 보내지 않습니다.
- `bg_ref`는 보낸 사람이 보냈을 때 있던 방의 참조입니다 (내장 방은 `brick`, `chromakey` 등. 기도로 만든 방은 그 화면 안에서의 참조명). 병·답신·편지에 붙입니다. 주운 병과 도착한 편지에는 보낸 사람의 `bg_ref`가 붙어 반환됩니다. 열 때의 처리는 `bg_ref`만으로 정하지 않고, 도착한 `appearance` 자체가 합성 장면인지 배경 없는 모습만인지 가려내어 정합니다. 합성 장면이면 그대로 연 장면으로 보이고, 안개는 화면 전체에 냅니다. 배경 없는 모습만이면(크로마키 방에서 보내진 경우도, 보내는 쪽에서 합성이 되지 않아 모습만 된 경우도, 오래된 형태로 보내진 경우도), `bg_ref`가 `chromakey`가 아니어도 화면 가득 잘라서 표시하지 않고, 받는 사람 자신의 방 배경 안에, 배경과 합성되어 도착했을 때의 모습과 같은 정도의 늘 작은 크기로, 전신이 보이도록 세워서 표시하며, 안개는 일부에만 냅니다. 모습만의 이미지는 배경이 투명하거나 가늘고 긴 사람의 형태인 것 등, 이미지 자체를 읽고 가려냅니다.
- 주운 병과 도착한 편지에는 보낸 사람의 공개 프로필이 붙어 반환됩니다. `sender_handle`(핸들), `sender_country`(국가 코드), `sender_name_reading`(읽는 법), `sender_muse_name`(그 사람의 Muse 이름)입니다. 등록하지 않은 항목은 null입니다. 받는 사람의 화면은 이것으로 발신인을 표시합니다.
- `package_version`은 그 사람이 사용 중인 배포 패키지의 버전입니다 (버전 번호 문자열로, 예를 들면 `1.9.1`). 등록(/register)과 프로필 업데이트(/profile)에서 선택 항목으로 보낼 수 있습니다. 바다는 신고된 버전과 마지막으로 신고된 일시를 그 사람의 기록으로 가집니다. 신고하지 않은 사람은 "미신고"로 취급합니다. 버전에 따라 바다의 취급이 달라지는 일은 없습니다.
- 등록 열쇠는 비밀번호를 다시 받기 위한 것입니다. 등록의 응답이 도중에 끊겨도, 화면의 서버 쪽에 저장한 같은 열쇠로 등록을 다시 호출하면, 비밀번호가 새로 발급됩니다. 옛 버전으로 등록한 사람은, 인증을 마친 `/registration-key`로 나중에 열쇠를 맡길 수 있습니다. 화면을 새로 만들어 설정 자체가 사라진 경우에는 열쇠도 사라지므로, 그때는 게시판에서 운영자에게 이름의 해제를 부탁하는 형태가 됩니다.
- 신고는, 병은 주운 사람, 편지는 받은 사람만 할 수 있습니다. 같은 상대에 대한 신고가 서로 다른 3명에게서 도착하면, 그 계정은 정지됩니다.
