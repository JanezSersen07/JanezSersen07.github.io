# Portfolio de Janez Sersen

Mi portfolio: una página con mis proyectos de programación (tienda online, sistema de ventas en C#, base de datos Oracle y dashboard de datos con Python), hecha a mano con HTML, CSS y un poco de JavaScript, sin librerías. Está en español e inglés.

🔗 **Ver online:** https://janezsersen07.github.io/

## Cómo está hecho

- Una sola página (`index.html`) con los estilos incluidos, más las capturas en `img/`.
- Cada proyecto es un acordeón con `<details>`, que funciona sin JavaScript y con teclado.
- Se adapta al celular y al modo oscuro del dispositivo.
- Tiene un botón **ES / EN**: cada texto traducible lleva su versión en inglés en el atributo `data-en`, y un script chico cambia entre las dos (recuerda la elección y, la primera vez, usa el idioma del navegador). También se abre en inglés con `?lang=en`.
- Se publica con GitHub Pages. El repositorio se llama `JanezSersen07.github.io`, que es el nombre que GitHub usa para la página personal.

## Para actualizarlo

- **Agregar un proyecto:** copiar un bloque `<details class="proyecto" ...>` en `index.html`, cambiar el texto (y su `data-en` con la versión en inglés) y poner su captura en `img/`.
- **Cambiar la vista previa al compartir:** reemplazar `img/vista-previa.jpg` (1200 × 630).
