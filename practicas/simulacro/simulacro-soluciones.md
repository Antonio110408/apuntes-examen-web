# Soluciones del simulacro

[Volver a los enunciados](simulacro.md) · [Volver al índice](../../README.md)

La **tarea 1** está resuelta paso a paso en [Crear una tienda a partir del enunciado](simulacro-guiado.md). Aquí tienes las otras tres. Si te atascas, mira primero solo el apartado que necesitas y vuelve a tu código.

## Tarea 2. Taller

Crea `index.html` y `estilos.css` en la misma carpeta. El HTML responde a «¿qué aparece?». El CSS responde a «¿cómo se ve?».

**En `index.html`:**

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Taller de diseño web</title>
  <link rel="stylesheet" href="estilos.css">
</head>
<body>
  <header class="cabecera">
    <strong>Taller de diseño web</strong>
    <nav aria-label="Menú principal">
      <a href="#inicio">Inicio</a>
      <a href="#inscripcion">Inscripción</a>
    </nav>
  </header>

  <main id="inicio">
    <h1>Aprende a crear una web</h1>
    <p>Un taller para empezar con HTML y CSS.</p>

    <section>
      <h2>Actividades</h2>
      <div class="actividades">
        <article class="tarjeta">
          <h3>HTML</h3>
          <p>Montaremos la estructura de la página.</p>
        </article>
        <article class="tarjeta">
          <h3>CSS</h3>
          <p>Daremos color y colocaremos los elementos.</p>
        </article>
      </div>
    </section>

    <section id="inscripcion">
      <h2>Inscripción</h2>
      <form>
        <label for="nombre">Nombre</label>
        <input id="nombre" name="nombre" type="text" required>

        <label for="correo">Correo</label>
        <input id="correo" name="correo" type="email" required>

        <button type="submit">Apuntarme</button>
      </form>
    </section>
  </main>

  <footer class="pie">Taller de diseño web</footer>
</body>
</html>
```

**En `estilos.css`:**

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #edf2f7;
  color: #17243b;
  font-family: Arial, sans-serif;
}

.cabecera, .pie {
  padding: 1rem;
  background: #17243b;
  color: white;
}

.cabecera a {
  margin-right: .5rem;
  color: white;
}

main {
  max-width: 62rem;
  margin: 0 auto;
  padding: 1rem;
}

.actividades {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

.tarjeta {
  padding: 1rem;
  background: white;
  border: 1px solid #cad5e2;
  border-radius: .75rem;
}

@media (min-width: 768px) {
  .actividades {
    grid-template-columns: 1fr 1fr;
  }
}

form {
  display: grid;
  gap: .5rem;
  max-width: 28rem;
}

input, button {
  padding: .65rem;
  font: inherit;
}

button {
  background: #155e75;
  color: white;
  border: 0;
  border-radius: .5rem;
}

button:hover, button:focus-visible {
  background: #104457;
}
```

**Por qué funciona.** El ID de Inscripción coincide con el enlace del menú. Cada `label` apunta al ID de su campo. `required` exige rellenarlo y `type="email"` comprueba el formato del correo. La regla de Grid va en el padre de las tarjetas. El color del botón cambia cuando se activa `:hover` o `:focus-visible`. La prueba del formulario comprueba los campos en el navegador; el ejercicio no incluye un sistema de inscripciones.

## Tarea 3. Ficha

Cambia estas tres líneas en **tu copia de `corregir-ficha.html`**. Los demás archivos pueden quedarse como están.

| Fallo | Antes | Después |
|---|---|---|
| El CSS no carga | `href="../ejemplo/practicas.css"` | `href="../ejemplo/practica.css"` |
| La foto no aparece | `src="../ejemplo/gorras.png"` | `src="../ejemplo/gorra.png"` |
| «Ver precio» no llega al apartado | `href="#precios"` | `href="#precio"` |

En los dos nombres de archivo sobra una `s`. En el último caso, `#precio` indica el ID `precio` del propio HTML. Guarda después de cada cambio y recarga. Debes ver el fondo y la cabecera con color, la imagen y el salto al apartado de precio.

## Tarea 4. Catálogo

### El menú tapa el título

En la regla `.cabecera`, sustituye `position: fixed;` e `inset: 0 0 auto;` por:

```css
position: sticky;
top: 0;
```

Con `fixed` la cabecera sale del flujo. El espacio que ocupaba queda libre y el título empieza arriba, debajo del menú. Con `sticky` mantiene su sitio y se pega arriba al desplazar la página. Conserva el `z-index` del ejercicio para que quede por delante al hacer scroll.

### La web se sale en móvil

En `.contenido`, cambia `width: 900px;` por `max-width: 900px;`. Así puede reducir su ancho en pantallas estrechas.

En `.catalogo`, cambia la declaración de columnas a `grid-template-columns: 1fr;`. Añade al final del CSS:

```css
@media (min-width: 768px) {
  .catalogo {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}
```

Guarda y comprueba ambos anchos. A 375 px el contenido debe caber en una sola columna. Desde 768 px deben aparecer tres.

### El botón no cambia al pasar el ratón

En el HTML la clase es `boton`. En el CSS el selector tiene una `t` de más. Corrígelo:

```css
.boton:hover,
.boton:focus-visible {
  background: #104457;
}
```

Prueba con el ratón y con **Tab**. El antes y el después deben verse distintos. Si tras varios cambios no sabes cuál ha arreglado el problema, vuelve a una copia limpia del ejercicio y prueba una corrección cada vez.
