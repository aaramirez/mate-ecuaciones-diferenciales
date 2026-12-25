---
titulo: "La transformada de Laplace"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
