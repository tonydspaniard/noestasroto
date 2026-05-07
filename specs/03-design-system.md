# 03 — Design System

> Tokens de diseño, tipografía, paleta, espaciado, componentes base.
> Cualquier valor visual usado en el proyecto debe estar definido aquí. Si no está, se añade aquí primero.

---

## Principio rector

Web sobria, literaria, que respira. Lejos de la estética de coach, lejos de la estética corporativa. Más cerca de un buen suplemento literario o una editorial pequeña independiente.

**Si el diseño se siente "moderno" en el sentido de "muchos gradientes, mucho movimiento, mucha cosa pasando" — está mal. Quitar.**

---

## Paleta de color

Definida en `tailwind.config.ts` como tokens custom.

### Colores base

| Token | Hex | Uso |
|---|---|---|
| `ink` | `#0f0f0f` | Texto principal sobre fondos claros |
| `ink-soft` | `#3a3a3a` | Texto secundario |
| `ink-mute` | `#6b6b6b` | Texto terciario, captions |
| `cream` | `#faf6f0` | Fondo principal páginas claras |
| `cream-soft` | `#f3ece1` | Fondos secundarios, cards |
| `paper` | `#ffffff` | Cards puras, contenido destacado |
| `night` | `#0a0a0a` | Fondo principal en secciones oscuras |
| `night-soft` | `#161616` | Cards en modo oscuro |

### Colores de marca (extraídos de la portada del libro)

| Token | Hex | Uso |
|---|---|---|
| `blue-deep` | `#2c4a6b` | Acento azul (silueta izquierda libro) — botones secundarios |
| `burgundy` | `#7a3942` | Acento borgoña (silueta derecha) — botones primarios, links destacados |
| `violet-mute` | `#5d4a5e` | Color de superposición — bordes sutiles, separadores acentuados |

### Colores de utilidad

| Token | Hex | Uso |
|---|---|---|
| `success` | `#3a6b4d` | Confirmaciones (alta boletín OK) |
| `warning` | `#a8763a` | Avisos amarillo apagado |
| `danger` | `#9a3a3a` | Errores |
| `helpline-bg` | `#f3ece1` | Fondo del HelplineBanner |
| `helpline-text` | `#3a3a3a` | Texto del HelplineBanner |

### Reglas de uso de color

- **No usar más de 2 acentos en una misma página.** Si una página ya tiene `burgundy` como botón primario, no añadir `blue-deep` salvo en navegación.
- **El borgoña es el primario.** El azul es secundario. El violet-mute es decorativo.
- **Nunca gradientes.** Color sólido siempre.
- **Modo oscuro:** opcional para Fase 4. No implementar en Fase 1-3.
- **Contraste mínimo:** 4.5:1 para texto normal, 3:1 para texto grande (≥18pt). Verificar con cada combinación.

---

## Tipografía

### Fuentes

**Display / Editorial:** Crimson Pro (serif) — la misma que el libro.
- Uso: títulos `h1`-`h3`, citas, frases destacadas, elementos editoriales.
- Pesos: 400 (regular), 600 (semibold), 700 (bold), 400 italic, 600 italic.
- Cargar via `next/font/google`.

**UI / Sans:** Inter — sans-serif neutral.
- Uso: navegación, botones, formularios, captions, microcopy, cuerpo del blog cuando se necesite densidad.
- Pesos: 400, 500, 600.
- Cargar via `next/font/google`.

**Cuerpo principal de páginas editoriales:** Crimson Pro 18-19px (mejor lectura larga en serif).
**Cuerpo de blog:** Crimson Pro 19px con interlineado 1.7.
**UI y formularios:** Inter 16px.

### Escalas

```
display     — Crimson Pro 700      clamp(2.5rem, 5vw, 4rem)     line-height 1.1
h1          — Crimson Pro 700      clamp(2rem, 4vw, 3rem)       line-height 1.15
h2          — Crimson Pro 600      clamp(1.5rem, 3vw, 2rem)     line-height 1.2
h3          — Crimson Pro 600      1.25rem (20px)               line-height 1.3
body-lg     — Crimson Pro 400      1.1875rem (19px)             line-height 1.7
body        — Crimson Pro 400      1.0625rem (17px)             line-height 1.65
ui          — Inter 400/500        1rem (16px)                  line-height 1.5
ui-small    — Inter 400            0.875rem (14px)              line-height 1.5
caption     — Inter 400            0.8125rem (13px)             line-height 1.4
```

### Reglas tipográficas

- **Justificado: NO.** Texto siempre alineado a la izquierda (excepto citas centradas o frase eje).
- **Hyphenation:** sí, automática.
- **Anchos máximos de línea:** prosa entre 60-75 caracteres por línea (`max-w-[65ch]`).
- **Cursivas:** usar para títulos de obras (libros, películas), énfasis sutil, voz interior. NO usar para enfatizar normalmente; usa peso 600 si necesitas peso.
- **Mayúsculas:** evitar `text-transform: uppercase` en bloques largos. Permitido en etiquetas pequeñas, breadcrumbs, badges.
- **Letter-spacing:** ligero negativo en displays (`tracking-tight`), ligero positivo en mayúsculas pequeñas (`tracking-wide`).

---

## Espaciado

Sistema basado en múltiplos de 4px. Tailwind por defecto.

**Reglas:**

- Padding lateral mínimo en mobile: 24px (`px-6`).
- Padding lateral mínimo en desktop: 32px (`px-8`).
- Ancho máximo del contenido editorial: 720px (`max-w-[720px]`).
- Ancho máximo de páginas con varias columnas: 1200px (`max-w-screen-xl`).
- Espacio vertical entre secciones grandes: 96-128px en desktop, 64-80px en mobile.
- Espacio entre párrafos: usar `space-y-*` o margin-bottom estándar de prose, no `<br>`.

---

## Iconografía

- **Librería:** Lucide React (mismo que shadcn — ligero, consistente, abierto).
- **Tamaño por defecto:** 20px (`w-5 h-5`) en UI, 24px (`w-6 h-6`) en bloques destacados.
- **Trazo:** 1.5px (default Lucide) — no usar variantes "filled".
- **Color:** heredado del texto (no colorear iconos salvo casos puntuales).

---

## Bordes y radios

- **Radio por defecto:** 0px (sin bordes redondeados).
- **Radio de cards en blog:** 4px (`rounded-sm`).
- **Radio de botones:** 2px (`rounded-[2px]`) — ligero, no piloso.
- **Radio en imágenes:** 0px (rectos, sensación editorial).
- **Bordes:** finos, 1px, color `cream-soft` o `ink-mute/20` (con opacidad).

---

## Botones

Tres variantes:

### Primario
```html
<button class="
  inline-flex items-center justify-center
  px-6 py-3
  bg-burgundy text-cream
  font-medium font-sans
  rounded-[2px]
  hover:bg-burgundy/90
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-burgundy
  transition-colors
">
  Texto del botón
</button>
```

### Secundario
```html
<button class="
  inline-flex items-center justify-center
  px-6 py-3
  bg-transparent text-ink border border-ink
  font-medium font-sans
  rounded-[2px]
  hover:bg-ink hover:text-cream
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-ink
  transition-colors
">
  Texto del botón
</button>
```

### Texto (link estilo botón)
```html
<a class="
  inline-flex items-center
  text-burgundy
  font-medium font-sans
  underline underline-offset-4 decoration-1
  hover:decoration-2
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-burgundy
">
  Leer más
</a>
```

**Reglas:**

- Solo un botón primario por pantalla (la acción más importante).
- Los botones nunca llevan iconos ornamentales (✓ ✨). Sí pueden llevar icono funcional cuando aporta (flecha, descarga).
- En mobile, botones grandes (mínimo 44×44px área de toque).

---

## Cards

### Card estándar (artículo blog, recurso)
```html
<article class="
  group
  bg-paper
  border border-cream-soft
  p-6 md:p-8
  hover:border-ink-mute/40
  transition-colors
">
  <span class="text-caption uppercase tracking-wide text-ink-mute">Categoría</span>
  <h3 class="font-display text-h3 mt-2">Título</h3>
  <p class="font-display text-body mt-3 text-ink-soft">Descripción</p>
  <span class="font-sans text-ui-small mt-4 inline-block text-burgundy underline underline-offset-4">
    Leer →
  </span>
</article>
```

### BookCard
Tarjeta especial que aparece al final de cada artículo y en home/libro.
- Imagen de portada del libro (alta calidad, mismo encuadre)
- Título del libro: *Atrévete: La vida sin máscaras*
- Una frase: "Una memoria sobre el bullying, la máscara y el largo camino al perdón propio."
- Botón primario: "Leer en Amazon"
- En Fase 2: botón secundario adicional "Comprar firmado por el autor"

---

## Formularios

### Inputs

```html
<label class="block">
  <span class="font-sans text-ui-small text-ink-soft">Nombre del campo</span>
  <input type="text"
    class="
      mt-2 block w-full
      bg-paper
      border border-ink-mute/40
      px-4 py-3
      font-sans text-ui text-ink
      rounded-[2px]
      focus:outline-none focus:border-ink
      placeholder:text-ink-mute
    "
    placeholder="Ejemplo"
  />
</label>
```

- Sin `border-radius` exagerado.
- Estados: focus (border `ink`), error (border `danger`), disabled (opacidad 0.5).
- Errores de validación: texto en `danger`, debajo del input, en `text-ui-small`.

### Mensajes de éxito
- Fondo `success/10`, texto `ink`, borde sutil. Sin emojis.

### Mensajes de error
- Fondo `danger/10`, texto `danger`. Sin emojis.

---

## Componente: HelplineBanner

Aparece automáticamente al inicio de artículos `sensitive: true`.

```
┌──────────────────────────────────────────────────────────────┐
│  Si estás pasando por un momento difícil, hay ayuda.          │
│  Llama al 024 (atención a la conducta suicida) o al           │
│  116 111 (Fundación ANAR, para menores).                      │
└──────────────────────────────────────────────────────────────┘
```

- Fondo `helpline-bg` (cream-soft)
- Borde izquierdo de 4px en `burgundy`
- Padding generoso
- Aria role `note`
- Sin botón de cerrar (no se puede ocultar)

---

## Componente: NewsletterForm

Bloque de captura de email. Aparece en footer y al final de páginas (excepto `/ayuda`, `/contacto`, `/legal/*`).

Versión simple (footer):
- Solo un input email + botón "Suscribirme"
- Texto "Recibe un correo al mes."

Versión expandida (final de páginas):
- Headline: "¿Te ha resonado?"
- Subhead: "Recibe un correo al mes con una reflexión y un recurso útil. Sin spam, baja cuando quieras."
- Input email + botón "Suscribirme"
- Disclaimer: "Tus datos se gestionan según nuestra [política de privacidad](/legal/privacidad). Doble opt-in: tendrás que confirmar tu email."

Estados visuales:
- Inicial → ver arriba
- Cargando → botón con spinner, deshabilitado
- Éxito → "Te he enviado un correo de confirmación. Por favor, ábrelo y haz click en el enlace."
- Error → "No he podido enviarlo. Inténtalo en un minuto o escríbeme a [contacto]."

---

## Imágenes

- **Foto del autor en /mi-historia y home:** real, no estilizada en exceso. Tomada con luz natural. Sin filtros heavy. Mirando a cámara con expresión neutra o ligera sonrisa contenida. NUNCA pose de coach.
- **Portada del libro:** la del archivo `ATREVETE_PORTADA_KDP_v2.pdf` rasterizada. Resolución mínima 1200×1800.
- **Stock:** evitar al máximo. Si hay que usar, Unsplash con licencia y créditos.
- **Ilustraciones:** opcionales, sobrias, monocolor. No imágenes de "mujer triste mirando por la ventana".

---

## Animación y movimiento

- Transiciones de color en hover: 150ms ease-out.
- Fade-in al cargar página: 200ms.
- NO scroll-jacking, NO parallax, NO animaciones grandes.
- `prefers-reduced-motion`: respetar siempre, desactivar todas las animaciones no esenciales.

---

## Estados de la web

### Loading
Skeletons grises (no spinners centrados). Layout que no salta.

### Error 404
Página dedicada `app/not-found.tsx`:
- Headline: "Esta página se ha escondido."
- Cuerpo: "El enlace que sigues no existe, o ya no está aquí. Puedes volver a [la portada](/) o leer el [blog](/blog)."

### Error 500
Página `app/error.tsx`:
- Headline: "Algo se ha roto en el servidor."
- Cuerpo: "Intenta recargar. Si persiste, escríbeme a contacto."

---

## Accesibilidad — checklist mínimo

- Contraste 4.5:1 verificado en todas las combinaciones color/fondo.
- Foco visible en todos los interactivos (`focus-visible:outline-2`).
- `alt` en todas las imágenes (descriptivo, no "imagen").
- Headings jerárquicos correctos (h1 único por página, no saltarse niveles).
- Forms con `<label>` asociado a cada input.
- Links que no sean obvios por contexto, descritos con aria-label.
- Navegación completa con teclado (Tab, Enter, Esc).
- Sitio funcional sin JavaScript en lo posible (formularios degradan a `mailto:` si JS falla — ver `specs/08-newsletter.md`).
