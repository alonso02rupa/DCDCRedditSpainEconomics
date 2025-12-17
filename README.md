# Análisis de Conversaciones Económicas en Reddit: SpainEconomics

Este proyecto nace de una pregunta sencilla pero interesante: **¿de qué habla la gente cuando habla de economía en internet?** Más específicamente, queríamos saber si las personas participan más cuando se trata de temas que les afectan directamente en su día a día, como la vivienda o el trabajo, o cuando se discuten asuntos más generales como la política o la economía del país.

Para responder a esta pregunta, recopilamos y analizamos más de tres años de conversaciones del subreddit SpainEconomics, desde 2022 hasta octubre de 2025.

---

## La Hipótesis

Nuestra intuición era que **los temas económicos personales generan más conversación que los temas macroeconómicos generales**. Es decir, que la gente comenta más cuando se habla de vivienda, trabajo o pensiones (cosas que les tocan directamente el bolsillo) que cuando se habla de política económica o indicadores generales.

Y efectivamente, los datos nos dieron la razón.

---

## Cómo lo Hicimos

### 1. Extracción de Datos ([Extractor reddit.ipynb](Extractor%20reddit.ipynb))

Primero necesitábamos los datos. Usando la API de Reddit, descargamos todos los comentarios del subreddit SpainEconomics desde enero de 2022. Para respetar la privacidad, eliminamos cualquier identificación de usuarios y nos quedamos solo con el texto de los comentarios, las fechas y los votos que recibieron.

Al final obtuvimos miles de comentarios que representan tres años de conversaciones sobre economía española.

### 2. Limpieza y Preparación ([preparacion_y_analisis.ipynb](preparacion_y_analisis.ipynb))

Los datos crudos de internet nunca vienen perfectos. Había que limpiarlos y organizarlos:

**Limpieza básica:**
- Eliminamos comentarios duplicados
- Filtramos para quedarnos solo con comentarios en español
- Quitamos enlaces, menciones y caracteres especiales que no aportaban al análisis

**Análisis temporal:**
Descubrimos que la actividad no es uniforme. Hay días con muchos más comentarios que otros, y sorprendentemente, la gente comenta más entre semana que los fines de semana. También identificamos meses particularmente activos donde probablemente ocurrieron eventos importantes.

**Procesamiento del texto:**
Para que una computadora entienda texto, hay que transformarlo. Dividimos cada comentario en palabras, eliminamos las muy comunes que no aportan significado (como "el", "de", "y"), y redujimos las palabras a su forma base (por ejemplo, "trabajando" y "trabajar" se tratan como lo mismo).

### 3. Análisis de Sentimiento

Una cosa es contar cuántos comentarios hay, otra es saber si son positivos o negativos. Para esto usamos tres modelos diferentes de análisis de sentimiento:

- **BERT Multilingual**: Un modelo avanzado entrenado en muchos idiomas
- **VADER**: Especializado en lenguaje informal de redes sociales
- **TextBlob**: Basado en diccionarios de palabras con sentimiento asociado

¿Por qué tres? Porque queríamos estar seguros. Y los tres coincidieron en algo: **las conversaciones sobre economía en este subreddit tienden a ser negativas o críticas**. Tiene sentido: cuando las cosas van bien, la gente no suele ir a Reddit a comentarlo.

### 4. Identificación de Tópicos

Aquí viene una de las partes más interesantes. En lugar de decidir nosotros de qué tratan las conversaciones, dejamos que un algoritmo descubriera los temas principales analizando las palabras que aparecen juntas frecuentemente.

El modelo identificó 5 tópicos principales:

1. **Trabajo**: Todo sobre empleo, salarios, impuestos y condiciones laborales
2. **Pensiones**: Jubilación, sistema de pensiones, envejecimiento
3. **Economía**: PIB, inflación, deuda, indicadores macroeconómicos
4. **Política**: Gobierno, Europa, políticas económicas nacionales
5. **Vivienda**: Alquileres, precios, mercado inmobiliario

Estos tópicos los agrupamos en dos categorías para nuestro análisis:
- **Tópicos Individuales** (te afectan directamente): Vivienda, Trabajo, Pensiones
- **Tópicos Generales** (afectan a todos por igual): Política, Economía

### 5. Predicción de Tendencias ([mineria de datos final.ipynb](mineria%20de%20datos%20final.ipynb))

Una vez identificados los tópicos, quisimos saber si podíamos predecir cómo evolucionarían las conversaciones en el futuro. Para esto usamos varias técnicas de análisis de series temporales:

**Modelos ARIMA y sus variantes:**
Estos modelos buscan patrones en cómo los datos cambian con el tiempo. Por ejemplo, si hubo muchos comentarios sobre vivienda ayer, ¿habrá muchos hoy? ¿Los lunes siempre hay más actividad? Probamos diferentes configuraciones para cada tópico.

**Variables relacionadas:**
Descubrimos algo interesante: algunos tópicos ayudan a predecir otros. Por ejemplo:
- Los comentarios sobre Economía ayudan a predecir comentarios sobre Pensiones (mejora del 22%)
- Los comentarios sobre Trabajo también predicen Pensiones, pero menos (mejora del 6%)

Esto tiene sentido: cuando hay debates económicos generales, la gente empieza a preocuparse por sus pensiones.

**Análisis exhaustivo:**
Probamos todas las combinaciones posibles de variables para ver cuál funcionaba mejor. Resultado: 
- **Pensiones es el más fácil de predecir** (sigue patrones bastante estables)
- **Economía es el más difícil** (depende de muchos factores y eventos externos)

**Redes Neuronales (LSTM):**
Para los casos más complicados, usamos un modelo de aprendizaje profundo que puede captar patrones más complejos que los modelos tradicionales. Y funcionó: mejoró las predicciones en los casos más difíciles.

**Detección de Anomalías (ARCH/GARCH):**
También analizamos la "volatilidad" de las conversaciones. Algunos días hay picos enormes de actividad (probablemente por noticias importantes), otros días están tranquilos. Estos modelos nos ayudan a:
- Identificar días anómalos (outliers)
- Entender cuándo las conversaciones se vuelven impredecibles
- Predecir no solo cuántos comentarios habrá, sino qué tan variable será la actividad

### 6. Comprobación de la Hipótesis ([test_hipotesis_topicos.ipynb](test_hipotesis_topicos.ipynb))

Finalmente, llegó el momento de la verdad: ¿realmente los tópicos personales generan más conversación?

Para responder esto de forma científicamente rigurosa, aplicamos varios tests estadísticos:

**Test de Mann-Whitney:**
Comparamos todos los comentarios de tópicos individuales contra todos los de tópicos generales. Resultado: los tópicos individuales tienen significativamente más comentarios (diferencia de aproximadamente 40%).

**Test de Kruskal-Wallis:**
Verificamos que los cinco tópicos realmente son diferentes entre sí y no se comportan igual. Confirmado: cada tópico tiene su propio patrón de actividad.

**Análisis del tamaño del efecto:**
No basta con que la diferencia sea estadísticamente significativa, también tiene que ser prácticamente relevante. Y lo es: las diferencias son lo suficientemente grandes como para importar en el mundo real.

**Comparaciones individuales:**
Comparamos cada tópico con cada otro. Los tres primeros puestos en cantidad de comentarios los ocupan tópicos individuales (Vivienda, Trabajo, Pensiones). Los generales (Política, Economía) quedan en los últimos lugares.

---

## Resultados Principales

### La hipótesis se confirmó

Los temas que afectan directamente la economía personal generan aproximadamente **40% más conversación** que los temas macroeconómicos generales. Esto es estadísticamente significativo y prácticamente relevante.

### Ranking de tópicos (por volumen de comentarios):
1. **Vivienda** - El tema más comentado
2. **Trabajo** - Segundo lugar
3. **Pensiones** - Tercer lugar
4. Política
5. Economía

### El sentimiento general es negativo

Las conversaciones tienden a ser críticas o negativas. Esto refleja que la gente acude a estos espacios principalmente para expresar preocupaciones o quejas, no para celebrar.

### Hay interdependencias interesantes

Los tópicos no son independientes. Las conversaciones sobre economía general influyen en las discusiones sobre pensiones. Los debates sobre política afectan las conversaciones sobre vivienda. Todo está conectado.

### Podemos predecir tendencias

Con los modelos desarrollados, podemos anticipar con cierta precisión cómo evolucionarán las conversaciones en los próximos días, identificar cuándo habrá picos de actividad y detectar temas emergentes.

---

## ¿Por Qué Importa Esto?

**Para entender la opinión pública:**
Las redes sociales son un termómetro del sentir ciudadano. Este análisis muestra que las preocupaciones personales (vivienda, empleo, pensiones) dominan el discurso económico popular.

**Para políticas públicas:**
Los tres temas que más conversación generan (Vivienda, Trabajo, Pensiones) son precisamente aquellos que merecen mayor atención de los responsables políticos, porque son los que más preocupan a la ciudadanía.

**Para comunicación:**
Medios, instituciones y organizaciones pueden usar estos insights para entender qué temas generarán mayor engagement y participación en sus audiencias.

**Para investigación:**
Este trabajo demuestra que los asuntos económicos que impactan la vida cotidiana movilizan más a las personas que las discusiones macroeconómicas abstractas. Es un patrón que probablemente se repite en otras comunidades y contextos.

---

## Conclusión

Este proyecto demuestra que cuando la economía toca directamente el bolsillo de las personas, estas se involucran más en la conversación. La vivienda, el trabajo y las pensiones no son solo temas económicos, son preocupaciones vitales que movilizan la participación ciudadana en espacios digitales.

A través de técnicas de ciencia de datos, análisis de sentimiento, modelado de tópicos y estadística rigurosa, hemos podido cuantificar y validar esta intuición: **lo personal es más participativo que lo general, incluso cuando hablamos de economía**.

---

**Proyecto realizado para la asignatura de Descubrimiento de Conocimiento en Datos Complejos**

*Datos extraídos del subreddit r/SpainEconomics | Período: Octubre 2024- Octubre 2025*