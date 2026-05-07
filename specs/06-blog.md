# Spec 06 — Blog editorial

**Implementar en fase 2**, una vez la web base esté online.

## Filosofía

El blog **no es un canal de marketing de contenidos**. Es la extensión natural de la voz del proyecto: artículos honestos sobre los temas del libro.

- **Frecuencia**: 1-2 artículos al mes. Mejor pocos y buenos que muchos descuidados.
- **Longitud**: 800-1500 palabras típicas. Algún ensayo más largo (2500-3500). Posts <600 palabras: solo si la idea cabe (raro).
- **Lanzamiento**: con 4-6 artículos ya redactados. Si se lanza solitario, queda muerto.

## Categorías cerradas

Solo 4. **No se añaden más sin discusión.** Coinciden con las definidas en `specs/01-content-strategy.md` §"Categorías editoriales del blog".

**Las claves son inglesas** (uso interno en código), **los slugs y labels son españoles** (visibles en URL pública y en UI). Política completa en `CLAUDE.md` §14.

| Key (interno) | Slug (URL) | Label (visible) | Descripción |
|---|---|---|---|
| `scar` | `cicatriz` | Cicatriz | Antonio cuenta partes de su propio camino. Personal, autobiográfico. |
| `parents` | `para-padres` | Para padres | Para familias que sospechan o saben que su hijo o hija sufre bullying. |
| `adults` | `adultos` | Adultos | Para personas adultas con secuelas o patrones aprendidos en la infancia. Grueso del blog. |
| `resources` | `recursos` | Recursos | Artículos-recopilación con valor de referencia. Se actualizan en el tiempo. |

**Sin categoría "general" o "otros".** Si un artículo no encaja, se replantea.

Definición canónica en código (F2):

```ts
export const CATEGORIES = {
  scar:      { slug: 'cicatriz',    label: 'Cicatriz' },
  parents:   { slug: 'para-padres', label: 'Para padres' },
  adults:    { slug: 'adultos',     label: 'Adultos' },
  resources: { slug: 'recursos',    label: 'Recursos' },
} as const;
```

URL pública: `/blog/categoria/cicatriz` (en español). Frontmatter MDX: `category: "scar"` (en inglés).

## Tipo de artículos por categoría

### `scar` — Cicatriz

Personal, autobiográfico. Antonio cuenta partes de su propio camino sin reproducir contenido del libro que no esté ya publicado: anécdotas relacionadas, reflexiones posteriores, momentos concretos.

- El día que dejé de pedir perdón por todo
- Lo que tardé veinte años en decirle a mi madre
- Por qué dejé de salir los viernes
- Cuando termina pero queda dentro

### `parents` — Para padres

Información práctica para familias que sospechan o saben que su hijo o hija sufre bullying. **Cero consejos clínicos. Siempre derivar a profesionales.**

- Señales de que tu hijo puede estar sufriendo bullying en clase
- Qué decir y qué no decir cuando tu hija te lo cuenta
- Cómo hablar con el colegio sin empeorar la situación
- Cuándo cambiar de centro
- Cómo no añadir presión
- Cuando descubres que tu hijo es el agresor

### `adults` — Adultos

Para personas adultas con secuelas o patrones aprendidos en la infancia. Es el grueso del blog y el principal motor de tráfico.

- Por qué te cuesta tanto decir que no
- El precio invisible de ser el divertido del grupo
- Cuando ayudar a los demás es una forma de huir de uno mismo
- Sobre la máscara
- Sobre el complejo del salvador
- Sobre la culpa
- Sobre el perdón propio

### `resources` — Recursos

Recopilaciones con valor de referencia. Sirven de páginas SEO sólidas y se actualizan en el tiempo.

- Teléfonos y servicios de ayuda contra el bullying en España
- Libros sobre bullying y trauma infantil que recomiendo
- Asociaciones contra el acoso escolar por comunidad autónoma
- Diferencia entre conflicto entre iguales y bullying
- Protocolos institucionales para profesores y orientadores en España

## Estructura técnica

### Archivos `.mdx` en `/content/posts/`

```mdx
---
title: "El día que dejé de pedir permiso para existir"
slug: "el-dia-que-deje-de-pedir-permiso"
category: "scar"
date: "2026-06-15"
excerpt: "Hay un momento — distinto para cada uno — en el que dejas de buscar la aprobación que llevas años persiguiendo. No llega como crees."
readingTime: 7
draft: false
seo:
  title: "El día que dejé de pedir permiso para existir | noestasroto"
  description: "Sobre el momento en el que dejas de buscar la aprobación de los demás."
---

Cuerpo del artículo en MDX.

## Subtítulo si hace falta

Más cuerpo.

> Citas en blockquotes cuando aporten.
```

### Convenciones del frontmatter

- `title`: máx 70 caracteres. Sin punto final. Sin signos de exclamación.
- `slug`: kebab-case sin tildes. Único.
- `category`: una de las 4 keys inglesas (`scar`, `parents`, `adults`, `resources`).
- `date`: ISO `YYYY-MM-DD`.
- `excerpt`: 120-180 caracteres. Aparece en listado y al compartir.
- `readingTime`: minutos (calcular con 200 palabras/minuto).
- `draft`: si `true`, no aparece en producción.
- `seo.title`, `seo.description`: opcionales.

### Componentes MDX disponibles

- `<HelpCallout>` — bloque destacado con derivación a recursos
- `<BookCallout>` — enlace al libro (máx 1 vez por artículo)
- `<Newsletter>` — formulario inline (máx 1 vez por artículo)
- `<Footnote>` — citas y referencias

**Sin componentes decorativos** (`Box`, `Card`, `Banner`). Si necesitas un bloque destacado, usa `<HelpCallout>` o reescribe como prosa.

### Imágenes en artículos

- Casi nunca. Esto es prosa.
- Si una imagen aporta (ej. infografía con datos), va en flujo de texto, ancho de párrafo, alt obligatorio.
- **Sin imágenes de stock.**
- **Sin imágenes generadas por IA.**

## Listado del blog (`/blog`)

```
[Hero corto]
   "Sobre máscaras, bullying y el largo camino de vuelta a casa."

[Filtros de categoría]
   Todos | Cicatriz | Para padres | Adultos | Recursos

[Lista cronológica inversa]
   Cada artículo:
   - Categoría (discreta)
   - Título (h2, link)
   - Fecha · Tiempo de lectura
   - Excerpt (2 líneas)

[Paginación si >12 artículos]
```

Filtros vía página dedicada (`/blog/categoria/[slug]`, donde `slug` es el slug español: `cicatriz`, `para-padres`, `adultos`, `recursos`). Sin tags. Sin búsqueda hasta tener 30+ artículos.

## Página de artículo (`/blog/[slug]`)

```
[Migajas de pan]
   Inicio > Blog > [Categoría] > [Título]

[Categoría como etiqueta pequeña, link a su filtro]

[Título grande — h1]

[Metadatos]
   Fecha · Tiempo de lectura · "Por Antonio"

[Cuerpo MDX]
   Tipografía generosa, max-width 65ch, párrafos respirados.

[Bloque al final]
   Si toca tema serio: <HelpCallout>
   Después siempre: bloque de newsletter

[Compartir]
   Botones discretos: Twitter/X, WhatsApp, Copiar enlace.
   Sin contadores de "compartidos".

[Artículos relacionados]
   3 artículos: el más reciente de la misma categoría + 2 cualquiera.
```

## SEO de blog

- **Title**: `{title} | noestasroto.com` (o `seo.title`)
- **Description**: `excerpt` o `seo.description`
- **Open Graph**:
  - `og:title`, `og:description`, `og:type: article`
  - `og:image`: imagen genérica del blog `{{PENDING_DESIGN}}`
  - `article:published_time`: fecha
  - `article:author`: Antonio Ramírez Cobos
- **Schema.org**: marcado `Article` con autor, fecha, etc.
- **Sitemap**: cada artículo automáticamente.
- **RSS**: feed en `/blog/feed.xml`. Generado estáticamente.

## Generación

Build time (SSG). Next.js lee `.mdx` de `src/content/posts/`, filtra `draft: false`, ordena por fecha, genera:
- `/blog` (listado)
- `/blog/[slug]` (cada artículo)
- `/blog/categoria/[slug]` (filtros, slug español)
- `/rss.xml` (feed del blog)
- Sitemap

**Sin base de datos para el blog.** Todo es archivo. Para añadir un artículo: nuevo `.mdx`, commit, push, deploy automático.

## Workflow para Antonio

1. Abre el repositorio en local (o GitHub web).
2. Crea archivo en `/content/posts/2026-06-mi-articulo.mdx`.
3. Escribe frontmatter y contenido.
4. `draft: true` mientras escribe.
5. Al terminar, `draft: false` y commit.
6. Push → Cloudflare Pages despliega.

**Si Antonio prefiere no usar git**, alternativas en fase 2:
- **TinaCMS** (gratis, edita `.mdx` desde panel web)
- **Decap CMS** (similar, también gratis)
- O escribe en editor y otro hace el commit

`{{PENDING_DECISION}}` — qué workflow prefiere.

## Métricas relevantes

- Tiempo medio en artículo (objetivo > 2 minutos)
- Scroll depth (objetivo > 60% llega al final)
- Suscripciones generadas por artículo
- Tráfico orgánico de búsqueda

## Reglas estrictas

1. Cada artículo se revisa contra `specs/01-content-strategy.md` antes de publicar.
2. **No se publica para "tener algo que publicar".** Si un mes no hay nada, no hay nada.
3. **No se reciclan artículos de otros sitios.** Todo original y de Antonio.
4. **Citas a otros autores** con cita textual y referencia clara.
5. **Datos y estadísticas con fuente** (informes oficiales, estudios verificados). Si no hay fuente, decir "muchos", "algunos" sin numerar.

## Pendiente

- Imagen Open Graph genérica del blog `{{PENDING_DESIGN}}`
- Workflow para Antonio (git directo vs CMS) `{{PENDING_DECISION}}`
- Política sobre guest posts: por defecto **no aceptamos**, registrarlo cuando alguien pregunte
