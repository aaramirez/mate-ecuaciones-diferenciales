---
titulo: "Métodos de solución de primer orden"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
