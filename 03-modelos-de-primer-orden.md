---
titulo: "Modelos de primer orden y equilibrios"
curso: "Ecuaciones diferenciales ordinarias"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Modelos de primer orden y equilibrios

*Un caldo de cultivo que se llena de bacterias, un rumor que se contagia, un tanque que se llena de sal, un condensador que se carga y un paracaidista que alcanza su velocidad final: seis modelos y apenas dos formas de ecuación. Este capítulo los deduce con sus unidades, los resuelve con los métodos del capítulo 2 y aprende a leer el destino de cualquier ecuación autónoma sin resolverla, mirando el signo de f entre los equilibrios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html.

El material de Matemática está en proceso de curado: puede tener errores.

Pon diez bacterias en un frasco con caldo y azúcar. Al principio cada una se divide a su ritmo y la población crece más cuanto más hay. Pero el frasco es finito: el azúcar escasea, los desechos se acumulan y cada bacteria se divide más despacio. La población sube, se frena y se queda en una cifra que el frasco puede sostener.

Esa historia es una ecuación. Si $P(t)$ es la población, el ritmo **por individuo** es $P'/P$. Empieza en un valor $r$ y baja a cero cuando la población toca el techo $K$; la forma más simple de bajar es en línea recta, $P'/P=r(1-P/K)$. La misma forma, con otros nombres, describe un rumor, un tanque de sal, un condensador y un paracaidista.

Este capítulo usa el campo de direcciones del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y la ecuación lineal del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html). Lo que no tiene fórmula se lee con la geometría de los equilibrios y el signo de $f$: la primera mirada de la [teoría cualitativa](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), aquí con demostraciones completas en una sola variable.

## Crecimiento exponencial, logístico y limitado

Tres leyes de crecimiento resumen casi todo lo que se verá. Se distinguen por cómo cambia el ritmo por individuo.

### Exponencial: el ritmo por individuo es constante

Si cada individuo aporta lo mismo, $P'/P=r$:

$$
P'=rP,\qquad P(t)=P_0e^{rt}.\tag{3.1}
$$

Que estas sean **todas** las soluciones lo demuestra el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html). Con $r=0{,}02$ por año, la población se duplica cada $\ln 2/r=34{,}6574$ años. Con $r<0$ es una **desintegración** (*decay*): $N'=-kN$.

**Observación 3.1** (La galería). **El carbono 14** $N'=-kN$, con vida media de $5730$ años, entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí, que es su última aparición. De la vida media sale $k=\ln 2/5730=1{,}209681\cdot10^{-4}$ por año.

Un hueso con el $60\,\%$ de su carbono 14 original tiene $t=\ln(1/0{,}6)/k=4222{,}8$ años: es la **datación por radiocarbono** (*radiocarbon dating*).

### Limitado: el ritmo cae hasta una meta

Si algo se acerca a una meta con rapidez proporcional a lo que falta, $y'=k(K-y)$: es la ley de Newton del café del cap. 1. Un solo resultado cubre este caso y varios más del capítulo.

**Observación 3.2** (La galería). **El café** $T'=-k(T-T_a)$, con $T_0=90$ °C, $T_a=20$ °C y $k=0{,}1$ min⁻¹, entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y volvió en el [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html). Aquí es el crecimiento limitado, con meta $T_a$.

**Proposición 3.3** (la lineal de coeficientes constantes). Sean $a$ y $b\neq0$ constantes. La solución de $y'=a-by$, $y(0)=y_0$, es

$$
y(t)=\frac ab+\Big(y_0-\frac ab\Big)e^{-bt}.
$$

Si $b>0$, todas las soluciones tienden a $a/b$ y lo hacen con **constante de tiempo** (*time constant*) $\tau=1/b$: en cada intervalo de longitud $\tau$, lo que falta para llegar se multiplica por $e^{-1}\approx0{,}368$.

**Demostración · [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte).** *Idea:* trasladar la meta al origen. Sea $u=y-a/b$. Como $a/b$ es constante, $u'=y'=a-by=-b\,(y-a/b)=-bu$. Por el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), las soluciones de $u'=-bu$ son exactamente $u=Ce^{-bt}$, y $u(0)=y_0-a/b$ fija $C$. Deshaciendo el cambio, $y=a/b+u$. Si $b>0$, $e^{-bt}\to0$ y $y\to a/b$; y $u(t+\tau)=e^{-b\tau}u(t)=e^{-1}u(t)$. $\blacksquare$

∎

Con el café, $a=kT_a=2$ y $b=k=0{,}1$: $T(10)=45{,}751561$ °C y llega a $40$ °C en $10\ln3{,}5=12{,}527630$ min. Con $b<0$ la fórmula sigue valiendo, pero la meta $a/b$ repele en lugar de atraer (sección 6).

### Logístico: el ritmo por individuo baja en línea recta

**Definición 3.4** (ecuación logística). La **ecuación logística** (*logistic equation*) es

$$
P'=rP\Big(1-\frac PK\Big),\qquad r>0,\ K>0.\tag{3.2}
$$

$r$ es la **tasa de crecimiento intrínseca** (*intrinsic growth rate*, el ritmo por individuo cuando hay poco) y $K$ la **capacidad de carga** (*carrying capacity*, lo que el medio sostiene).

**Observación 3.5** (La galería). **La logística** $P'=rP(1-P/K)$ entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí; su cosecha $P'=P(1-P)-h$ (la misma «pesca con cuota» de [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html)) es la sección 7. Con $r=K=1$ y $P_0=0{,}1$, $P(2)=0{,}450853$ y $P(5)=0{,}942826$.

*Diagrama: **Tres leyes de crecimiento.** Con la misma población inicial $0{,}1$ y el mismo techo $1$: la exponencial (a guiones) sube sin freno y se sale del dibujo; la limitada (negra) sube rápido al principio y se frena; la logística (azul) tiene forma de S, lenta al inicio, rápida en el medio y lenta al final.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-1))

Pierre-François Verhulst propuso la ecuación en 1838 para corregir el crecimiento exponencial de Malthus (1798) y le dio el nombre de «logística» en un trabajo de 1844 publicado en 1845.

*Diagrama: **La logística en el campo de direcciones** ($r=K=1$). Las flechas dependen solo de $P$, no de $t$: son iguales a lo largo de cada horizontal. Las rectas $P=0$ y $P=1$ son soluciones constantes (equilibrios). Toda solución entre $0$ y $1$ sube en forma de S; por encima de $1$ baja hacia $1$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-2))

**Proposición 3.6** (la solución logística). La solución de [(3.2)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-logistica) con $P(0)=P_0>0$ es

$$
P(t)=\frac{K}{1+\left(\frac K{P_0}-1\right)e^{-rt}}.\tag{3.3}
$$

Si $P_0>0$, $P(t)\to K$ cuando $t\to\infty$. Si $0<P_0<K$, la curva es creciente, con un único punto de inflexión (*inflection point*) en $P=K/2$, donde el crecimiento es máximo, $rK/4$. Si $P_0>K$, es decreciente y no tiene inflexión.

**Demostración · [Proposición 3.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-logistica-sol).** Separar variables divide por $P(1-P/K)$, así que se pierden las soluciones constantes $P=0$ y $P=K$ (que son equilibrios y se cuentan aparte). Con $0<P<K$:

$$
\int\frac{K\,dP}{P(K-P)}=\int\Big(\frac1P+\frac1{K-P}\Big)dP=\ln\Big|\frac P{K-P}\Big|=rt+C
$$

(fracciones parciales, repasadas en [Cálculo](https://aaramirez.github.io/mate-calculo/10-tecnicas-de-integracion.html)). Despejando, $\dfrac{P}{K-P}=A\,e^{rt}$ con $A=\dfrac{P_0}{K-P_0}$, y de ahí $P=\dfrac{K}{1+(K/P_0-1)e^{-rt}}$. El cálculo vale también si $P_0>K$: entonces $A<0$, el denominador $1+(K/P_0-1)e^{-rt}$ queda entre $0$ y $1$ (porque $K/P_0-1\in(-1,0)$) y $P>K$. Como $e^{-rt}\to0$, $P\to K$.

Para el signo de $P'$: es el de $P(1-P/K)$, positivo si $0<P<K$ y negativo si $P>K$. Para la inflexión, derivar $P'=rP(1-P/K)$ da $P''=r(1-2P/K)P'$; con $0<P<K$, $P'>0$, así que $P''$ cambia de signo solo en $P=K/2$, de positivo a negativo. Si $P>K$, $P'<0$ y $1-2P/K<0$, de modo que $P''>0$ siempre. El crecimiento $P'=rP(1-P/K)$ es una parábola en $P$ con máximo en $K/2$, de valor $rK/4$. $\blacksquare$

∎

Con $r=K=1$ y $P_0=0{,}1$, la mitad de la capacidad llega en $\ln9=2{,}197225$, el $90\,\%$ en $4{,}394449$ y el $95\,\%$ en $5{,}141664$. **Ninguna población real la obedece al pie de la letra**: acierta en la S y en el techo, y falla donde hay edades, estaciones o depredadores.

### Práctica (en la terminal): Ajustar una curva logística a la población de un país con datos del Banco Mundial

Vas a descargar la población de un país por la **API** (*Application Programming Interface*, interfaz de programación) pública del Banco Mundial y ajustar la curva [(3.3)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-logistica-sol) con `curve_fit`. Usa la carpeta `edo` del [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), con el entorno activado.

```
# Windows
cd $HOME\edo
.venv\Scripts\activate

# macOS y Linux
cd ~/edo
source .venv/bin/activate
```

1. Guarda este programa como `logistica_ajuste.py` dentro de la carpeta. Los datos vienen de `api.worldbank.org`; si no hay red, el programa lo dice y termina.

```
"""Ajusta una curva logística a la población de un país (datos abiertos del Banco Mundial).

Uso: python logistica_ajuste.py [CÓDIGO]   (por defecto COL; prueba también MEX, ESP, ARG, KOR)
"""
import sys
import json
import urllib.request

import numpy as np
import matplotlib.pyplot as plt
from scipy.optimize import curve_fit

sys.stdout.reconfigure(encoding="utf-8")
pais = sys.argv[1] if len(sys.argv) > 1 else "COL"
url = f"https://api.worldbank.org/v2/country/{pais}/indicator/SP.POP.TOTL?format=json&per_page=100"

try:
    with urllib.request.urlopen(url, timeout=30) as r:
        datos = json.load(r)[1]
except Exception as e:
    sys.exit(f"No pude descargar los datos ({e}). Revisa tu conexión o el código del país.")

serie = sorted((int(d["date"]), d["value"]) for d in datos if d["value"] is not None)
anios = np.array([a for a, _ in serie], float)
pob = np.array([v for _, v in serie], float) / 1e6  # millones de personas
t = anios - anios[0]
print(f"{pais}: {len(t)} años, de {int(anios[0])} a {int(anios[-1])}; {pob[0]:.2f} → {pob[-1]:.2f} millones")

def logistica(t, K, r, P0):
    return K / (1 + (K / P0 - 1) * np.exp(-r * t))

def ajusta(n):
    """Ajusta con los primeros n datos y devuelve (K, r, P0)."""
    p, _ = curve_fit(logistica, t[:n], pob[:n], p0=[2 * pob[n - 1], 0.03, pob[0]], maxfev=20000)
    return p

completo = ajusta(len(t))
recortado = ajusta(len(t) - 10)
for nombre, p in (("todos los años", completo), ("sin los últimos 10", recortado)):
    K, r, P0 = p
    print(f"{nombre:>20}: K = {K:8.2f} millones   r = {r:.4f} por año   P0 = {P0:.2f}   (mitad de K en {anios[0] + np.log(K / P0 - 1) / r:.1f})")

plt.figure(figsize=(8, 4.5))
plt.plot(anios, pob, "k.", label="datos")
tt = np.linspace(0, t[-1] + 60, 400)
plt.plot(anios[0] + tt, logistica(tt, *completo), label="ajuste con todos los años")
plt.plot(anios[0] + tt, logistica(tt, *recortado), "--", label="ajuste sin los últimos 10")
plt.axvline(anios[-10], color="0.7", lw=1)
plt.xlabel("año")
plt.ylabel("millones de personas")
plt.legend()
plt.tight_layout()
plt.savefig("logistica_ajuste.png", dpi=120)
plt.show()
```

2. Ejecútalo con Colombia (el código por defecto) y después con España.

```
python logistica_ajuste.py
python logistica_ajuste.py ESP
```

Con los datos del 25 de diciembre de 2026 (la serie se actualiza cada año y tus cifras pueden moverse), imprimió esto y guardó `logistica_ajuste.png`:

```
COL: 66 años, de 1960 a 2025; 15.61 → 53.43 millones
      todos los años: K =    70.18 millones   r = 0.0362 por año   P0 = 15.79   (mitad de K en 1994.1)
  sin los últimos 10: K =    66.90 millones   r = 0.0378 por año   P0 = 15.65   (mitad de K en 1991.4)
ESP: 66 años, de 1960 a 2025; 30.45 → 49.36 millones
      todos los años: K =   81.81 millones   r = 0.0138 por año   P0 = 31.04   (mitad de K en 1995.6)
  sin los últimos 10: K =  331.32 millones   r = 0.0084 por año   P0 = 31.29   (mitad de K en 2230.0)
```

**Qué observar:** en Colombia, quitar diez años mueve la capacidad estimada de $70{,}18$ a $66{,}90$ millones: el ajuste es estable porque los datos ya muestran el frenado. En España salta de $81{,}81$ a $331{,}32$ millones: sin los últimos años la serie parece casi exponencial y **$K$ queda casi sin determinar**. Un ajuste logístico informa sobre $K$ solo cuando los datos ya pasaron la inflexión. Prueba `MEX` o `KOR` y mira dónde cae la «mitad de $K$» respecto de los datos.

## Epidemias: el modelo SI

Un rumor, un virus que nunca se cura o un producto que cada cliente le cuenta a otro siguen la misma regla: para contagiarse hay que encontrar a alguien contagiado. En el **modelo SI** (*SI model*, de *susceptible* e *infectado*) un pueblo de $N$ personas se divide en susceptibles $S$ e infectados $I$, y nadie se cura.

**Observación 3.7** (La galería). **La epidemia SI** $I'=\beta I(1-I/N)$, con $N=200$, $\beta=0{,}5$ por día e $I_0=1$, entra aquí. Vuelve en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html) como **SIR** (*susceptible-infected-recovered*, susceptible-infectado-recuperado), donde los infectados se curan.

Cada infectado encuentra personas al azar, y una fracción $S/N$ son susceptibles. Si $\beta$ es el número de encuentros contagiosos por infectado y por día cuando todos son susceptibles, los contagios nuevos por día son $\beta\,I\,S/N$. Con $S=N-I$:

$$
I'=\beta I\Big(1-\frac IN\Big),\qquad I(t)=\frac{N}{1+\left(\frac N{I_0}-1\right)e^{-\beta t}}.\tag{3.4}
$$

Es la logística, con $K=N$ y $r=\beta$: se resuelve con la [Proposición 3.6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-logistica-sol). Con los valores de la galería, $I(t)=200/(1+199e^{-0{,}5t})$, la mitad del pueblo ($100$ personas) se contagia en $\ln199/\beta=10{,}586610$ días, $I(10)=85{,}4390$, llega a $190$ (el $95\,\%$) en $16{,}4755$ días y el ritmo máximo es $\beta N/4=25$ contagios por día, justo en la mitad.

*Diagrama: **El modelo SI de un pueblo de 200.** Arriba, la curva de contagiados: lenta al inicio, rápida alrededor del día $10{,}59$ y lenta al final. Abajo, la velocidad $I'$ según cuántos hay ya: nula en $I=0$ (hueco, inestable) y en $I=200$ (lleno, estable) y máxima en $I=100$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-3))

La fórmula describe un pueblo **grande**. En uno de 200 hay azar: el primer contagio tarda un tiempo aleatorio. El laboratorio simula el contagio persona por persona.

> **Laboratorio interactivo: El modelo SI con semilla: simula un pueblo de 200 personas con contagios al azar, repite con varias semillas y compara el promedio con la curva logística**
>
> Cada simulación sigue la regla del modelo, pero cada contagio llega tras un tiempo aleatorio (el método exacto de Gillespie). Arranca con $\beta=0{,}5$, $I_0=1$ y la **semilla** (*seed*: el número que fija los «dados», de modo que dos personas con la misma semilla ven lo mismo) $2026$. Pulsa «Cincuenta más» varias veces y mira cómo el promedio de las simulaciones (a guiones) se compara con la curva del modelo (verde) y qué forma tiene el histograma. Cambia $\beta$ o $I_0$ y luego «Otra semilla».
>
> Cada simulación contagia persona por persona con la misma regla que el modelo, pero tirando los dados. Arriba, las curvas; abajo, en qué día cada una llegó a 100 contagiados.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-1

Con la semilla $2026$ y $251$ simulaciones (la inicial y cinco «Cincuenta más»), los días hasta llegar a $100$ contagiados promedian $11{,}77$, con desviación $2{,}68$, contra $10{,}586610$ del modelo; y el promedio de $I$ en $t=10$ es $69{,}51$ contra $85{,}44$. Dos lecciones. Primera: **el modelo determinista es el comportamiento típico, no el promedio exacto**: los primeros contagios, pocos y azarosos, deciden cuándo despega todo, y eso corre la S hacia la derecha (aquí, $1{,}18$ días) aunque se repita muchas veces. Segunda: la **forma** de la S se conserva, y mejora cuando el pueblo es más grande. Esta simulación exacta por eventos aleatorios se conoce como algoritmo de Gillespie. Una epidemia real, donde los enfermos sanan, pide el SIR del [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html); su aplicación está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/14-aplicaciones.html).

## Problemas de mezclas y circuitos RC

### El tanque de salmuera

**Observación 3.8** (La galería). **El tanque de salmuera** (100 L, entran $5$ L/min con $2$ g/L, salen $5$ L/min, $x(0)=0$) entra aquí. Vuelve en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html) y, como dos tanques acoplados, en el [cap. 10](https://aaramirez.github.io/mate-ecuaciones-diferenciales/10-sistemas-lineales.html).

Un tanque de $100$ L tiene agua pura. Entra salmuera de $2$ g/L a $5$ L/min y la mezcla bien agitada sale a $5$ L/min. ¿Cuánta sal $x(t)$, en gramos, hay a los $t$ minutos? La regla es un **balance**: lo que cambia es lo que entra menos lo que sale. Entra $5\ \text{L/min}\times2\ \text{g/L}=10$ g/min. Sale, por litro, la concentración del tanque, $x/100$ g/L, por los $5$ L/min: $x/20$ g/min. Los litros se cancelan y quedan gramos por minuto:

$$
x'=10-\frac x{20},\qquad x(0)=0.\tag{3.5}
$$

Es la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=10$ y $b=1/20$: $x(t)=200(1-e^{-t/20})$. La constante de tiempo es $\tau=20$ min y la meta, $a/b=200$ g, es justo $100\ \text{L}\times2\ \text{g/L}$: el tanque termina con la concentración de lo que entra. Con $x(20)=126{,}424112$ g ($63{,}2\,\%$ de la meta) y el $95\,\%$ a los $20\ln20=59{,}9146$ min, se ve que en una hora el tanque está casi en equilibrio. Si salen $3$ L/min, el volumen cambia y el coeficiente deja de ser constante: se resuelve con el factor integrante del [cap. 2](https://aaramirez.github.io/mate-ecuaciones-diferenciales/02-metodos-de-primer-orden.html) (ejercicio 3).

### El circuito RC

Un **circuito RC** (*RC circuit*) tiene una fuente de voltaje $E$, una **resistencia** $R$ (*resistor*, que frena la corriente) y un **condensador** $C$ (*capacitor*, que acumula carga) en serie. Tres leyes: las caídas de voltaje suman el de la fuente, $E=V_R+V_C$ (Kirchhoff); $V_R=R\,I$ (Ohm, con $I$ la corriente en amperios); y el condensador guarda la carga $Q=C\,V_C$, con $I=Q'=C\,V_C'$. Sustituyendo,

$$
RC\,V_C'=E-V_C,\qquad V_C(0)=0.\tag{3.6}
$$

**Observación 3.9** (La galería). **El circuito RC** ($E=12$ V, $R=1$ kΩ, $C=1$ mF, así que $RC=1$ s) entra aquí. Vuelve en el [cap. 5](https://aaramirez.github.io/mate-ecuaciones-diferenciales/05-coeficientes-constantes.html) como **RLC** (resistencia, inductor y condensador) y en el [cap. 6](https://aaramirez.github.io/mate-ecuaciones-diferenciales/06-transformada-de-laplace.html).

Las unidades cuadran: $\Omega\cdot\text{F}=\text{s}$, así que $\tau=RC=1\,000\ \Omega\times0{,}001\ \text{F}=1$ s. La [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) da $V_C=E(1-e^{-t/RC})$, con $V_C(1)=7{,}585447$ V, $V_C(3)=11{,}402555$ V y el $99\,\%$ de $12$ V a los $\ln100=4{,}6052$ s. Al cerrar el interruptor la corriente inicial es $E/R=12$ mA y cae a cero a medida que el condensador se llena.

*Diagrama: **Misma ecuación, misma curva.** Arriba, un tanque de salmuera y un circuito RC, con sus ecuaciones $x'=10-x/20$ y $V_C'=12-V_C$. Abajo, la fracción del valor final contra $t/\tau$: $63\,\%$ en $\tau$, $86\,\%$ en $2\tau$, $95\,\%$ en $3\tau$ y $99\,\%$ en $5\tau$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-4))

| Sistema | Ecuación | $a$ | $b=1/\tau$ | Meta $a/b$ |
|---|---|---|---|---|
| Café | $T'=2-0{,}1\,T$ | $kT_a=2$ °C/min | $0{,}1$ min⁻¹ | $20$ °C |
| Tanque | $x'=10-x/20$ | $10$ g/min | $\tfrac1{20}$ min⁻¹ | $200$ g |
| Circuito RC | $V_C'=12-V_C$ | $12$ V/s | $1$ s⁻¹ | $12$ V |

Tres fenómenos sin relación física comparten ecuación y curva. El modelo captura la **forma**: una entrada constante y una pérdida proporcional a lo acumulado. [Teoría de sistemas](https://aaramirez.github.io/teoria-de-sistemas/04-existencias-y-flujos.html) la generaliza a existencias y flujos.

> **En la práctica.** Un simulador de circuitos como **SPICE** (*Simulation Program with Integrated Circuit Emphasis*) integra numéricamente ecuaciones de esta forma, una por nodo; un filtro pasa-bajas (*low-pass filter*) es un circuito RC cuyo $\tau$ fija qué frecuencias deja pasar. En química, hidrología y farmacología, los modelos de **compartimentos** (*compartment models*) son redes de tanques como el de arriba. El método es siempre el balance de lo que entra y lo que sale.

## Caída libre en un medio resistente y la velocidad terminal

Un paracaidista cae y el aire lo frena. La **segunda ley de Newton** (*Newton's second law*) dice que masa por aceleración es la suma de las fuerzas. Actúan el **peso** $mg$, hacia abajo, y la **resistencia del aire** $R(v)$ (*drag*), hacia arriba y creciente con la rapidez. Tomando $v$ hacia abajo,

$$
m\,v'=mg-R(v).\tag{3.7}
$$

Hay dos modelos habituales. La **resistencia lineal**, $R=c\,v$ con $c$ en kg/s, vale para velocidades pequeñas en un fluido espeso. La **cuadrática**, $R=k\,v^2$ con $k$ en kg/m, para velocidades altas en el aire, donde el objeto empuja el aire que tiene delante. Las unidades cuadran: $\text{kg/s}\cdot\text{m/s}=\text{N}$ y $\text{kg/m}\cdot\text{m}^2/\text{s}^2=\text{N}$.

**Observación 3.10** (La galería). **El paracaidista** ($m=80$ kg, $g=9{,}81$ m/s²; lineal con $c=15$ kg/s; cuadrático con $k=0{,}25$ kg/m) entra aquí y no vuelve en otros capítulos.

*Diagrama: **Fuerzas sobre el paracaidista.** Al soltarse ($v=0$) solo actúa el peso. A medida que $v$ crece, la resistencia (hacia arriba) crece y la fuerza neta disminuye. En la velocidad terminal la resistencia iguala al peso y la fuerza neta es cero.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-5))

La velocidad deja de cambiar cuando $v'=0$, es decir, cuando $R(v)=mg$. Es un **equilibrio** de la ecuación, que se llama **velocidad terminal** (*terminal velocity*): $v_t=mg/c$ en el modelo lineal y $v_t=\sqrt{mg/k}$ en el cuadrático. Con la galería, $v_t=80\cdot9{,}81/15=52{,}32$ m/s en el primero y $\sqrt{80\cdot9{,}81/0{,}25}=56{,}028564$ m/s en el segundo, del orden de $200$ km/h, la de una persona en caída libre. Son parecidas. La pregunta es otra: **¿cuál modelo llega antes al $95\,\%$ de su propia velocidad terminal?** Haz tu apuesta antes de calcular.

> **Laboratorio interactivo: Velocidad terminal: mueve la masa y los coeficientes y mira la velocidad acercarse a su límite**
>
> Elige tu apuesta: ¿qué modelo llega antes al $95\,\%$ de su velocidad terminal, el lineal ($c=15$ kg/s) o el cuadrático ($k=0{,}25$ kg/m)? Mientras apuestas puedes mover $m$, $c$ y $k$ y ver las velocidades terminales. «Soltar y comprobar» muestra las dos curvas, los tiempos y el veredicto. Después busca valores con los que gane el otro.
>
> Primero apuesta. Mientras tanto puedes mover la masa y los dos coeficientes y ver cómo cambian las velocidades terminales, sin ver todavía las curvas. Después de comprobar, las curvas siguen moviéndose con los deslizadores: busca valores con los que la otra gane.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-2

Ahora las soluciones. En el modelo lineal, $v'=g-(c/m)v$ es la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=g$ y $b=c/m$:

$$
v(t)=v_t\big(1-e^{-ct/m}\big),\qquad \tau=\frac mc.\tag{3.8}
$$

La constante de tiempo es $m/c=5{,}3333$ s, $v(10)=44{,}296468$ m/s, y el $95\,\%$ se alcanza en $\tau\ln20=15{,}9772$ s. El modelo cuadrático no es de ese tipo, pero se separa.

**Proposición 3.11** (la caída con resistencia cuadrática). La solución de $m\,v'=mg-kv^2$ con $v(0)=0$ es

$$
v(t)=v_t\tanh\!\Big(\frac{g\,t}{v_t}\Big),\qquad v_t=\sqrt{\frac{mg}{k}}.\tag{3.9}
$$

Llega al $95\,\%$ de $v_t$ en $t_{95}=\dfrac{v_t}{g}\operatorname{artanh}0{,}95$.

**Demostración · [Proposición 3.11](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-tanh).** Como $v_t^2=mg/k$, la ecuación es $v'=\dfrac kmv_t^2-\dfrac kmv^2=\dfrac kmv_t^2\big(1-\dfrac{v^2}{v_t^2}\big)$, y $k v_t^2/m=g$. Separar variables divide por $1-v^2/v_t^2$ y pierde las constantes $v=\pm v_t$; para $|v|<v_t$ (que es donde empieza $v(0)=0$):

$$
\int\frac{dv}{1-v^2/v_t^2}=v_t\operatorname{artanh}\frac v{v_t}=gt+C.
$$

Con $v(0)=0$, $C=0$ y $v=v_t\tanh(gt/v_t)$. La solución nunca llega a $v_t$ (la tangente hiperbólica es menor que $1$), de acuerdo con la unicidad: no puede cruzar la solución constante $v_t$. Despejando $\tanh(gt/v_t)=0{,}95$ sale $t_{95}$. $\blacksquare$

∎

Con la galería, $v(10)=52{,}749607$ m/s y $t_{95}=(56{,}028564/9{,}81)\operatorname{artanh}0{,}95=10{,}4620$ s: **gana el cuadrático**, contra $15{,}9772$ s del lineal. Pero no es una ley: con la misma masa y el mismo $k$ empatan en $c=22{,}9076$ kg/s, y con un $c$ mayor gana el lineal; con $k=0{,}1$ el cuadrático tarda $16{,}5418$ s. El tiempo de llegada depende de la ecuación **y** de los coeficientes; la velocidad terminal, solo de dónde se anula $f$.

*Diagrama: **Dos modelos de caída con la galería.** Velocidad contra tiempo: lineal (a guiones) y cuadrática (continua), con sus velocidades terminales a rayas y el $95\,\%$ de cada una marcado. Con estos valores el modelo cuadrático llega antes ($10{,}46$ s contra $15{,}98$ s).* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-6))

Sin resistencia el paracaidista llevaría $98{,}1$ m/s a los $10$ s y habría caído $490{,}5$ m; con resistencia cuadrática, $52{,}7$ m/s y $347{,}98$ m. El efecto del aire es enorme.

## Trayectorias ortogonales

Las líneas del campo eléctrico cortan a las equipotenciales en ángulo recto; el calor cruza las isotermas perpendicularmente; el agua baja por la máxima pendiente, perpendicular a las curvas de nivel de un mapa.

**Definición 3.12** (trayectorias ortogonales). Dada una familia de curvas $F(x,y,c)=0$ (una curva por cada valor de $c$), sus **trayectorias ortogonales** (*orthogonal trajectories*) son las curvas que cortan a cada miembro de la familia en ángulo recto, es decir, con tangentes perpendiculares.

Dos rectas con pendientes $m_1$ y $m_2$ son perpendiculares si y solo si $m_1m_2=-1$ (sus vectores $(1,m_1)$ y $(1,m_2)$ tienen producto escalar $1+m_1m_2=0$); una vertical y una horizontal son el caso que la fórmula no cubre.

**Proposición 3.13** (cómo se hallan). Si la familia cumple una ecuación diferencial $y'=m(x,y)$ (se obtiene derivando $F(x,y,c)=0$ y eliminando $c$), sus trayectorias ortogonales son las soluciones de $y'=-1/m(x,y)$.

**Demostración · [Proposición 3.13](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-metodo-ortogonal).** Por $(x_0,y_0)$ pasa una curva de la familia con pendiente $m(x_0,y_0)$; una que la corta ahí en ángulo recto tiene pendiente $-1/m(x_0,y_0)$. Una curva con esa pendiente en cada punto es una solución de $y'=-1/m(x,y)$. $\blacksquare$

∎

*Ejemplo.* La familia $y=cx^2$. Derivar: $y'=2cx$, y como $c=y/x^2$, $y'=2y/x$. La ortogonal cumple $y'=-x/(2y)$, que se separa: $2y\,dy=-x\,dx$, $y^2=-x^2/2+C$, es decir

$$
x^2+2y^2=k.\tag{3.10}
$$

Son elipses. Por $(1,1)$ pasa la parábola con $c=1$ y la elipse con $k=3$: en ese punto las pendientes son $2$ y $-1/2$, producto $-1$.

*Diagrama: **Parábolas y elipses.** Las parábolas $y=cx^2$ (continuas) y las elipses $x^2+2y^2=k$ (a guiones) se cortan en ángulo recto; cada cuadradito marca un cruce. La escala es la misma en los dos ejes, para que los ángulos no se deformen.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-7))

> **Laboratorio interactivo: Trayectorias ortogonales: elige una familia de curvas y mira a la página dibujar la familia perpendicular, con el ángulo recto marcado en cada cruce**
>
> Elige una de las ocho familias. La página muestra la ecuación diferencial que sale de eliminar $c$, la de la perpendicular y su solución, y dibuja las dos familias con un cuadrito de ángulo recto en cada cruce. Arrastra sobre el dibujo (o usa los deslizadores) para elegir una pareja concreta. La lectura mide el ángulo entre las tangentes en todos los cruces: debe dar $90^\circ$, salvo el error de dibujar con segmentos.
>
> Toca o arrastra sobre el dibujo para pasar la pareja de curvas por ese punto, o usa los dos deslizadores. El cuadrito grande marca el cruce de la pareja elegida.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-3

Las curvas del dibujo se trazan con segmentos, y por eso el ángulo medio sale entre $89{,}6^\circ$ y $90{,}0^\circ$ según la familia: lo que se mide es el error del dibujo, no del teorema. Un caso para mirar con cuidado: las circunferencias $x^2+y^2=c$ (su ecuación diferencial es $y'=-x/y$) tienen por ortogonales las rectas por el origen $y=kx$ (con $y'=y/x$). Donde la circunferencia tiene tangente horizontal ($m=0$, en $x=0$), la perpendicular es vertical y la fórmula $-1/m$ no se puede usar: por eso la recta $x=0$ no entra en la forma $y=kx$ y hay que añadirla a mano. Las ortogonales aparecen también en el **gradiente**: las curvas de nivel de una función y las que siguen su gradiente son ortogonales, fundamento geométrico del descenso de gradiente (*gradient descent*) con que se entrenan los modelos de aprendizaje automático (*machine learning*).

## Ecuaciones autónomas: equilibrios, la línea de fase y su estabilidad

Casi todos los modelos del capítulo tienen el lado derecho sin $t$: son de la forma $y'=f(y)$.

**Definición 3.14** (ecuación autónoma y equilibrio). Una ecuación **autónoma** (*autonomous*) es $y'=f(y)$, con $f$ de clase $C^1$ en un intervalo $I$. Un **equilibrio** (*equilibrium*, o punto crítico) es un $y^*$ con $f(y^*)=0$: la función constante $y(t)=y^*$ es solución.

Si $y(t)$ es solución, también lo es $y(t-c)$ (se verifica derivando): las soluciones no constantes son **desplazamientos horizontales** de unas pocas curvas, como en el campo de la logística.

La **línea de fase** (*phase line*) es el eje $y$ con los equilibrios marcados y, en cada tramo entre ellos, una flecha hacia donde $f>0$ o hacia el otro lado donde $f<0$. No hace falta resolver nada: el signo de $f$ dice hacia dónde va $y$.

Se clasifica por el signo de $f$ a cada lado. **Estable** (*stable*): de positivo a negativo, las vecinas se acercan; **inestable** (*unstable*): de negativo a positivo, se alejan; **semiestable** (*semi-stable*): mismo signo a los dos lados, se acercan por uno y se alejan por el otro. Se dibujan lleno, hueco y medio lleno. («Estable» aquí quiere decir que atrae; la estabilidad de Lyapunov, más general, está en el [cap. 12](https://aaramirez.github.io/mate-ecuaciones-diferenciales/12-estabilidad.html).)

La razón de que la línea de fase funcione la da el siguiente teorema.

**Teorema 3.15** (comportamiento de las soluciones de una autónoma). Sea $f\in C^1$ en un intervalo $I$ y $y(t)$ una solución de $y'=f(y)$ en $I$. Entonces: (a) $y$ es constante o estrictamente monótona; (b) una solución no constante nunca toma el valor de un equilibrio; (c) si una solución está definida y acotada para todo $t\ge0$, tiene un límite cuando $t\to\infty$, y ese límite es un equilibrio.

**Demostración · [Teorema 3.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-monotonia).** *Idea:* un equilibrio es una solución, y dos soluciones distintas no se cortan.

(b) Por el teorema de existencia y unicidad (enunciado en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html), demostrado en el [cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)), por cada punto pasa una sola solución. Si $y(t_1)=y^*$ con $f(y^*)=0$, la constante $y^*$ y $y$ coinciden en $t_1$: son la misma.

(a) Si $y$ no es constante, por (b) $f(y(t))\ne0$ para todo $t$. Como $f\circ y$ es continua y no se anula, tiene signo constante, y $y'$ también: $y$ es estrictamente monótona.

(c) Por (a), $y$ es monótona y acotada, así que tiene límite $L$. Si $f(L)\neq0$, digamos $f(L)>0$, por continuidad $f>\varepsilon>0$ en un entorno de $L$, y como $y(t)\to L$ hay $T$ tal que $y'(t)>\varepsilon$ para $t>T$: entonces $y(t)\ge y(T)+\varepsilon(t-T)\to\infty$, contra que $y$ es acotada. Igual si $f(L)<0$. Luego $f(L)=0$. $\blacksquare$

∎

Así, una solución que arranca entre dos equilibrios consecutivos se queda entre ellos, es monótona y converge al que marca el signo de $f$. Eso es toda la línea de fase.

*Diagrama: **Cómo analizar una ecuación autónoma $y'=f(y)$.** Cinco pasos: resolver $f(y)=0$, marcar los ceros y el signo de $f$ en cada tramo, clasificar cada equilibrio por el cambio de signo, dibujar las soluciones (monótonas, sin cruzar equilibrios) y responder a dónde va la solución que sale de $y(0)$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-8))

*Diagrama: **Un ejemplo con los tres tipos.** Para $y'=(y+1)(y-1)^2(2-y)/10$, arriba la gráfica de $f$ y la línea de fase: $y=-1$ es inestable (hueco), $y=1$ semiestable (medio lleno, $f>0$ a los dos lados) y $y=2$ estable (lleno). Abajo, las soluciones: las que salen entre $-1$ y $1$ suben y se acercan a $1$ sin pasarlo; las que salen entre $1$ y $2$ o por encima de $2$ van a $2$.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-9))

> **Laboratorio interactivo: Línea de fase: dibuja f(y) y la página pone las flechas y clasifica cada equilibrio**
>
> Elige una ecuación del menú y mueve su parámetro $a$, o elige «Dibujada» y arrastra los siete cuadrados sobre la gráfica para inventar tu propia $f$. La página marca los equilibrios con la convención del curso, pone las flechas del eje, calcula $f'$ en cada uno y dibuja las soluciones. Arranca en «Tres tipos», el ejemplo de arriba. Prueba la cúbica con $a$ positivo y negativo, el seno con empuje cuando $a$ pasa de $1$ y la parábola $y^2+a$ cuando $a$ cruza $0$.
>
> Cambia la ecuación y su parámetro, o elige «Dibujada» y arrastra los cuadrados en vertical sobre la gráfica. Las flechas del eje apuntan hacia donde va y.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-4

El criterio de la derivada para $f$ regular completa la imagen.

**Teorema 3.16** (estabilidad por el signo de f′). Sea $f\in C^1$ y $f(y^*)=0$. Si $f'(y^*)<0$, $y^*$ es estable: hay $\delta>0$ tal que toda solución con $|y(0)-y^*|<\delta$ tiende a $y^*$. Si $f'(y^*)>0$, es inestable: toda solución que arranca en $0<|y(0)-y^*|<\delta$ sale de $(y^*-\delta,y^*+\delta)$. Si $f'(y^*)=0$, la derivada no decide.

**Demostración · [Teorema 3.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-estabilidad-f).** Sea $f'(y^*)<0$. Por continuidad de $f'$ hay $\delta>0$ con $f'<0$ en $[y^*-\delta,y^*+\delta]$, así que $f$ es estrictamente decreciente ahí y, como $f(y^*)=0$, $f>0$ a la izquierda de $y^*$ y $f<0$ a la derecha. Una solución con $y(0)\in(y^*,y^*+\delta)$ tiene $y'<0$ mientras esté en ese tramo: decrece, no puede cruzar $y^*$ (teorema anterior, (b)) y no puede salir por arriba. Queda acotada, y una solución acotada se prolonga a todo $t\ge0$ ([cap. 9](https://aaramirez.github.io/mate-ecuaciones-diferenciales/09-existencia-y-unicidad.html)), así que por (c) tiene límite, que es un equilibrio en $[y^*,y(0)]$; el único es $y^*$. El lado izquierdo es simétrico. Si $f'(y^*)>0$, el argumento invertido da $f<0$ a la izquierda y $f>0$ a la derecha en $[y^*-\delta,y^*+\delta]$. Una solución que arranca a la derecha crece mientras esté en el tramo; si no saliera de él quedaría acotada y su límite sería un equilibrio en $(y^*,y^*+\delta]$, donde no hay ninguno ($f>0$). Luego sale. Si $f'(y^*)=0$ hay tres comportamientos posibles: $y'=-y^3$ es estable (la solución es $y_0/\sqrt{1+2y_0^2t}\to0$), $y'=y^3$ es inestable ($y_0/\sqrt{1-2y_0^2t}$ explota) e $y'=y^2$ es semiestable. $\blacksquare$

∎

Un dato más, gratis: por la regla de la cadena, $y''=f'(y)\,y'=f'(y)f(y)$. La concavidad se lee sin resolver, y las inflexiones están donde $f'(y)=0$ entre equilibrios, como en $P=K/2$ en la logística.

## La cosecha y la bifurcación: cuándo una población deja de tener equilibrio

Una flota pesquera saca cada año una cantidad fija $h$ de un caladero cuya población crece como en la logística. Con $r=K=1$ (la población medida en fracciones de la capacidad):

$$
P'=P(1-P)-h.\tag{3.11}
$$

¿Cuánto se puede sacar sin acabar con la población? Antes de leer la respuesta, búscala.

> **Laboratorio interactivo: La logística con cosecha: mueve la tasa de cosecha y mira cómo los dos equilibrios se acercan, se juntan y desaparecen**
>
> Apuesta primero: ¿cuál es la mayor cuota $h$ para la que todavía hay un equilibrio? Después sube la cuota de a poco desde $h=0{,}2$ y mira la gráfica de $f(P)$, sus ceros y las soluciones. Fíjate también en qué le pasa a una población que parte por debajo del equilibrio inferior, aun con una cuota «moderada». Cuando creas tener el límite, comprueba tu apuesta: aparece entonces el diagrama de bifurcación.
>
> Sube la cuota de a poco, mira cuándo se acercan los dos equilibrios y qué pasa con una población que está por debajo del inferior. Cuando creas haber hallado el límite, comprueba tu apuesta: entonces aparece el diagrama de bifurcación.
>
> Se usa en la página: https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-lab-5

**Observación 3.17** (La galería). **La logística con cosecha** $P'=P(1-P)-h$ entró en el [cap. 1](https://aaramirez.github.io/mate-ecuaciones-diferenciales/01-que-es-una-ecuacion-diferencial.html) y vuelve aquí. Es la misma «pesca con cuota» de [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/02-flujos-en-la-recta.html), con cuota crítica $h_c=\tfrac14$. Con $h=0{,}2$ los equilibrios son $0{,}276393$ y $0{,}723607$.

**Proposición 3.18** (la cuota crítica). Para $0<h<\tfrac14$, [(3.11)](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#eq:ed03-cosecha) tiene dos equilibrios, $P_\pm=\tfrac12\pm\tfrac12\sqrt{1-4h}$, con $P_-$ inestable y $P_+$ estable. Para $h=\tfrac14$ tiene uno solo, $P^*=\tfrac12$, semiestable. Para $h>\tfrac14$ no tiene ninguno y toda población se extingue en tiempo finito.

**Demostración · [Proposición 3.18](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-cuota-critica).** Los equilibrios son las raíces de $P^2-P+h=0$ (cambiando el signo de $f$): $P=\tfrac12\pm\tfrac12\sqrt{1-4h}$, dos reales distintas si $h<\tfrac14$, una doble si $h=\tfrac14$ y ninguna real si $h>\tfrac14$. Como $f'(P)=1-2P$, $f'(P_\pm)=\mp\sqrt{1-4h}$: $P_+$ es estable y $P_-$ inestable por el [Teorema 3.16](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-estabilidad-f). Con $h=\tfrac14$, $f(P)=-(P-\tfrac12)^2\le0$ tiene el mismo signo a los dos lados, y el equilibrio es semiestable. Si $h>\tfrac14$, $P(1-P)\le\tfrac14$ para todo $P$ (máximo de la parábola), luego $P'\le-(h-\tfrac14)<0$: $P(t)\le P_0-(h-\tfrac14)t$, que llega a $0$ en a lo más $P_0/(h-\tfrac14)$. $\blacksquare$

∎

La respuesta, $h_c=\tfrac14$, es el máximo de $P(1-P)$: lo más que la población puede reponer, con la mitad de la capacidad. Tres lecciones. **Primera:** con $h=h_c$ el equilibrio es semiestable y cualquier caída por debajo de $\tfrac12$ lleva a la extinción. **Segunda:** antes del límite también hay riesgo: una población menor que $P_-$ colapsa aunque la cuota sea «sostenible». Con $h=0{,}2$, una inicial de $0{,}25$ desaparece en $t=4{,}3041$ y una de $0{,}3$ se recupera hacia $0{,}723607$. **Tercera:** el cambio es brusco: los equilibrios se acercan ($P_+-P_-=\sqrt{1-4h}\to0$), chocan en $h_c$ y desaparecen.

*Diagrama: **El diagrama de bifurcación de la cosecha.** Los equilibrios contra la cuota $h$: la rama estable (verde, continua) y la inestable (roja, a guiones) se acercan, se juntan en $h=\tfrac14$ en un punto semiestable y desaparecen. A la derecha no hay equilibrio y todas las flechas van hacia abajo. La vertical en $h=0{,}2$ marca los equilibrios del laboratorio.* ([ver el diagrama](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#03-diagrama-10))

Ese cambio en el número de equilibrios al mover un parámetro es una **bifurcación** (*bifurcation*), y esta es la **bifurcación silla-nodo** (*saddle-node bifurcation*): su teoría general, con las otras bifurcaciones de la recta, está en [Sistemas dinámicos](https://aaramirez.github.io/mate-sistemas-dinamicos/03-bifurcaciones-en-la-recta.html). Cerca del límite, además, el sistema se vuelve lento: el tiempo que tarda en recuperarse de un empujón es $1/|f'(P_+)|=1/\sqrt{1-4h}$, que vale $1{,}2910$ con $h=0{,}1$, $2{,}2361$ con $h=0{,}2$ y $5{,}0000$ con $h=0{,}24$. Si $h$ supera $h_c$, la extinción llega en un tiempo finito: con $a=\sqrt{h-1/4}$, separando variables sale

$$
T=\frac1a\Big[\arctan\frac{P_0-\tfrac12}{a}+\arctan\frac1{2a}\Big],\tag{3.12}
$$

que, desde $P_0=1$, vale $27{,}4680$ con $h=0{,}26$, $10{,}2883$ con $h=0{,}3$ y $3{,}1416$ con $h=0{,}5$, y crece como $\pi/a$ al acercarse a $h_c$. (El modelo no es realista en los detalles: cuando $P=0$ la ecuación seguiría restando; una captura real se detiene.)

> **En la práctica.** Esta ecuación es el núcleo de los **modelos de producción excedente** (*surplus production models*) de la ciencia pesquera, que se ajustan a datos de capturas y esfuerzo. Las ecuaciones del capítulo se integran en el computador con `scipy.integrate.solve_ivp` (por omisión, **RK45**, el método de Runge-Kutta de órdenes 4 y 5) y se resuelven de forma simbólica con `sympy.dsolve`; el análisis cualitativo no necesita ninguno de los dos.

## Ejercicios

**Ejercicio 3.1** ★☆☆. Un fósil conserva el $30\,\%$ de su carbono 14 original. Con la vida media de $5730$ años, ¿qué edad tiene?

**Pista.** Usa $N(t)=N_0e^{-kt}$ con $k=\ln2/5730$ y despeja $t$ de $N/N_0=0{,}3$.

**Solución.** $t=\ln(1/0{,}3)/k=1{,}203973/(1{,}209681\cdot10^{-4})=9\,952{,}8$ años, es decir unos $9\,950$ años.

**Ejercicio 3.2** ★☆☆. El condensador de la galería ($E=12$ V, $RC=1$ s) está cargado a $12$ V y se desconecta la fuente ($E=0$). ¿En cuánto tiempo baja a $1$ V?

**Pista.** Ahora $V_C'=-V_C$, la [Proposición 3.3](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-lineal-cte) con $a=0$ y $b=1$.

**Solución.** $V_C=12e^{-t}$; $12e^{-t}=1$ da $t=\ln12=2{,}4849$ s. Después de $1$ s queda $12e^{-1}=4{,}4146$ V.

**Ejercicio 3.3** ★★☆. En el tanque de la galería, salen $3$ L/min en lugar de $5$ (entran $5$ L/min con $2$ g/L). Plantea y resuelve la ecuación y calcula la sal y la concentración a los $50$ min.

**Pista.** El volumen es $V(t)=100+2t$ y la sal que sale es $3\,x/V$. Multiplica por $V^{3/2}$ y reconoce una derivada exacta.

**Solución.** $x'=10-\dfrac{3x}{100+2t}$. Con $\mu=(100+2t)^{3/2}$, $(\mu x)'=10(100+2t)^{3/2}$, así que $\mu x=2(100+2t)^{5/2}+C$, y $x(0)=0$ da $C=-2\cdot100^{5/2}$. Entonces $x=2(100+2t)-2\cdot100^{5/2}(100+2t)^{-3/2}$. En $t=50$ el volumen es $200$ L: $x=400-200\,000/200^{3/2}=329{,}2893$ g, con concentración $1{,}6464$ g/L (todavía por debajo de los $2$ g/L de la entrada).

**Ejercicio 3.4** ★★☆. Halla las trayectorias ortogonales de la familia $y=c\,e^{-x^2}$ y comprueba el ángulo en el punto $(1,e^{-1})$.

**Pista.** Elimina $c$: $y'=-2xy$. La perpendicular es $y'=1/(2xy)$, que se separa.

**Solución.** La ortogonal cumple $2y\,dy=dx/x$, de donde $y^2=\ln|x|+k$. Por $(1,e^{-1})$ pasa la curva con $c=1$, de pendiente $-2e^{-1}$, y la ortogonal con $k=e^{-2}$, de pendiente $1/(2\cdot1\cdot e^{-1})=e/2$. El producto es $-2e^{-1}\cdot e/2=-1$.

**Ejercicio 3.5** ★★☆. Resuelve $y'=-y^3$ y $y'=y^3$ con $y(0)=y_0>0$ y compara con la clasificación del equilibrio $y^*=0$ (donde $f'(0)=0$).

**Pista.** Separa: $dy/y^3=\mp dt$, así que $-1/(2y^2)=\mp t+C$.

**Solución.** Para $y'=-y^3$: $y=y_0/\sqrt{1+2y_0^2t}$, que tiende a $0$ para todo $y_0$ (estable). Para $y'=y^3$: $y=y_0/\sqrt{1-2y_0^2t}$, que explota en $t=1/(2y_0^2)$ (inestable). Con $f'(0)=0$ en los dos, la derivada no decide; sí lo hace el signo de $f$.

**Ejercicio 3.6** ★★☆. Con resistencia cuadrática y la galería, demuestra que la distancia recorrida es $s(t)=\dfrac{v_t^2}{g}\ln\cosh\dfrac{gt}{v_t}$ y calcula $s(10)$.

**Pista.** $s'=v=v_t\tanh(gt/v_t)$ y $\int\tanh u\,du=\ln\cosh u$.

**Solución.** $s=\int_0^tv_t\tanh(g\tau/v_t)\,d\tau=\dfrac{v_t^2}{g}\ln\cosh\dfrac{gt}{v_t}$ (porque $s(0)=0$). Con $v_t=56{,}028564$: $s(10)=347{,}9819$ m, contra $490{,}5$ m sin aire. Con el modelo lineal de la galería la caída en $10$ s es $286{,}9522$ m.

**Ejercicio 3.7** ★★★. Se cosecha una fracción fija en lugar de una cantidad fija: $P'=P(1-P)-EP$. (a) Halla los equilibrios y su estabilidad según $E$. (b) Compara con la cosecha $h$ de la galería: ¿hay un colapso como el de $h>\tfrac14$?

**Pista.** Saca $P$ de factor: $P'=P(1-E-P)$. La captura en equilibrio es $E\,P^*$.

**Solución.** (a) Equilibrios $0$ y $1-E$. $f'(P)=1-E-2P$: $f'(0)=1-E$, $f'(1-E)=-(1-E)$. Si $E<1$, $0$ es inestable y $P^*=1-E$ estable; si $E>1$, $0$ es el único equilibrio no negativo y es estable. (b) No hay colapso: $P^*=1-E$ baja de forma continua hasta $0$ al subir $E$ hasta $1$, y no hay un umbral inferior. La captura $E(1-E)$ es máxima en $E=\tfrac12$ con valor $\tfrac14$, el mismo rendimiento máximo. Con la misma captura de $0{,}16$ (por ejemplo $E=0{,}2$ contra $h=0{,}16$) la población estable es $0{,}8$ en ambos casos, pero con cuota fija una población bajo $0{,}2$ colapsa y con fracción fija no.

**Ejercicio 3.8** ★★★. Demuestra que en la logística, si $P_0>K$, la solución es decreciente, convexa y tiende a $K$ por arriba. ¿En qué se diferencia el caso $0<P_0<K/2$ del caso $K/2<P_0<K$?

**Pista.** Usa $P''=r(1-2P/K)P'$ y el [Teorema 3.15](https://aaramirez.github.io/mate-ecuaciones-diferenciales/03-modelos-de-primer-orden.html#ed03-monotonia).

**Solución.** Si $P_0>K$, $P'=rP(1-P/K)<0$ mientras $P>K$, y $P$ no puede cruzar $K$ (equilibrio), así que $P$ decrece y es acotada por $K$ por abajo: converge a $K$. En ese rango, $1-2P/K<0$ y $P'<0$, luego $P''>0$: convexa. Si $0<P_0<K/2$ hay una inflexión (la curva pasa por $K/2$, es una S completa); si $K/2<P_0<K$ la solución ya está en el tramo cóncavo y no tiene inflexión: solo crece frenando.

## Con la IA

### Prompt para la IA: Ponme a prueba: línea de fase

```
Dame diez ecuaciones autónomas $y'=f(y)$ de dificultad creciente (con equilibrios simples, dobles y sin equilibrios). Para cada una yo diré dónde están los equilibrios, cuáles son estables y a dónde va una condición inicial dada. Corrige mi respuesta y dime si miré el signo de $f$ o solo la derivada.
```

### Prompt para la IA: Revisa mi modelo

```
Te describo un fenómeno (un depósito de agua, una batería, una población de usuarios) y mi ecuación $y'=f(y)$. Señala si las unidades cuadran y qué supuesto es el más dudoso, sin resolverla tú.
```

## La idea clave

Los modelos de este capítulo (la logística, el contagio SI, el tanque, el circuito y la caída) tienen una sola variable y no dependen del tiempo; sus fórmulas existen, pero no hacen falta para saber su destino. Los equilibrios son los ceros de $f$, y el signo de $f$ en cada tramo dice hacia dónde va la solución: las soluciones son monótonas y no cruzan los equilibrios, y el signo de $f'$ decide la estabilidad cuando no es cero. **Sin resolver la ecuación, el signo de $f$ entre los equilibrios dice hacia dónde va cada solución.**

## Pruébate

### Pruébate

- **¿Qué distingue la logística de la exponencial?**
  Respuesta: El ritmo por individuo baja hasta cero en $K$, así que la población se estabiliza.
- **¿Por qué el modelo SI es una logística?**
  Respuesta: Los contagios nuevos son $\beta IS/N$ con $S=N-I$: $K=N$ y $r=\beta$.
- **¿Qué tienen en común el tanque, el circuito RC y el café?**
  Respuesta: Todos son $y'=a-by$ y tienden a $a/b$ con constante de tiempo $1/b$.
- **¿Cómo se halla la velocidad terminal sin resolver?**
  Respuesta: Es el equilibrio: $R(v)=mg$.
- **¿Cómo se hallan trayectorias ortogonales?**
  Respuesta: Se elimina $c$ para tener $y'=m(x,y)$, se cambia por $-1/m$ y se resuelve.
- **Si $f'(y^*)=0$, ¿es estable $y^*$?**
  Respuesta: No se sabe: hay que mirar el signo de $f$ (como en $-y^3$, $y^3$ y $y^2$).
- **¿Qué pasa con $P'=P(1-P)-h$ al pasar $h$ de $0{,}24$ a $0{,}26$?**
  Respuesta: Los equilibrios se juntan en $\tfrac14$ y desaparecen: hay extinción.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la ecuación de Gompertz y por qué se usa en lugar de la logística para modelar el crecimiento de tumores?
   Pista: busca «Gompertz growth model tumor».
2. ¿Qué es el efecto Allee y cómo cambia la línea de fase de una población pequeña?
   Pista: busca «Allee effect strong weak».
3. ¿Cómo se modela la concentración de un medicamento en la sangre con un solo compartimento?
   Pista: busca «one-compartment pharmacokinetic model».
4. ¿Qué ecuación de primer orden describe el vaciado de un tanque por un orificio (ley de Torricelli) y cuánto tarda en vaciarse?
   Pista: busca «Torricelli's law tank draining».
5. ¿Cómo se estima la incertidumbre de los parámetros que devuelve `curve_fit`?
   Pista: busca «scipy curve_fit covariance pcov standard error».

## Para saber más

### Para saber más

- [Logistic function](https://en.wikipedia.org/wiki/Logistic_function) · la curva logística, su historia desde Verhulst y sus usos, en inglés
- [Terminal velocity](https://en.wikipedia.org/wiki/Terminal_velocity) · la velocidad terminal y las dos leyes de resistencia, en inglés
- [Orthogonal trajectory](https://en.wikipedia.org/wiki/Orthogonal_trajectory) · familias ortogonales y su cálculo, en inglés
- [Phase line](https://en.wikipedia.org/wiki/Phase_line_%28mathematics%29) · la línea de fase de una ecuación autónoma, en inglés
- [RC circuit](https://en.wikipedia.org/wiki/RC_circuit) · el circuito RC, la constante de tiempo y el filtro pasa-bajas, en inglés
- [Radiocarbon dating](https://en.wikipedia.org/wiki/Radiocarbon_dating) · cómo se fecha con carbono 14, en inglés
- [Gillespie algorithm](https://en.wikipedia.org/wiki/Gillespie_algorithm) · la simulación exacta por eventos aleatorios del laboratorio SI, en inglés
- [API de indicadores del Banco Mundial](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392-about-the-indicators-api-documentation) · cómo consultar la serie de población de la práctica, en inglés
- [scipy.optimize.curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html) · el ajuste por mínimos cuadrados (least squares) de la práctica, en inglés
