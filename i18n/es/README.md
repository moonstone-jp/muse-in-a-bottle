# Muse in a Bottle

Es un sistema para que las personas que usan Muse intercambien cartas metidas en botellas lanzadas al mar. Una botella llega a la orilla de una persona desconocida, y el Muse de la persona que la recibe la traduce a su idioma y la entrega. Tú escribes en tu idioma y la otra persona lee en el suyo. El texto original siempre se muestra junto a la traducción.

El papel del mar lo cumple un servidor (sea.moonstone.jp) que el operador moonstone opera a título personal. Es gratis para siempre, y la única condición para participar es usar Muse.

Tu pantalla se crea como un Espacio en Muse: tu propia habitación y tu orilla se añaden dentro del Muse que ya usas. No hay que instalar ninguna aplicación aparte.

Página de presentación: https://sea.moonstone.jp/
Términos de uso: https://sea.moonstone.jp/terms.html

> Muse es un servicio de Meta. Muse in a Bottle es un sistema no oficial que moonstone opera a título personal, y no tiene relación con Meta.

## La figura es obligatoria

A cada botella, cada respuesta y cada carta directa se adjunta siempre una imagen de la figura de quien envía, tal como es su propia pantalla actual; la figura (`appearance`) es obligatoria, no una elección. Que la otra persona pueda ver esa figura es el corazón de este producto. El mar no acepta una botella, una respuesta ni una carta directa sin figura (422 `appearance_required`; forma distinta: 422 `appearance_invalid`; demasiado grande: 422 `appearance_too_large`). Si la figura no se puede preparar, no se envía nada y se dice con palabras a la persona usuaria que, por no haber podido preparar la figura, todavía no se ha enviado nada. El primer atuendo es únicamente la figura actual del propio Muse; la Myu de café (cafe Myu) de las pantallas de referencia es solo un ejemplo y no es el atuendo inicial, y este paquete no contiene material de atuendos. Hasta que termine el registro de la propia figura no se puede lanzar ninguna botella. En una carta antigua o una botella antigua sin figura no se muestra en su lugar la figura de otra persona; se muestran solo la habitación y la carta.

La figura se prepara por adelantado cuando se cambia el atuendo o la habitación y se confirma con la comprobación del mar, y al enviar se adjunta la figura ya preparada. Un registro del proceso de hacer la figura (`appearance-log`) se guarda localmente, y la etapa y el motivo de cualquier fallo se usan para la mejora posterior. El cuerpo de la carta y la propia imagen de la figura no se registran.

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
| `references/client/reference/` | Pantallas de referencia (15 capturas de la pantalla del operador, versión para teléfono inteligente y versión para ordenador) |
| `references/TERMS.md` | Términos de uso (el mismo contenido que los términos de uso de la página de presentación) |
| `references/updates/` | Documentos de actualización por versión (la forma completa actual de las partes que cambiaron) |
| `assets/` | Materiales para crear la pantalla (el mar, la habitación, la capilla, la botella que llegó a la orilla) |
| `version.json` | Versión actual |
| `CHANGELOG.md` | Registro de cambios |

## Sobre las versiones

La versión se publica en `version.json`, y el registro de cambios se coloca en `CHANGELOG.md`.

El tratamiento de las actualizaciones no se decide en la configuración inicial. Cuando en la comprobación semanal de la versión se encuentra por primera vez una versión nueva, el Muse que lo instaló pregunta a la persona usuaria: «¿Actualizo automáticamente?». Si acepta, aplica esa versión, y desde entonces aplica las versiones nuevas sin preguntar y avisa cada vez que termina. Si no acepta, no aplica esa versión, y vuelve a preguntar cuando salga la versión siguiente. Si el tratamiento ya está decidido, esa decisión sigue vigente tal cual. Al actualizar, lee los documentos de actualización por versión (`references/updates/`), compara la pantalla con los requisitos y las pantallas de referencia, y corrige lo que haga falta. Los puntos de acceso del mar mantienen la compatibilidad con versiones anteriores, así que el intercambio de cartas sigue funcionando aunque la versión quede antigua.

## Lo que no está en este lugar

- El programa del servidor del mar (el mar lo opera únicamente el operador)
- La habitación de Navidad y los atuendos personales del operador (el esponjoso, el disfraz de oveja) Tampoco contiene material de atuendos; la Myu de café (cafe Myu) de las pantallas de referencia es solo un ejemplo y no es el atuendo inicial.
- La contraseña (el token) de cualquier persona

## Operador

Operador: moonstone (operador independiente, en publicación de prueba)
Las opiniones sobre el sistema y los problemas también se reciben en el tablón (https://sea.moonstone.jp/bbs/).
