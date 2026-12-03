# Paso a paso del examen de ejemplo

[Volver al ejemplo](README.md) · [Enunciado](enunciado.md) · [Dudas frecuentes](dudas.md) · [Solución completa](solucion.md)

Sigue los pasos en orden. Los nombres, los datos y las páginas de esta guía son los del **examen de ejemplo deducido del informe**. Si en el examen te dan un detalle diferente, sigue su enunciado.

| Parte | Empieza aquí | Resultado |
|---|---|---|
| **RA1** | [Corregir HTML y enlaces](#ra1-corregir-html-y-enlaces) | Una página bien escrita con los enlaces originales funcionando. |
| **RA2** | [Montar las webs de deportes](#ra2-montar-las-webs-de-deportes) | Tres páginas con sus datos, navegación y diseño para móvil. |
| **RA3** | [Crear cuatro capas interactivas](#ra3-crear-cuatro-capas-interactivas) | Un título marcado y un solo panel visible, que aparece con animación. |

En cada parte, guarda con **Ctrl + S** y recarga el navegador con **Ctrl + R**. Para practicar sin tocar las soluciones, usa una copia de la carpeta `ejemplo` o crea una carpeta nueva.

## RA1. Corregir HTML y enlaces

1. **Abre el archivo de partida.** En tu copia de la carpeta, abre `ra1-para-corregir.html` en VS Code y en el navegador. Comprueba qué enlaces funcionan antes de tocar nada. En el ejemplo son «Ver todas las prácticas», «Deportes de equipo» y «Contacto».
2. **Arregla la primera línea.** Cambia `<!DOCTYP html>` por **`<!DOCTYPE html>`**. Déjalo encima de `<html>`.
3. **Añade el nombre de la pestaña.** Dentro de `<head>`, antes de `</head>`, escribe **`<title>Deportes y federaciones</title>`**. Guarda y recarga. Debe cambiar el nombre de la pestaña. El título grande de la página lo controla `h1`.
4. **Cierra primero lo que abriste por dentro.** Busca la bienvenida. Cambia `<p><strong>Bienvenido a la guía de deportes.</p></strong>` por **`<p><strong>Bienvenido a la guía de deportes.</strong></p>`**. Busca la foto y borra únicamente `</img>`. La línea de `<img …>` se queda.
5. **Corrige solo el enlace externo.** Busca «Federación de fútbol». Su `href` empieza por el dominio. Añade **`https://`** delante del dominio que ya estaba. Deja `href="equip.html"`, `href="index.html"` y `href="#contacte"` como estaban.
6. **Comprueba el resultado.** Busca el doctype y el título en el código, confirma que la foto aparece y prueba los enlaces locales. Al pulsar «Contacto», la dirección debe terminar en `#contacte`. Para el enlace externo, comprueba el protocolo en VS Code si estás sin Wi‑Fi.

Compara tu resultado con `ra1-corregido.html`. [Si falla un enlace o no sabes cómo cerrar una etiqueta](dudas.md#ra1-enlaces-y-etiquetas).

## RA2. Montar las webs de deportes

### 1. Prepara los archivos y el HTML común

En una carpeta nueva, crea **`equip.html`**, **`fitxes.html`**, **`individual.html`** y **`estils.css`**. Copia `esports.json` y los PNG del ejemplo. Pon la [plantilla HTML5](../../../apuntes/html-explicado.md#plantilla-para-copiar) en las tres páginas, cambia el `title` en cada una y sustituye el nombre de la hoja por **`<link rel="stylesheet" href="estils.css">`**.

En cada `body`, pon un `header` con un `nav` que enlace las tres páginas, un `main` con un `h1` y un `footer` con el año **2026** en esta práctica. Prueba los tres enlaces antes de continuar. Si quieres comprobar que carga el CSS, escribe `body { background: #edf2f7; }` en `estils.css` y recarga.

### 2. Crea primero una tarjeta de equipo

Abre `esports.json` y busca el primer deporte de **`equipo`**. En el `main` de `equip.html`, debajo del `h1`, escribe:

```html
<div class="equips">
  <article class="targeta">
    <img src="baloncesto.png" alt="Ilustración de baloncesto" width="176" height="112">
    <div>
      <h2>Baloncesto</h2>
      <p>5 por equipo</p>
      <p>El objetivo es encestar el balón.</p>
    </div>
  </article>
</div>
```

Comprueba que se ven la foto, el nombre y los dos párrafos. Luego copia **solo el `article`** para los otros deportes, dentro del mismo `div class="equips"`. Cambia todos los datos de cada copia según el JSON.

### 3. Coloca las tarjetas en móvil y escritorio

En `estils.css`, añade:

```css
* {
  box-sizing: border-box;
}

.targeta {
  padding: 1rem;
  background: white;
  border: 1px solid #c8d3e2;
  border-radius: .75rem;
}

.targeta img {
  max-width: 100%;
  height: auto;
}

.equips {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.equips .targeta {
  flex: 0 0 100%;
  min-width: 0;
}

@media (min-width: 768px) {
  .equips .targeta {
    flex-basis: calc((100% - 2rem) / 3);
  }
}
```

**`display: flex`** se pone en el padre porque organiza varias tarjetas. **`flex-wrap: wrap`** deja que bajen a la línea siguiente. Cada tarjeta ocupa el **100 %** en móvil. Desde **768 px**, primero se descuentan los dos huecos de `1rem` y después se divide el espacio restante entre tres. Al estrechar la ventana por debajo de 768 px, debes volver a ver una sola tarjeta por fila.

### 4. Haz las fichas con la foto y el texto juntos

En el `main` de `fitxes.html`, copia los artículos de equipo. Pon **`class="targeta fitxa"`** en cada `article`, y **`class="fitxes"`** en el contenedor. Cada ficha debe tener exactamente dos partes directas: la **foto** y el **`div` con todo el texto**.

Añade estas reglas **al final** de `estils.css`:

```css
.fitxes {
  display: grid;
  gap: 1rem;
}

.fitxa {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 1rem;
}

@media (min-width: 768px) {
  .fitxa {
    flex-direction: row;
  }
}
```

Ahora **Flexbox va en cada ficha**, porque organiza la foto y el texto dentro de ella. Al estrechar la ventana, la foto debe quedar arriba. Al ensancharla, foto y texto deben quedar en la misma fila.

### 5. Crea la página individual y revisa las tres

En el `main` de `individual.html`, crea un `div class="individuals"`. Dentro, pon un artículo `class="targeta"` por cada deporte del grupo **`individual`** de `esports.json`. Copia el nombre, la descripción y la imagen. Puedes usar la tarjeta anterior como plantilla y quitar el párrafo de participantes si ese campo no aparece.

Añade al CSS:

```css
.individuals {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .individuals {
    grid-template-columns: 1fr 1fr;
  }
}
```

En el navegador, prueba **375 px**, **767 px** y **768 px**. En equipo, espera una fila por tarjeta en móvil y tres tarjetas por fila en escritorio. En fichas, comprueba la posición de la foto. En individuales, comprueba el cambio de una a dos columnas. Revisa también título de pestaña, menús, pie y datos de cada tarjeta. [Si no cambia la disposición](dudas.md#ra2-flexbox-fichas-y-768-px).

## RA3. Crear cuatro capas interactivas

### 1. Escribe dos controles y dos paneles

En la carpeta anterior, crea **`capes.html`** con la misma plantilla HTML5 y la hoja **`estils.css`**. Copia `capes.json` del ejemplo. En el `main`, después del `h1`, escribe las dos primeras capas para probar el patrón:

```html
<div class="capas">
  <div class="pestanas" role="group" aria-label="Selecciona una capa">
    <label class="pestana">
      <input class="radio" type="radio" name="capa" id="red" checked>
      Capa de acceso
    </label>
    <label class="pestana">
      <input class="radio" type="radio" name="capa" id="internet">
      Capa de internet
    </label>
  </div>

  <section class="panel panel-red">
    <h2>Capa de acceso</h2>
    <p>Conecta el equipo a la red local.</p>
    <ul><li>Ethernet</li><li>Wi-Fi</li></ul>
  </section>

  <section class="panel panel-internet">
    <h2>Capa de internet</h2>
    <p>Permite dirigir paquetes entre redes.</p>
    <ul><li>IP</li></ul>
  </section>
</div>
```

Guarda y abre el HTML. En este punto los círculos se ven. Pulsa el texto del segundo `label`: debe marcarse el segundo radio y desmarcarse el primero. Ambos tienen **`name="capa"`**. Solo el primero lleva **`checked`** para empezar marcado.

### 2. Muestra solo el panel elegido y colorea su título

Añade al final de `estils.css`:

```css
.panel {
  display: none;
}

.capas:has(#red:checked) .panel-red,
.capas:has(#internet:checked) .panel-internet {
  display: block;
}

.pestana:has(:checked) {
  background: #174e67;
  color: white;
}
```

Primero **`.panel`** oculta los dos contenidos. Cada línea con **`:has(…:checked)`** vuelve a mostrar solo el panel que corresponde al radio marcado. La última regla cambia el color del título activo. Guarda, recarga y pulsa los dos títulos. Deben cambiar a la vez el color y el contenido.

### 3. Añade las dos capas que faltan y esconde los círculos

Copia el patrón para los otros dos registros de `capes.json`. Añade sus `label` dentro de `.pestanas` y sus secciones debajo. Conserva **`name="capa"`**, pero usa estas parejas:

| ID del radio | Clase del panel |
|---|---|
| `red` | `panel-red` |
| `internet` | `panel-internet` |
| `transporte` | `panel-transporte` |
| `aplicacion` | `panel-aplicacion` |

En el bloque que muestra el panel, añade `.capas:has(#transporte:checked) .panel-transporte` y `.capas:has(#aplicacion:checked) .panel-aplicacion` a la lista de selectores. Separa los cuatro selectores con comas, sin coma justo antes de la llave. Pruébalos. Cuando los cuatro funcionen, copia la regla **`.radio`** de la hoja del ejemplo para esconder el círculo manteniendo el teclado.

### 4. Añade la aparición progresiva y repasa las cinco comprobaciones

En el mismo bloque que tiene **`display: block;`**, añade **`animation: aparecer var(--duracion-capa, .35s) ease-out;`**. Fuera de ese bloque escribe:

```css
@keyframes aparecer {
  from { opacity: 0; transform: translateY(6px); }
  to { opacity: 1; transform: translateY(0); }
}

@media (prefers-reduced-motion: reduce) {
  .capas {
    --duracion-capa: 0s;
  }
}
```

La primera parte hace que el panel pase de transparente a visible mientras sube un poco. La duración normal es `.35s`. Si el sistema tiene activado reducir movimiento, la variable pasa a `0s` y el panel se muestra de inmediato. Al terminar comprueba: **cuatro títulos clicables**, **cuatro secciones con datos del JSON**, **un único contenido visible**, **título activo con otro color** y **aparición progresiva**. [Si falla una de las cinco cosas](dudas.md#ra3-panel-visible-color-y-animación).
