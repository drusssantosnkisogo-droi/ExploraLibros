# ExploraLibros

ExploraLibros es un buscador de libros responsive que consume datos reales
de Open Library mediante peticiones fetch.

## Funcionalidades

- Búsqueda por título, autor o tema.
- Nueva petición a la API cada vez que se envía el formulario.
- Hasta 12 resultados por búsqueda.
- Muestra portada, título, autoría, primer año de publicación y ediciones.
- Mensajes de carga, error y ausencia de resultados.

## Tecnologías

- HTML5 semántico
- CSS3 con CSS Grid y diseño responsive
- JavaScript con async/await, fetch y try/catch
- Open Library Search API y Covers API

## Estructura

- `index.html`: interfaz principal del buscador.
- `diseno.html`: documento de diseño del proyecto.
- `css/estilos.css`: estilos, diseño responsive y estados.
- `js/main.js`: peticiones, procesamiento del JSON y creación del DOM.
- `capturas/`: capturas de móvil, escritorio y Network.

## Ejecución local

El proyecto debe abrirse con un servidor local, por ejemplo la extensión
Live Server de Visual Studio Code. Abrir `index.html` como archivo puede
impedir que el navegador realice correctamente la petición.

## Publicación

El proyecto está publicado con GitHub Pages.

## Autoría y recursos

Proyecto realizado por [TU NOMBRE Y APELLIDOS].

Los datos y las portadas proceden de Open Library:

- https://openlibrary.org/
- https://openlibrary.org/dev/docs/api/search
- https://openlibrary.org/dev/docs/api/covers

Se utilizó asistencia de IA para plantear y revisar parte del código.
El código fue revisado, adaptado y comentado por el autor del proyecto.
