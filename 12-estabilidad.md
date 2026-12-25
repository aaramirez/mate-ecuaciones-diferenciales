---
titulo: "Introducción a la teoría de la estabilidad"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
