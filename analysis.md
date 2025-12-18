# Hipótesis

Desde octubre de 2024 a octubre de 2025, los temas de vivienda, empleo y pensiones, que afectan directamente al individuo, generan un mayor volumen de conversación en el subreddit SpainEconomics que los temas macroeconómicos que afectan a la población en general, como la política o la economía.

# Técnicas aplicadas

Para analizar el comportamiento temporal de los distintos tópicos y evaluar su capacidad predictiva, se han aplicado varios métodos propios de la modelización de series temporales y del análisis estadístico avanzado. Las principales técnicas utilizadas han sido las siguientes.

## ARIMA y SARIMAX

Para realizar un análisis exhaustivo de las series temporales por tópico, hemos desarrollado una función que ejecuta un **modelo ARIMA** para cada serie y otra que, utilizando los mismos hiperparámetros, ajusta un **modelo SARIMAX**. En ambos casos, las funciones permiten al usuario introducir de forma interactiva los hiperparámetros: **p, d y q** para ARIMA, y **P, D, Q y s** para SARIMAX, además de seleccionar una posible *variable exógena*. Asimismo, se ha implementado una función adicional que calcula un modelo **autoarima**.

La función ARIMA comienza dividiendo cada serie temporal en un **90% de datos para entrenamiento** y un **10% para test**. A continuación, ejecuta el **test de Dickey–Fuller**, obteniendo en todos los tópicos un *p-valor inferior a 0.05*, lo que indica estacionariedad y, por tanto, sugiere utilizar **d=0**. Posteriormente, se muestran las gráficas de descomposición temporal, autocorrelación y autocorrelación parcial.
Para la selección del orden AR (p), se prueban distintos modelos AR(p) hasta p=10, mostrando para cada uno las métricas LLF, AIC, BIC y MSE. En esta fase hemos priorizado un *MSE bajo* y un *AIC reducido*, aun cuando el BIC empieza a indicar que el modelo elegido no es el más simple.
Después, se realiza la selección del orden MA (q), también hasta q=10, donde se presentan igualmente LLF, AIC, BIC y el *p-valor del LLR*. Para determinar el mejor q, hemos priorizado un *p-valor de LLR muy bajo*, ya que indica una mejora significativa respecto al modelo anterior, además de un AIC bajo. Finalmente, se efectúa la predicción con el modelo seleccionado y se calculan las métricas MSE, RMSE y MAE. En conjunto, todos los tópicos han utilizado **d=0**, y los valores óptimos de p y q han estado en torno a **7**.

En el caso del modelo SARIMAX, se reutilizan los hiperparámetros **p, d y q** seleccionados previamente, mientras que el usuario elige los parámetros estacionales P, D, Q y s. El valor **s** se ha fijado siempre en **30** debido a la estacionalidad mensual que queremos capturar. Los valores de **P y Q** han sido sistemáticamente **1**, mientras que D ha oscilado entre **0 y 1**.
La inclusión de *variables exógenas* ha permitido mejorar el error de predicción RMSE en la mayoría de los casos respecto al modelo SARIMA sin exógena.

El **autoarima** se aplicó únicamente al primer tópico de economía, ya que no mejoró el rendimiento frente a la selección manual de hiperparámetros. Aunque se configuró para comenzar la búsqueda en **p=q=4** con un límite superior de **8**, el algoritmo tendió a reducir los valores en lugar de incrementarlos, debido a su preferencia por modelos más sencillos. Esto provocó predicciones de menor calidad y un mayor margen de error respecto al ground truth, ya que los modelos con p y q bajos apenas presentan oscilaciones y tienden a estabilizarse, imitando peor la dinámica real de la serie.

Estos modelos **SARIMAX** han demostrado ser los predictores más precisos cuando se seleccionan los hiperparámetros de forma manual. Además, destacamos el *papel fundamental de la variable exógena*, cuya inclusión mejora de manera notable la calidad de las predicciones, especialmente en la captura de picos y caídas de la serie.

## LSTM

Se ha evaluado exhaustivamente todas las combinaciones posibles de variables exógenas entre los distintos tópicos: 

![](results\best_combination_per_topic.png "Mejores combinaciones por tópico")

![Descripción de la imagen](results\best_variable_combination.png "Mejores predicciones")

![Peores combinaciones](results\worst_variable_combination.png)

Se contrasta que el tópico **economía** presenta la mayor dificultad predictiva. Este resultado es coherente, dado que se trata del componente más general y aquel que acumula la influencia de los restantes, incrementando significativamente su complejidad temporal.

Con el propósito de mejorar su modelado, se implementó una **red LSTM** con el objetivo de capturar patrones no lineales y dependencias de largo plazo que el algoritmo **AutoARIMA** no logró detectar.

Los resultados obtenen una mejora sustancial respecto a AutoARIMA:

- **LSTM** → RMSE: **8.5454**
- **AutoARIMA** → RMSE: **10.8989**

Este avance sugiere que, en escenarios donde los modelos lineales tradicionales carecen de capacidad suficiente para reproducir la dinámica subyacente de la serie, las *redes neuronales recurrentes* constituyen una alternativa eficaz gracias a su mayor flexibilidad representacional.

No obstante, la arquitectura LSTM **no supera** el rendimiento del modelo **SARIMAX con hiperparámetros ajustados manualmente**, que alcanza el mejor resultado global con un RMSE de **7.1044**.

La red LSTM posiciona como una solución intermedia efectiva entre la aproximación automática de AutoARIMA y el ajuste fino manual de SARIMAX. Aunque no logra el máximo nivel de precisión, demuestra la utilidad de los enfoques no lineales cuando los modelos estadísticos clásicos resultan insuficientes, justificando su inclusión como herramienta complementaria en el conjunto de técnicas de predicción de series temporales.

## Detección de anomalías y GARCH

El presente estudio examina el comportamiento estocástico de la serie temporal, descompuesta en sus cinco dimensiones principales. Inicialmente, se procedió a la **detección de anomalías mediante el filtro de Hampel**, identificando un rango de entre 17 y 34 valores atípicos (*outliers*) por componente. Cabe destacar que la categoría "pensiones" registró la menor incidencia, mientras que "vivienda" presentó la mayor cantidad de anomalías; este último hallazgo podría correlacionarse con la alta sensibilidad mediática y social que ha caracterizado al sector inmobiliario en el periodo reciente.

Dichos valores anómalos fueron imputados por el propio algoritmo, ajustándolos a la mediana local. La configuración de parámetros consistió en una ventana móvil de **7 observaciones** ($k=7$), coherente con la periodicidad semanal de los datos, y un umbral de **3 desviaciones típicas** ($3\sigma$). Este criterio restrictivo limitó la identificación de anomalías a aproximadamente el **0.3%** de los datos más extremos.

Posteriormente, se aplicaron modelos **GARCH** para analizar la volatilidad condicional de las series. Los resultados revelan una heterogeneidad significativa: los componentes "economía" y "trabajo" exhiben una estabilidad relativa con escasos picos de varianza. Por su parte, "pensiones" muestra episodios puntuales de inestabilidad dentro de una tendencia general decreciente. En contraste, "política" y "vivienda" presentan índices de volatilidad significativamente elevados, comportamiento atribuible a la naturaleza reactiva de estos tópicos ante eventos noticiosos de alto impacto.

### Interpretación de los resultados ARCH/GARCH

Los modelos ARCH (Autoregressive Conditional Heteroskedasticity) y GARCH (Generalized ARCH) son herramientas fundamentales para modelar la **volatilidad dinámica** en series temporales financieras y económicas.

#### ¿Qué nos dice el análisis de volatilidad?
**Interpretación de los gráficos:**

- **Gráfico 1 (Serie Original)**: Muestra los datos históricos después del filtrado Hampel
- **Gráfico 2 (Retornos)**: Cambios porcentuales diarios - aquí buscamos clusters de volatilidad
  - Períodos con grandes oscilaciones → eventos significativos en el tópico
  - Períodos estables → actividad normal en comentarios
  
- **Gráfico 3 (Volatilidad Condicional GARCH)**: 
  - **Picos altos**: Momentos de incertidumbre o eventos importantes que generaron mucha variabilidad
  - **Valles bajos**: Períodos de estabilidad en la discusión del tópico
  - Esta volatilidad es la **predicción del modelo** sobre cuánto puede variar la serie


El análisis de las series temporales revela que el debate sobre pensiones sigue un patrón de actividad latente o 'dormida': observamos un caudal de dialogo bajo y estable que se ve interrumpido por shocks de volatilidad episódicos.



Como se observa en la Serie Original (Fig. 1) y los Retornos (Fig. 2), existen periodos de alta agitación, específicamente entre enero/febrero de 2025 y julio de 2025. Esto sugiere que el tópico es altamente reactivo a eventos exógenos (como noticias legislativas o datos macroeconómicos), generando una respuesta comunitaria intensa pero de rápida reversión a la media (el 'furor' decae rápido).



Finalmente, la Volatilidad Condicional (Fig. 3) confirma que, fuera de estos eventos puntuales, el comportamiento de la serie presenta baja incertidumbre, lo que facilita su modelado, salvo en los momentos de agitación colectiva, donde la imprevisibilidad se dispara.

![GARCH Pensiones](results/GARCHpensiones.png)



# Resultados y visualizaciones

Nuestras series temporales las obtenemos a través del número de comentarios diarios sobre cada tópico en el subreddit SpanishEconomy.
Visualización de las 5 series temporales separadas por tópicos:
![Series temporales iniciales](results/Seriestemporalesiniciales.png)

Visualización de las 5 series temporales por tópicos en una misma gráfica:
![Series temporales juntas](results/Seriestemporalesjuntas.png)
Como podemos observar, las series temporales tienen formas similares, aunque podemos apreciar que hay algunas más parecidas como pueden ser Trabajo y Pensiones. La serie temporal de Vivienda es la más distinta, debido a sus picos inesperados.

Vamos a ver los resultados de ARIMA sobre la serie de Pensiones:
![ARIMA Pensiones](results/Arimapensiones.png)

Ahora SARIMAX sobre la serie Pensiones, con variable exógena Trabajo:
![ARIMA Pensiones](results/Sarimaxpensionestrabajo.png)

Por último SARIMAX sobre la serie Pensiones, con variable exógena Economía:
![SARIMAX Pensiones con Economía](results/Sarimaxpensioneseconomia.png)
Hay una mejora en la predicción al utilizar SARIMA frente a ARIMA, aunque no tan notable como cuando introducimos una variable exógena. El RMSE de predicción mejora en un 5.81% cuando introducimos la variable exógena trabajo respecto a no poner variable exógena. Con variable exógena Economía, el RMSE de predicción mejora en un 22.06% respecto a no introducir exógena. Esto demuestra la importancia de estas variables, y la información estructural que aporta el tópico de Economía debido a su vínculo con los ciclos macroeconómicos que influyen directamente en la conversación sobre Pensiones.

Visualicemos ahora el SARIMA y SARIMAX con hiperparámetros elegidos manualmente del tópico Economía:
![SARIMAX Economía](results/Sarimaxeconomía.png)

Y el AutoArima del tópico Economía:
![Auto ARIMA Economía](results/Autoarimaeconomia.png)
Se puede observar que el AutoArima predice peor que los modelos SARIMA y SARIMAX con hiperparámetros escogidos manualmente.

![Auto ARIMA Economía](results/Sarimaxtrabajovivienda.png)
En contraste, en el análisis SARIMAX del tópico *trabajo* con *vivienda* como exógena, el RMSE empeoró un **16%**. Esto ocurre porque aumenta el área total de error respecto al ground truth, aunque la señal exógena sí aporta información útil, tal como se aprecia en ciertos picos que se predicen mejor que en el modelo sin variable exógena.

En la modelización temporal, los modelos SARIMAX con selección manual de hiperparámetros ofrecieron el mejor rendimiento global, alcanzando reducciones del RMSE de hasta el 22% mediante la inclusión de variables exógenas relevantes. Esto resalta la importancia de las exógenas, ya que aportan información estructural adicional que permite al modelo capturar picos y caídas de la serie con mayor precisión, mejorando significativamente la calidad de la predicción.

También se implementó el uso de AutoARIMA  a todas las combinaciones posibles de variables tanto a predecir como exogéneas, obteniendo los siguientes resultados: 

El algoritmo AutoARIMA no mejoró los resultados respecto al ajuste manual, tendiendo a modelos excesivamente simples. La red LSTM, por su parte, superó a AutoARIMA pero no alcanzó la precisión del mejor SARIMAX, situándose como un modelo intermedio sólido cuando la dinámica no lineal es relevante.

![LSTM](results/LSTM.png)

Podemos ver como la LSTM mejora a la predicción hecha por AutoArima. Posiblemente se estén considerando otros factores o variables exogéneas como se ha mencionado anteriormente que necesitaba esta secuencia para mejorar.

Finalmente, la detección de anomalías mediante Hampel y el análisis de volatilidad con GARCH mostraron diferencias estructurales entre tópicos: vivienda y política destacan por su alta persistencia, con grandes variaciones en el volumen de actividad, siendo difíciles de modelar; mientras que economía y trabajo presentan una volatilidad más contenida, permitiendo predicciones más robustas.

![Hampel Filter](results/Hampelfilter.png)

![GARCH Política](results/GARCHPolítica.png)

![GARCH Economía](results/GARCHEconomia.png)



# Discusión: hipótesis apoyada o refutada.

El análisis realizado no permite ni refutar ni confirmar directamente la hipótesis planteada, dado que el estudio se centró en la modelización y predicción temporal de los tópicos, más que en comparar los volúmenes absolutos de conversación.

No obstante, el trabajo sí ha resultado útil para **comprender mejor la relación entre los distintos tópicos**, identificando cuáles presentan patrones similares o distintos, cuáles aportan información relevante para predecir otros tópicos y cuáles muestran mayor volatilidad.

# Limitaciones y posibles mejoras.

Algunas de las limitaciones encontradas han sido:

- El estudio se centra en series temporales históricas, por lo que **no captura cambios repentinos** en la dinámica de los tópicos debido a eventos inesperados.
- La **selección manual de hiperparámetros** en SARIMAX puede ser subjetiva y depende del criterio del analista, limitando la reproducibilidad total.
- La inclusión de variables exógenas se ha limitado a combinaciones específicas, por lo que **podrían existir relaciones no exploradas** entre tópicos.

Hemos encontrado posibles mejoras como:

- Explorar técnicas de **búsqueda automática de hiperparámetros** más avanzadas, como *Bayesian Optimization* o *Grid Search*, para SARIMAX y redes neuronales.
- **Incrementar el tamaño y diversidad** de datos históricos, incluyendo más fuentes que reflejen cambios sociales o económicos.
- Evaluar **modelos híbridos** que combinen SARIMAX con LSTM o *Transformers* para capturar tanto patrones lineales como no lineales.
- **Ampliar el análisis de variables exógenas**, probando interacciones entre múltiples tópicos simultáneamente para mejorar la predicción de series complejas.
