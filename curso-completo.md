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

---

# Qué es una ecuación diferencial

*Un café que se enfría, un hueso que pierde carbono 14 o una población que crece obedecen una regla que no dice cuánto vale la cantidad, sino cómo cambia en cada instante. Este capítulo da nombre a esa regla (la ecuación diferencial), clasifica las ecuaciones por orden y linealidad, distingue la solución general de la particular, enseña a leerla dibujando flechas (el campo de direcciones y las isoclinas) y la resuelve a pasos con el método de Euler.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html.

El material de Matemática está en proceso de curado: puede tener errores.

Sirve un café a $90\,{}^\circ\mathrm{C}$ y déjalo sobre una mesa donde la temperatura es de $20\,{}^\circ\mathrm{C}$. Al principio baja rápido; media hora después apenas cambia. Nadie le entregó a la taza una fórmula de la temperatura en cada minuto. Lo único que la naturaleza «sabe» es una **regla de cambio**: cuánto baja la temperatura en el instante siguiente según cómo esté ahora. Una **ecuación diferencial** (*differential equation*) es esa regla escrita con símbolos: una ecuación cuya incógnita es una función y que contiene sus derivadas.

Este capítulo parte del café y de un hueso antiguo, convierte los dos en ecuaciones y, con ellos, construye las herramientas del curso: clasificar, entender qué es una solución, mirar el campo de flechas que define una ecuación y recorrerlo a pasos. Se supone lo de [Cálculo](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html) (derivadas y técnicas de integración). No hace falta física: cada modelo se deduce aquí, con sus unidades.

## Una ley de cambio: el enfriamiento de Newton y la desintegración radiactiva

> **Imagínalo así.** Una cuenta de ahorros con interés continuo. No necesitas una fórmula del saldo en cada día para saber cómo se comporta: te basta la regla «en cada instante, el saldo crece a un ritmo proporcional a lo que ya hay». Con esa regla, el saldo de dentro de un año queda determinado. La ecuación diferencial es la regla; la solución es el saldo en cada día, el «plato terminado» que sale de la receta.

En 1701 Isaac Newton publicó, sin firmar, un artículo sobre una escala de temperaturas en el que ya aparece la idea del enfriamiento: un cuerpo caliente pierde calor más rápido cuanto mayor es la diferencia con su entorno. Escrita como hoy se usa, la **ley de enfriamiento de Newton** (*Newton's law of cooling*) dice que la rapidez con que cambia la temperatura $T(t)$ es proporcional a la diferencia con la temperatura ambiente $T_a$:

$$
T'(t)=-k\,\bigl(T(t)-T_a\bigr),\qquad k>0.\tag{1.1}
$$

El signo menos dice que, si el café está más caliente que el ambiente ($T>T_a$), la temperatura baja ($T'<0$). Las unidades cuadran: $T'$ se mide en $^\circ\mathrm{C}$ por minuto, $T-T_a$ en $^\circ\mathrm{C}$, y por eso $k$ se mide en $\text{min}^{-1}$ (por minuto). El valor de $k$ depende de la taza, del material y del aire, y se mide con un termómetro. Es un modelo, no una ley exacta: un café real también pierde calor por evaporación y radiación.

**Observación 1.1** (La galería). **El café** (entra aquí; vuelve en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html), como ecuación lineal, y en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): $T'=-k(T-T_a)$ con $T_0=T(0)=90\,{}^\circ\mathrm{C}$, $T_a=20\,{}^\circ\mathrm{C}$ y $k=0{,}1\ \text{min}^{-1}$.

*Diagrama: **El modelo y su regla.** A la izquierda, la taza a temperatura $T(t)$ sobre una mesa a $T_a=20\,{}^\circ\mathrm{C}$, con el calor que se pierde. A la derecha, la regla: $T'$ contra $T$ es una recta que vale cero en $T=T_a$ (círculo lleno: ahí no hay cambio), $-2\,{}^\circ\mathrm{C}$ por minuto a $40\,{}^\circ\mathrm{C}$ y $-7\,{}^\circ\mathrm{C}$ por minuto a $90\,{}^\circ\mathrm{C}$. Cuanto más caliente, más rápido se enfría.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-1))

Con $k=0{,}1$ la regla da números concretos. A $90\,{}^\circ\mathrm{C}$ el café pierde $0{,}1\cdot70=7$ grados por minuto; cuando llega a $40\,{}^\circ\mathrm{C}$, solo $0{,}1\cdot20=2$ por minuto; a $20\,{}^\circ\mathrm{C}$ no pierde nada. Antes de resolver la ecuación, **apuesta**.

> **Laboratorio interactivo: Predice el enfriamiento: apuesta cuánto tarda el café de 90 °C en bajar a 40 °C y compara con la curva exponencial**
>
> Mueve tu apuesta (en minutos) con el primer deslizador. Después, si quieres, cambia la temperatura ambiente $T_a$ y la constante $k$, y vuelve a apostar. Cuando estés listo, pulsa «Ver la curva»: aparece la solución y el instante exacto en que llega a 40 °C, con tu error. Si mueves $T_a$ o $k$, la curva se oculta y tienes que apostar de nuevo. Arranca con los datos de la galería: $T_a=20$ y $k=0{,}1$.
>
> El café arranca en T₀ = 90 °C. Primero mueve tu apuesta, después pulsa «Ver la curva». Si cambias Tₐ o k, la curva se oculta y apuestas de nuevo.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-lab-1

### Resolver la ecuación

Hay un truco que conviene ver desde ya. Sea $u(t)=T(t)-T_a$. Como $T_a$ es constante, $u'=T'$, y la ecuación [(1.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-newton) se vuelve $u'=-ku$. Todo se reduce a la ecuación $y'=ky$, y esa se resuelve del todo, sin más herramientas que la derivada del producto.

**Teorema 1.2** (las soluciones de y′ = ky). Sea $k$ una constante y sea $y$ una función derivable en un intervalo $I$ con $y'(t)=k\,y(t)$ para todo $t\in I$. Entonces existe una constante $C$ tal que $y(t)=Ce^{kt}$ para todo $t\in I$. Recíprocamente, cada función $Ce^{kt}$ es solución.

**Demostración · [Teorema 1.2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-exp).** *Idea:* se multiplica por $e^{-kt}$ para que la ecuación diga «una cierta derivada es cero».

El recíproco es una derivada: $(Ce^{kt})'=kCe^{kt}$. Para el directo, sea $z(t)=y(t)e^{-kt}$. Por la regla del producto,

$$
z'(t)=y'(t)e^{-kt}-k\,y(t)e^{-kt}=\bigl(y'(t)-k\,y(t)\bigr)e^{-kt}=0 .
$$

Una función derivable con derivada nula en un intervalo es constante (teorema del valor medio, *mean value theorem*): $z\equiv C$. Entonces $y(t)=z(t)e^{kt}=Ce^{kt}$. $\blacksquare$

∎

Volviendo al café: $u(t)=Ce^{-kt}$, es decir $T(t)=T_a+Ce^{-kt}$, y con $T(0)=T_0$ se obtiene $C=T_0-T_a$:

$$
T(t)=T_a+(T_0-T_a)\,e^{-kt}.\tag{1.2}
$$

**Ejemplo 1.3** (cuánto tarda el café en llegar a 40 °C). Con los datos de la galería, $T(t)=20+70e^{-0{,}1t}$. Para $T(t)=40$ hay que resolver $70e^{-0{,}1t}=20$, es decir $e^{-0{,}1t}=\tfrac27$, y de ahí $t=10\ln 3{,}5=12{,}527630$ minutos. A los $10$ minutos el café está a $T(10)=45{,}751561\,{}^\circ\mathrm{C}$ y a los $30$ minutos a $23{,}485095\,{}^\circ\mathrm{C}$: casi en el ambiente, pero sin llegar nunca a él.

*Diagrama: **La solución del café.** La curva baja desde $90\,{}^\circ\mathrm{C}$ y se acerca sin tocarla a la recta de $20\,{}^\circ\mathrm{C}$. Los dos puntos marcan $T(10)=45{,}75$ y el instante $12{,}53$ min en que cruza $40\,{}^\circ\mathrm{C}$. La pendiente se hace cada vez más suave, porque la regla $T'=-0{,}1(T-20)$ pide cada vez menos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-2))

Dos cafés con temperaturas iniciales distintas jamás se encuentran. Eso no es evidente en la fórmula y se demuestra con la misma ecuación:

**Proposición 1.4** (dos cafés no se cruzan). Sean $T_1$ y $T_2$ soluciones de [(1.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-newton) en un intervalo $I$. Si $T_1(t^*)=T_2(t^*)$ para algún $t^*\in I$, entonces $T_1=T_2$ en todo $I$. En consecuencia, un café que parte por encima de $T_a$ se queda siempre por encima, y uno que parte por debajo se queda por debajo, y los dos tienden a $T_a$ cuando $t\to\infty$.

**Demostración · [Proposición 1.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-no-cruzan).** Sea $u=T_1-T_2$. Restando las dos ecuaciones, $u'=-k(T_1-T_a)+k(T_2-T_a)=-ku$. Por el [Teorema 1.2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-exp), $u(t)=Ce^{-kt}$. Si $u(t^*)=0$ entonces $Ce^{-kt^*}=0$, y como la exponencial nunca es cero, $C=0$ y $u\equiv0$.

Además, la función constante $T\equiv T_a$ es solución ($T'=0=-k\cdot0$). Una solución distinta de ella no puede tocarla: si parte por encima, queda por encima. Por último, por la fórmula [(1.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-cafe), $T(t)-T_a=(T_0-T_a)e^{-kt}\to0$ porque $k>0$. $\blacksquare$

∎

### El carbono 14: la misma ecuación, otra historia

Un átomo de carbono 14 es **radiactivo** (*radioactive*): en cualquier instante tiene una cierta probabilidad de transformarse, y esa probabilidad no depende de cuánto lleve existiendo. En un intervalo corto $\Delta t$ cada átomo se desintegra con probabilidad cercana a $k\,\Delta t$, así que, de $N$ átomos, desaparecen en promedio $kN\,\Delta t$. Pasando al límite, la cantidad $N(t)$ obedece

$$
N'(t)=-k\,N(t),\tag{1.3}
$$

con $k>0$ la **constante de desintegración** (*decay constant*). Es la ecuación del teorema, con $k$ negativo. La **vida media** (*half-life*) es el tiempo en que queda la mitad: $N(\tau)=N_0/2$ da $e^{-k\tau}=\tfrac12$, de modo que $k=\ln 2/\tau$. Para el carbono 14, $\tau\approx5730$ años, así que

$$
k=\frac{\ln2}{5730}=1{,}209681\cdot10^{-4}\ \text{por año}.
$$

**Observación 1.5** (La galería). **El carbono 14** (entra aquí; vuelve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): $N'=-kN$ con vida media de $5730$ años.

Cada vida media divide por dos lo que queda: a los $11\,460$ años queda el $25\,\%$ y a los $19\,034{,}6$ años el $10\,\%$. Los seres vivos reponen carbono 14 del aire mientras viven; al morir dejan de hacerlo y su reloj empieza a correr. Midiendo qué fracción queda en un hueso o en una madera se despeja el tiempo transcurrido: esa es la **datación por radiocarbono** (*radiocarbon dating*), desarrollada por Willard Libby a fines de los años cuarenta. Pasados unos $50\,000$ años queda menos del $0{,}3\,\%$ y la medición deja de ser fiable. Las edades de radiocarbono se publican con una vida media convencional de $5568$ años y se corrigen con curvas de calibración, de modo que no coinciden exactamente con los años del calendario.

*Diagrama: **Una vida media, dos, tres.** La fracción de carbono 14 que queda baja a $\tfrac12$ a los $5730$ años, a $\tfrac14$ a los $11\,460$ y a $\tfrac18$ a los $17\,190$. Es una exponencial: cada tramo de $5730$ años divide por dos lo que había al empezar el tramo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-3))

Dos fenómenos sin relación, un mismo molde: $y'=ky$. Con $k<0$, la cantidad decae (el café respecto del ambiente, el carbono 14); con $k>0$ crece (la cuenta de ahorros, una colonia de bacterias con alimento sobrado).

## Orden, linealidad y la clasificación de las ecuaciones

**Definición 1.6** (ecuación diferencial ordinaria, orden). Una **ecuación diferencial ordinaria** (*ordinary differential equation*, EDO; en inglés, ODE) es una ecuación que relaciona una variable independiente $x$, una función desconocida $y(x)$ y algunas de sus derivadas: $F\bigl(x,y,y',\dots,y^{(n)}\bigr)=0$. Su **orden** (*order*) es el de la derivada más alta que aparece. Si la incógnita depende de varias variables y aparecen derivadas parciales, la ecuación es **en derivadas parciales** (*partial differential equation*, EDP).

La palabra «ordinaria» solo dice que hay una variable independiente. Las ecuaciones en derivadas parciales, como las del calor o de la membrana de un tambor, se estudian en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html). Casi siempre se puede **despejar** la derivada de mayor orden y escribir la ecuación en **forma normal** (*normal form*), $y^{(n)}=f\bigl(x,y,\dots,y^{(n-1)}\bigr)$, que es la que se estudia y la que usan los programas.

**Definición 1.7** (ecuación lineal, homogénea y autónoma). Una EDO es **lineal** (*linear*) si puede escribirse

$$
a_n(x)\,y^{(n)}+\dots+a_1(x)\,y'+a_0(x)\,y=g(x),
$$

es decir, si la incógnita y sus derivadas aparecen solo a la primera potencia, sin multiplicarse entre sí y sin entrar en una función como $\operatorname{sen}$ o $e^{(\cdot)}$. Los coeficientes $a_i$ y el término $g$ pueden depender de $x$. Si $g\equiv0$ es **homogénea** (*homogeneous*); si no, **no homogénea**. Si no es lineal, es **no lineal** (*nonlinear*). Se llama **autónoma** (*autonomous*) si $x$ no aparece explícitamente: $y'=f(y)$.

La linealidad se mide **en $y$ y sus derivadas, no en $x$**: $y''+x^2y=\operatorname{sen}x$ es lineal, aunque haya un $x^2$ y un seno, porque $x^2$ y $\operatorname{sen}x$ solo multiplican a $y$ o hacen de término independiente. En cambio $y\,y'=1$ no lo es: contiene un producto de la incógnita con su derivada. La palabra «homogénea» tiene un segundo sentido en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html), no relacionado con este.

| Ecuación | Orden | ¿Lineal? | ¿Autónoma? |
|---|---|---|---|
| $T'=-k(T-T_a)$ | 1 | sí, no homogénea si $T_a\neq0$ | sí |
| $N'=-kN$ | 1 | sí, homogénea | sí |
| $y''+x^2y=\operatorname{sen}x$ | 2 | sí, coeficiente variable | no |
| $y\,y'=1$ | 1 | no: producto $y\,y'$ | sí |
| $y'=y^2$ | 1 | no: $y^2$ | sí |
| $y''+\operatorname{sen}y=0$ | 2 | no: $\operatorname{sen}y$ | sí |
| $y'''-3y''+2y'=e^{x}$ | 3 | sí, coeficientes constantes | no |
| $y'=x^2+y^2$ | 1 | no: $y^2$ | no |

La clasificación dice qué herramienta usar. Las de primer orden se atacan con los métodos del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html) y se modelan en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html); las lineales tienen una teoría completa ([cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html)) que se vuelve fórmula cuando los coeficientes son constantes ([cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)) y se traslada a otra variable con Laplace ([cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html)); si los coeficientes varían, se recurre a series ([cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html) y [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html)); y cuando hay varias incógnitas acopladas se escribe un **sistema** de ecuaciones ([cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html), [cap. 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html), [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html)).

*Diagrama: **Cómo clasificar una ecuación.** Primero, si hay una sola variable independiente (si no, es una EDP). Segundo, el orden. Tercero, si es lineal en $y$ y sus derivadas; si no lo es, es no lineal. Si es lineal, se pregunta si los coeficientes son constantes: en ese caso se usa el polinomio característico del cap. 5. Aparte, se mira si la ecuación no menciona $x$: entonces es autónoma.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-4))

## Solución general, solución particular y problema de valor inicial

**Definición 1.8** (solución de una EDO). Una **solución** (*solution*) de $F\bigl(x,y,\dots,y^{(n)}\bigr)=0$ en un intervalo $I$ es una función $\varphi$ definida y $n$ veces derivable en $I$ tal que $F\bigl(x,\varphi(x),\dots,\varphi^{(n)}(x)\bigr)=0$ para todo $x\in I$. La **solución general** (*general solution*) es la familia de soluciones con $n$ constantes arbitrarias que describe todas las demás, y una **solución particular** (*particular solution*) es la que resulta al fijar esas constantes.

Que la solución exista **en un intervalo** importa. La función $y=1/(1-x)$ cumple $y'=1/(1-x)^2=y^2$, pero solo en los intervalos donde $1-x\neq0$: en $(-\infty,1)$ o en $(1,\infty)$, no en todo $\mathbb R$, porque se va al infinito en $x=1$. Una solución es una función *con su intervalo*.

**Observación 1.9** (La galería). **Explosión** ($y'=y^2$ con $y(0)=y_0$) **y sin unicidad** ($y'=\sqrt{\lvert y\rvert}$ con $y(0)=0$) se adelantan aquí como advertencia; entran en la galería en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html), donde se estudian. La primera tiene soluciones que dejan de existir en tiempo finito; la segunda, varias soluciones con el mismo dato inicial.

Una ecuación de orden $n$ tiene, en general, una familia con $n$ constantes, y en las lineales esa familia contiene **todas** las soluciones. En las no lineales puede haber alguna fuera de la familia, una **solución singular** (*singular solution*); el laboratorio 4 muestra un caso. Para escoger una solución particular se da el valor de la función (y de sus derivadas, si el orden es mayor) en un punto:

**Definición 1.10** (problema de valor inicial). Un **problema de valor inicial** (*initial value problem*, PVI; en inglés, IVP) de orden $n$ es una EDO de orden $n$ junto con $n$ condiciones en un mismo punto $x_0$: $y(x_0)=y_0$, $y'(x_0)=y_1$, …, $y^{(n-1)}(x_0)=y_{n-1}$.

**Ejemplo 1.11** (un PVI de orden 1 y otro de orden 2). **Orden 1.** $y'=x$ se resuelve integrando: $y=\tfrac12x^2+C$, la solución general (una constante). La condición $y(1)=3$ da $\tfrac12+C=3$, es decir $C=\tfrac52$, y la solución particular es $y=\tfrac12x^2+\tfrac52$ (figura siguiente).

**Orden 2.** $y''=6x$ se integra dos veces: $y'=3x^2+C_1$ y $y=x^3+C_1x+C_2$ (dos constantes). Con $y(0)=1$ y $y'(0)=2$ queda $C_2=1$ y $C_1=2$: $y=x^3+2x+1$.

**El café.** La solución general de [(1.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-newton) es $T=T_a+Ce^{-kt}$; el dato $T(0)=90$ da $C=70$ para $T_a=20$.

*Diagrama: **Solución general y solución particular de $y'=x$.** La familia de parábolas $y=\tfrac12x^2+C$ llena el plano: por cada punto pasa una. El dato inicial $y(1)=3$ (punto negro) elige la gruesa, la de $C=\tfrac52$. Nótese que ninguna cruza a otra.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-5))

¿Cuándo hay una y solo una solución por cada dato inicial? El teorema central del capítulo 9 responde. Aquí se enuncia, sin demostración, para el primer orden.

**Teorema 1.12** (existencia y unicidad (enunciado; Picard-Lindelöf)). Sea $f(x,y)$ continua, con $\partial f/\partial y$ también continua, en un rectángulo que contiene a $(x_0,y_0)$ en su interior. Entonces existe $h>0$ y una única solución de $y'=f(x,y)$, $y(x_0)=y_0$, definida en $(x_0-h,x_0+h)$.

La demostración, con la desigualdad de Lipschitz y las iteraciones de Picard, está en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html). Dos precisiones. La existencia es **local**: el intervalo $(x_0-h,x_0+h)$ puede ser chico, como en $y'=y^2$, y no hay garantía de que la solución se pueda extender a todo $\mathbb R$. Y la hipótesis sobre $\partial f/\partial y$ es **suficiente, no necesaria** (basta la condición de Lipschitz, [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)); sin algo así la unicidad puede fallar, como en $y'=\sqrt{\lvert y\rvert}$ con $y(0)=0$, donde $\partial f/\partial y$ no está acotada cerca de $y=0$ y pasan por $(0,0)$ la solución $y\equiv0$ y las curvas que despegan de ella en cualquier instante. De esta unicidad sale una consecuencia visual que ya vimos con el café:

**Corolario 1.13** (las soluciones no se cruzan). Si $f$ y $\partial f/\partial y$ son continuas en una región, dos soluciones de $y'=f(x,y)$ cuyas gráficas se tocan en un punto de la región coinciden en un entorno de ese punto.

**Demostración · [Corolario 1.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-corolario-cruces).** Si las gráficas de $\varphi_1$ y $\varphi_2$ pasan por $(x^*,y^*)$, las dos son soluciones del PVI con dato $y(x^*)=y^*$. Por la unicidad del [Teorema 1.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-eu), coinciden cerca de $x^*$. $\blacksquare$

∎

(Que coincidan en todo su dominio común requiere el argumento de prolongación del cap. 9.)

### Práctica (en la terminal): Resolver el enfriamiento de Newton con solve_ivp para varias temperaturas iniciales

Vas a crear la carpeta de prácticas del curso, `edo`, con su entorno virtual. Todas las prácticas del curso la usan. Necesitas Python 3.10 o más reciente.

```
# Windows
mkdir $HOME\edo
cd $HOME\edo
python -m venv .venv
.venv\Scripts\activate
pip install numpy scipy matplotlib sympy

# macOS y Linux
mkdir -p ~/edo
cd ~/edo
python3 -m venv .venv
source .venv/bin/activate
pip install numpy scipy matplotlib sympy
```

1. Guarda este programa como `enfriamiento.py` dentro de la carpeta.

```
import sys
import numpy as np
import matplotlib.pyplot as plt
import sympy as sp
from scipy.integrate import solve_ivp

sys.stdout.reconfigure(encoding="utf-8")

k, Ta = 0.1, 20.0                      # por minuto, y °C

def cafe(t, T):
    return -k * (T - Ta)

T0s = [90, 70, 50, 30, 10, 0]           # temperaturas iniciales, de mayor a menor
t = np.linspace(0, 60, 601)
curvas = []
fig, ax = plt.subplots(figsize=(7, 4.2))
for T0 in T0s:
    sol = solve_ivp(cafe, (0, 60), [T0], t_eval=t, rtol=1e-10, atol=1e-12)
    curvas.append(sol.y[0])
    ax.plot(sol.t, sol.y[0], label=f"T0 = {T0} °C")
ax.axhline(Ta, ls="--", color="gray", label="ambiente")
ax.set_xlabel("t (min)")
ax.set_ylabel("T (°C)")
ax.legend()
fig.tight_layout()

C = np.array(curvas)
print("Las curvas conservan su orden en todos los instantes:", bool(np.all(np.diff(C, axis=0) < 0)))
print("Distancia a la temperatura ambiente en t = 60:", np.round(np.abs(C[:, -1] - Ta), 4))
exacta = Ta + (np.array(T0s)[:, None] - Ta) * np.exp(-k * t)
print("Error máximo contra la fórmula exacta:", f"{np.abs(C - exacta).max():.2e}")

# El instante en que el café de 90 °C llega a 40 °C (evento)
def a40(t, T):
    return T[0] - 40.0

a40.terminal = True
a40.direction = -1
ev = solve_ivp(cafe, (0, 60), [90.0], events=a40, rtol=1e-10, atol=1e-12)
print(f"Llega a 40 °C en t = {ev.t_events[0][0]:.6f} min (10·ln 3,5 = {10 * np.log(3.5):.6f})")

# La solución exacta, con SymPy
tt = sp.symbols("t")
kk, TT = sp.symbols("k T_a", positive=True)
T = sp.Function("T")
print(sp.dsolve(sp.Eq(T(tt).diff(tt), -kk * (T(tt) - TT)), T(tt), ics={T(0): 90}))

plt.savefig("enfriamiento.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python enfriamiento.py
```

En esta máquina imprimió lo siguiente y guardó `enfriamiento.png`:

```
Las curvas conservan su orden en todos los instantes: True
Distancia a la temperatura ambiente en t = 60: [0.1735 0.1239 0.0744 0.0248 0.0248 0.0496]
Error máximo contra la fórmula exacta: 1.95e-09
Llega a 40 °C en t = 12.527630 min (10·ln 3,5 = 12.527630)
Eq(T(t), T_a + (90 - T_a)*exp(-k*t))
```

3. Cambia `k` a `0.3` y la lista de temperaturas iniciales, por ejemplo a `[90, 25, 20, 15, 0]`, y vuelve a ejecutar.

**Qué observar:** todas las curvas tienden a $20\,{}^\circ\mathrm{C}$ y ninguna cruza a otra (la primera línea impresa), como dice la [Proposición 1.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-no-cruzan). Con $T_0=20$ la curva es una recta horizontal: es la solución constante. SymPy devuelve la misma fórmula que se dedujo a mano, y el integrador numérico (**RK45**, un método de la familia Runge-Kutta, con tolerancias chicas) coincide con ella con un error del orden de $10^{-9}$.

## El campo de direcciones y las isoclinas

> **Imagínalo así.** Un río visto desde arriba, con una flecha pintada en cada punto de la superficie que indica hacia dónde va la corriente. Si dejas caer una hoja en cualquier lugar, no necesitas ninguna fórmula para saber qué hará: sigue las flechas. El recorrido de la hoja es una solución; el mapa de flechas es el **campo de direcciones**.

La ecuación $y'=f(x,y)$ dice, sin resolverla, qué pendiente tiene toda solución que pase por el punto $(x,y)$: la pendiente es $f(x,y)$. Eso se puede dibujar.

**Definición 1.14** (campo de direcciones). El **campo de direcciones** (*direction field*, *slope field*) de $y'=f(x,y)$ es el conjunto de segmentos cortos que se dibuja en cada punto $(x,y)$ de una cuadrícula, con pendiente $f(x,y)$. Una función derivable $y=\varphi(x)$ es solución si y solo si su gráfica es tangente al campo en cada uno de sus puntos.

La última frase es la definición de solución dicha con dibujos: en el punto $(x,\varphi(x))$ la pendiente de la gráfica es $\varphi'(x)$, y la ecuación pide que valga $f(x,\varphi(x))$. En el café la pendiente solo depende de $T$ y sale de la tabla:

| $T$ (°C) | 90 | 70 | 50 | 30 | 20 | 10 |
|---|---|---|---|---|---|---|
| $T'=-0{,}1(T-20)$ (°C/min) | $-7$ | $-5$ | $-3$ | $-1$ | $0$ | $+1$ |

Con la **logística** se ve mejor lo que da el campo. Una población $P(t)$ crece proporcionalmente a sí misma mientras hay espacio, pero la tasa por individuo, $P'/P$, baja a medida que se acerca a la capacidad $K$ del entorno: $P'=rP(1-P/K)$. Con $r=K=1$:

$$
P'=P(1-P).\tag{1.4}
$$

**Observación 1.15** (La galería). **La logística** $P'=rP(1-P/K)$ (entra aquí; vuelve en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html), como ecuación de Bernoulli, y en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html), donde se le agrega una cosecha: $P'=P(1-P)-h$).

*Diagrama: **El campo de la logística.** Los segmentos son horizontales en $P=0$ y $P=1$ (ahí $P'=0$), suben entre los dos valores y bajan por encima de $1$ y por debajo de $0$. Las soluciones siguen las flechas: las que parten entre $0$ y $1$ suben hacia $1$; las que parten por encima bajan hacia $1$. A la derecha, la línea de fase: el equilibrio $P=0$ es inestable (hueco) y $P=1$ es estable (lleno).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-6))

Sin ninguna fórmula, el campo cuenta la historia: $P=0$ y $P=1$ son soluciones constantes; entre ellas la población crece y se acerca a $1$ sin pasarse; por encima de $1$ decrece hacia $1$. La técnica de leer así el signo de $f$ es el corazón del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html).

### La leyenda de los dibujos del curso

Desde aquí los dibujos usan siempre la misma convención, que los demás capítulos solo recuerdan. El color nunca va solo: lo acompaña una forma o un rótulo.

*Diagrama: **La leyenda del curso.** El campo de direcciones, en segmentos grises cortos; la solución principal, gruesa, y las demás de la familia, finas; la solución exacta, en verde continuo, contra una aproximación (Euler, Picard), en rojo con puntos; la isoclina, en rojo con guiones; la entrada, en rojo, y la respuesta, en azul; las raíces y polos de un polinomio, con ×, y la zona estable en verde tenue. Los **equilibrios** (*equilibria*): estable, círculo lleno; inestable, hueco; semiestable, medio lleno; silla, hueco con cruz; centro, hueco con punto.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-7))

> **Laboratorio interactivo: Campo de direcciones: elige una ecuación y' = f(x, y), toca un punto inicial y mira la solución que pasa por él**
>
> Elige una ecuación del menú (la del café está primero, con $T_0=90$ en $t=0$) y toca o arrastra sobre el dibujo para cambiar el punto inicial. La curva gruesa sigue las flechas hacia los dos lados; la casilla muestra otras soluciones de la familia. La lectura da la pendiente en el punto inicial y el valor de la solución en una abscisa fija, comparado con la fórmula exacta cuando existe. Con el café, $T(10)=45{,}751561$. Prueba $y'=x^2+y^2$ por $(0,0)$ (la solución explota) y $y'=\sqrt{\lvert y\rvert}$ por $(0,0)$.
>
> Toca o arrastra sobre el dibujo para poner el punto inicial (o usa los deslizadores). La curva gruesa sigue las flechas hacia la derecha y hacia la izquierda.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-lab-2

### Isoclinas

Dibujar flechas en toda una cuadrícula es pesado a mano. Atajo: agrupar los puntos de igual pendiente.

**Definición 1.16** (isoclina). La **isoclina** (*isocline*) de pendiente $m$ de $y'=f(x,y)$ es la curva $f(x,y)=m$. En todos sus puntos las flechas del campo son paralelas, con pendiente $m$.

En la ecuación del café, las isoclinas son rectas horizontales ($T=\text{constante}$). En $y'=x^2+y^2$, son circunferencias $x^2+y^2=m$ con $m>0$. Dibujar unas cuantas con sus flechas da el esqueleto del campo. La isoclina $m=0$ separa las zonas donde las soluciones suben de las zonas donde bajan, y es donde se pueden dar máximos y mínimos.

**Ejemplo 1.17** (las isoclinas de y′ = x − y). La isoclina $m$ es $x-y=m$, la recta $y=x-m$. Se comprueba que $y=x-1+Ce^{-x}$ es la solución general: $y'=1-Ce^{-x}$ y $x-y=1-Ce^{-x}$. Tres hechos salen a la vista:

1. Para $C=0$, la recta $y=x-1$ **es una solución** y a la vez la isoclina $m=1$ (una solución con pendiente $1$ que coincide con su propia isoclina). Por el [Corolario 1.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-corolario-cruces), ninguna otra solución la cruza.
2. Donde una solución corta la isoclina $m=0$ (la recta $y=x$) su tangente es horizontal. Derivando la ecuación, $y''=1-y'$, que vale $1>0$ cuando $y'=0$: ahí hay un **mínimo**. Todos los puntos críticos son mínimos, así que cada solución tiene a lo sumo uno.
3. Para la solución por $(0,1)$, $C=2$, el mínimo está en $x=\ln2=0{,}693147$, con $y=0{,}693147$.

*Diagrama: **Isoclinas de $y'=x-y$.** Las rectas rojas a guiones son las isoclinas $m=-1,0,1,2$: todas las flechas sobre cada una son paralelas. Las curvas azules son soluciones; la gruesa pasa por $(0,1)$ y tiene su mínimo (punto negro) sobre la isoclina $m=0$. La recta $y=x-1$ ($m=1$) es a la vez solución e isoclina.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-8))

Las ecuaciones autónomas tienen una simetría que se lee en el campo: las isoclinas son rectas horizontales, y trasladar una solución en $x$ da otra solución.

**Proposición 1.18** (traslaciones de una autónoma). Si $y=\varphi(x)$ es solución de $y'=f(y)$ en un intervalo $I$, entonces, para cada constante $c$, la función $x\mapsto\varphi(x-c)$ es solución en $I+c$.

**Demostración · [Proposición 1.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-autonoma).** Sea $\psi(x)=\varphi(x-c)$. Por la regla de la cadena, $\psi'(x)=\varphi'(x-c)=f\bigl(\varphi(x-c)\bigr)=f\bigl(\psi(x)\bigr)$, porque $f$ no depende de $x$. $\blacksquare$

∎

(El café es autónomo: el que empezó una hora más tarde sigue la misma curva, corrida una hora.)

> **Laboratorio interactivo: Isoclinas: mueve la pendiente m y mira la curva donde f(x, y) = m, con todas sus flechas paralelas**
>
> Elige una ecuación del menú y mueve la pendiente $m$. La curva roja a guiones es la isoclina, con flechas rojas de pendiente $m$ sobre ella; las curvas azules son soluciones, y los círculos rojos marcan dónde cruzan la isoclina: en cada cruce la tangente de la solución es paralela a las flechas rojas. Empieza con el café y $m=-3$ (la recta $T=50$). Prueba $y'=x-y$ con $m=1$ (no hay cruces: la isoclina es una solución) y con $m=0$ (la recta $y=x$).
>
> Mueve m: la curva roja es el conjunto de puntos donde f(x, y) = m. Todas las flechas sobre ella son paralelas, y toda solución la cruza con esa pendiente.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-lab-3

## Familias de curvas y la ecuación que las define

Hasta aquí se pasó de la ecuación a las curvas. El camino contrario también sirve: dada una familia de curvas con un parámetro, ¿qué ecuación tienen en común? La respuesta enseña por qué una ecuación de orden $n$ tiene $n$ constantes arbitrarias.

**Proposición 1.19** (eliminar un parámetro). Sea $G(x,y,c)=0$ una familia de curvas con $G$ de clase $C^1$ y $\partial G/\partial c\neq0$ en una región. Entonces, cerca de cada punto, $c=g(x,y)$ es una función de clase $C^1$ (por cada punto pasa una sola curva de la familia), y las curvas de la familia son soluciones de

$$
y'=-\frac{G_x(x,y,c)}{G_y(x,y,c)}\Bigg|_{c=g(x,y)}
$$

en los puntos donde $G_y\neq0$.

**Demostración · [Proposición 1.19](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-eliminar).** Por el **teorema de la función implícita** (*implicit function theorem*, de Cálculo en varias variables), $\partial G/\partial c\neq0$ permite despejar $c=g(x,y)$ localmente. Para una curva con $c$ fijo, $G\bigl(x,y(x),c\bigr)=0$ para todo $x$; derivando respecto de $x$ con la regla de la cadena, $G_x+G_y\,y'=0$, y de ahí $y'=-G_x/G_y$. Como en cada punto de la curva $c=g(x,y)$, se puede escribir sin $c$. $\blacksquare$

∎

El procedimiento es siempre el mismo: derivar la familia respecto de $x$, despejar $c$ de la familia (no de la derivada) y sustituir.

**Ejemplo 1.20** (dos familias y sus ecuaciones). **Parábolas $y=cx^2$.** Derivando, $y'=2cx$. De la familia, $c=y/x^2$ (para $x\neq0$). Sustituyendo, $y'=2y/x$. La ecuación solo tiene sentido para $x\neq0$.

**Circunferencias $x^2+y^2=c^2$.** Derivando respecto de $x$, $2x+2y\,y'=0$, es decir $y'=-x/y$ (para $y\neq0$): el parámetro desaparece solo al derivar, porque $c^2$ es constante. La pendiente de la solución en $(x,y)$ es perpendicular al radio, como debe ser para una circunferencia.

*Diagrama: **Dos familias y su ecuación.** Arriba, las circunferencias $x^2+y^2=c^2$ con $c=1,2,3$: en cada punto la tangente (rojo, en el punto negro de la de $c=2$) tiene pendiente $-x/y$, aquí $-0{,}75$. Abajo, las parábolas $y=cx^2$ con $c=-1;-0{,}5;0{,}5;1;2$: la tangente en $(1,1)$ tiene pendiente $2y/x=2$. En cada caso la ecuación no contiene a $c$: es la que comparten todas las curvas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-9))

Con dos parámetros hay que derivar dos veces. Para $y=c_1x+c_2x^2$: $y'=c_1+2c_2x$ e $y''=2c_2$; entonces $c_2=y''/2$, $c_1=y'-xy''$, y al sustituir en la familia queda $x^2y''-2xy'+2y=0$, una ecuación **lineal de orden 2** con coeficientes que dependen de $x$. En general, una familia con $n$ parámetros produce una ecuación de orden $n$. Recíprocamente, las soluciones de una ecuación de orden $n$ forman, bajo condiciones razonables, una familia de $n$ parámetros: es la idea del cap. 9.

Hay un cuidado. La ecuación obtenida puede tener **más** soluciones que la familia. Las parábolas $y=(x-c)^2$ satisfacen $(y')^2=4y$, y también la satisface $y\equiv0$, que no pertenece a la familia: es una solución singular. La familia perpendicular a otra (las **trayectorias ortogonales**) se construye con la ecuación que se obtuvo aquí, y se estudia en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html).

> **Laboratorio interactivo: De la familia a la ecuación: elige una familia de curvas y mira a la calculadora eliminar el parámetro, paso a paso, hasta la ecuación diferencial**
>
> Elige la familia (hay circunferencias, parábolas, rectas por el origen, campanas, parábolas desplazadas y tres con dos parámetros) y pulsa «Siguiente paso»: se muestran los pasos uno a uno. Al llegar al final aparece la ecuación, el campo de direcciones de esa ecuación sobre las curvas (si es de primer orden) y una comprobación numérica en el punto de prueba $x^*$: la curva cumple la ecuación. Mueve los parámetros y el punto de prueba y mira que el resultado sigue siendo cero. Con $(x-c)^2$ busca la solución singular $y\equiv0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-lab-4

## El método de Euler como primera idea: seguir las flechas a pasos

El campo de direcciones sugiere cómo *calcular* una solución sin fórmula: se parte del punto inicial, se avanza un poquito en la dirección de la flecha y se vuelve a mirar la flecha del punto nuevo. El análisis de su error y los métodos mejores están en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html); aquí interesa la idea, porque en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html) las poligonales de Euler (*polygonal paths*, líneas quebradas de segmentos rectos) servirán para demostrar que la solución existe.

**Definición 1.21** (método de Euler). Dado el PVI $y'=f(x,y)$, $y(x_0)=y_0$, y un **paso** (*step size*) $h>0$, el **método de Euler** (*Euler's method*) genera $x_{n+1}=x_n+h$ y

$$
y_{n+1}=y_n+h\,f(x_n,y_n),\qquad n=0,1,2,\dots\tag{1.5}
$$

La fórmula sale de la recta tangente: si $y(x)$ es solución, $y(x+h)\approx y(x)+h\,y'(x)=y(x)+h\,f(x,y(x))$ (primer término de la serie de Taylor, de [Cálculo](https://aaramirez.github.io/mate-calculo/07-taylor.html)). Cada paso sigue la flecha del punto donde empieza, y por eso la poligonal resultante se separa de la solución real cuando esta se curva. Lo propuso Leonhard Euler en su tratado de cálculo integral, publicado entre 1768 y 1770.

*Diagrama: **Euler en $y'=y$, $y(0)=1$.** La solución exacta $e^x$ (verde continua) llega a $e=2{,}718282$ en $x=1$. La poligonal de paso $h=0{,}5$ (roja, con puntos) pasa por $1$, $1{,}5$ y $2{,}25$; la de paso $h=0{,}25$ (roja a guiones) termina en $2{,}441406$. Las dos quedan por debajo porque la solución es convexa y cada paso sigue la tangente del inicio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-diagrama-10))

**Ejemplo 1.22** (Euler en y′ = y, de 0 a 1). Con $h=0{,}5$: $y_1=1+0{,}5\cdot1=1{,}5$ y $y_2=1{,}5+0{,}5\cdot1{,}5=2{,}25$. Los valores en $x=1$, para pasos cada vez más chicos, son:

| $h$ | 0,5 | 0,25 | 0,1 | 0,01 |
|---|---|---|---|---|
| $y_n$ en $x=1$ | 2,25 | 2,441406 | 2,593742 | 2,704814 |
| error $e-y_n$ | 0,468282 | 0,276876 | 0,124539 | 0,013468 |

Reducir el paso a la décima parte (de $0{,}1$ a $0{,}01$) reduce el error unas nueve veces: el error es casi proporcional a $h$, y por eso Euler es un método de **primer orden** (*first-order method*).

> **Laboratorio interactivo: Euler a pasos: mueve el tamaño del paso y compara la poligonal con la solución exacta**
>
> Elige la ecuación y mueve $h$. La poligonal roja avanza con la fórmula [(1.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-euler) y la curva verde es la solución exacta (o, cuando no hay fórmula, el método de Runge-Kutta de orden 4 con muchísimos pasos). La lectura da el valor en el extremo, el error y el error con $h/2$ (casilla): su cociente cerca de $2$ es la señal del primer orden. Arranca con el café entre $0$ y $10$ y $h=5$. Con $y'=y$, busca $h=0{,}5$; $0{,}25$; $0{,}1$ y $0{,}01$. Con $y'=x^2+y^2$ mira qué hace Euler cuando la solución real explota.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#01-lab-5

Con el café se puede hacer a mano. Como $f(t,T)=-0{,}1(T-20)$ vale cero en $T=20$, el método actúa sobre la diferencia $T-20$: $T_{n+1}-20=(1-0{,}1h)\,(T_n-20)$. Con $h=5$ hay dos pasos hasta $t=10$: $T_1=90-5\cdot7=55$ y $T_2=55-5\cdot3{,}5=37{,}5$, muy lejos de $45{,}751561$. Con pasos de $2$, $1$ y $0{,}5$ minutos, Euler da $42{,}9376$; $44{,}407491$ y $45{,}094015$: se acerca, pero despacio. La fórmula general explica el porqué:

**Proposición 1.23** (Euler en y′ = ky). Para $y'=ky$, $y(0)=y_0$, el método de Euler con paso $h$ da $y_n=y_0(1+kh)^n$. Si $t>0$ está fijo y $h=t/n$, entonces $y_n\to y_0e^{kt}$ cuando $n\to\infty$.

**Demostración · [Proposición 1.23](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-euler-exp).** Por [(1.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#eq:ed01-euler), $y_{n+1}=y_n+hky_n=(1+kh)y_n$, y por inducción $y_n=y_0(1+kh)^n$. Con $h=t/n$, $\ln\bigl(1+kt/n\bigr)^n=n\ln(1+kt/n)=kt\cdot\dfrac{\ln(1+u)}{u}\Big|_{u=kt/n}\to kt$, porque $\ln(1+u)/u\to1$ cuando $u\to0$. Por la continuidad de la exponencial, $(1+kt/n)^n\to e^{kt}$. $\blacksquare$

∎

Con el café, $k=-0{,}1$ y el factor es $1-0{,}1h$. Mientras $0<h<20$ minutos, $\lvert1-0{,}1h\rvert<1$ y la diferencia con el ambiente se apaga; pero con $h=15$ el factor vale $-0{,}5$, y la «solución» numérica oscila: $T=90,\ -15,\ 37{,}5,\ 11{,}25,\dots$, una temperatura por debajo del ambiente que el café real jamás alcanza; con $h=25$ el factor es $-1{,}5$ y la oscilación **crece**. Eso es **inestabilidad numérica** (*numerical instability*) de un método explícito: un método puede inventar comportamientos que la ecuación no tiene. La **rigidez** (*stiffness*) es otra cosa: la de las ecuaciones en que la estabilidad obliga a usar pasos mucho menores que la escala de tiempo de la solución; para ellas se usan métodos **implícitos** (*implicit methods*) y **adaptativos** (*adaptive methods*).

> **En la práctica.** **Dónde vive cada idea.** Nadie integra con Euler en producción, pero todo integrador es una variante de «seguir las flechas». `scipy.integrate.solve_ivp` usa por defecto RK45 (Runge-Kutta de orden 5(4): combina varias pendientes por paso y elige el paso solo) y ofrece Radau y **LSODA** (*Livermore Solver for ODEs with Automatic method switching*) para ecuaciones rígidas; MATLAB y Octave tienen `ode45`; Julia, DifferentialEquations.jl. SymPy resuelve de forma exacta con `dsolve` cuando hay fórmula. La datación por radiocarbono se hace con espectrometría de masas con acelerador (*accelerator mass spectrometry*) y con las curvas públicas de calibración de [IntCal](https://intcal.org/).

## Ejercicios

**Ejercicio 1.1** ★☆☆. Clasifica por orden, linealidad y autonomía: (a) $y''+4y=\operatorname{sen}x$; (b) $y'=x\,y^2$; (c) $y'''=y\,y'$; (d) $y'+e^{x}y=x$; (e) $\dfrac{dy}{dx}=\sqrt{1+y^2}$.

**Pista.** La linealidad se mira solo en $y$ y sus derivadas; la autonomía, en si aparece $x$.

**Solución.** (a) orden 2, lineal, no homogénea, no autónoma. (b) orden 1, no lineal ($y^2$), no autónoma. (c) orden 3, no lineal ($y\,y'$), autónoma. (d) orden 1, lineal (el coeficiente $e^x$ depende de $x$, no de $y$), no homogénea, no autónoma. (e) orden 1, no lineal (raíz de $y$), autónoma.

**Ejercicio 1.2** ★☆☆. Comprueba que $y=Ce^{-x^2}$ es solución de $y'=-2xy$ para todo $C$ y halla la que pasa por $(0,3)$.

**Pista.** Deriva con la regla de la cadena y compara. El dato inicial fija $C$.

**Solución.** $y'=C\cdot(-2x)e^{-x^2}=-2x\,(Ce^{-x^2})=-2xy$. Con $y(0)=3$: $C=3$, es decir $y=3e^{-x^2}$.

**Ejercicio 1.3** ★☆☆. Un café parte de $70\,{}^\circ\mathrm{C}$ en una habitación a $20\,{}^\circ\mathrm{C}$, con $k=0{,}1\ \text{min}^{-1}$. ¿Cuánto tarda en llegar a $30\,{}^\circ\mathrm{C}$?

**Pista.** Usa $T=T_a+(T_0-T_a)e^{-kt}$ y despeja $t$.

**Solución.** $30=20+50e^{-0{,}1t}$ da $e^{-0{,}1t}=\tfrac15$, $t=10\ln5=16{,}094379$ minutos.

**Ejercicio 1.4** ★★☆. Un hueso conserva el $30\,\%$ del carbono 14 que tenía un ser vivo. ¿Qué edad tiene, con una vida media de $5730$ años?

**Pista.** Resuelve $e^{-kt}=0{,}3$ con $k=\ln2/5730$.

**Solución.** $t=\dfrac{\ln(1/0{,}3)}{k}=\dfrac{5730\,\ln(10/3)}{\ln2}\approx9952{,}81$ años. (Con la vida media convencional de Libby, $5568$ años, el resultado sería menor; por eso las edades de radiocarbono se calibran.)

**Ejercicio 1.5** ★★☆. Elimina los parámetros de la familia $y=c_1e^{2x}+c_2e^{-x}$ y da una ecuación lineal de orden 2 con coeficientes constantes de la que sea solución.

**Pista.** Calcula $y'$ e $y''$ y busca constantes $a,b$ con $y''+a\,y'+b\,y=0$.

**Solución.** $y'=2c_1e^{2x}-c_2e^{-x}$, $y''=4c_1e^{2x}+c_2e^{-x}$. Entonces $y''-y'=2c_1e^{2x}+2c_2e^{-x}$, y como $2y=2c_1e^{2x}+2c_2e^{-x}$ se tiene $y''-y'=2y$, es decir $y''-y'-2y=0$.

**Ejercicio 1.6** ★★☆. Para $y'=x^2+y^2$ con $y(0)=0$: demuestra que la solución es estrictamente creciente y que $y(x)>0$ para $x>0$. Dibuja a mano la isoclina $m=1$.

**Pista.** Mira el signo de $y'$. La isoclina $m=1$ es la circunferencia $x^2+y^2=1$.

**Solución.** $y'=x^2+y^2\ge0$, y solo vale $0$ en el origen, así que $y$ es estrictamente creciente (derivada positiva salvo en un punto). Como $y(0)=0$, resulta $y(x)>0$ para $x>0$. La isoclina $m=1$ es la circunferencia de radio $1$ centrada en el origen; todas las flechas sobre ella tienen pendiente $1$. Numéricamente, $y(0{,}5)=0{,}041791$ e $y(1)=0{,}350232$.

**Ejercicio 1.7** ★★☆. Con la logística $P'=P(1-P)$, $P(0)=0{,}1$, comprueba que $P(t)=\dfrac1{1+9e^{-t}}$ es la solución. ¿En qué instante $P=\tfrac12$ y cuánto vale $P(2)$?

**Pista.** Deriva el cociente; para el instante, resuelve $1+9e^{-t}=2$.

**Solución.** $P'=\dfrac{9e^{-t}}{(1+9e^{-t})^2}$ y $P(1-P)=\dfrac1{1+9e^{-t}}\cdot\dfrac{9e^{-t}}{1+9e^{-t}}$: coinciden, y $P(0)=1/10$. $P=\tfrac12$ cuando $9e^{-t}=1$, $t=\ln9=2{,}197225$. Además $P(2)=0{,}450853$.

**Ejercicio 1.8** ★★★. Para $y'=-ky$ (con $k>0$), Euler da $y_n=y_0(1-kh)^n$. Halla para qué valores de $h$ la sucesión $y_n$ tiende a $0$ y para cuáles oscila con signo alternado. Interprétalo para el café ($k=0{,}1$).

**Pista.** Una potencia $r^n$ tiende a $0$ si y solo si $\lvert r\rvert<1$; alterna de signo si $r<0$.

**Solución.** Tiende a $0$ si y solo si $\lvert1-kh\rvert<1$, es decir $0<h<2/k$. Alterna de signo si $1-kh<0$, o sea $h>1/k$; es una oscilación decreciente si $1/k<h<2/k$ y creciente si $h>2/k$. Para el café, $1/k=10$ y $2/k=20$ minutos: con $h=10$ el valor cae a $20\,{}^\circ\mathrm{C}$ en un paso; con $h=15$ oscila apagándose; con $h=25$ oscila y crece.

**Ejercicio 1.9** ★★★. Demuestra que si $y$ es solución de $y'=x-y$, todo punto crítico de $y$ es un mínimo local estricto, y que por eso cada solución tiene a lo sumo un punto crítico. Halla el de la solución por $(0,1)$, $y=x-1+2e^{-x}$, y demuestra que ninguna solución cruza la recta $y=x-1$.

**Pista.** Deriva la ecuación para obtener $y''$. Para lo último, usa el [Corolario 1.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html#ed01-corolario-cruces) y que $y=x-1$ es una solución.

**Solución.** Derivando, $y''=1-y'$. En un punto crítico $y'=0$ y $y''=1>0$: mínimo local estricto. Una función derivable cuyos puntos críticos son todos mínimos estrictos tiene a lo sumo uno: entre dos mínimos locales, el máximo de la función en el intervalo cerrado que los une se alcanza en el interior y sería un punto crítico que no es mínimo. Para $y=x-1+2e^{-x}$, $y'=1-2e^{-x}=0$ da $x=\ln2$. Por último, $y=x-1$ cumple $y'=1=x-(x-1)$: es solución; por el corolario, otra solución que la tocara coincidiría con ella.

## Con la IA

### Prompt para la IA: Ponme a prueba: clasificar ecuaciones

```
Dame cinco ecuaciones diferenciales de distinto tipo (una lineal, una no lineal, una autónoma, una de orden 2, una en derivadas parciales). Yo diré el orden, si es lineal, si es autónoma y si es ordinaria. Corrige cada respuesta y explícame qué parte del enunciado debí mirar.
```

### Prompt para la IA: Revisa mi eliminación de parámetros

```
Voy a escribir los pasos con que obtengo la ecuación diferencial de una familia de curvas con uno o dos parámetros. Señala el primer paso que no está justificado (por ejemplo, despejar un parámetro de la derivada en lugar de la familia) sin darme el resultado final.
```

## La idea clave

Una ecuación diferencial no dice cuánto vale una cantidad, sino cómo cambia en cada punto. Ese «cómo cambia» es un campo de flechas: cada solución es una curva tangente a todas ellas, y un dato inicial escoge cuál. El café y el carbono 14 son la misma regla, $y'=ky$, y se resuelven con un truco; casi todas las demás ecuaciones no tienen fórmula, pero el campo y el método de Euler las siguen igual. **Una ecuación diferencial es una regla local; resolverla es reconstruir el comportamiento global.**

## Pruébate

### Pruébate

- **¿Cuál es el orden de $y''+\operatorname{sen}y=0$ y es lineal?**
  Respuesta: Orden 2, y no es lineal: la incógnita está dentro del seno.
- **¿Por qué $y''+x^2y=\operatorname{sen}x$ es lineal si tiene $x^2$ y un seno?**
  Respuesta: La linealidad se mide en $y$ y sus derivadas: $x^2$ y $\operatorname{sen}x$ no dependen de $y$.
- **¿Qué distingue una solución general de una particular?**
  Respuesta: La general lleva constantes arbitrarias (una por cada orden); la particular fija esas constantes con un dato inicial.
- **¿Qué pendiente tiene una solución de $y'=x-y$ que pasa por $(1,3)$?**
  Respuesta: $1-3=-2$.
- **¿Cómo son las isoclinas de una ecuación autónoma $y'=f(y)$?**
  Respuesta: Rectas horizontales: son los niveles de $y$ donde $f(y)=m$.
- **¿Cuántas soluciones tiene un PVI cuando $f$ y $\partial f/\partial y$ son continuas?**
  Respuesta: Exactamente una cerca del punto inicial (existencia y unicidad local).
- **¿Por qué Euler con paso $25$ minutos da un resultado absurdo para el café?**
  Respuesta: El factor $1-0{,}1h=-1{,}5$ tiene módulo mayor que 1: la oscilación crece en lugar de apagarse.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo funcionan la datación por potasio-argón y la dendrocronología (anillos de árboles), y en qué se complementan con el carbono 14?
   Pista: busca «potassium-argon dating» y «dendrochronology».
2. ¿Qué es un problema rígido de verdad, con dos escalas de tiempo muy distintas, como el de Robertson de la química?
   Pista: busca «Robertson stiff problem» y «stiff equation».
3. ¿De dónde vienen las notaciones $y'$ (Lagrange), $dy/dx$ (Leibniz) y el punto sobre la letra (Newton)?
   Pista: busca «notation for differentiation».
4. ¿Cómo cambia el enfriamiento cuando domina la radiación, según la ley de Stefan-Boltzmann, y por qué la ecuación deja de ser lineal?
   Pista: busca «Stefan-Boltzmann law cooling ODE».

## Para saber más

### Para saber más

- [Differential equation](https://en.wikipedia.org/wiki/Differential_equation) · el panorama de las ecuaciones diferenciales y su historia, en inglés
- [Newton's law of cooling](https://en.wikipedia.org/wiki/Newton%27s_law_of_cooling) · la ley del café, con su contexto histórico de 1701, en inglés
- [Radiocarbon dating](https://en.wikipedia.org/wiki/Radiocarbon_dating) · cómo se usa la desintegración exponencial para fechar, en inglés
- [Slope field](https://en.wikipedia.org/wiki/Slope_field) · el campo de direcciones y las isoclinas, en inglés
- [Euler method](https://en.wikipedia.org/wiki/Euler_method) · el método de Euler, su error y sus variantes, en inglés
- [Picard–Lindelöf theorem](https://en.wikipedia.org/wiki/Picard%E2%80%93Lindel%C3%B6f_theorem) · el teorema de existencia y unicidad del cap. 9, en inglés
- [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · el integrador de la práctica y sus métodos, en inglés
- [Ordinary differential equations en SymPy](https://docs.sympy.org/latest/modules/solvers/ode.html) · dsolve y classify_ode, en inglés
- [IntCal](https://intcal.org/) · las curvas internacionales de calibración del radiocarbono, en inglés

---

# Métodos de solución de primer orden

*Casi ninguna ecuación diferencial tiene una fórmula, pero unas cuantas familias sí, y cada una se resuelve con la misma jugada: una sustitución que la convierte en una integral. Este capítulo enseña a reconocer el tipo (separable, homogénea, de coeficientes lineales, exacta, lineal, de Bernoulli o de Riccati), demuestra por qué funciona cada técnica y dice qué soluciones se pierden por el camino.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un café a $90\,{}^{\circ}\mathrm{C}$ se enfría en una cocina a $20\,{}^{\circ}\mathrm{C}$. Newton propuso que se enfría más rápido cuanto más caliente está respecto del ambiente: $T'=-k(T-T_a)$. Esa ecuación se puede resolver de dos maneras que parecen sin relación. Separando: pasa $T-T_a$ dividiendo y $dt$ multiplicando, e integra cada lado. O leyéndola como $T'+kT=kT_a$, de la forma «derivada más coeficiente por función igual a algo», y multiplicando todo por $e^{kt}$ para que el lado izquierdo sea la derivada de un producto. Las dos terminan en $T=T_a+(T_0-T_a)e^{-kt}$.

**Observación 2.1** (La galería). **El café** (entra en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html); aquí es una ecuación lineal; vuelve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): $T'=-k(T-T_a)$ con $T_0=90\,{}^{\circ}\mathrm{C}$, $T_a=20\,{}^{\circ}\mathrm{C}$ y $k=0{,}1$ por minuto.

*Diagrama: **Un café, dos lecturas.** El campo de direcciones (*direction field*: una flechita por punto que da la pendiente de la solución que pasa por él) de $T'=-0{,}1(T-20)$ y su familia de soluciones. La curva gruesa parte de $90\,{}^{\circ}\mathrm{C}$; la recta verde es el equilibrio $T=20$. Ninguna curva cruza a otra y todas tienden a $20$. En el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) está la leyenda de colores del curso.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-1))

Este capítulo trata de esa observación: **una misma ecuación puede abrirse con llaves distintas, y conviene saber cuál usar**. Cada familia de ecuaciones de primer orden, $y'=f(x,y)$, tiene su sustitución:

| Tipo | Cómo se reconoce | La jugada |
|---|---|---|
| Separable | $y'=g(x)h(y)$ | pasar $h(y)$ dividiendo e integrar |
| Homogénea de grado cero | $f(tx,ty)=f(x,y)$ | $y=vx$ |
| Coeficientes lineales | cociente de dos rectas | llevar el origen al punto de corte |
| Exacta | $M\,dx+N\,dy$ es el diferencial de una $F$ | $F(x,y)=C$ |
| Lineal | $y'+P(x)y=Q(x)$ | multiplicar por $e^{\int P}$ |
| Bernoulli | $y'+Py=Qy^n$ | $v=y^{1-n}$ |
| Riccati | $y'=p+qy+ry^2$ | $y=y_1+1/v$ con $y_1$ conocida |

Los cálculos usan técnicas de integración de [Cálculo](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html) y derivadas parciales de [Cálculo en varias variables](https://aaramirez.github.io/mate-calculo-varias-variables/04-gradiente-y-regla-de-la-cadena.html). Lo que ningún método de este capítulo resuelve se estudia sin fórmula en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html), y con computador en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

*Diagrama: **Reconocer el tipo.** Se hacen las preguntas de arriba abajo; la primera que da «sí» indica el método. Una ecuación puede ser de varios tipos y entonces se elige el camino más corto. Si todas dan «no», no hay fórmula elemental que buscar: se pasa al campo de direcciones, a Euler y a las series.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-2))

> **Laboratorio interactivo: Clasificador: elige una ecuación de primer orden y la página dice de qué tipo es y qué sustitución la resuelve, paso a paso**
>
> Elige una de las 14 ecuaciones del menú (están las de la galería de este capítulo). La página aplica a cada tipo una prueba numérica en una malla de puntos (por ejemplo, para «homogénea» comprueba que $f(tx,ty)=f(x,y)$ con dos valores de $t$) y marca con ✓ o ✗ el resultado. Debajo aparece el paso a paso de la técnica principal. Fíjate en las que pasan varias pruebas a la vez, en $y'=x+y^2$ (una Riccati sin solución conocida a mano) y en la última, que no pasa ninguna. Mueve el punto inicial tocando la figura: la curva gruesa es la solución que pasa por él.
>
> Toca o arrastra en la figura para mover el punto inicial. Elige una ecuación del menú: la página prueba numéricamente cada tipo y dice qué sustitución la resuelve.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-lab-1

## Variables separables y las que se reducen a ellas

> **Imagínalo así.** Un presupuesto con dos columnas. Si la rapidez con que cambia algo es un producto de un factor que solo mira la posición ($x$) y otro que solo mira el estado ($y$), cada factor se puede «contabilizar» por su lado: todo lo de $y$ a una columna, todo lo de $x$ a la otra, y se suma (se integra) cada columna por separado.

**Definición 2.2** (ecuación separable). Una ecuación $y'=g(x)\,h(y)$, con $g$ continua en un intervalo $I$ y $h$ continua en un intervalo $J$, se llama **separable** (*separable equation*).

**Proposición 2.3** (método de separación). (a) Si $h(y^*)=0$, la función constante $y\equiv y^*$ es solución. (b) En un intervalo donde $h(y)\neq0$, sea $H$ una primitiva de $1/h$ y $G$ una de $g$. Entonces $y$ es solución si y solo si $H(y(x))=G(x)+C$ para alguna constante $C$.

**Demostración · [Proposición 2.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-separable).** (a) Con $y$ constante, $y'=0=g(x)h(y^*)$. (b) Si $h(y(x))\neq0$, se divide: $y'/h(y)=g(x)$. Por la regla de la cadena, $\frac{d}{dx}H(y(x))=H'(y)\,y'=y'/h(y)=g(x)$, y dos funciones con la misma derivada en un intervalo difieren en una constante: $H(y)=G(x)+C$. Recíprocamente, si $H(y(x))=G(x)+C$, al derivar queda $y'/h(y)=g(x)$. Como $H'=1/h$ no se anula y es continua, $H$ es estrictamente monótona en $J$ y se puede invertir: $y=H^{-1}(G(x)+C)$.

∎

La división por $h(y)$ es el único paso delicado: **se pierden las soluciones constantes con $h(y^*)=0$**, y hay que escribirlas aparte (a veces entran en la familia con $C=0$ o $C=\infty$, a veces no). En el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html) se ve que $y'=\sqrt{\lvert y\rvert}$ con $y(0)=0$ tiene la solución constante $0$ y también otras, justamente porque esa división falla en $y=0$.

**Ejemplo 2.4** (y′ = xy). Aquí $g=x$ y $h=y$. La solución constante es $y=0$. Con $y\neq0$: $dy/y=x\,dx$, luego $\ln\lvert y\rvert=x^2/2+c$ y $y=Ce^{x^2/2}$ con $C=\pm e^c$. Con $C=0$ se recupera $y=0$, así que la familia $y=Ce^{x^2/2}$, $C\in\mathbb R$, las contiene todas. Con $y(0)=2$ es $y=2e^{x^2/2}$ y $y(1)=2e^{1/2}=3{,}297443$. El café también es así: $dT/(T-T_a)=-k\,dt$ da $T-T_a=Ce^{-kt}$.

*Diagrama: **Una ecuación separable.** Las soluciones de $y'=xy$: la familia $y=Ce^{x^2/2}$ sobre el campo de direcciones. La recta verde $y=0$ es la solución constante que la división dejó fuera. Un punto marca $(1;\,3{,}297)$ en la solución gruesa.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-3))

Otras ecuaciones se reducen a esta.

**Proposición 2.5** (ecuaciones y′ = F(ax + by + c)). Si $y'=F(ax+by+c)$ con $b\neq0$, la sustitución $u=ax+by+c$ da una ecuación separable en $u$.

**Demostración · [Proposición 2.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-lineal-arg).** Derivando, $u'=a+by'=a+bF(u)$, que es de la forma $u'=g(x)h(u)$ con $g=1$ y $h(u)=a+bF(u)$. Resuelta, se vuelve con $y=(u-ax-c)/b$.

∎

## Ecuaciones homogéneas de grado cero y la sustitución y = vx

La palabra «homogénea» tiene aquí otro sentido que en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html), donde significará «sin término independiente». Ahora quiere decir que la pendiente depende solo de la **proporción** $y/x$, así que es la misma sobre cada recta que sale del origen.

**Definición 2.6** (ecuación homogénea de grado cero). Una ecuación $y'=f(x,y)$ es **homogénea de grado cero** (*homogeneous of degree zero*) si $f(tx,ty)=f(x,y)$ para todo $t>0$ (en el dominio).

Para $x>0$ (el caso $x<0$ se trata igual), tomando $t=1/x$ queda $f(x,y)=f(1,y/x)=:\varphi(y/x)$: $f$ solo depende del cociente.

**Proposición 2.7** (la sustitución y = vx). Si $y'=\varphi(y/x)$, la sustitución $y=vx$ la convierte en la separable $x\,v'=\varphi(v)-v$.

**Demostración · [Proposición 2.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-homogenea).** Con $y=vx$, $y'=v+xv'$. La ecuación dice $v+xv'=\varphi(v)$, es decir $xv'=\varphi(v)-v$, separable con $g=1/x$ y $h=\varphi(v)-v$. Si $\varphi(v^*)=v^*$, la recta $y=v^*x$ es solución y es una de las que se pierden al dividir.

∎

**Ejemplo 2.8** (y′ = (x² + y²)/(xy)). Dividiendo numerador y denominador entre $x^2$, $\varphi(v)=\dfrac{1+v^2}{v}=v+\dfrac1v$. Entonces $xv'=1/v$, es decir $v\,dv=dx/x$, y $v^2/2=\ln\lvert x\rvert+c$. Volviendo a $y$:

$$
y^2=x^2\,(2\ln\lvert x\rvert+C).\tag{2.1}
$$

No hay rectas solución, porque $\varphi(v)-v=1/v$ nunca se anula.

*Diagrama: **Una ecuación homogénea.** Los rayos a guiones desde el origen son isoclinas (*isoclines*: curvas de pendiente constante): sobre cada uno, todas las flechas son paralelas, con pendiente $(1+m^2)/m$ en el rayo $y=mx$ (el número junto a cada rayo; $m$ y $1/m$ dan la misma pendiente, por eso $m=\tfrac12$ y $m=2$ marcan ambos $2{,}5$). Las soluciones [(2.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-hom) son curvas que se convierten unas en otras al ampliar desde el origen.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-4))

## Coeficientes lineales (ax + by + c): trasladar el origen

Si el numerador y el denominador son rectas que no pasan por el origen, la ecuación no es homogénea. Pero se puede **mover el origen**.

**Proposición 2.9** (coeficientes lineales). Sea $y'=\dfrac{a_1x+b_1y+c_1}{a_2x+b_2y+c_2}$ y $\Delta=a_1b_2-a_2b_1$. (a) Si $\Delta\neq0$, las rectas del numerador y del denominador se cortan en un punto $(x_0,y_0)$ y $u=x-x_0$, $w=y-y_0$ dan una ecuación homogénea de grado cero. (b) Si $\Delta=0$, la ecuación es de la forma $y'=F(a_1x+b_1y)$ y se reduce a una separable.

**Demostración · [Proposición 2.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-afin).** (a) Con $\Delta\neq0$ el sistema $a_1x+b_1y=-c_1$, $a_2x+b_2y=-c_2$ tiene una única solución $(x_0,y_0)$. Con $x=x_0+u$, $y=y_0+w$ los términos constantes desaparecen y $dw/du=\dfrac{a_1u+b_1w}{a_2u+b_2w}=\dfrac{a_1+b_1(w/u)}{a_2+b_2(w/u)}$, que depende solo de $w/u$. (b) Con $\Delta=0$ los coeficientes de $(x,y)$ del denominador son un múltiplo $\lambda$ de los del numerador (o al revés), así que el cociente es una función de $s=a_1x+b_1y$ solamente: es el caso de la [Proposición 2.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-lineal-arg) (y si $b_1=0$ depende solo de $x$ y se integra directamente).

∎

**Ejemplo 2.10** (y′ = (x + y − 3)/(x − y − 1)). Las rectas $x+y=3$ y $x-y=1$ se cortan en $(2,1)$. Con $u=x-2$, $w=y-1$: $dw/du=(u+w)/(u-w)$. En coordenadas polares alrededor de $(2,1)$ ($u=r\cos\theta$, $w=r\operatorname{sen}\theta$) la ecuación dice $dr/d\theta=r$, es decir $r=Ke^{\theta}$: **espirales logarítmicas** (*logarithmic spirals*). En forma implícita, $\ln\sqrt{u^2+w^2}=\arctan(w/u)+C$. Si en cambio $\Delta=0$, como en $y'=\frac{x+y+1}{x+y-1}$, con $u=x+y$ queda $u'=\frac{2u}{u-1}$, separable.

*Diagrama: **Trasladar el origen.** Las dos rectas a guiones se cortan en $(2,1)$; las soluciones giran alrededor de ese punto como espirales logarítmicas. En el origen trasladado, la ecuación es homogénea.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-5))

## Ecuaciones exactas y el factor integrante

> **Imagínalo así.** Un mapa topográfico. Caminar siguiendo una curva de nivel es caminar sin subir ni bajar. Una ecuación exacta dice, en cada punto, «da un paso que no cambie la altura $F$»: sus soluciones son las curvas de nivel. Resolverla es **encontrar la altura**.

**Definición 2.11** (ecuación exacta). La ecuación $M(x,y)\,dx+N(x,y)\,dy=0$ es **exacta** (*exact*) en una región si existe una **función potencial** (*potential function*) $F$ con $F_x=M$ y $F_y=N$ en ella; es decir, si $M\,dx+N\,dy=dF$.

Si $F$ existe, las soluciones son las curvas de nivel: si $y(x)$ cumple $M+Ny'=0$, entonces $\frac{d}{dx}F(x,y(x))=F_x+F_yy'=M+Ny'=0$ y $F(x,y)=C$. Y al revés, donde $N\neq0$ cada curva de nivel es solución, porque por el teorema de la función implícita (*implicit function theorem*) su pendiente es $-F_x/F_y=-M/N$. ¿Cómo saber, sin buscarla, si $F$ existe?

**Teorema 2.12** (criterio de exactitud). Sean $M,N$ de clase $C^1$ en un rectángulo abierto $R$. La ecuación $M\,dx+N\,dy=0$ es exacta en $R$ si y solo si $M_y=N_x$ en $R$.

**Demostración · [Teorema 2.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-criterio-exacta).** ($\Rightarrow$) Si $F_x=M$ y $F_y=N$, como $M$ y $N$ son $C^1$, $F$ es de clase $C^2$ y por la igualdad de las derivadas mixtas $M_y=F_{xy}=F_{yx}=N_x$.

($\Leftarrow$) Fija $(x_0,y_0)\in R$ y define

$$
F(x,y)=\int_{x_0}^{x}M(s,y)\,ds+\int_{y_0}^{y}N(x_0,t)\,dt .\tag{2.2}
$$

El rectángulo contiene los segmentos que se usan. Por el teorema fundamental del cálculo, $F_x=M(x,y)$. Para $F_y$, como $M_y$ es continua se puede derivar bajo la integral (regla de Leibniz, *Leibniz integral rule*):

$$
F_y=\int_{x_0}^{x}M_y(s,y)\,ds+N(x_0,y)=\int_{x_0}^{x}N_x(s,y)\,ds+N(x_0,y)=N(x,y)-N(x_0,y)+N(x_0,y)=N(x,y).
$$

∎

**Observación 2.13**. La hipótesis del **rectángulo** (basta una región sin agujeros) es esencial: el ejercicio 10 da una forma con $M_y=N_x$ en el plano sin el origen que no tiene potencial.

**Ejemplo 2.14** ((2xy + 3) dx + (x² − 1) dy = 0). $M=2xy+3$ y $N=x^2-1$: $M_y=2x=N_x$. Integrando $F_x=M$ en $x$, $F=x^2y+3x+g(y)$. Entonces $F_y=x^2+g'(y)$ debe ser $N=x^2-1$, luego $g'=-1$ y

$$
F(x,y)=x^2y+3x-y=C,\qquad y=\frac{C-3x}{x^2-1}.\tag{2.3}
$$

Con $y(0)=1$ es $C=-1$ y $y=\dfrac{1+3x}{1-x^2}$, definida en $(-1,1)$: en $x=\pm1$ se anula $N$ y la tangente se vuelve vertical.

*Diagrama: **Una ecuación exacta.** Las curvas de nivel de $F=x^2y+3x-y$ son las soluciones; la gruesa es $F=-1$. Las flechas naranja son el gradiente $(M,N)$ en tres puntos: perpendicular a la curva, porque la solución se mueve a lo largo de la curva de nivel.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-6))

> **Laboratorio interactivo: Ecuación exacta: mira las curvas de nivel de la función potencial y cómo cada una es una solución**
>
> Elige una función potencial $F$ (la primera es la del ejemplo). Toca la figura o mueve el punto $(x_0,y_0)$: la curva gruesa es el conjunto $F=C$ que pasa por él. La flecha es el gradiente $(M,N)$. La lectura comprueba $M_y=N_x$ y da la solución explícita. Activa el campo de direcciones y mira que las curvas lo siguen. El conjunto $F=C$ puede tener varias ramas: solo la que pasa por el punto es la solución por él.
>
> Toca o arrastra en la figura para mover el punto (x₀, y₀). La curva gruesa es el conjunto F(x, y) = C que pasa por él.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-lab-2

Casi ninguna ecuación $M\,dx+N\,dy=0$ es exacta tal como llega. Pero a veces **multiplicarla por una función** la vuelve exacta.

**Definición 2.15** (factor integrante). Una función $\mu(x,y)\neq0$ es un **factor integrante** (*integrating factor*) de $M\,dx+N\,dy=0$ si $\mu M\,dx+\mu N\,dy=0$ es exacta.

Multiplicar por $\mu\neq0$ no cambia las curvas solución (solo se podría añadir o quitar algo donde $\mu$ se anule o no esté definida), pero sí cambia la forma de hallarlas.

**Teorema 2.16** (factor que depende de una sola variable). Sean $M,N$ de clase $C^1$. (a) Si $N\neq0$ y $\dfrac{M_y-N_x}{N}=g(x)$ depende solo de $x$, entonces $\mu(x)=e^{\int g(x)\,dx}$ es un factor integrante. (b) Si $M\neq0$ y $\dfrac{N_x-M_y}{M}=g(y)$ depende solo de $y$, entonces $\mu(y)=e^{\int g(y)\,dy}$ lo es.

**Demostración · [Teorema 2.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-factor-simple).** (a) Para $\mu=\mu(x)$ la condición de exactitud $(\mu M)_y=(\mu N)_x$ se escribe $\mu M_y=\mu'N+\mu N_x$, es decir $\mu'/\mu=(M_y-N_x)/N=g(x)$. Si $\mu=e^{\int g}$, entonces $\mu'=g\mu$ y la igualdad se cumple; por el [Teorema 2.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-criterio-exacta) la ecuación multiplicada es exacta. (b) Con $\mu=\mu(y)$: $(\mu M)_y=\mu'M+\mu M_y$ y $(\mu N)_x=\mu N_x$. La igualdad pide $\mu'/\mu=(N_x-M_y)/M=g(y)$.

∎

El signo es lo que más se equivoca: para $\mu(x)$ va $M_y-N_x$ entre $N$, y para $\mu(y)$ va $N_x-M_y$ entre $M$.

**Ejemplo 2.17** ((3xy + y²) dx + (x² + xy) dy = 0). $M_y=3x+2y$ y $N_x=2x+y$: no es exacta. Pero $\dfrac{M_y-N_x}{N}=\dfrac{x+y}{x(x+y)}=\dfrac1x$ depende solo de $x$, y $\mu=e^{\int dx/x}=x$. La ecuación $(3x^2y+xy^2)\,dx+(x^3+x^2y)\,dy=0$ es exacta, con

$$
F=x^3y+\tfrac12x^2y^2=C.\tag{2.4}
$$

(También es homogénea: $y=vx$ la resuelve por otro camino.)

*Diagrama: **Buscar el factor integrante.** Primero se prueba un factor que dependa solo de $x$, después uno que dependa solo de $y$. Si ninguno funciona, se ensayan otras formas o se cambia de método.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-7))

> **Laboratorio interactivo: Factor integrante: escribe $M\,dx+N\,dy=0$ no exacta y mira a la calculadora probar factores que dependen solo de $x$ o solo de $y$, con la comparación de $\partial M/\partial y$ y $\partial N/\partial x$ antes y después**
>
> Elige una de las seis ecuaciones del menú y mueve el punto $(x_0,y_0)$. La lectura calcula $(M_y-N_x)/N$ y $(N_x-M_y)/M$ en tres alturas y tres posiciones para ver si cambian, halla $\mu$ integrando numéricamente (con $\mu(1)=1$) y lo compara con la fórmula. Las barras muestran $M_y$ y $N_x$ antes (naranja) y $(\mu M)_y$ y $(\mu N)_x$ después (verde). Prueba la segunda ecuación (admite dos factores) y la quinta (no admite ninguno de estas dos formas).
>
> Toca o arrastra en la figura de arriba para mover el punto. Las barras comparan las dos derivadas cruzadas antes y después de multiplicar por μ.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-lab-3

Se sabe que, cerca de cada punto donde $(M,N)\neq(0,0)$, todo $M\,dx+N\,dy=0$ con $M,N$ de clase $C^1$ admite algún factor integrante (se sigue de la existencia y unicidad del [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)), pero encontrarlo equivale a resolver la ecuación: por eso el teorema solo cubre los casos en que $\mu$ depende de una variable.

## La ecuación lineal de primer orden y su fórmula

**Definición 2.18** (ecuación lineal de primer orden). Una ecuación $y'+P(x)\,y=Q(x)$ con $P,Q$ continuas en un intervalo $I$ es **lineal** (*linear*). Es **homogénea** si $Q\equiv0$. Lineal significa lineal en $y$ y $y'$: puede depender de $x$ como quiera.

**Teorema 2.19** (la fórmula de la lineal). Sean $P,Q$ continuas en un intervalo abierto $I$, $x_0\in I$, $y_0\in\mathbb R$. El problema $y'+Py=Q$, $y(x_0)=y_0$ tiene una única solución, definida en todo $I$:

$$
y(x)=e^{-\int_{x_0}^{x}P}\left[y_0+\int_{x_0}^{x}e^{\int_{x_0}^{s}P}\,Q(s)\,ds\right].\tag{2.5}
$$

La solución general es $y=e^{-\int P}\left[\int e^{\int P}Q\,dx+C\right]$.

**Demostración · [Teorema 2.19](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-formula-lineal).** Sea $\mu(x)=e^{\int_{x_0}^{x}P}$. Es derivable, $\mu>0$, $\mu(x_0)=1$ y $\mu'=P\mu$. Para cualquier $y$ derivable, $(\mu y)'=\mu'y+\mu y'=\mu\,(y'+Py)$. Como $\mu\neq0$, $y'+Py=Q$ es equivalente a $(\mu y)'=\mu Q$. El lado derecho $\mu Q$ es continuo, así que se integra directamente de $x_0$ a $x$: $\mu(x)y(x)-y_0=\int_{x_0}^{x}\mu(s)Q(s)\,ds$. Despejando $y$ sale [(2.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-formula). Como cada paso fue una equivalencia, esa $y$ es solución y toda solución es esa: existe, es única y está definida en todo $I$ (las lineales no explotan).

∎

El factor $\mu=e^{\int P}$ es un factor integrante en el sentido de la sección anterior, y la fórmula dice que la solución es **una solución particular más lo que aporta la homogénea**:

**Proposición 2.20** (solución general = homogénea + particular). Si $y_p$ es una solución de $y'+Py=Q$, todas las demás son $y=y_p+Ce^{-\int P}$. Además, dos soluciones cualesquiera se acercan entre sí si $P\ge p_0>0$: $\lvert y_1(x)-y_2(x)\rvert\le\lvert y_1(x_0)-y_2(x_0)\rvert\,e^{-p_0(x-x_0)}$ para $x\ge x_0$.

**Demostración · [Proposición 2.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-estructura).** La diferencia $d=y-y_p$ cumple $d'+Pd=Q-Q=0$, y por la fórmula con $Q=0$, $d=Ce^{-\int P}$. Para la segunda afirmación, la diferencia $d=y_1-y_2$ también resuelve la homogénea: $d(x)=d(x_0)e^{-\int_{x_0}^{x}P}$ y $\int_{x_0}^{x}P\ge p_0(x-x_0)$.

∎

**Ejemplo 2.21** (y′ + 2y = e^(−x)). Aquí $P=2$, $Q=e^{-x}$ y $\mu=e^{2x}$. Entonces $(e^{2x}y)'=e^{x}$, $e^{2x}y=e^x+C$ y

$$
y=e^{-x}+Ce^{-2x}.\tag{2.6}
$$

Con $y(0)=1$ la constante sale $C=0$ y $y=e^{-x}$, de modo que $y(1)=e^{-1}=0{,}367879$. Si el lado derecho fuera $e^{-2x}$, que es solución de la homogénea, el método sigue valiendo: $(e^{2x}y)'=1$ y $y=(x+C)e^{-2x}$, un factor $x$ de más que se explica en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html).

*Diagrama: **Una ecuación lineal.** La solución particular $y=e^{-x}$ (verde) pasa por $(0,1)$; las demás son $e^{-x}+Ce^{-2x}$ y se acercan a ella porque el término homogéneo se apaga. Es el comportamiento que garantiza la [Proposición 2.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-estructura).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-8))

Si una ecuación no es lineal en $y$, a veces lo es en $x$ (tomando $x$ como función de $y$): $y\,dx+(2x-ye^{y})\,dy=0$ da $\dfrac{dx}{dy}+\dfrac2yx=e^{y}$, lineal en $x$. Es lo que la lectura del laboratorio 3 muestra con el factor $\mu(y)=y$.

## Bernoulli: una sustitución la vuelve lineal

**Definición 2.22** (ecuación de Bernoulli). La ecuación $y'+P(x)\,y=Q(x)\,y^{n}$ con $n\neq0,1$ es de **Bernoulli** (*Bernoulli equation*). Con $n=0$ o $n=1$ ya es lineal.

**Observación 2.23** (La galería). **La logística** (entra en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html); aquí es una Bernoulli; vuelve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): $P'=rP(1-P/K)$. Con $r=K=1$ queda $y'-y=-y^2$, una Bernoulli con $n=2$.

**Proposición 2.24** (la sustitución de Bernoulli). Sea $n\neq1$. Para $y>0$ (o $y\neq0$ si $n$ es entero), $y$ resuelve $y'+Py=Qy^n$ si y solo si $v=y^{1-n}$ resuelve la lineal

$$
v'+(1-n)P\,v=(1-n)\,Q .\tag{2.7}
$$

**Demostración · [Proposición 2.24](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-bernoulli).** Por la regla de la cadena, $v'=(1-n)y^{-n}y'$. Sustituyendo $y'=-Py+Qy^n$: $v'=(1-n)\bigl(-Py^{1-n}+Q\bigr)=-(1-n)Pv+(1-n)Q$. Como $y\mapsto y^{1-n}$ es invertible en $y>0$, los pasos se pueden recorrer al revés.

∎

Se pierde $y\equiv0$ (para $n>0$ es solución y la división por $y^n$ no la ve). Con $n<1$ puede ocurrir que $v$ llegue a $0$ y que $y$ deje de existir ahí; con $n>1$, $v\to0$ es que $y$ explota.

**Ejemplo 2.25** (y′ − y = −y²). Con $n=2$, $v=1/y$ cumple $v'+v=1$, cuya solución es $v=1+Ce^{-x}$. Entonces

$$
y=\frac{1}{1+Ce^{-x}} .\tag{2.8}
$$

Con $y(0)=0{,}1$ es $C=9$, $y(2)=0{,}450853$ y $y(5)=0{,}942826$: sube de $0$ hacia el equilibrio $y=1$. La solución $y=0$ es la que se perdió.

**Ejemplo 2.26** (la homogénea de antes, como Bernoulli). La ecuación $y'=\frac{x^2+y^2}{xy}=\frac yx+\frac xy$ es también una Bernoulli: $y'-\frac1xy=xy^{-1}$, con $n=-1$. Entonces $v=y^2$ cumple $v'-\frac2xv=2x$, es decir $(v/x^2)'=2/x$, y $v=x^2(2\ln x+C)$, que es [(2.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-hom). Dos caminos, el mismo resultado.

*Diagrama: **Bernoulli lado a lado.** A la izquierda, las soluciones de $y'-y=-y^2$; a la derecha, las de la lineal que resulta con $v=1/y$. Cada curva de un panel corresponde a una del otro punto a punto. La recta $y=1$ (verde) es el equilibrio estable de la logística.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-9))

> **Laboratorio interactivo: Bernoulli lado a lado: mueve el exponente $n$ y mira la ecuación en $y$ junto a la lineal en $v=y^{1-n}$, con las soluciones que se corresponden**
>
> Arranca en la logística de la galería ($n=2$, $P=Q=-1$, $y_0=0{,}1$). Mueve $n$, los coeficientes y la condición inicial. La figura de arriba es $y(x)$, con la aproximación de Runge-Kutta a guiones; la de abajo es $v(x)$. La lectura comprueba en el valor de $x$ que miras que $v=y^{1-n}$. Prueba $n=0{,}5$ con $y_0$ pequeño para ver una solución que llega a $0$ en tiempo finito, y $n=3$ con $Q=+1$ para ver una que explota (con $y_0=0{,}1$, cerca de $x=2{,}3$).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-lab-4

Jacob Bernoulli planteó esta ecuación en 1695, y Leibniz publicó ese mismo año la sustitución que la vuelve lineal.

## Riccati: si se conoce una solución, se reduce a Bernoulli

**Definición 2.27** (ecuación de Riccati). Una ecuación $y'=p(x)+q(x)\,y+r(x)\,y^2$ con $r\not\equiv0$ es de **Riccati** (*Riccati equation*). Con $r\equiv0$ es lineal; con $p\equiv0$, Bernoulli con $n=2$.

**Proposición 2.28** (reducción de Riccati). Si $y_1$ es una solución conocida, entonces $y=y_1+u$ es solución si y solo si $u'=(q+2ry_1)\,u+ru^2$, una Bernoulli con $n=2$; y con $v=1/u$ ($u\neq0$) queda la lineal

$$
v'=-(q+2ry_1)\,v-r .\tag{2.9}
$$

**Demostración · [Proposición 2.28](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-riccati).** Sustituye $y=y_1+u$: $y_1'+u'=p+q(y_1+u)+r(y_1+u)^2$. Como $y_1'=p+qy_1+ry_1^2$, al restar queda $u'=qu+2ry_1u+ru^2$. Para la segunda parte, $v=u^{-1}$ da $v'=-u'/u^2=-(q+2ry_1)\,u^{-1}-r$, que es [(2.9)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-riccati). La solución $y_1$ misma ($u=0$) es la que se pierde.

∎

**Ejemplo 2.29** (y′ = 1 + x² − 2xy + y²). Es Riccati con $p=1+x^2$, $q=-2x$, $r=1$, y $y_1=x$ es solución: $1=1+x^2-2x^2+x^2$. Como $q+2ry_1=-2x+2x=0$, $u'=u^2$ y $v'=-1$, luego $v=C-x$ y

$$
y=x+\frac{1}{C-x} .\tag{2.10}
$$

Cada solución explota en $x=C$: sube sin cota por la izquierda y baja sin cota por la derecha. Esa «explosión en tiempo finito» se estudia en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html). Otro caso: $y'=y^2-2/x^2$ tiene $y_1=1/x$; entonces $v'+\frac2xv=-1$, $(x^2v)'=-x^2$ y $y=\frac1x+\frac{3x^2}{3C-x^3}$.

**Observación 2.30** (La galería). **La logística con cosecha** (entra en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html); vuelve en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): $P'=P(1-P)-h$ es una Riccati con $r=-1$, y sus equilibrios (constantes) son justo las soluciones conocidas $y_1$ que la reducción necesita. Con $h=0{,}2$ valen $0{,}276393$ y $0{,}723607$.

*Diagrama: **Una ecuación de Riccati.** La recta verde $y_1=x$ es la solución conocida; las curvas son $x+1/(C-x)$, cada una con su asíntota vertical en $x=C$ (punteada). La gruesa es la de $C=1$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-diagrama-10))

> **Laboratorio interactivo: Riccati: elige una solución conocida $y_1$ y mira armarse la familia de soluciones $y_1+1/v$, con $v$ solución de una ecuación lineal**
>
> Elige una ecuación y una candidata $y_1$. La página comprueba si es solución; si lo es, resuelve la lineal de $v$ con el valor de $v$ que fijes y dibuja $y=y_1+1/v$, con las asíntotas donde $v=0$. Si no lo es, muestra la discrepancia. Prueba la segunda ecuación con $1/x$ y con $-2/x$, la tercera con $1$ y con $-1$, y la cuarta con cualquiera: no tiene solución conocida elemental.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#02-lab-5

Nada dice cómo hallar $y_1$: se prueban formas sencillas (constantes, $x$, $1/x$, $e^x$). Cuando $r=1$ y $q=0$, $y=-w'/w$ convierte $y'=p+y^2$ en la lineal de segundo orden $w''+pw=0$, y viceversa: con $p=x$ sale una ecuación de Airy, sin soluciones elementales, y por eso $y'=x+y^2$ no admite $y_1$ de las formas anteriores. Esa lineal de segundo orden es el tema de los [caps. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) y [7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html). La ecuación lleva el nombre de Jacopo Riccati, que la estudió en 1724, aunque Johann Bernoulli había publicado una de esta forma en 1694.

### Práctica (en la terminal): Con SymPy, clasificar y resolver diez ecuaciones de primer orden de los distintos tipos

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `clasificar.py`. Toma las ecuaciones del capítulo, pregunta a SymPy qué métodos reconoce con `classify_ode` y las resuelve con `dsolve`.

```
import sys

import sympy as sp

sys.stdout.reconfigure(encoding="utf-8")

x = sp.symbols("x")
y = sp.Function("y")
yp = y(x).diff(x)

ecuaciones = [
    ("separable", sp.Eq(yp, x * y(x))),
    ("homogénea", sp.Eq(yp, (x**2 + y(x) ** 2) / (x * y(x)))),
    ("coef. lineales", sp.Eq(yp, (x + y(x) - 3) / (x - y(x) - 1))),
    ("exacta", sp.Eq((2 * x * y(x) + 3) + (x**2 - 1) * yp, 0)),
    ("factor integrante", sp.Eq((3 * x * y(x) + y(x) ** 2) + (x**2 + x * y(x)) * yp, 0)),
    ("lineal", sp.Eq(yp + 2 * y(x), sp.exp(-x))),
    ("Bernoulli", sp.Eq(yp - y(x), -y(x) ** 2)),
    ("Riccati (y1 = x)", sp.Eq(yp, 1 + x**2 - 2 * x * y(x) + y(x) ** 2)),
    ("Riccati (y1 = 1/x)", sp.Eq(yp, y(x) ** 2 - 2 / x**2)),
    ("y' = (x + y)^2", sp.Eq(yp, (x + y(x)) ** 2)),
]

for nombre, ec in ecuaciones:
    pistas = sp.classify_ode(ec, y(x))
    print(f"== {nombre}: {ec.lhs} = {ec.rhs}")
    print("   métodos que reconoce:", ", ".join(pistas[:4]))
    try:
        sol = sp.dsolve(ec, y(x))
        print("   dsolve:", sol)
    except Exception as e:
        print("   dsolve falló:", type(e).__name__)
```

2. Ejecútalo con el entorno activado.

```
python clasificar.py
```

En esta máquina tardó unos 16 segundos y empezó así (sigue con las demás):

```
== separable: Derivative(y(x), x) = x*y(x)
   métodos que reconoce: separable, 1st_exact, 1st_linear, Bernoulli
   dsolve: Eq(y(x), C1*exp(x**2/2))
== homogénea: Derivative(y(x), x) = (x**2 + y(x)**2)/(x*y(x))
   métodos que reconoce: factorable, Bernoulli, 1st_homogeneous_coeff_best, 1st_homogeneous_coeff_subs_indep_div_dep
   dsolve: [Eq(y(x), -x*sqrt(C1 + 2*log(x))), Eq(y(x), x*sqrt(C1 + 2*log(x)))]
== coef. lineales: Derivative(y(x), x) = (x + y(x) - 3)/(x - y(x) - 1)
   métodos que reconoce: factorable, linear_coefficients, 1st_power_series, lie_group
   dsolve: Eq(log(x - 2), C1 - log(sqrt(1 + (y(x) - 1)**2/(x - 2)**2)) + atan((y(x) - 1)/(x - 2)))
== exacta: 2*x*y(x) + (x**2 - 1)*Derivative(y(x), x) + 3 = 0
   métodos que reconoce: factorable, 1st_exact, 1st_linear, Bernoulli
   dsolve: Eq(y(x), (C1 - 3*x)/(x**2 - 1))
```

3. Mira cuatro cosas en las diez ecuaciones: qué nombre sale primero, cuáles reconocen varios métodos, cómo se escribe la solución de la Riccati con $y_1=1/x$ y la de $y'=(x+y)^2$, y compara cada fórmula con la del capítulo.

**Qué observar:** SymPy reconoce `separable`, `1st_homogeneous_coeff_…`, `linear_coefficients`, `1st_exact`, `1st_linear`, `Bernoulli` y `1st_rational_riccati`: los mismos nombres de este capítulo. La ecuación separable $y'=xy$ la ve también como exacta, lineal y Bernoulli, es decir, hay varios caminos. La solución de la ecuación con factor integrante, $y=-x\pm\sqrt{C_1+x^4}/x$, coincide con $x^3y+\frac12x^2y^2=C$ de [(2.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-factor) despejando $y$ (con $C_1=2C$). Las de la Riccati con $y_1=1/x$ y la de $(x+y)^2$ salen con $i$ y exponenciales complejas: son las mismas $y=\frac1x+\frac{3x^2}{3C-x^3}$ y $y=\tan(x+C)-x$ escritas de otra manera.

> **En la práctica.** **Los programas aplican esta misma tabla.** `sympy.dsolve` empieza por `classify_ode`, que prueba los tipos de este capítulo (y otros, como `lie_group`, una técnica de simetrías para cuando ninguno encaja) y resuelve con el primero que sirve. Wolfram Alpha y la orden `DSolve` de Mathematica resuelven ecuaciones de estos tipos con una sola orden. Cuando no hay fórmula, se integra numéricamente: `scipy.integrate.solve_ivp` (Runge-Kutta, `RK45`) o `DifferentialEquations.jl` en Julia. Saber el tipo sigue sirviendo: dice qué esperar (una solución que explota, un equilibrio al que se acercan todas) antes de calcular.

## Ejercicios

**Ejercicio 2.1** ★☆☆. Resuelve $(1+x^2)\,y'=1+y^2$ con $y(0)=1$ y di dónde deja de existir la solución.

**Pista.** Separa: $dy/(1+y^2)=dx/(1+x^2)$ y usa $\arctan$.

**Solución.** $\arctan y=\arctan x+C$. Con $y(0)=1$, $C=\pi/4$ y $y=\tan(\arctan x+\pi/4)=\dfrac{x+1}{1-x}$, que explota en $x=1$ (allí $\arctan x+\pi/4$ llega a $\pi/2$). No hay soluciones constantes: $1+y^2\neq0$.

**Ejercicio 2.2** ★☆☆. Resuelve $xy'+2y=x^2$ para $x>0$.

**Pista.** Divide entre $x$ para llegar a la forma $y'+P y=Q$ y calcula $\mu=e^{\int P}$.

**Solución.** $y'+\frac2xy=x$, $\mu=x^2$, $(x^2y)'=x^3$, $x^2y=\frac{x^4}4+C$ y $y=\dfrac{x^2}4+\dfrac C{x^2}$.

**Ejercicio 2.3** ★☆☆. Comprueba que $(2xy+3)\,dx+(x^2-1)\,dy=0$ con $y(0)=1$ tiene solución $y=\frac{1+3x}{1-x^2}$ y di en qué intervalo vale.

**Pista.** Usa $F=x^2y+3x-y$ de [(2.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-exacta): la constante sale de $F(0,1)$. El intervalo está entre las dos rectas donde $N=0$.

**Solución.** $F(0,1)=-1$, luego $x^2y+3x-y=-1$ y $y(x^2-1)=-1-3x$, es decir $y=\frac{1+3x}{1-x^2}$. Es solución en el intervalo más grande que contiene a $x=0$ y no toca los puntos donde la fórmula no está definida: $(-1,1)$.

**Ejercicio 2.4** ★★☆. Resuelve $xy'=y+\sqrt{x^2+y^2}$ para $x>0$.

**Pista.** Es homogénea: con $y=vx$ queda $xv'=\sqrt{1+v^2}$. Recuerda que $\int dv/\sqrt{1+v^2}=\operatorname{arcsenh}v$.

**Solución.** $\operatorname{arcsenh}v=\ln x+c$, luego $v=\operatorname{senh}(\ln x+c)=\tfrac12\bigl(Kx-\tfrac1{Kx}\bigr)$ con $K=e^c>0$, y

$$
y=\tfrac12\left(Kx^2-\tfrac1K\right).
$$

Son parábolas. (Comprobación: $x y'=Kx^2$ y $y+\sqrt{x^2+y^2}=\tfrac12(Kx^2-\tfrac1K)+\tfrac12(Kx^2+\tfrac1K)=Kx^2$.)

**Ejercicio 2.5** ★★☆. Halla un factor integrante de $y\,dx+(x^2y-x)\,dy=0$ y resuélvela.

**Pista.** Calcula $(M_y-N_x)/N$ y simplifica factorizando $xy-1$.

**Solución.** $M_y=1$, $N_x=2xy-1$, $M_y-N_x=2-2xy=-2(xy-1)$ y $N=x(xy-1)$, así que $(M_y-N_x)/N=-2/x$ y $\mu=e^{-2\ln x}=x^{-2}$. La ecuación $\frac y{x^2}dx+\bigl(y-\frac1x\bigr)dy=0$ es exacta con $F=-\frac yx+\frac{y^2}2=C$.

**Ejercicio 2.6** ★★☆. Resuelve la ecuación de Bernoulli $xy'+y=x^2y^2$ para $x>0$ y nombra la solución que se pierde.

**Pista.** Divide entre $x$ para tener $y'+\frac1xy=xy^2$, con $n=2$ y $v=1/y$.

**Solución.** $v=1/y$ cumple $v'-\frac1xv=-x$, es decir $(v/x)'=-1$, $v=x(C-x)$ y $y=\dfrac1{x(C-x)}$. Se pierde $y\equiv0$.

**Ejercicio 2.7** ★★☆. La ecuación $y'=y^2-2/x^2$ también tiene la solución $y_1=-2/x$. Úsala para hallar la familia completa y comprueba que es la misma que con $y_1=1/x$.

**Pista.** Con $q=0$, $r=1$ y $y_1=-2/x$, [(2.9)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#eq:ed02-riccati) da $v'=\frac4xv-1$; multiplica por $x^{-4}$.

**Solución.** $(v/x^4)'=-x^{-4}$, luego $v/x^4=\frac1{3x^3}+D$, $v=\frac x3+Dx^4$ e $y=-\frac2x+\frac{3}{x+3Dx^4}=\dfrac{1-6Dx^3}{x(1+3Dx^3)}$. Con $y_1=1/x$ la familia era $y=\dfrac{3C+2x^3}{x(3C-x^3)}$. Para $C\neq0$ y $D\neq0$ las dos son la misma familia cuando $C=-1/(9D)$ (se comprueba dividiendo numerador y denominador entre $-3D$). Cada una contiene a la solución que usó la otra: $D=0$ da $y=1/x$ y $C=0$ da $y=-2/x$.

**Ejercicio 2.8** ★★★. Demuestra que $y'=F(x+y)$ se reduce a una separable y resuelve $y'=(x+y)^2$, $y(0)=0$.

**Pista.** Usa la [Proposición 2.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-prop-lineal-arg) con $u=x+y$.

**Solución.** Con $u=x+y$, $u'=1+F(u)$, que es separable. Para $F(u)=u^2$: $u'=1+u^2$, $u(0)=0$, luego $\arctan u=x$, $u=\tan x$ y $y=\tan x-x$, definida en $(-\pi/2,\pi/2)$.

**Ejercicio 2.9** ★★☆. El café de la galería está en una habitación que se calienta: $T_a(t)=20+t/10$ ($t$ en minutos). Resuelve $T'=-0{,}1(T-T_a)$ con $T(0)=90$, calcula $T(10)$ y di a qué distancia de la habitación queda $T$ a la larga.

**Pista.** Escribe la ecuación como $T'+0{,}1T=2+0{,}01t$ y busca una solución particular de la forma $a+bt$.

**Solución.** Con $y_p=a+bt$: $b+0{,}1a+0{,}1bt=2+0{,}01t$, así que $b=0{,}1$ y $a=19$. Entonces $T=19+0{,}1t+Ce^{-0{,}1t}$ y $T(0)=90$ da $C=71$. $T(10)=20+71e^{-1}=46{,}119440$. A la larga $T-T_a\to-1$: el café queda $1\,{}^{\circ}\mathrm{C}$ por debajo de la habitación, un retraso igual a la velocidad de calentamiento ($0{,}1$) dividida entre $k$.

**Ejercicio 2.10** ★★★. Sean $M=\dfrac{-y}{x^2+y^2}$ y $N=\dfrac{x}{x^2+y^2}$ en $\mathbb R^2\setminus\{0\}$. Demuestra que $M_y=N_x$ pero que $M\,dx+N\,dy=0$ no tiene función potencial en todo ese conjunto.

**Pista.** Si existiera $F$, la integral de $dF$ sobre cualquier curva cerrada sería $0$. Calcula la integral sobre la circunferencia unidad.

**Solución.** $M_y=-\dfrac{x^2-y^2}{(x^2+y^2)^2}=N_x$. Sobre $x=\cos\theta$, $y=\operatorname{sen}\theta$: $M\,dx+N\,dy=(\operatorname{sen}^2\theta+\cos^2\theta)\,d\theta=d\theta$, y la integral de $0$ a $2\pi$ vale $2\pi\neq0$. Si $F$ existiera, $\oint dF=F(\text{final})-F(\text{inicial})=0$. El potencial local es el ángulo $\theta$, que no se puede definir de forma continua en todo el plano sin el origen: por eso el [Teorema 2.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html#ed02-criterio-exacta) pide un rectángulo.

## Con la IA

### Prompt para la IA: Ponme a prueba: reconocer el tipo

```
Dame cinco ecuaciones de primer orden, una por una, sin decir su tipo. Yo diré de qué tipo es (separable, homogénea, exacta, lineal, Bernoulli o Riccati) y qué sustitución usaría. Corrige cada respuesta y dime qué solución constante o rayo podría haber perdido.
```

### Prompt para la IA: Revisa mi demostración

```
Voy a escribir por qué $\mu=e^{\int g\,dx}$ es un factor integrante cuando $(M_y-N_x)/N$ depende solo de $x$. Señala el primer paso no justificado (en especial el signo) sin darme la demostración correcta.
```

## La idea clave

Una ecuación de primer orden no se resuelve «a ciegas»: se reconoce su forma y se elige la sustitución que la deja en una integral (separar, escalar, trasladar, multiplicar por un factor). Cada sustitución cuesta algo, casi siempre una solución constante, un rayo o un punto, y por eso hay que escribirlas aparte. **Cada método de primer orden es una sustitución que convierte la ecuación en una integral.**

## Pruébate

### Pruébate

- **¿Qué solución se pierde al separar variables?**
  Respuesta: Las constantes con $h(y^*)=0$, porque se divide por $h(y)$.
- **¿Qué significa que una ecuación sea homogénea de grado cero?**
  Respuesta: Que $f(tx,ty)=f(x,y)$: la pendiente solo depende de $y/x$.
- **¿Cuándo es exacta $M\,dx+N\,dy=0$ en un rectángulo?**
  Respuesta: Cuando $M_y=N_x$.
- **Si $(M_y-N_x)/N$ depende solo de $x$, ¿cuál es el factor integrante?**
  Respuesta: $\mu=e^{\int g\,dx}$ con $g=(M_y-N_x)/N$.
- **¿Qué sustitución vuelve lineal una Bernoulli?**
  Respuesta: $v=y^{1-n}$.
- **¿Qué hace falta saber para reducir una Riccati?**
  Respuesta: Una solución conocida $y_1$: después $u=y-y_1$ y $v=1/u$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice exactamente el teorema de Clairaut-Schwarz sobre las derivadas parciales mixtas, y qué hipótesis necesita?
   Pista: busca «symmetry of second derivatives» y un ejemplo donde falle.
2. ¿Qué es un grupo de simetrías de Lie y cómo explica por qué las sustituciones de este capítulo funcionan?
   Pista: busca «Lie symmetry first order differential equation» y el método `lie_group` de SymPy.
3. ¿Por qué $\int e^{-x^2}dx$ no se puede escribir con funciones elementales?
   Pista: busca «Liouville theorem elementary functions».
4. ¿Qué es la ecuación de Chebyshev y qué polinomios resuelve?
   Pista: busca «Chebyshev differential equation».

## Para saber más

### Para saber más

- [Exact differential equation](https://en.wikipedia.org/wiki/Exact_differential_equation) · el criterio de exactitud y el factor integrante, en inglés
- [Integrating factor](https://en.wikipedia.org/wiki/Integrating_factor) · el factor para las lineales y para las exactas, en inglés
- [Bernoulli differential equation](https://en.wikipedia.org/wiki/Bernoulli_differential_equation) · la sustitución y su historia, en inglés
- [Riccati equation](https://en.wikipedia.org/wiki/Riccati_equation) · reducción, relación con las lineales de segundo orden e historia, en inglés
- [Separation of variables](https://en.wikipedia.org/wiki/Separation_of_variables) · el método y sus límites, en inglés
- [Linear equations](https://tutorial.math.lamar.edu/Classes/DE/Linear.aspx) · la lineal de primer orden con ejemplos resueltos (Paul's Online Notes), en inglés
- [Jacob Bernoulli en MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Bernoulli_Jacob/) · la vida y el trabajo de Bernoulli, en inglés
- [SymPy: ecuaciones diferenciales ordinarias](https://docs.sympy.org/latest/modules/solvers/ode.html) · los métodos que reconoce classify_ode, en inglés

---

# Modelos de primer orden y equilibrios

*Un caldo de cultivo que se llena de bacterias, un rumor que se contagia, un tanque que se llena de sal, un condensador que se carga y un paracaidista que alcanza su velocidad final: seis modelos y apenas dos formas de ecuación. Este capítulo los deduce con sus unidades, los resuelve con los métodos del capítulo 2 y aprende a leer el destino de cualquier ecuación autónoma sin resolverla, mirando el signo de f entre los equilibrios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html.

El material de Matemática está en proceso de curado: puede tener errores.

Pon diez bacterias en un frasco con caldo y azúcar. Al principio cada una se divide a su ritmo y la población crece más cuanto más hay. Pero el frasco es finito: el azúcar escasea, los desechos se acumulan y cada bacteria se divide más despacio. La población sube, se frena y se queda en una cifra que el frasco puede sostener.

Esa historia es una ecuación. Si $P(t)$ es la población, el ritmo **por individuo** es $P'/P$. Empieza en un valor $r$ y baja a cero cuando la población toca el techo $K$; la forma más simple de bajar es en línea recta, $P'/P=r(1-P/K)$. La misma forma, con otros nombres, describe un rumor, un tanque de sal, un condensador y un paracaidista.

Este capítulo usa el campo de direcciones del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y la ecuación lineal del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html). Lo que no tiene fórmula se lee con la geometría de los equilibrios y el signo de $f$: la primera mirada de la [teoría cualitativa](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), aquí con demostraciones completas en una sola variable.

## Crecimiento exponencial, logístico y limitado

Tres leyes de crecimiento resumen casi todo lo que se verá. Se distinguen por cómo cambia el ritmo por individuo.

### Exponencial: el ritmo por individuo es constante

Si cada individuo aporta lo mismo, $P'/P=r$:

$$
P'=rP,\qquad P(t)=P_0e^{rt}.\tag{3.1}
$$

Que estas sean **todas** las soluciones lo demuestra el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html). Con $r=0{,}02$ por año, la población se duplica cada $\ln 2/r=34{,}6574$ años. Con $r<0$ es una **desintegración** (*decay*): $N'=-kN$.

**Observación 3.1** (La galería). **El carbono 14** $N'=-kN$, con vida media de $5730$ años, entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí, que es su última aparición. De la vida media sale $k=\ln 2/5730=1{,}209681\cdot10^{-4}$ por año.

Un hueso con el $60\,\%$ de su carbono 14 original tiene $t=\ln(1/0{,}6)/k=4222{,}8$ años: es la **datación por radiocarbono** (*radiocarbon dating*).

### Limitado: el ritmo cae hasta una meta

Si algo se acerca a una meta con rapidez proporcional a lo que falta, $y'=k(K-y)$: es la ley de Newton del café del cap. 1. Un solo resultado cubre este caso y varios más del capítulo.

**Observación 3.2** (La galería). **El café** $T'=-k(T-T_a)$, con $T_0=90$ °C, $T_a=20$ °C y $k=0{,}1$ min⁻¹, entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y volvió en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html). Aquí es el crecimiento limitado, con meta $T_a$.

**Proposición 3.3** (la lineal de coeficientes constantes). Sean $a$ y $b\neq0$ constantes. La solución de $y'=a-by$, $y(0)=y_0$, es

$$
y(t)=\frac ab+\Big(y_0-\frac ab\Big)e^{-bt}.
$$

Si $b>0$, todas las soluciones tienden a $a/b$ y lo hacen con **constante de tiempo** (*time constant*) $\tau=1/b$: en cada intervalo de longitud $\tau$, lo que falta para llegar se multiplica por $e^{-1}\approx0{,}368$.

**Demostración · [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte).** *Idea:* trasladar la meta al origen. Sea $u=y-a/b$. Como $a/b$ es constante, $u'=y'=a-by=-b\,(y-a/b)=-bu$. Por el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), las soluciones de $u'=-bu$ son exactamente $u=Ce^{-bt}$, y $u(0)=y_0-a/b$ fija $C$. Deshaciendo el cambio, $y=a/b+u$. Si $b>0$, $e^{-bt}\to0$ y $y\to a/b$; y $u(t+\tau)=e^{-b\tau}u(t)=e^{-1}u(t)$. $\blacksquare$

∎

Con el café, $a=kT_a=2$ y $b=k=0{,}1$: $T(10)=45{,}751561$ °C y llega a $40$ °C en $10\ln3{,}5=12{,}527630$ min. Con $b<0$ la fórmula sigue valiendo, pero la meta $a/b$ repele en lugar de atraer (sección 6).

### Logístico: el ritmo por individuo baja en línea recta

**Definición 3.4** (ecuación logística). La **ecuación logística** (*logistic equation*) es

$$
P'=rP\Big(1-\frac PK\Big),\qquad r>0,\ K>0.\tag{3.2}
$$

$r$ es la **tasa de crecimiento intrínseca** (*intrinsic growth rate*, el ritmo por individuo cuando hay poco) y $K$ la **capacidad de carga** (*carrying capacity*, lo que el medio sostiene).

**Observación 3.5** (La galería). **La logística** $P'=rP(1-P/K)$ entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí; su cosecha $P'=P(1-P)-h$ (la misma «pesca con cuota» de [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)) es la sección 7. Con $r=K=1$ y $P_0=0{,}1$, $P(2)=0{,}450853$ y $P(5)=0{,}942826$.

*Diagrama: **Tres leyes de crecimiento.** Con la misma población inicial $0{,}1$ y el mismo techo $1$: la exponencial (a guiones) sube sin freno y se sale del dibujo; la limitada (negra) sube rápido al principio y se frena; la logística (azul) tiene forma de S, lenta al inicio, rápida en el medio y lenta al final.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-1))

Pierre-François Verhulst propuso la ecuación en 1838 para corregir el crecimiento exponencial de Malthus (1798) y le dio el nombre de «logística» en un trabajo de 1844 publicado en 1845.

*Diagrama: **La logística en el campo de direcciones** ($r=K=1$). Las flechas dependen solo de $P$, no de $t$: son iguales a lo largo de cada horizontal. Las rectas $P=0$ y $P=1$ son soluciones constantes (equilibrios). Toda solución entre $0$ y $1$ sube en forma de S; por encima de $1$ baja hacia $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-2))

**Proposición 3.6** (la solución logística). La solución de [(3.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-logistica) con $P(0)=P_0>0$ es

$$
P(t)=\frac{K}{1+\left(\frac K{P_0}-1\right)e^{-rt}}.\tag{3.3}
$$

Si $P_0>0$, $P(t)\to K$ cuando $t\to\infty$. Si $0<P_0<K$, la curva es creciente, con un único punto de inflexión (*inflection point*) en $P=K/2$, donde el crecimiento es máximo, $rK/4$. Si $P_0>K$, es decreciente y no tiene inflexión.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-logistica-sol).** Separar variables divide por $P(1-P/K)$, así que se pierden las soluciones constantes $P=0$ y $P=K$ (que son equilibrios y se cuentan aparte). Con $0<P<K$:

$$
\int\frac{K\,dP}{P(K-P)}=\int\Big(\frac1P+\frac1{K-P}\Big)dP=\ln\Big|\frac P{K-P}\Big|=rt+C
$$

(fracciones parciales, repasadas en [Cálculo](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)). Despejando, $\dfrac{P}{K-P}=A\,e^{rt}$ con $A=\dfrac{P_0}{K-P_0}$, y de ahí $P=\dfrac{K}{1+(K/P_0-1)e^{-rt}}$. El cálculo vale también si $P_0>K$: entonces $A<0$, el denominador $1+(K/P_0-1)e^{-rt}$ queda entre $0$ y $1$ (porque $K/P_0-1\in(-1,0)$) y $P>K$. Como $e^{-rt}\to0$, $P\to K$.

Para el signo de $P'$: es el de $P(1-P/K)$, positivo si $0<P<K$ y negativo si $P>K$. Para la inflexión, derivar $P'=rP(1-P/K)$ da $P''=r(1-2P/K)P'$; con $0<P<K$, $P'>0$, así que $P''$ cambia de signo solo en $P=K/2$, de positivo a negativo. Si $P>K$, $P'<0$ y $1-2P/K<0$, de modo que $P''>0$ siempre. El crecimiento $P'=rP(1-P/K)$ es una parábola en $P$ con máximo en $K/2$, de valor $rK/4$. $\blacksquare$

∎

Con $r=K=1$ y $P_0=0{,}1$, la mitad de la capacidad llega en $\ln9=2{,}197225$, el $90\,\%$ en $4{,}394449$ y el $95\,\%$ en $5{,}141664$. **Ninguna población real la obedece al pie de la letra**: acierta en la S y en el techo, y falla donde hay edades, estaciones o depredadores.

### Práctica (en la terminal): Ajustar una curva logística a la población de un país con datos del Banco Mundial

Vas a descargar la población de un país por la **API** (*Application Programming Interface*, interfaz de programación) pública del Banco Mundial y ajustar la curva [(3.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-logistica-sol) con `curve_fit`. Usa la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado.

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `logistica_ajuste.py` dentro de la carpeta. Los datos vienen de `api.worldbank.org`; si no hay red, el programa lo dice y termina.

```
"""Ajusta una curva logística a la población de un país (datos abiertos del Banco Mundial).

Uso: python logistica_ajuste.py [CÓDIGO]   (por defecto COL; prueba también MEX, ESP, ARG, KOR)
"""
import sys
import json
import urllib.request

import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

sys.stdout.reconfigure(encoding="utf-8")
pais = sys.argv[1] if len(sys.argv) > 1 else "COL"
url = f"https://api.worldbank.org/v2/country/{pais}/indicator/SP.POP.TOTL?format=json&per_page=100"

try:
    with urllib.request.urlopen(url, timeout=30) as r:
        datos = json.load(r)[1]
except Exception as e:
    sys.exit(f"No pude descargar los datos ({e}). Revisa tu conexión o el código del país.")

serie = sorted((int(d["date"]), d["value"]) for d in datos if d["value"] is not None)
anios = np.array([a for a, _ in serie], float)
pob = np.array([v for _, v in serie], float) / 1e6  # millones de personas
t = anios - anios[0]
print(f"{pais}: {len(t)} años, de {int(anios[0])} a {int(anios[-1])}; {pob[0]:.2f} → {pob[-1]:.2f} millones")

def logistica(t, K, r, P0):
    return K / (1 + (K / P0 - 1) * np.exp(-r * t))

def ajusta(n):
    """Ajusta con los primeros n datos y devuelve (K, r, P0)."""
    p, _ = curve_fit(logistica, t[:n], pob[:n], p0=[2 * pob[n - 1], 0.03, pob[0]], maxfev=20000)
    return p

completo = ajusta(len(t))
recortado = ajusta(len(t) - 10)
for nombre, p in (("todos los años", completo), ("sin los últimos 10", recortado)):
    K, r, P0 = p
    print(f"{nombre:>20}: K = {K:8.2f} millones   r = {r:.4f} por año   P0 = {P0:.2f}   (mitad de K en {anios[0] + np.log(K / P0 - 1) / r:.1f})")

plt.figure(figsize=(8, 4.5))
plt.plot(anios, pob, "k.", label="datos")
tt = np.linspace(0, t[-1] + 60, 400)
plt.plot(anios[0] + tt, logistica(tt, *completo), label="ajuste con todos los años")
plt.plot(anios[0] + tt, logistica(tt, *recortado), "--", label="ajuste sin los últimos 10")
plt.axvline(anios[-10], color="0.7", lw=1)
plt.xlabel("año")
plt.ylabel("millones de personas")
plt.legend()
plt.tight_layout()
plt.savefig("logistica_ajuste.png", dpi=120)
plt.show()
```

2. Ejecútalo con Colombia (el código por defecto) y después con España.

```
python logistica_ajuste.py
python logistica_ajuste.py ESP
```

Con los datos del 25 de diciembre de 2026 (la serie se actualiza cada año y tus cifras pueden moverse), imprimió esto y guardó `logistica_ajuste.png`:

```
COL: 66 años, de 1960 a 2025; 15.61 → 53.43 millones
      todos los años: K =    70.18 millones   r = 0.0362 por año   P0 = 15.79   (mitad de K en 1994.1)
  sin los últimos 10: K =    66.90 millones   r = 0.0378 por año   P0 = 15.65   (mitad de K en 1991.4)
ESP: 66 años, de 1960 a 2025; 30.45 → 49.36 millones
      todos los años: K =   81.81 millones   r = 0.0138 por año   P0 = 31.04   (mitad de K en 1995.6)
  sin los últimos 10: K =  331.32 millones   r = 0.0084 por año   P0 = 31.29   (mitad de K en 2230.0)
```

**Qué observar:** en Colombia, quitar diez años mueve la capacidad estimada de $70{,}18$ a $66{,}90$ millones: el ajuste es estable porque los datos ya muestran el frenado. En España salta de $81{,}81$ a $331{,}32$ millones: sin los últimos años la serie parece casi exponencial y **$K$ queda casi sin determinar**. Un ajuste logístico informa sobre $K$ solo cuando los datos ya pasaron la inflexión. Prueba `MEX` o `KOR` y mira dónde cae la «mitad de $K$» respecto de los datos.

## Epidemias: el modelo SI

Un rumor, un virus que nunca se cura o un producto que cada cliente le cuenta a otro siguen la misma regla: para contagiarse hay que encontrar a alguien contagiado. En el **modelo SI** (*SI model*, de *susceptible* e *infectado*) un pueblo de $N$ personas se divide en susceptibles $S$ e infectados $I$, y nadie se cura.

**Observación 3.7** (La galería). **La epidemia SI** $I'=\beta I(1-I/N)$, con $N=200$, $\beta=0{,}5$ por día e $I_0=1$, entra aquí. Vuelve en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html) como **SIR** (*susceptible-infected-recovered*, susceptible-infectado-recuperado), donde los infectados se curan.

Cada infectado encuentra personas al azar, y una fracción $S/N$ son susceptibles. Si $\beta$ es el número de encuentros contagiosos por infectado y por día cuando todos son susceptibles, los contagios nuevos por día son $\beta\,I\,S/N$. Con $S=N-I$:

$$
I'=\beta I\Big(1-\frac IN\Big),\qquad I(t)=\frac{N}{1+\left(\frac N{I_0}-1\right)e^{-\beta t}}.\tag{3.4}
$$

Es la logística, con $K=N$ y $r=\beta$: se resuelve con la [Proposición 3.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-logistica-sol). Con los valores de la galería, $I(t)=200/(1+199e^{-0{,}5t})$, la mitad del pueblo ($100$ personas) se contagia en $\ln199/\beta=10{,}586610$ días, $I(10)=85{,}4390$, llega a $190$ (el $95\,\%$) en $16{,}4755$ días y el ritmo máximo es $\beta N/4=25$ contagios por día, justo en la mitad.

*Diagrama: **El modelo SI de un pueblo de 200.** Arriba, la curva de contagiados: lenta al inicio, rápida alrededor del día $10{,}59$ y lenta al final. Abajo, la velocidad $I'$ según cuántos hay ya: nula en $I=0$ (hueco, inestable) y en $I=200$ (lleno, estable) y máxima en $I=100$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-3))

La fórmula describe un pueblo **grande**. En uno de 200 hay azar: el primer contagio tarda un tiempo aleatorio. El laboratorio simula el contagio persona por persona.

> **Laboratorio interactivo: El modelo SI con semilla: simula un pueblo de 200 personas con contagios al azar, repite con varias semillas y compara el promedio con la curva logística**
>
> Cada simulación sigue la regla del modelo, pero cada contagio llega tras un tiempo aleatorio (el método exacto de Gillespie). Arranca con $\beta=0{,}5$, $I_0=1$ y la **semilla** (*seed*: el número que fija los «dados», de modo que dos personas con la misma semilla ven lo mismo) $2026$. Pulsa «Cincuenta más» varias veces y mira cómo el promedio de las simulaciones (a guiones) se compara con la curva del modelo (verde) y qué forma tiene el histograma. Cambia $\beta$ o $I_0$ y luego «Otra semilla».
>
> Cada simulación contagia persona por persona con la misma regla que el modelo, pero tirando los dados. Arriba, las curvas; abajo, en qué día cada una llegó a 100 contagiados.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-1

Con la semilla $2026$ y $251$ simulaciones (la inicial y cinco «Cincuenta más»), los días hasta llegar a $100$ contagiados promedian $11{,}77$, con desviación $2{,}68$, contra $10{,}586610$ del modelo; y el promedio de $I$ en $t=10$ es $69{,}51$ contra $85{,}44$. Dos lecciones. Primera: **el modelo determinista es el comportamiento típico, no el promedio exacto**: los primeros contagios, pocos y azarosos, deciden cuándo despega todo, y eso corre la S hacia la derecha (aquí, $1{,}18$ días) aunque se repita muchas veces. Segunda: la **forma** de la S se conserva, y mejora cuando el pueblo es más grande. Esta simulación exacta por eventos aleatorios se conoce como algoritmo de Gillespie. Una epidemia real, donde los enfermos sanan, pide el SIR del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html); su aplicación está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html).

## Problemas de mezclas y circuitos RC

### El tanque de salmuera

**Observación 3.8** (La galería). **El tanque de salmuera** (100 L, entran $5$ L/min con $2$ g/L, salen $5$ L/min, $x(0)=0$) entra aquí. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) y, como dos tanques acoplados, en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html).

Un tanque de $100$ L tiene agua pura. Entra salmuera de $2$ g/L a $5$ L/min y la mezcla bien agitada sale a $5$ L/min. ¿Cuánta sal $x(t)$, en gramos, hay a los $t$ minutos? La regla es un **balance**: lo que cambia es lo que entra menos lo que sale. Entra $5\ \text{L/min}\times2\ \text{g/L}=10$ g/min. Sale, por litro, la concentración del tanque, $x/100$ g/L, por los $5$ L/min: $x/20$ g/min. Los litros se cancelan y quedan gramos por minuto:

$$
x'=10-\frac x{20},\qquad x(0)=0.\tag{3.5}
$$

Es la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=10$ y $b=1/20$: $x(t)=200(1-e^{-t/20})$. La constante de tiempo es $\tau=20$ min y la meta, $a/b=200$ g, es justo $100\ \text{L}\times2\ \text{g/L}$: el tanque termina con la concentración de lo que entra. Con $x(20)=126{,}424112$ g ($63{,}2\,\%$ de la meta) y el $95\,\%$ a los $20\ln20=59{,}9146$ min, se ve que en una hora el tanque está casi en equilibrio. Si salen $3$ L/min, el volumen cambia y el coeficiente deja de ser constante: se resuelve con el factor integrante del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html) (ejercicio 3).

### El circuito RC

Un **circuito RC** (*RC circuit*) tiene una fuente de voltaje $E$, una **resistencia** $R$ (*resistor*, que frena la corriente) y un **condensador** $C$ (*capacitor*, que acumula carga) en serie. Tres leyes: las caídas de voltaje suman el de la fuente, $E=V_R+V_C$ (Kirchhoff); $V_R=R\,I$ (Ohm, con $I$ la corriente en amperios); y el condensador guarda la carga $Q=C\,V_C$, con $I=Q'=C\,V_C'$. Sustituyendo,

$$
RC\,V_C'=E-V_C,\qquad V_C(0)=0.\tag{3.6}
$$

**Observación 3.9** (La galería). **El circuito RC** ($E=12$ V, $R=1$ kΩ, $C=1$ mF, así que $RC=1$ s) entra aquí. Vuelve en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) como **RLC** (resistencia, inductor y condensador) y en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html).

Las unidades cuadran: $\Omega\cdot\text{F}=\text{s}$, así que $\tau=RC=1\,000\ \Omega\times0{,}001\ \text{F}=1$ s. La [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) da $V_C=E(1-e^{-t/RC})$, con $V_C(1)=7{,}585447$ V, $V_C(3)=11{,}402555$ V y el $99\,\%$ de $12$ V a los $\ln100=4{,}6052$ s. Al cerrar el interruptor la corriente inicial es $E/R=12$ mA y cae a cero a medida que el condensador se llena.

*Diagrama: **Misma ecuación, misma curva.** Arriba, un tanque de salmuera y un circuito RC, con sus ecuaciones $x'=10-x/20$ y $V_C'=12-V_C$. Abajo, la fracción del valor final contra $t/\tau$: $63\,\%$ en $\tau$, $86\,\%$ en $2\tau$, $95\,\%$ en $3\tau$ y $99\,\%$ en $5\tau$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-4))

| Sistema | Ecuación | $a$ | $b=1/\tau$ | Meta $a/b$ |
|---|---|---|---|---|
| Café | $T'=2-0{,}1\,T$ | $kT_a=2$ °C/min | $0{,}1$ min⁻¹ | $20$ °C |
| Tanque | $x'=10-x/20$ | $10$ g/min | $\tfrac1{20}$ min⁻¹ | $200$ g |
| Circuito RC | $V_C'=12-V_C$ | $12$ V/s | $1$ s⁻¹ | $12$ V |

Tres fenómenos sin relación física comparten ecuación y curva. El modelo captura la **forma**: una entrada constante y una pérdida proporcional a lo acumulado. [Teoría de sistemas](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) la generaliza a existencias y flujos.

> **En la práctica.** Un simulador de circuitos como **SPICE** (*Simulation Program with Integrated Circuit Emphasis*) integra numéricamente ecuaciones de esta forma, una por nodo; un filtro pasa-bajas (*low-pass filter*) es un circuito RC cuyo $\tau$ fija qué frecuencias deja pasar. En química, hidrología y farmacología, los modelos de **compartimentos** (*compartment models*) son redes de tanques como el de arriba. El método es siempre el balance de lo que entra y lo que sale.

## Caída libre en un medio resistente y la velocidad terminal

Un paracaidista cae y el aire lo frena. La **segunda ley de Newton** (*Newton's second law*) dice que masa por aceleración es la suma de las fuerzas. Actúan el **peso** $mg$, hacia abajo, y la **resistencia del aire** $R(v)$ (*drag*), hacia arriba y creciente con la rapidez. Tomando $v$ hacia abajo,

$$
m\,v'=mg-R(v).\tag{3.7}
$$

Hay dos modelos habituales. La **resistencia lineal**, $R=c\,v$ con $c$ en kg/s, vale para velocidades pequeñas en un fluido espeso. La **cuadrática**, $R=k\,v^2$ con $k$ en kg/m, para velocidades altas en el aire, donde el objeto empuja el aire que tiene delante. Las unidades cuadran: $\text{kg/s}\cdot\text{m/s}=\text{N}$ y $\text{kg/m}\cdot\text{m}^2/\text{s}^2=\text{N}$.

**Observación 3.10** (La galería). **El paracaidista** ($m=80$ kg, $g=9{,}81$ m/s²; lineal con $c=15$ kg/s; cuadrático con $k=0{,}25$ kg/m) entra aquí y no vuelve en otros capítulos.

*Diagrama: **Fuerzas sobre el paracaidista.** Al soltarse ($v=0$) solo actúa el peso. A medida que $v$ crece, la resistencia (hacia arriba) crece y la fuerza neta disminuye. En la velocidad terminal la resistencia iguala al peso y la fuerza neta es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-5))

La velocidad deja de cambiar cuando $v'=0$, es decir, cuando $R(v)=mg$. Es un **equilibrio** de la ecuación, que se llama **velocidad terminal** (*terminal velocity*): $v_t=mg/c$ en el modelo lineal y $v_t=\sqrt{mg/k}$ en el cuadrático. Con la galería, $v_t=80\cdot9{,}81/15=52{,}32$ m/s en el primero y $\sqrt{80\cdot9{,}81/0{,}25}=56{,}028564$ m/s en el segundo, del orden de $200$ km/h, la de una persona en caída libre. Son parecidas. La pregunta es otra: **¿cuál modelo llega antes al $95\,\%$ de su propia velocidad terminal?** Haz tu apuesta antes de calcular.

> **Laboratorio interactivo: Velocidad terminal: mueve la masa y los coeficientes y mira la velocidad acercarse a su límite**
>
> Elige tu apuesta: ¿qué modelo llega antes al $95\,\%$ de su velocidad terminal, el lineal ($c=15$ kg/s) o el cuadrático ($k=0{,}25$ kg/m)? Mientras apuestas puedes mover $m$, $c$ y $k$ y ver las velocidades terminales. «Soltar y comprobar» muestra las dos curvas, los tiempos y el veredicto. Después busca valores con los que gane el otro.
>
> Primero apuesta. Mientras tanto puedes mover la masa y los dos coeficientes y ver cómo cambian las velocidades terminales, sin ver todavía las curvas. Después de comprobar, las curvas siguen moviéndose con los deslizadores: busca valores con los que la otra gane.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-2

Ahora las soluciones. En el modelo lineal, $v'=g-(c/m)v$ es la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=g$ y $b=c/m$:

$$
v(t)=v_t\big(1-e^{-ct/m}\big),\qquad \tau=\frac mc.\tag{3.8}
$$

La constante de tiempo es $m/c=5{,}3333$ s, $v(10)=44{,}296468$ m/s, y el $95\,\%$ se alcanza en $\tau\ln20=15{,}9772$ s. El modelo cuadrático no es de ese tipo, pero se separa.

**Proposición 3.11** (la caída con resistencia cuadrática). La solución de $m\,v'=mg-kv^2$ con $v(0)=0$ es

$$
v(t)=v_t\tanh\!\Big(\frac{g\,t}{v_t}\Big),\qquad v_t=\sqrt{\frac{mg}{k}}.\tag{3.9}
$$

Llega al $95\,\%$ de $v_t$ en $t_{95}=\dfrac{v_t}{g}\operatorname{artanh}0{,}95$.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-tanh).** Como $v_t^2=mg/k$, la ecuación es $v'=\dfrac kmv_t^2-\dfrac kmv^2=\dfrac kmv_t^2\big(1-\dfrac{v^2}{v_t^2}\big)$, y $k v_t^2/m=g$. Separar variables divide por $1-v^2/v_t^2$ y pierde las constantes $v=\pm v_t$; para $|v|<v_t$ (que es donde empieza $v(0)=0$):

$$
\int\frac{dv}{1-v^2/v_t^2}=v_t\operatorname{artanh}\frac v{v_t}=gt+C.
$$

Con $v(0)=0$, $C=0$ y $v=v_t\tanh(gt/v_t)$. La solución nunca llega a $v_t$ (la tangente hiperbólica es menor que $1$), de acuerdo con la unicidad: no puede cruzar la solución constante $v_t$. Despejando $\tanh(gt/v_t)=0{,}95$ sale $t_{95}$. $\blacksquare$

∎

Con la galería, $v(10)=52{,}749607$ m/s y $t_{95}=(56{,}028564/9{,}81)\operatorname{artanh}0{,}95=10{,}4620$ s: **gana el cuadrático**, contra $15{,}9772$ s del lineal. Pero no es una ley: con la misma masa y el mismo $k$ empatan en $c=22{,}9076$ kg/s, y con un $c$ mayor gana el lineal; con $k=0{,}1$ el cuadrático tarda $16{,}5418$ s. El tiempo de llegada depende de la ecuación **y** de los coeficientes; la velocidad terminal, solo de dónde se anula $f$.

*Diagrama: **Dos modelos de caída con la galería.** Velocidad contra tiempo: lineal (a guiones) y cuadrática (continua), con sus velocidades terminales a rayas y el $95\,\%$ de cada una marcado. Con estos valores el modelo cuadrático llega antes ($10{,}46$ s contra $15{,}98$ s).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-6))

Sin resistencia el paracaidista llevaría $98{,}1$ m/s a los $10$ s y habría caído $490{,}5$ m; con resistencia cuadrática, $52{,}7$ m/s y $347{,}98$ m. El efecto del aire es enorme.

## Trayectorias ortogonales

Las líneas del campo eléctrico cortan a las equipotenciales en ángulo recto; el calor cruza las isotermas perpendicularmente; el agua baja por la máxima pendiente, perpendicular a las curvas de nivel de un mapa.

**Definición 3.12** (trayectorias ortogonales). Dada una familia de curvas $F(x,y,c)=0$ (una curva por cada valor de $c$), sus **trayectorias ortogonales** (*orthogonal trajectories*) son las curvas que cortan a cada miembro de la familia en ángulo recto, es decir, con tangentes perpendiculares.

Dos rectas con pendientes $m_1$ y $m_2$ son perpendiculares si y solo si $m_1m_2=-1$ (sus vectores $(1,m_1)$ y $(1,m_2)$ tienen producto escalar $1+m_1m_2=0$); una vertical y una horizontal son el caso que la fórmula no cubre.

**Proposición 3.13** (cómo se hallan). Si la familia cumple una ecuación diferencial $y'=m(x,y)$ (se obtiene derivando $F(x,y,c)=0$ y eliminando $c$), sus trayectorias ortogonales son las soluciones de $y'=-1/m(x,y)$.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-metodo-ortogonal).** Por $(x_0,y_0)$ pasa una curva de la familia con pendiente $m(x_0,y_0)$; una que la corta ahí en ángulo recto tiene pendiente $-1/m(x_0,y_0)$. Una curva con esa pendiente en cada punto es una solución de $y'=-1/m(x,y)$. $\blacksquare$

∎

*Ejemplo.* La familia $y=cx^2$. Derivar: $y'=2cx$, y como $c=y/x^2$, $y'=2y/x$. La ortogonal cumple $y'=-x/(2y)$, que se separa: $2y\,dy=-x\,dx$, $y^2=-x^2/2+C$, es decir

$$
x^2+2y^2=k.\tag{3.10}
$$

Son elipses. Por $(1,1)$ pasa la parábola con $c=1$ y la elipse con $k=3$: en ese punto las pendientes son $2$ y $-1/2$, producto $-1$.

*Diagrama: **Parábolas y elipses.** Las parábolas $y=cx^2$ (continuas) y las elipses $x^2+2y^2=k$ (a guiones) se cortan en ángulo recto; cada cuadradito marca un cruce. La escala es la misma en los dos ejes, para que los ángulos no se deformen.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-7))

> **Laboratorio interactivo: Trayectorias ortogonales: elige una familia de curvas y mira a la página dibujar la familia perpendicular, con el ángulo recto marcado en cada cruce**
>
> Elige una de las ocho familias. La página muestra la ecuación diferencial que sale de eliminar $c$, la de la perpendicular y su solución, y dibuja las dos familias con un cuadrito de ángulo recto en cada cruce. Arrastra sobre el dibujo (o usa los deslizadores) para elegir una pareja concreta. La lectura mide el ángulo entre las tangentes en todos los cruces: debe dar $90^\circ$, salvo el error de dibujar con segmentos.
>
> Toca o arrastra sobre el dibujo para pasar la pareja de curvas por ese punto, o usa los dos deslizadores. El cuadrito grande marca el cruce de la pareja elegida.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-3

Las curvas del dibujo se trazan con segmentos, y por eso el ángulo medio sale entre $89{,}6^\circ$ y $90{,}0^\circ$ según la familia: lo que se mide es el error del dibujo, no del teorema. Un caso para mirar con cuidado: las circunferencias $x^2+y^2=c$ (su ecuación diferencial es $y'=-x/y$) tienen por ortogonales las rectas por el origen $y=kx$ (con $y'=y/x$). Donde la circunferencia tiene tangente horizontal ($m=0$, en $x=0$), la perpendicular es vertical y la fórmula $-1/m$ no se puede usar: por eso la recta $x=0$ no entra en la forma $y=kx$ y hay que añadirla a mano. Las ortogonales aparecen también en el **gradiente**: las curvas de nivel de una función y las que siguen su gradiente son ortogonales, fundamento geométrico del descenso de gradiente (*gradient descent*) con que se entrenan los modelos de aprendizaje automático (*machine learning*).

## Ecuaciones autónomas: equilibrios, la línea de fase y su estabilidad

Casi todos los modelos del capítulo tienen el lado derecho sin $t$: son de la forma $y'=f(y)$.

**Definición 3.14** (ecuación autónoma y equilibrio). Una ecuación **autónoma** (*autonomous*) es $y'=f(y)$, con $f$ de clase $C^1$ en un intervalo $I$. Un **equilibrio** (*equilibrium*, o punto crítico) es un $y^*$ con $f(y^*)=0$: la función constante $y(t)=y^*$ es solución.

Si $y(t)$ es solución, también lo es $y(t-c)$ (se verifica derivando): las soluciones no constantes son **desplazamientos horizontales** de unas pocas curvas, como en el campo de la logística.

La **línea de fase** (*phase line*) es el eje $y$ con los equilibrios marcados y, en cada tramo entre ellos, una flecha hacia donde $f>0$ o hacia el otro lado donde $f<0$. No hace falta resolver nada: el signo de $f$ dice hacia dónde va $y$.

Se clasifica por el signo de $f$ a cada lado. **Estable** (*stable*): de positivo a negativo, las vecinas se acercan; **inestable** (*unstable*): de negativo a positivo, se alejan; **semiestable** (*semi-stable*): mismo signo a los dos lados, se acercan por uno y se alejan por el otro. Se dibujan lleno, hueco y medio lleno. («Estable» aquí quiere decir que atrae; la estabilidad de Lyapunov, más general, está en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html).)

La razón de que la línea de fase funcione la da el siguiente teorema.

**Teorema 3.15** (comportamiento de las soluciones de una autónoma). Sea $f\in C^1$ en un intervalo $I$ y $y(t)$ una solución de $y'=f(y)$ en $I$. Entonces: (a) $y$ es constante o estrictamente monótona; (b) una solución no constante nunca toma el valor de un equilibrio; (c) si una solución está definida y acotada para todo $t\ge0$, tiene un límite cuando $t\to\infty$, y ese límite es un equilibrio.

**Demostración · [Teorema 3.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-monotonia).** *Idea:* un equilibrio es una solución, y dos soluciones distintas no se cortan.

(b) Por el teorema de existencia y unicidad (enunciado en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), demostrado en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)), por cada punto pasa una sola solución. Si $y(t_1)=y^*$ con $f(y^*)=0$, la constante $y^*$ y $y$ coinciden en $t_1$: son la misma.

(a) Si $y$ no es constante, por (b) $f(y(t))\ne0$ para todo $t$. Como $f\circ y$ es continua y no se anula, tiene signo constante, y $y'$ también: $y$ es estrictamente monótona.

(c) Por (a), $y$ es monótona y acotada, así que tiene límite $L$. Si $f(L)\neq0$, digamos $f(L)>0$, por continuidad $f>\varepsilon>0$ en un entorno de $L$, y como $y(t)\to L$ hay $T$ tal que $y'(t)>\varepsilon$ para $t>T$: entonces $y(t)\ge y(T)+\varepsilon(t-T)\to\infty$, contra que $y$ es acotada. Igual si $f(L)<0$. Luego $f(L)=0$. $\blacksquare$

∎

Así, una solución que arranca entre dos equilibrios consecutivos se queda entre ellos, es monótona y converge al que marca el signo de $f$. Eso es toda la línea de fase.

*Diagrama: **Cómo analizar una ecuación autónoma $y'=f(y)$.** Cinco pasos: resolver $f(y)=0$, marcar los ceros y el signo de $f$ en cada tramo, clasificar cada equilibrio por el cambio de signo, dibujar las soluciones (monótonas, sin cruzar equilibrios) y responder a dónde va la solución que sale de $y(0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-8))

*Diagrama: **Un ejemplo con los tres tipos.** Para $y'=(y+1)(y-1)^2(2-y)/10$, arriba la gráfica de $f$ y la línea de fase: $y=-1$ es inestable (hueco), $y=1$ semiestable (medio lleno, $f>0$ a los dos lados) y $y=2$ estable (lleno). Abajo, las soluciones: las que salen entre $-1$ y $1$ suben y se acercan a $1$ sin pasarlo; las que salen entre $1$ y $2$ o por encima de $2$ van a $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-9))

> **Laboratorio interactivo: Línea de fase: dibuja f(y) y la página pone las flechas y clasifica cada equilibrio**
>
> Elige una ecuación del menú y mueve su parámetro $a$, o elige «Dibujada» y arrastra los siete cuadrados sobre la gráfica para inventar tu propia $f$. La página marca los equilibrios con la convención del curso, pone las flechas del eje, calcula $f'$ en cada uno y dibuja las soluciones. Arranca en «Tres tipos», el ejemplo de arriba. Prueba la cúbica con $a$ positivo y negativo, el seno con empuje cuando $a$ pasa de $1$ y la parábola $y^2+a$ cuando $a$ cruza $0$.
>
> Cambia la ecuación y su parámetro, o elige «Dibujada» y arrastra los cuadrados en vertical sobre la gráfica. Las flechas del eje apuntan hacia donde va y.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-4

El criterio de la derivada para $f$ regular completa la imagen.

**Teorema 3.16** (estabilidad por el signo de f′). Sea $f\in C^1$ y $f(y^*)=0$. Si $f'(y^*)<0$, $y^*$ es estable: hay $\delta>0$ tal que toda solución con $|y(0)-y^*|<\delta$ tiende a $y^*$. Si $f'(y^*)>0$, es inestable: toda solución que arranca en $0<|y(0)-y^*|<\delta$ sale de $(y^*-\delta,y^*+\delta)$. Si $f'(y^*)=0$, la derivada no decide.

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-estabilidad-f).** Sea $f'(y^*)<0$. Por continuidad de $f'$ hay $\delta>0$ con $f'<0$ en $[y^*-\delta,y^*+\delta]$, así que $f$ es estrictamente decreciente ahí y, como $f(y^*)=0$, $f>0$ a la izquierda de $y^*$ y $f<0$ a la derecha. Una solución con $y(0)\in(y^*,y^*+\delta)$ tiene $y'<0$ mientras esté en ese tramo: decrece, no puede cruzar $y^*$ (teorema anterior, (b)) y no puede salir por arriba. Queda acotada, y una solución acotada se prolonga a todo $t\ge0$ ([cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)), así que por (c) tiene límite, que es un equilibrio en $[y^*,y(0)]$; el único es $y^*$. El lado izquierdo es simétrico. Si $f'(y^*)>0$, el argumento invertido da $f<0$ a la izquierda y $f>0$ a la derecha en $[y^*-\delta,y^*+\delta]$. Una solución que arranca a la derecha crece mientras esté en el tramo; si no saliera de él quedaría acotada y su límite sería un equilibrio en $(y^*,y^*+\delta]$, donde no hay ninguno ($f>0$). Luego sale. Si $f'(y^*)=0$ hay tres comportamientos posibles: $y'=-y^3$ es estable (la solución es $y_0/\sqrt{1+2y_0^2t}\to0$), $y'=y^3$ es inestable ($y_0/\sqrt{1-2y_0^2t}$ explota) e $y'=y^2$ es semiestable. $\blacksquare$

∎

Un dato más, gratis: por la regla de la cadena, $y''=f'(y)\,y'=f'(y)f(y)$. La concavidad se lee sin resolver, y las inflexiones están donde $f'(y)=0$ entre equilibrios, como en $P=K/2$ en la logística.

## La cosecha y la bifurcación: cuándo una población deja de tener equilibrio

Una flota pesquera saca cada año una cantidad fija $h$ de un caladero cuya población crece como en la logística. Con $r=K=1$ (la población medida en fracciones de la capacidad):

$$
P'=P(1-P)-h.\tag{3.11}
$$

¿Cuánto se puede sacar sin acabar con la población? Antes de leer la respuesta, búscala.

> **Laboratorio interactivo: La logística con cosecha: mueve la tasa de cosecha y mira cómo los dos equilibrios se acercan, se juntan y desaparecen**
>
> Apuesta primero: ¿cuál es la mayor cuota $h$ para la que todavía hay un equilibrio? Después sube la cuota de a poco desde $h=0{,}2$ y mira la gráfica de $f(P)$, sus ceros y las soluciones. Fíjate también en qué le pasa a una población que parte por debajo del equilibrio inferior, aun con una cuota «moderada». Cuando creas tener el límite, comprueba tu apuesta: aparece entonces el diagrama de bifurcación.
>
> Sube la cuota de a poco, mira cuándo se acercan los dos equilibrios y qué pasa con una población que está por debajo del inferior. Cuando creas haber hallado el límite, comprueba tu apuesta: entonces aparece el diagrama de bifurcación.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-5

**Observación 3.17** (La galería). **La logística con cosecha** $P'=P(1-P)-h$ entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí. Es la misma «pesca con cuota» de [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), con cuota crítica $h_c=\tfrac14$. Con $h=0{,}2$ los equilibrios son $0{,}276393$ y $0{,}723607$.

**Proposición 3.18** (la cuota crítica). Para $0<h<\tfrac14$, [(3.11)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-cosecha) tiene dos equilibrios, $P_\pm=\tfrac12\pm\tfrac12\sqrt{1-4h}$, con $P_-$ inestable y $P_+$ estable. Para $h=\tfrac14$ tiene uno solo, $P^*=\tfrac12$, semiestable. Para $h>\tfrac14$ no tiene ninguno y toda población se extingue en tiempo finito.

**Demostración · [Proposición 3.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-cuota-critica).** Los equilibrios son las raíces de $P^2-P+h=0$ (cambiando el signo de $f$): $P=\tfrac12\pm\tfrac12\sqrt{1-4h}$, dos reales distintas si $h<\tfrac14$, una doble si $h=\tfrac14$ y ninguna real si $h>\tfrac14$. Como $f'(P)=1-2P$, $f'(P_\pm)=\mp\sqrt{1-4h}$: $P_+$ es estable y $P_-$ inestable por el [Teorema 3.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-estabilidad-f). Con $h=\tfrac14$, $f(P)=-(P-\tfrac12)^2\le0$ tiene el mismo signo a los dos lados, y el equilibrio es semiestable. Si $h>\tfrac14$, $P(1-P)\le\tfrac14$ para todo $P$ (máximo de la parábola), luego $P'\le-(h-\tfrac14)<0$: $P(t)\le P_0-(h-\tfrac14)t$, que llega a $0$ en a lo más $P_0/(h-\tfrac14)$. $\blacksquare$

∎

La respuesta, $h_c=\tfrac14$, es el máximo de $P(1-P)$: lo más que la población puede reponer, con la mitad de la capacidad. Tres lecciones. **Primera:** con $h=h_c$ el equilibrio es semiestable y cualquier caída por debajo de $\tfrac12$ lleva a la extinción. **Segunda:** antes del límite también hay riesgo: una población menor que $P_-$ colapsa aunque la cuota sea «sostenible». Con $h=0{,}2$, una inicial de $0{,}25$ desaparece en $t=4{,}3041$ y una de $0{,}3$ se recupera hacia $0{,}723607$. **Tercera:** el cambio es brusco: los equilibrios se acercan ($P_+-P_-=\sqrt{1-4h}\to0$), chocan en $h_c$ y desaparecen.

*Diagrama: **El diagrama de bifurcación de la cosecha.** Los equilibrios contra la cuota $h$: la rama estable (verde, continua) y la inestable (roja, a guiones) se acercan, se juntan en $h=\tfrac14$ en un punto semiestable y desaparecen. A la derecha no hay equilibrio y todas las flechas van hacia abajo. La vertical en $h=0{,}2$ marca los equilibrios del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-10))

Ese cambio en el número de equilibrios al mover un parámetro es una **bifurcación** (*bifurcation*), y esta es la **bifurcación silla-nodo** (*saddle-node bifurcation*): su teoría general, con las otras bifurcaciones de la recta, está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html). Cerca del límite, además, el sistema se vuelve lento: el tiempo que tarda en recuperarse de un empujón es $1/|f'(P_+)|=1/\sqrt{1-4h}$, que vale $1{,}2910$ con $h=0{,}1$, $2{,}2361$ con $h=0{,}2$ y $5{,}0000$ con $h=0{,}24$. Si $h$ supera $h_c$, la extinción llega en un tiempo finito: con $a=\sqrt{h-1/4}$, separando variables sale

$$
T=\frac1a\Big[\arctan\frac{P_0-\tfrac12}{a}+\arctan\frac1{2a}\Big],\tag{3.12}
$$

que, desde $P_0=1$, vale $27{,}4680$ con $h=0{,}26$, $10{,}2883$ con $h=0{,}3$ y $3{,}1416$ con $h=0{,}5$, y crece como $\pi/a$ al acercarse a $h_c$. (El modelo no es realista en los detalles: cuando $P=0$ la ecuación seguiría restando; una captura real se detiene.)

> **En la práctica.** Esta ecuación es el núcleo de los **modelos de producción excedente** (*surplus production models*) de la ciencia pesquera, que se ajustan a datos de capturas y esfuerzo. Las ecuaciones del capítulo se integran en el computador con `scipy.integrate.solve_ivp` (por omisión, **RK45**, el método de Runge-Kutta de órdenes 4 y 5) y se resuelven de forma simbólica con `sympy.dsolve`; el análisis cualitativo no necesita ninguno de los dos.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Un fósil conserva el $30\,\%$ de su carbono 14 original. Con la vida media de $5730$ años, ¿qué edad tiene?

**Pista.** Usa $N(t)=N_0e^{-kt}$ con $k=\ln2/5730$ y despeja $t$ de $N/N_0=0{,}3$.

**Solución.** $t=\ln(1/0{,}3)/k=1{,}203973/(1{,}209681\cdot10^{-4})=9\,952{,}8$ años, es decir unos $9\,950$ años.

**Ejercicio 3.2** ★☆☆. El condensador de la galería ($E=12$ V, $RC=1$ s) está cargado a $12$ V y se desconecta la fuente ($E=0$). ¿En cuánto tiempo baja a $1$ V?

**Pista.** Ahora $V_C'=-V_C$, la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=0$ y $b=1$.

**Solución.** $V_C=12e^{-t}$; $12e^{-t}=1$ da $t=\ln12=2{,}4849$ s. Después de $1$ s queda $12e^{-1}=4{,}4146$ V.

**Ejercicio 3.3** ★★☆. En el tanque de la galería, salen $3$ L/min en lugar de $5$ (entran $5$ L/min con $2$ g/L). Plantea y resuelve la ecuación y calcula la sal y la concentración a los $50$ min.

**Pista.** El volumen es $V(t)=100+2t$ y la sal que sale es $3\,x/V$. Multiplica por $V^{3/2}$ y reconoce una derivada exacta.

**Solución.** $x'=10-\dfrac{3x}{100+2t}$. Con $\mu=(100+2t)^{3/2}$, $(\mu x)'=10(100+2t)^{3/2}$, así que $\mu x=2(100+2t)^{5/2}+C$, y $x(0)=0$ da $C=-2\cdot100^{5/2}$. Entonces $x=2(100+2t)-2\cdot100^{5/2}(100+2t)^{-3/2}$. En $t=50$ el volumen es $200$ L: $x=400-200\,000/200^{3/2}=329{,}2893$ g, con concentración $1{,}6464$ g/L (todavía por debajo de los $2$ g/L de la entrada).

**Ejercicio 3.4** ★★☆. Halla las trayectorias ortogonales de la familia $y=c\,e^{-x^2}$ y comprueba el ángulo en el punto $(1,e^{-1})$.

**Pista.** Elimina $c$: $y'=-2xy$. La perpendicular es $y'=1/(2xy)$, que se separa.

**Solución.** La ortogonal cumple $2y\,dy=dx/x$, de donde $y^2=\ln|x|+k$. Por $(1,e^{-1})$ pasa la curva con $c=1$, de pendiente $-2e^{-1}$, y la ortogonal con $k=e^{-2}$, de pendiente $1/(2\cdot1\cdot e^{-1})=e/2$. El producto es $-2e^{-1}\cdot e/2=-1$.

**Ejercicio 3.5** ★★☆. Resuelve $y'=-y^3$ y $y'=y^3$ con $y(0)=y_0>0$ y compara con la clasificación del equilibrio $y^*=0$ (donde $f'(0)=0$).

**Pista.** Separa: $dy/y^3=\mp dt$, así que $-1/(2y^2)=\mp t+C$.

**Solución.** Para $y'=-y^3$: $y=y_0/\sqrt{1+2y_0^2t}$, que tiende a $0$ para todo $y_0$ (estable). Para $y'=y^3$: $y=y_0/\sqrt{1-2y_0^2t}$, que explota en $t=1/(2y_0^2)$ (inestable). Con $f'(0)=0$ en los dos, la derivada no decide; sí lo hace el signo de $f$.

**Ejercicio 3.6** ★★☆. Con resistencia cuadrática y la galería, demuestra que la distancia recorrida es $s(t)=\dfrac{v_t^2}{g}\ln\cosh\dfrac{gt}{v_t}$ y calcula $s(10)$.

**Pista.** $s'=v=v_t\tanh(gt/v_t)$ y $\int\tanh u\,du=\ln\cosh u$.

**Solución.** $s=\int_0^tv_t\tanh(g\tau/v_t)\,d\tau=\dfrac{v_t^2}{g}\ln\cosh\dfrac{gt}{v_t}$ (porque $s(0)=0$). Con $v_t=56{,}028564$: $s(10)=347{,}9819$ m, contra $490{,}5$ m sin aire. Con el modelo lineal de la galería la caída en $10$ s es $286{,}9522$ m.

**Ejercicio 3.7** ★★★. Se cosecha una fracción fija en lugar de una cantidad fija: $P'=P(1-P)-EP$. (a) Halla los equilibrios y su estabilidad según $E$. (b) Compara con la cosecha $h$ de la galería: ¿hay un colapso como el de $h>\tfrac14$?

**Pista.** Saca $P$ de factor: $P'=P(1-E-P)$. La captura en equilibrio es $E\,P^*$.

**Solución.** (a) Equilibrios $0$ y $1-E$. $f'(P)=1-E-2P$: $f'(0)=1-E$, $f'(1-E)=-(1-E)$. Si $E<1$, $0$ es inestable y $P^*=1-E$ estable; si $E>1$, $0$ es el único equilibrio no negativo y es estable. (b) No hay colapso: $P^*=1-E$ baja de forma continua hasta $0$ al subir $E$ hasta $1$, y no hay un umbral inferior. La captura $E(1-E)$ es máxima en $E=\tfrac12$ con valor $\tfrac14$, el mismo rendimiento máximo. Con la misma captura de $0{,}16$ (por ejemplo $E=0{,}2$ contra $h=0{,}16$) la población estable es $0{,}8$ en ambos casos, pero con cuota fija una población bajo $0{,}2$ colapsa y con fracción fija no.

**Ejercicio 3.8** ★★★. Demuestra que en la logística, si $P_0>K$, la solución es decreciente, convexa y tiende a $K$ por arriba. ¿En qué se diferencia el caso $0<P_0<K/2$ del caso $K/2<P_0<K$?

**Pista.** Usa $P''=r(1-2P/K)P'$ y el [Teorema 3.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-monotonia).

**Solución.** Si $P_0>K$, $P'=rP(1-P/K)<0$ mientras $P>K$, y $P$ no puede cruzar $K$ (equilibrio), así que $P$ decrece y es acotada por $K$ por abajo: converge a $K$. En ese rango, $1-2P/K<0$ y $P'<0$, luego $P''>0$: convexa. Si $0<P_0<K/2$ hay una inflexión (la curva pasa por $K/2$, es una S completa); si $K/2<P_0<K$ la solución ya está en el tramo cóncavo y no tiene inflexión: solo crece frenando.

## Con la IA

### Prompt para la IA: Ponme a prueba: línea de fase

```
Dame diez ecuaciones autónomas $y'=f(y)$ de dificultad creciente (con equilibrios simples, dobles y sin equilibrios). Para cada una yo diré dónde están los equilibrios, cuáles son estables y a dónde va una condición inicial dada. Corrige mi respuesta y dime si miré el signo de $f$ o solo la derivada.
```

### Prompt para la IA: Revisa mi modelo

```
Te describo un fenómeno (un depósito de agua, una batería, una población de usuarios) y mi ecuación $y'=f(y)$. Señala si las unidades cuadran y qué supuesto es el más dudoso, sin resolverla tú.
```

## La idea clave

Los modelos de este capítulo (la logística, el contagio SI, el tanque, el circuito y la caída) tienen una sola variable y no dependen del tiempo; sus fórmulas existen, pero no hacen falta para saber su destino. Los equilibrios son los ceros de $f$, y el signo de $f$ en cada tramo dice hacia dónde va la solución: las soluciones son monótonas y no cruzan los equilibrios, y el signo de $f'$ decide la estabilidad cuando no es cero. **Sin resolver la ecuación, el signo de $f$ entre los equilibrios dice hacia dónde va cada solución.**

## Pruébate

### Pruébate

- **¿Qué distingue la logística de la exponencial?**
  Respuesta: El ritmo por individuo baja hasta cero en $K$, así que la población se estabiliza.
- **¿Por qué el modelo SI es una logística?**
  Respuesta: Los contagios nuevos son $\beta IS/N$ con $S=N-I$: $K=N$ y $r=\beta$.
- **¿Qué tienen en común el tanque, el circuito RC y el café?**
  Respuesta: Todos son $y'=a-by$ y tienden a $a/b$ con constante de tiempo $1/b$.
- **¿Cómo se halla la velocidad terminal sin resolver?**
  Respuesta: Es el equilibrio: $R(v)=mg$.
- **¿Cómo se hallan trayectorias ortogonales?**
  Respuesta: Se elimina $c$ para tener $y'=m(x,y)$, se cambia por $-1/m$ y se resuelve.
- **Si $f'(y^*)=0$, ¿es estable $y^*$?**
  Respuesta: No se sabe: hay que mirar el signo de $f$ (como en $-y^3$, $y^3$ y $y^2$).
- **¿Qué pasa con $P'=P(1-P)-h$ al pasar $h$ de $0{,}24$ a $0{,}26$?**
  Respuesta: Los equilibrios se juntan en $\tfrac14$ y desaparecen: hay extinción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ecuación de Gompertz y por qué se usa en lugar de la logística para modelar el crecimiento de tumores?
   Pista: busca «Gompertz growth model tumor».
2. ¿Qué es el efecto Allee y cómo cambia la línea de fase de una población pequeña?
   Pista: busca «Allee effect strong weak».
3. ¿Cómo se modela la concentración de un medicamento en la sangre con un solo compartimento?
   Pista: busca «one-compartment pharmacokinetic model».
4. ¿Qué ecuación de primer orden describe el vaciado de un tanque por un orificio (ley de Torricelli) y cuánto tarda en vaciarse?
   Pista: busca «Torricelli's law tank draining».
5. ¿Cómo se estima la incertidumbre de los parámetros que devuelve `curve_fit`?
   Pista: busca «scipy curve_fit covariance pcov standard error».

## Para saber más

### Para saber más

- [Logistic function](https://en.wikipedia.org/wiki/Logistic_function) · la curva logística, su historia desde Verhulst y sus usos, en inglés
- [Terminal velocity](https://en.wikipedia.org/wiki/Terminal_velocity) · la velocidad terminal y las dos leyes de resistencia, en inglés
- [Orthogonal trajectory](https://en.wikipedia.org/wiki/Orthogonal_trajectory) · familias ortogonales y su cálculo, en inglés
- [Phase line](https://en.wikipedia.org/wiki/Phase_line_%28mathematics%29) · la línea de fase de una ecuación autónoma, en inglés
- [RC circuit](https://en.wikipedia.org/wiki/RC_circuit) · el circuito RC, la constante de tiempo y el filtro pasa-bajas, en inglés
- [Radiocarbon dating](https://en.wikipedia.org/wiki/Radiocarbon_dating) · cómo se fecha con carbono 14, en inglés
- [Gillespie algorithm](https://en.wikipedia.org/wiki/Gillespie_algorithm) · la simulación exacta por eventos aleatorios del laboratorio SI, en inglés
- [API de indicadores del Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) · cómo consultar la serie de población de la práctica, en inglés
- [scipy.optimize.curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html) · el ajuste por mínimos cuadrados (least squares) de la práctica, en inglés

---

# La teoría de las ecuaciones lineales de orden n

*Un resorte que oscila tiene dos soluciones básicas, y cualquier mezcla de ellas sigue siendo solución. Este capítulo explica por qué: la linealidad convierte el conjunto de soluciones en un espacio vectorial cuya dimensión es exactamente el orden de la ecuación. El wronskiano decide cuándo n soluciones forman una base, la fórmula de Abel lo calcula sin resolver nada y, si se conoce una solución, la segunda sale de una integral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un resorte horizontal sujeta una masa de $m=1$ kg. Sea $y(t)$ el desplazamiento de la masa, en metros, medido desde su posición de reposo (positivo hacia la derecha). Si el resorte se estira o se comprime, tira de la masa de vuelta con una fuerza proporcional al desplazamiento, $-ky$: es la **ley de Hooke** (*Hooke's law*), con la fuerza en newtons (N) y la constante $k$ del resorte en N/m. La segunda ley de Newton dice que masa por aceleración es igual a la fuerza, $m\,y''=-ky$, con la aceleración $y''$ en m/s². Con $k=4$ N/m queda

$$
y''+4y=0.\tag{4.1}
$$

**Observación 4.1** (La galería). **El resorte** $y''+cy'+4y=F_0\cos\omega t$ ($m=1$ kg, $k=4$ N/m) entra por completo en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), con rozamiento y fuerza externa. Aquí se usa por adelantado sin ninguno de los dos: $y''+4y=0$.

Se comprueba derivando que $y=\cos 2t$ y $y=\operatorname{sen}2t$ son soluciones: $(\cos2t)''=-4\cos2t$ y $(\operatorname{sen}2t)''=-4\operatorname{sen}2t$. Pero también lo es su suma, $\cos 2t+\operatorname{sen}2t$, y cualquier múltiplo de ella. Y basta decir dónde está la masa y con qué velocidad se la suelta, $y(0)=1$ y $y'(0)=2$, para que quede fijada una sola solución, $y=\cos2t+\operatorname{sen}2t$.

*Diagrama: **El resorte y sus soluciones.** A la izquierda, la masa unida a la pared, el desplazamiento $y$ y la ecuación que resulta. A la derecha, $\cos 2t$ (fina), $\operatorname{sen}2t$ (fina, a guiones) y su suma (gruesa): las tres son soluciones. La leyenda de dibujo del curso está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): la solución principal va gruesa y las otras de la familia, finas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-1))

Nada de esto es una casualidad del resorte. Pasa con **toda** ecuación lineal. El capítulo responde tres preguntas: ¿cuántas soluciones independientes hacen falta para tenerlas todas?, ¿cómo se reconoce una lista completa sin comparar con todas las demás? y, si ya se conoce una, ¿cómo se halla la que falta? Se supone la independencia lineal y las bases de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html) y su [dimensión](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html). Desde aquí la variable independiente se escribe $x$: la teoría vale igual con cualquier letra.

## Ecuaciones lineales homogéneas y no homogéneas

> **Imagínalo así.** Una mesa de mezclas de un estudio de sonido. Si subes un canal al doble, su sonido sale al doble; si abres dos canales, lo que sale es la suma de lo que daría cada uno por separado. Una máquina así es **lineal**: la salida de una suma es la suma de las salidas, y la de un múltiplo es el múltiplo. Derivar se comporta igual, y por eso una ecuación hecha solo de derivadas sumadas y multiplicadas por funciones de $x$ hereda esa propiedad.

**Definición 4.2** (ecuación lineal de orden n). Sea $I$ un intervalo. Una **ecuación diferencial lineal de orden n** (*linear differential equation of order n*) en **forma normal** (*normal form*) es

$$
L[y]=y^{(n)}+p_1(x)\,y^{(n-1)}+\dots+p_{n-1}(x)\,y'+p_n(x)\,y=g(x),\tag{4.2}
$$

con $p_1,\dots,p_n$ y $g$ continuas en $I$. $L$ es el **operador** (*operator*, la regla que lleva una función $y$ a $L[y]$). La ecuación es **homogénea** (*homogeneous*) si $g\equiv0$ y **no homogénea** (*nonhomogeneous*) si no; $g$ es el **término independiente** (*forcing term*).

Si la ecuación viene con un coeficiente $a_0(x)$ delante de $y^{(n)}$, se divide entre $a_0$ en cada intervalo donde no se anula: eso es pasar a la forma normal. «Lineal» se dice de $y$ y sus derivadas, no de $x$: los coeficientes pueden ser tan complicados como se quiera.

**Ejemplo 4.3** (cuáles son lineales). $y''+x^2y=\operatorname{sen}x$ es lineal, de orden 2 y no homogénea ($p_1=0$, $p_2=x^2$, $g=\operatorname{sen}x$): que aparezca $x^2$ no importa, importa cómo entra $y$. $y'''-y=0$ es lineal y homogénea de orden 3. En $x^2y''-3xy'+4y=0$ la forma normal es $y''-\tfrac3xy'+\tfrac4{x^2}y=0$, con coeficientes continuos en $(0,\infty)$ y en $(-\infty,0)$, pero no en un intervalo que contenga al $0$. En cambio $yy'=1$, $y'=y^2$ y el péndulo $y''+\operatorname{sen}y=0$ **no** son lineales: $y$ aparece multiplicada por $y'$, elevada al cuadrado o dentro de un seno.

**Proposición 4.4** (el operador L es lineal). Si $y$ y $z$ tienen $n$ derivadas en $I$ y $\alpha,\beta$ son constantes, entonces $L[\alpha y+\beta z]=\alpha L[y]+\beta L[z]$.

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-operador).** La derivada de orden $k$ es lineal: $(\alpha y+\beta z)^{(k)}=\alpha y^{(k)}+\beta z^{(k)}$. Multiplicar por $p_k(x)$ también respeta sumas y múltiplos. Sumando los $n+1$ términos de $L$ (con $p_0=1$) queda $\alpha L[y]+\beta L[z]$. $\blacksquare$

∎

La función $y\equiv0$ siempre resuelve la homogénea, así que el conjunto de sus soluciones nunca está vacío. Lo que hace de él algo más que un conjunto es la siguiente sección.

## El principio de superposición

**Teorema 4.5** (principio de superposición). El **principio de superposición** (*superposition principle*) dice: (a) Si $y_1,\dots,y_m$ resuelven la homogénea $L[y]=0$ en $I$ y $c_1,\dots,c_m$ son constantes, la combinación $c_1y_1+\dots+c_my_m$ también la resuelve. (b) Si $L[u]=g_1$ y $L[v]=g_2$, entonces $L[\alpha u+\beta v]=\alpha g_1+\beta g_2$. (c) En particular, la diferencia de dos soluciones de $L[y]=g$ resuelve la homogénea $L[y]=0$.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-superposicion).** (b) es la [Proposición 4.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-operador) con $L[u]=g_1$ y $L[v]=g_2$. (a) es (b) con $g_1=\dots=0$, aplicada de a dos funciones y repetida. (c) es (b) con $g_1=g_2=g$, $\alpha=1$, $\beta=-1$: $L[u-v]=g-g=0$. $\blacksquare$

∎

Dicho en lenguaje de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html): las soluciones de una homogénea forman un **subespacio vectorial** (*vector subspace*) del espacio de las funciones con $n$ derivadas. Contiene a la función cero y es cerrado bajo sumas y múltiplos. Esa frase organiza todo el capítulo.

La propiedad es exclusiva de las lineales. Para $y'=y$, tanto $e^x$ como $2e^x$ son soluciones. Para $y'=y^2$, la función $y_1=1/(1-x)$ es solución, pero su doble $2y_1$ no: en el punto $(0,2)$ la curva sube con pendiente $2$ y la ecuación pide $y^2=4$. Y en una **no homogénea** la suma de soluciones tampoco lo es: $y_1=2$ y $y_2=2-2\cos2x$ resuelven $y''+4y=8$, pero $y_1+y_2$ da $y''+4y=16$.

*Diagrama: **Superposición: sí y no.** Izquierda, $y'=y$ (lineal): $e^x$ y su doble siguen el campo de direcciones. Derecha, $y'=y^2$ (no lineal): $1/(1-x)$ lo sigue, pero $2/(1-x)$ (a guiones) no; el trazo negro es la dirección de esa curva en $(0,2)$ y el campo pide otra, más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-2))

> **Laboratorio interactivo: Superposición: combina dos soluciones con coeficientes que arrastras y mira que siguen siendo solución**
>
> Elige una ecuación y mueve $c_1$ y $c_2$. La página resuelve la ecuación dos veces, con datos $(1,0)$ y $(0,1)$ en un punto $x_0$, dibuja $c_1y_1+c_2y_2$ y la sustituye en la ecuación: el residuo es lo que sobra al calcular $y''+py'+qy-g$. Arranca con el resorte de la galería y $c_1=1$, $c_2=2$ (la solución $\cos2x+\operatorname{sen}2x$ de arriba). Después elige $g=8$: ya no basta cualquier pareja de coeficientes. Busca cuáles sí sirven.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-1

Con $g=0$, todas las parejas $(c_1,c_2)$ dan solución, en las siete ecuaciones. Con $g\ne0$, el residuo crece con $\lvert c_1+c_2-1\rvert$: cada $y_i$ cumple $L[y_i]=g$, así que $L[c_1y_1+c_2y_2]=(c_1+c_2)g$, que es $g$ solo si $c_1+c_2=1$. Es el inciso (b) del teorema, visto en pantalla.

## Independencia lineal de funciones en un intervalo y el wronskiano

La superposición fabrica muchas soluciones a partir de pocas. Falta saber cuántas pocas bastan, y para eso hay que dar sentido a «ninguna sobra».

**Definición 4.6** (independencia lineal de funciones). Las funciones $f_1,\dots,f_n$ definidas en $I$ son **linealmente independientes** (*linearly independent*) en $I$ si la única combinación $c_1f_1+\dots+c_nf_n$ que vale cero **en todos los puntos** de $I$ es la que tiene $c_1=\dots=c_n=0$. Si alguna combinación con algún $c_j\neq0$ es la función cero en todo $I$, son **linealmente dependientes** (*linearly dependent*).

Dos funciones son dependientes exactamente cuando una es múltiplo de la otra, o una de ellas es la función cero. El intervalo importa: la misma lista puede ser dependiente en un intervalo e independiente en otro. Ejemplos: $\operatorname{sen}^2x$, $\cos^2x$ y $1$ son dependientes en cualquier intervalo, porque $\operatorname{sen}^2x+\cos^2x-1\equiv0$. En cambio $1,x,x^2$ son independientes: un polinomio $c_0+c_1x+c_2x^2$ de grado a lo sumo 2 con infinitos ceros, uno por cada punto de $I$, tiene que ser el polinomio cero.

Comprobar una definición con «para todo $x$» es incómodo. El wronskiano da una prueba con un solo punto.

**Definición 4.7** (wronskiano). Si $f_1,\dots,f_n$ tienen $n-1$ derivadas en $I$, su **wronskiano** (*Wronskian*) es el determinante

$$
W(f_1,\dots,f_n)(x)=\begin{vmatrix} f_1 & f_2 & \cdots & f_n\\ f_1' & f_2' & \cdots & f_n'\\ \vdots & \vdots & & \vdots\\ f_1^{(n-1)} & f_2^{(n-1)} & \cdots & f_n^{(n-1)}\end{vmatrix}.\tag{4.3}
$$

Para $n=2$, $W(f,g)=fg'-f'g$. Lleva el nombre de Józef Hoene-Wroński, que estudió estos determinantes hacia 1812.

Antes de ver qué dice el wronskiano de unos pares concretos, conviene apostar con lo que ya se sabe. Este laboratorio no revela nada hasta que respondes.

> **Laboratorio interactivo: ¿Independientes? Elige un par de funciones, apuesta dos cosas y compara con el wronskiano**
>
> Elige un par y un intervalo $I$. Primero responde: (1) ¿son linealmente independientes en $I$? (2) ¿podrían ser dos soluciones independientes de una misma ecuación $y''+p(x)y'+q(x)y=0$ con $p$ y $q$ continuas en $I$? Después pulsa «Comprobar»: la página dibuja $W$, busca sus ceros y corrige. La segunda pregunta no se responde con lo visto hasta aquí; las dos secciones que siguen explican por qué. Prueba el mismo par con los dos intervalos: a veces la respuesta cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-2

La prueba de independencia con un punto es el siguiente teorema.

**Teorema 4.8** (wronskiano distinto de cero implica independencia). Si $f_1,\dots,f_n$ tienen $n-1$ derivadas en $I$ y $W(f_1,\dots,f_n)(x_0)\neq0$ para algún $x_0\in I$, entonces son linealmente independientes en $I$.

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-indep).** *Idea:* una combinación que vale cero en todo $I$ también la tienen sus derivadas, y en $x_0$ eso es un sistema lineal cuya matriz es la del wronskiano.

Supón $c_1f_1+\dots+c_nf_n\equiv0$ en $I$. Derivando $k$ veces, $c_1f_1^{(k)}+\dots+c_nf_n^{(k)}\equiv0$ para $k=0,\dots,n-1$. Evaluadas en $x_0$, esas $n$ igualdades son $M\,\mathbf c=\mathbf 0$, donde $M$ es la matriz del [Definición 4.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-wronskiano) en $x_0$ y $\mathbf c=(c_1,\dots,c_n)$. Como $\det M=W(x_0)\neq0$, $M$ es invertible y $\mathbf c=\mathbf0$. $\blacksquare$

∎

El recíproco es falso para funciones cualesquiera, y es una de las trampas más comunes del tema. Con $f=x$ y $g=x^2$, $W=x\cdot2x-1\cdot x^2=x^2$ se anula en $x=0$, y sin embargo son independientes (basta el wronskiano en $x=1$, que vale $1$). Peor aún: $x^2$ y $x\lvert x\rvert$ tienen $W\equiv0$ en todo $\mathbb R$ y son independientes. En efecto, $x\lvert x\rvert$ tiene derivada $2\lvert x\rvert$, así que $W=x^2\cdot2\lvert x\rvert-2x\cdot x\lvert x\rvert=0$ para todo $x$. Pero si $c_1x^2+c_2x\lvert x\rvert\equiv0$, en $x=1$ se obtiene $c_1+c_2=0$ y en $x=-1$, $c_1-c_2=0$, luego $c_1=c_2=0$. En $[0,5;\,3]$, en cambio, $x\lvert x\rvert=x^2$ y son dependientes.

*Diagrama: **Un wronskiano nulo no prueba dependencia.** Izquierda, $x$ y $x^2$ en $[-1,1]$: $W=x^2$ se anula solo en $0$. Derecha, $x^2$ y $x\lvert x\rvert$: $W\equiv0$. En los dos casos las funciones son linealmente independientes. Un círculo hueco marca el punto donde $W$ se anula.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-3))

> **Laboratorio interactivo: Wronskiano en vivo: elige dos o tres funciones y mira su wronskiano en [−2, 2] y cuándo se anula**
>
> Elige las funciones o pulsa un ejemplo. La gráfica de abajo es $W(x)$, con un círculo hueco en cada cero y una línea vertical en el punto $x$ de lectura. Arranca con $e^x$, $xe^x$, $x^2e^x$: la lectura da $W(1)=2e^3=40{,}171074$. Prueba después $\operatorname{sen}x,\cos x$ (constante), $x,x^2$ (un cero) y $x^2,x\lvert x\rvert$ (idénticamente cero).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-3

El primer ejemplo se hace a mano. Sacando el factor $e^{x}$ de cada columna, que da $e^{3x}$ en total, queda

$$
W(e^x,xe^x,x^2e^x)=e^{3x}\begin{vmatrix}1&x&x^2\\1&x+1&x^2+2x\\1&x+2&x^2+4x+2\end{vmatrix}=e^{3x}\begin{vmatrix}1&x&x^2\\0&1&2x\\0&0&2\end{vmatrix}=2e^{3x},
$$

restando la primera fila de la segunda, y después la segunda ya restada de la tercera. Nunca se anula: esas tres funciones son independientes en todo $\mathbb R$.

### Práctica (en la terminal): Calcular wronskianos con SymPy y ver el cero de x y x²

Vas a usar la carpeta `edo` que se creó en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html). Activa el entorno:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `wronskiano.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from sympy import symbols, exp, simplify, wronskian, lambdify

x = symbols("x")

# Tres soluciones de y''' - 3y'' + 3y' - y = 0 y un par de funciones sueltas
W3 = simplify(wronskian([exp(x), x * exp(x), x**2 * exp(x)], x))
W2 = simplify(wronskian([x, x**2], x))
print("W(e^x, x e^x, x^2 e^x) =", W3)
print("W(x, x^2) =", W2)
print("W(x, x^2) en x = 0:", W2.subs(x, 0))

# W(x, x^2) se anula en 0 aunque x y x^2 son independientes: las dibujamos
t = np.linspace(-1, 1, 400)
f3 = lambdify(x, W3, "numpy")
f2 = lambdify(x, W2, "numpy")
fig, (a, b) = plt.subplots(1, 2, figsize=(10, 3.6))
a.plot(t, f3(t), label="W(e^x, x e^x, x^2 e^x) = 2 e^(3x)")
a.legend()
a.set_xlabel("x")
b.plot(t, f2(t) * np.ones_like(t), label="W(x, x^2) = x^2")
b.plot(0, 0, "o", color="C3")
b.legend()
b.set_xlabel("x")
fig.tight_layout()
plt.savefig("wronskiano.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python wronskiano.py
```

En esta máquina imprimió lo siguiente y guardó `wronskiano.png`:

```
W(e^x, x e^x, x^2 e^x) = 2*exp(3*x)
W(x, x^2) = x**2
W(x, x^2) en x = 0: 0
```

3. Cambia las listas por `[sin(x), cos(x)]` (importa `sin` y `cos` de `sympy`) y por `[x**2, x*abs(x)]`. Con el segundo par, SymPy puede dar un resultado con `Abs` y `sign`: evalúalo en $x=-1$ y en $x=1$.

**Qué observar:** el wronskiano de las tres exponenciales es $2e^{3x}$, que nunca se anula. El de $x$ y $x^2$ vale cero en $x=0$ aunque las funciones son independientes: no son soluciones de una misma ecuación con coeficientes continuos en un intervalo que contenga al $0$ (la fórmula de Abel de la sección siguiente, [Teorema 4.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-abel), lo prohíbe). El de $\operatorname{sen}x,\cos x$ es la constante $-1$.

## El espacio de soluciones tiene dimensión n

Hasta aquí todo es verdad para funciones cualesquiera. Ahora entra la ecuación. El ingrediente es un teorema que la teoría de ecuaciones lineales usa en todo momento.

**Teorema 4.9** (existencia y unicidad para ecuaciones lineales). Es el teorema de **existencia y unicidad** (*existence and uniqueness*). Sean $p_1,\dots,p_n$ y $g$ continuas en un intervalo $I$, $x_0\in I$ y $b_0,\dots,b_{n-1}$ números cualesquiera. El problema de valor inicial $L[y]=g$, $y(x_0)=b_0$, $y'(x_0)=b_1,\dots,y^{(n-1)}(x_0)=b_{n-1}$ tiene una **única** solución, y está definida en **todo** $I$.

La demostración está en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html), con el método de Picard; aquí se usa. Fíjate en la última frase: para ecuaciones lineales la solución nunca «explota» a mitad del intervalo, a diferencia de $y'=y^2$, cuya solución $1/(1-x)$ muere en $x=1$. Con coeficientes constantes, el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) construye la solución a mano.

**Teorema 4.10** (el espacio de soluciones tiene dimensión n). El conjunto $S$ de las soluciones de $L[y]=0$ en $I$ es un espacio vectorial real de dimensión exactamente $n$.

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-dimension).** *Idea:* a cada solución se le asocia su «dato inicial», un vector de $\mathbb R^n$, y se prueba que esa correspondencia no pierde ni inventa nada.

Fija $x_0\in I$ y define $T:S\to\mathbb R^n$ por $T(y)=\big(y(x_0),y'(x_0),\dots,y^{(n-1)}(x_0)\big)$. Es lineal, porque derivar y evaluar respetan sumas y múltiplos. Es **inyectiva** (*injective*, no manda dos soluciones distintas al mismo dato): si $T(y)=\mathbf 0$, tanto $y$ como la función cero resuelven el problema de valor inicial con datos todos nulos, y por la unicidad del [Teorema 4.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-eyu), $y\equiv0$. Es **sobreyectiva** (*surjective*, todo dato es alcanzado): dado $(b_0,\dots,b_{n-1})$, la existencia del [Teorema 4.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-eyu) da una solución $y$ con $T(y)=(b_0,\dots,b_{n-1})$. Una transformación lineal inyectiva y sobreyectiva es un **isomorfismo** (*isomorphism*, una correspondencia lineal uno a uno), así que $\dim S=\dim\mathbb R^n=n$. $\blacksquare$

∎

Una **base** (*basis*) de $S$, es decir, $n$ soluciones independientes $y_1,\dots,y_n$, se llama **conjunto fundamental de soluciones** (*fundamental set of solutions*). Toda solución es una combinación $c_1y_1+\dots+c_ny_n$ con constantes únicas, y eso es lo que se llama la **solución general** (*general solution*) de la homogénea. Resolver una lineal homogénea de orden $n$ es, por tanto, encontrar una base.

*Diagrama: **La dimensión es $n$.** Izquierda, el plano de los datos iniciales $(y(0),y'(0))$ de $y''+4y=0$; derecha, las soluciones. El vector $e_1=(1,0)$ corresponde a $\cos2x$, $e_2=(0,1)$ a $\tfrac12\operatorname{sen}2x$ y el punto $P=(1,2)$ a $\cos2x+\operatorname{sen}2x=y_1+2y_2$. Cada dato inicial tiene una única solución, y cada solución, un único dato.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-4))

El teorema de arriba habla de cualquier lista de $n$ soluciones. Aquí se decide cuándo es base.

**Corolario 4.11** (el wronskiano de n soluciones). Sean $y_1,\dots,y_n$ soluciones de $L[y]=0$ en $I$ (con $p_k$ continuas). Son equivalentes: (a) son linealmente independientes en $I$; (b) $W(y_1,\dots,y_n)(x_0)\neq0$ en algún $x_0\in I$; (c) $W(y_1,\dots,y_n)(x)\neq0$ en **todo** $x\in I$; (d) forman una base de $S$.

**Demostración · [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones).** (c)⇒(b) es evidente, y (b)⇒(a) es el [Teorema 4.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-indep). (a)⇒(c): si fuera $W(x_1)=0$ en algún $x_1\in I$, las columnas de la matriz del wronskiano serían dependientes, y habría $c_1,\dots,c_n$ no todos nulos con $\sum_jc_jy_j^{(k)}(x_1)=0$ para $k=0,\dots,n-1$. La función $y=\sum_jc_jy_j$ resuelve $L[y]=0$ (superposición) con datos iniciales nulos en $x_1$; por la unicidad, $y\equiv0$ en $I$, y eso contradice la independencia. (a)⇔(d): $n$ vectores independientes en un espacio de dimensión $n$ son una base. $\blacksquare$

∎

Para $n=2$ el resultado se usa así. En $y''+4y=0$, $y_1=\cos2x$ e $y_2=\operatorname{sen}2x$ dan $W=\cos2x\cdot2\cos2x+2\operatorname{sen}2x\cdot\operatorname{sen}2x=2\neq0$: son una base y $y=c_1\cos2x+c_2\operatorname{sen}2x$ es la solución general. Para el dato $y(0)=1$, $y'(0)=2$ se plantea $c_1=1$ y $2c_2=2$: es el sistema cuya matriz es la del wronskiano en $x_0=0$, y el corolario garantiza que tiene solución única. Da $y=\cos2x+\operatorname{sen}2x$, la solución de la primera página.

La conclusión (c) es muy fuerte: **para soluciones de una misma ecuación**, el wronskiano o es cero en todo punto o no es cero en ninguno. Por eso $x$ y $x^2$ no pueden resolver una misma ecuación $y''+py'+qy=0$ con $p,q$ continuas en un intervalo que contenga al $0$: son independientes pero $W(0)=0$. Sí pueden resolver una en $(0,\infty)$: $x^2y''-2xy'+2y=0$, cuya forma normal tiene coeficientes continuos ahí. El mapa de lo que implica qué:

*Diagrama: **Qué implica qué.** A la izquierda, para funciones cualesquiera, $W(x_0)\neq0$ en algún punto garantiza independencia; la flecha de vuelta (punteada, tachada) falla, como muestran $x^2$ y $x\lvert x\rvert$. A la derecha, para $n$ soluciones de una misma lineal homogénea con coeficientes continuos, las tres afirmaciones son equivalentes entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-5))

## La fórmula de Abel para el wronskiano

¿Se puede conocer $W$ sin conocer las soluciones? Sorprendentemente sí: lo decide solo el coeficiente $p_1$.

**Teorema 4.12** (fórmula de Abel). Sean $y_1,\dots,y_n$ soluciones de $L[y]=0$ en $I$ y $x_0\in I$. Entonces, para todo $x\in I$,

$$
W(x)=W(x_0)\,\exp\!\Big(-\int_{x_0}^{x}p_1(s)\,ds\Big).\tag{4.4}
$$

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-abel).** *Idea:* $W$ cumple una ecuación de primer orden, $W'=-p_1W$.

Primero, $n=2$. $W=y_1y_2'-y_1'y_2$, luego $W'=y_1y_2''-y_1''y_2$. Como $y_i''=-p\,y_i'-q\,y_i$ (aquí $p=p_1$, $q=p_2$), $W'=y_1(-py_2'-qy_2)-(-py_1'-qy_1)y_2=-p\,(y_1y_2'-y_1'y_2)=-pW$.

En general, la derivada de un determinante es la suma de $n$ determinantes, en cada uno de los cuales se deriva **una** fila. Derivar la fila $k$ (con $k<n$) da la fila $k+1$, y el determinante tiene dos filas iguales: vale $0$. Solo sobrevive el que deriva la última fila, que pasa a ser $(y_1^{(n)},\dots,y_n^{(n)})$. Por la ecuación, $y_j^{(n)}=-p_1y_j^{(n-1)}-p_2y_j^{(n-2)}-\dots-p_ny_j$. Restando a la última fila los múltiplos $p_2,\dots,p_n$ de las demás (que no cambia el determinante) queda $-p_1$ por la última fila original: $W'=-p_1W$.

La ecuación $W'=-p_1W$ es de primer orden y separable. Con $P(x)=\int_{x_0}^xp_1$, $\big(We^{P}\big)'=W'e^P+Wp_1e^P=0$, de modo que $We^{P}$ es constante, igual a $W(x_0)$. $\blacksquare$

∎

Hay dos consecuencias inmediatas. La exponencial nunca vale cero, así que $W$ es **idénticamente cero o nunca cero**, que es la conclusión (c) del corolario obtenida por otro camino. Y $W$ se conoce salvo una constante sin resolver la ecuación.

**Ejemplo 4.13** (y'' + x y' + y = 0). Aquí $p_1=x$ y la fórmula da $W(x)=W(0)\,e^{-x^2/2}$. Con la base de datos iniciales $y_1(0)=1,\,y_1'(0)=0$ y $y_2(0)=0,\,y_2'(0)=1$ se tiene $W(0)=1$, y entonces $W(2)=e^{-2}=0{,}135335$. Una solución elemental es $e^{-x^2/2}$ (se comprueba derivando), pero la segunda no lo es: la fórmula de Abel dice cuánto vale $W$ sin necesidad de ella.

En la ecuación de Legendre con $n=1$, $(1-x^2)y''-2xy'+2y=0$, la forma normal tiene $p_1=-2x/(1-x^2)$, de modo que $\int p_1=\ln(1-x^2)$ y $W=C/(1-x^2)$ en $(-1,1)$.

**Observación 4.14** (La galería). **Legendre** $(1-x^2)y''-2xy'+n(n+1)y=0$ entra de lleno en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html). Aquí aparece con $n=1$, solo como ejemplo de wronskiano y de reducción de orden.

*Diagrama: **Abel en acción.** Arriba, las dos soluciones de $y''+xy'+y=0$ con datos $(1,0)$ (gruesa) y $(0,1)$ (a guiones). Abajo, su wronskiano calculado numéricamente (puntos) sobre la curva $e^{-x^2/2}$ de la fórmula de Abel (verde): coinciden, nunca valen cero y en $x=2$ dan $0{,}135$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-6))

> **Laboratorio interactivo: La fórmula de Abel: cambia el coeficiente p(x) y mira el wronskiano numérico seguir a W(0)·e^(−∫p), y por qué si se anula en un punto se anula en todos**
>
> Elige la forma de $p$ y su intensidad $a$, el coeficiente $q$ y los datos de la segunda solución: $y_1$ tiene datos $(1,0)$ y $y_2$ los datos $(y_2(0),y_2'(0))$ que mueves. La curva verde es la fórmula y la naranja a guiones es el $W$ que calcula la página sin usarla. Arranca con $y''+xy'+y=0$: en $x=2$ se leen $0{,}135335$ por los dos caminos. Con $a=0$ el wronskiano es constante. Lleva $y_2'(0)$ a $0$: $W(0)=0$ y, entonces, $W\equiv0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-4

La última pregunta del laboratorio se explica sola con la fórmula: si $W(0)=0$ la exponencial multiplica un cero y $W$ vale cero en todos lados. Entonces $y_2'(0)=0$ obliga a $y_2=y_2(0)\,y_1$: las dos soluciones son proporcionales.

### Práctica (en la terminal): Comprobar la fórmula de Abel con solve_ivp y con la función de Airy

En la carpeta `edo`, con el entorno activado (los comandos de activación de la práctica anterior), guarda este programa como `abel.py`. Ai y Bi son las dos soluciones de $y''-xy=0$ (la ecuación de Airy, de la galería, [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html)).

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
from scipy.integrate import solve_ivp
from scipy.special import airy

# 1. y'' + x y' + y = 0: dos soluciones con datos (1, 0) y (0, 1) en x = 0
def campo(x, u):
    y1, d1, y2, d2 = u
    return [d1, -x * d1 - y1, d2, -x * d2 - y2]

s = solve_ivp(campo, (0, 2), [1, 0, 0, 1], rtol=1e-11, atol=1e-12, dense_output=True)
y1, d1, y2, d2 = s.sol(2.0)
W = y1 * d2 - d1 * y2
print("W(2) numérico   =", round(W, 6))
print("Abel: exp(-2)   =", round(float(np.exp(-2)), 6))

# 2. Airy: y'' - x y = 0 no tiene término en y', así que W es constante
x = np.linspace(-3, 3, 7)
ai, aip, bi, bip = airy(x)
print("W(Ai, Bi) en x = -3..3:", np.round(ai * bip - aip * bi, 6))
print("1/pi             =", round(1 / np.pi, 6))
```

Ejecútalo.

```
python abel.py
```

En esta máquina imprimió:

```
W(2) numérico   = 0.135335
Abel: exp(-2)   = 0.135335
W(Ai, Bi) en x = -3..3: [0.31831 0.31831 0.31831 0.31831 0.31831 0.31831 0.31831]
1/pi             = 0.31831
```

Prueba otro coeficiente: cambia `-x * d1` por `-2 * x * d1` (y `-x * d2` por `-2 * x * d2`) y predice $W(2)$ antes de ejecutar.

**Qué observar:** $W(2)=e^{-2}=0{,}135335$ calculado integrando la ecuación, sin usar la fórmula. Para Airy, $p_1=0$ y $W$ es la misma constante, $1/\pi$, en todos los puntos. Con el coeficiente $2x$ el exponente es $-\int_0^2 2s\,ds=-4$ y $W(2)=e^{-4}=0{,}018316$.

## Reducción de orden: de una solución conocida a la segunda

A veces se conoce una solución porque se adivina o porque lo dice el problema. Con ella, el wronskiano de Abel ya dice qué forma tiene la segunda.

**Teorema 4.15** (reducción de orden). La **reducción de orden** (*reduction of order*) dice: sea $y_1$ una solución de $y''+p(x)y'+q(x)y=0$ en $I$, con $p,q$ continuas y $y_1(x)\neq0$ en $I$. Entonces

$$
y_2(x)=y_1(x)\int\frac{e^{-\int p\,dx}}{y_1(x)^2}\,dx\tag{4.5}
$$

es otra solución, y $W(y_1,y_2)=e^{-\int p\,dx}\neq0$: $y_1$ e $y_2$ son una base.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-reduccion).** *Idea:* buscar la segunda solución como $y_1$ multiplicada por una función $v$ desconocida; las ecuaciones sobre $v$ son de primer orden.

Sea $y=v\,y_1$. Entonces $y'=v'y_1+vy_1'$ y $y''=v''y_1+2v'y_1'+vy_1''$, y

$$
y''+py'+qy=v\underbrace{\big(y_1''+py_1'+qy_1\big)}_{=0}+y_1v''+\big(2y_1'+py_1\big)v'.
$$

Los términos con $v$ sin derivar suman cero porque $y_1$ es solución. Queda $y_1v''+(2y_1'+py_1)v'=0$. Con $w=v'$ y dividiendo entre $y_1w$, $\dfrac{w'}{w}=-2\dfrac{y_1'}{y_1}-p$, y al integrar, $\ln\lvert w\rvert=-2\ln\lvert y_1\rvert-\int p+\text{cte}$, es decir $w=C\,e^{-\int p}/y_1^2$. Tomando $C=1$ y $v=\int w$ resulta [(4.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#eq:ed04-reduccion). El wronskiano: $W(y_1,vy_1)=y_1(v'y_1+vy_1')-y_1'vy_1=y_1^2\,v'=y_1^2w=e^{-\int p}$, que no se anula; por el [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones), son base. $\blacksquare$

∎

Si $y_1$ tiene ceros, se trabaja en cada subintervalo donde no se anula. Además, la constante de integración de $v$ es libre: sumarla es sumar un múltiplo de $y_1$ a $y_2$, que sigue siendo independiente de $y_1$. En orden $n$, la misma sustitución $y=vy_1$ da una ecuación de orden $n-1$ para $w=v'$: la reducción de orden se llama así porque baja el orden en uno.

*Diagrama: **Reducción de orden, paso a paso.** Se parte de $y_1\neq0$; se sustituye $y=v\,y_1$; los términos en $v$ suman cero; con $w=v'$ queda una ecuación de primer orden separable; se resuelve, se integra para hallar $v$ y se arma $y_2=v\,y_1$. La comprobación final es el wronskiano de Abel.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-7))

**Ejemplo 4.16** (x²y'' − 3xy' + 4y = 0 con y₁ = x²). Se comprueba que $y_1=x^2$ resuelve la ecuación: $2x^2-3x\cdot2x+4x^2=0$. En $x>0$, $p=-3/x$, $\int p=-3\ln x$ y $e^{-\int p}=x^3$. Entonces $w=x^3/(x^2)^2=1/x$, $v=\ln x$ y $y_2=x^2\ln x$, con $W=x^3$. El factor logarítmico es el de la raíz doble de la [ecuación de Cauchy-Euler](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html).

**Ejemplo 4.17** (Legendre con n = 1 y y₁ = x). En $(0,1)$ la forma normal tiene $p=-2x/(1-x^2)$, así que $e^{-\int p}=1/(1-x^2)$ y $w=\dfrac{1}{x^2(1-x^2)}=\dfrac1{x^2}+\dfrac1{1-x^2}$. Integrando, $v=-\dfrac1x+\tfrac12\ln\dfrac{1+x}{1-x}$ y

$$
y_2=x\,v=\frac x2\ln\frac{1+x}{1-x}-1,\qquad W(x,y_2)=\frac1{1-x^2}.
$$

La fórmula tiene sentido en todo $(-1,1)$, y crece sin cota al acercarse a $\pm1$. Es la **función de Legendre de segunda especie** $Q_1$ (*Legendre function of the second kind*).

*Diagrama: **Dos segundas soluciones.** Izquierda, $x^2y''-3xy'+4y=0$ en $(0,3]$: la conocida $x^2$ (fina, a guiones) y la calculada $x^2\ln x$ (gruesa). Derecha, Legendre con $n=1$ en $(-1,1)$: $y_1=x$ y $y_2$, que se dispara en los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-8))

> **Laboratorio interactivo: Reducción de orden: elige una solución conocida y₁ y mira la sustitución y = v·y₁ paso a paso hasta la segunda solución, con las dos dibujadas**
>
> Elige la ecuación y recorre los pasos 1 a 4 con el deslizador: el paso 2 dibuja $w=v'$ (a guiones), el 3 dibuja $v$ y el 4 dibuja $y_2=(v+k)y_1$ junto a $y_1$. Mueve $k$ para ver que sumar $k\,y_1$ no rompe nada. La lectura da los valores en un punto $x$, el wronskiano exacto y el residuo al sustituir $y_2$ en la ecuación. Arranca en $x^2y''-3xy'+4y=0$ con $y_1=x^2$: en $x=2$, $y_2=4\ln2=2{,}772589$ y $W=8$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-5

## Solución general = homogénea + particular

Hasta aquí se ha estudiado $L[y]=0$. Para la ecuación completa $L[y]=g$ no hace falta una teoría nueva.

**Teorema 4.18** (solución general de la no homogénea). Sean $y_1,\dots,y_n$ una base de las soluciones de $L[y]=0$ en $I$ y $y_p$ una solución **cualquiera** de $L[y]=g$ en $I$ (una **solución particular**, *particular solution*). Entonces toda solución de $L[y]=g$ es

$$
y=y_p+c_1y_1+\dots+c_ny_n\tag{4.6}
$$

con constantes $c_1,\dots,c_n$ únicas, y toda función de esa forma es solución.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general).** Si $y$ resuelve $L[y]=g$, entonces $y-y_p$ resuelve la homogénea por el inciso (c) de la [Teorema 4.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-superposicion), así que es una combinación de la base; las constantes son únicas por la independencia. Recíprocamente, $L[y_p+\sum c_jy_j]=g+0=g$ por el inciso (b). $\blacksquare$

∎

La solución general es, entonces, una «copia desplazada» de la homogénea: el conjunto de soluciones de $L[y]=g$ es $y_p+S$, un espacio **afín** (*affine space*) de dimensión $n$, no un subespacio (no contiene a la función cero si $g\ne0$).

**Observación 4.19** (La galería). **El café** $T'=-k(T-T_a)$, con $T_0=90$ °C, $T_a=20$ °C y $k=0{,}1$ min⁻¹ (entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html)), se escribe como lineal no homogénea de orden 1: $T'+0{,}1\,T=2$, porque $kT_a=2$ °C/min.

**Ejemplo 4.20** (el café como lineal de orden 1). La homogénea $T'+0{,}1T=0$ tiene la base $\{e^{-0{,}1t}\}$ (con $n=1$ hay una sola función). Una solución particular constante es $T_p=20$. Por el [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general), $T=20+Ce^{-0{,}1t}$, y con $T(0)=90$ queda $C=70$. En $t=10$ min, $T=20+70/e=45{,}751561$ °C.

**Ejemplo 4.21** (el resorte con una fuerza constante). Si además de resorte hay una fuerza que empuja siempre igual, $y''+4y=8$ (la masa de 1 kg con una fuerza constante de 8 N), $y_p=2$ es solución particular y $y=2+c_1\cos2x+c_2\operatorname{sen}2x$. Con $y(0)=0$ e $y'(0)=0$: $c_1=-2$ y $c_2=0$, de donde $y=2-2\cos 2x$. La masa oscila alrededor de $2$ m, no de $0$.

*Diagrama: **Homogénea más particular.** Izquierda, las soluciones de $T'+0{,}1T=0$, curvas $Ce^{-0{,}1t}$ que tienden a $0$. Derecha, las de $T'+0{,}1T=2$: las mismas curvas desplazadas hasta $T_p=20$ (verde). La gruesa es la del café, que sale de $90$ °C.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-9))

Cómo se halla $y_p$ es asunto de los capítulos siguientes: los coeficientes indeterminados y la variación de parámetros, en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), y la transformada de Laplace, en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html). Con todo lo anterior ya se puede ordenar el procedimiento completo:

*Diagrama: **Cómo resolver una lineal de orden n.** Forma normal y continuidad; la homogénea: $n$ soluciones independientes; comprobar con el wronskiano; si $g\neq0$, una solución particular; la solución general; los $n$ datos iniciales fijan las constantes por un sistema cuya matriz es la del wronskiano en $x_0$, con solución única.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-10))

> **En la práctica.** **Dónde vive esta teoría.** `sympy.dsolve` devuelve la solución general de una lineal como $y_p+C_1y_1+C_2y_2$: para $y''+4y=8$ imprime `Eq(y(x), C1*sin(2*x) + C2*cos(2*x) + 2)`, la forma del [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general), y con `ics=` fija las constantes con el sistema de la matriz del wronskiano. `sympy.classify_ode` dice qué método usará, y `sympy.wronskian` es la función de la práctica. En la *Digital Library of Mathematical Functions* ([DLMF](https://dlmf.nist.gov/), biblioteca digital de funciones matemáticas del instituto de metrología de EE. UU.) los wronskianos son datos de referencia: para Airy, $W(\mathrm{Ai},\mathrm{Bi})=1/\pi$, constante porque la ecuación $y''-xy=0$ no tiene término en $y'$, y para Bessel (las soluciones $J_\nu$ e $Y_\nu$ de la ecuación de Bessel, de la galería, [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html)), $W(J_\nu,Y_\nu)=2/(\pi x)$, que se comprueba con la fórmula de Abel ($p=1/x$ da $W=C/x$). En `scipy`, `solve_ivp` resuelve el problema de valor inicial que aquí se estudió como el isomorfismo $T$: datos iniciales a solución.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Clasifica cada ecuación: ¿es lineal?, ¿de qué orden?, ¿homogénea? (a) $y'''+e^xy'-3y=\cos x$; (b) $y''+y\,y'=0$; (c) $(1+x^2)y''-y'+xy=0$; (d) $y''+\operatorname{sen}(x)\,y'=y^2$.

**Pista.** Mira solo cómo entran $y$ y sus derivadas: sumadas y multiplicadas por funciones de $x$, o no.

**Solución.** (a) lineal, orden 3, no homogénea ($g=\cos x$). (b) No lineal: el producto $y\,y'$. (c) Lineal, orden 2, homogénea; en forma normal $p_1=-1/(1+x^2)$ y $p_2=x/(1+x^2)$ son continuas en todo $\mathbb R$. (d) No lineal por $y^2$, aunque $\operatorname{sen}x$ multiplique a $y'$ sin problema.

**Ejercicio 4.2** ★☆☆. Comprueba que $e^{2x}$ y $e^{-x}$ resuelven $y''-y'-2y=0$, calcula su wronskiano y halla la solución con $y(0)=3$, $y'(0)=0$.

**Pista.** Con la base, escribe $y=c_1e^{2x}+c_2e^{-x}$ y usa los dos datos para un sistema de 2 por 2.

**Solución.** $(e^{2x})''-(e^{2x})'-2e^{2x}=(4-2-2)e^{2x}=0$ y $(e^{-x})''-(e^{-x})'-2e^{-x}=(1+1-2)e^{-x}=0$. $W=e^{2x}(-e^{-x})-2e^{2x}e^{-x}=-3e^{x}\neq0$: son base. Con los datos, $c_1+c_2=3$ y $2c_1-c_2=0$: $c_1=1$, $c_2=2$, $y=e^{2x}+2e^{-x}$.

**Ejercicio 4.3** ★☆☆. Comprueba que $y_1=2$ e $y_2=2-2\cos2x$ resuelven $y''+4y=8$. Demuestra que $y_1+y_2$ no la resuelve y que $y_2-y_1$ resuelve la homogénea.

**Pista.** Calcula $y''+4y$ para cada función. Después usa el inciso (c) de la superposición.

**Solución.** Para $y_1=2$: $0+8=8$. Para $y_2$: $y_2''=8\cos2x$, así que $8\cos2x+8-8\cos2x=8$. Para la suma, $L[y_1+y_2]=8+8=16\neq8$. La diferencia es $y_2-y_1=-2\cos2x$ y $L[-2\cos2x]=8\cos2x-8\cos2x=0$.

**Ejercicio 4.4** ★★☆. Sean $f$ y $g$ derivables en $I$, con $f(x)\neq0$ en todo $I$ y $W(f,g)\equiv0$. Demuestra que $g=cf$ para alguna constante $c$: son dependientes. ¿Por qué no contradice esto el ejemplo de $x^2$ y $x\lvert x\rvert$?

**Pista.** Deriva el cociente $g/f$.

**Solución.** $(g/f)'=(fg'-f'g)/f^2=W/f^2\equiv0$ en el intervalo, así que $g/f$ es constante, $g=cf$. En el ejemplo $f=x^2$ se anula en $x=0$, y el cociente $x\lvert x\rvert/x^2=\operatorname{sign}x$ no está definido en $0$ y cambia de signo: la hipótesis $f\neq0$ falla justo ahí.

**Ejercicio 4.5** ★★☆. La ecuación $x^2y''-2xy'+2y=0$ en $(0,\infty)$ tiene la solución $y_1=x$. Usa la fórmula de Abel para hallar $W$ salvo una constante y la reducción de orden para hallar $y_2$.

**Pista.** En forma normal $p_1=-2/x$, así que $e^{-\int p_1}=x^2$.

**Solución.** $W=Cx^2$. Por reducción, $w=e^{-\int p}/y_1^2=x^2/x^2=1$, $v=x$ y $y_2=x\cdot x=x^2$. Se comprueba: $W(x,x^2)=x\cdot2x-x^2=x^2$, con $C=1$. La base de la ecuación en $(0,\infty)$ es $\{x,x^2\}$.

**Ejercicio 4.6** ★★☆. La ecuación $xy''-(x+1)y'+y=0$ en $(0,\infty)$ tiene la solución $y_1=e^x$. Halla una segunda solución por reducción de orden y comprueba el wronskiano con la fórmula de Abel.

**Pista.** En forma normal $p=-(x+1)/x=-1-1/x$. La integral de $xe^{-x}$ se hace por partes.

**Solución.** $\int p=-x-\ln x$, así que $e^{-\int p}=xe^{x}$ y $w=xe^x/e^{2x}=xe^{-x}$. Por partes, $v=\int xe^{-x}dx=-(x+1)e^{-x}$ y $y_2=vy_1=-(x+1)$. Cualquier múltiplo vale: $y_2=x+1$, que se comprueba directamente: $x\cdot0-(x+1)\cdot1+(x+1)=0$. Wronskiano: $W(e^x,x+1)=e^x\cdot1-e^x(x+1)=-xe^x$, que es $Ce^{-\int p}=Cxe^x$ con $C=-1$.

**Ejercicio 4.7** ★★☆. Con el café de la galería, $T'+0{,}1T=2$ y $T(0)=90$, halla la solución general y calcula cuándo llega a $40$ °C.

**Pista.** La particular es constante. Despeja $t$ en $20+70e^{-0{,}1t}=40$.

**Solución.** $T=20+Ce^{-0{,}1t}$ y $C=70$. $20+70e^{-0{,}1t}=40$ da $e^{-0{,}1t}=2/7$, es decir $t=10\ln3{,}5=12{,}527630$ min.

**Ejercicio 4.8** ★★★. Demuestra que no existen funciones $p,q$ continuas en $(-1,1)$ tales que $x$ y $x^2$ sean ambas soluciones de $y''+p(x)y'+q(x)y=0$. ¿Qué pasa en $(0,1)$?

**Pista.** Calcula $W(x,x^2)$ y úsala en el [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones) o en la fórmula de Abel.

**Solución.** $W(x,x^2)=x^2$ vale cero en $x=0\in(-1,1)$ y no es idénticamente cero. Para dos soluciones de una misma ecuación con coeficientes continuos, $W$ es cero en todo el intervalo o en ninguno (fórmula de Abel), luego no pueden serlo. En $(0,1)$ sí: $x^2y''-2xy'+2y=0$, de forma normal $p=-2/x$, $q=2/x^2$ continuas allí.

**Ejercicio 4.9** ★★★. Sean $f,g$ dos veces derivables, con $W=W(f,g)\neq0$ en $I$. Demuestra que $f$ y $g$ resuelven $y''+py'+qy=0$ con $p=-\dfrac{fg''-f''g}{W}$ y $q=\dfrac{f'g''-f''g'}{W}$ (continuas si $f,g$ son $C^2$). Aplícalo a $f=x$, $g=x^2$.

**Pista.** Desarrolla por la primera columna el determinante $3\times3$ de filas $(y,f,g)$, $(y',f',g')$, $(y'',f'',g'')$, igualado a cero.

**Solución.** El determinante $\begin{vmatrix}y&f&g\\y'&f'&g'\\y''&f''&g''\end{vmatrix}$ se anula cuando $y=f$ o $y=g$ (dos columnas iguales). Desarrollado por la primera columna da $y(f'g''-f''g')-y'(fg''-f''g)+y''(fg'-f'g)=0$. Dividiendo entre $W=fg'-f'g\neq0$ queda $y''+py'+qy=0$ con $p,q$ como se indica. Para $f=x$, $g=x^2$: $W=x^2$, $fg''-f''g=2x$ y $f'g''-f''g'=2$, así que $p=-2/x$, $q=2/x^2$: la ecuación $x^2y''-2xy'+2y=0$ de los ejercicios anteriores.

## Con la IA

### Prompt para la IA: Ponme a prueba: independencia y wronskiano

```
Dame una lista de tres pares de funciones. Para cada uno, yo diré si son linealmente independientes en un intervalo, si pueden ser soluciones de una misma ecuación lineal homogénea con coeficientes continuos y calcularé su wronskiano. Corrige mis respuestas y avísame si caigo en la trampa de «wronskiano cero implica dependientes».
```

### Prompt para la IA: Revisa mi demostración de la fórmula de Abel

```
Voy a escribir paso a paso por qué W' = −p₁W para una ecuación lineal de orden 3. Señala el primer paso que no esté justificado (en especial la derivada del determinante) sin darme la demostración correcta.
```

## La idea clave

Las soluciones de una ecuación lineal homogénea de orden $n$ forman un espacio vectorial de dimensión $n$: la linealidad permite mezclarlas y el teorema de existencia y unicidad garantiza que $n$ datos iniciales no dejan ninguna solución fuera. El wronskiano decide cuándo $n$ soluciones forman una base, y por Abel o por unicidad, o no se anula en ninguna parte o se anula en todas. La solución de la ecuación completa es una particular más una combinación de la base. **Resolver una lineal homogénea de orden n es encontrar n soluciones independientes: una base.**

## Pruébate

### Pruébate

- **¿Por qué $y''+x^2y=\operatorname{sen}x$ es lineal y $yy'=1$ no?**
  Respuesta: La linealidad es en $y$ y sus derivadas; $x^2$ es un coeficiente, pero $yy'$ multiplica $y$ por su derivada.
- **¿Qué dice el principio de superposición y en qué ecuaciones vale?**
  Respuesta: Que las combinaciones de soluciones de una homogénea lineal son soluciones; solo vale con linealidad y homogeneidad (en una no homogénea, la diferencia de dos soluciones es solución de la homogénea).
- **¿Qué se necesita para que el espacio de soluciones tenga dimensión $n$?**
  Respuesta: Que los coeficientes sean continuos en el intervalo, para que valga existencia y unicidad con $n$ datos iniciales.
- **Si $W(f,g)(x_0)=0$ en un punto, ¿puede decirse que $f$ y $g$ son dependientes?**
  Respuesta: No en general ($x$ y $x^2$, o $x^2$ y $x\lvert x\rvert$); sí si son soluciones de una misma lineal con coeficientes continuos.
- **¿Qué dice la fórmula de Abel?**
  Respuesta: Que $W(x)=W(x_0)e^{-\int p_1}$: lo determina solo el coeficiente de $y^{(n-1)}$.
- **Si $y_1$ resuelve una lineal de orden 2, ¿cómo se halla la segunda solución?**
  Respuesta: Con $y=vy_1$; $w=v'$ cumple una ecuación de primer orden y $y_2=y_1\int e^{-\int p}/y_1^2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se generaliza la fórmula de Abel a un sistema $\mathbf x'=A(t)\mathbf x$, y qué papel hace la traza de $A$?
   Pista: busca «Liouville's formula» y «Wronskian trace».
2. Las sucesiones que cumplen $u_{n+2}=u_{n+1}+u_n$ también forman un espacio vectorial de dimensión 2. ¿Qué se parece y qué cambia respecto de este capítulo?
   Pista: busca «Casoratian» y «linear recurrence solution space».
3. Si $p$ o $q$ no son continuas en un punto, la teoría de este capítulo falla en ese punto. ¿Qué tipo de puntos son esos y cómo se estudian?
   Pista: busca «regular singular point» y «Fuchs theorem».
4. ¿Qué dice el teorema de separación de Sturm sobre los ceros de dos soluciones independientes de $y''+q(x)y=0$?
   Pista: busca «Sturm separation theorem».

## Para saber más

### Para saber más

- [Wronskian](https://en.wikipedia.org/wiki/Wronskian) · definición, propiedades y el caso de funciones analíticas, en inglés
- [Abel's identity](https://en.wikipedia.org/wiki/Abel%27s_identity) · la fórmula de Abel para ecuaciones de orden 2 y n, en inglés
- [Reduction of order](https://en.wikipedia.org/wiki/Reduction_of_order) · el método con otros ejemplos, en inglés
- [Linear differential equation](https://en.wikipedia.org/wiki/Linear_differential_equation) · el espacio de soluciones y la solución general, en inglés
- [Fundamental sets of solutions](https://tutorial.math.lamar.edu/Classes/DE/FundamentalSetsofSolutions.aspx) · apuntes con ejemplos resueltos del wronskiano, en inglés
- [Airy functions, DLMF §9.2](https://dlmf.nist.gov/9.2) · la ecuación de Airy y su wronskiano, en inglés
- [Ordinary differential equations, SymPy](https://docs.sympy.org/latest/modules/solvers/ode.html) · dsolve y los métodos que reconoce, en inglés

---

# Coeficientes constantes y oscilaciones

*Un resorte con un amortiguador y un circuito con bobina, resistencia y capacitor obedecen la misma ecuación. Cuando sus coeficientes son constantes, resolverla se reduce a hallar las raíces de un polinomio: una exponencial es la solución de prueba. Este capítulo demuestra la forma de la solución para cualquier orden, resuelve las ecuaciones con lado derecho por coeficientes indeterminados y por variación de parámetros, traslada la ecuación de Cauchy-Euler a una de coeficientes constantes y estudia el oscilador amortiguado y forzado hasta la resonancia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html.

El material de Matemática está en proceso de curado: puede tener errores.

Estira un resorte con un cuerpo colgado de él y suéltalo: sube y baja, y si hay roce, cada vuelta es un poco más corta hasta que se detiene. Un circuito **RLC** (*resistor, inductor, capacitor*: resistencia, bobina y capacitor) hace lo mismo con la carga eléctrica. Son dos objetos distintos con **una sola ecuación**, y esa ecuación se resuelve por completo, a mano y para cualquier orden, mientras sus coeficientes no cambien. Este capítulo muestra cómo.

Se supone el [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) (superposición, wronskiano, solución general igual a homogénea más particular). En las primeras secciones la variable es $x$; en las del oscilador, el tiempo $t$.

El modelo de partida es un bloque de masa $m$ (en kg) unido a una pared por un resorte, sobre un piso sin roce. Sea $y$ su desplazamiento (en m) desde la posición de reposo. La segunda ley de Newton dice que la masa por la aceleración es la suma de las fuerzas, y hay tres:

- la del **resorte** (*spring*), que según la ley de Hooke es proporcional al desplazamiento y lo contradice: $-ky$, con $k$ la rigidez en N/m;
- la del **amortiguador** (*damper*), un émbolo en aceite, proporcional a la velocidad y contraria a ella: $-cy'$, con $c$ en kg/s;
- una fuerza externa $F(t)$ en N.

$$
m\,y''+c\,y'+k\,y=F(t).\tag{5.1}
$$

*Diagrama: **El resorte con amortiguador.** El bloque de masa $m$ está sujeto a la pared por un resorte (zigzag) y un amortiguador (cilindro y émbolo). Desplazado a la derecha en $y$, el resorte y el amortiguador lo jalan hacia la pared (flechas negras, $-ky$ y $-cy'$) y la fuerza externa $F(t)$ (naranja) lo empuja. Abajo, la ecuación que resulta de sumar las fuerzas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-1))

**Observación 5.1** (La galería). **El resorte** (ya se vio sin rozamiento ni fuerza, $y''+4y=0$, en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html); aquí entra completo; vuelve en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html), en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html) y en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)): $y''+cy'+4y=F_0\cos\omega t$, con $m=1$ kg, $k=4$ N/m y **frecuencia natural** (*natural frequency*) $\omega_0=\sqrt{k/m}=2$ rad/s. **Amortiguamiento** (*damping*) crítico $c=4$, ejemplo subamortiguado $c=1$ y batidos con $\omega=1{,}8$.

Es lineal, de segundo orden y de coeficientes constantes. Las preguntas del capítulo son: ¿qué funciones cumplen la ecuación sin fuerza?, ¿cómo se halla una solución con fuerza?, ¿qué hace $c$? y ¿qué pasa cuando la fuerza empuja al ritmo natural del resorte (la **resonancia**, *resonance*)?

## El polinomio característico: raíces reales, repetidas y complejas

> **Imagínalo así.** Una cerradura con una sola llave. ¿Qué función, al derivarla, devuelve un múltiplo de sí misma? Solo la exponencial: $(e^{rx})'=re^{rx}$. Si se prueba $y=e^{rx}$, cada derivada se vuelve multiplicar por $r$ y la ecuación diferencial se convierte en una ecuación de polinomios: el cálculo pasa a ser álgebra.

**Definición 5.2** (coeficientes constantes y polinomio característico). Una ecuación $y^{(n)}+a_1y^{(n-1)}+\dots+a_{n-1}y'+a_ny=g(x)$ con $a_1,\dots,a_n$ reales es **lineal de coeficientes constantes** (*constant-coefficient linear equation*). Con $D=d/dx$ se escribe $P(D)\,y=g$, donde $P(r)=r^n+a_1r^{n-1}+\dots+a_n$ es el **polinomio característico** (*characteristic polynomial*).

Como $D^je^{rx}=r^je^{rx}$, para cualquier número $r$ (real o complejo)

$$
P(D)\,e^{rx}=P(r)\,e^{rx}.\tag{5.2}
$$

Así, $e^{rx}$ resuelve $P(D)y=0$ exactamente cuando $P(r)=0$. Falta ver qué pasa con raíces repetidas y complejas, y para eso sirve una identidad.

**Lema 5.3** (el desplazamiento). Para todo polinomio $P$, número $r$ y función $u$ derivable las veces necesarias, $P(D)\big(e^{rx}u\big)=e^{rx}\,P(D+r)\,u$, y $P(D+r)=\sum_{j\ge0}\dfrac{P^{(j)}(r)}{j!}D^j$.

**Demostración · [Lema 5.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-desplazo).** Por la regla del producto, $D(e^{rx}u)=e^{rx}(u'+ru)=e^{rx}(D+r)u$. Repitiendo, $D^j(e^{rx}u)=e^{rx}(D+r)^ju$, y por linealidad se obtiene la primera fórmula. La segunda es la fórmula de Taylor del polinomio $P(r+s)=\sum_jP^{(j)}(r)s^j/j!$ evaluada en $s=D$ (los términos son potencias de $D$, que conmutan con los números). $\blacksquare$

∎

**Teorema 5.4** (la solución de la homogénea por las raíces). Sea $P(D)y=0$ con coeficientes reales. Una raíz $r$ de multiplicidad $m$ aporta las $m$ soluciones $x^je^{rx}$, $j=0,\dots,m-1$. Un par complejo $\alpha\pm i\beta$ ($\beta>0$) de multiplicidad $m$ aporta las $2m$ soluciones reales $x^je^{\alpha x}\cos\beta x$ y $x^je^{\alpha x}\operatorname{sen}\beta x$. Las $n$ funciones obtenidas son linealmente independientes y forman una base del espacio de soluciones.

**Demostración · [Teorema 5.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-raices).** *Idea:* el desplazamiento convierte «raíz de multiplicidad $m$» en «derivar $m$ veces mata la función».

*Soluciones.* Si $r$ tiene multiplicidad $m$, $P^{(k)}(r)=0$ para $k<m$. Por el [Lema 5.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-desplazo), $P(D)(x^je^{rx})=e^{rx}\sum_{k\ge m}\frac{P^{(k)}(r)}{k!}D^kx^j$, y para $j<m$ cada $D^kx^j$ con $k\ge m$ es cero: es solución (esto vale también para $r$ complejo, con funciones de valores complejos). Si $z=u+iv$ resuelve la ecuación, como $P(D)$ tiene coeficientes reales, $0=P(D)u+i\,P(D)v$ con ambos términos reales, y por eso $u$ y $v$ son soluciones. Con la fórmula de Euler $e^{i\theta}=\cos\theta+i\operatorname{sen}\theta$ (de la serie de Taylor, en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/10-series-de-taylor.html)), la parte real e imaginaria de $x^je^{(\alpha+i\beta)x}$ son las funciones del enunciado.

*Independencia.* Primero, las funciones complejas $x^je^{r_kx}$ (una por raíz y vuelta, conjugadas incluidas) son independientes: si $\sum_kQ_k(x)e^{r_kx}=0$ con $Q_k$ polinomios y $r_k$ distintos, se divide por $e^{r_1x}$ y se deriva $\operatorname{grado}(Q_1)+1$ veces; $Q_1$ desaparece, y como $(Qe^{sx})'=(Q'+sQ)e^{sx}$ conserva el grado cuando $s\ne0$, ningún otro $Q_k$ pasa a cero sin serlo. Por inducción en el número de raíces, todos los $Q_k$ son nulos. Las funciones reales salen de las complejas por sumas y diferencias de pares conjugados (una transformación invertible), así que también son independientes. Son $n$ (el teorema fundamental del álgebra da $n$ raíces contadas con multiplicidad) y el espacio de soluciones tiene dimensión $n$ por el [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html). $\blacksquare$

∎

Para orden 2, $y''+py'+qy=0$, es la tabla de siempre: con $\Delta=p^2-4q$,

- $\Delta>0$, raíces reales $r_1\ne r_2$: $y=C_1e^{r_1x}+C_2e^{r_2x}$, con $W=(r_2-r_1)e^{(r_1+r_2)x}\ne0$;
- $\Delta=0$, raíz doble $r=-p/2$: $y=(C_1+C_2x)e^{rx}$, con $W=e^{2rx}$;
- $\Delta<0$, $r=\alpha\pm i\beta$: $y=e^{\alpha x}(C_1\cos\beta x+C_2\operatorname{sen}\beta x)$, con $W=\beta e^{2\alpha x}\ne0$.

*Diagrama: **Las tres formas.** De izquierda a derecha: dos raíces reales distintas, una raíz doble y un par complejo conjugado, cada una con su plano complejo (× en azul, semiplano izquierdo en verde claro) y una solución. Las raíces a la izquierda del eje imaginario dan soluciones que se apagan; la parte imaginaria $\beta$ es la frecuencia de la oscilación y la real $\alpha$, el ritmo del decaimiento.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-2))

Los dibujos siguen la leyenda del [capítulo 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): raíces como ×, el semiplano estable sombreado, la entrada en naranja y la respuesta en azul.

**Ejemplo 5.5** (el resorte de la galería y un caso de orden 3). Con $c=1$, $r^2+r+4=0$ da $r=-0{,}5\pm1{,}936492\,i$ y $y=e^{-0{,}5t}\big(C_1\cos1{,}936492t+C_2\operatorname{sen}1{,}936492t\big)$: oscila y se apaga. Con $c=5$, $r^2+5r+4=(r+1)(r+4)$ y $y=C_1e^{-t}+C_2e^{-4t}$. De orden 3, $y'''-y''-y'+y=0$ tiene $P(r)=(r-1)^2(r+1)$ y $y=C_1e^x+C_2xe^x+C_3e^{-x}$.

*Diagrama: **La receta completa.** Polinomio característico y raíces, solución homogénea, elección del método para la particular (según el lado derecho), suma $y=y_h+y_p$ y condiciones iniciales. Las secciones siguientes llenan los pasos 3 y 4.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-3))

## El método de los coeficientes indeterminados

> **Imagínalo así.** Un sastre que ya sabe cuántas piezas lleva el traje y solo toma las medidas. Si el lado derecho $g$ es un polinomio, una exponencial, un seno o un coseno (o productos y sumas de ellos), sus derivadas siguen en la misma familia. Entonces se propone una solución con la forma de $g$ y los números sin fijar, y la ecuación los ajusta.

Para fijar la forma hay dos preguntas: ¿qué grado debe tener el polinomio? y ¿qué ocurre si lo que se propone ya es solución de la homogénea? Pruébalo tú antes de leer la regla.

> **Laboratorio interactivo: Coeficientes indeterminados: elige la ecuación y el lado derecho, predice la forma de la solución particular y mira a la página confirmarla o decirte que no alcanza**
>
> Elige una ecuación y un lado derecho $g$. Decide el grado del polinomio de prueba, si lo multiplicas por $x^s$ y, cuando hay seno o coseno, si usas uno o los dos. «Probar mi forma» resuelve los coeficientes con tu forma y dibuja $g$ (naranja), $y_p$ (azul) y la ecuación aplicada a $y_p$ (guiones): coinciden si tu forma sirve. No se muestra nada hasta que pruebes; «Ver la forma correcta» lo dice al final. Prueba, por ejemplo, $y''-3y'+2y=e^x$, $y''+4y=\cos2x$ y $y''-2y'+y=e^x$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-lab-1

La regla que el laboratorio descubre, la de los **coeficientes indeterminados** (*undetermined coefficients*), se enuncia así. Si $g=e^{ax}\big(G(x)\cos bx+H(x)\operatorname{sen}bx\big)$ con $G,H$ polinomios de grado $\le m$, se llama $\lambda=a+ib$ y $s$ a la multiplicidad de $\lambda$ como raíz de $P$ ($s=0$ si no lo es).

**Teorema 5.6** (coeficientes indeterminados). La ecuación $P(D)y=g$ tiene una solución particular $y_p=x^se^{ax}\big(Q(x)\cos bx+R(x)\operatorname{sen}bx\big)$ con $Q,R$ polinomios de grado $\le m$ (si $b=0$, $R$ no interviene).

**Demostración · [Teorema 5.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-indeterminados).** *Idea:* la exponencial se factoriza por el desplazamiento y queda una ecuación entre polinomios; la potencia $x^s$ hace falta justo cuando el operador resultante no tiene término constante.

Sea $V_k$ el espacio de polinomios complejos de grado $\le k$ y $T=P(D+\lambda)=\sum_{j\ge s}c_jD^j$ con $c_s=P^{(s)}(\lambda)/s!\ne0$ (el [Lema 5.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-desplazo); los $c_j$ con $j<s$ son nulos). Se puede escribir $T=D^sU$ con $U=c_s+c_{s+1}D+\cdots$, que es $c_s$ por la identidad más un operador nilpotente: $U$ es invertible y conserva el grado. $T$ lleva $V_{m+s}$ en $V_m$ (cada $D^j$ con $j\ge s$ baja el grado en $j$ y $m+s-j\le m$). Su núcleo es $\{w:Uw\in\ker D^s=V_{s-1}\}=V_{s-1}$, de dimensión $s$. Por rango y nulidad, la imagen tiene dimensión $(m+s+1)-s=m+1=\dim V_m$: $T$ es sobreyectivo. Dado $S=G-iH\in V_m$, hay $w\in V_{m+s}$ con $Tw=S$, y como se pueden restar los términos de $V_{s-1}$ (están en el núcleo), $w=x^sW$ con $W\in V_m$.

Por el [Lema 5.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-desplazo), $z=e^{\lambda x}x^sW$ cumple $P(D)z=e^{\lambda x}\,T(x^sW)=(G-iH)e^{\lambda x}$. Tomando parte real, y como $P(D)$ es real, $P(D)\operatorname{Re}z=\operatorname{Re}\big[(G-iH)e^{\lambda x}\big]=e^{ax}(G\cos bx+H\operatorname{sen}bx)=g$. Con $W=Q-iR$, $\operatorname{Re}z=x^se^{ax}(Q\cos bx+R\operatorname{sen}bx)$. $\blacksquare$

∎

*Diagrama: **La tabla de formas.** Según el lado derecho (polinomio, polinomio por exponencial, o por exponencial y seno o coseno) se prueba la misma familia con coeficientes sin fijar, multiplicada por $x^s$. El «choque» con la homogénea es $s\ge1$. Se prueban siempre el seno **y** el coseno, aunque $g$ tenga uno solo: derivar uno produce el otro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-4))

Por qué choca y se multiplica por $x$: si $\lambda$ es raíz, $T$ no tiene término constante, así que ningún polinomio de grado $\le m$ puede producir un resultado de grado $m$; hace falta un grado más, y $x^s$ lo da. Con $s=0$ basta $W$ del mismo grado que $S$. Si $g$ es una suma de términos, se prueba la suma de las formas (superposición, [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html)).

**Ejemplo 5.7** (dos casos de $y''-3y'+2y=g$). Con $P(r)=(r-1)(r-2)$. **(a)** $g=x^2+1$: $\lambda=0$ no es raíz, $s=0$, y se prueba $y_p=Ax^2+Bx+C$. Queda $2Ax^2+(2B-6A)x+(2C-3B+2A)=x^2+1$, con $A=\tfrac12$, $B=\tfrac32$, $C=\tfrac94$. **(b)** $g=e^x$: $\lambda=1$ es raíz simple, $s=1$ y se prueba $y_p=Axe^x$. Aquí $T=P(D+1)=D^2-D$ y $T(Ax)=-A$, de modo que $A=-1$ y $y_p=-xe^x$. Sin el factor $x$, $Ae^x$ da $T(A)=0$ y no alcanza.

## Variación de parámetros

> **Imagínalo así.** Una barca que se deja llevar por el río tiene un movimiento libre: la solución homogénea con constantes fijas. Si además alguien empuja con una fuerza $g$, la barca sigue haciendo lo mismo, pero **cuánto** de cada movimiento libre lleva va cambiando a cada instante. Variar los parámetros es dejar que $C_1$ y $C_2$ sean funciones.

Los coeficientes indeterminados exigen un $g$ de la familia. La **variación de parámetros** (*variation of parameters*, Lagrange, 1774) sirve con cualquier $g$ continuo y también con coeficientes variables, mientras se conozca una base de la homogénea.

**Teorema 5.8** (variación de parámetros, orden 2). Sean $y_1,y_2$ una base de $y''+p(x)y'+q(x)y=0$ en un intervalo $I$ donde $p,q,g$ son continuas, y $W=W(y_1,y_2)$. Entonces

$$
y_p=-y_1\int\frac{y_2\,g}{W}\,dx+y_2\int\frac{y_1\,g}{W}\,dx
$$

es una solución de $y''+py'+qy=g$ en $I$.

**Demostración · [Teorema 5.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-variacion).** Se busca $y_p=u_1y_1+u_2y_2$ con $u_1,u_2$ funciones, imponiendo además $u_1'y_1+u_2'y_2=0$. Entonces $y_p'=u_1y_1'+u_2y_2'$ y $y_p''=u_1y_1''+u_2y_2''+u_1'y_1'+u_2'y_2'$. Al sustituir, los términos con $u_1$ y $u_2$ forman $u_1(y_1''+py_1'+qy_1)+u_2(y_2''+py_2'+qy_2)=0$, y queda $y_p''+py_p'+qy_p=u_1'y_1'+u_2'y_2'$. Basta entonces elegir $u_1',u_2'$ con

$$
u_1'y_1+u_2'y_2=0,\qquad u_1'y_1'+u_2'y_2'=g.
$$

El determinante de este sistema es $W\ne0$, así que por Cramer $u_1'=-y_2g/W$ y $u_2'=y_1g/W$ (funciones continuas). Se integran, y con esas $u_i$ las dos igualdades valen, de modo que $y_p''+py_p'+qy_p=g$. $\blacksquare$

∎

Dentro de una sola integral, $y_p(x)=\int_{x_0}^{x}\frac{y_1(s)y_2(x)-y_1(x)y_2(s)}{W(s)}\,g(s)\,ds$. Con coeficientes constantes el núcleo solo depende de $x-s$: es una **convolución** (*convolution*), que el [capítulo 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) estudia. Para orden $n$ el sistema para las $u_i'$ tiene $n$ ecuaciones y se resuelve igual con el wronskiano.

**Ejemplo 5.9** ($y''+y=\sec x$). En $(-\pi/2,\pi/2)$, $g=\sec x$ no es de la familia de los coeficientes indeterminados. Con $y_1=\cos x$, $y_2=\operatorname{sen}x$, $W=1$: $u_1'=-\operatorname{sen}x\sec x=-\tan x$, $u_1=\ln\cos x$; $u_2'=\cos x\sec x=1$, $u_2=x$. Así $y_p=\cos x\,\ln\cos x+x\operatorname{sen}x$.

*Diagrama: **Elegir el método.** Si los coeficientes son constantes y $g$ es suma de productos de polinomio, exponencial y seno o coseno, coeficientes indeterminados (álgebra, rápido). En cualquier otro caso, variación de parámetros (integrales, general): también sirve cuando los coeficientes varían, si se conoce una base de la homogénea.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-5))

## La ecuación de Cauchy-Euler

> **Imagínalo así.** Una escala logarítmica, como la de los terremotos o los decibeles: avanzar un paso es multiplicar, no sumar. En la ecuación de Cauchy-Euler cada término tiene tantas potencias de $x$ como derivadas, y por eso sube o baja a escala; al medir con $t=\ln x$ la escala se vuelve ordinaria y los coeficientes dejan de variar.

**Definición 5.10** (ecuación de Cauchy-Euler). Para $x>0$, $a,b$ reales, $x^2y''+a\,xy'+b\,y=0$ es la **ecuación de Cauchy-Euler** (*Cauchy-Euler* o *equidimensional equation*). Su **polinomio indicial** (*indicial polynomial*) es $r^2+(a-1)r+b$.

**Teorema 5.11** (Cauchy-Euler se vuelve de coeficientes constantes). Con $x=e^t$ y $u(t)=y(e^t)$, la ecuación equivale a $u''+(a-1)u'+bu=0$. Si las raíces del polinomio indicial son $r_1\ne r_2$ reales, $y=C_1x^{r_1}+C_2x^{r_2}$; si hay raíz doble $r$, $y=(C_1+C_2\ln x)x^r$; si son $\alpha\pm i\beta$, $y=x^\alpha\big(C_1\cos(\beta\ln x)+C_2\operatorname{sen}(\beta\ln x)\big)$.

**Demostración · [Teorema 5.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-ce-sol).** Por la regla de la cadena, $u'(t)=y'(e^t)\,e^t=xy'$ y $u''(t)=xy'+x^2y''$, es decir, $xy'=u'$ y $x^2y''=u''-u'$. Sustituyendo, $x^2y''+axy'+by=u''+(a-1)u'+bu$. Como $t\mapsto e^t$ es una biyección de $\mathbb R$ en $(0,\infty)$, las soluciones de una ecuación corresponden una a una con las de la otra. Las de coeficientes constantes son las del [Teorema 5.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-raices) en $t$, y se regresa con $e^{rt}=x^r$ y $t=\ln x$. $\blacksquare$

∎

Para $x<0$ se cambia $x$ por $|x|$. El punto $x=0$ es un punto singular, que el [capítulo 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html) trata. La ecuación $x^2y''-3xy'+4y=0$ del [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) tiene $r^2-4r+4=(r-2)^2$ y por tanto las soluciones $x^2$ y $x^2\ln x$ que allí salieron por reducción de orden. Con lado derecho se usa lo mismo: $x^2y''+2xy'-2y=x^3$ pasa a $u''+u'-2u=e^{3t}$, con $P(3)=10$, $u_p=e^{3t}/10$ y $y=C_1x+C_2x^{-2}+x^3/10$.

*Diagrama: **El cambio $x=e^t$.** Izquierda: las soluciones $y=x$ y $y=x^{-2}$ de $x^2y''+2xy'-2y=0$ en la variable $x$. Derecha: las mismas curvas en $t=\ln x$, dos exponenciales $e^t$ y $e^{-2t}$. El punto $x=1$ pasa a $t=0$. Abajo, el polinomio indicial y los tres casos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-6))

> **Laboratorio interactivo: Cauchy-Euler: cambia los coeficientes y mira lado a lado la solución en x y la ecuación de coeficientes constantes que resulta con x = eᵗ**
>
> Elige un ejemplo o mueve $a$ y $b$, y las condiciones en $x=1$. A la izquierda, $y(x)$; a la derecha, la misma curva como función de $t=\ln x$, solución de $u''+(a-1)u'+bu=0$. Las curvas finas son las dos soluciones básicas. Arranca en $a=-3$, $b=4$: raíz doble 2, con $x^2$ y $x^2\ln x$. Con $a=1$, $b=1$ las raíces son $\pm i$ y $y$ oscila en $\ln x$: se junta cerca de $x=0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-lab-2

## El oscilador armónico: resortes y circuitos RLC

Sin amortiguamiento ni fuerza, $my''+ky=0$ se escribe $y''+\omega_0^2y=0$ con $\omega_0=\sqrt{k/m}$, y las raíces $\pm i\omega_0$ dan $y=A\cos(\omega_0t-\varphi)$: un movimiento armónico de **período** $T=2\pi/\omega_0$ que no depende de la amplitud. Con $k=4$ y $m=1$, $\omega_0=2$ rad/s y $T=\pi=3{,}141593$ s. (El péndulo, en cambio, sí cambia su período con la amplitud: lo vio [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/01-que-es-un-sistema-dinamico.html).) ¿A dónde va la energía cuando hay roce?

**Proposición 5.12** (la energía del oscilador). Para $my''+cy'+ky=0$, la energía $E=\tfrac12my'^2+\tfrac12ky^2$ (cinética más elástica, en J) cumple $E'=-c\,y'^2\le0$. Si $c=0$, $E$ es constante.

**Demostración · [Proposición 5.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-energia).** $E'=my'y''+kyy'=y'(my''+ky)=y'(-cy')=-cy'^2$. $\blacksquare$

∎

**El circuito RLC.** Un lazo con una bobina de inductancia $L$ (henrios), una resistencia $R$ (ohmios), un capacitor de capacidad $C$ (faradios) y una fuente $E(t)$ (voltios). Sea $q$ la carga del capacitor (culombios) y $q'$ la corriente (amperios). La ley de voltajes de Kirchhoff (1845) dice que las caídas suman la fuente: $Lq''$ en la bobina, $Rq'$ en la resistencia (ley de Ohm) y $q/C$ en el capacitor.

$$
L\,q''+R\,q'+\frac1C\,q=E(t).\tag{5.3}
$$

Es la [(5.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#eq:ed05-resorte) con otros nombres: la inductancia hace de masa (la corriente se resiste a cambiar), la resistencia de amortiguador y el inverso de la capacidad de rigidez. El circuito **RC** (resistencia y capacitor) del [capítulo 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html) es el caso $L=0$.

**Observación 5.13** (La galería). **El RLC** (entra aquí; el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) usa el RC, y el RLC se resuelve igual con Laplace): $Lq''+Rq'+q/C=E(t)$ con $L=1$ H y $C=0{,}25$ F, de modo que $1/C=4$: es el mismo resorte de la galería con $R$ en lugar de $c$.

*Diagrama: **Una ecuación, dos sistemas.** A la izquierda, el resorte; a la derecha, el circuito en serie con bobina $L$, resistencia $R$, capacitor $C$ y fuente $E(t)$. Abajo, el diccionario: $m\leftrightarrow L$, $c\leftrightarrow R$, $k\leftrightarrow1/C$, $y\leftrightarrow q$, $F\leftrightarrow E$. Lo que se demuestre de uno vale para el otro.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-7))

## Amortiguamiento subcrítico, crítico y sobreamortiguado

> **Imagínalo así.** Una puerta con cierrapuertas hidráulico. Si el aceite deja pasar demasiado, la puerta rebota y oscila antes de cerrar (poco amortiguamiento). Si lo frena demasiado, tarda una eternidad (sobreamortiguada). El ajuste justo la cierra sin rebotar y lo más rápido posible: el amortiguamiento crítico.

Las raíces de $mr^2+cr+k=0$ son $r=\dfrac{-c\pm\sqrt{c^2-4mk}}{2m}$ y el signo de $c^2-4mk$ decide. Con $m=1$, $k=4$ el valor crítico es $c=4$ (en general, $c_{\text{crít}}=2\sqrt{mk}$).

| $c$ | raíces | tipo |
|---|---|---|
| 0 | $\pm2i$ | sin amortiguar |
| 0,5 | $-0{,}25\pm1{,}984313\,i$ | subamortiguado |
| 1 | $-0{,}5\pm1{,}936492\,i$ | subamortiguado |
| 2 | $-1\pm1{,}732051\,i$ | subamortiguado |
| 4 | $-2$ (doble) | crítico |
| 5 | $-1$ y $-4$ | sobreamortiguado |

En el caso **subamortiguado** (*underdamped*, $c<2\sqrt{mk}$), $y=e^{-ct/2m}\big(C_1\cos\omega_dt+C_2\operatorname{sen}\omega_dt\big)$ con la **frecuencia amortiguada** (*damped frequency*) $\omega_d=\sqrt{\omega_0^2-c^2/4m^2}$, menor que $\omega_0$; con $c=1$, $\omega_d=1{,}936492$ y los cruces por cero se repiten cada $\pi/\omega_d$, con **pseudoperíodo** (*quasi-period*) $2\pi/\omega_d=3{,}244623$ s, entre dos envolventes $\pm Ae^{-ct/2m}$. En el **crítico** (*critically damped*), $y=(C_1+C_2t)e^{-ct/2m}$; en el **sobreamortiguado** (*overdamped*), $y=C_1e^{r_1t}+C_2e^{r_2t}$ con $r_1,r_2<0$.

**Proposición 5.14** (qué hace el amortiguamiento). Sea $m,k>0$ y $c>0$. (a) Toda solución de $my''+cy'+ky=0$ tiende a 0. (b) En los casos crítico y sobreamortiguado, una solución no trivial se anula como máximo una vez: no oscila. (c) La rapidez de decaimiento, $\min(-\operatorname{Re}r)$, vale $c/2m$ si $c\le2\sqrt{mk}$ y es menor que $\omega_0=\sqrt{k/m}$ si $c>2\sqrt{mk}$: **el amortiguamiento crítico es el que apaga más rápido**.

**Demostración · [Proposición 5.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-amort).** (a) Si $c^2<4mk$ las raíces tienen parte real $-c/2m<0$. Si $c^2\ge4mk$, $\sqrt{c^2-4mk}<c$, así que ambas raíces son negativas. Como $x^je^{rx}\to0$ cuando $\operatorname{Re}r<0$, toda combinación tiende a 0. (b) $C_1e^{r_1t}+C_2e^{r_2t}=0$ equivale a $e^{(r_1-r_2)t}=-C_2/C_1$, y la exponencial es inyectiva: a lo sumo una solución. Igual con $C_1+C_2t=0$. (c) Con $c\le2\sqrt{mk}$ la parte real es $-c/2m$. Con $c>2\sqrt{mk}$ el decaimiento lento es $\frac{c-\sqrt{D}}{2m}$, $D=c^2-4mk$, y como $(c-\sqrt D)(c+\sqrt D)=4mk$ queda $\frac{2k}{c+\sqrt D}<\frac{2k}{c}<\frac{2k}{2\sqrt{mk}}=\omega_0$. En $c=2\sqrt{mk}$ vale justo $\omega_0$. $\blacksquare$

∎

> **Laboratorio interactivo: Oscilador amortiguado: mueve la masa, la constante del resorte y el amortiguamiento, y mira las raíces del polinomio característico moverse en el plano complejo junto con la solución**
>
> Arranca en el resorte de la galería ($m=1$, $k=4$, $c=1$, $y(0)=1$, $y'(0)=0$): raíces $-0{,}5\pm1{,}936492\,i$. Sube $c$ y mira las dos raíces bajar sobre la circunferencia $|r|=\omega_0$ hasta juntarse en $-2$ (con $c=4$) y separarse por el eje real; con «Poner c crítico» lo ajusta a $2\sqrt{mk}$ para la masa y la rigidez que tengas. Mueve $m$ y $k$ y mira cómo cambian $\omega_0$ y el valor crítico.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-lab-3

*Diagrama: **El lugar de las raíces y las tres respuestas.** Arriba, las raíces al subir $c$ de 0 a 6: nacen en $\pm2i$, recorren la circunferencia de radio 2, se juntan en $-2$ cuando $c=4$ y se separan por el eje real. Abajo, $y(t)$ desde $y(0)=1$, $y'(0)=0$ para $c=1$ (oscila y se apaga), $c=4$ (vuelve sin cruzar, lo más rápido) y $c=5$ (más despacio).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-8))

Con $c>0$ las raíces siempre están en el semiplano izquierdo: es la idea que el [capítulo 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html) convierte en criterio de estabilidad, y la que el [capítulo 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html) dibuja como espirales y nodos. Con $c$ muy grande, una raíz queda lejísimos a la izquierda y la otra casi en 0: la ecuación se vuelve **rígida** (*stiff*), lo que complica a los integradores numéricos.

## Oscilaciones forzadas, batidos y resonancia

> **Imagínalo así.** Un columpio. Si empujas en un ritmo cualquiera, el niño se mueve poco; si empujas justo al ritmo del columpio, cada empujón suma al anterior y el balanceo crece. El roce del aire limita la altura: sin él, no habría límite.

Con fuerza periódica $my''+cy'+ky=F_0\cos\omega t$ (de frecuencia $\omega$), la respuesta se parte en la **transitoria** (*transient*, la de la homogénea, que se apaga) y la **estacionaria** (*steady state*), que queda.

**Teorema 5.15** (respuesta estacionaria y pico de resonancia). Sea $c>0$ y $P(r)=mr^2+cr+k$. (a) $y_p=A(\omega)\cos(\omega t-\delta)$ es solución, con

$$
A(\omega)=\frac{F_0}{\sqrt{(k-m\omega^2)^2+c^2\omega^2}},\qquad \delta=\arg\big(k-m\omega^2+ic\omega\big)\in[0,\pi].
$$

(b) Toda solución se acerca a $y_p$ cuando $t\to\infty$. (c) $A$ tiene un máximo en $\omega>0$ exactamente si $c^2<2mk$, en $\omega_r=\sqrt{\omega_0^2-c^2/2m^2}$, con $A_{\max}=\dfrac{F_0}{c\,\omega_d}$, $\omega_d=\sqrt{\omega_0^2-c^2/4m^2}$.

**Demostración · [Teorema 5.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-estacionaria).** (a) $F_0\cos\omega t=\operatorname{Re}(F_0e^{i\omega t})$. Por la [(5.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#eq:ed05-exp), $z=\dfrac{F_0}{P(i\omega)}e^{i\omega t}$ cumple $P(D)z=F_0e^{i\omega t}$, y $P(i\omega)=k-m\omega^2+ic\omega\ne0$ porque $c>0$. Con $P(i\omega)=\rho e^{i\delta}$, $\rho=\sqrt{(k-m\omega^2)^2+c^2\omega^2}$, resulta $y_p=\operatorname{Re}z=\frac{F_0}{\rho}\cos(\omega t-\delta)$, como $P(D)$ es real. (b) La diferencia entre dos soluciones resuelve la homogénea y tiende a 0 por la [Proposición 5.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-amort). (c) $A$ es máxima donde $D(u)=(k-mu)^2+c^2u$ es mínimo, con $u=\omega^2\ge0$. $D'(u)=-2m(k-mu)+c^2=0$ da $u=\frac km-\frac{c^2}{2m^2}$, y $D''=2m^2>0$ confirma un mínimo; es admisible ($u>0$) justo cuando $c^2<2mk$. Si $c^2\ge2mk$, $D'>0$ para $u\ge0$ y $A$ solo baja. En $u=\omega_r^2$, $k-m\omega_r^2=c^2/2m$ y $D=c^2\big(\tfrac km-\tfrac{c^2}{4m^2}\big)=c^2\omega_d^2$, de modo que $A_{\max}=F_0/(c\,\omega_d)$. $\blacksquare$

∎

Con $m=1$, $k=4$, $F_0=1$: para $c=1$ el pico está en $\omega_r=1{,}870829$ con $A_{\max}=0{,}516398$ (en $\omega=2$ vale $0{,}5$); para $c=0{,}5$, en $1{,}968502$ con $1{,}007905$; para $c=0{,}25$, en $1{,}992172$ con $2{,}003918$. **El pico queda por debajo de $\omega_0$**, se acerca a él y sube sin cota cuando $c\to0$; con $c^2\ge8$ ya no hay pico en $\omega>0$ (el máximo queda en $\omega=0$). La función $A(\omega)/F_0=|1/P(i\omega)|$ es la que el [capítulo 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) llama módulo de la **función de transferencia** (*transfer function*).

*Diagrama: **Curvas de resonancia.** $A(\omega)$ para $c=1$, $0{,}5$ y $0{,}25$. Cuanto menor es el amortiguamiento, más alto y más estrecho es el pico, y más cerca queda de $\omega_0=2$ (a rayas). Los círculos marcan $\omega_r$: siempre a la izquierda de $\omega_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-9))

> **Laboratorio interactivo: Resonancia: barre la frecuencia de la fuerza externa y mira cómo crece la amplitud cerca de la frecuencia natural**
>
> Mueve $\omega$ con el deslizador o los botones. Arriba, la curva $A(\omega)$ con tu frecuencia marcada; abajo, la fuerza (naranja) y la respuesta del resorte desde el reposo (azul), con el transitorio incluido. Arranca con $c=1$, $\omega=1$. Baja $c$ y observa cómo el pico sube y se estrecha, y con $c=0$ y $\omega=2$ la amplitud crece sin cota.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-lab-4

**Sin amortiguamiento: batidos y resonancia pura.** Con $c=0$ la transitoria no se apaga, y el caso $\omega$ cercano a $\omega_0$ trae sorpresas.

**Proposición 5.16** (batidos). La solución de $y''+\omega_0^2y=F_0\cos\omega t$, $y(0)=y'(0)=0$ con $\omega\ne\omega_0$ es

$$
y=\frac{F_0}{\omega_0^2-\omega^2}\big(\cos\omega t-\cos\omega_0t\big)=\frac{2F_0}{\omega_0^2-\omega^2}\operatorname{sen}\frac{(\omega_0-\omega)t}{2}\,\operatorname{sen}\frac{(\omega_0+\omega)t}{2}.
$$

**Demostración · [Proposición 5.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-batidos).** Como $i\omega$ no es raíz de $r^2+\omega_0^2$, el [Teorema 5.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-indeterminados) da $y_p=\frac{F_0}{\omega_0^2-\omega^2}\cos\omega t$. Se le suma $-\frac{F_0}{\omega_0^2-\omega^2}\cos\omega_0t$, que es solución de la homogénea, para que $y(0)=0$; también $y'(0)=0$ porque ambas derivadas se anulan en $0$. La segunda forma es $\cos\alpha-\cos\beta=-2\operatorname{sen}\frac{\alpha+\beta}2\operatorname{sen}\frac{\alpha-\beta}2$. $\blacksquare$

∎

Con $\omega_0=2$, $\omega=1{,}8$, $F_0=1$: $y=\frac{2}{0{,}76}\operatorname{sen}(0{,}1t)\operatorname{sen}(1{,}9t)$. Es una oscilación rápida de frecuencia $1{,}9$ dentro de una **envolvente** (*envelope*) lenta de amplitud máxima $2/0{,}76=2{,}631579$ y período $10\pi=31{,}415927$ s: son los **batidos** (*beats*), lo que se oye cuando dos notas casi iguales suenan juntas.

> **Laboratorio interactivo: Batidos: suma dos frecuencias cercanas y mira la envolvente lenta; acércalas hasta que coincidan y mira el batido volverse un crecimiento lineal**
>
> Con el resorte forzado desde el reposo ($\omega_0=2$), arranca en $\omega=1{,}8$ (la lectura da $2{,}631579$ y $10\pi$). Acerca $\omega$ a 2: la envolvente se hace más alta y más lenta, hasta que en $\omega=2$ es la recta $t/4$. El otro modo suma dos ondas, $\cos\omega_1t+\cos\omega_2t$, y mira que sin resonancia no hay crecimiento.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-lab-5

¿Qué pasa en el límite $\omega=\omega_0$? La amplitud $2F_0/|\omega_0^2-\omega^2|$ se va al infinito y el período de la envolvente, a infinito: el primer lóbulo no termina nunca.

**Proposición 5.17** (resonancia pura). La solución de $y''+\omega_0^2y=F_0\cos\omega_0t$, $y(0)=y'(0)=0$ es $y=\dfrac{F_0}{2\omega_0}\,t\operatorname{sen}\omega_0t$: oscila con amplitud que crece linealmente.

**Demostración · [Proposición 5.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-resonancia-pura).** Aquí $i\omega_0$ es raíz simple de $r^2+\omega_0^2$, y el [Teorema 5.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-indeterminados) pide $s=1$. Directo: $(t\operatorname{sen}\omega_0t)''=2\omega_0\cos\omega_0t-\omega_0^2t\operatorname{sen}\omega_0t$, así que $y''+\omega_0^2y=\frac{F_0}{2\omega_0}\,2\omega_0\cos\omega_0t=F_0\cos\omega_0t$, y $y(0)=0$, $y'(0)=\frac{F_0}{2\omega_0}\big(\operatorname{sen}0+\omega_0\cdot0\big)=0$. (También es el límite de los batidos cuando $\omega\to\omega_0$, por L'Hôpital en $\omega$.) $\blacksquare$

∎

Con $\omega_0=2$ y $F_0=1$, $y=\frac t4\operatorname{sen}2t$.

*Diagrama: **Batidos y resonancia pura.** Arriba, $\omega=1{,}8$: la respuesta (azul) oscila rápido dentro de una envolvente lenta (gris a rayas) de período $10\pi$, con la fuerza en naranja. Abajo, $\omega=\omega_0=2$: la envolvente es la recta $t/4$ y la amplitud crece sin cota.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#05-diagrama-10))

**Observación 5.18** (el puente de Tacoma Narrows). Se cita a menudo el puente de Tacoma Narrows (1940) como ejemplo de resonancia. No lo fue: el viento no empujaba con la frecuencia natural del puente. La explicación aceptada es el **aleteo aeroelástico** (*aeroelastic flutter*): el propio movimiento del tablero cambia la fuerza del viento y la realimenta. La resonancia forzada de este capítulo, en cambio, es real en un columpio o en un circuito sintonizado: $\omega_0=1/\sqrt{LC}$ elige la emisora de una radio.

### Práctica (en la terminal): Resolver el oscilador forzado con SymPy y dibujar la amplitud estacionaria para tres amortiguamientos

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `resonancia.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import sympy as sp
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

# 1. La amplitud estacionaria, con símbolos: se prueba yp = A cos(wt) + B sen(wt)
t, m, c, k, F0, w = sp.symbols("t m c k F0 omega", positive=True)
A, B = sp.symbols("A B")
yp = A * sp.cos(w * t) + B * sp.sin(w * t)
res = sp.expand(m * yp.diff(t, 2) + c * yp.diff(t) + k * yp - F0 * sp.cos(w * t))
sol = sp.solve([res.coeff(sp.cos(w * t)), res.coeff(sp.sin(w * t))], [A, B], dict=True)[0]
amp = sp.simplify(sp.sqrt(sp.simplify(sol[A] ** 2 + sol[B] ** 2)))
print("Amplitud estacionaria:", amp)

# 2. Dos casos concretos con dsolve, desde el reposo (m = 1, k = 4)
y = sp.Function("y")
batido = sp.dsolve(y(t).diff(t, 2) + 4 * y(t) - sp.cos(sp.Rational(9, 5) * t), y(t), ics={y(0): 0, y(t).diff(t).subs(t, 0): 0})
print("Batido (c = 0, w = 1,8):", sp.simplify(batido.rhs))
pura = sp.dsolve(y(t).diff(t, 2) + 4 * y(t) - sp.cos(2 * t), y(t), ics={y(0): 0, y(t).diff(t).subs(t, 0): 0})
print("Resonancia pura (c = 0, w = 2):", sp.simplify(pura.rhs))

# 3. La amplitud contra w para tres amortiguamientos (m = 1, k = 4, F0 = 1)
A_num = sp.lambdify((w, c), amp.subs({m: 1, k: 4, F0: 1}), "numpy")
ws = np.linspace(0.05, 4, 800)
plt.figure(figsize=(7, 4))
for cc in (1, 0.5, 0.25):
    a = A_num(ws, cc)
    plt.plot(ws, a, label=f"c = {cc}")
    print(f"c = {cc}: pico A = {a.max():.6f} en w = {ws[a.argmax()]:.3f}")
plt.axvline(2, color="gray", ls="--")
plt.xlabel("w (rad/s)")
plt.ylabel("amplitud A")
plt.legend()
plt.tight_layout()
plt.savefig("resonancia.png", dpi=120)

# 4. Comprobación numérica: integrar y medir la amplitud al final
s = solve_ivp(lambda t, u: [u[1], -1 * u[1] - 4 * u[0] + np.cos(1 * t)], (0, 60), [0, 0], rtol=1e-10, atol=1e-12, dense_output=True)
tt = np.linspace(50, 60, 2000)
print("c = 1, w = 1: amplitud medida =", round(float(np.abs(s.sol(tt)[0]).max()), 6), "; fórmula =", round(float(A_num(1.0, 1)), 6))
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python resonancia.py
```

En esta máquina imprimió lo siguiente (la amplitud simbólica, el batido, la resonancia pura y los picos sobre una malla de $\omega$) y guardó `resonancia.png`:

```
Amplitud estacionaria: F0*sqrt(1/(c**2*omega**2 + k**2 - 2*k*m*omega**2 + m**2*omega**4))
Batido (c = 0, w = 1,8): 25*cos(9*t/5)/19 - 25*cos(2*t)/19
Resonancia pura (c = 0, w = 2): t*sin(2*t)/4
c = 1: pico A = 0.516395 en w = 1.869
c = 0.5: pico A = 1.007904 en w = 1.968
c = 0.25: pico A = 2.003887 en w = 1.993
c = 1, w = 1: amplitud medida = 0.316227 ; fórmula = 0.316228
```

3. Cambia `cc` en `for cc in (1, 0.5, 0.25)` por `(1, 0.5, 0.25, 0.1)` y vuelve a correr; el pico de $c=0{,}1$ debe quedar muy cerca de $\omega=2$ y alrededor de 5.

**Qué observar:** la amplitud simbólica es la del [Teorema 5.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-estacionaria); el pico se hace más alto y más estrecho al bajar $c$ y queda un poco a la izquierda de $\omega=2$ (los valores de la malla difieren de los exactos $0{,}516398$, $1{,}007905$ y $2{,}003918$ solo por el paso de $\omega$). Con $c=0$ y $\omega=2$, `dsolve` devuelve $\tfrac t4\operatorname{sen}2t$: la amplitud crece sin cota. La medición numérica final coincide con $A(1)=0{,}316228$, el valor que da el laboratorio 4.

> **En la práctica.** **De la ecuación a los programas.** La función $H(s)=1/(ms^2+cs+k)$ es la función de transferencia del oscilador, y la gráfica de $|H(i\omega)|$ es el diagrama de Bode de magnitud que dibuja `python-control` (`control.bode_plot`); un simulador de circuitos como ngspice integra el RLC con los mismos métodos de `scipy.integrate.solve_ivp` (**RK45**, Runge-Kutta de orden 4 y 5, para problemas suaves; **LSODA**, que alterna solo entre un método para rígidos y otro para no rígidos, o Radau si hay rigidez). SymPy resuelve estas ecuaciones con `dsolve` y reconoce los coeficientes indeterminados con `classify_ode`. Los coeficientes constantes también son la base del control **PID** (*proportional-integral-derivative*, proporcional-integral-derivativo) y de los filtros de audio.

## Ejercicios

**Ejercicio 5.1** ★☆☆. Resuelve $y''+4y'+13y=0$ con $y(0)=1$, $y'(0)=0$.

**Pista.** Las raíces de $r^2+4r+13$ son complejas: $\alpha=-2$, $\beta=3$.

**Solución.** $r=-2\pm3i$, así que $y=e^{-2x}(C_1\cos3x+C_2\operatorname{sen}3x)$. $y(0)=C_1=1$ y $y'(0)=-2C_1+3C_2=0$ dan $C_2=\tfrac23$: $y=e^{-2x}\big(\cos3x+\tfrac23\operatorname{sen}3x\big)$.

**Ejercicio 5.2** ★☆☆. Para el resorte de la galería con $c=2$ y $y(0)=1$, $y'(0)=0$, escribe $y(t)$ y da la frecuencia amortiguada.

**Pista.** El polinomio es $r^2+2r+4$.

**Solución.** $r=-1\pm i\sqrt3$ ($\pm1{,}732051\,i$). $y=e^{-t}(C_1\cos\sqrt3t+C_2\operatorname{sen}\sqrt3t)$ con $C_1=1$, $-C_1+\sqrt3C_2=0$, $C_2=1/\sqrt3$. La frecuencia amortiguada es $\omega_d=\sqrt3=1{,}732051$ rad/s.

**Ejercicio 5.3** ★★☆. Halla una solución particular de $y''-y=xe^x$.

**Pista.** $\lambda=1$ es raíz simple de $r^2-1$. Prueba $y_p=x(Ax+B)e^x$ y usa $P(D+1)=D^2+2D$.

**Solución.** Con $w=Ax^2+Bx$, $T(w)=(D^2+2D)w=2A+2(2Ax+B)=4Ax+2A+2B$, que debe ser $x$: $A=\tfrac14$ y $B=-\tfrac14$. Luego $y_p=\tfrac14(x^2-x)e^x$. Con $s=0$ la prueba $(Ax+B)e^x$ habría dado $T(Ax+B)=2A$, una constante, y nunca $x$: ese es el choque.

**Ejercicio 5.4** ★★☆. Resuelve $y''+y=\csc x$ en $(0,\pi)$ por variación de parámetros.

**Pista.** Con $y_1=\cos x$, $y_2=\operatorname{sen}x$, $W=1$.

**Solución.** $u_1'=-y_2g/W=-\operatorname{sen}x\csc x=-1$, $u_1=-x$. $u_2'=y_1g/W=\cos x/\operatorname{sen}x$, $u_2=\ln\operatorname{sen}x$. $y_p=-x\cos x+\operatorname{sen}x\,\ln\operatorname{sen}x$.

**Ejercicio 5.5** ★★☆. Resuelve $x^2y''+xy'+4y=0$ para $x>0$.

**Pista.** Aquí $a=1$, $b=4$: el polinomio indicial es $r^2+4$.

**Solución.** $r=\pm2i$, es decir, $\alpha=0$, $\beta=2$: $y=C_1\cos(2\ln x)+C_2\operatorname{sen}(2\ln x)$. Oscila en $\ln x$, así que se acumula cerca de $x=0$.

**Ejercicio 5.6** ★★☆. Para el resorte de la galería con $c=1$, $F_0=1$ y $\omega=1$, calcula la amplitud y el desfase de la respuesta estacionaria.

**Pista.** $A=1/\sqrt{(4-\omega^2)^2+c^2\omega^2}$ y $\tan\delta=c\omega/(4-\omega^2)$.

**Solución.** $A=1/\sqrt{3^2+1}=1/\sqrt{10}=0{,}316228$ y $\delta=\arctan\tfrac13=0{,}321751$ rad. Es lo que lee el laboratorio 4 al arrancar.

**Ejercicio 5.7** ★★☆. Con $\omega=1{,}9$ y $\omega_0=2$ (sin amortiguamiento, desde el reposo), da la amplitud máxima y el período de la envolvente.

**Pista.** La envolvente es $2F_0/(\omega_0^2-\omega^2)\cdot|\operatorname{sen}((\omega_0-\omega)t/2)|$.

**Solución.** $\omega_0^2-\omega^2=0{,}39$, amplitud $2/0{,}39=5{,}128205$. El factor lento es $\operatorname{sen}(0{,}05t)$ y su valor absoluto se repite cada $\pi/0{,}05=20\pi=62{,}831853$ s: acercar las frecuencias alarga y agranda los batidos.

**Ejercicio 5.8** ★★★. Demuestra que si $a$ no es raíz de $P$, $y_p=e^{ax}/P(a)$ resuelve $P(D)y=e^{ax}$, y que si $a$ es raíz simple, $y_p=xe^{ax}/P'(a)$.

**Pista.** Usa la [(5.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#eq:ed05-exp) y, para el segundo, el [Lema 5.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-desplazo) con $T=P(D+a)=P'(a)D+\dots$.

**Solución.** Primero, por la [(5.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#eq:ed05-exp), $P(D)\big(e^{ax}/P(a)\big)=e^{ax}$. Segundo, $P(D)(xe^{ax})=e^{ax}P(D+a)x$ con $P(D+a)=P(a)+P'(a)D+\cdots$; como $P(a)=0$, $P(D+a)x=P'(a)\cdot1$. Así $P(D)\big(xe^{ax}/P'(a)\big)=e^{ax}$.

**Ejercicio 5.9** ★★★. En un circuito RLC con $L=1$ H, $C=0{,}25$ F, $R=4$ Ω y $E=12$ V constante, con $q(0)=0$ y $q'(0)=0$, halla $q(t)$ y di por qué no oscila.

**Pista.** La ecuación es $q''+4q'+4q=12$. Una particular constante es $q_p=3$.

**Solución.** $r=-2$ doble (es el amortiguamiento crítico $R=2\sqrt{L/C}=4$), $q=3+(C_1+C_2t)e^{-2t}$. $q(0)=0$ da $C_1=-3$; $q'(0)=C_2-2C_1=0$ da $C_2=-6$. $q(t)=3-(3+6t)e^{-2t}$ sube hacia $3$ C sin pasarse ($q<3$ siempre, y $q(1)=1{,}781982$). Por la [Proposición 5.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html#ed05-amort) no oscila.

## Con la IA

### Prompt para la IA: Ponme a prueba: coeficientes indeterminados

```
Dame una ecuación lineal de segundo orden de coeficientes constantes con un lado derecho de la forma polinomio por exponencial por seno o coseno. Yo diré la forma de la solución particular y si hay que multiplicar por x. Corrige cada respuesta y dime el primer paso que falló, sin darme la solución completa.
```

### Prompt para la IA: Revisa mi análisis de un oscilador

```
Voy a escribir las raíces, el tipo de amortiguamiento y el pico de resonancia de un resorte con una masa, una rigidez y un amortiguamiento que tú me des. Señala el primer error (por ejemplo, confundir la frecuencia natural con la amortiguada o con la del pico) sin darme el resultado correcto.
```

## La idea clave

La ecuación diferencial se vuelve un polinomio: con coeficientes constantes la exponencial $e^{rx}$ es la solución de prueba, las raíces del polinomio característico arman toda la solución, y la fuerza se trata con la misma maquinaria. **En coeficientes constantes, todo se reduce a las raíces de un polinomio: $e^{\lambda t}$ es la solución de prueba.**

## Pruébate

### Pruébate

- **¿Qué solución aporta una raíz doble $r$ de $P$?**
  Respuesta: $e^{rx}$ y $xe^{rx}$ (y, de multiplicidad $m$, hasta $x^{m-1}e^{rx}$).
- **¿Qué par de soluciones reales da $r=\alpha\pm i\beta$?**
  Respuesta: $e^{\alpha x}\cos\beta x$ y $e^{\alpha x}\operatorname{sen}\beta x$.
- **¿Cuándo hay que multiplicar la forma de prueba por $x^s$?**
  Respuesta: Cuando $a+ib$ es raíz de $P$ de multiplicidad $s$: la forma ya es solución de la homogénea.
- **¿Qué se obtiene de $x=e^t$ en $x^2y''+axy'+by=0$?**
  Respuesta: $u''+(a-1)u'+bu=0$, de coeficientes constantes.
- **En $my''+cy'+ky=0$, ¿qué decide si hay oscilación?**
  Respuesta: El signo de $c^2-4mk$: oscila si es negativo.
- **¿Dónde está el pico de resonancia de un resorte con $c>0$?**
  Respuesta: En $\omega_r=\sqrt{\omega_0^2-c^2/2m^2}$, por debajo de $\omega_0$, y solo si $c^2<2mk$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el factor de calidad $Q$ de un oscilador y cómo se relaciona con el ancho del pico de resonancia?
   Pista: busca «Q factor» y «resonance bandwidth».
2. ¿Cómo se mide el factor de calidad $Q$ de un circuito RLC real, y qué relación tiene con $R$, $L$ y $C$?
   Pista: busca «RLC circuit Q factor bandwidth».
3. ¿Qué es un diagrama de Bode y qué dice sobre la respuesta de un oscilador a cada frecuencia?
   Pista: busca «Bode plot second-order system».
4. ¿Por qué un integrador explícito necesita pasos muy chicos cuando una raíz está lejísimos a la izquierda, aunque la solución sea suave?
   Pista: busca «stiffness explicit Euler stability region».
5. ¿Qué cambia si el resorte no cumple la ley de Hooke, por ejemplo con un término $kx^3$ (oscilador de Duffing)?
   Pista: busca «Duffing oscillator».

## Para saber más

### Para saber más

- [Harmonic oscillator](https://en.wikipedia.org/wiki/Harmonic_oscillator) · el oscilador amortiguado y forzado, con los tres regímenes, en inglés
- [RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit) · el circuito de este capítulo y su frecuencia de resonancia, en inglés
- [Resonance](https://en.wikipedia.org/wiki/Resonance) · la resonancia en mecánica, circuitos y otros campos, en inglés
- [Cauchy–Euler equation](https://en.wikipedia.org/wiki/Cauchy%E2%80%93Euler_equation) · la ecuación equidimensional y sus tres casos, en inglés
- [Variation of parameters](https://en.wikipedia.org/wiki/Variation_of_parameters) · el método de Lagrange con ejemplos, en inglés
- [Tacoma Narrows Bridge (1940)](https://en.wikipedia.org/wiki/Tacoma_Narrows_Bridge_%281940%29) · la historia del colapso y la explicación por aleteo, en inglés
- [SymPy: solucionadores de ecuaciones diferenciales](https://docs.sympy.org/latest/modules/solvers/ode.html) · dsolve, classify_ode y los métodos que reconoce, en inglés
- [python-control](https://python-control.readthedocs.io/) · funciones de transferencia y diagramas de Bode en Python, en inglés

---

# La transformada de Laplace

*Un resorte al que alguien empuja durante tres segundos y lo suelta, un circuito que se conecta y se desconecta, un martillazo sobre una campana: las fuerzas reales rara vez son suaves. La transformada de Laplace traduce la ecuación diferencial a una ecuación algebraica, donde derivar es multiplicar por s, las condiciones iniciales entran solas y los escalones y los golpes se manejan sin partir el problema en tramos. Este capítulo la define, demuestra sus propiedades, la invierte con fracciones parciales, introduce el escalón de Heaviside y la delta de Dirac, y llega a la convolución y la función de transferencia.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un resorte con una masa de 1 kg descansa quieto. Alguien lo empuja con una fuerza de 1 N justo entre el segundo 1 y el segundo 4, y después suelta. ¿Cómo se mueve? La ecuación es la del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), $y''+y'+4y=F(t)$, pero ahora $F$ vale $0$, después $1$ y otra vez $0$. Con coeficientes indeterminados habría que resolver en tres tramos y pegar las soluciones a mano en cada salto.

**Observación 6.1** (La galería). **El resorte** $y''+cy'+4y=F_0\cos\omega t$ (entró en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), con $c=1$ como ejemplo subamortiguado) vuelve aquí con otras fuerzas: escalones, pulsos y golpes. **El circuito RLC** (*resistor-inductor-capacitor*: resistencia, bobina y capacitor) $Lq''+Rq'+q/C=E(t)$ con $L=1$ H y $C=0{,}25$ F es el mismo resorte con $R$ en el lugar de $c$.

*Diagrama: **El problema que resuelve este capítulo.** A la izquierda, el resorte de la galería con la fuerza $F(t)$ sobre la masa. A la derecha, arriba, la entrada: un pulso que vale $1$ entre $t=1$ y $t=4$. Abajo, la respuesta $y(t)$ que sale de $y''+y'+4y=F(t)$ desde el reposo: oscila, se amortigua y vuelve a $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-1))

> **Imagínalo así.** Piensa en los **logaritmos**. Multiplicar números grandes a mano es penoso; la regla de cálculo lo evitaba traduciendo cada número a su logaritmo, donde multiplicar es sumar, y traduciendo de vuelta al final. La transformada de Laplace hace lo mismo con las ecuaciones: traduce la función $y(t)$ a otra función $Y(s)$, donde **derivar es multiplicar por $s$**; allí se resuelve con álgebra y se traduce de vuelta.

El método nació en la práctica. En los años 1890 Oliver Heaviside resolvió problemas de telegrafía y de circuitos tratando la derivada como un número, con un «cálculo operacional» que funcionaba pero que los matemáticos no aceptaban sin justificación. La integral que lo justifica ya aparecía en los trabajos de Laplace sobre probabilidad, y por eso la transformada lleva su nombre.

Se supone la [integral impropia](https://aaramirez.github.io/mate-calculo/12-integrales-impropias.html) del curso de Cálculo y las técnicas de [integración y fracciones parciales](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html).

## Funciones seccionalmente continuas y de orden exponencial

Una fuerza que se enciende de golpe tiene un salto. La transformada se define con una integral, así que hace falta que la función se pueda integrar y que no crezca más rápido de lo que la integral soporta. Esas son las dos condiciones.

**Definición 6.2** (seccionalmente continua). Una función $f:[0,\infty)\to\mathbb R$ es **seccionalmente continua** (*piecewise continuous*) si en cada intervalo $[0,T]$ tiene a lo sumo un número finito de discontinuidades y en cada una existen, finitos, los límites por la izquierda y por la derecha.

**Definición 6.3** (orden exponencial). Una función $f$ es de **orden exponencial** (*of exponential order*) si existen constantes $M>0$ y $c$ tales que $\lvert f(t)\rvert\le Me^{ct}$ para todo $t\ge0$.

Si la cota vale solo desde cierto $T$, también vale desde $0$: una función seccionalmente continua está acotada en $[0,T]$, y basta agrandar $M$. Pertenecen a esta clase los polinomios (de $e^{ct}\ge(ct)^n/n!$ sale $t^n\le (n!/c^n)\,e^{ct}$ para cada $c>0$), $\operatorname{sen}\omega t$, $\cos\omega t$, $e^{at}$ y las sumas y productos de ellas (con $c=c_1+c_2$ en un producto). Los saltos finitos de una fuerza que se enciende y se apaga son lo que admite la primera condición.

Los contraejemplos importan. La función $1/t$ no es seccionalmente continua: se va al infinito en $t=0$. Y $e^{t^2}$ no es de orden exponencial: $e^{t^2}/e^{ct}=e^{t^2-ct}\to\infty$ para cualquier $c$, así que supera a toda exponencial.

*Diagrama: **Las dos condiciones.** Arriba a la izquierda, una función con saltos finitos (círculo lleno: el valor que toma la función; hueco: el que no toma). Arriba a la derecha, $1/t$, que no cumple la primera. Abajo, $t^2$ queda siempre bajo $e^{t}$ y $e^{t^2}$ termina por pasar por encima de cualquier $e^{ct}$, aquí $5e^{2t}$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-2))

## Definición, transformadas elementales y existencia

**Definición 6.4** (transformada de Laplace). La **transformada de Laplace** (*Laplace transform*) de $f$ es la función

$$
\mathcal L\{f\}(s)=F(s)=\int_0^\infty e^{-st}f(t)\,dt,\tag{6.1}
$$

definida para los valores de $s$ donde la integral converge. Se escribe $\mathcal L\{f\}$ o con la mayúscula, $F$.

La integral pesa $f$ con una exponencial que decae: si $s$ es grande, solo cuentan los primeros instantes. Para que converja hay que ganarle a $f$ con un $s$ suficientemente grande. Eso lo garantiza el teorema.

**Teorema 6.5** (existencia de la transformada). Si $f$ es seccionalmente continua y $\lvert f(t)\rvert\le Me^{ct}$, entonces $\mathcal L\{f\}(s)$ existe para todo $s>c$, y cumple $\lvert F(s)\rvert\le \dfrac{M}{s-c}$. En particular, $F(s)\to0$ cuando $s\to\infty$.

**Demostración · [Teorema 6.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-existencia).** *Idea:* la exponencial $e^{-st}$ aplasta a $f$ cuando $s>c$.

Sea $s>c$. En cada $[0,T]$ la función $e^{-st}f(t)$ es seccionalmente continua, luego integrable. Además $\lvert e^{-st}f(t)\rvert\le Me^{-(s-c)t}$, y

$$
\int_0^T\lvert e^{-st}f(t)\rvert\,dt\le M\int_0^Te^{-(s-c)t}\,dt\le\frac M{s-c}\qquad\text{para todo }T.
$$

Una integral impropia de una función cuyo valor absoluto tiene integrales acotadas converge (absolutamente), y su valor satisface la misma cota. Como $M/(s-c)\to0$ al crecer $s$, $F(s)\to0$. $\blacksquare$

∎

La condición es suficiente, no necesaria: $f(t)=1/\sqrt t$ no es seccionalmente continua y tiene transformada $\sqrt{\pi/s}$. En cambio, para $1/t$ y para $e^{t^2}$ la integral diverge para todo $s$. El laboratorio muestra la integral como un área.

> **Laboratorio interactivo: ¿Existe la transformada? Elige $f(t)$ y un $s$ real y mira el área bajo $e^{-st}f(t)$**
>
> Elige una función y mueve $s$ y el tope $T$. La gráfica de arriba es lo que se integra; la de abajo, el área acumulada de $0$ a $t$, que se estabiliza en $F(s)$ si la transformada existe y sube sin tope si no. Arranca con $f=e^{2t}$ y $s=3$, donde $F(3)=1$. Baja $s$ por debajo de $2$ y mira cómo se dispara; después elige $e^{t^2}$ y mira que ningún $s$ la hace finita.
>
> Prueba con e^(2t): con s = 3 el área se estabiliza; baja s por debajo de 2 y se dispara. Después elige e^(t²) y mueve s hasta donde quieras.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-lab-1

Las transformadas básicas salen de la definición.

**Proposición 6.6** (transformadas elementales). Para $n=0,1,2,\dots$ y $\omega$ real:

$$
\mathcal L\{1\}=\frac1s,\quad \mathcal L\{e^{at}\}=\frac1{s-a},\quad \mathcal L\{t^n\}=\frac{n!}{s^{n+1}},\quad \mathcal L\{\operatorname{sen}\omega t\}=\frac{\omega}{s^2+\omega^2},\quad \mathcal L\{\cos\omega t\}=\frac{s}{s^2+\omega^2},
$$

válidas para $s>a$ en la segunda y $s>0$ en las demás.

**Demostración · [Proposición 6.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-elementales).** Para $e^{at}$: $\int_0^\infty e^{-(s-a)t}dt=\dfrac1{s-a}$ si $s>a$; con $a=0$ queda $\mathcal L\{1\}$. Para $t^n$, integrando por partes (el término $-t^ne^{-st}/s$ vale $0$ en $0$ y en $\infty$), $\mathcal L\{t^n\}=\dfrac ns\mathcal L\{t^{n-1}\}$, y por inducción $\mathcal L\{t^n\}=\dfrac{n!}{s^{n+1}}$. Para el seno y el coseno, el mismo cálculo de la exponencial con $a=i\omega$ (es válido porque $\lvert e^{i\omega t}\rvert=1$) da $\mathcal L\{e^{i\omega t}\}=\dfrac1{s-i\omega}=\dfrac{s+i\omega}{s^2+\omega^2}$; la parte real es la del coseno y la imaginaria, la del seno. $\blacksquare$

∎

*Diagrama: **Dónde converge.** En el plano complejo de $s$, $e^{2t}$ tiene transformada $1/(s-2)$: un polo ($\times$) en $s=2$ y convergencia a la derecha de la recta $\operatorname{Re}s=2$. $\operatorname{sen}3t$ tiene polos en $\pm3i$ y converge para $\operatorname{Re}s>0$. La región queda a la derecha de todos los polos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-3))

## Propiedades: linealidad, traslaciones, derivadas e integrales

Con la definición sola habría que integrar cada vez. Las propiedades convierten operaciones sobre $f$ en operaciones sobre $F$.

**Proposición 6.7** (linealidad). Si $f$ y $g$ tienen transformada, $\mathcal L\{\alpha f+\beta g\}=\alpha F+\beta G$ para $s$ mayor que ambos $c$.

Es la linealidad de la integral. Sigue la **primera traslación** (*first shifting theorem*), que multiplicar por una exponencial desplaza $s$.

**Teorema 6.8** (traslación en s). Si $\mathcal L\{f\}(s)=F(s)$ para $s>c$, entonces $\mathcal L\{e^{at}f(t)\}(s)=F(s-a)$ para $s>c+a$.

**Demostración · [Teorema 6.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-tras-s).** $\int_0^\infty e^{-st}e^{at}f(t)\,dt=\int_0^\infty e^{-(s-a)t}f(t)\,dt=F(s-a)$. $\blacksquare$

∎

Por ejemplo, $\mathcal L\{e^{-t}\cos2t\}=\dfrac{s+1}{(s+1)^2+4}$ y $\mathcal L\{te^{3t}\}=\dfrac1{(s-3)^2}$. La propiedad central es la de la derivada.

**Teorema 6.9** (transformada de la derivada). Sea $f$ continua en $[0,\infty)$ y de orden exponencial ($\lvert f\rvert\le Me^{ct}$), con $f'$ seccionalmente continua. Entonces, para $s>c$,

$$
\mathcal L\{f'\}(s)=sF(s)-f(0).\tag{6.2}
$$

**Demostración · [Teorema 6.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-derivada).** *Idea:* integrar por partes; el valor $f(0)$ sale del extremo inferior.

Sea $0<T$ y sean $t_1<\dots<t_k$ las discontinuidades de $f'$ en $[0,T]$. En cada subintervalo, $\int e^{-st}f'dt=[e^{-st}f]-\int(-s)e^{-st}f\,dt$. Como $f$ es continua, los términos de frontera de intervalos vecinos se cancelan al sumar, y queda

$$
\int_0^Te^{-st}f'(t)\,dt=e^{-sT}f(T)-f(0)+s\int_0^Te^{-st}f(t)\,dt.
$$

Pero $\lvert e^{-sT}f(T)\rvert\le Me^{-(s-c)T}\to0$ cuando $T\to\infty$. Al pasar al límite, $\mathcal L\{f'\}=-f(0)+sF(s)$. $\blacksquare$

∎

Aplicada dos veces (y por inducción), da las derivadas de cualquier orden, con las condiciones iniciales dentro.

**Corolario 6.10** (derivadas de orden superior). Si $f,\dots,f^{(n-1)}$ son continuas y de orden exponencial y $f^{(n)}$ es seccionalmente continua,

$$
\mathcal L\{f^{(n)}\}=s^nF(s)-s^{n-1}f(0)-s^{n-2}f'(0)-\dots-f^{(n-1)}(0).\tag{6.3}
$$

En particular, $\mathcal L\{f''\}=s^2F-sf(0)-f'(0)$.

**Demostración · [Corolario 6.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-derivada-n).** Se aplica [(6.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-derivada) a $f^{(n-1)}$: $\mathcal L\{f^{(n)}\}=s\,\mathcal L\{f^{(n-1)}\}-f^{(n-1)}(0)$. Por inducción, $\mathcal L\{f^{(n-1)}\}=s^{n-1}F-\dots-f^{(n-2)}(0)$, y multiplicar por $s$ y restar $f^{(n-1)}(0)$ da la fórmula. $\blacksquare$

∎

**Proposición 6.11** (transformada de la integral). Si $f$ es seccionalmente continua y de orden exponencial, $\mathcal L\Big\{\displaystyle\int_0^tf(\tau)\,d\tau\Big\}=\dfrac{F(s)}s$ para $s>\max(c,0)$.

**Demostración · [Proposición 6.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-integral).** Sea $g(t)=\int_0^tf$. Es continua, $g(0)=0$, $g'=f$ salvo en los saltos de $f$, y es de orden exponencial (si $c>0$, $\lvert g\rvert\le(M/c)e^{ct}$; si $c\le0$, está acotada por $Mt$ y esa función es de orden exponencial). Por [(6.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-derivada), $F=\mathcal L\{g'\}=sG-0$. $\blacksquare$

∎

Hay una más, que no se demuestra por entero: derivar $F$ respecto de $s$ baja un factor $-t$ de la integral, $\mathcal L\{tf(t)\}=-F'(s)$. Se justifica derivando bajo el signo de integral, lo que se puede hacer porque $te^{-st}f(t)$ tiene una cota integrable para $s>c$.

Falta la **segunda traslación** (*second shifting theorem*), la que mueve $f$ en el tiempo. Para escribirla se necesita el escalón $u(t-a)$, que vale $0$ antes de $a$ y $1$ desde $a$ (la sección 5 lo estudia con detalle).

**Teorema 6.12** (traslación en t). Si $F=\mathcal L\{f\}$ y $a\ge0$, entonces

$$
\mathcal L\{u(t-a)\,f(t-a)\}(s)=e^{-as}F(s).\tag{6.4}
$$

**Demostración · [Teorema 6.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-tras-t).** La función vale $0$ para $t<a$, así que $\int_0^\infty e^{-st}u(t-a)f(t-a)\,dt=\int_a^\infty e^{-st}f(t-a)\,dt$. Con $\tau=t-a$ queda $\int_0^\infty e^{-s(\tau+a)}f(\tau)\,d\tau=e^{-as}F(s)$. $\blacksquare$

∎

Ojo con la trampa: la fórmula [(6.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-tras-t) pide que la función esté **corrida entera**, $f(t-a)$. Para $u(t-a)\,f(t)$ hay que reescribir primero $f(t)$ como una función de $t-a$.

**Ejemplo 6.13** (el coseno que se enciende en π). Sea $f=\cos$ y $a=\pi$. Corrida entera, $\cos(t-\pi)=-\cos t$, así que $\mathcal L\{u(t-\pi)\cos(t-\pi)\}=e^{-\pi s}\dfrac{s}{s^2+1}$. Pero $u(t-\pi)\cos t=-u(t-\pi)\cos(t-\pi)$, y por linealidad su transformada es $-e^{-\pi s}\dfrac s{s^2+1}$: el signo cambia, porque la función que se enciende empieza en $-1$ y la corrida empieza en $+1$.

*Diagrama: **La trampa de la traslación.** Arriba, $\cos(t-\pi)\,u(t-\pi)$: el coseno corrido, que arranca en $+1$. Abajo, $\cos t\,u(t-\pi)$: el mismo coseno solo encendido, que arranca en $-1$. Las transformadas difieren en el signo. A guiones, $\cos t$ completo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-4))

Con esto se arma la tabla de trabajo del capítulo.

| En $t$ | En $s$ |
|---|---|
| $f'(t)$ | $sF(s)-f(0)$ |
| $f''(t)$ | $s^2F(s)-sf(0)-f'(0)$ |
| $\int_0^tf(\tau)\,d\tau$ | $F(s)/s$ |
| $e^{at}f(t)$ | $F(s-a)$ |
| $u(t-a)\,f(t-a)$ | $e^{-as}F(s)$ |
| $t\,f(t)$ | $-F'(s)$ |
| $(f*g)(t)$ (sección 6) | $F(s)\,G(s)$ |

## La transformada inversa y las fracciones parciales

Resolver en $s$ solo sirve si se puede volver. Dada $F$, ¿qué $f$ la produce?

**Teorema 6.14** (unicidad (Lerch)). Si $f$ y $g$ son continuas en $[0,\infty)$, de orden exponencial, y tienen la misma transformada para todo $s$ grande, entonces $f=g$. Para funciones seccionalmente continuas, coinciden salvo en los puntos de salto.

Se enuncia sin demostración. Gracias a él la **transformada inversa** (*inverse transform*) $\mathcal L^{-1}\{F\}$ está bien definida y es lineal: se lee la tabla al revés. La fórmula de inversión general es una integral en el plano complejo que se calcula con residuos, y se estudia en [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/10-teorema-de-los-residuos.html). Aquí alcanza con la tabla y con una herramienta algebraica: las fracciones parciales.

Las transformadas que salen de una ecuación de coeficientes constantes son cocientes de polinomios $P(s)/Q(s)$ con grado de $P$ menor que el de $Q$. Las raíces de $Q$ son los **polos** (*poles*) de la función. Para invertirlas se usan las **fracciones parciales** (*partial fractions*), y un teorema de álgebra dice cómo descomponer.

**Teorema 6.15** (fracciones parciales). Sea $P/Q$ con coeficientes reales y $\operatorname{gr}P<\operatorname{gr}Q$. Si $Q$ se factoriza en factores lineales $(s-r)^m$ y cuadráticos irreducibles $(s^2+bs+c)^m$, entonces $P/Q$ es, de manera única, una suma de términos $\dfrac{A_k}{(s-r)^k}$ ($k=1,\dots,m$) por cada factor lineal y $\dfrac{B_ks+C_k}{(s^2+bs+c)^k}$ por cada factor cuadrático.

Se enuncia sin demostración (es de Álgebra y de las técnicas de integración). Para un factor lineal simple hay un atajo: se multiplica por $(s-r)$ y se hace $s\to r$, de modo que $A=\lim_{s\to r}(s-r)F(s)$. Cada término tiene una inversa conocida.

*Diagrama: **Qué escribir y a qué vuelve.** Un factor lineal $(s-r)$ aporta $A/(s-r)\to Ae^{rt}$. Repetido $m$ veces aporta $A_k/(s-r)^k\to A_k\,t^{k-1}e^{rt}/(k-1)!$. Un cuadrático $(s+\alpha)^2+\beta^2$ aporta $(Bs+C)/((s+\alpha)^2+\beta^2)\to e^{-\alpha t}[B\cos\beta t+\tfrac{C-\alpha B}{\beta}\operatorname{sen}\beta t]$. Las tres inversas salen de la tabla y de la primera traslación.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-5))

**Ejemplo 6.16** (tres descomposiciones). **(a)** $\dfrac1{s(s^2+4)}=\dfrac As+\dfrac{Bs+C}{s^2+4}$. Al igualar numeradores, $1=A(s^2+4)+(Bs+C)s$: $A=\tfrac14$, $B=-\tfrac14$, $C=0$. Entonces $f(t)=\tfrac14-\tfrac14\cos2t=\tfrac14(1-\cos2t)$.

**(b)** $\dfrac{s+3}{(s+1)(s+2)}=\dfrac2{s+1}-\dfrac1{s+2}$ (por el atajo: $A=\frac{-1+3}{1}=2$, $B=\frac{-2+3}{-1}=-1$), de donde $f(t)=2e^{-t}-e^{-2t}$.

**(c)** $\dfrac1{s^2+s+4}$ no se factoriza en reales: se completa el cuadrado, $s^2+s+4=(s+\tfrac12)^2+\tfrac{15}4$. Con $\beta=\sqrt{15}/2=1{,}936492$, $f(t)=\dfrac1\beta e^{-t/2}\operatorname{sen}\beta t=0{,}516398\,e^{-t/2}\operatorname{sen}1{,}936492\,t$. Es la respuesta del resorte de la galería a un golpe, y vuelve en la sección 6.

> **Laboratorio interactivo: Fracciones parciales: elige un cociente y mira la descomposición paso a paso, con la transformada inversa de cada término**
>
> Elige uno de los cocientes del menú. La página factoriza el denominador, escribe la forma de la descomposición, resuelve los coeficientes igualando numeradores, invierte cada término y dibuja $f(t)$ junto a los polos de $F$ en el plano $s$. La última línea comprueba que la transformada numérica de $f$ da el mismo valor que el cociente. Con $1/(s^2+cs+4)$ (el resorte de la galería, $c=1$ al arrancar) mueve $c$ y mira los polos pasar de un par complejo a una raíz doble en $-2$ (cuando $c=4$) y de ahí a dos reales separados.
>
> Elige un cociente y mira los pasos. Con el resorte, mueve c: por debajo de 4 los polos son un par complejo (oscila), en c = 4 chocan en −2 (raíz doble, aparece t·e^(−2t)) y por encima se separan sobre el eje real.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-lab-2

Los polos de $F$ dicen cómo se comporta $f$ sin invertir nada.

**Proposición 6.17** (los polos mandan). Sea $F=P/Q$ como antes. Si todos los polos (raíces de $Q$) tienen parte real negativa, entonces $f(t)\to0$, y lo hace como una exponencial.

**Demostración · [Proposición 6.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-polos).** Por [Teorema 6.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-parciales), $f$ es una suma finita de términos $t^{k-1}e^{rt}$ (con $r$ un polo real) y $t^{k-1}e^{-\alpha t}\cos\beta t$ o $t^{k-1}e^{-\alpha t}\operatorname{sen}\beta t$ (con polos $-\alpha\pm i\beta$). Cada uno mide a lo sumo $t^{k-1}e^{(\operatorname{Re}p)t}$, con $p$ el polo. Si $\operatorname{Re}p<0$, ese producto tiende a $0$ para cualquier $k$, porque la exponencial gana a la potencia. Una suma finita de términos que tienden a $0$ tiende a $0$. $\blacksquare$

∎

Al revés, un polo con parte real positiva hace crecer a $f$ sin cota; un polo imaginario puro simple da una oscilación de amplitud constante, y uno doble, una amplitud que crece como $t$. Se ve en el laboratorio y en la figura siguiente.

*Diagrama: **Un polo, una señal.** Cuatro casos con su plano $s$ ($\times$ en los polos; sombreado el semiplano izquierdo) y su $f(t)$: un polo real negativo da una exponencial que decae, uno positivo una que crece, un par $-1\pm3i$ una oscilación que se apaga y un par $\pm3i$ una oscilación que no se apaga.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-6))

## La función de Heaviside y la delta de Dirac

**Definición 6.18** (función de Heaviside). La **función escalón de Heaviside** (*step function*, *Heaviside function*) es $u(t-a)=0$ si $t<a$ y $u(t-a)=1$ si $t\ge a$.

**Proposición 6.19** (transformada del escalón). Para $a\ge0$ y $s>0$, $\mathcal L\{u(t-a)\}=\dfrac{e^{-as}}s$.

**Demostración · [Proposición 6.19](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-laplace-u).** $\int_0^\infty e^{-st}u(t-a)\,dt=\int_a^\infty e^{-st}dt=\dfrac{e^{-as}}s$. (También es [(6.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-tras-t) con $f=1$.) $\blacksquare$

∎

El escalón sirve para escribir una función por tramos con una sola fórmula. Si $f$ es $f_1$ antes de $a$ y $f_2$ desde $a$, entonces $f=f_1+(f_2-f_1)\,u(t-a)$. Un pulso entre $a$ y $b$ es $u(t-a)-u(t-b)$, con transformada $(e^{-as}-e^{-bs})/s$. La función que sube como $t$ hasta $1$ y se queda en $1$ es $t-(t-1)\,u(t-1)$, y su transformada es $\dfrac1{s^2}-\dfrac{e^{-s}}{s^2}$, porque $(t-1)u(t-1)$ es la función $t$ corrida entera.

> **Laboratorio interactivo: Entradas por tramos: dibuja una fuerza que se enciende y se apaga, y mira la respuesta del oscilador con su transformada al lado**
>
> Elige la fuerza (escalón, pulso, rampa, dos pulsos o un seno que se enciende) y mueve cuándo se enciende, su ancho, el amortiguamiento $c$ y la constante $k$ del resorte. Arriba, la entrada; en medio, la respuesta $y(t)$; abajo, los polos de $H(s)=1/(s^2+cs+k)$. La lectura escribe $\mathcal L\{F\}$. Arranca con la galería ($c=1$, $k=4$) y un pulso entre $1$ y $4$. El botón fija el caso $y''+y=u(t-\pi)$, donde $y(2\pi)=2$.
>
> m = 1 kg. Arranca con la galería: c = 1 kg/s y k = 4 N/m (polos −0,5 ± 1,936492 i). Baja c a 0 y mira que la respuesta ya no se apaga; con k = 4, c = 0 y el seno de frecuencia 2, el resorte entra en resonancia.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-lab-3

Un golpe es distinto: es tan corto que no se ve su forma, solo su efecto. Un martillazo da al cuerpo un **impulso** (*impulse*), la integral de la fuerza en el tiempo, que cambia su cantidad de movimiento. Se modela con pulsos de área $1$ cada vez más angostos.

**Definición 6.20** (delta de Dirac). Sea $\delta_\varepsilon(t-a)=\dfrac{u(t-a)-u(t-a-\varepsilon)}{\varepsilon}$, un pulso de ancho $\varepsilon$ y altura $1/\varepsilon$ (área $1$). La **delta de Dirac** (*Dirac delta*) $\delta(t-a)$ es lo que representa el límite de $\delta_\varepsilon$ cuando $\varepsilon\to0$. **No es una función**: ninguna función vale $0$ salvo en un punto y tiene integral $1$. Es una **distribución** (*distribution*, un objeto matemático más general que una función), y se trabaja por sus efectos.

El método de este capítulo solo necesita dos efectos. El primero, su transformada: $\mathcal L\{\delta_\varepsilon(t-a)\}=e^{-as}\dfrac{1-e^{-\varepsilon s}}{\varepsilon s}\to e^{-as}$ cuando $\varepsilon\to0$, así que se define $\mathcal L\{\delta(t-a)\}=e^{-as}$. El segundo, la **propiedad de muestreo** (*sifting property*): la delta *recoge* valores.

**Proposición 6.21** (propiedad de muestreo). Si $g$ es continua, $\displaystyle\int_0^\infty g(t)\,\delta_\varepsilon(t-a)\,dt\to g(a)$ cuando $\varepsilon\to0$. Por eso se escribe $\int g(t)\delta(t-a)\,dt=g(a)$.

**Demostración · [Proposición 6.21](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-criba).** La integral es $\dfrac1\varepsilon\int_a^{a+\varepsilon}g(t)\,dt$, el promedio de $g$ en $[a,a+\varepsilon]$. Por continuidad, para $\varepsilon$ chico $g(t)$ está entre $g(a)-\eta$ y $g(a)+\eta$ en ese intervalo, así que el promedio también. Al ser $\eta$ arbitrario, el límite es $g(a)$. $\blacksquare$

∎

La respuesta a un golpe tiene una lectura cómoda: es lo mismo que soltar el sistema con una velocidad inicial.

**Proposición 6.22** (un golpe es una velocidad inicial). La solución (en el sentido de la transformada) de $my''+by'+ky=\delta(t-a)$, con $y(0)=y'(0)=0$, es $h(t-a)$ (con $h=0$ para tiempos negativos), donde $h$ resuelve $mh''+bh'+kh=0$ con $h(0)=0$ y $h'(0)=1/m$.

**Demostración · [Proposición 6.22](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-golpe).** Transformando, $(ms^2+bs+k)Y=e^{-as}$, así que $Y=e^{-as}H$ con $H=1/(ms^2+bs+k)$. Para $h$, [(6.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-derivada-n) da $(ms^2+bs+k)\mathcal L\{h\}-m\,h'(0)=0$ con $h(0)=0$, o sea $\mathcal L\{h\}=\dfrac{m\,h'(0)}{ms^2+bs+k}=H$ si $h'(0)=1/m$. Por [(6.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-tras-t), $y(t)=u(t-a)\,h(t-a)$. $\blacksquare$

∎

**Ejemplo 6.23** (un golpe al oscilador en t = π). Para $y''+y=\delta(t-\pi)$ desde el reposo, $h=\operatorname{sen}t$, y la solución es $y=\operatorname{sen}(t-\pi)\,u(t-\pi)=-\operatorname{sen}t\;u(t-\pi)$. Con un golpe real de ancho $\varepsilon$ y altura $1/\varepsilon$ en $[\pi,\pi+\varepsilon]$, $y(6)$ vale $0{,}676508$; $0{,}503001$; $0{,}326919$ y $0{,}284212$ para $\varepsilon=1$; $0{,}5$; $0{,}1$ y $0{,}01$, y el límite es $-\operatorname{sen}6=0{,}279415$.

> **Laboratorio interactivo: Un golpe: aplica un impulso de duración cada vez más corta y mira cómo la respuesta se acerca a la de la delta de Dirac**
>
> El oscilador es $y''+cy'+y=F$, y $F$ vale $1/\varepsilon$ entre $\pi$ y $\pi+\varepsilon$ (área $1$). Mueve $\varepsilon$ (escala logarítmica, de $1$ a $0{,}001$) y el amortiguamiento $c$, y mira la respuesta al golpe contra la respuesta a la delta. Los botones fijan $\varepsilon=1$; $0{,}5$; $0{,}1$; $0{,}01$ y $0{,}001$, y la lectura da $y(6)$ en cada caso.
>
> El oscilador es y″ + c·y′ + y = F(t), con F(t) = 1/ε entre π y π + ε. Arranca en el caso de la galería (c = 0). Acorta el golpe: la curva azul se pega a la verde.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-lab-4

*Diagrama: **La delta como límite.** Arriba, pulsos de ancho $1$; $0{,}5$ y $0{,}25$, todos de área $1$, y la flecha vertical que representa $\delta$. Abajo, la respuesta de $y''+y=$ pulso: las tres curvas se acercan a $\operatorname{sen}t$, la respuesta a la delta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-7))

La delta es de Paul Dirac, que la usó en 1927 en la mecánica cuántica con la propiedad de muestreo de arriba. Laurent Schwartz le dio rigor con la teoría de distribuciones a mediados del siglo XX.

## La convolución y la función de transferencia

¿Qué pasa si se multiplican dos transformadas? Sale otra operación entre las funciones.

**Definición 6.24** (convolución). La **convolución** (*convolution*) de $f$ y $g$ es $(f*g)(t)=\displaystyle\int_0^tf(\tau)\,g(t-\tau)\,d\tau$.

En cada $t$ se refleja $g$, se corre hasta $t$, se multiplica por $f$ y se mide el área. Es conmutativa: con $\sigma=t-\tau$, $\int_0^tf(\tau)g(t-\tau)d\tau=\int_0^tf(t-\sigma)g(\sigma)\,d\sigma$. Y convolucionar con $1$ es integrar: $(1*f)(t)=\int_0^tf$.

**Teorema 6.25** (teorema de convolución). Si $f$ y $g$ son seccionalmente continuas y de orden exponencial, para $s$ grande

$$
\mathcal L\{f*g\}(s)=F(s)\,G(s).\tag{6.5}
$$

**Demostración · [Teorema 6.25](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-convolucion).** *Idea:* el producto de dos integrales es una integral doble, y se reordena sobre un triángulo.

Para $s$ grande las dos integrales convergen absolutamente, así que

$$
F(s)G(s)=\int_0^\infty\!\!\int_0^\infty e^{-s(\tau+\sigma)}f(\tau)g(\sigma)\,d\sigma\,d\tau.
$$

En la integral interior, con $\tau$ fijo, se hace $t=\sigma+\tau$: queda $\int_\tau^\infty e^{-st}f(\tau)g(t-\tau)\,dt$. La región de integración es $\{0\le\tau\le t<\infty\}$. Como todo converge absolutamente, el teorema de Fubini permite cambiar el orden y integrar primero en $\tau$ de $0$ a $t$:

$$
F(s)G(s)=\int_0^\infty e^{-st}\Big[\int_0^tf(\tau)g(t-\tau)\,d\tau\Big]dt=\mathcal L\{f*g\}(s).\qquad\blacksquare
$$

∎

**Ejemplo 6.26** (sen * sen). $\mathcal L\{\operatorname{sen}*\operatorname{sen}\}=\dfrac1{(s^2+1)^2}$. Como $\mathcal L\{t\cos t\}=-\dfrac{d}{ds}\dfrac s{s^2+1}=\dfrac{s^2-1}{(s^2+1)^2}$ y $\dfrac1{s^2+1}-\dfrac{s^2-1}{(s^2+1)^2}=\dfrac2{(s^2+1)^2}$, resulta $(\operatorname{sen}*\operatorname{sen})(t)=\dfrac{\operatorname{sen}t-t\cos t}{2}$. En $t=2$ vale $0{,}870796$.

> **Laboratorio interactivo: La convolución: desliza una función reflejada sobre la otra y mira el área del producto construir f * g punto a punto**
>
> Elige un par de funciones y mueve $t$ (o pulsa «Animar»). Arriba, $f(\tau)$, la $g$ reflejada y corrida hasta $t$, y el área de su producto; abajo, $(f*g)(t)$ dibujada hasta el instante actual. La lectura compara el área numérica con la fórmula y escribe $F(s)\,G(s)$. Arranca con $\operatorname{sen}*\operatorname{sen}$.
>
> Desliza t: la gráfica de arriba mide un área y la de abajo la va anotando punto a punto. Con sen * sen, en t = 2 el área es (sen 2 − 2 cos 2)/2 = 0,870796.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-lab-5

*Diagrama: **Convolución en un instante.** Arriba, $f(\tau)=e^{-\tau}$ (azul), $g(2-\tau)=\operatorname{sen}(2-\tau)$ (naranja, a guiones) y el área de su producto entre $0$ y $2$. Abajo, $(e^{-t}*\operatorname{sen})(t)=(e^{-t}+\operatorname{sen}t-\cos t)/2$, con el punto $(2;\,0{,}730390)$ que es esa área.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-8))

El teorema da la pieza que faltaba. Un oscilador $ay''+by'+cy=g(t)$, con condiciones iniciales nulas, se transforma en $(as^2+bs+c)Y=G$.

**Definición 6.27** (función de transferencia). La **función de transferencia** (*transfer function*) del sistema $ay''+by'+cy=g(t)$ es $H(s)=\dfrac{Y(s)}{G(s)}=\dfrac1{as^2+bs+c}$, con condiciones iniciales nulas. Sus polos son las raíces del polinomio característico del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html).

**Teorema 6.28** (la respuesta es una convolución). Sea $h=\mathcal L^{-1}\{H\}$ la **respuesta al impulso** (*impulse response*; por [Proposición 6.22](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-golpe), la respuesta a $\delta$). La solución con condiciones iniciales nulas es $y=h*g$.

**Demostración · [Teorema 6.28](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-duhamel).** $Y=H\,G=\mathcal L\{h\}\,\mathcal L\{g\}=\mathcal L\{h*g\}$ por [(6.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-conv), y por la unicidad de [Teorema 6.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-lerch), $y=h*g$. $\blacksquare$

∎

La lectura física: la entrada $g$ es una suma de golpes diminutos, $g(\tau)\,d\tau$ en cada instante $\tau$; el sistema, lineal, responde a cada uno con $h(t-\tau)\,g(\tau)\,d\tau$, y la respuesta total es la suma de todos. Por eso un sistema lineal queda descrito por una sola función, $h$, o por su transformada $H$.

Para el resorte de la galería, $H(s)=\dfrac1{s^2+s+4}$, con polos $-0{,}5\pm1{,}936492\,i$, y por el ejemplo (c) de la sección 4, $h(t)=0{,}516398\,e^{-t/2}\operatorname{sen}1{,}936492\,t$, con $h(1)=0{,}292500$. Los polos tienen parte real negativa, así que, por [Proposición 6.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-polos), $h\to0$: el sistema olvida los golpes y la respuesta a una entrada que se apaga también se apaga.

*Diagrama: **El resorte como una caja.** La entrada $F(s)$ entra en el bloque $H(s)=1/(s^2+s+4)$ y sale $Y=HF$. En el tiempo, $y=h*F$. A la izquierda, la respuesta al impulso $h(t)$; a la derecha, los polos de $H$ en el semiplano izquierdo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-9))

Esa forma de pensar, un bloque con su $H(s)$, es el idioma de la ingeniería de control. Las bibliotecas como `python-control` y los entornos como MATLAB construyen `TransferFunction` o `tf`, y de $H$ se leen la estabilidad, la **respuesta al escalón** (*step response*) y el **diagrama de Bode** (*Bode plot*: cuánto amplifica el sistema cada frecuencia). Un simulador de circuitos como SPICE (*Simulation Program with Integrated Circuit Emphasis*, programa de simulación con énfasis en circuitos integrados) resuelve el RLC de la galería con el mismo $H$. La estabilidad, vista por los polos, se completa en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html).

## El teorema de solución: problemas de valor inicial de cualquier orden

Ya está todo para resolver un **problema de valor inicial** (PVI, *initial value problem*) con el método completo.

**Teorema 6.29** (el método de Laplace para un PVI). Sea $a_ny^{(n)}+\dots+a_1y'+a_0y=g(t)$ con $g$ seccionalmente continua y de orden exponencial, y $y(0),\dots,y^{(n-1)}(0)$ dados. Si $P(s)=a_ns^n+\dots+a_0$, entonces

$$
Y(s)=\frac{G(s)+Q(s)}{P(s)},\qquad Q(s)=\sum_{j=1}^{n}a_j\sum_{k=0}^{j-1}s^{j-1-k}\,y^{(k)}(0),\tag{6.6}
$$

y la solución es $y=\mathcal L^{-1}\{Y\}$.

**Demostración · [Teorema 6.29](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-solucion).** *Idea:* se transforma la ecuación término a término con el [Corolario 6.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-derivada-n); las condiciones iniciales aparecen en $Q$.

La solución $y$ y sus derivadas son de orden exponencial: por la variación de parámetros del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), $y$ es una combinación de soluciones de la homogénea (de la forma $t^je^{rt}$ por seno o coseno) más $h*g$, y $\lvert h*g\rvert\le\int_0^t\lvert h(t-\tau)\rvert\lvert g(\tau)\rvert\,d\tau$ está acotada por una exponencial. Además $y,\dots,y^{(n-1)}$ son continuas y $y^{(n)}$ es seccionalmente continua. Entonces vale [(6.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-derivada-n) y al transformar,

$$
\sum_{j=0}^na_j\Big[s^jY-\sum_{k=0}^{j-1}s^{j-1-k}y^{(k)}(0)\Big]=G.
$$

Al pasar la suma de condiciones iniciales a la derecha queda $P(s)\,Y=G+Q$, que es [(6.6)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-solucion). Por la unicidad de [Teorema 6.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-lerch), $y=\mathcal L^{-1}\{Y\}$. $\blacksquare$

∎

Para $n=2$ es $Y=\dfrac{G+a_2\,(s\,y(0)+y'(0))+a_1\,y(0)}{a_2s^2+a_1s+a_0}$. La receta tiene seis pasos.

*Diagrama: **Resolver un PVI con Laplace.** Se escribe el problema; se transforma cada término (derivar es multiplicar por $s$ y las condiciones iniciales entran solas); queda una ecuación algebraica en $Y(s)$; se despeja; se descompone en fracciones parciales; y se invierte con la tabla. La flecha de la derecha es el rodeo: resolver directamente en el tiempo, con escalones y golpes, es mucho más difícil.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#06-diagrama-10))

**Ejemplo 6.30** (y'' + y = u(t − π)). Con $y(0)=y'(0)=0$: $(s^2+1)Y=\dfrac{e^{-\pi s}}{s}$. Por fracciones parciales, $\dfrac1{s(s^2+1)}=\dfrac1s-\dfrac s{s^2+1}$, de modo que $Y=e^{-\pi s}\Big(\dfrac1s-\dfrac s{s^2+1}\Big)$. Por [(6.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#eq:ed06-tras-t),

$$
y(t)=u(t-\pi)\big[1-\cos(t-\pi)\big]=(1+\cos t)\,u(t-\pi).
$$

La masa queda en reposo hasta $\pi$ y después oscila alrededor de $1$. En $t=2\pi$, $y=2$. La derivada $y'=-\operatorname{sen}t\,u(t-\pi)$ es continua (vale $0$ en $\pi$) pero tiene un quiebre: la fuerza salta y por eso salta $y''$.

**Ejemplo 6.31** (condiciones iniciales no nulas). Para $y''+3y'+2y=0$ con $y(0)=1$ y $y'(0)=0$: $(s^2+3s+2)Y=s+3$, así que $Y=\dfrac{s+3}{(s+1)(s+2)}$. Es el ejemplo (b) de la sección 4: $y=2e^{-t}-e^{-2t}$. Las condiciones iniciales no se imponen al final: ya están dentro de $Y$.

**Observación 6.32** (La galería). **El circuito RC** ($E=12$ V, $R=1$ kΩ, $C=1$ mF, $RC=1$ s; entró en el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)) vuelve aquí con una entrada que se apaga. **El tanque de salmuera** (entró en el cap. 3) vuelve en los ejercicios.

**Ejemplo 6.33** (el RC con un pulso de 12 V durante 2 segundos). La ecuación $V'+V=E(t)$ con $E=12\,[u(t)-u(t-2)]$ y $V(0)=0$ da $(s+1)\,V=\dfrac{12\,(1-e^{-2s})}{s}$, es decir, $V=12(1-e^{-2s})\Big(\dfrac1s-\dfrac1{s+1}\Big)$. Con la traslación, $V(t)=12(1-e^{-t})$ para $t<2$ y $V(t)=12(1-e^{-t})-12\big(1-e^{-(t-2)}\big)=12(1-e^{-2})\,e^{-(t-2)}$ para $t\ge2$. Los valores son $V(1)=7{,}585447$ V, $V(2)=10{,}375977$ V y $V(3)=3{,}817108$ V: el capacitor se carga y después se descarga por la resistencia.

¿Cuándo conviene este método? Con **coeficientes constantes** y una fuerza con saltos, impulsos o periodicidad, no hay mejor camino. Con coeficientes que dependen de $t$ la transformada convierte $ty''$ en una derivada respecto de $s$, y a veces eso simplifica (la ecuación de Bessel de orden $0$ da así $\mathcal L\{J_0\}=1/\sqrt{s^2+1}$), pero ya no es el método general: para eso están las series de los caps. [7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html) y [8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html). Para sistemas $\mathbf x'=A\mathbf x$, la transformada de $e^{tA}$ es $(sI-A)^{-1}$, que se usa en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html).

### Práctica (en la terminal): Resolver y'' + y = u(t − π) con SymPy y comprobar con solve_ivp

Vas a transformar el escalón con SymPy, invertir $Y(s)$ y comparar con una integración numérica. Trabajas en la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `laplace.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp
from sympy import symbols, Heaviside, laplace_transform, inverse_laplace_transform, pi, lambdify

t, s = symbols("t s", positive=True)
F = laplace_transform(Heaviside(t - pi), t, s, noconds=True)
print("L{u(t-pi)} =", F)
Y = F / (s**2 + 1)
y = inverse_laplace_transform(Y, s, t)
print("y(t) =", y)

# Solución numérica de y'' + y = u(t - pi), y(0) = y'(0) = 0, con paso máximo pequeño
tt = np.linspace(0, 10, 1001)
num = solve_ivp(lambda x, u: [u[1], -u[0] + (1.0 if x >= np.pi else 0.0)], (0, 10), [0, 0],
                t_eval=tt, max_step=0.005, rtol=1e-9, atol=1e-11)
ex = lambdify(t, y, "numpy")(tt)
print("Diferencia máxima entre la exacta y la numérica:", float(np.max(np.abs(ex - num.y[0]))))
print("y(2*pi) exacta:", float(lambdify(t, y, "numpy")(2 * np.pi)))
for x in (np.pi - 0.5, np.pi, np.pi + 0.5):
    k = int(np.argmin(np.abs(tt - x)))
    print(f"y'({tt[k]:.2f}) = {num.y[1][k]:.4f}")

fig, (a, b) = plt.subplots(1, 2, figsize=(10, 3.6))
a.plot(tt, ex, label="exacta (Laplace)")
a.plot(tt, num.y[0], "--", label="numérica")
a.set_title("y(t)")
a.legend()
b.plot(tt, num.y[1])
b.axvline(np.pi, color="0.6", ls=":")
b.set_title("y'(t): quiebre en t = π")
fig.tight_layout()
plt.savefig("laplace.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python laplace.py
```

En esta máquina imprimió lo siguiente y guardó `laplace.png`:

```
L{u(t-pi)} = exp(-pi*s)/s
y(t) = cos(t)*Heaviside(t - pi) + Heaviside(t - pi)
Diferencia máxima entre la exacta y la numérica: 5.603398856024455e-10
y(2*pi) exacta: 2.0
y'(2.64) = 0.0000
y'(3.14) = 0.0000
y'(3.64) = 0.4780
```

**Qué observar:** SymPy devuelve $(1+\cos t)\,u(t-\pi)$, la misma solución de la sección 7, y la integración numérica la reproduce con una diferencia de $5\cdot10^{-10}$. En la gráfica de $y'$, la derivada es $0$ hasta $\pi$ y desde ahí sube como $-\operatorname{sen}t$: es continua en $t=\pi$, pero con un quiebre, porque la fuerza salta.

> **En la práctica.** **La transformada en el taller y en la oficina.** Se usa donde hay sistemas lineales con entradas que cambian: circuitos (cada resistencia, capacitor y bobina tiene su $Z(s)$, y un simulador como SPICE los combina), control (un regulador PID, *proportional-integral-derivative* (proporcional-integral-derivativo), se diseña con la $H(s)$ de la planta y se mira su diagrama de Bode), vibraciones y procesamiento de señales. En Python, SymPy hace la transformada exacta con `laplace_transform` y `inverse_laplace_transform`; `scipy.signal` y `python-control` trabajan con funciones de transferencia y respuestas al escalón y al impulso; en MATLAB y Octave están `tf`, `step` y `impulse`. Cuando no hay fórmula, la respuesta se integra con `solve_ivp`, como en la práctica.

## Ejercicios

**Ejercicio 6.1** ★☆☆. Calcula $\mathcal L\{3t^2-e^{-2t}+\operatorname{sen}4t\}$ y $\mathcal L^{-1}\Big\{\dfrac{3}{s^2+2s+10}\Big\}$.

**Pista.** Linealidad para la primera. Para la segunda, completa el cuadrado: $s^2+2s+10=(s+1)^2+9$.

**Solución.** $\dfrac6{s^3}-\dfrac1{s+2}+\dfrac4{s^2+16}$. Y $\dfrac3{(s+1)^2+3^2}$ es la transformada de $e^{-t}\operatorname{sen}3t$ (traslación en $s$ del seno con $\omega=3$).

**Ejercicio 6.2** ★☆☆. Resuelve con Laplace $y'-2y=e^{3t}$, $y(0)=1$.

**Pista.** $sY-1-2Y=\dfrac1{s-3}$; pasa el $1$ a la derecha y factoriza $s-2$.

**Solución.** $(s-2)Y=1+\dfrac1{s-3}=\dfrac{s-2}{s-3}$, así que $Y=\dfrac1{s-3}$ y $y=e^{3t}$. Se comprueba: $y'-2y=3e^{3t}-2e^{3t}=e^{3t}$ y $y(0)=1$.

**Ejercicio 6.3** ★★☆. Resuelve $y''+4y=\delta(t-\pi)$ con $y(0)=0$, $y'(0)=1$ y describe qué pasa con la amplitud.

**Pista.** $(s^2+4)Y=1+e^{-\pi s}$. La segunda parte es una traslación de $\dfrac1{s^2+4}$.

**Solución.** $Y=\dfrac1{s^2+4}(1+e^{-\pi s})$, y como $\operatorname{sen}2(t-\pi)=\operatorname{sen}2t$, $y=\tfrac12\operatorname{sen}2t\,[1+u(t-\pi)]$. La amplitud pasa de $\tfrac12$ a $1$: el golpe llega en fase con la oscilación y la refuerza.

**Ejercicio 6.4** ★★☆. Demuestra que $\mathcal L\{tf(t)\}=-F'(s)$ cuando se puede derivar bajo la integral, y úsalo para hallar $\mathcal L\{t\operatorname{sen}\omega t\}$.

**Pista.** $\dfrac{d}{ds}e^{-st}=-t\,e^{-st}$. Después deriva $\dfrac{\omega}{s^2+\omega^2}$.

**Solución.** $F'(s)=\int_0^\infty\dfrac{\partial}{\partial s}e^{-st}f(t)\,dt=-\int_0^\infty t\,e^{-st}f(t)\,dt=-\mathcal L\{tf\}$. Con $f=\operatorname{sen}\omega t$: $\mathcal L\{t\operatorname{sen}\omega t\}=-\dfrac d{ds}\dfrac\omega{s^2+\omega^2}=\dfrac{2\omega s}{(s^2+\omega^2)^2}$.

**Ejercicio 6.5** ★★☆. Demuestra que la convolución es asociativa y que $(1*f)(t)=\int_0^tf$ usando el teorema de convolución.

**Pista.** Dos funciones con la misma transformada son iguales ([Teorema 6.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-lerch)).

**Solución.** $\mathcal L\{(f*g)*k\}=(FG)K=F(GK)=\mathcal L\{f*(g*k)\}$, y por unicidad las dos convoluciones coinciden. Para $1*f$: $\mathcal L\{1\}\,F=F/s=\mathcal L\{\int_0^tf\}$ por [Proposición 6.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-integral).

**Ejercicio 6.6** ★★☆. Con el circuito RC de la galería ($RC=1$ s) y una entrada $E=12\,[u(t)-u(t-5)]$ V, calcula $V(3)$ y $V(6)$.

**Pista.** Es el ejemplo de la sección 7 con otro ancho: para $t<5$, $V=12(1-e^{-t})$; después se resta la misma curva corrida.

**Solución.** $V(3)=12(1-e^{-3})=11{,}402$ V. Para $t\ge5$, $V=12(1-e^{-5})\,e^{-(t-5)}$, de modo que $V(6)=12\cdot0{,}993262\cdot e^{-1}=4{,}385$ V.

**Ejercicio 6.7** ★★★. El tanque de la galería (100 L, entra $5$ L/min con $2$ g/L, sale $5$ L/min, $x(0)=0$) cumple $x'=10-x/20$. Resuélvelo con Laplace y comprueba $x(20)=126{,}424$ g. ¿Qué polo tiene $X(s)$ y qué dice?

**Pista.** $(s+\tfrac1{20})X=\dfrac{10}s$.

**Solución.** $X=\dfrac{10}{s\,(s+1/20)}=\dfrac{200}s-\dfrac{200}{s+1/20}$, así que $x=200(1-e^{-t/20})$ y $x(20)=200(1-e^{-1})=126{,}424$ g. El polo en $-\tfrac1{20}$ (con $s=0$ de la entrada constante) da la constante de tiempo de $20$ minutos, y el polo en $0$ da el valor final $200$ g.

**Ejercicio 6.8** ★★★. Demuestra que si $f$ es periódica de período $T$ y seccionalmente continua, $\mathcal L\{f\}(s)=\dfrac1{1-e^{-sT}}\displaystyle\int_0^Te^{-st}f(t)\,dt$.

**Pista.** Parte la integral en los tramos $[kT,(k+1)T]$ y cambia $t=\tau+kT$. Después suma una serie geométrica.

**Solución.** $F(s)=\sum_{k\ge0}\int_{kT}^{(k+1)T}e^{-st}f(t)\,dt=\sum_{k\ge0}e^{-ksT}\int_0^Te^{-s\tau}f(\tau)\,d\tau$, usando $f(\tau+kT)=f(\tau)$. La suma de $e^{-ksT}$ es una serie geométrica de razón $e^{-sT}<1$ para $s>0$, con suma $\dfrac1{1-e^{-sT}}$.

**Ejercicio 6.9** ★★★. Demuestra que para $c>0$ la respuesta de $y''+cy'+4y=1$ desde el reposo tiende a $\tfrac14$, usando polos.

**Pista.** $Y=\dfrac1{s(s^2+cs+4)}$: separa el polo en $0$ y aplica [Proposición 6.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-polos) al resto.

**Solución.** $Y=\dfrac{1/4}s+R(s)$, donde $R$ tiene como polos las raíces de $s^2+cs+4$. Con $c>0$ ambas tienen parte real negativa (suma $-c$ y producto $4>0$). Por [Proposición 6.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html#ed06-polos), $\mathcal L^{-1}\{R\}\to0$, y $y\to\tfrac14$ (la transformada de la constante $\tfrac14$ es $\tfrac{1/4}s$).

## Con la IA

### Prompt para la IA: Ponme a prueba con Laplace

```
Dame un problema de valor inicial de segundo orden con coeficientes constantes y una fuerza con un escalón o un golpe. Yo lo resuelvo paso a paso con la transformada: la ecuación en $s$, las fracciones parciales y la inversa. Corrige cada paso y avísame si me equivoco con las traslaciones, con las condiciones iniciales o con el signo.
```

### Prompt para la IA: Revisa mi demostración del teorema de convolución

```
Voy a escribir por qué $\mathcal L\{f*g\}=F\,G$. Señala el primer paso que no esté justificado (el cambio de orden de integración, la región o la convergencia) sin darme la demostración correcta.
```

## La idea clave

La transformada de Laplace traduce una ecuación diferencial lineal de coeficientes constantes a una ecuación algebraica: derivar es multiplicar por $s$, las condiciones iniciales entran solas, un escalón o un golpe es una exponencial $e^{-as}$ y la respuesta a cualquier entrada es la convolución con la respuesta al impulso, cuya transformada, la función de transferencia, guarda en sus polos el comportamiento del sistema. **La transformada de Laplace convierte derivar en multiplicar por $s$, y las condiciones iniciales entran solas.**

## Pruébate

### Pruébate

- **¿Qué dos condiciones garantizan que $\mathcal L\{f\}$ existe para $s$ grande?**
  Respuesta: Que $f$ sea seccionalmente continua y de orden exponencial, $\lvert f\rvert\le Me^{ct}$.
- **¿Cuál es $\mathcal L\{f'\}$ y qué hace con las condiciones iniciales?**
  Respuesta: $sF(s)-f(0)$: las condiciones iniciales entran en la ecuación algebraica.
- **¿Cuál es $\mathcal L\{u(t-a)\,f(t-a)\}$ y en qué se diferencia de $\mathcal L\{u(t-a)\,f(t)\}$?**
  Respuesta: La primera es $e^{-as}F(s)$; en la segunda hay que escribir $f(t)$ como función de $t-a$ antes de aplicar la fórmula.
- **¿Por qué la delta de Dirac no es una función?**
  Respuesta: Ninguna función vale $0$ salvo en un punto y tiene integral $1$; es el límite de pulsos de área $1$ (una distribución).
- **¿Qué dice el teorema de convolución?**
  Respuesta: $\mathcal L\{f*g\}=F(s)\,G(s)$: la convolución en el tiempo es el producto en $s$.
- **¿Qué decide si la respuesta de un sistema se apaga?**
  Respuesta: Los polos de $H(s)$: si todos tienen parte real negativa, la respuesta se apaga.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se relaciona la transformada de Laplace con la transformada de Fourier y qué ventaja tiene cada una?
   Pista: busca «Laplace transform» y «Fourier transform» y el eje $s=i\omega$.
2. ¿Por qué $\mathcal L\{1/\sqrt t\}=\sqrt{\pi/s}$ y qué es la función gamma $\Gamma$?
   Pista: busca «gamma function» y «Laplace transform of t^a».
3. ¿Qué dicen los teoremas del valor inicial y del valor final, y cuándo fallan?
   Pista: busca «initial value theorem» y «final value theorem».
4. ¿Cómo se relacionan los polos de $H(s)$ con la forma del diagrama de Bode de magnitud, y por qué un par de polos complejos cercanos al eje imaginario da un pico?
   Pista: busca «Bode plot poles and zeros» y «second-order system resonance peak».
5. ¿Qué es la transformada $Z$ y qué papel juega en sistemas de tiempo discreto?
   Pista: busca «Z-transform» y «difference equation».

## Para saber más

### Para saber más

- [Transformada de Laplace](https://es.wikipedia.org/wiki/Transformada_de_Laplace) · definición, propiedades y tabla, en español
- [Delta de Dirac](https://es.wikipedia.org/wiki/Delta_de_Dirac) · la delta como distribución y sus usos, en español
- [Laplace Transforms, Paul's Online Math Notes](https://tutorial.math.lamar.edu/Classes/DE/LaplaceIntro.aspx) · una introducción con muchos ejemplos resueltos, en inglés
- [Integral transforms en SymPy](https://docs.sympy.org/latest/modules/integrals/integrals.html) · laplace_transform e inverse_laplace_transform, en inglés
- [python-control](https://python-control.readthedocs.io/) · funciones de transferencia, respuestas y diagramas de Bode en Python, en inglés
- [18.03SC Differential Equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/) · las clases y problemas de Laplace de un curso del MIT, en inglés

---

# Soluciones en series alrededor de un punto ordinario

*Un resorte que se endurece con el tiempo obedece una ecuación sencilla de escribir y imposible de resolver con funciones elementales. La salida es proponer una serie de potencias y dejar que la ecuación fije los coeficientes: sale una fórmula de recurrencia, y con ella las funciones de Airy, los polinomios de Legendre y los de Hermite. El capítulo enseña el método, dice hasta dónde se puede confiar en la serie y estudia esas tres ecuaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un resorte horizontal sujeta una masa de $m=1$ kg. Sea $y(t)$ su desplazamiento en metros y $t$ el tiempo en segundos. Hasta ahora el resorte tenía una rigidez fija. Supón que se endurece con el tiempo, de modo que su constante vale $k(t)=t$ N/m (crece 1 N/m cada segundo). La segunda ley de Newton, masa por aceleración igual a fuerza, con la fuerza de Hooke $-k(t)\,y$, da

$$
y''+t\,y=0.\tag{7.1}
$$

La ecuación es lineal, de orden 2 y homogénea, pero su coeficiente $t$ no es constante. Con $y(0)=1$ y $y'(0)=0$, la masa oscila cada vez más rápido: el tiempo entre dos pasos por cero baja de 1,84 s (entre $t=1{,}986$ y $t=3{,}825$) a 1,09 s (entre $7{,}757$ y $8{,}848$). A los 10 s, $y(10)=-0{,}199194$ m.

*Diagrama: **Un resorte que se endurece.** A la izquierda, la masa unida a la pared por un resorte de rigidez $k(t)=t$, y la ecuación que resulta. A la derecha, la solución con $y(0)=1$, $y'(0)=0$ (gruesa) y, a guiones, el coseno que daría un resorte fijo de rigidez 1: la oscilación real se acelera. La leyenda de dibujo del curso está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-1))

Con el cambio $x=-t$, la ecuación [(7.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#eq:ed07-resorte) se escribe $y''-xy=0$ (la derivada segunda no cambia de signo al invertir la variable). Es la **ecuación de Airy**.

**Observación 7.1** (La galería). **Airy** $y''-xy=0$ entra aquí. Su comportamiento asintótico se nombra en el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html) y se desarrolla en el curso de Variable compleja (series asintóticas).

Los capítulos 2 a 6 resolvían ecuaciones con fórmulas explícitas. Aquí no hay ninguna con funciones elementales. En su lugar se propone que la solución sea una suma infinita de potencias, $y=\sum a_nx^n$, y se deja que la ecuación determine los $a_n$. El capítulo responde tres preguntas: ¿cuándo se puede hacer esto?, ¿cómo se calculan los coeficientes? y ¿hasta qué $x$ se puede confiar en la suma? Se supone lo visto en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) sobre series de potencias y su radio de convergencia.

## Coeficientes variables: casos con soluciones elementales

> **Imagínalo así.** Una receta con cantidades fijas se escala sin pensar: el doble de ingredientes, el doble de tiempo. Si las cantidades cambian mientras cocinas (un fuego que se intensifica poco a poco), ninguna regla de escalado sirve y hay que seguir la receta paso a paso. Las ecuaciones con coeficientes constantes del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) son la receta fija, resuelta de una vez con exponenciales. Con coeficientes variables hay que ir construyendo la solución paso a paso, y eso es lo que hace una serie.

Antes de resignarse a la serie conviene saber cuándo hay fórmula. Hay unos pocos casos con soluciones elementales (polinomios, exponenciales, senos, logaritmos y sus combinaciones).

- **Cauchy-Euler.** $x^2y''-3xy'+4y=0$ se reduce a coeficientes constantes con $x=e^s$ (como en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)). Sus soluciones son $x^2$ y $x^2\ln x$.
- **Derivada exacta.** $y''+xy'+y=0$ es $(y'+xy)'=0$, así que $y'+xy=C$, una lineal de primer orden. Con el factor integrante $e^{x^2/2}$, $y=e^{-x^2/2}\big(C_2+C\int_0^xe^{s^2/2}ds\big)$. Una solución, $e^{-x^2/2}$, es elemental; la otra es una integral que no se puede escribir con funciones elementales (se demuestra con la teoría de Liouville).
- **Una solución conocida.** Si se adivina una, la reducción de orden del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) da la otra: en Legendre con $n=1$, $y_1=x$ lleva a $y_2=\tfrac x2\ln\tfrac{1+x}{1-x}-1$.
- **Ninguna.** La ecuación de Airy $y''-xy=0$ no tiene ninguna solución elemental, y tampoco es *liouvilliana*: ni elemental ni obtenible con primitivas de funciones elementales. Se prueba con la teoría de Galois diferencial (*differential Galois theory*), que estudia qué ecuaciones tienen soluciones de esa clase y está fuera de este curso.

*Diagrama: **¿Hay solución elemental?** Cuatro ecuaciones con coeficientes variables y lo que se sabe de sus soluciones: dos tienen las dos soluciones elementales, una tiene una elemental y la otra dada por una integral, y la de Airy no tiene ninguna. Todas se atacan con una serie de potencias.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-2))

Lo normal es lo último: una lineal de orden 2 con coeficientes polinomiales casi nunca tiene solución elemental. Por eso las series no son un recurso de última hora: son el método general. Y como se verá, las soluciones que no son elementales merecen nombre propio y se vuelven funciones conocidas, como Airy, Legendre y Hermite.

## Puntos ordinarios y puntos singulares

Se trabaja con la ecuación lineal homogénea de orden 2 en forma normal (la división entre el coeficiente de $y''$ está en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html)):

$$
y''+p(x)\,y'+q(x)\,y=0.\tag{7.2}
$$

**Definición 7.2** (punto ordinario y punto singular). Una función es **analítica** (*analytic*) en $x_0$ si es igual a su serie de Taylor en un intervalo $\lvert x-x_0\rvert<\rho$ con $\rho>0$. Un punto $x_0$ es un **punto ordinario** (*ordinary point*) de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#eq:ed07-normal) si $p$ y $q$ son analíticas en $x_0$. Si no, es un **punto singular** (*singular point*).

Las funciones $p$ y $q$ de un curso de este nivel son casi siempre racionales: $p=Q/P$, $q=R/P$ con polinomios $P,Q,R$, y la ecuación se escribe $P(x)y''+Q(x)y'+R(x)y=0$. Entonces la comprobación es inmediata.

**Proposición 7.3** (puntos ordinarios con coeficientes polinomiales). Si $P,Q,R$ son polinomios que no tienen una raíz común, $x_0$ es un punto ordinario de $Py''+Qy'+Ry=0$ si y solo si $P(x_0)\neq0$. Esto vale también con $x_0$ complejo.

**Demostración · [Proposición 7.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-prop-ord).** Si $P(x_0)\neq0$, $Q/P$ y $R/P$ son cocientes de funciones analíticas con denominador no nulo, luego son analíticas en $x_0$. Recíprocamente, si $P(x_0)=0$, como $P,Q,R$ no comparten la raíz $x_0$, uno de $Q(x_0)$ o $R(x_0)$ no es cero, y entonces $Q/P$ o $R/P$ no está acotada cerca de $x_0$. Una función analítica en $x_0$ sí está acotada cerca de $x_0$ (es continua), así que ese coeficiente no es analítico: $x_0$ es singular. $\blacksquare$

∎

**Ejemplo 7.4** (dónde están los puntos singulares). En Airy, $y''-xy=0$, $P=1$: todos los puntos son ordinarios. En $y''-2xy'+2\lambda y=0$ (Hermite) también. En $(1-x^2)y''-2xy'+n(n+1)y=0$ (Legendre), $P=1-x^2$ se anula en $x=\pm1$: esos son los dos puntos singulares. En $(1+x^2)y''+xy'+y=0$, $P=1+x^2$ no se anula en ningún real, pero sí en $x=\pm i$: **los puntos singulares pueden ser complejos**, y eso limitará la convergencia aunque todo lo demás sea real.

**Observación 7.5** (La galería). **Legendre** $(1-x^2)y''-2xy'+n(n+1)y=0$ ya apareció por adelantado en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) con $n=1$. Aquí se estudia con todo $n$.

**Observación 7.6** (La galería). **Hermite** $y''-2xy'+2\lambda y=0$ (la de los físicos) entra aquí. En el [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html) aparece, junto con Airy, como caso límite (confluente) de la ecuación hipergeométrica.

*Diagrama: **Dónde están los puntos singulares.** Tres planos complejos con las cruces en los puntos singulares y el resto sombreado: Airy y Hermite no tienen ninguno; Legendre tiene $\pm1$, sobre el eje real; $(1+x^2)y''+xy'+y=0$ tiene $\pm i$, fuera del eje real.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-3))

En un punto singular la serie de potencias puede fallar: hace falta una forma más general, que es el tema del [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html) (puntos singulares *regulares* e *irregulares*). En este capítulo todo punto de partida es ordinario.

## El método de la serie de potencias y la fórmula de recurrencia

Se usan dos hechos de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html): una serie de potencias con radio $\rho>0$ se deriva término a término dentro de su radio, y una serie $\sum c_nx^n$ que vale cero en todo un intervalo tiene todos sus $c_n$ iguales a cero (unicidad del desarrollo). Con ellos:

**Proposición 7.7** (la ecuación se vuelve una recurrencia). Sea $y=\sum_{n\ge0}a_nx^n$ con radio de convergencia $\rho>0$ y sean $P,Q,R$ polinomios. Entonces $y$ resuelve $Py''+Qy'+Ry=0$ en $\lvert x\rvert<\rho$ si y solo si, para cada $n\ge0$, el coeficiente de $x^n$ en $Py''+Qy'+Ry$ vale cero. Esa condición es una relación lineal entre un número finito de $a_k$: la **fórmula de recurrencia** (*recurrence relation*).

**Demostración · [Proposición 7.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-recurrencia).** Por derivación término a término, $y'=\sum na_nx^{n-1}$ y $y''=\sum n(n-1)a_nx^{n-2}$, con el mismo radio. Multiplicar una serie por un polinomio es sumar series corridas, de modo que $Py''+Qy'+Ry$ es una serie de potencias en $\lvert x\rvert<\rho$. Es la función cero si y solo si todos sus coeficientes son cero. El coeficiente de $x^n$ solo contiene los $a_k$ con $k$ entre $n-d$ y $n+2$, donde $d$ es el mayor grado de $P,Q,R$: son un número finito porque son polinomios. $\blacksquare$

∎

Un ejemplo muestra cómo se hace en la práctica, con la ecuación que ya se sabe resolver.

**Ejemplo 7.8** (y'' + y = 0 por series). Con $y=\sum a_nx^n$, $y''=\sum_{n\ge2}n(n-1)a_nx^{n-2}$. Para reunir todo en $x^n$ se **corre el índice**: con $n\to n+2$, $y''=\sum_{n\ge0}(n+2)(n+1)a_{n+2}x^n$. La ecuación queda $\sum_{n\ge0}\big[(n+2)(n+1)a_{n+2}+a_n\big]x^n=0$, es decir,

$$
a_{n+2}=-\frac{a_n}{(n+1)(n+2)},\qquad n\ge0.\tag{7.3}
$$

Los coeficientes $a_0$ y $a_1$ quedan libres. Con $a_1=0$ solo sobreviven los pares: $a_2=-a_0/2$, $a_4=a_0/24$, y en general $a_{2k}=(-1)^ka_0/(2k)!$: es $a_0\cos x$. Con $a_0=0$ sobreviven los impares, $a_{2k+1}=(-1)^ka_1/(2k+1)!$: es $a_1\operatorname{sen}x$. La serie reproduce lo que el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) halló con exponenciales.

Lo mismo con un coeficiente variable, la ecuación de la derivada exacta de la primera sección:

**Ejemplo 7.9** (y'' + x y' + y = 0 por series). El coeficiente de $x^n$ en $y''+xy'+y$ es $(n+2)(n+1)a_{n+2}+na_n+a_n$, de donde

$$
a_{n+2}=-\frac{a_n}{n+2}.\tag{7.4}
$$

Con $a_0=1$ y $a_1=0$: $a_2=-\tfrac12$, $a_4=\tfrac18$, $a_6=-\tfrac1{48}$, que es $e^{-x^2/2}=1-\tfrac{x^2}2+\tfrac{x^4}8-\cdots$. Con $a_0=0$ y $a_1=1$: $x-\tfrac{x^3}3+\tfrac{x^5}{15}-\cdots$, que es la solución con la integral, $e^{-x^2/2}\int_0^xe^{s^2/2}ds$. La serie da la segunda solución sin necesidad de integrar nada.

Los dos ejemplos tienen la misma estructura, y el método es siempre el mismo.

*Diagrama: **El método de la serie, paso a paso.** Comprobar que $x_0$ es ordinario; proponer la serie; sustituir y correr índices; igualar a cero cada coeficiente para obtener la recurrencia; dejar libres $a_0$ y $a_1$; formar las dos soluciones $y_1$ y $y_2$ (que son una base) y, al final, saber el radio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-4))

**Teorema 7.10** (la serie da una base). Si $x_0=0$ es ordinario y las series con $a_0=1,a_1=0$ y con $a_0=0,a_1=1$ convergen en un intervalo, son dos soluciones $y_1$ e $y_2$ que forman una base del espacio de soluciones, y $y=a_0y_1+a_1y_2$ es la solución con $y(0)=a_0$, $y'(0)=a_1$.

**Demostración · [Teorema 7.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-base).** Como $y=\sum a_nx^n$ cumple $y(0)=a_0$ e $y'(0)=a_1$, las dos series tienen datos iniciales $(1,0)$ y $(0,1)$, y su wronskiano en $0$ vale $1\cdot1-0\cdot0=1\neq0$. Por el corolario del wronskiano del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html), son una base. Cualquier solución con datos $(a_0,a_1)$ es $a_0y_1+a_1y_2$ por la unicidad del problema de valor inicial. $\blacksquare$

∎

Con un polinomio $P$ que no es constante, la recurrencia puede unir más de dos coeficientes. Ocurrirá en la sección siguiente. Para otro centro $x_0\ne0$ se escribe todo en $u=x-x_0$ y se procede igual.

## El radio de convergencia garantizado

Una serie solo vale donde converge. El teorema siguiente dice, sin calcular ningún coeficiente, hasta dónde se puede confiar.

**Teorema 7.11** (radio garantizado en un punto ordinario). Si $x_0$ es un punto ordinario de [(7.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#eq:ed07-normal) y los desarrollos de $p$ y $q$ en potencias de $x-x_0$ convergen en $\lvert x-x_0\rvert<\rho$, toda solución es analítica en $x_0$ y su serie converge al menos en $\lvert x-x_0\rvert<\rho$. En particular, si $p$ y $q$ son racionales, $\rho$ vale al menos la **distancia, en el plano complejo, desde $x_0$ hasta el cero de $P$ más cercano** (con $P$ y los otros polinomios sin raíces comunes).

Se atribuye en lo esencial a Cauchy (método de las mayorantes, *majorant method*: se compara la serie con otra de términos positivos que la domina). Su demostración general se cita aquí y se hace a mano en un ejemplo, abajo. Antes, tres observaciones.

- Las singularidades que cuentan son las **complejas**. En $(1+x^2)y''+xy'+y=0$, desde $x_0=0$ el cero más cercano de $1+x^2$ es $\pm i$, a distancia 1: radio al menos 1, aunque la ecuación y sus soluciones sean reales en todo el eje.
- Desde $x_0=1$ la distancia a $\pm i$ es $\sqrt2=1{,}414214$.
- El radio garantizado es solo una cota: la serie puede converger más lejos. Para Legendre con $n$ entero hay una solución polinomial, que converge en todo $\mathbb R$, aunque el radio garantizado es 1.

**Ejemplo 7.12** ((1 + x²)y'' + xy' + y = 0, con dos centros). En $x_0=0$ el coeficiente de $x^n$ da $(n+2)(n+1)a_{n+2}+n(n-1)a_n+na_n+a_n=0$, es decir $a_{n+2}=-\dfrac{n^2+1}{(n+1)(n+2)}\,a_n$. La razón $\lvert a_{n+2}/a_n\rvert=\frac{n^2+1}{n^2+3n+2}$ tiende a 1: el radio es **exactamente** 1, el que prometía la distancia a $\pm i$. Con $a_0=1$ y $a_1=0$: $a_2=-\tfrac12$, $a_4=\tfrac5{24}$. En $x_0=1$, con $u=x-1$ y datos $y(1)=1$, $y'(1)=0$, se obtiene $a_2=-\tfrac14$ y $a_3=\tfrac18$; el radio garantizado es $\sqrt2$.

*Diagrama: **El disco de convergencia.** En el plano complejo, las singularidades $\pm i$ de la ecuación (cruces). El disco de centro $0$ y radio 1 llega justo a ellas; el de centro $1$ y radio $\sqrt2$ (a guiones) también. La serie converge dentro de cada disco, y el eje real solo ve el segmento que el disco le deja.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-5))

> **Laboratorio interactivo: El radio garantizado: mueve las singularidades de los coeficientes en el plano complejo y mira el disco donde la serie converge, aunque la ecuación y la solución sean reales**
>
> Arrastra una singularidad $a+bi$ (su conjugada se mueve sola) o usa los deslizadores, y mueve el centro $x_0$. La ecuación es $\big((x-a)^2+b^2\big)y''+xy'+y=0$, con $y(x_0)=1$, $y'(x_0)=0$. El disco tiene radio $\rho$ igual a la distancia de $x_0$ a la singularidad. Abajo, la solución numérica (verde) y la suma parcial de la serie (guiones) sobre el eje real: coinciden dentro de $(x_0-\rho,\,x_0+\rho)$ y se separan fuera. Arranca con $a=0$, $b=1$, $x_0=0$ ($\rho=1$): con grado 30, el error a $0{,}9\rho$ es $0{,}000199$ y a $1{,}1\rho$, $0{,}101033$. Pon $x_0=1$ y lee $\rho=\sqrt2$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-lab-1

Se demuestra el teorema en un caso, que muestra cómo funciona la mayorante.

**Ejemplo 7.13** ((1 − x)y'' − y = 0: la serie converge en |x| < 1). Aquí $p=0$ y $q=-1/(1-x)=-\sum x^k$ tiene radio 1 (singularidad en $x=1$). El coeficiente de $x^n$ en $(1-x)y''-y$ es $(n+2)(n+1)a_{n+2}-(n+1)n\,a_{n+1}-a_n$, de donde

$$
a_{n+2}=\frac{(n+1)n\,a_{n+1}+a_n}{(n+2)(n+1)}.\tag{7.5}
$$

**Afirmación:** $\lvert a_n\rvert\le M=\max(\lvert a_0\rvert,\lvert a_1\rvert)$ para todo $n$. Es cierta para $n=0,1$. Si vale para $n$ y $n+1$, entonces $\lvert a_{n+2}\rvert\le M\,\dfrac{(n+1)n+1}{(n+2)(n+1)}=M\,\dfrac{n^2+n+1}{n^2+3n+2}\le M$, porque $n^2+n+1\le n^2+3n+2$. Por inducción vale siempre. Entonces $\sum a_nx^n$ está dominada por $M\sum\lvert x\rvert^n$, que converge para $\lvert x\rvert<1$. El radio es al menos 1, la distancia a la singularidad $x=1$. $\blacksquare$

La idea general es la misma: los coeficientes de $p$ y $q$ pesan como una serie geométrica de radio $\rho$, y se prueba por inducción que los $a_n$ no pueden crecer más rápido que $\rho^{-n}$.

## La ecuación de Airy

Con $P=1$, todo punto es ordinario y $\rho=\infty$: la serie converge en toda la recta. Para $y''-xy=0$ y $y=\sum a_nx^n$, el coeficiente de $x^n$ es $(n+2)(n+1)a_{n+2}-a_{n-1}$ (con $a_{-1}=0$). Para $n=0$ queda $2a_2=0$, y para $n\ge1$, $a_{n+2}=a_{n-1}/\big((n+2)(n+1)\big)$. Con el índice corrido:

$$
a_2=0,\qquad a_{n+3}=\frac{a_n}{(n+2)(n+3)}.\tag{7.6}
$$

La recurrencia salta de tres en tres: $a_0$ da $a_3,a_6,\dots$; $a_1$ da $a_4,a_7,\dots$; y $a_2=0$ da todos los demás ceros. Las dos soluciones de la base son

$$
y_1=1+\frac{x^3}{6}+\frac{x^6}{180}+\frac{x^9}{12960}+\cdots,\qquad y_2=x+\frac{x^4}{12}+\frac{x^7}{504}+\frac{x^{10}}{45360}+\cdots
$$

La razón $\lvert a_{n+3}/a_n\rvert=1/\big((n+2)(n+3)\big)\to0$, así que las dos series convergen en todo $\mathbb R$ (y en todo $\mathbb C$). Las **funciones de Airy** (*Airy functions*) $\mathrm{Ai}$ y $\mathrm{Bi}$ llevan el nombre de George Airy, que las estudió en 1838 al calcular la luz del arcoíris. Son las combinaciones con datos fijados: $\mathrm{Ai}(0)=0{,}355028$, $\mathrm{Ai}'(0)=-0{,}258819$ y $\mathrm{Bi}(0)=\sqrt3\,\mathrm{Ai}(0)=0{,}614927$, $\mathrm{Bi}'(0)=-\sqrt3\,\mathrm{Ai}'(0)=0{,}448288$. Es decir, $\mathrm{Ai}=\mathrm{Ai}(0)\,y_1+\mathrm{Ai}'(0)\,y_2$. El resorte de la apertura, con $y(0)=1$, $y'(0)=0$, es $y(t)=1{,}408339\,\mathrm{Ai}(-t)+0{,}813105\,\mathrm{Bi}(-t)$.

La serie converge siempre, pero una suma parcial es un polinomio, y un polinomio no oscila indefinidamente. Para $x>0$ la función decae ($\mathrm{Ai}(x)\sim e^{-\frac23x^{3/2}}/(2\sqrt\pi\,x^{1/4})$) y para $x<0$ oscila con ceros cada vez más juntos, lo que explica el resorte de la apertura. Con grado $d$ la suma tiene a lo sumo $d$ ceros, de modo que cada suma parcial acierta cerca del origen y falla cuando la función ha oscilado más veces de las que el polinomio puede imitar. El error de la suma parcial de $\mathrm{Ai}$ lo muestra:

| Grado | $x=-6$ | $x=-4$ | $x=-2$ | $x=2$ |
|---|---|---|---|---|
| 4 | $38{,}5$ | $7{,}85$ | $0{,}173$ | $0{,}0693$ |
| 7 | $197$ | $8{,}64$ | $0{,}0188$ | $0{,}00876$ |
| 10 | $424$ | $4{,}52$ | $0{,}00111$ | $0{,}000573$ |
| 13 | $506$ | $1{,}42$ | $4{,}13\cdot10^{-5}$ | $2{,}30\cdot10^{-5}$ |
| 19 | $211$ | $0{,}0455$ | $1{,}99\cdot10^{-8}$ | $1{,}23\cdot10^{-8}$ |

En $x=-6$ el error primero crece hasta cerca de 500 y solo luego baja: hacen falta muchos términos antes de que los últimos empiecen a compensar a los grandes.

*Diagrama: **La serie de Airy contra la función.** Arriba, $\mathrm{Ai}(x)$ (verde) y sus sumas parciales de grado 4, 10 y 19 (a guiones): cada una sigue a la función cerca de 0 y se separa más lejos. Abajo, el error en escala logarítmica según el grado, en $x=2$, $-2$, $-4$ y $-6$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-6))

> **Laboratorio interactivo: Serie en construcción: añade términos a la serie de la ecuación de Airy y mira hasta dónde la suma parcial sigue a la solución**
>
> Sube el grado de la suma parcial y mira cómo la curva naranja se pega a la verde en un intervalo cada vez más ancho. Los datos $a_0,a_1$ arrancan en los de $\mathrm{Ai}$ (los botones ponen también los de $\mathrm{Bi}$ o cualquier otro par que escribas con los deslizadores). La lectura da la suma parcial, la solución numérica, el error en el punto $x$ que elijas y el intervalo donde el error queda por debajo de $0{,}01$. Arranca con grado 10 y $x=-2$: $\mathrm{Ai}(-2)=0{,}227407$ y el error es $0{,}001108$. Con grado 19 y $x=-4$, el error es $0{,}0455$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-lab-2

### Práctica (en la terminal): Los coeficientes de la serie de Airy con SymPy y la suma parcial contra scipy.special.airy

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `airy_serie.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from sympy import Rational, Function, Eq, dsolve, symbols
from scipy.special import airy

# 1. Recurrencia de y'' - x y = 0:  a_2 = 0,  a_{n+3} = a_n / ((n+2)(n+3))
N = 20
a = [Rational(0)] * N
a[0], a[1], a[2] = Rational(1), Rational(0), Rational(0)       # y1: a0 = 1, a1 = 0
b = [Rational(0)] * N
b[1] = Rational(1)                                             # y2: a0 = 0, a1 = 1
for n in range(N - 3):
    a[n + 3] = a[n] / ((n + 2) * (n + 3))
    b[n + 3] = b[n] / ((n + 2) * (n + 3))
print("y1:", {k: str(v) for k, v in enumerate(a) if v})
print("y2:", {k: str(v) for k, v in enumerate(b) if v})

# 2. SymPy llega a lo mismo con su método de series en un punto ordinario
x = symbols("x")
y = Function("y")
sol = dsolve(Eq(y(x).diff(x, 2) - x * y(x), 0), hint="2nd_power_series_ordinary", n=8)
print("dsolve:", sol)

# 3. Ai(x) = Ai(0) y1(x) + Ai'(0) y2(x): suma parcial contra scipy.special.airy
ai0, aip0, _, _ = airy(0.0)
c = [float(ai0 * a[k] + aip0 * b[k]) for k in range(N)]
suma = lambda t: sum(c[k] * t**k for k in range(N))
for t in (2.0, -2.0, -4.0, -6.0):
    print(f"x = {t:5.1f}   suma parcial = {suma(t): .8f}   Ai = {airy(t)[0]: .8f}   error = {abs(suma(t) - airy(t)[0]):.2e}")

t = np.linspace(-7, 3, 400)
plt.figure(figsize=(7, 4))
plt.plot(t, airy(t)[0], label="Ai(x)")
plt.plot(t, suma(t), "--", label="suma parcial, grado 19")
plt.ylim(-1.5, 1.5)
plt.legend()
plt.xlabel("x")
plt.savefig("airy_serie.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python airy_serie.py
```

En esta máquina imprimió lo siguiente (los coeficientes de $y_1$ e $y_2$ llegan hasta el índice 19) y guardó `airy_serie.png`:

```
y1: {0: '1', 3: '1/6', 6: '1/180', 9: '1/12960', 12: '1/1710720', 15: '1/359251200', 18: '1/109930867200'}
y2: {1: '1', 4: '1/12', 7: '1/504', 10: '1/45360', 13: '1/7076160', 16: '1/1698278400', 19: '1/580811212800'}
dsolve: Eq(y(x), C2*(x**6/180 + x**3/6 + 1) + C1*x*(x**6/504 + x**3/12 + 1) + O(x**8))
x =   2.0   suma parcial =  0.03492412   Ai =  0.03492413   error = 1.23e-08
x =  -2.0   suma parcial =  0.22740745   Ai =  0.22740743   error = 1.99e-08
x =  -4.0   suma parcial = -0.02473374   Ai = -0.07026553   error = 4.55e-02
x =  -6.0   suma parcial =  210.26872209   Ai = -0.32914517   error = 2.11e+02
```

3. Cambia `N = 20` por `N = 40` y vuelve a ejecutar. Prueba también `t` en `(-8.0, -10.0)`.

**Qué observar:** en $x=2$ y $x=-2$ la suma de grado 19 coincide con `airy` en 8 cifras, y en $x=-4$ ya se separa en la segunda cifra. En $x=-6$ vale $210$ cuando la función vale $-0{,}33$: los términos grandes de la serie no han empezado a cancelarse. SymPy llama `C2` a $y(0)$ y `C1` a $y'(0)$. Con $N=40$ el punto $-6$ mejora, pero $-10$ sigue mal: con más grados la zona buena crece despacio, y por eso `scipy.special.airy` no usa esta serie para $\lvert x\rvert$ grande.

## La ecuación de Legendre y sus polinomios

La ecuación de Legendre aparece cuando se estudia un campo que depende solo de la distancia a un centro y del ángulo con un eje, como el potencial gravitacional de un cuerpo casi esférico (Adrien-Marie Legendre la introdujo en 1782 para eso). Con $x=\cos\theta$, donde $\theta$ es el ángulo respecto al eje norte-sur, el intervalo $[-1,1]$ es la esfera completa y los puntos singulares $x=\pm1$ son los polos. La deducción desde la ecuación de Laplace corresponde al curso de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html). Aquí se parte de la ecuación:

$$
(1-x^2)\,y''-2x\,y'+\nu(\nu+1)\,y=0.\tag{7.7}
$$

Con $y=\sum a_kx^k$, el coeficiente de $x^k$ en [(7.7)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#eq:ed07-legendre) es $(k+2)(k+1)a_{k+2}-k(k-1)a_k-2ka_k+\nu(\nu+1)a_k$. Como $k(k+1)-\nu(\nu+1)=(k-\nu)(k+\nu+1)$, la recurrencia es

$$
a_{k+2}=\frac{k(k+1)-\nu(\nu+1)}{(k+1)(k+2)}\,a_k=-\frac{(\nu-k)(\nu+k+1)}{(k+1)(k+2)}\,a_k.\tag{7.8}
$$

La relación salta de dos en dos: los pares dependen de $a_0$ y los impares de $a_1$. El radio garantizado en $0$ es 1 (distancia a $\pm1$). Si $\nu=n$ es un **entero**, el factor $(n-k)$ se anula en $k=n$, así que $a_{n+2}=0$ y todos los siguientes de esa paridad también: **la serie de la paridad de $n$ se corta y es un polinomio de grado $n$**. Normalizado con $P_n(1)=1$ se llama **polinomio de Legendre** (*Legendre polynomial*) $P_n$:

| $n$ | $P_n(x)$ |
|---|---|
| 0 | $1$ |
| 1 | $x$ |
| 2 | $\tfrac12(3x^2-1)$ |
| 3 | $\tfrac12(5x^3-3x)$ |
| 4 | $\tfrac18(35x^4-30x^2+3)$ |
| 5 | $\tfrac18(63x^5-70x^3+15x)$ |

Para $n=2$: $a_2=-\frac{2\cdot3}{1\cdot2}a_0=-3a_0$, así que $P_2=a_0(1-3x^2)$, y $P_2(1)=1$ obliga a $a_0=-\tfrac12$. La otra serie de la paridad opuesta no se corta. Sus coeficientes cumplen $a_{k+2}/a_k=1-\tfrac2k+O(k^{-2})$, que se parece a los de una serie armónica y diverge en $x=\pm1$. Es la función de segunda especie $Q_n$, que ya apareció con $n=1$ en el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) y se dispara en los extremos. Si $\nu$ **no** es entero, ninguna solución no nula queda acotada en los dos extremos (se enuncia; el ejercicio 9 prueba un caso, que la serie par diverge en $x=1$). Así que $\nu=n$ entero es la condición para tener una solución regular en toda la esfera.

*Diagrama: **Los polinomios de Legendre.** A la izquierda $P_0$, $P_2$ y $P_4$ (pares); a la derecha $P_1$, $P_3$ y $P_5$ (impares). Todos valen 1 en $x=1$. $P_n$ cruza el eje exactamente $n$ veces en $(-1,1)$ (círculos).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-7))

Estos polinomios tienen dos propiedades notables. La primera es la ortogonalidad.

**Teorema 7.14** (ortogonalidad de los polinomios de Legendre). Si $m\neq n$ son enteros no negativos, $\displaystyle\int_{-1}^{1}P_m(x)P_n(x)\,dx=0$. Se dice que $P_m$ y $P_n$ son **ortogonales** (*orthogonal*) en $[-1,1]$. Además, $\int_{-1}^1P_n^2\,dx=\dfrac{2}{2n+1}$.

**Demostración · [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-ortogonal-legendre).** *Idea:* se escribe la ecuación como $\big((1-x^2)P_n'\big)'=-n(n+1)P_n$ y se resta, multiplicada por el otro polinomio, la misma ecuación para $m$.

Sea $u=1-x^2$. Entonces $(uP_n')'=-n(n+1)P_n$ y $(uP_m')'=-m(m+1)P_m$. Multiplicando la primera por $P_m$, la segunda por $P_n$ y restando:

$$
P_m(uP_n')'-P_n(uP_m')'=\big(m(m+1)-n(n+1)\big)P_mP_n.
$$

El lado izquierdo es $\big(u(P_mP_n'-P_nP_m')\big)'$, porque los términos $uP_m'P_n'$ se cancelan. Integrando de $-1$ a $1$, el lado izquierdo da $\big[u(P_mP_n'-P_nP_m')\big]_{-1}^1=0$, porque $u(\pm1)=0$ y los polinomios son finitos. Por tanto $\big(m(m+1)-n(n+1)\big)\int_{-1}^1P_mP_n=0$. Si $m\neq n$ son enteros no negativos, $m(m+1)\neq n(n+1)$, y la integral es cero. $\blacksquare$

El valor $2/(2n+1)$ sale de la fórmula de Rodrigues (*Rodrigues' formula*), $P_n=\frac1{2^nn!}\frac{d^n}{dx^n}(x^2-1)^n$, y se encuentra en la *Digital Library of Mathematical Functions* ([DLMF](https://dlmf.nist.gov/18.3), biblioteca digital de funciones matemáticas del instituto de metrología de EE. UU.). Se comprueba con la tabla: $\int_{-1}^1P_2^2=\tfrac25$.

∎

La segunda propiedad es sobre los ceros.

**Proposición 7.15** (los ceros de P_n). $P_n$ tiene exactamente $n$ ceros reales, todos simples y dentro de $(-1,1)$.

**Demostración · [Proposición 7.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-raices).** Sean $x_1,\dots,x_k$ los puntos de $(-1,1)$ donde $P_n$ cambia de signo; son a lo sumo $n$ porque $P_n$ es un polinomio de grado $n$. Supón $k<n$ y sea $r(x)=(x-x_1)\cdots(x-x_k)$, de grado $k<n$. Entonces $rP_n$ no cambia de signo en $(-1,1)$ y $\int_{-1}^1rP_n\neq0$. Pero $r$ es combinación de $P_0,\dots,P_k$ (hay un polinomio de cada grado, así que forman base de los polinomios de grado $\le k$), y cada $P_j$ con $j\le k<n$ es ortogonal a $P_n$: la integral es cero. Contradicción. Luego $k=n$: $P_n$ cambia de signo en $n$ puntos de $(-1,1)$, que son sus $n$ ceros, y son simples porque no hay más de $n$. $\blacksquare$

∎

Las raíces de $P_n$ no son números caprichosos: $P_2$ tiene $\pm0{,}577350$; $P_3$, $0$ y $\pm0{,}774597$; $P_4$, $\pm0{,}339981$ y $\pm0{,}861136$; $P_5$, $0$, $\pm0{,}538469$ y $\pm0{,}906180$. Son los nodos de la **cuadratura de Gauss-Legendre** (*Gauss-Legendre quadrature*), un método para integrar numéricamente.

*Diagrama: **La ortogonalidad, vista con áreas.** A la izquierda, el producto $P_2P_3$ en $[-1,1]$: el área positiva (azul) y la negativa (naranja) son iguales y la integral es 0. A la derecha, $P_2^2$ es siempre mayor o igual que cero y su integral vale $2/5$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-8))

> **Laboratorio interactivo: Polinomios de Legendre: mueve el grado y mira sus raíces y su ortogonalidad en [−1, 1]**
>
> Elige los grados $n$ y $m$. La gráfica de arriba dibuja $P_n$ (gruesa) con círculos en sus raíces y $P_m$ (fina); la de abajo, el producto $P_mP_n$, con el área positiva y la negativa sombreadas. La lectura da la integral con la regla de Simpson, la expresión de $P_n$ y las raíces. Arranca con $n=3$ y $m=2$ (la integral es cero, las raíces de $P_3$ son $0$ y $\pm0{,}774597$). Pon $m=n$ y la integral pasa a $2/(2n+1)$. Cuenta las raíces para cada $n$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-lab-3

## La ecuación de Hermite y sus polinomios

La ecuación de Hermite nace en un modelo de la física cuántica: una partícula de masa $m$ sujeta a un resorte, el **oscilador armónico cuántico** (*quantum harmonic oscillator*). Su **función de onda** (*wave function*) $\psi(x)$ tiene el cuadrado $\lvert\psi\rvert^2$ como densidad de probabilidad de hallar la partícula en $x$. La ecuación de Schrödinger (1926) para los estados de energía $E$ dice

$$
-\frac{\hbar^2}{2m}\psi''+\tfrac12m\omega^2x^2\,\psi=E\,\psi,\tag{7.9}
$$

con $\hbar=1{,}0546\cdot10^{-34}$ J·s (la constante de Planck reducida), $\omega$ la frecuencia angular del resorte en rad/s y $E$ la energía en julios. Se miden la posición en unidades de $\ell=\sqrt{\hbar/(m\omega)}$ (en metros) y la energía en unidades de $\hbar\omega$: con $x=\ell\xi$ y $E=\varepsilon\hbar\omega$, como $\hbar^2/(m\ell^2)=\hbar\omega$ y $m\omega^2\ell^2=\hbar\omega$, la ecuación queda sin unidades: $\psi''+(2\varepsilon-\xi^2)\psi=0$. El factor $e^{-\xi^2/2}$ es el que hace que $\psi$ se apague lejos del centro. Se escribe $\psi=e^{-\xi^2/2}h(\xi)$. Entonces $\psi''=e^{-\xi^2/2}(h''-2\xi h'-h+\xi^2h)$, y la ecuación se reduce a

$$
h''-2\xi\,h'+(2\varepsilon-1)\,h=0.
$$

Con $\lambda=\varepsilon-\tfrac12$ y llamando $x$ de nuevo a la variable, es la **ecuación de Hermite**

$$
y''-2x\,y'+2\lambda\,y=0.\tag{7.10}
$$

Con $P=1$ todos los puntos son ordinarios y el radio es infinito. El coeficiente de $x^k$ es $(k+2)(k+1)a_{k+2}-2ka_k+2\lambda a_k$, de donde

$$
a_{k+2}=\frac{2(k-\lambda)}{(k+1)(k+2)}\,a_k.\tag{7.11}
$$

Otra vez la recurrencia salta de dos en dos. Si $\lambda=n$ es un entero no negativo, el factor $k-\lambda$ se anula en $k=n$ y la serie de la paridad de $n$ se corta: queda un polinomio de grado $n$. Con $a_n=2^n$ se llama **polinomio de Hermite** (*Hermite polynomial*) $H_n$ (Charles Hermite, 1864): $H_0=1$, $H_1=2x$, $H_2=4x^2-2$, $H_3=8x^3-12x$, $H_4=16x^4-48x^2+12$.

Para $\lambda=2$: $a_2=\frac{2(0-2)}{1\cdot2}a_0=-2a_0$, y $a_4=\frac{2(2-2)}{3\cdot4}a_2=0$. Con $a_0=1$, $y=1-2x^2=-\tfrac12H_2$. El diagrama sigue los dos hilos de la recurrencia para $\lambda=2$.

*Diagrama: **La serie se corta.** Con $\lambda=2$, la cadena de índices pares ($a_0\to a_2\to a_4\to\cdots$) tiene un factor $2(k-\lambda)$ que se anula en $k=2$: $a_4=0$ y todos los siguientes, así que queda $1-2x^2$, múltiplo de $H_2$. La cadena de los impares, que parte de $a_1$, no tiene ningún factor nulo y no se corta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-9))

> **Laboratorio interactivo: La recurrencia de Hermite: escribe a₀ y a₁ y mira la fórmula de recurrencia generar un coeficiente tras otro; elige el parámetro entero y mira la serie cortarse en un polinomio**
>
> Mueve $a_0$ y $a_1$ y sube el número de coeficientes calculados: la lectura escribe cada paso $a_{k+2}=2(k-\lambda)a_k/((k+1)(k+2))$ con los números puestos. Elige $\lambda$. Con $\lambda$ entero y el dato de la otra paridad en cero, la serie se corta en un polinomio, múltiplo de $H_\lambda$. Arranca con $\lambda=2$, $a_0=1$, $a_1=0$: da $a_2=-2$, $a_4=0$ y $y=-0{,}5\,H_2$. Pon $a_1=1$ (el otro hilo) y mira que ya no se corta y que $y(3)$ se dispara. Después prueba $\lambda=2{,}5$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-lab-4

¿Por qué $\lambda$ **tiene** que ser entero en el oscilador? Si $\lambda$ no es entero, o si es entero pero la serie de la otra paridad está presente, la serie no se corta y $a_{k+2}/a_k\approx2/k$, que es el comportamiento de los coeficientes de $e^{x^2}=\sum x^{2j}/j!$ (donde $a_{2j+2}/a_{2j}=1/(j+1)=2/(2j+2)$). Entonces $h$ crece como $e^{\xi^2}$ y $\psi=e^{-\xi^2/2}h$ como $e^{\xi^2/2}$, que no es una densidad de probabilidad que se pueda normalizar (esto se prueba comparando la recurrencia con la de $e^{x^2}$). Solo queda $\lambda=n$, con $\psi_n=H_n(\xi)e^{-\xi^2/2}$ y

$$
E_n=\Big(n+\tfrac12\Big)\hbar\omega,\qquad n=0,1,2,\dots\tag{7.12}
$$

La energía está **cuantizada** (*quantized*): solo son posibles esos valores, y la partícula nunca está en reposo ($E_0=\tfrac12\hbar\omega$). Para un resorte molecular con $\omega=10^{14}$ rad/s, $\hbar\omega=1{,}0546\cdot10^{-20}$ J, unos $0{,}0658$ eV. Los $\psi_n$ tienen una propiedad que conviene demostrar.

**Teorema 7.16** (ortogonalidad de los polinomios de Hermite). Si $m\neq n$, $\displaystyle\int_{-\infty}^{\infty}H_m(x)H_n(x)\,e^{-x^2}dx=0$, y para $m=n$ la integral vale $2^nn!\sqrt\pi$. Es decir, $H_m$ y $H_n$ son ortogonales con el **peso** (*weight*) $e^{-x^2}$.

**Demostración · [Teorema 7.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-ortogonal-hermite).** Sea $w=e^{-x^2}$. La ecuación [(7.10)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#eq:ed07-hermite) con $\lambda=n$ es $(wH_n')'=-2n\,wH_n$, porque $(wH_n')'=w(H_n''-2xH_n')=-2nwH_n$. Con la misma ecuación para $m$, multiplicando por $H_m$ y $H_n$ y restando:

$$
H_m(wH_n')'-H_n(wH_m')'=2(m-n)\,w\,H_mH_n.
$$

El lado izquierdo es $\big(w(H_mH_n'-H_nH_m')\big)'$. Integrado en todo $\mathbb R$ da $0$, porque $w$ por un polinomio tiende a cero en $\pm\infty$. Así, $2(m-n)\int wH_mH_n=0$, y para $m\neq n$ la integral es cero. El valor $2^nn!\sqrt\pi$ para $m=n$ se encuentra en la [DLMF](https://dlmf.nist.gov/18.3); con $n=2$ es $8\sqrt\pi=14{,}179631$. $\blacksquare$

∎

Al dividir entre $\sqrt{2^nn!\sqrt\pi}$, los $\psi_n=H_ne^{-\xi^2/2}/\sqrt{2^nn!\sqrt\pi}$ cumplen $\int\psi_m\psi_n\,d\xi=\delta_{mn}$: estados distintos son ortogonales y cada uno tiene probabilidad total 1. $H_n$ tiene $n$ ceros reales (se demuestra igual que en Legendre) y $\psi_n$ también. Para $H_4$ están en $\pm0{,}524648$ y $\pm1{,}650680$.

*Diagrama: **Los niveles del oscilador.** La parábola de la energía potencial $V=\xi^2/2$, los niveles $E_n=(n+\tfrac12)\hbar\omega$ (rectas a guiones) y, sobre cada uno, el estado $\psi_n$ con sus $n$ ceros. El estado más bajo, $n=0$, no cruza el eje.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-diagrama-10))

> **Laboratorio interactivo: Hermite y el oscilador cuántico: mueve n y mira H_n(x)e^(−x²/2), sus n ceros y su ortogonalidad con el peso e^(−x²)**
>
> Elige el estado $n$ y otro $m$. La gráfica de arriba pone $V=\xi^2/2$, los niveles $n+\tfrac12$ y los dos estados $\psi_n$ (gruesa) y $\psi_m$ (fina); la de abajo, el producto $\psi_m\psi_n$ con el área positiva y la negativa sombreadas. La lectura da las integrales por Simpson (con y sin el factor de normalización), la energía, los ceros de $H_n$ y los puntos de retorno clásicos $\pm\sqrt{2n+1}$. Arranca con $n=2$ y $m=1$ (integral cero, 2 ceros en $\pm0{,}7071$). Pon $m=n=2$: la integral con peso vale $14{,}1796$ y la de $\psi_2^2$, $1$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#07-lab-5

> **En la práctica.** **Dónde viven estas funciones.** `scipy.special` trae `airy`, `eval_legendre`, `roots_legendre` (los nodos y pesos de la cuadratura de Gauss-Legendre) y `eval_hermite`, que es la de los físicos, la de este capítulo; `eval_hermitenorm` es la de los probabilistas, con $e^{-x^2/2}$ como peso. En SymPy, `dsolve(..., hint="2nd_power_series_ordinary")` aplica el método de este capítulo, y `sympy.legendre` y `sympy.hermite` dan los polinomios. La *Digital Library of Mathematical Functions* ([DLMF](https://dlmf.nist.gov/), del instituto de metrología de EE. UU.) lista todas sus propiedades en los capítulos 9 (Airy), 14 (Legendre) y 18 (polinomios ortogonales, con Hermite). Las funciones de Airy describen la luz cerca de una cáustica (*caustic*, el borde brillante del arcoíris, donde Airy las estudió) y a una partícula cuántica en un campo uniforme. Los polinomios de Legendre sostienen los desarrollos en armónicos esféricos (*spherical harmonics*) del campo gravitacional terrestre y los nodos de la cuadratura de Gauss-Legendre. Los de Hermite dan los estados del oscilador cuántico, que modela vibraciones de moléculas y de la luz.

## Ejercicios

**Ejercicio 7.1** ★☆☆. Halla la recurrencia de $y''-y=0$ con $y=\sum a_nx^n$, y reconoce las dos soluciones.

**Pista.** El coeficiente de $x^n$ es $(n+2)(n+1)a_{n+2}-a_n$. Calcula $a_2,a_4$ con $a_0=1$.

**Solución.** $a_{n+2}=a_n/\big((n+1)(n+2)\big)$. Con $a_0=1$, $a_1=0$: $a_{2k}=1/(2k)!$, que es $\cosh x$. Con $a_0=0$, $a_1=1$: $a_{2k+1}=1/(2k+1)!$, que es $\operatorname{senh}x$. La solución general es $a_0\cosh x+a_1\operatorname{senh}x$, equivalente a $c_1e^x+c_2e^{-x}$.

**Ejercicio 7.2** ★☆☆. Di cuáles son los puntos singulares de cada ecuación: (a) $(x^2-4)y''+y'+xy=0$; (b) $xy''+y=0$; (c) $(x^2+x+1)y''-y=0$; (d) $y''+\operatorname{sen}(x)\,y=0$.

**Pista.** Mira dónde se anula el coeficiente de $y''$, incluyendo raíces complejas. Para (d), recuerda que $\operatorname{sen}$ es analítica en todo $\mathbb R$.

**Solución.** (a) $x=\pm2$. (b) $x=0$. (c) $x^2+x+1=0$ da $x=\tfrac{-1\pm i\sqrt3}2$: dos puntos singulares complejos, a distancia 1 del origen. (d) Ninguno: $p=0$ y $q=\operatorname{sen}x$ son analíticas en todo punto (aunque no sea un polinomio), así que todo punto es ordinario y el radio es infinito.

**Ejercicio 7.3** ★☆☆. Para $(x^2+2x+5)y''+y=0$, da el radio de convergencia garantizado de la serie alrededor de $x_0=0$, de $x_0=-1$ y de $x_0=1$.

**Pista.** Halla las raíces de $x^2+2x+5$ y mide la distancia en el plano complejo desde cada centro.

**Solución.** Las raíces son $-1\pm2i$. Desde $0$: $\sqrt{1+4}=\sqrt5=2{,}236068$. Desde $-1$: $2$. Desde $1$: $\sqrt{4+4}=\sqrt8=2{,}828427$.

**Ejercicio 7.4** ★★☆. Resuelve $y'=2xy$ con una serie y reconoce la función. ¿Cuál es su radio de convergencia?

**Pista.** Con $y=\sum a_nx^n$, $y'=\sum(n+1)a_{n+1}x^n$ y $2xy=\sum2a_{n-1}x^n$.

**Solución.** $(n+1)a_{n+1}=2a_{n-1}$ para $n\ge1$ y $a_1=0$. Todos los impares son cero; $a_{2k}=a_{2k-2}/k$, es decir $a_{2k}=a_0/k!$. Es $y=a_0\sum x^{2k}/k!=a_0e^{x^2}$, con radio infinito (no hay singularidades).

**Ejercicio 7.5** ★★☆. Halla la recurrencia de $y''+xy=0$ (el resorte que se endurece de la apertura) y escribe los primeros términos de las dos soluciones. ¿Cómo se relacionan con las de $y''-xy=0$?

**Pista.** El coeficiente de $x^n$ es $(n+2)(n+1)a_{n+2}+a_{n-1}$.

**Solución.** $a_2=0$ y $a_{n+3}=-a_n/\big((n+2)(n+3)\big)$. Con $a_0=1$: $1-\tfrac{x^3}6+\tfrac{x^6}{180}-\cdots$. Con $a_1=1$: $x-\tfrac{x^4}{12}+\tfrac{x^7}{504}-\cdots$. Son las de Airy con $x$ cambiado por $-x$: si $y(x)$ resuelve $y''-xy=0$, entonces $y(-x)$ resuelve $y''+xy=0$ (la derivada segunda no cambia y el término $xy$ cambia de signo). Por eso $y(t)=c_1\mathrm{Ai}(-t)+c_2\mathrm{Bi}(-t)$ en la apertura.

**Ejercicio 7.6** ★★☆. Con la recurrencia de Legendre, halla $P_3$ y comprueba que cumple $P_3(1)=1$.

**Pista.** Con $n=3$, parte de $a_1=1$ (los impares): $a_3=\frac{1\cdot2-12}{2\cdot3}a_1$. Después normaliza.

**Solución.** $a_3=-\tfrac{10}6=-\tfrac53$ y $a_5=\frac{3\cdot4-12}{4\cdot5}a_3=0$. La serie es $x-\tfrac53x^3$, cuyo valor en $1$ es $-\tfrac23$. Se multiplica por $-\tfrac32$: $P_3=\tfrac52x^3-\tfrac32x=\tfrac12(5x^3-3x)$ y $P_3(1)=1$.

**Ejercicio 7.7** ★★☆. Con la recurrencia de Hermite, halla $H_4$ con coeficiente director $2^4=16$ y comprueba que $y''-2xy'+8y=0$.

**Pista.** Con $\lambda=4$ y $a_0$ libre: $a_2=\frac{2(0-4)}{2}a_0$, $a_4=\frac{2(2-4)}{12}a_2$.

**Solución.** $a_2=-4a_0$ y $a_4=-\tfrac13a_2=\tfrac43a_0$. Para $a_4=16$ se toma $a_0=12$: $H_4=16x^4-48x^2+12$. Comprobación: $H_4''=192x^2-96$ y $-2xH_4'=-2x(64x^3-96x)=-128x^4+192x^2$; con $8H_4=128x^4-384x^2+96$ la suma es $0$.

**Ejercicio 7.8** ★★★. Demuestra que $P_n(-x)=(-1)^nP_n(x)$ y que $\int_{-1}^1P_n\,dx=0$ para $n\ge1$.

**Pista.** La recurrencia relaciona solo coeficientes de la misma paridad. Para la integral, mira $P_0=1$.

**Solución.** $P_n$ tiene solo potencias de la paridad de $n$ (la serie de la otra paridad no se usa), así que $P_n(-x)=(-1)^nP_n(x)$. Para la integral, $P_0=1$ y, por la ortogonalidad del [Teorema 7.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html#ed07-ortogonal-legendre), $\int_{-1}^1P_n=\int_{-1}^1P_nP_0=0$ si $n\ge1$.

**Ejercicio 7.9** ★★★. Demuestra que si $\nu$ no es entero, la serie par de la ecuación de Legendre diverge en $x=1$.

**Pista.** Con $k=2j$, la razón entre términos es $1-\tfrac1j+O(j^{-2})$. Usa el criterio de Gauss (o compara con la serie armónica).

**Solución.** Con $b_j=a_{2j}$: $\dfrac{b_{j+1}}{b_j}=\dfrac{(2j-\nu)(2j+\nu+1)}{(2j+1)(2j+2)}=1-\dfrac{4j+2+\nu(\nu+1)}{(2j+1)(2j+2)}=1-\dfrac1j+O(j^{-2})$. Como $\nu$ no es entero, ningún factor se anula y, desde algún $j$, todos los $b_j$ tienen el mismo signo. El criterio de Gauss con $\mu=1\le1$ da divergencia de $\sum b_j$, que es la serie en $x=1$ (y en $x=-1$).

## Con la IA

### Prompt para la IA: Ponme a prueba: recurrencias

```
Dame tres ecuaciones lineales de segundo orden con coeficientes polinomiales. Para cada una, yo diré cuáles son sus puntos singulares, qué radio garantiza el teorema en un centro que tú elijas y escribiré la recurrencia. Corrige mis respuestas y avísame si olvido las singularidades complejas.
```

### Prompt para la IA: Revisa mi demostración de la ortogonalidad

```
Voy a escribir paso a paso por qué los polinomios de Hermite H_m y H_n son ortogonales con el peso e^(−x²). Señala el primer paso que no esté justificado (en especial el término de frontera) sin darme la demostración correcta.
```

## La idea clave

Una serie de potencias en un punto ordinario convierte la ecuación en una fórmula de recurrencia entre los coeficientes, con $a_0$ y $a_1$ libres, y el teorema garantiza que la serie converge al menos hasta la singularidad compleja más cercana. Con Airy no hay solución elemental y la serie es la solución. Con Legendre y Hermite, un parámetro entero hace que la serie se corte en un polinomio, y esos polinomios son ortogonales (con peso 1 y con peso $e^{-x^2}$). **Una serie de potencias convierte la ecuación diferencial en una recurrencia para los coeficientes.**

## Pruébate

### Pruébate

- **¿Cuándo es $x_0$ un punto ordinario de $Py''+Qy'+Ry=0$ con polinomios sin raíz común?**
  Respuesta: Cuando $P(x_0)\neq0$; los puntos singulares son las raíces de $P$, también las complejas.
- **¿Por qué quedan $a_0$ y $a_1$ libres en la serie?**
  Respuesta: Porque son $y(x_0)$ e $y'(x_0)$, los dos datos iniciales de una ecuación de orden 2; la recurrencia determina todos los demás.
- **¿Qué radio de convergencia garantiza el teorema?**
  Respuesta: La distancia, en el plano complejo, desde $x_0$ hasta el punto singular más cercano.
- **¿Por qué converge en toda la recta la serie de Airy?**
  Respuesta: Porque $P=1$ no se anula y, además, $\lvert a_{n+3}/a_n\rvert=1/((n+2)(n+3))\to0$.
- **¿Qué hace que la serie de Legendre se corte en un polinomio?**
  Respuesta: Que $\nu=n$ sea entero: el factor $(n-k)$ de la recurrencia se anula en $k=n$.
- **¿Por qué son ortogonales $P_m$ y $P_n$?**
  Respuesta: Porque $(1-x^2)$ se anula en $\pm1$ y el término de frontera desaparece, así que $(m(m+1)-n(n+1))\int P_mP_n=0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si $p$ y $q$ son analíticas en $x_0$, el teorema garantiza el radio. ¿Qué dice el teorema de Fuchs cuando $x_0$ es singular y qué condición pide para que haya una solución en serie?
   Pista: busca «Fuchs theorem» y «regular singular point».
2. Los polinomios de Legendre tienen una función generatriz: una serie en $t$ cuya suma es $1/\sqrt{1-2xt+t^2}$. ¿Qué significa físicamente?
   Pista: busca «Legendre polynomials generating function» y «gravitational potential».
3. Los nodos de la cuadratura de Gauss-Legendre son las raíces de $P_n$. ¿Por qué esa elección integra exactamente polinomios de grado hasta $2n-1$?
   Pista: busca «Gaussian quadrature Legendre».
4. Los polinomios de Hermite también tienen una función generatriz. ¿Cuál es y cómo se obtiene de ella la recurrencia $H_{n+1}=2xH_n-2nH_{n-1}$?
   Pista: busca «Hermite polynomials generating function».
5. ¿Qué son los armónicos esféricos y qué papel hacen en ellos los polinomios de Legendre?
   Pista: busca «spherical harmonics» y «associated Legendre functions».
6. ¿Qué es el algoritmo de Kovacic y cómo decide si una ecuación $y''=r(x)\,y$ tiene soluciones liouvillianas?
   Pista: busca «Kovacic algorithm».

## Para saber más

### Para saber más

- [Power series solution of differential equations](https://en.wikipedia.org/wiki/Power_series_solution_of_differential_equations) · el método con ejemplos, en inglés
- [Series solutions of differential equations](https://tutorial.math.lamar.edu/Classes/DE/SeriesSolutions.aspx) · apuntes con ejemplos resueltos de puntos ordinarios, en inglés
- [Airy function](https://en.wikipedia.org/wiki/Airy_function) · definición, propiedades y aplicaciones, en inglés
- [Airy functions, DLMF capítulo 9](https://dlmf.nist.gov/9) · referencia completa, en inglés
- [Legendre polynomials](https://en.wikipedia.org/wiki/Legendre_polynomials) · ortogonalidad, función generatriz y fórmula de Rodrigues, en inglés
- [Hermite polynomials](https://en.wikipedia.org/wiki/Hermite_polynomials) · las dos convenciones y el oscilador cuántico, en inglés
- [Orthogonal polynomials, DLMF capítulo 18](https://dlmf.nist.gov/18) · tablas de normas, recurrencias y ceros, en inglés
- [scipy.special](https://docs.scipy.org/doc/scipy/reference/special.html) · funciones de Airy, Legendre y Hermite, en inglés
- [Ordinary differential equations, SymPy](https://docs.sympy.org/latest/modules/solvers/ode.html) · dsolve y el método de series, en inglés

---

# Puntos singulares regulares: Frobenius, Bessel y la hipergeométrica

*Un tambor circular vibra con una forma que no es un seno ni una exponencial: su perfil radial es una función de Bessel, solución de una ecuación cuyos coeficientes se van al infinito en el centro. Allí las series de potencias del capítulo anterior fallan, y hace falta una idea más: buscar la solución como una potencia $x^r$ multiplicada por una serie, con $r$ que sale de una ecuación indicial. Este capítulo desarrolla el método de Frobenius, demuestra los tres casos de la segunda solución (con su logaritmo), construye las funciones de Bessel y de Legendre, las ordena con la ecuación hipergeométrica y termina con un punto singular donde el método falla y la serie solo aproxima: la serie asintótica de Euler.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un tambor circular de radio $a$ se golpea en el centro. La membrana (*membrane*) tiene una tensión $\tau$ (en N/m) y una densidad $\sigma$ (en kg/m²), y el desplazamiento vertical $u(r,t)$ de cada punto, a distancia $r$ del centro, obedece la ecuación de ondas (*wave equation*, la que describe cómo viaja una perturbación) $\sigma\,u_{tt}=\tau\,(u_{rr}+u_r/r)$ (el desarrollo está en [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html)). Un **modo normal** (*normal mode*) es un movimiento $u=R(r)\cos\omega t$ en que todos los puntos oscilan a la vez. Al sustituir queda

$$
R''+\frac1r R'+k^2R=0,\qquad k^2=\frac{\sigma\omega^2}{\tau}\ \ (\text{en m}^{-2}),
$$

y con $x=kr$ y $y(x)=R(r)$ esto es $x^2y''+xy'+x^2y=0$: la ecuación de Bessel de orden $0$. Si la membrana vibra también con $\cos\nu\theta$ alrededor del centro, aparece $-\nu^2$ en el último coeficiente. El borde está fijo, $R(a)=0$, así que $ka$ tiene que ser un cero de la solución que no se va al infinito en el centro.

**Observación 8.1** (La galería). **Bessel** $x^2y''+xy'+(x^2-\nu^2)y=0$ entra aquí, con la membrana del tambor como motivación. **Legendre** $(1-x^2)y''-2xy'+n(n+1)y=0$, **Hermite** y **Airy** entraron en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html), donde se resolvieron con series de potencias en los puntos ordinarios; aquí vuelve Legendre en los puntos $\pm1$.

El problema es que los coeficientes de $y''+\frac1xy'+\bigl(1-\frac{\nu^2}{x^2}\bigr)y=0$ se van al infinito en $x=0$, justo donde se pide la solución. El método del [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html) supone que $p$ y $q$ son analíticas, y aquí no lo son. Para ciertas ecuaciones de este tipo las soluciones se parecen a $\sqrt x$ o a $\ln x$, que no son series de potencias.

*Diagrama: **Los modos de un tambor.** Arriba, tres modos con simetría radial vistos desde arriba: azul donde la membrana sube, naranja donde baja, y a guiones la línea nodal (la membrana no se mueve). Abajo, el perfil radial $J_0(\alpha_kr)$ de cada modo, con $\alpha_k$ los ceros de $J_0$ ($2{,}404826$; $5{,}520078$; $8{,}653728$): vale $0$ en el borde $r=1$. Las frecuencias son proporcionales a $\alpha_k$ ($1$; $2{,}2954$; $3{,}5985$), así que no forman una serie armónica como en una cuerda.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-1))

Hace falta saber qué clase de punto es $x=0$, qué buscar allí y cómo decidirlo. Se supone el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html) y las [series de potencias](https://aaramirez.github.io/mate-sucesiones-y-series/09-series-de-potencias.html) del curso de Sucesiones y series.

## Puntos singulares regulares e irregulares

Se escribe la ecuación en forma normal, $y''+p(x)y'+q(x)y=0$. Un punto $x_0$ es **ordinario** (*ordinary point*) si $p$ y $q$ son analíticas en él (cap. 7). Si no, es **singular** (*singular point*), y hay dos clases.

**Definición 8.2** (punto singular regular e irregular). Un punto singular $x_0$ es **regular** (*regular singular point*) si $(x-x_0)\,p(x)$ y $(x-x_0)^2q(x)$ son analíticas en $x_0$, es decir, si $p$ tiene a lo sumo un **polo simple** (*simple pole*) y $q$ a lo sumo un **polo doble** (*double pole*). Un polo de orden $k$ es un punto donde la función se va al infinito como $1/(x-x_0)^k$. Si no, es **irregular** (*irregular singular point*).

Con $x_0=0$ la ecuación regular es $x^2y''+xP(x)y'+Q(x)y=0$, con $P=xp$ y $Q=x^2q$ analíticas. Ahí cabe Bessel ($P=1$, $Q=x^2-\nu^2$). Legendre es regular en $x=1$: $(x-1)p=\dfrac{2x}{1+x}$ y $(x-1)^2q=-n(n+1)\dfrac{x-1}{1+x}$ son analíticas, y lo mismo en $-1$. El punto $x=0$ de $x^3y''+xy'+y=0$, en cambio, es irregular, porque $x^2q=1/x$ no es analítica; en $x^2y''+y'+y=0$, el término $p=1/x^2$ tiene polo doble. Hermite y Airy son ordinarias en todo punto finito y tienen su singularidad en el infinito, que ahí es irregular.

*Diagrama: **Clasificar un punto.** Si $p$ y $q$ son analíticas en $x_0$, es ordinario. Si no, se miran $(x-x_0)p$ y $(x-x_0)^2q$: si son analíticas, es singular regular; si no, singular irregular. Abajo, los ejemplos del capítulo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-2))

Lo que distingue los dos casos es lo que se puede esperar de las soluciones. Cerca de un punto regular se comportan como una potencia $x^r$ (con $r$ real o complejo) por una función analítica, quizá con un término $\ln x$. Cerca de uno irregular pueden tener un comportamiento más violento, como $e^{1/x}$, y ahí no hay una serie de potencias que valga, como se ve en la última sección.

## El método de Frobenius y la ecuación indicial

Ferdinand Georg Frobenius publicó el método en 1873. La idea es probar una solución de la forma $y=x^r\sum_{n\ge0}a_nx^n$ con $a_0\ne0$, donde $r$ no tiene por qué ser entero. Se trabaja con $x>0$; para $x<0$ se cambia $x^r$ por $\lvert x\rvert^r$.

**Definición 8.3** (ecuación indicial). Sea $x^2y''+xP(x)y'+Q(x)y=0$ con $P(x)=\sum p_kx^k$ y $Q(x)=\sum q_kx^k$ convergentes cerca de $0$. Su **ecuación indicial** (*indicial equation*) es $F(r)=0$, con

$$
F(r)=r(r-1)+p_0r+q_0 .\tag{8.1}
$$

**Proposición 8.4** (la recurrencia de Frobenius). Si $y=x^r\sum a_nx^n$ resuelve la ecuación con $a_0\ne0$, entonces $F(r)=0$ y, para $n\ge1$,

$$
F(r+n)\,a_n=-\sum_{k=1}^{n}\big[(r+n-k)\,p_k+q_k\big]\,a_{n-k}.\tag{8.2}
$$

Recíprocamente, si $F(r)=0$ y los $a_n$ cumplen esta recurrencia, la serie resuelve la ecuación (en el intervalo donde converge).

**Demostración · [Proposición 8.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-recurrencia).** *Idea:* se sustituye y se iguala a cero el coeficiente de cada potencia de $x$.

Derivando término a término, $x^2y''=\sum(n+r)(n+r-1)a_nx^{n+r}$. El producto $xPy'=\sum_m\sum_kp_k(m+r)a_mx^{m+k+r}$ tiene, en $x^{n+r}$, el coeficiente $\sum_{k=0}^np_k(n-k+r)a_{n-k}$; y $Qy$ tiene $\sum_{k=0}^nq_ka_{n-k}$. El coeficiente de $x^{n+r}$ en la ecuación es entonces

$$
(n+r)(n+r-1)a_n+\sum_{k=0}^n\big[(n-k+r)p_k+q_k\big]a_{n-k}=0 .
$$

El término $k=0$ da $\big[(n+r)(n+r-1)+p_0(n+r)+q_0\big]a_n=F(n+r)\,a_n$. Con $n=0$ queda $F(r)a_0=0$, y como $a_0\ne0$, $F(r)=0$. Con $n\ge1$ queda [(8.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-rec). Cada paso es una equivalencia, de modo que el recíproco vale. $\blacksquare$

∎

La ecuación indicial es de segundo grado: tiene dos raíces $r_1\ge r_2$ (si son reales), con $r_1+r_2=1-p_0$. Para la mayor, la recurrencia siempre se puede resolver.

**Teorema 8.5** (la primera solución de Frobenius). Sean $r_1\ge r_2$ las raíces reales de $F$ y $\rho$ el menor de los radios de convergencia de $P$ y $Q$. Entonces existe una solución $y_1=x^{r_1}\sum_{n\ge0}a_nx^n$, con $a_0=1$, cuya serie converge para $\lvert x\rvert<\rho$.

**Demostración · [Teorema 8.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-frobenius).** Los coeficientes existen: como $F(r)=(r-r_1)(r-r_2)$, para $n\ge1$ es $F(r_1+n)=n\,(n+r_1-r_2)>0$, y la recurrencia [(8.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-rec) con $r=r_1$ determina cada $a_n$ de los anteriores. Por [Proposición 8.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-recurrencia), la serie formal resuelve la ecuación. Que converge para $\lvert x\rvert<\rho$ se enuncia sin demostración (Fuchs; se prueba con una serie mayorante, como la del radio de convergencia del cap. 7). $\blacksquare$

∎

Si las raíces son complejas, $\alpha\pm i\beta$, las soluciones reales son $x^\alpha\cos(\beta\ln x)$ y $x^\alpha\operatorname{sen}(\beta\ln x)$ por una serie, porque $x^{\alpha+i\beta}=x^\alpha e^{i\beta\ln x}$.

**Ejemplo 8.6** (2x²y″ + 3xy′ − (1 + x)y = 0). Dividida entre $2$ queda $x^2y''+x\,\tfrac32\,y'-\tfrac12(1+x)y=0$, con $p_0=\tfrac32$, $q_0=-\tfrac12$, $q_1=-\tfrac12$ y los demás coeficientes nulos. Entonces $F(r)=r^2+\tfrac12r-\tfrac12=(r-\tfrac12)(r+1)$, con raíces $r_1=\tfrac12$ y $r_2=-1$. La recurrencia es $F(r+n)\,a_n=\tfrac12a_{n-1}$. Con $r=\tfrac12$, $F(\tfrac12+n)=n(n+\tfrac32)$, y $a_n=\dfrac{a_{n-1}}{n(2n+3)}$, de modo que

$$
y_1=x^{1/2}\Big(1+\frac x5+\frac{x^2}{70}+\frac{x^3}{1890}+\cdots\Big).
$$

La serie converge para todo $x$, porque $P$ y $Q$ son polinomios.

Queda una pregunta: una ecuación de segundo orden tiene dos soluciones independientes, y la serie de la raíz mayor da una. ¿Qué forma tiene la segunda?

> **Laboratorio interactivo: Ecuación indicial: elige los coeficientes cerca del punto singular, mira las dos raíces y decide qué tipo de segunda solución hace falta**
>
> Elige una ecuación $x^2y''+xP(x)y'+Q(x)y=0$ (o mueve los coeficientes $p_0,q_0,p_1,q_1,p_2,q_2$ de $P$ y $Q$) y mira la ecuación indicial y sus raíces. Antes de pulsar «Comprobar», decide si la segunda solución es otra serie $x^r\sum b_nx^n$ o lleva un logaritmo. La página compara con tu predicción, cuenta tus aciertos y, si hace falta, muestra dónde se atasca la recurrencia de la raíz menor. Arranca con la galería: Bessel con $\nu=\tfrac12$, $p_0=1$, $q_0=-\tfrac14$, $q_2=1$.
>
> Mueve los coeficientes (o elige una ecuación), mira las dos raíces de la ecuación indicial y decide antes de comprobar. Arranca con la galería: Bessel con ν = ½, donde las raíces son ½ y −½. Con p₀ = 1 y q₀ = −ν² salen las raíces ±ν.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-lab-1

## Los tres casos de raíces indiciales y el logaritmo

Con la raíz menor $r_2$ el argumento de la sección anterior puede fallar: $F(r_2+n)=n\,(n-N)$ se anula en $n=N$ si la diferencia $N=r_1-r_2\ge0$ es un entero. La respuesta depende justamente de $N$. Para probarla se usa la reducción de orden del [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html): conocida $y_1$, otra solución es $y_2=y_1\int\dfrac{W}{y_1^2}\,dx$, con $W=e^{-\int p}$ el wronskiano de Abel.

**Teorema 8.7** (los tres casos). Sean $r_1\ge r_2$ las raíces reales de la ecuación indicial, $N=r_1-r_2$ y $y_1$ como en [Teorema 8.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-frobenius). Hay una segunda solución $y_2$, independiente de $y_1$, de esta forma, y todas las series convergen también para $\lvert x\rvert<\rho$ (se enuncia sin demostración, como en [Teorema 8.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-frobenius)):

1. **$N$ no es un entero:** $y_2=x^{r_2}\sum_{n\ge0}b_nx^n$, con $b_0=1$.
2. **$N=0$ (raíz doble):** $y_2=y_1\ln x+x^{r_1}\sum_{n\ge1}b_nx^n$.
3. **$N$ es un entero positivo:** $y_2=C\,y_1\ln x+x^{r_2}\sum_{n\ge0}b_nx^n$, con $b_0=1$ y una constante $C$ que puede ser cero. Vale $C=0$ si y solo si el lado derecho de la recurrencia [(8.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-rec) con $r=r_2$ se anula en $n=N$.

**Demostración · [Teorema 8.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-tres-casos).** *Idea:* en la reducción de orden aparece una integral de $x^{-N-1}$ por una serie, y su término $x^{-1}$ produce el logaritmo.

Sea $y_1=x^{r_1}h(x)$, con $h$ analítica y $h(0)=1$. Como $p=P/x=p_0/x+p_1+p_2x+\cdots$, es $\int p=p_0\ln x+g(x)$ con $g$ analítica y $g(0)=0$, así que $W=x^{-p_0}w(x)$ con $w=e^{-g}$ analítica y $w(0)=1$. Como $r_1+r_2=1-p_0$, resulta $-p_0-2r_1=r_2-r_1-1=-N-1$, y

$$
\frac{W}{y_1^2}=x^{-N-1}u(x),\qquad u=\frac{w}{h^2}=\sum_{k\ge0}u_kx^k,\quad u_0=1 .
$$

Se integra término a término. Si $N$ no es un entero, $\int x^{k-N-1}dx=\dfrac{x^{k-N}}{k-N}$ para todo $k$, y

$$
y_2=y_1\,x^{-N}\sum_{k\ge0}\frac{u_k}{k-N}x^k=x^{r_2}\,h(x)\sum_{k\ge0}\frac{u_k}{k-N}x^k,
$$

una potencia $x^{r_2}$ por una serie con primer coeficiente $-u_0/N\ne0$: es el caso 1 (normalizado). Si $N$ es un entero, el término $k=N$ da $u_N\int x^{-1}dx=u_N\ln x$, y los demás se integran como antes:

$$
y_2=u_N\,y_1\ln x+x^{r_2}h(x)\sum_{k\ne N}\frac{u_k}{k-N}x^k .
$$

Para $N=0$ es $u_0=1$ y queda el caso 2. Para $N\ge1$ es el caso 3, con $C=u_N$ y primer coeficiente $-u_0/N\ne0$. En cualquier caso $y_2$ es independiente de $y_1$ por ser $y_2/y_1$ no constante.

Falta el criterio de $C$. Si el lado derecho de [(8.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-rec) se anula en $n=N$ con $r=r_2$, la ecuación $0\cdot a_N=0$ deja libre a $a_N$ y la recurrencia da una serie de Frobenius para $r_2$, sin logaritmo, $z=x^{r_2}\sum a_nx^n$. Como $y_1,y_2$ son una base, $z=\alpha y_1+\beta y_2$ con $\beta\ne0$ (si no, $z$ sería múltiplo de $y_1$, que empieza con $x^{r_1}$, y no con $x^{r_2}$). Despejando, $\beta u_N\,y_1\ln x$ sería una serie $x^{r_2}\sum c_nx^n$, y entonces $\ln x=x^{r_2-r_1}\cdot(\text{cociente de series})$, imposible: $\ln x$ no está acotada y, sin embargo, crece más despacio que toda potencia $x^{-m}$. Por tanto $C=u_N=0$. Al revés, si $C=0$, $y_2=x^{r_2}\sum b_nx^n$ es una serie de Frobenius y cumple la recurrencia, cuya ecuación en $n=N$ es $0\cdot b_N=(\text{lado derecho})$, así que este se anula. $\blacksquare$

∎

*Diagrama: **Tres casos, tres formas.** El polinomio $F(r)$ con sus raíces (círculos): a la izquierda, raíces $\tfrac12$ y $-1$ (el ejemplo de la sección anterior), diferencia $\tfrac32$ y dos series; al centro, la raíz doble $r=1$ de la ecuación de Euler $x^2y''-xy'+y=0$, con $y_1=x$ y $y_2=x\ln x$; a la derecha, raíces $\pm1$, diferencia entera $2$, y un logaritmo si el coeficiente $C$ no se anula.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-3))

Las dos ecuaciones de Bessel de orden $\tfrac12$ y $1$ muestran bien la diferencia dentro del caso 3. Para $x^2y''+xy'+(x^2-\nu^2)y=0$ (con $p_0=1$, $q_0=-\nu^2$, $q_2=1$ y los demás nulos) es $F(r)=r^2-\nu^2$, con raíces $\pm\nu$, y la recurrencia es $\big[(r+n)^2-\nu^2\big]a_n=-a_{n-2}$, que salta de dos en dos. Con $\nu=\tfrac12$ y $r_2=-\tfrac12$ es $n(n-1)a_n=-a_{n-2}$: en $n=1$ queda $0\cdot a_1=0$, el lado derecho se anula y $C=0$, aunque $N=1$ es un entero. Con $\nu=1$ y $r_2=-1$ es $n(n-2)a_n=-a_{n-2}$: en $n=2$ queda $0\cdot a_2=-a_0\ne0$, y $C\ne0$.

La raíz doble siempre lleva logaritmo. En la ecuación de Euler $x^2y''-xy'+y=0$ ($F(r)=(r-1)^2$) las dos soluciones son $x$ y $x\ln x$, el caso que se vio en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) con $x=e^t$.

*Diagrama: **El método de Frobenius.** Se normaliza, se escribe la ecuación indicial, se resuelve la recurrencia con la raíz mayor ($y_1$ siempre existe) y la diferencia de las raíces decide la forma de la segunda solución: dos series, un logaritmo siempre (raíz doble) o un logaritmo con coeficiente $C$ que puede anularse (diferencia entera).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-4))

## La ecuación de Bessel y las funciones de Bessel de primera y segunda especie

Friedrich Bessel estudió esta ecuación en 1824 al calcular las perturbaciones de los planetas. Aquí $\nu\ge0$ es el **orden**. Con $r=\nu$ la recurrencia $n(n+2\nu)a_n=-a_{n-2}$ deja $a_1=0$ (porque $(1+2\nu)a_1=0$) y por tanto todos los impares. Para los pares, con $n=2m$, $a_{2m}=-\dfrac{a_{2m-2}}{4m(m+\nu)}$. Se normaliza con la **función gamma** (*gamma function*) $\Gamma$, que cumple $\Gamma(z+1)=z\,\Gamma(z)$ y $\Gamma(n+1)=n!$.

**Definición 8.8** (función de Bessel de primera especie). Para $\nu\ge0$, la **función de Bessel de primera especie** (*Bessel function of the first kind*) es

$$
J_\nu(x)=\sum_{m=0}^\infty\frac{(-1)^m}{m!\,\Gamma(m+\nu+1)}\Big(\frac x2\Big)^{2m+\nu}.\tag{8.3}
$$

**Proposición 8.9** (la serie de J de ν resuelve la ecuación de Bessel). La serie [(8.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-bessel) converge para todo $x$ y resuelve $x^2y''+xy'+(x^2-\nu^2)y=0$. Vale $J_0(0)=1$ y $J_\nu(0)=0$ si $\nu>0$.

**Demostración · [Proposición 8.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-bessel-sol).** Se toma $a_0=\dfrac1{2^\nu\Gamma(\nu+1)}$ en la solución de Frobenius con $r=\nu$. La recurrencia da $a_{2m}=\dfrac{(-1)^m a_0}{4^m\,m!\,(\nu+1)(\nu+2)\cdots(\nu+m)}$ y, como $\Gamma(m+\nu+1)=(\nu+m)\cdots(\nu+1)\Gamma(\nu+1)$, esto es $\dfrac{(-1)^m}{2^{2m+\nu}\,m!\,\Gamma(m+\nu+1)}$, el coeficiente de $x^{2m+\nu}$ en [(8.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-bessel). Los polinomios $P=1$ y $Q=x^2-\nu^2$ tienen radio infinito, y por [Teorema 8.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-frobenius) la serie converge siempre. $\blacksquare$

∎

*Diagrama: **$J_0$, $J_1$ y $J_2$.** Arrancan en $1$, $0$ y $0$ y oscilan con amplitud que decae como $\sqrt{2/(\pi x)}$ (curvas punteadas). Los círculos son los ceros, con los primeros de cada una: $J_0$, $2{,}4048$; $5{,}5201$; $8{,}6537$. $J_1$, $3{,}8317$; $7{,}0156$; $10{,}1735$. $J_2$, $5{,}1356$; $8{,}4172$; $11{,}6198$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-5))

Los valores elementales sorprenden. Con $\nu=\tfrac12$ no hace falta la serie:

**Proposición 8.10** (J de orden un medio es elemental). $J_{1/2}(x)=\sqrt{\dfrac{2}{\pi x}}\operatorname{sen}x$ y $J_{-1/2}(x)=\sqrt{\dfrac{2}{\pi x}}\cos x$.

**Demostración · [Proposición 8.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-j-medio).** Se sustituye $y=x^{-1/2}u$ en la ecuación con $\nu=\tfrac12$. De $y'=x^{-1/2}u'-\tfrac12x^{-3/2}u$ y $y''=x^{-1/2}u''-x^{-3/2}u'+\tfrac34x^{-5/2}u$ resulta

$$
x^2y''+xy'+\big(x^2-\tfrac14\big)y=x^{3/2}u''+\big(\tfrac34-\tfrac12-\tfrac14\big)x^{-1/2}u+x^{3/2}u=x^{3/2}(u''+u).
$$

Entonces $y=x^{-1/2}(A\operatorname{sen}x+B\cos x)$. Cerca de $0$, $J_{1/2}\approx a_0x^{1/2}$ con $a_0=\dfrac1{\sqrt2\,\Gamma(3/2)}=\sqrt{2/\pi}$ (pues $\Gamma(\tfrac32)=\tfrac12\sqrt\pi$), y $x^{-1/2}A\operatorname{sen}x\approx Ax^{1/2}$: $A=\sqrt{2/\pi}$ y $B=0$. La serie [(8.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-bessel) con $\nu=-\tfrac12$ empieza con $x^{-1/2}$ y su valor $a_0x^{-1/2}\approx\sqrt{2/\pi}\,x^{-1/2}$ fija $B=\sqrt{2/\pi}$; y como esa serie solo tiene potencias $x^{-1/2+2m}$, $A=0$. $\blacksquare$

∎

La misma sustitución $y=x^{-1/2}u$ en la ecuación de cualquier orden da

$$
u''+\Big(1+\frac{\tfrac14-\nu^2}{x^2}\Big)u=0 ,\tag{8.4}
$$

que se parece a $u''+u=0$ cuando $x$ es grande: eso anuncia que $J_\nu$ es un coseno amortiguado por $x^{-1/2}$. Con $\nu=\tfrac12$ el término se anula y es exacto.

*Diagrama: **La serie de $J_0$ término a término.** $J_0$ (verde) contra las sumas parciales de $2$, $3$, $4$ y $6$ términos (naranja a guiones). Cada una se pega bien cerca de $0$ y se despega después, y cuantos más términos, más lejos se pega.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-6))

> **Laboratorio interactivo: Frobenius término a término: mira la serie $x^\nu\sum a_nx^{2n}$ de la ecuación de Bessel construirse coeficiente a coeficiente y pegarse a $J_\nu$ cerca de $0$**
>
> Mueve el orden $\nu$ y el número de términos (o usa los botones para agregarlos uno a uno). La gráfica de arriba pone la suma parcial junto a $J_\nu$; la de abajo, el logaritmo del error. La lectura lista los coeficientes $a_0,a_2,\dots$ que salen de la recurrencia, hasta dónde la suma está a menos de $0{,}01$ de $J_\nu$ y su valor en el primer cero. Arranca con $\nu=0$ y tres términos: $a_0=1$, $a_2=-0{,}25$, $a_4=0{,}015625$ y primer cero $2{,}404826$.
>
> La serie es x^ν·(a₀ + a₂x² + a₄x⁴ + …) con aₙ·n(n + 2ν) = −aₙ₋₂ (solo las potencias pares). Arranca en ν = 0 con 3 términos: agrega uno a uno y mira hasta dónde se pega a J₀.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-lab-2

Con $\nu$ no entero, $J_{-\nu}$ (la serie con $-\nu$) es otra solución, independiente de $J_\nu$ porque sus comportamientos en $0$ son $x^{\nu}$ y $x^{-\nu}$. Con $\nu$ entero no sirve: $1/\Gamma$ se anula en los enteros no positivos, así que los términos con $m<n$ desaparecen y, con $m=k+n$, $J_{-n}=(-1)^nJ_n$. Es el caso 2 ($\nu=0$) o el 3 ($\nu\ge1$) del teorema [Teorema 8.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-tres-casos), y la segunda solución lleva logaritmo.

**Definición 8.11** (función de Bessel de segunda especie). Para $\nu$ no entero, la **función de Bessel de segunda especie** (*Bessel function of the second kind*, de Weber o de Neumann) es

$$
Y_\nu(x)=\frac{J_\nu(x)\cos\nu\pi-J_{-\nu}(x)}{\operatorname{sen}\nu\pi},
$$

una combinación lineal de $J_\nu$ y $J_{-\nu}$, y por tanto solución. Para $\nu=n$ entero se define como el límite $\nu\to n$, que existe y también resuelve la ecuación.

No se demuestra que el límite exista; sí se usa que la combinación $Y_\nu$ es independiente de $J_\nu$ (su wronskiano es $2/(\pi x)$). Para $\nu=0$ el desarrollo es

$$
Y_0(x)=\frac2\pi\Big[\big(\ln\tfrac x2+\gamma\big)J_0(x)+\sum_{m\ge1}(-1)^{m+1}H_m\frac{(x/2)^{2m}}{(m!)^2}\Big],
$$

con $\gamma=0{,}577216$ la constante de Euler-Mascheroni y $H_m=1+\tfrac12+\cdots+\tfrac1m$. Para $\nu>0$, $Y_\nu$ se comporta como $x^{-\nu}$ cerca de $0$. En ambos casos **$Y_\nu$ no está acotada en $0$**. Por eso, cuando la membrana del tambor tiene centro, solo $J_\nu$ sirve.

**Teorema 8.12** (comportamiento para x grande). Cuando $x\to\infty$,

$$
J_\nu(x)=\sqrt{\frac2{\pi x}}\Big[\cos\Big(x-\frac{\nu\pi}2-\frac\pi4\Big)+O\big(x^{-1}\big)\Big],\qquad Y_\nu(x)=\sqrt{\frac2{\pi x}}\Big[\operatorname{sen}\Big(x-\frac{\nu\pi}2-\frac\pi4\Big)+O\big(x^{-1}\big)\Big].
$$

Se enuncia sin demostración (está en el capítulo 10 de la **DLMF** (*Digital Library of Mathematical Functions*) del **NIST** (*National Institute of Standards and Technology*, de Estados Unidos)). La forma [(8.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-forma-normal) lo hace plausible. Tiene una consecuencia que se ve en los ceros: la distancia entre dos ceros consecutivos de $J_\nu$ se acerca a $\pi$ (el período de un coseno es $2\pi$ y tiene un cero cada $\pi$).

*Diagrama: **$J_0$ contra $Y_0$ e $Y_1$.** $J_0$ vale $1$ en el origen; $Y_0$ (a guiones) e $Y_1$ (punteada) se van a $-\infty$ cuando $x\to0$. Las tres oscilan con ceros que se alternan, y $Y_0$ cruza el eje en $0{,}8936$; $3{,}9577$; $7{,}0861$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-7))

> **Laboratorio interactivo: Funciones de Bessel: mueve el orden $\nu$ y mira cómo cambian $J_\nu$ e $Y_\nu$, sus ceros y su decaimiento**
>
> Mueve $\nu$ (los botones fijan $0$, $\tfrac12$, $1$ y $2$) y el punto $x_0$. La gráfica grande dibuja $J_\nu$ (trazo grueso), $Y_\nu$ (fino, a guiones) y la envolvente $\pm\sqrt{2/(\pi x)}$; la pequeña, la distancia entre ceros consecutivos de $J_\nu$ contra $\pi$. La lectura da los primeros ceros de $J_\nu$ y de $Y_\nu$ y compara con la aproximación asintótica. Arranca con $\nu=0$ y ceros $2{,}404826$; $5{,}520078$; $8{,}653728$; $11{,}791534$; $14{,}930918$. Con $\nu=\tfrac12$ los ceros son exactamente $k\pi$.
>
> Arranca en ν = 0: ceros 2,404826; 5,520078; 8,653728… Sube ν y mira cómo se desplazan. La curva fina es Y_ν, que se va al infinito en x = 0; las punteadas son ±√(2/(πx)), la envolvente de la oscilación.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-lab-3

### Práctica (en la terminal): Dibujar J₀, J₁ y J₂ y listar sus ceros con scipy.special

Vas a calcular los ceros con `jn_zeros`, dibujar las funciones con `jv` y comprobar que $J_{1/2}(x)=\sqrt{2/(\pi x)}\,\operatorname{sen}x$. Trabajas en la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `bessel_ceros.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from scipy.special import jv, jn_zeros

x = np.linspace(0, 20, 800)
fig, ax = plt.subplots(figsize=(8, 3.6))
for n in range(3):
    linea, = ax.plot(x, jv(n, x), label=f"J{n}")
    z = jn_zeros(n, 5)
    ax.plot(z, np.zeros_like(z), "o", color=linea.get_color())
    print(f"ceros de J{n}:", np.round(z, 6))
    print("  distancias:", np.round(np.diff(z), 6))
print("pi =", round(np.pi, 6))
xs = x[1:]
exacta = np.sqrt(2 / (np.pi * xs)) * np.sin(xs)
print("máx |J_1/2 - sqrt(2/(pi x)) sen x| =", float(np.max(np.abs(jv(0.5, xs) - exacta))))
ax.axhline(0, color="0.6", lw=0.8)
ax.set_xlabel("x")
ax.legend()
fig.tight_layout()
plt.savefig("bessel_ceros.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python bessel_ceros.py
```

En esta máquina imprimió lo siguiente y guardó `bessel_ceros.png`:

```
ceros de J0: [ 2.404826  5.520078  8.653728 11.791534 14.930918]
  distancias: [3.115253 3.13365  3.137807 3.139383]
ceros de J1: [ 3.831706  7.015587 10.173468 13.323692 16.47063 ]
  distancias: [3.183881 3.157881 3.150224 3.146938]
ceros de J2: [ 5.135622  8.417244 11.619841 14.795952 17.959819]
  distancias: [3.281622 3.202597 3.176111 3.163868]
pi = 3.141593
máx |J_1/2 - sqrt(2/(pi x)) sen x| = 5.2735593669694936e-15
```

**Qué observar:** las distancias entre ceros consecutivos se acercan a $\pi=3{,}141593$: las de $J_0$ desde abajo ($3{,}115$, $3{,}134$, …) y las de $J_1$ y $J_2$ desde arriba. Es la huella de que $J_\nu$ se parece a un coseno amortiguado. La última línea confirma $J_{1/2}$: el error es de $10^{-15}$, ruido de redondeo.

## Propiedades de los polinomios de Legendre y de las funciones de Bessel

La ecuación de Legendre con $n$ entero tiene una solución polinomial, $P_n$, con $P_n(1)=1$ (cap. 7). Por Frobenius se sabe por qué es especial: en $x=1$ el cambio $t=x-1$ da $p_0=1$ y $q_0=0$, así que $F(r)=r^2$: raíz doble, y la segunda solución $Q_n$ lleva $\ln(1-x)$ y se va al infinito en $x=1$. $P_n$ es la única solución acotada en $x=1$.

**Proposición 8.13** (fórmula de Rodrigues). Para $n=0,1,2,\dots$,

$$
P_n(x)=\frac1{2^n\,n!}\frac{d^n}{dx^n}\big(x^2-1\big)^n .\tag{8.5}
$$

**Demostración · [Proposición 8.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-rodrigues).** *Idea:* se deriva $n+1$ veces la ecuación que cumple $v=(x^2-1)^n$ y sale la ecuación de Legendre para $w=v^{(n)}$.

De $v'=2nx(x^2-1)^{n-1}$ se tiene $(x^2-1)v'=2nxv$. Se deriva $n+1$ veces con la regla de Leibniz:

$$
(x^2-1)v^{(n+2)}+2(n+1)x\,v^{(n+1)}+n(n+1)v^{(n)}=2n\big[x\,v^{(n+1)}+(n+1)v^{(n)}\big].
$$

Con $w=v^{(n)}$ queda $(x^2-1)w''+2xw'-n(n+1)w=0$, que multiplicada por $-1$ es la ecuación de Legendre. Como $v$ es un polinomio de grado $2n$, $w$ lo es de grado $n$, y salvo un factor el único polinomio que resuelve la ecuación es $P_n$: la recurrencia $a_{k+2}=\dfrac{k(k+1)-n(n+1)}{(k+1)(k+2)}\,a_k$ (como en el cap. 7) solo se anula en $k=n$, así que de las dos series, par e impar, termina una sola. Para fijar el factor, $v=(x-1)^n(x+1)^n$ y $v^{(n)}(1)=n!\,2^n$, de modo que $w/(2^nn!)$ vale $1$ en $x=1$. $\blacksquare$

∎

Por ejemplo, $v'''=120x^3-72x$ para $n=3$ da $P_3=\tfrac12(5x^3-3x)$. Otras propiedades, que se enuncian sin demostración: $P_n(-x)=(-1)^nP_n(x)$; $P_n$ tiene $n$ ceros reales distintos en $(-1,1)$; la **función generatriz** (*generating function*) es $\dfrac1{\sqrt{1-2xt+t^2}}=\sum_{n\ge0}P_n(x)\,t^n$; la recurrencia de tres términos es $(n+1)P_{n+1}=(2n+1)xP_n-nP_{n-1}$; y $\displaystyle\int_{-1}^1P_n^2\,dx=\dfrac2{2n+1}$. La ortogonalidad $\int_{-1}^1P_mP_n\,dx=0$ para $m\ne n$ se demostró en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html).

*Diagrama: **Los polinomios de Legendre $P_0$ a $P_4$.** Todos valen $1$ en $x=1$ (puntos), $P_n$ tiene $n$ ceros en $(-1,1)$ y es par o impar según $n$. $P_2=\tfrac12(3x^2-1)$, el trazo grueso, vale $-\tfrac12$ en $0$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-8))

Para Bessel, la propiedad útil son las **relaciones de recurrencia**, que enlazan órdenes vecinos.

**Teorema 8.14** (derivadas de las funciones de Bessel). Para $\nu>0$,

$$
\frac{d}{dx}\big[x^\nu J_\nu(x)\big]=x^\nu J_{\nu-1}(x),\qquad \frac{d}{dx}\big[x^{-\nu}J_\nu(x)\big]=-x^{-\nu}J_{\nu+1}(x).\tag{8.6}
$$

En consecuencia, $J_{\nu-1}+J_{\nu+1}=\dfrac{2\nu}xJ_\nu$ y $J_{\nu-1}-J_{\nu+1}=2J_\nu'$, y en particular $J_0'=-J_1$.

**Demostración · [Teorema 8.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-rec-bessel).** Se deriva la serie término a término. Para la primera, $x^\nu J_\nu=\sum\dfrac{(-1)^m\,x^{2m+2\nu}}{2^{2m+\nu}\,m!\,\Gamma(m+\nu+1)}$ y

$$
\frac{d}{dx}\big[x^\nu J_\nu\big]=\sum\frac{(-1)^m(2m+2\nu)\,x^{2m+2\nu-1}}{2^{2m+\nu}\,m!\,\Gamma(m+\nu+1)}=x^\nu\sum\frac{(-1)^m\,x^{2m+\nu-1}}{2^{2m+\nu-1}\,m!\,\Gamma(m+\nu)}=x^\nu J_{\nu-1},
$$

porque $(m+\nu)/\Gamma(m+\nu+1)=1/\Gamma(m+\nu)$. Para la segunda, $x^{-\nu}J_\nu=\sum\dfrac{(-1)^m\,x^{2m}}{2^{2m+\nu}\,m!\,\Gamma(m+\nu+1)}$ y el término $m=0$ se anula al derivar; con $m=k+1$,

$$
\frac{d}{dx}\big[x^{-\nu}J_\nu\big]=\sum_{m\ge1}\frac{(-1)^m\,2m\,x^{2m-1}}{2^{2m+\nu}\,m!\,\Gamma(m+\nu+1)}=-\sum_{k\ge0}\frac{(-1)^k\,x^{2k+1}}{2^{2k+\nu+1}\,k!\,\Gamma(k+\nu+2)}=-x^{-\nu}J_{\nu+1}.
$$

Al desarrollar el producto en cada identidad, $\nu x^{\nu-1}J_\nu+x^\nu J_\nu'=x^\nu J_{\nu-1}$ y $-\nu x^{-\nu-1}J_\nu+x^{-\nu}J_\nu'=-x^{-\nu}J_{\nu+1}$, se obtienen $J_\nu'=J_{\nu-1}-\frac\nu xJ_\nu$ y $J_\nu'=-J_{\nu+1}+\frac\nu xJ_\nu$; sumar y restar da las otras dos. Con $\nu=0$, la segunda identidad da $J_0'=-J_1$. $\blacksquare$

∎

La otra propiedad es la ortogonalidad. En un tambor, los modos $J_0(\alpha_kr)$ son perpendiculares entre sí con el peso $r$ (el área de un anillo).

**Teorema 8.15** (ortogonalidad de J₀(αₖx)). Sean $\alpha_1<\alpha_2<\cdots$ los ceros positivos de $J_0$. Entonces

$$
\int_0^1xJ_0(\alpha_jx)\,J_0(\alpha_kx)\,dx=\begin{cases}0,&j\ne k,\\[2pt]\tfrac12J_1(\alpha_k)^2,&j=k.\end{cases}\tag{8.7}
$$

**Demostración · [Teorema 8.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-ortogonal).** *Idea:* se multiplica cada ecuación por la solución de la otra y se resta, y se reconoce una derivada exacta.

Sean $u=J_0(\alpha x)$ y $v=J_0(\beta x)$. La ecuación de Bessel de orden $0$ para $J_0(\alpha x)$ es $(xu')'+\alpha^2xu=0$, y análoga para $v$ con $\beta$. Entonces

$$
\frac{d}{dx}\big[x(u'v-uv')\big]=v\,(xu')'-u\,(xv')'=(\beta^2-\alpha^2)\,x\,uv .
$$

Se integra de $0$ a $1$. En $x=0$ el corchete vale $0$ (es $x$ por algo acotado). En $x=1$ vale $u'(1)v(1)-u(1)v'(1)$, y con $\alpha$ y $\beta$ ceros de $J_0$ es $u(1)=J_0(\alpha)=0$ y $v(1)=J_0(\beta)=0$. Así $(\beta^2-\alpha^2)\int_0^1xuv\,dx=0$, y para $\alpha\ne\beta$ la integral es $0$.

Para la norma, con $\alpha$ un cero de $J_0$ y $u=J_0(\alpha x)$: $\dfrac{d}{dx}\big[(xu')^2\big]=2xu'\,(xu')'=-2\alpha^2x^2uu'=-\alpha^2x^2(u^2)'$. Se integra de $0$ a $1$ y se integra por partes el lado derecho: $u'(1)^2=-\alpha^2\big[x^2u^2\big]_0^1+2\alpha^2\int_0^1xu^2dx=2\alpha^2\int_0^1xu^2dx$, porque $u(1)=0$. Como $u'(1)=\alpha J_0'(\alpha)=-\alpha J_1(\alpha)$ por [Teorema 8.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-rec-bessel), resulta $\int_0^1xu^2dx=\tfrac12J_1(\alpha)^2$. $\blacksquare$

∎

Con ello una función $f$ en $[0,1]$ se desarrolla en una **serie de Fourier-Bessel** (*Fourier-Bessel series*, una suma de modos), $f(x)=\sum c_kJ_0(\alpha_kx)$ con $c_k=\dfrac{2}{J_1(\alpha_k)^2}\displaystyle\int_0^1xf(x)J_0(\alpha_kx)\,dx$ (que la serie converja a $f$ es el teorema de Sturm-Liouville, de [Ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html)). Es la forma de escribir cualquier golpe inicial sobre el tambor como suma de sus modos.

## Clasificación por singularidades: la ecuación hipergeométrica y sus casos (Gegenbauer, Legendre)

Bessel tiene un punto regular en $0$ y uno irregular en $\infty$; Legendre tiene tres regulares, en $-1$, $1$ e $\infty$. Los puntos singulares dicen qué ecuaciones se parecen. La más simple con tres puntos regulares, en $0$, $1$ e $\infty$, es la de Gauss.

**Definición 8.16** (ecuación hipergeométrica). La **ecuación hipergeométrica** (*hypergeometric equation*) de parámetros $a$, $b$, $c$ es

$$
x(1-x)\,y''+\big[c-(a+b+1)\,x\big]\,y'-ab\,y=0 .\tag{8.8}
$$

Con $x_0=0$ es $P(x)=\dfrac{c-(a+b+1)x}{1-x}$ y $Q(x)=\dfrac{-abx}{1-x}$, de modo que $p_0=c$, $q_0=0$, $F(r)=r(r+c-1)$ y los exponentes en $0$ son $0$ y $1-c$. La recurrencia sale sustituyendo $y=\sum a_nx^n$ en [(8.8)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-hiper): el coeficiente de $x^n$ es $(n+1)(n+c)\,a_{n+1}-(n+a)(n+b)\,a_n=0$, o sea $a_{n+1}=\dfrac{(a+n)(b+n)}{(c+n)(n+1)}a_n$. Con el **símbolo de Pochhammer** (*Pochhammer symbol*) $(a)_n=a(a+1)\cdots(a+n-1)$, $(a)_0=1$, la solución es la **serie hipergeométrica** de Gauss (1812),

$$
{}_2F_1(a,b;c;x)=F(a,b;c;x)=\sum_{n\ge0}\frac{(a)_n\,(b)_n}{(c)_n\,n!}\,x^n,\tag{8.9}
$$

definida si $c$ no es $0$ ni un entero negativo. Su radio de convergencia es $1$ (el cociente de coeficientes tiende a $1$), salvo que $a$ o $b$ sea $-m$ con $m$ entero no negativo: entonces la serie **termina** y es un polinomio de grado $m$. Para $c$ no entero, la segunda solución es $x^{1-c}F(a-c+1,b-c+1;2-c;x)$.

En $x=1$ el cambio $x\mapsto1-x$ deja la ecuación igual con $c$ reemplazado por $a+b+1-c$, así que los exponentes en $1$ son $0$ y $c-a-b$. En $\infty$ se prueba $y=x^{-s}$: los términos dominantes dan $-(s-a)(s-b)=0$, y los exponentes son $a$ y $b$.

**Teorema 8.17** (Riemann). Toda ecuación lineal de segundo orden con exactamente tres puntos singulares, todos regulares, se convierte en una hipergeométrica al mover esos puntos a $0$, $1$ e $\infty$ con una transformación de Möbius $x=\dfrac{\alpha z+\beta}{\gamma z+\delta}$ y multiplicar la solución por un factor $x^{\lambda}(1-x)^{\mu}$. La suma de los seis exponentes es siempre $1$.

Se enuncia sin demostración (Riemann, 1857; Fuchs). El mapa de exponentes se ve en la figura. Para $F$ los seis exponentes son $0$, $1-c$, $0$, $c-a-b$, $a$ y $b$, y suman $1$.

*Diagrama: **Una ecuación, muchas funciones.** Los tres puntos singulares con sus exponentes y, abajo, los parámetros que dan cada caso conocido: Legendre, Gegenbauer (y Chebyshev), la serie binomial, el logaritmo y el arcoseno, la integral elíptica, y, por confluencia de dos puntos singulares, las ecuaciones de Kummer, Bessel y Hermite.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-9))

Los casos se comprueban sustituyendo. Con $b=c$ la serie [(8.9)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-F) es la binomial: $F(a,b;b;x)=\sum\frac{(a)_n}{n!}x^n=(1-x)^{-a}$. Con $a=b=1$ y $c=2$, $\frac{(1)_n(1)_n}{(2)_nn!}=\frac1{n+1}$ y $F=-\ln(1-x)/x$. Con $a=b=\tfrac12$ y $c=\tfrac32$, $F(\tfrac12,\tfrac12;\tfrac32;x^2)=\arcsin x/x$. Los polinomios ortogonales vienen al hacer $a=-n$.

**Proposición 8.18** (Legendre y Gegenbauer como hipergeométricas). Con $z=1-2x$, es $y(x)=F\big(-n,\,n+2\lambda;\,\lambda+\tfrac12;\,\tfrac{1-z}2\big)$ solución de $(1-z^2)\,\dfrac{d^2y}{dz^2}-(2\lambda+1)\,z\,\dfrac{dy}{dz}+n(n+2\lambda)\,y=0$, la ecuación de los **polinomios de Gegenbauer** $C_n^{(\lambda)}$. Con $\lambda=\tfrac12$ es la de Legendre, y $P_n(z)=F\big(-n,n+1;1;\tfrac{1-z}2\big)$.

**Demostración · [Proposición 8.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-gegenbauer).** Con $x=\tfrac{1-z}2$ se tiene $\dfrac{d}{dx}=-2\dfrac d{dz}$ y $x(1-x)=\dfrac{1-z^2}4$. Para [(8.8)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-hiper) con $a=-n$, $b=n+2\lambda$, $c=\lambda+\tfrac12$ (de modo que $a+b+1=2\lambda+1$): $x(1-x)y_{xx}=(1-z^2)y_{zz}$; $c-(2\lambda+1)x=\lambda+\tfrac12-(2\lambda+1)\tfrac{1-z}2=\tfrac{(2\lambda+1)z}2$, y por tanto $[\ ]y_x=-(2\lambda+1)z\,y_z$; $-ab=n(n+2\lambda)$. La ecuación queda la del enunciado. Con $\lambda=\tfrac12$ es $(1-z^2)y''-2zy'+n(n+1)y=0$, y $F(-n,n+1;1;0)=1=P_n(1)$ identifica al polinomio $F(-n,n+1;1;\tfrac{1-z}2)$ con $P_n$. $\blacksquare$

∎

Con $\lambda=1$ salen los polinomios de Chebyshev de segunda especie, y con $c=\tfrac12$ y $b=n$ los de primera. Un último hecho (Gauss): si $c-a-b>0$, $F(a,b;c;1)=\dfrac{\Gamma(c)\Gamma(c-a-b)}{\Gamma(c-a)\Gamma(c-b)}$; si $c-a-b\le0$ y la serie no termina, $F$ se va al infinito en $x=1$ (si termina es un polinomio y vale lo que vale: $F(-2,3;1;1)=1$).

> **Laboratorio interactivo: La hipergeométrica: elige $a$, $b$ y $c$ y mira a la página reconocer los casos especiales (Legendre, Gegenbauer, funciones elementales) y graficar la solución**
>
> Elige un caso conocido o mueve $a$, $b$ y $c$ (pasos de $\tfrac12$). La gráfica dibuja $F(a,b;c;x)$ y, cuando $c$ no es entero, la segunda solución $x^{1-c}F(\dots)$. La página dice si lo reconoce (binomial, polinomio de Legendre, Gegenbauer o Chebyshev, $-\ln(1-x)/x$, $\arcsin\sqrt x/\sqrt x$, integral elíptica), compara con la forma cerrada en el punto $x_0$ y escribe los exponentes en $0$, $1$ e $\infty$. Arranca con la galería: Legendre con $n=2$, $F(-2,3;1;x)=1-6x+6x^2=P_2(1-2x)$, que en $x_0=0{,}3$ vale $-0{,}26$.
>
> La ecuación es x(1 − x)y″ + [c − (a + b + 1)x]y′ − ab·y = 0 y su solución en 0 es F(a, b; c; x) = Σ (a)ₙ(b)ₙ/((c)ₙ n!) xⁿ. Arranca en la galería (Legendre, n = 2): F(−2, 3; 1; x) = 1 − 6x + 6x² = P₂(1 − 2x). Cambia a, b o c y mira cómo la página reconoce el caso.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-lab-4

## Un punto singular irregular y la solución asintótica

El **ejemplo de Euler** (*Euler's example*), que Euler estudió en el siglo dieciocho, es el más simple con un punto irregular: $x^2y'+y=x$.

**Observación 8.19** (La galería). **El ejemplo de Euler** $x^2y'+y=x$ entra aquí. En forma normal, $y'+\tfrac1{x^2}y=\tfrac1x$ y $p=1/x^2$ tiene un polo doble en $0$: es un punto singular irregular.

Se busca una serie de potencias $y=\sum a_nx^n$. Como $x^2y'=\sum na_nx^{n+1}$, el coeficiente de $x^0$ da $a_0=0$, el de $x^1$ da $a_1=1$ y el de $x^{n+1}$ da $a_{n+1}=-na_n$. Entonces

$$
y\sim\sum_{n\ge0}(-1)^n\,n!\;x^{n+1}=x-x^2+2x^3-6x^4+24x^5-\cdots
$$

y como $\lvert a_{n+1}/a_n\rvert=n\to\infty$, el radio de convergencia es **cero**: la serie diverge para todo $x\ne0$. Y sin embargo es la expansión de una solución. Las soluciones de la homogénea $y'+y/x^2=0$ son $Ce^{1/x}$, que no son $x^r$ por una serie: la singularidad es **esencial** (*essential singularity*, peor que cualquier polo), y Frobenius no puede aplicarse.

**Proposición 8.20** (la solución del ejemplo de Euler). Para $x>0$, la única solución de $x^2y'+y=x$ que tiende a $0$ cuando $x\to0^+$ es

$$
y(x)=x\int_0^\infty\frac{e^{-s}}{1+xs}\,ds,\tag{8.10}
$$

y para todo $N\ge0$ cumple $\Big\lvert\,y(x)-\sum_{n=0}^{N-1}(-1)^nn!\,x^{n+1}\Big\rvert\le N!\,x^{N+1}$.

**Demostración · [Proposición 8.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-euler).** *Idea:* se resuelve la lineal con factor integrante y se desarrolla $1/(1+xs)$ con resto.

El factor integrante es $e^{-1/x}$, pues $(e^{-1/x})'=e^{-1/x}/x^2$. Entonces $(e^{-1/x}y)'=e^{-1/x}/x$ y $y=e^{1/x}\Big[C+\int_0^xe^{-1/t}\tfrac{dt}t\Big]$. Si $C\ne0$, $y$ se va al infinito cuando $x\to0^+$ ($e^{1/x}$ gana), así que $C=0$ es la única que tiende a $0$. Con $s=\tfrac1t-\tfrac1x$ (de modo que $\tfrac{dt}t=-\dfrac{ds}{s+1/x}$ y $e^{1/x-1/t}=e^{-s}$), $y=\displaystyle\int_0^\infty\frac{e^{-s}}{s+1/x}\,ds=x\int_0^\infty\frac{e^{-s}}{1+xs}\,ds$.

Para el resto: $\dfrac1{1+xs}=\sum_{n=0}^{N-1}(-xs)^n+\dfrac{(-xs)^N}{1+xs}$. Se multiplica por $xe^{-s}$ y se integra, usando $\int_0^\infty s^ne^{-s}ds=n!$:

$$
y(x)=\sum_{n=0}^{N-1}(-1)^nn!\,x^{n+1}+(-1)^Nx^{N+1}\int_0^\infty\frac{s^Ne^{-s}}{1+xs}\,ds .
$$

Como $1+xs\ge1$ para $x>0$, la última integral vale a lo más $N!$. $\blacksquare$

∎

Es una **serie asintótica** (*asymptotic series*): para cada $N$ fijo el error de la suma parcial es $O(x^{N+1})$ cuando $x\to0$, aunque con $x$ fijo la serie diverge. La teoría general (el desarrollo de Stokes, la suma de Borel) está en [Variable compleja](https://aaramirez.github.io/mate-variable-compleja/14-series-asintoticas.html). Lo que importa aquí: con $x$ fijo hay un número óptimo de términos.

**Corolario 8.21** (el mejor corte). El término $n!\,x^{n+1}$ disminuye mientras $(n+1)\,x<1$ y crece después. La suma de $N\approx1/x$ términos tiene error del orden de $\sqrt{2\pi x}\,e^{-1/x}$, y agregar más términos empeora la aproximación.

Se verifica así: el cociente entre términos consecutivos es $(n+1)x$, y con $N=1/x$ la fórmula de Stirling da $N!\,x^{N+1}\approx\sqrt{2\pi N}\,(N/e)^N\,x^{N+1}=\sqrt{2\pi x}\,e^{-1/x}$. Con $x=0{,}1$ el mejor corte es con $10$ términos y el error es $1{,}77\cdot10^{-5}$ (la solución vale $0{,}09156333$); con $x=0{,}2$, con $5$ términos y $3{,}66\cdot10^{-3}$ (la solución vale $0{,}17042218$).

*Diagrama: **La serie de Euler.** Arriba, la solución exacta (verde) y las sumas parciales de $2$, $4$ y $10$ términos: cerca de $0$ se pegan, y la de $10$ términos se despega primero. Abajo, el error en $x=0{,}1$ según los términos: baja hasta un mínimo con $10$ términos y sube después.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-diagrama-10))

> **Laboratorio interactivo: Un punto singular irregular: compara la serie asintótica con la solución numérica y mira el número óptimo de términos, después del cual el error empieza a crecer**
>
> Mueve el punto $x_0$ y el número de términos $N$ (o usa «Ir al mejor corte»). Arriba, la solución exacta de $x^2y'+y=x$ (calculada con la integral [(8.10)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-euler) por cuadratura numérica) y la suma parcial; abajo, el logaritmo del error en $x_0$ contra $N$. La lectura da el mejor corte, su error, la cota $N!\,x_0^{N+1}$ y la estimación $\sqrt{2\pi x_0}\,e^{-1/x_0}$. Arranca con $x_0=0{,}1$ y cuatro términos: sube $N$ y mira cuándo el error deja de bajar.
>
> La ecuación es x²y′ + y = x. Su serie formal Σ(−1)ⁿ n! xⁿ⁺¹ tiene radio de convergencia 0, y aun así sus primeros términos aproximan muy bien a la solución. Arranca en x₀ = 0,1 con 4 términos y sube el número de términos: el error baja hasta un mínimo y después sube.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#08-lab-5

El otro caso irregular que aparece en las tablas es el infinito de Airy: $\operatorname{Ai}(x)\sim e^{-\frac23x^{3/2}}\big/\big(2\sqrt\pi\,x^{1/4}\big)$ para $x\to+\infty$, una asintótica que la serie del cap. 7 no ve. Cada ecuación con un punto irregular tiene su propia forma de comportarse, y se estudia con el método de la fase estacionaria (*stationary phase*) y el de Laplace (*Laplace's method*), dos técnicas para estimar integrales con un parámetro grande.

### Práctica (en la terminal): Medir el mejor corte de una serie asintótica

Vas a calcular la solución exacta de $x^2y'+y=x$ con una integral y mirar cómo el error de las sumas parciales baja y vuelve a subir. Trabajas en la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `euler_asintotica.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
from math import factorial
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import quad

def exacta(x):
    # la solución de x^2 y' + y = x que no explota en 0: y = x * integral de e^(-s)/(1 + x s) ds
    return x * quad(lambda s: np.exp(-s) / (1 + x * s), 0, np.inf)[0]

fig, ax = plt.subplots(figsize=(7, 3.6))
for x in (0.2, 0.1, 0.05):
    y = exacta(x)
    errores, suma = [], 0.0
    for N in range(0, 31):
        errores.append(abs(y - suma))              # error con N términos
        suma += (-1) ** N * factorial(N) * x ** (N + 1)
    mejor = int(np.argmin(errores))
    print(f"x = {x}: y = {y:.8f}; mejor corte con {mejor} términos, error {errores[mejor]:.2e}")
    ax.semilogy(range(31), errores, "o-", ms=3, label=f"x = {x}")
x = 0.1
y, suma = exacta(x), 0.0
for N in range(0, 14):
    print(f"  N = {N:2d}  suma = {suma:.8f}  error = {abs(y - suma):.2e}")
    suma += (-1) ** N * factorial(N) * x ** (N + 1)
ax.set_xlabel("número de términos N")
ax.set_ylabel("error")
ax.legend()
fig.tight_layout()
plt.savefig("euler_asintotica.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python euler_asintotica.py
```

En esta máquina imprimió lo siguiente y guardó `euler_asintotica.png`:

```
x = 0.2: y = 0.17042218; mejor corte con 5 términos, error 3.66e-03
x = 0.1: y = 0.09156333; mejor corte con 10 términos, error 1.77e-05
x = 0.05: y = 0.04771855; mejor corte con 20 términos, error 5.73e-10
  N =  0  suma = 0.00000000  error = 9.16e-02
  N =  1  suma = 0.10000000  error = 8.44e-03
  N =  2  suma = 0.09000000  error = 1.56e-03
  N =  3  suma = 0.09200000  error = 4.37e-04
  N =  4  suma = 0.09140000  error = 1.63e-04
  N =  5  suma = 0.09164000  error = 7.67e-05
  N =  6  suma = 0.09152000  error = 4.33e-05
  N =  7  suma = 0.09159200  error = 2.87e-05
  N =  8  suma = 0.09154160  error = 2.17e-05
  N =  9  suma = 0.09158192  error = 1.86e-05
  N = 10  suma = 0.09154563  error = 1.77e-05
  N = 11  suma = 0.09158192  error = 1.86e-05
  N = 12  suma = 0.09154200  error = 2.13e-05
  N = 13  suma = 0.09158990  error = 2.66e-05
```

**Qué observar:** el error baja hasta $N=10$ y vuelve a subir: $1{,}77\cdot10^{-5}$ en el mejor corte y $2{,}66\cdot10^{-5}$ con $13$ términos. Con $x=0{,}05$ el mejor corte es con $20$ términos ($\approx1/x$) y el error baja a $5{,}7\cdot10^{-10}$: cuanto más cerca de $0$, más precisa es la mejor suma, aunque la serie nunca converja.

> **En la práctica.** **Dónde viven estas funciones.** Las de Bessel aparecen en cualquier problema con simetría circular o cilíndrica: la membrana del tambor, el calor en una barra cilíndrica, las ondas electromagnéticas en una guía circular y las **fibras ópticas**, donde el primer cero de $J_0$, $2{,}405$, es la **frecuencia normalizada** $V$ (*normalized frequency*, un número que resume el tamaño del núcleo y los índices) por debajo de la cual una fibra de **índice escalonado** (*step-index*, con salto brusco de índice) es **monomodo** (*single-mode*, guía un solo patrón de luz). El patrón de difracción de una abertura circular, el **disco de Airy** (*Airy disk*, la mancha central brillante), tiene su primer anillo oscuro en el primer cero de $J_1$, $3{,}8317$. Los polinomios de Legendre aparecen en los desarrollos multipolares de la gravedad y el electromagnetismo; los de Chebyshev, en la aproximación numérica de funciones. En Python, `scipy.special` trae `jv`, `yv`, `jn_zeros`, `eval_legendre`, `eval_gegenbauer` e `hyp2f1`; SymPy resuelve estas ecuaciones con `dsolve` y reconoce `besselj`; MATLAB y Octave tienen `besselj` y `legendre`; y la biblioteca de funciones matemáticas del NIST (DLMF) es la referencia con todas sus identidades y desarrollos.

## Ejercicios

**Ejercicio 8.1** ★☆☆. Clasifica el punto $x=0$ de (a) $xy''+y'+xy=0$, (b) $x^3y''+xy'+y=0$, y el punto $x=1$ de (c) $(1-x^2)y''-2xy'+6y=0$.

**Pista.** Pasa a forma normal y mira los órdenes de los polos de $p$ y $q$: (a) $p=1/x$, $q=1$; (b) $p=1/x^2$, $q=1/x^3$.

**Solución.** (a) $xp=1$ y $x^2q=x^2$ son analíticas: regular (es Bessel de orden $0$). (b) $xp=1/x$ no es analítica: irregular. (c) $p=-2x/(1-x^2)$ y $q=6/(1-x^2)$; $(x-1)p=\dfrac{2x}{1+x}$ y $(x-1)^2q=-6\,\dfrac{x-1}{1+x}$ son analíticas en $1$: regular (es Legendre con $n=2$).

**Ejercicio 8.2** ★☆☆. Para $2x^2y''-xy'+(1+x)y=0$ halla las raíces indiciales, decide el tipo de segunda solución y calcula $a_1$ y $a_2$ de la solución de la raíz mayor.

**Pista.** Divide entre $2$: $p_0=-\tfrac12$, $q_0=q_1=\tfrac12$. Entonces $F(r)=r^2-\tfrac32r+\tfrac12$ y $F(r+n)\,a_n=-\tfrac12a_{n-1}$.

**Solución.** $F(r)=(r-1)(r-\tfrac12)$: raíces $1$ y $\tfrac12$, diferencia $\tfrac12$ (no entera), dos series. Con $r=1$, $F(1+n)=n(n+\tfrac12)$, así que $a_1=-\dfrac{1/2}{3/2}=-\tfrac13$ y $a_2=-\dfrac{(1/2)a_1}{2\cdot5/2}=\tfrac1{30}$. Con $r=\tfrac12$ se obtiene $a_1=-1$, $a_2=\tfrac16$.

**Ejercicio 8.3** ★★☆. Demuestra que $J_{1/2}$ y $J_{-1/2}$ son linealmente independientes calculando su wronskiano, y comprueba que $J_{-1/2}$ es solución de la ecuación de Bessel con $\nu=\tfrac12$.

**Pista.** Con $u=\sqrt{2/(\pi x)}$ es $J_{1/2}=u\operatorname{sen}x$ y $J_{-1/2}=u\cos x$. Los términos con $u'$ se cancelan en el wronskiano.

**Solución.** $W=J_{1/2}J_{-1/2}'-J_{1/2}'J_{-1/2}=u\operatorname{sen}x\,(u'\cos x-u\operatorname{sen}x)-(u'\operatorname{sen}x+u\cos x)\,u\cos x=-u^2=-\dfrac2{\pi x}\ne0$. Para la ecuación: $y=x^{-1/2}\cos x$ cumple $u''+u=0$ con $u=\cos x$, y la sustitución $y=x^{-1/2}u$ de [Proposición 8.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-j-medio) da $x^{3/2}(u''+u)=0$.

**Ejercicio 8.4** ★★☆. Usa [Teorema 8.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#ed08-rec-bessel) para probar que $\displaystyle\int_0^\alpha xJ_0(x)\,dx=\alpha J_1(\alpha)$ y calcula el valor para $\alpha=2{,}404826$ (el primer cero de $J_0$), sabiendo que $J_1(2{,}404826)=0{,}519147$.

**Pista.** La primera identidad con $\nu=1$ dice $\dfrac d{dx}[xJ_1]=xJ_0$.

**Solución.** $\int_0^\alpha xJ_0\,dx=\big[xJ_1(x)\big]_0^\alpha=\alpha J_1(\alpha)$ (en $0$ vale $0$). Para $\alpha=2{,}404826$: $2{,}404826\cdot0{,}519147=1{,}248459$. Con ese valor se calcula el primer coeficiente de Fourier-Bessel de $f=1$: $c_1=\dfrac{2}{\alpha_1J_1(\alpha_1)}=1{,}601975$, usando $\int_0^1xJ_0(\alpha x)dx=J_1(\alpha)/\alpha$.

**Ejercicio 8.5** ★★☆. Sea $xy''+y=0$. Halla las raíces indiciales, la solución $y_1$ de la raíz mayor y decide si la segunda lleva logaritmo.

**Pista.** Multiplica por $x$: $x^2y''+xy=0$, con $p_0=0$, $q_0=0$, $q_1=1$. La recurrencia es $F(r+n)a_n=-a_{n-1}$.

**Solución.** $F(r)=r(r-1)$: raíces $1$ y $0$, diferencia $1$ (entera). Con $r=1$, $n(n+1)a_n=-a_{n-1}$, y $y_1=x\sum\dfrac{(-1)^nx^n}{n!\,(n+1)!}=\sqrt x\,J_1(2\sqrt x)$. Con $r=0$ la recurrencia en $n=1$ es $0\cdot a_1=-a_0\ne0$: no tiene solución, y la segunda solución lleva $y_1\ln x$ ($C\ne0$).

**Ejercicio 8.6** ★★☆. Calcula $P_3$ con la fórmula de Rodrigues y comprueba que resuelve la ecuación de Legendre con $n=3$.

**Pista.** $(x^2-1)^3=x^6-3x^4+3x^2-1$; deriva tres veces y divide entre $2^3\,3!=48$.

**Solución.** $v'''=120x^3-72x$ y $P_3=\tfrac1{48}(120x^3-72x)=\tfrac12(5x^3-3x)$. Con $P_3'=\tfrac12(15x^2-3)$ y $P_3''=15x$: $(1-x^2)15x-x(15x^2-3)+12\cdot\tfrac12(5x^3-3x)=15x-15x^3-15x^3+3x+30x^3-18x=0$.

**Ejercicio 8.7** ★★★. Demuestra que los ceros de $J_0$ y de $J_1$ se alternan: entre dos ceros consecutivos de $J_0$ hay uno de $J_1$, y entre $0$ y cada cero de $J_1$, y entre dos consecutivos de $J_1$, hay uno de $J_0$. Compruébalo con los primeros ceros ($2{,}4048$; $3{,}8317$; $5{,}5201$; $7{,}0156$).

**Pista.** Teorema de Rolle con $J_0'=-J_1$ y con $\dfrac d{dx}[xJ_1]=xJ_0$.

**Solución.** Si $J_0(\alpha)=J_0(\beta)=0$ con $\alpha<\beta$, Rolle da un punto de $(\alpha,\beta)$ donde $J_0'=-J_1$ vale $0$. Si $\gamma<\delta$ son ceros consecutivos de $J_1$ (o $\gamma=0$), $xJ_1$ vale $0$ en ambos, y Rolle da un punto donde $(xJ_1)'=xJ_0$ vale $0$, es decir, un cero de $J_0$ (positivo). Resulta $2{,}4048<3{,}8317<5{,}5201<7{,}0156<\cdots$, un cero de $J_0$, uno de $J_1$, uno de $J_0$, etc.

**Ejercicio 8.8** ★★★. En el ejemplo de Euler con $x=0{,}05$: demuestra que $n!\,x^{n+1}$ disminuye mientras $(n+1)x<1$, deduce el mejor corte $N$ y estima el error mínimo. Compara con los $20$ términos y el error $5{,}73\cdot10^{-10}$ de la práctica.

**Pista.** Divide dos términos consecutivos: $\dfrac{(n+1)!\,x^{n+2}}{n!\,x^{n+1}}$. Para la estimación usa $\sqrt{2\pi x}\,e^{-1/x}$.

**Solución.** El cociente es $(n+1)x$, menor que $1$ mientras $n+1<20$ (con $x=0{,}05$): el término más chico es el $n=19$, y el mejor corte es con $N=20$ términos ($n=0,\dots,19$), el primero omitido es $20!\,x^{21}=1{,}16\cdot10^{-9}$ y es una cota del error. La estimación $\sqrt{2\pi\cdot0{,}05}\,e^{-20}=1{,}155\cdot10^{-9}$ coincide con la cota; el error real, $5{,}73\cdot10^{-10}$, es la mitad, porque la suma alternada acierta a la mitad del primer término omitido.

**Ejercicio 8.9** ★★☆. Con $a=-2$, $b=3$, $c=1$ escribe la serie [(8.9)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html#eq:ed08-F) completa y comprueba que $F(-2,3;1;x)=P_2(1-2x)$. Evalúa en $x=0{,}3$.

**Pista.** $(−2)_0=1$, $(-2)_1=-2$, $(-2)_2=2$ y $(-2)_3=0$; $(3)_1=3$, $(3)_2=12$; $(1)_n=n!$.

**Solución.** $F=1+\dfrac{(-2)(3)}{1\cdot1}x+\dfrac{(-2)(-1)\cdot3\cdot4}{1\cdot2\cdot2}x^2=1-6x+6x^2$. Con $z=1-2x$, $P_2(z)=\tfrac12(3z^2-1)=\tfrac12(3-12x+12x^2-1)=1-6x+6x^2$. En $x=0{,}3$: $1-1{,}8+0{,}54=-0{,}26=P_2(0{,}4)$.

**Ejercicio 8.10** ★☆☆. Con los tres primeros ceros de $J_0$ calcula los cocientes de frecuencias $f_2/f_1$ y $f_3/f_1$ del tambor de la galería, y explica por qué no suena como una cuerda, cuyas frecuencias son $1$, $2$, $3$.

**Pista.** La frecuencia del modo $k$ es proporcional a $\alpha_k$: $\omega_k=\alpha_k\sqrt{\tau/\sigma}/a$.

**Solución.** $f_2/f_1=5{,}520078/2{,}404826=2{,}2954$ y $f_3/f_1=8{,}653728/2{,}404826=3{,}5985$. No son enteros, así que los modos no son armónicos del fundamental. En una cuerda los ceros $\pi,2\pi,3\pi,\dots$ son equiespaciados; los de $J_0$ se separan de a $\pi$ solo en el límite.

## Con la IA

### Prompt para la IA: Ponme a prueba con Frobenius

```
Dame una ecuación $x^2y''+xP(x)y'+Q(x)y=0$ con coeficientes concretos. Yo escribo la ecuación indicial, sus raíces, la recurrencia y el tipo de segunda solución. Corrige cada paso y avísame si me equivoco con la diferencia de las raíces o con el término donde se atasca la recurrencia.
```

### Prompt para la IA: Revisa mi demostración de la ortogonalidad de Bessel

```
Voy a escribir por qué $\int_0^1xJ_0(\alpha_jx)J_0(\alpha_kx)\,dx=0$ para $j\ne k$. Señala el primer paso que no esté justificado (la derivada exacta, el término de frontera en $0$ o en $1$) sin darme la demostración correcta.
```

## La idea clave

Un punto singular regular es uno donde $p$ tiene a lo sumo un polo simple y $q$ uno doble. Cerca de él las soluciones son potencias $x^r$ por series: el exponente sale de la ecuación indicial, la raíz mayor siempre da una serie, y la otra da otra serie o lleva un logaritmo según la diferencia de las raíces. De ahí salen las funciones de Bessel, los polinomios de Legendre y, en general, las hipergeométricas; en un punto irregular la serie no existe y a lo más aproxima. **Cerca de un punto singular regular, la solución es una potencia $x^r$ por una serie, y $r$ sale de la ecuación indicial.**

## Pruébate

### Pruébate

- **¿Cuándo un punto singular es regular?**
  Respuesta: Cuando $(x-x_0)\,p$ y $(x-x_0)^2\,q$ son analíticas en $x_0$: $p$ tiene a lo sumo un polo simple y $q$ uno doble.
- **¿De dónde sale la ecuación indicial?**
  Respuesta: Del coeficiente de la menor potencia al sustituir $x^r\sum a_nx^n$: $F(r)=r(r-1)+p_0r+q_0=0$.
- **¿Qué pasa con la segunda solución si las raíces indiciales son iguales?**
  Respuesta: Es $y_1\ln x+x^{r}\sum b_nx^n$: siempre lleva logaritmo.
- **¿Cuándo no lleva logaritmo una raíz que difiere en un entero de la otra?**
  Respuesta: Cuando en $n=N$ el lado derecho de la recurrencia de la raíz menor se anula (el coeficiente $C$ es cero).
- **¿Por qué $Y_\nu$ no sirve para un tambor con centro?**
  Respuesta: Porque no está acotada en $0$; solo $J_\nu$ lo está.
- **¿Qué distingue un punto irregular?**
  Respuesta: Las soluciones pueden ser como $e^{1/x}$ y la serie de Frobenius no existe; una serie formal puede divergir y solo ser asintótica.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la fórmula de reflexión de Euler $\Gamma(z)\Gamma(1-z)=\pi/\operatorname{sen}\pi z$ y qué da en $z=\tfrac12$?
   Pista: busca «Euler reflection formula» y «Gamma(1/2)».
2. ¿Qué son las funciones de Bessel modificadas $I_\nu$ y $K_\nu$ y cuándo aparecen?
   Pista: busca «modified Bessel functions» y cambia $x^2$ por $-x^2$ en la ecuación.
3. ¿Por qué los $J_\nu(\alpha_kx)$ forman una base y no solo un conjunto ortogonal?
   Pista: busca «Sturm-Liouville problem» y «completeness».
4. ¿Qué es la suma de Borel y cómo se obtiene una función exacta de una serie divergente como la de Euler?
   Pista: busca «Borel summation» y «Euler series».
5. ¿Qué es la constante de Euler-Mascheroni $\gamma$ y dónde más aparece?
   Pista: busca «Euler–Mascheroni constant» y «harmonic series».

## Para saber más

### Para saber más

- [Chapter 10, Bessel Functions (DLMF)](https://dlmf.nist.gov/10) · todas las identidades, series, asintóticas y ceros, en inglés
- [Chapter 15, Hypergeometric Function (DLMF)](https://dlmf.nist.gov/15) · la función de Gauss y sus transformaciones, en inglés
- [Función de Bessel](https://es.wikipedia.org/wiki/Funci%C3%B3n_de_Bessel) · definición, gráficas y aplicaciones, en español
- [Método de Frobenius](https://es.wikipedia.org/wiki/M%C3%A9todo_de_Frobenius) · el método y la ecuación indicial, en español
- [Función hipergeométrica](https://es.wikipedia.org/wiki/Funci%C3%B3n_hipergeom%C3%A9trica) · la serie de Gauss y sus casos, en español
- [Polinomios de Legendre](https://es.wikipedia.org/wiki/Polinomios_de_Legendre) · propiedades y fórmula de Rodrigues, en español
- [Asymptotic expansion](https://en.wikipedia.org/wiki/Asymptotic_expansion) · series asintóticas y el ejemplo de Euler, en inglés
- [scipy.special](https://docs.scipy.org/doc/scipy/reference/special.html) · Bessel, Legendre, Gegenbauer, hipergeométrica y más, en inglés
- [18.03SC Differential Equations (MIT OpenCourseWare)](https://ocw.mit.edu/courses/18-03sc-differential-equations-fall-2011/) · las clases de series de un curso del MIT, en inglés

---

# Existencia y unicidad de soluciones

*Un tanque que se vacía por un orificio obedece una ecuación que, mirada al revés, no sabe cuándo se vació: por el mismo dato pasan infinitas historias. Otras ecuaciones llevan la solución al infinito en un instante finito. Este capítulo demuestra cuándo una ecuación de primer orden tiene solución, cuándo es única y hasta dónde llega: el teorema de Picard-Lindelöf con sus iteraciones, la desigualdad de Gronwall, la prolongación y la explosión, y el caso que falla, y' = √|y|.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un tanque cilíndrico de sección $A=1$ m² tiene en el fondo un orificio de área $a=1$ cm² $=10^{-4}$ m². Sea $h(t)$ la altura del agua en metros y $t$ el tiempo en segundos. La **ley de Torricelli** (*Torricelli's law*) dice que el agua sale con la rapidez $\sqrt{2gh}$, la de una gota que cae desde la altura $h$, con $g=9{,}81$ m/s². En un instante $dt$ sale un volumen $a\sqrt{2gh}\,dt$ y el nivel baja, de modo que $A\,h'=-a\sqrt{2gh}$, es decir

$$
h'=-k\sqrt h,\qquad k=\frac aA\sqrt{2g}=4{,}4294\cdot10^{-4}\ \mathrm{m}^{1/2}/\mathrm{s}.\tag{9.1}
$$

Como $\frac{d}{dt}\bigl(2\sqrt h\bigr)=h'/\sqrt h=-k$, se obtiene $\sqrt h=\sqrt{h_0}-kt/2$, es decir $h=\bigl(\sqrt{h_0}-kt/2\bigr)^2$, hasta que el tanque se vacía en $t=2\sqrt{h_0}/k$. Con $h_0=1$ m son $4515$ s, unos $75{,}25$ min.

Ahora la pregunta al revés. Llegas al laboratorio y el tanque está vacío, $h(0)=0$. ¿Cuándo se vació? La función $h\equiv0$ resuelve [(9.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-tanque) con ese dato, pero también la resuelve $h=(k/2)^2(c-t)^2$ para $t\le c$ y $h=0$ para $t\ge c$, sea cual sea el instante $c\le0$: se comprueba derivando, porque $h'=-\tfrac{k^2}{2}(c-t)=-k\sqrt h$ y en $t=c$ las dos ramas empalman con derivada $0$. La ecuación no recuerda cuándo se vació el tanque: por el punto $(0,0)$ pasan infinitas soluciones.

*Diagrama: **El tanque que se vacía y sus infinitas historias.** A la izquierda, el tanque con el orificio de área $a$ y la ecuación [(9.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-tanque). A la derecha, la altura en el tiempo: la curva gruesa es el tanque de $1$ m, que se vacía a los $75{,}25$ min; las finas son tanques que se vaciaron en $0$, $-25$ y $-50$ min y valen cero desde entonces. Las tres finas pasan por $(0,0)$, el círculo con punto. La leyenda de dibujo del curso está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-1))

**Observación 9.1** (La galería). Dos piezas de la galería entran aquí. **La explosión**, $y'=y^2$ con $y(0)=y_0$ y $y'=x^2+y^2$ con $y(0)=0$, son ecuaciones cuya solución se va al infinito en un instante finito. **Sin unicidad**, $y'=\sqrt{\lvert y\rvert}$ con $y(0)=0$, es el tanque de arriba con el tiempo invertido: las dos se enunciaron como advertencias en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y aquí se demuestran.

Cuatro preguntas ordenan el capítulo. ¿**Existe** (*existence*) una solución por cada dato inicial? ¿Es **única** (*uniqueness*)? ¿Hasta dónde llega? Y la de quien calcula: si el dato cambia un poco, ¿cambia poco la solución? La respuesta es un teorema con una técnica: escribir la ecuación como una integral e iterarla. Se usa la convergencia uniforme de [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html) y el cálculo de una variable.

## La forma integral del problema de valor inicial

> **Imagínalo así.** Un coche registra su velocidad en cada instante. Con la velocidad de todo el viaje, la posición se recupera sumando: posición inicial más el área bajo la curva de velocidades. Una ecuación diferencial es la regla «la velocidad en el instante $x$ depende del instante y de dónde estás». Reconstruir el viaje es sumar velocidades, pero esa suma depende del recorrido mismo: de ahí que la ecuación sea difícil y la integral un buen idioma.

El **problema de valor inicial** (*initial value problem*, PVI) es $y'=f(x,y)$, $y(x_0)=y_0$. Una **solución** en un intervalo $I\ni x_0$ es una función derivable $\varphi$ cuya gráfica $(x,\varphi(x))$ queda en el dominio de $f$ y que cumple la ecuación y el dato.

**Lema 9.2** (la forma integral). Sea $f$ continua en una región $D$ del plano y $\varphi\colon I\to\mathbb R$ continua con gráfica en $D$. Entonces $\varphi$ resuelve el PVI en $I$ si y solo si

$$
\varphi(x)=y_0+\int_{x_0}^{x}f\bigl(s,\varphi(s)\bigr)\,ds\qquad\text{para todo }x\in I.\tag{9.2}
$$

**Demostración · [Lema 9.2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-integral).** ($\Rightarrow$) Si $\varphi$ es derivable con $\varphi'(s)=f(s,\varphi(s))$, esa derivada es continua, por ser composición de continuas. El teorema fundamental del cálculo da $\varphi(x)-\varphi(x_0)=\int_{x_0}^x\varphi'(s)\,ds$, y $\varphi(x_0)=y_0$. ($\Leftarrow$) La función $s\mapsto f(s,\varphi(s))$ es continua, así que $x\mapsto\int_{x_0}^xf(s,\varphi(s))\,ds$ es derivable con derivada $f(x,\varphi(x))$ (teorema fundamental). Por [(9.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-integral), $\varphi'(x)=f(x,\varphi(x))$, y en $x=x_0$ la integral es nula, luego $\varphi(x_0)=y_0$. $\blacksquare$

∎

La **forma integral** (*integral form*) tiene tres ventajas: no hay derivadas, un límite uniforme de continuas entra bajo el signo integral, y la ecuación queda como un **punto fijo** (*fixed point*): $\varphi=T[\varphi]$, donde $T$ lleva una función $u$ a $T[u](x)=y_0+\int_{x_0}^xf(s,u(s))\,ds$. Resolver el PVI es hallar una función que $T$ deja quieta. La ruta de la prueba es esta.

*Diagrama: **La ruta de la prueba.** Se escribe el PVI como integral; se exige continuidad y la condición de Lipschitz en un rectángulo; se fija el intervalo $h=\min(a,b/M)$; se itera; la suma de las diferencias converge de modo uniforme; el límite resuelve la ecuación y la unicidad sale de Gronwall; al final se prolonga hasta la solución máxima. Si una hipótesis falla (recuadro rojo), se cae en el tanque o en una ecuación sin solución.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-2))

## La condición de Lipschitz

> **Imagínalo así.** Una carretera de montaña cuya pendiente nunca pasa de cierto valor: se sube con ruedas normales. Un acantilado vertical, de pendiente infinita, no. La **condición de Lipschitz** (*Lipschitz condition*) dice que $f$, vista como función de $y$, no tiene acantilados: ninguna cuerda del gráfico es más empinada que una cota fija.

**Definición 9.3** (condición de Lipschitz en y). Sea $f$ definida en $D\subset\mathbb R^2$. Es **de Lipschitz en $y$** (*Lipschitz in $y$*) en $D$ con **constante de Lipschitz** (*Lipschitz constant*) $L\ge0$ si

$$
\lvert f(x,y_1)-f(x,y_2)\rvert\le L\,\lvert y_1-y_2\rvert\qquad\text{para todos }(x,y_1),(x,y_2)\in D.\tag{9.3}
$$

Es **localmente de Lipschitz en $y$** si cada punto de $D$ tiene un entorno donde lo es, con una $L$ que puede cambiar de entorno en entorno. La condición lleva el nombre de Rudolf Lipschitz (1832-1903).

Solo se pide algo sobre $y$: en $x$ basta la continuidad. La condición se comprueba casi siempre por la derivada.

**Proposición 9.4** (derivada continua implica Lipschitz). Si $R$ es un rectángulo cerrado y $\partial f/\partial y$ existe y es continua en $R$, entonces $f$ es de Lipschitz en $y$ en $R$ con $L=\max_R\lvert\partial f/\partial y\rvert$.

**Demostración · [Proposición 9.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-lip-derivada).** Un máximo de una función continua en un conjunto cerrado y acotado (un **compacto**, *compact set*) existe, así que $L$ es finita. Dados $(x,y_1),(x,y_2)\in R$, el segmento que los une en la vertical está en $R$ y el teorema del valor medio en la variable $y$ da un $\xi$ entre $y_1$ e $y_2$ con $f(x,y_1)-f(x,y_2)=\frac{\partial f}{\partial y}(x,\xi)(y_1-y_2)$. Tomando valores absolutos, $\lvert\cdot\rvert\le L\lvert y_1-y_2\rvert$. $\blacksquare$

∎

**Ejemplo 9.5** (quién es de Lipschitz). (a) $f=y^2$ en $\lvert y\rvert\le b$ tiene $L=2b$, porque $\lvert y_1^2-y_2^2\rvert=\lvert y_1+y_2\rvert\lvert y_1-y_2\rvert$ y $\lvert y_1+y_2\rvert\le2b$. En todo el plano no hay $L$, pero sí localmente. (b) $f=x^2+y^2$ en el rectángulo $\lvert x\rvert\le1$, $\lvert y\rvert\le1$: $\partial f/\partial y=2y$ y $L=2$. (c) $f=\lvert y\rvert$ no es derivable en $0$ y sin embargo es de Lipschitz con $L=1$, por la desigualdad $\bigl\lvert\lvert y_1\rvert-\lvert y_2\rvert\bigr\rvert\le\lvert y_1-y_2\rvert$: Lipschitz es más débil que $C^1$. (d) $f=\sqrt{\lvert y\rvert}$ **no** lo es cerca de $y=0$: con $y_2=0$ y $y_1=y>0$, $\lvert f(y)-f(0)\rvert/\lvert y\rvert=1/\sqrt y\to\infty$ cuando $y\to0$. La gráfica tiene un acantilado en el origen.

*Diagrama: **Dentro y fuera del cono.** Izquierda, $f=y^2$ entre $-1$ y $1$ queda dentro del cono $\lvert f\rvert\le2\lvert y\rvert$: es de Lipschitz con $L=2$. Derecha, $\sqrt{\lvert y\rvert}$ sale de cualquier cono: con $L=2$ está fuera para $y<1/4$ (círculo hueco) y con $L=6$ para $y<1/36$. Cuanto mayor la $L$, más cerca del origen, pero nunca desaparece.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-3))

**Observación 9.6** (Lipschitz es suficiente, no necesaria). La condición garantiza la unicidad, pero no es necesaria. La ecuación $y'=y\ln\lvert y\rvert$ (con $f(0)=0$) no es de Lipschitz en $0$ y, con todo, por $(0,0)$ pasa una sola solución: donde $y>0$, con $u=\ln y$ resulta $u'=u$ y $y=\exp(Ce^x)$, que nunca vale $0$ (con $y<0$ es igual). Una solución no nula no puede llegar a $0$ en un $x$ finito, porque entre un punto donde es no nula y el primer cero tendría esa forma, cuyo límite no es $0$. El criterio de Osgood generaliza la idea: basta $\lvert f(x,y_1)-f(x,y_2)\rvert\le\omega(\lvert y_1-y_2\rvert)$ con $\int_0\frac{dr}{\omega(r)}=\infty$ (aquí sirve $\omega(r)=r\lvert\ln r\rvert$).

## Las poligonales de Euler y las iteraciones de Picard

Hay dos modos de construir una solución sin tenerla. El primero es el del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): seguir las flechas del campo a pasos de tamaño $h$, $y_{n+1}=y_n+h\,f(x_n,y_n)$, y unir los puntos con segmentos. La **poligonal de Euler** (*Euler polygon*) es una solución aproximada que, al achicar $h$, se pega a la solución. Con ella Cauchy demostró la existencia hacia 1820; si $f$ solo es continua, las poligonales no tienen por qué converger, pero alguna subsucesión sí (argumento de Arzelà-Ascoli, que lleva al teorema de Peano de la última sección). El análisis del error está en [Análisis numérico](https://aaramirez.github.io/mate-analisis-numerico/temario.html).

*Diagrama: **Poligonales de Euler.** La solución de $y'=x^2+y^2$ con $y(0)=0$ (verde continuo, calculada con Runge-Kutta) y dos poligonales de Euler (rojo): paso $0{,}4$ (guiones) y paso $0{,}2$ (continuo). Con el paso menor la poligonal queda más cerca; ambas quedan por debajo porque la solución es convexa.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-4))

El segundo modo es el de Picard y es el que se demuestra. Se parte de la forma integral [(9.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-integral) y se usa $T$ una y otra vez.

**Definición 9.7** (iteraciones de Picard). Las **iteraciones de Picard** (*Picard iterates*) del PVI son $\varphi_0(x)=y_0$ y

$$
\varphi_{k+1}(x)=y_0+\int_{x_0}^{x}f\bigl(s,\varphi_k(s)\bigr)\,ds,\qquad k=0,1,2,\dots\tag{9.4}
$$

Es decir, $\varphi_{k+1}=T[\varphi_k]$: se mete la aproximación en el lado derecho y lo que sale es la siguiente.

**Ejemplo 9.8** (las iteradas de y' = y y de y' = x² + y²). Con $y'=y$, $y(0)=1$: $\varphi_1=1+x$, $\varphi_2=1+x+\tfrac{x^2}2$ y, en general, $\varphi_k=\sum_{j=0}^kx^j/j!$: son las sumas parciales de $e^x$, y cada iteración añade un término. Con $y'=x^2+y^2$, $y(0)=0$ (en polinomios exactos): $\varphi_1=\tfrac{x^3}3$, $\varphi_2=\tfrac{x^3}3+\tfrac{x^7}{63}$ y

$$
\varphi_3=\frac{x^3}{3}+\frac{x^7}{63}+\frac{2x^{11}}{2079}+\frac{x^{15}}{59535}.
$$

La tercera iterada acierta los términos de la serie de la solución hasta $x^{11}$; el último sobra y lo corrige la cuarta.

*Diagrama: **Picard para $y'=y$.** La exacta $e^x$ (verde continuo) y las iteradas $\varphi_0,\dots,\varphi_3$ (rojo, con guiones). A la derecha, el error máximo en $[0,1]$ de $\varphi_0,\dots,\varphi_4$: $1{,}718282$; $0{,}718282$; $0{,}218282$; $0{,}051615$ y $0{,}009948$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-5))

> **Laboratorio interactivo: Iteraciones de Picard: mira cómo cada iterada se pega más a la solución en un intervalo que se va ensanchando**
>
> Elige una ecuación, mueve el número de iteraciones $k$ y el semiancho $a$ del intervalo. La curva verde es la solución; la roja con guiones, $\varphi_k$, y las anteriores en tenue. Abajo, el error de cada iterada en escala logarítmica. Arranca con $y'=y$, $k=3$ y $a=1$: el error máximo es $0{,}051615$, el de la figura. Después pasa a $y'=y^2$ y ensancha el intervalo más allá de $x=1$: la solución $1/(1-x)$ deja de existir y las iteradas no tienen a qué pegarse.
>
> Cada iterada es φ_k+1(x) = y₀ + ∫ f(s, φ_k(s)) ds, calculada con integración numérica fina (reglas de Simpson). Arranca con y′ = y y k = 3. Prueba y′ = y² con a = 0,8, 1 y 1,5: pasado x = 1 las iteradas no sirven.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-lab-1

## El teorema de existencia y unicidad, con su demostración

Sean $x_0,y_0$ y números $a,b>0$. Sea $R=\{\lvert x-x_0\rvert\le a,\ \lvert y-y_0\rvert\le b\}$. Se supone:

- $f$ es continua en $R$, y $M=\max_R\lvert f\rvert$ (existe, porque $R$ es compacto);
- $f$ es de Lipschitz en $y$ en $R$, con constante $L$.

Se define $h=\min(a,\,b/M)$ (y $h=a$ si $M=0$). El número $h$ tiene una razón: en tiempo $h$ una solución, que tiene pendiente a lo más $M$, sube o baja a lo más $Mh\le b$ y no sale del rectángulo por arriba ni por abajo.

**Teorema 9.9** (Picard-Lindelöf (existencia y unicidad local)). Con las hipótesis anteriores, el PVI $y'=f(x,y)$, $y(x_0)=y_0$ tiene una solución $\varphi$ definida en $I_h=[x_0-h,x_0+h]$ y con gráfica en $R$. Además, si $\psi$ es otra solución con gráfica en $R$ definida en un intervalo $J\subset I_h$ que contiene a $x_0$, entonces $\psi=\varphi$ en $J$. Las iteraciones de Picard convergen uniformemente a $\varphi$ en $I_h$, con el error

$$
\max_{I_h}\lvert\varphi-\varphi_n\rvert\le\frac{M\,L^{n}h^{n+1}}{(n+1)!}\,e^{Lh}.\tag{9.5}
$$

El teorema lleva los nombres de Émile Picard (iteraciones, 1890) y Ernst Lindelöf (1894).

*Diagrama: **Dos rectángulos para $y'=x^2+y^2$ por el origen.** Izquierda, $a=b=1$: $M=2$, el moño de pendientes $\pm2$ encierra a la solución mientras $\lvert x\rvert\le h=0{,}5$. Derecha, $a=b=1/\sqrt2$: $M=1$ y $h=0{,}707107$, el mejor posible. La solución verdadera (verde) vive hasta $x=2{,}003$: el teorema es conservador.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-6))

> **Laboratorio interactivo: El intervalo del teorema: cambia f y el rectángulo, y la calculadora estima la constante de Lipschitz L, la cota M y el intervalo de existencia h = mín(a, b/M), comparado con el que tiene la solución real**
>
> Elige una ecuación con su punto inicial y mueve $a$ y $b$. La página calcula $M$ y $L$ en una rejilla fina y dibuja el rectángulo, el moño de pendientes $\pm M$ y $[x_0-h,x_0+h]$, junto con la solución verdadera. Arranca con $y'=x^2+y^2$ y $a=b=1$: $M=2$, $L=2$, $h=0{,}5$. El botón busca el mejor rectángulo: $a=b=1/\sqrt2$ y $h=0{,}707107$. Con $y'=y$ el teorema nunca promete más de $h<1$ aunque la solución exista siempre; con $y'=\sqrt{\lvert y\rvert}$ por $(0,0)$ no hay $L$ y no hay nada que garantizar.
>
> El teorema garantiza una solución única en [x₀ − h, x₀ + h] con h = mín(a, b/M), donde M es el máximo de |f| en el rectángulo y L la constante de Lipschitz. Arranca con y′ = x² + y² y a = b = 1. Después busca el mejor rectángulo, mueve a y b, y compara h con el intervalo donde la solución existe de verdad.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-lab-2

**Demostración · [Teorema 9.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-picard).** *Idea:* las iteradas no salen del rectángulo, cada una está más cerca de la anterior que la anterior de la previa, y el límite uniforme es la solución.

**Paso 1: las iteradas están bien definidas y no salen de $R$.** Por inducción: $\varphi_0\equiv y_0$ es continua y está en $R$. Si $\varphi_k$ es continua en $I_h$ con $\lvert\varphi_k-y_0\rvert\le b$, entonces $s\mapsto f(s,\varphi_k(s))$ es continua y acotada por $M$, así que $\varphi_{k+1}$ está bien definida, es continua y

$$
\lvert\varphi_{k+1}(x)-y_0\rvert\le M\lvert x-x_0\rvert\le Mh\le b.
$$

**Paso 2: la estimación.** Para $x\in I_h$ y todo $k\ge0$,

$$
\lvert\varphi_{k+1}(x)-\varphi_k(x)\rvert\le\frac{M\,L^{k}\,\lvert x-x_0\rvert^{k+1}}{(k+1)!}.
$$

Para $k=0$, $\lvert\varphi_1-\varphi_0\rvert=\bigl\lvert\int_{x_0}^xf(s,y_0)\,ds\bigr\rvert\le M\lvert x-x_0\rvert$. Si vale para $k$, restando las definiciones y usando la condición de Lipschitz (tomando $x\ge x_0$; el otro lado es igual),

$$
\lvert\varphi_{k+2}(x)-\varphi_{k+1}(x)\rvert\le\int_{x_0}^{x}L\,\lvert\varphi_{k+1}(s)-\varphi_k(s)\rvert\,ds\le L\int_{x_0}^{x}\frac{M L^k(s-x_0)^{k+1}}{(k+1)!}\,ds=\frac{M L^{k+1}(x-x_0)^{k+2}}{(k+2)!}.
$$

**Paso 3: convergencia uniforme.** Se escribe $\varphi_n=\varphi_0+\sum_{k<n}(\varphi_{k+1}-\varphi_k)$. Por el paso 2, cada sumando está acotado en $I_h$ por $ML^kh^{k+1}/(k+1)!$, y la serie de esas cotas converge (vale $\tfrac ML(e^{Lh}-1)$ si $L>0$ y $Mh$ si $L=0$). Por la **prueba M de Weierstrass** (*Weierstrass M-test*), $\varphi_n$ converge **uniformemente** (*uniformly*) a una función $\varphi$, que es continua por ser límite uniforme de continuas, y cumple $\lvert\varphi-y_0\rvert\le b$. La cola de la serie, $\sum_{k\ge n}ML^kh^{k+1}/(k+1)!\le\frac{ML^nh^{n+1}}{(n+1)!}e^{Lh}$, da [(9.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-error).

**Paso 4: $\varphi$ es solución.** Como $\lvert f(s,\varphi_n(s))-f(s,\varphi(s))\rvert\le L\lvert\varphi_n(s)-\varphi(s)\rvert\to0$ uniformemente, las integrales convergen: pasando al límite en [(9.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-picard) resulta $\varphi(x)=y_0+\int_{x_0}^xf(s,\varphi(s))\,ds$. Por el [Lema 9.2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-integral), $\varphi$ resuelve el PVI.

**Paso 5: unicidad.** Sea $\psi$ otra solución con gráfica en $R$ en $J\subset I_h$. Sea $[x_0,x_1]\subset J$ y $m=\max_{[x_0,x_1]}\lvert\varphi-\psi\rvert$, que existe y es a lo más $2b$. Restando las formas integrales, $\lvert\varphi(x)-\psi(x)\rvert\le L\int_{x_0}^x\lvert\varphi-\psi\rvert\,ds$. Por inducción en $k$,

$$
\lvert\varphi(x)-\psi(x)\rvert\le m\,\frac{\bigl(L(x-x_0)\bigr)^k}{k!}\qquad\text{para todo }k,
$$

pues si vale para $k$, integrando se obtiene la de $k+1$. Cuando $k\to\infty$ el lado derecho tiende a $0$ (es el término general de la serie de $e^{L(x-x_0)}$), luego $\varphi=\psi$. El lado izquierdo de $x_0$ es igual. $\blacksquare$

∎

Tres comentarios cierran la demostración.

**Observación 9.10** (la gráfica no se sale de R). Si $f$ está definida en un abierto mayor que $R$, una solución $\psi$ en $J\subset I_h$ **no puede** salir de $R$. Si saliera, habría un primer $x_1$ con $\lvert\psi(x_1)-y_0\rvert=b$, y hasta ahí $\lvert\psi'\rvert\le M$ da $b\le M\lvert x_1-x_0\rvert\le Mh\le b$: la igualdad obliga a $\lvert x_1-x_0\rvert=h$, el extremo de $I_h$, y $\psi$ no sigue más allá de él dentro de $J$. Por eso la unicidad vale entre **todas** las soluciones, no solo las que se declaran dentro de $R$.

**Observación 9.11** (otra demostración: una contracción). Con la norma $\lVert u\rVert_L=\max_{I_h}e^{-2L\lvert x-x_0\rvert}\lvert u(x)\rvert$, el operador $T$ es una **contracción** (*contraction*) de constante $\tfrac12$ sobre las funciones continuas de $I_h$ con $\lvert u-y_0\rvert\le b$. En efecto, $\lvert T[u]-T[v]\rvert(x)\le L\bigl\lvert\int_{x_0}^x\lvert u-v\rvert\bigr\rvert\le L\lVert u-v\rVert_L\int_{x_0}^x e^{2L\lvert s-x_0\rvert}ds\le\tfrac12e^{2L\lvert x-x_0\rvert}\lVert u-v\rVert_L$, y multiplicando por $e^{-2L\lvert x-x_0\rvert}$ queda $\lVert T[u]-T[v]\rVert_L\le\tfrac12\lVert u-v\rVert_L$. El **teorema del punto fijo de Banach** (*Banach fixed-point theorem*; en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/01-espacios-normados-y-de-banach.html)) da en un solo golpe existencia, unicidad y convergencia de las iteradas.

**Observación 9.12** (sistemas y ecuaciones de orden n). Todo lo anterior vale palabra por palabra si $y$ es un vector de $\mathbb R^m$ y $\lvert\cdot\rvert$ es una norma: solo se usó la desigualdad triangular, $\bigl\lVert\int\mathbf v\bigr\rVert\le\int\lVert\mathbf v\rVert$ y la convergencia uniforme. La excepción es la [Proposición 9.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-lip-derivada), que usa el valor medio, y este no vale tal cual para vectores: se reemplaza por $\mathbf f(x,\mathbf y_1)-\mathbf f(x,\mathbf y_2)=\int_0^1\frac{\partial\mathbf f}{\partial\mathbf y}\bigl(x,\mathbf y_2+t(\mathbf y_1-\mathbf y_2)\bigr)(\mathbf y_1-\mathbf y_2)\,dt$, y queda $L=\max\lVert\partial\mathbf f/\partial\mathbf y\rVert$ (norma del jacobiano) en un conjunto convexo. Una ecuación de orden $n$, $y^{(n)}=F(x,y,\dots,y^{(n-1)})$, es el sistema $\mathbf y'=(y_2,\dots,y_n,F)$ con $y_1=y$, $y_2=y'$, $\dots$, $y_n=y^{(n-1)}$, y el dato inicial son los $n$ valores $y(x_0),\dots,y^{(n-1)}(x_0)$. El [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html) lo usa siempre.

**Corolario 9.13** (el enunciado del capítulo 1). Si $f$ y $\partial f/\partial y$ son continuas en un abierto $D$ y $(x_0,y_0)\in D$, existe $h>0$ y una única solución del PVI en $(x_0-h,x_0+h)$.

**Demostración · [Corolario 9.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-cap1).** Se toma un rectángulo $R\subset D$ centrado en $(x_0,y_0)$. Por la [Proposición 9.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-lip-derivada), $f$ es de Lipschitz en $y$ en $R$. El [Teorema 9.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-picard) da la solución en $[x_0-h,x_0+h]$, y su restricción al intervalo abierto es la del enunciado. $\blacksquare$

∎

## La desigualdad de Gronwall y la dependencia continua de los datos iniciales

> **Imagínalo así.** Dos cuentas de ahorro con la misma tasa de interés continuo $L$, que empiezan con montos que difieren en $\delta$. La diferencia crece a lo más como $\delta e^{Lt}$: el interés compuesto trabaja también sobre la diferencia. La **desigualdad de Gronwall** (*Grönwall's inequality*) dice que el interés compuesto es el peor caso posible de cualquier proceso cuya tasa de crecimiento no pasa de $L$ por la diferencia misma.

**Lema 9.14** (desigualdad de Gronwall). Sea $u$ continua y $u\ge0$ en $[x_0,x_1]$, $A\ge0$ y $L\ge0$ constantes con

$$
u(x)\le A+L\int_{x_0}^{x}u(s)\,ds\qquad\text{para todo }x\in[x_0,x_1].
$$

Entonces $u(x)\le A\,e^{L(x-x_0)}$ en $[x_0,x_1]$.

**Demostración · [Lema 9.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-gronwall).** Sea $U(x)=A+L\int_{x_0}^xu\,ds$, derivable con $U'=Lu$. La hipótesis dice $u\le U$, y como $L\ge0$, $U'=Lu\le LU$. Entonces $\bigl(e^{-L(x-x_0)}U\bigr)'=e^{-L(x-x_0)}(U'-LU)\le0$: la función es decreciente y vale $U(x_0)=A$ en $x_0$, así que $U(x)\le Ae^{L(x-x_0)}$. Por último, $u\le U$. $\blacksquare$

∎

**Teorema 9.15** (dependencia continua del dato inicial y de la ecuación). Sea $f$ continua y de Lipschitz en $y$ con constante $L>0$ en una región $D$. Sean $\varphi$ solución de $y'=f(x,y)$ y $\psi$ solución de $y'=g(x,y)$ en $[x_0,x_1]$, con gráficas en $D$, y supón $\lvert f-g\rvert\le\varepsilon$ en $D$ y $\lvert\varphi(x_0)-\psi(x_0)\rvert=\delta$. Entonces, para $x\in[x_0,x_1]$,

$$
\lvert\varphi(x)-\psi(x)\rvert\le\delta\,e^{L(x-x_0)}+\frac{\varepsilon}{L}\bigl(e^{L(x-x_0)}-1\bigr).\tag{9.6}
$$

En particular, con $g=f$ ($\varepsilon=0$): $\lvert\varphi-\psi\rvert\le\delta e^{L(x-x_0)}$.

**Demostración · [Teorema 9.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-dependencia).** Sea $u=\lvert\varphi-\psi\rvert$. Restando las formas integrales, $\varphi'-\psi'=f(x,\varphi)-g(x,\psi)=\bigl[f(x,\varphi)-f(x,\psi)\bigr]+\bigl[f(x,\psi)-g(x,\psi)\bigr]$, de modo que $u(x)\le\delta+\int_{x_0}^x(Lu+\varepsilon)\,ds$. Sea $U(x)=\delta+\varepsilon(x-x_0)+L\int_{x_0}^xu\,ds$; entonces $u\le U$ y $U'=\varepsilon+Lu\le\varepsilon+LU$. Luego $\bigl(e^{-L(x-x_0)}U\bigr)'\le\varepsilon e^{-L(x-x_0)}$, e integrando, $e^{-L(x-x_0)}U(x)\le\delta+\tfrac\varepsilon L\bigl(1-e^{-L(x-x_0)}\bigr)$. Multiplicando por $e^{L(x-x_0)}$ y recordando $u\le U$ se obtiene [(9.6)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-cota). $\blacksquare$

∎

Dos consecuencias. Con $\delta=\varepsilon=0$, $\varphi=\psi$: Gronwall da la **unicidad** en toda región donde $f$ sea de Lipschitz, sin la restricción $h$. Y con $\varepsilon=0$, datos a distancia $\delta$ dan soluciones a distancia $\le\delta e^{L\lvert x-x_0\rvert}$: es la **dependencia continua** (*continuous dependence*) del dato. Un problema con existencia, unicidad y dependencia continua se llama **bien planteado** (*well-posed*, en el sentido de Hadamard): es el que tiene sentido simular.

*Diagrama: **La cota de Gronwall.** Separación de dos soluciones con $\delta=0{,}1$ y la cota $\delta e^{Lt}$, con $L=1$. Izquierda, $y'=y$: la separación es exactamente la cota. Derecha, $y'=-y$: la separación baja como $0{,}1e^{-t}$ y la cota, que sigue creciendo, es muy holgada.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-7))

> **Laboratorio interactivo: Gronwall: perturba el valor inicial y mira la separación entre las dos soluciones quedar siempre bajo la cota |δ|·e^(Lt)**
>
> Elige una ecuación, mueve la perturbación $\delta$ (en escala logarítmica) y el horizonte $T$. Arriba, la solución $\varphi$ (gruesa) y la perturbada $\psi$ (fina); abajo, en escala logarítmica, la separación y la cota $\delta e^{Lt}$, con $L$ la mayor $\lvert\partial f/\partial y\rvert$ entre las dos curvas. Con $y'=y$ la cota es exacta: $\delta e^{3}=2{,}008554$ para $\delta=0{,}1$ y $T=3$. Con $y'=-y$ es muy holgada. Con $y'=y^2$ o $y'=x^2+y^2$ las soluciones explotan y $L$ se dispara.
>
> φ parte de y₀ y ψ de y₀ + δ. L es la mayor |∂f/∂y| en la franja entre las dos curvas. Gronwall promete |ψ − φ| ≤ δ·e^(Lt) en todo t. Con y′ = y la cota es exacta; con y′ = −y es muy holgada. Prueba y′ = y² y y′ = x² + y² con T grande: las soluciones explotan, L se dispara y la cota se vuelve inútil.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-lab-3

La exponencial es lo mejor que se puede decir en general ($y'=y$ la alcanza), y es inútil para tiempos largos en ecuaciones que separan trayectorias: ahí empieza el caos de [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/10-caos.html).

El enunciado general, que no se demuestra aquí, dice más: si $f$ es continua y localmente de Lipschitz en $y$ en un abierto $D$ y $\varphi(x;x_0,y_0)$ es la solución máxima por $(x_0,y_0)$, entonces el conjunto de los $(x,x_0,y_0)$ donde está definida es abierto, y $\varphi$ es continua en él; si $f$ es de clase $C^k$, $\varphi$ también lo es.

## Prolongación de soluciones y explosión en tiempo finito

> **Imagínalo así.** Bacterias que solo se reproducen cuando dos se encuentran: el número de parejas crece como $y^2$ y, en unidades adecuadas, $y'=y^2$. Una población que se acelera en proporción al cuadrado de su tamaño llega al infinito **en un instante finito**; el modelo deja de valer mucho antes.

El teorema da una solución en un intervalo corto $I_h$. Se la puede **prolongar** (*continue*) tomando el extremo como nuevo punto inicial; de esa idea sale la solución más larga posible.

En esta sección $D\subset\mathbb R^2$ es abierto y $f$ es continua y localmente de Lipschitz en $y$ en $D$. Una **solución máxima** (*maximal solution*) es una que no se extiende a una solución en un intervalo mayor.

**Teorema 9.16** (prolongación). (a) Dos soluciones del mismo PVI coinciden en la intersección de sus intervalos. (b) Todo PVI tiene una solución máxima, definida en un intervalo **abierto** $(\alpha,\beta)$. (c) Si $\beta<\infty$, la gráfica de la solución máxima sobre $[x_0,\beta)$ no queda contenida en ningún compacto $K\subset D$; lo mismo en $\alpha$.

**Demostración · [Teorema 9.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-prolongacion).** (a) Sean $\varphi_1,\varphi_2$ soluciones en $J_1,J_2\ni x_0$ y $E=\{x\in J_1\cap J_2:\varphi_1(x)=\varphi_2(x)\}$. $E$ no es vacío ($x_0\in E$) y es cerrado en $J_1\cap J_2$, por continuidad. Es abierto: si $x_1\in E$, ambas resuelven el PVI con dato $y(x_1)=\varphi_1(x_1)$, y por la unicidad del [Teorema 9.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-picard) en un rectángulo de Lipschitz alrededor de $(x_1,\varphi_1(x_1))$ coinciden en un entorno de $x_1$. Un intervalo no se parte en dos abiertos disjuntos, así que $E=J_1\cap J_2$.

(b) Sea $(\alpha,\beta)$ la unión de los dominios de todas las soluciones del PVI (todos contienen a $x_0$, así que la unión es un intervalo). Por (a), las soluciones definen una sola función $\varphi$ en él, que es solución y máxima. El intervalo es abierto: si $\beta$ perteneciera al dominio, $(\beta,\varphi(\beta))\in D$ y el [Teorema 9.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-picard) daría una solución por ese punto en $[\beta-\eta,\beta+\eta]$; por (a) coincide con $\varphi$ a la izquierda y la extiende, lo que contradice que $\varphi$ sea máxima.

(c) Supón $\beta<\infty$ y que la gráfica sobre $[x_0,\beta)$ está en un compacto $K\subset D$. Con $M=\max_K\lvert f\rvert$, $\lvert\varphi'\rvert\le M$, así que $\varphi$ es lipschitziana y existe $y_\beta=\lim_{x\to\beta^-}\varphi(x)$. El punto $(\beta,y_\beta)$ es de $K\subset D$ ($K$ es cerrado). Con $\varphi(\beta):=y_\beta$, la forma integral vale hasta $\beta$ por continuidad, y $\varphi$ es solución en $[x_0,\beta]$: contradice (b). $\blacksquare$

∎

**Corolario 9.17** (una solución acotada se prolonga). Sea $f$ continua y localmente de Lipschitz en $y$ en $I\times\mathbb R$, con $I$ un intervalo abierto, y $\varphi$ la solución máxima en $(\alpha,\beta)$. Si $\beta<\sup I$, entonces $\varphi$ no está acotada en $[x_0,\beta)$.

**Demostración · [Corolario 9.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-acotada).** Si $\lvert\varphi\rvert\le B$ en $[x_0,\beta)$, la gráfica estaría en $[x_0,\beta]\times[-B,B]$, un compacto de $I\times\mathbb R$ porque $\beta<\sup I$. Es imposible por el inciso (c) del [Teorema 9.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-prolongacion). $\blacksquare$

∎

Es el resultado que usó el [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html). Cuando $\beta<\infty$ y $\lvert\varphi\rvert\to\infty$ hay **explosión en tiempo finito** (*finite-time blow-up*).

**Corolario 9.18** (crecimiento a lo más lineal: solución global). Si además $\lvert f(x,y)\rvert\le A(x)\lvert y\rvert+B(x)$ con $A,B$ continuas en $I$, toda solución máxima está definida en todo $I$.

**Demostración · [Corolario 9.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-lineal).** Supón $\beta<\sup I$. En el compacto $[x_0,\beta]\subset I$ se tiene $A\le A_0$ y $B\le B_0$. De la forma integral, $\lvert\varphi(x)\rvert\le\lvert y_0\rvert+\int_{x_0}^x(A_0\lvert\varphi\rvert+B_0)\,ds\le C+A_0\int_{x_0}^x\lvert\varphi\rvert\,ds$, con $C=\lvert y_0\rvert+B_0(\beta-x_0)$. Por Gronwall ([Lema 9.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-gronwall)), $\lvert\varphi\rvert\le Ce^{A_0(\beta-x_0)}$ en $[x_0,\beta)$: acotada, lo que contradice el [Corolario 9.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-acotada). Con $\alpha$ se razona igual. $\blacksquare$

∎

Con esto se demuestra el teorema que el [cap. 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) dejó pendiente: una lineal de orden $n$ es el sistema $\mathbf y'=A(x)\mathbf y+\mathbf g(x)$ de la [Observación 9.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-sistemas), con $\lvert\mathbf f\rvert\le\lVert A(x)\rVert\lvert\mathbf y\rvert+\lvert\mathbf g(x)\rvert$.

**Teorema 9.19** (existencia y unicidad para las lineales de orden n). Sean $p_1,\dots,p_n$ y $g$ continuas en un intervalo $I$, $x_0\in I$ y $b_0,\dots,b_{n-1}$ números cualesquiera. El PVI $y^{(n)}+p_1y^{(n-1)}+\dots+p_ny=g$, $y^{(j)}(x_0)=b_j$, tiene una única solución, y está definida en **todo** $I$.

**Demostración · [Teorema 9.19](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-lineales).** El sistema asociado tiene $\mathbf f(x,\mathbf y)=A(x)\mathbf y+\mathbf g(x)$ con $A$ y $\mathbf g$ continuas, así que $\mathbf f$ es continua y, por ser lineal en $\mathbf y$, de Lipschitz en $\mathbf y$ en cada compacto, con $L=\max\lVert A(x)\rVert$. Cumple la cota del [Corolario 9.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-lineal) con $A(x)=\lVert A(x)\rVert$ y $B=\lvert\mathbf g\rvert$. Las demostraciones del [Teorema 9.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-prolongacion) y de sus corolarios valen para vectores por la misma razón que la del teorema ([Observación 9.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-sistemas)). Por el [Teorema 9.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-prolongacion) hay una única solución máxima, y por el corolario su dominio es $I$. $\blacksquare$

∎

¿Cuándo se escapa de verdad? Para $y'=f(y)$ hay un criterio exacto.

**Proposición 9.20** (criterio de explosión para y' = f(y)). Sea $f$ continua y localmente de Lipschitz en $\mathbb R$, con $f>0$ en $[y_0,\infty)$. La solución máxima de $y'=f(y)$, $y(0)=y_0$, explota hacia la derecha en un tiempo finito si y solo si $\int_{y_0}^\infty\frac{dy}{f(y)}<\infty$, y entonces explota exactamente en $x=\int_{y_0}^\infty\frac{dy}{f(y)}$.

**Demostración · [Proposición 9.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-explosion).** Como $\varphi'=f(\varphi)>0$ mientras $\varphi\ge y_0$, la solución es creciente. Sea $G(y)=\int_{y_0}^y ds/f(s)$, con $G'=1/f>0$. Entonces $\frac d{dx}G(\varphi(x))=\varphi'/f(\varphi)=1$ y $G(\varphi(x))=x$ en $[0,\beta)$. Si $\beta=\infty$, $\varphi$ crece y tiene un límite $\ell$, finito o infinito. Si $\ell<\infty$, $x=G(\varphi(x))\le G(\ell)<\infty$ para todo $x$, absurdo; luego $\varphi\to\infty$ y $x=G(\varphi(x))\to G(\infty)$, es decir, $G(\infty)=\infty$. Así, si $G(\infty)<\infty$, necesariamente $\beta<\infty$. Si $\beta<\infty$, por el [Corolario 9.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-acotada) $\varphi$ no está acotada, y creciente, $\varphi\to\infty$ cuando $x\to\beta$; entonces $\beta=\lim G(\varphi(x))=G(\infty)$, que es finito. Ambas implicaciones dan el enunciado. $\blacksquare$

∎

Con $f=y^2$: $\int_{y_0}^\infty dy/y^2=1/y_0$, y $y=y_0/(1-y_0x)$ explota exactamente en $x=1/y_0$: con $y_0=1$ en $x=1$, con $y_0=2$ en $x=\tfrac12$; cuanto más grande el dato, antes. $y'=1+y^2$ da $y=\operatorname{tg}x$ desde $0$, con explosión en $\pi/2=1{,}570796$; $y'=y^3$ explota en $1/(2y_0^2)$. En cambio $f=y$ o $f=y\ln y$ (para $y>1$) tienen $\int dy/f=\infty$: crecen, pero no llegan al infinito en tiempo finito.

*Diagrama: **Explosión.** Izquierda, $y'=y^2$: las soluciones $y=y_0/(1-y_0x)$ para $y_0=0{,}5;1;2;-1$ tienen su asíntota vertical (guiones) en $x=1/y_0$. Derecha, $y'=x^2+y^2$ con $y(0)=0$: la solución (verde) explota en $x=2{,}003147$; la curva roja con guiones es una cota inferior que explota en $2{,}2339$ y prueba que la verdadera explota antes.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-8))

> **Laboratorio interactivo: Explosión: resuelve y' = y² desde distintos valores iniciales y mira el tiempo en que la solución se va al infinito**
>
> Elige una ecuación y mueve el valor inicial $y_0$. Arriba, la solución, con una recta de guiones en el instante de explosión; abajo, el tiempo de explosión $T$ contra $y_0$, con un círculo en el valor elegido. La lectura da la fórmula exacta cuando existe y la estimación por Runge-Kutta. Arranca con $y'=y^2$, $y_0=1$: explota en $x=1$. Con $y_0=0{,}5$ son dos unidades; con $y_0<0$ no explota hacia la derecha, sino hacia atrás. $y'=y$ no explota nunca.
>
> Arranca con y′ = y², y₀ = 1: explota justo en x = 1. Sube y₀ y la explosión llega antes. Con y₀ negativo la solución no explota hacia la derecha: explota hacia atrás. Con y′ = y no hay explosión nunca.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-lab-4

El caso $y'=x^2+y^2$ no tiene el truco de separar. Para $x\ge1$ se tiene $y'=x^2+y^2\ge1+y^2$, es decir, para $\theta=\operatorname{arctg}y$ vale $\theta'=y'/(1+y^2)\ge1$. Como $\theta<\pi/2$ siempre,

$$
x-1\le\theta(x)-\theta(1)<\frac\pi2-\theta(1)\quad\Longrightarrow\quad\beta\le1+\frac\pi2-\operatorname{arctg}y(1)=2{,}2339,
$$

usando $y(1)=0{,}350232$ del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) (calculada numéricamente). La solución **tiene** que explotar antes de $2{,}2339$; el cálculo numérico, que se detiene al hacerse enorme, da $2{,}003147$. Y el rectángulo $\lvert x\rvert,\lvert y\rvert\le1$ del teorema solo garantizaba $h=0{,}5$.

## Cuando no hay unicidad: y' = √|y|

La ecuación del tanque, con el tiempo al revés, es $y'=\sqrt{\lvert y\rvert}$. Su lado derecho es continuo, pero no es de Lipschitz en $y=0$ (el ejemplo (d) de la sección de Lipschitz). Y por $(0,0)$ pasan infinitas soluciones.

**Teorema 9.21** (las soluciones de y' = √|y| con y(0) = 0). Para cada par $-\infty\le a\le0\le b\le\infty$, la función

$$
\varphi_{a,b}(x)=\begin{cases}-\dfrac{(x-a)^2}{4}&x<a,\\[1mm] 0&a\le x\le b,\\[1mm] \dfrac{(x-b)^2}{4}&x>b\end{cases}
$$

es solución de $y'=\sqrt{\lvert y\rvert}$, $y(0)=0$ en todo $\mathbb R$, y no hay otras. En particular hay infinitas, y la solución $y\equiv0$ es $\varphi_{-\infty,\infty}$.

**Demostración · [Teorema 9.21](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-no-unicidad).** *Son soluciones.* Para $x>b$, $\varphi=\tfrac14(x-b)^2$, $\varphi'=\tfrac12(x-b)=\sqrt\varphi$. Para $x<a$, $\varphi=-\tfrac14(x-a)^2$, $\varphi'=-\tfrac12(x-a)=\tfrac12\lvert x-a\rvert=\sqrt{\lvert\varphi\rvert}$. En $[a,b]$ es $0=\sqrt0$. En $x=b$ las dos derivadas laterales valen $0$, y lo mismo en $x=a$: $\varphi$ es derivable.

*No hay otras.* Sea $\varphi$ una solución con $\varphi(0)=0$. Si $\varphi(x_1)>0$, sea $(c,d)$ la componente de $\{\varphi>0\}$ que contiene a $x_1$. Ahí $\varphi'=\sqrt\varphi>0$ y $\frac d{dx}\bigl(2\sqrt\varphi\bigr)=\varphi'/\sqrt\varphi=1$, luego $2\sqrt\varphi=x-c'$ y $\varphi=\tfrac14(x-c')^2$ con $c'$ constante; como $\varphi(c)=0$, $c'=c$. El extremo $c$ es finito (si no, $2\sqrt\varphi\ge0$ no podría igualar a $x-c'$ cuando $x\to-\infty$) y $\varphi(c)=0$. Como $\varphi$ crece en $(c,d)$ no vuelve a $0$: $d=\infty$. Así $\{\varphi>0\}$ es de la forma $(b,\infty)$ con $b\ge0$ (porque $\varphi(0)=0$). Simétricamente, $\{\varphi<0\}=(-\infty,a)$ con $a\le0$. En el resto, $\varphi=0$. Es $\varphi_{a,b}$. $\blacksquare$

∎

*Diagrama: **El abanico de $y'=\sqrt{\lvert y\rvert}$ por el origen.** El campo de direcciones (tenue) y soluciones que pasan por $(0,0)$. La gruesa ($a=-1$, $b=1$) se queda en cero entre $-1$ y $1$ y despega por la derecha como $(x-1)^2/4$; las finas despegan en otros instantes o llegan a $0$ por la izquierda. Por cada punto del eje $x$ entre $a$ y $b$ hay un camino distinto.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-9))

> **Laboratorio interactivo: Sin unicidad: en y' = √|y| con y(0) = 0, elige el instante en que la solución despega del cero y mira la familia infinita de soluciones con el mismo valor inicial**
>
> Mueve $b$ (el instante en que la solución despega del cero) y $a$ (el instante en que llega a cero por la izquierda). El menú cambia el exponente $p$ en $y'=\lvert y\rvert^p$: con $p=1/2$ es la ecuación del capítulo; con $p=1$ ya es de Lipschitz y todo se cierra. La casilla dibuja otras soluciones al azar (semilla inicial $2026$ y botón «Otra semilla»). Abajo, la función $\lvert y\rvert^p$ contra el cono $L\lvert y\rvert$: sube $L$ y mira cómo la raíz siempre se sale del cono cerca de $0$.
>
> Arranca con y′ = √|y|: por (0, 0) pasan y ≡ 0 y, para cada b ≥ 0, la curva que despega en b. Mueve b y a. Abajo, sube L: la raíz siempre sale del cono cerca de 0. Con p = 1 ya no hay despegue posible.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-lab-5

¿Por qué se rompe la unicidad? Por el acantilado de $\sqrt{\lvert y\rvert}$ en $y=0$: aun con una constante $L$ enorme, la raíz queda por encima de $L\lvert y\rvert$ para $\lvert y\rvert<1/L^2$, y por ese hueco se cuela el despegue. Al separar variables, $dy/\sqrt y=dx$ da $2\sqrt y=x-c$, es decir $y=(x-c)^2/4$ para $x\ge c$: son los despegues. Se perdió justamente la solución constante $y\equiv0$, por dividir entre $\sqrt y$ (la advertencia del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html)). El teorema de Picard-Lindelöf no es inexacto aquí: su hipótesis no se cumple.

Lo mismo para $y'=\lvert y\rvert^p$ con $y(0)=0$: hay unicidad si $p\ge1$ (con $p=1$ es de Lipschitz y con $p>1$ es $C^1$) y no la hay si $0<p<1$; con $p<0$, $f$ ni siquiera es continua en $0$.

¿Y si solo se pide continuidad? Para eso hay un teorema distinto.

**Teorema 9.22** (Peano (enunciado, sin demostración)). Si $f$ es continua en el rectángulo $R$ de antes, con $M=\max_R\lvert f\rvert$, el PVI $y'=f(x,y)$, $y(x_0)=y_0$ tiene **al menos una** solución definida en $[x_0-h,x_0+h]$, con $h=\min(a,b/M)$.

La existencia sin Lipschitz (**teorema de Peano**, *Peano existence theorem*, Giuseppe Peano, 1886) se prueba con poligonales de Euler y el teorema de Arzelà-Ascoli; está en [Análisis funcional](https://aaramirez.github.io/mate-analisis-funcional/03-espacios-de-funciones-continuas.html). Dice que lo que falla en $y'=\sqrt{\lvert y\rvert}$ no es la existencia, sino la unicidad. Algo parecido se discute en la física con el **domo de Norton** (*Norton's dome*): una bola sobre una cúpula de forma justa que puede empezar a rodar en un instante cualquiera sin causa.

*Diagrama: **Qué garantiza cada hipótesis.** Si $f$ es continua y de Lipschitz en $y$, por cada punto pasa exactamente una solución, local; si solo es continua, al menos una (Peano), y pueden ser infinitas; si no es continua, quizá ninguna ($y'=\operatorname{sgn}x$ no tiene solución, porque una derivada no puede saltar de $-1$ a $1$ sin pasar por los valores intermedios). Abajo, el aviso común: la existencia es local y se prolonga hasta escapar de todo compacto.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#09-diagrama-10))

### Práctica (en la terminal): Las iteraciones de Picard con SymPy y la explosión con SciPy

Vas a usar la carpeta `edo` que se creó en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html). Activa el entorno:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `picard.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
from sympy import symbols, integrate, Integer, exp, series, lambdify
from scipy.integrate import solve_ivp

x, s = symbols("x s")

def picard(f, y0, n):
    """Primeras n iteraciones de Picard de y' = f(x, y), y(0) = y0."""
    fs = [Integer(y0)]
    for _ in range(n):
        fs.append((y0 + integrate(f(s, fs[-1].subs(x, s)), (s, 0, x))).expand())
    return fs

# 1. y' = y, y(0) = 1: las seis primeras iteradas
for k, p in enumerate(picard(lambda t, y: y, 1, 6)):
    print(f"phi_{k} =", p)
print("serie de e^x hasta x^6:", series(exp(x), x, 0, 7).removeO())

# 2. y' = x^2 + y^2, y(0) = 0: la iterada 3 acierta hasta x^11
for k, p in enumerate(picard(lambda t, y: t**2 + y**2, 0, 4)):
    print(f"phi_{k} =", p)

# 3. el error de phi_3 para y' = y en [0, 1] y la cota del teorema
f3 = lambdify(x, picard(lambda t, y: y, 1, 3)[-1], "numpy")
t = np.linspace(0, 1, 1001)
print("error máximo de phi_3 en [0, 1]:", float(np.max(np.abs(np.exp(t) - f3(t)))))

# 4. y' = x^2 + y^2, y(0) = 0: ¿dónde explota? (sin y con un evento que detiene la integración)
sin_evento = solve_ivp(lambda x, u: [x**2 + u[0] ** 2], (0, 3), [0.0], rtol=1e-10, atol=1e-12)
print("sin evento:", sin_evento.status, sin_evento.message, "| se detuvo en x =", sin_evento.t[-1])
grande = lambda x, u: abs(u[0]) - 1e8
grande.terminal = True
con_evento = solve_ivp(lambda x, u: [x**2 + u[0] ** 2], (0, 3), [0.0], events=grande, rtol=1e-12, atol=1e-14)
print("con evento |y| = 1e8: x =", con_evento.t[-1])
print("cota por la comparación 1 + pi/2 - arctan y(1):", 1 + np.pi / 2 - np.arctan(solve_ivp(lambda x, u: [x**2 + u[0] ** 2], (0, 1), [0.0], rtol=1e-12, atol=1e-14).y[0, -1]))
```

Ejecútalo.

```
python picard.py
```

En esta máquina imprimió:

```
phi_0 = 1
phi_1 = x + 1
phi_2 = x**2/2 + x + 1
phi_3 = x**3/6 + x**2/2 + x + 1
phi_4 = x**4/24 + x**3/6 + x**2/2 + x + 1
phi_5 = x**5/120 + x**4/24 + x**3/6 + x**2/2 + x + 1
phi_6 = x**6/720 + x**5/120 + x**4/24 + x**3/6 + x**2/2 + x + 1
serie de e^x hasta x^6: x**6/720 + x**5/120 + x**4/24 + x**3/6 + x**2/2 + x + 1
phi_0 = 0
phi_1 = x**3/3
phi_2 = x**7/63 + x**3/3
phi_3 = x**15/59535 + 2*x**11/2079 + x**7/63 + x**3/3
phi_4 = x**31/109876902975 + 4*x**27/3341878155 + 662*x**23/10438212015 + 82*x**19/37328445 + 13*x**15/218295 + 2*x**11/2079 + x**7/63 + x**3/3
error máximo de phi_3 en [0, 1]: 0.05161516179237857
sin evento: -1 Required step size is less than spacing between numbers. | se detuvo en x = 2.003147359456279
con evento |y| = 1e8: x = 2.0031473494270386
cota por la comparación 1 + pi/2 - arctan y(1): 2.2339149795198647
```

Cambia `picard(lambda t, y: y, 1, 6)` por `picard(lambda t, y: y**2, 1, 6)` y compara con la serie de `1/(1 - x)`.

**Qué observar:** las iteradas de $y'=y$ son las sumas parciales de $e^x$, y $\varphi_3$ tiene el error $0{,}051615$ de la figura. En $y'=x^2+y^2$ cada iteración agrega términos correctos de la serie. Sin el evento, SciPy se detiene en $x=2{,}003147$ porque el paso que necesitaría es más chico que la separación entre números: es la explosión. La cota $2{,}2339$ queda por encima, como debe.

> **En la práctica.** **Dónde vive esta teoría.** Todo integrador de ecuaciones diferenciales supone el teorema: `scipy.integrate.solve_ivp` y `odeint` aproximan *la* solución, y tiene sentido hablar de ella porque es única y depende continuamente de los datos. Cuando la solución explota, el integrador de paso adaptable **RK45** (*Runge-Kutta 4(5)*, el método por defecto de SciPy) reduce el paso hasta fallar, como en la práctica; los eventos (`events=`) lo detienen antes. `sympy.dsolve` resuelve $y'=y^2$ con $y(0)=1$ y devuelve `Eq(y(x), -1/(x - 1))`, que es $1/(1-x)$, sin avisar que solo vale para $x<1$. Para $y'=\sqrt{\lvert y\rvert}$ con $y(0)=0$, `solve_ivp` devuelve $y\equiv0$ en todo el intervalo, una sola de las infinitas soluciones, y no avisa de las otras.

## Ejercicios

**Ejercicio 9.1** ★☆☆. Escribe $y'=x+y$, $y(0)=1$ en forma integral y calcula $\varphi_1,\varphi_2,\varphi_3$. Compara con la solución exacta $y=2e^x-x-1$ desarrollada en serie.

**Pista.** Usa [(9.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-picard) con $f(s,y)=s+y$. Cada integral es de un polinomio.

**Solución.** $\varphi_0=1$. $\varphi_1=1+\int_0^x(s+1)\,ds=1+x+\tfrac{x^2}2$. $\varphi_2=1+\int_0^x(s+1+s+\tfrac{s^2}2)\,ds=1+x+x^2+\tfrac{x^3}6$. $\varphi_3=1+\int_0^x\bigl(s+1+s+s^2+\tfrac{s^3}6\bigr)ds=1+x+x^2+\tfrac{x^3}3+\tfrac{x^4}{24}$. La serie de $2e^x-x-1$ es $1+x+x^2+\tfrac{x^3}3+\tfrac{x^4}{12}+\cdots$: $\varphi_3$ acierta hasta $x^3$ y falla en $x^4$, que corrige la cuarta iterada.

**Ejercicio 9.2** ★☆☆. Decide si $f$ es de Lipschitz en $y$ en la región dada y, si lo es, da una $L$: (a) $f=x\operatorname{sen}y$ en $\lvert x\rvert\le3$, $y\in\mathbb R$; (b) $f=y^3$ en $\lvert y\rvert\le2$; (c) $f=y^{1/3}$ en $\lvert y\rvert\le1$; (d) $f=\lvert y\rvert+x$ en $\mathbb R^2$.

**Pista.** Si hay $\partial f/\partial y$ acotada, aplica la [Proposición 9.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-lip-derivada). En (c) mira $y_2=0$, $y_1\to0$.

**Solución.** (a) $\lvert\partial f/\partial y\rvert=\lvert x\cos y\rvert\le3$: sí, $L=3$ en toda la banda. (b) $\partial f/\partial y=3y^2\le12$: sí, $L=12$. (c) No: $\lvert y^{1/3}-0\rvert/\lvert y\rvert=y^{-2/3}\to\infty$. (d) Sí, $L=1$, por $\bigl\lvert\lvert y_1\rvert-\lvert y_2\rvert\bigr\rvert\le\lvert y_1-y_2\rvert$, aunque no sea derivable en $y=0$.

**Ejercicio 9.3** ★☆☆. Usando la galería: (a) halla el instante de explosión de $y'=y^2$ con $y(0)=2$ y con $y(0)=0{,}1$; (b) halla el de $y'=1+y^2$ con $y(0)=0$ y escribe la solución; (c) di si $y'=y\ln y$ con $y(0)=2$ explota.

**Pista.** Usa la [Proposición 9.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-explosion): $T=\int_{y_0}^\infty dy/f(y)$.

**Solución.** (a) $T=1/y_0$: $\tfrac12$ y $10$. (b) $T=\int_0^\infty dy/(1+y^2)=\pi/2$, y la solución es $y=\operatorname{tg}x$. (c) $\int_2^\infty\frac{dy}{y\ln y}=\ln\ln y\,\big|_2^\infty=\infty$: no explota; $y=\exp(\ln2\,e^x)$ existe para todo $x$.

**Ejercicio 9.4** ★★☆. Para $y'=y^2$ por $(0,1)$, con el rectángulo $\lvert x\rvert\le a$, $\lvert y-1\rvert\le b$, calcula $M$, $L$ y $h$ en función de $a$ y $b$, y halla el mejor $h$. Compáralo con el intervalo real de existencia.

**Pista.** En $\lvert y-1\rvert\le b$ el máximo de $y^2$ es $(1+b)^2$. Maximiza $b/(1+b)^2$.

**Solución.** $M=(1+b)^2$, $L=2(1+b)$, $h=\min\bigl(a,b/(1+b)^2\bigr)$. La función $b/(1+b)^2$ tiene derivada $(1-b)/(1+b)^3$, así que su máximo es en $b=1$ y vale $\tfrac14$: con $a\ge\tfrac14$, el mejor $h$ es $\tfrac14$. La solución real es $1/(1-x)$, que existe en $(-\infty,1)$: el teorema promete $(-\tfrac14,\tfrac14)$ y es verdad, pero es poco. Se alarga prolongando.

**Ejercicio 9.5** ★★☆. Demuestra con Gronwall que, si $f$ es continua y de Lipschitz en $y$ en una banda $[x_0,x_1]\times\mathbb R$ con constante $L$, el PVI tiene a lo más una solución en $[x_0,x_1]$. Después aplica el [Teorema 9.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-dependencia) a $y'=-y+0{,}01\operatorname{sen}y$ frente a $y'=-y$ con $y(0)=1$ en $[0,5]$: da la cota y compárala con el error máximo real en $[0,5]$, $0{,}00344$.

**Pista.** Con $\delta=0$ y $\varepsilon=0$ en la [(9.6)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#eq:ed09-cota). Para la segunda parte, $f=-y$ tiene $L=1$ y $\lvert f-g\rvert\le0{,}01$.

**Solución.** Si $\varphi$ y $\psi$ resuelven el PVI, $u=\lvert\varphi-\psi\rvert$ cumple $u\le L\int_{x_0}^xu$: Gronwall con $A=0$ da $u\le0$. Para la segunda parte, la cota crece hasta $0{,}01(e^5-1)=1{,}474$ en $x=5$ y el error máximo en $[0,5]$ es $0{,}00344$ (en $x=5$ es $0{,}00034$): cierta, pero cientos de veces mayor, porque Gronwall ve el peor caso (el de $y'=+y$) y $y'=-y$ disipa.

**Ejercicio 9.6** ★★☆. Demuestra que si $\varphi$ y $\psi$ son soluciones de $y'=f(x,y)$ en un intervalo $I$, con $f$ continua y localmente de Lipschitz en $y$, y $\varphi(x_0)<\psi(x_0)$ en algún punto, entonces $\varphi<\psi$ en todo $I$.

**Pista.** Si no, la función continua $\psi-\varphi$ vale $0$ en algún punto: usa la unicidad en ese punto.

**Solución.** Sea $w=\psi-\varphi$, continua, con $w(x_0)>0$. Si $w(x_1)\le0$ para algún $x_1\in I$, por el teorema del valor intermedio hay $x_2$ con $w(x_2)=0$: ahí $\varphi(x_2)=\psi(x_2)$ y las dos son soluciones del PVI con dato $y(x_2)=\varphi(x_2)$. Por el [Teorema 9.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-prolongacion)(a), coinciden en todo $I$, lo que contradice $w(x_0)>0$. Así que $w>0$ en todo $I$. Es «las soluciones no se cruzan» del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), ya sin reservas.

**Ejercicio 9.7** ★★☆. Halla todas las soluciones de $y'=3y^{2/3}$, $y(0)=0$. ¿Hay unicidad con $y(0)=1$?

**Pista.** Con $y\ne0$ separa variables: $y^{-2/3}dy=3\,dx$. Revisa el teorema de las soluciones de $y'=\sqrt{\lvert y\rvert}$ y haz lo mismo.

**Solución.** $y\equiv0$ es solución. Con $y\neq0$, $3y^{1/3}=3(x-c)$, $y=(x-c)^3$. La función $\varphi_{a,b}$ que vale $(x-a)^3$ para $x<a$, $0$ en $[a,b]$ y $(x-b)^3$ para $x>b$ (con $a\le0\le b$) es solución: $y'=3(x-b)^2=3y^{2/3}$ y las derivadas empalman en $0$. Son infinitas. Con $y(0)=1$ la función $y^{2/3}$ es de Lipschitz cerca de $y=1$ (derivada $\tfrac23y^{-1/3}$ continua), y la unicidad vale: $y=(x+1)^3$ mientras $y>0$, es decir $x>-1$.

**Ejercicio 9.8** ★★★. Demuestra que $y'=y-y^3$ con $y(0)=\tfrac12$ está definida para todo $x\in\mathbb R$ y que $0<y<1$.

**Pista.** $y\equiv0$ y $y\equiv1$ son soluciones. Usa la unicidad (ejercicio 6) y el corolario de las soluciones acotadas.

**Solución.** $f=y-y^3$ es de clase $C^1$ y localmente de Lipschitz. $y\equiv0$ y $y\equiv1$ resuelven la ecuación, así que por el ejercicio 6 la solución con $y(0)=\tfrac12$ cumple $0<y<1$ en todo su dominio. Está acotada, así que por el [Corolario 9.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html#ed09-cor-acotada) no puede tener $\beta<\infty$ ni $\alpha>-\infty$: el dominio es todo $\mathbb R$.

## Con la IA

### Prompt para la IA: Ponme a prueba: ¿se cumplen las hipótesis?

```
Dame cinco PVI $y'=f(x,y)$, algunos con $f$ de Lipschitz cerca del dato y otros no. Yo diré si Picard-Lindelöf garantiza solución única y por qué. Corrige cada respuesta y dime qué parte de la hipótesis revisé mal, sin darme el intervalo.
```

### Prompt para la IA: Revisa mi demostración de unicidad

```
Voy a escribir mi demostración de que dos soluciones del mismo PVI coinciden usando Gronwall. Señala el primer paso no justificado (por ejemplo, que $L$ sea global o que las gráficas estén en la misma región) sin darme la demostración.
```

## La idea clave

Una ecuación diferencial no promete por sí sola que la solución exista, que sea una por cada punto ni que llegue lejos. Todo eso hay que demostrarlo, y se demuestra pasando a la integral: si el lado derecho es continuo y de Lipschitz en $y$, las iteraciones de Picard convergen y la solución es única; si solo es continuo, hay solución (Peano) pero puede haber infinitas ($y'=\sqrt{\lvert y\rvert}$); y la solución máxima se prolonga hasta escapar de todo compacto, y si no se lo impide una cota, se escapa en tiempo finito ($y'=y^2$). **Si el campo es de Lipschitz, por cada punto pasa exactamente una solución.**

## Pruébate

### Pruébate

- **¿Qué dice la forma integral del PVI y por qué sirve?**
  Respuesta: $\varphi(x)=y_0+\int_{x_0}^xf(s,\varphi(s))\,ds$: no tiene derivadas, y los límites uniformes pasan bajo la integral.
- **¿Por qué $\sqrt{\lvert y\rvert}$ no es de Lipschitz cerca de $0$?**
  Respuesta: El cociente $\lvert\sqrt y-0\rvert/y=1/\sqrt y$ no tiene cota.
- **¿Qué intervalo garantiza el teorema de Picard-Lindelöf?**
  Respuesta: $[x_0-h,x_0+h]$ con $h=\min(a,b/M)$.
- **¿Cuál es la estimación que prueba la convergencia de las iteradas?**
  Respuesta: $\lvert\varphi_{k+1}-\varphi_k\rvert\le ML^k\lvert x-x_0\rvert^{k+1}/(k+1)!$, el término de una serie convergente.
- **¿Qué dice Gronwall sobre dos soluciones con datos a distancia $\delta$?**
  Respuesta: Que quedan a distancia $\le\delta e^{L\lvert x-x_0\rvert}$.
- **¿Cuándo explota $y'=y^2$ con $y(0)=y_0>0$?**
  Respuesta: En $x=1/y_0$, porque $y=y_0/(1-y_0x)$.
- **¿Cuántas soluciones tiene $y'=\sqrt{\lvert y\rvert}$, $y(0)=0$?**
  Respuesta: Infinitas: $y\equiv0$ y las que despegan en $b\ge0$ o llegan a $0$ en $a\le0$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué dice el teorema de Arzelà-Ascoli y por qué permite demostrar el teorema de Peano con poligonales de Euler?
   Pista: busca «Arzelà–Ascoli theorem» y «Peano existence theorem proof».
2. ¿Qué es el teorema del punto fijo de Banach y qué se necesita de un espacio para que valga?
   Pista: busca «Banach fixed-point theorem» y «complete metric space».
3. ¿Cómo se demuestra la unicidad con el criterio de Osgood y por qué $\sqrt{\lvert y\rvert}$ no lo cumple?
   Pista: busca «Osgood uniqueness theorem» y «modulus of continuity».
4. ¿Cómo estima el error local un par encajado de Runge-Kutta como el RK45?
   Pista: busca «embedded Runge-Kutta» y «Dormand–Prince».
5. ¿Qué es un problema mal planteado, como el calor hacia atrás?
   Pista: busca «ill-posed problem» y «backward heat equation».

## Para saber más

### Para saber más

- [Picard–Lindelöf theorem](https://en.wikipedia.org/wiki/Picard%E2%80%93Lindel%C3%B6f_theorem) · el teorema del capítulo, con sus variantes, en inglés
- [Grönwall's inequality](https://en.wikipedia.org/wiki/Gr%C3%B6nwall%27s_inequality) · la desigualdad y sus versiones, en inglés
- [Peano existence theorem](https://en.wikipedia.org/wiki/Peano_existence_theorem) · la existencia sin Lipschitz y el ejemplo de \sqrt{\lvert y\rvert}, en inglés
- [Lipschitz continuity](https://en.wikipedia.org/wiki/Lipschitz_continuity) · la condición, sus ejemplos y su relación con la derivada, en inglés
- [Banach fixed-point theorem](https://en.wikipedia.org/wiki/Banach_fixed-point_theorem) · la demostración por contracción, en inglés
- [Well-posed problem](https://en.wikipedia.org/wiki/Well-posed_problem) · el criterio de Hadamard, en inglés
- [Torricelli's law](https://en.wikipedia.org/wiki/Torricelli%27s_law) · la rapidez de salida del tanque, en inglés
- [Norton's dome](https://en.wikipedia.org/wiki/Norton%27s_dome) · la falta de unicidad en un problema de mecánica, en inglés
- [scipy.integrate.solve_ivp](https://docs.scipy.org/doc/scipy/reference/generated/scipy.integrate.solve_ivp.html) · el integrador y los eventos de la práctica, en inglés

---

# Sistemas lineales y la exponencial de una matriz

*Dos tanques de agua conectados por tubos, un resorte, un circuito con varias mallas: muchas cosas cambian juntas y cada una depende de las demás. Su lenguaje natural es el sistema de primeras derivadas x' = Ax. Este capítulo muestra que toda ecuación lineal de orden n es un sistema, que las soluciones de un sistema forman un espacio de dimensión n con una matriz fundamental, que los valores y vectores propios la arman, y que la exponencial de una matriz, e^(tA), da la respuesta completa. Después la obtiene con la transformada de Laplace, resuelve el caso con fuerza (fórmula de Cauchy) y estudia el sistema adjunto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un tanque de 100 litros de agua con 50 gramos de sal disueltos está conectado por tubos a un segundo tanque, igual, con agua pura. Una bomba pasa agua del primero al segundo, otra la devuelve, y el sistema recibe y entrega agua por afuera. La sal se reparte poco a poco entre los dos. ¿Cuánta sal hay en cada tanque a los 10 minutos? ¿Y a los 30? Un solo tanque se resolvió en el [capítulo 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html) con una ecuación; aquí hay **dos cantidades que se influyen mutuamente**, y una ecuación no alcanza: hace falta un sistema.

Se supone el [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html) (superposición, wronskiano), el [capítulo 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) (el polinomio característico y el resorte) y el [capítulo 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) (Laplace). De Álgebra lineal se usan los valores propios (*eigenvalues*) y los vectores propios (*eigenvectors*), pero se recuerda cada hecho que se necesita. La variable independiente es el tiempo $t$, y las cantidades que cambian se juntan en un **vector** $\mathbf x(t)$.

El modelo. Sea $x_1(t)$ los gramos de sal del tanque 1 y $x_2(t)$ los del tanque 2, con 100 L en cada uno. Entra agua pura al tanque 1 a 4 L/min; del 1 al 2 pasan 6 L/min; del 2 al 1 vuelven 2 L/min; del 2 salen 4 L/min. Los volúmenes no cambian (el tanque 1 recibe $4+2=6$ y entrega $6$; el 2 recibe $6$ y entrega $2+4=6$). En un tubo que lleva $q$ L/min de un tanque de concentración $x/100$ g/L viaja $q\,x/100$ g/min de sal. La variación de sal es lo que entra menos lo que sale (como en el tanque del capítulo 3):

$$
\begin{aligned}
x_1' &= -\tfrac{6}{100}x_1+\tfrac{2}{100}x_2,\\
x_2' &= \ \ \tfrac{6}{100}x_1-\tfrac{6}{100}x_2,
\end{aligned}
\qquad\text{es decir}\qquad
\mathbf x'=A\mathbf x,\quad A=\begin{pmatrix}-0{,}06&0{,}02\\0{,}06&-0{,}06\end{pmatrix}.\tag{10.1}
$$

Las unidades de $A$ son 1/min, y las de $\mathbf x'$, g/min. Todas las derivadas están dadas a la vez por una matriz que multiplica al vector.

*Diagrama: **Dos tanques conectados.** Dos tanques de 100 L. Agua pura entra al tanque 1 a 4 L/min; el tanque 1 pasa 6 L/min al 2; el 2 devuelve 2 L/min al 1 y vierte 4 L/min fuera. Cada flecha lleva el caudal y la sal que transporta (por ejemplo, $0{,}06\,x_1$ g/min en el tubo del 1 al 2). Abajo, el sistema $\mathbf x'=A\mathbf x$ que resulta.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-1))

**Observación 10.1** (La galería). **Dos tanques** (entran aquí, como pareja del tanque de salmuera del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)): 100 L cada uno; entra agua pura a 4 L/min al tanque 1; del 1 al 2 pasan 6 L/min; del 2 al 1 vuelven 2 L/min; salen 4 L/min del 2; $\mathbf x(0)=(50,0)$ g y $A=\begin{pmatrix}-0{,}06&0{,}02\\0{,}06&-0{,}06\end{pmatrix}$.

**Observación 10.2** (La galería). **El resorte** (entró en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), pasó por el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) y vuelve aquí como sistema, y en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)): $y''+cy'+4y=F_0\cos\omega t$ con $m=1$ kg y $k=4$ N/m; ejemplo subamortiguado $c=1$.

Las preguntas del capítulo son cuatro: ¿qué ecuaciones son en realidad sistemas?, ¿cuántas soluciones independientes tiene $\mathbf x'=A\mathbf x$ y cómo se arman?, ¿cuál es la fórmula para $\mathbf x(t)$ a partir de $\mathbf x(0)$? y ¿cómo se incluye una fuerza?

## De una ecuación de orden n a un sistema de primer orden

> **Imagínalo así.** Un viaje en coche se describe con la posición. Pero también se puede describir con la pareja «posición y velocidad»: la posición cambia según la velocidad y la velocidad cambia según la fuerza. Se gana algo: cada cantidad cambia **una sola vez** (primera derivada), y todo el estado del viaje cabe en un vector. Esa es la idea para cualquier ecuación de orden $n$: se toma como estado la función y sus primeras $n-1$ derivadas.

**Definición 10.3** (sistema lineal). Un **sistema lineal de primer orden** (*first-order linear system*) en $n$ incógnitas es $\mathbf x'=A(t)\mathbf x+\mathbf g(t)$, donde $\mathbf x(t)\in\mathbb R^n$, $A(t)$ es una matriz $n\times n$ y $\mathbf g(t)$ es un vector. Es **homogéneo** (*homogeneous*) si $\mathbf g=\mathbf 0$ y de **coeficientes constantes** (*constant coefficients*) si $A$ no depende de $t$. Un problema de valor inicial agrega $\mathbf x(t_0)=\mathbf x_0$.

**Teorema 10.4** (una ecuación de orden n es un sistema). Sea $y^{(n)}+a_1y^{(n-1)}+\dots+a_{n-1}y'+a_ny=g(t)$ con $a_j$ constantes. Si $\mathbf x=(x_1,\dots,x_n)=(y,y',\dots,y^{(n-1)})$, entonces $y$ resuelve la ecuación si y solo si $\mathbf x$ resuelve

$$
\mathbf x'=C\mathbf x+\begin{pmatrix}0\\\vdots\\0\\g\end{pmatrix},\qquad C=\begin{pmatrix}0&1&0&\cdots&0\\0&0&1&\cdots&0\\ \vdots&&&\ddots&\vdots\\0&0&0&\cdots&1\\-a_n&-a_{n-1}&-a_{n-2}&\cdots&-a_1\end{pmatrix}.\tag{10.2}
$$

Recíprocamente, la primera componente de toda solución del sistema resuelve la ecuación. $C$ se llama **matriz compañera** (*companion matrix*).

**Demostración · [Teorema 10.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-reduccion).** Las primeras $n-1$ filas dicen $x_k'=x_{k+1}$; la última, $x_n'=-a_nx_1-\dots-a_1x_n+g$. Si $y$ resuelve la ecuación y $x_k=y^{(k-1)}$, entonces $x_k'=y^{(k)}=x_{k+1}$ para $k<n$ y la última fila es la ecuación misma. Al revés, si $\mathbf x$ resuelve el sistema, las primeras filas dan $x_2=x_1'$, $x_3=x_2'=x_1''$, …, $x_n=x_1^{(n-1)}$, y la última fila queda $x_1^{(n)}+a_1x_1^{(n-1)}+\dots+a_nx_1=g$. $\blacksquare$

∎

Un cambio que parece de notación tiene un fruto: **todo lo que se demuestre para $\mathbf x'=A\mathbf x$ vale para ecuaciones de cualquier orden**. Además, los programas que resuelven numéricamente (como `solve_ivp` de SciPy) solo aceptan sistemas de primer orden: así se les da una ecuación de orden $n$.

El resorte de la galería, $y''+cy'+4y=0$, con $\mathbf x=(y,y')$:

$$
\mathbf x'=\begin{pmatrix}0&1\\-4&-c\end{pmatrix}\mathbf x.\tag{10.3}
$$

Cuando $c=1$, los valores propios de esta matriz son $-0{,}5\pm1{,}936492\,i$, las mismas raíces del polinomio $r^2+r+4$ del capítulo 5. No es casualidad:

**Lema 10.5** (el polinomio característico de la compañera). Para la matriz $C$ de [(10.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-companera), $\det(\lambda I-C)=P(\lambda)=\lambda^n+a_1\lambda^{n-1}+\dots+a_n$: sus valores propios son las raíces del polinomio característico de la ecuación. Para cada raíz $\lambda$, $(1,\lambda,\dots,\lambda^{n-1})$ es un vector propio.

**Demostración · [Lema 10.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-poly).** Sea $\mathbf v(\lambda)=(1,\lambda,\dots,\lambda^{n-1})^{\mathsf T}$. Las primeras $n-1$ filas de $(\lambda I-C)\mathbf v$ son $\lambda\lambda^{k-1}-\lambda^k=0$; la última es $a_n+a_{n-1}\lambda+\dots+(\lambda+a_1)\lambda^{n-1}=P(\lambda)$. Es decir, $(\lambda I-C)\mathbf v(\lambda)=(0,\dots,0,P(\lambda))^{\mathsf T}$, lo que da la segunda afirmación. Para el determinante: la columna $j$ de $\lambda I-C$ es $\mathbf c_j$, y $\mathbf c_1+\lambda\mathbf c_2+\dots+\lambda^{n-1}\mathbf c_n=(\lambda I-C)\mathbf v(\lambda)$. Reemplazar la columna 1 por esa combinación no cambia el determinante. Queda una columna $(0,\dots,0,P(\lambda))^{\mathsf T}$; desarrollando por ella, $\det=(-1)^{n+1}P(\lambda)\cdot M$, con $M$ el determinante del bloque que queda al quitar la fila $n$ y la columna 1, que es triangular con $-1$ en la diagonal: $M=(-1)^{n-1}$. Luego $\det(\lambda I-C)=P(\lambda)$. $\blacksquare$

∎

**Ejemplo 10.6** (un caso de orden 3). De $y'''-y''-y'+y=0$ ($a_1=-1$, $a_2=-1$, $a_3=1$; el ejemplo del capítulo 5) sale $C=\begin{pmatrix}0&1&0\\0&0&1\\-1&1&1\end{pmatrix}$. Su polinomio característico es $\lambda^3-\lambda^2-\lambda+1=(\lambda-1)^2(\lambda+1)$: valores propios $1$ (doble) y $-1$.

> **Laboratorio interactivo: De orden n a sistema: elige o escribe los coeficientes de una ecuación de tercer orden y mira a la página convertirla en x' = Ax, con la matriz compañera y su polinomio característico, que es el de la ecuación**
>
> Elige una ecuación del menú o mueve $a_1$, $a_2$ y $a_3$ con los deslizadores (la ecuación es $y'''+a_1y''+a_2y'+a_3y=0$), y los datos iniciales. La página arma la matriz compañera, calcula su polinomio característico **desde la matriz** (con las trazas de sus potencias, sin mirar la ecuación) y lo compara con el de la ecuación; resuelve el sistema y dibuja $y$, $y'$ y $y''$.. Arranca con $y'''-y''-y'+y=0$. Prueba la de raíces $-1,-2,-3$ y la que mezcla un resorte con un filtro ($y'''+2y''+5y'+4y=0$).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-lab-1

Una ecuación de orden $n$ **no** es lo único que genera un sistema. El de los tanques no sale de una sola ecuación: sale de dos balances. Con todo, aquí también se puede eliminar una incógnita. De $x_1'=-0{,}06x_1+0{,}02x_2$ se despeja $0{,}02x_2=x_1'+0{,}06x_1$; al derivar la primera ecuación y sustituir la segunda queda $x_1''+0{,}12x_1'+0{,}0024x_1=0$, cuyo polinomio $\lambda^2+0{,}12\lambda+0{,}0024$ es el de $A$ (traza, *trace*, la suma de la diagonal: $-0{,}12$; determinante, *determinant*: $0{,}0024$). El sistema es el lenguaje general; la ecuación de orden $n$, un caso.

*Diagrama: **De orden 3 a un sistema.** Una cadena de tres integradores: $y'''$ entra al primero, cuya salida es $y''$ ($=x_3$); el segundo da $y'$ ($=x_2$) y el tercero, $y$ ($=x_1$). La ecuación $y'''=-a_1y''-a_2y'-a_3y$ cierra el lazo: las tres salidas, multiplicadas por $-a_1$, $-a_2$ y $-a_3$, vuelven a la entrada. Cada integrador es una fila $x_k'=x_{k+1}$ de la matriz compañera y el lazo es su última fila.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-2))

*Diagrama: **El resorte como sistema.** Izquierda: el plano $(y,y')$ del resorte con $c=1$. Las órbitas giran hacia adentro en espiral hasta el equilibrio: lleno en verde, porque es estable. Derecha: los valores propios de la matriz [(10.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-resorte) (× en azul) en el plano complejo, con el semiplano izquierdo sombreado. Las raíces del polinomio $r^2+r+4$ y los valores propios de la matriz compañera son los mismos dos puntos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-3))

Los dibujos siguen la leyenda del [capítulo 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): soluciones en azul, equilibrios con la marca del tipo, raíces como ×, el semiplano estable sombreado.

## La matriz fundamental y el espacio de soluciones

> **Imagínalo así.** Una caja con $n$ perillas independientes. Cada solución del sistema homogéneo queda fijada por sus $n$ datos iniciales, uno por cada incógnita. Si se tienen $n$ soluciones cuyos datos iniciales no dependen unos de otros, con ellas se arma cualquier otra: es una base, igual que en Álgebra lineal. La matriz que pone esas soluciones como columnas es la **matriz fundamental**.

Para sistemas lineales el teorema de existencia y unicidad es más fuerte que el general y se enuncia sin demostración (el caso general, con Picard-Lindelöf, está en el [capítulo 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)).

**Teorema 10.7** (existencia y unicidad lineal). Si $A(t)$ y $\mathbf g(t)$ son continuas en un intervalo $I$ y $t_0\in I$, el problema $\mathbf x'=A(t)\mathbf x+\mathbf g(t)$, $\mathbf x(t_0)=\mathbf x_0$ tiene una única solución, definida en **todo** $I$.

A diferencia del caso no lineal, no hay explosión en tiempo finito: las soluciones viven en todo el intervalo donde viven los coeficientes.

**Teorema 10.8** (el espacio de soluciones). El conjunto $S$ de soluciones de $\mathbf x'=A(t)\mathbf x$ en $I$ es un espacio vectorial de dimensión $n$.

**Demostración · [Teorema 10.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-espacio).** Si $\mathbf x$ y $\mathbf y$ resuelven la ecuación, $(\alpha\mathbf x+\beta\mathbf y)'=A(\alpha\mathbf x+\beta\mathbf y)$: $S$ es un subespacio del espacio de las funciones. Fijado $t_0\in I$, la aplicación $\mathrm{ev}:S\to\mathbb R^n$, $\mathbf x\mapsto\mathbf x(t_0)$, es lineal. Es inyectiva: si $\mathbf x(t_0)=\mathbf 0$, la solución nula comparte ese dato y la unicidad dice que $\mathbf x\equiv\mathbf 0$. Es sobreyectiva: para cada $\mathbf x_0$, la existencia da una solución. Luego $S\cong\mathbb R^n$. $\blacksquare$

∎

**Definición 10.9** (matriz fundamental). Una **matriz fundamental** (*fundamental matrix*) de $\mathbf x'=A(t)\mathbf x$ es una matriz $\Phi(t)$ cuyas $n$ columnas son soluciones linealmente independientes. Cumple $\Phi'=A\,\Phi$. La **fundamental principal** en $t_0$ es la que tiene $\Phi(t_0)=I$.

**Proposición 10.10** (criterio de matriz fundamental). Una matriz $\Phi(t)$ de soluciones es fundamental si y solo si $\det\Phi(t_0)\ne0$ en algún $t_0\in I$, y entonces $\det\Phi(t)\ne0$ para **todo** $t\in I$. La solución con dato $\mathbf x(t_0)=\mathbf x_0$ es $\mathbf x(t)=\Phi(t)\Phi(t_0)^{-1}\mathbf x_0$ y toda solución es $\Phi(t)\mathbf c$ para un vector constante $\mathbf c$.

**Demostración · [Proposición 10.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-fund-criterio).** Sea $\mathrm{ev}$ la aplicación de la demostración anterior, que es un isomorfismo. Las columnas $\mathbf x_j$ son independientes en $S$ si y solo si sus imágenes $\mathbf x_j(t_0)$ lo son en $\mathbb R^n$, es decir, si y solo si $\det\Phi(t_0)\ne0$. Como $t_0$ era arbitrario, el criterio vale en cada punto: o el determinante no se anula nunca o se anula siempre. Para la última afirmación, $\Phi(t)\Phi(t_0)^{-1}\mathbf x_0$ es solución (combina columnas) y vale $\mathbf x_0$ en $t_0$; por unicidad es la solución del problema. $\blacksquare$

∎

Hay una fórmula que dice **cómo** cambia el determinante en el tiempo. Es la generalización de la fórmula de Abel del [capítulo 4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html).

**Teorema 10.11** (fórmula de Liouville). Si $\Phi'=A(t)\Phi$, entonces $W(t)=\det\Phi(t)$ cumple $W'=\operatorname{tr}A(t)\,W$ y por eso

$$
\det\Phi(t)=\det\Phi(t_0)\,\exp\!\Big(\int_{t_0}^t\operatorname{tr}A(s)\,ds\Big).\tag{10.4}
$$

**Demostración · [Teorema 10.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-liouville).** La derivada de un determinante es la suma de los $n$ determinantes que resultan de derivar una fila cada vez. En la fila $i$, $\Phi'$ vale $\sum_ja_{ij}\,(\text{fila }j\text{ de }\Phi)$. Al derivar la fila $i$ y reemplazar, todos los términos con $j\ne i$ producen un determinante con dos filas iguales, que es cero, y queda $a_{ii}\det\Phi$. Sumando sobre $i$, $W'=(\operatorname{tr}A)W$. Esta ecuación escalar se resuelve con el factor integrante del [capítulo 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html). $\blacksquare$

∎

**Corolario 10.12** (Abel como caso particular). Para la matriz compañera, $\det\Phi$ es el wronskiano $W(y_1,\dots,y_n)$ de las componentes primeras de las columnas, y $\operatorname{tr}C=-a_1$: $W'=-a_1W$. En orden 2, $W'=-pW$, la fórmula de Abel del capítulo 4.

Cuando el sistema es el de coeficientes constantes y $\Phi$ es principal en 0, la fórmula da $\det\Phi(t)=e^{t\operatorname{tr}A}$. Para los tanques, $\operatorname{tr}A=-0{,}12$: el «volumen» de cualquier conjunto de estados se encoge como $e^{-0{,}12\,t}$. El laboratorio de la sección 4 lo muestra con áreas.

## Valores y vectores propios para resolver x' = Ax

Para la teoría general de valores propios y la forma de Jordan (*Jordan normal form*), véase [Álgebra lineal avanzada: valores propios](https://aaramirez.github.io/mate-algebra-lineal-avanzada/03-valores-propios.html) y [la forma de Jordan](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html). Aquí solo se usa lo que hace falta para resolver.

> **Imagínalo así.** Las direcciones privilegiadas de una máquina. Si el sistema parte de un estado sobre una dirección especial $\mathbf v$, nunca se sale de ella: solo se encoge o se estira por un factor que depende del tiempo, y ese factor es una exponencial. Esas direcciones son los **vectores propios**, y la tasa de cambio en cada una es el **valor propio**. Un sistema sin direcciones propias reales gira.

Se busca una solución de la forma $\mathbf x=e^{\lambda t}\mathbf v$ con $\mathbf v\ne\mathbf 0$ constante, igual que en el capítulo 5 se probó $e^{rx}$.

**Teorema 10.13** (la solución de prueba). $\mathbf x(t)=e^{\lambda t}\mathbf v$ resuelve $\mathbf x'=A\mathbf x$ si y solo si $A\mathbf v=\lambda\mathbf v$ (con $\lambda$ y $\mathbf v$ reales o complejos).

**Demostración · [Teorema 10.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-propio).** $\mathbf x'=\lambda e^{\lambda t}\mathbf v$ y $A\mathbf x=e^{\lambda t}A\mathbf v$. Como $e^{\lambda t}\ne0$, son iguales si y solo si $A\mathbf v=\lambda\mathbf v$. $\blacksquare$

∎

Los valores propios son las raíces de $\det(\lambda I-A)=0$, y para cada uno se halla $\mathbf v$ resolviendo $(A-\lambda I)\mathbf v=\mathbf 0$. Faltan dos preguntas: ¿bastan para formar una base?, ¿qué pasa si son complejos o se repiten?

**Teorema 10.14** (valores propios distintos). Si $A$ tiene $n$ valores propios distintos $\lambda_1,\dots,\lambda_n$ con vectores propios $\mathbf v_1,\dots,\mathbf v_n$, entonces $\Phi(t)=\big[\,e^{\lambda_1t}\mathbf v_1\;\cdots\;e^{\lambda_nt}\mathbf v_n\,\big]$ es una matriz fundamental, y la solución con $\mathbf x(0)=\mathbf x_0$ es $\mathbf x(t)=\sum_kc_ke^{\lambda_kt}\mathbf v_k$ con $\mathbf c=[\mathbf v_1\cdots\mathbf v_n]^{-1}\mathbf x_0$.

**Demostración · [Teorema 10.14](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-distintos).** Basta ver que los $\mathbf v_k$ son independientes, porque entonces $\det\Phi(0)\ne0$ y se aplica el [Proposición 10.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-fund-criterio). Por inducción: un solo vector propio no nulo es independiente. Supón independientes $\mathbf v_1,\dots,\mathbf v_{m-1}$ y $\sum_{k\le m}\alpha_k\mathbf v_k=\mathbf 0$. Aplicando $A$ se obtiene $\sum\alpha_k\lambda_k\mathbf v_k=\mathbf 0$; restando $\lambda_m$ por la primera relación, $\sum_{k<m}\alpha_k(\lambda_k-\lambda_m)\mathbf v_k=\mathbf 0$. Por la hipótesis, $\alpha_k(\lambda_k-\lambda_m)=0$ y, como los valores propios son distintos, $\alpha_k=0$ para $k<m$; entonces $\alpha_m\mathbf v_m=\mathbf 0$ y $\alpha_m=0$. $\blacksquare$

∎

**Ejemplo 10.15** (los dos tanques de la galería). Para $A=\begin{pmatrix}-0{,}06&0{,}02\\0{,}06&-0{,}06\end{pmatrix}$, $\operatorname{tr}A=-0{,}12$ y $\det A=0{,}0036-0{,}0012=0{,}0024$. Los valores propios son $\lambda=-0{,}06\pm\sqrt{0{,}0012}$, es decir, $\lambda_1=-0{,}025359$ y $\lambda_2=-0{,}094641$ (por min). De $(A-\lambda I)\mathbf v=\mathbf 0$ en la primera fila, $(-0{,}06-\lambda)v_1+0{,}02\,v_2=0$; con $\lambda=-0{,}06\pm\sqrt{0{,}0012}$ se obtiene $v_2=\pm\frac{\sqrt{0{,}0012}}{0{,}02}v_1=\pm\sqrt3\,v_1$. Vectores propios: $\mathbf v_1=(1,\sqrt3)$ y $\mathbf v_2=(1,-\sqrt3)$. Para $\mathbf x(0)=(50,0)$: $c_1+c_2=50$ y $\sqrt3(c_1-c_2)=0$, de modo que $c_1=c_2=25$:

$$
\mathbf x(t)=25\,e^{\lambda_1t}\begin{pmatrix}1\\\sqrt3\end{pmatrix}+25\,e^{\lambda_2t}\begin{pmatrix}1\\-\sqrt3\end{pmatrix}.\tag{10.5}
$$

Con esto, $\mathbf x(10)=(29{,}1035;\,16{,}7956)$ g y $\mathbf x(30)=(13{,}1444;\,17{,}7031)$ g, que son las cifras de referencia del curso. Ambos valores propios son negativos: la sal siempre sale del sistema. El tanque 2 sube primero y baja después: su máximo, donde $x_2'=0$, ocurre cuando $x_1=x_2$ (de la segunda ecuación) en $t=\ln(2+\sqrt3)/(2\sqrt{0{,}0012})=19{,}008650$ min, con $19{,}574674$ g en cada tanque.

Pruébalo con los caudales que tú quieras. Los valores propios cambian, y con ellos el ritmo con que se vacía cada tanque.

> **Laboratorio interactivo: Dos tanques conectados: cambia los caudales y mira la concentración en cada uno**
>
> Los caudales $q_{12}$ (del 1 al 2) y $q_{21}$ (del 2 al 1) y los volúmenes son deslizadores; la entrada y la salida externas se ajustan solas para que los volúmenes no cambien. Arranca con la galería ($6$ y $2$ L/min, $100$ L cada uno, agua pura, $x(0)=(50,0)$): la lectura da $x(10)=(29{,}1035;16{,}7956)$ y los valores propios $-0{,}025359$ y $-0{,}094641$. Sube la concentración de entrada y mira a dónde tiende el sistema. Los dos tanques se dibujan con el color de su concentración.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-lab-2

Hay un tercer caso: cuando los valores propios son complejos, $\lambda=\alpha\pm i\beta$ con vector propio $\mathbf v=\mathbf u+i\mathbf w$ ($\mathbf u,\mathbf w$ reales). Como $A$ es real, las partes real e imaginaria de una solución compleja son soluciones reales (la misma observación que en el capítulo 5). Con $e^{\lambda t}=e^{\alpha t}(\cos\beta t+i\operatorname{sen}\beta t)$,

$$
\mathbf x_1=e^{\alpha t}(\mathbf u\cos\beta t-\mathbf w\operatorname{sen}\beta t),\qquad
\mathbf x_2=e^{\alpha t}(\mathbf u\operatorname{sen}\beta t+\mathbf w\cos\beta t)\tag{10.6}
$$

son dos soluciones reales e independientes. Para el resorte con $c=1$, $\lambda=-0{,}5+1{,}936492\,i$ y $\mathbf v=(1,\lambda)$ (el vector propio de la compañera): $\mathbf u=(1,-0{,}5)$, $\mathbf w=(0,1{,}936492)$. La primera componente de $\mathbf x_1$ es $e^{-t/2}\cos1{,}936492\,t$, la solución del capítulo 5.

Si un valor propio se repite, puede faltar un vector propio. El caso más sencillo es el único que hace falta para entender lo demás.

**Proposición 10.16** (valor propio doble sin segundo vector). Sea $A$ de $2\times2$ con un valor propio doble $\lambda$ y un solo vector propio $\mathbf v$ (salvo múltiplos). Existe $\mathbf w$ con $(A-\lambda I)\mathbf w=\mathbf v$, y $e^{\lambda t}\mathbf v$ y $e^{\lambda t}(t\mathbf v+\mathbf w)$ forman una base de soluciones.

**Demostración · [Proposición 10.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-defectuoso).** Por Cayley-Hamilton, $(A-\lambda I)^2=0$ (el polinomio característico es $(x-\lambda)^2$). Si $\mathbf z$ no es múltiplo de $\mathbf v$, $\mathbf v':=(A-\lambda I)\mathbf z\ne\mathbf 0$ (si fuera $\mathbf 0$, $\mathbf z$ sería otro vector propio) y $(A-\lambda I)\mathbf v'=\mathbf 0$, de modo que $\mathbf v'=\mu\mathbf v$ con $\mu\ne0$; tomando $\mathbf w=\mathbf z/\mu$ se tiene $(A-\lambda I)\mathbf w=\mathbf v$. Para $\mathbf x=e^{\lambda t}(t\mathbf v+\mathbf w)$: $\mathbf x'=e^{\lambda t}(\lambda t\mathbf v+\lambda\mathbf w+\mathbf v)$ y $A\mathbf x=e^{\lambda t}(\lambda t\mathbf v+A\mathbf w)=e^{\lambda t}(\lambda t\mathbf v+\lambda\mathbf w+\mathbf v)$. Son iguales. En $t=0$ los datos son $\mathbf v$ y $\mathbf w$, independientes (si $\mathbf w=\alpha\mathbf v$, $(A-\lambda I)\mathbf w=\mathbf 0\ne\mathbf v$), y por el [Proposición 10.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-fund-criterio) son una base. $\blacksquare$

∎

Para un valor propio de multiplicidad $m$ en dimensión mayor, aparecen soluciones $e^{\lambda t}\times(\text{polinomio de grado}<m)$ con **vectores propios generalizados** (*generalized eigenvectors*): es la forma de Jordan, que se enuncia y se desarrolla en Álgebra lineal avanzada (enlace arriba). Es el mismo fenómeno que $xe^{rx}$ en el capítulo 5.

*Diagrama: **Resolver $\mathbf x'=A\mathbf x$ por valores propios.** Se calculan los valores propios de $\det(\lambda I-A)=0$. Si son $n$ distintos (reales o complejos), cada uno aporta $e^{\lambda t}\mathbf v$; para un par complejo se toman parte real e imaginaria. Si se repite y faltan vectores propios, se agregan los generalizados: $e^{\lambda t}(t\mathbf v+\mathbf w)$. Se arma $\Phi$ y se ajusta $\mathbf c=\Phi(0)^{-1}\mathbf x_0$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-4))

El plano $(x_1,x_2)$ de los tanques (el plano de fase, que es de lo que trata el [capítulo 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)) muestra la solución anterior: dos direcciones propias y una curva que parte de $(50,0)$, se acerca primero a la dirección lenta y luego se arrastra por ella hacia el origen.

*Diagrama: **Los dos tanques en el plano de fase.** Ejes: sal del tanque 1 (horizontal) y del tanque 2 (vertical), en gramos. Las dos rectas a rayas son las direcciones propias $\mathbf v_1=(1,\sqrt3)$ (lenta, $\lambda_1=-0{,}025359$) y $\mathbf v_2=(1,-\sqrt3)$ (rápida, $\lambda_2=-0{,}094641$). Las flechas grises son el campo $\mathbf x'=A\mathbf x$ y la curva azul gruesa, la solución desde $(50,0)$, con la marca del estado a los 10 y a los 30 minutos. El origen es un equilibrio estable (lleno en verde).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-5))

*Diagrama: **La sal en el tiempo.** $x_1(t)$ y $x_2(t)$ de los tanques desde $(50,0)$ g, con sus dos modos a guiones ($25\,e^{\lambda_1t}$ y $25\,e^{\lambda_2t}$, sumados y restados con el factor $\sqrt3$). El tanque 2 sube hasta un máximo de $19{,}574674$ g en $t=19{,}008650$ min, justo donde su curva cruza a la del tanque 1, y luego baja.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-6))

Una **advertencia sobre las palabras**: los nombres de los equilibrios (nodo, silla, foco, centro) y su relación con la traza y el determinante de $A$ se estudian en el [capítulo 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html). Aquí el laboratorio de abajo muestra el retrato y las soluciones $e^{\lambda t}\mathbf v$ de cada matriz, y la lectura dice el nombre solo como adelanto.

> **Laboratorio interactivo: Retrato del sistema 2×2: elige una matriz (dos valores propios reales, complejos o repetidos) y mira sobre el plano los vectores propios y las soluciones e^(λt)v**
>
> Elige una matriz del menú o arma la tuya con los cuatro deslizadores. La página dibuja el campo, las rectas de los vectores propios reales (naranja a guiones), las soluciones $e^{\lambda t}\mathbf v$ sobre cada una (azul) y la solución que pasa por el punto que arrastras (azul grueso). Con valores propios complejos no hay rectas propias: la solución gira. Con un valor propio doble, mira si hay uno o dos vectores propios y cómo cambia el retrato. La lectura da los valores y vectores propios y la fórmula de la solución.
>
> Toca o arrastra sobre el dibujo para elegir el punto inicial, o usa los dos últimos deslizadores. Las flechas grises son el campo; las rectas naranjas, los vectores propios reales.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-lab-3

## La exponencial de una matriz

> **Imagínalo así.** Con un solo número, $x'=ax$ se resuelve con $x(t)=e^{at}x_0$: la exponencial es «dejar pasar el tiempo $t$». Con $n$ números juntos, la misma cuenta debería funcionar si $a$ se reemplaza por una matriz: $\mathbf x(t)=e^{tA}\mathbf x_0$. Hay que definir qué significa $e^{tA}$, y la serie de Taylor de la exponencial ofrece la definición.

**Definición 10.17** (exponencial de una matriz). Para una matriz $A$ de $n\times n$, $e^{A}=\sum_{k=0}^{\infty}\dfrac{A^k}{k!}=I+A+\dfrac{A^2}{2}+\dfrac{A^3}{6}+\cdots$ (**exponencial de una matriz**, *matrix exponential*), y $e^{tA}=\sum_k\dfrac{t^kA^k}{k!}$.

**Proposición 10.18** (la serie converge). La serie de $e^{A}$ converge absolutamente para toda matriz $A$, y $\lVert e^{tA}\rVert\le e^{|t|\lVert A\rVert}$.

**Demostración · [Proposición 10.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-expm-conv).** Con una norma de matriz submultiplicativa ($\lVert AB\rVert\le\lVert A\rVert\lVert B\rVert$, como la norma de operador), $\lVert A^k\rVert\le\lVert A\rVert^k$. La serie se compara con $\sum\lVert A\rVert^k/k!=e^{\lVert A\rVert}<\infty$, y por el criterio M de Weierstrass converge absoluta y uniformemente en cada conjunto acotado de $t$ (en [Sucesiones y series](https://aaramirez.github.io/mate-sucesiones-y-series/07-convergencia-uniforme.html)). La cota es la suma de esa comparación. $\blacksquare$

∎

**Teorema 10.19** (la exponencial es la matriz fundamental principal). Para una matriz constante $A$: $\dfrac{d}{dt}e^{tA}=Ae^{tA}=e^{tA}A$, $e^{0}=I$, y $e^{tA}$ es la matriz fundamental principal en $0$ de $\mathbf x'=A\mathbf x$. La solución con $\mathbf x(t_0)=\mathbf x_0$ es $\mathbf x(t)=e^{(t-t_0)A}\mathbf x_0$.

**Demostración · [Teorema 10.19](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-expm-sol).** Derivando la serie término a término (permitido: la serie de derivadas, $\sum t^{k-1}A^k/(k-1)!=A\,e^{tA}$, converge uniformemente en cada intervalo acotado por la misma comparación; ver [derivar término a término](https://aaramirez.github.io/mate-sucesiones-y-series/08-derivar-e-integrar-termino-a-termino.html)), $\frac{d}{dt}\sum\frac{t^kA^k}{k!}=\sum_{k\ge1}\frac{t^{k-1}A^{k}}{(k-1)!}=A\,e^{tA}$, y como $A$ conmuta con sus potencias también es $e^{tA}A$. Cada columna de $e^{tA}$ resuelve $\mathbf x'=A\mathbf x$, y en $t=0$ la matriz vale $I$, de determinante $1\ne0$: por el [Proposición 10.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-fund-criterio) es fundamental y principal. $\mathbf x(t)=e^{(t-t_0)A}\mathbf x_0$ resuelve la ecuación (la traslación no altera la derivada) y vale $\mathbf x_0$ en $t_0$; por unicidad es la solución. $\blacksquare$

∎

Hay propiedades que se parecen a las del número $e^{a}$ y una que no.

**Proposición 10.20** (propiedades de la exponencial). **(a)** $e^{(t+s)A}=e^{tA}e^{sA}$ y $(e^{tA})^{-1}=e^{-tA}$. **(b)** $e^{PAP^{-1}}=Pe^{A}P^{-1}$. **(c)** $\det e^{tA}=e^{t\operatorname{tr}A}$. **(d)** Si $AB=BA$, entonces $e^{A+B}=e^{A}e^{B}$. **(e)** Si $AB\ne BA$, en general $e^{A+B}\ne e^{A}e^{B}$.

**Demostración · [Proposición 10.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-expm-prop).** **(a)** Para $s$ fijo, $X(t)=e^{(t+s)A}$ y $Y(t)=e^{tA}e^{sA}$ resuelven $X'=AX$ y valen $e^{sA}$ en $t=0$; por unicidad son iguales. Con $s=-t$, $e^{tA}e^{-tA}=e^{0}=I$. **(b)** $(PAP^{-1})^k=PA^kP^{-1}$ y se suma la serie. **(c)** Es la [(10.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-liouville) con $\Phi=e^{tA}$, $\Phi(0)=I$. **(d)** Sean $\Theta(t)=e^{tA}e^{tB}$ y $\Psi(t)=e^{t(A+B)}$. Como $B$ conmuta con $A$ conmuta con toda la serie $e^{tA}$, entonces $\Theta'=Ae^{tA}e^{tB}+e^{tA}Be^{tB}=(A+B)\Theta$ con $\Theta(0)=I$; $\Psi$ cumple el mismo problema y, por unicidad, $\Theta=\Psi$. **(e)** Un caso basta. $\blacksquare$

∎

El caso de la propiedad (e): $X=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ e $Y=\begin{pmatrix}0&0\\1&0\end{pmatrix}$ no conmutan. Como $X^2=Y^2=0$, $e^{X}=I+X$ y $e^{Y}=I+Y$, así que $e^{X}e^{Y}=\begin{pmatrix}2&1\\1&1\end{pmatrix}$, $e^{Y}e^{X}=\begin{pmatrix}1&1\\1&2\end{pmatrix}$ y, por otro lado, $e^{X+Y}=\begin{pmatrix}\cosh1&\operatorname{senh}1\\\operatorname{senh}1&\cosh1\end{pmatrix}=\begin{pmatrix}1{,}543081&1{,}175201\\1{,}175201&1{,}543081\end{pmatrix}$ (los valores propios de $X+Y$ son $\pm1$). Tres matrices distintas: el orden importa.

Para calcular $e^{tA}$ en la práctica hay tres atajos, según el tipo de $A$:

- **diagonalizable**, $A=P\Lambda P^{-1}$: por (b), $e^{tA}=P\,\operatorname{diag}(e^{\lambda_1t},\dots,e^{\lambda_nt})\,P^{-1}$;
- **nilpotente** (*nilpotent*, $N^m=0$): la serie se corta, $e^{tN}=I+tN+\dots+\frac{t^{m-1}N^{m-1}}{(m-1)!}$; y si $A=\lambda I+N$, por (d), $e^{tA}=e^{\lambda t}e^{tN}$ (una caja de Jordan: $e^{t\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}}=e^{\lambda t}\begin{pmatrix}1&t\\0&1\end{pmatrix}$);
- **rotación con escala**, $A=\begin{pmatrix}a&-b\\b&a\end{pmatrix}=aI+bJ$ con $J^2=-I$: por (d) y las series del seno y el coseno, $e^{tA}=e^{at}\begin{pmatrix}\cos bt&-\operatorname{sen}bt\\\operatorname{sen}bt&\cos bt\end{pmatrix}$.

**Ejemplo 10.21** (y'' + 3y' + 2y = 0). Con $\mathbf x=(y,y')$, $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$, de valores propios $-1$ y $-2$ (vectores $(1,-1)$ y $(1,-2)$). Diagonalizando,

$$
e^{tA}=\begin{pmatrix}2e^{-t}-e^{-2t}&e^{-t}-e^{-2t}\\-2e^{-t}+2e^{-2t}&-e^{-t}+2e^{-2t}\end{pmatrix},\qquad
e^{A}=\begin{pmatrix}0{,}600424&0{,}232544\\-0{,}465088&-0{,}097209\end{pmatrix}.\tag{10.7}
$$

Su determinante es $e^{-3t}$ ($\operatorname{tr}A=-3$): en $t=1$, $e^{-3}=0{,}049787$.

La matriz $e^{tA}$ también se puede ver en el plano: mueve cada punto del plano a donde lo llevaría el sistema en el tiempo $t$. Un cuadrado se transforma en un paralelogramo de área $e^{t\operatorname{tr}A}$ por la propiedad (c).

> **Laboratorio interactivo: La exponencial de una matriz: arrastra las entradas de A y mira cómo e^(tA) transforma un cuadrado del plano con el tiempo**
>
> Mueve $a,b,c,d$ (la matriz $A$) y el tiempo $t$. La página calcula $e^{tA}$ sumando la serie y dibuja la imagen del cuadrado unitario, además de la trayectoria de cada vértice. Arranca con $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$ en $t=1$: la lectura da $e^{A}$ de arriba y su determinante $e^{-3}$. Prueba la rotación ($a=d=0$, $b=-c$), la matriz nilpotente (solo $b$) y los tanques de la galería.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-lab-4

*Diagrama: **La exponencial como una transformación del plano.** El cuadrado unitario y su imagen por $e^{tA}$ en tres matrices. A la izquierda, una diagonal $\operatorname{diag}(-0{,}5,\,0{,}3)$ que encoge y estira a lo largo de los ejes. En el centro, una caja de Jordan, que lo inclina: $\begin{pmatrix}1&t\\0&1\end{pmatrix}$. A la derecha, una rotación, que lo gira sin deformarlo. El área de la imagen es $e^{t\operatorname{tr}A}$ en cada caso.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-7))

## La matriz fundamental vía la transformada de Laplace

> **Imagínalo así.** Una lente. Si la transformada de Laplace del [capítulo 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) convierte derivar en multiplicar por $s$, un sistema de ecuaciones diferenciales se convierte en un sistema de ecuaciones **algebraicas** $(sI-A)\mathbf X=\mathbf x_0$. Resolverlo es invertir una matriz, y esa inversa es la transformada de $e^{tA}$.

**Teorema 10.22** (la transformada de la exponencial). Para $s>\lVert A\rVert$, la matriz $sI-A$ es invertible y

$$
\mathcal L\{e^{tA}\}(s)=(sI-A)^{-1},\qquad\text{es decir}\qquad e^{tA}=\mathcal L^{-1}\{(sI-A)^{-1}\}.\tag{10.8}
$$

**Demostración · [Teorema 10.22](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-laplace).** Por la [Proposición 10.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-expm-conv), $\lVert e^{tA}\rVert\le e^{t\lVert A\rVert}$: sus entradas son de orden exponencial y la transformada existe para $s>\lVert A\rVert$ (en el capítulo 6). Sea $\Phi=\mathcal L\{e^{tA}\}$ (entrada por entrada). La derivada de $e^{tA}$ es $Ae^{tA}$ y la regla de la transformada de la derivada da $s\Phi-I=A\Phi$, es decir $(sI-A)\Phi=I$. Para $s>\lVert A\rVert$, $sI-A$ es invertible (su inversa es la serie $\sum A^k/s^{k+1}$) y $\Phi=(sI-A)^{-1}$. *Comprobación directa:* $\mathcal L\{t^k/k!\}=1/s^{k+1}$, y sumar $A^k\,\mathcal L\{t^k/k!\}$ da la misma serie $\sum A^k/s^{k+1}$. $\blacksquare$

∎

Para $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$, con traza $\tau=a+d$ y determinante $\Delta=ad-bc$,

$$
(sI-A)^{-1}=\frac{1}{s^2-\tau s+\Delta}\begin{pmatrix}s-d&b\\c&s-a\end{pmatrix}.\tag{10.9}
$$

Los **polos** (*poles*) de cada entrada son las raíces de $s^2-\tau s+\Delta$, que son los valores propios. Esa es la razón de que los valores propios gobiernen el sistema: cada entrada de $e^{tA}$ es combinación de $e^{\lambda t}$ (por fracciones parciales, *partial fractions*, como en el capítulo 6).

El teorema se enuncia con $s>\lVert A\rVert$, lo que la demostración cubre; vale en realidad para $s$ mayor que la parte real de todos los valores propios (se enuncia sin demostrar). La idea: cada entrada de $(sI-A)^{-1}$ es racional en $s$ y sus polos son los valores propios, de modo que la igualdad, válida para $s>\lVert A\rVert$, se extiende a todo el semiplano a la derecha del polo más a la derecha.

**Ejemplo 10.23** (el resorte y los tanques). **El resorte con $c=1$**: $A=\begin{pmatrix}0&1\\-4&-1\end{pmatrix}$, $\tau=-1$, $\Delta=4$, $(sI-A)^{-1}=\dfrac{1}{s^2+s+4}\begin{pmatrix}s+1&1\\-4&s\end{pmatrix}$. La entrada $(1,1)$, $\dfrac{s+1}{s^2+s+4}$, es la transformada de $e^{-t/2}\big(\cos\omega t+\tfrac{1}{2\omega}\operatorname{sen}\omega t\big)$ con $\omega=\sqrt{15}/2=1{,}936492$: es la solución con $y(0)=1$, $y'(0)=0$. La entrada $(1,2)$, $1/(s^2+s+4)$, es la **función de transferencia** (*transfer function*) $H(s)$ del capítulo 6. **Los dos tanques**: $s^2+0{,}12s+0{,}0024=(s-\lambda_1)(s-\lambda_2)$, y para $\mathbf x(0)=(50,0)$, $X_1=50(s+0{,}06)/\big((s-\lambda_1)(s-\lambda_2)\big)$. Las fracciones parciales dan $x_1=25(e^{\lambda_1t}+e^{\lambda_2t})$, la primera componente de [(10.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-sol-tanques).

**Observación 10.24** (de la matriz a la función de transferencia). Si un sistema tiene entrada $u$ y salida $y$, $\mathbf x'=A\mathbf x+B\,u$, $y=C\mathbf x$, con $B$ una columna y $C$ una fila, su transformada con $\mathbf x(0)=\mathbf 0$ es $H(s)=C(sI-A)^{-1}B$. Es el puente entre este capítulo y la función de transferencia del capítulo 6, y la forma en que lo usan `python-control` y la teoría del control. Para el resorte con $B=(0,1)^{\mathsf T}$ y $C=(1,0)$, $H(s)=1/(s^2+s+4)$.

*Diagrama: **Tres caminos para $e^{tA}$.** Del centro, $e^{tA}$, parten tres rutas. La **serie** $\sum t^kA^k/k!$ (definición, sirve para nilpotentes y para programar). La **diagonalización** $Pe^{t\Lambda}P^{-1}$ (cuando hay $n$ vectores propios). La **transformada de Laplace**, $\mathcal L^{-1}\{(sI-A)^{-1}\}$ (inversa de una matriz con $s$ y fracciones parciales). Los tres dan lo mismo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-8))

## La fórmula de variación de parámetros (fórmula de Cauchy) para el sistema no homogéneo

> **Imagínalo así.** Un tanque al que cada instante entra un poco de sal nueva. Cada pizca que entra en el instante $s$ es un pequeño «impulso» de sal, y empieza desde ese momento a repartirse entre los tanques exactamente como lo haría el sistema libre. El estado en el instante $t$ es la suma de lo que hay desde el principio más la respuesta de cada pizca, vista $t-s$ minutos después. La suma de infinitas pizcas es una integral.

**Teorema 10.25** (fórmula de Cauchy). Sean $A(t)$ y $\mathbf g(t)$ continuas en $I$, $\Phi$ una matriz fundamental de $\mathbf x'=A\mathbf x$ y $t_0\in I$. La solución de $\mathbf x'=A(t)\mathbf x+\mathbf g(t)$ con $\mathbf x(t_0)=\mathbf x_0$ es

$$
\mathbf x(t)=\Phi(t)\Phi(t_0)^{-1}\mathbf x_0+\int_{t_0}^{t}\Phi(t)\Phi(s)^{-1}\mathbf g(s)\,ds.\tag{10.10}
$$

Si $A$ es constante, $\Phi(t)\Phi(s)^{-1}=e^{(t-s)A}$ y $\mathbf x(t)=e^{(t-t_0)A}\mathbf x_0+\int_{t_0}^te^{(t-s)A}\mathbf g(s)\,ds$.

**Demostración · [Teorema 10.25](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-cauchy).** *Idea (variación de parámetros, la de Lagrange del capítulo 5):* la homogénea es $\Phi\mathbf c$ con $\mathbf c$ constante; se deja que $\mathbf c$ dependa de $t$. Se prueba $\mathbf x=\Phi\mathbf c(t)$: $\mathbf x'=\Phi'\mathbf c+\Phi\mathbf c'=A\Phi\mathbf c+\Phi\mathbf c'$, y la ecuación pide $\Phi\mathbf c'=\mathbf g$, o sea $\mathbf c'=\Phi^{-1}\mathbf g$ (existe porque $\det\Phi\ne0$). Se integra: $\mathbf c(t)=\mathbf c(t_0)+\int_{t_0}^t\Phi(s)^{-1}\mathbf g(s)\,ds$, y $\mathbf x(t_0)=\Phi(t_0)\mathbf c(t_0)=\mathbf x_0$. Esto es la [(10.10)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-cauchy). Verificación: derivando (regla de Leibniz), $\mathbf x'=A\mathbf x_{\text{hom}}+A\int\Phi\Phi(s)^{-1}\mathbf g+\Phi(t)\Phi(t)^{-1}\mathbf g(t)=A\mathbf x+\mathbf g$. Para $A$ constante, $e^{tA}(e^{sA})^{-1}=e^{(t-s)A}$ por la [Proposición 10.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-expm-prop). $\blacksquare$

∎

La integral se lee así: $\mathbf g(s)\,ds$ es un pequeño impulso aplicado en el instante $s$, y $e^{(t-s)A}\mathbf g(s)\,ds$ es lo que ese impulso es, $t-s$ unidades de tiempo después. Esto es una convolución (*convolution*), $e^{tA}*\mathbf g$, la del capítulo 6.

**Ejemplo 10.26** (los tanques con salmuera). Si al tanque 1 entra salmuera de $1$ g/L en lugar de agua pura, la sal que llega es $4\cdot1=4$ g/min: $\mathbf g=(4,0)$, constante. Entonces $\int_0^te^{(t-s)A}\mathbf g\,ds=\int_0^te^{uA}\mathbf g\,du=A^{-1}(e^{tA}-I)\mathbf g$, y con $\mathbf x^*=-A^{-1}\mathbf g$ (el equilibrio, donde $A\mathbf x^*+\mathbf g=\mathbf 0$),

$$
\mathbf x(t)=\mathbf x^*+e^{tA}(\mathbf x_0-\mathbf x^*),\qquad \mathbf x^*=(100,100)\ \text{g}.\tag{10.11}
$$

El equilibrio es $1$ g/L en cada tanque: ambos acaban con la concentración de lo que entra. Desde $\mathbf x_0=\mathbf 0$: $\mathbf x(10)=(30{,}5958;\,8{,}2017)$ g, $\mathbf x(30)=(61{,}9091;\,38{,}3049)$ g y $\mathbf x(60)=(82{,}7050;\,70{,}2945)$ g.

El caso de una ecuación de orden 2 es la fórmula del capítulo 5. Con $\mathbf g=(0,g)$ y $\Phi=\begin{pmatrix}y_1&y_2\\y_1'&y_2'\end{pmatrix}$, la primera fila de $\Phi(t)\Phi(s)^{-1}$, con $\Phi(s)^{-1}=\frac{1}{W(s)}\begin{pmatrix}y_2'(s)&-y_2(s)\\-y_1'(s)&y_1(s)\end{pmatrix}$, multiplica a $\mathbf g(s)$ por $\big(y_2(t)y_1(s)-y_1(t)y_2(s)\big)/W(s)$, de modo que

$$
y_p(t)=-y_1(t)\int\frac{y_2\,g}{W}\,ds+y_2(t)\int\frac{y_1\,g}{W}\,ds,
$$

la variación de parámetros de orden 2 exactamente. El sistema es la versión general de aquel método.

> **Laboratorio interactivo: La fórmula de Cauchy: aplica una fuerza a un sistema 2×2 y mira la integral acumular, paso a paso, la respuesta a cada pequeño impulso**
>
> Elige el sistema (el resorte de la galería o los dos tanques) y la fuerza (constante, un pulso, un coseno o una rampa). La fuerza se corta en $N$ impulsos; cada uno aporta una curva fina $e^{(t-s_k)A}\mathbf g(s_k)\,\Delta s$ que empieza en $s_k$. Con el deslizador «impulsos aplicados» mira cómo se suman y se acercan a la solución exacta. La suma (naranja a guiones) y la solución exacta por Runge-Kutta (verde) coinciden cuando $N$ crece. Con los tanques y la entrada de $1$ g/L, la lectura da $\mathbf x(30)=(61{,}9091;38{,}3049)$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-lab-5

*Diagrama: **La fórmula de Cauchy, impulso por impulso.** Los tanques con salmuera de 1 g/L, tanque 1. La sal aplicada se parte en 6 impulsos (barras naranjas, abajo) y cada uno se reparte por el sistema: las curvas finas azules son $e^{(t-s_k)A}\mathbf g\,\Delta s$ (la primera componente) y su suma (guiones naranjas) sigue a la solución exacta (verde), con un salto de 20 g en cada impulso. Con más impulsos la suma es la integral de la fórmula.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-9))

## El sistema adjunto (conjugado)

> **Imagínalo así.** Una huella y su negativo. Si $\mathbf x$ describe cómo viaja algo hacia adelante, el sistema adjunto describe cómo se debe viajar hacia atrás para que cierta cantidad mida lo mismo en cada instante. Sirve para hacer una pregunta al revés: en lugar de preguntar «si empiezo aquí, ¿dónde estaré dentro de un rato?», pregunta «qué parte del estado de hoy decide el número que me importa mañana».

**Definición 10.27** (sistema adjunto). El **sistema adjunto** (*adjoint system*, también **conjugado**) de $\mathbf x'=A(t)\mathbf x$ es $\mathbf y'=-A(t)^{*}\mathbf y$, con $A^{*}$ la traspuesta (conjugada y traspuesta si $A$ es compleja; para matrices reales, $A^{*}=A^{\mathsf T}$). El producto escalar es $\langle\mathbf y,\mathbf x\rangle=\mathbf y^{\mathsf T}\mathbf x$.

**Teorema 10.28** (dualidad). **(a)** Si $\Phi$ es fundamental para $\mathbf x'=A\mathbf x$, $\Psi=(\Phi^{-1})^{\mathsf T}$ es fundamental para el adjunto. **(b)** Si $\mathbf x$ resuelve $\mathbf x'=A\mathbf x$ y $\mathbf y$ resuelve el adjunto, $\mathbf y(t)^{\mathsf T}\mathbf x(t)$ es constante. **(c)** Si $\mathbf x'=A\mathbf x+\mathbf g$ y $\mathbf y$ resuelve el adjunto, $\mathbf y^{\mathsf T}\mathbf x\,\Big|_{t_0}^{t}=\int_{t_0}^t\mathbf y^{\mathsf T}\mathbf g\,ds$.

**Demostración · [Teorema 10.28](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-adj-prop).** **(a)** De $\Phi\Phi^{-1}=I$, $(\Phi^{-1})'=-\Phi^{-1}\Phi'\Phi^{-1}=-\Phi^{-1}A$; trasponiendo, $\Psi'=-A^{\mathsf T}\Psi$, y $\Psi$ es invertible. **(b)** $(\mathbf y^{\mathsf T}\mathbf x)'=\mathbf y'^{\mathsf T}\mathbf x+\mathbf y^{\mathsf T}\mathbf x'=(-A^{\mathsf T}\mathbf y)^{\mathsf T}\mathbf x+\mathbf y^{\mathsf T}A\mathbf x=-\mathbf y^{\mathsf T}A\mathbf x+\mathbf y^{\mathsf T}A\mathbf x=0$. **(c)** El mismo cálculo con $\mathbf x'=A\mathbf x+\mathbf g$ deja $(\mathbf y^{\mathsf T}\mathbf x)'=\mathbf y^{\mathsf T}\mathbf g$, que se integra. $\blacksquare$

∎

Con los tanques, $-A^{\mathsf T}=\begin{pmatrix}0{,}06&-0{,}06\\-0{,}02&0{,}06\end{pmatrix}$ tiene valores propios $+0{,}025359$ y $+0{,}094641$ (los opuestos de los de $A$): el adjunto **crece** hacia adelante, igual que decae el original hacia atrás. Con $\mathbf x(0)=(50,0)$ y $\mathbf y(0)=(1,2)$, el producto vale $50$ g en $t=0$, en $t=10$ y en $t=30$ (comprobado con un integrador numérico).

*Diagrama: **Dos sistemas, un invariante.** Arriba, el sistema original $\mathbf x'=A\mathbf x$ con su matriz fundamental $\Phi$; abajo, el adjunto $\mathbf y'=-A^{\mathsf T}\mathbf y$ con $\Psi=(\Phi^{-1})^{\mathsf T}$. Entre los dos, el producto $\mathbf y^{\mathsf T}\mathbf x$ no cambia en el tiempo. A la derecha, las dos consecuencias: si $A=-A^{\mathsf T}$ el sistema es su propio adjunto y $|\mathbf x|$ es constante; y el valor de una sola componente en el instante final se lee con un solo $\mathbf y$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#10-diagrama-10))

**Observación 10.29** (para qué sirve el adjunto). Primero, **una sola pregunta, muchos datos**: si solo importa el número $x_k(T)$, se resuelve **una vez** el adjunto hacia atrás desde $\mathbf y(T)=\mathbf e_k$ y la parte (c) da $x_k(T)=\mathbf y(t_0)^{\mathsf T}\mathbf x_0+\int\mathbf y^{\mathsf T}\mathbf g\,ds$ para cualquier $\mathbf x_0$ y cualquier $\mathbf g$. Segundo, es el método con el que se calculan gradientes a través de la solución de una ecuación diferencial: la *adjoint sensitivity method* del control óptimo y de las «ecuaciones diferenciales neuronales». Tercero, si $A^{\mathsf T}=-A$ (antisimétrica), $\frac{d}{dt}|\mathbf x|^2=\mathbf x^{\mathsf T}(A+A^{\mathsf T})\mathbf x=0$: $e^{tA}$ conserva longitudes, son rotaciones (como en la matriz $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$ con $a=0$). Para una ecuación de orden $n$ hay una ecuación adjunta de Lagrange; se enuncia en el curso de [ecuaciones en derivadas parciales](https://aaramirez.github.io/mate-ecuaciones-en-derivadas-parciales/temario.html), donde las condiciones de borde la hacen indispensable.

### Práctica (en la terminal): Comparar la exponencial de una matriz 3×3 con la solución numérica y medir cuánto cuesta cada una

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `expm.py`. Son los dos tanques de la galería con un tercer tanque (también de 100 L) que recibe los 4 L/min que salen del segundo.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import time
import numpy as np
from scipy.linalg import expm
from scipy.integrate import solve_ivp

A = np.array([[-0.06, 0.02, 0.0],
              [0.06, -0.06, 0.0],
              [0.0, 0.04, -0.04]])
x0 = np.array([50.0, 0.0, 0.0])

# 1. e^(tA) x0 en tres instantes, contra el integrador
s = solve_ivp(lambda t, x: A @ x, (0, 60), x0, rtol=1e-10, atol=1e-12, dense_output=True)
for t in (10, 30, 60):
    por_expm = expm(A * t) @ x0
    por_ivp = s.sol(t)
    print(f"t = {t}: expm = {np.round(por_expm, 6)}  solve_ivp = {np.round(por_ivp, 6)}  diferencia = {np.abs(por_expm - por_ivp).max():.1e}")

# 2. Valores propios y determinante: det e^(tA) = e^(t tr A)
print("valores propios:", np.round(np.linalg.eigvals(A).real, 6))
print("det e^(10A) =", round(np.linalg.det(expm(A * 10)), 8), " e^(10 tr A) =", round(np.exp(10 * np.trace(A)), 8))

# 3. Muchos instantes: una exponencial y potencias, contra una por instante, contra el integrador
N = 3000
ts = np.linspace(0, 60, N + 1)
t0 = time.perf_counter()
E = expm(A * (ts[1] - ts[0]))
x = x0.copy(); trayectoria = [x]
for _ in range(N):
    x = E @ x; trayectoria.append(x)
t_potencias = time.perf_counter() - t0
t0 = time.perf_counter()
una_por_una = [expm(A * t) @ x0 for t in ts]
t_una = time.perf_counter() - t0
t0 = time.perf_counter()
s2 = solve_ivp(lambda t, x: A @ x, (0, 60), x0, t_eval=ts, rtol=1e-10, atol=1e-12)
t_ivp = time.perf_counter() - t0
print(f"{N + 1} instantes: una expm y potencias {t_potencias * 1000:.1f} ms; una expm por instante {t_una * 1000:.1f} ms; solve_ivp {t_ivp * 1000:.1f} ms")
print("diferencia máxima entre las tres:", max(np.abs(np.array(trayectoria) - np.array(una_por_una)).max(), np.abs(np.array(trayectoria) - s2.y.T).max()))
```

2. Ejecútalo con el entorno activado.

```
python expm.py
```

En esta máquina imprimió esto (los tiempos cambian de una máquina a otra; las cifras de los tanques no):

```
t = 10: expm = [29.103547 16.795617  3.558252]  solve_ivp = [29.103547 16.795617  3.558252]  diferencia = 1.5e-10
t = 30: expm = [13.144433 17.70312  11.957288]  solve_ivp = [13.144433 17.70312  11.957288]  diferencia = 9.3e-11
t = 60: expm = [ 5.544859  9.307899 12.334783]  solve_ivp = [ 5.544859  9.307899 12.334783]  diferencia = 2.9e-10
valores propios: [-0.04     -0.025359 -0.094641]
det e^(10A) = 0.20189652  e^(10 tr A) = 0.20189652
3001 instantes: una expm y potencias 10.3 ms; una expm por instante 363.8 ms; solve_ivp 44.7 ms
diferencia máxima entre las tres: 3.6925307256296946e-10
```

3. Cambia `A` por la matriz compañera de $y'''+6y''+11y'+6y=0$ (`[[0,1,0],[0,0,1],[-6,-11,-6]]`) y vuelve a correr; los valores propios deben salir $-1$, $-2$ y $-3$.

**Qué observar:** en los tres instantes `expm` y `solve_ivp` coinciden hasta el error del integrador (los dos primeros números son los $x_1$ y $x_2$ del laboratorio 2: $29{,}1035$ y $16{,}7956$ en $t=10$); el determinante de $e^{10A}$ es $e^{-1{,}6}=0{,}201897$ porque $\operatorname{tr}A=-0{,}16$; y para miles de instantes, calcular **una** exponencial $e^{\Delta A}$ y multiplicar de a un paso ($e^{(k+1)\Delta A}\mathbf x_0=e^{\Delta A}\,e^{k\Delta A}\mathbf x_0$, por la propiedad (a)) fue mucho más barato que una exponencial por instante (unas 35 veces menos tiempo en esa corrida). Contra `solve_ivp` la comparación depende de la máquina y de la tolerancia: puede salir en cualquier sentido, así que mídela en la tuya.

> **En la práctica.** **De la fórmula al programa.** `scipy.linalg.expm` calcula la exponencial con el método de **escalado y cuadratura con aproximantes de Padé** (*scaling and squaring*), no sumando la serie sin más; `scipy.integrate.solve_ivp` toma justo la forma $\mathbf x'=f(t,\mathbf x)$ de este capítulo, y por eso se le pasa una ecuación de orden $n$ convertida en sistema. Con SymPy, `Matrix.exp()` da la exponencial exacta y `Matrix.jordan_form()`, la forma de Jordan. En control, `python-control` representa un sistema como $(A,B,C,D)$ y calcula $H(s)=C(sI-A)^{-1}B+D$. Los métodos adjuntos están en bibliotecas de diferenciación automática de ecuaciones diferenciales.

## Ejercicios

**Ejercicio 10.1** ★☆☆. Escribe $y'''+2y''-y'-2y=0$ como un sistema $\mathbf x'=C\mathbf x$ y halla los valores propios de $C$.

**Pista.** Aquí $a_1=2$, $a_2=-1$, $a_3=-2$. La última fila de $C$ es $(-a_3,-a_2,-a_1)$. Factoriza $\lambda^3+2\lambda^2-\lambda-2$ agrupando.

**Solución.** $C=\begin{pmatrix}0&1&0\\0&0&1\\2&1&-2\end{pmatrix}$. El polinomio $\lambda^3+2\lambda^2-\lambda-2=\lambda^2(\lambda+2)-(\lambda+2)=(\lambda+2)(\lambda-1)(\lambda+1)$ tiene raíces $-2$, $1$, $-1$, que son los valores propios (y las de la ecuación, por el [Lema 10.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-poly)).

**Ejercicio 10.2** ★☆☆. Resuelve $\mathbf x'=\begin{pmatrix}1&2\\2&1\end{pmatrix}\mathbf x$, $\mathbf x(0)=(1,0)$.

**Pista.** $\operatorname{tr}=2$, $\det=-3$: los valores propios son $3$ y $-1$.

**Solución.** $\lambda=3$ con $\mathbf v=(1,1)$ y $\lambda=-1$ con $\mathbf v=(1,-1)$. De $c_1+c_2=1$, $c_1-c_2=0$, $c_1=c_2=\tfrac12$. $\mathbf x(t)=\tfrac12e^{3t}(1,1)+\tfrac12e^{-t}(1,-1)$, es decir $x_1=\tfrac12(e^{3t}+e^{-t})$ y $x_2=\tfrac12(e^{3t}-e^{-t})$.

**Ejercicio 10.3** ★★☆. Resuelve $\mathbf x'=\begin{pmatrix}1&-1\\1&1\end{pmatrix}\mathbf x$, $\mathbf x(0)=(1,0)$, y di si la solución se acerca al origen o se aleja.

**Pista.** Los valores propios son $1\pm i$. Esta matriz es de la forma $\begin{pmatrix}a&-b\\b&a\end{pmatrix}$.

**Solución.** Por la fórmula de la rotación con escala, con $a=b=1$, $e^{tA}=e^{t}\begin{pmatrix}\cos t&-\operatorname{sen}t\\\operatorname{sen}t&\cos t\end{pmatrix}$ y $\mathbf x(t)=e^{t}(\cos t,\operatorname{sen}t)$. Gira y se aleja, porque la parte real $\alpha=1>0$.

**Ejercicio 10.4** ★★☆. Calcula $e^{tA}$ para $A=\begin{pmatrix}3&1\\-1&1\end{pmatrix}$.

**Pista.** El polinomio característico es $(\lambda-2)^2$. Escribe $A=2I+N$ y calcula $N^2$.

**Solución.** $N=A-2I=\begin{pmatrix}1&1\\-1&-1\end{pmatrix}$ y $N^2=0$. Por la propiedad (d), $e^{tA}=e^{2t}(I+tN)=e^{2t}\begin{pmatrix}1+t&t\\-t&1-t\end{pmatrix}$. Su determinante es $e^{4t}$: coincide con $e^{t\operatorname{tr}A}$ porque $(1+t)(1-t)+t^2=1$.

**Ejercicio 10.5** ★★☆. En los dos tanques de la galería, demuestra que el máximo de $x_2$ ocurre cuando $x_1=x_2$ y calcula el instante.

**Pista.** $x_2'=0{,}06x_1-0{,}06x_2$. Para el instante, iguala la derivada de $25\sqrt3(e^{\lambda_1t}-e^{\lambda_2t})$ a cero.

**Solución.** $x_2'=0$ equivale a $x_1=x_2$. Con $x_2=25\sqrt3(e^{\lambda_1t}-e^{\lambda_2t})$, $x_2'=0$ da $\lambda_1e^{\lambda_1t}=\lambda_2e^{\lambda_2t}$, o sea $e^{(\lambda_1-\lambda_2)t}=\lambda_2/\lambda_1=\frac{0{,}06+s}{0{,}06-s}=2+\sqrt3$ con $s=\sqrt{0{,}0012}$ (porque $\frac{0{,}06+s}{0{,}06-s}=\frac{(0{,}06+s)^2}{0{,}0036-0{,}0012}$ y $s=0{,}06/\sqrt3$). Entonces $t=\ln(2+\sqrt3)/(\lambda_1-\lambda_2)=1{,}316958/0{,}069282=19{,}008650$ min.

**Ejercicio 10.6** ★★☆. Resuelve el sistema $\mathbf x'=\begin{pmatrix}0&1\\0&0\end{pmatrix}\mathbf x+\begin{pmatrix}0\\1\end{pmatrix}$ con $\mathbf x(0)=\mathbf 0$ por la fórmula de Cauchy, e interpreta.

**Pista.** $e^{uN}=\begin{pmatrix}1&u\\0&1\end{pmatrix}$ para $N=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ (nilpotente).

**Solución.** $\mathbf x(t)=\int_0^te^{(t-s)N}\mathbf g\,ds=\int_0^t\begin{pmatrix}t-s\\1\end{pmatrix}ds=\begin{pmatrix}t^2/2\\t\end{pmatrix}$. Es una masa con aceleración $1$ desde el reposo: $x_2$ es la velocidad, $t$, y $x_1$ la posición, $t^2/2$.

**Ejercicio 10.7** ★★★. Demuestra que $\det e^{A}=e^{\operatorname{tr}A}$ para **toda** matriz $A$ (sin suponer que se diagonaliza).

**Pista.** $\Phi(t)=e^{tA}$ resuelve $\Phi'=A\Phi$. Usa el [Teorema 10.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-liouville) y evalúa en $t=1$.

**Solución.** Por la [(10.4)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#eq:ed10-liouville) con $A$ constante, $\det\Phi(t)=\det\Phi(0)\,e^{t\operatorname{tr}A}$ y $\Phi(0)=I$. En $t=1$, $\det e^{A}=e^{\operatorname{tr}A}$. (La demostración de Liouville no usó ninguna hipótesis sobre $A$; con valores propios complejos la identidad sigue valiendo porque la traza es la suma de todos, con multiplicidad.)

**Ejercicio 10.8** ★★★. Demuestra que si $A$ es antisimétrica ($A^{\mathsf T}=-A$), toda solución de $\mathbf x'=A\mathbf x$ conserva su norma, y por tanto $e^{tA}$ es ortogonal. Da un ejemplo.

**Pista.** Calcula la derivada de $\mathbf x^{\mathsf T}\mathbf x$ o usa el [Teorema 10.28](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html#ed10-adj-prop) con $\mathbf y=\mathbf x$.

**Solución.** $\frac{d}{dt}(\mathbf x^{\mathsf T}\mathbf x)=\mathbf x^{\mathsf T}(A^{\mathsf T}+A)\mathbf x=0$: $|\mathbf x(t)|=|\mathbf x(0)|$. Para $\mathbf x(0)=\mathbf e_j$ resulta $|e^{tA}\mathbf e_j|=1$, y para $\mathbf e_j+\mathbf e_k$ se obtiene que las columnas son ortogonales: $e^{tA}$ es ortogonal. Ejemplo: $A=\begin{pmatrix}0&-b\\b&0\end{pmatrix}$ da la rotación de ángulo $bt$.

**Ejercicio 10.9** ★★★. Con $y''+y=g(t)$, $y(0)=y'(0)=0$ como sistema $\mathbf x=(y,y')$, usa la fórmula de Cauchy para obtener $y(t)=\int_0^t\operatorname{sen}(t-s)\,g(s)\,ds$, y evalúala para $g=1$.

**Pista.** $A=\begin{pmatrix}0&1\\-1&0\end{pmatrix}$ es una rotación (con $a=0$ y $b=-1$): $e^{tA}=\begin{pmatrix}\cos t&\operatorname{sen}t\\-\operatorname{sen}t&\cos t\end{pmatrix}$.

**Solución.** $\mathbf g=(0,g)$, y la primera componente de $e^{(t-s)A}\mathbf g(s)$ es $\operatorname{sen}(t-s)\,g(s)$: $y(t)=\int_0^t\operatorname{sen}(t-s)g(s)\,ds$ (la convolución $\operatorname{sen}*g$). Con $g=1$, $\int_0^t\operatorname{sen}u\,du=1-\cos t$.

## Con la IA

### Prompt para la IA: Ponme a prueba: de una ecuación a un sistema

```
Dame una ecuación lineal de orden 3 con coeficientes constantes. Yo escribiré la matriz compañera, sus valores propios y la solución general. Corrige cada paso y dime el primero que falló, sin darme el resultado completo.
```

### Prompt para la IA: Revisa mi solución de un sistema 2×2

```
Voy a escribir los valores y vectores propios de una matriz 2×2 que tú me des, la matriz fundamental y la solución con un dato inicial. Señala el primer error (por ejemplo, un vector propio mal calculado o tomar la parte real equivocada en un par complejo) sin darme la respuesta.
```

## La idea clave

Toda ecuación lineal de orden $n$ es un sistema de primer orden, y los sistemas con coeficientes constantes tienen una solución completa: la exponencial de la matriz lleva el estado inicial al estado en cada instante, y sus ingredientes son los valores y los vectores propios (o, de otro modo, la inversa de $sI-A$). Con una fuerza, la fórmula de Cauchy suma la respuesta a cada impulso. **Un sistema lineal $\mathbf x'=A\mathbf x$ se resuelve con $\mathbf x(t)=e^{tA}\mathbf x(0)$, y los valores propios de $A$ dicen cómo se mueve.**

## Pruébate

### Pruébate

- **¿Cómo se escribe $y''+cy'+4y=0$ como sistema?**
  Respuesta: Con $\mathbf x=(y,y')$: $\mathbf x'=\begin{pmatrix}0&1\\-4&-c\end{pmatrix}\mathbf x$.
- **¿Qué solución da un valor propio $\lambda$ con vector propio $\mathbf v$?**
  Respuesta: $e^{\lambda t}\mathbf v$.
- **¿Qué cumple una matriz fundamental y cómo se reconoce?**
  Respuesta: $\Phi'=A\Phi$ y $\det\Phi\ne0$ en un instante (entonces en todos).
- **¿Cuánto vale $e^{tA}$ si $A=\begin{pmatrix}\lambda&1\\0&\lambda\end{pmatrix}$?**
  Respuesta: $e^{\lambda t}\begin{pmatrix}1&t\\0&1\end{pmatrix}$.
- **¿Cuándo es cierto que $e^{A+B}=e^{A}e^{B}$?**
  Respuesta: Cuando $AB=BA$; en general no.
- **¿Qué es $\mathcal L\{e^{tA}\}$?**
  Respuesta: $(sI-A)^{-1}$.
- **¿Qué dice la fórmula de Cauchy con $A$ constante?**
  Respuesta: $\mathbf x(t)=e^{(t-t_0)A}\mathbf x_0+\int_{t_0}^te^{(t-s)A}\mathbf g(s)\,ds$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el logaritmo de una matriz y cuándo existe una matriz $B$ con $e^{B}=A$?
   Pista: busca «matrix logarithm».
2. ¿Qué es el crecimiento transitorio de una matriz no normal, y por qué $e^{tA}$ puede crecer antes de decaer aunque todos los valores propios sean negativos?
   Pista: busca «transient growth non-normal matrix».
3. ¿Qué es un sistema rígido y por qué un método explícito lo integra con pasos diminutos?
   Pista: busca «stiff system eigenvalues».
4. ¿Qué es el álgebra de Lie de las rotaciones y qué relación tiene con $e^{tA}$ cuando $A$ es antisimétrica?
   Pista: busca «Lie algebra so(3) exponential map».
5. ¿Qué es el polinomio mínimo de una matriz y en qué se distingue del característico?
   Pista: busca «minimal polynomial matrix».

## Para saber más

### Para saber más

- [Matrix exponential](https://en.wikipedia.org/wiki/Matrix_exponential) · definición, propiedades y formas de calcularla, en inglés
- [Companion matrix](https://en.wikipedia.org/wiki/Companion_matrix) · la matriz compañera y su polinomio característico, en inglés
- [Liouville's formula](https://en.wikipedia.org/wiki/Liouville%27s_formula) · el determinante de la matriz fundamental, en inglés
- [Jordan normal form](https://en.wikipedia.org/wiki/Jordan_normal_form) · la forma de Jordan, para valores propios repetidos, en inglés
- [Adjoint state method](https://en.wikipedia.org/wiki/Adjoint_state_method) · el método adjunto y sus aplicaciones, en inglés
- [scipy.linalg.expm](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.expm.html) · la exponencial de una matriz en SciPy y el algoritmo que usa, en inglés
- [Neural Ordinary Differential Equations](https://arxiv.org/abs/1806.07366) · el artículo de Chen y colegas (2018) que usa el método adjunto, en inglés

---

# El plano de fase

*Un péndulo soltado con poca energía oscila, con más energía da vueltas y con una energía justa se queda para siempre en la cima, y casi nadie sabe escribir su solución con funciones elementales. Pero se puede dibujar. Este capítulo pone cada solución de un sistema de dos ecuaciones como una curva en un plano, clasifica los equilibrios de los sistemas lineales con la traza y el determinante, usa la linealización para entender los no lineales y los recorre con tres modelos: depredadores y presas, el péndulo y el oscilador de van der Pol.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html.

El material de Matemática está en proceso de curado: puede tener errores.

Suelta un péndulo desde un lado y oscila de ida y vuelta. Dale desde abajo un empujón fuerte y, en vez de oscilar, da vueltas completas. Entre los dos casos hay un empujón justo con el que el péndulo sube despacio, cada vez más despacio, y llega a la cima sin llegar nunca. Tres comportamientos con una sola ecuación, $\theta''=-\operatorname{sen}\theta$, cuya solución exige funciones elípticas. Sin embargo, **se puede dibujar**: un plano donde cada punto es un estado del péndulo y cada curva, una historia posible, muestra de una vez los tres comportamientos.

Este capítulo hace ese dibujo para cualquier sistema de dos ecuaciones. Se supone el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html) (el sistema $\mathbf x'=A\mathbf x$ y $e^{tA}$) y la línea de fase del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html), que aquí pasa de una recta a un plano. El desarrollo completo de lo no lineal está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html); aquí es la primera mirada, con los mismos valores. La leyenda es la del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): estable, lleno en verde; inestable, hueco en naranja; silla, con cruz; centro, con un punto azul.

## Sistemas autónomos y órbitas

> **Imagínalo así.** Un mapa de la ciudad con una flecha de tráfico en cada esquina: dice hacia dónde sigue un coche que pase por ahí y con qué rapidez. Un viaje es seguir las flechas; el mapa con todos los viajes dibujados es el **plano de fase** (*phase plane*). Dos viajes no pueden cruzarse y seguir caminos distintos: cada esquina tiene una sola flecha, y no cambia con la hora del día (eso es «autónomo»).

**Definición 11.1** (sistema autónomo en el plano). Un **sistema autónomo** (*autonomous system*) en el plano es $\mathbf x'=F(\mathbf x)$, es decir, $x'=f(x,y)$ y $y'=g(x,y)$, con $F=(f,g)$ de clase $C^1$: el miembro derecho no depende de $t$. Una **solución** es una curva $t\mapsto\mathbf x(t)$ y su **órbita** (*orbit*) es el conjunto de puntos que recorre, con una flecha que indica el sentido del tiempo. Un **equilibrio** es un punto con $F(\mathbf x^*)=0$ (una órbita de un solo punto). El **retrato de fase** (*phase portrait*) es el plano con todas sus órbitas.

Una ecuación de segundo orden $y''=h(y,y')$ se vuelve un sistema con $v=y'$: $y'=v$ y $v'=h(y,v)$. El estado es el par (posición, velocidad), y es lo que el plano de fase dibuja. El primer ejemplo es el resorte con amortiguador.

**Observación 11.2** (La galería). **El resorte** ($y''+cy'+4y=0$, con $m=1$ kg y $k=4$ N/m; entró en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)) vuelve aquí como el sistema $y'=v$, $v'=-4y-cv$. Con $c=1$ es el ejemplo de foco; al variar $c$ recorre el diagrama de traza y determinante.

*Diagrama: **Del tiempo al plano.** El resorte con $c=1$, soltado en reposo con $y(0)=1$. Arriba, $y(t)$ y $v(t)=y'(t)$ contra el tiempo, dos oscilaciones que se apagan. Abajo, la misma información como una sola curva: el estado $(y,v)$ parte de $(1,0)$, gira en el sentido de las agujas del reloj y se enrolla hacia el equilibrio $(0,0)$, que es estable (punto verde lleno). El tiempo desapareció del dibujo; queda como el sentido de las flechas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-1))

La rapidez es el largo de $F(\mathbf x)$, y se gana ver todas las soluciones a la vez.

*Diagrama: **El campo de velocidades.** En cada punto del plano $(y,v)$ la flecha gris es $F(y,v)=(v,-4y-v)$, con el mismo largo en todos los puntos para que se vea la dirección. Las cuatro órbitas azules la siguen y se enrollan hacia el equilibrio sin cruzarse. En $(1,0)$ la flecha negra es el vector real $(0,-4)$: ahí el estado solo se mueve hacia abajo.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-2))

Que las órbitas no se crucen no es una casualidad del dibujo. Sale de la unicidad y de que el sistema sea autónomo.

**Proposición 11.3** (las órbitas no se cruzan). Sea $\mathbf x'=F(\mathbf x)$ con $F\in C^1$. (a) Si $\mathbf x(t)$ es solución, también lo es $\mathbf x(t+c)$ para todo $c$. (b) Dos órbitas son iguales o no tienen ningún punto en común. (c) Una órbita es un punto (equilibrio), una curva cerrada (solución periódica) o una curva que no se corta a sí misma.

**Demostración · [Proposición 11.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-orbitas).** (a) La derivada de $\mathbf x(t+c)$ es $\mathbf x'(t+c)=F(\mathbf x(t+c))$: aquí se usa que $F$ no depende de $t$. (b) Si las órbitas de $\mathbf x$ y de $\mathbf y$ comparten un punto, hay $t_1,t_2$ con $\mathbf x(t_1)=\mathbf y(t_2)$. Por (a), $\mathbf z(t)=\mathbf y(t+t_2-t_1)$ es solución y $\mathbf z(t_1)=\mathbf x(t_1)$; por la unicidad del [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html), $\mathbf z=\mathbf x$, y las dos órbitas son la misma. (c) Si $\mathbf x(t_1)=\mathbf x(t_2)$ con $t_1<t_2$, sea $T=t_2-t_1$: $\mathbf z(t)=\mathbf x(t+T)$ es solución con $\mathbf z(t_1)=\mathbf x(t_1)$, luego $\mathbf z=\mathbf x$: $\mathbf x$ es $T$-periódica, y su órbita es un punto o una curva cerrada. Si nunca se repite un valor, la curva no se corta. $\blacksquare$

∎

Una consecuencia práctica: donde $f\ne0$ las órbitas son las soluciones de una sola ecuación de primer orden, $\dfrac{dy}{dx}=\dfrac{g(x,y)}{f(x,y)}$, que es de las del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html) y ya no tiene tiempo.

**Ejemplo 11.4** (las órbitas del resorte sin roce). Con $c=0$, $\dfrac{dv}{dy}=\dfrac{-4y}{v}$, es decir $v\,dv=-4y\,dy$, y $\tfrac12v^2+2y^2=C$: elipses, y esa suma es la energía por kilogramo (en J/kg) que el resorte sin roce conserva. Con $c>0$ la ecuación es homogénea, pero el dibujo de la [Teorema 11.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-clasificacion) lo da sin integrar.

## Los equilibrios de los sistemas lineales 2×2: nodo, silla, foco, centro

> **Imagínalo así.** Una bolita sobre una superficie. En el fondo de un valle, si se la suelta cerca, baja y se queda: un **nodo** o un **foco** estable (según gire o no). En un puerto de montaña, una **silla**, hay una dirección por la que baja al puerto y otra por la que cae a los lados: casi toda bolita escapa. En un tazón liso, sin roce, da vueltas para siempre: un **centro**.

Para $\mathbf x'=A\mathbf x$ con $\det A\ne0$ el único equilibrio es el origen, y los valores propios $\lambda_1,\lambda_2$ de $A$ deciden cómo se ve el plano alrededor. Se usa la solución del [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html), $\mathbf x(t)=e^{tA}\mathbf x_0$.

**Teorema 11.5** (clasificación de los equilibrios lineales). Sea $A$ real de $2\times2$ con $\det A\ne0$. Según sus valores propios, el origen es: - un **nodo** (*node*) si son reales, distintos y del mismo signo: las órbitas entran al origen (si ambos son negativos; salen si son positivos) tangentes a la dirección del valor propio de menor valor absoluto; - una **silla** (*saddle*) si son reales y de signos opuestos: solo dos órbitas, sobre la recta del valor propio negativo, llegan al origen; solo dos, sobre la del positivo, salen de él; las demás se acercan y se alejan; - un **foco** (*focus*, o espiral) si son complejos $\alpha\pm i\beta$ con $\alpha\ne0$: espirales que entran ($\alpha<0$) o salen ($\alpha>0$); - un **centro** (*center*) si son imaginarios puros $\pm i\beta$: órbitas cerradas, elipses; - si son iguales ($\lambda_1=\lambda_2=\lambda\ne0$): un **nodo propio** (*proper node*, si $A=\lambda I$: órbitas rectas) o un **nodo degenerado** (*degenerate node*, si hay una sola dirección propia: las órbitas son tangentes a ella).

**Demostración · [Teorema 11.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-clasificacion).** *Reales distintos.* En la base de vectores propios $\mathbf v_1,\mathbf v_2$ la solución es $\mathbf x=u_1\mathbf v_1+u_2\mathbf v_2$ con $u_i=c_ie^{\lambda_it}$. Si $c_1c_2\ne0$, de $|u_1|=|c_1|e^{\lambda_1t}$ se despeja $e^{t}$ y queda $|u_2|=K\,|u_1|^{p}$, con $p=\lambda_2/\lambda_1$ y $K=|c_2|/|c_1|^{p}$. Con signos iguales, $p>0$: si $|\lambda_1|<|\lambda_2|$ es $p>1$ y la curva $|u_2|=K|u_1|^{p}$ es tangente al eje $u_1$ en el origen, la dirección lenta; las órbitas de los ejes ($c_1=0$ o $c_2=0$) son las semirrectas. Con signos opuestos, $p<0$ y $|u_2|\,|u_1|^{|p|}=K$: curvas tipo hipérbola que no llegan nunca al origen; solo los ejes ($c_2=0$ si $\lambda_1<0<\lambda_2$ entra por $\mathbf v_1$) llegan o salen de él.

*Complejos.* Existe una base real en la que $A=\begin{pmatrix}\alpha&-\beta\\\beta&\alpha\end{pmatrix}$ (la forma de Jordan real, [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html)). Con $\rho^2=x^2+y^2$ y $\varphi$ el ángulo, $\rho\rho'=xx'+yy'=\alpha\rho^2$ y $\rho^2\varphi'=xy'-yx'=\beta\rho^2$: $\rho=\rho_0e^{\alpha t}$ y $\varphi=\varphi_0+\beta t$. Son espirales logarítmicas que se cierran si $\alpha<0$ y se abren si $\alpha>0$, y circunferencias (elipses en la base original) si $\alpha=0$.

*Repetidos.* Si $A=\lambda I$, $\mathbf x(t)=e^{\lambda t}\mathbf x_0$: semirrectas. Si no, hay $\mathbf v$ propio y $\mathbf w$ con $(A-\lambda I)\mathbf w=\mathbf v$, y $\mathbf x=e^{\lambda t}\big(c_1\mathbf v+c_2(\mathbf w+t\mathbf v)\big)$; cuando $|t|\to\infty$ domina $t\mathbf v$ y la dirección tiende a la de $\mathbf v$. $\blacksquare$

∎

*Diagrama: **Los cuatro retratos.** Con las matrices $\begin{pmatrix}-2&1\\1&-2\end{pmatrix}$ (nodo estable, $\lambda=-1,-3$), $\begin{pmatrix}1&2\\3&0\end{pmatrix}$ (silla, $\lambda=3,-2$), $\begin{pmatrix}-1&2\\-2&-1\end{pmatrix}$ (foco estable, $\lambda=-1\pm2i$) y $\begin{pmatrix}1&2\\-3&-1\end{pmatrix}$ (centro, $\lambda=\pm i\sqrt5$). Las rectas naranja a guiones son las de los vectores propios reales. El nodo entra tangente a la recta lenta ($\lambda=-1$); en la silla, las órbitas que llegan al origen son solo las de la recta de $\lambda=-2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-3))

El nodo se pega a la recta de $|\lambda|$ menor y las elipses del centro están inclinadas. ¿Hacia dónde giran los focos y los centros? Para $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$, la rapidez angular del estado es $\varphi'=(xy'-yx')/\rho^2=\big(cx^2+(d-a)xy-by^2\big)/\rho^2$. Con valores propios complejos, $(d-a)^2+4bc<0$: el numerador es una forma cuadrática definida y su signo es el de $c$. Así el giro es contrario a las agujas del reloj si $c>0$ y a favor si $c<0$ (en la figura, $c=-2$ y $c=-3$).

Y para el centro hay una prueba directa en las coordenadas originales, sin cambiar de base.

**Proposición 11.6** (las órbitas del centro son elipses). Sea $A=\begin{pmatrix}a&b\\c&-a\end{pmatrix}$ (traza cero) con $\Delta=\det A=-a^2-bc>0$. La función $V(x,y)=cx^2-2axy-by^2$ es constante a lo largo de cada solución de $\mathbf x'=A\mathbf x$ y es una forma cuadrática definida: las órbitas son las elipses $V=\text{constante}$.

**Demostración · [Proposición 11.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-centro).** Con $x'=ax+by$ y $y'=cx-ay$, $V'=2cxx'-2a(x'y+xy')-2byy'$ es $2cx(ax+by)-2a\big[(ax+by)y+x(cx-ay)\big]-2by(cx-ay)=2acx^2+2bcxy-2a(by^2+cx^2)-2bcxy+2aby^2=0.$ La matriz de $V$ es $\begin{pmatrix}c&-a\\-a&-b\end{pmatrix}$, de determinante $-bc-a^2=\Delta>0$, así que $V$ es definida (positiva si $c>0$, negativa si $c<0$) y sus curvas de nivel son elipses. Cada órbita está en una elipse y, como no hay equilibrios sobre ella, la recorre entera. $\blacksquare$

∎

## El diagrama de traza y determinante

> **Imagínalo así.** Cada sistema $2\times2$ tiene un domicilio en un mapa de dos coordenadas, su traza y su determinante, dividido en barrios por fronteras claras, entre ellas la parábola $\tau^2=4\Delta$. Basta saber en qué barrio vive la matriz para saber cómo se mueve todo en su casa, sin calcular valores propios.

La **traza** (*trace*) $\tau$ de $A$ es la suma de la diagonal y el **determinante** $\Delta$ el de siempre. Los valores propios son las raíces de $\lambda^2-\tau\lambda+\Delta=0$, así que $\lambda_1+\lambda_2=\tau$ y $\lambda_1\lambda_2=\Delta$.

**Teorema 11.7** (clasificación por traza y determinante). Sea $A$ real de $2\times2$ con traza $\tau$ y determinante $\Delta$. El origen de $\mathbf x'=A\mathbf x$ es: 1. una **silla** si $\Delta<0$; 2. un **nodo** si $\Delta>0$ y $\tau^2>4\Delta$, **estable** si $\tau<0$ e inestable si $\tau>0$; 3. un **foco** si $\Delta>0$, $\tau^2<4\Delta$ y $\tau\ne0$, estable si $\tau<0$; un **centro** si $\tau=0$ y $\Delta>0$; 4. un nodo degenerado (o propio) si $\tau^2=4\Delta>0$; 5. no es un equilibrio aislado si $\Delta=0$: hay una recta de equilibrios o un valor propio cero.

En particular, el origen atrae todas las órbitas si y solo si $\tau<0$ y $\Delta>0$.

**Demostración · [Teorema 11.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-traza-det).** Los valores propios son $\lambda=\tfrac12\big(\tau\pm\sqrt{\tau^2-4\Delta}\big)$. (1) Si $\Delta<0$, $\tau^2-4\Delta>\tau^2\ge0$: las raíces son reales y su producto $\Delta$ es negativo, así que tienen signos opuestos: silla. (2) Con $\Delta>0$ y $\tau^2>4\Delta$ son reales, distintas y del mismo signo (producto positivo); el signo lo da la suma $\tau$. (3) Con $\tau^2<4\Delta$ son complejas conjugadas $\tfrac\tau2\pm i\tfrac{\sqrt{4\Delta-\tau^2}}2$, de parte real $\tau/2$: foco si $\tau\ne0$, centro si $\tau=0$. (4) Si $\tau^2=4\Delta$ la raíz es doble, $\tau/2\ne0$ (porque $\Delta>0$). (5) Si $\Delta=0$, $0$ es valor propio: $A\mathbf x=0$ tiene soluciones no nulas, que son equilibrios. Para el último enunciado, las dos partes reales son negativas si y solo si $\tau<0$ y $\Delta>0$ (con raíces reales, mismo signo y suma negativa; con complejas, $\tau/2<0$); los demás casos dejan algún valor propio con parte real $\ge0$. $\blacksquare$

∎

*Diagrama: **El diagrama de traza y determinante.** El eje horizontal es $\tau$ y el vertical $\Delta$. Debajo del eje $\tau$ (con $\Delta<0$) están todas las sillas. Encima de él, la parábola $\Delta=\tau^2/4$ (naranja, a guiones) deja abajo los nodos y arriba los focos. Sobre el eje vertical, los centros. La región sombreada de verde ($\tau<0$, $\Delta>0$) es la de los equilibrios que atraen. La recta azul $\Delta=4$ es el resorte de la galería: sus puntos son $\tau=-c$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-4))

Y ahora el laboratorio. El punto que arrastras es un sistema entero.

> **Laboratorio interactivo: Traza y determinante: arrastra un punto por el diagrama y mira cambiar el retrato de fase del sistema lineal**
>
> Arranca en el resorte de la galería con $c=1$ ($\tau=-1$, $\Delta=4$): la lectura da $-0{,}5\pm1{,}936492\,i$. Arrastra el punto a la izquierda por la recta $\Delta=4$ y cruza la parábola en $c=4$: el foco se vuelve nodo. Súbelo hasta $\tau=0$ y cruza el eje: el foco estable pasa por un centro y se vuelve foco inestable. Baja por debajo del eje horizontal y aparece una silla. Los siete puntos de partida del menú cubren los barrios principales.
>
> Arrastra el punto azul por el diagrama (o usa los deslizadores): el retrato de la derecha es el del sistema con esa traza y ese determinante. El resorte y″ + c y′ + k y = 0 recorre la recta Δ = k con τ = −c.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-lab-1

El resorte sale de este diagrama sin una línea nueva. Su matriz en las variables $(y,v)$ es $\begin{pmatrix}0&1\\-4&-c\end{pmatrix}$, de traza $\tau=-c$ y determinante $\Delta=4$. Al subir $c$ desde $0$ el punto recorre la recta $\Delta=4$ hacia la izquierda: **centro** con $c=0$ (sin roce, oscila para siempre), **foco** estable con $0<c<4$ (subamortiguado), **frontera** de la parábola con $c=4$ (críticamente amortiguado, $\tau^2=16=4\Delta$) y **nodo** estable con $c>4$ (sobreamortiguado). Son los tres regímenes del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), ahora vistos como barrios.

*Diagrama: **Cómo clasificar el equilibrio de un sistema lineal plano.** Se calculan $\tau$ y $\Delta$ y se hacen cuatro preguntas en orden: $\Delta<0$ (silla), $\Delta=0$ (no aislado), $\tau=0$ (centro) y $\tau^2\ge4\Delta$ (nodo si sí, foco si no). Para nodo y foco, el signo de $\tau$ dice si es estable (lleno) o inestable (hueco).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-5))

La silla, el nodo y el foco ocupan regiones abiertas: un cambio pequeño en $A$ no los saca de ahí. El centro, el nodo degenerado y los casos con $\Delta=0$ viven sobre curvas: son **frágiles**, un cambio pequeño cambia su tipo. Esa fragilidad importa en la siguiente sección.

## Linealización de un sistema no lineal cerca de un equilibrio

> **Imagínalo así.** Acercar un mapa. Una curva suave, vista con una lupa potente, parece una recta: la tangente. Un campo de flechas suave, visto muy cerca de un punto donde se anula, parece un campo lineal: el de la matriz de sus derivadas.

Sea $\mathbf x'=F(\mathbf x)$ con $F\in C^1$ y $F(\mathbf x^*)=0$. Se escribe $\mathbf u=\mathbf x-\mathbf x^*$. El **jacobiano** (*Jacobian*) de $F$ en $\mathbf x^*$ es la matriz de derivadas parciales

$$
J=\begin{pmatrix}f_x&f_y\\g_x&g_y\end{pmatrix}\Big|_{\mathbf x^*}.\tag{11.1}
$$

Como $F$ es diferenciable en $\mathbf x^*$, $F(\mathbf x^*+\mathbf u)=J\mathbf u+o(|\mathbf u|)$ (la definición de derivada, con $F(\mathbf x^*)=0$): el sistema se escribe $\mathbf u'=J\mathbf u+o(|\mathbf u|)$, y su **linealización** (*linearization*) es $\mathbf u'=J\mathbf u$. Se la clasifica con la sección anterior, con $\tau=\operatorname{tr}J$ y $\Delta=\det J$.

**Definición 11.8** (equilibrio hiperbólico). El equilibrio $\mathbf x^*$ es **hiperbólico** (*hyperbolic*) si ningún valor propio de $J$ tiene parte real cero. Equivale a $\Delta\ne0$ y a que no sea $\tau=0$ con $\Delta>0$: ni $\Delta=0$, ni la semirrecta de los centros.

**Teorema 11.9** (la linealización decide lo que decide). Si $\mathbf x^*$ es hiperbólico, el retrato de fase del sistema no lineal cerca de $\mathbf x^*$ es topológicamente el de su linealización (teorema de Hartman-Grobman, *Hartman-Grobman theorem*, 1959-1960): una silla es una silla, un equilibrio que atrae (todos los valores propios con parte real negativa) atrae y uno que repele repele. Esa equivalencia es solo topológica y no distingue un nodo de un foco; el giro en espiral con valores propios complejos sale aparte, de que $F$ sea de clase $C^1$: en la base donde $J=\begin{pmatrix}\alpha&-\beta\\\beta&\alpha\end{pmatrix}$, de $\mathbf u'=J\mathbf u+o(|\mathbf u|)$ resulta $\varphi'=\beta+o(1)$, y el ángulo no deja de girar. Las órbitas de la silla tienen, además, dos curvas tangentes a los vectores propios (las variedades estable e inestable, *stable and unstable manifolds*). Si $\mathbf x^*$ no es hiperbólico, la linealización **no decide**: un centro lineal puede ser un centro, un foco estable o un foco inestable del sistema no lineal.

Se enuncia sin demostración: la estabilidad por la primera aproximación y Hartman-Grobman son del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html), y las variedades, de [Sistemas dinámicos, cap. 4](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html).

**Ejemplo 11.10** (un oscilador de doble pozo). El sistema $x'=y$, $y'=x-x^3-0{,}5y$ es un resorte que cerca de 0 empuja hacia los lados (dos pozos), con roce $0{,}5$. Los equilibrios salen de $y=0$ y $x-x^3=0$: $(0,0)$ y $(\pm1,0)$. El jacobiano es $J=\begin{pmatrix}0&1\\1-3x^2&-0{,}5\end{pmatrix}$. - En $(0,0)$: $\tau=-0{,}5$, $\Delta=-1<0$: **silla**, con valores propios $0{,}780776$ y $-1{,}280776$. La dirección inestable es $(1;0{,}780776)$ y la estable, $(1;-1{,}280776)$. - En $(\pm1,0)$: $J=\begin{pmatrix}0&1\\-2&-0{,}5\end{pmatrix}$, $\tau=-0{,}5$, $\Delta=2$, $\tau^2-4\Delta=-7{,}75<0$: **foco estable**, con $\lambda=-0{,}25\pm1{,}391941\,i$.

Todos son hiperbólicos: el sistema real tiene una silla en el origen y dos pozos en espiral.

*Diagrama: **Linealizar el doble pozo.** Arriba, el retrato completo: la silla del origen (cruz hueca) y los dos focos estables (puntos llenos), con órbitas azules que se enrollan hacia un pozo u otro según el lado por el que se empieza. Abajo, un zoom sobre el foco $(1,0)$, con $u=x-1$: dos órbitas que parten a distancia $0{,}15$ y $0{,}4$ del equilibrio. La solución no lineal es la verde continua y la de la linealización, la naranja a guiones. A $0{,}15$ casi coinciden; a $0{,}4$ ya se separan.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-6))

Cuatro pasos bastan: (1) resolver $F=0$ (las **nulclinas** (*nullclines*) ayudan: son las curvas $f=0$, donde el campo es vertical, y $g=0$, donde es horizontal; son las isoclinas del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) de pendiente $\infty$ y $0$); (2) escribir el jacobiano; (3) evaluarlo en cada equilibrio; (4) clasificar con $\tau$ y $\Delta$. Lejos de los equilibrios hay sorpresas (un ciclo límite, una órbita que une dos sillas) que la linealización no ve.

> **Laboratorio interactivo: Linealización: haz zoom sobre un equilibrio de un sistema no lineal y compara lado a lado su retrato de fase con el del sistema lineal de su jacobiano**
>
> Elige un sistema del menú y uno de sus equilibrios. Arranca en el péndulo con rozamiento $b=0{,}2$ sobre la silla de arriba, $(\pi,0)$: la lectura da $0{,}904988$ y $-1{,}104988$. Baja el zoom hasta una ventana muy chica: la diferencia media entre el campo y su linealización se va a cero y los dos retratos se vuelven el mismo. Prueba el doble pozo, los conejos contra ovejas, y el «centro dudoso»: ahí la linealización dice centro y el sistema real es una espiral aunque el zoom sea enorme.
>
> Baja el zoom hasta que la ventana sea muy chica: los dos retratos se vuelven el mismo, salvo en el centro dudoso, donde la linealización dice «centro» y el sistema real gira en espiral.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-lab-2

El centro dudoso, $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, tiene en el origen un centro lineal y en polares $\rho'=a\rho^3$: una espiral hacia dentro si $a<0$ y hacia fuera si $a>0$ (se estudia en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html)).

## Depredadores y presas: el modelo de Lotka-Volterra

Un bosque con conejos (**presas**, *prey*) y zorros (**depredadores**, *predators*): $x(t)$ conejos, $y(t)$ zorros, el tiempo en años. Los supuestos son simples:

- sin zorros, los conejos crecen a una tasa $a$ por individuo (en 1/año): $x'=ax$;
- sin conejos, los zorros mueren a una tasa $c$ por individuo (en 1/año): $y'=-cy$;
- los encuentros por año son proporcionales a $xy$ (cada zorro encuentra a cada conejo a un ritmo fijo): los conejos pierden $bxy$ y los zorros ganan $dxy$.

$$
x'=ax-bxy,\qquad y'=-cy+dxy,\qquad a,b,c,d>0.\tag{11.2}
$$

Es el modelo de Lotka (1925) y de Volterra (1926), planteado de manera independiente; Volterra lo propuso para explicar unos datos de pesca del mar Adriático.

**Observación 11.11** (La galería). **Lotka-Volterra** entra aquí con $a=b=c=d=1$: $x'=x(1-y)$, $y'=y(x-1)$, el de Sistemas dinámicos. Desde $(2,1)$ el período es $6{,}608483$. Vuelve en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html).

Los equilibrios son $(0,0)$ y el de coexistencia, $\left(\dfrac cd,\dfrac ab\right)$, donde se cruzan las nulclinas $x=c/d$ ($y'=0$) y $y=a/b$ ($x'=0$). En $(0,0)$ el jacobiano es $\begin{pmatrix}a&0\\0&-c\end{pmatrix}$: una silla. En el de coexistencia es

$$
J=\begin{pmatrix}0&-bc/d\\da/b&0\end{pmatrix},\qquad \tau=0,\ \Delta=ac,\ \lambda=\pm i\sqrt{ac}.
$$

Un centro lineal: **la linealización no decide**. Lo decide una cantidad que no cambia.

**Teorema 11.12** (la cantidad conservada de Lotka-Volterra). Sea $V(x,y)=dx-c\ln x+by-a\ln y$ en el primer cuadrante $x,y>0$. $V$ es constante a lo largo de cada solución. Cada curva de nivel $V=v$ con $v$ mayor que el mínimo $V_{\min}=V(c/d,a/b)$ es una curva cerrada alrededor del equilibrio de coexistencia, y toda solución que arranca en ella es periódica.

**Demostración · [Teorema 11.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-lv-cons).** *Constante.* $V'=\left(d-\dfrac cx\right)x'+\left(b-\dfrac ay\right)y'=\left(d-\dfrac cx\right)x(a-by)+\left(b-\dfrac ay\right)y(dx-c)=(dx-c)(a-by)+(by-a)(dx-c)=0.$

*Cerradas.* $V=\varphi(x)+\psi(y)$ con $\varphi(x)=dx-c\ln x$ y $\psi(y)=by-a\ln y$, estrictamente convexas, con mínimo en $c/d$ y en $a/b$ y que tienden a $\infty$ cuando $x\to0^+$ o $x\to\infty$ (y análogamente $\psi$). Entonces $V$ es estrictamente convexa, con un único mínimo en el equilibrio, y tiende a $\infty$ en el borde del cuadrante y en el infinito. Por eso cada $\{V\le v\}$ con $v>V_{\min}$ es compacto y convexo, con interior, y su borde $\{V=v\}$ es una curva cerrada. Una solución que arranca en ella se queda en ella; como el único equilibrio es el mínimo, que no está en la curva, su rapidez tiene un mínimo positivo $m$ sobre ella. Recorre la curva siempre en el mismo sentido y da la vuelta completa en a lo más (longitud)$/m$: es periódica. $\blacksquare$

∎

*Diagrama: **Depredadores y presas con $a=b=c=d=1$.** Arriba, el plano de fase: centro en $(1,1)$, silla en el origen, las nulclinas $x=1$ y $y=1$ (naranja, a guiones) y cuatro órbitas cerradas que son curvas de nivel de $V$, recorridas en sentido contrario a las agujas del reloj; la más gruesa parte de $(2,1)$. Abajo, las poblaciones de esa órbita: las presas llegan al máximo antes que los depredadores, y los depredadores al máximo cuando las presas ya bajan. El período es $T=6{,}608483$ y el número de presas va de $0{,}406376$ a $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-7))

Otra consecuencia sale de integrar: lo que cada especie hace en promedio.

**Proposición 11.13** (los promedios sobre un período). En una solución periódica de [(11.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#eq:ed11-lv) de período $T$, los promedios son $\bar x=\dfrac1T\displaystyle\int_0^Tx\,dt=\dfrac cd$ y $\bar y=\dfrac1T\displaystyle\int_0^Ty\,dt=\dfrac ab$: son las coordenadas del equilibrio, sea cual sea la órbita.

**Demostración · [Proposición 11.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-lv-promedio).** Como $x>0$, $\dfrac{x'}x=a-by$. Se integra de $0$ a $T$: $\ln x(T)-\ln x(0)=aT-b\displaystyle\int_0^Ty\,dt$. El lado izquierdo es $0$ por la periodicidad, así que $\displaystyle\int_0^Ty\,dt=\dfrac{aT}b$, es decir, $\bar y=a/b$. De $\dfrac{y'}y=-c+dx$ sale $\bar x=c/d$ igual. $\blacksquare$

∎

Esto da el **principio de Volterra**. Si se pesca a las dos especies con la misma intensidad $\varepsilon<a$, los individuos de ambas mueren además a tasa $\varepsilon$: $a$ pasa a $a-\varepsilon$ y $c$ a $c+\varepsilon$. Los promedios pasan a $\bar x=(c+\varepsilon)/d$ y $\bar y=(a-\varepsilon)/b$: **la pesca aumenta, en promedio, la población de presas y baja la de depredadores**. Con $a=b=c=d=1$ y $\varepsilon=0{,}3$, los promedios son $1{,}3$ y $0{,}7$. Volterra lo usó para explicar que, cuando la Primera Guerra Mundial redujo la pesca en el Adriático, subió la proporción de depredadores en las capturas. Es una predicción del modelo, no una prueba.

> **Laboratorio interactivo: Lotka-Volterra: cambia las tasas de nacimiento y caza y mira las órbitas cerradas y las poblaciones en el tiempo**
>
> Arranca con $a=b=c=d=1$ desde $(2,1)$: la lectura da el período $6{,}608483$ y los promedios $1$ y $1$. Mueve $a,b,c,d$ y mira el equilibrio $(c/d,a/b)$ desplazarse, mientras los promedios lo siguen. Arrastra el punto de partida por el plano: cuanto más lejos del equilibrio, más grande y más lenta la órbita (con oscilaciones pequeñas el período sería $2\pi/\sqrt{ac}$). Sube $\varepsilon$ y compara los promedios con los de $\varepsilon=0$. La lectura también muestra que $V$ no cambia en un período.
>
> Arrastra el punto de partida sobre el plano de fase (o usa los deslizadores). Con ε > 0 se «pesca» a las dos especies por igual: mira hacia dónde se mueven el equilibrio y los promedios.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-lab-3

El período crece con la amplitud (de $(2,1)$, $6{,}608483$ contra $2\pi=6{,}283185$). Y el modelo es **frágil**: su centro vive sobre $\tau=0$. Con un término más, como la competencia entre conejos ($-ex^2$ en $x'$), pasa a foco estable y las órbitas cerradas desaparecen. Es un modelo cualitativo.

## El péndulo con y sin rozamiento

Una masa $m$ (kg) en el extremo de una varilla rígida y sin peso, de longitud $\ell$ (m), que gira en un pivote; $\theta$ (rad) es el ángulo con la vertical hacia abajo. La masa recorre un arco $\ell\theta$, con aceleración $\ell\theta''$ a lo largo de él. De la gravedad $mg$ queda a lo largo del arco la componente $-mg\operatorname{sen}\theta$, y el rozamiento del pivote, proporcional a la velocidad, aporta $-c\ell\theta'$ (con $c$ en kg/s). Newton, $m\ell\theta''=-mg\operatorname{sen}\theta-c\ell\theta'$, da $\theta''=-\dfrac g\ell\operatorname{sen}\theta-\dfrac cm\theta'$. Si el tiempo se mide en unidades de $\sqrt{\ell/g}$ (unos $0{,}32$ s para $\ell=1$ m), queda

$$
\theta''=-\operatorname{sen}\theta-b\,\theta',\qquad b=\frac cm\sqrt{\ell/g}.\tag{11.3}
$$

Con $\omega=\theta'$ es un sistema. Para ángulos pequeños, $\operatorname{sen}\theta\approx\theta$ y es el oscilador de período $2\pi$ (unos $2$ s para $\ell=1$ m).

**Observación 11.14** (La galería). **El péndulo** entra aquí: $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\omega$, con $E=\tfrac12\omega^2-\cos\theta$, separatriz $E=1$ y $b=0{,}2$, como en Sistemas dinámicos. Vuelve en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html) invertido y con control.

Los equilibrios son $\omega=0$, $\theta=k\pi$; como $\theta$ y $\theta+2\pi$ son la misma posición, físicamente hay dos: abajo ($\theta=0$) y arriba ($\theta=\pi$). El jacobiano es $J=\begin{pmatrix}0&1\\-\cos\theta^*&-b\end{pmatrix}$.

- **Abajo:** $\tau=-b$, $\Delta=1$. Sin roce, $\tau=0$: un centro lineal. Con $b=0{,}2$: $\lambda=-0{,}1\pm0{,}994987\,i$, foco estable.
- **Arriba:** $\tau=-b$, $\Delta=-1<0$: silla siempre. Con $b=0{,}2$: $\lambda=0{,}904988$ y $-1{,}104988$.

Arriba se decide con la linealización. Abajo, sin roce, hay que usar la energía.

**Proposición 11.15** (la energía del péndulo). La función $E(\theta,\omega)=\tfrac12\omega^2-\cos\theta$ cumple $E'=-b\,\omega^2$ a lo largo de las soluciones. Para $b=0$ es constante, y las órbitas son las curvas de nivel $\omega=\pm\sqrt{2(E+\cos\theta)}$: (a) si $-1<E<1$, curvas cerradas alrededor de $(0,0)$ (**libración**, *libration*: el péndulo va y viene); (b) si $E>1$, curvas que no se cierran en el plano, con $\omega$ de un solo signo (**rotación**, *rotation*: da vueltas siempre en el mismo sentido); (c) si $E=1$, las curvas $\omega=\pm2\cos(\theta/2)$, la **separatriz** (*separatrix*), que pasan por las sillas $(\pm\pi,0)$.

**Demostración · [Proposición 11.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-energia).** $E'=\omega\omega'+\operatorname{sen}\theta\,\theta'=\omega(-\operatorname{sen}\theta-b\omega)+\omega\operatorname{sen}\theta=-b\omega^2$. Con $b=0$, $E$ es constante, y despejar $\omega$ da las curvas. (a) Si $-1<E<1$, $\omega$ es real solo para $\cos\theta\ge-E$, es decir $|\theta|\le\theta_{\max}=\arccos(-E)\in(0,\pi)$: dos arcos $\omega=\pm\sqrt{\cdot}$ que se unen en $(\pm\theta_{\max},0)$, donde $\operatorname{sen}\theta\ne0$ y la velocidad no se anula. La curva es cerrada y sin equilibrios, y como en la [Teorema 11.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-lv-cons) se recorre en tiempo finito: es periódica. (b) Si $E>1$, $E+\cos\theta\ge E-1>0$ y $\omega$ nunca vale $0$: tiene signo fijo. (c) Con $E=1$, $\omega^2=2(1+\cos\theta)=4\cos^2(\theta/2)$. $\blacksquare$

∎

*Diagrama: **El péndulo sin rozamiento.** El plano $(\theta,\omega)$ entre $-2\pi$ y $2\pi$. Alrededor de cada equilibrio de abajo (centro, punto azul) hay óvalos cerrados: las libraciones. Las curvas naranja a guiones son la separatriz $E=1$, que une las sillas (cruz hueca) en $\theta=\pm\pi$. Arriba y abajo de ella, las rotaciones: hacia la derecha con $\omega>0$ y hacia la izquierda con $\omega<0$. Todo el dibujo son curvas de nivel de $E$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-8))

La separatriz se puede escribir: la solución con $E=1$ que pasa por $\theta=0$ es $\theta(t)=4\arctan(e^t)-\pi$. En efecto, $\theta'=\dfrac{4e^t}{1+e^{2t}}=\dfrac2{\cosh t}$, y $\cos\dfrac\theta2=\cos\left(2\arctan e^t-\dfrac\pi2\right)=\operatorname{sen}(2\arctan e^t)=\dfrac{2e^t}{1+e^{2t}}=\dfrac1{\cosh t}$, de modo que $\theta'=2\cos(\theta/2)$ y $E=1$. Como $\theta(t)\to\pi$ solo cuando $t\to\infty$, el péndulo tarda un tiempo **infinito** en llegar a la cima: es el empujón «justo» del comienzo.

El período de una libración depende de la amplitud: soltado en reposo desde $\theta_0$, es $T=4K\big(\operatorname{sen}^2(\theta_0/2)\big)$, con $K$ la integral elíptica completa de primera especie (`scipy.special.ellipk`). Con $\theta_0=0{,}5$; $1$; $2$ y $3$ rad vale $6{,}382790$; $6{,}699976$; $8{,}349753$ y $16{,}155539$, frente a $2\pi=6{,}283185$; cerca de la separatriz se dispara.

Con rozamiento, $E'=-b\omega^2\le0$: la energía **solo baja**, y la órbita cruza las curvas de nivel hacia adentro.

*Diagrama: **El péndulo con rozamiento $b=0{,}2$.** Abajo, en $\theta=0$ y en $\pm2\pi$, los equilibrios son focos estables (punto lleno): las órbitas de la figura, con un punto en el inicio, se enrollan hacia ellos. Arriba, en $\theta=\pm\pi$, siguen las sillas (cruz hueca), y las curvas naranja a guiones que llegan a cada una son sus variedades estables. Separan las condiciones iniciales que terminan en un pozo de las que terminan en el vecino. Los valores propios están al pie.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-9))

Con roce, de cada silla llegan dos curvas (su variedad estable), las únicas órbitas que terminan arriba; todo lo demás cae a un pozo, y la variedad estable decide **a cuál**, como una cresta que reparte el agua entre dos valles. Un péndulo con $E(0)>1$ no necesariamente da vueltas: el rozamiento le quita energía y solo pasa por arriba si le queda $E\ge1$ al llegar. Que toda órbita termina en un pozo (salvo las de las sillas) es el principio de LaSalle, del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html).

> **Laboratorio interactivo: El péndulo: suéltalo con distinta energía y mira en el plano de fase las órbitas cerradas, la separatriz y las que dan la vuelta; añade rozamiento y mira las espirales**
>
> Arranca con $b=0{,}2$ y el péndulo soltado en reposo desde $\theta=2{,}5$ ($E=0{,}801144$): pulsa «Soltar» y mira el punto espiralar hacia el pozo mientras la energía baja. Los botones llevan a $b=0$: una oscilación chica (período cerca de $2\pi$), una casi en la separatriz y otra justo sobre ella. Con «Da vueltas», mira cuántas veces cruza la cima antes de quedar atrapado. La lectura da los valores propios de los dos equilibrios para el $b$ elegido.
>
> Arrastra sobre el plano de fase para elegir la condición inicial, o usa los deslizadores. Con b = 0 la energía no cambia y la órbita es una curva de nivel; con b > 0 baja y la órbita se enrolla hacia un pozo.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-lab-4

### Práctica (en la terminal): Dibujar el retrato de fase del péndulo amortiguado con `streamplot` y `solve_ivp`

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `pendulo.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from scipy.integrate import solve_ivp

b = 0.2  # rozamiento de la galería

def F(t, u):
    return [u[1], -np.sin(u[0]) - b * u[1]]

# 1. Equilibrios y valores propios del jacobiano [[0, 1], [-cos(theta*), -b]]
for nombre, th in (("abajo", 0.0), ("arriba", np.pi)):
    J = np.array([[0.0, 1.0], [-np.cos(th), -b]])
    print(f"{nombre}: traza {np.trace(J):.1f}, det {np.linalg.det(J):.1f}, valores propios {np.round(np.linalg.eigvals(J), 6)}")

# 2. El campo de velocidades con líneas de corriente
th, om = np.meshgrid(np.linspace(-2 * np.pi - 0.3, 2 * np.pi + 0.3, 40), np.linspace(-3.2, 3.2, 40))
plt.figure(figsize=(8, 4.5))
plt.streamplot(th, om, om, -np.sin(th) - b * om, color="0.7", density=1.4, linewidth=0.8)

# 3. Órbitas con solve_ivp desde cuatro condiciones iniciales; E = w^2/2 - cos(theta)
E = lambda u: 0.5 * u[1] ** 2 - np.cos(u[0])
for th0, om0 in ((2.5, 0.0), (-1.0, 1.5), (0.0, 2.4), (3.0, -0.5)):
    s = solve_ivp(F, (0, 40), [th0, om0], rtol=1e-9, atol=1e-11, dense_output=True)
    plt.plot(s.y[0], s.y[1], lw=1.8)
    Es = E(s.y)
    print(f"desde ({th0}; {om0}): E(0) = {Es[0]:.4f}, E(40) = {Es[-1]:.4f}, E nunca sube: {bool(np.all(np.diff(Es) < 1e-6))}, termina en theta = {s.y[0, -1] / np.pi:.3f} pi")

# 4. Las variedades estables de la silla (pi, 0): se integra hacia atrás desde un punto casi sobre ellas
lam = (-b - np.sqrt(b * b + 4)) / 2
for d in (1, -1):
    s = solve_ivp(F, (0, -12), [np.pi + d * 1e-6, d * lam * 1e-6], rtol=1e-10, atol=1e-12)
    plt.plot(s.y[0], s.y[1], "r--", lw=1.6)
plt.xlim(-2 * np.pi - 0.3, 2 * np.pi + 0.3)
plt.ylim(-3.2, 3.2)
plt.xlabel("theta")
plt.ylabel("omega")
plt.tight_layout()
plt.savefig("pendulo.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python pendulo.py
```

En esta máquina imprimió lo siguiente y guardó `pendulo.png`:

```
abajo: traza -0.2, det 1.0, valores propios [-0.1+0.994987j -0.1-0.994987j]
arriba: traza -0.2, det -1.0, valores propios [ 0.904988+0.j -1.104988+0.j]
desde (2.5; 0.0): E(0) = 0.8011, E(40) = -0.9992, E nunca sube: True, termina en theta = 0.013 pi
desde (-1.0; 1.5): E(0) = 0.5847, E(40) = -0.9995, E nunca sube: True, termina en theta = 0.005 pi
desde (0.0; 2.4): E(0) = 1.8800, E(40) = -0.9977, E nunca sube: True, termina en theta = 0.004 pi
desde (3.0; -0.5): E(0) = 1.1150, E(40) = -0.9991, E nunca sube: True, termina en theta = 0.013 pi
```

3. Cambia `b = 0.2` por `b = 0.0` y vuelve a correr.

**Qué observar:** las líneas de corriente giran en espiral hacia los equilibrios de abajo, los valores propios son los de la galería y las dos curvas rojas a guiones llegan a la silla de arriba y reparten los pozos. La energía nunca sube ($E'=-b\omega^2\le0$) y termina cerca de $-1$, su mínimo. La tercera condición, con $E(0)=1{,}88>1$, no pasa por arriba: el rozamiento le quita demasiada energía antes. Con $b=0$, $E(40)=E(0)$.

> **En la práctica.** **Del dibujo a los programas.** `streamplot` de Matplotlib dibuja las líneas de corriente de un campo; `scipy.integrate.solve_ivp` (**RK45**, Runge-Kutta de orden 4 y 5) integra las órbitas, y su opción `events` encuentra cruces para medir períodos, como en el laboratorio de Lotka-Volterra. SymPy calcula el jacobiano (`Matrix.jacobian`) y sus valores propios con símbolos. `pplane`, de MATLAB, y Julia (DifferentialEquations.jl) dibujan retratos de fase.

## Ciclos límite: el oscilador de van der Pol

Un oscilador cuya fricción cambia con el tamaño de la oscilación: con amplitud chica la **empuja** a crecer (fricción negativa) y con amplitud grande la **frena**. Balthasar van der Pol lo estudió en los años 1920 en circuitos con tubos de vacío, que se comportan así.

**Observación 11.16** (La galería). **Van der Pol** entra aquí: $x'=y$, $y'=\mu(1-x^2)y-x$, con $\mu=1$. Su ciclo tiene período $6{,}663287$ y amplitud $2{,}0086$; con $\mu=0{,}1$ el período es $6{,}287111$ y con $\mu=5$, $11{,}612231$.

Es $x''-\mu(1-x^2)x'+x=0$: el coeficiente de $x'$, $-\mu(1-x^2)$, es negativo si $|x|<1$ (la oscilación se alimenta) y positivo si $|x|>1$ (se frena). El único equilibrio es el origen, con $J=\begin{pmatrix}0&1\\-1&\mu\end{pmatrix}$, $\tau=\mu$, $\Delta=1$: con $\mu=1$, $\lambda=0{,}5\pm0{,}866025\,i$, un foco inestable (nodo inestable si $\mu\ge2$). Las órbitas cercanas **se alejan** del origen; si las lejanas se frenan, entre unas y otras debe haber una curva que ni crece ni se frena.

La cuenta de energía lo precisa. Con $E=\tfrac12(x^2+y^2)$, $E'=xx'+yy'=\mu(1-x^2)y^2$.

**Proposición 11.17** (los ciclos del van der Pol cruzan la franja). Si $\mu>0$, toda órbita cerrada del van der Pol tiene puntos con $|x|<1$ y puntos con $|x|>1$: cruza las rectas $x=\pm1$.

**Demostración · [Proposición 11.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-vdp-energia).** Sea $C$ una órbita cerrada de período $T$. Como $E$ vuelve a su valor, $0=E(T)-E(0)=\mu\displaystyle\int_0^T(1-x^2)y^2\,dt$. Si $C$ no tuviera puntos con $|x|<1$, el integrando $(1-x^2)y^2$ sería $\le0$ en toda la órbita y no idénticamente nulo (se anula solo donde $y=0$ o $|x|=1$, puntos aislados de la órbita), y la integral sería negativa: contradicción. Si no tuviera puntos con $|x|>1$, el integrando sería $\ge0$ y la integral, positiva: otra contradicción. $\blacksquare$

∎

Para $\mu$ chico, con la órbita casi circular, $x\approx r\cos t$, $y\approx-r\operatorname{sen}t$, el balance de energía en una vuelta, $\displaystyle\int_0^{2\pi}(1-r^2\cos^2t)\,r^2\operatorname{sen}^2t\,dt=\pi r^2-\tfrac\pi4r^4=0$, da $r=2$: **la amplitud la fija la ecuación, no la condición inicial** (el método de promediación lo justifica). El período es $2\pi(1+\mu^2/16)+\dots$: con $\mu=0{,}1$ da $6{,}287112$ y la integración, $6{,}287111$.

*Diagrama: **El oscilador de van der Pol con $\mu=1$.** Arriba, el plano de fase: el origen (foco inestable, hueco) y órbitas que parten de dentro y de fuera. Todas se acercan a la misma curva cerrada, el ciclo límite (trazo grueso), de período $6{,}663287$. Abajo, $x(t)$ de la órbita que parte de $(0{,}1;0)$: oscila con amplitud creciente hasta quedar entre $\pm2{,}0086$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-diagrama-10))

Eso es un **ciclo límite** (*limit cycle*): una órbita cerrada **aislada** a la que se acercan las vecinas. En el centro lineal y en Lotka-Volterra hay una **familia** de órbitas cerradas y cada una recuerda su condición inicial; en un ciclo límite hay **una** y el sistema la recupera solo. Por eso no existe en los sistemas lineales (una órbita cerrada está rodeada de las $k\mathbf x(t)$) y por eso modela los osciladores autosostenidos: un reloj, un marcapasos, un circuito de radio.

Que exista y sea único se asegura sin dibujar, con dos resultados que se enuncian sin demostración.

**Teorema 11.18** (Poincaré-Bendixson y Liénard (enunciados)). **(Poincaré-Bendixson.)** Si una órbita de un sistema autónomo plano queda para siempre en una región acotada que no contiene equilibrios, se acerca a una órbita cerrada. **(Liénard, 1928.)** La ecuación $x''+f(x)x'+g(x)=0$, con $f$ par, $g$ impar, $g(x)>0$ para $x>0$ y $F(x)=\int_0^xf$ negativa en $(0,a)$ y positiva, creciente y no acotada para $x>a$ (para un $a>0$), tiene exactamente un ciclo límite, y es estable. El van der Pol ($f=-\mu(1-x^2)$, $g=x$, $\mu>0$; aquí $F(x)=-\mu(x-x^3/3)$ y $a=\sqrt3$) cumple las hipótesis.

Las demostraciones están en [Sistemas dinámicos, cap. 6](https://aaramirez.github.io/mate-sistemas-dinamicos/06-ciclos-limite.html). Una consecuencia de Poincaré-Bendixson: **en el plano** no hay caos.

> **Laboratorio interactivo: Van der Pol: elige el parámetro μ y mira cómo todas las órbitas caen al mismo ciclo**
>
> Arranca con $\mu=1$: la lectura da el período $6{,}663287$ y la amplitud $2{,}0086$. Toca el plano de fase para soltar órbitas desde donde quieras: todas terminan en el trazo grueso. A la derecha, $x(t)$ de la órbita más gruesa. Con $\mu=0{,}1$ (período $6{,}287111$) el ciclo es casi una circunferencia de radio $2$ que tarda mucho en llenarse. Con $\mu=5$ (período $11{,}612231$) $x(t)$ tiene tramos lentos y saltos rápidos: una **oscilación de relajación** (*relaxation oscillation*).
>
> Toca o haz clic en el plano de fase para soltar una órbita desde ese punto: las de dentro se abren y las de fuera se cierran hasta la misma curva. A la derecha, x(t) de la órbita más gruesa: la que parte cerca del origen, o la última que sueltes. Sube μ y mira el ciclo volverse de relajación.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#11-lab-5

## Ejercicios

**Ejercicio 11.1** ★☆☆. Clasifica el origen de $\mathbf x'=A\mathbf x$ con la traza y el determinante: (a) $A=\begin{pmatrix}3&1\\-2&0\end{pmatrix}$; (b) $A=\begin{pmatrix}1&-2\\3&-1\end{pmatrix}$; (c) $A=\begin{pmatrix}-1&-5\\1&-3\end{pmatrix}$; (d) $A=\begin{pmatrix}2&3\\2&1\end{pmatrix}$.

**Pista.** Calcula $\tau$, $\Delta$ y $\tau^2-4\Delta$ y usa el diagrama.

**Solución.** (a) $\tau=3$, $\Delta=2$, $\tau^2-4\Delta=1>0$: nodo inestable ($\lambda=1,2$). (b) $\tau=0$, $\Delta=5$: centro ($\pm i\sqrt5$). (c) $\tau=-4$, $\Delta=8$, $\tau^2-4\Delta=-16<0$: foco estable ($-2\pm2i$). (d) $\Delta=-4<0$: silla ($4$ y $-1$).

**Ejercicio 11.2** ★☆☆. Escribe $y''+3y'+2y=0$ como sistema en $(y,v)$ y clasifica el origen. Compara con las raíces del polinomio característico.

**Pista.** La matriz es $\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$.

**Solución.** $\tau=-3$, $\Delta=2$, $\tau^2-4\Delta=1>0$: nodo estable, con $\lambda=-1,-2$, las raíces de $r^2+3r+2$ del [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html): el caso sobreamortiguado.

**Ejercicio 11.3** ★★☆. Para el sistema $x'=y$, $y'=-kx-2y$, ¿para qué valores de $k$ el origen es un foco, un nodo o una silla?

**Pista.** $\tau=-2$ y $\Delta=k$. Compara $\tau^2=4$ con $4\Delta=4k$.

**Solución.** Silla si $k<0$. Si $k>0$, $\tau^2-4\Delta=4-4k$: nodo estable si $0<k<1$, degenerado si $k=1$ y foco estable si $k>1$. Con $k=0$ hay una recta de equilibrios.

**Ejercicio 11.4** ★★☆. Halla y clasifica los equilibrios de $x'=y-x^2$, $y'=x-y$.

**Pista.** De $y=x^2$ y $x=y$ sale $x=x^2$. El jacobiano es $\begin{pmatrix}-2x&1\\1&-1\end{pmatrix}$.

**Solución.** Equilibrios: $(0,0)$ y $(1,1)$. En $(0,0)$, $J=\begin{pmatrix}0&1\\1&-1\end{pmatrix}$, $\Delta=-1<0$: silla ($\lambda=0{,}618034$ y $-1{,}618034$). En $(1,1)$, $J=\begin{pmatrix}-2&1\\1&-1\end{pmatrix}$, $\tau=-3$, $\Delta=1$: nodo estable ($\lambda=-0{,}381966$ y $-2{,}618034$). Los dos son hiperbólicos.

**Ejercicio 11.5** ★★☆. Demuestra que si $A=\begin{pmatrix}a&b\\c&d\end{pmatrix}$ tiene valores propios complejos, las órbitas de $\mathbf x'=A\mathbf x$ giran en sentido contrario a las agujas del reloj si $c>0$ y a favor si $c<0$.

**Pista.** Calcula $xy'-yx'$ con $x'=ax+by$, $y'=cx+dy$ y mira el signo de la forma cuadrática que sale.

**Solución.** $xy'-yx'=cx^2+(d-a)xy-by^2$ y $\varphi'=(xy'-yx')/\rho^2$. Los valores propios son complejos si $\tau^2-4\Delta=(d-a)^2+4bc<0$, que es justo el discriminante de esa forma cuadrática: no se anula fuera del origen y tiene el signo de $c$ (que es $\ne0$, porque $bc<0$). Luego $\varphi'$ tiene el signo de $c$.

**Ejercicio 11.6** ★★★. Demuestra el principio de Volterra: en Lotka-Volterra con pesca a tasa $\varepsilon\in(0,a)$ sobre las dos especies, los promedios son $(c+\varepsilon)/d$ y $(a-\varepsilon)/b$. Con $a=b=c=d=1$ y $\varepsilon=0{,}3$, calcula los promedios y compáralos con el laboratorio.

**Pista.** La pesca cambia $a$ por $a-\varepsilon$ y $c$ por $c+\varepsilon$. Aplica la [Proposición 11.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-lv-promedio) al sistema nuevo.

**Solución.** El sistema con pesca es [(11.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#eq:ed11-lv) con $a'=a-\varepsilon>0$ y $c'=c+\varepsilon$; por la [Proposición 11.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html#ed11-lv-promedio) los promedios son $c'/d$ y $a'/b$. Con la galería, $1{,}3$ y $0{,}7$, como da el laboratorio.

**Ejercicio 11.7** ★★★. En el péndulo con rozamiento $b>0$, demuestra que una órbita con $E(0)<1$ y $|\theta(0)|<\pi$ no sale de la banda $|\theta|<\pi$.

**Pista.** En $\theta=\pm\pi$, $E=\tfrac12\omega^2+1\ge1$. Usa que $E$ no sube.

**Solución.** Si saliera, habría un primer $t_1$ con $\theta(t_1)=\pm\pi$, donde $E=\tfrac12\omega^2+1\ge1$. Pero $E'\le0$ da $E(t_1)\le E(0)<1$: contradicción.

**Ejercicio 11.8** ★★★. El sistema $x'=-y+x(1-x^2-y^2)$, $y'=x+y(1-x^2-y^2)$ tiene un ciclo límite. Pásalo a polares, halla el ciclo y su período, y decide su estabilidad.

**Pista.** $\rho\rho'=xx'+yy'$ y $\rho^2\varphi'=xy'-yx'$.

**Solución.** $\rho'=\rho(1-\rho^2)$ y $\varphi'=1$. La circunferencia $\rho=1$ es una órbita cerrada de período $2\pi$. Como $\rho'>0$ si $\rho<1$ y $\rho'<0$ si $\rho>1$, toda órbita salvo el origen se acerca a ella: ciclo límite estable. El origen es un foco inestable ($\lambda=1\pm i$).

## Con la IA

### Prompt para la IA: Ponme a prueba: clasificar equilibrios

```
Dame sistemas lineales $2\times2$ y no lineales con dos o tres equilibrios. Yo diré la traza, el determinante, el tipo y la estabilidad de cada equilibrio. Dime el primer paso que falló, sin darme la solución completa.
```

### Prompt para la IA: Revisa mi lectura de un retrato de fase

```
Voy a describir un retrato de fase y la ecuación que creo que lo produce. Señala la primera cosa que no puede ser (órbitas que se cruzan, un ciclo límite en un sistema lineal) sin darme el dibujo correcto.
```

## La idea clave

Un sistema autónomo plano se dibuja como curvas que no se cruzan; cerca de un equilibrio hiperbólico el retrato es el de su jacobiano, que se clasifica con la traza y el determinante, y lejos aparecen las órbitas cerradas, las separatrices y los ciclos límite que la linealización no ve. **El retrato de fase muestra todas las soluciones a la vez, y los equilibrios con su linealización lo organizan.**

## Pruébate

### Pruébate

- **¿Por qué dos órbitas de un sistema autónomo no se cruzan?**
  Respuesta: Por la unicidad y porque la solución se puede correr en el tiempo: dos órbitas con un punto común son la misma.
- **¿Qué dicen $\tau$ y $\Delta$ de $\mathbf x'=A\mathbf x$?**
  Respuesta: $\Delta<0$ silla; $\Delta>0$ con $\tau^2>4\Delta$ nodo, con $\tau^2<4\Delta$ foco ($\tau=0$: centro); $\tau<0$ estable.
- **¿Cuándo la linealización no decide?**
  Respuesta: Cuando hay valores propios imaginarios puros o $\Delta=0$ (equilibrio no hiperbólico).
- **¿Qué se conserva en Lotka-Volterra?**
  Respuesta: $V=dx-c\ln x+by-a\ln y$; sus curvas de nivel son las órbitas, cerradas alrededor de $(c/d,a/b)$.
- **¿Cómo distingue la energía una libración de una rotación?**
  Respuesta: $E<1$ libración, $E>1$ rotación, $E=1$ separatriz.
- **¿En qué se diferencia un ciclo límite de un centro?**
  Respuesta: El ciclo límite es una órbita cerrada aislada que atrae a las vecinas; el centro tiene una familia de órbitas cerradas.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son las funciones elípticas de Jacobi y cómo resuelven el péndulo sin rozamiento?
   Pista: busca «Jacobi elliptic functions pendulum».
2. ¿Qué es una bifurcación de Hopf y qué le pasa a un foco cuando su traza cruza cero?
   Pista: busca «Hopf bifurcation».
3. ¿Qué es el modelo de FitzHugh-Nagumo y qué tiene que ver con van der Pol y las neuronas?
   Pista: busca «FitzHugh–Nagumo model».
4. ¿Qué justifica rigurosamente el balance de energía en una vuelta del van der Pol con $\mu$ chico y qué error comete?
   Pista: busca «averaging method van der Pol».

## Para saber más

### Para saber más

- [Phase portrait](https://en.wikipedia.org/wiki/Phase_portrait) · el retrato de fase, con los tipos de equilibrio lineal, en inglés
- [Lotka–Volterra equations](https://en.wikipedia.org/wiki/Lotka%E2%80%93Volterra_equations) · el modelo, su cantidad conservada y su historia, en inglés
- [Pendulum (mathematics)](https://en.wikipedia.org/wiki/Pendulum_%28mathematics%29) · el péndulo, su período exacto y el plano de fase, en inglés
- [Van der Pol oscillator](https://en.wikipedia.org/wiki/Van_der_Pol_oscillator) · el oscilador, el ciclo límite y las oscilaciones de relajación, en inglés
- [Hartman–Grobman theorem](https://en.wikipedia.org/wiki/Hartman%E2%80%93Grobman_theorem) · lo que la linealización decide cerca de un equilibrio hiperbólico, en inglés
- [Matplotlib: streamplot](https://matplotlib.org/stable/api/_as_gen/matplotlib.pyplot.streamplot.html) · líneas de corriente de un campo de velocidades
- [Sistemas dinámicos: linealización](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html) · el desarrollo completo de lo que aquí es la primera mirada

---

# Introducción a la teoría de la estabilidad

*Un péndulo colgado de su pivote y el mismo péndulo parado sobre él pueden estar quietos para siempre, pero solo uno aguanta un empujón. Este capítulo da nombre a esa diferencia (estable, asintóticamente estable, inestable) y enseña tres maneras de decidirla sin resolver la ecuación: los valores propios, el criterio de Routh-Hurwitz, que lee los coeficientes del polinomio característico, y las funciones de Lyapunov, una especie de altura que solo baja. Demuestra el criterio de los valores propios, Routh-Hurwitz para grados 2 y 3, el teorema de Lyapunov, el centro dudoso y el umbral de contagio de una epidemia, y los usa para sostener un péndulo invertido y para saber cuándo una epidemia se apaga sola.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un péndulo colgado y el mismo péndulo parado sobre su pivote pueden estar quietos para siempre. La diferencia aparece cuando alguien los toca: el colgado oscila y vuelve, el parado se cae. Ese «qué pasa si algo sale un poco mal» es la **estabilidad** (*stability*), la pregunta práctica de un puente, un avión o una epidemia: no importa la fórmula de la solución, sino si un equilibrio aguanta una **perturbación** (*perturbation*), un empujón pequeño.

Se supone el [capítulo 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html) (valores propios y $e^{tA}$) y el [capítulo 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html) (retrato de fase, traza y determinante, linealización). La variable es el tiempo $t$.

El modelo es una varilla ligera de longitud $\ell$ (en m) con una bola de masa $m$ (en kg) en la punta, que gira sin roce alrededor de un pivote. Sea $\theta$ el ángulo (en rad) respecto de la vertical **hacia arriba**. La gravedad tira de la bola con la fuerza $mg$ y su componente perpendicular a la varilla, $mg\operatorname{sen}\theta$, aleja la bola de la vertical. La segunda ley de Newton para el giro dice que la inercia $m\ell^2$ por la aceleración angular es el torque (en N·m) $mg\ell\operatorname{sen}\theta$. Al medir el tiempo en unidades de $\sqrt{\ell/g}$ queda

$$
\theta''=\operatorname{sen}\theta\tag{12.1}
$$

o, como sistema, $\theta'=\omega$, $\omega'=\operatorname{sen}\theta$. Hay dos equilibrios: $\theta=0$ (parado) y $\theta=\pi$ (colgado, donde $\varphi=\theta-\pi$ cumple $\varphi''=-\operatorname{sen}\varphi$).

*Diagrama: **Dos equilibrios de un mismo péndulo.** A la izquierda, colgado: desplazada la bola, vuelve; en el paisaje de energía está en un valle (punto lleno, verde). A la derecha, parado: desplazada, se cae; está en la cima de una colina (punto hueco, naranja). Es la convención del [capítulo 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): lleno es estable, hueco es inestable.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-1))

**Observación 12.1** (La galería). **El péndulo** (entró en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)): $\theta'=\omega$, $\omega'=-\operatorname{sen}\theta-b\omega$, con $b=0{,}2$ y energía $E=\tfrac12\omega^2-\cos\theta$. Allí $\theta$ se medía desde abajo; aquí, desde arriba, el equilibrio $\theta=\pi$ de la ecuación [(12.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-pendulo) es el de abajo. Los valores propios de abajo son $-0{,}1\pm0{,}994987\,i$ y los de arriba, $0{,}904988$ y $-1{,}104988$.

¿Cómo se reconoce que un equilibrio aguanta sin resolver la ecuación? ¿Cómo se logra, con un controlador, que aguante el de arriba? ¿Y qué dice esto de una epidemia?

## Estabilidad, estabilidad asintótica e inestabilidad

> **Imagínalo así.** Tres canicas. Una en el fondo de un tazón con aceite: se la empuja y vuelve, frenada. Otra en un tazón sin roce: oscila para siempre, sin alejarse más de lo que la empujaron. La tercera, en la cima de una colina: el menor empujón la manda lejos. Solo la última no aguanta, y solo la primera acaba por volver al reposo.

Sea $\mathbf x'=F(\mathbf x)$ con $F$ de clase $C^1$ en un abierto de $\mathbb R^n$, de modo que por cada punto pasa una sola solución ([capítulo 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)). Un **equilibrio** (*equilibrium*) es un punto $\mathbf x^*$ con $F(\mathbf x^*)=\mathbf0$. Se escribe $\mathbf x(t;\mathbf x_0)$ para la solución con $\mathbf x(0)=\mathbf x_0$.

**Definición 12.2** (estable, asintóticamente estable, inestable). El equilibrio $\mathbf x^*$ es **estable** (*stable*, en el sentido de Lyapunov) si para todo $\varepsilon>0$ existe $\delta>0$ tal que $|\mathbf x_0-\mathbf x^*|<\delta$ implica que $\mathbf x(t;\mathbf x_0)$ existe para todo $t\ge0$ y $|\mathbf x(t;\mathbf x_0)-\mathbf x^*|<\varepsilon$. Es **asintóticamente estable** (*asymptotically stable*) si además hay $\delta_0>0$ con $\mathbf x(t;\mathbf x_0)\to\mathbf x^*$ cuando $t\to\infty$ si $|\mathbf x_0-\mathbf x^*|<\delta_0$. Es **inestable** (*unstable*) si no es estable: hay un $\varepsilon$ al que ningún $\delta$ sirve.

*Diagrama: **Las tres definiciones en el plano de fase.** Cada panel tiene un círculo de radio $\varepsilon$ (a rayas), uno de radio $\delta$ (punteado) y una órbita que sale de dentro del segundo. Estable no asintótico: la órbita no sale de $\varepsilon$ ni llega al origen (un centro). Asintóticamente estable: además llega. Inestable: sale de $\varepsilon$ aunque haya empezado muy cerca (una silla).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-2))

«Estable» no significa «se queda quieto» ni «vuelve»: pide que el error no se escape. Volver es la estabilidad **asintótica**. En el resorte sin amortiguador, $y''+4y=0$, la energía $\tfrac12y'^2+2y^2$ se conserva y cada solución es una elipse en el plano $(y,y')$ que no se aleja más de lo que empezó: el equilibrio es estable, pero no asintóticamente. Con amortiguador ($c=1$) las soluciones tienden a 0.

**Ejemplo 12.3** (el caso de una variable). En $y'=ay$ ([capítulo 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html)), $y=y_0e^{at}$: con $a<0$ el origen es asintóticamente estable, con $a>0$ inestable y con $a=0$ estable sin ser asintótico. Es el signo de $f'(y^*)$ de la línea de fase, llevado a $n$ dimensiones.

Si $\delta_0$ puede tomarse infinito, la estabilidad asintótica es **global**. El conjunto de puntos que terminan en el equilibrio es su **cuenca de atracción** (*basin of attraction*), que [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) estudia con detalle.

## El criterio de los valores propios para sistemas lineales

> **Imagínalo así.** Una cuerda de guitarra amortiguada con el dedo. Cada nota natural (cada valor propio) se apaga a su ritmo, y la cuerda se detiene si todas se apagan. Basta que una crezca para que se salga de control, y las que quedan sonando sin crecer son las del eje imaginario.

Sea $\mathbf x'=A\mathbf x$ con $A$ real constante. El origen es siempre un equilibrio, y $\mathbf x(t)=e^{tA}\mathbf x_0$ ([capítulo 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html)). Todo depende entonces de cómo se comporta $e^{tA}$ para $t$ grande.

**Teorema 12.4** (criterio de los valores propios). Para $\mathbf x'=A\mathbf x$: **(a)** el origen es asintóticamente estable si y solo si todo valor propio tiene $\operatorname{Re}\lambda<0$; entonces existen $C,\mu>0$ con $|\mathbf x(t)|\le Ce^{-\mu t}|\mathbf x_0|$. **(b)** Es estable si y solo si todo valor propio cumple $\operatorname{Re}\lambda\le0$ y los de $\operatorname{Re}\lambda=0$ son **semisimples** (*semisimple*: su multiplicidad geométrica es igual a la algebraica, sin bloques de Jordan mayores que $1\times1$). **(c)** Si algún valor propio tiene $\operatorname{Re}\lambda>0$, es inestable.

**Demostración · [Teorema 12.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lineal).** Por la forma de Jordan (en [Álgebra lineal avanzada](https://aaramirez.github.io/mate-algebra-lineal-avanzada/06-forma-de-jordan.html)), $e^{tA}=Pe^{tJ}P^{-1}$ y un bloque de tamaño $m$ de $\lambda=\alpha+i\beta$ aporta a $e^{tJ}$ solo términos $t^ke^{\alpha t}\cos\beta t$ y $t^ke^{\alpha t}\operatorname{sen}\beta t$ con $0\le k\le m-1$, y el de $k=m-1$ aparece de verdad.

*(a), «si».* Si todo $\alpha<0$, se toma $0<\mu<\min|\alpha|$: $t^ke^{\alpha t}\le C'e^{-\mu t}$, luego $\|e^{tA}\|\le Ce^{-\mu t}\le C$. Entonces $|\mathbf x(t)|\le C|\mathbf x_0|$ (estable con $\delta=\varepsilon/C$) y $\mathbf x(t)\to0$.

*(a), «solo si»; (c).* Sea $\lambda=\alpha+i\beta$ con $\alpha\ge0$ y $\mathbf v\ne0$ un vector propio complejo. Como $A$ es real, $\mathbf u=\operatorname{Re}(e^{\lambda t}\mathbf v)$ y $\mathbf w=\operatorname{Im}(e^{\lambda t}\mathbf v)$ son soluciones reales, y $|\mathbf u|^2+|\mathbf w|^2=|e^{\lambda t}\mathbf v|^2=e^{2\alpha t}|\mathbf v|^2\ge|\mathbf v|^2>0$. Una de las dos no tiende a $0$: no hay estabilidad asintótica. Si $\alpha>0$, la suma crece como $e^{2\alpha t}$: alguna de las dos es no acotada, y al multiplicar el dato inicial por un número pequeño (linealidad) sigue siéndolo. No hay $\delta$ para ningún $\varepsilon$.

*(b).* Si $\operatorname{Re}\lambda\le0$ y los de parte real nula son semisimples, solo quedan términos acotados ($k=0$) o que decaen, así que $\|e^{tA}\|\le C$ y el origen es estable. Recíprocamente, si hay un $\operatorname{Re}\lambda>0$, es inestable por (c); y si hay $\operatorname{Re}\lambda=0$ con un bloque de tamaño $m\ge2$, $\|e^{tA}\|\ge ct^{m-1}\to\infty$: una solución no acotada, y por linealidad no hay $\delta$. $\blacksquare$

∎

*Diagrama: **El plano de los valores propios.** El semiplano izquierdo (verde) es la región estable. En (a), un par con $\operatorname{Re}\lambda<0$: la solución decae oscilando. En (b), un par imaginario puro: oscila sin apagarse. En (c), una raíz doble en $0$ con bloque de Jordan: crece como $t$. En (d), una raíz positiva: crece como $e^{t}$. Sobre el eje imaginario decide la forma de Jordan.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-3))

**Ejemplo 12.5** (resorte, tanques y un bloque de Jordan). El resorte de la galería ($y''+cy'+4y=0$, con $\mathbf x=(y,y')$) tiene valores propios $-0{,}5\pm1{,}936492\,i$ con $c=1$: asintóticamente estable. Con $c=0$ son $\pm2i$, simples: estable, no asintótico. Los dos tanques del [capítulo 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html) tienen $-0{,}025359$ y $-0{,}094641$: asintóticamente estable y sin oscilar, la sal tiende a cero. En cambio $\mathbf x'=\begin{pmatrix}0&1\\0&0\end{pmatrix}\mathbf x$ tiene $\lambda=0$ doble con un bloque de Jordan: $\mathbf x=(x_0+ty_0,\,y_0)$ crece, y es inestable aunque ningún valor propio sea positivo.

**Observación 12.6** (La galería). **El resorte** (entró en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html)): $y''+cy'+4y=F_0\cos\omega t$ con $m=1$ kg y $k=4$ N/m. **Los dos tanques** (entraron en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html)): $A=\begin{pmatrix}-0{,}06&0{,}02\\0{,}06&-0{,}06\end{pmatrix}$, 100 L cada uno. Aquí solo se usa su estabilidad.

Una ecuación $y^{(n)}+a_1y^{(n-1)}+\dots+a_ny=0$ es un sistema cuya matriz compañera tiene su mismo polinomio característico ([capítulo 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html)): sus soluciones tienden a $0$ justo si las raíces de $P(r)$ tienen $\operatorname{Re}r<0$, el resultado del amortiguamiento del [capítulo 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) para cualquier orden. En el plano, es el cuadrante $\operatorname{tr}A<0$, $\det A>0$ del diagrama del [capítulo 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html) (ejercicio 7). Falta decidirlo sin calcular las raíces.

## El criterio de Routh-Hurwitz: decidir sin calcular las raíces

> **Imagínalo así.** Un médico que lee un análisis de sangre sin abrir al paciente: algunas desigualdades entre los coeficientes de $p(\lambda)$ dicen si todas las raíces caen en el semiplano izquierdo, sin hallar una. Sirve cuando un coeficiente es un parámetro que se mueve (una ganancia), cuando el grado pasa de 4 (no hay fórmula) y cuando solo se quiere un sí o un no.

Un polinomio real con todas sus raíces en $\operatorname{Re}\lambda<0$ se llama **de Hurwitz** (*Hurwitz polynomial*). Hay una condición necesaria muy simple.

**Lema 12.7** (coeficientes positivos). Si todas las raíces de $p(\lambda)=\lambda^n+c_1\lambda^{n-1}+\dots+c_n$ (coeficientes reales) tienen $\operatorname{Re}\lambda<0$, todos los $c_k$ son positivos.

**Demostración · [Lema 12.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-coef).** Las raíces reales son $-r_j$ con $r_j>0$ y las complejas vienen en pares $-\alpha_k\pm i\beta_k$ con $\alpha_k>0$. Entonces $p=\prod(\lambda+r_j)\prod\big(\lambda^2+2\alpha_k\lambda+\alpha_k^2+\beta_k^2\big)$, un producto de polinomios mónicos con coeficientes positivos, y al multiplicar polinomios con coeficientes positivos todos los coeficientes del resultado siguen siendo positivos. $\blacksquare$

∎

Para grado 2 la condición es completa, y la cuenta es una línea.

**Teorema 12.8** (Routh-Hurwitz de grado 2). Las dos raíces de $\lambda^2+a_1\lambda+a_0$ tienen $\operatorname{Re}\lambda<0$ si y solo si $a_1>0$ y $a_0>0$.

**Demostración · [Teorema 12.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-rh2).** Si $a_1^2<4a_0$ las raíces son complejas con parte real $-a_1/2$, y entonces $a_0>a_1^2/4\ge0$: la parte real es negativa si y solo si $a_1>0$, y en ese caso $a_0>0$ ya se cumple. Si $a_1^2\ge4a_0$ son reales, con suma $-a_1$ y producto $a_0$; ambas son negativas si y solo si el producto es positivo (mismo signo) y la suma, negativa. $\blacksquare$

∎

Pruébalo con el grado 3 antes de leer el resultado: en el laboratorio, ¿qué hace falta además de que los coeficientes sean positivos?

> **Laboratorio interactivo: Routh-Hurwitz: mueve los coeficientes de un polinomio de grado 3 y mira la región de estabilidad junto con las raíces en el plano complejo**
>
> Mueve $a_2$, $a_1$ y $a_0$ en $\lambda^3+a_2\lambda^2+a_1\lambda+a_0$, o arrastra el punto $(a_1,a_0)$ del plano de la izquierda. A la derecha, las tres raíces (×) y el semiplano izquierdo; la lectura dice si, por las raíces, es estable. Arranca en $(2;3;1)$, el primero de la galería. Los botones cargan $(1;1;2)$, $(3;3;1)$, $(1;2;2)$ y el polinomio de un lazo de control (*control loop*, un sistema que mide su salida y la corrige) $\lambda^3+3\lambda^2+2\lambda+3$. Prueba primero tus propios casos y adivina qué hace falta además de coeficientes positivos; después pulsa «Ver la condición».
>
> Mueve los tres coeficientes (o arrastra el punto en el plano de la izquierda: cambia a₁ y a₀) y mira las raíces. Los botones cargan ejemplos; el último es s³ + 3s² + 2s + K con K = 3.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-lab-1

**Teorema 12.9** (Routh-Hurwitz de grado 3). Las tres raíces de $p(\lambda)=\lambda^3+a_2\lambda^2+a_1\lambda+a_0$ tienen $\operatorname{Re}\lambda<0$ si y solo si

$$
a_2>0,\qquad a_0>0,\qquad a_2a_1>a_0.\tag{12.2}
$$

(La tercera con las otras dos obliga a $a_1>0$.) Si $a_2a_1=a_0$, $p=(\lambda+a_2)(\lambda^2+a_1)$ tiene raíces imaginarias puras.

**Demostración · [Teorema 12.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-rh3).** *Idea:* el número de raíces con $\operatorname{Re}\lambda>0$ solo cambia cuando una cruza el eje imaginario, y eso ocurre en $a_2a_1=a_0$.

*Necesidad de los positivos.* Por el [Lema 12.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-coef), $a_2,a_1,a_0>0$. Sea $\Omega$ el conjunto de $(a_2,a_1,a_0)$ con las tres desigualdades. Falta decidir dentro de $\Omega$.

*Raíces en el eje.* En $\Omega$ no hay raíces reales $\ge0$ porque $p(s)>0$ para $s\ge0$. Una raíz $i\omega$ con $\omega>0$ cumple $p(i\omega)=(a_0-a_2\omega^2)+i\,\omega(a_1-\omega^2)=0$: así $\omega^2=a_1$ y $a_0=a_2\omega^2=a_2a_1$. Por tanto, solo en la superficie $a_0=a_2a_1$ hay raíces sobre el eje, y entonces $p=(\lambda+a_2)(\lambda^2+a_1)$, con raíces $-a_2,\pm i\sqrt{a_1}$.

*Dos regiones conexas.* Sean $U=\{a_2a_1>a_0\}\cap\Omega$ y $W=\{a_2a_1<a_0\}\cap\Omega$. Cada una es conexa: para cada $(a_2,a_1)$ positivo, $a_0$ recorre un intervalo ($(0,a_2a_1)$ o $(a_2a_1,\infty)$). Como las raíces de un polinomio mónico dependen continuamente de sus coeficientes (consecuencia del teorema de Rouché), el número $n_+$ de raíces con $\operatorname{Re}\lambda>0$ (con multiplicidad) es localmente constante donde ninguna raíz toca el eje, es decir, en $U$ y en $W$; por conexidad, es constante en cada una.

*Los dos valores.* En $(3,3,1)\in U$, $p=(\lambda+1)^3$ y $n_+=0$: toda $U$ es estable. En $(1,1,2)\in W$, $p'=3\lambda^2+2\lambda+1>0$, de modo que $p$ tiene una sola raíz real $\rho$, y como $p(-1)=1>0>-4=p(-2)$, $\rho\in(-2,-1)$. Las otras dos son complejas con suma $-1-\rho>0$, parte real positiva: $n_+=2$ en toda $W$. Con la frontera (raíces sobre el eje) y el exterior de $\Omega$ (el lema), queda que solo $U$ es estable, que es la [(12.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-rh3). $\blacksquare$

∎

El enunciado general no se demuestra aquí (Routh, 1877; Hurwitz, 1895): para $\lambda^n+c_1\lambda^{n-1}+\dots+c_n$ las raíces están en $\operatorname{Re}\lambda<0$ si y solo si los menores principales $\Delta_1,\dots,\Delta_n$ de la **matriz de Hurwitz** (*Hurwitz matrix*, la que tiene $c_{2j-i}$ en la posición $(i,j)$) son positivos. Para $n=3$ son $c_1$, $c_1c_2-c_3$ y $c_3\Delta_2$, que es la [(12.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-rh3); para $n=4$, con los $c_k>0$, la condición que se añade es $c_1c_2c_3>c_3^2+c_1^2c_4$. La **tabla de Routh** (*Routh array*) lo organiza: el número de cambios de signo de su primera columna es el de raíces con $\operatorname{Re}\lambda>0$.

*Diagrama: **La región de Routh-Hurwitz para $a_2=2$.** A la izquierda, el plano $(a_1,a_0)$: la región estable es la cuña entre el eje $a_1$ y la recta $a_0=2a_1$ (a rayas). A: $(3;1)$, dentro; B: $(1;8)$, fuera; C: $(2;4)$, sobre la recta. A la derecha, sus raíces: A, las tres en el semiplano izquierdo; B, dos a la derecha; C, dos sobre el eje imaginario, en $\pm i\sqrt2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-4))

**Ejemplo 12.10** (una ganancia que se mueve). Un lazo de control tiene polinomio característico $\lambda^3+3\lambda^2+2\lambda+K$, con ganancia $K$. Por la [(12.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-rh3): $K>0$ y $3\cdot2>K$, es decir, **estable si y solo si $0<K<6$**, sin hallar una raíz. En $K=6$, $p=(\lambda+3)(\lambda^2+2)$, con raíces $-3$ y $\pm i\sqrt2=\pm1{,}414214\,i$: oscila sin apagarse. Con $K=8$ dos raíces tienen parte real $0{,}083156$.

*Diagrama: **El lugar de las raíces** (*root locus*) de $\lambda^3+3\lambda^2+2\lambda+K$. Las raíces nacen en $0,-1,-2$ (cruces) con $K=0$; las de $0$ y $-1$ se juntan y se separan como par complejo, que sube y cruza el eje imaginario en $\pm i\sqrt2$ cuando $K=6$ (círculos huecos); la tercera baja por el eje real ($-3$ con $K=6$, $-3{,}17$ con $K=8$).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-5))

Los ejemplos del laboratorio, $(a_2;a_1;a_0)=(2;3;1)$, $(1;1;2)$, $(3;3;1)$ y $(1;2;2)$, tienen $a_2a_1-a_0=5,\,-1,\,8$ y $0$: estable, inestable, estable (raíz triple $-1$) y frontera.

### Práctica (en la terminal): Decidir la estabilidad de mil polinomios cúbicos con Routh-Hurwitz y con las raíces, y comparar

En la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `routh_hurwitz.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np

rng = np.random.default_rng(2026)
N = 1000

def routh_hurwitz(a2, a1, a0):
    """Estable si a2 > 0, a0 > 0 y a2*a1 > a0 (sin calcular una sola raíz)."""
    return (a2 > 0) & (a0 > 0) & (a2 * a1 > a0)

# 1. Mil polinomios s^3 + a2 s^2 + a1 s + a0 con coeficientes al azar en (-1, 4)
a = rng.uniform(-1, 4, size=(N, 3))
rh = routh_hurwitz(a[:, 0], a[:, 1], a[:, 2])
raices = np.array([np.roots([1, *c]).real.max() < 0 for c in a])
print("Estables según Routh-Hurwitz:", int(rh.sum()), "de", N)
print("Estables según numpy.roots:  ", int(raices.sum()), "de", N)
print("Desacuerdos:", int((rh != raices).sum()))

# 2. Los cuatro polinomios de la galería: (a2, a1, a0)
for c in ((2, 3, 1), (1, 1, 2), (3, 3, 1), (1, 2, 2)):
    r = np.roots([1, *c])
    print(c, "RH:", bool(routh_hurwitz(*c)), "| mayor parte real:", round(float(r.real.max()), 6))

# 3. El lazo s^3 + 3 s^2 + 2 s + K: el K donde deja de ser estable, por bisección con las raíces
lo, hi = 0.0, 20.0
for _ in range(60):
    K = (lo + hi) / 2
    if np.roots([1, 3, 2, K]).real.max() < 0:
        lo = K
    else:
        hi = K
print("K crítico por bisección:", round(lo, 6), "| por Routh-Hurwitz: a2*a1 =", 3 * 2)

# 4. Grado 4: a3, a2, a1, a0 > 0 y a3*a2*a1 > a1^2 + a3^2*a0
b = rng.uniform(-1, 4, size=(N, 4))
rh4 = (b > 0).all(axis=1) & (b[:, 0] * b[:, 1] * b[:, 2] > b[:, 2] ** 2 + b[:, 0] ** 2 * b[:, 3])
raices4 = np.array([np.roots([1, *c]).real.max() < 0 for c in b])
print("Grado 4: estables según RH:", int(rh4.sum()), "| según numpy.roots:", int(raices4.sum()), "| desacuerdos:", int((rh4 != raices4).sum()))
```

2. Ejecútalo con el entorno activado.

```
python routh_hurwitz.py
```

En esta máquina imprimió lo siguiente:

```
Estables según Routh-Hurwitz: 324 de 1000
Estables según numpy.roots:   324 de 1000
Desacuerdos: 0
(2, 3, 1) RH: True | mayor parte real: -0.43016
(1, 1, 2) RH: False | mayor parte real: 0.176605
(3, 3, 1) RH: True | mayor parte real: -0.999997
(1, 2, 2) RH: False | mayor parte real: -0.0
K crítico por bisección: 6.0 | por Routh-Hurwitz: a2*a1 = 6
Grado 4: estables según RH: 77 | según numpy.roots: 77 | desacuerdos: 0
```

3. Cambia el rango `(-1, 4)` por `(-1, 10)` y la semilla `2026` por otra, y vuelve a correr: los desacuerdos deben seguir en cero.

**Qué observar:** el primer criterio compara tres desigualdades y el segundo calcula las raíces de cada polinomio, y aun así dan los mismos 324 estables; en grado 4 pasa igual. La raíz triple $-1$ sale como $-0{,}999997$ (el cálculo numérico de una raíz múltiple pierde cifras) y la frontera $(1;2;2)$ da parte real $0$ (el $-0{,}0$ es ruido): ahí Routh-Hurwitz, que no calcula nada, es el más fiable. La bisección encuentra $K=6$, el valor de $a_2a_1$.

## Estabilidad por la primera aproximación y el teorema de Hartman-Grobman (enunciado)

> **Imagínalo así.** Mirar una montaña con una lupa: de cerca la ladera parece plana, y su pendiente dice si se sube o se baja. La **primera aproximación** (*linearization*) reemplaza $F$ por su plano tangente en el equilibrio. Falla cuando la pendiente es cero: entonces hay que mirar la curvatura.

Sea $\mathbf x^*$ un equilibrio, $J=DF(\mathbf x^*)$ el jacobiano y $\mathbf u=\mathbf x-\mathbf x^*$. Entonces $\mathbf u'=J\mathbf u+\mathbf r(\mathbf u)$ con $\mathbf r(\mathbf u)=F(\mathbf x^*+\mathbf u)-J\mathbf u$ y $|\mathbf r(\mathbf u)|/|\mathbf u|\to0$ cuando $\mathbf u\to0$ (es la diferenciabilidad de $F$). El equilibrio es **hiperbólico** (*hyperbolic*) si ningún valor propio de $J$ está sobre el eje imaginario.

**Teorema 12.11** (estabilidad por la primera aproximación). **(a)** Si todos los valores propios de $J$ tienen $\operatorname{Re}\lambda<0$, $\mathbf x^*$ es asintóticamente estable. **(b)** Si alguno tiene $\operatorname{Re}\lambda>0$, es inestable. **(c)** Si ninguno tiene $\operatorname{Re}\lambda>0$ pero alguno tiene $\operatorname{Re}\lambda=0$, la linealización no decide.

La parte (a) se demuestra en la sección siguiente, con la herramienta de Lyapunov. La (b) es el teorema de inestabilidad de Lyapunov, que se enuncia. La (c) se prueba con ejemplos: el laboratorio de más abajo y el centro dudoso.

**Teorema 12.12** (Hartman-Grobman (enunciado)). Si $\mathbf x^*$ es hiperbólico, existe un homeomorfismo $h$ de un entorno de $\mathbf x^*$ en un entorno de $\mathbf 0$ que lleva órbitas de $\mathbf x'=F(\mathbf x)$ en órbitas de $\mathbf u'=J\mathbf u$, conservando el sentido del tiempo.

Es de Hartman y Grobman (hacia 1959-1960): cerca de un equilibrio hiperbólico, el retrato de fase no lineal es el lineal deformado continuamente, no necesariamente de forma derivable. El desarrollo completo está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/04-linealizacion.html).

**Ejemplo 12.13** (el péndulo, abajo y arriba). Con el rozamiento $b=0{,}2$ de la galería (la ecuación [(12.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-pendulo) es el caso $b=0$, que abajo daría $\pm i$). Abajo, $-0{,}1\pm0{,}994987\,i$: parte real negativa en ambos, así que por (a) es asintóticamente estable (un foco estable). Arriba, $0{,}904988$ y $-1{,}104988$: uno positivo, por (b) es inestable (una silla). Es lo que el cap. [11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html) dibujó.

**Observación 12.14** (La galería). **Lotka-Volterra** (entró en el [cap. 11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)): $x'=x(1-y)$, $y'=y(x-1)$, con equilibrio $(1,1)$ y $J=\begin{pmatrix}0&-1\\1&0\end{pmatrix}$, valores propios $\pm i$: es un caso (c).

¿Qué pasa en el caso (c)? Mira el sistema $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$, con un término cúbico que no cambia en nada el jacobiano en el origen.

**Observación 12.15** (La galería). **El centro dudoso** (entra aquí): $x'=-y+ax(x^2+y^2)$, $y'=x+ay(x^2+y^2)$. Su jacobiano en el origen es $\begin{pmatrix}0&-1\\1&0\end{pmatrix}$ para cualquier $a$: traza $0$, determinante $1$, un centro lineal. En polares resulta $\rho'=a\rho^3$. El mismo sistema aparece en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/07-bifurcaciones-en-el-plano.html), como bifurcación de Hopf.

> **Laboratorio interactivo: Cuando la linealización no decide: en un equilibrio con valores propios imaginarios puros, mira a la linealización predecir un centro mientras el sistema real gira en espiral hacia dentro o hacia fuera según un término cúbico que mueves**
>
> Mueve el coeficiente cúbico $a$ y la distancia inicial $\rho_0$. A la izquierda, el plano de fase: la circunferencia a rayas es lo que predice la linealización y la órbita azul, lo que hace el sistema; el origen se marca según su carácter verdadero. A la derecha, la distancia $\rho(t)$ al origen. Arranca en $a=-0{,}2$ y $\rho_0=1$. Prueba $a=0$, $a=0{,}2$ y valores muy pequeños de $|a|$, y mira cuánto tarda en notarse el efecto.
>
> El sistema es x′ = −y + a x(x² + y²), y′ = x + a y(x² + y²). Con a = 0 es el giro puro. Mueve a y mira lo que la linealización no ve.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-lab-2

**Proposición 12.16** (el centro dudoso). Sea $\rho=\sqrt{x^2+y^2}$. Las soluciones con $\rho_0>0$ cumplen $\rho'=a\rho^3$, $\theta'=1$, y

$$
\rho(t)=\frac{\rho_0}{\sqrt{1-2a\rho_0^2\,t}}.\tag{12.3}
$$

Si $a<0$, $\rho\to0$ y el origen es asintóticamente estable; si $a=0$, $\rho$ es constante y el origen es estable sin ser asintótico (un centro); si $a>0$, $\rho\to\infty$ en el tiempo finito $t^*=1/(2a\rho_0^2)$ y el origen es inestable.

**Demostración · [Proposición 12.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-cd).** Con $r^2=x^2+y^2$, $2\rho\rho'=2xx'+2yy'=2\big(x(-y+axr^2)+y(x+ayr^2)\big)=2a\rho^4$, así que $\rho'=a\rho^3$. Para el ángulo, $\theta'=(xy'-yx')/\rho^2=\big(x(x+ay\rho^2)-y(-y+ax\rho^2)\big)/\rho^2=1$. Como $\big(\rho^{-2}\big)'=-2\rho^{-3}\rho'=-2a$, se tiene $\rho^{-2}=\rho_0^{-2}-2at$, que es la [(12.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-cd). Si $a<0$ el denominador crece sin cota y $\rho\to0$; $\rho(t)\le\rho_0$ da la estabilidad. Si $a=0$, $\rho=\rho_0$. Si $a>0$ el denominador se anula en $t^*$ y $\rho\to\infty$, para cualquier $\rho_0>0$ por pequeño que sea: no hay $\delta$. $\blacksquare$

∎

Con $a=-0{,}2$ y $\rho_0=1$ es $\rho(10)=1/\sqrt5=0{,}447214$ y $\rho(40)=0{,}242536$. Para $a<0$ la decaída es como $1/\sqrt{2|a|t}$, **lenta, no exponencial**: la parte (a) del teorema de la primera aproximación da cotas $e^{-\mu t}$ y aquí no las hay.

*Diagrama: **El centro dudoso.** Arriba, $a=-0{,}2$, $a=0$ y $a=0{,}2$, con la circunferencia que predice la linealización (naranja, a rayas): espiral hacia dentro, centro y espiral hacia fuera. Abajo, $\rho(t)$ desde $\rho_0=1$: baja despacio, se queda en $1$ y explota en $t=2{,}5$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-6))

Así, con valores propios imaginarios puros, la linealización es un centro y el sistema real puede ser un foco estable, un centro o un foco inestable. Hace falta una herramienta que no linealice.

## Funciones de Lyapunov

> **Imagínalo así.** Una canica en un tazón con roce: su altura baja siempre, y para saber que acabará en el fondo no hace falta calcular su trayectoria. Una **función de Lyapunov** (*Lyapunov function*) $V$ es esa altura: vale cero en el equilibrio, es positiva en otro lugar y se mide a lo largo de las órbitas.

Sea $V$ de clase $C^1$ en un entorno $U$ de $\mathbf x^*$. Es **definida positiva** (*positive definite*) si $V(\mathbf x^*)=0$ y $V(\mathbf x)>0$ para $\mathbf x\in U\setminus\{\mathbf x^*\}$. Su **derivada orbital** (*orbital derivative*) es la rapidez con que $V$ cambia a lo largo de las soluciones,

$$
\dot V(\mathbf x)=\nabla V(\mathbf x)\cdotF(\mathbf x)=\frac{d}{dt}V\big(\mathbf x(t)\big),\tag{12.4}
$$

por la regla de la cadena, y se calcula **sin resolver la ecuación**.

**Teorema 12.17** (de Lyapunov (1892)). Sea $V$ de clase $C^1$ en un entorno $U$ de $\mathbf x^*$. **(a)** Si $V$ es definida positiva y $\dot V\le0$ en $U$, $\mathbf x^*$ es estable. **(b)** Si $V$ es definida positiva y $\dot V<0$ en $U\setminus\{\mathbf x^*\}$, es asintóticamente estable. **(c)** (Inestabilidad, se enuncia.) Si $V(\mathbf x^*)=0$, $\dot V>0$ en $U\setminus\{\mathbf x^*\}$ y hay puntos arbitrariamente cerca de $\mathbf x^*$ con $V>0$, es inestable.

**Demostración · [Teorema 12.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lyapunov).** *Idea:* $V$ no puede subir, y las superficies $V=c$ pequeñas encierran al equilibrio.

*(a).* Dado $\varepsilon>0$ se reduce hasta que la bola cerrada $\bar B_\varepsilon$ esté en $U$. La esfera $|\mathbf x-\mathbf x^*|=\varepsilon$ es compacta y $V>0$ en ella; sea $m$ su mínimo, $m>0$. Por continuidad de $V$ en $\mathbf x^*$ existe $\delta\in(0,\varepsilon)$ con $V<m$ en $B_\delta$. Si $|\mathbf x_0-\mathbf x^*|<\delta$, mientras la solución esté en $\bar B_\varepsilon$, $V(\mathbf x(t))\le V(\mathbf x_0)<m$ porque $\dot V\le0$; no toca la esfera, así que no sale de $B_\varepsilon$, existe para todo $t\ge0$ (queda en un compacto, [capítulo 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)) y cumple $|\mathbf x(t)-\mathbf x^*|<\varepsilon$.

*(b).* Es estable por (a). Sea $\mathbf x_0\in B_\delta$: $V(\mathbf x(t))$ decrece y es $\ge0$, así que tiene límite $L\ge0$. Si $L>0$, existe $\eta>0$ con $V<L$ en $B_\eta$ y por tanto $|\mathbf x(t)-\mathbf x^*|\ge\eta$ siempre: la órbita vive en la corona compacta $\eta\le|\mathbf x-\mathbf x^*|\le\varepsilon$, donde $\dot V$ es continua y negativa, con máximo $-c<0$. Entonces $V(\mathbf x(t))\le V(\mathbf x_0)-ct\to-\infty$, absurdo. Luego $L=0$. Para cualquier $\eta>0$, $V$ tiene mínimo positivo en la corona y $V(\mathbf x(t))\to0$ obliga a que $\mathbf x(t)$ entre en $B_\eta$ y se quede: $\mathbf x(t)\to\mathbf x^*$. $\blacksquare$

∎

Pruébalo con siete sistemas y una $V$ para cada uno. Mira las curvas de nivel de $V$ y la zona (en naranja) donde $V$ crecería.

> **Laboratorio interactivo: Una función de Lyapunov: mira sus curvas de nivel sobre el retrato de fase y cómo las órbitas cruzan siempre hacia adentro**
>
> Elige un sistema con su $V$ y arrastra el punto inicial (o usa los deslizadores). Las curvas grises son los conjuntos de nivel de $V$ y la negra es la que pasa por tu punto; la órbita (azul) debe cruzarlas hacia adentro cuando $V$ baja. La zona naranja es donde $\dot V>0$. La lectura da el máximo y el mínimo de $\dot V$ en la ventana y qué concluye el teorema. Con el nodo estable, mueve el peso $c$ y busca cuándo la $V$ empieza a servir; con el centro dudoso, mueve $a$.
>
> Arrastra el punto inicial sobre el plano (o usa los deslizadores). Las curvas grises son los conjuntos de nivel de V; la zona naranja es donde V crecería a lo largo de las órbitas.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-lab-3

**Ejemplo 12.18** (una $V$ que decide donde la linealización calla). En $x'=-y-x^3$, $y'=x-y^3$ el jacobiano en el origen es el del centro lineal: la primera aproximación no decide. Con $V=x^2+y^2$,

$$
\dot V=2x(-y-x^3)+2y(x-y^3)=-2(x^4+y^4)<0\quad\text{si }(x,y)\ne(0,0),
$$

y el origen es **asintóticamente estable** por el [Teorema 12.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lyapunov). Desde $(1;0)$ la altura cae a $V(20)=0{,}032396$.

*Diagrama: **Una función de Lyapunov.** Izquierda: las curvas de nivel $x^2+y^2=c$ (circunferencias) con la órbita de $x'=-y-x^3$, $y'=x-y^3$ desde $(1{,}4;0)$, que las cruza siempre de afuera hacia adentro y termina en el origen (lleno, verde). Derecha: $V$ a lo largo de la órbita, que solo baja. Abajo, lo que concluye cada signo de $\dot V$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-7))

Dos ejemplos de la galería muestran los otros dos signos.

**Ejemplo 12.19** (el péndulo con rozamiento y Lotka-Volterra). **Péndulo con $b=0{,}2$:** con $V=E=\tfrac12\omega^2+1-\cos\theta$ (cero abajo), $\dot V=\omega(-\operatorname{sen}\theta-b\omega)+\operatorname{sen}\theta\,\omega=-b\omega^2\le0$: estable por (a). Como se anula en $\omega=0$, (b) no aplica; la asintótica la prueba [LaSalle](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) con el mismo $V$. **Lotka-Volterra:** $V=x-1-\ln x+y-1-\ln y$ es $\ge0$, con $0$ solo en $(1,1)$ (porque $u-1-\ln u\ge0$, con igualdad solo en $u=1$), y $\dot V=(x-1)(1-y)+(y-1)(x-1)=0$. Estable por (a); no asintótico, pues $V$ se conserva y las órbitas son sus curvas de nivel (las órbitas cerradas del cap. [11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html)).

Queda cumplir la promesa de la sección anterior: probar que los valores propios con $\operatorname{Re}\lambda<0$ bastan. Se hace con una $V$ cuadrática.

**Lema 12.20** (la ecuación de Lyapunov). Si todos los valores propios de $A$ tienen $\operatorname{Re}\lambda<0$, existe una matriz simétrica definida positiva $P$ con $A^{\mathsf T}P+PA=-I$.

**Demostración · [Lema 12.20](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lyap-eq).** Por el [Teorema 12.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lineal), $\|e^{tA}\|\le Ce^{-\mu t}$, y $P=\int_0^\infty e^{tA^{\mathsf T}}e^{tA}\,dt$ converge. Es simétrica y $\mathbf x^{\mathsf T}P\mathbf x=\int_0^\infty|e^{tA}\mathbf x|^2dt>0$ si $\mathbf x\ne0$. Además $A^{\mathsf T}P+PA=\int_0^\infty\frac{d}{dt}\big(e^{tA^{\mathsf T}}e^{tA}\big)dt=\big[e^{tA^{\mathsf T}}e^{tA}\big]_0^\infty=-I$. $\blacksquare$

∎

**Demostración · [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-primera).** *Parte (a) del [Teorema 12.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-primera).* Sea $V(\mathbf u)=\mathbf u^{\mathsf T}P\mathbf u$ con $P$ del lema aplicado a $J$: es definida positiva. Con $\mathbf u'=J\mathbf u+\mathbf r(\mathbf u)$,

$$
\dot V=\mathbf u^{\mathsf T}(J^{\mathsf T}P+PJ)\mathbf u+2\mathbf u^{\mathsf T}P\mathbf r(\mathbf u)=-|\mathbf u|^2+2\mathbf u^{\mathsf T}P\mathbf r(\mathbf u).
$$

Como $|\mathbf r(\mathbf u)|\le\epsilon|\mathbf u|$ para $|\mathbf u|$ pequeño, se elige $\epsilon=1/(4\|P\|)$ y queda $\dot V\le-|\mathbf u|^2+2\|P\|\epsilon|\mathbf u|^2=-\tfrac12|\mathbf u|^2<0$ cerca del origen. Por el [Teorema 12.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lyapunov)(b), el equilibrio es asintóticamente estable. $\blacksquare$

∎

**Ejemplo 12.21** (la $V$ del resorte). Para el resorte con $c=1$ y $\mathbf x=(y,y')$,

$$
A=\begin{pmatrix}0&1\\-4&-1\end{pmatrix},\qquad P=\frac18\begin{pmatrix}21&1\\1&5\end{pmatrix}.
$$

La función $V=\tfrac18\big(21y^2+2yy'+5y'^2\big)$ cumple $\dot V=-(y^2+y'^2)$. Lo calcula `solve_continuous_lyapunov` de `scipy.linalg`, con `A.T` y `-np.eye(2)`.

No hay receta general para hallar $V$: sirven la energía, las formas cuadráticas de la ecuación de Lyapunov o el tanteo, y el [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/08-lyapunov-y-atractores.html) dedica un capítulo a construirlas, a LaSalle y a estimar cuencas.

*Diagrama: **Decidir la estabilidad de un equilibrio.** Linealizar y mirar las raíces (calculadas o con Routh-Hurwitz): todas con $\operatorname{Re}\lambda<0$, asintóticamente estable; alguna con $\operatorname{Re}\lambda>0$, inestable; alguna sobre el eje y ninguna a la derecha, la linealización no decide y se busca una función de Lyapunov: $\dot V\le0$ da estable y $\dot V<0$, asintóticamente estable.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-8))

## Aplicaciones: el control de un péndulo y un modelo de epidemia

**El péndulo invertido con control.** Un péndulo parado es inestable. Se sostiene si un motor en el pivote aplica un torque $u$ que depende de lo que se mide: $u=-K_p'\theta-K_d'\theta'$, un controlador **PD** (*proportional-derivative*, proporcional-derivativo) con **ganancias** (*gains*) $K_p'$ en N·m/rad y $K_d'$ en N·m·s/rad. Es una **realimentación** (*feedback*): lo que sale vuelve a entrar. La ecuación $m\ell^2\theta''=mg\ell\operatorname{sen}\theta+u$, dividida por $m\ell^2$ y con el tiempo medido en $\sqrt{\ell/g}$, es

$$
\theta''=\operatorname{sen}\theta-K_p\theta-K_d\theta',\qquad K_p=\frac{K_p'}{mg\ell},\quad K_d=\frac{K_d'}{m\ell\sqrt{g\ell}}.\tag{12.5}
$$

**Observación 12.22** (La galería). **El péndulo invertido con control** (entra aquí): $\theta''=\operatorname{sen}\theta-K_p\theta-K_d\theta'$ con $g/\ell=1$. El equilibrio $\theta=0$ es el de arriba, que sin control ($K_p=K_d=0$) es la silla de la ecuación [(12.1)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-pendulo).

La linealización en $\theta=0$ es $\theta''=(1-K_p)\theta-K_d\theta'$, de polinomio característico $\lambda^2+K_d\lambda+(K_p-1)$. Por el [Teorema 12.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-rh2) hay estabilidad asintótica si y solo si $K_d>0$ y $K_p>1$: **el péndulo se sostiene si la ganancia proporcional vence a la gravedad ($K_p>1$) y hay amortiguamiento ($K_d>0$)**. Con $K_p<1$ queda una raíz positiva (el control es demasiado débil), con $K_d<0$ el «amortiguador» inyecta energía, y en la frontera hay un valor propio sobre el eje imaginario.

> **Laboratorio interactivo: El péndulo invertido: mueve la ganancia del controlador y mira los valores propios cruzar el eje imaginario mientras el péndulo se sostiene o se cae**
>
> Mueve $K_p$ y $K_d$ (o arrastra el punto en el plano de ganancias). Arriba, las raíces de $\lambda^2+K_d\lambda+(K_p-1)$ y la región estable; abajo, el péndulo y $\theta(t)$ del modelo no lineal (verde) contra la linealización (naranja, a rayas). «Reproducir» lo anima y el deslizador de tiempo lo recorre. Arranca en $K_p=2$, $K_d=1$ con $\theta(0)=0{,}3$: raíces $-0{,}5\pm0{,}866025\,i$. Baja $K_d$ por debajo de $0$ y luego $K_p$ por debajo de $1$, y mira qué raíz cruza qué eje.
>
> El modelo es θ″ = sen θ − Kₚθ − K_dθ′ (tiempo medido en unidades de √(ℓ/g)). Cruza el eje imaginario con K_d (de positivo a negativo) o con Kₚ (por debajo de 1) y mira el péndulo.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-lab-4

Con $K_p=2$, $K_d=1$ y $\theta(0)=0{,}3$, el modelo no lineal tiene $\theta(6)=-0{,}000431$: se sostiene. Con $K_d=0$ y $K_p>1$ las raíces son $\pm i\sqrt{K_p-1}$ y la linealización no decide; el sistema es conservativo (energía $\tfrac12\theta'^2+\tfrac12K_p\theta^2+\cos\theta$) y oscila sin apagarse: un centro de verdad. Con $K_p=0{,}5$ y $K_d=1$ las raíces son $0{,}366025$ y $-1{,}366025$ y el péndulo se aleja de la vertical hasta $\theta=1{,}8955$, otro equilibrio ($\operatorname{sen}\theta=K_p\theta$). Con $K_p>1$ y $K_d>0$, $V=\tfrac12\theta'^2+\tfrac12K_p\theta^2+\cos\theta-1$ cumple $\dot V=-K_d\theta'^2\le0$ y, con LaSalle, todo tiende al origen.

*Diagrama: **Las ganancias y el péndulo.** Izquierda: el plano $(K_p,K_d)$ con la región estable ($K_p>1$, $K_d>0$). A $(2;1)$ dentro, B $(2;0)$ sobre la frontera, C $(0{,}5;1)$ y D $(2;-0{,}5)$ fuera. Derecha: $\theta(t)$ desde $0{,}3$: A se apaga, B oscila sin apagarse, C se inclina hasta $1{,}8955$ y D crece hasta caerse.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-9))

**La epidemia SIR.** En una población de tamaño fijo, cada persona está **susceptible** (*susceptible*, $S$), **infectada** (*infectious*, $I$) o **recuperada** (*recovered*, $R$), en fracciones con $S+I+R=1$. El **modelo SIR** (*susceptible-infected-recovered*; Kermack y McKendrick, 1927) supone que los contagios son proporcionales a los encuentros entre susceptibles e infectados, $\beta SI$ por día, y que un infectado se recupera con la tasa $\gamma$:

$$
S'=-\beta SI,\qquad I'=\beta SI-\gamma I,\qquad R'=\gamma I.\tag{12.6}
$$

**Observación 12.23** (La galería). **SIR** (entra aquí; continúa la epidemia SI, *susceptible-infected*, del [cap. 3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html): $N=200$, $\beta=0{,}5$ por día, y los infectados ahora se recuperan). El **número básico de reproducción** (*basic reproduction number*) es $R_0=\beta/\gamma$: a cuántos contagia un infectado en una población toda susceptible. Aquí se fija $\beta=0{,}5$ y se mueve $R_0$, con $R_0=1{,}5;\ 2;\ 2{,}5;\ 3$.

Un infectado contagia a ritmo $\beta$ durante $1/\gamma$ días: $R_0=\beta/\gamma$. Cada punto $(S^*,0)$ es un equilibrio: sin infectados, nada cambia. La pregunta de estabilidad es: si aparece un infectado en una población sana ($S\approx1$), ¿se apaga o prende?

**Teorema 12.24** (el umbral de la epidemia). Sea $S(0)=S_0$, $I(0)=I_0>0$ en el SIR. **(a)** Si $R_0S_0\le1$, $I$ decrece y tiende a $0$: no hay epidemia. Si $R_0<1$, para todo estado inicial, $I(t)\le I_0e^{-\gamma(1-R_0)t}$. **(b)** Si $R_0S_0>1$, $I$ crece mientras $S>1/R_0$, alcanza un máximo cuando $S=1/R_0$ y luego decrece. **(c)** Si $R_0>1$, el equilibrio sin enfermos $(1,0)$ es inestable: con $S_0\to1$ e $I_0\to0$, el valor máximo de $I$ no tiende a $0$; es $1-(1+\ln R_0)/R_0$.

**Demostración · [Teorema 12.24](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-umbral).** *Idea:* $I'/I=\gamma(R_0S-1)$ solo depende de $S$, y $S$ solo baja.

De las ecuaciones, $I'=\gamma I\,(R_0S-1)$ y $S'=-\beta SI\le0$, así que $S$ decrece. *(a)* Si $R_0S_0\le1$, para $t>0$ es $R_0S<1$ y $I'<0$; $I$ decrece, así que tiene límite $L\ge0$. Si $L>0$, $S'\le-\beta LS$ lleva $S$ a $0$, y entonces $I'\le-\tfrac12\gamma I$ para $t$ grande, contra $I\to L>0$: luego $I\to0$. Si $R_0<1$ y $S\le1$, $I'\le\gamma(R_0-1)I$ y $I(t)\le I_0e^{-\gamma(1-R_0)t}$: es la linealización de $I$ en $(1,0)$, de valor propio $\beta-\gamma=\gamma(R_0-1)<0$. *(b)* Si $R_0S_0>1$ al principio $I'>0$ y crece, mientras $S$ baja hasta cruzar $1/R_0$, donde $I'$ cambia de signo; después, $I'<0$. *(c)* De $dI/dS=-1+1/(R_0S)$ se obtiene la cantidad conservada $I+S-\tfrac1{R_0}\ln S=\text{constante}$. Si $S_0\to1$ e $I_0\to0$, en el máximo $S=1/R_0$ y $I_{\max}=1-\tfrac1{R_0}+\tfrac1{R_0}\ln\tfrac1{R_0}=1-\frac{1+\ln R_0}{R_0}>0$, que no tiende a $0$: arbitrariamente cerca de $(1,0)$ hay órbitas que llegan lejos. No hay $\delta$. $\blacksquare$

∎

La condición $R_0>1$ es el criterio de los valores propios aplicado a $I$: el valor propio $\beta-\gamma=\gamma(R_0-1)$ es positivo si y solo si $R_0>1$. Todos los equilibrios $(S^*,0)$ con $S^*<1/R_0$ son estables, y todos los de $S^*>1/R_0$, inestables.

*Diagrama: **El SIR con $R_0=2$** ($\beta=0{,}5$, $\gamma=0{,}25$). Izquierda: $S$, $I$ (multiplicada por 3 para verla) y $R$ contra los días; $I$ tiene su pico $0{,}155933$ (con $I_0=1/200$) hacia el día 20. Derecha: el plano $(S,I)$: las órbitas suben hasta la recta $S=1/R_0=0{,}5$ y bajan al eje. Sobre el eje, $S>0{,}5$ inestable (hueco, naranja) y $S<0{,}5$ estable (lleno, verde).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-diagrama-10))

Con $S_0=1$ e $I_0\to0$, la cantidad conservada da el **tamaño final** (*final size*) $z=1-S_\infty$ como solución de $1-z=e^{-R_0z}$, y la fracción que hace falta inmunizar para que no haya epidemia, la **inmunidad de rebaño** (*herd immunity*), es $1-1/R_0$:

| $R_0$ | pico de $I$ (con $I_0\to0$) | tamaño final | inmunidad de rebaño |
|---|---|---|---|
| 1,5 | 0,063023 | 0,582812 | 0,3333 |
| 2 | 0,153426 | 0,796812 | 0,5000 |
| 2,5 | 0,233484 | 0,892645 | 0,6000 |
| 3 | 0,300463 | 0,940480 | 0,6667 |

Hasta aquí todo es determinista, pero un infectado puede recuperarse antes de contagiar a nadie. ¿Qué pasa entonces con el equilibrio «inestable»?

> **Laboratorio interactivo: Una epidemia SIR con semilla: simula contagios y recuperaciones al azar, repite con varias semillas y mira cuándo el equilibrio sin enfermos es estable según R₀**
>
> Un pueblo de 200 personas con un solo infectado, $\beta=0{,}5$ por día y $\gamma=\beta/R_0$. Mueve $R_0$ y pulsa «Una simulación más» o «Cincuenta más» (semilla $2026$; «Otra semilla» cambia la tirada). Arriba, los infectados contra los días con la curva del modelo determinista; abajo, el histograma de la fracción final contagiada. La lectura da el valor propio $\beta-\gamma$ y cuántas simulaciones se apagaron enseguida. Prueba $R_0=0{,}5$, $1{,}5$, $2$, $2{,}5$ y $3$.
>
> Cada simulación tira los dados persona por persona con las reglas del SIR: β = 0,5 por día fijo y γ = β/R₀. Arriba, los infectados contra los días; abajo, qué fracción del pueblo terminó contagiada.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#12-lab-5

Con la semilla $2026$ y $251$ simulaciones (la inicial y cinco «Cincuenta más») y $R_0=2$, se apagan enseguida $123$ ($49{,}0\,\%$): casi la mitad, que es $1/R_0=50\,\%$, el valor que da la teoría de ramificación (no se demuestra aquí). Las $128$ restantes contagian en promedio el $78{,}79\,\%$ contra el $79{,}68\,\%$ del modelo. Con $R_0=1{,}5$ se apagan $176$ de $251$ y con $R_0=3$, $83$; con $R_0=0{,}5$, ninguna despega. **El equilibrio sin enfermos es inestable si $R_0>1$, pero con un solo contagio inicial la epidemia puede no prender**; el modelo determinista describe lo que ocurre cuando prende (más en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html)).

> **En la práctica.** **De los polinomios a los programas.** Routh-Hurwitz y los valores propios sirven para diseñar controladores: un **PID** (*proportional-integral-derivative*, proporcional-integral-derivativo) suma una ganancia integral al PD de este capítulo, y se ajusta mirando dónde caen los polos (*poles*, las raíces del polinomio característico) del lazo cerrado (*closed loop*), algo que analiza `python-control`. Los vehículos de dos ruedas que se equilibran solos son péndulos invertidos con más sensores. En epidemiología, $R_0$ y $1-1/R_0$ son las cifras que se publican. `numpy.linalg.eigvals` da los valores propios y `solve_continuous_lyapunov` de SciPy, la ecuación de Lyapunov.

## Ejercicios

**Ejercicio 12.1** ★☆☆. Decide la estabilidad del origen en $\mathbf x'=A\mathbf x$ para (a) $A=\begin{pmatrix}-1&2\\-2&-1\end{pmatrix}$, (b) $A=\begin{pmatrix}0&1\\-4&0\end{pmatrix}$, (c) $A=\begin{pmatrix}0&1\\0&0\end{pmatrix}$.

**Pista.** Calcula los valores propios y recuerda mirar los de parte real cero con cuidado.

**Solución.** (a) $\lambda=-1\pm2i$: asintóticamente estable (foco). (b) $\lambda^2+4=0$, $\lambda=\pm2i$, simples: estable, no asintótico (centro). (c) $\lambda=0$ doble con un bloque de Jordan ($A\ne0$): inestable, pues $\mathbf x=(x_0+ty_0,y_0)$ crece si $y_0\ne0$.

**Ejercicio 12.2** ★☆☆. Los dos tanques de la galería tienen $A=\begin{pmatrix}-0{,}06&0{,}02\\0{,}06&-0{,}06\end{pmatrix}$. Decide su estabilidad con la traza y el determinante, y di por qué la sal no oscila.

**Pista.** $\operatorname{tr}^2-4\det$ dice si los valores propios son reales.

**Solución.** $\operatorname{tr}A=-0{,}12<0$ y $\det A=0{,}0036-0{,}0012=0{,}0024>0$: asintóticamente estable. $\operatorname{tr}^2-4\det=0{,}0144-0{,}0096=0{,}0048>0$: los valores propios son reales, $-0{,}025359$ y $-0{,}094641$; un nodo, sin oscilación.

**Ejercicio 12.3** ★☆☆. ¿Para qué valores de $K$ es estable $\lambda^3+4\lambda^2+5\lambda+K$? ¿Qué raíces tiene en el valor crítico?

**Pista.** Usa $a_2=4$, $a_1=5$, $a_0=K$ en la [(12.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-rh3).

**Solución.** $K>0$ y $4\cdot5>K$: estable si y solo si $0<K<20$. Con $K=20$, $p=(\lambda+4)(\lambda^2+5)$: raíces $-4$ y $\pm i\sqrt5=\pm2{,}236068\,i$.

**Ejercicio 12.4** ★★☆. Prueba que el origen de $x'=-x^3+2y$, $y'=-x-y^3$ es asintóticamente estable con $V=x^2+2y^2$, y que la linealización no lo decide.

**Pista.** En $\dot V$ los términos mixtos $xy$ se cancelan: los pesos $2$ de $V$ están puestos para eso.

**Solución.** $\dot V=2x(-x^3+2y)+4y(-x-y^3)=-2x^4-4y^4+4xy-4xy=-2x^4-4y^4<0$ fuera del origen: asintóticamente estable por el [Teorema 12.17](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lyapunov)(b). El jacobiano en el origen es $\begin{pmatrix}0&2\\-1&0\end{pmatrix}$, con valores propios $\pm i\sqrt2$: caso (c), no decide.

**Ejercicio 12.5** ★★☆. Muestra que $V=x-1-\ln x+y-1-\ln y$ se conserva en Lotka-Volterra ($x'=x(1-y)$, $y'=y(x-1)$) y concluye que $(1,1)$ es estable pero no asintóticamente estable.

**Pista.** Para el segundo punto, ¿puede una órbita con $V=V_0>0$ acercarse a un punto donde $V=0$?

**Solución.** $\dot V=(1-1/x)\,x(1-y)+(1-1/y)\,y(x-1)=(x-1)(1-y)+(y-1)(x-1)=0$. $V$ es definida positiva en $(1,1)$ ($u-1-\ln u\ge0$ con igualdad solo en $u=1$) y $\dot V=0\le0$: estable. Si fuera asintóticamente estable, una órbita desde $V_0>0$ tendería a $(1,1)$, y $V(\mathbf x(t))\to0\ne V_0$, que contradice que $V$ es constante.

**Ejercicio 12.6** ★★☆. En el SIR con $R_0=2{,}5$ y $S_0\approx1$, calcula la inmunidad de rebaño y el pico de $I$.

**Pista.** El pico ocurre en $S=1/R_0$; usa la cantidad conservada.

**Solución.** $1-1/R_0=0{,}6$. En el pico $S=0{,}4$: $I_{\max}=1-0{,}4+0{,}4\ln0{,}4=0{,}6-0{,}366516=0{,}233484$ (la fila de la tabla).

**Ejercicio 12.7** ★★★. Demuestra que el origen de $\mathbf x'=A\mathbf x$ ($A$ real $2\times2$) es asintóticamente estable si y solo si $\operatorname{tr}A<0$ y $\det A>0$.

**Pista.** El polinomio característico es $\lambda^2-(\operatorname{tr}A)\lambda+\det A$.

**Solución.** Por el [Teorema 12.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lineal)(a), es asintóticamente estable si y solo si las raíces de $\lambda^2-(\operatorname{tr}A)\lambda+\det A$ tienen $\operatorname{Re}\lambda<0$. Por el [Teorema 12.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-rh2) con $a_1=-\operatorname{tr}A$ y $a_0=\det A$, esto ocurre si y solo si $-\operatorname{tr}A>0$ y $\det A>0$.

**Ejercicio 12.8** ★★★. Si $a_2a_1=a_0$ con $a_2,a_1>0$, demuestra que $\lambda^3+a_2\lambda^2+a_1\lambda+a_0$ es el polinomio característico de una matriz $A$ para la cual el origen de $\mathbf x'=A\mathbf x$ es estable pero no asintóticamente estable.

**Pista.** Factoriza como $(\lambda+a_2)(\lambda^2+a_1)$ y aplica el [Teorema 12.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#ed12-lineal)(b).

**Solución.** $(\lambda+a_2)(\lambda^2+a_1)=\lambda^3+a_2\lambda^2+a_1\lambda+a_2a_1$. Las raíces $-a_2$ y $\pm i\sqrt{a_1}$ son simples, así que los valores propios de parte real nula son semisimples y las demás tienen $\operatorname{Re}\lambda<0$: estable por (b), y no asintóticamente por (a), pues hay valores propios sobre el eje. Una matriz compañera tiene ese polinomio característico.

**Ejercicio 12.9** ★★★. En el centro dudoso con $a=-0{,}1$ y $\rho_0=1$, ¿cuánto tarda $\rho$ en bajar a $0{,}1$? Compáralo con lo que tardaría un decaimiento exponencial $\rho=e^{-t}$.

**Pista.** Despeja $t$ de la [(12.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html#eq:ed12-cd).

**Solución.** $0{,}1=1/\sqrt{1+0{,}2t}$ da $1+0{,}2t=100$ y $t=495$. Un decaimiento $e^{-t}$ llegaría a $0{,}1$ en $\ln10=2{,}302585$. Es la diferencia entre «asintóticamente estable» y «exponencialmente estable»: la linealización solo garantiza la segunda.

## Con la IA

### Prompt para la IA: Ponme a prueba: Routh-Hurwitz

```
Dame un polinomio de grado 2 o 3 con un parámetro $K$. Yo diré para qué $K$ es estable según Routh-Hurwitz. Señala mi primer error sin darme el intervalo completo.
```

### Prompt para la IA: Revisa mi función de Lyapunov

```
Dame un sistema plano con un equilibrio dudoso (valores propios imaginarios puros). Yo propondré una $V$, calcularé $\dot V$ y diré qué concluye el teorema. Señala mi primer error sin darme una mejor $V$.
```

## La idea clave

La estabilidad se decide sin resolver: los valores propios de la linealización dicen casi todo, Routh-Hurwitz lo lee en los coeficientes sin calcular raíces, y una función de Lyapunov, una altura que solo baja, lo prueba donde la linealización calla. **Un equilibrio es estable si todos los valores propios tienen parte real negativa; Lyapunov lo prueba sin linealizar.**

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre estable y asintóticamente estable?**
  Respuesta: En el estable la perturbación no se escapa de un entorno; en el asintóticamente estable, además, vuelve al equilibrio.
- **¿Cuándo es estable $\mathbf x'=A\mathbf x$ si algún valor propio tiene $\operatorname{Re}\lambda=0$?**
  Respuesta: Si es semisimple (sin bloque de Jordan) y los demás tienen $\operatorname{Re}\lambda<0$; no asintóticamente.
- **¿Qué condiciones pide Routh-Hurwitz de grado 3?**
  Respuesta: $a_2>0$, $a_0>0$ y $a_2a_1>a_0$.
- **¿Por qué no basta la linealización con valores propios imaginarios puros?**
  Respuesta: Los términos de orden superior deciden: en $\rho'=a\rho^3$, el signo de $a$.
- **¿Qué calcula la derivada orbital $\dot V$ y por qué no hace falta resolver la ecuación?**
  Respuesta: La rapidez con que cambia $V$ a lo largo de las soluciones; es $\nabla V\cdotF$, un producto punto.
- **¿Qué fija el umbral de una epidemia SIR?**
  Respuesta: $R_0=\beta/\gamma$: el equilibrio sin enfermos es inestable si $R_0>1$ y estable si $R_0<1$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el criterio de Nyquist y cómo decide la estabilidad de un lazo realimentado con la respuesta en frecuencia?
   Pista: busca «Nyquist stability criterion».
2. ¿Qué es la estabilidad BIBO (entrada acotada, salida acotada) y cómo se relaciona con los polos de la función de transferencia?
   Pista: busca «BIBO stability transfer function poles».
3. ¿Qué es un exponente de Lyapunov y cómo mide la sensibilidad a las condiciones iniciales?
   Pista: busca «Lyapunov exponent».
4. ¿Cómo se calcula $R_0$ en un modelo con más de dos compartimentos, como el SEIR (*susceptible-exposed-infectious-recovered*), con la matriz de la siguiente generación?
   Pista: busca «next-generation matrix R0».

## Para saber más

### Para saber más

- [Routh-Hurwitz stability criterion](https://en.wikipedia.org/wiki/Routh%E2%80%93Hurwitz_stability_criterion) · la tabla de Routh y los menores de Hurwitz, en inglés
- [Lyapunov stability](https://en.wikipedia.org/wiki/Lyapunov_stability) · las definiciones, los teoremas y las funciones de Lyapunov, en inglés
- [Hartman-Grobman theorem](https://en.wikipedia.org/wiki/Hartman%E2%80%93Grobman_theorem) · el enunciado y la hipótesis de hiperbolicidad, en inglés
- [Inverted pendulum](https://en.wikipedia.org/wiki/Inverted_pendulum) · el péndulo invertido y su control, en inglés
- [Compartmental models in epidemiology](https://en.wikipedia.org/wiki/Compartmental_models_in_epidemiology) · el SIR y sus variantes con R_0, en inglés
- [Basic reproduction number](https://en.wikipedia.org/wiki/Basic_reproduction_number) · qué es R_0 y cómo se estima, en inglés
- [solve_continuous_lyapunov](https://docs.scipy.org/doc/scipy/reference/generated/scipy.linalg.solve_continuous_lyapunov.html) · la ecuación de Lyapunov continua, en inglés
- [python-control](https://python-control.readthedocs.io/) · polos, ganancias y funciones de transferencia en Python, en inglés
