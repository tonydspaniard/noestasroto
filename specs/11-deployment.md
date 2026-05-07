# Spec 11 — Despliegue e infraestructura

## Stack desplegado

```
DOMINIO              noestasroto.com         (registrado)
DNS                  Cloudflare              (transferir o usar nameservers de CF)
HOSTING FRONTEND     Cloudflare Pages        (Next.js export estático)
EDGE FUNCTIONS       Cloudflare Workers      (Stripe webhook, newsletter, contacto, admin)
BASE DE DATOS        Cloudflare D1           (pedidos, fase 3)
SECRETS              Cloudflare Workers      (claves de API)
EMAIL TRANSACCIONAL  Resend                  (confirmaciones, contacto)
NEWSLETTER           Buttondown              (envío del boletín)
PAGOS                Stripe                  (checkout)
ANALÍTICA            Cloudflare Web Analytics (gratis, sin cookies)
```

## DNS

`noestasroto.com` debe estar gestionado en Cloudflare (cambiar nameservers en el registrador a los de Cloudflare).

Registros DNS necesarios:

| Tipo | Nombre | Valor | Notas |
|---|---|---|---|
| A | `@` | (auto-gestionado por CF Pages) | CF configura al conectar el dominio a Pages |
| CNAME | `www` | `noestasroto.com` | Redirección WWW → no-WWW |
| MX | `@` | (configurar email del proveedor elegido) | Para `antonio@noestasroto.com` |
| TXT | `@` | SPF, DKIM, DMARC | Para envío desde Resend |
| TXT | `_dmarc` | `v=DMARC1; p=quarantine; rua=mailto:antonio@...` | DMARC |

**Política**: redirigir `www` a sin-www (no al revés). Forma canónica: `noestasroto.com`.

## Email del dominio

Antonio necesita `antonio@noestasroto.com` para:
- Email "from" en transaccionales y boletín
- Email de contacto público

**Opciones:**

1. **Cloudflare Email Routing** (gratis) — recomendado para empezar. Reenvía a Gmail/Outlook personal.
2. **Google Workspace** (~6€/mes) — buzón completo profesional.
3. **Fastmail** (~5€/mes) — alternativa privada.

**Recomendación**: Cloudflare Email Routing al principio, migrar a Workspace cuando el proyecto lo pida. `{{PENDING_DECISION}}`

## Entornos

### Producción
- **Branch**: `main`
- **URL**: `https://noestasroto.com`
- **Despliegue**: automático en cada push a `main`

### Staging / Preview
- **Branch**: cualquier rama excepto `main`
- **URL**: `https://[branch-name].noestasroto.pages.dev` (CF la genera)
- Usar para validar antes de merge

### Local
- **Comando**: `pnpm dev` (puerto 3000)
- **Workers**: `wrangler dev` (puerto 8787)

## Variables de entorno

**Nunca se commitea un `.env` con valores reales.** Hay un `.env.example` con claves vacías.

Variables sensibles se gestionan en **Cloudflare** (Pages → Settings → Environment Variables, y Workers → Settings → Variables).

```bash
# Site
SITE_URL=https://noestasroto.com           # Preview: subdominio de la branch
ADMIN_EMAIL=antonio@noestasroto.com

# Stripe (fase 3)
STRIPE_SECRET_KEY=sk_live_...               # Preview: sk_test_...
STRIPE_PUBLISHABLE_KEY=pk_live_...          # idem
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ID_LIBRO_FIRMADO=price_...

# Newsletter
BUTTONDOWN_API_KEY=...

# Email transaccional
RESEND_API_KEY=re_...

# Database (fase 3)
DATABASE_BINDING=DB                          # nombre del binding en wrangler.toml

# Admin
ADMIN_PASSWORD=...                           # o sistema magic-link

# Anti-spam
TURNSTILE_SECRET_KEY=...                     # si activamos Cloudflare Turnstile
```

### Set-up inicial

1. `cp .env.example .env.local`
2. Rellenar valores de **test** (Stripe test, Buttondown sandbox).
3. `pnpm install`
4. `pnpm dev`

**Nota**: webhooks de Stripe en local con `stripe listen --forward-to localhost:8787/api/webhooks/stripe`.

## Estructura de Cloudflare

### Cloudflare Pages

- **Project name**: `noestasroto`
- **Framework preset**: Next.js (Static HTML Export)
- **Build command**: `pnpm build`
- **Build output directory**: `out`
- **Node version**: 20 LTS (especificar en `.nvmrc`)
- **Custom domain**: `noestasroto.com`

### Cloudflare Workers

Separados por responsabilidad. Cada uno con su `wrangler.toml`.

**Worker 1: `noestasroto-newsletter`**
- Endpoint: `/api/newsletter/subscribe`
- Función: añadir suscriptor a Buttondown.

**Worker 2: `noestasroto-contact`**
- Endpoint: `/api/contact`
- Función: enviar email a Antonio + respuesta automática (con detección de crisis).

**Worker 3: `noestasroto-stripe`** (fase 3)
- Endpoints:
  - `/api/checkout/create-session` (POST)
  - `/api/webhooks/stripe` (POST)

**Worker 4: `noestasroto-admin`** (fase 3)
- Endpoints protegidos:
  - `/admin/pedidos` (GET)
  - `/admin/pedidos/[id]/enviar` (POST)
  - `/admin/configuracion` (GET, POST)

### Cloudflare D1

**Base de datos**: `noestasroto-db`

**Tablas** (esquema en `/workers/_db/schema.sql`):
- `orders` (definida en `specs/05-shop.md`)
- `contact_messages` (registro de mensajes con flag de crisis)
- `subscribers` (replicación local opcional, backup propio del newsletter)

Migraciones con Wrangler (`wrangler d1 migrations`).

## CI/CD

### Cloudflare Pages (build automático)

En panel de CF Pages:
- Production branch: `main`
- Build settings: como arriba
- Auto-deploy on push: activado

### Workers (despliegue manual)

```bash
cd workers/newsletter && wrangler deploy
cd workers/stripe && wrangler deploy
```

Manual a propósito (más seguro). En el futuro automatizar con GitHub Actions + `wrangler-action` si se quiere.

## Routes en Cloudflare

| Ruta | Destino |
|---|---|
| `/api/newsletter/*` | Worker `noestasroto-newsletter` |
| `/api/contact` | Worker `noestasroto-contact` |
| `/api/checkout/*` | Worker `noestasroto-stripe` |
| `/api/webhooks/*` | Worker `noestasroto-stripe` |
| `/admin/*` | Worker `noestasroto-admin` |
| `/*` (resto) | Cloudflare Pages |

## Seguridad

### Headers HTTP

Configurar en `_headers` (raíz de Pages):

```
/*
  Strict-Transport-Security: max-age=63072000; includeSubDomains; preload
  X-Content-Type-Options: nosniff
  X-Frame-Options: DENY
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://js.stripe.com https://challenges.cloudflare.com; frame-src https://js.stripe.com https://challenges.cloudflare.com; img-src 'self' data:; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; connect-src 'self' https://api.stripe.com https://buttondown.email
```

CSP a refinar conforme se integran servicios.

### HTTPS

- Obligatorio en todo el sitio.
- Cloudflare Pages emite certificado automático.
- Forzar HTTPS en panel de CF (SSL/TLS → "Full strict").
- HSTS activado.

### Protección DDoS

Cloudflare protege por defecto. Sin configuración adicional inicial.

### Rate limiting

Configurar en Cloudflare WAF:

| Ruta | Límite |
|---|---|
| `/api/newsletter/subscribe` | 5 req / 10 min por IP |
| `/api/contact` | 3 req / 30 min por IP |
| `/api/checkout/create-session` | 10 req / 10 min por IP |

## Backups

### D1
- Cloudflare hace snapshots automáticos.
- **Adicionalmente**: exportar `orders` cada semana a R2 (cron worker).

### Repositorio
- En GitHub (privado o público, decisión de Antonio `{{PENDING_DECISION}}`).
- GitHub es el backup de facto del código y contenido.

### Configuración
- Documentar valores no sensibles en este archivo.
- **Los secretos NUNCA se backupean en texto plano.**

## Monitorización

### Estado del sitio
- Cloudflare ofrece monitor básico de disponibilidad.
- **UptimeRobot** (gratuito, 50 monitores) para alerta por email si la web cae.

### Errores en Workers
- Logs visibles en panel de Cloudflare.
- Configurar alerta si tasas de error altas.

### Errores en frontend
- Sin Sentry de momento. Si un usuario reporta, investigamos a mano.
- Si hay tráfico significativo, considerar Sentry (plan gratuito sirve).

## Plan de coste estimado

**Mientras el proyecto sea pequeño:**
- Cloudflare Pages: **gratis** (500 builds/mes, ancho de banda ilimitado).
- Cloudflare Workers: **gratis** (100k requests/día).
- Cloudflare D1: **gratis** (5M reads/día).
- Cloudflare Web Analytics: **gratis**.
- Stripe: **0,25€ + 1,4%** por transacción europea (sin coste fijo).
- Buttondown: **gratis** hasta 100 suscriptores; **9$/mes** desde 100 hasta 1.000.
- Resend: **gratis** hasta 3.000 emails/mes.
- Dominio: ~10€/año.

**Total previsto fase 1-2**: ~10-20€/año.

**Fase 3 con tráfico real:**
- Buttondown: ~10$/mes
- Resend: probablemente sigue gratis hasta varios cientos de pedidos/mes
- Stripe: variable
- **Total**: ~150-200€/año fijo + comisiones por venta

Mucho margen antes de tener costes serios.

## Procedimiento de despliegue inicial (checklist)

1. Crear repo en GitHub.
2. Inicializar Next.js con TypeScript.
3. Configurar Tailwind y tokens de diseño.
4. Crear estructura de carpetas según spec.
5. Implementar páginas mínimas (placeholder fase 1).
6. Conectar dominio a Cloudflare.
7. Crear proyecto en Cloudflare Pages, conectar repo.
8. Verificar primer despliegue.
9. Configurar DNS adicionales (email, etc.).
10. Configurar Cloudflare Web Analytics.
11. Crear cuenta en Buttondown, obtener API key.
12. Crear cuenta en Resend, verificar dominio.
13. Crear cuentas Stripe (cuando aplique fase 3).
14. Implementar Workers progresivamente.
15. Validar TODO el flujo en preview antes de merge a main.

## Pendiente

- Repo público o privado `{{PENDING_DECISION}}`
- Proveedor de email del buzón (Email Routing vs Workspace) `{{PENDING_DECISION}}`
- Confirmar Buttondown como proveedor `{{PENDING_DECISION}}`
- Generar `.nvmrc` con la versión exacta de Node a usar
