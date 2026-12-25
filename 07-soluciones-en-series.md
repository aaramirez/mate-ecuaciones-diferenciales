---
titulo: "Soluciones en series alrededor de un punto ordinario"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
