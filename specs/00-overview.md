# 00 — Overview

> Lee este documento antes que cualquier otro spec. Define alcance, fases y prioridades.

---

## Visión

`noestasroto.com` es una web editorial y de recursos para acompañar a personas que han sufrido bullying o que viven con patrones de máscara emocional, complacencia y autoexigencia. La web orbita en torno al libro *Atrévete: La vida sin máscaras* del autor Antonio Ramírez Cobos, pero el libro no es el centro: la **conversación honesta sobre las cicatrices invisibles** lo es.

## Audiencia objetivo

Tres segmentos por orden de prioridad:

1. **Adultos (25-55) con secuelas de bullying o patrones de máscara emocional.** Llegan buscando "por qué me cuesta decir que no", "complacer demasiado", "me siento solo en grupo", "no encajo". Son la mayoría del tráfico esperado.

2. **Padres, madres y familiares de niños que están sufriendo bullying.** Llegan buscando "qué hacer si mi hijo sufre bullying", "señales de bullying", "cómo hablar con mi hijo". Necesitan recursos prácticos y derivación a profesionales.

3. **Profesores, orientadores escolares y personal sociosanitario.** Audiencia minoritaria pero importante para enlaces y prescripción.

**No son audiencia objetivo:**
- Quien busca un manual técnico (psicólogos, académicos): no es el sitio.
- Quien busca una app o herramienta digital de gestión emocional.
- Quien quiere consultas o terapia: se le redirige a profesionales.

## Objetivos del proyecto (en orden de importancia)

1. **Servir como recurso útil y verificable** para quien sufre o ha sufrido bullying y patrones de máscara.
2. **Construir una lista de boletín** de personas conectadas con el mensaje (objetivo a 12 meses: 1.000 suscriptores reales).
3. **Vender el libro** (en Amazon en Fase 1, en tienda firmada en Fase 2).
4. **Posicionarse en buscadores** para términos relevantes con artículos honestos.
5. **Crecer la sección de testimonios** orgánicamente (Fase 3).

## Lo que NO es objetivo

- Maximizar páginas vistas.
- Vender cursos, talleres, mentorías o consultas.
- Ser una "marca personal" del autor.
- Hacer competición con webs de coaching o psicología.
- Generar engagement por engagement.

## Métricas de éxito (mínimas viables a 6 meses post-lanzamiento)

- 500 visitas únicas/mes orgánicas.
- 200 suscriptores al boletín.
- 1-2 testimonios espontáneos enviados.
- 0 quejas legales o reclamaciones sobre contenido sanitario.
- 0 incidencias de pago/envío en Fase 2.

## Alcance — Fase 1 (MVP estático sin blog ni tienda)

Páginas a entregar:

- `/` — Home
- `/mi-historia` — Quién soy y por qué este proyecto
- `/libro` — Sobre Atrévete (con enlace a Amazon)
- `/recursos` — Hub de recursos (asociaciones, lecturas, enlaces)
- `/ayuda` — Página crítica con teléfonos de ayuda urgente
- `/contacto` — Contacto
- `/aviso-legal`
- `/politica-de-privacidad`
- `/politica-de-cookies`

Componentes globales: Header, Footer (claro, fondo `cream-soft`), NewsletterForm, HelplineBanner, BookCard.

Funcionalidades server-side:
- Cloudflare Worker `noestasroto-newsletter` (alta en Buttondown, doble opt-in)
- Cloudflare Worker `noestasroto-contact` (Resend + detección de crisis)
- `sitemap.xml` estático
- `robots.txt`

La página `/gracias-por-suscribirte` NO se construye — Buttondown gestiona el doble opt-in.

Sin contenido editorial inicial. El blog llega en Fase 2.

## Alcance — Fase 2 (Blog)

Añade:

- `/blog` — Listado de artículos
- `/blog/[slug]` — Artículo individual
- `/blog/categoria/[cat]` — Filtro por categoría (cuatro categorías cerradas: Cicatriz, Para padres, Adultos, Recursos)
- `/empezar` — Itinerario comentado, cuando haya ≥8 artículos publicados
- Sistema MDX: parser de frontmatter, validación de `category`/`sensitive`/`helplineNeeded`, auto-inserción del `HelplineBanner`, `BookCard` automático al cierre
- `rss.xml` del blog
- Sitemap actualizado para incluir artículos y `/empezar`
- Schema.org Article en cada artículo

Lanzamiento con 5-6 artículos publicados antes de anunciar la fase. La home empieza a renderizar los últimos 3 artículos cuando haya ≥3 publicados; antes la sección queda oculta.

## Alcance — Fase 3 (Tienda libro firmado)

Añade:

- `/tienda` — Página de tienda con producto único: libro firmado
- `/tienda/checkout/exito` — Página tras compra exitosa
- `/tienda/checkout/cancelado` — Página tras cancelación
- `/condiciones-de-venta`
- `/devoluciones-envios`
- Worker `noestasroto-stripe` (checkout + webhook)
- Email de confirmación post-pago (Resend)
- Sistema de tracking de pedidos manual (Notion o Airtable + integración mínima)

**Requiere alta de autónomo.**

## Alcance — Fase 4 (Testimonios moderados)

Añade:

- Formulario en `/testimonios` para enviar testimonio
- Worker `submit-testimonio` con moderación manual via email
- Sección visible de testimonios publicados en `/testimonios`

## Alcance — Fase 5 y posteriores

NO planificar arquitectura todavía. Ideas tentativas:

- Versión Kindle del libro (link adicional)
- Audiolibro (link a Audible / Spotify)
- Charlas / talleres presenciales
- Versión inglesa de la web

## Prioridades de calidad

En orden de importancia:

1. **Honestidad editorial.** Cada palabra debe poder defenderse. Cero exageraciones.
2. **Accesibilidad.** Mínimo WCAG AA. Probado con teclado y lector de pantalla.
3. **Privacidad.** Sin trackers, sin cookies de marketing, datos mínimos.
4. **Velocidad.** Lighthouse Performance ≥ 95 en mobile. Tiempo a interactivo ≤ 2s.
5. **SEO técnico.** Sitemap, OG tags, schema.org Article en blog, meta descriptions únicas.
6. **Mantenibilidad.** Mínima superficie de dependencias. Código que cualquiera pueda leer.
