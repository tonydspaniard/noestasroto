# Spec 08 — Boletín (Newsletter)

## Filosofía

El boletín es **el activo más importante del proyecto** a largo plazo. Las redes sociales pueden cerrar tu cuenta. La lista de emails te pertenece.

- **Frecuencia**: una vez al mes, salvo excepciones.
- **Contenido**: una idea, una herramienta, una invitación. Texto plano o cerca.
- **Promesa al suscriptor**: "Recibe un correo al mes." Y se cumple.

## Proveedor recomendado

**Buttondown** (`buttondown.email`) — opción principal.

Razones:
- Gratuito hasta 100 suscriptores. ~9$/mes para 1.000.
- Editor minimalista, orientado a escritores.
- Markdown nativo. Sin "drag-and-drop builders".
- API decente.
- Buena entregabilidad.
- Sin trackers cargados por defecto.
- RGPD-friendly, doble opt-in incluido.

**Alternativas:**
- **EmailOctopus** — más barato a partir de cierto volumen.
- **MailerLite** — más popular, más complejo.
- **NO Mailchimp** — caro, complicado.

`{{PENDING_DECISION}}` — confirmar con Antonio antes de integrar.

## Captura del email

### Componente `<NewsletterForm />` reutilizable

Aparece en:
- Bloque dedicado en home
- Footer (versión compacta)
- Final de cada artículo del blog
- Final de `/mi-historia`

**No aparece en:**
- Recursos de ayuda (no es el momento)
- Páginas legales
- Página de contacto

### Estructura

```
[Título]: "Recibe un correo al mes"
[Subtítulo]: "Una idea, una herramienta, una invitación. Nada más."

[Input email]
[Botón: Suscribirme]

[Microcopy]: "Sin spam. Te puedes dar de baja con un click."
```

### Campos

- **Solo email**. Sin nombre, sin intereses, sin checkboxes adicionales.
- Validación: email válido, no vacío.
- Sin casilla obligatoria de privacidad (cubierta por la política, enlazada desde microcopy).

### Comportamiento

1. Usuario introduce email y pulsa "Suscribirme".
2. Frontend → POST a Worker `newsletter-subscribe`.
3. Worker:
   a. Valida formato del email.
   b. Request a Buttondown API con doble opt-in.
   c. Devuelve éxito/error.
4. Frontend muestra estado:
   - **Éxito**: redirige a `/gracias-por-suscribirte` (o cambia componente a éxito si embebido).
   - **Error genérico**: "No hemos podido procesar tu suscripción. Inténtalo de nuevo o escríbenos."
   - **Email ya existe**: "Ya estás suscrito. Si no recibes los correos, mira en spam."

### Doble opt-in

**Obligatorio.** El proveedor envía email de confirmación. El usuario debe pulsar el enlace.

Email de confirmación (plantilla a configurar):

```
Asunto: Confirma tu suscripción — noestasroto.com

Hola,

Acabas de suscribirte al boletín de noestasroto.com.

Para empezar a recibirlo, confirma pulsando aquí:
[Confirmar suscripción]

Si no fuiste tú, ignora este correo.

— Antonio
```

## Página `/gracias-por-suscribirte`

```
[Título grande]: "Gracias"

[Texto]:
   "Acabas de suscribirte. Te llegará un correo de confirmación
   a [email].

   Pulsa el enlace de ese correo para activar tu suscripción
   (si no lo ves, mira en spam).

   Una vez al mes recibirás un correo. No más.

   [Volver al inicio →]"
```

## Estructura del boletín mensual

Plantilla en Buttondown:

```
[Asunto típico]
   Algo concreto y honesto. No "Boletín #5".
   Sí: "Sobre los días en los que la máscara pesa más"
       "Una idea sobre el perdón propio"
       "Si esto te resuena, no estás solo"

[Cuerpo]

   Hola.

   [Apertura — 2-3 frases que conectan con algo común]

   [Cuerpo del correo — la idea principal, 200-400 palabras]

   [Si hay artículo nuevo del blog que mencionar:
      "Hace unos días publiqué [enlace]. Si te interesa, ahí está."]

   [Cierre]
      Gracias por leerme.
      — Antonio

   ---
   noestasroto.com
   [Recursos de ayuda] · [Contacto]
   Te diste de alta el {fecha}. [Darme de baja]
```

**Sin imágenes salvo necesidad concreta.**
**Sin emojis.**
**Sin botones grandes.**
**Sin contadores de descuento o urgencia.**
**Nunca se pide compartir el boletín explícitamente.** (Si la gente quiere, lo hará.)

## Cuándo se envía

- Una vez al mes, en una semana definida (ej. primer jueves).
- Mantener consistencia: si un mes se va a saltar, decirlo en el siguiente.
- **Nunca con prisa.** Mejor saltar un mes que enviar algo flojo.

## Excepciones (correos extra)

Solo dos casos justifican un correo extra:

1. **Lanzamiento del libro firmado** (fase 3) — correo único anunciándolo.
2. **Recurso de ayuda crítico actualizado / información urgente** — raro.

**NO son razones:**
- Black Friday / Navidad / promo comercial.
- Aniversario del proyecto.
- Pedir reseñas en Amazon.

## Gestión de bajas

- **Enlace de baja al final de cada email** — obligatorio por ley.
- **Click → baja inmediata, sin formulario, sin "espera, confirma".**
- **Sin email de "lamentamos verte ir".**

## Datos personales

- Solo se almacena el email.
- **No se trackean clicks** dentro de los emails (Buttondown lo hace por defecto, **desactivar**).
- **No se trackean aperturas** (idem, **desactivar**).
- La política de privacidad cubre el tratamiento.

## Métricas relevantes

- Total suscriptores (objetivo año 1: 500).
- Tasa de apertura (objetivo > 40%, alto para industria).
- Bajas tras envío (objetivo < 2% por correo).
- Crecimiento neto mensual.

**NO son métricas relevantes:**
- "CTR" — los correos no son funnel.
- "Engagement" — los correos no buscan engagement, buscan acompañar.

## Implementación técnica

### Frontend

Componente `<NewsletterForm />` en React. Estados: idle, loading, success, error.

### Worker `newsletter-subscribe`

```typescript
// Pseudocódigo
async function handler(request: Request) {
  const { email } = await request.json();

  if (!isValidEmail(email)) {
    return new Response('Invalid email', { status: 400 });
  }

  // Honeypot check
  // Rate limit por IP

  const buttondownResponse = await fetch('https://api.buttondown.email/v1/subscribers', {
    method: 'POST',
    headers: {
      'Authorization': `Token ${env.BUTTONDOWN_API_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      email_address: email,
      type: 'unactivated',  // doble opt-in
    }),
  });

  if (buttondownResponse.ok) {
    return Response.json({ ok: true });
  } else if (buttondownResponse.status === 400) {
    return Response.json({ ok: false, reason: 'already_subscribed' }, { status: 409 });
  } else {
    return Response.json({ ok: false, reason: 'server_error' }, { status: 500 });
  }
}
```

### Variables de entorno

```
BUTTONDOWN_API_KEY=...    # En Workers Secrets
```

### Anti-spam

- **Honeypot**: campo oculto que solo bots rellenan. Si llega relleno, descartar silenciosamente.
- **Rate limit**: máx 5 intentos por IP cada 10 minutos.
- **Cloudflare Turnstile** (CAPTCHA invisible): si se detecta abuso, activar.

## Pendiente

- Confirmar Buttondown como proveedor `{{PENDING_DECISION}}`.
- Día y semana exacta del envío mensual `{{PENDING_DECISION}}`.
- Plantilla de email visual concreta `{{PENDING_DESIGN}}`.
- Si se automatiza un email de bienvenida `{{PENDING_DECISION}}`.
