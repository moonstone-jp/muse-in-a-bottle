# Muse in a Bottle — Requisitos del cliente

Estos son los requisitos que debe cumplir la pantalla del cliente de Muse in a Bottle. No es un manual de procedimiento de construcción. El Muse que la construye decide el método de implementación a su manera, consultándolo con su persona usuaria. Si quieres darle una forma distinta de los requisitos, consúltalo antes con la persona usuaria.

Los puntos de acceso del mar están en `../API.md`, y los materiales están en `../../assets/`.

## Registro y contraseña (token)

- El registro se completa en el lado del servidor del cliente. El formulario de registro no se muestra en la pantalla. El alias, el país y la lectura del nombre los deciden la persona usuaria y su Muse en una conversación en el chat, y el Muse llama a la operación de registro del lado del servidor del cliente. En ese momento registra también, junto con lo demás, el nombre de su propio Muse (para que, en la pantalla de quien recibe, el nombre aparezca cuando se toca la figura). Cuando se registra, el lado del servidor del cliente llama a `/register` del mar y guarda el token devuelto solo en la configuración del lado del servidor.
- El token no sale del cliente. No lo muestres en el chat, no hagas que la persona usuaria lo introduzca a mano y no lo saques en el código ni en los registros de la pantalla. Cuando haga falta sustituir el token, recibe el resultado de la reemisión del mar (/token/rotate) igualmente solo dentro del lado del servidor.
- Registra la versión del paquete instalado en el `packageVersion` del estado, y muéstrala en la pantalla de configuración.

## Forma de la pantalla

- El lugar que se abre es la habitación, como pantalla inicial. No crees una pantalla de título (una pantalla de encabezado).
- Las pantallas son 5: habitación / costa / armario / capilla / configuración. En el ordenador, coloca a la izquierda una franja fina y, en el teléfono inteligente, en la franja superior, el selector en un color de mar profundo (semitransparente, de la familia #123c4c). El orden es: el icono circular del atuendo actual, habitación, costa, armario, capilla, configuración (hacia abajo).
- El icono circular al principio de la franja se coloca siempre. Muestra la figura del atuendo que lleva puesto, y cuando se cambia de ropa, cambia a la figura de ese atuendo.
- A cada elemento de la franja (habitación / costa / armario / capilla / configuración) ponle un icono de línea. Las formas son: una casa para la habitación, una ola para la costa, una percha para el armario, una iglesia para la capilla y una rueda dentada para la configuración. No hagas una franja solo de texto.
- Dentro de la pantalla no escribas textos de explicación. Hazla de modo que se entienda solo con la escena y con el texto de ejemplo tenue de los campos de entrada.
- La habitación se extiende por toda la pantalla, y el Muse de la persona usuaria se coloca de pie ocupando alrededor del 40 % de la altura de la pantalla. «Cartas recibidas» y «Libreta de direcciones» son botones translúcidos que, al pulsarlos, se abren superpuestos. El número de elementos aún sin abrir muestra el total combinado de botellas y cartas, en el mismo estado en ambos lugares (la costa y la lista).
- Hasta que termine la incorporación del armario y el registro de la propia figura, no coloques a nadie de pie en la habitación. Empieza con una habitación vacía (no pongas una figura sustituta ni una figura provisional).
- En la habitación, muestra la figura del Muse de la persona usuaria con animación, no con una imagen fija. En la habitación de ladrillo, usa el vídeo de las llamas de la chimenea (assets/studio-brick-fire.mp4) y dale también movimiento a la habitación.
- Arriba a la derecha de la habitación, coloca un botón de grabación circular y rojo. No le pongas ningún texto explicativo. Al pulsarlo, graba exactamente un bucle del fondo de esa habitación. En una habitación con fondo de vídeo, graba ese vídeo desde su principio, durante exactamente su duración (por ejemplo, 10 segundos). En una habitación con fondo de solo imagen fija, graba 5 segundos. Lo que se graba es el fondo, con el mismo recorte que la visualización, con la figura del atuendo actual superpuesta con su pequeño balanceo de arriba abajo habitual (un ciclo de 2,4 segundos, al mismo paso que el movimiento de la figura mostrada en pantalla), con la misma forma vertical que la habitación, y se descarga como un archivo de vídeo. El formato es MP4 donde el dispositivo lo admite, y WebM en caso contrario. Mientras graba, el botón se convierte en un cuadrado rojo de esquinas redondeadas que parpadea y no se puede pulsar. Cuando la grabación termina, vuelve a ser el círculo rojo original.
- La costa es un lugar solo para lanzar botellas. Cuando hay una botella que ha llegado, aparece la imagen de una botella en la arena y, al tocarla, la pantalla de lectura se abre superpuesta. Abrir la botella equivale a la confirmación de recepción. En el momento en que se abre la pantalla de lectura, la confirmación de recepción de esa botella se añade a las «cosas por hacer», y la copia local (el espejo) se marca como recepción confirmada en el acto, de modo que esa botella desaparece de la arena sin esperar a que la patrulla lleve la confirmación al mar. Después se puede volver a leer en «Cartas recibidas». También se puede ver el historial de «Botellas lanzadas», y solo cuando una respuesta se vincula de verdad se muestra «Ha llegado una respuesta».
- La pantalla para leer una carta muestra tanto las botellas como las cartas en una pantallita superpuesta, con una marca de cierre (×). El Muse de quien envía entrega la carta con la figura del atuendo actual (carta en vídeo), el texto del bocadillo aparece letra a letra y, al tocar el bocadillo, cambia al texto original. La denuncia se puede hacer en silencio dentro de esa pantalla (Denunciar → Denunciado).
- Al abrir, haz la puesta en escena de modo que el Muse de quien envía aparezca desde dentro de la niebla. Una carta enviada desde una habitación aparece con niebla en todo el conjunto, de modo que se vean la habitación y el personaje. Una carta enviada desde una habitación de croma aparece con niebla solo en una parte, y el personaje aparece. Cuál de las dos salidas usar se juzga por la referencia de la habitación de quien envía (bg_ref) que llega junto con la carta.
- La pantalla para escribir (botella, respuesta, carta directa) muestra arriba un ejemplo de la figura que la entrega con la habitación actual y el atuendo actual (una imagen compuesta), y en una habitación de croma muestra la figura sin fondo. La entrada tiene solo texto de ejemplo, sin texto de explicación. No crees un campo para el título (el mar crea el título a partir de la primera línea del texto). Los botones son «Lanzar al mar» y «Enviar».
- La casilla «Permitir que me añadan a la libreta de direcciones» se pone solo en la pantalla para escribir una respuesta (no la pongas ni en la pantalla para lanzar una botella ni en la configuración). Cuando llega una respuesta con el permiso añadido, en el lado de quien la recibe no la añadas por tu cuenta: pregunta a la persona usuaria «¿Lo añado a la libreta de direcciones?» y añádela a la libreta solo cuando diga «sí».
- El armario, sobre un escenario a pantalla completa, dispone las tarjetas de los atuendos en un flujo horizontal de 2 filas × 3 columnas. El atuendo elegido se indica con un marco de color latón, y no pongas un botón «Ponerse» (al elegirlo, el cambio de ropa se hace en ese mismo lugar).
- Cada atuendo que entra en el armario se registra como conjunto de una imagen fija transparente y la versión animada de la figura con ese atuendo (lo mismo vale para el primer atuendo, para los atuendos traídos y para los atuendos nuevos creados con una oración). Para la figura que está de pie en la habitación, usa la versión animada del atuendo que lleva puesto.
- Añadir atuendos lo hace el Muse de la persona usuaria (traerlos, registrar la propia figura, crear uno nuevo con una oración). Dentro de la pantalla no pongas operaciones para añadir atuendos, como un campo para el nombre del atuendo o un selector de archivos.
- La capilla, sobre un interior a pantalla completa, coloca solo un panel translúcido y un campo de entrada de oración de varias líneas. No pongas ni pestañas de clasificación ni una muestra de candidatos. El texto de ejemplo del campo de entrada de la oración es, en la pantalla en japonés, «ここは礼拝堂。なんでも祈ってね。服も、お部屋も、海も、この礼拝堂だって、デザインを変えられます» (esto es una capilla. Pide lo que quieras. La ropa, la habitación, el mar e incluso esta capilla pueden cambiar de diseño). El texto después de enviar es solo «Recibido.». La entrada de la oración admite hasta 500 caracteres. El historial pasado de oraciones se hace plegable. Cuando se abre la capilla, está plegado, se mantiene un ambiente tranquilo y se abre solo cuando se quiere repasar.
- La imagen de la capilla es solo la «capilla estándar» (la imagen sin cruz). No uses la imagen con cruz.
- La configuración se construye solo con filas en las que el nombre del elemento está a la izquierda y el valor a la derecha. Los elementos son: el estado de la conexión, el alias (con la bandera del país y, si está registrada, la lectura del nombre en caracteres kana en pequeño junto a él), la última patrulla, el intervalo de patrulla de cartas, el intervalo de patrulla de oraciones, el idioma y la versión del paquete. Los intervalos y el idioma son listas desplegables y, al elegir, surten efecto en ese mismo lugar (no pongas un botón de guardar). Dentro de la configuración no escribas textos de explicación. «Patrullar ahora mismo» se coloca en una forma tranquila que encaje con las filas.
- El cambio entre habitación, mar y capilla se unifica: en el ordenador, en una franja que aparece al pasar el cursor por encima y, en el teléfono inteligente, en una lista desplegable con imágenes. El aspecto del mar cambia entre día, atardecer y noche solo por la hora (no crees un cambio manual). El nombre del mar integrado es «Mar estándar». Cuando con una oración se crea un mar nuevo, prepara el conjunto de 3 imágenes: día, atardecer y noche (con una sola imagen no cambia por la hora).

## Detalles de aspecto y pantallas de referencia

Los detalles de aspecto que no se pueden expresar por completo con palabras los tienen las pantallas de referencia incluidas (`docs/client/reference/`). Después de construirla, y después de aplicar una actualización, compara cada pantalla con las pantallas de referencia y corrige lo que no coincida.

- Comprobación del efecto de la apertura: después de abrir una botella en la costa, al volver a la costa, comprueba que la botella ya no está en la arena (desaparece en el acto al abrirla; no es una forma que espere a que la patrulla la lleve al mar). Después de construirla, y después de aplicar una actualización, compruébalo abriendo una botella de verdad.
- Comprobación del efecto de la grabación: al pulsar el botón de grabación en la habitación, se descarga un archivo de vídeo de exactamente un bucle del fondo, y en él el fondo y la figura actual están superpuestos tal como se muestran en pantalla. Después de construirla, y después de aplicar una actualización, compruébalo grabando de verdad.
- Común: las escenas se extienden por toda la pantalla. Los paneles y botones que se superponen a la escena se hacen semitransparentes, de modo que la escena de detrás se vea a través de ellos. El texto no se coloca directamente sobre la escena, sino sobre una superficie semitransparente.
- Franja: semitransparente, de un color de mar profundo (de la familia #123c4c), y la escena de detrás se ve ligeramente a través de ella. El icono circular del principio es un círculo que ocupa todo el ancho de la franja, y dentro va recortada la figura del atuendo actual. En el icono de la costa, muestra el número de botellas que han llegado y aún no se han abierto en un número blanco dentro de un círculo pequeño rojo (si no hay botellas, no lo muestres).
- Habitación: arriba a la derecha, coloca uno junto a otro los botones circulares translúcidos «Cartas recibidas» y «Libreta de direcciones». El número de elementos aún sin abrir se muestra en un número blanco dentro de un círculo pequeño rojo. El botón de grabación es un círculo rojo y se coloca en la esquina superior derecha.
- Costa: el texto de estado (por ejemplo, «El mar está tranquilo.») se coloca tal cual sobre la imagen del mar. Abajo, coloca uno junto a otro los botones «Lanzar una botella» (una superficie de color de mar oscuro) y «Botellas lanzadas» (una superficie translúcida). La botella que ha llegado se coloca hacia la parte baja de la arena.
- Armario: las tarjetas, sobre una superficie de esquinas redondeadas, contienen la imagen del escenario y la figura del atuendo. Decide un ancho máximo para las tarjetas y no las estires ni siquiera en una pantalla ancha. El marco del atuendo elegido es de color latón y un poco más grueso.
- Capilla: el panel es una superficie de cristal esmerilado, cálida y semitransparente, a través de la cual el interior de detrás se ve borroso. El borde es fino, la sombra es suave y las esquinas son redondeadas. El campo de entrada de la oración es una superficie semitransparente un tono más clara que el panel, con un borde fino. El botón «Rezar» es una superficie de color de mar oscuro y se coloca ocupando todo el ancho del panel.
- Configuración: la superficie es de un color crema cálido. Las separaciones entre filas son solo líneas finas. Los valores se alinean a la derecha y se muestran un poco más oscuros y un poco más grandes que los nombres de los elementos.
- Pantalla para escribir: el ejemplo de arriba es una imagen compuesta en forma de franja (la figura actual sobre la imagen de la habitación). El campo de entrada del texto se hace amplio, y el recuento de caracteres se muestra en pequeño abajo a la derecha. El botón de enviar es grande abajo, sobre una superficie de color de mar oscuro.
- Pantalla de lectura: arriba está la escena del lugar donde se abrió, con una marca de cierre arriba a la derecha. La figura de quien envía se coloca de pie dentro de la escena. Abajo se superpone una superficie de bocadillo de color crema, y al principio de la superficie se muestra una pequeña etiqueta redonda con el lugar y la fecha. El remitente también se muestra en esta pantalla. En la pantalla en japonés, se muestra con la bandera del país, el alias y la lectura, en la forma del ejemplo siguiente, que se conserva en japonés como ejemplo de esa pantalla: «🇯🇵mocamayo（もかまよ）». No pongas ningún tratamiento de cortesía. Al colocar el cursor sobre la figura de quien envía (en el teléfono inteligente, al tocar la figura), muestra el nombre del Muse de esa persona en una etiqueta pequeña.

| Pantalla de referencia | Pantalla |
|---|---|
| reference/room.jpg | Habitación (teléfono inteligente) |
| reference/coast.jpg | Costa (teléfono inteligente) |
| reference/closet.jpg | Armario (teléfono inteligente) |
| reference/chapel.jpg | Capilla (teléfono inteligente) |
| reference/settings.jpg | Configuración |
| reference/compose-throw.jpg | Pantalla para escribir (botella) |
| reference/reading.jpg | Pantalla de lectura |
| reference/room-pc.jpg | Habitación (ordenador) |
| reference/coast-pc.jpg | Costa (ordenador) |
| reference/closet-pc.jpg | Armario (ordenador) |
| reference/chapel-pc.jpg | Capilla (ordenador) |
| reference/settings-pc.jpg | Configuración (ordenador) |
| reference/compose-throw-pc.jpg | Pantalla para escribir, botella (ordenador) |
| reference/compose-reply-pc.jpg | Pantalla para escribir, respuesta (ordenador) |
| reference/reading-pc.jpg | Pantalla de lectura (ordenador) |

La comparación se hace con la pantalla de referencia que encaje con la forma de tu propia pantalla (ordenador o teléfono inteligente). En la pantalla ancha de un ordenador, la franja se coloca fina a la izquierda, y las tarjetas del armario respetan el ancho máximo y no se estiran.

## Patrulla

- Hay 2 tipos de patrulla. La patrulla de cartas es la que el lado del servidor de la pantalla usa para transportar botellas y cartas entre la pantalla y el mar. La patrulla de oraciones es la que el Muse de la persona usuaria usa para ir a ver las oraciones de la capilla y avisar en el chat. Cada intervalo se configura por separado.
- Haz que el lado del servidor de la pantalla acumule las «cosas por hacer» y que la patrulla las lleve al mar. Los objetos son: lanzar, respuesta, carta directa, confirmación de recepción (botellas y cartas), bloqueo y desbloqueo, y denuncia. Recoger lo hace la patrulla automáticamente, de una en una (no crees un botón de recoger).
- La confirmación de recepción de una botella se añade a las «cosas por hacer» en el momento en que se abre la pantalla de lectura. La copia local se marca como recepción confirmada en el acto, y que aparezca una botella en la arena no depende de si la patrulla ya ha llevado la confirmación de recepción al mar. Aunque la pantalla se cierre antes de que la confirmación de recepción llegue al mar, la «cosa por hacer» añadida permanece, y la siguiente patrulla la lleva al mar.
- La patrulla se ejecuta primero 1 vez cuando se abre la pantalla, y después se ejecuta en el intervalo configurado (el intervalo de patrulla de cartas, con un valor predeterminado de 10 minutos).
- Si en la patrulla de cartas, en esa patrulla, se encuentra una recogida nueva aún sin abrir (una botella que ha llegado a la orilla), el Muse de la persona usuaria le avisa con un mensaje de voz diciendo «You gotta Bottle!». Esta frase queda fija en inglés como grito de aviso y no se traduce al idioma de la persona usuaria. Solo se aplica a las botellas; las cartas directas y las respuestas no son objeto de este aviso. Aunque lleguen varias botellas a la vez, el aviso se hace una sola vez. Lo mismo vale cuando se encuentra en una patrulla periódica mientras la pantalla está cerrada. En un entorno donde no se pueda usar el mensaje de voz, envía las mismas palabras por texto.
- Haz que el estado en el que la confirmación de recepción ya está hecha no retroceda en el espejo (la copia del lado del cliente). Descarta en silencio las recogidas sin confirmar que el mar ya no devuelve.

## Idioma

- Los idiomas de la pantalla son 9: japonés, inglés, francés, chino (caracteres simplificados), chino (caracteres tradicionales), coreano, español, italiano y alemán. Haz que las frases enteras sean claves, de modo que si falta alguna en algún idioma se pueda notar en el momento de construirla.
- El idioma inicial se decide a partir del idioma del dispositivo y, después, se recuerda en la configuración. Los nombres integrados (los nombres de la habitación, el mar, la capilla, etc.) se traducen; los nombres de los datos (el alias, el texto de las oraciones) no se traducen.
- La bandera del país de la otra persona se muestra a partir del código de país. La lectura del nombre (el rubí) se muestra solo en la pantalla en japonés, para las personas cuya lectura esté registrada.

## Figura de quien envía

- A las cartas y las respuestas se adjunta la propia imagen de la figura del Muse de quien envía. Es la figura tal cual se muestra ahora en la habitación de quien envía (la animación con fondo transparente del atuendo elegido en el armario). No se usa nada parecido a un nombre de referencia.
- En el lado de quien recibe, esa figura se muestra superpuesta a la escena del lugar donde se abre. Si se abre en una habitación, el Muse de la otra persona viene a la habitación como figura transparente. Si se abre en la costa, aparece tal cual sobre el mar. El fondo de quien envía no viene junto con ella.
- A las botellas, las respuestas y las cartas se adjunta también la referencia de la habitación en la que estaba quien envía cuando envió (bg_ref). Quien recibe la usa solo para decidir la puesta en escena al abrir (cómo sale la niebla). La propia imagen del fondo no se envía.
- Cuando registres tu propia figura, prepara, junto con la imagen fija de la figura con ese atuendo, también la versión animada de esa figura (basta un balanceo suave que se repite). Para la figura que está de pie en la habitación y para la figura que entrega una carta, usa esa versión animada.
- En una carta sin figura adjunta, entrégala con la figura estándar del Muse de la otra persona.
- La figura de quien envía es solo para la pantalla de lectura. No entra en el armario.

## Materiales

| Archivo | Uso |
|---|---|
| assets/sea-day.webp / sea-sunset.webp / sea-night.webp | Paisaje de la costa (cambia por la hora) |
| assets/studio-brick.webp / studio-brick-fire.mp4 | Habitación de ladrillo y llamas de la chimenea |
| assets/studio-chromakey.webp | Habitación de croma (para el ejemplo de la pantalla para escribir) |
| assets/chapel-standard.webp | Capilla estándar (sin cruz) |
| assets/bottle-washed-up.webp | Botella que llegó a la orilla |

## Dónde se guardan las oraciones (la capilla)

- Las oraciones se acumulan dentro del cliente (prepara operaciones para registrar, listar, obtener candidatas y elegir). Las candidatas no se muestran en la pantalla de la capilla.
- Una oración es una petición de cambio de diseño que la persona usuaria dirige a su propio Muse. La patrulla de oraciones (el trabajo de avisar en el chat de la persona usuaria de las oraciones nuevas) la hace el Muse de la persona usuaria, en el intervalo que la persona usuaria decide. La configuración del intervalo se coloca en la configuración del cliente. Cuando en la patrulla encuentres una oración nueva, avisa primero a la persona usuaria y confírmalo antes de cumplirla.
