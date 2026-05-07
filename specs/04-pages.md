# Spec 04 — Páginas detalladas

Combinar siempre con `specs/02-information-architecture.md` y `specs/03-design-system.md`.

---

## /  (Inicio)

### Propósito
Comunicar la propuesta del proyecto en menos de 10 segundos y derivar a la página correcta.

### Bloques

**1. Hero**
- Título: **No estás roto. / Estás escondido.** (dos líneas)
- Subtítulo: *Si alguna vez sentiste que no encajabas, este libro está escrito para ti.*
- Dos enlaces (no botones primarios):
  - "Conoce mi historia →" → `/mi-historia`
  - "Pide ayuda →" → `/recursos-de-ayuda`

**2. Sobre el proyecto** (3-4 frases)

Texto base propuesto:

> noestasroto.com es un proyecto sobre el bullying, las máscaras que aprendemos a llevar y el largo camino para volver a casa.
>
> Lo construye Antonio Ramírez Cobos a partir de su propia historia, contada en el libro *Atrévete*.
>
> Aquí no hay fórmulas ni promesas. Hay testimonio, recursos, y un sitio donde — si te suena lo que cuento — quizá te sientas un poco menos solo.

**3. El libro**
- Portada del libro (300px alineada izquierda en desktop)
- Texto a la derecha:
  > *Atrévete: La vida sin máscaras*
  >
  > Una memoria honesta sobre el bullying, el complejo del salvador, y el perdón propio. Sin recetas, sin pedestal, escrito desde la cicatriz.
- Botón secundario: "Conoce el libro" → `/libro`

**4. Recursos de ayuda**
- Título: "Si lo estás pasando mal ahora mismo"
- 3 teléfonos destacados:
  - **024** — Atención a la conducta suicida (24h, gratuito)
  - **116 111** — ANAR, para menores y familias (24h, gratuito)
  - **112** — Emergencias
- Botón: "Ver todos los recursos" → `/recursos-de-ayuda`

**5. Newsletter**
- Título: "Recibe un correo al mes"
- Subtítulo: *Una idea, una herramienta, una invitación. Nada más.*
- Form con un solo campo (email) y botón
- Microcopy: *Sin spam. Te puedes dar de baja con un click.*

### Reglas
- Home **deliberadamente corta**. 2-3 viewports en móvil.
- Sin secciones añadidas hasta que la fase siguiente lo justifique.

---

## /mi-historia

### Propósito
Conectar emocionalmente. Es el "puente" entre el visitante y la decisión de seguir.

### Estructura
Página de prosa larga, escrita por Antonio en primera persona. 1.000-1.500 palabras.

```
[Título: Mi historia]
[Foto de Antonio en blanco y negro]

[Cuerpo en prosa, 4-6 secciones con subtítulos h2]

[Bloque de cierre — dos puentes claros]
   "Si lo que cuento te suena, el libro entra en detalle." → /libro
   "Si lo estás pasando mal ahora, no estás solo." → /recursos-de-ayuda
```

Estructura sugerida (Antonio puede ajustar):
1. De dónde vengo (300-400 palabras)
2. La máscara (300-400 palabras)
3. Los años perdidos (300-400 palabras) — solo si Antonio lo autoriza
4. El despertar (200-300 palabras)
5. Por qué esta web (100-200 palabras)

**Contenido:** `{{PENDING_AUTHOR}}` — lo redacta Antonio.

---

## /libro

### Propósito
Presentar el libro y facilitar la compra (Amazon en fase 1, firmado en fase 3).

### Estructura

```
[Hero del libro]
   Portada grande centrada (400px alto aprox)
   Título: Atrévete
   Subtítulo: La vida sin máscaras
   Autor: Antonio Ramírez Cobos


[Sinopsis — 4-6 frases]
   Reusar la sinopsis ya validada en Amazon KDP.


[Para ti si...]
   - Llevas años diciendo sí cuando quieres decir no
   - Buscas en los demás la aceptación que no te das a ti mismo
   - Cargas con una culpa que sientes que no puedes pagar
   - Sospechas que la persona que llevas años escondiendo merece, por fin, salir a la luz


[Índice de capítulos]
   1. La máscara
   2. El arte de decir sí
   3. El complejo del Mesías
   4. El precio de pertenecer
   5. La culpa
   6. Los despertares
   7. Las palabras de Marbella
   8. El perdón
   9. La decisión
   10. Atrévete

   Sin descripción de capítulos. Solo títulos.


[Bloque de compra]

   --- Fase 1 ---
   [Botón primario: Comprar en Amazon]
      Enlace: https://www.amazon.es/dp/{{ASIN_DEL_LIBRO}}

   --- Fase 3 ---
   [Botón primario: Comprar firmado por el autor]   → /libro/firmado
   [Botón secundario: Comprar en Amazon]            → enlace externo

   Texto bajo los botones (fase 3):
      "Si compras aquí, recibes el libro firmado a mano. Tarda más
      que Amazon (entre 5 y 10 días) y cuesta un poco más, pero llega
      con tu nombre escrito por mí."


[Aviso AI — pequeño bloque al final, gris, --text-sm]
   "Este libro fue formateado y corregido con la asistencia de
   herramientas de inteligencia artificial. La historia, las
   experiencias y las emociones son íntegramente del autor."
```

### Pendiente
- ASIN del libro `{{PENDING_AUTHOR}}`
- URL tienda: `/libro/firmado` o `/tienda` `{{PENDING_DECISION}}`

---

## /libro/firmado (alias /tienda) — fase 3

Detallado en `specs/05-shop.md`.

---

## /recursos-de-ayuda

Detallado en `specs/07-help-resources.md`.

---

## /blog y /blog/[slug]

Detallado en `specs/06-blog.md`.

---

## /sobre-antonio

Bio sobria del autor. Más formal que `/mi-historia`. Pensada para periodistas, profesores que quieran invitarlo, lectores que buscan info factual.

```
[Foto del autor en blanco y negro]

[Bio en tercera persona, 200-400 palabras]
   {{PENDING_AUTHOR}}

[Trayectoria profesional — si Antonio quiere incluirla]

[Sobre el libro]
   1-2 frases. Atrévete es su primer libro, publicado en 2026.

[Cómo contactar]
   → /contacto
```

---

## /contacto

### Propósito
Vía de contacto directa con Antonio. **No es un canal de crisis** — la spec 07 detalla cómo se gestionan mensajes con riesgo.

### Estructura

```
[Título: Habla con Antonio]

[Texto introductorio]
   "Si quieres contactar conmigo — para escribir tu historia, hacerme
   una pregunta sobre el libro, proponer una colaboración o pedirme
   participar en algo — escríbeme aquí.

   Yo leo y respondo personalmente.

   Si lo estás pasando mal o estás en crisis, esta web no es el lugar.
   Llama al 024 (atención a la conducta suicida, 24h) o al 116 111
   si eres menor o eres familia (ANAR)."

[Formulario]
   - Nombre (texto)
   - Email (email, validación)
   - Motivo (select):
       · Quiero compartir mi historia
       · Pregunta sobre el libro
       · Propuesta o colaboración
       · Periodista / medios
       · Otra
   - Mensaje (textarea, mínimo 20 caracteres)
   - Checkbox: "He leído la política de privacidad" (obligatorio)
   - Botón: "Enviar"

[Después del envío — cambio de estado en pantalla]
   "Mensaje enviado. Antonio responde personalmente cuando puede,
    normalmente en menos de una semana."
```

### Detección de crisis en mensajes
Spec 07. Resumen: si contiene palabras clave, respuesta automática inmediata con teléfonos, además de notificar a Antonio con prioridad alta.

### Tecnología
- Formulario estático en frontend.
- Envío a Cloudflare Worker que reenvía a email transaccional (Resend).
- Anti-spam: honeypot + Cloudflare Turnstile si hace falta.

---

## /aviso-legal, /politica-de-privacidad, /politica-de-cookies, /condiciones-de-venta

Detalladas en `specs/10-legal.md`. Páginas formales, redactadas por profesional o servicio legal. **Nunca redactar a la ligera.**

---

## /404

```
[Espacio]

   Esta página no existe.

   Quizás escribiste mal el enlace, o quizás la página
   ya no está. No es nada grave.

   [Volver al inicio →]

[Espacio]
```

Sin imágenes graciosas, sin "404" en grande, sin animaciones.

---

## /gracias-por-suscribirte

```
[Título: Gracias]

   Acabas de suscribirte al boletín de noestasroto.com.

   Te llegará un correo de confirmación. Si no lo ves, mira en spam.

   Una vez al mes recibirás una idea, una herramienta o una invitación.
   No más. Te puedes dar de baja con un click cuando quieras.

   [Volver al inicio →]
```

---

## /pedido-confirmado (fase 3)

Detallada en `specs/05-shop.md`.

---

## Páginas pendientes de spec

- `/testimonios` y `/testimonios/comparte` — fase 4. Spec se redacta entonces.
- Páginas de categoría del blog — sin spec separada (sigue el listado general).

---

## Nota final

Si una sesión va a crear una página nueva no documentada:

1. Comprobar en `specs/02` si está prevista en el mapa.
2. Si está prevista pero no detallada, redactar primero en esta spec y validar con Antonio antes de implementar.
3. Si NO está prevista, discutir con Antonio antes de añadirla.

**No se crean páginas "por si acaso".**
