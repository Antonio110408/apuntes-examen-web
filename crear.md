# Crear una web

[Volver al índice](README.md)

## Plantilla HTML

**Archivo `index.html`.** Cambia los nombres de archivos por los del enunciado. Si el enunciado usa tres páginas como el currículum o la tienda, repite el menú en las tres.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi web</title>
  <link rel="stylesheet" href="estil.css">
</head>
<body>
  <header>
    <nav aria-label="Menú principal">
      <a href="index.html">Inicio</a>
      <a href="productes.html">Productos</a>
      <a href="contacte.html">Contacto</a>
    </nav>
  </header>

  <main>
    <section class="hero">
      <h1>Título de la página</h1>
      <p>Texto de presentación.</p>
    </section>
  </main>

  <footer class="peu">
    <p>Mi web</p>
  </footer>
</body>
</html>
```

**Archivo `estil.css`.** El ejercicio de **posiciones** usa `global.css` y el **currículum** usa `estils.css`. Pon el nombre real en `href`.

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  color: #111;
  background-color: #eee;
}

main {
  max-width: 1100px;
  margin: 0 auto;
  padding: 20px;
}

nav,
.peu {
  background-color: #111;
  color: white;
  padding: 15px;
  text-align: center;
}

nav a {
  color: inherit;
  margin: 0 8px;
}
```

## Contenido HTML

**Fuente:** currículum y teoría HTML. `<title>` se ve en la pestaña. `<h1>` se ve dentro de la página. Usa `<h2>` para apartados y `<p>` para párrafos.

```html
<h1>Mi currículum</h1>
<h2>Mis estudios</h2>
<p>Estoy estudiando <strong>DAM</strong>.</p>
<img src="imagenes/foto.jpg" alt="Retrato del estudiante" width="200">
<a href="estudis.html">Ver estudios</a>

<ul>
  <li>Trabajo en equipo</li>
  <li>Diseño web</li>
</ul>

<ol>
  <li>Crear el HTML</li>
  <li>Enlazar el CSS</li>
</ol>
```

Si estás en `index.html` y la imagen se guarda dentro de `imagenes`, usa `imagenes/foto.jpg`. Si estás en una página dentro de otra carpeta y necesitas subir un nivel, la ruta empieza por `../`. Comprueba las mayúsculas.

## Selectores y estilos

**Fuente:** `estils.css` del currículum y CSS básico del profesor.

```css
h1 { color: #1e3a5f; font-size: 2rem; }
.hero { background-color: white; }
#presentacion { text-align: center; }
.menu a { text-decoration: none; }
.menu > a { margin-inline: 8px; }
.menu a:hover,
.menu a:focus-visible { color: #e74c3c; }
li:first-child { font-weight: bold; }
h2::before { content: "◆ "; }
```

- `h1` selecciona etiquetas. `.hero` selecciona `class="hero"`. `#presentacion` selecciona `id="presentacion"`. Usa cada ID una sola vez por página.
- `.menu a` selecciona enlaces descendientes. `.menu > a` selecciona solo sus hijos directos.
- `color` cambia el texto, `background-color` el fondo y `border-color` el borde. Para un borde visible, dale también grosor y estilo.
- En Strata, `assets/fonts/fonts.css` contiene las declaraciones `@font-face`. Comprueba la ruta del CSS, la ruta del archivo de fuente relativa a ese CSS y el nombre de `font-family`.

## Recuadros

**Fuente:** tarjetas de la tienda y de Strata. Pon la clase al elemento en HTML.

```html
<article class="tarjeta">
  <h2>Camiseta</h2>
  <p>Descripción del producto.</p>
</article>
```

```css
.tarjeta {
  box-sizing: border-box;
  width: 100%;
  max-width: 320px;
  margin: 16px auto;
  padding: 20px;
  background-color: white;
  border: 1px solid #ccc;
  border-radius: 14px;
}
```

`padding` es espacio interior. `margin` es espacio exterior. Con `box-sizing: border-box`, el ancho declarado incluye relleno y borde. `margin: 16px auto` centra la caja si sobra ancho. Para centrar el texto dentro, usa `text-align: center`.

## Posicionamiento

**Menú fijo**, basado en `global.css` de la tienda:

```css
nav {
  position: fixed;
  inset: 0 0 auto;
  padding: 15px;
  background-color: #111;
  z-index: 10;
}

main {
  padding-top: 85px;
}
```

El menú fijo sale del flujo. Aumenta el espacio superior si el menú pasa a dos líneas. Para una barra que conserva su espacio y se pega arriba al hacer scroll, prueba `position: sticky; top: 0;`. Revisa si algún contenedor padre tiene `overflow` y si hay espacio para desplazarse.

**Etiqueta en la esquina**, adaptada de la teoría de posicionamiento:

```css
.tarjeta { position: relative; }
.etiqueta {
  position: absolute;
  top: 8px;
  right: 8px;
}
```

Pon `<span class="etiqueta">Nuevo</span>` dentro de `.tarjeta`. `relative` coloca la referencia para el hijo absoluto. Reserva espacio si la etiqueta tapa el texto. `z-index` ordena capas dentro de su contexto de apilamiento.

## Flexbox y Grid

**Fila de productos**, basada en `productes.html` y `global.css`. Envuelve varias tarjetas en `<section class="productos">`.

```css
.productos {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}

.productos .tarjeta {
  flex: 1 1 250px;
  min-width: 0;
  max-width: none;
  margin: 0;
}

.tarjeta img {
  width: 100%;
  height: 250px;
  object-fit: contain;
}
```

En una fila Flexbox, `justify-content` reparte en horizontal y `align-items` alinea en vertical. Con `flex-direction: column` cambian los ejes. `object-fit: contain` enseña la imagen completa. `cover` llena el área y puede recortarla.

**Dos columnas**, adaptado de `.contacte-grid`:

```css
.contacte-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 25px;
}
```

## Responsive

**Fuente:** móviles del profesor y media queries de Strata. Añade el `meta viewport` de la plantilla. Para el contacto de la tienda puedes partir de una columna y usar dos cuando haya espacio:

```css
.contacte-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 25px;
}

@media (min-width: 768px) {
  .contacte-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}
```

Usa el ancho que pida el ejercicio. En Strata hay reglas a partir de `768px` y `1024px`. Prueba la página en las herramientas del navegador alrededor de esos puntos y comprueba que puedes leerla sin scroll horizontal.

## Formularios

**Fuente:** `contacte.html` de la tienda y el tema de formularios. `for` apunta al `id`. `name` identifica el campo cuando se envía. `required` exige que se rellene. Si el ejercicio pide enviar datos, usa el destino y el método del enunciado.

```html
<form>
  <label for="nom">Nombre</label>
  <input id="nom" name="nom" type="text" required>

  <label for="email">Correo</label>
  <input id="email" name="email" type="email" required>

  <label for="missatge">Mensaje</label>
  <textarea id="missatge" name="missatge" rows="4" required></textarea>

  <button type="submit">Enviar</button>
</form>
```

```css
form { display: grid; gap: 8px; }
input, textarea { width: 100%; padding: 8px; box-sizing: border-box; }
```

## Transiciones y animaciones

**Transición al pasar el ratón**, basada en el botón de Strata. Declara `transition` en la regla base para que también se anime al salir del botón.

```css
.hero-boto {
  display: inline-block;
  padding: 12px 20px;
  background-color: #263d75;
  color: white;
  border-radius: 20px;
  transition: background-color 200ms ease, transform 200ms ease;
}

.hero-boto:hover,
.hero-boto:focus-visible {
  background-color: #405da1;
  transform: translateY(-2px);
}
```

**Animación al cargar**, adaptada del tema de `@keyframes` del profesor. Añade `entrada` a la clase del elemento que quieras animar.

```css
@keyframes aparecer {
  from { opacity: 0; transform: translateY(12px); }
  to { opacity: 1; transform: translateY(0); }
}

.entrada {
  animation: aparecer 450ms ease-out both;
}

@media (prefers-reduced-motion: reduce) {
  .entrada { animation: none; }
  .hero-boto { transition: none; }
}
```

El gráfico 3D de Strata usa los scripts locales. Si el enunciado pide ese gráfico, usa el [orden y la estructura indicados por el profesor](https://github.com/optimisme/DAM-LlenguatgeMarques/blob/main/02-Web/09-Exercici-Strata.md).
