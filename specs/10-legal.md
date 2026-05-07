# Spec 10 — Aspectos legales

> ⚠️ **Esta spec NO sustituye a un asesor legal.** Antonio debe contratar a un profesional o usar un servicio de generación legal (iubenda, etc.) para validar y firmar todos los textos legales. Lo que sigue son **especificaciones funcionales**.

## Marco legal aplicable

- **RGPD** (Reglamento General de Protección de Datos UE 2016/679)
- **LOPDGDD** (Ley Orgánica 3/2018, desarrollo nacional español del RGPD)
- **LSSI** (Ley 34/2002 de Servicios de la Sociedad de la Información)
- **TRLGDCU** (RDL 1/2007, defensa de consumidores y usuarios)

## Páginas legales obligatorias

### `/aviso-legal`

Obligatoria por LSSI. Debe contener:

- **Identidad del titular**: Antonio Ramírez Cobos
- **NIF**: `{{PENDING_AUTHOR}}`
- **Domicilio profesional o postal**: `{{PENDING_AUTHOR}}`
- **Email de contacto**: el oficial del proyecto
- **Datos registrales** si los hubiere
- **Términos de uso del sitio**:
  - Quién puede usarlo
  - Propiedad intelectual de los contenidos (Antonio retiene todos los derechos)
  - Limitación de responsabilidad
  - **Cláusula clave**: *"La información publicada en este sitio no constituye consejo médico, psicológico, legal ni profesional. Si vives una situación que requiere ayuda especializada, acude a un profesional cualificado."*

### `/politica-de-privacidad`

Obligatoria por RGPD/LOPDGDD. Debe contener:

- **Responsable del tratamiento**: Antonio Ramírez Cobos
- **Datos de contacto del responsable**
- **Finalidades del tratamiento**:
  1. Gestión de suscripciones al boletín (base legal: consentimiento)
  2. Atención de consultas (base legal: consentimiento + interés legítimo)
  3. Gestión de pedidos del libro firmado (base legal: ejecución de contrato)
- **Datos que se recogen**:
  - Newsletter: email
  - Contacto: nombre, email, mensaje
  - Pedidos: nombre, email, dirección postal, teléfono opcional, datos de pago (gestionados por Stripe, no almacenados por nosotros)
- **Conservación**:
  - Newsletter: hasta que el usuario se dé de baja
  - Contacto: 2 años desde el último intercambio
  - Pedidos: plazo legalmente exigido (típicamente 6 años por contabilidad e IVA)
- **Destinatarios y encargados de tratamiento**:
  - Cloudflare Inc. (hosting, EE.UU., adherido a Data Privacy Framework)
  - Stripe Payments Europe Ltd. (pagos, Irlanda)
  - Buttondown Inc. (boletín, EE.UU., adherido a DPF)
  - Resend Inc. (email transaccional, EE.UU., adherido a DPF)
  - Cualquier otro proveedor utilizado
- **Transferencias internacionales**: sí (a EE.UU.), bajo Data Privacy Framework
- **Derechos del interesado**: acceso, rectificación, supresión, limitación, portabilidad, oposición, no ser objeto de decisiones automatizadas. Cómo ejercerlos: email a la dirección oficial.
- **Reclamación ante AEPD** (`aepd.es`)
- **Última actualización**: fecha visible

### `/politica-de-cookies`

**Estado actual: prácticamente ninguna cookie.**

- Cloudflare Web Analytics: **sin cookies**
- Stripe Checkout: cookies propias en su dominio
- Buttondown: cookies en su dominio si visitan los emails
- **El sitio en sí no establece cookies de tracking**

Esto significa que **no necesitamos banner de cookies invasivo**.

Sí necesitamos:
- Página `/politica-de-cookies` que explique qué cookies hay (técnicas mínimas si las hay) y qué cookies de terceros pueden activarse al usar funciones específicas.
- Enlace en footer.

**NO usamos banner "Aceptar cookies"** mientras no haya cookies de tracking. Si se añade Analytics con cookies, se replantea.

### `/condiciones-de-venta` (fase 3)

Solo cuando exista la tienda. Debe contener:

- **Identidad del vendedor**: igual que aviso legal
- **Productos en venta**: el libro firmado, descripción, precio
- **Forma de pago**: tarjeta vía Stripe
- **Plazo y condiciones de envío**:
  - España peninsular: 5-10 días desde el pedido
  - Baleares: 7-14 días
  - Canarias / Ceuta / Melilla: 10-15 días
- **Política de devoluciones y desistimiento**:
  - **Productos personalizados**: el libro se firma y dedica a una persona concreta. Esto lo convierte en **producto personalizado** (RDL 1/2007, art. 103.c), por lo que **NO está sujeto al derecho de desistimiento de 14 días**.
  - **Excepción por defecto en producto**: si el libro llega dañado o con defectos, derecho a reposición o reembolso íntegro durante 30 días.
  - **Consentimiento expreso**: checkbox obligatorio antes de Stripe Checkout: *"Entiendo que el libro se personaliza con dedicatoria y por tanto no aplica el derecho de desistimiento de 14 días, salvo defectos del producto."*
- **Resolución de conflictos**: jurisdicción ordinaria. Mencionar plataforma europea ODR (`https://ec.europa.eu/consumers/odr`) por exigencia legal.
- **IVA**: precios con IVA incluido (libros con IVA superreducido del 4% en España).

### Información obligatoria antes del primer pedido

- **Antonio dado de alta como autónomo** o entidad jurídica.
- **Cuenta de Stripe** verificada con NIF.
- **IVA correctamente configurado** en Stripe (4% para libros).
- **Modelos fiscales en regla** (303 trimestral, 130/131, etc.).

Si Antonio NO está dado de alta, **fase 3 no se puede ejecutar legalmente**. Hasta entonces, la web solo enlaza a Amazon.

## Formularios y consentimientos

### Formulario de contacto

- Casilla obligatoria (NO premarcada): *"He leído y acepto la [política de privacidad]."*
- Si no se marca, el formulario no envía.

### Formulario de newsletter

- **Sin casilla obligatoria** (basta con el doble opt-in).
- Microcopy bajo el form: *"Al suscribirte aceptas nuestra [política de privacidad]."*
- Doble opt-in obligatorio.

### Formulario de tienda (fase 3)

- Casilla 1 (obligatoria): *"He leído y acepto las [condiciones de venta] y la [política de privacidad]."*
- Casilla 2 (obligatoria): *"Entiendo que el libro se personaliza con dedicatoria y por tanto no aplica el derecho de desistimiento de 14 días, salvo defectos del producto."*

## Otros requisitos

### Derechos de imagen y propiedad intelectual

- **Foto del autor**: propiedad de Antonio. Si la hace un profesional, contrato firmado de cesión.
- **Fotos en blog**: derechos en regla. **No se usan imágenes de Google.**
- **Textos del blog**: propiedad de Antonio. Licencia: **todos los derechos reservados** (no Creative Commons salvo decisión consciente).
- **Citas a otras obras**: textuales, breves, con cita explícita y autoría. Encajan en el límite de cita académica/educativa.

### Menciones a personas

- **Familiares**: solo con permiso explícito.
- **Curro y otros amigos**: con permiso.
- **El sobrino**: con cuidado especial. Solo lo que él autorice y evitando datos identificativos si prefiere.
- **Empresas o profesionales mencionados**: si la mención es elogiosa y verídica, sin problema. Si es crítica, mucho cuidado.

### Líneas de ayuda

- **Información pública**, referenciable libremente.
- No requieren permiso para mencionar.
- Sí requieren verificación periódica (`specs/07`).

### Avisos en contenido sensible

Cualquier artículo o página que toque temas serios (suicidio, autolesión, abuso, salud mental aguda) debe incluir:

```
[Bloque al final, visualmente discreto]

   Si lo que cuento aquí lo estás viviendo, no estás solo.

   024 — Atención a la conducta suicida (24h, gratuito)
   116 111 — Si eres menor o eres familia (ANAR)

   Esta web acompaña, no sustituye a un profesional.
```

## Datos sensibles

**No se recogen** en ningún formulario:
- Datos de salud
- Orientación sexual o religiosa
- Afiliación política o sindical
- DNI o documentos identificativos (excepto en facturación cuando sea exigible)

## Edad mínima

LOPDGDD permite suscripciones desde 14 años en España.

**Política:**
- Sitio abierto a todas las edades.
- Boletín y formulario de contacto: adecuados desde 14 años.
- Tienda (fase 3): mayoría de edad (18 años) por la transacción económica. Avisar en condiciones.

## Obligaciones técnicas

- ✅ Doble opt-in en suscripción al boletín
- ✅ Casillas de privacidad NO premarcadas
- ✅ Enlaces a políticas legales en footer y formularios
- ✅ Fecha de última actualización visible en políticas
- ✅ Sistema de baja del boletín en 1 click
- ✅ Mecanismo para solicitar borrado de datos (vía email)
- ✅ HTTPS obligatorio en todo el sitio
- ✅ Sin trackers de terceros sin información clara

## Procedimientos administrativos

### Solicitud de borrado de datos

1. Confirmar identidad (email coincidente).
2. Borrar de Buttondown.
3. Borrar de la base de datos D1 (si aplica, fase 3).
4. Borrar de la bandeja de email de Antonio.
5. Confirmar al usuario en menos de 30 días.

### Brecha de seguridad

Si ocurre brecha:
1. Contener.
2. Notificar a la AEPD en 72 horas si afecta a datos personales.
3. Notificar a usuarios afectados si hay alto riesgo.

Mantener **registro de incidentes** aunque sea documento simple.

## Pendiente

- NIF y domicilio fiscal de Antonio `{{PENDING_AUTHOR}}`
- ISBN del libro `{{PENDING_AUTHOR}}`
- Decidir si se contrata servicio de generación legal (iubenda) o abogado `{{PENDING_DECISION}}`
- **Validación final de TODOS los textos legales por un abogado antes de aceptar el primer pedido en fase 3**
