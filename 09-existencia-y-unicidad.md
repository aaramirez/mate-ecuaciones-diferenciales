---
titulo: "Existencia y unicidad de soluciones"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
