# SEO de la web · Asociación Caminando

SEO básico *on-page* aplicado a todas las páginas. El nivel es el visto en clase: estructura semántica (`header`, `nav`, `main`, `section`, `article`, `aside`, `footer`, `address`), etiquetas del `<head>`, encabezados, imágenes y enlaces.

---

## 1. Reglas comunes a todas las páginas

| Elemento | Regla que se ha aplicado |
|---|---|
| `<html lang="es">` | Indica a Google el idioma de la página. |
| `<title>` | Único en cada página, **menos de 60 caracteres**, con la palabra clave al principio y la marca al final: `Tema principal \| Asociación Caminando`. |
| `<meta name="description">` | Única en cada página, **entre 120 y 155 caracteres**, con la palabra clave y una invitación a actuar. Es el texto que sale debajo del título en Google. |
| `<meta name="viewport">` | Obligatoria: Google penaliza las webs que no se adaptan al móvil. |
| `<meta name="robots">` | `index, follow` en las páginas públicas. `noindex, nofollow` en la guía de estilos, que es interna. |
| Un solo `<h1>` | Cada página tiene **un único h1** con la palabra clave. Debajo van los `h2` (secciones) y los `h3` (tarjetas), sin saltarse niveles. |
| Etiquetas semánticas | `header` con logo y `nav`; `main` con `section` y `article`; `aside` para contenido complementario; `footer` con `nav`, `address` y el mapa en `iframe`. |
| Imágenes | Todas con `alt` descriptivo (qué se ve, no «imagen1»), `width` y `height` para que la página no salte al cargar y `loading="lazy"` en las que están más abajo. |
| Nombres de archivo | En minúscula, sin tildes y con guiones: `hazte-socio.html`, `taller-cocina.svg`. Son URLs «amigables». |
| Enlaces internos | Texto descriptivo («Ver horario», «Descargar memoria 2026») en lugar de «pincha aquí». Todas las páginas se enlazan entre sí desde el menú y el pie. |
| Migas de pan | `nav aria-label="Ruta de navegación"` con `Inicio › Página`. Ayudan a Google a entender la jerarquía. |
| Página activa | `aria-current="page"` en el enlace del menú de la página en la que estás. |
| Datos de contacto | Dentro de `<address>` en el pie, con `tel:` y `mailto:`. Ayuda al SEO local (Guadalajara). |

---

## 2. SEO de cada página

### index.html · Bienvenida
- **Title:** Asociación Caminando | Cada vez más cerca de las personas
- **Description:** Asociación Caminando: apoyo a personas con discapacidad y sus familias en Guadalajara. Talleres, campamentos de verano inclusivos y transparencia. *(146 c.; antes tenía 107 y no nombraba Guadalajara)*
- **H1:** Vacaciones inclusivas, convivencia y autonomía para todos
- **Cambio hecho:** el carrusel tenía **3 `h1`** (uno por diapositiva). Las diapositivas 2 y 3 pasan a `h2` con la clase `.diapositiva__titulo`, así que se ven igual pero solo queda un h1.

### galeria.html · Galería
- **Palabra clave:** galería de fotos de actividades
- **Title:** Galería de fotos de actividades | Asociación Caminando *(54 c.)*
- **Description:** Fotos de campamentos, talleres, rutas y encuentros de la Asociación Caminando: así son las actividades inclusivas para personas con discapacidad. *(145 c.)*
- **H1:** Galería de fotos de nuestras actividades
- **H2:** Fotos de campamentos, talleres y encuentros · Lo que hay detrás de cada foto · ¿Quieres participar en la próxima actividad?
- **Imágenes:** 9 fotos dentro de `<figure>` + `<figcaption>`. El `alt` describe la escena y el `figcaption` da el título visible.

### hazte-socio.html · Hazte socio
- **Palabra clave:** hazte socio
- **Title:** Hazte socio desde 12 € al mes | Asociación Caminando *(52 c.)*
- **Description:** Hazte socio de la Asociación Caminando y apoya a personas con discapacidad. Elige tu cuota, conoce tus ventajas y date de alta en menos de dos minutos. *(151 c.)*
- **H1:** Hazte socio y camina con nosotros
- **H2:** Ventajas de ser socio de la asociación · Cuotas de socio · Date de alta como socio en dos minutos · Dudas habituales sobre la cuota de socio · ¿Prefieres colaborar con tu tiempo?
- **Extra:** el precio va en el `title` porque hace que la gente pulse más el resultado. Las preguntas frecuentes con `<details>` responden a búsquedas reales («¿desgrava la cuota?»).

### actividades.html · Actividades
- **Palabra clave:** campamentos de verano, memorias y cuentas anuales
- **Title:** Actividades y campamentos de verano | Asociación Caminando *(58 c.)*
- **Description:** Campamentos de verano con apoyo, memorias anuales, cuentas auditadas y la Revista Caminando. Toda la actividad de la asociación en Guadalajara. *(143 c.)*
- **H1:** Actividades, campamentos y cuentas claras
- **H2:** una por cada apartado del submenú, con su `id`: `#campamentos`, `#memorias-anuales`, `#cuentas-anuales`, `#revista-caminando`.
- **Extra:** fechas en `<time datetime="2027-07-01">`; tabla de ingresos con `caption`, `thead`, `tbody`, `tfoot` y `th scope`, que Google puede leer como datos.

### talleres.html · Talleres
- **Palabra clave:** talleres para personas con discapacidad en Guadalajara
- **Title:** Talleres inclusivos en Guadalajara | Asociación Caminando *(57 c.)*
- **Description:** Talleres de autonomía, cocina, competencia digital, arte y deporte inclusivo en Guadalajara. Consulta horarios, plazas y cómo inscribirte. *(138 c.)*
- **H1:** Talleres para personas con discapacidad en Guadalajara
- **H2:** Talleres semanales de este curso · Horario de los talleres · Inscripción en los talleres en cuatro pasos · Precio de los talleres
- **Extra:** cada taller es un `<article>` con su `id` (`#taller-digital`…), para enlazarlo directamente desde otras páginas. Los pasos de inscripción van en una lista ordenada `<ol>`.

### guia-estilos.html · Guía de estilos
- `noindex, nofollow`: es un documento interno y no debe salir en Google.

---

## 3. SEO técnico y redes sociales

Va en el `<head>` de todas las páginas, justo debajo de `meta robots`. El dominio que se usa es `https://asociacioncaminando.org`; si es otro, hay que cambiarlo en todas las URLs absolutas (`canonical`, `og:url`, `og:image`, datos estructurados, `sitemap.xml` y `robots.txt`).

| Elemento | Para qué sirve |
|---|---|
| `<link rel="canonical">` | Indica la URL «oficial» de cada página. Así Google no cuenta como páginas distintas `index.html`, `/` o la misma URL con `?q=...`. |
| **Open Graph** (`og:title`, `og:description`, `og:image`, `og:url`, `og:type`, `og:locale`, `og:site_name`) | Controla cómo se ve el enlace al compartirlo en WhatsApp, Facebook, LinkedIn o Telegram: título, texto e imagen. |
| **Twitter Card** (`twitter:card`, `twitter:title`, `twitter:description`, `twitter:image`, `twitter:image:alt`) | Lo mismo para X/Twitter, con la imagen en grande (`summary_large_image`). `twitter:site` está preparado pero **comentado**: hay que poner la cuenta real de la asociación si tiene una. |
| `<meta name="keywords">` | Palabras clave de cada página. Google ya no las tiene en cuenta (analiza el contenido por su cuenta), pero se incluyen porque lo pide el enunciado de clase. |
| `hreflang="es-ES"` y `hreflang="x-default"` | Indican el idioma y la región de cada página y cuál es la versión por defecto. Como la web solo está en español, las dos apuntan a la propia página. |
| `imagenes/compartir.jpg` | Imagen de 1200 × 630 px, que es el tamaño recomendado para redes. Lleva el logo, el lema y el mensaje principal. Va en **JPG** porque no tiene partes transparentes (el PNG solo compensa cuando hay transparencia). |
| **Favicon** | `favicon.ico` en la raíz con `<link rel="shortcut icon">` (como en los apuntes, varios tamaños dentro: 16, 32 y 48 px), además de `favicon.svg` (navegadores modernos), `favicon-32.png` (los antiguos), `favicon-180.png` (icono al guardar la web en el móvil) y `favicon-512.png` (logo de los datos estructurados). |
| `meta theme-color` | En el móvil, la barra del navegador se pone del amarillo de la marca. |
| **Datos estructurados (JSON-LD)** | Información en un formato que Google entiende directamente. En `index.html` va de tipo `NGO` (ONG), con nombre, dirección, teléfono, correo y horario, lo que ayuda en el SEO local y en la ficha de Google. En las páginas interiores va de tipo `BreadcrumbList`, igual que las migas de pan visibles, para que Google muestre la ruta en los resultados. |
| `sitemap.xml` | Lista de las páginas públicas con su fecha y prioridad, para que Google las encuentre todas. La guía de estilos no aparece. |
| `robots.txt` | Permite rastrear toda la web, bloquea `guia-estilos.html` e indica dónde está el sitemap. |

Comprobación: se puede pegar cada página en el **Validador de Schema.org** (validator.schema.org) y en la **Prueba de resultados enriquecidos** de Google. Para ver cómo queda el enlace al compartirlo, sirve el depurador de Facebook (developers.facebook.com/tools/debug).

---

## 4. Lista de comprobación (para revisar antes de entregar)

- [x] `lang="es"` en todas las páginas
- [x] Title único y de menos de 60 caracteres
- [x] Description única de 120–155 caracteres
- [x] Un solo `h1` por página y sin saltos de nivel en los encabezados
- [x] Todas las imágenes con `alt`, `width` y `height`
- [x] Ningún enlace interno roto (comprobado página por página)
- [x] Ningún `id` repetido
- [x] Funciona en móvil sin scroll horizontal (390 px)
- [x] `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` y `address`
- [x] `canonical` en todas las páginas
- [x] Open Graph y Twitter Card con imagen de 1200 × 630
- [x] Favicon en `.ico`, SVG y PNG
- [x] `meta keywords` y `hreflang` (`es-ES` y `x-default`) en todas las páginas
- [x] Twitter Card completa (falta `twitter:site`, que necesita la cuenta real)
- [x] Datos estructurados JSON-LD (`NGO` en la portada, `BreadcrumbList` en las demás)
- [x] `sitemap.xml` y `robots.txt`
- [ ] Confirmar el dominio definitivo y cambiarlo si no es asociacioncaminando.org
- [ ] Cuando la web esté publicada, dar de alta el sitemap en Google Search Console
- [ ] Hacer que los enlaces de descarga y los legales apunten a archivos y páginas reales (ahora van a `#`)
- [ ] Cambiar la dirección y el teléfono de ejemplo del pie por los reales
- [ ] Sustituir las ilustraciones SVG por fotos reales (manteniendo los `alt`)
