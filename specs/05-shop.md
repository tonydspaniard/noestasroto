# Spec 05 — Tienda del libro firmado (Fase 3)

**No implementar en fase 1.** Antes de empezar fase 3, validar que Antonio está dado de alta como autónomo y tiene Stripe activo.

## Modelo de negocio

- Antonio compra **Author Copies** del libro a Amazon KDP.
  - Coste por copia: ~2,05€ + envío.
  - Llegada estimada: 5-10 días.
  - Mantiene stock pequeño en casa (5-10 unidades).
- Cliente compra en `/libro/firmado` (o `/tienda`).
- Stripe procesa el pago.
- Antonio recibe notificación, firma el libro, lo empaqueta y envía por **Correos**.
- Cliente recibe email con número de seguimiento.

## Precio

| Concepto | Importe |
|---|---|
| Libro firmado | **17,99 €** |
| Envío España peninsular | **3,50 €** |
| Envío Baleares | **4,50 €** |
| Envío Canarias / Ceuta / Melilla | **9,00 €** |
| **Total típico (peninsular)** | **21,49 €** |

Comparación honesta con Amazon: 9,99€ con envío Prime gratis. La diferencia se justifica por firma a mano, dedicatoria y apoyo directo al proyecto. **No se hace marketing agresivo de la diferencia.**

### Margen estimado por copia

- Ingreso bruto: 17,99 €
- Coste copia (Amazon): ~2,05 €
- Coste envío Amazon → Antonio (prorrateo): ~0,50 €
- Coste envío Antonio → cliente: ~3,50 € (cobrado al cliente)
- Comisión Stripe (1,4% + 0,25€): ~0,50 €
- IVA según régimen
- **Margen estimado: 11-13 €** (frente a 3,94€ por copia en Amazon — 3x más rentable)

## Restricciones de envío

**Solo España** en fase 3 (Península, Baleares, Canarias, Ceuta, Melilla). Sin envíos internacionales hasta nueva discusión. Microcopy: *"Envíos solo a España. Si vives fuera, puedes comprar el libro en Amazon de tu país."*

## Flujo de compra

### Paso 1 — Página `/libro/firmado`

```
[Imagen del libro abierto con firma visible]
   Foto cuidada, sobria. Sin texto sobre la imagen.

[Título]
   Atrévete, firmado por Antonio

[Precio]
   17,99 €  + envío

[Bloque de personalización — IMPORTANTE]
   "El libro lleva una dedicatoria escrita a mano por Antonio.
   Dime para quién es y, si quieres, qué quieres que escriba."

   Campo 1 — "Para quién es" (input texto, requerido)
      Placeholder: "Para Marta, para mí mismo, para mi sobrino Lucas..."

   Campo 2 — "Mensaje (opcional)" (textarea, máx 200 caracteres)
      Placeholder: "Si quieres que añada algo concreto. Si no,
      Antonio escribirá una dedicatoria estándar."

[Selector de envío]
   ○ España peninsular — 3,50 €
   ○ Baleares — 4,50 €
   ○ Canarias / Ceuta / Melilla — 9,00 €

[Total dinámico]

[Botón: Comprar — 21,49 €]   ← se actualiza con el total

[Bloque de honestidad bajo el botón]
   "Este es un proceso artesanal: pides el libro, Antonio lo firma
   a mano, lo empaqueta y lo envía desde Correos. Tarda entre 5 y 10
   días en llegar. Si necesitas el libro mañana, mejor cómpralo
   en Amazon."

[Bloque "qué pasa después"]
   1. Pagas con tarjeta a través de Stripe (proceso seguro)
   2. Antonio recibe la notificación y firma tu libro
   3. Te llega un email con el número de seguimiento de Correos
   4. El libro llega a tu casa

[Pequeño aviso legal abajo]
   "Al comprar aceptas las condiciones de venta y la política de privacidad."
```

### Paso 2 — Stripe Checkout

- Redirigir al Checkout hosted de Stripe.
- Stripe captura: tarjeta, dirección de envío, email.
- Configurar envío como **obligatorio**.
- Pago exitoso → `/pedido-confirmado?session_id=cs_xxx`
- Pago fallido → `/libro/firmado?error=payment_failed`

### Paso 3 — `/pedido-confirmado`

```
[Título: Gracias por tu pedido]

   Antonio recibirá la notificación y firmará tu libro.
   Te llegará un correo en los próximos días con el número
   de seguimiento de Correos.

   Si tienes cualquier duda, escríbenos a [email].

   [Volver al inicio →]
```

### Paso 4 — Email transaccional al cliente

Asunto: `Tu libro firmado está en camino`

```
Hola [nombre],

Acabas de comprar Atrévete firmado en noestasroto.com.

Detalles del pedido:
- Para: [a quién va dedicado]
- Mensaje: [si dejó uno]
- Envío: [tipo]
- Total: [importe]

Antonio firmará tu libro y lo enviará desde Correos en los próximos
días. Cuando lo deposite, recibirás otro correo con el número de
seguimiento.

Si tienes cualquier duda, responde a este correo.

— Antonio Ramírez Cobos
   noestasroto.com
```

### Paso 5 — Email a Antonio

Asunto: `[noestasroto] Nuevo pedido firmado — [nombre cliente]`

```
NUEVO PEDIDO

Cliente: [nombre]
Email: [email]
Total pagado: [importe]

DEDICATORIA
Para: [a quién]
Mensaje: [texto del mensaje, o "(sin mensaje, dedicatoria estándar)"]

ENVÍO
Dirección: [dirección completa]
Tipo: [Peninsular / Baleares / Canarias-Ceuta-Melilla]
Coste envío: [importe]

ID Stripe: cs_xxx
Ver en dashboard: https://dashboard.stripe.com/payments/[id]

Marca como enviado: https://noestasroto.com/admin/pedidos/[id]
```

### Paso 6 — Antonio gestiona el pedido

Antonio firma el libro, lo empaqueta y va a Correos. Pide envío con seguimiento (Correos Ordinario nacional, Paq Premium, etc.). Recibe código de seguimiento.

Vuelve a casa, accede a `/admin/pedidos/[id]` (página interna protegida con contraseña), introduce el código de seguimiento, marca como enviado. Esto dispara el segundo email al cliente.

### Paso 7 — Email de envío al cliente

Asunto: `Tu libro está en camino`

```
Hola [nombre],

Tu libro firmado ya está en camino.

Número de seguimiento Correos: [tracking_id]
Sigue el envío aquí: https://www.correos.es/es/es/herramientas/localizador/envios/detalle?tracking-number=[tracking_id]

Plazo estimado: 3-5 días laborables.

— Antonio
   noestasroto.com
```

## Dashboard de admin (`/admin/pedidos`)

**Protección:**
- Acceso por contraseña simple (variable `ADMIN_PASSWORD`).
- O link mágico al email de Antonio. `{{PENDING_DECISION}}`

**Listado** (tabla simple):

| Fecha | Cliente | Total | Estado | Acción |
|---|---|---|---|---|
| 2026-05-15 | Marta García | 21,49€ | Pendiente | Marcar enviado |
| 2026-05-14 | Luis Pérez | 22,49€ | Enviado ✓ | Ver detalle |

**Detalle de pedido:**

```
Cliente: Marta García
Email: marta@ejemplo.com

Dedicatoria
   Para: Marta
   Mensaje: "Para que recuerdes lo que valemos"

Envío
   Calle Mayor 12, 3B
   28013 Madrid (España)
   Tipo: Peninsular - 3,50€

Pago
   Total: 21,49€
   Stripe ID: cs_xxx
   [Ver en Stripe →]

Estado: Pendiente

[Marcar como enviado]
   ↓ al pulsar:
   Input para introducir tracking de Correos
   [Confirmar y notificar al cliente]
```

## Estados de un pedido

```
Pendiente       — pago confirmado, libro pendiente de firmar y enviar
Enviado         — Antonio lo envió, hay tracking
Entregado       — el cliente lo recibió (opcional)
Devuelto        — algún problema, se gestiona caso a caso
Reembolsado     — pago devuelto vía Stripe
```

## Devoluciones y reembolsos

> Si el libro llega dañado durante el envío, escríbenos en los 7 días
> siguientes a la entrega y te lo reemplazamos sin coste o te devolvemos
> el dinero íntegro, lo que prefieras.
>
> No aceptamos devoluciones por cambio de opinión: cada libro está firmado
> y dedicado a tu nombre, lo que lo convierte en un producto personalizado
> que no podemos revender.

Esta política está protegida por la legislación europea de consumo (productos personalizados exentos del derecho de desistimiento de 14 días). Detalles en `specs/10-legal.md`.

## Inventario y agotamiento

Sin sistema automático mientras la operación es pequeña. Antonio gestiona stock mentalmente.

**Si Antonio no tiene stock:**
- Toggle en `/admin/configuracion`: "Tienda abierta" / "Tienda cerrada"
- Cuando está cerrada, `/libro/firmado` muestra:
  ```
  La tienda está temporalmente sin stock.
  Antonio está pidiendo más copias a Amazon. Estará disponible
  en los próximos días.

  Mientras tanto, puedes comprar en Amazon: [enlace]

  Si quieres avisarte cuando vuelva el stock, suscríbete al boletín:
  [form]
  ```
- Stripe Checkout deshabilitado.

## Implementación técnica

### Frontend
- `/libro/firmado` estática (SSG).
- Formulario envía a Worker que crea sesión de Stripe Checkout.

### Workers

**Worker 1: `create-checkout-session`**
- Recibe POST con datos del formulario
- Valida campos
- Crea sesión Stripe con metadata (dedicatoria, mensaje)
- Devuelve URL al frontend
- Frontend hace redirect

**Worker 2: `stripe-webhook`** (`/api/webhooks/stripe`)
- Verifica firma con `STRIPE_WEBHOOK_SECRET`
- Evento `checkout.session.completed`:
  1. Inserta pedido en D1
  2. Email al cliente (Resend)
  3. Email a Antonio
- Evento `charge.refunded`:
  1. Marca pedido como reembolsado en D1

**Worker 3: `mark-shipped`** (`/api/admin/pedidos/[id]/enviar`)
- Protegido con auth admin
- Actualiza estado y guarda tracking
- Email al cliente con tracking

### Base de datos D1

```sql
CREATE TABLE orders (
  id TEXT PRIMARY KEY,
  stripe_session_id TEXT UNIQUE NOT NULL,
  stripe_payment_intent_id TEXT,
  customer_name TEXT NOT NULL,
  customer_email TEXT NOT NULL,
  customer_phone TEXT,
  shipping_address_line1 TEXT NOT NULL,
  shipping_address_line2 TEXT,
  shipping_city TEXT NOT NULL,
  shipping_postal_code TEXT NOT NULL,
  shipping_state TEXT,
  shipping_country TEXT NOT NULL DEFAULT 'ES',
  shipping_zone TEXT NOT NULL CHECK(shipping_zone IN ('peninsular', 'baleares', 'canarias_ceuta_melilla')),
  shipping_cost INTEGER NOT NULL,        -- céntimos
  product_price INTEGER NOT NULL,        -- céntimos
  total INTEGER NOT NULL,                -- céntimos
  currency TEXT NOT NULL DEFAULT 'EUR',
  dedication_to TEXT NOT NULL,
  dedication_message TEXT,
  status TEXT NOT NULL CHECK(status IN ('pending', 'shipped', 'delivered', 'returned', 'refunded')) DEFAULT 'pending',
  tracking_number TEXT,
  shipped_at DATETIME,
  delivered_at DATETIME,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  notes TEXT
);

CREATE INDEX idx_orders_status ON orders(status);
CREATE INDEX idx_orders_created ON orders(created_at);
CREATE INDEX idx_orders_email ON orders(customer_email);
```

## Email transaccional

**Resend** (resend.com). Plan gratuito: 3.000 emails/mes, 100/día.

"From": `Antonio Ramírez Cobos <antonio@noestasroto.com>` (tras verificar dominio con SPF/DKIM/DMARC).

Templates:
- HTML simple, sin imágenes ni diseños complejos.
- Versión texto plano siempre incluida.
- Footer: enlace a /contacto y enlace al boletín si quiere darse de baja.

## Aspectos legales mínimos

- **Estar dado de alta como autónomo** o tener entidad antes del primer pedido.
- **Factura electrónica obligatoria** desde determinado umbral. Investigar.
- **IVA** correctamente declarado (libros: tipo superreducido 4% en España).
- **Condiciones de venta** publicadas — `specs/10-legal.md`.

## Métricas a vigilar

- Pedidos por mes (objetivo inicial: 5-10/mes)
- Conversión `/libro/firmado` → pedido completado
- Tiempo medio entre pedido y envío (objetivo < 5 días)
- Tasa de devoluciones (objetivo < 2%)

## Pendiente

- Precio final del libro firmado `{{PENDING_DECISION}}` (propuesta: 17,99€)
- URL de la tienda: `/libro/firmado` o `/tienda` `{{PENDING_DECISION}}`
- Sistema de admin: contraseña vs link mágico `{{PENDING_DECISION}}`
- Cómo gestionar pedidos urgentes — discutir cuando ocurra
- Envíos internacionales — discutir cuando haya tracción
