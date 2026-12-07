# ¿Qué pieza sobra? · Figuras 3D

**▶ Jugar: https://carlosvegacruz-collab.github.io/cubos-puzzle/**

Ejercicios de razonamiento espacial en el navegador, sin dependencias ni compilación.

Se muestra una **figura 3D** formada uniendo **3 de 4 piezas** (Pieza 1–4). Las piezas pueden aparecer giradas. Detrás de la figura hay un **espejo** que enseña su parte posterior. Hay que marcar la pieza que **sobra**.

## Reglas del generador

- Cada pieza tiene entre **1 y 6 cubos** (al azar).
- La figura resultante tiene entre **10 y 20 cubos**. Con piezas de hasta 6 cubos, el máximo real es 18.
- La figura se forma con **exactamente 3** de las 4 piezas; la cuarta sobra.
- Cada ejercicio tiene **una única respuesta**: un solver comprueba, girando las piezas en 3D, que ninguna otra combinación de 3 piezas construye la figura.
- Las piezas se pueden **girar** (24 orientaciones) o darles la vuelta, pero **no reflejar** como en un espejo.
- Los ejercicios son reproducibles: la URL lleva la semilla (`#seed=123&d=normal`).

### Dificultad

| Nivel | Cubos de la figura | Observación |
|---|---|---|
| Fácil | 10–13 | La pieza sobrante puede tener cualquier tamaño. |
| Normal | 10–16 | Otra tripleta suma los mismos cubos, así que contar no basta. |
| Difícil | 14–18 | Igual que Normal, con figuras más grandes. |

## Uso

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npm start        # http://localhost:8080
```

Controles: arrastra para girar la figura; los **anillos** giran sobre un eje; las flechas del teclado también giran. Las piezas se pueden girar igual. Tras acertar, **Ver** aísla cada pieza dentro de la figura y **Orientar las piezas como en la figura** las pone en la posición en la que encajan.

## Estructura

```
index.html            página
css/styles.css        estilos
js/math3d.js          matrices, rotaciones, cámara
js/voxels.js          polícubos y las 24 rotaciones
js/solver.js          recubrimiento exacto con backtracking
js/generator.js       generador y validador de ejercicios
js/renderer.js        dibujo 3D en canvas (anillos, espejo, sombra, cubo guía)
js/app.js             interfaz
tests/core.test.js    tests (node:test)
```

## Tests

```bash
npm test     # requiere Node 20 o superior
```

## Publicar en GitHub Pages

El flujo `.github/workflows/ci.yml` ejecuta los tests y despliega en Pages. En el repositorio: *Settings → Pages → Source: GitHub Actions*.

## Licencia

MIT
