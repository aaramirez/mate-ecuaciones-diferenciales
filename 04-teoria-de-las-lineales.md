---
titulo: "La teoría de las ecuaciones lineales de orden n"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La teoría de las ecuaciones lineales de orden n

*Un resorte que oscila tiene dos soluciones básicas, y cualquier mezcla de ellas sigue siendo solución. Este capítulo explica por qué: la linealidad convierte el conjunto de soluciones en un espacio vectorial cuya dimensión es exactamente el orden de la ecuación. El wronskiano decide cuándo n soluciones forman una base, la fórmula de Abel lo calcula sin resolver nada y, si se conoce una solución, la segunda sale de una integral.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html.

El material de Matemática está en proceso de curado: puede tener errores.

Un resorte horizontal sujeta una masa de $m=1$ kg. Sea $y(t)$ el desplazamiento de la masa, en metros, medido desde su posición de reposo (positivo hacia la derecha). Si el resorte se estira o se comprime, tira de la masa de vuelta con una fuerza proporcional al desplazamiento, $-ky$: es la **ley de Hooke** (*Hooke's law*), con la fuerza en newtons (N) y la constante $k$ del resorte en N/m. La segunda ley de Newton dice que masa por aceleración es igual a la fuerza, $m\,y''=-ky$, con la aceleración $y''$ en m/s². Con $k=4$ N/m queda

$$
y''+4y=0.\tag{4.1}
$$

**Observación 4.1** (La galería). **El resorte** $y''+cy'+4y=F_0\cos\omega t$ ($m=1$ kg, $k=4$ N/m) entra por completo en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), con rozamiento y fuerza externa. Aquí se usa por adelantado sin ninguno de los dos: $y''+4y=0$.

Se comprueba derivando que $y=\cos 2t$ y $y=\operatorname{sen}2t$ son soluciones: $(\cos2t)''=-4\cos2t$ y $(\operatorname{sen}2t)''=-4\operatorname{sen}2t$. Pero también lo es su suma, $\cos 2t+\operatorname{sen}2t$, y cualquier múltiplo de ella. Y basta decir dónde está la masa y con qué velocidad se la suelta, $y(0)=1$ y $y'(0)=2$, para que quede fijada una sola solución, $y=\cos2t+\operatorname{sen}2t$.

*Diagrama: **El resorte y sus soluciones.** A la izquierda, la masa unida a la pared, el desplazamiento $y$ y la ecuación que resulta. A la derecha, $\cos 2t$ (fina), $\operatorname{sen}2t$ (fina, a guiones) y su suma (gruesa): las tres son soluciones. La leyenda de dibujo del curso está en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html): la solución principal va gruesa y las otras de la familia, finas.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-1))

Nada de esto es una casualidad del resorte. Pasa con **toda** ecuación lineal. El capítulo responde tres preguntas: ¿cuántas soluciones independientes hacen falta para tenerlas todas?, ¿cómo se reconoce una lista completa sin comparar con todas las demás? y, si ya se conoce una, ¿cómo se halla la que falta? Se supone la independencia lineal y las bases de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/06-independencia-lineal.html) y su [dimensión](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html). Desde aquí la variable independiente se escribe $x$: la teoría vale igual con cualquier letra.

## Ecuaciones lineales homogéneas y no homogéneas

> **Imagínalo así.** Una mesa de mezclas de un estudio de sonido. Si subes un canal al doble, su sonido sale al doble; si abres dos canales, lo que sale es la suma de lo que daría cada uno por separado. Una máquina así es **lineal**: la salida de una suma es la suma de las salidas, y la de un múltiplo es el múltiplo. Derivar se comporta igual, y por eso una ecuación hecha solo de derivadas sumadas y multiplicadas por funciones de $x$ hereda esa propiedad.

**Definición 4.2** (ecuación lineal de orden n). Sea $I$ un intervalo. Una **ecuación diferencial lineal de orden n** (*linear differential equation of order n*) en **forma normal** (*normal form*) es

$$
L[y]=y^{(n)}+p_1(x)\,y^{(n-1)}+\dots+p_{n-1}(x)\,y'+p_n(x)\,y=g(x),\tag{4.2}
$$

con $p_1,\dots,p_n$ y $g$ continuas en $I$. $L$ es el **operador** (*operator*, la regla que lleva una función $y$ a $L[y]$). La ecuación es **homogénea** (*homogeneous*) si $g\equiv0$ y **no homogénea** (*nonhomogeneous*) si no; $g$ es el **término independiente** (*forcing term*).

Si la ecuación viene con un coeficiente $a_0(x)$ delante de $y^{(n)}$, se divide entre $a_0$ en cada intervalo donde no se anula: eso es pasar a la forma normal. «Lineal» se dice de $y$ y sus derivadas, no de $x$: los coeficientes pueden ser tan complicados como se quiera.

**Ejemplo 4.3** (cuáles son lineales). $y''+x^2y=\operatorname{sen}x$ es lineal, de orden 2 y no homogénea ($p_1=0$, $p_2=x^2$, $g=\operatorname{sen}x$): que aparezca $x^2$ no importa, importa cómo entra $y$. $y'''-y=0$ es lineal y homogénea de orden 3. En $x^2y''-3xy'+4y=0$ la forma normal es $y''-\tfrac3xy'+\tfrac4{x^2}y=0$, con coeficientes continuos en $(0,\infty)$ y en $(-\infty,0)$, pero no en un intervalo que contenga al $0$. En cambio $yy'=1$, $y'=y^2$ y el péndulo $y''+\operatorname{sen}y=0$ **no** son lineales: $y$ aparece multiplicada por $y'$, elevada al cuadrado o dentro de un seno.

**Proposición 4.4** (el operador L es lineal). Si $y$ y $z$ tienen $n$ derivadas en $I$ y $\alpha,\beta$ son constantes, entonces $L[\alpha y+\beta z]=\alpha L[y]+\beta L[z]$.

**Demostración · [Proposición 4.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-operador).** La derivada de orden $k$ es lineal: $(\alpha y+\beta z)^{(k)}=\alpha y^{(k)}+\beta z^{(k)}$. Multiplicar por $p_k(x)$ también respeta sumas y múltiplos. Sumando los $n+1$ términos de $L$ (con $p_0=1$) queda $\alpha L[y]+\beta L[z]$. $\blacksquare$

∎

La función $y\equiv0$ siempre resuelve la homogénea, así que el conjunto de sus soluciones nunca está vacío. Lo que hace de él algo más que un conjunto es la siguiente sección.

## El principio de superposición

**Teorema 4.5** (principio de superposición). El **principio de superposición** (*superposition principle*) dice: (a) Si $y_1,\dots,y_m$ resuelven la homogénea $L[y]=0$ en $I$ y $c_1,\dots,c_m$ son constantes, la combinación $c_1y_1+\dots+c_my_m$ también la resuelve. (b) Si $L[u]=g_1$ y $L[v]=g_2$, entonces $L[\alpha u+\beta v]=\alpha g_1+\beta g_2$. (c) En particular, la diferencia de dos soluciones de $L[y]=g$ resuelve la homogénea $L[y]=0$.

**Demostración · [Teorema 4.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-superposicion).** (b) es la [Proposición 4.4](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-operador) con $L[u]=g_1$ y $L[v]=g_2$. (a) es (b) con $g_1=\dots=0$, aplicada de a dos funciones y repetida. (c) es (b) con $g_1=g_2=g$, $\alpha=1$, $\beta=-1$: $L[u-v]=g-g=0$. $\blacksquare$

∎

Dicho en lenguaje de [Álgebra lineal](https://aaramirez.github.io/mate-algebra-lineal/07-bases-y-dimension.html): las soluciones de una homogénea forman un **subespacio vectorial** (*vector subspace*) del espacio de las funciones con $n$ derivadas. Contiene a la función cero y es cerrado bajo sumas y múltiplos. Esa frase organiza todo el capítulo.

La propiedad es exclusiva de las lineales. Para $y'=y$, tanto $e^x$ como $2e^x$ son soluciones. Para $y'=y^2$, la función $y_1=1/(1-x)$ es solución, pero su doble $2y_1$ no: en el punto $(0,2)$ la curva sube con pendiente $2$ y la ecuación pide $y^2=4$. Y en una **no homogénea** la suma de soluciones tampoco lo es: $y_1=2$ y $y_2=2-2\cos2x$ resuelven $y''+4y=8$, pero $y_1+y_2$ da $y''+4y=16$.

*Diagrama: **Superposición: sí y no.** Izquierda, $y'=y$ (lineal): $e^x$ y su doble siguen el campo de direcciones. Derecha, $y'=y^2$ (no lineal): $1/(1-x)$ lo sigue, pero $2/(1-x)$ (a guiones) no; el trazo negro es la dirección de esa curva en $(0,2)$ y el campo pide otra, más empinada.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-2))

> **Laboratorio interactivo: Superposición: combina dos soluciones con coeficientes que arrastras y mira que siguen siendo solución**
>
> Elige una ecuación y mueve $c_1$ y $c_2$. La página resuelve la ecuación dos veces, con datos $(1,0)$ y $(0,1)$ en un punto $x_0$, dibuja $c_1y_1+c_2y_2$ y la sustituye en la ecuación: el residuo es lo que sobra al calcular $y''+py'+qy-g$. Arranca con el resorte de la galería y $c_1=1$, $c_2=2$ (la solución $\cos2x+\operatorname{sen}2x$ de arriba). Después elige $g=8$: ya no basta cualquier pareja de coeficientes. Busca cuáles sí sirven.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-1

Con $g=0$, todas las parejas $(c_1,c_2)$ dan solución, en las siete ecuaciones. Con $g\ne0$, el residuo crece con $\lvert c_1+c_2-1\rvert$: cada $y_i$ cumple $L[y_i]=g$, así que $L[c_1y_1+c_2y_2]=(c_1+c_2)g$, que es $g$ solo si $c_1+c_2=1$. Es el inciso (b) del teorema, visto en pantalla.

## Independencia lineal de funciones en un intervalo y el wronskiano

La superposición fabrica muchas soluciones a partir de pocas. Falta saber cuántas pocas bastan, y para eso hay que dar sentido a «ninguna sobra».

**Definición 4.6** (independencia lineal de funciones). Las funciones $f_1,\dots,f_n$ definidas en $I$ son **linealmente independientes** (*linearly independent*) en $I$ si la única combinación $c_1f_1+\dots+c_nf_n$ que vale cero **en todos los puntos** de $I$ es la que tiene $c_1=\dots=c_n=0$. Si alguna combinación con algún $c_j\neq0$ es la función cero en todo $I$, son **linealmente dependientes** (*linearly dependent*).

Dos funciones son dependientes exactamente cuando una es múltiplo de la otra, o una de ellas es la función cero. El intervalo importa: la misma lista puede ser dependiente en un intervalo e independiente en otro. Ejemplos: $\operatorname{sen}^2x$, $\cos^2x$ y $1$ son dependientes en cualquier intervalo, porque $\operatorname{sen}^2x+\cos^2x-1\equiv0$. En cambio $1,x,x^2$ son independientes: un polinomio $c_0+c_1x+c_2x^2$ de grado a lo sumo 2 con infinitos ceros, uno por cada punto de $I$, tiene que ser el polinomio cero.

Comprobar una definición con «para todo $x$» es incómodo. El wronskiano da una prueba con un solo punto.

**Definición 4.7** (wronskiano). Si $f_1,\dots,f_n$ tienen $n-1$ derivadas en $I$, su **wronskiano** (*Wronskian*) es el determinante

$$
W(f_1,\dots,f_n)(x)=\begin{vmatrix} f_1 & f_2 & \cdots & f_n\\ f_1' & f_2' & \cdots & f_n'\\ \vdots & \vdots & & \vdots\\ f_1^{(n-1)} & f_2^{(n-1)} & \cdots & f_n^{(n-1)}\end{vmatrix}.\tag{4.3}
$$

Para $n=2$, $W(f,g)=fg'-f'g$. Lleva el nombre de Józef Hoene-Wroński, que estudió estos determinantes hacia 1812.

Antes de ver qué dice el wronskiano de unos pares concretos, conviene apostar con lo que ya se sabe. Este laboratorio no revela nada hasta que respondes.

> **Laboratorio interactivo: ¿Independientes? Elige un par de funciones, apuesta dos cosas y compara con el wronskiano**
>
> Elige un par y un intervalo $I$. Primero responde: (1) ¿son linealmente independientes en $I$? (2) ¿podrían ser dos soluciones independientes de una misma ecuación $y''+p(x)y'+q(x)y=0$ con $p$ y $q$ continuas en $I$? Después pulsa «Comprobar»: la página dibuja $W$, busca sus ceros y corrige. La segunda pregunta no se responde con lo visto hasta aquí; las dos secciones que siguen explican por qué. Prueba el mismo par con los dos intervalos: a veces la respuesta cambia.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-2

La prueba de independencia con un punto es el siguiente teorema.

**Teorema 4.8** (wronskiano distinto de cero implica independencia). Si $f_1,\dots,f_n$ tienen $n-1$ derivadas en $I$ y $W(f_1,\dots,f_n)(x_0)\neq0$ para algún $x_0\in I$, entonces son linealmente independientes en $I$.

**Demostración · [Teorema 4.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-indep).** *Idea:* una combinación que vale cero en todo $I$ también la tienen sus derivadas, y en $x_0$ eso es un sistema lineal cuya matriz es la del wronskiano.

Supón $c_1f_1+\dots+c_nf_n\equiv0$ en $I$. Derivando $k$ veces, $c_1f_1^{(k)}+\dots+c_nf_n^{(k)}\equiv0$ para $k=0,\dots,n-1$. Evaluadas en $x_0$, esas $n$ igualdades son $M\,\mathbf c=\mathbf 0$, donde $M$ es la matriz del [Definición 4.7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-wronskiano) en $x_0$ y $\mathbf c=(c_1,\dots,c_n)$. Como $\det M=W(x_0)\neq0$, $M$ es invertible y $\mathbf c=\mathbf0$. $\blacksquare$

∎

El recíproco es falso para funciones cualesquiera, y es una de las trampas más comunes del tema. Con $f=x$ y $g=x^2$, $W=x\cdot2x-1\cdot x^2=x^2$ se anula en $x=0$, y sin embargo son independientes (basta el wronskiano en $x=1$, que vale $1$). Peor aún: $x^2$ y $x\lvert x\rvert$ tienen $W\equiv0$ en todo $\mathbb R$ y son independientes. En efecto, $x\lvert x\rvert$ tiene derivada $2\lvert x\rvert$, así que $W=x^2\cdot2\lvert x\rvert-2x\cdot x\lvert x\rvert=0$ para todo $x$. Pero si $c_1x^2+c_2x\lvert x\rvert\equiv0$, en $x=1$ se obtiene $c_1+c_2=0$ y en $x=-1$, $c_1-c_2=0$, luego $c_1=c_2=0$. En $[0,5;\,3]$, en cambio, $x\lvert x\rvert=x^2$ y son dependientes.

*Diagrama: **Un wronskiano nulo no prueba dependencia.** Izquierda, $x$ y $x^2$ en $[-1,1]$: $W=x^2$ se anula solo en $0$. Derecha, $x^2$ y $x\lvert x\rvert$: $W\equiv0$. En los dos casos las funciones son linealmente independientes. Un círculo hueco marca el punto donde $W$ se anula.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-3))

> **Laboratorio interactivo: Wronskiano en vivo: elige dos o tres funciones y mira su wronskiano en [−2, 2] y cuándo se anula**
>
> Elige las funciones o pulsa un ejemplo. La gráfica de abajo es $W(x)$, con un círculo hueco en cada cero y una línea vertical en el punto $x$ de lectura. Arranca con $e^x$, $xe^x$, $x^2e^x$: la lectura da $W(1)=2e^3=40{,}171074$. Prueba después $\operatorname{sen}x,\cos x$ (constante), $x,x^2$ (un cero) y $x^2,x\lvert x\rvert$ (idénticamente cero).
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-3

El primer ejemplo se hace a mano. Sacando el factor $e^{x}$ de cada columna, que da $e^{3x}$ en total, queda

$$
W(e^x,xe^x,x^2e^x)=e^{3x}\begin{vmatrix}1&x&x^2\\1&x+1&x^2+2x\\1&x+2&x^2+4x+2\end{vmatrix}=e^{3x}\begin{vmatrix}1&x&x^2\\0&1&2x\\0&0&2\end{vmatrix}=2e^{3x},
$$

restando la primera fila de la segunda, y después la segunda ya restada de la tercera. Nunca se anula: esas tres funciones son independientes en todo $\mathbb R$.

### Práctica (en la terminal): Calcular wronskianos con SymPy y ver el cero de x y x²

Vas a usar la carpeta `edo` que se creó en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html). Activa el entorno:

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `wronskiano.py`.

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
import matplotlib.pyplot as plt
from sympy import symbols, exp, simplify, wronskian, lambdify

x = symbols("x")

# Tres soluciones de y''' - 3y'' + 3y' - y = 0 y un par de funciones sueltas
W3 = simplify(wronskian([exp(x), x * exp(x), x**2 * exp(x)], x))
W2 = simplify(wronskian([x, x**2], x))
print("W(e^x, x e^x, x^2 e^x) =", W3)
print("W(x, x^2) =", W2)
print("W(x, x^2) en x = 0:", W2.subs(x, 0))

# W(x, x^2) se anula en 0 aunque x y x^2 son independientes: las dibujamos
t = np.linspace(-1, 1, 400)
f3 = lambdify(x, W3, "numpy")
f2 = lambdify(x, W2, "numpy")
fig, (a, b) = plt.subplots(1, 2, figsize=(10, 3.6))
a.plot(t, f3(t), label="W(e^x, x e^x, x^2 e^x) = 2 e^(3x)")
a.legend()
a.set_xlabel("x")
b.plot(t, f2(t) * np.ones_like(t), label="W(x, x^2) = x^2")
b.plot(0, 0, "o", color="C3")
b.legend()
b.set_xlabel("x")
fig.tight_layout()
plt.savefig("wronskiano.png", dpi=120)
plt.show()
```

2. Ejecútalo con el entorno activado.

```
python wronskiano.py
```

En esta máquina imprimió lo siguiente y guardó `wronskiano.png`:

```
W(e^x, x e^x, x^2 e^x) = 2*exp(3*x)
W(x, x^2) = x**2
W(x, x^2) en x = 0: 0
```

3. Cambia las listas por `[sin(x), cos(x)]` (importa `sin` y `cos` de `sympy`) y por `[x**2, x*abs(x)]`. Con el segundo par, SymPy puede dar un resultado con `Abs` y `sign`: evalúalo en $x=-1$ y en $x=1$.

**Qué observar:** el wronskiano de las tres exponenciales es $2e^{3x}$, que nunca se anula. El de $x$ y $x^2$ vale cero en $x=0$ aunque las funciones son independientes: no son soluciones de una misma ecuación con coeficientes continuos en un intervalo que contenga al $0$ (la fórmula de Abel de la sección siguiente, [Teorema 4.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-abel), lo prohíbe). El de $\operatorname{sen}x,\cos x$ es la constante $-1$.

## El espacio de soluciones tiene dimensión n

Hasta aquí todo es verdad para funciones cualesquiera. Ahora entra la ecuación. El ingrediente es un teorema que la teoría de ecuaciones lineales usa en todo momento.

**Teorema 4.9** (existencia y unicidad para ecuaciones lineales). Es el teorema de **existencia y unicidad** (*existence and uniqueness*). Sean $p_1,\dots,p_n$ y $g$ continuas en un intervalo $I$, $x_0\in I$ y $b_0,\dots,b_{n-1}$ números cualesquiera. El problema de valor inicial $L[y]=g$, $y(x_0)=b_0$, $y'(x_0)=b_1,\dots,y^{(n-1)}(x_0)=b_{n-1}$ tiene una **única** solución, y está definida en **todo** $I$.

La demostración está en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html), con el método de Picard; aquí se usa. Fíjate en la última frase: para ecuaciones lineales la solución nunca «explota» a mitad del intervalo, a diferencia de $y'=y^2$, cuya solución $1/(1-x)$ muere en $x=1$. Con coeficientes constantes, el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) construye la solución a mano.

**Teorema 4.10** (el espacio de soluciones tiene dimensión n). El conjunto $S$ de las soluciones de $L[y]=0$ en $I$ es un espacio vectorial real de dimensión exactamente $n$.

**Demostración · [Teorema 4.10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-dimension).** *Idea:* a cada solución se le asocia su «dato inicial», un vector de $\mathbb R^n$, y se prueba que esa correspondencia no pierde ni inventa nada.

Fija $x_0\in I$ y define $T:S\to\mathbb R^n$ por $T(y)=\big(y(x_0),y'(x_0),\dots,y^{(n-1)}(x_0)\big)$. Es lineal, porque derivar y evaluar respetan sumas y múltiplos. Es **inyectiva** (*injective*, no manda dos soluciones distintas al mismo dato): si $T(y)=\mathbf 0$, tanto $y$ como la función cero resuelven el problema de valor inicial con datos todos nulos, y por la unicidad del [Teorema 4.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-eyu), $y\equiv0$. Es **sobreyectiva** (*surjective*, todo dato es alcanzado): dado $(b_0,\dots,b_{n-1})$, la existencia del [Teorema 4.9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-eyu) da una solución $y$ con $T(y)=(b_0,\dots,b_{n-1})$. Una transformación lineal inyectiva y sobreyectiva es un **isomorfismo** (*isomorphism*, una correspondencia lineal uno a uno), así que $\dim S=\dim\mathbb R^n=n$. $\blacksquare$

∎

Una **base** (*basis*) de $S$, es decir, $n$ soluciones independientes $y_1,\dots,y_n$, se llama **conjunto fundamental de soluciones** (*fundamental set of solutions*). Toda solución es una combinación $c_1y_1+\dots+c_ny_n$ con constantes únicas, y eso es lo que se llama la **solución general** (*general solution*) de la homogénea. Resolver una lineal homogénea de orden $n$ es, por tanto, encontrar una base.

*Diagrama: **La dimensión es $n$.** Izquierda, el plano de los datos iniciales $(y(0),y'(0))$ de $y''+4y=0$; derecha, las soluciones. El vector $e_1=(1,0)$ corresponde a $\cos2x$, $e_2=(0,1)$ a $\tfrac12\operatorname{sen}2x$ y el punto $P=(1,2)$ a $\cos2x+\operatorname{sen}2x=y_1+2y_2$. Cada dato inicial tiene una única solución, y cada solución, un único dato.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-4))

El teorema de arriba habla de cualquier lista de $n$ soluciones. Aquí se decide cuándo es base.

**Corolario 4.11** (el wronskiano de n soluciones). Sean $y_1,\dots,y_n$ soluciones de $L[y]=0$ en $I$ (con $p_k$ continuas). Son equivalentes: (a) son linealmente independientes en $I$; (b) $W(y_1,\dots,y_n)(x_0)\neq0$ en algún $x_0\in I$; (c) $W(y_1,\dots,y_n)(x)\neq0$ en **todo** $x\in I$; (d) forman una base de $S$.

**Demostración · [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones).** (c)⇒(b) es evidente, y (b)⇒(a) es el [Teorema 4.8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-indep). (a)⇒(c): si fuera $W(x_1)=0$ en algún $x_1\in I$, las columnas de la matriz del wronskiano serían dependientes, y habría $c_1,\dots,c_n$ no todos nulos con $\sum_jc_jy_j^{(k)}(x_1)=0$ para $k=0,\dots,n-1$. La función $y=\sum_jc_jy_j$ resuelve $L[y]=0$ (superposición) con datos iniciales nulos en $x_1$; por la unicidad, $y\equiv0$ en $I$, y eso contradice la independencia. (a)⇔(d): $n$ vectores independientes en un espacio de dimensión $n$ son una base. $\blacksquare$

∎

Para $n=2$ el resultado se usa así. En $y''+4y=0$, $y_1=\cos2x$ e $y_2=\operatorname{sen}2x$ dan $W=\cos2x\cdot2\cos2x+2\operatorname{sen}2x\cdot\operatorname{sen}2x=2\neq0$: son una base y $y=c_1\cos2x+c_2\operatorname{sen}2x$ es la solución general. Para el dato $y(0)=1$, $y'(0)=2$ se plantea $c_1=1$ y $2c_2=2$: es el sistema cuya matriz es la del wronskiano en $x_0=0$, y el corolario garantiza que tiene solución única. Da $y=\cos2x+\operatorname{sen}2x$, la solución de la primera página.

La conclusión (c) es muy fuerte: **para soluciones de una misma ecuación**, el wronskiano o es cero en todo punto o no es cero en ninguno. Por eso $x$ y $x^2$ no pueden resolver una misma ecuación $y''+py'+qy=0$ con $p,q$ continuas en un intervalo que contenga al $0$: son independientes pero $W(0)=0$. Sí pueden resolver una en $(0,\infty)$: $x^2y''-2xy'+2y=0$, cuya forma normal tiene coeficientes continuos ahí. El mapa de lo que implica qué:

*Diagrama: **Qué implica qué.** A la izquierda, para funciones cualesquiera, $W(x_0)\neq0$ en algún punto garantiza independencia; la flecha de vuelta (punteada, tachada) falla, como muestran $x^2$ y $x\lvert x\rvert$. A la derecha, para $n$ soluciones de una misma lineal homogénea con coeficientes continuos, las tres afirmaciones son equivalentes entre sí.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-5))

## La fórmula de Abel para el wronskiano

¿Se puede conocer $W$ sin conocer las soluciones? Sorprendentemente sí: lo decide solo el coeficiente $p_1$.

**Teorema 4.12** (fórmula de Abel). Sean $y_1,\dots,y_n$ soluciones de $L[y]=0$ en $I$ y $x_0\in I$. Entonces, para todo $x\in I$,

$$
W(x)=W(x_0)\,\exp\!\Big(-\int_{x_0}^{x}p_1(s)\,ds\Big).\tag{4.4}
$$

**Demostración · [Teorema 4.12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-abel).** *Idea:* $W$ cumple una ecuación de primer orden, $W'=-p_1W$.

Primero, $n=2$. $W=y_1y_2'-y_1'y_2$, luego $W'=y_1y_2''-y_1''y_2$. Como $y_i''=-p\,y_i'-q\,y_i$ (aquí $p=p_1$, $q=p_2$), $W'=y_1(-py_2'-qy_2)-(-py_1'-qy_1)y_2=-p\,(y_1y_2'-y_1'y_2)=-pW$.

En general, la derivada de un determinante es la suma de $n$ determinantes, en cada uno de los cuales se deriva **una** fila. Derivar la fila $k$ (con $k<n$) da la fila $k+1$, y el determinante tiene dos filas iguales: vale $0$. Solo sobrevive el que deriva la última fila, que pasa a ser $(y_1^{(n)},\dots,y_n^{(n)})$. Por la ecuación, $y_j^{(n)}=-p_1y_j^{(n-1)}-p_2y_j^{(n-2)}-\dots-p_ny_j$. Restando a la última fila los múltiplos $p_2,\dots,p_n$ de las demás (que no cambia el determinante) queda $-p_1$ por la última fila original: $W'=-p_1W$.

La ecuación $W'=-p_1W$ es de primer orden y separable. Con $P(x)=\int_{x_0}^xp_1$, $\big(We^{P}\big)'=W'e^P+Wp_1e^P=0$, de modo que $We^{P}$ es constante, igual a $W(x_0)$. $\blacksquare$

∎

Hay dos consecuencias inmediatas. La exponencial nunca vale cero, así que $W$ es **idénticamente cero o nunca cero**, que es la conclusión (c) del corolario obtenida por otro camino. Y $W$ se conoce salvo una constante sin resolver la ecuación.

**Ejemplo 4.13** (y'' + x y' + y = 0). Aquí $p_1=x$ y la fórmula da $W(x)=W(0)\,e^{-x^2/2}$. Con la base de datos iniciales $y_1(0)=1,\,y_1'(0)=0$ y $y_2(0)=0,\,y_2'(0)=1$ se tiene $W(0)=1$, y entonces $W(2)=e^{-2}=0{,}135335$. Una solución elemental es $e^{-x^2/2}$ (se comprueba derivando), pero la segunda no lo es: la fórmula de Abel dice cuánto vale $W$ sin necesidad de ella.

En la ecuación de Legendre con $n=1$, $(1-x^2)y''-2xy'+2y=0$, la forma normal tiene $p_1=-2x/(1-x^2)$, de modo que $\int p_1=\ln(1-x^2)$ y $W=C/(1-x^2)$ en $(-1,1)$.

**Observación 4.14** (La galería). **Legendre** $(1-x^2)y''-2xy'+n(n+1)y=0$ entra de lleno en el [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html). Aquí aparece con $n=1$, solo como ejemplo de wronskiano y de reducción de orden.

*Diagrama: **Abel en acción.** Arriba, las dos soluciones de $y''+xy'+y=0$ con datos $(1,0)$ (gruesa) y $(0,1)$ (a guiones). Abajo, su wronskiano calculado numéricamente (puntos) sobre la curva $e^{-x^2/2}$ de la fórmula de Abel (verde): coinciden, nunca valen cero y en $x=2$ dan $0{,}135$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-6))

> **Laboratorio interactivo: La fórmula de Abel: cambia el coeficiente p(x) y mira el wronskiano numérico seguir a W(0)·e^(−∫p), y por qué si se anula en un punto se anula en todos**
>
> Elige la forma de $p$ y su intensidad $a$, el coeficiente $q$ y los datos de la segunda solución: $y_1$ tiene datos $(1,0)$ y $y_2$ los datos $(y_2(0),y_2'(0))$ que mueves. La curva verde es la fórmula y la naranja a guiones es el $W$ que calcula la página sin usarla. Arranca con $y''+xy'+y=0$: en $x=2$ se leen $0{,}135335$ por los dos caminos. Con $a=0$ el wronskiano es constante. Lleva $y_2'(0)$ a $0$: $W(0)=0$ y, entonces, $W\equiv0$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-4

La última pregunta del laboratorio se explica sola con la fórmula: si $W(0)=0$ la exponencial multiplica un cero y $W$ vale cero en todos lados. Entonces $y_2'(0)=0$ obliga a $y_2=y_2(0)\,y_1$: las dos soluciones son proporcionales.

### Práctica (en la terminal): Comprobar la fórmula de Abel con solve_ivp y con la función de Airy

En la carpeta `edo`, con el entorno activado (los comandos de activación de la práctica anterior), guarda este programa como `abel.py`. Ai y Bi son las dos soluciones de $y''-xy=0$ (la ecuación de Airy, de la galería, [cap. 7](https://aaramirez.github.io/mate-ecuaciones-diferenciales/07-soluciones-en-series.html)).

```
import sys
sys.stdout.reconfigure(encoding="utf-8")
import numpy as np
from scipy.integrate import solve_ivp
from scipy.special import airy

# 1. y'' + x y' + y = 0: dos soluciones con datos (1, 0) y (0, 1) en x = 0
def campo(x, u):
    y1, d1, y2, d2 = u
    return [d1, -x * d1 - y1, d2, -x * d2 - y2]

s = solve_ivp(campo, (0, 2), [1, 0, 0, 1], rtol=1e-11, atol=1e-12, dense_output=True)
y1, d1, y2, d2 = s.sol(2.0)
W = y1 * d2 - d1 * y2
print("W(2) numérico   =", round(W, 6))
print("Abel: exp(-2)   =", round(float(np.exp(-2)), 6))

# 2. Airy: y'' - x y = 0 no tiene término en y', así que W es constante
x = np.linspace(-3, 3, 7)
ai, aip, bi, bip = airy(x)
print("W(Ai, Bi) en x = -3..3:", np.round(ai * bip - aip * bi, 6))
print("1/pi             =", round(1 / np.pi, 6))
```

Ejecútalo.

```
python abel.py
```

En esta máquina imprimió:

```
W(2) numérico   = 0.135335
Abel: exp(-2)   = 0.135335
W(Ai, Bi) en x = -3..3: [0.31831 0.31831 0.31831 0.31831 0.31831 0.31831 0.31831]
1/pi             = 0.31831
```

Prueba otro coeficiente: cambia `-x * d1` por `-2 * x * d1` (y `-x * d2` por `-2 * x * d2`) y predice $W(2)$ antes de ejecutar.

**Qué observar:** $W(2)=e^{-2}=0{,}135335$ calculado integrando la ecuación, sin usar la fórmula. Para Airy, $p_1=0$ y $W$ es la misma constante, $1/\pi$, en todos los puntos. Con el coeficiente $2x$ el exponente es $-\int_0^2 2s\,ds=-4$ y $W(2)=e^{-4}=0{,}018316$.

## Reducción de orden: de una solución conocida a la segunda

A veces se conoce una solución porque se adivina o porque lo dice el problema. Con ella, el wronskiano de Abel ya dice qué forma tiene la segunda.

**Teorema 4.15** (reducción de orden). La **reducción de orden** (*reduction of order*) dice: sea $y_1$ una solución de $y''+p(x)y'+q(x)y=0$ en $I$, con $p,q$ continuas y $y_1(x)\neq0$ en $I$. Entonces

$$
y_2(x)=y_1(x)\int\frac{e^{-\int p\,dx}}{y_1(x)^2}\,dx\tag{4.5}
$$

es otra solución, y $W(y_1,y_2)=e^{-\int p\,dx}\neq0$: $y_1$ e $y_2$ son una base.

**Demostración · [Teorema 4.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-reduccion).** *Idea:* buscar la segunda solución como $y_1$ multiplicada por una función $v$ desconocida; las ecuaciones sobre $v$ son de primer orden.

Sea $y=v\,y_1$. Entonces $y'=v'y_1+vy_1'$ y $y''=v''y_1+2v'y_1'+vy_1''$, y

$$
y''+py'+qy=v\underbrace{\big(y_1''+py_1'+qy_1\big)}_{=0}+y_1v''+\big(2y_1'+py_1\big)v'.
$$

Los términos con $v$ sin derivar suman cero porque $y_1$ es solución. Queda $y_1v''+(2y_1'+py_1)v'=0$. Con $w=v'$ y dividiendo entre $y_1w$, $\dfrac{w'}{w}=-2\dfrac{y_1'}{y_1}-p$, y al integrar, $\ln\lvert w\rvert=-2\ln\lvert y_1\rvert-\int p+\text{cte}$, es decir $w=C\,e^{-\int p}/y_1^2$. Tomando $C=1$ y $v=\int w$ resulta [(4.5)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#eq:ed04-reduccion). El wronskiano: $W(y_1,vy_1)=y_1(v'y_1+vy_1')-y_1'vy_1=y_1^2\,v'=y_1^2w=e^{-\int p}$, que no se anula; por el [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones), son base. $\blacksquare$

∎

Si $y_1$ tiene ceros, se trabaja en cada subintervalo donde no se anula. Además, la constante de integración de $v$ es libre: sumarla es sumar un múltiplo de $y_1$ a $y_2$, que sigue siendo independiente de $y_1$. En orden $n$, la misma sustitución $y=vy_1$ da una ecuación de orden $n-1$ para $w=v'$: la reducción de orden se llama así porque baja el orden en uno.

*Diagrama: **Reducción de orden, paso a paso.** Se parte de $y_1\neq0$; se sustituye $y=v\,y_1$; los términos en $v$ suman cero; con $w=v'$ queda una ecuación de primer orden separable; se resuelve, se integra para hallar $v$ y se arma $y_2=v\,y_1$. La comprobación final es el wronskiano de Abel.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-7))

**Ejemplo 4.16** (x²y'' − 3xy' + 4y = 0 con y₁ = x²). Se comprueba que $y_1=x^2$ resuelve la ecuación: $2x^2-3x\cdot2x+4x^2=0$. En $x>0$, $p=-3/x$, $\int p=-3\ln x$ y $e^{-\int p}=x^3$. Entonces $w=x^3/(x^2)^2=1/x$, $v=\ln x$ y $y_2=x^2\ln x$, con $W=x^3$. El factor logarítmico es el de la raíz doble de la [ecuación de Cauchy-Euler](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html).

**Ejemplo 4.17** (Legendre con n = 1 y y₁ = x). En $(0,1)$ la forma normal tiene $p=-2x/(1-x^2)$, así que $e^{-\int p}=1/(1-x^2)$ y $w=\dfrac{1}{x^2(1-x^2)}=\dfrac1{x^2}+\dfrac1{1-x^2}$. Integrando, $v=-\dfrac1x+\tfrac12\ln\dfrac{1+x}{1-x}$ y

$$
y_2=x\,v=\frac x2\ln\frac{1+x}{1-x}-1,\qquad W(x,y_2)=\frac1{1-x^2}.
$$

La fórmula tiene sentido en todo $(-1,1)$, y crece sin cota al acercarse a $\pm1$. Es la **función de Legendre de segunda especie** $Q_1$ (*Legendre function of the second kind*).

*Diagrama: **Dos segundas soluciones.** Izquierda, $x^2y''-3xy'+4y=0$ en $(0,3]$: la conocida $x^2$ (fina, a guiones) y la calculada $x^2\ln x$ (gruesa). Derecha, Legendre con $n=1$ en $(-1,1)$: $y_1=x$ y $y_2$, que se dispara en los extremos.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-8))

> **Laboratorio interactivo: Reducción de orden: elige una solución conocida y₁ y mira la sustitución y = v·y₁ paso a paso hasta la segunda solución, con las dos dibujadas**
>
> Elige la ecuación y recorre los pasos 1 a 4 con el deslizador: el paso 2 dibuja $w=v'$ (a guiones), el 3 dibuja $v$ y el 4 dibuja $y_2=(v+k)y_1$ junto a $y_1$. Mueve $k$ para ver que sumar $k\,y_1$ no rompe nada. La lectura da los valores en un punto $x$, el wronskiano exacto y el residuo al sustituir $y_2$ en la ecuación. Arranca en $x^2y''-3xy'+4y=0$ con $y_1=x^2$: en $x=2$, $y_2=4\ln2=2{,}772589$ y $W=8$.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-lab-5

## Solución general = homogénea + particular

Hasta aquí se ha estudiado $L[y]=0$. Para la ecuación completa $L[y]=g$ no hace falta una teoría nueva.

**Teorema 4.18** (solución general de la no homogénea). Sean $y_1,\dots,y_n$ una base de las soluciones de $L[y]=0$ en $I$ y $y_p$ una solución **cualquiera** de $L[y]=g$ en $I$ (una **solución particular**, *particular solution*). Entonces toda solución de $L[y]=g$ es

$$
y=y_p+c_1y_1+\dots+c_ny_n\tag{4.6}
$$

con constantes $c_1,\dots,c_n$ únicas, y toda función de esa forma es solución.

**Demostración · [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general).** Si $y$ resuelve $L[y]=g$, entonces $y-y_p$ resuelve la homogénea por el inciso (c) de la [Teorema 4.5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-superposicion), así que es una combinación de la base; las constantes son únicas por la independencia. Recíprocamente, $L[y_p+\sum c_jy_j]=g+0=g$ por el inciso (b). $\blacksquare$

∎

La solución general es, entonces, una «copia desplazada» de la homogénea: el conjunto de soluciones de $L[y]=g$ es $y_p+S$, un espacio **afín** (*affine space*) de dimensión $n$, no un subespacio (no contiene a la función cero si $g\ne0$).

**Observación 4.19** (La galería). **El café** $T'=-k(T-T_a)$, con $T_0=90$ °C, $T_a=20$ °C y $k=0{,}1$ min⁻¹ (entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html)), se escribe como lineal no homogénea de orden 1: $T'+0{,}1\,T=2$, porque $kT_a=2$ °C/min.

**Ejemplo 4.20** (el café como lineal de orden 1). La homogénea $T'+0{,}1T=0$ tiene la base $\{e^{-0{,}1t}\}$ (con $n=1$ hay una sola función). Una solución particular constante es $T_p=20$. Por el [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general), $T=20+Ce^{-0{,}1t}$, y con $T(0)=90$ queda $C=70$. En $t=10$ min, $T=20+70/e=45{,}751561$ °C.

**Ejemplo 4.21** (el resorte con una fuerza constante). Si además de resorte hay una fuerza que empuja siempre igual, $y''+4y=8$ (la masa de 1 kg con una fuerza constante de 8 N), $y_p=2$ es solución particular y $y=2+c_1\cos2x+c_2\operatorname{sen}2x$. Con $y(0)=0$ e $y'(0)=0$: $c_1=-2$ y $c_2=0$, de donde $y=2-2\cos 2x$. La masa oscila alrededor de $2$ m, no de $0$.

*Diagrama: **Homogénea más particular.** Izquierda, las soluciones de $T'+0{,}1T=0$, curvas $Ce^{-0{,}1t}$ que tienden a $0$. Derecha, las de $T'+0{,}1T=2$: las mismas curvas desplazadas hasta $T_p=20$ (verde). La gruesa es la del café, que sale de $90$ °C.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-9))

Cómo se halla $y_p$ es asunto de los capítulos siguientes: los coeficientes indeterminados y la variación de parámetros, en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html), y la transformada de Laplace, en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html). Con todo lo anterior ya se puede ordenar el procedimiento completo:

*Diagrama: **Cómo resolver una lineal de orden n.** Forma normal y continuidad; la homogénea: $n$ soluciones independientes; comprobar con el wronskiano; si $g\neq0$, una solución particular; la solución general; los $n$ datos iniciales fijan las constantes por un sistema cuya matriz es la del wronskiano en $x_0$, con solución única.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#04-diagrama-10))

> **En la práctica.** **Dónde vive esta teoría.** `sympy.dsolve` devuelve la solución general de una lineal como $y_p+C_1y_1+C_2y_2$: para $y''+4y=8$ imprime `Eq(y(x), C1*sin(2*x) + C2*cos(2*x) + 2)`, la forma del [Teorema 4.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-general), y con `ics=` fija las constantes con el sistema de la matriz del wronskiano. `sympy.classify_ode` dice qué método usará, y `sympy.wronskian` es la función de la práctica. En la *Digital Library of Mathematical Functions* ([DLMF](https://dlmf.nist.gov/), biblioteca digital de funciones matemáticas del instituto de metrología de EE. UU.) los wronskianos son datos de referencia: para Airy, $W(\mathrm{Ai},\mathrm{Bi})=1/\pi$, constante porque la ecuación $y''-xy=0$ no tiene término en $y'$, y para Bessel (las soluciones $J_\nu$ e $Y_\nu$ de la ecuación de Bessel, de la galería, [cap. 8](https://aaramirez.github.io/mate-ecuaciones-diferenciales/08-frobenius-y-funciones-especiales.html)), $W(J_\nu,Y_\nu)=2/(\pi x)$, que se comprueba con la fórmula de Abel ($p=1/x$ da $W=C/x$). En `scipy`, `solve_ivp` resuelve el problema de valor inicial que aquí se estudió como el isomorfismo $T$: datos iniciales a solución.

## Ejercicios

**Ejercicio 4.1** ★☆☆. Clasifica cada ecuación: ¿es lineal?, ¿de qué orden?, ¿homogénea? (a) $y'''+e^xy'-3y=\cos x$; (b) $y''+y\,y'=0$; (c) $(1+x^2)y''-y'+xy=0$; (d) $y''+\operatorname{sen}(x)\,y'=y^2$.

**Pista.** Mira solo cómo entran $y$ y sus derivadas: sumadas y multiplicadas por funciones de $x$, o no.

**Solución.** (a) lineal, orden 3, no homogénea ($g=\cos x$). (b) No lineal: el producto $y\,y'$. (c) Lineal, orden 2, homogénea; en forma normal $p_1=-1/(1+x^2)$ y $p_2=x/(1+x^2)$ son continuas en todo $\mathbb R$. (d) No lineal por $y^2$, aunque $\operatorname{sen}x$ multiplique a $y'$ sin problema.

**Ejercicio 4.2** ★☆☆. Comprueba que $e^{2x}$ y $e^{-x}$ resuelven $y''-y'-2y=0$, calcula su wronskiano y halla la solución con $y(0)=3$, $y'(0)=0$.

**Pista.** Con la base, escribe $y=c_1e^{2x}+c_2e^{-x}$ y usa los dos datos para un sistema de 2 por 2.

**Solución.** $(e^{2x})''-(e^{2x})'-2e^{2x}=(4-2-2)e^{2x}=0$ y $(e^{-x})''-(e^{-x})'-2e^{-x}=(1+1-2)e^{-x}=0$. $W=e^{2x}(-e^{-x})-2e^{2x}e^{-x}=-3e^{x}\neq0$: son base. Con los datos, $c_1+c_2=3$ y $2c_1-c_2=0$: $c_1=1$, $c_2=2$, $y=e^{2x}+2e^{-x}$.

**Ejercicio 4.3** ★☆☆. Comprueba que $y_1=2$ e $y_2=2-2\cos2x$ resuelven $y''+4y=8$. Demuestra que $y_1+y_2$ no la resuelve y que $y_2-y_1$ resuelve la homogénea.

**Pista.** Calcula $y''+4y$ para cada función. Después usa el inciso (c) de la superposición.

**Solución.** Para $y_1=2$: $0+8=8$. Para $y_2$: $y_2''=8\cos2x$, así que $8\cos2x+8-8\cos2x=8$. Para la suma, $L[y_1+y_2]=8+8=16\neq8$. La diferencia es $y_2-y_1=-2\cos2x$ y $L[-2\cos2x]=8\cos2x-8\cos2x=0$.

**Ejercicio 4.4** ★★☆. Sean $f$ y $g$ derivables en $I$, con $f(x)\neq0$ en todo $I$ y $W(f,g)\equiv0$. Demuestra que $g=cf$ para alguna constante $c$: son dependientes. ¿Por qué no contradice esto el ejemplo de $x^2$ y $x\lvert x\rvert$?

**Pista.** Deriva el cociente $g/f$.

**Solución.** $(g/f)'=(fg'-f'g)/f^2=W/f^2\equiv0$ en el intervalo, así que $g/f$ es constante, $g=cf$. En el ejemplo $f=x^2$ se anula en $x=0$, y el cociente $x\lvert x\rvert/x^2=\operatorname{sign}x$ no está definido en $0$ y cambia de signo: la hipótesis $f\neq0$ falla justo ahí.

**Ejercicio 4.5** ★★☆. La ecuación $x^2y''-2xy'+2y=0$ en $(0,\infty)$ tiene la solución $y_1=x$. Usa la fórmula de Abel para hallar $W$ salvo una constante y la reducción de orden para hallar $y_2$.

**Pista.** En forma normal $p_1=-2/x$, así que $e^{-\int p_1}=x^2$.

**Solución.** $W=Cx^2$. Por reducción, $w=e^{-\int p}/y_1^2=x^2/x^2=1$, $v=x$ y $y_2=x\cdot x=x^2$. Se comprueba: $W(x,x^2)=x\cdot2x-x^2=x^2$, con $C=1$. La base de la ecuación en $(0,\infty)$ es $\{x,x^2\}$.

**Ejercicio 4.6** ★★☆. La ecuación $xy''-(x+1)y'+y=0$ en $(0,\infty)$ tiene la solución $y_1=e^x$. Halla una segunda solución por reducción de orden y comprueba el wronskiano con la fórmula de Abel.

**Pista.** En forma normal $p=-(x+1)/x=-1-1/x$. La integral de $xe^{-x}$ se hace por partes.

**Solución.** $\int p=-x-\ln x$, así que $e^{-\int p}=xe^{x}$ y $w=xe^x/e^{2x}=xe^{-x}$. Por partes, $v=\int xe^{-x}dx=-(x+1)e^{-x}$ y $y_2=vy_1=-(x+1)$. Cualquier múltiplo vale: $y_2=x+1$, que se comprueba directamente: $x\cdot0-(x+1)\cdot1+(x+1)=0$. Wronskiano: $W(e^x,x+1)=e^x\cdot1-e^x(x+1)=-xe^x$, que es $Ce^{-\int p}=Cxe^x$ con $C=-1$.

**Ejercicio 4.7** ★★☆. Con el café de la galería, $T'+0{,}1T=2$ y $T(0)=90$, halla la solución general y calcula cuándo llega a $40$ °C.

**Pista.** La particular es constante. Despeja $t$ en $20+70e^{-0{,}1t}=40$.

**Solución.** $T=20+Ce^{-0{,}1t}$ y $C=70$. $20+70e^{-0{,}1t}=40$ da $e^{-0{,}1t}=2/7$, es decir $t=10\ln3{,}5=12{,}527630$ min.

**Ejercicio 4.8** ★★★. Demuestra que no existen funciones $p,q$ continuas en $(-1,1)$ tales que $x$ y $x^2$ sean ambas soluciones de $y''+p(x)y'+q(x)y=0$. ¿Qué pasa en $(0,1)$?

**Pista.** Calcula $W(x,x^2)$ y úsala en el [Corolario 4.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/04-teoria-de-las-lineales.html#ed04-w-soluciones) o en la fórmula de Abel.

**Solución.** $W(x,x^2)=x^2$ vale cero en $x=0\in(-1,1)$ y no es idénticamente cero. Para dos soluciones de una misma ecuación con coeficientes continuos, $W$ es cero en todo el intervalo o en ninguno (fórmula de Abel), luego no pueden serlo. En $(0,1)$ sí: $x^2y''-2xy'+2y=0$, de forma normal $p=-2/x$, $q=2/x^2$ continuas allí.

**Ejercicio 4.9** ★★★. Sean $f,g$ dos veces derivables, con $W=W(f,g)\neq0$ en $I$. Demuestra que $f$ y $g$ resuelven $y''+py'+qy=0$ con $p=-\dfrac{fg''-f''g}{W}$ y $q=\dfrac{f'g''-f''g'}{W}$ (continuas si $f,g$ son $C^2$). Aplícalo a $f=x$, $g=x^2$.

**Pista.** Desarrolla por la primera columna el determinante $3\times3$ de filas $(y,f,g)$, $(y',f',g')$, $(y'',f'',g'')$, igualado a cero.

**Solución.** El determinante $\begin{vmatrix}y&f&g\\y'&f'&g'\\y''&f''&g''\end{vmatrix}$ se anula cuando $y=f$ o $y=g$ (dos columnas iguales). Desarrollado por la primera columna da $y(f'g''-f''g')-y'(fg''-f''g)+y''(fg'-f'g)=0$. Dividiendo entre $W=fg'-f'g\neq0$ queda $y''+py'+qy=0$ con $p,q$ como se indica. Para $f=x$, $g=x^2$: $W=x^2$, $fg''-f''g=2x$ y $f'g''-f''g'=2$, así que $p=-2/x$, $q=2/x^2$: la ecuación $x^2y''-2xy'+2y=0$ de los ejercicios anteriores.

## Con la IA

### Prompt para la IA: Ponme a prueba: independencia y wronskiano

```
Dame una lista de tres pares de funciones. Para cada uno, yo diré si son linealmente independientes en un intervalo, si pueden ser soluciones de una misma ecuación lineal homogénea con coeficientes continuos y calcularé su wronskiano. Corrige mis respuestas y avísame si caigo en la trampa de «wronskiano cero implica dependientes».
```

### Prompt para la IA: Revisa mi demostración de la fórmula de Abel

```
Voy a escribir paso a paso por qué W' = −p₁W para una ecuación lineal de orden 3. Señala el primer paso que no esté justificado (en especial la derivada del determinante) sin darme la demostración correcta.
```

## La idea clave

Las soluciones de una ecuación lineal homogénea de orden $n$ forman un espacio vectorial de dimensión $n$: la linealidad permite mezclarlas y el teorema de existencia y unicidad garantiza que $n$ datos iniciales no dejan ninguna solución fuera. El wronskiano decide cuándo $n$ soluciones forman una base, y por Abel o por unicidad, o no se anula en ninguna parte o se anula en todas. La solución de la ecuación completa es una particular más una combinación de la base. **Resolver una lineal homogénea de orden n es encontrar n soluciones independientes: una base.**

## Pruébate

### Pruébate

- **¿Por qué $y''+x^2y=\operatorname{sen}x$ es lineal y $yy'=1$ no?**
  Respuesta: La linealidad es en $y$ y sus derivadas; $x^2$ es un coeficiente, pero $yy'$ multiplica $y$ por su derivada.
- **¿Qué dice el principio de superposición y en qué ecuaciones vale?**
  Respuesta: Que las combinaciones de soluciones de una homogénea lineal son soluciones; solo vale con linealidad y homogeneidad (en una no homogénea, la diferencia de dos soluciones es solución de la homogénea).
- **¿Qué se necesita para que el espacio de soluciones tenga dimensión $n$?**
  Respuesta: Que los coeficientes sean continuos en el intervalo, para que valga existencia y unicidad con $n$ datos iniciales.
- **Si $W(f,g)(x_0)=0$ en un punto, ¿puede decirse que $f$ y $g$ son dependientes?**
  Respuesta: No en general ($x$ y $x^2$, o $x^2$ y $x\lvert x\rvert$); sí si son soluciones de una misma lineal con coeficientes continuos.
- **¿Qué dice la fórmula de Abel?**
  Respuesta: Que $W(x)=W(x_0)e^{-\int p_1}$: lo determina solo el coeficiente de $y^{(n-1)}$.
- **Si $y_1$ resuelve una lineal de orden 2, ¿cómo se halla la segunda solución?**
  Respuesta: Con $y=vy_1$; $w=v'$ cumple una ecuación de primer orden y $y_2=y_1\int e^{-\int p}/y_1^2$.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo se generaliza la fórmula de Abel a un sistema $\mathbf x'=A(t)\mathbf x$, y qué papel hace la traza de $A$?
   Pista: busca «Liouville's formula» y «Wronskian trace».
2. Las sucesiones que cumplen $u_{n+2}=u_{n+1}+u_n$ también forman un espacio vectorial de dimensión 2. ¿Qué se parece y qué cambia respecto de este capítulo?
   Pista: busca «Casoratian» y «linear recurrence solution space».
3. Si $p$ o $q$ no son continuas en un punto, la teoría de este capítulo falla en ese punto. ¿Qué tipo de puntos son esos y cómo se estudian?
   Pista: busca «regular singular point» y «Fuchs theorem».
4. ¿Qué dice el teorema de separación de Sturm sobre los ceros de dos soluciones independientes de $y''+q(x)y=0$?
   Pista: busca «Sturm separation theorem».

## Para saber más

### Para saber más

- [Wronskian](https://en.wikipedia.org/wiki/Wronskian) · definición, propiedades y el caso de funciones analíticas, en inglés
- [Abel's identity](https://en.wikipedia.org/wiki/Abel%27s_identity) · la fórmula de Abel para ecuaciones de orden 2 y n, en inglés
- [Reduction of order](https://en.wikipedia.org/wiki/Reduction_of_order) · el método con otros ejemplos, en inglés
- [Linear differential equation](https://en.wikipedia.org/wiki/Linear_differential_equation) · el espacio de soluciones y la solución general, en inglés
- [Fundamental sets of solutions](https://tutorial.math.lamar.edu/Classes/DE/FundamentalSetsofSolutions.aspx) · apuntes con ejemplos resueltos del wronskiano, en inglés
- [Airy functions, DLMF §9.2](https://dlmf.nist.gov/9.2) · la ecuación de Airy y su wronskiano, en inglés
- [Ordinary differential equations, SymPy](https://docs.sympy.org/latest/modules/solvers/ode.html) · dsolve y los métodos que reconoce, en inglés
