# 12 — Referencias de diseño y arquitectura

> Esta spec existe para evitar que cualquier sesión futura de Claude (o cualquier diseñador o desarrollador que se incorpore al proyecto) caiga en una confusión peligrosa: mezclar la **estética** y la **voz** de proyectos de autoayuda anglosajona con la voz literaria sobria que el libro exige.
>
> El proyecto `noestasroto.com` toma su **arquitectura y estrategia de marketing** de Mark Manson, y su **voz, estética y tono** de la tradición memoir literaria (Cheryl Strayed, Anne Lamott, Maria Popova, Craig Mod). No mezclar las dos cosas.

---

## 1. Principio rector

> **Arquitectura de Manson. Voz de memoir literario.**

Mark Manson construyó un negocio editorial digital sólido sobre tres pilares: blog con categorías cerradas, newsletter como motor central, y página de entrada ("Start Here") que orienta al lector nuevo. Esa **arquitectura** es replicable y la usamos.

Pero su **voz** (irreverente, contrarian, "el listo que te dice las verdades"), su **estética** (oscura, agresiva, marca personal monumental) y su **modelo de negocio** (cursos, membresía premium) son precisamente lo que el libro de Antonio critica de fondo. Replicarlo sería traicionar el espíritu del proyecto.

---

## 2. Lo que SÍ tomamos de Mark Manson

Estas son lecciones de marketing y arquitectura, transferibles a nuestra voz sin problema:

### 2.1. Categorías cerradas en el blog

Manson tiene 4-5 categorías que no cambian: *Relaciones*, *Felicidad*, *Hábitos*, *Valores*, *Cultura*. Cada artículo entra en una y solo una.

**En `noestasroto.com`** ya está aplicado en `specs/06-blog.md`: cuatro categorías cerradas — Cicatriz, Para padres, Adultos, Recursos. No añadir más, no cambiarlas. Cuando un tema no encaja, escribir distinto, no abrir categoría.

### 2.2. "Start Here" / "Empieza por aquí"

Manson tiene una página dedicada que dice al recién llegado: *"Si has llegado por primera vez, lee estos cinco artículos en este orden"*. Funciona porque convierte un blog grande en un camino guiado.

**Aplicación a nuestro proyecto:**

- En la home, el botón primario "Empieza por aquí" lleva a `/mi-historia` (ya está en specs).
- Cuando el blog tenga al menos 8-10 artículos publicados, **crear una página `/empezar`** con esta estructura:
  - Frase introductoria sobria.
  - Lista de 5 artículos seleccionados (1 de cada categoría + el más leído), en orden recomendado.
  - Cada uno con una línea explicando por qué empezar por ahí.
  - Al final: enlace a `/blog` y a `/ayuda`.

### 2.3. Newsletter como producto central

Manson no trata el boletín como un añadido. Es **el** producto. Todo lo demás existe para alimentarlo.

Ya está reflejado en `specs/08-newsletter.md`. La newsletter se trata con la misma seriedad que un libro: cadencia disciplinada (1/mes), contenido escrito a mano, sin compras de listas, doble opt-in real.

### 2.4. Página "About" como puerta emocional

Su página de "About" no es un currículum. Es un mini-memoir: cuenta el momento en que hundió fondo y por qué empezó a escribir.

Nuestra `/mi-historia` (ver `specs/04-pages.md`) está pensada igual. **Recordar al escribirla:** que sea narrativa, no biográfica. Que el lector cierre la pestaña sintiendo que conoce a alguien, no que ha leído un CV.

### 2.5. Cross-linking interno fuerte

Manson enlaza constantemente sus propios artículos dentro de cada artículo. Esto multiplica el tiempo en sitio, mejora SEO y guía al lector por su sistema.

**Aplicación:** cada artículo del blog enlaza al menos a otros dos artículos relacionados de forma natural en el cuerpo (no en una sección "lee también" pegada al final). Esto se hace **manualmente**, no con plugin automático que añade enlaces tontos.

### 2.6. Evergreen sobre coyuntura

Manson casi nunca escribe sobre la actualidad. Sus artículos siguen teniendo tráfico años después. *"Por qué te cuesta decir que no"* funciona igual de bien en 2026 que en 2030.

**Regla para nuestro blog:** evitar artículos de coyuntura. Nada de "lo que ha pasado este verano con el bullying en X colegio" salvo que sea la única forma de tratar un tema universal. La pregunta de filtro es: *¿este artículo seguirá teniendo sentido leerlo dentro de 5 años?* Si la respuesta es no, replantearlo.

### 2.7. SEO orgánico real, no trucos

Manson rankea por contenido genuinamente útil, profundo, y bien estructurado. No por trucos. Sus artículos suelen tener 2.000-3.000 palabras, bien organizados, con encabezados claros.

Coincide con `specs/01-content-strategy.md` y `specs/09-seo-and-analytics.md`. **Mantener.**

### 2.8. Sin pop-ups agresivos

A pesar de ser una web orientada a captura, Manson no usa pop-ups con cuenta atrás, exit-intent agresivos o overlays a los 5 segundos. Hay un formulario claro al final de cada artículo. Punto.

Aplicar igual. Está en specs/03-design-system.md como regla.

### 2.9. Foco absoluto en texto largo

Su home no tiene vídeo de fondo, no tiene carrusel, no tiene "as seen on" gigante. Tiene texto. La gente que llega a su web va a leer.

**Aplicar literalmente.** Nuestra home no necesita vídeo del autor, ni carrusel de testimonios, ni grid de "as seen on". Necesita la frase eje, dos botones, y el último que ha escrito.

### 2.10. Constancia de publicación

Manson lleva 15 años publicando. No depende de un viral. Depende de la acumulación.

**Para Antonio:** mejor publicar **un artículo bueno cada 4-6 semanas durante 5 años** que cinco artículos en un mes y desaparecer. Esto importa más que cualquier decisión técnica.

---

## 3. Lo que NO tomamos de Mark Manson

Lista explícita. Si una sesión futura propone algo de aquí, rechazar.

### 3.1. La estética visual

❌ Fondo casi negro / gris muy oscuro con texto blanco.
❌ Tipografía sans-serif densa, condensada.
❌ Ilustraciones tipo cómic con líneas gruesas y trazo agresivo.
❌ Iconos pesados, sombras duras.
❌ Headers gigantes en mayúsculas.

✅ Lo nuestro: fondo crema, tipografía Crimson Pro, espaciado generoso, sobriedad editorial. Ver `specs/03-design-system.md`.

### 3.2. La voz de marca

❌ Lenguaje provocador ("the subtle art of not giving a fuck", "stop being a victim").
❌ Frases titulares con palabrotas o lenguaje cínico.
❌ Tono de "te voy a decir lo que nadie se atreve a decirte".
❌ Sentencias absolutistas sobre cómo es la vida.

✅ Lo nuestro: voz desde la cicatriz, no desde el pedestal. Reconocer dudas. Reconocer límites. Acompañar, no sentenciar.

### 3.3. La monetización

❌ Cursos online ("Confidence Course", "Love Course").
❌ Membresía premium con contenido bloqueado.
❌ Ebooks descargables a cambio de email (lead magnets).
❌ Affiliate marketing oculto.
❌ Patrocinios en artículos.

✅ Lo nuestro en Fase 1: el libro en Amazon. En Fase 2: el libro firmado por el autor. Nada más. Si en algún momento se plantea algo distinto, debe pasar el filtro: *¿esto encaja con el libro o lo contradice?*

### 3.4. La marca personal monumental

❌ Página principal con el nombre del autor en gigante como headline.
❌ Foto del autor a tamaño completo en home.
❌ Logo personal, marca registrada, "Mark Manson Inc.".
❌ Tienda de merchandising con nombre del autor.

✅ Lo nuestro: el dominio es `noestasroto.com`, no `antonioramirez.com`. Antonio aparece en `/mi-historia`, no en home. La frase eje es del proyecto, no del autor. Es deliberado.

### 3.5. El catálogo de servicios

❌ Página "Speaking" / "Charlas".
❌ Página "Coaching" / "Mentorías 1:1".
❌ Formulario "Contrátame para tu evento".

✅ Si en el futuro alguien quiere invitar a Antonio a hablar a un colegio o asociación, le escribe a `/contacto`. No hace falta convertirlo en producto.

---

## 4. Referencias estéticas y tonales

Estas son las webs que sí inspiran la estética y la voz del proyecto. Cuando una sesión de Claude esté trabajando en diseño visual, microcopy, o tono de un nuevo artículo, debería revisar al menos una de ellas para calibrar.

### 4.1. Craig Mod — [craigmod.com](https://craigmod.com)

**Lo que copiamos:** sobriedad tipográfica, márgenes generosos, color y textura mínimas, prosa cuidada, newsletter como producto central, libros como objeto físico bien tratado.

**Por qué importa:** es probablemente la web más cercana al ideal estético de `noestasroto.com`. Cada vez que dudemos cómo presentar algo visualmente, mirar primero ahí.

### 4.2. Maria Popova — [themarginalian.org](https://themarginalian.org)

**Lo que copiamos:** longevidad editorial (15+ años), foco absoluto en escritura, sin trackers ni pop-ups, financiación a través de lectores fieles (no anunciantes), arquitectura de archivo navegable.

**Por qué importa:** demuestra que se puede construir un espacio editorial duradero y económicamente sostenible **sin** caer en infoproductos.

### 4.3. Cheryl Strayed — [cherylstrayed.com](https://cherylstrayed.com)

**Lo que copiamos:** equilibrio entre memoir personal y voz pública, presentación sobria de varios libros, pasos estudiados antes de añadir productos.

**Por qué importa:** es el caso más cercano al de Antonio en perfil — autora de memoir que toca temas duros (heroína, duelo, divorcio), con presencia digital sólida pero no comercial.

### 4.4. Anne Lamott — [annelamott.com](https://annelamott.com)

**Lo que copiamos:** simplicidad casi anti-moderna, autoridad construida desde la voz no desde el diseño, sensación de "esta web la lleva la propia escritora".

**Por qué importa:** recuerda que **el contenido bien escrito no necesita "diseño moderno" para tener autoridad**. A veces lo simple gana.

### 4.5. Glennon Doyle — [glennondoyle.com](https://glennondoyle.com)

**Lo que copiamos con cautela:** estructura de home muy reducida, foco en una frase central, peso enorme en newsletter.

**Lo que NO copiamos:** ha derivado hacia estética más comercial en los últimos años (podcast destacado, productos varios). Mirar versiones tempranas más que la actual.

---

## 5. Test de coherencia

Antes de añadir cualquier elemento visual, página, sección, o pieza de copy a `noestasroto.com`, una sesión de Claude debe pasar este test:

### Pregunta 1
> *"¿Esto encajaría visualmente en una web de Mark Manson, Tony Robbins, Tim Ferriss o Brené Brown 2024+?"*

Si la respuesta es **sí**, parar y pensar. Probablemente está mal.

### Pregunta 2
> *"¿Esto encajaría visualmente en una web como Craig Mod, themarginalian.org, o Cheryl Strayed?"*

Si la respuesta es **sí**, vamos por buen camino.

### Pregunta 3
> *"¿Si esto lo viera un lector que acaba de terminar el libro Atrévete, sentiría coherencia o sentiría que la web traiciona el libro?"*

Si hay riesgo de la segunda respuesta, replantear.

### Pregunta 4
> *"¿Estoy proponiendo esto porque sirve al lector que sufre, o porque es la convención del nicho self-help?"*

Si es lo segundo, descartar.

---

## 6. Páginas concretas que sí merece la pena estudiar de Manson

Lecciones específicas, página por página, que se pueden replicar **con nuestra voz**:

### 6.1. Su página de "Best Articles"

Una página simple que lista sus 10-15 mejores artículos agrupados por tema, con una línea introductoria de cada uno. Sin diseño llamativo, solo lista.

**Aplicación:** crear `/empezar` cuando tengamos 8-10 artículos publicados. Estructura: introducción de 2 líneas + lista comentada de los artículos en orden recomendado.

### 6.2. Su página "About"

Cuenta su historia personal. Empieza con un momento concreto, no con "soy autor de cuatro libros bestseller". Datos vienen al final.

**Aplicación:** ya recogido en `specs/04-pages.md` para `/mi-historia`.

### 6.3. Su archivo de blog

Permite filtrar por categoría, ordenar por fecha o por popularidad. Sin diseño llamativo, totalmente funcional.

**Aplicación:** ya recogido en `specs/06-blog.md`. Mantener simple.

### 6.4. Su página "Books"

Una entrada por libro, con portada grande, sinopsis sobria, enlaces a tiendas. Sin testimonios desbordados, sin "as seen on Forbes".

**Aplicación:** nuestra `/libro` está pensada igual (ver `specs/04-pages.md`).

### 6.5. Su pie de email

Cada email del boletín termina con la misma firma personal y un enlace para responder directamente. Es un gesto de cercanía que cuesta cero y construye confianza.

**Aplicación:** nuestra plantilla de boletín en `specs/08-newsletter.md` ya lo recoge: cierre firmado y "te leo si me respondes".

---

## 7. Anti-patrones específicos a evitar

Vienen del mundo de los infoproductos en español que mezclan autoayuda, coaching, marca personal y marketing digital. Cuando se planteen, rechazar:

- Pop-up al entrar con descuento por suscribirse al boletín.
- Banner sticky en la parte superior con "Descarga gratis mi guía".
- Testimonios rotativos en la home con foto, nombre y "transformó mi vida".
- "Como visto en El País / La Sexta / RTVE" — aunque sea cierto, no encaja con la estética del proyecto.
- Países con bandera para selector de idioma (en V1 solo español, sin selector).
- Botón flotante de WhatsApp.
- Chat con bot que pregunta "¿En qué puedo ayudarte?".
- "Las personas que leyeron esto también leyeron" estilo Amazon.
- Contador de suscriptores ("+5.000 personas ya están dentro").
- Insignias de "Award winning author 2026" hechas en Photoshop.
- Sección "Mi método" o "Mi enfoque" con pasos numerados (1, 2, 3, 4 → transformación).
- Cualquier frase que empiece por "Descubre cómo…", "El secreto que…", "Lo que nadie te dice sobre…".

---

## 8. Coherencia con el resto de specs

Esta spec es **subordinada** a:

- `CLAUDE.md` — principios rectores del proyecto.
- `specs/01-content-strategy.md` — voz y tono editorial.
- `specs/03-design-system.md` — paleta, tipografía, componentes.

Si en algún momento esta spec entra en contradicción con las anteriores, **prevalecen las anteriores**. Esta es solo una guía de referencias.

---

## 9. Cuándo revisar esta spec

- Cada vez que aparezca un nuevo "referente del momento" en el sector autoayuda anglosajón o español. Decidir si añadirlo (raro) o anotarlo como anti-patrón (más probable).
- Cada 12 meses, para verificar que las webs de referencia (Craig Mod, themarginalian.org, etc.) siguen activas y manteniendo su línea. Las webs derivan con los años; lo que hoy inspira mañana puede haber caído en infoproducto.
- Si el proyecto entra en una fase nueva (Fase 2 o 3) que requiera elementos visuales no cubiertos hasta ahora.

---

*Última actualización: mayo 2026.*
*Esta spec está expresamente abierta a debate: si una sesión futura tiene argumentos para incorporar más cosas de Manson o quitar referencias actuales, dejarlo razonado en commit.*
