# Skill: imágenes para tuits

Guía reutilizable para convertir un tuit (o el gancho de un hilo) en un banner horizontal con un titular corto y una metáfora visual clara.

Este repositorio **no incluye imágenes de referencia de terceros**, cuentas personales ni textos reales publicados. Solo hay instrucciones, plantillas de prompt y ejemplos genéricos.

---

## Español

### Qué resuelve

Cuando un tuit explica una idea de producto, un error o una lección, una imagen ancha bien hecha retiene más la mirada que un muro de texto. Esta skill fija **cuatro estilos** y un método para pasar del texto a un prompt listo para un modelo de imagen.

### Los cuatro estilos

| Código | Estilo | Cuándo usarlo |
|---|---|---|
| A | Ilustración cálida (acuarela o anime suave) | Construir, experimentos, tono humano o cercano |
| B | Interfaz oscura tipo HUD | Sistemas, permisos, arquitectura, listas técnicas |
| C | Boceto editorial a lápiz | Lecciones y errores; una metáfora que se abre o se desmonta |
| D | Figuras 3D de arcilla o juguete | Negocio, oferta, equipos, lo que se vende frente a lo que se necesita |

No hace falta un estilo por tipo de tuit de forma rígida, pero la tabla anterior es el punto de partida. Si dudas, elige la metáfora primero y el estilo después.

### Formato

- Banner horizontal **2,5:1** (recomendado: 1920×768 o 1600×640). También vale 3:1. Evita 1:1 y 9:16.
- Titular en el idioma del tuit, **2 a 5 palabras**, grande y legible en un móvil de ~390 px de ancho, sin zoom.
- Una sola metáfora visual. Márgenes laterales generosos para que la app no recorte el texto.
- Ortografía correcta. El texto que deba aparecer en la imagen se escribe entre comillas en el prompt, literal.

### Prohibiciones

- Nada de logos, wordmarks ni isotipos de marcas (herramientas, redes, modelos, empresas). Si hay que representar una herramienta, usa un objeto genérico: cubo, robot de arcilla, carpeta, interruptor, sello.
- Si aparece una persona, que sea genérica e irreconocible. Nunca el retrato de alguien real ni una cara inventada que parezca una persona concreta.
- No incluyas en este repo (ni en los prompts que publiques) nombres propios, correos, rutas de tu máquina, clientes ni tuits reales.

### Cómo usarla

1. Lee `SKILL.md` de principio a fin.
2. Clasifica el tuit: construir, lección, error o negocio.
3. Elige estilo, metáfora y titular.
4. Rellena la plantilla de `templates/` que corresponda.
5. Genera la imagen con el modelo que uses habitualmente, a 2,5:1.
6. Revisa en un ancho de móvil: tildes, palabras enteras, contraste, logos accidentales. Si falla, regenera con un único cambio.

Hay tres recorridos completos en `examples/`.

### Contenido del repo

```
SKILL.md                 Método paso a paso
templates/               Una plantilla por estilo
examples/                Tres ejemplos genéricos
LICENSE                  MIT
README.md                Este archivo (español e inglés)
```

### Licencia

MIT. Ver `LICENSE`.

---

## English

### What this is

A reusable guide for turning a tweet (or the hook of a thread) into a wide banner with a short headline and one clear visual metaphor.

This repository **does not ship third-party reference images**, personal accounts, or real published posts. It only contains instructions, prompt templates, and generic examples.

### The four styles

| Code | Style | Use it for |
|---|---|---|
| A | Warm illustration (watercolor or soft anime) | Building, experiments, a human or friendly tone |
| B | Dark HUD-like interface | Systems, permissions, architecture, technical lists |
| C | Editorial pencil sketch | Lessons and mistakes; a metaphor that opens or comes apart |
| D | Clay or toy 3D figures | Business, offers, teams, what you sell versus what people need |

The table is a starting point, not a hard rule. When unsure, pick the metaphor first and the style second.

### Format

- Wide banner, **2.5:1** (recommended: 1920×768 or 1600×640). 3:1 is also fine. Avoid 1:1 and 9:16.
- Headline in the same language as the tweet, **2 to 5 words**, large enough to read on a ~390 px-wide phone without zooming.
- One visual metaphor. Generous side margins so the app does not crop the text.
- Correct spelling. Any words that must appear in the image go in quotes in the prompt, verbatim.

### Do not

- Do not use logos, wordmarks, or recognizable brand marks (tools, networks, models, companies). To stand in for a tool, use a generic object: a cube, a clay robot, a folder, a switch, a stamp.
- If a person appears, they must be generic and unrecognizable. Never a real portrait, and never a made-up face that looks like a specific person.
- Do not put names, email addresses, machine paths, client names, or real tweets in this repo or in any prompt you publish.

### How to use it

1. Read `SKILL.md` all the way through.
2. Classify the tweet: building, lesson, mistake, or business.
3. Choose a style, a metaphor, and a headline.
4. Fill in the matching template in `templates/`.
5. Generate the image with your usual model, at 2.5:1.
6. Check it at phone width: spelling, full words, contrast, accidental logos. If it fails, regenerate with one change only.

See `examples/` for three full walk-throughs.

### License

MIT. See `LICENSE`.
