---
titulo: "Sistemas lineales y la exponencial de una matriz"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
