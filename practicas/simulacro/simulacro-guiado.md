# Crear una tienda a partir del enunciado

[Volver al simulacro](simulacro.md) · [Volver al índice](../../README.md)

> Crea una tienda con cabecera, menú y pie de página. Añade tres productos en recuadros. La gorra debe llevar una foto y un enlace a su ficha. En móvil debe verse un producto por fila. A partir de 768 px deben verse tres.

Haz esta práctica en una carpeta nueva llamada `tienda-examen`. Abre la carpeta en VS Code. Al final podrás comparar con [la tienda de ejemplo](../ejemplo/practica.html).

## 1. Decide qué archivos necesitas

El enlace a la ficha te dice que necesitas **dos páginas**. Los colores y columnas piden **una hoja de estilos**. La foto necesita **su propio archivo**.

```text
tienda-examen/
├── index.html
├── ficha.html
├── estilos.css
└── gorra.png
```

Crea los archivos de texto desde el explorador de VS Code. Copia `gorra.png` desde `practicas → ejemplo` a `tienda-examen`.

## 2. Pon el principio de cada página

Copia la [plantilla HTML](../../apuntes/html-explicado.md#plantilla-para-copiar) en **los dos** archivos HTML. Mantén `href="estilos.css"` en ambos. En `index.html` pon `<title>Mi tienda</title>`. En `ficha.html` pon `<title>Ficha de la gorra</title>`.

Para comprobar la conexión, escribe `body { background-color: #edf2f7; }` en `estilos.css`. Guarda los tres archivos y abre `index.html` con doble clic desde Archivos. El fondo debe verse gris claro. Si sigue blanco, revisa el nombre del CSS antes de continuar.

## 3. Escribe la estructura de la tienda

En `index.html`, cambia solo lo que está entre `<body>` y `</body>`:

```html
<header class="cabecera">
  <nav aria-label="Menú principal">
    <a href="index.html">Inicio</a>
    <a href="#productos">Productos</a>
  </nav>
</header>
<main>
  <h1>Mi tienda</h1>
  <section id="productos">
    <h2>Productos</h2>
    <div class="productos">
      <article class="tarjeta">
        <h3>Camiseta</h3>
        <p>12 €</p>
      </article>
      <article class="tarjeta">
        <h3>Sudadera</h3>
        <p>24 €</p>
      </article>
      <article class="tarjeta">
        <h3>Gorra</h3>
        <img src="gorra.png" alt="Gorra de la tienda" width="160">
        <p><a href="ficha.html">Ver ficha de la gorra</a></p>
      </article>
    </div>
  </section>
</main>
<footer class="pie">Mi tienda</footer>
```

`#productos` lleva al elemento con `id="productos"`. El `div` con clase `productos` agrupa los tres artículos. Cada artículo tiene la misma clase `tarjeta`, lo que permite darles el mismo estilo con una sola regla. Guarda y recarga. Debes ver los nombres y la foto.

## 4. Completa la segunda página

En `ficha.html`, cambia lo que está entre las etiquetas de `body`:

```html
<header class="cabecera">
  <nav aria-label="Menú principal">
    <a href="index.html">Inicio</a>
    <a href="index.html#productos">Productos</a>
  </nav>
</header>
<main>
  <h1>Ficha de la gorra</h1>
  <img src="gorra.png" alt="Gorra de la tienda" width="160">
  <p>Gorra ajustable. Precio: 10 €.</p>
  <a href="index.html#productos">Volver a productos</a>
</main>
<footer class="pie">Mi tienda</footer>
```

Prueba **Ver ficha de la gorra** y después **Volver a productos**. Si abre una página de error, compara el nombre que pusiste en el enlace con el del archivo.

## 5. Pinta las cajas con CSS

Sustituye el CSS de prueba en `estilos.css` por este bloque. Después de guardarlo, las cajas deben verse blancas, con borde y con espacio por dentro.

```css
body {
  margin: 0;
  background-color: #edf2f7;
  font-family: Arial, sans-serif;
}

.cabecera, .pie {
  padding: 1rem;
  background-color: #17243b;
  color: white;
}

.cabecera a {
  color: white;
  margin-right: 1rem;
}

main {
  max-width: 62rem;
  margin: 0 auto;
  padding: 1rem;
}

.tarjeta {
  background-color: white;
  padding: 1rem;
  border: 1px solid #cad5e2;
  border-radius: .75rem;
}

img {
  max-width: 100%;
  height: auto;
}
```

- `.cabecera, .pie` aplica el mismo fondo a cabecera y pie. `.cabecera a` cambia solo los enlaces de dentro de la cabecera.
- `max-width` limita el ancho de `main`. El valor `auto` de `margin: 0 auto` centra ese bloque si sobra espacio.
- `padding` deja espacio dentro de la caja. `border` dibuja la línea y `border-radius` redondea las esquinas.
- `max-width: 100%` hace que la foto no sea más ancha que su caja. `height: auto` evita que se deforme.

## 6. Coloca las tres tarjetas

Añade esto **al final** de `estilos.css`:

```css
.productos {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .productos {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

**¿Dónde va `display: grid`?** En `.productos`, que es el padre. Sus hijos, las tarjetas, se colocan en la cuadrícula. `1fr` reparte el espacio disponible. `gap` separa las cajas. La media query cambia el número de columnas desde 768 píxeles.

## 7. Comprueba el enunciado

| Lo que pedían | Cómo lo compruebas |
|---|---|
| Cabecera, menú y pie | Se ven al abrir ambas páginas. |
| Tres recuadros | Aparecen una camiseta, una sudadera y una gorra. |
| Foto y enlace | Se ve la foto y puedes ir a la ficha y volver. |
| Una columna en móvil | Prueba unos 375 px. Las tarjetas bajan una debajo de otra. |
| Tres columnas en escritorio | Prueba desde 768 px. Las tres tarjetas caben en una fila. |

Si tu web pasa las comprobaciones, ya tienes una solución completa. Prueba a cambiar textos y colores manteniendo las clases y rutas que funcionan. [Continúa con la tarea 2](simulacro.md#tarea-2-crear-una-web-para-un-taller).
