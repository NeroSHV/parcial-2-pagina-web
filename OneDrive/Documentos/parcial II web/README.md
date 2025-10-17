
# Snow White Landing Page — Plantilla estática

Este repositorio contiene una página estática de ejemplo: una landing page inspirada en Snow White / Disney. Es una maqueta diseñada para mostrar secciones comunes de una página promocional (banner, tarjetas, catálogo, etc.).

Estado

- Tipo: Proyecto estático (HTML + CSS).
- Estado: Maqueta funcional; requiere las imágenes referenciadas para verse correctamente.

Requisitos

- Un navegador moderno (Chrome, Edge, Firefox, Safari).
- Las imágenes referenciadas deben estar en la carpeta `img/images/` relativa a la raíz del proyecto.

Cómo ver (rápido)

1. Comprueba que la carpeta `img/images/` contenga las imágenes usadas en `index.html` (por ejemplo: `logo.png`, `banner-background.png`, `snow-white.png`, `shop-image-1.png`, `movies-1.jpeg`, etc.).
2. Abre `index.html` en tu navegador (doble clic o "Abrir con...").

Estructura de archivos

- `index.html` — Documento principal HTML.
- `styles.css/style.css` — Hoja de estilos CSS.
- `img/images/` — Carpeta con las imágenes (debe existir para ver la página correctamente).
- `snow-white-template/README.md` — Notas de la plantilla (si están presentes).

Notas técnicas y recomendaciones

- Rutas: El HTML usa rutas relativas. Si mueves archivos, actualiza las rutas en `index.html` y en el CSS.
- CSS: En `styles.css/style.css` hay detalles a revisar (por ejemplo `width: 150;` en `.banner-content` falta la unidad — debería ser `150px` o similar). También hay propiedades duplicadas y algunos tamaños que puede convenir convertir a unidades relativas para responsive.
- Responsive: Actualmente no hay media queries completas; incorpora queries para móviles/tablet si quieres soportar distintos tamaños.
- Accesibilidad: Añade atributos `alt` descriptivos a todas las imágenes y considera contraste de color en botones y textos.

Mejoras sugeridas (priorizadas)

1. Corregir pequeñas fallas CSS (unidades y duplicados).
2. Hacer la página responsive con media queries y ajustar tamaños de imágenes.
3. Añadir un script mínimo para menú móvil y/o carrusel si se desea interacción.
4. Sustituir imágenes con licencia por imágenes libres si el proyecto será público.

Contribuciones

Si quieres mejorar la plantilla, crea una rama, aplica los cambios y abre un pull request. Para cambios pequeños puedes también enviarme las correcciones y las incorporo.

Licencia y créditos

- Contenido e imágenes: comprueba la licencia de cada activo. Si las imágenes son de Disney u otro titular, no publiques los activos sin permiso.
- Este repositorio no incluye una licencia de código; añade un archivo `LICENSE` si quieres especificar términos.

Contacto

Para más ayuda o para que redacte un README más técnico (ej. con checklist de imágenes faltantes o un script de verificación), dime qué prefieres y lo hago.

---

Autores

- Steve Iverson
- Salazar Hernández

Este trabajo se realizó para el Parcial 2 de la asignatura "Desarrollo Web".

