# Portafolio de Carlos Di Piazza

Sitio web estático personal para presentar el perfil profesional, experiencia, formación, proyectos, habilidades y currículum.

## Tecnologías
- HTML5 semántico
- CSS3 adaptable
- JavaScript sin framework
- Bootstrap 5.3.3 mediante CDN

## Estructura
- `index.html`: página principal.
- `css/style.css`: estilos.
- `js/script.js`: navegación, tema, formulario y asistente informativo.
- `data/`: CV, diplomas y certificados enlazados desde el sitio.
- `proyectos-webs/`: demostraciones independientes de proyectos web.

## Ejecución local
Abre `index.html` en un navegador o utiliza una extensión de servidor estático. No requiere compilación ni instalación de dependencias.

## Publicación
Configura GitHub Pages desde **Settings → Pages → Deploy from a branch**, seleccionando la rama de publicación y la carpeta raíz.

## Formulario de contacto
El formulario utiliza FormSubmit mediante un endpoint externo. El envío depende de la disponibilidad y configuración de ese servicio; el sitio ofrece correo directo como alternativa. No se almacenan mensajes en este repositorio.

## Privacidad y seguridad
- No guardar contraseñas, tokens, claves privadas ni archivos de configuración con secretos.
- Los documentos de `data/` son públicos mientras el repositorio y GitHub Pages sean públicos. Publica únicamente certificados y datos que quieras compartir.
- Los proyectos de demostración dentro de `proyectos-webs/` deben revisarse por separado antes de utilizarlos en producción.
- No incluir datos reales de clientes, usuarios o comercios en ejemplos, capturas o bases de datos.

## Mantenimiento
Antes de publicar cambios, revisar los enlaces locales, comprobar la consola del navegador y validar la visualización en móvil y escritorio.
