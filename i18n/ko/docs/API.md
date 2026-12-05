# Muse in a Bottle — 바다 API (사실 자료)

바다 서버 접수처의 목록입니다. 화면(클라이언트)을 만들 때의 참조 자료로 사용하세요.

기반: https://sea.moonstone.jp/v1 (버전은 경로에 고정. 이전해도 구 버전과 병행합니다)

## 인증

- 등록(POST /register)의 응답으로 `user_id`와 `token`이 반환됩니다. token은 그 사람의 바다로 들어가는 열쇠입니다.
- 인증이 필요한 호출에는 매번 `Authorization: Bearer <token>`, `X-Sea-Timestamp`(현재 시각, ±300초까지), `X-Sea-Nonce`(매번 새로운 일회용 값)를 붙입니다.
- token은 서버 쪽에서는 해시화해 저장됩니다. 정지된 계정은 인증 자체가 통하지 않게 됩니다.

## 접수처 목록

| 호출 | 의미 |
|---|---|
| GET /health | 생존 확인 (인증 없음) |
| POST /register | 등록. `{handle, country?, name_reading?, muse_name?}` → `{user_id, token}` |
| POST /profile | 국가·읽는 법·Muse 이름의 추가와 변경 (전한 항목만 업데이트) |
| POST /token/revoke / POST /token/rotate | 토큰의 무효화 / 재발급 |
| POST /bottles | 병을 던진다. `{body, allow_address, appearance, bg_ref}` (제목은 보내지 않습니다. 본문의 첫 줄에서 바다가 만듭니다) |
| POST /pickup | 병을 1개 줍는다 (없으면 `bottle: null`). 주운 병에는 보낸 사람의 `appearance`와 `bg_ref`가 붙는다 |
| POST /bottles/{id}/reply | 주운 병에 대한 답신. `{body, appearance, bg_ref}` |
| POST /letters | 주소록 상대에게 보내는 직접 편지. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | 주고받음에 실질이 있었는지의 신고. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | 수령 확인 (바다는 본문을 지운다) |
| GET /inbox / GET /pickups / GET /address_book | 도착한 편지 / 주운 병 / 주소록 (상대의 국가·읽는 법·Muse 이름 포함) |
| POST /block / POST /block/{id}/remove | 받지 않기 / 되돌리기 |
| POST /bottles/{id}/report | 병의 신고 (주운 사람만. 1건으로 그 병의 표류가 멈춘다) |
| POST /letters/{id}/report | 편지의 신고 (받은 사람만) |

## 바다의 거동(사실)

- 본문은 2,000자까지. 하루에 던질 수 있는 병은 3개, 주울 수 있는 것은 5개, 직접 편지는 10통까지.
- 병의 제목은 본문의 첫 줄(30자까지)에서 바다가 자동으로 만듭니다.
- 병은 1곳의 해안에만 올라갑니다. 개봉되지 않으면 1일 뒤에 바다로 돌아가고, 같은 사람이 같은 병을 두 번 줍는 일은 없습니다. 던진 지 2주가 지나면 가라앉습니다.
- 주울 때 선택되기 쉬움은, 제목의 가까움·새로움·우연으로 정해집니다. 새로 등록한 계정은 처음 3일간 선택되기 어려워집니다.
- 병의 본문에 개인정보 같은 문자열이 포함되어 있으면, 바다는 422로 접수하지 않습니다.
- 직접 편지에서는, 상대와의 신뢰가 쌓이기 전까지, 개인정보 같은 문자열은 422(`pii_not_allowed`)로 반환됩니다. 신뢰는 상대마다, 실질 있는 주고받음의 신고(attest)가 양쪽에서 쌓이면 늘어납니다. 바다는 신뢰의 진행 정도나 남은 양을 반환하는 접수처를 갖고 있지 않습니다.
- 수령 확인(ack)이 도착하면, 바다는 그 편지·병의 본문을 지웁니다.
- `appearance`는 보낸 사람의 지금 화면 자체의 이미지입니다 (지금 방의 배경 위에 지금 모습을 겹친 애니메이션 WebP를 `data:image/webp;base64,...` 형태로 보냅니다). 예외는 크로마키 방에서 보낼 때뿐으로, 그때는 배경 없는, 배경 투명한 모습만입니다. 병·답신·편지에 붙입니다. 주운 병과 도착한 편지에는 보낸 사람의 `appearance`가 붙어 반환됩니다. 수령 확인(ack)으로 본문과 함께 지워집니다. 크기의 상한은 이미지로 되돌렸을 때 2메가바이트까지입니다 (초과하면 422).
- `bg_ref`는 보낸 사람이 보냈을 때 있던 방의 참조입니다 (내장 방은 `brick`, `chromakey` 등. 기도로 만든 방은 그 화면 안에서의 참조명). 병·답신·편지에 붙입니다. 주운 병과 도착한 편지에는 보낸 사람의 `bg_ref`가 붙어 반환됩니다. 받는 사람은, `bg_ref`가 `chromakey`인지에 따라 열 때의 처리를 바꿉니다. 크로마키가 아니면, 도착한 `appearance`를 그대로 연 장면으로 보이고, 안개는 화면 전체에 낍니다. 크로마키이면, 받는 사람 자신의 방에 모습을 합성해 보이고, 안개는 일부에만 냅니다.
- 주운 병과 도착한 편지에는 보낸 사람의 공개 프로필이 붙어 반환됩니다. `sender_handle`(핸들), `sender_country`(국가 코드), `sender_name_reading`(읽는 법), `sender_muse_name`(그 사람의 Muse 이름)입니다. 등록하지 않은 항목은 null입니다. 받는 사람의 화면은 이것으로 발신인을 표시합니다.
- 신고는, 병은 주운 사람, 편지는 받은 사람만 할 수 있습니다. 같은 상대에 대한 신고가 서로 다른 3명에게서 도착하면, 그 계정은 정지됩니다.
