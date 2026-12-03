# Corregir una web

[Volver al índice](../README.md)

Abre la página y reproduce el fallo. Con **F12 → Elementos**, selecciona el elemento y mira **Estilos** para ver qué reglas se aplican o aparecen tachadas. En **Red**, recarga para comprobar si llegan el CSS y las imágenes. Cambia una cosa cada vez, guarda y verifica en escritorio y móvil.

## Empieza aquí

- **La web se ve como texto sin colorear.** Abre el `index.html`. En el `head`, busca `<link rel="stylesheet" href="…">`. Compara el nombre con el archivo CSS en la carpeta. Por ejemplo, con `href="estilos.css"` y un archivo llamado `estil.css`, cambia el `href` a `estil.css`. Guarda y recarga.
- **Solo un recuadro está mal.** Busca su etiqueta en el HTML. Si dice `class="tarjeta"`, busca `.tarjeta` en el CSS. Una diferencia de una letra impide que se aplique. Si la clase coincide, haz clic derecho en el recuadro, pulsa **Inspeccionar** y revisa **Estilos**.
- **En móvil hay desplazamiento horizontal.** Estrecha la ventana y localiza lo que sobresale. Si ves `width: 1000px` en una caja, prueba `width: 100%; max-width: 1000px;`. Si hay varias columnas, aplica una sola en móvil. [Ejemplo explicado](css-explicado.md#responsive)

## Tabla de diagnóstico

| Síntoma | Qué comprobar | Arreglo habitual |
|---|---|---|
| No carga el CSS | `href`, nombre exacto, respuesta en Red | Enlazar la hoja correcta dentro de `<head>` |
| Falla una imagen | Ruta, extensión, mayúsculas | Corregir `src` y añadir `alt` |
| El menú da error | Archivo destino y carpeta | Corregir el `href` relativo |
| El título no sale en la página | Dónde está escrito | Añadir `<h1>` dentro del cuerpo |
| Un estilo sale tachado | Selector, especificidad y orden | Corregir selector u ordenar reglas |
| El recuadro se sale | Ancho más relleno, bordes o márgenes | Usar `box-sizing: border-box` y quitar anchos fijos innecesarios |
| La barra tapa el título | Barra con `position: fixed` | Reservar espacio arriba o ajustar el posicionamiento |
| Una etiqueta se va a la esquina de la pantalla | Elemento absoluto sin padre posicionado | Poner `position: relative` en el contenedor |
| Las columnas no caben en móvil | Viewport, anchos fijos y media queries | Usar una columna en pantallas estrechas |
| Pulsar la etiqueta no enfoca el campo | `for` y `id` diferentes | Hacer que coincidan |
| El cambio de color aparece de golpe | Dónde está `transition` | Declararla en la regla normal del elemento |
| No empieza una animación | Nombre, duración, clase y preferencias de movimiento | Hacer coincidir `animation-name` con `@keyframes` y usar una duración positiva |

## Correcciones de clase

### Currículum – cierre del head

En el `index.html` original aparece un segundo `<head>` antes de `<body>`. Debe cerrar la cabecera:

```html
<link rel="stylesheet" href="estils.css">
</head>
<body>
```

El navegador puede interpretar la estructura aunque el código esté mal. Revisa las etiquetas en el archivo fuente.

### Strata – dos hojas con nombres casi iguales

En el ZIP, `estil.css` contiene los estilos y `estils.css` está vacío. Si al montar otra página eliges por error la hoja vacía, el navegador puede cargarla correctamente sin mostrar estilos. Abre el archivo enlazado y comprueba su contenido:

```html
<link rel="stylesheet" href="assets/fonts/fonts.css">
<link rel="stylesheet" href="estil.css">
```

### Tienda – formulario en dos columnas

En `global.css`, `.contacte-grid` tiene dos columnas siempre. Para practicar una corrección móvil, pon una columna como regla base y aplica las dos columnas a partir del ancho que indique el ejercicio. [Código responsive](crear.md#responsive)

### Prueba final

- Abre las páginas desde el menú y comprueba las rutas.
- Confirma que cargan imágenes, fuentes y hojas CSS.
- Prueba los estados `hover` y la navegación con Tab.
- Reduce la ventana y comprueba que la cabecera no tapa el contenido.
- Comprueba que las etiquetas del formulario enfocan sus campos y que los campos obligatorios se validan.
