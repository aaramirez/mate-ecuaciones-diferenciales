---
titulo: "Qué es una ecuación diferencial"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
