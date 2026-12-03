# CSS explicado desde cero

[Volver al índice](../README.md) · [Hacer una web paso a paso](desde-cero.md)

Si acabas de empezar, lee **Reglas** y **Tamaño y espacio** primero. Para buscar durante el examen, pulsa **Ctrl + F** y escribe lo que quieres hacer, como «borde», «centrar» o «esquina».

- [Reglas](#reglas)
- [Texto y color](#texto-y-color)
- [Tamaño y espacio](#tamaño-y-espacio)
- [Flexbox y Grid](#flexbox-y-grid)
- [Posición](#posición)
- [Responsive](#responsive)
- [Estados y animaciones](#estados-y-animaciones)
- [Cuando un estilo no funciona](#cuando-un-estilo-no-funciona)

## Reglas

Una regla es una instrucción que indica **a qué elemento** quieres cambiarle **qué cosa**.

```html
<p class="aviso" id="mensaje">Quedan dos camisetas.</p>
```

```css
.aviso {
  color: #155e75;
  font-size: 20px;
}
```

- **Selector** `.aviso` → Busca las etiquetas que tengan `class="aviso"`. El punto significa «clase».
- **Propiedad** `color` → Qué cosa cambias. En este caso, el color del texto.
- **Valor** `#155e75` → Qué eliges para esa propiedad. En este caso, un azul.
- **Declaración** `color: #155e75;` → La instrucción completa. Termínala con punto y coma.

| Si escribes… | Seleccionas… |
|---|---|
| `p` | Todos los párrafos. |
| `.aviso` | Todos los elementos con clase `aviso`. |
| `#mensaje` | El elemento con ID `mensaje`. Evita repetir el ID en la página. |
| `.tarjeta p` | Los párrafos que estén dentro de una tarjeta. |
| `.tarjeta > p` | Los párrafos que sean hijos directos. |
| `h2, h3` | Tanto los `h2` como los `h3`. |
| `a:hover` | Un enlace mientras tiene el ratón encima. |
| `li:first-child`, `li:nth-child(2)` | Un `li` que sea el primer hijo o el segundo hijo, respectivamente. |
| `h2::before` | Una parte generada antes del texto. Usa `content: "◆ ";` para que aparezca. |

Si dos reglas quieren cambiar lo mismo, un ID suele pesar más que una clase y una clase más que una etiqueta. Entre reglas del mismo peso con las mismas condiciones, gana la que está más abajo. Algunas propiedades de texto, como `color`, se heredan del padre mientras no pongas una regla propia.

**Prueba.** Pon `p { color: red; }` y `.aviso { color: blue; }`. Tu aviso queda azul. Quita la clase del HTML y queda rojo.

## Texto y color

| Quieres… | Escribe… | Qué cambia |
|---|---|---|
| Texto azul | `color: #155e75;` | Color del texto. |
| Fondo claro | `background-color: #edf2f7;` | Color detrás del contenido. |
| Letra más grande | `font-size: 24px;` | Tamaño de letra. |
| Cambiar la fuente | `font-family: Arial, sans-serif;` | Intenta usar Arial y luego una alternativa del sistema. |
| Texto más grueso | `font-weight: 700;` | Grosor de letra. |
| Más aire entre líneas | `line-height: 1.5;` | Altura de línea proporcional a la letra. |
| Centrar un título | `text-align: center;` | Centra el contenido de texto dentro de su caja. |
| Subrayar o quitar subrayado | `text-decoration: underline;` o `text-decoration: none;` | Decoración del texto. Conserva alguna señal visual en los enlaces. |

**En el examen:** «fondo del recuadro» va en `.tarjeta`, «fondo de toda la web» suele ir en `body` y «color del título» va en `h1` o en la clase del título.

## Tamaño y espacio

Imagina un recuadro con texto. Desde dentro hacia fuera tienes **contenido → padding → borde → margin**.

| Propiedad | Para qué sirve | Ejemplo |
|---|---|---|
| `width` y `height` | Fijan ancho y alto. Para texto que puede crecer, evita fijar el alto. | `width: 100%;` |
| `max-width` | Evita que la caja supere cierto ancho. | `max-width: 960px;` |
| `min-height` | Da una altura mínima y deja crecer el contenido. | `min-height: 220px;` |
| `padding` | Espacio **dentro** de la caja. | `padding: 16px;` |
| `border` | Línea alrededor de la caja. Pon grosor, estilo y color. | `border: 1px solid #ccc;` |
| `border-radius` | Redondea las esquinas. | `border-radius: 12px;` |
| `margin` | Espacio **fuera** de la caja. | `margin-top: 16px;` |
| `box-sizing` | Con `border-box`, el ancho declarado incluye relleno y borde. | `box-sizing: border-box;` |
| `box-shadow` | Dibuja una sombra que no ocupa espacio. | `box-shadow: 0 4px 12px #0002;` |
| `object-fit` | Decide cómo encaja una imagen en una caja con ancho y alto definidos. `contain` la muestra entera. `cover` llena la caja y puede recortarla. | `object-fit: cover;` |

`padding: 10px 20px;` significa 10 arriba y abajo, 20 izquierda y derecha. Cuatro valores van en orden **arriba, derecha, abajo, izquierda**. En la práctica, el primer valor de `padding: 2.25rem 1rem 1rem;` deja espacio encima del título para la etiqueta. Con tres valores, el segundo se aplica a ambos lados.

**Centrar la caja:** `max-width: 960px; margin: 0 auto;`. **Centrar el texto dentro:** `text-align: center;`. Para separar cajas que están en Flexbox o Grid, pon `gap` en el padre.

## Flexbox y Grid

Primero busca el **padre** de lo que quieres mover. Si quieres mover tres tarjetas, pon la regla en el contenedor que las envuelve.

**Flexbox** sirve para distribuir elementos en una fila o columna. Se usa, por ejemplo, en el menú.

```css
.menu {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 16px;
  flex-wrap: wrap;
}
```

Con la dirección normal, los elementos van en fila. `justify-content` decide cómo se reparten a lo largo de la fila. `align-items` decide cómo se alinean en vertical. Con `flex-direction: column` esos ejes se invierten. `flex-wrap: wrap` permite que bajen a otra fila.

**Grid** sirve para organizar filas y columnas. Se usa, por ejemplo, en un catálogo.

```css
.productos {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
}
```

`repeat(3, …)` repite tres columnas. `1fr` reparte el espacio disponible. `minmax(0, 1fr)` deja que la columna pueda encoger y ayuda a mantenerlas del mismo tamaño. En móvil puedes arrancar con `grid-template-columns: 1fr;` y pasar a tres dentro de una media query.

## Posición

| Valor | Qué verás | Para qué usarlo |
|---|---|---|
| `static` | Posición normal. | El texto y las cajas siguen el orden del HTML. |
| `relative` | La caja conserva su sitio y puede servir de referencia. | Hacer que una etiqueta absoluta se ubique dentro de su tarjeta. |
| `absolute` | La caja sale del flujo y se ubica respecto a su ancestro posicionado más cercano. | Poner «Nuevo» arriba a la derecha de una tarjeta. |
| `fixed` | Queda fija normalmente respecto a la ventana. Sale del flujo. | Mantener el menú visible. Deja espacio para que no tape el título. |
| `sticky` | La caja conserva su sitio y se pega a un borde mientras haces scroll, dentro de su contenedor. | Cabecera que se queda arriba con `top: 0;`. |

```css
.tarjeta { position: relative; }
.etiqueta { position: absolute; top: 8px; right: 12px; }
```

Pon `.etiqueta` **dentro** de `.tarjeta` en el HTML. `top` indica la distancia desde arriba y `right` desde la derecha. Si se superponen cajas, `z-index` ayuda a decidir cuál va delante dentro de su contexto de apilamiento. Un elemento absoluto puede tapar el contenido, así que reserva espacio con `padding` o cambia su posición.

## Responsive

Significa que la página se adapta al tamaño disponible. Estos son los pasos:

1. Pon `<meta name="viewport" content="width=device-width, initial-scale=1">` en el `head`.
2. Empieza por una columna y medidas que se adapten. Por ejemplo, `width: 100%; max-width: 960px;`.
3. Cambia las reglas que necesites cuando haya espacio suficiente. Por ejemplo, desde `768px`.

```css
.productos { display: grid; grid-template-columns: 1fr; }

@media (min-width: 768px) {
  .productos { grid-template-columns: 1fr 1fr; }
}
```

**Unidades.** `px` sirve para medidas como bordes. `%` toma como referencia un tamaño que depende de la propiedad. `rem` toma como referencia el tamaño de letra raíz, normalmente `16px` si conservas el valor por defecto. `1fr` se usa para repartir espacio en Grid.

## Estados y animaciones

**Pasar el ratón.** `:hover` cambia una regla mientras tienes el puntero encima. `:focus-visible` permite ver también el cambio cuando llegas con Tab. `transition` suaviza el cambio. Ponla en la regla base para animar la ida y la vuelta.

```css
.boton {
  background-color: #155e75;
  transition: background-color 200ms ease, transform 200ms ease;
}

.boton:hover,
.boton:focus-visible {
  background-color: #104457;
  transform: translateY(-2px);
}
```

- `200ms` es la duración. `ease` suaviza la velocidad.
- `translateY(-2px)` sube el botón 2 píxeles visualmente.
- `opacity: 0` vuelve invisible el elemento. `opacity: 1` lo hace visible.

**Mover algo al cargar.** `@keyframes` dice cómo empieza y acaba una animación. `animation` se la asigna a un elemento.

```css
@keyframes aparecer {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

.entrada {
  animation: aparecer 400ms ease-out both;
}

@media (prefers-reduced-motion: reduce) {
  .entrada { animation: none; }
}
```

Añade `class="entrada"` al elemento que quieras animar. `aparecer` debe coincidir con el nombre de los fotogramas. `both` conserva los valores del primer y último fotograma en las fases correspondientes. Si el usuario tiene activado reducir movimiento, la última regla desactiva la animación.

## Cuando un estilo no funciona

1. **¿Falla toda la web?** Guarda y revisa el nombre del archivo en `href`.
2. **¿Falla solo una caja?** Comprueba el nombre de su clase, el punto delante del selector y las llaves.
3. **¿El CSS está escrito pero el resultado es distinto?** Haz clic con el botón derecho en esa parte de la web y pulsa **Inspeccionar**. Mira **Estilos**. Una regla tachada suele indicar que otra regla gana o que la declaración se ha desactivado.
4. **¿Solo falla en móvil?** Estrecha la ventana y mira si se aplica la media query. Comprueba los anchos fijos y las columnas.
5. Cambia una cosa, guarda, recarga y mira si se arregló. [Más fallos y ejemplos](corregir.md)
