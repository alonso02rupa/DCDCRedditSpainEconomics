
# Data Cleaning: Preparación del Dataset

---



## 1. Carga y Selección de Datos

El proceso se inició cargando el archivo `.csv` en un DataFrame de pandas.

* **Carga Inicial:** El dataset original contenía 38,726 filas y 6 columnas: `id`, `post_id`, `text`, `score`, `timestamp`, y `permalink`.
* **Eliminación de Columnas:** Se eliminaron las columnas `id`, `post_id`, y `permalink` usando `df.drop()`, ya que las tres suponían una información no relevante a la hora de analizar los datos, tan solo aportaban identificadores a las diferentes entradas. 

---



## 2. Validación de Calidad de Datos

Se realizaron comprobaciones para asegurar la integridad del dataset.

* **Valores Nulos:** Se utilizó `df.isna().sum()` para verificar la presencia de valores nulos. El dataset estaba completo y no se encontraron valores faltantes en las columnas de interés (`text`, `score`, `timestamp`).
* **Duplicados:** Se comprobó la existencia de filas duplicadas exactas mediante `df.duplicated().sum()`. No se encontraron duplicados, por lo que no fue necesario eliminar ninguna fila.

---



## 3. Transformación de Características

Se modificaron las columnas existentes para hacerlas más útiles para el análisis.

### 3.1. Procesamiento de Fechas

La columna `timestamp` era de tipo  *string* . Para permitir un análisis temporal, se transformó de la siguiente manera:

1. Se utilizó `pd.to_datetime()` para convertir la columna `timestamp` a objetos `datetime` de pandas.
2. La nueva columna se nombró `datetime`.
3. Se eliminó la columna `timestamp` original.

Posteriormente, se crearon columnas auxiliares para el análisis de estacionalidad, como `year_month`, `year_week`, `date` y `day_of_week`. De esta manera, se separaban las diferentes ventanas horarias por año, mes, semana y día, lo que puede ser de utilidad a la hora de recoger características como las festividades, o ajustar la ventana horaria de los procesos como puede ser el DTM. 

### 3.2. Separación de Título y Comentario

La columna `text` contenía tanto el título del post de Reddit como el cuerpo del comentario, separados por un doble salto de línea (`\n\n`).

1. Se utilizó la función `str.split('\\n\\n', n=1, expand=True)` para dividir la columna `text` en dos nuevas columnas:
   * `post_title`: Contiene el título del post.
   * `comment_text`: Contiene el cuerpo del comentario.
2. Tras la separación, la columna `text` original fue eliminada.

---



## 4. Filtrado de Datos

Para facilitar el procesamiento y tratamiento futuro por parte de los modelos de datos, se ha decidido mantener solo los comentarios en español, los cuales son la mayoría. De esta manera, evitamos el hecho de obtener palabras irrelevantes provenientes de otros idiomas o el problema de tratar palabras iguales como diferentes por ser inglesas. 

* **Detección de Idioma:** Se utilizó la biblioteca `langdetect` para detectar el idioma de cada fila en la columna `comment_text`.
* **Filtrado:** Se aplicó un filtro para conservar únicamente las filas donde el idioma detectado fuera español ('es').
* **Resultado:** Este proceso eliminó 3,751 comentarios que no estaban en español, dejando el dataset con 34,975 entradas para el análisis.

Ya que los comentarios en inglés eran pocos, no se perdió apenas información, por lo que no se espera que afecte en nada al proceso. En caso de que hubiera sido un número de entradas significativo, se habría planteado el hacer una traducción con LLMs de estos textos. 

---



## 5. Normalización de Texto

Finalmente, se aplicó un proceso de limpieza y normalización estándar de NLP a las columnas `post_title` y `comment_text` para prepararlas para el modelado de temas y el análisis de sentimiento.

Se creó una función de preprocesamiento que realiza las siguientes operaciones:

1. **Minúsculas:** Convierte todo el texto a minúsculas.
2. **Eliminación de Ruido:** Utiliza expresiones regulares (`re.sub`) para eliminar:
   * URLs (ej. `http://...`, `www...`).
   * Menciones de usuario (`@usuario`) y hashtags (`#tema`).
   * Caracteres especiales y números.
3. **Tokenización:** Divide el texto limpio en una lista de palabras individuales (tokens) usando `nltk.word_tokenize`.
4. **Eliminación de Stopwords:** Filtra las palabras comunes (ej. "el", "la", "de") utilizando las listas de *stopwords* en español e inglés de NLTK.
5. **Lematización:** Reduce las palabras a su forma raíz (lema) usando `WordNetLemmatizer` de NLTK (ej. "construyendo" -> "construir").
6. **Filtrado Final:** Elimina cualquier token con una longitud de 2 caracteres o menos.

El resultado de este proceso se almacenó en dos nuevas columnas: `post_title_processed` y `comment_text_processed`, que contienen listas de los tokens limpios.