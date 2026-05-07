# DESIGN.md — noestasroto.com

> Sistema de diseño formal para agentes de código (Claude Code, Cursor, Codex). Sigue el formato [Stitch DESIGN.md](https://stitch.withgoogle.com/docs/design-md/format/) de 9 secciones.
>
> **Fuente de verdad larga:** ver `specs/03-design-system.md`. Si hay contradicción, prevalece la spec.

---

## 0. Product Brief

`noestasroto.com` es una web editorial sobre bullying, máscaras emocionales y el camino al perdón propio. Acompaña a quien sufrió o sufre acoso —y a sus familias— ofreciendo recursos verificados, reflexiones honestas y el libro *Atrévete: La vida sin máscaras*.

Audiencia: adultos con secuelas de bullying, padres de menores afectados, profesionales educativos. Intención del UI: que la persona se sienta escuchada, encuentre lo que necesita en menos de dos clics, y nunca tenga la sensación de estar en una landing comercial.

**Una frase rectora atraviesa todo el sitio:** *"No estás roto. Estás escondido."*

---

## 1. Visual Theme & Atmosphere

| Atributo | Valor |
|---|---|
| **Mood** | Editorial sobrio, cálido, literario. Cercano a un suplemento dominical o una editorial pequeña. |
| **Density** | Generosa. Mucho espacio en blanco. La página respira. |
| **Tone** | Honesto, contenido, sin floreos. Sin lenguaje motivacional ni tech-fríe. |
| **Visual reference** | Craig Mod (craigmod.com), The Marginalian, Cheryl Strayed, Anne Lamott. |
| **Anti-reference** | Mark Manson, Tony Robbins, Brené Brown 2024+. Webs de coach, infoproducto, SaaS dark mode. |
| **Design philosophy** | *"Una librería en lugar de una landing."* Si el diseño se siente "moderno" en sentido de "muchos gradientes, mucho movimiento, mucha cosa pasando" — está mal. |

### Atmósfera cromática

Toda la paleta tiene **subtono cálido**. No hay grises azules, no hay tech-cool. Los grises del proyecto tienen subtono marrón-violáceo (heredado del color de superposición del libro). El "negro" nunca es `#000`, es `#0f0f0f` con calidez. El "blanco" nunca es `#ffffff`, es `#faf6f0` (crema).

### Tres acentos derivados de la portada del libro

La identidad visual nace de la portada de *Atrévete*: dos siluetas que se solapan. La silueta izquierda es **azul profundo**, la derecha **borgoña**, la zona compartida **violeta apagado**. Esos tres colores son los acentos del sitio.

---

## 2. Color Palette & Roles

### Surfaces (fondos)

| Token | Hex | Rol |
|---|---|---|
| `cream` | `#faf6f0` | Fondo principal de páginas claras. NUNCA usar `#ffffff`. |
| `cream-soft` | `#f3ece1` | Fondos secundarios, cards en zonas crema, HelplineBanner. |
| `paper` | `#ffffff` | Cards aisladas sobre fondo crema cuando se quiere contraste extra. Usar con moderación. |
| `night` | `#0a0a0a` | Fondo oscuro (secciones puntuales, footer si se decide oscuro). Reservado. |
| `night-soft` | `#161616` | Cards en fondo oscuro. Reservado. |

### Text (texto)

| Token | Hex | Rol |
|---|---|---|
| `ink` | `#0f0f0f` | Texto principal sobre fondos claros. El "negro" del proyecto. Cálido, no `#000`. |
| `ink-soft` | `#3a3a3a` | Texto secundario, cuerpos de tarjeta, descripciones. |
| `ink-mute` | `#6b6b6b` | Texto terciario, captions, metadatos (fechas, tiempo de lectura). |

### Brand accents (extraídos del libro)

| Token | Hex | Rol |
|---|---|---|
| `burgundy` | `#7a3942` | **Acento primario.** Botones primarios, links destacados, bordes de HelplineBanner. Silueta derecha de la portada. |
| `blue-deep` | `#2c4a6b` | Acento secundario. Categoría "Para padres" del blog, elementos secundarios. Silueta izquierda. |
| `violet-mute` | `#5d4a5e` | Acento decorativo. Categoría "Adultos" del blog, separadores acentuados. Zona de superposición. |

### Status (estado)

| Token | Hex | Rol |
|---|---|---|
| `success` | `#3a6b4d` | Confirmación (alta de boletín OK). Verde sobrio, terroso. |
| `warning` | `#a8763a` | Avisos. Amarillo apagado. |
| `danger` | `#9a3a3a` | Errores de validación. |

### Borders (bordes)

| Token | Valor | Rol |
|---|---|---|
| `border-default` | `#e8e2d6` (cream-soft + 5%) | Bordes de cards, separadores. |
| `border-strong` | `#0f0f0f / 20%` | Bordes en hover, focus visible. |

### Reglas duras de color

1. **Nunca `#ffffff`** como fondo de página. Siempre `cream` o `paper` como excepción.
2. **Nunca `#000000`** como texto. Siempre `ink` (`#0f0f0f`).
3. **Nunca grises azules** (cool grays). Todos los grises del sitio son cálidos.
4. **Nunca gradientes.** Color sólido siempre.
5. **Máximo 2 acentos por página.** Si una página ya usa `burgundy` como botón primario, no añadir `blue-deep` salvo en navegación.
6. **El `burgundy` es el primario.** El `blue-deep` es secundario. El `violet-mute` es decorativo.
7. **Contraste mínimo:** 4.5:1 para texto normal, 3:1 para texto ≥18pt. Verificar cada combinación.
8. **Modo oscuro:** no en Fase 1-3. Reservado para Fase 4 si se decide.

---

## 3. Typography Rules

### Fuentes

| Familia | Uso | Pesos | Cómo cargar |
|---|---|---|---|
| **Crimson Pro** (serif) | Títulos, citas, frases destacadas, cuerpo editorial. | 400, 600, 700, 400 italic, 600 italic | `next/font/google` |
| **Inter** (sans) | UI: navegación, botones, formularios, captions, microcopy. | 400, 500, 600 | `next/font/google` |

### Type scale

| Nivel | Familia | Peso | Tamaño | Line-height | Cuándo usarlo |
|---|---|---|---|---|---|
| `display` | Crimson Pro | 700 | `clamp(2.5rem, 5vw, 4rem)` | 1.1 | Hero de la home, frase eje. Una vez por página, máximo. |
| `h1` | Crimson Pro | 700 | `clamp(2rem, 4vw, 3rem)` | 1.15 | Título único de cada página. |
| `h2` | Crimson Pro | 600 | `clamp(1.5rem, 3vw, 2rem)` | 1.2 | Apartados grandes dentro de un artículo. |
| `h3` | Crimson Pro | 600 | `1.25rem` (20px) | 1.3 | Subapartados. Títulos de cards. |
| `body-lg` | Crimson Pro | 400 | `1.1875rem` (19px) | 1.7 | Cuerpo de blog y páginas editoriales largas. |
| `body` | Crimson Pro | 400 | `1.0625rem` (17px) | 1.65 | Cuerpo estándar (cards, descripciones largas). |
| `ui` | Inter | 400 / 500 | `1rem` (16px) | 1.5 | Navegación, botones, formularios. |
| `ui-small` | Inter | 400 | `0.875rem` (14px) | 1.5 | Texto auxiliar de UI. |
| `caption` | Inter | 400 | `0.8125rem` (13px) | 1.4 | Metadatos, fechas, breadcrumbs. |

### Reglas tipográficas

- **No justificar.** Texto siempre alineado a la izquierda. Excepción: citas centradas o frase eje en hero.
- **Hyphenation automática** sí (`hyphens: auto`).
- **Ancho máximo de prosa:** 60-75 caracteres por línea (`max-w-[65ch]`).
- **Cursivas** solo para títulos de obras, énfasis sutil, voz interior. Para enfatizar, usar peso 600.
- **Mayúsculas en bloques largos:** prohibido. Permitido en etiquetas pequeñas, breadcrumbs, badges (con `tracking-wide`).
- **Letter-spacing:** ligero negativo en displays (`tracking-tight`), ligero positivo en mayúsculas pequeñas.
- **Line-height mínimo del cuerpo:** 1.65. No bajarlo. La generosidad sostiene el carácter editorial.
- **Combinación serif/sans es la identidad.** No mezclar (no headlines en Inter, no body en Crimson dentro de UI). El split serif-sans **es** la firma.

---

## 4. Component Stylings

### Botón primario

```html
<button class="
  inline-flex items-center justify-center
  px-6 py-3
  bg-[#7a3942] text-[#faf6f0]
  font-medium text-base font-sans
  rounded-[2px]
  hover:bg-[#7a3942]/90
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#7a3942]
  transition-colors
  min-h-[44px]
">
  Texto del botón
</button>
```

**Reglas:** uno por pantalla (la acción más importante). Sin iconos ornamentales.

### Botón secundario

```html
<button class="
  inline-flex items-center justify-center
  px-6 py-3
  bg-transparent text-[#0f0f0f] border border-[#0f0f0f]
  font-medium text-base font-sans
  rounded-[2px]
  hover:bg-[#0f0f0f] hover:text-[#faf6f0]
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#0f0f0f]
  transition-colors
  min-h-[44px]
">
  Texto del botón
</button>
```

### Link estilo botón (texto)

```html
<a class="
  inline-flex items-center
  text-[#7a3942]
  font-medium text-base font-sans
  underline underline-offset-4 decoration-1
  hover:decoration-2
  focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[#7a3942]
">
  Leer más
</a>
```

### Card (artículo de blog, recurso)

```html
<article class="
  group
  bg-[#ffffff]
  border border-[#e8e2d6]
  p-6 md:p-8
  rounded-sm
  hover:border-[#0f0f0f]/40
  transition-colors
">
  <span class="text-[0.8125rem] uppercase tracking-wide text-[#6b6b6b] font-sans">
    Categoría
  </span>
  <h3 class="font-serif text-[1.25rem] font-semibold mt-2 leading-tight text-[#0f0f0f]">
    Título
  </h3>
  <p class="font-serif text-[1.0625rem] leading-[1.65] mt-3 text-[#3a3a3a]">
    Descripción de 2-3 líneas.
  </p>
  <span class="font-sans text-[0.875rem] mt-4 inline-block text-[#7a3942] underline underline-offset-4">
    Leer →
  </span>
</article>
```

### Input

```html
<label class="block">
  <span class="font-sans text-[0.875rem] text-[#3a3a3a]">Nombre del campo</span>
  <input type="text"
    class="
      mt-2 block w-full
      bg-[#ffffff]
      border border-[#0f0f0f]/30
      px-4 py-3
      font-sans text-base text-[#0f0f0f]
      rounded-[2px]
      focus:outline-none focus:border-[#0f0f0f]
      placeholder:text-[#6b6b6b]
    "
    placeholder="Ejemplo"
  />
</label>
```

### HelplineBanner (componente crítico)

Aparece automáticamente al inicio de artículos sensibles, en `/contacto`, y al final de `/mi-historia`.

```html
<aside role="note" class="
  bg-[#f3ece1]
  border-l-4 border-[#7a3942]
  px-6 py-5
  my-8
">
  <p class="font-serif text-[1.0625rem] leading-[1.65] text-[#3a3a3a]">
    <strong class="text-[#0f0f0f]">Si lo estás pasando mal, hay ayuda real.</strong>
    Llama al <a href="tel:024" class="text-[#7a3942] underline underline-offset-2">024</a>
    (atención a la conducta suicida) o al
    <a href="tel:116111" class="text-[#7a3942] underline underline-offset-2">116 111</a>
    (Fundación ANAR, menores).
    Más recursos en <a href="/ayuda" class="text-[#7a3942] underline underline-offset-2">la página de ayuda</a>.
  </p>
</aside>
```

**Sin botón de cerrar.** No se puede ocultar. Es deliberado.

### Navigation (header)

```html
<header class="
  border-b border-[#e8e2d6]
  bg-[#faf6f0]/95 backdrop-blur-sm
  sticky top-0 z-40
">
  <nav class="max-w-screen-xl mx-auto px-6 md:px-8 py-4 flex items-center justify-between">
    <a href="/" class="font-serif text-[1.25rem] font-semibold text-[#0f0f0f] tracking-tight">
      noestasroto.com
    </a>
    <ul class="flex gap-6 md:gap-8 font-sans text-base">
      <li><a href="/libro" class="text-[#0f0f0f] hover:text-[#7a3942]">El libro</a></li>
      <li><a href="/mi-historia" class="text-[#0f0f0f] hover:text-[#7a3942]">Mi historia</a></li>
      <li><a href="/blog" class="text-[#0f0f0f] hover:text-[#7a3942]">Blog</a></li>
      <li>
        <a href="/ayuda" class="text-[#7a3942] font-medium hover:underline underline-offset-4">
          Ayuda
        </a>
      </li>
    </ul>
  </nav>
</header>
```

**Nota:** "Ayuda" siempre destacado en `burgundy`. No se puede esconder.

### NewsletterForm (versión expandida)

Headline + subhead + input + botón + disclaimer. Ver `specs/08-newsletter.md` para detalle de estados (idle/loading/success/error). Estilo:

- Padding generoso (`py-12 md:py-16`)
- Fondo `cream-soft` o sin fondo (depende de la página)
- Headline en `h2`, subhead en `body`
- Input + botón en una fila en desktop, apilados en mobile
- Disclaimer en `caption` debajo

---

## 5. Layout Principles

### Spacing scale

Sistema basado en múltiplos de 4px (default Tailwind). Usar tokens consistentes.

| Token Tailwind | Valor | Uso |
|---|---|---|
| `gap-2` / `space-y-2` | 8px | Microespaciado entre elementos relacionados |
| `gap-4` | 16px | Espaciado interno de cards |
| `gap-6` | 24px | Padding lateral mobile, separación entre cards |
| `gap-8` | 32px | Padding lateral desktop |
| `gap-12` | 48px | Separación entre subsecciones |
| `gap-16` | 64px | Separación entre secciones (mobile) |
| `gap-20` | 80px | Separación entre secciones (mobile grande) |
| `gap-24` | 96px | Separación entre secciones grandes (desktop) |
| `gap-32` | 128px | Aire de respiración generoso (desktop) |

### Containers

| Tipo | Ancho máximo | Uso |
|---|---|---|
| `prose` | 65ch / 720px | Cuerpo de artículos y páginas editoriales |
| `narrow` | 800px | Páginas con un solo objeto centrado (libro, contacto) |
| `default` | 1200px | Listados, multi-columna, header/footer |
| `wide` | 1400px | Casos puntuales (galería, mapa de recursos) |

### Padding lateral

- Mobile: 24px (`px-6`)
- Desktop: 32px (`px-8`)
- En contenedores prose: además del padding del wrapper, el contenido se autocentra con `mx-auto`.

### Separación vertical entre secciones

- Mobile: 64-80px (`py-16` / `py-20`)
- Desktop: 96-128px (`py-24` / `py-32`)

### Whitespace philosophy

> *"El blanco no es vacío. Es el silencio entre frases."*

La cantidad de aire es deliberada. No "rellenar" porque haya hueco. Si una sección parece corta, dejarla corta.

---

## 6. Depth & Elevation

### Filosofía: profundidad sin sombras

> *"Depth comes from color shifts and borders, not from drop shadows."*

Casi no hay elevación. La jerarquía visual viene de:
1. Cambios de color de fondo (`cream` → `cream-soft` → `paper`).
2. Bordes finos (1px en `border-default`).
3. Tipografía (peso, tamaño, contraste de color).

### Sombras permitidas (mínimas)

| Token | Valor | Uso |
|---|---|---|
| `shadow-none` | sin sombra | Por defecto. La mayoría de elementos. |
| `shadow-subtle` | `0 1px 2px rgba(15, 15, 15, 0.04)` | Cards en hover, opcional. Muy ligera. |
| `shadow-elevated` | `0 4px 12px rgba(15, 15, 15, 0.06)` | Elementos modales (rarísimos en este sitio). |

**Prohibidas:** sombras con blur > 16px, sombras coloreadas, sombras múltiples, neumorphism, glow effects.

### Surface hierarchy

```
night         (oscuro raro)
night-soft
─────────────────────
cream         ← capa base
cream-soft    ← elevación 1 (cards integradas)
paper         ← elevación 2 (cards destacadas, modales)
```

---

## 7. Do's and Don'ts

### Do (sí)

- ✅ Espaciado generoso. Mucho aire.
- ✅ Tipografía Crimson Pro para todo lo editorial, Inter para todo lo UI.
- ✅ Color sólido siempre.
- ✅ Bordes finos, radio pequeño (0-4px máximo).
- ✅ Frase eje *"No estás roto. Estás escondido."* visible en home.
- ✅ Link al `/ayuda` desde header y footer en todas las páginas.
- ✅ HelplineBanner en artículos sensibles (auto-insertado por frontmatter).
- ✅ Imágenes reales (foto del autor, portada del libro). No stock.
- ✅ Animaciones sutiles (transiciones de color 150ms).
- ✅ Respetar `prefers-reduced-motion`.
- ✅ Min touch target 44×44px en mobile.

### Don't (no)

- ❌ **Nunca `#ffffff` como fondo de página.**
- ❌ **Nunca `#000000` como texto.**
- ❌ Nunca grises azules / cool grays.
- ❌ Nunca gradientes.
- ❌ Nunca sombras pesadas (`blur > 16px` o `opacity > 0.1`).
- ❌ Nunca emojis en contenido editorial. Sin "✨ 🚀 💪".
- ❌ Nunca lenguaje motivacional vacío ("¡Tú puedes!").
- ❌ Nunca pop-ups con cuenta atrás o exit-intent.
- ❌ Nunca banners sticky tipo "Descarga gratis mi guía".
- ❌ Nunca testimonios rotativos en home.
- ❌ Nunca "Como visto en El País / RTVE".
- ❌ Nunca contadores ("+5.000 personas suscritas").
- ❌ Nunca chat-bot flotante.
- ❌ Nunca botón flotante de WhatsApp.
- ❌ Nunca `text-transform: uppercase` en bloques largos.
- ❌ Nunca justificar texto largo.
- ❌ Nunca justificar el cuerpo (line-height < 1.65).
- ❌ Nunca mezclar serif y sans en la misma jerarquía (no h1 sans + body sans).
- ❌ Nunca animaciones de scroll-jacking, parallax pesado, autoplay de vídeo.
- ❌ Nunca esconder los teléfonos de ayuda. Visibles desde cualquier página.

---

## 8. Responsive Behavior

### Breakpoints

Usar Tailwind defaults:

| Token | Min-width | Caso |
|---|---|---|
| `sm` | 640px | Móvil grande / tablet vertical |
| `md` | 768px | Tablet horizontal |
| `lg` | 1024px | Desktop |
| `xl` | 1280px | Desktop grande |
| `2xl` | 1536px | Pantallas amplias (raro de optimizar) |

### Estrategia: mobile-first

Diseñar para mobile primero. La home, blog y artículos deben verse perfectos en 375px de ancho.

### Tipografía responsive

Los tamaños de `display`, `h1`, `h2` usan `clamp()` para escalar suavemente entre mobile y desktop. Ejemplo:

```css
.display { font-size: clamp(2.5rem, 5vw, 4rem); }
```

No usar `@media` para cambiar tamaño de texto puntual; usar `clamp` o tokens `sm:`/`md:`.

### Touch targets

- Mínimo 44×44px para cualquier elemento tocable en mobile.
- Botones: padding mínimo `py-3` (12px) + altura mínima 44px.
- Links de navegación: no apretar más de 6 enlaces por nivel.

### Collapsing strategy del header

- En mobile (`<md`): logo + hamburger.
- Hamburger abre overlay full-screen con los 4 enlaces apilados, font grande, padding generoso.
- "Ayuda" siempre primero o destacado en mobile.

### Grid del listado de blog

| Breakpoint | Columnas |
|---|---|
| `<sm` | 1 |
| `sm-md` | 1 |
| `md-lg` | 2 |
| `≥lg` | 2 (o 3 si el grid se diseñó denso, pero default 2) |

### Imágenes responsive

- `srcset` y `sizes` cuando aplique.
- `aspect-ratio` fijo para evitar layout shift.
- En static export: `unoptimized: true` o servir manualmente a 1x/2x.

---

## 9. Agent Prompt Guide

### Quick color reference

```
Brand:    burgundy #7a3942  •  blue-deep #2c4a6b  •  violet-mute #5d4a5e
Surface:  cream #faf6f0  •  cream-soft #f3ece1  •  paper #ffffff
Text:     ink #0f0f0f  •  ink-soft #3a3a3a  •  ink-mute #6b6b6b
Status:   success #3a6b4d  •  warning #a8763a  •  danger #9a3a3a
Borders:  border-default #e8e2d6
Fonts:    Crimson Pro (serif) + Inter (sans)
```

### Prompts listos para usar

**Hero de la home:**
> *Crea un hero centrado en `cream #faf6f0` con la frase "No estás roto. Estás escondido." en `display` (Crimson Pro 700, `clamp(2.5rem, 5vw, 4rem)`, line-height 1.1, color `ink #0f0f0f`). Debajo, un subhead en `body-lg` (Crimson Pro 400, 19px, line-height 1.7, color `ink-soft #3a3a3a`) con una frase corta de contexto. Bajo el subhead, dos botones lado a lado: primario `burgundy #7a3942` con texto "Empieza por aquí" hacia /mi-historia, secundario outline `ink` con texto "Necesito ayuda" hacia /ayuda. Padding vertical generoso (py-24 desktop, py-16 mobile). Sin imágenes en el hero.*

**Card de artículo del blog:**
> *Crea un componente Card para artículo de blog. Fondo `paper #ffffff`, borde 1px `border-default #e8e2d6`, padding `p-6 md:p-8`. Etiqueta superior con la categoría en mayúsculas pequeñas, `caption` Inter 13px tracking-wide, color `ink-mute #6b6b6b`. Título en `h3` Crimson Pro 600, 20px, color `ink`. Descripción en `body` Crimson Pro 17px, line-height 1.65, color `ink-soft`. Pie con "Leer →" en Inter 14px, color `burgundy`, underline. Card entera clickable. Hover: borde a `ink/40`. Sin sombras.*

**Página de ayuda (crítica):**
> *Crea la página /ayuda. Fondo `cream`, container max-w-[800px] centrado, padding lateral 32px desktop / 24px mobile. H1 "Ayuda" en Crimson Pro 700. Subhead corto. Después: cuatro bloques destacados, uno por teléfono crítico (024, 116 111, 900 018 018, 900 20 20 10), cada uno con su número en `display` Crimson Pro grande, descripción en `body`. Borde lateral 4px en `burgundy` para cada bloque. Fondo `cream-soft`. Sin formularios, sin newsletter, sin BookCard. Solo dar información. Al final, aviso en `caption`: "Esta página es un punto de partida. No sustituye atención profesional…".*

**Bloque NewsletterForm expandido:**
> *Crea un bloque de captura de boletín. Sección con `py-16 md:py-24`, fondo `cream-soft`. Headline `h2` "¿Te ha resonado?". Subhead `body-lg` "Recibe un correo al mes con una reflexión y un recurso útil. Sin spam, baja cuando quieras." Form: input email full-width en mobile, side-by-side con botón en desktop (md+). Botón primario `burgundy` con texto "Suscribirme". Bajo el form, disclaimer en `caption` con link a /legal/privacidad.*

**HelplineBanner inline en artículo:**
> *Genera un componente HelplineBanner para insertar al inicio de artículos sensibles. `<aside role="note">`, fondo `cream-soft #f3ece1`, borde lateral izquierdo 4px en `burgundy #7a3942`, padding `px-6 py-5`, margin vertical `my-8`. Texto en Crimson Pro 17px line-height 1.65, color `ink-soft`. Strong en `ink`. Enlaces a tel:024 y tel:116111 con color `burgundy` underline. Sin botón de cerrar.*

**Página de artículo de blog:**
> *Crea la plantilla de artículo de blog. Container max-w-[720px] (`max-w-[65ch]`), padding lateral. Header del artículo: badge categoría arriba, h1 título en Crimson Pro 700 (clamp 2rem-3rem), meta inferior con autor + tiempo de lectura + fecha en Inter 14px color `ink-mute`. Si frontmatter tiene `helplineNeeded: true`, insertar HelplineBanner. Cuerpo del artículo en Crimson Pro 19px line-height 1.7. h2 con `mt-12 mb-4`, h3 con `mt-8 mb-3`. blockquote con borde lateral 4px `burgundy`, italic, padding-left generoso. Links en `burgundy` underline 1px hover 2px. Al final del cuerpo, divider sutil y BookCard automático.*

**Footer:**
> *Crea el footer. Fondo `cream-soft #f3ece1` o `night #0a0a0a` (decidir, prefiero claro). Tres columnas en desktop, apiladas en mobile. Columna 1: "Sobre el proyecto" con texto y enlaces a /mi-historia y /libro. Columna 2 (DESTACADA): "Necesitas ayuda" con teléfonos 024 y 116 111 visibles, enlace a /ayuda. Columna 3: NewsletterForm versión compact + enlaces legales. Fila inferior con `border-t` y aviso: "Esta web no sustituye a profesionales de la salud mental. Si necesitas ayuda urgente, llama al 024." En `caption` color `ink-mute`. © 2026 Antonio Ramírez Cobos.*

### Reglas de validación

Antes de devolver cualquier UI generada, el agente debe verificar:

- [ ] Ningún `#ffffff` como fondo de página.
- [ ] Ningún `#000000` como texto.
- [ ] Ningún gradiente en backgrounds.
- [ ] Ninguna sombra con blur > 16px.
- [ ] H1 único por página.
- [ ] `<a href="/ayuda">` accesible desde el header.
- [ ] Touch targets ≥ 44×44px en mobile.
- [ ] Si la página es sensible (artículos con `helplineNeeded`), HelplineBanner presente.
- [ ] `prefers-reduced-motion` respetado en cualquier animación.
- [ ] Contraste verificado (4.5:1 texto / 3:1 texto grande).

Si alguno falla, **rehacer**. No entregar UI con violación de estas reglas.

---

## Anexo: Tailwind config recomendado

```ts
// tailwind.config.ts
import type { Config } from 'tailwindcss';

export default {
  content: ['./src/**/*.{js,ts,jsx,tsx,mdx}'],
  theme: {
    extend: {
      colors: {
        ink: {
          DEFAULT: '#0f0f0f',
          soft: '#3a3a3a',
          mute: '#6b6b6b',
        },
        cream: {
          DEFAULT: '#faf6f0',
          soft: '#f3ece1',
        },
        paper: '#ffffff',
        night: {
          DEFAULT: '#0a0a0a',
          soft: '#161616',
        },
        burgundy: '#7a3942',
        'blue-deep': '#2c4a6b',
        'violet-mute': '#5d4a5e',
        success: '#3a6b4d',
        warning: '#a8763a',
        danger: '#9a3a3a',
        'border-default': '#e8e2d6',
      },
      fontFamily: {
        serif: ['"Crimson Pro"', 'Georgia', 'serif'],
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      maxWidth: {
        prose: '65ch',
        narrow: '800px',
      },
      boxShadow: {
        subtle: '0 1px 2px rgba(15, 15, 15, 0.04)',
        elevated: '0 4px 12px rgba(15, 15, 15, 0.06)',
      },
    },
  },
  plugins: [],
} satisfies Config;
```

---

*Última actualización: mayo 2026.*
*Si una sesión de Claude detecta contradicción entre este DESIGN.md y `specs/03-design-system.md`, prevalece la spec. Este archivo es la versión operativa para agentes; la spec es la versión razonada para humanos.*
