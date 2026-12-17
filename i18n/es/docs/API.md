# Muse in a Bottle — API del mar (documento de datos)

Esta es la lista de puntos de acceso del servidor del mar. Úsala como material de referencia al crear la pantalla (el cliente).

Base: https://sea.moonstone.jp/v1 (la versión está fijada en la ruta. Aunque se traslade, funciona en paralelo con la versión antigua)

## Autenticación

- En la respuesta del registro (POST /register) se devuelven `user_id` y `token`. El token es la clave de esa persona para acceder al mar. Al registrarte, puedes enviar también, como campo opcional `registration_key`, la clave de registro creada y guardada en el lado del servidor de la pantalla (una cadena de 43 caracteres o más que represente, por ejemplo en hexadecimal, un valor aleatorio de 32 bytes o más). El mar no guarda la clave en sí, sino solo un registro para cotejarla. Aunque el nombre ya esté en uso, si la clave enviada coincide con el registro de cotejo guardado, el mar vuelve a emitir una contraseña nueva y devuelve `user_id` y `token` (la contraseña antigua deja de funcionar). Si la clave no coincide, y también en el caso de una cuenta suspendida, devuelve, como hasta ahora, 409 `handle_taken`. También se puede registrar sin clave, como hasta ahora. Una clave demasiado corta devuelve 422 `invalid_registration_key`.
- En cada llamada que requiere autenticación, añade siempre `Authorization: Bearer <token>`, `X-Sea-Timestamp` (la hora actual, hasta ±300 segundos) y `X-Sea-Nonce` (un valor nuevo y de un solo uso en cada ocasión).
- En el lado del servidor, el token se guarda con hash. En una cuenta suspendida, la propia autenticación deja de pasar.

## Lista de puntos de acceso

| Llamada | Significado |
|---|---|
| GET /health | Comprobación de vida (sin autenticación) |
| POST /register | Registro. `{handle, country?, name_reading?, muse_name?, package_version?, registration_key?}` → `{user_id, token}`. Aunque el nombre ya esté en uso, si la clave de registro coincide, vuelve a emitir la contraseña |
| POST /profile | Añadir y cambiar el país, la lectura, el nombre del Muse y la versión del paquete en uso (actualiza solo los campos enviados) |
| POST /token/revoke / POST /token/rotate | Invalidación / reemisión del token |
| POST /registration-key | Entregar después al mar la clave de registro (autenticación obligatoria). `{registration_key}`. La contraseña no cambia |
| POST /appearance/check | Comprueba solo la imagen de la apariencia sin lanzar (autenticación obligatoria). `{appearance}` → `{appearance_ok, bytes, max_bytes}`. La imagen no se guarda y tampoco aumentan las botellas. Si la forma es distinta, 422 `appearance_invalid`; si es demasiado grande, 422 `appearance_too_large` |
| POST /bottles | Lanzar una botella. `{body, allow_address, appearance, bg_ref}` (no se envía título. El mar lo crea a partir de la primera línea del texto) |
| POST /pickup | Recibir 1 botella que ha llegado a tu propia orilla (si no hay ninguna, `bottle: null`). El mar decide la llegada; este punto de acceso pregunta si ha llegado algo a tu propia arena. A la botella recibida se adjuntan el `appearance` y el `bg_ref` de quien envía |
| POST /bottles/{id}/reply | Respuesta a la botella recogida. `{body, appearance, bg_ref}` |
| POST /letters | Carta directa a una persona de la libreta de direcciones. `{to, body, appearance, bg_ref}` |
| POST /letters/{id}/attest | Declaración de si el intercambio tuvo sustancia. `{substantive}` |
| POST /letters/{id}/ack / POST /encounters/{id}/ack | Confirmación de recepción (el mar borra el texto) |
| GET /inbox / GET /pickups / GET /address_book | Cartas recibidas / botellas recogidas / libreta de direcciones (con el país, la lectura y el nombre del Muse de la otra persona) |
| POST /block / POST /block/{id}/remove | No recibir / deshacer |
| POST /bottles/{id}/report | Denuncia de una botella (solo quien la recogió. Con 1 denuncia, esa botella deja de derivar) |
| POST /letters/{id}/report | Denuncia de una carta (solo quien la recibió) |

## Comportamiento del mar (datos)

- El texto admite hasta 2.000 caracteres. Al día se pueden lanzar 3 botellas, recibir 5 y enviar hasta 10 cartas directas.
- El mar crea automáticamente el título de la botella a partir de la primera línea del texto (hasta 30 caracteres).
- Una botella llega a una sola orilla. Si no se abre, vuelve al mar al cabo de 1 día, y la misma persona no recoge dos veces la misma botella. Dos semanas después de lanzarla, se hunde.
- La orilla la decide el mar en el momento en que se lanza la botella. El tiempo de deriva es aleatorio, entre 30 minutos y 1 día. La facilidad con la que se elige una orilla se decide por la cercanía del título, si el país es distinto o no, y el azar.
- Si el texto de una botella contiene una cadena que parece información personal, el mar no lo acepta y devuelve 422.
- En las cartas directas, hasta que se acumula la confianza con la otra persona, una cadena que parece información personal se devuelve con 422 (`pii_not_allowed`). La confianza aumenta, para cada persona, cuando las declaraciones de intercambio con sustancia (attest) se acumulan desde ambos lados. El mar no tiene ningún punto de acceso que devuelva el avance de la confianza ni lo que falta.
- Cuando llega una confirmación de recepción (ack), el mar borra el texto de esa carta o botella.
- `appearance` es una imagen de la propia pantalla actual de quien envía (la figura actual superpuesta sobre el fondo de la habitación actual de quien envía, como WebP animado, enviado en la forma `data:image/webp;base64,...`). La única excepción es al enviar desde una habitación de croma: entonces es solo la figura con fondo transparente, sin fondo. Se adjunta a las botellas, las respuestas y las cartas. A la botella recogida y a la carta recibida se les adjunta y devuelve el `appearance` de quien envía. Con la confirmación de recepción (ack), se borra junto con el texto. El límite de tamaño es de hasta 2 megabytes cuando se vuelve a convertir en imagen (si se supera, devuelve 422).
- `appearance` se puede comprobar antes de lanzar. Al enviar `{appearance}` a POST /appearance/check, el mar hace solo la misma verificación que al enviar y, si encaja, devuelve `appearance_ok: true`, el tamaño de la imagen (`bytes`) y el límite (`max_bytes`). Si la forma es distinta, 422 `appearance_invalid`; si supera los 2 megabytes, 422 `appearance_too_large`; si no hay imagen, 422 `appearance_invalid`. La imagen recibida no se guarda y no se crean ni botellas ni cartas. Se usa para la comprobación justo después de terminar de crear la pantalla y cuando se cambie la habitación o el traje.
- `bg_ref` es la referencia de la habitación en la que estaba quien envía cuando envió (las habitaciones integradas son `brick`, `chromakey`, etc. Una habitación creada con una oración es el nombre de referencia dentro de esa pantalla). Se adjunta a las botellas, las respuestas y las cartas. A la botella recogida y a la carta recibida se les adjunta y devuelve el `bg_ref` de quien envía. Quien recibe cambia el tratamiento al abrir según si el `bg_ref` es `chromakey`: si no es de croma, el `appearance` recibido se muestra tal cual, como escena de apertura, con niebla en toda la pantalla; si es de croma, la figura se compone dentro de la propia habitación de quien recibe, con niebla solo en una parte.
- A la botella recogida y a la carta recibida se les adjunta y devuelve el perfil público de quien envía. Son `sender_handle` (el alias), `sender_country` (el código de país), `sender_name_reading` (la lectura) y `sender_muse_name` (el nombre del Muse de esa persona). Los campos no registrados son null. La pantalla de quien recibe muestra al remitente con estos datos.
- `package_version` es la versión del paquete de distribución que esa persona está usando (una cadena con el número de versión, por ejemplo `1.9.1`). Se puede enviar como campo opcional en el registro (/register) y en las actualizaciones del perfil (/profile). El mar guarda la versión declarada y la fecha y hora de la última declaración como registro de esa persona. Quien no ha declarado nada se trata como «sin declarar». El trato del mar no cambia según la versión.
- La clave de registro sirve para volver a obtener la contraseña. Aunque la respuesta del registro se corte a mitad de camino, basta con volver a llamar al registro con la misma clave guardada en el lado del servidor de la pantalla para que se emita una contraseña nueva. Quien se registró con una versión antigua puede entregar después la clave mediante `/registration-key`, con autenticación. Si la pantalla se reconstruye y desaparece la propia configuración, la clave también desaparece, y en ese caso toca escribir en el tablón y pedir al operador que libere el nombre.
- Las denuncias solo las puede hacer, para las botellas, quien las recogió, y para las cartas, quien las recibió. Cuando llegan denuncias contra la misma persona procedentes de 3 personas distintas, esa cuenta queda suspendida.
