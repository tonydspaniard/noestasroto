# noestasroto.com — Documentación del proyecto

Este paquete contiene toda la documentación necesaria para construir y mantener noestasroto.com en sesiones posteriores con Claude (o con cualquier desarrollador).

## Estructura

```
noestasroto/
├── CLAUDE.md                                # Lee esto primero, siempre
├── DESIGN.md                                # Sistema de diseño formal (formato Stitch) para agentes coder
├── specs/
│   ├── 00-overview.md                       # Visión general del proyecto
│   ├── 01-content-strategy.md               # Tono, voz, léxico (IMPORTANTE)
│   ├── 02-information-architecture.md       # Estructura de URLs, navegación
│   ├── 03-design-system.md                  # Colores, tipografía, componentes
│   ├── 04-pages.md                          # Spec detallada de cada página
│   ├── 05-shop.md                           # Tienda del libro firmado (fase 3)
│   ├── 06-blog.md                           # Sistema de blog (fase 2)
│   ├── 07-help-resources.md                 # Recursos de ayuda (LA SECCIÓN MÁS IMPORTANTE)
│   ├── 08-newsletter.md                     # Boletín (Buttondown)
│   ├── 09-seo-and-analytics.md              # SEO + Cloudflare Analytics
│   ├── 10-legal.md                          # RGPD, condiciones, política privacidad
│   ├── 11-deployment.md                     # Cloudflare Pages + Workers + D1
│   └── 12-design-references.md              # Qué tomar de Manson y qué no, referencias estéticas
└── README.md                                # Este archivo
```

## Cómo usar este paquete

### En tu ordenador local

1. **Crea una carpeta** en tu ordenador donde quieras tener el proyecto. Por ejemplo: `~/proyectos/noestasroto/`

2. **Copia todos estos archivos** dentro de esa carpeta, manteniendo la estructura (CLAUDE.md en la raíz, specs/ como subcarpeta).

3. **Inicializa un repositorio git** dentro de esa carpeta:
   ```bash
   cd ~/proyectos/noestasroto
   git init
   git add .
   git commit -m "Documentación inicial del proyecto"
   ```

4. **Crea un repositorio en GitHub** (privado si lo prefieres) y conecta tu carpeta local:
   ```bash
   git remote add origin https://github.com/tu-usuario/noestasroto.git
   git push -u origin main
   ```

### Cuando empieces una nueva sesión de Claude (Claude Code, Claude Desktop, etc.)

**Lo primero que debe hacer Claude en cualquier sesión nueva es leer `CLAUDE.md`.** Después debe leer las specs relevantes según la tarea.

Si usas **Claude Code** desde la terminal, el archivo `CLAUDE.md` se carga automáticamente en cada sesión que abres dentro de la carpeta del proyecto. Es una convención que Claude Code reconoce.

Si usas **Claude Desktop** o el chat de Anthropic, al iniciar una nueva conversación puedes decirle algo como:

> "Voy a trabajar en el proyecto noestasroto.com. Te paso primero el archivo CLAUDE.md y las specs relevantes para que tengas contexto. ¿Qué necesitas leer antes de empezar?"

Y entonces le pasas los archivos.

### Marcadores que verás en el código

Los archivos contienen marcadores especiales que indican cosas pendientes:

- `{{PENDING_AUTHOR}}` — contenido que debes escribir o validar tú (foto, biografía, etc.)
- `{{PENDING_LEGAL}}` — texto que requiere revisión por abogado
- `{{PENDING_DESIGN}}` — decisión visual que validar
- `{{PENDING_DECISION}}` — decisión técnica o de producto pendiente

Cuando una sesión de Claude detecte uno de estos marcadores, te avisará al final de su respuesta.

## Decisiones ya cerradas

No hace falta volver a discutirlas en cada sesión:

- **Dominio**: noestasroto.com
- **Stack**: Next.js 14+ App Router en modo export estático
- **Hosting**: Cloudflare Pages
- **Backend**: Cloudflare Workers + D1
- **Pagos**: Stripe Checkout (Hosted)
- **Idioma**: Español de España, monolingüe
- **Mercado**: España + LATAM lectura, envíos físicos solo a España
- **Distribución libro firmado**: Author Copies de Amazon → Antonio firma → Correos
- **Analítica**: Cloudflare Web Analytics (gratis, sin cookies)
- **Sin Google Analytics, sin Meta Pixel, sin trackers externos**

## Fases del proyecto

**Fase 1 — MVP** (2-4 semanas)
- Inicio, Mi historia, Libro (con enlace a Amazon), Recursos de ayuda, Contacto, Newsletter.

**Fase 2 — Blog editorial**
- Sistema MDX, 4 categorías, primer batch de 5-6 artículos antes de anunciar.

**Fase 3 — Tienda del libro firmado**
- Stripe Checkout, dashboard interno, integración Correos.
- **Requiere estar dado de alta como autónomo.**

**Fase 4 — Testimonios moderados**
**Fase 5 — Extensiones (vídeo, podcast, etc.)**

## Próximos pasos sugeridos

1. **Leer CLAUDE.md y specs/00-overview.md** para tener visión completa.
2. **Decidir las preguntas pendientes** marcadas con `{{PENDING_DECISION}}` que sean bloqueantes.
3. **Empezar fase 1** con una nueva sesión de Claude:
   - Inicializar proyecto Next.js
   - Configurar Tailwind y tokens de diseño
   - Implementar primera versión de las páginas mínimas
4. **Conectar el dominio a Cloudflare Pages**.
5. **Iterar en preview** antes de hacer público.

## Filosofía rectora

Si en algún punto dudas, recuerda las tres reglas que cierran CLAUDE.md:

> Si la duda es entre "ayudar al lector" y "convertir al lector", siempre gana ayudar.
>
> Si la duda es entre "lo limpio" y "lo llamativo", siempre gana lo limpio.
>
> Si la duda es entre "decir más" y "decir menos", casi siempre gana decir menos.

Esta web es un libro digital con tienda anexa. No una landing de infoproductos.

---

Antonio, este paquete representa el plano completo del proyecto. Está pensado para que sobreviva a sesiones distintas y desarrolladores distintos sin perder coherencia. Cuídalo como cuidas el libro.

Y recuerda lo que cierra todo:

**No estás roto. Estás escondido.**
