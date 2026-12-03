# Enunciado deducido del examen

[Volver a la carpeta](README.md) · [Ver la solución](solucion.md)

Este es un **enunciado de práctica**, escrito a partir de los fallos que aparecen en la corrección. La cantidad de tarjetas, los datos de los JSON, la federación elegida, el nombre `fitxes.html` y la disposición concreta de algunas filas son decisiones para este ejemplo. Usa los valores y nombres que te den en el examen.

## RA1. Corregir una página de deportes

El archivo de partida es `ra1-para-corregir.html`. Debe seguir mostrando la bienvenida, la imagen y los enlaces.

1. Corrige el `DOCTYPE` de la primera línea.
2. Añade un título descriptivo dentro de `head`.
3. Corrige el orden de cierre de las etiquetas y la etiqueta de imagen.
4. Corrige el enlace a la federación para que use HTTPS.
5. Comprueba que siguen funcionando los enlaces locales del menú y el salto a «Contacto».

## RA2. Crear las páginas de deportes

Tu material de partida son `esports.json` y las imágenes de esta carpeta. Reutiliza una hoja de estilos común.

1. Crea tres páginas HTML5 completas: `equip.html`, `fitxes.html` e `individual.html`. Añade un `title` propio y el `meta viewport` en cada una.
2. Pon un menú común que enlace las páginas y un `footer` con un texto y el año 2026.
3. En `equip.html`, coloca una tarjeta por cada entrada de equipo del JSON. Incluye el nombre, participantes, descripción e imagen dentro de la tarjeta.
4. En la página de equipo, coloca las tarjetas con **Flexbox y `flex-wrap`**. Para esta práctica, muestra una por fila en móvil y tres desde **768 px**.
5. En `fitxes.html`, muestra las fichas de los deportes de equipo. Dentro de cada ficha, deja dos hijos directos: la imagen y un bloque con el texto. Organízalos con **Flexbox**: en columna en móvil y en fila en escritorio.
6. En `individual.html`, pon una tarjeta por deporte individual del JSON con nombre, descripción e imagen. Haz que cambie de disposición entre móvil y escritorio. Para practicar, usa una columna en móvil y dos desde **768 px**.

## RA3. Crear cuatro capas interactivas

Tu material de partida es `capes.json`. Crea `capes.html`.

1. Haz que los cuatro títulos sean clicables con etiquetas `label` y radios ocultos visualmente.
2. Crea cuatro secciones, con un título, un texto y una lista de ejemplos por capa. Copia los valores del JSON.
3. Haz que solo se vea el panel que corresponde al radio seleccionado. Al abrir la página, muestra el primero.
4. Cambia el color del título seleccionado mediante `:checked`.
5. Haz que el panel aparezca poco a poco cuando lo seleccionas.

## Antes de darlo por terminado

- Abre cada página desde el menú y prueba cómo volver.
- En RA2, revisa los nombres de las tarjetas y sus datos comparándolos con el JSON.
- Prueba los anchos **375, 767 y 768 px** para ver el cambio.
- Desde RA3, cambia varias veces de capa. Debe quedar visible solo una.
- En RA1, inspecciona el código del enlace a la federación. Puedes comprobar que tiene el protocolo correcto sin abrir la web externa.
