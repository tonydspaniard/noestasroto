# 01 — Content Strategy

> Cómo se escribe en `noestasroto.com`. Aplica a TODO el contenido visible: páginas, artículos, microcopy, formularios, mensajes de error, descripciones de producto, emails.

---

## Voz y tono

### El narrador

Toda la web está narrada en una de estas tres voces:

1. **Antonio en primera persona** — solo en páginas firmadas: `/mi-historia`, `/libro`, artículos del blog firmados, mensajes del boletín. Tono íntimo, autobiográfico.

2. **La voz del proyecto (impersonal sobria)** — para páginas de utilidad: `/ayuda`, `/recursos`, `/contacto`, copy de UI, footer, emails transaccionales. Tono neutro, claro, respetuoso.

3. **Voz editorial** — para introducciones de sección, presentaciones de artículos, microcopy con personalidad. Tono cuidado pero accesible, como un buen suplemento literario de prensa.

**Nunca mezclar las tres en la misma página.**

### Tono general

- **Sobrio, no sombrío.** El tema es duro, pero la web no debe transmitir desesperanza.
- **Honesto, no crudo.** Se puede hablar de temas difíciles sin recrearse en detalles dolorosos.
- **Cálido, no efusivo.** Cercanía sin palmaditas en la espalda.
- **Literario, no pretencioso.** Cuidar la prosa sin alardear.
- **Útil, no terapéutico.** Damos información y compañía, no tratamiento.

### Lo que evitamos siempre

- Lenguaje motivacional vacío: "¡Tú puedes!", "¡Cree en ti!", "Eres fuerte".
- Lenguaje de coach: "transformación", "el viaje del héroe", "tu mejor versión".
- Lenguaje médico-profesional sin serlo: "trauma complejo", "TEPT", "disociación" (a no ser en cita textual de un profesional).
- Promesas: "te ayudaremos a", "vas a conseguir", "cuando termines te sentirás".
- Mayúsculas para enfatizar. Negritas en exceso. Signos de exclamación múltiples.
- Anglicismos innecesarios. "Mindset", "engagement", "journey": fuera.

### Lo que sí hacemos

- Verbos concretos. "Mirar", "callar", "recordar" — no "experimentar", "navegar", "transitar".
- Frases cortas cuando duelen. Frases largas cuando ayudan a entender.
- Silencios. No todo necesita explicación.
- Datos cuando aporten. No estadísticas para impresionar.
- Reconocer lo que no sabemos. "No sé si esto te servirá. A mí me sirvió."

---

## Categorías editoriales del blog

El blog se organiza en cuatro categorías. Cada artículo pertenece a una y solo una.

### 1. Cicatriz

Artículos donde Antonio cuenta partes de su propio camino. Personal, autobiográfico. No revela contenido del libro que no esté ya publicado, pero sí amplía contexto, anécdotas relacionadas, reflexiones posteriores.

Ejemplos de títulos válidos:
- "El día que dejé de pedir perdón por todo"
- "Lo que tardé veinte años en decirle a mi madre"
- "Por qué dejé de salir los viernes"

### 2. Para padres

Artículos prácticos para familias que sospechan o saben que su hijo o hija sufre bullying. Información útil, derivación a profesionales, qué hacer y qué no. **Aquí especialmente: cero consejos clínicos. Siempre derivar.**

Ejemplos:
- "Señales de que tu hijo puede estar sufriendo bullying en clase"
- "Qué decir y qué no decir cuando tu hija te lo cuenta"
- "Cómo hablar con el colegio sin empeorar la situación"

### 3. Adultos

Artículos para personas adultas con secuelas o patrones aprendidos en la infancia. Es el grueso del blog y el principal motor de tráfico.

Ejemplos:
- "Por qué te cuesta tanto decir que no"
- "El precio invisible de ser el divertido del grupo"
- "Cuando ayudar a los demás es una forma de huir de uno mismo"

### 4. Recursos

Artículos-recopilación con valor de referencia. Se actualizan en el tiempo. Sirven de páginas SEO sólidas.

Ejemplos:
- "Teléfonos y servicios de ayuda contra el bullying en España"
- "Libros sobre bullying y trauma infantil que recomiendo"
- "Asociaciones contra el acoso escolar por comunidad autónoma"

---

## Estructura de un artículo de blog

### Frontmatter MDX (obligatorio)

```mdx
---
title: "Por qué te cuesta tanto decir que no"
slug: "por-que-cuesta-decir-no"
category: "adultos"          # cicatriz | para-padres | adultos | recursos
publishedAt: "2026-06-15"
updatedAt: "2026-06-15"
author: "Antonio Ramírez Cobos"
description: "Una reflexión sobre por qué algunas personas crecemos sin permiso para negarnos."
ogImage: "/og/por-que-cuesta-decir-no.png"
draft: false
verified: true                # AUTHOR_VERIFIED — texto aprobado por el autor
sensitive: false              # true si trata suicidio, autolesión, abuso explícito
helplineNeeded: false         # true para mostrar HelplineBanner al inicio
---
```

### Cuerpo

- **Entrada (hook):** primer párrafo, máximo 3 frases. Sin metáforas pomposas. Que la persona se reconozca o se pregunte.
- **Cuerpo:** 800-1.500 palabras. Subapartados con `##` solo si la longitud lo justifica.
- **Cierre:** sin "conclusión" formal. Un párrafo final que cierre con honestidad. No moraleja.
- **Sin CTA agresivo.** Al final del artículo aparece automáticamente un componente `BookCard` con la portada del libro y un texto sobrio. NO meter "compra el libro aquí" en mitad del artículo.

### Longitud

- Mínimo: 600 palabras (por debajo no aporta valor SEO ni editorial).
- Máximo recomendado: 2.500 palabras. Si supera esto, dividirlo en serie.

---

## Qué publicar y qué no

### Publicar

- Reflexiones honestas con base experiencial.
- Información práctica verificable y actualizada.
- Recopilaciones de recursos con enlaces que funcionen.
- Testimonios de lectores (con permiso explícito y moderación).

### No publicar

- Texto generado masivamente con IA sin revisión humana profunda.
- Contenido refrito de otras webs.
- "Trends" del momento.
- Listas tipo "10 maneras de…".
- Testimonios sin verificar.
- Ningún contenido que pueda leerse como diagnóstico, tratamiento o terapia.

---

## Reglas para temas sensibles

Cuando un artículo trate temas sensibles (bullying severo, ideación suicida, autolesión, abuso, trastornos alimentarios, adicciones graves):

1. Marcar `sensitive: true` y `helplineNeeded: true` en el frontmatter.
2. Insertar el componente `<HelplineBanner />` al inicio del artículo (se hace automático con el frontmatter, ver `specs/06-blog.md`).
3. Evitar describir métodos concretos. Foco en lo emocional, no en lo procedimental.
4. No glamorizar el sufrimiento ni el comportamiento autodestructivo.
5. Cierre que apunte siempre hacia ayuda profesional, no hacia "lo superé yo solo".

---

## Reglas sobre el libro

- El libro NO se reproduce. No se citan extractos largos.
- La única frase del libro que se puede usar libremente como cita es: **"No estás roto. Estás escondido."**
- Cualquier otra cita textual debe ser pedida al autor y verificada.
- Se puede hablar de los temas del libro sin reproducir su contenido. Por ejemplo: se puede escribir un artículo sobre "el complejo del salvador" sin citar literalmente el capítulo del libro.

---

## Reglas sobre privacidad de terceros

- Antonio puede hablar de su familia (mujer, hijos, padres, hermanos, sobrinos) **solo en términos generales** y **sin nombrarlos por su nombre**, salvo que ellos hayan dado permiso explícito.
- En el libro hay una persona nombrada: Curro. Como aparece en el libro publicado, también se puede mencionar en la web. Cualquier otra persona del entorno del autor: NO nombrar sin permiso.
- Profesores antiguos, compañeros de clase, jefes, etc.: nunca nombrar.

---

## Glosario interno (para mantener consistencia)

| Concepto | Cómo lo llamamos | Cómo NO lo llamamos |
|---|---|---|
| El libro | "el libro", "Atrévete" | "la obra", "el manuscrito" |
| La gente que sufre bullying | "personas que sufren acoso", "quien sufre bullying" | "víctimas" (a evitar — hablar de personas, no de etiquetas) |
| Las personas que ejercen el acoso | "quien ejerce el acoso", "agresores" | "matones", "abusones" (en contenido propio del autor sí, en contenido institucional no) |
| Bullying en español | "acoso escolar", "bullying" — ambos válidos | — |
| Cuando alguien deja la máscara | "destaparse", "mostrarse" | "sanar", "curarse" |
| Lectores | "lectores", "quien lee" | "usuarios", "comunidad", "tribu" |
| El autor | "Antonio", "el autor" | "el escritor", "Toni" (excepto cuando el propio Antonio se cita en primera persona) |
