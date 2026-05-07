# 02 — Information Architecture

> Estructura de URLs, navegación, jerarquía de páginas, sitemap.

---

## Mapa del sitio

```
/                                  Home                                  F1
├── /mi-historia                   Sobre Antonio                         F1
├── /libro                         El libro                              F1
├── /recursos                      Hub de recursos                       F1
│   ├── /recursos/bullying-activo  Para quien sufre bullying ahora       F1
│   ├── /recursos/familias         Para familias                         F1
│   ├── /recursos/profesionales    Para profesores y orientadores        F1
│   └── /recursos/adultos          Para adultos con secuelas             F1
├── /ayuda                         Teléfonos críticos (CRÍTICA)          F1
├── /contacto                      Contacto                              F1
├── /aviso-legal                   Aviso legal                           F1
├── /politica-de-privacidad        Política de privacidad                F1
├── /politica-de-cookies           Política de cookies                   F1
├── /blog                          Listado de artículos                  F2
│   ├── /blog/[slug]               Artículo individual                   F2
│   └── /blog/categoria/[cat]      Filtro por categoría                  F2
├── /empezar                       Itinerario (≥8 artículos)             F2
├── /tienda                        Tienda libro firmado                  F3
│   ├── /tienda/checkout/exito                                           F3
│   └── /tienda/checkout/cancelado                                       F3
├── /condiciones-de-venta                                                F3
├── /devoluciones-envios                                                 F3
└── /testimonios                   Testimonios moderados                 F4
```

URLs especiales (generadas, no servidas como pages):

- `/sitemap.xml` — sitemap automático
- `/robots.txt`
- `/rss.xml` — feed del blog (F2)
- `/og/*.png` — imágenes Open Graph
- `/404` — fallback de Cloudflare Pages
- `/api/...` — NO existen. Funciones de servidor van a Workers en otro dominio (`api.noestasroto.com`).

---

## Header (navegación principal)

Aparece en TODAS las páginas. Mismo en mobile y desktop, se colapsa a hamburger en mobile.

**Logo / Wordmark** (izquierda) — texto "noestasroto.com" en Crimson Pro, enlaza a `/`.

**Nav links** (derecha):

- **F1**: El libro → `/libro` · Mi historia → `/mi-historia` · Recursos → `/recursos` · Ayuda → `/ayuda`
- **F2** (al lanzar el blog): El libro · Mi historia · Blog → `/blog` · Ayuda. "Recursos" sale del header y queda accesible desde el footer y desde `/ayuda`. Decisión revisable cuando llegue F2.
- **F3** (al lanzar tienda): añadir Tienda → `/tienda` (revaluar el orden y los 4-5 enlaces totales).

> Solo 4 enlaces. No más. Si una página no encaja en ese top 4, no debe estar en el header.

> **Importante:** "Ayuda" debe estar siempre visible y diferenciado visualmente (puede ser ligeramente destacado, p.ej. con un punto de color o un peso distinto). Es la página más importante del proyecto desde el punto de vista de utilidad social.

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

1. La frase "No estás roto. Estás escondido." (hero, grande)
2. Una o dos frases de contexto
3. Dos botones: primario `burgundy` "Empieza por aquí" → `/mi-historia` y secundario outline `ink` "Necesito ayuda" → `/ayuda`
4. Sección breve sobre el libro con BookCard
5. Tres últimos artículos del blog **solo si hay ≥3 publicados** (F2+). En F1 esta sección no se renderiza (no se deja placeholder vacío).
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

- Cada artículo del blog termina con BookCard automático (F2+).
- Cada artículo enlaza al menos a otra página del propio sitio (otro artículo, `/recursos`, o `/ayuda` si trata tema sensible).
- `/mi-historia` enlaza a `/libro` y a `/ayuda`. En F2+ además enlaza al blog.
- `/libro` enlaza a Amazon (externo) y a `/mi-historia`. En F2+ también al blog.
- `/recursos` es el hub: enlaza a `/ayuda`, a sus subpáginas (`/recursos/bullying-activo`, `/recursos/familias`, `/recursos/profesionales`, `/recursos/adultos`) y, en F2+, a categorías del blog.
- `/ayuda` es URL corta y memorizable. No incluye newsletter ni BookCard. Al final enlaza a `/recursos` para ampliar.

---

## Páginas que NO deben aparecer en navegación

Páginas existentes pero solo accesibles via enlace directo:

- Páginas legales (`/aviso-legal`, `/politica-de-privacidad`, `/politica-de-cookies`, y en F3 `/condiciones-de-venta`, `/devoluciones-envios`) — solo desde footer.
- Subpáginas de `/recursos` (`/recursos/bullying-activo`, `/recursos/familias`, `/recursos/profesionales`, `/recursos/adultos`) — solo desde el propio `/recursos`.
- `/tienda/checkout/exito` y `/tienda/checkout/cancelado` (F3) — solo desde flujo Stripe.
- `/og/*` — generadas, no navegables.
- `/404` — fallback automático.

---

## Cuando se añade una página

1. Decidir si va en header (solo si es de las 4-5 más importantes) o solo footer/cross-link.
2. Añadir a `src/lib/sitemap.ts` (genera sitemap.xml).
3. Actualizar este documento.
4. Verificar que el componente `Header` y `Footer` la reflejan si corresponde.
5. Verificar que tiene meta description única y OG image.
