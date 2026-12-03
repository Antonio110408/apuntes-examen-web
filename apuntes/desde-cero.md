# Tu primera web, paso a paso

[Volver al índice](../README.md) · [HTML desde cero](html-explicado.md) · [Qué hace cada cosa en CSS](css-explicado.md) · [Cómo corregir una web](corregir.md)

Vas a crear una tienda pequeña como la de tu ejercicio de posicionamiento. Cuando termines tendrás un menú, un título, un botón, tres recuadros y un footer. Puedes hacer todo con VS Code y el navegador, sin internet.

## Paso 1. Crea la carpeta y los archivos

1. Crea una carpeta llamada `mi-web` para practicar.
2. En VS Code pulsa **Archivo → Abrir carpeta** y selecciona `mi-web`.
3. En el explorador de VS Code pulsa **Nuevo archivo** y escribe `index.html`. Repite con `estilos.css`.
4. Comprueba que están uno al lado del otro. Usa esos nombres exactos.

```text
mi-web/
├── index.html
└── estilos.css
```

**HTML** dice qué hay en la página, por ejemplo «aquí hay un título». **CSS** dice cómo se ve, por ejemplo «ese título va centrado y en azul».

## Paso 2. Escribe el HTML mínimo

Pega esto en `index.html` y guarda con **Ctrl + S**.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Mi tienda</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <h1>Mi tienda</h1>
  <p>Bienvenido a mi primera web.</p>
</body>
</html>
```

| Línea | Para qué sirve |
|---|---|
| `<!doctype html>` | Hace que el navegador interprete la página como HTML moderno. |
| `<html lang="es">` | Abre el documento. `lang` indica el idioma del contenido. |
| `<head>` | Guarda la configuración de la página. |
| `charset="UTF-8"` | Permite leer bien la ñ, las tildes y otros caracteres. |
| `name="viewport"` | Hace que el ancho de la web siga el ancho real del móvil. |
| `<title>` | Es el nombre que ves en la pestaña del navegador. |
| `<link …>` | Carga el CSS. `href` apunta al archivo vecino `estilos.css`. |
| `<body>` | Contiene lo que se ve en la página. |
| `<h1>` y `<p>` | Título principal y párrafo. La barra en `</h1>` y `</p>` indica el cierre. |

Abre la carpeta `mi-web` en la aplicación **Archivos** y haz doble clic en `index.html`. Se abre en el navegador aunque no tengas Wi‑Fi. Debes ver el título y el párrafo. Después de cada cambio, guarda en VS Code y recarga el navegador con **Ctrl + R**.

## Paso 3. Haz que el CSS cambie algo visible

En `estilos.css` escribe:

```css
body {
  background-color: #edf2f7;
  color: #17243b;
  font-family: Arial, sans-serif;
}

h1 {
  color: #155e75;
  text-align: center;
}
```

- `body` selecciona el cuerpo. `background-color` pinta su fondo, `color` cambia el texto y `font-family` cambia la letra.
- `h1` selecciona el título. Su regla le da un color propio y lo centra.
- Las llaves agrupan los cambios. Cada declaración tiene **propiedad**, dos puntos, **valor** y punto y coma.

Guarda y recarga. Debes ver el título centrado. Si no cambia nada, revisa que `estilos.css` exista y que el nombre escrito en el `href` coincida.

## Paso 4. Separa la página en partes

Conserva el `head`. Sustituye el contenido que tenías **entre** `<body>` y `</body>` por esto:

```html
<header class="cabecera">
  <nav aria-label="Menú principal">
    <a href="#inicio">Inicio</a>
    <a href="#productos">Productos</a>
  </nav>
</header>

<main class="contenedor">
  <section id="inicio">
    <h1>Mi tienda</h1>
    <p>Bienvenido a mi primera web.</p>
  </section>

  <section id="productos">
    <h2>Productos</h2>
    <div class="productos">
      <article class="tarjeta">
        <h3>Camiseta</h3>
        <p>Precio: 12 €.</p>
      </article>
      <article class="tarjeta">
        <h3>Gorra</h3>
        <p>Precio: 10 €.</p>
      </article>
    </div>
  </section>
</main>

<footer class="pie">
  <p>Mi tienda</p>
</footer>
```

- `header` es la cabecera y `nav` reúne los enlaces. `a` crea un enlace. `href="#productos"` salta a la sección con `id="productos"`.
- `main` contiene la parte principal. `section` agrupa un tema. `article` sirve aquí para cada producto.
- `div` es una caja genérica. Aquí agrupa las tarjetas para colocarlas juntas con CSS.
- `footer` es el pie. `class="tarjeta"` permite dar el mismo estilo a varios productos.
- Si piden **otra página**, crea, por ejemplo, `contacte.html` en la misma carpeta. El enlace será `<a href="contacte.html">Contacto</a>`.

## Paso 5. Pinta un recuadro y coloca las tarjetas

Añade estas reglas **debajo** del CSS anterior. La clase del HTML y el nombre del CSS tienen que coincidir. En HTML escribes `class="tarjeta"`. En CSS escribes `.tarjeta`.

```css
.contenedor {
  max-width: 960px;
  margin: 0 auto;
  padding: 16px;
}

.tarjeta {
  box-sizing: border-box;
  background-color: white;
  padding: 16px;
  border: 1px solid #cad5e2;
  border-radius: 12px;
}

.productos {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
}

@media (min-width: 768px) {
  .productos {
    grid-template-columns: 1fr 1fr;
  }
}
```

1. **Centrar la página.** `max-width` pone un límite. `margin: 0 auto` reparte el espacio a ambos lados. `padding` deja aire dentro.
2. **Dibujar una tarjeta.** `background-color` pinta la caja. `padding` separa el texto del borde. `border` dibuja el borde. `border-radius` redondea. `box-sizing: border-box` hace que un ancho declarado incluya el borde y el relleno.
3. **Colocar las tarjetas.** `display: grid` convierte al padre en una cuadrícula. `1fr` crea una columna que usa el espacio disponible. `gap` separa las tarjetas.
4. **Cambiar según el tamaño de pantalla.** `@media (min-width: 768px)` aplica lo de dentro desde 768 píxeles de ancho. Dos `1fr` hacen dos columnas iguales. Estrecha y ensancha la ventana para comprobarlo.

## Paso 6. Añade lo que pida el ejercicio

| El enunciado pide… | Mira aquí |
|---|---|
| Una foto, una lista o un enlace | [Imagen](html-explicado.md#poner-una-imagen) · [Listas](html-explicado.md#títulos-texto-y-listas) · [Enlace](html-explicado.md#poner-un-enlace) |
| Colores, fondo, tamaño de texto o recuadros | [Texto y color](css-explicado.md#texto-y-color) · [Tamaño y espacio](css-explicado.md#tamaño-y-espacio) |
| Un menú fijo o una caja en la esquina | [Posición](css-explicado.md#posición) |
| Una fila, dos columnas o una versión móvil | [Flexbox y Grid](css-explicado.md#flexbox-y-grid) · [Responsive](css-explicado.md#responsive) |
| Un botón que cambia de color o una animación | [Estados y animaciones](css-explicado.md#estados-y-animaciones) |
| Un formulario, una tabla o una pestaña interactiva | [Recetas de clase](recetas.md) |

Para comparar con una solución terminada, abre `practicas → ejemplo` y abre `practica.html` en el navegador y `practica.css` en VS Code. El CSS está comentado. La práctica usa su propia hoja `practica.css`. En el ejercicio que acabas de hacer, el nombre es `estilos.css`.

## Practica con un enunciado

Cuando acabes esta primera web, sigue [la tienda guiada](../practicas/simulacro/simulacro-guiado.md). Verás cómo pasar de lo que pide el enunciado a los archivos, al código y a las comprobaciones. Luego prueba [las cuatro tareas del simulacro](../practicas/simulacro/simulacro.md).

## Pruebas cortas para repasar

1. **Crear una tienda.** Haz una cabecera, un título, dos productos y un footer. En móvil debe haber una tarjeta por fila. Pista: usa los pasos 4 y 5.
2. **Crear un currículum.** Haz `index.html` y `estudis.html`, enlázalos desde ambos menús y usa la misma hoja CSS. Añade una lista de estudios y un botón que cambie de color con `:hover`.
3. **Corregir una web sin estilos.** En tu copia de la tienda, cambia el `href` del CSS a un nombre incorrecto. Guarda y comprueba el fallo. Repara la ruta y verifica que el título vuelve a tener su color.
4. **Corregir unas columnas en móvil.** En tu copia, pon dos columnas fuera de la media query. Estrecha la ventana. Corrige el CSS para que vuelva a verse una columna en móvil y dos en escritorio.

Al terminar cada práctica, verifica **rutas, menú, tamaño móvil y textos del enunciado**. Si algo falla, [sigue la guía de corrección](corregir.md#empieza-aquí).
