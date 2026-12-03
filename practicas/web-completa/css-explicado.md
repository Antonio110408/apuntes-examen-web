# Web completa de ejemplo

[Volver al índice](../../README.md) · [Repasar CSS desde cero](../../apuntes/css-explicado.md)

Abre **`practicas → web-completa`** en Archivos y haz doble clic en `index.html`. Abre `estilos.css` en VS Code para ver los comentarios junto al código. Puedes usar esta carpeta entera como una web aparte, sin conexión.

| Archivo | Qué contiene |
|---|---|
| `index.html` | La cabecera, el menú, la presentación, las tarjetas, el formulario y el pie. |
| `estilos.css` | Los estilos que comparten las dos páginas. |
| `gorra.png` | La foto local incluida en el ejemplo. |
| `confirmacion.html` | La página que abre el formulario cuando eliges un turno. La demostración no guarda reservas. |

Para encontrar una línea, abre `estilos.css`, pulsa **Ctrl + F** y busca el selector. Por ejemplo, **`.tarjeta`** selecciona las etiquetas que tienen `class="tarjeta"`. Dentro de las llaves, **`padding: 1.25rem;`** significa que `padding` es la propiedad y `1.25rem` es el valor.

## Reglas explicadas

### Colores y estilo general

**`:root`**

- **`--papel: #f7f4eb;`** Guarda el color crema del fondo general.
- **`--tinta: #242a23;`** Guarda el color oscuro para el texto y el pie.
- **`--verde: #294d35;`** Guarda el color principal del menú y los botones.
- **`--verde-oscuro: #1d3826;`** Guarda el color del botón cuando interactúas.
- **`--borde: #d3d8c8;`** Guarda el color suave de los bordes.

**`*`**

- **`box-sizing: border-box;`** Hace que el ancho declarado incluya el relleno y el borde.

**`body`**

- **`margin: 0;`** Quita el hueco que el navegador pone alrededor de la página.
- **`background-color: var(--papel);`** Pinta el fondo con el color crema guardado arriba.
- **`color: var(--tinta);`** Define el color de texto que se hereda en toda la página.
- **`font-family: Arial, sans-serif;`** Usa Arial si está disponible y una fuente del sistema como alternativa.
- **`line-height: 1.55;`** Da a cada línea una altura de 1,55 veces el tamaño de letra.

**`h1, h2, h3, p`**

- **`margin: 0 0 .75rem;`** Quita los márgenes de arriba y de los lados y deja espacio por debajo.

**`h1`**

- **`font-size: clamp(2.2rem, 6vw, 4.5rem);`** Aumenta el tamaño con la ventana, entre un mínimo y un máximo.
- **`line-height: 1.05;`** Deja juntas las líneas cuando el título ocupa más de una.

### Cabecera, menú y pie

**`.contenedor`**

- **`width: min(100% - 2rem, 70rem);`** Deja un margen lateral y limita la anchura en pantallas grandes.
- **`margin-inline: auto;`** Reparte el espacio sobrante a ambos lados para centrar la caja.

**`.cabecera`**

- **`background-color: var(--verde);`** Pinta la franja del menú de verde.
- **`color: white;`** Pone el texto de la cabecera en blanco.

**`.barra, .menu`**

- **`display: flex;`** Distribuye los elementos hijos en una fila.
- **`flex-wrap: wrap;`** Permite que los elementos bajen de línea cuando no caben.
- **`gap: .75rem;`** Separa los elementos en ambos ejes.
- **`align-items: center;`** Centra los elementos en vertical dentro de la fila.

**`.barra`**

- **`justify-content: space-between;`** Separa el primer y el último elemento hacia los extremos.
- **`padding-block: 1rem;`** Añade relleno arriba y abajo.

**`.marca`**

- **`font-size: 1.25rem;`** Hace que el nombre del taller destaque en la cabecera.
- **`font-weight: 700;`** Pone el nombre del taller en negrita.

**`.cabecera a, .pie a`**

- **`color: inherit;`** Usa el color del contenedor para que los enlaces se lean en el fondo oscuro.
- **`text-underline-offset: .2em;`** Separa un poco el subrayado de las letras.

**`.pie`**

- **`padding-block: 1rem;`** Añade relleno vertical al pie.
- **`background-color: var(--tinta);`** Pinta el fondo del pie de color oscuro.
- **`color: white;`** Da contraste al texto y a los enlaces.

### Presentación, foto y tarjetas

**`.hero, .actividades, .reserva`**

- **`display: grid;`** Crea una cuadrícula que comienza con una sola columna.
- **`gap: 1rem;`** Separa las partes de cada cuadrícula.

**`.hero`**

- **`padding-block: 2rem;`** Deja espacio por encima y por debajo de la presentación.
- **`align-items: center;`** Alinea en vertical el texto y la foto cuando quedan en la misma fila.

**`.foto`**

- **`margin: 0;`** Quita el margen que el navegador aplica a la etiqueta figure.
- **`overflow: hidden;`** Recorta la imagen si sobresale por las esquinas redondeadas.
- **`border: 1px solid var(--borde);`** Dibuja un borde fino y continuo alrededor de la foto y su pie.
- **`border-radius: 1rem;`** Redondea las esquinas de la caja.
- **`background-color: white;`** Pinta de blanco el fondo del pie de foto.

**`.foto img`**

- **`display: block;`** Coloca la imagen en su propia línea y evita el hueco de la línea de texto.
- **`width: 100%;`** Hace que ocupe todo el ancho de su caja.
- **`height: auto;`** Mantiene las proporciones al cambiar de ancho.

**`.foto figcaption`**

- **`padding: .65rem 1rem;`** Separa el pie de foto de los bordes de la caja.
- **`font-size: .9rem;`** Hace el texto del pie ligeramente más pequeño.

**`.bloque`**

- **`margin-block: 2rem;`** Separa este apartado de los bloques de arriba y abajo.

**`.tarjeta, .reserva`**

- **`padding: 1.25rem;`** Deja espacio entre el texto y el borde de la caja.
- **`border: 1px solid var(--borde);`** Dibuja una línea fina para delimitar cada caja.
- **`border-radius: .85rem;`** Redondea las esquinas de las cajas.
- **`background-color: white;`** Diferencia las cajas del fondo general crema.

### Formulario y botones

**`.formulario`**

- **`display: grid;`** Coloca la etiqueta, el desplegable y el botón en filas.
- **`gap: .5rem;`** Separa los controles del formulario.
- **`align-content: start;`** Agrupa los controles al principio si sobra altura.

**`.formulario select, .boton`**

- **`padding: .7rem 1rem;`** Deja espacio interno y aumenta la zona donde se puede pulsar.
- **`border: 1px solid var(--verde);`** Pone un borde verde en controles y botones.
- **`border-radius: .5rem;`** Redondea las esquinas de los controles.
- **`font: inherit;`** Usa el mismo tamaño y tipo de letra que el resto de la página.

**`.boton`**

- **`display: inline-block;`** Hace que un enlace se pueda dibujar como una caja sin ocupar toda la línea.
- **`background-color: var(--verde);`** Pinta el botón de verde.
- **`color: white;`** Pone el texto del botón en blanco.
- **`text-decoration: none;`** Quita el subrayado cuando el botón es un enlace.
- **`cursor: pointer;`** Muestra la mano al pasar el ratón.
- **`transition: background-color 200ms ease;`** Suaviza el cambio de fondo durante dos décimas de segundo.

**`.boton:hover, .boton:focus-visible`**

- **`background-color: var(--verde-oscuro);`** Oscurece el botón con el ratón o cuando llegas con Tab.

**`:focus-visible`**

- **`outline: 2px solid var(--verde);`** Dibuja un contorno verde visible sobre los fondos claros.
- **`outline-offset: 3px;`** Aleja el contorno del borde para que se distinga mejor.

**`.cabecera :focus-visible, .pie :focus-visible`**

- **`outline-color: white;`** Cambia el contorno a blanco para que se vea en la cabecera y el pie oscuros.

### Cambios según la pantalla o las preferencias

**`@media (min-width: 768px)`**

**`.hero, .reserva`**

- **`grid-template-columns: repeat(2, minmax(0, 1fr));`** Desde 768 píxeles, divide la presentación y la reserva en dos columnas iguales.

**`.actividades`**

- **`grid-template-columns: repeat(3, minmax(0, 1fr));`** Desde 768 píxeles, coloca las tres tarjetas en la misma fila.

**`@media (prefers-reduced-motion: reduce)`**

**`.boton`**

- **`transition: none;`** Aplica el cambio de color al instante si está activada la opción de reducir movimiento.

## Prueba tres cambios

Hazlos en una copia de la carpeta. Guarda con **Ctrl + S** y recarga el navegador con **Ctrl + R**.

1. **Cambia el color principal.** En `:root`, cambia `--verde` a `#284b70`. Fíjate en qué partes cambian a la vez.
2. **Cambia el espacio dentro de las tarjetas.** En `.tarjeta, .reserva`, cambia `padding` de `1.25rem` a `2rem`. Observa la distancia entre el texto y su borde.
3. **Cambia el número de columnas.** En el bloque de escritorio, cambia `repeat(3, …)` por `repeat(2, …)` en `.actividades`. Ensancha y estrecha la ventana para ver cuándo se aplica.
