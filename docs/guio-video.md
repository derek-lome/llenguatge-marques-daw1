# Guion completo para el vídeo de TGNotícies

Duración aproximada: **7 minutos**.

El texto está preparado para leerlo de forma natural mientras se muestra el proyecto. Es recomendable practicarlo una vez y explicarlo con palabras propias para demostrar que se comprende el código.

## Preparación antes de grabar

Abrir previamente:

1. La portada `index.html` en el navegador.
2. La carpeta del proyecto en Visual Studio Code.
3. `docs/prototip.html` en otra pestaña.
4. Los validadores de HTML y CSS del W3C.

Durante el vídeo hay que mostrar tanto el resultado visual como el código.

---

## 0:00–0:50 — Presentación del proyecto

**Mostrar:** la portada completa en el navegador y navegar lentamente por ella.

**Texto hablado:**

> Hola. En este vídeo voy a presentar mi proyecto TGNotícies, realizado para el módulo de Lenguajes de marcas y sistemas de gestión de información.
>
> TGNotícies es una página web ficticia de noticias locales de Tarragona. El objetivo principal es ofrecer información cercana sobre la ciudad de una forma clara, ordenada y fácil de consultar.
>
> El público principal son las personas que viven, estudian o trabajan en Tarragona.
>
> La web está formada por Inicio, Noticias, Quiénes somos, Contacto y Privacidad. La portada reúne el hero, la actualidad y un formulario para enviar noticias. Noticias separa la noticia del día, las categorías y la actualidad destacada. Quiénes somos presenta el proyecto, los fundadores y los colaboradores. Todas las páginas están conectadas mediante el menú y el pie.

## 0:50–1:35 — Planificación y prototipo

**Mostrar:** `docs/planificacio.md` y después `docs/prototip.html`.

**Texto hablado:**

> Antes de empezar a programar definí la temática, el objetivo, el público y la estructura de navegación.
>
> Organicé el trabajo en fases: contextualización, mapa del sitio, prototipo, contenidos, implementación y pruebas.
>
> Este es el prototipo visual basado en el borrador del proyecto. Representa las cuatro páginas principales y el orden exacto de sus bloques: cabecera, hero o contenido principal, secciones interiores, formulario promocional cuando corresponde y pie de página.
>
> Elegí tonos azul verdosos porque ya formaban parte de la idea inicial del proyecto y transmiten una imagen seria y relacionada con Tarragona y el mar. Utilicé fondo blanco para facilitar la lectura y un color amarillo como pequeño elemento de contraste.

## 1:35–2:55 — Estructura HTML5

**Mostrar:** `index.html` en el editor. Señalar el encabezado, la navegación, el contenido principal, una noticia y el pie.

**Texto hablado:**

> La página utiliza una estructura HTML5. En la primera línea aparece el tipo de documento y el idioma se define como catalán mediante el atributo `lang`.
>
> Dentro del `body` he utilizado etiquetas semánticas. El `header` contiene la cabecera y el elemento `nav` representa la navegación principal.
>
> Todo el contenido central está dentro de `main`. Las distintas zonas del borrador se separan con `section`: hero, actualidad, categorías, fundadores, colaboradores y promoción. Cada noticia independiente utiliza la etiqueta `article`.
>
> El elemento `footer` contiene el pie común con tres columnas. Estas etiquetas facilitan la comprensión de la estructura.
>
> También hay encabezamientos, párrafos, listas, enlaces, imágenes, botones, una tabla de horarios y un formulario.
>
> Los enlaces del menú no utilizan almohadillas vacías, sino que llevan a páginas o apartados que existen. Las imágenes tienen un texto alternativo mediante el atributo `alt`, que describe su contenido si no se pueden ver.

## 2:55–3:55 — Estilos CSS y diseño responsive

**Mostrar:** `css/style.css`. Señalar `:root`, una regla Grid o Flexbox y las media queries del final. Después reducir la anchura del navegador.

**Texto hablado:**

> Todos los estilos se encuentran en un archivo CSS externo llamado `style.css`, enlazado desde cada documento HTML.
>
> Al principio he definido variables para reutilizar los colores y mantener un diseño coherente.
>
> Para distribuir los elementos he utilizado Flexbox en zonas como la navegación y el bloque del resumen semanal. Para las tarjetas de noticias y otras secciones con columnas he utilizado CSS Grid.
>
> Las imágenes emplean `object-fit: cover` para adaptarse a sus contenedores sin deformarse.
>
> El diseño es responsive. Las media queries de 820 y 560 píxeles convierten las columnas en una sola, adaptan la navegación y reducen el titular.
>
> Al reducir ahora la ventana se puede comprobar que la web sigue siendo legible y que no es necesario desplazarse horizontalmente.

## 3:55–4:55 — Metadatos, semántica y SEO

**Mostrar:** la sección `head` de `index.html` y después el bloque JSON-LD.

**Texto hablado:**

> En el apartado de metadatos he incluido la codificación UTF-8 para mostrar correctamente los caracteres especiales y la etiqueta `viewport` para que la web se adapte a móviles.
>
> Cada página tiene un título y una descripción propios. El título indica el contenido de la página y el nombre del proyecto. La meta descripción resume el contenido y puede ser utilizada por los buscadores.
>
> También se indica el autor. Las páginas públicas permiten la indexación y la política de privacidad utiliza `noindex`.
>
> La jerarquía de encabezamientos también está organizada: cada página tiene un solo `h1`, los apartados principales utilizan `h2` y los titulares interiores utilizan `h3`.
>
> La portada incluye datos estructurados Schema.org en formato JSON-LD. El tipo es `NewsMediaOrganization` e incluye nombre, descripción, zona y dirección web.
>
> Además, el proyecto contiene un archivo `robots.txt` y un `sitemap.xml`. Antes de publicar la web habría que sustituir el dominio de ejemplo por el dominio definitivo.

## 4:55–5:45 — Formulario, privacidad y accesibilidad

**Mostrar:** `contacte.html` en el navegador, intentar enviar el formulario vacío y abrir `privacitat.html`.

**Texto hablado:**

> La página de contacto contiene el formulario general con nombre, correo, motivo y mensaje. Además, Inicio, Noticias y Quiénes somos terminan con el formulario promocional para enviar una noticia. Los campos importantes utilizan `required` y el correo utiliza el tipo `email`.
>
> Cada campo está relacionado con su `label` y hay una casilla obligatoria de consentimiento con un enlace a la política.
>
> La política explica qué datos se recogen, para qué se utilizarían, durante cuánto tiempo se conservarían y qué derechos tendría la persona usuaria.
>
> Esta web no utiliza cookies, servicios de analítica ni contenido externo que instale cookies. Por este motivo no se ha añadido un aviso de cookies, y esta decisión está explicada en la política.
>
> La accesibilidad se completa con textos alternativos, contraste, estados de foco y un enlace para saltar al contenido principal.

## 5:45–6:35 — Validación y comprobaciones

**Mostrar:** el validador W3C con `index.html`, el validador CSS y `docs/validacio.md`.

**Texto hablado:**

> Para comprobar el proyecto he validado los documentos con las herramientas oficiales del W3C.
>
> Los cinco documentos principales y el prototipo obtienen cero errores y cero avisos en el validador de HTML. El archivo de estilos también obtiene cero errores y cero avisos en el validador de CSS.
>
> Durante la revisión corregí varios aspectos. Por ejemplo, sustituí los enlaces vacíos por destinos reales, añadí textos alternativos a todas las imágenes y organicé la jerarquía para que cada página tuviera un único `h1`.
>
> También comprobé los enlaces y las imágenes, y revisé la portada en resoluciones de escritorio y móvil.

## 6:35–7:20 — Publicación, dificultades y conclusión

**Mostrar:** volver a la portada y recorrer brevemente las páginas del menú.

**Texto hablado:**

> Para publicar el proyecto se puede utilizar un servicio de alojamiento estático como GitHub Pages. Antes de hacerlo solo habría que indicar el dominio real en Schema.org, en el archivo `robots.txt` y en el mapa del sitio.
>
> Una de las principales dificultades fue conseguir que el titular principal, la navegación y las tarjetas se adaptaran correctamente a pantallas pequeñas. Lo solucioné mediante media queries, reduciendo algunos tamaños y haciendo que las columnas se colocaran una debajo de otra.
>
> Con este proyecto he aprendido a organizar una web en varias páginas, utilizar HTML semántico, crear un diseño responsive con Flexbox y Grid, preparar un formulario accesible y aplicar aspectos básicos de SEO, protección de datos y validación.
>
> En conclusión, TGNotícies cumple los requisitos principales de la práctica y mantiene una estructura sencilla que puedo comprender, explicar y modificar. Gracias.

---

## Lista de control para la grabación

- Mostrar el funcionamiento del menú y de todas las páginas.
- Mostrar el prototipo y la planificación.
- Enseñar código HTML y CSS, no solamente el resultado.
- Explicar semántica, metadatos, SEO y Schema.org.
- Probar el formulario y enseñar el consentimiento.
- Mostrar la política de privacidad y explicar por qué no hay aviso de cookies.
- Enseñar los resultados de los validadores W3C.
- Mostrar la adaptación a móvil.
- Explicar una dificultad real y un aprendizaje personal.
- Grabar con la voz del alumno y mantener una duración de entre 5 y 8 minutos.
