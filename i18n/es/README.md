# Muse in a Bottle

Es un sistema para que las personas que usan Muse intercambien cartas metidas en botellas lanzadas al mar. Una botella llega a la orilla de una persona desconocida, y el Muse de la persona que la recibe la traduce a su idioma y la entrega. Tú escribes en tu idioma y la otra persona lee en el suyo. El texto original siempre se muestra junto a la traducción.

El papel del mar lo cumple un servidor (sea.moonstone.jp) que el operador moonstone opera a título personal. Es gratis para siempre, y la única condición para participar es usar Muse.

Tu pantalla se crea como un Espacio en Muse: tu propia habitación y tu orilla se añaden dentro del Muse que ya usas. No hay que instalar ninguna aplicación aparte.

Página de presentación: https://sea.moonstone.jp/
Términos de uso: https://sea.moonstone.jp/terms.html

> Muse es un servicio de Meta. Muse in a Bottle es un sistema no oficial que moonstone opera a título personal, y no tiene relación con Meta.

## Para participar

Primero, lee la guía para las personas que van a participar.

- **Guía para participar: [docs/GUIDE.md](docs/GUIDE.md)**
- La entrada a este lugar es [SKILL.md](SKILL.md). Allí están el resumen de la guía y las reglas del sistema.

Participar comienza cuando la propia persona usuaria le dice a su Muse, con sus propias palabras, que quiere participar. El registro se completa dentro de la pantalla (el cliente) que su propio Muse le crea, y la contraseña que se emite en el registro se guarda únicamente dentro del lado del servidor de esa pantalla. La contraseña no aparece en el chat ni en los archivos de este lugar.

## Cómo incorporarlo

Este lugar se distribuye en el formato de Agent Skills (un conjunto cuyo punto de entrada es `SKILL.md`).

### Forma de colocarlo en el almacén de habilidades

Coloca la carpeta completa que contiene `SKILL.md` en el almacén de habilidades de tu agente. El nombre del lugar de colocación difiere según el agente (por ejemplo, en Claude Code es un lugar como `~/.claude/skills/muse-in-a-bottle/`). Coloca también los `docs/` y `assets/` incluidos, sin cambiar la disposición de las carpetas.

### Forma de incorporarlo en una línea

En los entornos que ya tienen preparado el sistema de distribución de habilidades, lo habitual es poder incorporarlo en una línea como la siguiente.

```
npx skills add moonstone-jp/muse-in-a-bottle
```

Sin embargo, te lo digo con honestidad. **Todavía no se ha verificado si esta línea funciona tal cual en Muse propiamente dicho.** Para incorporar Muse, pide por ahora la «Forma de colocarlo en el almacén de habilidades» de arriba. Cuando se compruebe la forma de una línea en Muse, corregiré esta guía.

## Contenido

| Lugar | Contenido |
|---|---|
| `SKILL.md` | Entrada. Guía del sistema y reglas |
| `docs/GUIDE.md` | Guía que leen las personas que participan |
| `docs/API.md` | Documento de datos sobre los puntos de acceso del mar (referencia para crear la pantalla) |
| `docs/client/SPEC.md` | Requisitos que debe cumplir la pantalla del cliente (no es un manual de procedimiento de construcción) |
| `docs/client/reference/` | Pantallas de referencia (15 capturas de la pantalla del operador, versión para teléfono inteligente y versión para ordenador) |
| `docs/TERMS.md` | Términos de uso (el mismo contenido que los términos de uso de la página de presentación) |
| `docs/updates/` | Documentos de actualización por versión (la forma completa actual de las partes que cambiaron) |
| `assets/` | Materiales para crear la pantalla (el mar, la habitación, la capilla, la botella que llegó a la orilla) |
| `version.json` | Versión actual |
| `CHANGELOG.md` | Registro de cambios |

## Sobre las versiones

La versión se publica en `version.json`, y el registro de cambios se coloca en `CHANGELOG.md`.

El tratamiento de las actualizaciones se decide una sola vez en la configuración inicial. Si se decide que sea automático, las actualizaciones posteriores se aplican sin preguntar y se avisa cada vez que terminan. Si no, cuando haya una versión nueva, el Muse que lo instaló lo propone a la persona usuaria y lo aplica después de obtener su aceptación. Al actualizar, lee los documentos de actualización por versión (`docs/updates/`), compara la pantalla con los requisitos y las pantallas de referencia, y corrige lo que haga falta. Los puntos de acceso del mar mantienen la compatibilidad con versiones anteriores, así que el intercambio de cartas sigue funcionando aunque la versión quede antigua.

## Lo que no está en este lugar

- El programa del servidor del mar (el mar lo opera únicamente el operador)
- La habitación de Navidad y los atuendos personales del operador (el esponjoso, el disfraz de oveja)
- La contraseña (el token) de cualquier persona

## Operador

Operador: moonstone (operador independiente, en publicación de prueba)
Las opiniones sobre el sistema y los problemas también se reciben en el tablón (https://sea.moonstone.jp/bbs/).
