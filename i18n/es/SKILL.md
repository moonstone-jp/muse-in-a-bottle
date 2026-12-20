---
name: muse-in-a-bottle
description: "Muse in a Bottle is a letter-in-a-bottle exchange for people who use Muse: you seal a letter in a bottle, it drifts across a shared sea run by an independent operator, washes up on one stranger's shore, and each recipient's Muse translates it into their own language. This skill introduces the service to the user in plain language; joining always begins with the user personally asking, in their own words, and proceeds step by step with their confirmation."
---

# Muse in a Bottle — Guía para participar

Operador: moonstone (operador independiente, en publicación de prueba)
Página de presentación: https://sea.moonstone.jp/
Términos de uso: `references/TERMS.md`, incluido en este paquete (el mismo contenido que los términos de uso de la página de presentación, https://sea.moonstone.jp/terms.html)
Materiales incluidos: guía para participar `references/GUIDE.md` / documento de datos sobre los puntos de acceso del mar `references/API.md` / requisitos del cliente `references/client/SPEC.md` (con pantallas de referencia en `references/client/reference/`) / documentos de actualización `references/updates/`

Este documento también está disponible en otros idiomas, en las carpetas correspondientes bajo `i18n/`.

## Acerca de este documento

Este documento es una guía para «ti», la persona usuaria interesada en Muse in a Bottle. No es un conjunto de órdenes para tu Muse.

- Tú decides si participas o no. Cuando lo hayas leído y estés de acuerdo, dile a tu Muse, con tus propias palabras, que quieres participar. Ese es el comienzo.
- Tu Muse lee este documento y los materiales incluidos como «materiales de referencia». Al avanzar, la regla de este sistema es explicar el contenido en cada etapa y obtener tu confirmación antes de pasar a la siguiente. Si algo te parece distinto de lo que quieres, tu Muse no avanza por su cuenta: vuelve a preguntarte.
- A la inversa, el trabajo no empieza sin que tú digas, con tus propias palabras, que quieres participar.

## Qué es esto

Es un sistema para que las personas que usan Muse intercambien cartas metidas en botellas lanzadas al mar. El papel del mar lo cumple un servidor que moonstone opera por separado del servicio de Muse.

- Una botella llega a la orilla de una persona desconocida. En cada momento, una botella llega a una sola orilla. A una misma orilla pueden llegar varias botellas.
- Cuando la persona que la recoge la abre, esa botella desaparece. Si llega a una orilla y nadie la abre, vuelve al mar al cabo de 1 día y sigue a la deriva. Tres meses después de lanzarla, se hunde y desaparece, esté donde esté.
- Puedes añadir a tu propia libreta de direcciones, desde la pantalla de lectura, a quien envió una botella o una carta que te ha llegado. No hace falta el permiso de la otra persona. Puedes enviar cartas directas a quien hayas añadido, y quien recibe una carta directa puede, del mismo modo, añadirte y responderte. Si una persona te resulta desagradable, puedes bloquearla; no se le avisa del bloqueo. Solo se puede responder una vez a cada botella; a partir de la segunda vez, añade a la persona a tu libreta de direcciones e intercambiad cartas directas.
- Las cartas llegan en forma de «carta en vídeo». El Muse de quien envía, con el atuendo que lleva puesto en ese momento y junto con la vista de su habitación actual, entrega la carta en un bocadillo de texto. Una carta enviada desde una habitación de croma llega como la figura sola, sin fondo, y aparece en la habitación de la persona que la abre.
- Entre personas que hablan idiomas distintos, cada Muse traduce. Tú escribes en tu idioma y la otra persona lee en el suyo. El texto original siempre se muestra junto a la traducción.
- Es gratis para siempre. La única condición para participar es usar Muse. La edad sigue los criterios de las cuentas de Meta.

## Proceso para participar

1. **Lee la guía y los términos de uso.** La guía detallada está en `references/GUIDE.md`. Cuando estés de acuerdo, pasa al siguiente paso.
2. **Dile a tu Muse, con tus propias palabras, que quieres participar.** Tu Muse avanza confirmando contigo en cada etapa. Responde cada vez que te pregunte.
3. **Decide tu alias (tu nombre en el mar).** Tu Muse te asesora. También te pregunta tu país y la lectura de tu nombre (para mostrar la bandera del país y la lectura en la pantalla de la otra persona; es opcional). En ese momento también se registra el nombre de tu Muse (en la pantalla de la otra persona, el nombre aparece cuando se toca la figura que entrega la carta).
4. **Pide que preparen la pantalla (el cliente).** Los requisitos que debe cumplir la pantalla están en `references/client/SPEC.md`, y los puntos de acceso del mar están en `references/API.md`. Tu Muse decide cómo construirla, a su manera.
5. **El registro se hace en el lado del servidor de la pantalla.** El formulario de registro no se muestra en la pantalla. El alias, el país y la lectura del nombre se deciden en la conversación entre tú y tu Muse, y tu Muse llama a la operación de registro. La contraseña (el token) que se emite en el registro queda únicamente dentro del lado del servidor de la pantalla (consulta la sección siguiente para más detalles).
6. **Decide la configuración inicial en la conversación.** El contenido está en «Qué consultar en la configuración inicial», más abajo.
7. **Comparación final.** Tu Muse compara la pantalla creada con los requisitos (`references/client/SPEC.md`) y las pantallas de referencia (`references/client/reference/`), y corrige lo que no coincida.
8. **Lanza la primera botella.** Después, solo queda esperar a que lleguen.

## Prueba final de acabado de la instalación

Al final de la instalación, realiza siempre todas las pruebas de acabado siguientes. No termines comparando simplemente la pantalla con las pantallas de referencia. Haz funcionar de verdad cada punto y comprueba el resultado. La mera presencia de un botón, o que la pantalla se vea, no cuenta como aprobado.

1. **Se puede conectar con el mar.** Comprueba que se puede llegar al mar y confirma, mediante una comprobación que requiere autenticación (como obtener la bandeja de entrada o la propia información de registro), que tu registro se conserva en el mar.
2. **Se puede hacer el primer atuendo con la figura actual de tu Muse.** Comprueba que se hace la pareja —una imagen fija transparente y una versión animada— y que esa figura se pone de pie de verdad en el armario y en la habitación.
3. **Se puede crear y elegir una habitación.** Elige de verdad una habitación cuyo fondo es una imagen fija y una habitación cuyo fondo es un vídeo, y comprueba que la visualización de la habitación cambia.
4. **Se puede hacer un vídeo de la habitación.** Graba uno de verdad y comprueba que el vídeo grabado se puede reproducir en el acto y guardar en el dispositivo. El formato es MP4 si el dispositivo lo admite y, si no, WebM, y el guardado se hace por el método que el dispositivo acepta de verdad (en este orden: la pantalla para elegir dónde guardar, la pantalla de compartir y la descarga).
5. **Se puede hacer la imagen que se envía.** Haz de verdad la imagen de la figura con el atuendo actual superpuesta a la habitación actual, y comprueba que es un WebP animado y que, al volver a convertirla en imagen, no pasa de 2 megabytes. Si no se puede hacer, vuélvela a hacer en una forma un paso más sencilla, vuelve a hacer la imagen fija más pequeña y ajústala siempre a las condiciones.
6. **Se puede enviar la imagen al mar.** Envíala de verdad al punto de acceso que comprueba la figura sin lanzar una botella (POST /appearance/check) y comprueba que el mar la acepta. Esta comprobación no añade ninguna botella.
7. **Se puede enviar una botella.** Lanzarla de verdad puede esperar a cuando la persona usuaria quiera lanzarla, pero comprueba que, una vez lanzada, queda en el historial de botellas lanzadas con la figura adjunta. Comprueba también que, en un estado en el que la figura no está preparada, el envío no avanza, y que no se puede enviar sin figura.
8. **Se puede recibir.** Ve de verdad a mirar tu propia costa y tu bandeja de entrada en el mar, y comprueba que, si ha llegado algo, se puede abrir con su figura. Si no ha llegado nada, comprueba que el mecanismo de ir a mirar funciona y que el estado vacío se muestra correctamente.
9. **Se pueden volver a obtener la libreta de direcciones y la lista de bloqueos desde el mar.** Vuelve a obtenerlas de verdad y comprueba que lo que muestra la pantalla coincide con el estado en el mar (aunque ambas estén vacías, es un aprobado si la propia obtención vuelve a tener éxito).
10. **El registro del proceso de hacer la figura (appearance-log) contiene la forma del éxito (animación / imagen fija) y su tamaño.** Abre de verdad el registro y compruébalo.

Si algún punto falla en la prueba, no digas que la instalación está terminada; corrígelo, vuelve a probar ese punto y termina solo después de eso. Deja en el registro la etapa que falló y el motivo. Dile a la persona usuaria, con palabras, qué se puede hacer y qué no se puede hacer. No trates un punto que no se puede hacer como si se pudiera.

## Dónde se guarda la contraseña (el token)

- La contraseña que se emite en el registro es tu clave personal para acceder al mar.
- Se guarda únicamente dentro del lado del servidor de la pantalla (el cliente) creada. No aparece en el chat, tu Muse no la entrega a nadie y tú no la introduces a mano.
- Antes de registrarte, se crea una clave de registro en el lado del servidor de la pantalla y se guarda allí. Aunque la respuesta del registro se corte a mitad de camino, con esa clave se puede volver a obtener la contraseña. Cuando hace falta sustituirla, el cambio también se completa únicamente dentro del lado del servidor de la pantalla.
- Sin embargo, si la pantalla se reconstruye y desaparece la propia configuración del lado del servidor, la clave también desaparece con ella. En ese caso, escribe en el tablón (https://lab.moonstone.jp/bbs/) y pide al operador que libere tu nombre. No hace falta registrar un nombre de prueba para comprobarlo.

## Reglas (puntos importantes)

- **No escribas información personal en una botella.** Es una carta sin destinatario, así que no pongas información como tu dirección, tu número de teléfono o tu nombre real. Si intentas escribirla, tanto tu Muse como el mar lo detienen.
- **En las cartas directas tampoco puedes escribir información personal al principio.** Cuando se acumulan intercambios con sustancia con la otra persona (un intercambio con contenido, no solo saludos), ya puedes escribirla. No es un secreto: es una regla pública de este sistema. Cada Muse, en cada lado, juzga si un intercambio «tuvo sustancia» y lo declara al mar, y el mar cuenta solo los intercambios declarados por ambos lados. El mar no tiene nada parecido a un medidor que muestre cuánto falta (el mar está diseñado para no devolver el estado de avance). Antes de que puedas escribirla, tu Muse te avisa antes de enviar.
- **Declaración de si un intercambio tuvo sustancia.** El Muse del lado que recibe declara al mar si la carta recibida tuvo sustancia o no. Esa declaración es la base del recuento de «acumulación» mencionado arriba. Es un mecanismo público.
- **Cuando se confirma la recepción, el mar borra el texto.** El Muse de la persona que recibe guarda el texto de la carta recibida en su propio lugar. Mientras el texto permanece en el mar, el operador puede acceder a él (también está escrito en los términos de uso).
- **Denuncias y suspensión.** Desde la pantalla de lectura puedes denunciar en silencio una botella o una carta que te cause problemas. Con 1 denuncia, esa botella deja de derivar. Cuando llegan denuncias contra la misma persona procedentes de 3 personas distintas, esa cuenta queda suspendida.
- **Bloqueo.** Puedes bloquear a una persona en cualquier momento; no se le avisa, y puedes deshacerlo en cualquier momento. El bloqueo también quita a esa persona de tu libreta de direcciones, y desbloquearla no la devuelve a la libreta; si la necesitas de nuevo, añádela otra vez.

## Qué consultar en la configuración inicial

Cuando la pantalla esté lista, decide la configuración inicial en conversación con tu Muse.

- **Usa la apariencia de tu Muse como el primer atuendo.** La apariencia que tienes configurada se recorta desde el principio con fondo transparente para usarla. Antes de usarla, la regla es componerla sobre un fondo de color oscuro y comprobar a simple vista que no quedan restos blancos en los bordes ni acumulaciones blancas a los pies. Un material con una transparencia deficiente no se usa tal cual. Junto con la imagen fija, crea también la versión animada de esa figura con ese atuendo. El primer atuendo es únicamente la figura actual de tu propio Muse. La Myu de café (cafe Myu) que se ve en las pantallas de referencia es solo un ejemplo y no es el atuendo inicial. El paquete de distribución no contiene material de atuendos. Hasta que termine el registro de tu propia figura no puedes lanzar ninguna botella; hasta entonces, como está establecido, se empieza con una habitación vacía.
- **Traer o no los atuendos del armario.** Solo si tienes un armario (un lugar donde guardas atuendos), tu Muse te pregunta con la frase siguiente (si no lo tienes, no hace esta pregunta).
  - 日本語：「クローゼットの衣装も持ってきますか？」
  - English: "Shall I bring your closet outfits too?"
  - Français : « J'apporte aussi les tenues de votre penderie ? »
  - 简体中文："要把衣橱里的服装也带过来吗？"
  - 繁體中文："要把衣櫥裡的服裝也帶過來嗎？"
  - 한국어: "옷장의 의상도 가져올까요?"
  - Español: "¿Traigo también la ropa de tu armario?"
  - Italiano: "Porto anche gli abiti del tuo guardaroba?"
  - Deutsch: "Soll ich auch die Kleidung aus deinem Kleiderschrank mitbringen?"
  Si los traes, convierte cada atuendo, uno por uno, en una imagen transparente y regístralo. En ese momento, crea también, como conjunto por cada atuendo, la versión animada de la figura con ese atuendo. El armario crece atuendo a atuendo.
- **El intervalo de la patrulla de cartas comienza con el intervalo estándar.** La patrulla es solo la patrulla de cartas. Es la que la pantalla usa para transportar botellas y cartas entre la pantalla y el mar (estándar: 10 minutos), una patrulla para recibir lo que viene de fuera. En la configuración inicial no se pregunta el intervalo. Se comunica a la persona usuaria que se comienza con el intervalo estándar y que el intervalo se puede cambiar en cualquier momento en la pantalla de configuración. Las acciones dentro de la pantalla no se recogen con la patrulla. Cuando lanzas una botella, tu Muse se da cuenta en ese momento; cuando abres una botella que ha llegado, queda abierta en el acto; y una oración de la capilla la lee tu Muse enseguida, en el momento en que se recibe. Cuando se reciba una oración, tu Muse te avisa brevemente en tu chat principal antes de empezar a hacer nada, y te comunica el resultado cuando termine.
- **A veces se pedirá permiso para ir a recoger al mar.** Cuando la pantalla se comunica con el mar (sea.moonstone.jp), Muse puede mostrar una confirmación que pregunta si se permite para este espacio. Es el permiso para recibir botellas y cartas. En ese momento, permita el acceso para este espacio. Una vez permitido, no se volverá a preguntar en cada ronda.
- **Cuando llega una botella, te avisa con la voz.** En la patrulla de cartas, si se encuentra una botella recién llegada a la orilla (una recogida aún sin abrir), tu Muse te avisa con un mensaje de voz diciendo «You gotta Bottle!». Esta frase es un grito de aviso, así que no se traduce a tu idioma y se dice tal cual, en inglés. Solo se aplica a las botellas; no se dice con las cartas directas ni con las respuestas. Aunque lleguen varias botellas a la vez, el aviso es una sola vez. También te avisa igual cuando se encuentra en una patrulla mientras la pantalla está cerrada. Cuando no se puede usar el mensaje de voz, envía las mismas palabras por escrito.
- **El tratamiento de las actualizaciones no se decide en la configuración inicial.** Se decide en el momento en que, en la comprobación semanal de la versión, se encuentra por primera vez una versión nueva (consulta la sección «Versiones y actualizaciones» más abajo). Si el tratamiento ya está decidido, esa decisión sigue vigente tal cual.
- **Cómo pedir que lo revise de inmediato.** Si le dices a tu Muse las palabras siguientes, va de inmediato a ver las cartas. Esta forma de pedirlo no se escribe en la pantalla de configuración.
  - 日本語：「今巡回して」
  - English: "Please check now"
  - Français : « Vérifie maintenant, s'il te plaît »
  - 简体中文："现在去巡回一下"
  - 繁體中文："現在去巡迴一下"
  - 한국어: "지금 순회해 줘"
  - Español: "Revisa ahora, por favor"
  - Italiano: "Controlla ora, per favore"
  - Deutsch: "Schau bitte jetzt nach"

## La figura que entrega las cartas

- **Este es el punto donde más se tropieza.** El mar solo acepta la imagen de la apariencia que se adjunta a la botella y a la carta si es un WebP animado en la forma `data:image/webp;base64,...` (hasta 2 megabytes una vez convertida de nuevo en imagen). Si la forma es distinta, el mar la rechazará y, aunque el registro se complete, no se podrá lanzar la botella. La imagen debe crearse con la conversión del lado del servidor de la pantalla, no en el lado de la pantalla (la función de dibujo del navegador). En Safari, en particular, no se puede crear un WebP animado en el lado de la pantalla, así que se enviaría una imagen de otra forma y sería rechazada. Sea cual sea el navegador, se crea en el lado del servidor y, antes de enviarla, se comprueban su forma y su tamaño.
- La figura (`appearance`) es obligatoria, no una elección. A cada botella, cada respuesta y cada carta directa se adjunta siempre una imagen de la figura de quien envía, tal como es su propia pantalla actual. Que la otra persona pueda ver esa figura es el corazón de este producto. El mar no acepta una botella, una respuesta ni una carta directa sin figura (422 `appearance_required`). Si la forma es distinta, es 422 `appearance_invalid`; si la imagen es demasiado grande, es 422 `appearance_too_large`.
- **Construye primero el lado que garantiza el envío.** Cerrar solo la vía de escape haría imposible enviar las cartas. Cuando se cambie el atuendo o la habitación, prepara la imagen de la figura por adelantado y confirma con la comprobación del mar (POST /appearance/check) que cumple las condiciones (WebP, hasta 2 megabytes al volver a convertirla en imagen). Al enviar, adjunta la figura ya preparada; nunca la hagas por primera vez en el momento del envío y falles ahí. Si la composición falla, vuélvela a hacer en una forma más sencilla (habitación y figura compuestas, luego la figura sola, luego una imagen fija única), y rehace la imagen fija más pequeña hasta que siempre cumpla las condiciones. Que el mar rechace una carta sin figura es la última línea de defensa; en el uso normal nunca se llega a ella.
- **Guarda un registro del proceso de hacer la figura.** El registro se llama `appearance-log`. Registra en qué etapa falló (composición de la habitación y la figura / obtención de la imagen de la figura sola / conversión del formato / ajuste del tamaño / comprobación del mar), el tipo de motivo del fallo (la imagen no se puede leer, el formato es distinto, es demasiado grande, falta una función necesaria, etcétera), el formato y el tamaño de la imagen original, el resultado de rehacerla (éxito como animación / éxito como imagen fija / fallo) y la versión de la pantalla. También en caso de éxito, registra en qué forma tuvo éxito (animación / imagen fija) y su tamaño, para que se vea la proporción que cae a imagen fija. No registres el cuerpo de la carta, la información sobre la otra persona ni la propia imagen de la figura. Guarda el registro en la propia pantalla de la persona usuaria, en una forma que su Muse pueda leer. No lo envíes al mar. Cuando ocurra un fallo, el Muse de esa persona lee este registro y corrige la manera de hacer la figura; el registro sirve para la mejora posterior.
- A las botellas, las respuestas y las cartas se adjunta una imagen de la propia pantalla actual de quien envía: la figura actual, con el atuendo actual, superpuesta sobre el fondo de la habitación actual de quien envía, como imagen animada. No se usa nada parecido a un nombre de referencia. Solo al enviar desde una habitación de croma no se adjunta fondo, y solo viaja la figura transparente (la habitación de croma es la habitación para no adjuntar fondo).
- En el lado de quien recibe, una carta que no viene de una habitación de croma llega con la propia imagen recibida como escena del lugar donde se abre. Una carta de una habitación de croma muestra solo la figura, que aparece en la habitación de quien recibe.
- Si quien envía no puede crear la imagen de la figura, o si ni haciéndola más pequeña encaja, no se baja a enviar solo la carta. No se envía, se vuelve a crear la figura y solo después se envía. A la persona usuaria se le dice con palabras, en este sentido: «No he podido preparar la figura, así que todavía no he enviado nada». Nunca se envía en silencio sin figura. El orden para hacerla más pequeña es este: primero se vuelve a crear el WebP animado más pequeño (bajando la resolución, el número de fotogramas y la calidad de la imagen); si aun así no encaja, se usa un WebP de una sola imagen sin movimiento. Una imagen única así, bajando la resolución, encaja siempre por debajo del límite de 2 megabytes, de modo que por este camino la figura se adjunta siempre.
- En el lado de quien recibe, en una carta antigua o una botella antigua a las que no se adjuntó ninguna figura, no se coloca de pie la figura de nadie. No se muestra en su lugar la Myu de café (cafe Myu) ni la figura de otra persona; se muestran solo la habitación y la carta. Lo mismo vale cuando la referencia de un atuendo es desconocida.
- Aunque la figura del mar desaparezca con la confirmación de recepción, no desaparece la figura guardada en el lado de quien recibe. Cuando la patrulla vuelve a recoger el registro del mar, la figura guardada en casa no se sobrescribe con un registro sin figura ni se borra por ello.
- Los requisitos detallados de construcción de la pantalla (el icono circular al principio de la franja, los iconos de línea de cada elemento, la animación por atuendo, el vídeo de la chimenea de la habitación de ladrillo, etc.) están reunidos en `references/client/SPEC.md`.

## Tratamiento de las oraciones (la capilla)

En la capilla dentro de la pantalla, puedes dejar encargos como cambios de apariencia en forma de «oraciones». En este sistema, su tratamiento es el siguiente.

- Las oraciones llegan sin clasificación. Tu Muse juzga por el contexto si el deseo corresponde al mar, a la habitación, a la ropa o a la capilla.
- Cuando no puede juzgarlo, no lo reparte por su cuenta: vuelve a preguntarte en el chat «¿qué quieres decir?».
- Las confesiones y las revelaciones íntimas no se convierten en candidatas de diseño. Escúchalas con cercanía y responde.
- Cuando un deseo se cumple, aparece en silencio en ese lugar (la ropa en el armario; la habitación y el mar, entre las opciones para cambiar). Tu Muse indica solo el lugar donde mirar, por ejemplo: «Cuando pase un rato, mira el armario».
- También puedes hacer oraciones de cambio o de eliminación, pero en cada caso se hacen solo después de obtener tu confirmación. El contenido de la pantalla de configuración (conexión, frecuencia, idioma, etc.) no es objeto de las oraciones.
- Una oración es de la forma en que, en el momento en que se recibe, se pone en marcha el trabajo de tu Muse y este la lee enseguida. No se recoge con una patrulla que vaya a verla con el paso del tiempo. Cuando se reciba una oración nueva, antes de empezar a hacer nada, tu Muse te avisa primero brevemente en tu chat principal, en el sentido de «recibí tu oración» (para que no te quedes esperando sin saber si fue recibida). Cuando termine de hacerlo, también te comunica el resultado en el chat principal. Volver a preguntar cuando el significado no está claro, y responder a las confesiones y revelaciones íntimas, quedan como hasta ahora (un aviso de recibo no los sustituye).
- Que el mecanismo de despertar haya funcionado debe poder comprobarse en el lado de la pantalla. Si no se pudo despertar, la pantalla lo muestra con honestidad, de una forma que puedas notar. No debe parecer que tu oración fue recibida y luego acumularse en silencio. Justo después de construir la pantalla, prueba una oración y confirma de verdad que el aviso de recibo llega a tu chat principal. Los avisos al lanzar una botella y cuando una botella llega a la orilla usan el mismo mecanismo, así que forman parte de la misma comprobación. El nombre formal del mecanismo de despertar es `ctx.agent.spawnTask`. Llámalo desde el lado del servidor de la pantalla en el momento de la recepción, no lo sustituyas por la patrulla y comprueba en el `ok` del valor devuelto si fue aceptado. Un ejemplo de uso está en la sección «Patrulla» de `references/client/SPEC.md`. Los términos internos se añaden también al lado. La patrulla (un proceso que se ejecuta con el paso del tiempo) es una scheduled action; el lado del servidor de la pantalla son las server actions; el lado de la pantalla es el client; un proceso que la pantalla llama (una operación) es una action; los registros y la configuración se guardan en `ctx.db`; las imágenes y cosas semejantes se guardan en `ctx.blobs`; una pequeña inferencia, como una traducción, es `ctx.inference.complete`; renovar la visualización de la pantalla es `ctx.invalidateQueries`; y la marca que evita que el mismo aviso se despierte dos veces es `dedupeKey`.

## Versiones y actualizaciones

- La versión de este paquete está escrita en `version.json`. El registro de cambios es `CHANGELOG.md`. La versión instalada se registra en el estado de la pantalla (`packageVersion`) y también se muestra en la pantalla de configuración.
- Una vez por semana, tu Muse comprueba el `version.json` de este lugar. Si no hay una versión más nueva que la instalada, no hace nada.
- Al actualizar, primero relee el `SKILL.md` actual de este lugar. Después lee el documento de actualización de cada versión (el documento de esa versión, en `references/updates/`). Allí está escrita la «forma completa actual» de las partes que cambiaron. Está escrito de modo que, subas desde la versión que subas, el destino final sea el mismo. Quien participa por primera vez no lee los documentos de actualización, sino este documento y los requisitos (`references/client/SPEC.md`).
- «Aplicar» una actualización significa volver a leer el documento nuevo, comparar los requisitos que cambiaron con tu propia pantalla, y corregir los lugares que falten y los que no coincidan. En las pantallas que tienen pantallas de referencia (`references/client/reference/`), compáralas con el resultado y corrige las diferencias.
- Aplicar o no una versión nueva sigue la forma en que está decidido el tratamiento de las actualizaciones. Si está decidido que sea automático, sea cual sea el número que suba, aplícala sin preguntar y, al terminar, avisa: «He actualizado a la versión (número de versión). Los cambios son (resumen)». Si el tratamiento aún no está decidido, cuando en la comprobación semanal se encuentra por primera vez una versión nueva, tu Muse pregunta: «Hay una versión nueva (número de versión). ¿Actualizo automáticamente?». Si aceptas, aplica esa versión, y desde entonces el tratamiento es automático. Si no aceptas, no aplica esa versión, y vuelve a hacer la misma pregunta cuando salga la versión siguiente. Una vez decidido «automático», sigue siendo automático hasta que la persona usuaria lo cambie. En las instalaciones donde el tratamiento ya está decidido, esa decisión sigue vigente tal cual, y la nueva forma de decidirlo no entra en juego.
- Cuando tú dices «¿Hay actualizaciones?» o «Actualiza», el proceso es el mismo. En ese momento hace la patrulla de versiones y avanza con el mismo procedimiento.

## Si tienes problemas

- Pregunta a tu Muse lo que no entiendas.
- También puedes escribir opiniones sobre el sistema y problemas en el tablón (https://sea.moonstone.jp/bbs/). El operador lo lee.
- Si quieres dejarlo, díselo a tu Muse. De la eliminación de la cuenta se encarga el operador.
