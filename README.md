# Alessa's Bridal — Website multipágina

Sitio estático sin tienda online, preparado para GitHub Pages.

## Estructura

- `index.html`: portada, presentación del local, servicios y accesos para ver más.
- `vestidos.html`: "Made for your kind of magic", estilos, filtros y galería ampliable.
- `disenadores.html`: Milla Nova, Sima Couture y Sandra Del Carpio.
- `experiencias.html`: atención personalizada, pruebas, diseño y modificaciones.
- `citas.html`: cuatro experiencias de cita y formulario para preparar solicitud.
- `nosotros.html`: historia, filosofía y testimonios.
- `contacto.html`: dirección, mapa interactivo, horarios y contacto.
- `assets/styles.css`: estilos compartidos, responsive.
- `assets/site.js`: menú, idiomas, galería, filtros y formulario.
- `assets/*.webp`: imágenes editoriales de ejemplo.

## Cómo publicar en GitHub Pages

1. Extrae **todo** el ZIP. No subas solo `index.html` porque las páginas necesitan `assets/`.
2. Crea un repositorio en GitHub.
3. En **Add file → Upload files**, arrastra `index.html`, los otros seis HTML y la carpeta completa `assets/`. Respeta exactamente las rutas.
4. Confirma con **Commit changes**.
5. Ve a **Settings → Pages → Build and deployment → Deploy from a branch**.
6. Elige `main` y `/(root)` y guarda.
7. Abre la URL de GitHub Pages indicada en la configuración. El Inicio será `index.html` y el resto se abrirá desde el menú.

## Observaciones importantes antes de usarlo como sitio definitivo

- Las fotos son **imágenes editoriales ilustrativas** y no deben interpretarse como fotos reales del local ni como inventario confirmado; reemplázalas por el material autorizado de la cliente.
- Los textos de vestidos son de inspiración; conviene cargar modelos, detalles y fotografías reales con autorización.
- El formulario de citas **prepara un correo**, pero no guarda solicitudes en una base de datos, no reserva automáticamente y no muestra disponibilidad en vivo. El visitante debe enviarlo desde su aplicación de correo y esperar confirmación.
- Hay una inconsistencia en la información pública: ciertas citas mencionan tarifas para domingos, pero el horario de contacto indica domingo cerrado. Debe confirmarlo la boutique antes de publicitar citas de domingo.
- Dirección y contacto configurados: 73 Merrick Way, Coral Gables, FL 33134, +1 (305) 456-9700, info@alessasbridal.com.
- Los enlaces son relativos y sirven tanto en la raíz de un repositorio GitHub Pages como en dominios personalizados con esta misma estructura.
- El selector EN/ES mantiene la preferencia de idioma en el navegador.

## Edición

- Cambiar textos: abre el archivo HTML correspondiente.
- Cambiar fotos: reemplaza archivos de `assets/` conservando nombres y formato, o edita sus rutas.
- Cambiar tipografías/colores/tamaños: `assets/styles.css`.
- Cambiar interacciones, textos dinámicos e idiomas: `assets/site.js`.

Versión de diseño inicial para revisión del cliente, sin tienda online.
