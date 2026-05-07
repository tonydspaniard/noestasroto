# CLAUDE.md — noestasroto.com

> **Para futuras sesiones de Claude trabajando en este proyecto.**
> Lee este archivo entero antes de tocar código. Lee también las specs de `specs/` cuando trabajes en una sección concreta. No asumas nada que no esté escrito aquí.

---

## 1. Qué es este proyecto

`noestasroto.com` es un proyecto web personal de **Antonio Ramírez Cobos**, autor del libro *Atrévete: La vida sin máscaras* (Amazon KDP, 2026). El libro es una memoria personal sobre bullying, máscaras emocionales, complejo del salvador, autodestrucción y el camino hacia el perdón propio.

**La web NO es la promo del libro.** El libro es la puerta de entrada; la web es el destino. El propósito principal de la web es **acompañar a personas que sufren o han sufrido bullying y patrones de autoexigencia/máscara**, ofreciéndoles:

1. Recursos prácticos verificados (teléfonos de ayuda, asociaciones, guías).
2. Contenido editorial honesto (artículos, reflexiones, testimonios).
3. La posibilidad de leer el libro si conectan con el contenido.
4. Una comunidad incipiente vía boletín y testimonios.

**Qué este proyecto NO es:**
- No es una web de coach de autoayuda.
- No es una clínica online ni servicio terapéutico.
- No es un blog de marca personal del autor.
- No promete transformaciones, no vende cursos, no ofrece consultas.

---

## 2. Quién es Antonio (el autor)

Para que cualquier sesión de Claude pueda escribir contenido coherente con su voz, debe entender lo siguiente:

- **No es psicólogo, ni coach, ni gurú.** Es un autor primerizo que escribió un libro autobiográfico. Todo lo que dice viene de su propia experiencia, no de credenciales profesionales.
- **Sufrió bullying severo en la infancia** (escuela en España, años 80-90), lo que le marcó profundamente y construyó una "máscara" que tardó décadas en quitarse.
- Tras años de patrones autodestructivos (necesidad de complacer, complejo del salvador, alcohol social, exceso laboral), encontró su camino de vuelta a través de la fe, el perdón propio y pequeños actos diarios sostenidos.
- Hoy es empresario en el sector del software, padre de familia, casado. Vive en España.
- **Su tono natural es humilde, sobrio, sin floreos.** Escribe "desde la cicatriz, no desde el pedestal" (frase del libro). Cualquier contenido que firme con su nombre debe respetar esta voz.

Cuando una sesión de Claude tenga dudas sobre tono, pregúntese: *"¿Sonaría esto como algo que diría alguien que ha sufrido y aprendido, o suena a coach con curso a la venta?"* Si suena a lo segundo, reescribir.

---

## 3. La frase central del proyecto

> **"No estás roto. Estás escondido."**

Esta es la frase que da nombre al dominio y que define el espíritu de toda la web. Cualquier copy, artículo, página o microcopy debe ser coherente con ella:

- La gente que sufre bullying o vive con una máscara emocional **no está dañada**. Está protegiéndose.
- La web no busca "arreglar" a nadie. Busca **acompañar a destaparse, a su ritmo**.
- No usamos lenguaje de defectos, fracasos, ni "personas que necesitan curarse". Usamos lenguaje de personas que **se han escondido para sobrevivir** y que merecen verse y mostrarse cuando estén listas.

---

## 4. Stack técnico

- **Framework:** Next.js 15+ (App Router) en modo `output: 'export'` (static export).
- **Hosting:** Cloudflare Pages (NO Vercel — ver razón en `specs/11-deployment.md`).
- **Funciones servidor:** Cloudflare Workers (Stripe webhook, suscripción al boletín, contacto). NO usar API routes de Next porque en static export no se ejecutan.
- **Estilo:** Tailwind CSS v4. Sin componentes shadcn ni librerías UI pesadas — todo a mano para mantener coherencia visual estricta.
- **Tipografía:** Crimson Pro (mismo que el libro impreso) + una sans-serif neutra para UI (Inter o similar).
- **Imágenes:** alojadas en `/public` o en Cloudflare R2 si el repo crece. NO usar `next/image` con loader externo en static export — usar `<img>` o `unoptimized: true`.
- **Base de datos:** ninguna en fase 1. En fase 2 (tienda), Cloudflare D1 o Stripe como única fuente de verdad.
- **Boletín:** Buttondown o ConvertKit (decisión pendiente, ver `specs/08-newsletter.md`).
- **Pagos (fase 2):** Stripe Checkout en modo hosted (no construir el formulario propio).
- **Analítica:** Plausible o Cloudflare Web Analytics. NO Google Analytics (privacidad).
- **Formularios:** envío vía Cloudflare Worker. Protección con Cloudflare Turnstile (gratis).

> ⚠️ **Importante para Claude:** Next.js + Cloudflare Pages tiene sutilezas. NO uses Server Actions, NO uses Route Handlers como backend, NO uses ISR ni Image Optimization. Si necesitas lógica server-side, escríbela como Cloudflare Worker separado. Ver detalles en `specs/11-deployment.md`.

---

## 5. Estructura de carpetas

> Estructura de Fase 1. Los comentarios `# F2/F3/F4 añade:` indican qué se incorpora en fases posteriores.

```
noestasroto/
├── CLAUDE.md                            ← este archivo
├── DESIGN.md                            ← sistema de diseño formal
├── specs/                               ← especificaciones por área
├── README.md
├── package.json
├── next.config.mjs                      ← output: 'export'
├── tailwind.config.ts
├── tsconfig.json
├── public/
│   ├── og/                              ← imágenes Open Graph
│   ├── books/                           ← portada del libro
│   └── favicon.ico
├── src/
│   ├── app/
│   │   ├── layout.tsx                   ← layout global, fuentes, header, footer
│   │   ├── page.tsx                     ← home /
│   │   ├── mi-historia/page.tsx
│   │   ├── libro/page.tsx
│   │   ├── recursos/page.tsx            ← hub: asociaciones, lecturas, enlaces
│   │   ├── ayuda/page.tsx               ← teléfonos críticos (URL corta, CRÍTICA)
│   │   ├── contacto/page.tsx
│   │   ├── aviso-legal/page.tsx
│   │   ├── politica-de-privacidad/page.tsx
│   │   └── politica-de-cookies/page.tsx
│   │   # F2 añade:  blog/page.tsx, blog/[slug]/page.tsx,
│   │   #            blog/categoria/[cat]/page.tsx, empezar/page.tsx
│   │   # F3 añade:  tienda/page.tsx, tienda/checkout/exito/page.tsx,
│   │   #            tienda/checkout/cancelado/page.tsx,
│   │   #            condiciones-de-venta/page.tsx, devoluciones-envios/page.tsx
│   │   # F4 añade:  testimonios/page.tsx
│   ├── components/
│   │   ├── Header.tsx
│   │   ├── Footer.tsx                   ← claro, fondo cream-soft
│   │   ├── BookCard.tsx
│   │   ├── NewsletterForm.tsx
│   │   ├── HelplineBanner.tsx           ← banner con 024 / 116 111
│   │   └── ...
│   ├── content/
│   │   └── resources.json               ← recursos de ayuda (F1, JSON no MDX)
│   │   # F2 añade:  posts/  (artículos del blog en .mdx)
│   │   # F4 añade:  testimonios/
│   ├── lib/
│   │   ├── seo.ts
│   │   └── ...                          ← mdx.ts llega en F2
│   └── styles/
│       └── globals.css
└── workers/                             ← Cloudflare Workers (backend)
    ├── newsletter/                      ← suscripción boletín (F1)
    └── contact/                         ← formulario contacto (F1)
    # F3 añade:  stripe/  (checkout + webhook)
    # F4 añade:  testimonios/ (moderación)
```

---

## 6. Fases del proyecto

> **Una sesión de Claude debe saber siempre en qué fase estamos antes de codear.** Si el repo no especifica fase actual, preguntar al usuario o asumir Fase 1.

### Fase 1 — MVP estático sin blog ni tienda

Páginas: Inicio, Mi historia, El libro (con enlace a Amazon), Recursos (hub), Ayuda (teléfonos críticos), Contacto, Aviso legal, Política de privacidad, Política de cookies.

Componentes globales: Header, Footer (claro, fondo `cream-soft`), NewsletterForm, HelplineBanner, BookCard.

Workers: `noestasroto-newsletter` (Buttondown, doble opt-in) y `noestasroto-contact` (Resend + detección de crisis).

Boletín activo desde el día 1. La página `/gracias-por-suscribirte` NO se construye — Buttondown gestiona el doble opt-in.

**Esta fase se puede lanzar sin tener autónomo dado de alta.**

### Fase 2 — Blog

Añade `/blog`, `/blog/[slug]` y `/blog/categoria/[cat]` con sistema MDX y las cuatro categorías cerradas (Cicatriz, Para padres, Adultos, Recursos). Lanzamiento con 5-6 artículos publicados. Añade RSS (`/rss.xml`) y actualiza el sitemap. Cuando haya ≥8 artículos publicados, añadir `/empezar` (itinerario comentado). La home empieza a renderizar los últimos 3 artículos cuando haya ≥3 publicados; antes esa sección queda oculta.

### Fase 3 — Tienda libro firmado

Añade `/tienda` con compra Stripe Checkout, `/condiciones-de-venta`, `/devoluciones-envios` e integración con Correos. Antonio compra author copies a Amazon, las firma a mano, las envía él mismo.
**No empezar Fase 3 hasta que Fase 1 esté en producción y Antonio tenga el alta de autónomo.**

### Fase 4 — Testimonios moderados

Formulario en `/testimonios` para enviar testimonio. Moderación manual vía email. La sección crecerá orgánicamente.

### Fase 5 — Extensiones (futuro)

Pendiente. No invertir esfuerzo en preparar arquitectura. Ideas tentativas: eBook (Kindle), audiolibro, charlas presenciales, versión inglesa.

---

## 7. Principios editoriales (críticos)

Cualquier sesión de Claude que escriba contenido (textos de páginas, artículos, microcopy, descripciones) DEBE respetar estas reglas. **Las violaciones son motivo de reescritura completa.**

### 7.1. No prometer cura ni transformación

❌ Mal: "Descubre los 5 pasos para sanar tu autoestima en 30 días"
❌ Mal: "El método definitivo para superar el bullying"
✅ Bien: "Lo que aprendí intentando entender por qué tardé tanto en reaccionar"
✅ Bien: "Una conversación honesta sobre la culpa"

### 7.2. No suplantar a profesionales

Cualquier mención a salud mental, depresión, ansiedad, ideación suicida, o autolesión debe **redirigir a profesionales o teléfonos de ayuda**. Nunca dar consejos clínicos, nunca diagnosticar, nunca recetar. La frase clave que aparece en pie de página y en `/contacto`:

> *"Esta web no sustituye a profesionales de la salud mental. Si necesitas ayuda urgente, llama al 024 (España) o al 116 111 (menores)."*

### 7.3. No inventar contenido del libro

Claude NO tiene acceso al texto completo del libro en este repo (decisión deliberada del autor). Si una sesión necesita citar el libro, **debe pedirle al autor el extracto exacto**. NO improvisar pasajes, NO inventar diálogos, NO atribuir frases al libro que no estén verificadas. La única frase que se puede usar libremente como cita autorizada es **"No estás roto. Estás escondido."**.

### 7.4. No inventar biografía del autor

Solo se pueden afirmar los datos de la sección §2 de este documento. Cualquier dato adicional (años, lugares concretos, nombres de personas) debe ser verificado con el autor antes de publicarse.

### 7.5. Tono: literario, sobrio, sin emojis

- Sin emojis en contenido editorial. Sin "✨", "🚀", "💪". El proyecto trata temas serios.
- Sin lenguaje motivacional vacío ("¡Tú puedes!", "¡Cree en ti!").
- Sin negritas excesivas en mitad de párrafos.
- Frases cortas y claras. Si una frase no aporta, se borra.
- Tratar al lector de tú, no de usted, pero con respeto.
- Aceptable usar la primera persona del autor en páginas firmadas por él. En páginas/microcopy de UI usar tercera persona o impersonal.

### 7.6. Inclusivo sin forzar

- Hablar a hombres y mujeres por igual. El libro habla de bullying y máscara, que afectan a todos.
- Evitar "padres" como genérico cuando se quiera decir "madres y padres" o "familias".
- No usar lenguaje específico de género masculino salvo cuando el autor habla de su propia experiencia.

### 7.7. SEO honesto

- Sí buscar tráfico orgánico real con palabras clave que la gente que sufre busca: "me siento solo", "bullying secuelas adulto", "complacer demasiado", "no encajo", etc.
- NO técnicas de SEO manipulativas, keyword stuffing, contenido inflado.
- Cada artículo debe responder a una intención real, no a un volumen de búsqueda.

---

## 8. Diseño visual

Ver `specs/03-design-system.md` para el detalle. Resumen:

- **Paleta:** negro (`#0a0a0a` fondos), crema/marfil (`#faf6f0` fondos claros), tinta (`#1a1a1a` texto), azul profundo (`#2c4a6b` acento masculino — silueta izquierda del libro), borgoña (`#7a3942` acento femenino — silueta derecha del libro), violeta apagado (`#5d4a5e` superposición — la zona compartida).
- **Tipografía display:** Crimson Pro (serifa, igual que el libro).
- **Tipografía UI:** Inter o similar (sans-serif neutra para botones, formularios, navegación).
- **Espaciado generoso.** Mucho aire, márgenes amplios. La web tiene que respirar.
- **Imágenes:** evitar fotos de stock. Foto real del autor. Ilustraciones simples si hacen falta.
- **Sin animaciones intrusivas.** Transiciones sutiles, nada que distraiga.
- **Coherencia con la portada del libro:** las dos siluetas (azul y borgoña) son el motivo gráfico recurrente.

---

## 9. Comandos habituales

```bash
# Instalar dependencias (primera vez)
pnpm install

# Desarrollo local
pnpm dev                # arranca en http://localhost:3000

# Build estático
pnpm build              # genera /out con la web estática

# Preview del build
pnpm start              # sirve /out localmente

# Tests
pnpm test               # cuando los haya

# Deploy (manual)
# Push a `main` → Cloudflare Pages despliega automáticamente
git push origin main
```

---

## 10. Reglas de trabajo para Claude (cualquier sesión)

1. **Antes de escribir código nuevo, leer la spec relevante en `/specs`.** No improvisar arquitectura.
2. **Si una decisión técnica importante no está en specs, preguntar al autor antes de codear.** No asumir.
3. **Cuando se añada una página nueva, actualizar la navegación, el sitemap y el archivo `specs/02-information-architecture.md`.**
4. **Cuando se añada un artículo, añadir entrada al sitemap automático y actualizar el RSS si lo hay.**
5. **No instalar librerías sin checklist.** Cada dependencia añadida es deuda técnica. Mínima superficie.
6. **Commits claros y atómicos.** Mensaje en español o inglés (consistencia: el repo del autor está en inglés, los textos visibles en español).
7. **Nada de magia AI.** No usar herramientas de generación masiva de contenido. Cada texto del sitio se escribe a mano (o se revisa palabra por palabra cuando Claude lo redacta).
8. **No tocar contenido del autor sin permiso.** Si está marcado como `// AUTHOR_VERIFIED` en un MDX, no editarlo.
9. **Accesibilidad no negociable:** WCAG AA mínimo. Contraste 4.5:1, navegación por teclado, alt text en imágenes, aria-labels donde haga falta.
10. **Privacidad por defecto:** sin cookies de tracking, sin scripts de terceros que no sean estrictamente necesarios, sin pixels de redes sociales.

---

## 11. Lo que NO debe pasar nunca

- ❌ Que la web se sienta como una landing page de infoproducto.
- ❌ Que prometa resultados, métodos, transformaciones rápidas.
- ❌ Que dé consejos clínicos.
- ❌ Que invente extractos del libro, citas o anécdotas del autor.
- ❌ Que tenga banners de cookies tipo "Aceptar todo" sin opción real de rechazar.
- ❌ Que cargue scripts de tracking sin consentimiento.
- ❌ Que use stock photos genéricas de personas tristes mirando por la ventana.
- ❌ Que pierda la frase eje "No estás roto. Estás escondido." — debe estar visible en home.
- ❌ Que oculte los teléfonos de ayuda. Deben ser accesibles desde cualquier página vía footer y desde la página `/ayuda` enlazada en el header principal.

---

## 12. Por dónde empezar (si es la primera sesión)

1. Lee `specs/00-overview.md` para entender el alcance completo.
2. Si no hay código aún, ejecuta el bootstrap (ver `specs/11-deployment.md` sección "Bootstrap inicial").
3. Construye Fase 1 página por página en este orden: layout global → home → mi-historia → libro → ayuda → contacto → legal → blog (estructura) → recursos. El blog se llena con artículos después.
4. Escribe el contenido inicial de cada página siguiendo las specs y los principios editoriales de §7.
5. Antes de pedirle al autor que revise, **leer todo el contenido en alto**. Si suena a coach, reescribir.

---

## 13. Contacto y autoría

Toda la propiedad intelectual del libro y los textos firmados es de Antonio Ramírez Cobos. La web es un proyecto personal sin entidad jurídica detrás (en Fase 1) y futuramente bajo el alta de autónomo del autor (Fase 3 en adelante). Cuando se vendan productos, el responsable legal es el propio Antonio.

---

## 14. Política de idioma del código

Todo el código y los comentarios van en **inglés**. Todo el contenido visible al usuario va en **español**. La documentación del proyecto (este archivo, DESIGN.md, specs/, README.md) se mantiene en español — son documentos de producto para Antonio, no traducir.

### En inglés (código)

- Nombres de archivos, variables, funciones, tipos e interfaces.
- Comentarios y JSDoc.
- Mensajes de commit.
- `console.log` / `console.error`.
- Claves de objetos internos (props, configs, enums).
- Claves del frontmatter MDX (`title`, `slug`, `category`, `publishedAt`, `description`…).
- Variables de entorno (`SITE_URL`, `BUTTONDOWN_API_KEY`…).
- Tokens del DESIGN.md (`cream`, `ink`, `burgundy`, `paper`…).

### En español (visible al usuario)

- Slugs de URL: `/mi-historia`, `/aviso-legal`, `/politica-de-privacidad`.
- Cualquier string que renderice un componente al usuario.
- Labels de categoría visibles, valores de `title`/`description`/meta description/OG title del frontmatter.
- Contenido completo de los archivos MDX (cuerpo del artículo).
- Mensajes de error visibles, validaciones de formulario, microcopy.

### Caso específico: categorías del blog (F2)

Estructura con clave inglesa, slug y label en español:

```ts
export const CATEGORIES = {
  scar:      { slug: 'cicatriz',    label: 'Cicatriz' },
  parents:   { slug: 'para-padres', label: 'Para padres' },
  adults:    { slug: 'adultos',     label: 'Adultos' },
  resources: { slug: 'recursos',    label: 'Recursos' },
} as const;
```

URL pública: `/blog/categoria/cicatriz` (en español).
Frontmatter MDX: `category: "scar"` (en inglés).
Código: `CATEGORIES.scar` (en inglés).

---

*Última actualización: mayo 2026.*
*Este documento debe revisarse antes de cada cambio importante de fase.*
