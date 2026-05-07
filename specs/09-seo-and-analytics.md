# Spec 09 — SEO y analítica

## Filosofía

**SEO** sirve para que las personas que buscan ayuda encuentren la web. No para "rankear" ni "convertir".

**Analítica**: lo mínimo para entender si la web cumple su propósito. Sin trackers cargados, sin pixels publicitarios.

## Objetivos SEO

Por orden:

1. Que alguien que busque **"sufro bullying"**, **"mi hijo sufre bullying"**, **"qué hacer si me hacen bullying"** encuentre la web.
2. Que alguien busque el libro o al autor por nombre y llegue.
3. Que alguien busque temas adyacentes (máscara social, complejo del salvador, decir no, perdón propio) encuentre los artículos.

**NO son objetivos:**
- Posicionar para términos comerciales irrelevantes.
- Robar tráfico a competidores.
- Aparecer en "los 10 mejores libros de autoayuda".

## Tags meta básicos

```html
<title>{titulo} | noestasroto.com</title>
<meta name="description" content="{descripción única, 150-160 caracteres}">
<meta name="author" content="Antonio Ramírez Cobos">
<link rel="canonical" href="https://noestasroto.com{ruta}">

<!-- Open Graph -->
<meta property="og:title" content="{titulo}">
<meta property="og:description" content="{descripción}">
<meta property="og:type" content="website"> <!-- "article" en blog -->
<meta property="og:url" content="https://noestasroto.com{ruta}">
<meta property="og:image" content="https://noestasroto.com/og/{imagen}.png">
<meta property="og:site_name" content="noestasroto.com">
<meta property="og:locale" content="es_ES">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="{titulo}">
<meta name="twitter:description" content="{descripción}">
<meta name="twitter:image" content="https://noestasroto.com/og/{imagen}.png">
```

## Schema.org

### En todas las páginas

```json
{
  "@context": "https://schema.org",
  "@type": "WebSite",
  "name": "noestasroto.com",
  "url": "https://noestasroto.com",
  "inLanguage": "es-ES"
}
```

### En `/sobre-antonio`

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Antonio Ramírez Cobos",
  "url": "https://noestasroto.com/sobre-antonio",
  "sameAs": [],
  "jobTitle": "Autor"
}
```

### En `/libro`

```json
{
  "@context": "https://schema.org",
  "@type": "Book",
  "name": "Atrévete: La vida sin máscaras",
  "author": {
    "@type": "Person",
    "name": "Antonio Ramírez Cobos"
  },
  "inLanguage": "es",
  "datePublished": "2026",
  "isbn": "{{PENDING_AUTHOR}}",
  "url": "https://noestasroto.com/libro"
}
```

### En artículos del blog

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "{título}",
  "datePublished": "{fecha ISO}",
  "dateModified": "{fecha ISO}",
  "author": {
    "@type": "Person",
    "name": "Antonio Ramírez Cobos"
  },
  "publisher": {
    "@type": "Organization",
    "name": "noestasroto.com"
  }
}
```

## Sitemap

`/sitemap.xml` generado en build.

**Incluye:**
- Páginas estáticas
- Artículos del blog (no draft)
- Subpáginas de recursos

**NO incluye:**
- Páginas legales (cubiertas pero no críticas)
- Páginas internas (`/admin/*`)
- Páginas de error

| Ruta | Priority | Changefreq |
|---|---|---|
| `/` | 1.0 | weekly |
| `/recursos-de-ayuda` y subpáginas | 0.9 | monthly |
| `/libro` | 0.8 | monthly |
| `/mi-historia` | 0.7 | yearly |
| `/blog` | 0.8 | weekly |
| `/blog/[slug]` | 0.7 | yearly |
| Otras | 0.5 | monthly |

## robots.txt

```
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/

Sitemap: https://noestasroto.com/sitemap.xml
```

## URLs amigables

- Slugs descriptivos en español sin tildes, kebab-case.
- Sin parámetros de tracking.
- Sin IDs numéricos.
- Sin extensiones.

## Velocidad de carga

Objetivo: **PageSpeed > 95 en móvil**, > 98 en desktop.

Buenas prácticas:
- Imágenes optimizadas (WebP/AVIF), alt explícito, dimensiones declaradas.
- Lazy loading fuera del viewport.
- Fonts con `font-display: swap`.
- Sin librerías JS pesadas (no jQuery, no Bootstrap, no Material UI).
- Tailwind purga clases no usadas.
- Cloudflare Pages sirve gzip/Brotli.
- Cloudflare cachea assets estáticos.

## Analítica

### Proveedor: Cloudflare Web Analytics

**Por qué:**
- Gratis, sin límite.
- Sin cookies → no requiere banner.
- RGPD-friendly por defecto.
- No vende datos.
- Suficiente para nuestras necesidades.

**Mide:**
- Páginas vistas
- Visitantes únicos (sin identificación personal)
- Páginas más visitadas
- Fuentes de tráfico (referers)
- País
- Dispositivo (móvil/escritorio)

**NO mide:**
- Sesiones individuales identificables
- Comportamiento de usuario específico
- Conversiones (no es métrica relevante)

### Configuración

1. Activar en panel de Cloudflare Pages.
2. Snippet en `<head>` (o vía Cloudflare Pages directamente).

### NO usamos

- Google Analytics
- Meta Pixel
- LinkedIn Insight Tag
- TikTok Pixel
- Hotjar / Microsoft Clarity / heatmaps
- Tag managers (GTM)

Si en el futuro Antonio quiere campañas de Google Ads o Meta Ads, esa decisión se evalúa entonces (con coste de añadir banner de cookies legítimo). `{{PENDING_DECISION}}`

## Búsquedas a las que queremos responder

Lista informativa, **no para forzar keywords**:

**Para `bullying-ahora`:**
- "estoy sufriendo bullying"
- "qué hacer si te hacen bullying"
- "no quiero ir al colegio bullying"
- "se ríen de mí en el colegio"
- "cómo decirle a mis padres que sufro bullying"

**Para `familias`:**
- "creo que mi hijo sufre bullying"
- "señales de bullying en mi hijo"
- "qué hacer si el colegio no actúa"
- "mi hijo no quiere ir al colegio"
- "denuncia bullying España"

**Para `el-proceso`:**
- "no sé decir que no"
- "qué es complejo del salvador"
- "cómo perdonarse a uno mismo"
- "siempre busco la aprobación de los demás"
- "consecuencias del bullying en la edad adulta"

**Para el libro:**
- "atrévete antonio ramírez cobos"
- "atrévete la vida sin máscaras"
- "libro sobre bullying"
- "memorias bullying superación"
- "no estás roto estás escondido"

## Open Graph images

**Imagen genérica del sitio** (default):
- 1200 x 630 px
- Fondo `--color-paper`
- Frase "No estás roto. Estás escondido." centrada en Crimson Pro
- Detalle visual sutil (siluetas del libro)
- Sin logos ostentosos, sin URL grande

`{{PENDING_DESIGN}}`

**Imagen para `/libro`:**
- Portada del libro centrada sobre fondo `--color-paper`.

**Imagen para artículos del blog:**
- Fondo `--color-paper`.
- Título del artículo en grande.
- Pequeño "noestasroto.com" en esquina.
- Generación automática vía Worker que genera la imagen on-demand.

## Métricas que SÍ revisamos mensualmente

- Páginas vistas totales
- Páginas vistas en `/recursos-de-ayuda` (indicador clave)
- Suscriptores nuevos al boletín
- Top 10 páginas por tráfico orgánico
- Top 10 fuentes de tráfico
- Pedidos confirmados (cuando exista tienda)

## Pendiente

- Imagen Open Graph default `{{PENDING_DESIGN}}`
- ISBN del libro `{{PENDING_AUTHOR}}`
- Si se usa Search Console (recomendado, gratuito, da datos de búsqueda real)
