# Ajuste lineal

**Ajuste lineal** es un minijuego educativo de estadística perteneciente al proyecto **EulerGames**. El objetivo del juego es que el estudiante manipule manualmente una recta propuesta, ajustando su pendiente e intersección, para aproximarse al mejor modelo de regresión lineal de una nube de puntos.

El juego está diseñado para correr directamente en navegador usando un solo archivo `index.html`, sin librerías externas.

---

## Objetivo educativo

El juego busca que el estudiante comprenda visualmente el concepto de **mínimos cuadrados** en regresión lineal.

En lugar de recibir la fórmula o la solución directamente, el estudiante debe observar una nube de puntos, proponer una recta y modificarla hasta lograr un buen ajuste.

El juego permite visualizar:

* la recta propuesta;
* los residuos verticales;
* los cuadrados de error;
* la suma de cuadrados del error;
* el coeficiente de determinación;
* el gráfico de residuales;
* la comparación con la recta óptima después de evaluar.

---

## Dinámica del juego

Cada ronda genera una nube aleatoria de puntos a partir de una relación lineal oculta con ruido.

El jugador puede modificar dos parámetros:

* **pendiente**;
* **intersección**.

Con estos parámetros se construye una recta propuesta. El estudiante debe moverla hasta que represente lo mejor posible la tendencia de los datos.

Cuando considere que su ajuste es adecuado, debe presionar el botón **Evaluar**.

El juego compara el coeficiente de determinación de la recta propuesta con el coeficiente de determinación del modelo óptimo de mínimos cuadrados.

---

## Condición de victoria

El intento se considera correcto si el coeficiente de determinación de la recta propuesta está suficientemente cerca del coeficiente de determinación óptimo.

La tolerancia usada es:

```text
|R² usuario - R² óptimo| ≤ 0.02
```

Si el intento cumple esta condición, la ronda se marca como aceptada.

Si no cumple, la ronda se marca como no aceptada.

Después de evaluar, el resultado queda fijo. El jugador puede seguir moviendo la recta para explorar el problema, pero ya no puede cambiar el resultado de esa ronda.

---

## Características principales

* Juego en un solo archivo `index.html`.
* No utiliza librerías externas.
* Generación aleatoria de datos.
* Tamaño de muestra aleatorio entre 5 y 15 puntos.
* Datos generados dentro del rango de 0 a 100.
* Escala visible de -5 a 100.
* Recta propuesta manipulable.
* Ecuación de la recta propuesta visible e interactiva.
* Visualización de residuos.
* Visualización de cuadrados de error.
* Gráfico independiente de residuales.
* Estadísticas actualizadas en tiempo real.
* Evaluación con base en R².
* Recta óptima visible después de evaluar.
* Ecuación de la recta evaluada y ecuación óptima después de la evaluación.
* ANOVA del modelo óptimo después de evaluar.
* Retroalimentación visual verde si el ajuste es aceptado.
* Retroalimentación visual rojiza si el ajuste no es aceptado.
* Controles con teclado y botones.
* Sonido opcional.
* Botón para continuar con una nueva ronda.

---

## Controles

El jugador puede seleccionar qué parámetro desea modificar:

* pendiente;
* intersección.

Controles de teclado:

```text
← / →    Ajuste grueso
↑ / ↓    Ajuste fino
Tab      Cambiar parámetro activo
Enter    Evaluar ajuste
```

También se incluyen botones en pantalla para manipular los parámetros sin usar teclado.

---

## Estadísticas mostradas

Durante la manipulación se actualizan en tiempo real:

* pendiente propuesta;
* intersección propuesta;
* ecuación de la recta actual;
* SSE;
* RMSE;
* R²;
* media de residuos.

Después de evaluar, también se muestran:

* R² al momento de evaluar;
* R² óptimo;
* diferencia entre ambos;
* SSE al evaluar;
* SSE óptimo;
* ecuación evaluada;
* ecuación óptima;
* tabla ANOVA del modelo óptimo.

---

## Modelo estadístico

El juego trabaja con tres rectas conceptuales:

1. **Recta generadora oculta**
   Se usa internamente para crear los datos con ruido. No se muestra al jugador.

2. **Recta propuesta por el usuario**
   Es la recta que el estudiante manipula durante la ronda.

3. **Recta óptima de mínimos cuadrados**
   Es el modelo de regresión lineal calculado para la nube de puntos generada. Se muestra únicamente después de evaluar.

La comparación de desempeño se hace contra la recta óptima, no contra la recta generadora oculta.

---

## Retroalimentación

Después de evaluar, el juego muestra si el ajuste fue aceptado o no.

Si el jugador acierta, la interfaz toma un tono verdoso.

Si el jugador falla, la interfaz toma un tono rojizo.

Aunque el jugador puede seguir explorando y moviendo la recta después de evaluar, el resultado original de la ronda queda registrado y no puede cambiarse.

Esto permite que el estudiante revise visualmente qué ocurrió y compare su propuesta con la recta óptima.

---

## Propósito dentro de EulerGames

**Ajuste lineal** forma parte de **EulerGames**, una colección de minijuegos educativos de física y matemáticas.

La filosofía de EulerGames es que el estudiante no sólo observe una simulación, sino que tenga que:

1. leer datos;
2. interpretar el fenómeno;
3. hacer cálculos o estimaciones;
4. tomar una decisión;
5. probar su respuesta;
6. recibir retroalimentación visual y conceptual.

En este juego, el reto no es resolver una fórmula de manera automática, sino comprender cómo cambia el error cuando se modifica una recta y cómo se relacionan los residuos con el ajuste lineal.

---

## Tecnologías usadas

* HTML
* CSS
* JavaScript
* Canvas API

No se requieren dependencias externas.

---

## Cómo ejecutar

Sólo abre el archivo:

```text
index.html
```

en cualquier navegador moderno.

También puede publicarse directamente con GitHub Pages.

---

## Autor

Proyecto desarrollado como parte de **EulerGames**, una colección de minijuegos educativos diseñados para apoyar el aprendizaje activo de física, matemáticas y estadística.
