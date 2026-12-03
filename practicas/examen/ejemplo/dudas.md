# Dudas del examen de ejemplo

[Volver al ejemplo](README.md) · [Enunciado](enunciado.md) · [Paso a paso](paso-a-paso.md) · [Solución completa](solucion.md) · [Puntuación](../../../apuntes/examen-rubrica.md#cómo-se-puntúa)

Abre este archivo en VS Code y pulsa **Ctrl + F** para buscar palabras como `foto`, `768`, `flex-wrap`, `checked` o `animación`. Para cada duda tienes el **archivo que debes abrir**, **la línea que debes buscar** y **el resultado que deberías ver**. Estos apuntes y los archivos del ejemplo están disponibles sin Wi‑Fi.

| Si te pasa esto… | Consulta |
|---|---|
| No sé qué archivo abrir ni por dónde empezar | [Mapa de archivos](#mapa-de-archivos) |
| Me confundo con `DOCTYPE`, `head` o `title` | [RA1: principio y título](#ra1-principio-y-título) |
| Falla un enlace o no sé cerrar una imagen | [RA1: enlaces y etiquetas](#ra1-enlaces-y-etiquetas) |
| No sé qué copiar del JSON | [RA2: datos e imágenes](#ra2-datos-e-imágenes) |
| Las tarjetas no bajan de fila, salen igual en móvil o la ficha no separa foto y texto | [RA2: Flexbox, fichas y 768 px](#ra2-flexbox-fichas-y-768-px) |
| Pulso un título y no se selecciona | [RA3: label y radio](#ra3-label-y-radio) |
| Se ven todas las capas, no cambia el color o no hay animación | [RA3: panel visible, color y animación](#ra3-panel-visible-color-y-animación) |

## Mapa de archivos

| Quieres… | Abre… | En qué fijarte |
|---|---|---|
| Hacer el examen como práctica | `enunciado.md` | Empieza por el RA que quieras practicar. |
| Ver las páginas funcionando | `index.html` desde Archivos | Es un menú para abrir los tres RA en el navegador. |
| Comparar una página mala con una buena | `ra1-para-corregir.html` y `ra1-corregido.html` | Compara los principios del archivo y las líneas con `href` e `img`. |
| Ver de dónde salen los datos de deportes | `esports.json` | Cada objeto es un deporte. Compáralo con el HTML de la tarjeta. |
| Ver el diseño de equipos, fichas o individuales | `equip.html`, `fitxes.html` o `individual.html` | Busca la clase del contenedor y luego esa misma clase en `estils.css`. |
| Ver de dónde sale el contenido de las capas | `capes.json` y `capes.html` | Compara cada grupo de datos con su `section`. |
| Cambiar colores, posiciones o columnas | `estils.css` | La misma hoja da estilos a todas las páginas del ejemplo. |

Para probar un cambio, trabaja en una copia de la carpeta `ejemplo`. Abre su HTML en el navegador, guarda con **Ctrl + S** y recarga con **Ctrl + R**. Si todo se ve sin estilos, busca `href="estils.css"` dentro del `head` del HTML y comprueba que la hoja está en esa misma carpeta.

## RA1. Principio y título

Abre `ra1-corregido.html` y mira las primeras líneas. **`<!DOCTYPE html>`** va antes de `<html>` e indica que el documento se interpreta como HTML moderno. Dentro de `head` está **`<title>Deportes y federaciones</title>`**. Ese texto aparece en la **pestaña**. El **`<h1>`** aparece **dentro de la página**.

**Cómo probarlo.** Cambia solo `title` en la copia. Tras guardar y recargar, debe cambiar el nombre de la pestaña y seguir igual el título de la página.

## RA1. Enlaces y etiquetas

| Qué ves | Qué buscas en el HTML | Cómo lo compruebas |
|---|---|---|
| La federación se intenta abrir como si fuera un archivo del ordenador | El `href` de la federación. Su dirección debe empezar por `https://`. | Lee ese valor en VS Code. Sin Wi‑Fi basta con comprobar el protocolo para esta práctica. |
| «Deportes de equipo» dejó de abrir | `href="equip.html"`. El archivo está al lado del HTML. | Pulsa el enlace y comprueba que abre el listado. |
| «Contacto» no salta al apartado | `href="#contacte"` debe apuntar a `id="contacte"`. | Al pulsarlo, la dirección debe terminar en `#contacte`, aunque todo el contenido quepa en pantalla. |
| Hay cierres desordenados | Si abres primero `p` y dentro `strong`, cierra primero `strong`. | En la solución verás `<p><strong>Texto</strong></p>`, en ese orden. |
| Aparece `</img>` o la foto falla | `img` no lleva etiqueta de cierre. Comprueba también `src="futbol.png"`. | Tras guardar, la imagen debe aparecer y el archivo debe quedar con una sola etiqueta `img`. |

El navegador a veces muestra una página aunque haya corregido por su cuenta una etiqueta mal escrita. Para este RA, **revisa también el archivo en VS Code**.

## RA2. Datos e imágenes

Abre `esports.json` al lado de `equip.html`. En el JSON, busca **`Baloncesto`**. En el HTML, encuentra su **`<article class="targeta">`**. Dentro deben estar:

- **`nombre`** → `<h2>Baloncesto</h2>`.
- **`participantes`** → el párrafo «5 por equipo».
- **`descripcion`** → el otro párrafo.
- **`imagen`** → el archivo que pones en el `src` de `img`.

Haz lo mismo con `individual.html` usando el grupo `individual`. Si ves el nombre encima de todas las tarjetas, busca dónde lo escribiste: el `h2` debe estar **entre el inicio y el cierre del `article` del deporte**. Si falla solo la foto, comprueba el nombre, las mayúsculas y la extensión. En este ejercicio modificar solo el JSON no cambia la página, porque los datos están escritos en el HTML.

## RA2. Flexbox, fichas y 768 px

En `estils.css` hay tres selectores que es fácil confundir:

| Selector | Archivo donde se usa | Qué organiza |
|---|---|---|
| **`.equips`** | `equip.html` | Todas las tarjetas de equipo. `display: flex` activa Flexbox y `flex-wrap: wrap` permite que bajen a otra fila. |
| **`.fitxa`** | `fitxes.html` | El contenido de una sola ficha. Sus dos hijos directos son la foto y un `div` con el texto. |
| **`.individuals`** | `individual.html` | Todas las tarjetas individuales. En el ejemplo se organizan con Grid. |

**Si todas las tarjetas de equipo se quedan en fila.** Busca `.equips` y revisa `flex-wrap: wrap`. En `.equips .targeta`, **`flex: 0 0 100%`** fija como tamaño inicial el 100 % del ancho disponible e impide que la tarjeta se estire o se encoja con Flexbox. En la media query, el **`flex-basis`** se cambia para que quepan tres tarjetas contando los huecos.

**Si la ficha se parece demasiado a la tarjeta de equipo.** Busca `.fitxa` y comprueba que tiene `display: flex`. En móvil, **`flex-direction: column`** pone la foto arriba y el bloque de texto abajo. Desde 768 px, **`flex-direction: row`** los pone uno al lado del otro. Comprueba que `article` tenga las dos clases: `class="targeta fitxa"`.

**Si en móvil se ve igual.** Comprueba tres cosas: `meta viewport` en el HTML, la clase correcta en el contenedor y **`@media (min-width: 768px)`** en el CSS. En las herramientas del navegador usa el icono del teléfono y la tableta para probar estos anchos:

| Ancho | Equipo | Ficha | Individual |
|---|---|---|---|
| 375 px o 767 px | Una tarjeta por fila | Foto encima del texto | Una columna |
| 768 px o más | Tres tarjetas por fila | Foto al lado del texto | Dos columnas |

## RA3. Label y radio

Abre `capes.html`. Busca el texto **«Capa de internet»**. Encima está su `input` con `type="radio"`, `name="capa"` e `id="internet"`. Está dentro de un **`label`**, así que pulsar su texto marca el radio.

- Si el título no responde, verifica que el texto y su radio estén dentro del mismo `label`.
- Si pueden quedar marcadas dos capas, comprueba que todos los radios tengan **el mismo `name="capa"`**.
- Cada radio debe tener **un ID diferente**. Solo el primero lleva `checked` en el HTML para que una capa ya esté abierta al cargar.

## RA3. Panel visible, color y animación

Al pulsar **«Capa de internet»**, pasa esto:

1. **El radio se marca.** Ahora `#internet:checked` coincide con ese radio.
2. **El título cambia de color.** `.pestana:has(:checked)` encuentra el `label` que contiene el radio marcado.
3. **Aparece el panel correspondiente.** `.panel { display: none; }` oculta los paneles. Luego `.capas:has(#internet:checked) .panel-internet` aplica `display: block` solo al panel de internet.
4. **El contenido entra poco a poco.** Esa misma regla activa `animation: aparecer…`. En `@keyframes aparecer`, la opacidad pasa de **0** a **1** y el contenido sube ligeramente.

**Si cambia el color pero no el contenido**, busca el ID del radio en el CSS y compara la clase que aparece a su derecha con la clase del `section` en el HTML. **Si se ven todos**, asegúrate de que las cuatro secciones tengan la clase `panel` y revisa `display: none`. **Si cambia de golpe**, busca `--duracion-capa`. En el ejemplo vale `.35s`, salvo si tienes activada la opción de reducir movimiento, que pone la duración a cero.

Para comprobar que copiaste los textos, mira `capes.json` y compara **título, texto y lista de ejemplos** con el panel de cada una de las cuatro capas.
