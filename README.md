#  Sitio Web Rural

Proyecto académico de una página web sencilla pensada para una comunidad rural o vereda. Permite informar a los vecinos sobre noticias locales y recibir mensajes a través de un formulario de contacto.

---

##  ¿De qué trata?

Es una página web de una sola pantalla dividida en secciones. Cualquier persona puede abrirla en el navegador desde su computador o celular y encontrar:

- Un saludo de bienvenida interactivo
- Noticias importantes de la comunidad
- Un formulario para enviar mensajes

Todo está hecho con tecnologías básicas de la web: **HTML**, **CSS** y **JavaScript**, sin necesidad de instalar nada.

---

##  Archivos del proyecto

```
mini web rural/
├── index.html      → Estructura de la página (lo que se ve)
├── estilos.css     → Diseño visual (colores, tamaños, distribución)
└── funciones.js    → Comportamiento interactivo (botones y formulario)
```

---

##  Secciones de la página

###  Inicio
Mensaje de bienvenida con un botón que al hacer clic muestra un saludo en pantalla.

###  Noticias
Muestra tres noticias de la comunidad en formato de tarjeta:
- Feria agrícola comunitaria
- Jornada de limpieza de la quebrada
- Taller de tecnología rural

###  Contacto
Formulario con tres campos:
- **Nombre** — quién escribe
- **Correo** — para poder responder
- **Mensaje** — lo que quiere comunicar

Al enviar, el formulario valida que todos los campos estén llenos y que el correo tenga un formato válido (con `@` y `.`).

---

##  ¿Cómo funciona cada archivo?

### `index.html`
Define la estructura de la página usando etiquetas HTML:
- `<header>` → encabezado con el título
- `<nav>` → menú de navegación con enlaces a cada sección
- `<main>` → contenido principal (inicio, noticias, contacto)
- `<footer>` → pie de página

### `estilos.css`
Da el aspecto visual a la página:
- Colores verdes que evocan el campo
- Fondo crema suave
- Tarjetas con sombra para cada sección
- Diseño adaptable a celular y tableta (responsive)

### `funciones.js`
Agrega interactividad con JavaScript:
- El botón "Mostrar saludo" lanza una alerta de bienvenida
- El formulario valida los campos antes de enviarse
- Muestra mensajes en **rojo** si hay errores o en **verde** si todo está correcto

---

##  ¿Cómo abrir el proyecto?

No necesitas instalar ningún programa especial.

1. Descarga o clona la carpeta `mini web rural`
2. Abre el archivo `index.html` con cualquier navegador (Chrome, Firefox, Edge, etc.)
3. ¡Listo! La página cargará automáticamente

---

##  ¿Cómo probar el formulario?

1. Ve a la sección **Contacto**
2. Intenta enviar el formulario vacío → verás un mensaje de error en rojo
3. Escribe un correo sin `@` → verás otro mensaje de error
4. Llena todos los campos correctamente → verás el mensaje de éxito en verde y el formulario se limpiará solo

---

##  Tecnologías usadas

| Tecnología | Para qué se usa |
|------------|-----------------|
| HTML5 | Estructura y contenido de la página |
| CSS3 | Diseño, colores y adaptación a móviles |
| JavaScript | Interactividad y validación del formulario |

---

##  Notas

- Es un proyecto académico, el formulario **no envía datos reales** a ningún servidor.
- El diseño es **responsive**, es decir, se adapta bien a pantallas pequeñas como celulares.
- Los comentarios dentro del código explican línea por línea qué hace cada parte, ideal para aprender.

---

*Proyecto académico — Sitio web rural* 🌾
