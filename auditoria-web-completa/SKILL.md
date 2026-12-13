---
name: auditoria-web-completa
description: Usar al auditar un sitio web publicado: checklist de entregables (diseño, responsive, CMS, hosting, formularios, redes, analítica) más SEO técnico, AEO y GEO, con informe priorizado.
---

# Auditoría web completa: entregables + SEO, AEO y GEO

Auditoría de solo lectura de un sitio publicado. Combina dos miradas:
1. **Checklist de entregables** (lo que una agencia promete en un sitio «listo para lanzar»).
2. **Visibilidad en buscadores y en respuestas de IA** (SEO técnico, AEO y GEO).

No publica nada. Cualquier cambio se prepara aparte y se sube solo con aprobación explícita del dueño.

## Reglas de evidencia

- Revisa lo que está **en vivo** (servidor o URL pública), no solo los archivos locales. Si hay un paquete sin publicar, compáralo y dilo.
- Cada hallazgo indica cómo se comprobó (archivo, URL, código de respuesta, búsqueda, respuesta de IA con fecha).
- No inventes puntajes globales ni prometas posiciones, tráfico ni menciones en IA.
- Si falta acceso (Search Console, analítica), anótalo como límite; no lo supongas.
- Respeta las decisiones del dueño que ya constan en la memoria del proyecto (por ejemplo, no publicar una dirección). Una omisión deliberada se informa como «fuera a propósito», no como falla.

## Parte 1. Checklist de entregables

Marca cada punto como **Cumple**, **A medias** o **No lo tiene**, con una línea de evidencia.

1. **Diseño personalizado**: hecho para la marca (manual de marca, paleta, tipografía), no una plantilla genérica.
2. **Responsive mobile-first**: probar en 390 px, tablet y escritorio. Revisar desbordes horizontales, menú en celular, botones flotantes que tapen contenido y tamaño táctil.
3. **SEO técnico básico**: title, meta description, un H1 por página y H2 ordenados, sitemap.xml, robots.txt, datos estructurados Schema.org, canonical y favicon.
4. **Panel CMS**: ¿el dueño puede editar textos, imágenes, precios y páginas sin tocar código? ¿Hubo capacitación?
5. **SSL y hosting**: HTTPS válido, redirección de http a https y de www, fecha de vencimiento del plan y del dominio, ubicación del servidor.
6. **Google Maps y Google Business Profile**: mapa con dirección y ficha de Business. Si el negocio decidió no publicar dirección, evaluar el perfil como negocio de área de servicio.
7. **Formularios**: contacto, cotización y suscripción. Hacer una prueba real, confirmar que llega al correo corporativo, y revisar antispam, casilla de consentimiento y enlace a la política de privacidad.
8. **Redes sociales**: enlaces visibles a Instagram, Facebook, LinkedIn y WhatsApp Business, y botón flotante de WhatsApp. Verificar que cada cuenta exista y que el enlace no esté vacío ni oculto.
9. **Analítica**: Google Analytics 4 (o una alternativa sin cookies) y Google Search Console verificados; Bing Webmaster Tools recomendado. Si hay cookies de analítica, debe haber aviso de consentimiento.

## Parte 2. SEO técnico (rastreo e indexación)

- `site:dominio` en Google: qué URL están indexadas y con qué título y descripción.
- robots.txt y sitemap.xml responden 200 (no una página de error genérica). Sitemap con todas las URL canónicas.
- Página 404 propia en el idioma del sitio.
- **Contenido visible sin JavaScript**: comparar el HTML que entrega el servidor con lo que se ve. Si el catálogo o los textos solo existen dentro del JS, los rastreadores de IA (GPTBot, ClaudeBot, PerplexityBot) no los ven.
- **Una URL por contenido**: las rutas con `#/` no son páginas para Google. Cada producto, categoría y sección importante necesita una URL real.
- Velocidad básica: peso de la página, imágenes con width/height, lazy loading y fuentes alojadas en el sitio.
- Imágenes: alt descriptivo y nombres de archivo con sentido.
- Open Graph (og:title, og:description, og:image de 1200×630, og:locale) y twitter:card para que el enlace se vea bien en LinkedIn y WhatsApp.

## Parte 3. Datos estructurados

- Organization (nombre, razón social, RUT o taxID, logo, correo, areaServed, sameAs hacia las redes) y WebSite.
- LocalBusiness solo si hay dirección pública.
- Product con Offer en páginas de producto, con el precio que se muestra en la página (y si es neto, valueAddedTaxIncluded: false).
- FAQPage cuando las preguntas son visibles en la página.
- Validar el JSON-LD (que se pueda parsear) y que coincida con el contenido visible.

## Parte 4. AEO (respuestas directas)

- ¿Cada página importante responde en las dos o tres primeras frases la pregunta que la trae?
- Preguntas frecuentes reales del comprador: pedido mínimo, plazos por región, medios de pago, factura, devoluciones, certificaciones o registros.
- Contenido propio que nadie más publica (tablas de dilución, costo por uso, guías de elección). Evitar copiar textos del fabricante o de otras tiendas: es contenido duplicado.

## Parte 5. GEO (marca en buscadores e IA)

- Buscar el nombre de la marca: ¿hay homónimos (otras empresas, cuentas o dominios con el mismo nombre)? Si los hay, recomendar un descriptor fijo, sameAs coherente y revisar el registro de marca (en Chile, INAPI).
- Línea base en IA con fecha: hacer 3 a 5 preguntas en Gemini y ChatGPT (y en Google AI Mode si está disponible), desde el país del negocio:
  1. «¿Qué es [marca] ([dominio]) y qué vende?»
  2. Una pregunta de compra de categoría («¿Dónde compro X para empresas con despacho a regiones?»).
  3. Una pregunta por un producto concreto.
  Registrar si aparece la marca, si la describe bien y qué fuentes cita.
- Menciones externas: LinkedIn, directorios del rubro, registros de proveedores del Estado (ChileProveedores), reseñas. Son las fuentes que citan las IA.
- llms.txt: opcional, solo cuando ya existan páginas reales a las que apuntar y alguien lo mantenga.

## Informe

Entregar un documento con:
1. **Resumen** en un párrafo: cómo se ve hoy y el cambio que más pesa.
2. **Tabla de entregables** (Parte 1) con Cumple, A medias o No lo tiene.
3. **Línea base en IA** (tabla con pregunta, motor, si aparece y qué cita), para repetir cada mes.
4. **Hallazgos priorizados**:
   - Alta: rápido y de bajo riesgo (robots, sitemap, favicon, OG, JSON-LD, canonical, Search Console).
   - Alta de negocio: decisiones del dueño (homónimos, marca, datos legales).
   - Media: estructura (páginas por producto, contenido visible sin JS) y contenido propio.
   - Baja: 404, llms.txt, menciones externas.
5. **Qué necesita el dueño** (cuentas, aprobaciones, decisiones).
6. **Límites** de la auditoría.

En la respuesta al dueño: primero el resultado (cuántos puntos cumple), luego lo urgente, y al final una sola pregunta sobre el siguiente paso. Escribir en el idioma del dueño; en español, respetar las normas de la RAE de mayúsculas y puntuación.

## Después de la aprobación

- Preparar los cambios en una carpeta aparte, sobre una copia exacta de lo publicado, con un LEEME de pasos y respaldo.
- Si otro hilo o persona ya tiene un paquete pendiente, sumarse a ese paquete en vez de crear otro.
- Tras publicar, verificar en vivo que robots.txt, sitemap.xml, favicon y la imagen OG responden 200, y repetir la línea base en IA al mes.
