# 02 — Information Architecture

> Estructura de URLs, navegación, jerarquía de páginas, sitemap.

---

## Mapa del sitio

```
/                                  Home
├── /mi-historia                   Sobre Antonio
├── /libro                         El libro
├── /recursos                      Hub de recursos (índice)
├── /ayuda                         Teléfonos de ayuda (CRÍTICA)
├── /blog                          Listado de artículos
│   └── /blog/[slug]               Artículo individual
├── /testimonios                   Testimonios (Fase 3)
├── /contacto                      Contacto
├── /tienda                        Tienda libro firmado (Fase 2)
│   ├── /tienda/checkout/exito
│   └── /tienda/checkout/cancelado
└── /legal/
    ├── /legal/privacidad          Política de privacidad
    ├── /legal/aviso-legal         Aviso legal
    ├── /legal/cookies             Política de cookies
    ├── /legal/condiciones-venta   Fase 2
    └── /legal/devoluciones-envios Fase 2
```

URLs especiales (generadas, no servidas como pages):

- `/sitemap.xml` — sitemap automático
- `/robots.txt`
- `/rss.xml` — feed del blog
- `/og/*.png` — imágenes Open Graph
- `/api/...` — NO existen. Funciones de servidor van a Workers en otro dominio (`api.noestasroto.com`).

---

## Header (navegación principal)

Aparece en TODAS las páginas. Mismo en mobile y desktop, se colapsa a hamburger en mobile.

**Logo / Wordmark** (izquierda) — texto "noestasroto.com" en Crimson Pro, enlaza a `/`.

**Nav links** (derecha):

- El libro → `/libro`
- Mi historia → `/mi-historia`
- Blog → `/blog`
- Ayuda → `/ayuda`

> Solo 4 enlaces. No más. Si una página no encaja en ese top 4, no debe estar en el header.

> **Importante:** "Ayuda" debe estar siempre visible y diferenciado visualmente (puede ser ligeramente destacado, p.ej. con un punto de color o un peso distinto). Es la página más importante del proyecto desde el punto de vista de utilidad social.

En Fase 2 se añade "Tienda" → `/tienda` (sustituye a "El libro" o se queda como 5º enlace; revaluar en su momento).

---

## Footer

Aparece en todas las páginas. Tres columnas en desktop, apiladas en mobile.

**Columna 1 — Sobre el proyecto**
- "noestasroto.com es un proyecto personal de Antonio Ramírez Cobos."
- Foto pequeña del autor (opcional)
- Enlace a `/mi-historia`
- Enlace a `/libro`

**Columna 2 — Necesitas ayuda**
- Texto destacado: "Si lo estás pasando mal, no estás solo."
- Enlace a `/ayuda` con teléfonos de ayuda
- 024 (España) — teléfono atención conducta suicida
- 116 111 — fundación ANAR (menores)
- Enlace "Más recursos" → `/recursos`

**Columna 3 — Boletín y legal**
- Mini formulario boletín (email)
- Enlaces legales: Privacidad, Aviso legal, Cookies, Contacto
- Año © 2026 Antonio Ramírez Cobos

**Aviso final del footer** (toda la fila inferior):
> Esta web no sustituye a profesionales de la salud mental. Si necesitas ayuda urgente, llama al 024.

---

## Estructura de URLs — reglas

- Todo en minúsculas.
- Palabras separadas con guiones (`-`), no guiones bajos.
- Sin acentos en URLs ("mi-historia", no "mi-história").
- Sin tildes ni eñes en slugs.
- Slugs descriptivos pero cortos. Máximo 5 palabras.
- Categorías del blog NO se reflejan en la URL del artículo (URLs limpias: `/blog/por-que-cuesta-decir-no`, no `/blog/adultos/por-que-cuesta-decir-no`). El filtrado por categoría se hace via query string (`/blog?cat=adultos`) o página dedicada (`/blog/categoria/adultos` — decidir en `specs/06-blog.md`).

---

## Jerarquía de información (importancia visual)

**En home (`/`):**

1. La frase "No estás roto. Estás escondido." (heroe, gran)
2. Una o dos frases de contexto
3. Dos botones: "Empieza por aquí" → `/mi-historia` y "Necesito ayuda" → `/ayuda`
4. Sección breve sobre el libro con BookCard
5. Tres últimos artículos del blog (si hay)
6. Bloque de boletín
7. Footer

> La home no debe tener scroll infinito. Tres pantallas máximo en desktop.

**En cualquier página interior:**

1. Título de la página
2. Cuerpo
3. Si aplica: bloque relacionado (artículos similares, BookCard, etc.)
4. Bloque de boletín (excepto en `/ayuda`, `/contacto` y páginas legales)
5. Footer

---

## Cross-linking interno

- Cada artículo del blog termina con BookCard automático.
- Cada artículo enlaza al menos a otra página del propio sitio (otro artículo, `/recursos`, o `/ayuda` si trata tema sensible).
- `/mi-historia` enlaza a `/libro` y al blog.
- `/libro` enlaza a Amazon (externo) y a `/blog` (para conocer al autor).
- `/recursos` es el hub: enlaza a `/ayuda` y a categorías del blog.

---

## Páginas que NO deben aparecer en navegación

Páginas existentes pero solo accesibles via enlace directo:

- `/legal/*` — solo desde footer.
- `/tienda/checkout/exito` y `/cancelado` — solo desde flujo Stripe.
- `/og/*` — generadas, no navegables.

---

## Cuando se añade una página

1. Decidir si va en header (solo si es de las 4-5 más importantes) o solo footer/cross-link.
2. Añadir a `src/lib/sitemap.ts` (genera sitemap.xml).
3. Actualizar este documento.
4. Verificar que el componente `Header` y `Footer` la reflejan si corresponde.
5. Verificar que tiene meta description única y OG image.
