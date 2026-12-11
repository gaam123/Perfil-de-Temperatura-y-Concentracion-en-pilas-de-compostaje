# Perfil-de-Temperatura-y-Concentracion-en-pilas-de-compostaje

1. **Descripción general del proyecto:**

Las pilas de compostaje son un método utilizado a escala semi-industrial para transformar residuos orgánicos en compost maduro mediante la descomposición aeróbica. En Chile, esta práctica representa una alternativa relevante frente al manejo tradicional de residuos, considerando que aproximadamente el 58 % de los residuos sólidos municipales corresponde a materia orgánica [1]. En este contexto,  las plantas de pilas de compostaje se enfrentan a desafíos como el control de externalidades (olores y humedad), restricciones climáticas (manejo de la humedad frente a precipitaciones o climas secos), contaminación de residuos orgánicos, falta de presupuesto y como último, la acumulación extrema de calor provocando que las pilas lleguen a temperaturas de inhibición de la actividad biológica. La acumulación de calor en las pilas de compostaje, la actividad de microorganismos aeróbicos y la oxidación de la materia orgánica generan calor, provocando un aumento de temperatura en su interior. Una acumulación excesiva puede generar condiciones desfavorables para el proceso e incluso favorecer fenómenos de auto calentamiento y combustión [2].

2. **Declaración uso de IA:**

Se hizo uso de Inteligencia artificial (Gemini, ChatGPT) para la investigación y busqueda de fuentes, para la revisión de código, para la redacción de ecuaciones en formato LaTeX, y para revisar el cumplimiento con la rúbrica. No se hizo uso de la IA para el código de manera generativa, sino que en la resolución de problemas técnicos, orientación para el procedimiento y debugging, según indica el reglamento del curso. Gran parte del código fue reutilizado desde el curso en Coursera "Transferencia de momentum, calor y masa computacional".

3. **Descripción del problema y modelo:**

Para la modelación del problema se optará por el caso 1-D transiente, en el cual el perfil de temperatura y de masa están acoplados. Se tomará una pila de compostaje de altura H = 2.5 [m], en contacto con el suelo y con la atmósfera en la superficie superior. Se asumirá que el perfil de humedad es constante en toda la pila, por lo que la transferencia de masa se hará en cuanto al oxígeno. El modelo será unidimensional, por lo que el transporte de calor y el consumo de oxígeno se verá en el eje y, despreciando los componentes horizontales. Al ser un sistema transiente las variables dependen tanto como del tiempo como la posición vertical:T=T(y,t),  C=CO2(y,t). Se tomará la pila como un sólido estático, por lo que el principal mecanismo de calor dentro de la pila será por conducción, en el cual habrá generación volumétrica debido a las reacciones exotérmicas de los microorganismos y la oxidación de la materia orgánica, las dos fuentes usan el oxígeno en sus reacciones.
En la superficie superior habrá intercambio por convección, y se asumirá el suelo como una superficie adiabática que no influye en el balance.
En cuanto a la transferencia del oxígeno se modelará mediante difusión que sigue la Ley de Fick, con flujo convectivo despreciable y se asume que la superficie en contacto con la atmósfera mantiene la concentración de oxígeno constante en esa región.

Las ecuaciones gobernantes de los perfiles del sistema son:

Energía: 

$$
(\rho c_p)\frac{\partial T}{\partial t}=k_{ef}\frac{\partial^2 T}{\partial y^2}+q_{gen}
$$

Masa:

$$
(\epsilon)_{g}\frac{\partial C}{\partial t}=D_{ef}\frac{\partial^2 C}{\partial y^2}-r_{O2}
$$

Las dos ecuaciones se encuentran acopladas debido justamente a los aportes de las reacciones en cada uno, donde la temperatura afecta al consumo de oxígeno y el oxígeno afecta la generación de Temperatura. Como cada una depende de la otra se tendrá que actualizar ambas variables de forma consistente.

Las condiciones de borde e iniciales son:

$$
\begin{aligned}
\text{1. Base adiabática:} & \left.\frac{\partial T}{\partial y}\right|_{y=0} = 0 \\
\text{2. Convección en superficie superior:} & \quad -k_{\text{ef}}\left.\frac{\partial T}{\partial y}\right|_{y=H} = h\left[T(H,t) - T_\infty\right] \\
\text{3. Base impermeable:} & \quad \left.\frac{\partial C}{\partial y}\right|_{y=0} = 0 \\
\text{4. Concentración ambiental:} & \quad C(H,t) = C_\infty \\
\text{5. Temperatura inicial:} & \quad T(y,0) = T_0 \\
\text{6. Concentración inicial:} & \quad C(y,0) = C_0
\end{aligned}
$$

4. **Esquema gráfico**

Sistema original, unidimensional, con difusión y conducción en sentidos opuestos y con base impermeable.

<img width="622" height="487" alt="image" src="https://github.com/user-attachments/assets/b51137d5-deda-49f8-aff7-6c09bc963ac1" />

Representación de propuesta con sopladores y termostáto.

<img width="937" height="501" alt="image" src="https://github.com/user-attachments/assets/55cb6ef9-e1f6-4a4e-abc8-59350349d7db" />


5. **Descripción del método númerico**

Se implementó un modelo transiente unidimensional, debido a la naturaleza de la fuente de calor volumétrica y consumo de $O_2$ estas están acopladas de forma no lineal. 
En los pasos de discretización, primero se divide el dominio vertical de altura $H = 2{,}5\ \text{m}$ en $N = 101$ nodos iguales, mientras el tiempo avanza con paso uniforme $\Delta t$ hasta $t_{\text{max}}$. Luego, las derivadas temporales se aproximan con diferencias hacia adelante y las derivadas espaciales de segundo orden con diferencias centrales.

Quedando de la forma: 

$$
C_i^{(k+1)} = C_i^n + D_{ef} \Delta t \frac{C_{i-1}^{(k)} - 2C_i^{(k)} + C_{i+1}^{(k)}}{\epsilon \Delta y^2} - \frac{\Delta t}{\epsilon} r_{O_2}(T_i^{(k)}, C_i^{(k)})
$$

y

$$
T_i^{(k+1)} = T_i^n + k_{ef} \Delta t \frac{T_{i-1}^{(k)} - 2T_i^{(k)} + T_{i+1}^{(k)}}{\rho c_p \Delta y^2} + \frac{\Delta t q_{gen}}{\rho c_p}(T_i^{(k)}, C_i^{(k+1)})
$$

Para resolver este acoplamiento en el tiempo y en el espacio se emplea un esquema FTCS (Forward-Time Central-Space) en forma matricial con NumPy, combinado en cada paso temporal $\Delta t$ con una iteración de punto fijo (Picard) con índice $k$.
En cada iteración $k$, primero se actualiza el perfil de concentración de oxígeno $C_i^{(k+1)}$ a partir del estado anterior y las estimaciones iteradas $(T_i^{(k)}, C_i^{(k)})$, y luego se actualiza la temperatura $T_i^{(k+1)}$ empleando la nueva concentración $C_i^{(k+1)}$ y la estimación térmica $T_i^{(k)}$, para seguir al siguiente paso.

Este método es adecuado para estudiar la pila de compostaje porque la cinética con inhibición térmica y el acoplamiento con el oxígeno son no lineales, y la iteración de punto fijo dentro de cada paso resuelve esa problemática sin necesidad de linealizaciones complejas ni sistemas implícitos acoplados de gran tamaño. Al mismo tiempo, frente a los gradientes térmicos y de oxígeno que se desarrollan e de baja conductividad efectiva a lo largo de 7 a 14 días, la forma explícita en el tiempo resulta fácil de implementar, y estable para $\Delta t$ suficientemente pequeños.

6. **Análisis de independencia de grilla**

Para evaluar la independencia respecto de la discretización espacial, se realizaron simulaciones utilizando tres resoluciones: 51, 101 y 201 nodos, manteniendo constantes los parámetros físicos, las condiciones iniciales, las condiciones de borde y el paso temporal de 2 s. El tiempo total de simulación fue de 14 días.
Las variables que se seleccionaron para medir la independencia fueron: Temperatura máxima alcanzada en la pila y la concentración mínima alcanzada en la pila. Y se realizó sobre el sistema sin aireación. Los resultados obtenidos fueron:

| Nodos $N$ | $\Delta y\ [\text{m}]$ | $T_{\max}\ [^\circ\text{C}]$ | $C_{\text{base},\min}\ [\text{mol/m}^3]$ |
| :---: | :---: | :---: | :---: |
| 51 | $0{,}0500$ | $88{,}4104$ | $0{,}124211$ |
| 101 | $0{,}0250$ | $88{,}4246$ | $0{,}124053$ |
| 201 | $0{,}0125$ | $88{,}4315$ | $0{,}124013$ |

Con esto se decidió elegir el sistema con 101 nodos ya que aumentarlo a 201 solo propone una diferencia 0.00192 % y 0.03203 % en temperatura y concentración respectivamente. Por lo que se elige el modelo intermedio entre trabajo computacional y simpleza.

8. **Instrucciones para ejecutar el código**

El código se realizó en python 3.13.18 y se usaron las librerías "NumPy" versión 2.4.6 y "MatPlotLib" versión 3.10.0. Pero el mínimo para poder correr los códigos es Python 3.10+, NumPy 1.25+ y MatPlotLib 3.7+.
Para utilizar el código descargue el documento "notebook_codigo_compostaje.ipynb" desde el repositorio y ábralo en Google Colab o Jupyter Notebook. Para obtener los resultados y los gráficos corra las celdas en orden. Si se modifica alguna celda o dato se recomienda correr todas las celdas anteriores en orden para observar los resultados correctos. La primera celda pide importar NumPy y MatplotLib, los cuales son necesarios para el funcionamiento del resto del código. Si no están descargadas con la celda se puede usar "pip install numpy matplotlib" para hacerlo.

10. **Gráficos generados**

Se generan cuatro figuras principales en el Notebook que muestran la temperatura y concentración vs altura al final de cada día simulado en el caso original, y luego la temperatura y concentración vs tiempo con el modelo de aireación.
Para descargar o ver las figuras con más detalles entrar a la carpeta "figuras" del repositorio. En esta estarán las imágenes en formato PNG denominadas "grafico_temperatura_original.PNG", "grafico_concentracion_original.PNG", "grafico_temperatura_aireacion.PNG" y "grafico_concentracion_aireacion.PNG".

También las puede observar aquí en orden:

<img width="690" height="375" alt="grafico_temperatura_original" src="https://github.com/user-attachments/assets/76cf1978-ad65-454e-ad4a-d154f461fa1f" />

<img width="687" height="375" alt="grafico_concentracion_original" src="https://github.com/user-attachments/assets/11aff3f1-0e11-4869-be29-63894664e793" />

<img width="690" height="375" alt="grafico_temperatura_aireacion" src="https://github.com/user-attachments/assets/f628153d-7094-46e5-aabc-716a57b16f9f" />

<img width="687" height="375" alt="grafico_concentracion_aireacion" src="https://github.com/user-attachments/assets/8c6f7f4d-5bc8-40a9-9110-3fafb5c826fa" />







**Referencias:**

[1] Ministerio del Medio Ambiente. (s. f.). Economía circular y gestión de residuos. https://mma.gob.cl/contacto/preguntas-frecuentes/economia-circular-y-gestion-de-residuos/

[2] C.E. Zambra, N.O. Moraga y M. Escudey, “Heat and mass transfer in unsaturated porous media: Moisture effects in compost piles self-heating”, International Journal of Heat and Mass Transfer 54, pp. 2801–2810 (2011). DOI: 10.1016/j.ijheatmasstransfer.2011.01.031. 
