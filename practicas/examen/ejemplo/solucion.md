# Solución del examen de ejemplo

[Volver a la carpeta](README.md) · [Volver al enunciado](enunciado.md) · [Cómo puntúa el profe](../../../apuntes/examen-rubrica.md#cómo-se-puntúa)

Abre `index.html` desde Archivos para navegar por las soluciones. Abre los mismos archivos en VS Code para ver cómo están escritos.

## RA1. Corrección de HTML

| En `ra1-para-corregir.html` | En `ra1-corregido.html` | Por qué |
|---|---|---|
| `<!DOCTYP html>` | `<!DOCTYPE html>` | El doctype se escribe al principio para que el navegador use HTML moderno. |
| Falta el título en `head` | `<title>Deportes y federaciones</title>` | Es el nombre visible en la pestaña. |
| `<p><strong>…</p></strong>` | `<p><strong>…</strong></p>` | Cierra primero la etiqueta interior. |
| `<img …></img>` | `<img …>` | La etiqueta `img` no tiene cierre. |
| El `href` de la federación empieza por el dominio | El `href` empieza por `https://` | El protocolo indica que es una dirección externa. |
| `href="equip.html"` y `href="#contacte"` | Se mantienen igual | Un enlace a un archivo local y un salto por ID ya usan la forma correcta. |

## RA2. Deportes con Flexbox

- **`equip.html`** agrupa las tarjetas en `.equips`. En el CSS, **`display: flex`** en el contenedor ordena sus hijos y **`flex-wrap: wrap`** les permite bajar de línea. Cada tarjeta usa el 100 % del ancho en móvil. Desde 768 px, **`flex-basis`** usa un tercio del espacio después de descontar los huecos.
- **`fitxes.html`** pone dos cosas dentro de cada `.fitxa`: un `img` y un `div` con el nombre y los demás datos. **`flex-direction: column`** pone la foto encima. **`flex-direction: row`** la coloca al lado del texto en escritorio. El Flexbox va en la ficha, porque la ficha es el padre de la foto y el texto.
- **`individual.html`** pone las tarjetas en `.individuals`. Empieza con una columna. La regla **`grid-template-columns: 1fr 1fr`** cambia a dos columnas iguales desde 768 px.
- **`esports.json`** te permite comprobar los valores. Por ejemplo, el nombre del primer equipo debe estar dentro de su `article`. Los datos se han copiado al HTML y no requieren una petición al servidor.

## RA3. Cuatro capas interactivas

1. **`label` con un radio dentro.** Puedes pulsar el texto para seleccionar el radio. Todos tienen `name="capa"` para que solo pueda quedar uno marcado. Cada ID es distinto.
2. **`.radio`.** Este selector oculta visualmente el círculo del radio. Conserva el control para poder llegar con el teclado.
3. **`.panel { display: none; }`.** Empieza ocultando los cuatro paneles. Luego **`.capas:has(#red:checked) .panel-red`** muestra el panel con la clase `panel-red` cuando el radio con ID `red` está marcado. Por eso cada ID tiene su propia pareja de panel.
4. **`.pestana:has(:checked)`.** El `label` que contiene el radio marcado cambia de fondo y de color de texto.
5. **`animation: aparecer…`** y **`@keyframes aparecer`** hacen que la opacidad suba de cero a uno al abrir el panel. El ejemplo respeta la opción de reducir movimiento.

Cambia una capa, comprueba el panel y vuelve a la primera. Si el título cambia de color pero el contenido no, revisa el ID del radio y la clase de su panel. Si todo se ve a la vez, revisa la regla de `display`.
