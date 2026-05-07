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

## Alcance — Fase 1

Páginas a entregar:

- `/` — Home
- `/mi-historia` — Quién soy y por qué este proyecto
- `/libro` — Sobre Atrévete (con enlaces a Amazon)
- `/recursos` — Hub de recursos (apunta a `/ayuda` y al blog)
- `/ayuda` — Página crítica con teléfonos de ayuda
- `/blog` — Listado de artículos
- `/blog/[slug]` — Artículo individual
- `/testimonios` — Vacía o con un placeholder explicativo en Fase 1
- `/contacto` — Contacto
- `/legal/privacidad`
- `/legal/aviso-legal`
- `/legal/cookies`

Componentes globales: Header, Footer, NewsletterForm, HelplineBanner, BookCard.

Funcionalidades server-side:
- Cloudflare Worker para alta de boletín
- Cloudflare Worker para formulario de contacto
- Sitemap.xml estático
- robots.txt
- RSS feed del blog

Contenido inicial: 5-6 artículos de blog publicados en el día de lanzamiento, escritos por Antonio (revisados con Claude).

## Alcance — Fase 2

Añade:

- `/tienda` — Página de tienda con producto único: libro firmado
- `/tienda/checkout/exito` — Página tras compra exitosa
- `/tienda/checkout/cancelado` — Página tras cancelación
- `/legal/condiciones-venta`
- `/legal/devoluciones-envios`
- Worker `stripe-webhook` para procesar pagos
- Email de confirmación post-pago (probablemente vía Resend o similar)
- Sistema de tracking de pedidos manual (Notion o Airtable + integración mínima)

## Alcance — Fase 3

Añade:

- Formulario en `/testimonios` para enviar testimonio
- Worker `submit-testimonio` con moderación manual via email
- Sección visible de testimonios publicados en `/testimonios`

## Alcance — Fase 4 y posteriores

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
