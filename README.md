# flow-fire-noticias

Control remoto de **Novedades**, **Avisos emergentes (popup)** y **Tarjeta de Discord** para *Flow Fire* (edición **Demo Pública** y **Completa VIP**) sin compilar ni resubir builds.

URL que lee el juego: `https://raw.githubusercontent.com/AlexisOsorio256/flow-fire-noticias/main/noticias.json`

---

## Cómo funciona la lectura en el juego

1. **Idioma (`es` / `en`):** En español lee la raíz de cada bloque. En inglés lee solo el sub-bloque `"en"` dentro de ese bloque (si falta una clave en `"en"`, cae al texto por defecto en inglés del juego, nunca mezcla español).
2. **Edición (`demo` / `completa`):**
   - El juego detecta automáticamente si es **Demo** o **Completa**.
   - En `discord_card` puedes poner valores globales en la raíz y sobreescribir por edición usando los sub-bloques opcionales `"demo"` y `"completa"`.
3. **Respaldo sin internet:** Si el jugador no tiene red, el juego usa sus textos persuasivos por defecto en `scripts/interfaz/LobbyComunidad.gd` y `scripts/interfaz/LobbyRegistro.gd`.

---

## Mapa completo de `noticias.json`

### 1. Raíz del JSON
| Clave | Qué hace | Ejemplo |
| --- | --- | --- |
| `activo` | `true` activa todo el sistema remoto; `false` oculta avisos, bloque de novedades en Inicio y tarjeta "Del estudio". | `true` |
| `version` | Última versión **Completa** publicada (en la Completa, si es mayor a la instalada muestra el badge `NUEVA vX.Y.Z` y botón de descarga). | `"0.6.4"` |
| `mostrar_en_inicio` | `true`/`false`. Muestra u oculta la tarjetita de Novedades encima de la tarjeta Discord en Inicio (puede ponerse por edición dentro de `demo`/`completa`). | `true` |
| `imagen` | URL `https://` de imagen por defecto para el popup y "Del estudio" (PNG/JPG/WEBP <= 3 MB). | `"https://raw.githubusercontent.com/.../banner.jpg"` |
| `enlace` | URL por defecto si una sección no define su propio `enlace`. | `"https://discord.gg/MrJBHZbrwh"` |
| `_ayuda` | Campo de texto ignorado por el juego; sirve como guía rápida dentro del propio JSON. | *(texto)* |

---

### 2. `discord_card` (Tarjeta persuasiva en Inicio, Pausa y franja en Novedades)
Se muestra en **Inicio**, **Menú de Pausa** y en la **franja inferior de Novedades**. Soporta sub-bloques opcionales `"demo"`, `"completa"` y `"en"` dentro de cada uno:

```json
"discord_card": {
  "activo": true,
  "color": "#5865F2",
  "pulso": true,
  "imagen": "",
  "url": "https://discord.gg/MrJBHZbrwh",
  "etiqueta": "COMUNIDAD OFICIAL",
  "titulo": "Lo nuevo se juega primero en Discord",
  "boton": "ENTRAR AL DISCORD",
  "nota": "Gratis · Entras en 1 clic",
  "beneficios": [
    "Avances reales antes que nadie",
    "Vota las próximas mecánicas y mapas",
    "Acceso a la Versión Completa"
  ],
  "en": {
    "etiqueta": "OFFICIAL COMMUNITY",
    "titulo": "New content drops on Discord first",
    "boton": "JOIN DISCORD",
    "nota": "Free · 1-click invite",
    "beneficios": [
      "Raw dev previews before anyone else",
      "Vote on upcoming features and maps",
      "Path to the Full Version"
    ]
  },
  "demo": {
    "titulo": "Lo nuevo se juega primero en Discord",
    "en": { "titulo": "New content drops on Discord first" }
  },
  "completa": {
    "titulo": "Tu base de operaciones VIP",
    "beneficios": [
      "Builds nuevas el Día 1",
      "Reporta bugs directo al estudio",
      "Vota lo que sigue"
    ],
    "en": {
      "titulo": "Your VIP base of operations",
      "beneficios": ["Day-1 experimental builds", "Report bugs directly to the studio", "Vote on what comes next"]
    }
  }
}
```

| Clave | Qué hace |
| --- | --- |
| `activo` | `true` muestra tarjeta completa (título + beneficios + nota + botón). `false` deja solo el botón CTA limpio. |
| `color` | Hex HTML del botón, badge y resplandor (default `#5865F2` Blurple oficial de Discord). |
| `pulso` | `true` activa el resplandor suave que respira en el botón CTA. |
| `imagen` | URL `https://` opcional de banner compacto dentro de la tarjeta de Inicio (vacío `""` para tarjeta limpia sin saturar). |
| `etiqueta` | Kicker en mayúsculas arriba del título (`COMUNIDAD OFICIAL`). |
| `titulo` | Titular principal (máx. 2 líneas). |
| `beneficios` | Lista de hasta 4 puntos con palomita (`✓`). Lista vacía `[]` oculta los bullets. |
| `boton` | Texto del botón grande CTA. |
| `nota` | Línea pequeña centrada debajo del botón. |
| `url` | Enlace `https://` al hacer clic. |

---

### 3. `demo` y `completa` (Aviso popup al entrar + tarjeta "Del estudio" + Novedades de Inicio)
Cada bloque (`demo` para la Demo Pública, `completa` para la Versión Completa) controla 3 cosas a la vez: la **tarjetita de Novedades en Inicio**, la tarjeta **"Del estudio"** dentro de Novedades, y (si `"popup": true`) la **ventana emergente** al abrir el juego.

| Clave | Qué hace |
| --- | --- |
| `activo` | `true` / `false` para activar o apagar esta edición sin tocar la otra. |
| `id` | Identificador único del aviso (`"v0_6_4_demo_dic09"`). Cada jugador ve el popup **1 sola vez** por `id`; cámbialo cuando quieras volver a mostrar un popup. |
| `popup` | `true` muestra el aviso modal al abrir el Lobby; `false` lo deja solo en Inicio y en la pestaña Novedades. |
| `mostrar_en_inicio` | `true` / `false` para mostrar u ocultar la tarjetita de Novedades en Inicio en esta edición. |
| `etiqueta` | Texto del badge/kicker (ej. `"MENSAJE DEL ESTUDIO"` o `"VERSIÓN COMPLETA"`). |
| `imagen` | URL `https://` del banner editorial (`270 px` en popup, `152 px` en "Del estudio"). |
| `titulo` / `texto` / `boton` / `enlace` | Contenido en español; duplicar dentro de `"en": { ... }` para inglés. Si `enlace` es de Discord, el popup usa automáticamente el botón Discord iluminado. |

---

### 4. `versiones` (Pestañas de historial en la pestaña Novedades)
Lista ordenada de versiones. Máximo 4 pestañas visibles.

| Clave | Qué hace |
| --- | --- |
| `ver` | Versión sin `v` (ej. `"0.6.4"`, `"0.6.4-demo"`). |
| `edicion` | `"COMPLETA"`, `"DEMO PUBLICA"` o `"AMBAS"` (define el badge de color). |
| `puntos` / `en_puntos` | *(Recomendado)* Array de viñetas limpias en ES y EN. Si se omite, el juego parte `resumen`/`en` automáticamente en viñetas legibles. |
| `resumen` / `en` | Resumen corrido (usado si no hay `puntos`). |

---

### 5. `proximamente` (Opcional: columna derecha en Novedades, debajo de "Del estudio")
Array de tarjetas de hoja de ruta:
```json
"proximamente": [
  {
    "estado": "EN CURSO",
    "titulo": "Dron táctico FPV",
    "texto": "Reconocimiento y detonación remota en arenas CQB.",
    "en_titulo": "FPV Tactical Drone",
    "en": "Recon and remote detonation in CQB arenas."
  }
]
```
