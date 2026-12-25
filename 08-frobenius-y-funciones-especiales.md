---
titulo: "Puntos singulares regulares: Frobenius, Bessel y la hipergeométrica"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
