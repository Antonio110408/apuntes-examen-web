# Examen de HTML y CSS según la corrección del profe

[Volver al índice](../README.md) · [Abrir el examen de ejemplo resuelto](../practicas/examen/ejemplo/README.md)

Basado en el **informe del examen del 1 de diciembre de 2026 del grupo MIX**. Aquí tienes los criterios que aparecen en la corrección, cómo programarlos y cómo comprobarlos. Los ejemplos adaptan esos criterios con datos de práctica. Si el enunciado te da otros archivos, nombres, textos o requisitos, sigue los que te entregue el profe.

| Si en la corrección lees… | Busca aquí |
|---|---|
| `DOCTYPE`, `title`, `img`, `federació`, enlaces que ya funcionaban | [RA1: corregir HTML](#ra1-corregir-html) |
| `viewport`, `nav`, pie, año, `esports.json`, `equip.html` | [RA2: crear webs de deportes](#ra2-crear-webs-de-deportes) |
| `flex-wrap`, `768px`, `fitxa`, `individual.html` | [Flexbox y cambio en móvil](#flexbox-y-cambio-en-móvil) |
| `capes.json`, `label`, `radio`, `:checked`, `progressiva` | [RA3: cuatro capas interactivas](#ra3-cuatro-capas-interactivas) |
| Nota, puntos, todo o nada, `S'accepta` | [Cómo se puntúa](#cómo-se-puntúa) |

## Cómo se puntúa

| Resultado | Comprobaciones | Cada acierto suma | Notas posibles sobre 10 |
|---|---:|---:|---|
| RA1 | 5 | 2 puntos | 0, 2, 4, 6, 8, 10 |
| RA2 | 10 | 1 punto | 0 a 10, de uno en uno |
| RA3 | 5 | 2 puntos | 0, 2, 4, 6, 8, 10 |

**Cada RA tiene su propia nota. El examen no tiene una nota global.** En cada comprobación ganas todos sus puntos o cero. Por ejemplo, **3 comprobaciones** correctas en RA1 dan **6/10**, **7 comprobaciones** correctas en RA2 dan **7/10** y **1 comprobación** correcta en RA3 da **2/10**.

Las listas del informe recogen observaciones de la corrección. Alguna nota lleva varias observaciones que no permiten asignar un punto separado a cada frase. En **RA2** se identifican **nueve requisitos distintos** por los fallos descritos. El informe indica diez comprobaciones, pero no detalla de forma inequívoca la décima. Para saber todas las exigencias exactas y cómo se agrupan, usa el enunciado que te dé el profe.

**`S'accepta` quiere decir que el profe dio el punto por bueno en ese caso.** Aun así, sigue el requisito escrito. En el informe se aceptaron algunos de estos casos:

- `equip.html` se adaptaba sin media query. El cambio esperado era a **768 px**.
- Una ficha usaba Flexbox solo en escritorio o dejaba el texto sin agrupar. En la práctica de abajo se agrupa el texto y **Flexbox funciona en móvil y escritorio**.
- Algunos datos de tarjetas tenían otra presentación. Copia los valores de `esports.json` tal como estén y coloca el nombre dentro de la tarjeta.
- En RA3 se aceptó una estructura de secciones distinta. Monta las cuatro secciones con la estructura del ejemplo que te den.
- También se aceptaron alguna carpeta distinta y un título genérico como «index». Entrega en la carpeta pedida y escribe un título que describa la página.

## RA1. Corregir HTML

Trabaja sobre el HTML que te dan. Guarda y recarga tras cada arreglo. Usa esta lista para cubrir los problemas que aparecen en el informe:

| Qué revisar | Qué escribir o comprobar |
|---|---|
| **Inicio del archivo** | La primera línea debe ser `<!DOCTYPE html>`. Ponla antes de `<html>`. |
| **Título de la pestaña** | Dentro de `<head>`, pon por ejemplo `<title>Deportes y federaciones</title>`. `<h1>` es el título visible dentro de `body`. |
| **HTML bien cerrado y en orden** | Si abres primero un `p` y luego un `strong`, cierra primero `strong`: `<p>Texto <strong>importante</strong></p>`. `img` se escribe como `<img src="foto.png" alt="Descripción">`, sin `</img>`. |
| **Enlace externo de la federación** | Si el destino es una web externa, conserva la dirección dada y pon delante `https://` si falta. Si solo escribes el dominio en `href`, el navegador lo interpreta como una ruta local. |
| **Enlaces que ya funcionaban** | Deja las rutas correctas tal como estaban. Un archivo local sigue con `href="equip.html"`, y un salto en la página, con `href="#contacte"` si existe `id="contacte"`. |

**Truco para el examen sin Wi‑Fi:** puedes inspeccionar el `href` de la federación en el HTML y confirmar que empieza con el protocolo. Para las rutas locales, abre los enlaces en el navegador y comprueba que llegan al archivo o al apartado correcto. [Plantilla HTML comentada](html-explicado.md#plantilla-para-copiar).

## RA2. Crear webs de deportes

**Dónde ver el resultado.** En Archivos, abre `practicas → examen → ejemplo` y haz doble clic en `equip.html`, `fitxes.html` o `individual.html`. Abre `estils.css` en VS Code para ver las reglas comentadas. `fitxes.html` es el nombre de la ficha en este ejemplo. Usa el nombre que pida tu enunciado.

| Qué identifica el informe | Cómo hacerlo y probarlo |
|---|---|
| **1. Páginas HTML5 completas** | Usa la plantilla en cada página. Revisa `<!doctype html>`, `head`, `title`, `meta viewport`, hoja CSS y `body`. |
| **2. Menú de navegación** | Crea un `nav` con enlaces a los archivos que te pidan. Pruébalos desde todas las páginas. |
| **3. Pie con año** | Añade `<footer>` con el texto y el año pedidos, en las páginas que correspondan. |
| **4. Datos de tarjetas de equipo** | Lee los objetos de equipo en `esports.json`. Copia el nombre y los demás valores que pide el enunciado en su tarjeta. |
| **5. Flexbox y salto de línea en equipos** | En el contenedor padre de todas las tarjetas, pon `display: flex` y `flex-wrap: wrap`. |
| **6. `equip.html` cambia a 768 px** | Crea primero la regla móvil. Usa `@media (min-width: 768px)` para cambiar la disposición en escritorio. |
| **7. Foto y texto con Flexbox en cada ficha** | Pon `display: flex` en la **ficha** y deja dos hijos directos: la imagen y un `div` con el texto. |
| **8. Datos de tarjetas individuales** | Copia las entradas individuales de `esports.json`. El nombre debe verse **dentro** de la tarjeta correspondiente. |
| **9. `individual.html` cambia según la pantalla** | Define un diseño móvil y otro de escritorio. En el ejemplo se usa Grid, con una columna en móvil y dos desde 768 px. Si te piden Flexbox aquí, usa Flexbox. |

### Cómo pasar de JSON a una tarjeta

Abre el JSON en VS Code. Cada objeto contiene los datos de un deporte. Una clave como `"nombre"` te indica qué dato es. Su valor, por ejemplo `"Baloncesto"`, es lo que pones en el título. Copia también la descripción y, si te lo piden, los demás campos. En estos ejemplos el HTML contiene los valores escritos a mano, así que funciona al abrir el archivo localmente.

```html
<article class="targeta">
  <img src="baloncesto.png" alt="Ilustración de baloncesto">
  <div>
    <h2>Baloncesto</h2>
    <p>5 por equipo</p>
    <p>El objetivo es encestar el balón.</p>
  </div>
</article>
```

Así, el **nombre**, los **otros datos** y la **imagen** quedan dentro del `article`. Si el JSON del examen tiene más campos, copia los que pida el profe. Comprueba el número de tarjetas y compáralas una por una con el JSON.

### Flexbox y cambio en móvil

**Dos Flexbox distintos.** Para repartir varias tarjetas de equipo, la regla va en el **padre que las agrupa**. Para colocar la imagen y el texto dentro de una ficha, la regla va en **cada ficha**. Para usar esta última, al `article` del ejemplo ponle `class="targeta fitxa"`.

```css
/* Varias tarjetas de equipo */
.equips {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.equips .targeta {
  flex: 0 0 100%;
  min-width: 0;
}

/* Imagen y texto dentro de una sola ficha */
.fitxa {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

/* Tarjetas individuales */
.individuals {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

@media (min-width: 768px) {
  .equips .targeta {
    flex-basis: calc((100% - 2rem) / 3);
  }

  .fitxa {
    flex-direction: row;
  }

  .individuals {
    grid-template-columns: 1fr 1fr;
  }
}
```

- **`flex-wrap: wrap`** deja que una tarjeta pase a la fila siguiente.
- **`flex: 0 0 100%`** hace que cada tarjeta de equipo ocupe una fila en móvil.
- **`calc((100% - 2rem) / 3)`** reserva primero dos huecos de `1rem` y reparte lo que sobra entre tres tarjetas. Si el enunciado pide otro número, ajusta las columnas y los huecos.
- **`flex-direction: column` / `row`** coloca la imagen y el texto de arriba abajo o uno al lado del otro. El `div` mantiene el nombre y los párrafos juntos.
- **`grid-template-columns: 1fr 1fr`** crea dos columnas del mismo ancho para la práctica de individuales.

Prueba a **375 px**, **767 px** y **768 px**. En el inspector del navegador puedes cambiar el ancho con el icono del teléfono y la tableta. Abre cada página por separado y comprueba qué cambia.

## RA3. Cuatro capas interactivas

**Dónde probarlo.** Abre `practicas → examen → ejemplo → capes.html` en el navegador. Haz clic en cada título y mira el color del título activo y cómo aparece su contenido. Abre `capes.json` y `estils.css` en VS Code para comparar. El patrón de pestañas del profesor está en `02-Web → 14-InteractivitatCSS → exemple-05` en tu copia local de su repositorio.

| Comprobación | Cómo cumplirla |
|---|---|
| **1. Títulos clicables** | Pon cada título en un `label` asociado a un radio. En el ejemplo el radio está dentro del `label`. Todos tienen el mismo `name` y un ID distinto. Esconde visualmente el círculo con CSS. |
| **2. Cuatro secciones con datos de `capes.json`** | Haz una sección por capa y copia los campos y la estructura que pidan. Comprueba que cada etiqueta queda cerrada. |
| **3. Solo se ve el contenido seleccionado** | Oculta los paneles con `display: none` y muestra solo el panel que corresponde al radio en `:checked`. |
| **4. El título seleccionado cambia de color** | Usa `.pestana:has(:checked)` para colorear el `label` que contiene el radio marcado. |
| **5. El contenido aparece poco a poco** | Aplica una animación al panel que se muestra. `@keyframes` define el paso de `opacity: 0` a `opacity: 1`. |

### Monta una capa y repite cuatro veces

Este fragmento enseña **una** capa. En el archivo `capes.html` tienes el ejemplo completo con cuatro. Al repetir, cambia ID, clase del panel y textos. Añade `checked` solamente al primer radio para que la página arranque con un panel visible.

```html
<div class="capas">
  <label class="pestana">
    <input class="radio" type="radio" name="capa" id="red" checked>
    Capa de acceso
  </label>

  <section class="panel panel-red">
    <h2>Capa de acceso</h2>
    <p>Conecta el equipo a la red local.</p>
    <ul><li>Ethernet</li><li>Wi-Fi</li></ul>
  </section>
</div>
```

```css
/* Esconde visualmente el círculo, manteniendo el foco de teclado. */
.radio {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip-path: inset(50%);
}

.pestana:has(:checked) {
  background: #174e67;
  color: white;
}

.panel {
  display: none;
}

.capas:has(#red:checked) .panel-red {
  display: block;
  animation: aparecer .35s ease-out;
}

@keyframes aparecer {
  from { opacity: 0; }
  to { opacity: 1; }
}
```

**Léelo por partes.** `#red:checked` significa «está marcado el radio con ID red». `.capas:has(…)` selecciona la caja que contiene ese radio marcado. **`.panel-red`** indica cuál es el panel que se muestra. Añade una regla equivalente para cada radio y su panel. Como los radios tienen el mismo `name`, al marcar uno se desmarca el anterior.

**Prueba final de RA3:** al abrir ves solo el primer panel. Haz clic en el segundo título. El primero debe ocultarse, el segundo debe colorearse y su texto debe aparecer poco a poco. Repite con las cuatro capas. Si quedan dos visibles, revisa los `name` y las reglas de `display`. Si cambia el color pero no el panel, revisa el ID del radio y la clase del panel. Si todo cambia salvo la aparición progresiva, comprueba el nombre de la animación y su duración. Si en el sistema está activado reducir movimiento, el ejemplo respeta esa preferencia.
