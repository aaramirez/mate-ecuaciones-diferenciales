---
titulo: "Coeficientes constantes y oscilaciones"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
