# Recetas de clase

[Volver al índice](../README.md) · [Encontrar el archivo original del profe](material-profe.md)

Los ejemplos de esta guía son cortos para escribirlos a mano. Los bloques HTML van normalmente en el `body` y los bloques CSS en la hoja que has enlazado desde el `head`. [Plantilla completa](crear.md#plantilla-html)

## HTML básico

| Si quieres… | Usa… |
|---|---|
| Crear un ancla dentro de una página | `<a href="#contacto">Contacto</a>` y `<section id="contacto">` |
| Poner énfasis en el significado | `<strong>Importante</strong>` o `<em>Énfasis</em>` |
| Insertar un salto dentro de un párrafo | `<br>` |
| Separar bloques con un cambio de tema | `<hr>` |
| Escribir literalmente `<`, `>` o `&` | `&lt;`, `&gt;` o `&amp;` |
| Comentar código | `<!-- comentario -->` en HTML y `/* comentario */` en CSS |

Para una tabla de datos, pon los encabezados en `th` y los datos en `td`. Cada fila es un `tr`.

```html
<table>
  <caption>Horario</caption>
  <thead><tr><th scope="col">Día</th><th scope="col">Hora</th></tr></thead>
  <tbody><tr><td>Lunes</td><td>12:00</td></tr></tbody>
</table>
```

## Diseños y efectos

En el tema **Dissenys comuns** verás trucos que puedes combinar. Usa una clase en el HTML y pon debajo su regla correspondiente en CSS.

| Diseño | Código y explicación |
|---|---|
| Variables | `:root { --acento: #3a5ba0; }` y `color: var(--acento);`. Cambiar la variable actualiza todos sus usos. |
| Autocenter | `width: min(100% - 2rem, 70rem); margin-inline: auto;`. Limita el ancho y centra. |
| Texto con degradado | `background: linear-gradient(90deg, #134, #753); background-clip: text; color: transparent;`. Recorta el fondo con la forma de las letras. |
| Fotografía setentera, vintage o Polaroid | Empieza con `filter: sepia(.35) saturate(.8);`. Para Polaroid, aplica a un `figure` un fondo blanco, relleno más grueso abajo y `box-shadow`. |
| Texto con puntos suspensivos | `white-space: nowrap; overflow: hidden; text-overflow: ellipsis;`. Necesita un ancho limitado. |
| Título y subtítulo centrados | Ponlos en una sección con `text-align: center;`. Para centrar también el grupo en vertical, usa `display: grid; place-content: center; min-height: 15rem;`. |
| Imagen de fondo | `background: center / cover no-repeat url("imagenes/fondo.jpg");`. La ruta es relativa al CSS. |
| Imagen con cuadro de texto | Pon `position: relative` en el contenedor y `position: absolute; inset: auto 0 0;` sobre el texto. Añade fondo semitransparente para facilitar la lectura. |
| Tarjeta o módulo | Combina `padding`, `border-radius`, fondo y sombra. [Ejemplo de tarjeta](crear.md#recuadros) |
| Menú con cristal | `background: rgb(255 255 255 / .75); backdrop-filter: blur(10px);`. El fondo necesita transparencia para que se vea el efecto. |
| Footer | Usa `<footer>` al final del cuerpo. Para pegarlo abajo en páginas cortas, pon `min-height: 100vh; display: flex; flex-direction: column;` en `body`, y `flex: 1;` en `main`. |
| Tabla con separadores | `table { border-collapse: collapse; }` y `th, td { padding: .5rem; border: 1px solid #ccc; }`. |

## CSS avanzado y chuleta

| Quiero ajustar… | Qué tocar |
|---|---|
| Color y transparencia | `#345678`, `rgb(52 86 120 / .7)` y `hsl(210 40% 40%)`. El valor alfa afecta al color. `opacity` afecta al elemento completo y a sus hijos. |
| Tamaño | `rem` toma como referencia la raíz, `em` depende del tamaño de letra, `vw` del ancho de ventana y `%` depende de la propiedad y su referencia. |
| Tipografía | `font-family: "Nombre", sans-serif; font-weight: 600; line-height: 1.5;`. La primera fuente debe estar cargada. |
| Google Fonts o Material Icons | El ejemplo del profe usa una fuente remota. Para trabajar sin Wi‑Fi, usa `Arial, sans-serif` para el texto o una fuente local cargada con `@font-face`, como en Strata. Si el icono depende de una fuente remota, usa un archivo local de imagen o escribe su significado como texto. |
| Limitar la anchura | `width: 100%; max-width: 70rem;`. Añade `min-width: 0;` si un hijo de Flexbox o Grid se resiste a encoger. |
| Visibilidad | `display: none` quita la caja. `visibility: hidden` conserva su espacio. `opacity: 0` conserva su espacio y puede seguir recibiendo interacciones. |
| Desbordamiento | `overflow: auto` habilita desplazamiento cuando hace falta. `overflow: hidden` recorta lo que sobresale. |
| Sombra | `box-shadow: 0 6px 20px rgb(0 0 0 / .2);` para cajas y `text-shadow: 0 1px 3px #000;` para texto. |
| Movimiento visual | `transform: translateY(-4px) rotate(3deg);`. El espacio original de la caja se conserva. |
| Filtros | `filter: grayscale(1) contrast(1.2);`. Puedes combinar funciones. |
| Columnas de texto | `columns: 2; column-gap: 2rem;`. El texto fluye de una columna a la siguiente. |
| Cursor y foco | Usa `cursor: pointer` en controles clicables y conserva un indicador visible con `:focus-visible`. |

Para ver qué modifica cada propiedad, abre [CSS explicado desde cero](css-explicado.md) y busca el nombre. Para la distribución de elementos, usa [Posicionamiento](crear.md#posicionamiento) y [Flexbox y Grid](crear.md#flexbox-y-grid).

## Formularios y controles

Primero escribe el `label` y el campo. Dale al campo un `id` único, enlázalo con `for` y usa `name` para el valor que viaja al enviar. [Formulario completo](crear.md#formularios)

| Qué pide el ejercicio | Fragmento |
|---|---|
| Activar varias opciones independientes | `<input type="checkbox" name="avisos" value="si">` |
| Elegir una de varias opciones | Usa `type="radio"`, un `name` común y un valor distinto por opción. |
| Seleccionar de una lista | `<select name="talla"><option value="m">M</option></select>` |
| Fecha o hora | `<input type="date" name="fecha">` o `<input type="time" name="hora">` |
| Selector de color | `<input type="color" name="color" value="#224488">` |
| Deslizador | `<input type="range" min="0" max="10" step="1" name="nota">` |
| Sugerencias | `<input list="ciudades">` y `<datalist id="ciudades"><option value="Barcelona"></datalist>` |
| Progreso de una tarea | `<progress value="30" max="100">30%</progress>` |
| Medida dentro de un intervalo | `<meter min="0" max="10" value="7">7 de 10</meter>` |
| Acción o envío | `<button type="button">` para una acción propia y `<button type="submit">` para enviar. |

## Interactividad con CSS

`:checked` selecciona un control marcado. `A + B` selecciona el siguiente hermano inmediato y `A ~ B` cualquier hermano posterior que coincida. `:has()` permite estilizar un contenedor según lo que contiene.

```html
<div class="interruptor">
  <input id="mostrar" type="checkbox">
  <label for="mostrar">Mostrar detalles</label>
  <p class="detalle">Texto adicional de la tarjeta.</p>
</div>
```

```css
.detalle { display: none; }
#mostrar:checked ~ .detalle { display: block; }
.interruptor:has(:checked) { background: #eaf3ff; }
```

| Ejemplo del profe | Cómo se monta |
|---|---|
| Interruptor | Usa un checkbox y un label. Cambia color, posición o visibilidad con `:checked`. |
| Tarjeta que gira | Dale `perspective` al exterior, `transform-style: preserve-3d` al interior y `backface-visibility: hidden` a ambas caras. Prepara la cara trasera con `rotateY(180deg)` y gira el interior al marcar el control. |
| Carrusel | Un radio por diapositiva con el mismo `name`. Un label apunta al ID de cada radio. El radio marcado activa la diapositiva correspondiente. Comprueba los enlaces del primero al último y del último al primero si el ejercicio pide navegación circular. |
| Pestañas | Un radio por pestaña con el mismo `name`. Muestra el panel vinculado al radio marcado y estiliza su título. Marca una opción inicial con `checked`. |
| Pausar animación | Usa `animation-play-state: paused;` al marcar un checkbox, por ejemplo `.escena:has(.pausa:checked) .objeto { animation-play-state: paused; }`. |

## Animaciones al desplazarse

En el ejemplo de scroll del profesor, `view()` enlaza el progreso de la animación con la entrada del elemento en la zona visible. Define primero tus fotogramas y aplica la regla en navegadores compatibles.

```css
@keyframes revelar {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

@supports (animation-timeline: view()) {
  @media (prefers-reduced-motion: no-preference) {
    .revelar {
      animation: revelar linear both;
      animation-timeline: view();
      animation-range: entry 0% entry 100%;
    }
  }
}
```

En una transición, `ease`, `linear` y `ease-in-out` cambian el ritmo. En una animación con tiempo, `animation-iteration-count: infinite` repite; `animation-direction: alternate` alterna el sentido. Para Strata, el gráfico del fondo se carga con sus scripts y se coloca en una capa bajo el contenido del hero. [Cómo cargar el gráfico de Strata](#gráfico-de-strata)

## Gráfico de Strata

Para repetir el gráfico del ejercicio necesitas los tres scripts de tu ZIP de Strata. Conserva la carpeta `assets/js` y pon estas etiquetas dentro del `head`, en este orden. `defer` hace que se ejecuten después de leer el HTML.

```html
<script defer src="assets/js/vendor/three.min.js"></script>
<script defer src="assets/js/vendor/3d-force-graph.min.js"></script>
<script defer src="assets/js/hero-graph.js"></script>
```

Pon el contenido de presentación en `<section class="hero"><div class="container">…</div></section>`. El script crea el canvas dentro de `.hero-graph`. Dale a `.hero` `position: relative` y a `.hero-graph` `position: absolute; inset: 0;`. Usa `position: relative; z-index: 1;` en `.hero > .container` para dejar el texto encima. Dale altura al hero con su contenido y relleno.

## HTML avanzado

```html
<a href="mailto:contacto@example.com">Escribir un correo</a>
<a href="tel:+34000000000">Llamar</a>

<audio controls src="media/audio.mp3"></audio>

<video controls width="480" poster="media/portada.jpg">
  <source src="media/video.mp4" type="video/mp4">
</video>

<iframe src="mapa.html" title="Mapa de la zona" loading="lazy"></iframe>
```

- `controls` enseña los botones del reproductor. `poster` muestra una imagen inicial para el vídeo.
- `iframe` inserta otro documento. La dirección debe permitir que se muestre incrustada.
- SVG dibuja formas con coordenadas. `viewBox` define su espacio de dibujo. En un SVG incrustado, puedes dar clase a una forma y animar su color o su transformación con CSS.
- Lottie carga una animación descrita en JSON mediante un reproductor. Si aparece en un ejercicio, copia el reproductor y el archivo indicados por el profesor y revisa sus rutas.

## Ejercicios y archivos de referencia

| Práctica | Qué mirar en tu código |
|---|---|
| Currículum HTML | `index.html` para el menú, texto e imagen; `estudis.html` y `projectes.html` para navegación entre páginas. |
| CSS del currículum | `estils.css` para colores de títulos, cambio al pasar el ratón, `first-child`, `last-child`, `::before` y `::after`. |
| Tienda de posicionamiento | `global.css` para menú fijo y pie común; `productes.html` para tarjetas Flexbox; `contacte.html` para formulario y Grid. |
| Strata | `index.html` para estructura y secciones; `estil.css` para adaptaciones y transiciones; `assets/fonts/fonts.css` para fuentes locales. El gráfico se inicializa en `assets/js/hero-graph.js`. |
| Trabajo del artista | Revisa la estructura multipágina del enunciado. Reutiliza menú y pie, reparte música, historia, conciertos y contacto, y prueba multimedia, interactividad y móvil. |

[Índice de enunciados y ejemplos](material-profe.md)
