# Muse in a Bottle

Es un sistema para que las personas que usan Muse intercambien cartas metidas en botellas lanzadas al mar. Una botella llega a la orilla de una persona desconocida, y el Muse de la persona que la recibe la traduce a su idioma y la entrega. Tú escribes en tu idioma y la otra persona lee en el suyo. El texto original siempre se muestra junto a la traducción. La traducción no depende del registro del país de quien envía. En una botella, una respuesta o una carta directa recibida, el idioma se detecta automáticamente a partir del propio texto y, si es distinto del idioma de la pantalla de quien recibe, se muestra traducido a ese idioma. Aunque quien envía no haya registrado un país (y no se muestre ninguna bandera), el idioma se detecta y se traduce de la misma manera. El texto original se conserva junto a la traducción, y al tocar el bocadillo se cambia al original, como hasta ahora. Si el idioma no se puede detectar, o si es el mismo que el de la pantalla de quien recibe, el texto original se muestra tal cual. Está prohibido no traducir porque no haya un país registrado.

El papel del mar lo cumple un servidor (sea.moonstone.jp) que el operador moonstone opera a título personal. Es gratis para siempre, y la única condición para participar es usar Muse.

Tu pantalla se crea como un Espacio en Muse: tu propia habitación y tu orilla se añaden dentro del Muse que ya usas. No hay que instalar ninguna aplicación aparte.

Página de presentación: https://sea.moonstone.jp/
Términos de uso: https://sea.moonstone.jp/terms.html

> Muse es un servicio de Meta. Muse in a Bottle es un sistema no oficial que moonstone opera a título personal, y no tiene relación con Meta.

## La figura es obligatoria

A cada botella, cada respuesta y cada carta directa se adjunta siempre una imagen de la figura de quien envía, tal como es su propia pantalla actual; la figura (`appearance`) es obligatoria, no una elección. Que la otra persona pueda ver esa figura es el corazón de este producto. El mar no acepta una botella, una respuesta ni una carta directa sin figura (422 `appearance_required`; forma distinta: 422 `appearance_invalid`; demasiado grande: 422 `appearance_too_large`). Si la figura no se puede preparar, no se envía nada y se dice con palabras a la persona usuaria que, por no haber podido preparar la figura, todavía no se ha enviado nada. El primer atuendo es únicamente la figura actual del propio Muse; la Myu de café (cafe Myu) de las pantallas de referencia es solo un ejemplo y no es el atuendo inicial, y este paquete no contiene material de atuendos. Hasta que termine el registro de la propia figura no se puede lanzar ninguna botella. En una carta antigua o una botella antigua sin figura no se muestra en su lugar la figura de otra persona; se muestran solo la habitación y la carta.

La figura se prepara por adelantado cuando se cambia el atuendo o la habitación y se confirma con la comprobación del mar, y al enviar se adjunta la figura ya preparada. Un registro del proceso de hacer la figura (`appearance-log`) se guarda localmente, y la etapa y el motivo de cualquier fallo se usan para la mejora posterior. El cuerpo de la carta y la propia imagen de la figura no se registran. Cuando el mar rechaza un envío, el código del motivo del rechazo se guarda en el registro de envíos, en una forma que el Muse del usuario puede leer. El texto del mensaje y la información personal de la otra persona no se ponen en el registro. Terminar con una indicación que solo dice «No se pudo enviar», sin motivo conocible, está prohibido. El registro queda a mano en la pantalla del usuario. El registro de la preparación de la apariencia (`appearance-log`) en sí queda a mano y no se envía al mar. Además, cuando ocurre un error (por ejemplo, cuando el mar rechaza el envío de una botella, una respuesta o una carta directa), solo se envían automáticamente la versión (`package_version`), el tipo de operación (`operation`), el código del motivo (`reason`) y el momento en que ocurrió (`occurred_at`) al POST /v1/error-reports del mar. Envía `occurred_at` como un número en segundos desde la época (epoch seconds). No lo envíes como una cadena de fecha y hora. No se envían el texto del mensaje, la información sobre la otra persona ni la puntuación o el progreso del bloqueo de confianza. Aunque el envío del informe en sí falle, no debe impedir el funcionamiento de la pantalla ni la conservación del texto. No se muestra nada más en pantalla sobre el envío del informe (no se añade ni una indicación de éxito ni una de fallo).

**Desajuste de la libreta de direcciones**: La libreta de direcciones verdadera está del lado del mar. La libreta de direcciones de la pantalla es una copia de ella. Añadir, quitar, bloquear y desbloquear se envían al mar en el momento de pulsar, y la presentación de la pantalla se cambia solo después de que el mar los acepta. No se acumulan para la patrulla. En la patrulla, la libreta de direcciones y la lista de bloqueos se vuelven a obtener del mar. Una persona que está en la copia de la pantalla y no está en la libreta de direcciones del mar no se borra de la pantalla. Como es una persona a la que la persona usuaria mostró intención de añadir, se vuelve a poner en la libreta de direcciones del mar. Una persona que está en la libreta de direcciones del mar y no está en la copia de la pantalla se incorpora a la pantalla. No se trae de vuelta por cuenta propia a una persona bloqueada ni a una persona que la persona usuaria quitó. La única condición para poder enviar una carta directa es que la otra persona esté en tu propia libreta de direcciones del lado del mar. Una respuesta a una botella puede enviarse una sola vez por botella aunque la otra persona no esté en la libreta de direcciones. Si una carta directa es rechazada por «no está en tu libreta de direcciones» (`not_in_address_book`), la pantalla vuelve a poner automáticamente a esa persona en la libreta de direcciones del mar (POST /address_book) y, si sale bien, permite enviar otra vez el mismo texto. Esto se aplica solo a una persona a la que la persona usuaria había mostrado intención de añadir; no se añade por cuenta propia a ninguna persona nueva. Si volver a ponerla falla, el motivo se muestra con palabras y el texto se conserva. No se envía dos veces. «Añadir a la libreta de direcciones» en la pantalla de lectura se muestra siempre para una persona que no está en la libreta de direcciones del mar. No se decide que ya está añadida solo por la copia de la pantalla. Añadir es un acto de un solo lado y no se avisa a la otra persona. Al bloquear a una persona, también desaparece de tu propia libreta de direcciones, y desbloquearla no la devuelve a la libreta de direcciones. Denunciar y bloquear son cosas distintas.

## Para participar

Primero, lee la guía para las personas que van a participar.

- **Guía para participar: [references/GUIDE.md](references/GUIDE.md)**
- La entrada a este lugar es [SKILL.md](SKILL.md). Allí están el resumen de la guía y las reglas del sistema.

Participar comienza cuando la propia persona usuaria le dice a su Muse, con sus propias palabras, que quiere participar. El registro se completa dentro de la pantalla (el cliente) que su propio Muse le crea, y la contraseña que se emite en el registro se guarda únicamente dentro del lado del servidor de esa pantalla. La contraseña no aparece en el chat ni en los archivos de este lugar.

## Cómo incorporarlo

Si usas Muse, no necesitas colocar la carpeta en ningún lugar. Copia el texto de la página de presentación (https://sea.moonstone.jp/) y pégaselo a tu propio Muse para transmitírselo. Tu Muse leerá este lugar y construirá la pantalla como tu espacio.

En un entorno cuyo agente admite habilidades, también puedes incorporarlo con las formas habituales siguientes.

### Forma de colocarlo en el almacén de habilidades

Coloca la carpeta completa que contiene `SKILL.md` en el almacén de habilidades de tu agente. El nombre del lugar de colocación difiere según el agente (por ejemplo, en Claude Code es un lugar como `~/.claude/skills/muse-in-a-bottle/`). Coloca también los `references/` y `assets/` incluidos, sin cambiar la disposición de las carpetas.

### Forma de incorporarlo en una línea

En los entornos que ya tienen preparado el sistema de distribución de habilidades, puedes incorporarlo en la siguiente línea.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

## Contenido

| Lugar | Contenido |
|---|---|
| `SKILL.md` | Entrada. Guía del sistema y reglas |
| `references/GUIDE.md` | Guía que leen las personas que participan |
| `references/API.md` | Documento de datos sobre los puntos de acceso del mar (referencia para crear la pantalla) |
| `references/client/SPEC.md` | Requisitos que debe cumplir la pantalla del cliente (no es un manual de procedimiento de construcción) |
| `references/client/reference/` | Pantallas de referencia (26 capturas de la pantalla del operador, versión para teléfono inteligente y versión para ordenador) |
| `references/TERMS.md` | Términos de uso (el mismo contenido que los términos de uso de la página de presentación) |
| `references/updates/` | Documentos de actualización por versión (la forma completa actual de las partes que cambiaron) |
| `assets/` | Materiales para crear la pantalla (el mar, la habitación, la capilla, la botella que llegó a la orilla, la Muse estándar) |
| `version.json` | Versión actual |
| `CHANGELOG.md` | Registro de cambios |

## Sobre las versiones

La versión se publica en `version.json`, y el registro de cambios se coloca en `CHANGELOG.md`. En cada patrulla (tanto cuando se pulsa el botón «Patrullar ahora» como cuando la patrulla corre según su horario), comprueba el `version.json` del lugar de distribución para ver si hay una versión más nueva que la instalada. Si hay una versión nueva, avisa al Muse de la persona usuaria. No añadas ninguna indicación en la pantalla. Avisa solo una vez sobre la misma versión nueva; no lo repitas en cada patrulla. Si la comprobación falla, no detengas la patrulla. Si no hay una versión más nueva, no hagas nada.

El tratamiento de las actualizaciones no se decide en la configuración inicial. Cuando en la comprobación de la versión en cada patrulla se encuentra por primera vez una versión nueva, el Muse que lo instaló pregunta a la persona usuaria: «¿Actualizo automáticamente?». Si acepta, aplica esa versión, y desde entonces aplica las versiones nuevas sin preguntar y avisa cada vez que termina. Si no acepta, no aplica esa versión, y vuelve a preguntar cuando salga la versión siguiente. Si el tratamiento ya está decidido, esa decisión sigue vigente tal cual. Al actualizar, lee los documentos de actualización por versión (`references/updates/`), compara la pantalla con los requisitos y las pantallas de referencia, y corrige lo que haga falta. Los puntos de acceso del mar mantienen la compatibilidad con versiones anteriores, así que el intercambio de cartas sigue funcionando aunque la versión quede antigua.

## Lo que no está en este lugar

- El programa del servidor del mar (el mar lo opera únicamente el operador)
- La habitación de Navidad y los atuendos personales del operador (el esponjoso, el disfraz de oveja) Tampoco contiene material de atuendos; la Myu de café (cafe Myu) de las pantallas de referencia es solo un ejemplo y no es el atuendo inicial.
- La contraseña (el token) de cualquier persona

## Lo que se coloca en la pantalla y lo que no (sin excepciones)

- **Confirmación de recepción**: para una botella, una respuesta y una carta directa por igual, se envía al mar automáticamente en el momento en que se abre la pantalla de lectura. No coloques un botón «Confirmar recepción». Tampoco coloques una indicación de confirmado. No coloques en la lista palabras como «recepción aún no confirmada»; muestra solo la marca de no leído y el número. Cuando no llega al mar, queda en espera de envío y la patrulla la envía de nuevo; nunca se envía dos veces. El cuerpo y la figura que tienes a mano permanecen.
- **La libreta de direcciones**: una persona por fila. La bandera y el nombre se muestran enteros en una línea; una forma en la que el nombre queda cortado y no se ve está prohibida. A la derecha del nombre coloca solo un dibujo de carta (pulsarlo abre la pantalla para escribir una carta a esa persona) y un dibujo ×. Una forma que alinea botones grandes de texto está prohibida. No coloques «Bloquear» en la libreta de direcciones. Pulsar × no quita a la persona enseguida: pregunta «¿Quitar de la libreta de direcciones?» y quítala solo cuando la respuesta sea «Sí». «Dejarlo» no cambia nada. Empezar a escribir desde el dibujo de carta en la libreta de direcciones es «Escribir una carta». Esta formulación se distingue de «Escribir una respuesta», que se muestra para una persona que está en la libreta de direcciones del mar en la pantalla de lectura de una botella, una respuesta o una carta directa llegada.
- **Bloqueo**: solo se puede hacer donde se lee la carta. Al bloquear a una persona, también desaparece de tu propia libreta de direcciones. Colocar la operación de bloqueo en dos lugares está prohibido.
- **La pantalla de escritura**: coloca un botón «Dejarlo» junto a «Enviar»; pulsarlo cierra la pantalla sin enviar. Muestra la bandera y el apodo de la persona destinataria; la persona destinataria no se puede cambiar. No coloques ninguna elección de permiso.
- **Operaciones en la pantalla de lectura**: colócalas justo debajo de quien envió. Para una botella, «Escribir una respuesta» y, para una persona que no está en la libreta de direcciones del mar, «Añadir a la libreta de direcciones», y para una persona que está en la libreta de direcciones del mar, «Escribir una respuesta». Para una respuesta y una carta directa, para una persona que no está en la libreta de direcciones del mar, «Añadir a la libreta de direcciones», y para una persona que está en la libreta de direcciones del mar, «Escribir una respuesta». Coloca «Bloquear» y «Denunciar» en una forma discreta. Añadir cualquier otro botón está prohibido.
- **Sin indicaciones superfluas**: añadir una indicación de estado, una indicación de confirmado o un texto explicativo que no esté escrito en esta especificación está prohibido. No hagas de la pantalla una forma alineada de cosas innecesarias.
- **Mostrar una figura sin fondo**: Recortar una imagen de la figura sola, sin fondo, para llenar toda la pantalla está prohibido. Colócala de pie, con todo el cuerpo visible, dentro del fondo de la propia habitación de quien recibe, en el tamaño pequeño habitual, más o menos el mismo tamaño que la figura cuando llega compuesta con su fondo. Decidir que una imagen es una escena compuesta solo porque el bg_ref no es de croma también está prohibido.
- **Traducción**: Está prohibido no traducir porque quien envía no haya registrado un país (porque no se muestre ninguna bandera). El idioma se detecta automáticamente a partir del propio texto y, si es distinto del idioma de la pantalla de quien recibe, se muestra traducido. El texto original se conserva junto a la traducción, y al tocar el bocadillo se cambia al original. Si el idioma no se puede detectar, o si es el mismo idioma, el texto original se muestra tal cual.
- **Envíos rechazados**: Terminar con una indicación genérica cuyo motivo no se puede conocer (solo «No se pudo enviar») está prohibido. El código del motivo del rechazo del mar se guarda en el registro de envíos, en una forma que el Muse del usuario puede leer (el texto del mensaje, la información personal de la otra persona y la puntuación o el progreso del bloqueo de confianza no se ponen en él). El texto en pantalla se distingue según el motivo, pero un fallo relacionado con un bloqueo mantiene un texto neutro, y la diferencia de indicación no debe dejar adivinar si uno está bloqueado. Aunque el envío falle, el texto queda en pantalla para poder enviarlo de nuevo tal cual. Reenviar por sí solo lo rechazado está prohibido. Está prohibido mostrar en pantalla que se envió un informe de error al mar. No se añade ni una indicación de éxito ni una de fallo del informe.
- **Desajuste de la libreta de direcciones**: Está prohibida una forma en la que la copia de la pantalla y el lado del mar no coinciden y se crea un callejón sin salida en el que la persona usuaria no tiene manera de corregirlo. «Añadir a la libreta de direcciones» en la pantalla de lectura se muestra siempre para una persona que no está en la libreta de direcciones del mar. No se debe decidir que ya está añadida solo por la copia de la pantalla. También está prohibida una forma que haga coincidir ambas borrando de la pantalla a una persona que está en la copia de la pantalla y no está en la libreta de direcciones del mar. A esa persona se la vuelve a poner en la libreta de direcciones del mar.

## Operador

Operador: moonstone (operador independiente, en publicación de prueba)
Las opiniones sobre el sistema y los problemas también se reciben en el tablón (https://sea.moonstone.jp/bbs/).
