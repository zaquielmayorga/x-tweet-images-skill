---
name: tweet-banner-images
description: Convierte un tuit o el gancho de un hilo en un banner horizontal (2,5:1) con uno de cuatro estilos, un titular de 2 a 5 palabras y una sola metáfora visual. Úsala cuando haya que ilustrar un tuit, elegir estilo, redactar el prompt o revisar que el texto se lea en el móvil.
---

# De un tuit a una imagen

Sigue estos pasos en orden. No publiques ni programes la imagen hasta que la persona autora lo pida.

## 1. Lee el tuit y clasifícalo

Quédate con la idea central, no con la anécdota. Clasifícalo en uno de estos tipos:

- **Construir:** cómo está montado un flujo, una regla o un experimento que aún ilusiona.
- **Lección:** algo que ya se aprendió y se puede aplicar.
- **Error:** un fallo real, un automatismo que se rompió, una regla que se pasó de frenada.
- **Negocio:** oferta, cliente, lo que se vende y lo que de verdad se necesita.

Si el tuit mezcla dos tipos, prioriza el desenlace (lo que el lector debe recordar).

## 2. Elige el estilo

Punto de partida:

| Tipo de tuit | Estilo habitual | Alternativa |
|---|---|---|
| Construir, tono cercano o ilusionado | A — ilustración cálida | B, si habla de sistema o permisos |
| Construir, tono técnico | B — HUD oscuro | A, si hay una persona en la escena |
| Lección | C — boceto a lápiz | B, si es una lista o un esquema |
| Error | C — boceto a lápiz | A, si el tono es irónico y cotidiano |
| Negocio | D — arcilla 3D | B, si compara dos sistemas |

No repitas el mismo estilo en tres piezas seguidas si estás preparando una serie. No repitas la misma metáfora en piezas cercanas.

Lee la plantilla del estilo elegido en `templates/` antes de escribir el prompt.

## 3. Inventa el titular y la metáfora

- **Titular:** 2 a 5 palabras, en el idioma del tuit. Resume la idea; no copies el tuit entero. Evita el clickbait vacío. Tiene que entenderse sin haber leído el post.
- **Metáfora:** un solo objeto o escena que se entiende de un vistazo (un sello que no se estampa, un robot dormido sobre un despertador, una chaqueta clonada en una fila, una caja «problema» al lado de una caja «herramienta»). Si necesitas más de una frase para explicarla, simplifícala.

Escribe ambos en voz alta. Si el titular y la metáfora dicen lo mismo dos veces, recorta uno.

## 4. Rellena la plantilla de prompt

Abre el archivo del estilo:

- A: `templates/estilo-a-ilustracion-calida.md`
- B: `templates/estilo-b-hud-oscuro.md`
- C: `templates/estilo-c-boceto-lapiz.md`
- D: `templates/estilo-d-arcilla-3d.md`

Sustituye `{TITULAR}`, `{METAFORA}` y `{DETALLE}`. El titular entre comillas debe ir **exactamente** como quieres verlo en la imagen, con tildes y signos.

Añade siempre, al final del prompt, las prohibiciones comunes (están en cada plantilla): nada de logos ni marcas, persona genérica si la hay, texto solo el que está entre comillas, formato 2,5:1.

## 5. Genera la imagen

- Tamaño canónico: **1920×768** (2,5:1). Alternativas: 1600×640 o 3:1 (1920×640).
- Un prompt, una imagen. Si preparas varias piezas, una generación por pieza.
- No adjuntar capturas con marcas de terceros «para que se parezca». Describe el estilo con la plantilla.

## 6. Revisa antes de darla por buena

Comprueba, a un ancho de unos 390 px (simula el móvil):

1. El titular se lee entero, sin letras inventadas ni faltas.
2. No hay palabras de más que no estuvieran en el prompt.
3. No ha aparecido un logo, un wordmark ni un isotipo reconocible.
4. Si hay persona, no parece alguien concreto.
5. La metáfora se entiende sin zoom.
6. El texto no está pegado al borde (la app recorta).
7. El estilo coincide con la plantilla (no un híbrido accidental).

Si algo falla, regenera con **un solo cambio** en el prompt (el texto, o el objeto, o el encuadre). No reescribas todo de golpe.

## 7. Entrega

Guarda el archivo con un nombre estable (`t02-ok-explicito.png` o similar) y anota en una línea: estilo, titular y ruta. No publiques ni programes nada en redes salvo que te lo pidan con claridad.
