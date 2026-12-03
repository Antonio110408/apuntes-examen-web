# HTML desde cero

[Volver al índice](../README.md) · [Hacer una web paso a paso](desde-cero.md) · [CSS explicado](css-explicado.md)

| Quiero saber… | Ir a… |
|---|---|
| Qué archivos necesito | [Lo mínimo para que sea una web](#lo-mínimo-para-que-sea-una-web) |
| Qué se pone al principio | [Plantilla para copiar](#plantilla-para-copiar) |
| Qué son etiquetas, clases y atributos | [Cómo se lee una etiqueta](#cómo-se-lee-una-etiqueta) |
| Cómo hacer títulos, texto o listas | [Títulos, texto y listas](#títulos-texto-y-listas) |
| Cómo poner una imagen | [Poner una imagen](#poner-una-imagen) |
| Cómo poner un enlace o un menú | [Poner un enlace](#poner-un-enlace) |
| Qué ruta escribir cuando hay carpetas | [Rutas de archivos](#rutas-de-archivos) |
| Cómo crear un recuadro o una sección | [Partes de una página](#partes-de-una-página) |
| Cómo hacer tablas, formularios o vídeos | [Otros bloques de HTML](#otros-bloques-de-html) |
| Qué revisar antes de entregar | [Comprobación final](#comprobación-final) |

## Lo mínimo para que sea una web

Para hacer una página que puedas abrir en el navegador, crea una carpeta y guarda dentro un archivo **`index.html`**. El navegador lee ese archivo y muestra el contenido. Puedes abrirlo con doble clic desde **Archivos**, aunque estés sin Wi‑Fi. `index.html` es el nombre habitual para la página de inicio.

- **HTML** pone lo que hay en la página, como un título, una imagen o un menú.
- **CSS** le da apariencia, como color, tamaño y posición. Para una práctica con estilos, crea `estilos.css` y enlázalo desde el HTML.
- Si piden varias páginas, crea un archivo HTML para cada una y únelas con enlaces. Puedes enlazar el mismo CSS desde todas.
- Si usas imágenes o vídeos, guarda esos archivos dentro de la carpeta de la web. Si entregas la web, entrega la carpeta entera.

## Plantilla para copiar

Pega esto al empezar **cada archivo HTML**, incluido `index.html`. Escribe el contenido visible entre `<body>` y `</body>`. Guarda con **Ctrl + S** y recarga el navegador con **Ctrl + R**.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi primera web</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Bienvenido a mi web</h1>
  <p>Este texto se ve en la página.</p>
</body>
</html>
```

| Qué se escribe | Qué hace |
|---|---|
| `<!doctype html>` | Va en la primera línea e indica al navegador que use las reglas del HTML moderno. Se escribe una sola vez. |
| `<html lang="es">` | Abre el documento. `es` indica español. Si el contenido está en catalán, puedes poner `ca`. |
| `<head>` | Abre la parte de configuración. Se cierra con `</head>`. |
| `<meta charset="UTF-8">` | Hace que el navegador lea bien las tildes y la ñ. |
| `<meta name="viewport" …>` | Hace que la página se mida según el ancho de la pantalla en móvil. |
| `<title>…</title>` | Define el nombre que se ve en la pestaña del navegador. |
| `<link rel="stylesheet" href="estilos.css">` | Carga el CSS. `href` contiene la ruta. Cambia el nombre si el CSS del ejercicio se llama `global.css` o `estil.css`. |
| `<body>…</body>` | Rodea lo que aparece en la página. Dentro va `h1`, el título visible. |
| `</html>` | Cierra el documento. |

**Primera prueba:** crea `estilos.css` al lado del HTML. Escribe `h1 { color: blue; }`. Guarda los dos archivos y recarga. Debes ver el título azul.

## Cómo se lee una etiqueta

```html
<p class="aviso">Hoy abrimos a las 10.</p>
```

- `<p>` abre un párrafo y `</p>` lo cierra. Lo de en medio es el texto.
- `class="aviso"` es un **atributo**. Añade información a la etiqueta. Cuando escribes ese nombre en CSS, usas `.aviso`.
- Una **clase** se puede repetir, por ejemplo en varias tarjetas. Un **ID** debe ser único dentro de la página. `id="contacto"` se escribe como `#contacto` en CSS y sirve también de destino de un enlace.
- `img`, `input`, `br`, `hr`, `meta` y `link` no llevan etiqueta de cierre. Otras como `p`, `a` y `div` sí.
- Cuando hay etiquetas dentro de otras, cierra primero la de dentro. Ejemplo: `<p>Texto <strong>importante</strong></p>`.
- Para dejarte una nota que no se muestra en pantalla, usa `<!-- revisar el menú -->`.

## Títulos, texto y listas

Pega estos bloques dentro del `body`. Cambia el texto por lo que diga el enunciado.

```html
<h1>Mi currículum</h1>
<h2>Mis estudios</h2>
<p>Estudio <strong>DAM</strong> y me gusta el diseño web.</p>

<ul>
  <li>HTML</li>
  <li>CSS</li>
</ul>

<ol>
  <li>Crear los archivos.</li>
  <li>Probar la web.</li>
</ol>
```

`h1` es el título principal, `h2` abre apartados y `h3` abre subapartados. `p` crea un párrafo. `strong` marca algo importante y `em` le da énfasis. `ul` crea una lista con viñetas y `ol` la numera. Cada elemento de una lista va en un `li`. Para cambiar tamaño o color, usa CSS.

## Poner una imagen

1. Guarda una foto en la carpeta de la web. En `practicas → ejemplo` ya tienes `gorra.png` junto a `practica.html`.
2. Dentro del `body`, escribe la etiqueta donde quieras que salga la foto.
3. Cambia la ruta y la descripción por las de tu imagen.

```html
<img class="foto" src="gorra.png" alt="Gorra de la tienda" width="180">
```

| Parte | Para qué sirve |
|---|---|
| `img` | Muestra una imagen. |
| `src="gorra.png"` | Dice de qué archivo se carga. Si está en una subcarpeta llamada `imagenes`, escribe `src="imagenes/gorra.png"`. |
| `alt="Gorra de la tienda"` | Describe la imagen a quien usa lector de pantalla o cuando la imagen falla. Si es puramente decorativa, puedes dejar `alt=""`. |
| `width="180"` | Indica un ancho de 180 píxeles. En el atributo HTML escribe el número sin `px`. |
| `class="foto"` | Permite darle estilos desde el CSS. |

En el **CSS**, puedes evitar que una foto sobresalga y conservar sus proporciones:

```css
.foto {
  max-width: 100%;
  height: auto;
  border-radius: 12px;
}
```

Si no aparece, comprueba el nombre, las mayúsculas, la extensión y la carpeta. Por ejemplo, `gorra.png` y `gorra.jpg` son archivos distintos. Una imagen que está en las descargas de tu ordenador no viajará con la web si no la copias a la carpeta que entregas.

## Poner un enlace

El enlace se escribe con **`a`**. **`href`** dice dónde va y el texto entre `<a>` y `</a>` dice qué verá la persona.

### Ir a otra página de tu web

```html
<a href="ficha.html">Ver la ficha de la gorra</a>
```

Funciona si `ficha.html` está al lado del HTML desde el que enlazas. En la ficha puedes escribir `<a href="practica.html">Volver a la tienda</a>`.

### Saltar a un apartado en la misma página

```html
<a href="#contacto">Ir a contacto</a>

<section id="contacto">
  <h2>Contacto</h2>
  <p>De lunes a viernes.</p>
</section>
```

El `#` indica que buscas un ID. `href="#contacto"` y `id="contacto"` deben coincidir. Para abrir otra página y saltar a un apartado de esa página, junta los dos formatos, por ejemplo `href="practica.html#productos"`.

### Hacer un menú o una imagen clicable

```html
<nav aria-label="Menú principal">
  <a href="practica.html">Inicio</a>
  <a href="ficha.html">Ficha</a>
  <a href="practica.html#contacto">Contacto</a>
</nav>

<a href="ficha.html">
  <img src="gorra.png" alt="Ver la ficha de la gorra" width="180">
</a>
```

`nav` agrupa los enlaces del menú. Para que un enlace parezca un botón, añade una clase y dale estilo en CSS. Usa `a` si lleva a un sitio y `button` si ejecuta una acción, como enviar un formulario.

## Rutas de archivos

Lee la ruta desde el archivo donde la estás escribiendo. Este ejemplo tiene un nivel de carpetas:

```text
mi-web/
├── index.html
├── estilos.css
├── imagenes/
│   └── gorra.png
└── paginas/
    └── ficha.html
```

| Desde | Quieres abrir | Escribe |
|---|---|---|
| `index.html` | La imagen | `src="imagenes/gorra.png"` |
| `index.html` | La ficha | `href="paginas/ficha.html"` |
| `ficha.html` | El inicio | `href="../index.html"` |
| `ficha.html` | La imagen | `src="../imagenes/gorra.png"` |
| `ficha.html` | La hoja de estilos | `href="../estilos.css"` |

`../` sube una carpeta. Si la imagen se escribe en CSS como `background-image: url("imagenes/gorra.png");`, cuenta desde la carpeta donde está el CSS.

## Partes de una página

| El enunciado dice… | En el HTML escribes… |
|---|---|
| «Una cabecera» | `<header>…</header>`. Puede contener el nombre, el logo y el menú. |
| «Un menú» | `<nav>…</nav>` con varios enlaces `a`. |
| «El contenido principal» | `<main>…</main>`. Aquí van el título principal y los apartados. |
| «Una sección de productos» | `<section>…</section>` con un título y los productos. |
| «Cada producto en una tarjeta» | `<article class="tarjeta">…</article>`. La clase te permite pintar el recuadro en CSS. |
| «Agrupa las tarjetas» | `<div class="productos">…</div>`. En el CSS puedes aplicar Flexbox o Grid a este padre. |
| «Colorea solo una palabra» | Envuelve esa palabra en `<span class="destacado">…</span>` y ponle color con CSS. |
| «Un pie de página» | `<footer>…</footer>` después de `main`. |

Mira estas partes dentro de [la web de práctica](../practicas/ejemplo/practica.html), o abre el archivo como texto en VS Code para leer su código.

## Otros bloques de HTML

| Si piden… | Qué etiquetas usas | Dónde está el ejemplo |
|---|---|---|
| Una tabla de horarios o precios | `table` contiene la tabla, `tr` es una fila, `th` un encabezado y `td` una celda. | [Tabla HTML](recetas.md#html-básico) |
| Un formulario | `form` agrupa, `label` nombra, `input` recoge datos, `textarea` permite varias líneas y `button` envía. | [Formulario completo](crear.md#formularios) |
| Un desplegable, casillas o fechas | `select` con `option`, o `input` con `type="checkbox"`, `type="radio"` o `type="date"`. | [Más controles](recetas.md#formularios-y-controles) |
| Una foto con pie | `<figure><img src="gorra.png" alt="Gorra de la tienda"><figcaption>Gorra</figcaption></figure>` | [Imagen y ruta](#poner-una-imagen) |
| Audio o vídeo | `audio` o `video` con `controls`. Guarda el archivo multimedia en tu carpeta. | [Multimedia](recetas.md#html-avanzado) |

## Comprobación final

1. Cada archivo HTML arranca con `<!doctype html>`, tiene `head` y `body`, y carga el CSS correcto.
2. El nombre de la pestaña sale de `title`. El título de la página sale de `h1`.
3. Abre cada página desde el menú y prueba cómo volver.
4. Si hay una imagen, confirma que se ve y que su ruta apunta a un archivo que vas a entregar.
5. Estrecha la ventana y revisa cómo quedan el texto y las imágenes. Guarda la carpeta entera.
