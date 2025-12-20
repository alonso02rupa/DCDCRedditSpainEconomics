# Análisis de Conversaciones Económicas en Reddit: SpainEconomics

Este proyecto nace de una pregunta sencilla pero reveladora: **¿de qué habla realmente la gente cuando discute sobre economía en internet?** Queríamos entender si existe lo que llamamos el "yoismo" de las redes sociales, esa tendencia a preocuparse principalmente por el propio bienestar dejando en segundo plano las necesidades globales.

Concretamente, nos preguntamos si las personas participan más en conversaciones sobre temas económicos que les afectan directamente en su día a día, como conseguir una vivienda, mantener un trabajo o asegurar su pensión, frente a discusiones más abstractas sobre política económica o indicadores macroeconómicos del país.

Para responder a esta pregunta, recopilamos y analizamos más de 38,000 comentarios del subreddit SpainEconomics, abarcando el período desde octubre de 2024 hasta octubre de 2025.

---

## La Hipótesis

Nuestra teoría era clara: **Desde octubre de 2024 a octubre de 2025, los temas de vivienda, empleo y pensiones, que afectan directamente al individuo, generan un mayor volumen de conversación en el subreddit SpainEconomics que los temas macroeconómicos que afectan a la población en general, como la política o la economía.**.

En otras palabras, creíamos que la gente comenta más cuando se toca su bolsillo directamente que cuando se habla de asuntos económicos generales. Y los datos confirmaron esta intuición.

---

## El Proceso

### 1. Extracción de Datos ([Extractor reddit.ipynb](Extractor%20reddit.ipynb))

Primero necesitábamos los datos. Usando la API de Reddit, descargamos todos los comentarios del subreddit SpainEconomics desde octubre de 2024 hasta octubre de 2025. El dataset inicial contenía 38,726 comentarios con información sobre el título del post, el texto del comentario, los votos recibidos, las fechas y enlaces de referencia.

Para respetar la privacidad de los usuarios, eliminamos cualquier identificación personal, manteniendo únicamente el contenido textual, las fechas y las puntuaciones de los comentarios. Esto nos dio un corpus robusto de conversaciones sobre economía española durante un año completo.

### 2. Limpieza y Preparación de Datos ([preparacion_y_analisis.ipynb](preparacion_y_analisis.ipynb))

Los datos crudos de internet nunca vienen perfectos. El proceso de limpieza fue exhaustivo:

**Validación inicial:**
Verificamos que el dataset estaba completo, sin valores nulos ni filas duplicadas. Eliminamos columnas que solo contenían identificadores sin valor analítico.

**Procesamiento temporal:**
Convertimos las fechas a formato datetime y creamos variables auxiliares como año-mes, semana y día de la semana. Esto nos permitió descubrir patrones interesantes: la gente comenta significativamente más entre semana que los fines de semana, y hay meses particularmente activos que coinciden con eventos económicos relevantes.

**Separación de contenido:**
Cada entrada contenía tanto el título del post como el comentario. Los separamos para poder analizar ambos de forma independiente.

**Filtrado por idioma:**
Aplicamos detección automática de idioma, conservando únicamente los comentarios en español. Esto eliminó 3,751 entradas en otros idiomas, dejándonos con 34,975 comentarios para el análisis. Esta decisión evitó problemas con palabras irrelevantes de otros idiomas y aseguró la homogeneidad del corpus.

**Normalización del texto:**
Ya que estamos tratando con un foro sobre economía, el sentimiento de los comentarios es altamente relevante. Sirve como indicativo para entender si la gente está satisfecha o preocupada con el estado actual del país. Sin embargo, somos conscientes de posibles sesgos: Reddit tiene un perfil demográfico particular que podría no representar a toda la población.

Para obtener un análisis lo más objetivo posible, decidimos usar tres modelos diferentes con perfiles distintos, basándonos en un benchmark de clasificación de sentimientos publicado por addmaple:

- **TextBlob** (sesgo positivo): Basado en diccionarios de palabras con polaridad asociada.
- **VADER** (sesgo neutro): Especializado en lenguaje informal de redes sociales, reconoce negaciones e intensificadores.
- **BERT Multilingual** (sesgo negativo): Modelo transformer avanzado entrenado en 104 idiomas.

¿Por qué tres modelos con diferentes sesgos? Para triangular resultados y obtener una visión más completa. Si el modelo más positivo clasifica la mayoría de comentarios como neutrales o negativos, podemos estar seguros de la naturaleza del corpus.

### 3. Modelado de Tópicos Dinámicos

Esta es una de las partes más interesantes del proyecto. En lugar de imponer nuestras categorías preconcebidas sobre qué temas se discuten, dejamos que un algoritmo de modelado de tópicos (Dynamic Topic Model - DTM) descubriera automáticamente los temas principales analizando qué palabras aparecen juntas con mayor frecuencia.

Configuramos el modelo para identificar 5 tópicos, ajustando los parámetros para que las palabras clave aparecieran en al menos 5 documentos pero en no más del 40% de ellos. El algoritmo identificó claramente 5 temas diferenciados:

* **Tópico 0 – Trabajo / Impuestos:** Centrado en el empleo, la carga fiscal, las empresas y la situación laboral.
* **Tópico 1 – Pensiones / Envejecimiento:** Habla de edad, pensiones, años, hijos, bienestar y temas personales.
* **Tópico 2 – Economía / Inflación:** Se centra en indicadores macroeconómicos: PIB, inflación, deuda, impuestos, salarios.
* **Tópico 3 – País / Europa / Política internacional:** Habla de España, Europa, países, empresas y sectores económicos.
* **Tópico 4 – Vivienda / Alquiler:** Trata sobre precios, alquiler, mercado inmobiliario y acceso a la vivienda.

---

### 4. Análisis de Series Temporales y Predicciones ([mineria de datos final.ipynb](mineria%20de%20datos%20final.ipynb))

Una vez identificados los tópicos, construimos series temporales basadas en el número de comentarios diarios sobre cada tema. El objetivo era doble: entender los patrones temporales y predecir cómo evolucionarían las conversaciones en el futuro.

**Modelos ARIMA y SARIMAX:**
Desarrollamos funciones interactivas que permiten ajustar modelos ARIMA para cada serie temporal. Aplicamos el test de Dickey-Fuller para verificar estacionariedad, obteniendo p-valores inferiores a 0.05 en todos los tópicos, lo que sugiere usar d=0. La selección de hiperparámetros se hizo de forma manual e iterativa: probamos modelos hasta p=10 y q=10, priorizando MSE bajo y AIC reducido.

La inclusión de variables exógenas fue crucial. Descubrimos relaciones fascinantes: los comentarios sobre Economía ayudan a predecir Pensiones con una mejora del 22% en RMSE. Sin embargo, en Trabajo, usar Vivienda como exógena empeoró el RMSE en un 16%, aunque capturó mejor ciertos picos estructurales.

**Detección de Anomalías y Deep Learning:**
Para los casos más complicados, exploramos redes neuronales **LSTM**, que capturan patrones no lineales mejor que los modelos tradicionales. También analizamos la volatilidad con modelos **ARCH/GARCH**, identificando días anómalos (outliers) que suelen coincidir con picos de noticias importantes, lo que nos ayuda a entender cuándo las conversaciones se vuelven más impredecibles.

---

### 5. Validación de la Hipótesis ([test_hipotesis_topicos.ipynb](test_hipotesis_topicos.ipynb))

Finalmente, el momento crucial: comprobar si nuestra hipótesis sobre el "yoismo" de las redes sociales se sostiene con evidencia estadística rigurosa. Preparamos los datos agrupando comentarios diarios por tópico y categorizándolos en dos grupos: Individuales (Vivienda, Trabajo, Pensiones) y Generales (Política, Economía).

**Estadística Descriptiva y Tests de Normalidad:**
El análisis preliminar mostró que los tópicos individuales tienen una media de comentarios diarios significativamente superior, con un ratio aproximado de 1.4x. El test de **Shapiro-Wilk** reveló que la mayoría de las series no seguían una distribución normal, lo que nos llevó a usar tests no paramétricos.

**Test de Mann-Whitney U y Kruskal-Wallis:**
Aplicamos el test de Mann-Whitney U para comparar grupos. Resultado: p-valor < 0.05. Rechazamos la hipótesis nula con más del 95% de confianza. Los tópicos individuales generan significativamente más comentarios, con una diferencia de aproximadamente 40%. El test de Kruskal-Wallis confirmó que existen diferencias significativas entre los cinco tópicos analizados.

**Análisis del Tamaño del Efecto:**
Para evaluar la magnitud usamos **Cohen's d**, obteniendo un efecto de magnitud medio, y **Cliff's Delta**, que confirma que los tópicos individuales superan consistentemente a los generales. Las comparaciones post-hoc con corrección de Bonferroni ratificaron que estas diferencias no se deben al azar.

---

## Resultados Principales

### La hipótesis se confirmó rotundamente
Los temas que afectan directamente la economía personal generan aproximadamente **40% más conversación** que los temas macroeconómicos generales. Confirmamos el "yoismo" de las redes sociales: la gente se involucra más cuando se discuten asuntos que impactan su bolsillo personal.

**Ranking definitivo por volumen:**
1. **Vivienda** - El tema que más conversación genera, con picos dramáticos.
2. **Trabajo** - Discusiones constantes sobre empleo y condiciones laborales.
3. **Pensiones** - Patrón estable con picos reactivos ante eventos legislativos.
4. **Política** - Alta volatilidad ligada a eventos noticiosos.
5. **Economía** - El más difícil de predecir por su naturaleza multifactorial.

### El sentimiento y la predictibilidad
Los tres modelos de sentimiento coincidieron: las conversaciones en este subreddit tienden a ser críticas o negativas. Es un termómetro del malestar económico ciudadano. En cuanto a las predicciones, **Pensiones** es el tópico más predecible por sus patrones estables, mientras que **Economía** es el más errático.

---

## Conclusión

Este proyecto confirma algo intuitivo pero raramente cuantificado: **cuando la economía toca directamente el bolsillo de las personas, estas se involucran más en la conversación**. La vivienda, el trabajo y las pensiones no son solo temas económicos abstractos, son preocupaciones vitales que movilizan la participación ciudadana en espacios digitales.


Realizado por Juan Moreno Segura, Alonso Ruiz Palomo y Marcos Erans Batista. Diciembre 2025.

Hemos demostrado el "yoismo" de las redes sociales aplicado a discusiones económicas: la gente participa más cuando se habla de su economía personal que cuando se discuten indicadores macroeconómicos del país. Este patrón es estadísticamente robusto, prácticamente relevante y demuestra que lo personal es más participativo que lo general.

---
**Proyecto realizado para la asignatura de Descubrimiento de Conocimiento en Datos Complejos**
*Datos extraídos del subreddit r/SpainEconomics | Período: Octubre 2024 - Octubre 2025*
