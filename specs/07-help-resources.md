# Spec 07 — Recursos de ayuda

**Esta es la sección más importante de la web.** Cualquier decisión que entre en conflicto con esta spec se resuelve a favor de esta spec.

## Principios

1. **Recursos reales y verificados.** No se inventa nada. Si no se ha verificado, no entra.
2. **Cada recurso lleva fecha de última verificación.** Si lleva >6 meses sin verificar, se revisa.
3. **Recursos prioritarios (líneas de crisis) a 1 click desde cualquier página.**
4. **Antonio NO es un recurso de ayuda.** La web acompaña, no sustituye a un profesional ni a una línea de crisis.
5. **No se hacen valoraciones cualitativas** ("este es el mejor"). Información objetiva.

## Estructura

Dos páginas separadas, deliberadamente:

- **`/ayuda`** — página crítica con teléfonos urgentes. **URL corta** para que sea memorizable y compartible. **No incluye newsletter, BookCard ni recursos generales.** Solo crisis.
- **`/recursos`** — hub amplio con asociaciones, lecturas, enlaces y subpáginas por situación.

### Página `/ayuda`

```
[Hero corto]
   "Si lo estás pasando mal, esto puede ayudarte."

[Bloque destacado — visualmente distinto, con borde]
   "Si estás en crisis ahora mismo"

   024 — Atención a la conducta suicida
        24 horas, gratuito, confidencial.
        [Llamar al 024]

   116 111 — Si eres menor o tu hijo lo es
        Fundación ANAR. 24 horas, gratuito, anónimo.
        [Llamar al 116 111]

   112 — Emergencias generales

   717 003 717 — Teléfono de la Esperanza

[Aviso pequeño]
   "Esta página es un punto de partida. No sustituye atención profesional."

[Enlace al final]
   "Más recursos (asociaciones, lecturas, enlaces)" → /recursos
```

**Reglas estrictas de `/ayuda`:**
- Sin formulario de newsletter.
- Sin BookCard.
- Sin enlaces externos al libro o a Amazon.
- Sin imágenes decorativas.
- Tipografía legible y números a tamaño grande (`display`).

### Página `/recursos`

```
[Hero corto]
   "Asociaciones, lecturas y recursos verificados."

[Bloque crítico — pequeño, derivando a /ayuda]
   "¿Estás en crisis? Llama al 024 (24h, gratuito) o entra en /ayuda."

[Sección "¿Qué te pasa?" — tarjetas grandes clicables]
   - Estoy sufriendo bullying ahora     → /recursos/bullying-activo
   - Mi hijo/a sufre bullying           → /recursos/familias
   - Soy profesor/orientador            → /recursos/profesionales
   - Cargo con secuelas de hace años    → /recursos/adultos

[Sección "Asociaciones y recursos"]
   Lista verificada — ver detalle abajo.

[Bloque al final]
   "Si quieres compartir un recurso para incluir en esta página,
    o reportar uno que ya no funciona, [escríbenos]."
```

### Subpáginas de `/recursos` — estructura

```
[Migajas de pan]
   Inicio > Recursos > [Subsección]

[Título]
[Subtítulo o introducción breve, 2-3 líneas]

[Sección de contacto inmediato]
   Teléfonos relevantes, destacados.

[Sección de información]
   Texto cuidadosamente redactado. No diagnostica. No juzga.
   Da información práctica.

[Sección de recursos]
   Lista de organizaciones específicas.

[Bloque de cierre]
   "Si lo que hay aquí no resuelve lo que necesitas, [contáctanos]."
```

## Contenido por subpágina

### `/recursos/bullying-activo`

Para quien sufre bullying ahora. Tono cercano, accesible para adolescentes.

**Información clave:**
- Reconocer que lo que vive es real y tiene nombre.
- No es culpa suya.
- Pedir ayuda no es debilidad.
- Quién puede ayudar (orden): adulto de confianza > orientador > línea ANAR.
- Qué hacer si los adultos no creen.
- Cómo registrar lo que pasa (capturas, fechas, testigos).
- Cuándo denunciar formalmente.

**Recursos específicos:**
- Fundación ANAR — **116 111**
- Save the Children España — programa contra el bullying
- Asociación Española para la Prevención del Acoso Escolar (AEPAE) — `aepae.es`
- Líneas autonómicas (verificar por comunidad)

### `/recursos/familias`

Para padres con hijos que sufren bullying.

**Información clave:**
- Señales de que tu hijo puede estar sufriendo bullying.
- Qué hacer (y qué no) cuando te lo cuenta.
- Cómo abordarlo con el centro educativo.
- Tus derechos como familia (legislación española).
- Cuándo y cómo escalar (Inspección Educativa, denuncia formal).
- Apoyo psicológico para tu hijo.
- Tú también puedes necesitar apoyo.

**Recursos específicos:**
- ANAR Familias — **600 50 51 52** (verificar)
- FAPA — Confederación Estatal de Asociaciones de Padres y Madres
- Defensor del Menor (por comunidad autónoma)
- Asociaciones de víctimas y familias

### `/recursos/profesionales`

Para profesores, orientadores, trabajadores sociales.

**Información clave:**
- Protocolos oficiales de actuación contra el acoso (por comunidad).
- Diferencia entre conflicto entre iguales y bullying.
- Programas validados (KiVa, TEI, Olweus).
- Recursos formativos.
- Cuándo derivar a salud mental.

**Recursos específicos:**
- Ministerio de Educación — protocolo nacional
- Consejerías autonómicas — protocolos específicos
- Programa KiVa España
- Programa TEI (Tutoría Entre Iguales)
- Save the Children — guías para centros educativos

### `/recursos/adultos`

Para adultos que arrastran secuelas del bullying.

**Información clave:**
- El bullying tiene consecuencias en la vida adulta. Reconocerlo es válido.
- Manifestaciones comunes (sin diagnosticar): ansiedad social, dificultad para confiar, baja autoestima crónica, búsqueda de aprobación, hipervigilancia.
- Cuándo es momento de buscar terapia.
- Cómo encontrar terapeuta (criterios objetivos).
- Apoyo entre iguales — grupos verificados si existen.

**Recursos específicos:**
- Colegio Oficial de Psicología (de tu comunidad) — directorio de profesionales colegiados
- Teléfono de la Esperanza — **717 003 717**
- Recursos online verificados (apps tipo iFightDepression, manuales clínicos abiertos)

## Política de inclusión de recursos

Para que un recurso aparezca, debe cumplir TODOS los criterios:

1. **Existe oficialmente** y está activo (verificable).
2. **Es gratuito o de bajo coste** (excepción: profesionales colegiados).
3. **Tiene trayectoria** (>1 año, salvo respaldo institucional sólido).
4. **No es promocional** (sin libros, cursos, infoproductos privados, salvo el propio libro de Antonio en otra sección).
5. **Se verifica antes de publicar** (se llama, se prueba, se contrasta).

**Excluidos por defecto:**
- Cuentas de Instagram/TikTok personales (aunque sean de psicólogos)
- Apps que requieren pago
- Coaches no titulados
- Iniciativas locales muy pequeñas sin verificación

## Detección de mensajes de crisis en `/contacto`

El Worker que procesa el formulario de contacto:

1. Busca palabras clave de crisis en el mensaje.
2. Si detecta:
   a. **Respuesta automática INMEDIATA** al email del remitente con recursos urgentes, antes de que Antonio responda manualmente.
   b. **Email a Antonio con prioridad alta** (asunto: `[URGENTE — posible crisis] {original}`).
3. Si NO detecta: flujo normal.

### Lista de palabras clave (búsqueda case-insensitive, normalización de tildes)

```
suicid* (suicidarme, suicidio, etc.)
no quiero seguir
no puedo más
quitarme la vida
acabar con todo
hacerme daño
autolesion*
no merece la pena seguir
estoy roto y no puedo
sin esperanza
matarme
desaparecer (en contextos de "quiero desaparecer")
```

### Plantilla de respuesta automática

(Validar con Antonio antes de activar)

```
Asunto: He recibido tu mensaje — recursos que pueden ayudarte ahora

Hola,

Acabo de recibir tu mensaje y te voy a responder personalmente, pero
no quiero que esperes. Si lo estás pasando muy mal en este momento,
hay personas formadas para ayudarte ahora mismo. Esto no es nada
automático: yo leo todos los mensajes y puede que tarde unas horas
en responderte.

Por si lo necesitas, anota estos números:

024 — Línea de atención a la conducta suicida.
24 horas, gratuito, anónimo. Es lo más rápido y lo más útil que
puedes tener ahora.

116 111 — Si eres menor de edad o si la persona que te preocupa
es menor. Fundación ANAR. 24 horas, gratuito.

112 — Emergencias, si estás en peligro físico inmediato.

717 003 717 — Teléfono de la Esperanza.

No estás solo. Llama. Las personas al otro lado están entrenadas
para acompañar exactamente lo que estás sintiendo.

Yo te respondo personalmente en cuanto pueda.

— Antonio
   noestasroto.com
```

Texto plano, sin imágenes, sin formato HTML elaborado. Mensaje humano, no autoresponder corporativo.

## Verificación periódica

**Cada 6 meses** revisar todos los recursos:
- Llamar a cada teléfono y verificar que funciona.
- Comprobar URLs (no rotas, no redirigen a algo no relacionado).
- Actualizar campos de "última verificación".

Si un recurso desaparece: se elimina. **No se deja "por si acaso".**

Responsabilidad del propietario. Crear recordatorio de calendario.

## Tono de esta sección

A diferencia del resto de la web (literario, reflexivo), esta sección es **práctica y directa**:

- Frases cortas.
- Verbos de acción claros: "llama", "escribe", "acude".
- Información primero, contexto después.
- **Sin literatura**. Sin metáforas. Sin "sé que es difícil pero...".

## Estructura de datos de recursos

Recursos almacenados en **JSON, no MDX** (decisión cerrada en revisión inicial). Ubicación: `src/content/resources.json` (array de objetos). Las claves del objeto van en **inglés** (regla de `CLAUDE.md` §14); los valores de texto en **español** (visibles al usuario).

```json
{
  "slug": "anar-menores",
  "name": "Fundación ANAR — Línea de menores",
  "phone": "116 111",
  "phoneLabel": "Llamada gratuita",
  "url": "https://www.anar.org",
  "schedule": "24 horas, todos los días del año",
  "languages": ["es"],
  "audience": ["menores", "familias"],
  "categories": ["bullying-activo", "familias"],
  "description": "Línea telefónica gratuita, anónima y confidencial para niños, adolescentes y adultos relacionados con menores en situación de riesgo.",
  "verifiedAt": "2026-05-07",
  "official": true,
  "tags": ["telefono", "24h", "gratuito", "anonimo"]
}
```

## Pendiente

- Lista exhaustiva por comunidad autónoma `{{PENDING_AUTHOR}}` o investigación dedicada.
- Verificación inicial de TODOS los teléfonos antes de lanzar `{{PENDING_VERIFICATION}}`.
- Hispanohablantes fuera de España: **NO en V1** (decidido en revisión inicial — solo España). Reabrir cuando exista demanda real.
