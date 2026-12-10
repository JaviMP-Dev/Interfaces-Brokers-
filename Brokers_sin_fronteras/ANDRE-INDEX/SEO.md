# SEO de la web · Asociación Caminando

SEO básico *on-page* aplicado a todas las páginas. El nivel es el visto en clase: estructura semántica (`header`, `nav`, `main`, `article`, `footer`, `address`), etiquetas del `<head>`, encabezados, imágenes y enlaces.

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
| Etiquetas semánticas | `header` con el nombre y el `nav`; `main` con el contenido y cada caja en un `article`; `footer` con la dirección en `address`. |
| Imágenes | Las fotos todavía no están: cada `<img>` tiene el `src` vacío y un `alt` provisional («imagen 1», «imagen 2»…), con `width` y `height` para reservar el hueco. Cuando se pongan las fotos reales, el `alt` debe describir lo que se ve, porque Google lo usa para entender la imagen. |
| Nombres de archivo | En minúscula, sin tildes y con guiones: `hazte-socio.html`, `compartir.jpg`. Son URLs «amigables». |
| Enlaces internos | Texto descriptivo («Ver talleres», «Hazte socio») en lugar de «pincha aquí». Todas las páginas se enlazan entre sí desde el menú del header. |
| Datos de contacto | Dentro de `<address>` en el pie, con el correo en un enlace `mailto:`. Ayuda al SEO local (Guadalajara). |

---

## 2. SEO de cada página

### index.html · Bienvenida
- **Title:** Asociación Caminando | Cada vez más cerca de las personas *(57 c.)*
- **Description:** Asociación Caminando: apoyo a personas con discapacidad y sus familias en Guadalajara. Talleres, campamentos de verano inclusivos y transparencia. *(146 c.)*
- **H1:** Bienvenidos a la Asociación Caminando
- **H2:** Qué hacemos · Algunos datos · Subvención de la Diputación

### galeria.html · Galería
- **Title:** Galería de fotos de actividades | Asociación Caminando *(54 c.)*
- **Description:** Fotos de campamentos, talleres, rutas y encuentros de la Asociación Caminando: así son las actividades inclusivas para personas con discapacidad. *(145 c.)*
- **H1:** Galería de fotos de nuestras actividades
- **H2:** Campamentos, talleres y encuentros
- **Extra:** 9 huecos para fotos (`src` vacío, `alt` de «imagen 1» a «imagen 9»).

### hazte-socio.html · Hazte socio
- **Title:** Hazte socio desde 12 € al mes | Asociación Caminando *(52 c.)*
- **Description:** Hazte socio de la Asociación Caminando y apoya a personas con discapacidad. Elige tu cuota, conoce tus ventajas y date de alta en menos de dos minutos. *(151 c.)*
- **H1:** Hazte socio de la asociación
- **H2:** Cuotas · Qué recibes · Formulario de alta · Preguntas frecuentes
- **Extra:** El precio va en el `title` porque hace que más gente pulse el resultado. Las preguntas frecuentes responden a búsquedas reales («¿me puedo dar de baja?»).

### actividades.html · Actividades
- **Title:** Actividades y campamentos de verano | Asociación Caminando *(58 c.)*
- **Description:** Campamentos de verano con apoyo, memorias anuales, cuentas auditadas y la Revista Caminando. Toda la actividad de la asociación en Guadalajara. *(143 c.)*
- **H1:** Actividades y campamento de verano
- **H2:** Campamento de verano · Memorias anuales · Cuentas anuales · Revista Caminando
- **Extra:** Los turnos del campamento y las cuentas van en tablas (`<table>`), que Google puede leer como datos.

### talleres.html · Talleres
- **Title:** Talleres inclusivos en Guadalajara | Asociación Caminando *(57 c.)*
- **Description:** Talleres de autonomía, cocina, competencia digital, arte y deporte inclusivo en Guadalajara. Consulta horarios, plazas y cómo inscribirte. *(138 c.)*
- **H1:** Talleres para personas con discapacidad
- **H2:** Nuestros talleres · Horario · Apuntarse a un taller
- **Extra:** Cada taller va en un `<article>` con el hueco para su imagen. El horario va en una tabla.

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
| **Datos estructurados (JSON-LD)** | Información en un formato que Google entiende directamente. En `index.html` va de tipo `NGO` (ONG), con nombre, dirección, teléfono, correo y horario, lo que ayuda en el SEO local y en la ficha de Google. En las páginas interiores va de tipo `BreadcrumbList` (Inicio › Página), para que Google muestre la ruta en los resultados. |
| `sitemap.xml` | Lista de las páginas públicas con su fecha y prioridad, para que Google las encuentre todas. La guía de estilos no aparece. |
| `robots.txt` | Permite rastrear toda la web, bloquea `guia-estilos.html` e indica dónde está el sitemap. |

Comprobación: se puede pegar cada página en el **Validador de Schema.org** (validator.schema.org) y en la **Prueba de resultados enriquecidos** de Google. Para ver cómo queda el enlace al compartirlo, sirve el depurador de Facebook (developers.facebook.com/tools/debug).

---

## 4. Lista de comprobación (para revisar antes de entregar)

- [x] `lang="es"` en todas las páginas
- [x] Title único y de menos de 60 caracteres
- [x] Description única de 120–155 caracteres
- [x] Un solo `h1` por página y sin saltos de nivel en los encabezados
- [x] Todas las imágenes con `alt` (provisional), `width` y `height`
- [x] Ningún enlace interno roto (comprobado página por página)
- [x] Funciona en móvil sin scroll horizontal (390 px)
- [x] `header`, `nav`, `main`, `article`, `footer` y `address`
- [x] `canonical` en todas las páginas
- [x] Open Graph y Twitter Card con imagen de 1200 × 630
- [x] Favicon en `.ico`, SVG y PNG
- [x] `meta keywords` y `hreflang` (`es-ES` y `x-default`) en todas las páginas
- [x] Twitter Card completa (falta `twitter:site`, que necesita la cuenta real)
- [x] Datos estructurados JSON-LD (`NGO` en la portada, `BreadcrumbList` en las demás)
- [x] `sitemap.xml` y `robots.txt`
- [ ] Confirmar el dominio definitivo y cambiarlo si no es asociacioncaminando.org
- [ ] Cuando la web esté publicada, dar de alta el sitemap en Google Search Console
- [ ] Cambiar la dirección y el teléfono de ejemplo del pie por los reales
- [ ] Poner las fotos reales en los `src` y cambiar los `alt` provisionales por descripciones
