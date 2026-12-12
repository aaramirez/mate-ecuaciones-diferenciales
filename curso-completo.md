# Ecuaciones diferenciales ordinarias

> Ecuaciones diferenciales ordinarias de primer orden y de orden n, transformada de Laplace, soluciones en series y funciones especiales, existencia y unicidad, sistemas lineales, plano de fase y estabilidad, con los modelos que las motivan.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/mate-ecuaciones-diferenciales/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/temario.html.

El material de Matemática está en proceso de curado: puede tener errores.

## Parte 1 · Ecuaciones de primer orden

Una sola función desconocida y su primera derivada: los métodos clásicos y los modelos que los motivan.

### 01. Qué es una ecuación diferencial

Ecuaciones que relacionan una función con sus derivadas, sus soluciones y el campo de direcciones que las dibuja sin resolverlas.

- Una ley de cambio: el enfriamiento de Newton y la desintegración radiactiva
- Orden, linealidad y la clasificación de las ecuaciones
- Solución general, solución particular y problema de valor inicial
- El campo de direcciones y las isoclinas
- Familias de curvas y la ecuación que las define
- El método de Euler como primera idea: seguir las flechas a pasos (el análisis del error está en Análisis numérico)

**Laboratorios**

- Campo de direcciones: escribe y' = f(x, y), toca un punto inicial y mira la solución que pasa por él
- Euler a pasos: mueve el tamaño del paso y compara la poligonal con la solución exacta
- Isoclinas: mueve la pendiente m y mira la curva donde f(x, y) = m con todas sus flechas paralelas, y cómo las soluciones la cruzan con esa pendiente
- Predice el enfriamiento: apuesta cuánto tarda un café en bajar a 40 °C, mueve la temperatura ambiente y la constante k, y compara tu apuesta con la curva exponencial
- De la familia a la ecuación: elige una familia de curvas (circunferencias centradas, parábolas y = cx²) y mira a la calculadora eliminar el parámetro c, paso a paso, hasta la ecuación diferencial

**Prácticas**

- Con `scipy.integrate.solve_ivp`, resuelve la ley de enfriamiento de Newton para varias temperaturas iniciales y grafica todas las curvas. Qué observar: que todas tienden a la temperatura ambiente y que ninguna cruza a otra

**La idea clave:** Una ecuación diferencial es una regla local; resolverla es reconstruir el comportamiento global.

### 02. Métodos de solución de primer orden

Separables, homogéneas, exactas, lineales, Bernoulli y Riccati: reconocer el tipo y aplicar la técnica.

- Variables separables y las que se reducen a ellas
- Ecuaciones homogéneas de grado cero y la sustitución y = vx
- Coeficientes lineales (ax + by + c): trasladar el origen
- Ecuaciones exactas y el factor integrante
- La ecuación lineal de primer orden y su fórmula
- Bernoulli: una sustitución la vuelve lineal
- Riccati: si se conoce una solución, se reduce a Bernoulli

**Laboratorios**

- Clasificador: escribe una ecuación de primer orden y la página dice de qué tipo es y qué sustitución la resuelve, paso a paso
- Ecuación exacta: mira las curvas de nivel de la función potencial y cómo cada una es una solución
- Factor integrante: escribe M dx + N dy = 0 no exacta y mira a la calculadora probar factores que dependen solo de x o solo de y, con la comparación de ∂M/∂y y ∂N/∂x antes y después
- Bernoulli lado a lado: mueve el exponente n y mira la ecuación en y junto a la lineal en v = y^(1−n), con las soluciones que se corresponden
- Riccati: elige una solución conocida y₁ y mira armarse la familia de soluciones y₁ + 1/v, con v solución de una ecuación lineal

**Prácticas**

- Con SymPy, usa `dsolve` y `classify_ode` sobre diez ecuaciones de primer orden de los distintos tipos. Qué observar: qué métodos reconoce SymPy para cada una y que coinciden con los del capítulo

**La idea clave:** Cada método de primer orden es una sustitución que convierte la ecuación en una integral.

### 03. Modelos de primer orden y equilibrios

Poblaciones, epidemias, mezclas y circuitos, y cómo leer el futuro en la línea de fase.

- Crecimiento exponencial, logístico y limitado
- Epidemias: el modelo SI
- Problemas de mezclas y circuitos RC
- Caída libre en un medio resistente y la velocidad terminal
- Trayectorias ortogonales
- Ecuaciones autónomas: equilibrios, la línea de fase y su estabilidad
- La cosecha y la bifurcación: cuándo una población deja de tener equilibrio

**Laboratorios**

- La logística con cosecha: mueve la tasa de cosecha y mira cómo los dos equilibrios se acercan, se juntan y desaparecen
- Línea de fase: dibuja f(y) y la página pone las flechas y clasifica cada equilibrio
- El modelo SI con semilla: simula un pueblo de 200 personas con contagios al azar, repite con varias semillas y compara el promedio con la curva logística del modelo
- Trayectorias ortogonales: elige una familia de curvas y mira a la página dibujar la familia perpendicular, con el ángulo recto marcado en cada cruce

**Prácticas**

- Con SciPy, ajusta un modelo logístico a una serie pública de población (por ejemplo, la de un país de los datos abiertos del Banco Mundial) con `curve_fit`. Qué observar: la capacidad de carga estimada y cuánto cambia si se quitan los últimos diez años

**La idea clave:** Sin resolver la ecuación, el signo de f entre los equilibrios dice hacia dónde va cada solución.

## Parte 2 · Ecuaciones lineales de orden n

El principio de superposición y la teoría de espacios vectoriales vuelven sistemático lo que en primer orden eran trucos.

### 04. La teoría de las ecuaciones lineales de orden n

Las soluciones forman un espacio vectorial de dimensión n, y el wronskiano decide cuándo se tiene una base.

- Ecuaciones lineales homogéneas y no homogéneas
- El principio de superposición
- Independencia lineal de funciones en un intervalo y el wronskiano
- El espacio de soluciones tiene dimensión n (con existencia y unicidad, que se demuestra en el capítulo 9)
- La fórmula de Abel para el wronskiano
- Reducción de orden: de una solución conocida a la segunda
- Solución general = homogénea + particular

**Laboratorios**

- Wronskiano en vivo: elige dos o tres funciones y mira su wronskiano en un intervalo, y cuándo se anula
- Superposición: combina dos soluciones con coeficientes que arrastras y mira que siguen siendo solución
- La fórmula de Abel: cambia el coeficiente p(x) y mira el wronskiano calculado numéricamente seguir exactamente C·e^(−∫p), y por qué si se anula en un punto se anula en todos
- Reducción de orden: elige una solución conocida y₁ y mira la sustitución y = v·y₁ paso a paso hasta la segunda solución, con las dos dibujadas

**Prácticas**

- Con SymPy, calcula el wronskiano de {eˣ, xeˣ, x²eˣ} y de {x, x²} en [−1, 1] con `wronskian`. Qué observar: que el segundo se anula en x = 0 aunque las funciones son independientes, porque no son soluciones de una misma ecuación con coeficientes continuos

**La idea clave:** Resolver una lineal homogénea de orden n es encontrar n soluciones independientes: una base.

### 05. Coeficientes constantes y oscilaciones

El polinomio característico, los métodos para la ecuación no homogénea y el oscilador amortiguado y forzado.

- El polinomio característico: raíces reales, repetidas y complejas
- El método de los coeficientes indeterminados
- Variación de parámetros
- La ecuación de Cauchy-Euler
- El oscilador armónico: resortes y circuitos RLC
- Amortiguamiento subcrítico, crítico y sobreamortiguado
- Oscilaciones forzadas, batidos y resonancia

**Laboratorios**

- Oscilador amortiguado: mueve la masa, la constante del resorte y el amortiguamiento, y mira las raíces del polinomio característico moverse en el plano complejo junto con la solución
- Resonancia: barre la frecuencia de la fuerza externa y mira cómo crece la amplitud cerca de la frecuencia natural
- Coeficientes indeterminados: elige el lado derecho (polinomio, exponencial o seno), predice la forma de la solución particular y mira a la página confirmarla o multiplicar por x cuando choca con la homogénea
- Batidos: suma dos frecuencias cercanas y mira la envolvente lenta; acércalas hasta que coincidan y mira el batido volverse un crecimiento lineal
- Cauchy-Euler: cambia los coeficientes y mira lado a lado las soluciones en x y la ecuación de coeficientes constantes que resulta con x = eᵗ

**Prácticas**

- Con SymPy, resuelve my'' + cy' + ky = F cos(ωt) en forma simbólica y grafica la amplitud estacionaria contra ω para tres valores de c. Qué observar: que el pico se hace más alto y estrecho cuando c baja, y que con c = 0 la amplitud crece sin cota en ω = √(k/m)

**La idea clave:** En coeficientes constantes, todo se reduce a las raíces de un polinomio: eˡᵗ es la solución de prueba.

### 06. La transformada de Laplace

Convertir una ecuación diferencial en una ecuación algebraica, con entradas que se encienden, se apagan o golpean.

- Funciones seccionalmente continuas y de orden exponencial
- Definición, transformadas elementales y existencia
- Propiedades: linealidad, traslaciones, derivadas e integrales
- La transformada inversa y las fracciones parciales
- La función de Heaviside y la delta de Dirac
- La convolución y la función de transferencia
- El teorema de solución: problemas de valor inicial de cualquier orden

**Laboratorios**

- Entradas por tramos: dibuja una fuerza que se enciende y se apaga, y mira la respuesta del oscilador con su transformada al lado
- Un golpe: aplica un impulso de duración cada vez más corta y mira cómo la respuesta se acerca a la de la delta de Dirac
- Fracciones parciales: escribe un cociente de polinomios y mira la descomposición paso a paso, con la transformada inversa de cada término
- La convolución: desliza una función reflejada sobre la otra y mira el área del producto construir f * g punto a punto
- ¿Existe la transformada? Elige f(t) y un s real y mira el área bajo e^(−st)·f(t); con f = e^(t²) mira que ningún s la hace finita

**Prácticas**

- Con SymPy, usa `laplace_transform` e `inverse_laplace_transform` para resolver y'' + y = u(t − π), y(0) = y'(0) = 0, y compara con `solve_ivp`. Qué observar: que la solución exacta y la numérica coinciden y que la derivada tiene un quiebre en t = π

**La idea clave:** La transformada de Laplace convierte derivar en multiplicar por s, y las condiciones iniciales entran solas.

## Parte 3 · Series y funciones especiales

Cuando los coeficientes varían no hay fórmula cerrada: la solución es una serie de potencias, y de ahí nacen Legendre, Bessel y Hermite.

### 07. Soluciones en series alrededor de un punto ordinario

Proponer una serie de potencias, encontrar la recurrencia de los coeficientes y saber dónde converge.

- Coeficientes variables: casos con soluciones elementales
- Puntos ordinarios y puntos singulares
- El método de la serie de potencias y la fórmula de recurrencia (las series de potencias están en Sucesiones y series)
- El radio de convergencia garantizado
- La ecuación de Airy
- La ecuación de Legendre y sus polinomios
- La ecuación de Hermite y sus polinomios

**Laboratorios**

- Serie en construcción: añade términos a la serie de la ecuación de Airy y mira hasta dónde la suma parcial sigue a la solución
- Polinomios de Legendre: mueve el grado y mira sus raíces y su ortogonalidad en [−1, 1]
- El radio garantizado: mueve las singularidades de los coeficientes en el plano complejo y mira el disco donde la serie converge, aunque la ecuación y la solución sean reales
- La recurrencia de Hermite: escribe a₀ y a₁ y mira la fórmula de recurrencia generar un coeficiente tras otro; elige el parámetro entero y mira la serie cortarse en un polinomio

**Prácticas**

- Con SymPy, obtén los primeros 20 coeficientes de la serie de y'' − xy = 0 con la recurrencia y compara la suma parcial con `scipy.special.airy`. Qué observar: hasta qué x la suma parcial es buena y cómo se aleja después

**La idea clave:** Una serie de potencias convierte la ecuación diferencial en una recurrencia para los coeficientes.

### 08. Puntos singulares regulares: Frobenius, Bessel y la hipergeométrica

Series con exponentes no enteros, la ecuación indicial y las funciones especiales que aparecen en la física.

- Puntos singulares regulares e irregulares
- El método de Frobenius y la ecuación indicial
- Los tres casos de raíces indiciales y el logaritmo
- La ecuación de Bessel y las funciones de Bessel de primera y segunda especie
- Propiedades de los polinomios de Legendre y de las funciones de Bessel
- Clasificación por singularidades: la ecuación hipergeométrica y sus casos (Gegenbauer, Legendre)
- Un punto singular irregular y la solución asintótica (las series asintóticas están en Variable compleja)

**Laboratorios**

- Funciones de Bessel: mueve el orden ν y mira cómo cambian Jᵥ e Yᵥ, sus ceros y su decaimiento
- Ecuación indicial: elige los coeficientes cerca del punto singular y mira las dos raíces y qué tipo de segunda solución hace falta
- Frobenius término a término: mira la serie xʳ·Σ aₙxⁿ de la ecuación de Bessel construirse coeficiente a coeficiente y pegarse a Jᵥ cerca de 0
- La hipergeométrica: elige a, b y c y mira a la página reconocer los casos especiales (Legendre, Gegenbauer, funciones elementales) y graficar la solución
- Un punto singular irregular: compara la serie asintótica con la solución numérica y mira el número óptimo de términos, después del cual el error empieza a crecer

**Prácticas**

- Con `scipy.special.jv` y `jn_zeros`, grafica J₀, J₁ y J₂ y lista sus primeros cinco ceros. Qué observar: que la distancia entre ceros consecutivos se acerca a π, la huella de que Jᵥ se parece a un coseno amortiguado

**La idea clave:** Cerca de un punto singular regular, la solución es una potencia xʳ por una serie, y r sale de la ecuación indicial.

## Parte 4 · Teoría general, sistemas y estabilidad

Por qué hay solución, cómo se escriben los sistemas con matrices y cómo se predice el largo plazo sin resolver.

### 09. Existencia y unicidad de soluciones

El teorema de Picard-Lindelöf demostrado, la dependencia de los datos iniciales y lo que pasa cuando falla.

- La forma integral del problema de valor inicial
- La condición de Lipschitz
- Las poligonales de Euler y las iteraciones de Picard
- El teorema de existencia y unicidad, con su demostración
- La desigualdad de Gronwall y la dependencia continua de los datos iniciales (el enunciado general sin demostración)
- Prolongación de soluciones y explosión en tiempo finito
- Cuando no hay unicidad: y' = √|y| (la existencia sin Lipschitz, el teorema de Peano, está en Análisis funcional)

**Laboratorios**

- Iteraciones de Picard: mira cómo cada iterada se pega más a la solución en un intervalo que se va ensanchando
- Explosión: resuelve y' = y² desde distintos valores iniciales y mira el tiempo en que la solución se va al infinito
- Sin unicidad: en y' = √|y| con y(0) = 0, elige el instante en que la solución despega del cero y mira la familia infinita de soluciones con el mismo valor inicial
- Gronwall: perturba el valor inicial y mira la separación entre las dos soluciones quedar siempre bajo la cota |δ|·e^(Lt)
- El intervalo del teorema: cambia f y el rectángulo, y la calculadora estima la constante de Lipschitz L, la cota M y el intervalo de existencia h = min(a, b/M), comparado con el que tiene la solución real

**Prácticas**

- Con SymPy, calcula las primeras seis iteraciones de Picard de y' = y, y(0) = 1. Qué observar: que son las sumas parciales de la serie de eˣ

**La idea clave:** Si el campo es de Lipschitz, por cada punto pasa exactamente una solución.

### 10. Sistemas lineales y la exponencial de una matriz

Escribir cualquier ecuación lineal como un sistema de primer orden y resolverlo con la matriz fundamental.

- De una ecuación de orden n a un sistema de primer orden
- La matriz fundamental y el espacio de soluciones
- Valores y vectores propios para resolver x' = Ax (la teoría general y la forma de Jordan están en Álgebra lineal avanzada)
- La exponencial de una matriz
- La matriz fundamental vía la transformada de Laplace
- La fórmula de variación de parámetros (fórmula de Cauchy) para el sistema no homogéneo
- El sistema adjunto (conjugado)

**Laboratorios**

- La exponencial de una matriz: arrastra las entradas de A y mira cómo e^(tA) transforma un cuadrado del plano con el tiempo
- Dos tanques conectados: cambia los caudales y mira la concentración en cada uno
- De orden n a sistema: escribe una ecuación de tercer orden y mira a la página convertirla en x' = Ax, con la matriz compañera y su polinomio característico, que es el de la ecuación
- La fórmula de Cauchy: aplica una fuerza a un sistema 2×2 y mira la integral acumular, paso a paso, la respuesta a cada pequeño impulso

**Prácticas**

- Con `scipy.linalg.expm`, calcula e^(tA) para una matriz 3×3 y compárala con la solución de `solve_ivp`. Qué observar: que coinciden, y cuánto más rápido es usar la exponencial para muchos valores de t

**La idea clave:** Un sistema lineal x' = Ax se resuelve con x(t) = e^(tA) x(0), y los valores propios de A dicen cómo se mueve.

### 11. El plano de fase

Dibujar todas las soluciones de un sistema de dos ecuaciones y clasificar sus equilibrios.

- Sistemas autónomos y órbitas
- Los equilibrios de los sistemas lineales 2×2: nodo, silla, foco, centro
- El diagrama de traza y determinante
- Linealización de un sistema no lineal cerca de un equilibrio
- Depredadores y presas: el modelo de Lotka-Volterra
- El péndulo con y sin rozamiento
- Ciclos límite: el oscilador de van der Pol

**Laboratorios**

- Traza y determinante: arrastra un punto por el diagrama y mira cambiar el retrato de fase del sistema lineal
- Lotka-Volterra: cambia las tasas de nacimiento y caza y mira las órbitas cerradas y las poblaciones en el tiempo
- Van der Pol: elige el parámetro μ y mira cómo todas las órbitas caen al mismo ciclo
- El péndulo: suéltalo con distinta energía y mira en el plano de fase las órbitas cerradas, la separatriz y las que dan la vuelta; añade rozamiento y mira las espirales
- Linealización: haz zoom sobre un equilibrio de un sistema no lineal y compara lado a lado su retrato de fase con el del sistema lineal de su jacobiano

**Prácticas**

- Con Matplotlib (`streamplot`) y `solve_ivp`, dibuja el retrato de fase del péndulo amortiguado. Qué observar: que las órbitas giran en espiral hacia los equilibrios de abajo y que el de arriba es una silla

**La idea clave:** El retrato de fase muestra todas las soluciones a la vez, y los equilibrios con su linealización lo organizan.

### 12. Introducción a la teoría de la estabilidad

Cuándo una perturbación pequeña se apaga y cuándo crece, con los valores propios, Routh-Hurwitz y Lyapunov.

- Estabilidad, estabilidad asintótica e inestabilidad
- El criterio de los valores propios para sistemas lineales
- El criterio de Routh-Hurwitz: decidir sin calcular las raíces
- Estabilidad por la primera aproximación y el teorema de Hartman-Grobman (enunciado)
- Funciones de Lyapunov
- Aplicaciones: el control de un péndulo y un modelo de epidemia SIR

**Laboratorios**

- Routh-Hurwitz: mueve los coeficientes de un polinomio de grado 3 y mira la región de estabilidad junto con las raíces en el plano complejo
- Una función de Lyapunov: mira sus curvas de nivel sobre el retrato de fase y cómo las órbitas cruzan siempre hacia adentro
- Una epidemia SIR con semilla: simula contagios y recuperaciones al azar, repite con varias semillas y mira cuándo el equilibrio sin enfermos es estable según R₀
- Cuando la linealización no decide: en un equilibrio con valores propios imaginarios puros, mira a la linealización predecir un centro mientras el sistema real gira en espiral hacia dentro o hacia fuera según un término cúbico que mueves
- El péndulo invertido: mueve la ganancia del controlador y mira los valores propios cruzar el eje imaginario mientras el péndulo se sostiene o se cae

**Prácticas**

- Con NumPy, genera mil polinomios cúbicos al azar, decide su estabilidad con las condiciones de Routh-Hurwitz y compáralo con `numpy.roots`. Qué observar: que los dos criterios coinciden en todos los casos sin haber calculado una sola raíz con el primero

**La idea clave:** Un equilibrio es estable si todos los valores propios tienen parte real negativa; Lyapunov lo prueba sin linealizar.
