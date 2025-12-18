# Análisis de frecuencia

Se realiza un análisis de frecuencia de comentarios, con el objetivo de obtener algún periodo de tiempo relevante analizando si hay un cambio notorio en el número de comentarios realizados:

![1762349201991](image/motivation/1762349201991.png "Frecuencia de los comentarios")

Podemos ver como no hay un cambio relevante a lo largo del tiempo, obteniéndose un número relativamente constante de comentarios. En cuanto a la distribución por días de la semana, si que podemos observar que los fines de semana se comenta menos que a lo largo del periodo laboral.

---



# Análisis de sentimiento

Ya que se trata de un dataset de un foro sobre economía, se considera el sentimiento de los comentarios de alta relevancia, ya que sirve como indicativo para saber si la gente está feliz con el estado actual del país. Cabe destacar que es posible la aparición de algún tipo de sesgo, ya que estamos tratando con información de una app (Reddit) cuyos usuarios pueden ser mayoritariamente de algún perfil demográfico

Para realizar un análisis lo más objetivo posible, se ha decidido coger tres modelos diferentes. Uno con sesgo positivo, otro con sesgo neutro y uno último con un sesgo negativo.

Para la selección, se ha acudido a los resultados publicados en addmaple sobre la clasificación de sentimientos de los distintos modelos.

![1762349882727](image/motivation/1762349882727.png)

Los modelos seleccionados han sido:

- **Positivo**: TextBlob
- **Neutro**: NLTK Vader
- **Negativo**: BERT

Y se han obtenido los siguientes resultados:

## TextBlob

![1762350205200](image/motivation/1762350205200.png)

## Vader

![1762350175058](image/motivation/1762350175058.png)

## BERT

![1762350143111](image/motivation/1762350143111.png)

## Conclusiones

Podemos ver como, en el mejor de los casos, la mayoría de comentarios son de tono neutro, siendo la mayoría negativos en los modelos más criticos. Por lo tanto, se asumirá que el dataset tiene una inherente naturaleza negativa y se almacenarán las etiquetas del modelo Vader por ser el más neutral.

---



# Tamaño de los comentarios

Se ha llevado a cabo también un análisis para interpretar si la longitud de los comentarios realizados ofrece alguna información relevante. Los resultados obtenidos son los siguientes:

![1762350487319](image/motivation/1762350487319.png)

Podemos ver como la mayoría de los comentarios son cortos. Por ahora no se usará este dato para nada, pues no se considera de alta relevancia. Sin embargo, puede ser útil en un futuro para considerar más importantes textos más largos a la hora de comparar.

---



# Distribución de tópicos

Se ha realizado un análisis de tópicosen el cuerpo de los comentarios usando un modelo DTM, que nos ha ayudado a transformar los textos a un formato procesable por los algoritmos de procesado de tópicos (Latent Dirichlet Allocation). Tras hacer pruebas, se han establecido unos valores de no_above=0.4 y no below=5. Esto hace que los tópicos obtenidos aparezcan en al menos 5 documentos, lo que demuestra que son lo suficientemente representativos, pero no aparezcan en más del 40% de los documentos, ya que puede ser información irrelevante. 
El LDA nos presenta tópicos con sus palabras más repetidas, habiendo una clara separación entre ellos.
Estudiando los tópicos, vemos que tratan de lo siguiente:

Tópico 0 – Trabajo / Impuestos
Centrado en el empleo, la carga fiscal, las empresas y la situación laboral.
Palabras clave: gente, empresa, trabajo, impuestos, dinero, menos, trabajadores.
Resumen: Trabajo

Tópico 1 – Pensiones / Envejecimiento
Habla de edad, pensiones, años, hijos, bienestar y temas personales.
Palabras clave: años, pensiones, bien, tener, hijos, dinero.
Resumen: Pensiones

Tópico 2 – Economía / Inflación
Se centra en indicadores macroeconómicos: PIB, inflación, deuda, impuestos, salarios.
Palabras clave: pib, inflación, deuda, salarios, economía, españa.
Resumen: Economía

Tópico 3 – País / Europa / Política internacional
Habla de España, Europa, países, empresas y sectores económicos.
Palabras clave: españa, europa, países, madrid, empresas, país.
Resumen: Política

Tópico 4 – Vivienda / Alquiler
Trata sobre precios, alquiler, mercado inmobiliario y acceso a la vivienda.
Palabras clave: vivienda, alquiler, precio, mercado, pisos, oferta.
Resumen: Vivienda

Estudiando su impacto y frecuencia a lo largo del tiempo, obtenemos estos resultados:

![alt text](DTM.png)

Aquí podemos ver que reinan los comentarios sobre las pensiones y las viviendas, teniendo este último tópico una especial relevancia hace un año 



# Análisis de palabras clave

Finalmente, se ha llevado a cabo un análisis de las palabras clave. Estas se tratan de palabras cuya frecuencia aumenta súbitamente en un periodo de tiempo determinado. Esto nos da una información muy útil, ya que podemos saber cuándo un término ha aparecido o incrementado su aparición súbitamente, lo que nos indica que ha habido algún evento que haya hecho que este se dispare. Además, podemos realizar un análisis entorno a los meses en los que se disparó el uso de esta palabra clave, para ver si ha tenido algún tipo de repercusión sobre alguna métrica obtenida previamente como puede ser el sentimiento de los comentarios.

Los resultados obtenidos son los siguientes: 

![alt text](rafagasclaves.jpg)


---

Finalmente, para mantener un dataframe limpio de columnas de texto y puesto que ya no nos hacen falta porque las hemos derivado en mejores datos, borramos :
- topic_label: pues ya disponemos de los tópicos en formato numérico y conocemos cual es su identidad
- comment_text_processed, post_title_processed, post_title, comment_text: ya hemos obtenido todo el significado de los textos, no tiene sentido mantenerlos con nosotros
- score: dato que recopilamos al inicio del proceso pensando que nos ayudaría, aunque ahora que ya sabemos que no tiene peso en la demostración de nuestra hipótesis, no es necesario seguir guardándolo

# Hipótesis
La teoría cuya veracidad queremos demostrar con este trabajo es la siguiente: "Los temas de vivienda, empleo y pensiones, que afectan directamente al individuo, generan un mayor volumen de conversación que los temas macroeconómicos, como la política o la economía"

En resumidas cuentas, queremos ver el "yoismo" de la red social, como la gente tiende a preocuparse puramente por su propio bienestar, dejando en un segundo plano la necesidad global.