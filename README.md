# Resolución de sudokus mediante Simulated Annealing

Proyecto de física computacional desarrollado en C por Jaime Jiménez Pérez. El objetivo es resolver sudokus mediante **Simulated Annealing (SA)**, una técnica de optimización estocástica inspirada en la física estadística.

La idea consiste en transformar un problema de lógica en uno de minimización de energía, de manera que la configuración de mínima energía corresponda a un sudoku resuelto.

[Presentación del proyecto (PDF)](slides/sudokus_slides_spanish.pdf)

## 1. El sudoku como problema de optimización

Un sudoku es una cuadrícula de $9\times9$ formada por números del 1 al 9. Partiendo de unas pistas prefijadas, se deben completar las casillas vacías sin repetir ningún número en cada fila, columna ni subcuadrícula de $3\times3$.

### Espacio de configuraciones

Sin imponer ninguna restricción, existen $9^{81}\approx 2\times10^{77}$ configuraciones posibles de una cuadrícula completa. Sin embargo, podemos reducir considerablemente este espacio si mantenemos fijas las pistas y exigimos que todas las subcuadrículas sean válidas desde el principio.

Si $n_b$ es el número de casillas no prefijadas de la subcuadrícula $b$, el espacio de configuraciones considerado por el algoritmo contiene

$$
|\Omega|=\prod_{b=1}^{9}n_b!
$$

configuraciones, suponiendo que las pistas de cada subcuadrícula son válidas. De esta forma, solo queda por satisfacer la condición de no repetición en filas y columnas.

### Configuración inicial

Para construir la configuración inicial, se rellenan las casillas vacías de cada subcuadrícula con los números que faltan, en orden creciente. Así, todas las subcuadrículas contienen exactamente una vez cada número del 1 al 9, y las pistas originales permanecen inalteradas.

### Función de energía

Definimos la energía de una configuración $C_\alpha$ como la suma del número de repeticiones en todas sus filas y columnas:

$$
E(C_\alpha)=\sum_{i=1}^{9}\left[E_r(i)+E_c(i)\right],
$$

donde $E_r(i)$ y $E_c(i)$ representan el número de apariciones excedentes de los números en la fila $i$ y en la columna $i$, respectivamente. Por ejemplo, si un número aparece tres veces en una fila, aporta dos unidades de energía.

No es necesario incluir un término para las subcuadrículas, ya que el algoritmo garantiza que sean válidas durante toda la simulación.

Por construcción, $E\geq 0$ y una configuración con $E=0$ es una solución del sudoku.

## 2. Fundamento físico del Simulated Annealing

En física estadística, la probabilidad de encontrar un sistema en una configuración $C_\alpha$ de energía $E(C_\alpha)$, a una temperatura $T$, viene dada por la distribución de Boltzmann:

$$
P(C_\alpha)=\frac{e^{-\beta E(C_\alpha)}}{Z},
\qquad \beta=\frac{1}{k_B T},
$$

donde $k_B$ es la constante de Boltzmann y $Z$ es la función de partición, que normaliza la distribución:

$$
Z=\sum_{C\in\Omega}e^{-\beta E(C)}.
$$

Al disminuir la temperatura (aumentar $\beta$), las configuraciones de menor energía se vuelven cada vez más probables. No necesitamos calcular explícitamente $Z$ para el algoritmo de Metropolis, ya que se cancela al considerar el cociente de probabilidades entre configuraciones.

A diferencia de una búsqueda que acepta únicamente mejoras, el Simulated Annealing permite aceptar temporalmente configuraciones de mayor energía. Esto facilita escapar de los mínimos locales y continuar explorando el espacio de configuraciones.

## 3. Implementación del algoritmo

### Cambios tentativos

En cada paso de Monte Carlo:

1. Se elige aleatoriamente una subcuadrícula de $3\times3$.
2. Se seleccionan dos casillas no prefijadas de dicha subcuadrícula y se intercambian sus valores.
3. Se calcula la variación de energía entre la configuración candidata y la actual:

   $$
   \Delta E=E(C_{\text{candidata}})-E(C_{\text{actual}}).
   $$

Este intercambio conserva tanto las pistas como la validez de las subcuadrículas. Además, únicamente pueden cambiar las contribuciones a la energía de las filas y columnas afectadas, lo que permite calcular $\Delta E$ de forma incremental.

### Criterio de aceptación de Metropolis

El cambio tentativo se acepta con probabilidad

$$
P_{\text{aceptación}}=\min(1,e^{-\beta\Delta E}).
$$

- Si $\Delta E\leq 0$, el cambio se acepta siempre.
- Si $\Delta E>0$, el cambio se acepta con probabilidad $e^{-\beta\Delta E}$.

A temperaturas altas se aceptan más cambios que aumentan la energía, favoreciendo la exploración. A medida que se enfría el sistema, estos cambios se vuelven menos probables y predomina la búsqueda de configuraciones de baja energía.

### Proceso de enfriamiento

1. Partimos de una temperatura alta (un valor pequeño de $\beta$).
2. Realizamos un conjunto de pasos de Monte Carlo a temperatura constante para favorecer la termalización del sistema.
3. Reducimos la temperatura incrementando $\beta$.
4. Repetimos el proceso hasta alcanzar energía nula.

La implementación actual parte de $\beta=0.01$, realiza bloques de 1.000 pasos y aumenta $\beta$ en 0.01 tras cada bloque. Si la energía permanece inalterada durante 15 bloques consecutivos, se reinicia el parámetro de enfriamiento a una temperatura alta para intentar escapar del estancamiento, conservando el tablero actual.

## 4. Resultados

En la presentación se comparan tres sudokus de distinta dificultad (fácil, medio y extremo) mediante la evolución de la energía y del porcentaje de cambios tentativos aceptados.

### Evolución de la energía

![Evolución de la energía para tres niveles de dificultad](plots/energia_final.png)

En los ejemplos representados, los sudokus fácil y medio alcanzan energía nula en unos 50.000 pasos de Monte Carlo. El sudoku extremo presenta un estancamiento cercano a energía 2, seguido de un aumento de energía que permite retomar la búsqueda hasta alcanzar la solución, en unos 125.000 pasos.

### Evolución de la aceptación

![Porcentaje de cambios aceptados para tres niveles de dificultad](plots/aceptancia_final.png)

La tasa de aceptación disminuye generalmente durante el enfriamiento. En el caso extremo se observa un aumento de la aceptación coincidiendo con el aumento de energía, antes de continuar hacia la solución.

Estos resultados corresponden a las ejecuciones mostradas en la presentación; el número de pasos necesarios depende del sudoku, de la semilla aleatoria y de los parámetros del algoritmo.

## 5. Conclusiones

- Es necesario conocer bien el problema para diseñar una función de energía adecuada.
- La resolución no requiere entrenar un modelo con ejemplos de sudokus resueltos.
- Mantener las subcuadrículas válidas desde la inicialización reduce considerablemente el espacio de búsqueda.
- El método puede quedarse atrapado en mínimos locales si el enfriamiento es demasiado rápido o no se realizan suficientes pasos de termalización. No garantiza una solución en un número finito de pasos.

## 6. Trabajo futuro (2027): redes neuronales convolucionales

Para el próximo año, mi objetivo es integrar **redes neuronales convolucionales (CNN)** y técnicas de visión por computador con el algoritmo de resolución ya desarrollado.

La idea es que el usuario pueda enviar una captura de pantalla de un sudoku sin resolver y obtener automáticamente el sudoku resuelto. Para ello, el sistema deberá:

1. Detectar la cuadrícula del sudoku en la imagen y separar sus 81 casillas.
2. Utilizar una red neuronal convolucional para reconocer los dígitos prefijados y distinguir las casillas vacías.
3. Transformar la información extraída en una matriz de $9\times9$ que pueda recibir el algoritmo de Simulated Annealing.
4. Resolver el sudoku y devolver el tablero con todos los números completados.

De esta manera, se combinará el reconocimiento de imágenes mediante aprendizaje profundo con la optimización estocástica basada en física estadística, sin necesidad de introducir manualmente los números del sudoku.

Esta funcionalidad es una ampliación prevista para 2027 y todavía no está implementada.

## Bibliografía y agradecimientos

- Alfonso Tarancón, *Física Computacional* (2026), tema de Simulated Annealing, sección 13.2.1.
- Agradecimientos a Marco Fernández da Silva y Alberto Aleta Casas.
