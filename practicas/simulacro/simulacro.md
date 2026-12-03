# Simulacro de examen

[Volver al índice](../../README.md) · [Guía para empezar desde cero](../../apuntes/desde-cero.md)

Tienes dos webs para crear y dos para arreglar. La primera es guiada. Puedes hacer las cuatro sin internet. Abre tus carpetas en VS Code, guarda con **Ctrl + S** y recarga el navegador con **Ctrl + R**. Puedes consultar los apuntes cuando te atasques.

| Tarea | Qué practicas | Empieza aquí |
|---|---|---|
| 1. Crear una tienda | Pasar de un enunciado a una página con foto, enlace y tarjetas | [Web guiada](simulacro-guiado.md) |
| 2. Crear una web para un taller | Hacer otra web a partir del enunciado y buscar código en los apuntes | [Enunciado](#tarea-2-crear-una-web-para-un-taller) |
| 3. Corregir una ficha | Arreglar rutas del CSS, de una foto y de un enlace | [Enunciado](#tarea-3-corregir-una-ficha) |
| 4. Corregir un catálogo | Arreglar un menú que tapa el título, un diseño que se sale en móvil y un botón | [Enunciado](#tarea-4-corregir-un-catálogo) |

## Si es tu primera vez

Haz la **tarea 1** siguiendo cada paso. Cuando funcione, cambia el color del botón y añade un producto copiando una tarjeta. Así compruebas si entiendes qué puedes cambiar para adaptar la web. Luego prueba la tarea 2 sin mirar la solución al principio.

## Tarea 2. Crear una web para un taller

Crea una carpeta nueva y una página llamada `index.html` para anunciar un taller de diseño web. Usa una hoja `estilos.css`.

- Pon una **cabecera** con el nombre del taller y un menú con «Inicio» e «Inscripción». El segundo enlace baja al formulario.
- En la parte principal, pon un **título**, un **párrafo de presentación** y dos **recuadros** con actividades.
- Las actividades deben verse **una debajo de otra en móvil** y **en dos columnas desde 768 px**.
- Pon un **formulario** con nombre, correo y un botón «Apuntarme». Haz que los dos campos sean obligatorios y que el botón cambie de color al pasar el ratón.
- Añade un **pie de página** con el nombre del taller.

Antes de escribir, apunta el nombre de los archivos y dibuja cuatro bloques: cabecera, presentación, actividades e inscripción. Añade el pie al final. Para comprobar el formulario, pulsa «Apuntarme» con los campos vacíos. El navegador debe pedir que los rellenes. Para esta práctica no necesitas guardar ni enviar datos a un servidor.

**Si te atascas:** [Plantilla HTML](../../apuntes/html-explicado.md#plantilla-para-copiar) · [Recuadros](../../apuntes/crear.md#recuadros) · [Columnas para móvil](../../apuntes/css-explicado.md#responsive) · [Formulario](../../apuntes/crear.md#formularios). [Ver solución cuando lo hayas probado](simulacro-soluciones.md#tarea-2-taller).

## Tarea 3. Corregir una ficha

Copia la carpeta **`practicas`** completa fuera del repositorio. Dentro de esa copia, abre `simulacro → corregir-ficha.html` en el navegador. Hay tres fallos preparados:

- La página debería cargar la hoja de estilos.
- Debería verse la foto de la gorra.
- Al pulsar «Ver precio», la página debería saltar al título «Precio y disponibilidad». Usa la ventana estrecha si todo cabe en pantalla. El final de la dirección debería mostrar `#precio`.

**Pista:** las rutas empiezan por `../ejemplo/` porque el CSS y la foto están en la carpeta vecina `ejemplo`. Compara el nombre de cada archivo con el que está escrito en el HTML. Para el salto, compara `href` con `id`. Cambia una cosa cada vez. [Ver solución cuando lo hayas probado](simulacro-soluciones.md#tarea-3-ficha).

## Tarea 4. Corregir un catálogo

En la copia de `practicas`, entra en `simulacro` y abre `corregir-catalogo.html` en el navegador. Ahí mismo está `corregir-catalogo.css`. Esta vez el CSS sí se carga. Arregla estos tres problemas:

- La cabecera debe quedar arriba al hacer scroll sin tapar el título al abrir la página.
- En una pantalla de unos **375 px**, las tarjetas deben estar una debajo de otra y no debe aparecer desplazamiento horizontal. Desde **768 px** deben formarse tres columnas.
- El botón «Ver horarios» debe cambiar de color con el ratón. Después de arreglarlo, comprueba también que cambia al llegar con **Tab**.

**Pista:** inspecciona el título con el botón derecho y revisa la posición de la cabecera. Después busca el ancho de `.contenido`, la regla de `.catalogo` y el selector que cambia el botón. Para simular un móvil en Chrome, pulsa **F12** y el icono del teléfono y la tableta. Prueba también ensanchando y estrechando la ventana. [Ver solución cuando lo hayas probado](simulacro-soluciones.md#tarea-4-catálogo).

## Lista final para entregar

- [ ] He comprobado uno a uno los requisitos del enunciado.
- [ ] Los archivos están guardados y el CSS se ve al recargar.
- [ ] Las imágenes y enlaces funcionan desde la carpeta que voy a entregar.
- [ ] He probado el ancho móvil y el de escritorio.
- [ ] Sé explicar la regla que coloca las cajas y la que se aplica en móvil.
