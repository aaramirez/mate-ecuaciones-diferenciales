---
titulo: "El plano de fase"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/11-plano-de-fase.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
