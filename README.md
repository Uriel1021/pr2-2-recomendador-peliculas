# Práctica 2.2. Sistema Recomendador de Películas Basado en Contenido (NLP)

Este reporte describe la implementación de un sistema de recomendación de películas basado en el contenido de sus sinopsis, utilizando diversas técnicas de Procesamiento de Lenguaje Natural (PLN) y álgebra lineal para medir la similitud textual entre los documentos.

El objetivo principal del notebook es comparar la efectividad de los métodos de vectorización ___One-Hot___, ___Bag of Words (BoW)___ y ___TF-IDF___, y evaluar las métricas de ___Similitud del Coseno___ y ___Producto Punto___ en la generación de recomendaciones coherentes.

## Librerías Utilizadas

Las siguientes herramientas fueron esenciales para el desarrollo del recomendador:

- __Pandas y NumPy__: Para la manipulación y el análisis numérico de los datos. NumPy para las operaciones matriciales de alta eficiencia requeridas por la vectorización y el cálculo de similitud.

- __NLTK (Natural Language Toolkit)__: Utilizado para el preprocesamiento de texto, incluyendo la gestión de stopwords y la tokenización.

- __Scikit-learn (sklearn)__: Librería fundamental que proporciona las implementaciones para los métodos de vectorización:

    - __CountVectorizer__: Empleado para implementar la representación Bag of Words (BoW).

    - __TfidfVectorizer__: Empleado para la implementación de la vectorización TF-IDF.

    - __metrics.pairwise.cosine_similarity__: Utilizada para calcular la Similitud del Coseno entre los vectores de películas.

## Proceso y Métodos Ocupados

El proceso se centró en tres enfoques de vectorización distintos para representar las sinopsis de las películas como vectores numéricos, y dos métricas de similitud para encontrar películas relacionadas.

___1. Preprocesamiento de Datos___

Antes de la vectorización, se realizó una etapa de limpieza y normalización:

- __Concatenación de Metadatos__: Se combinaron las columnas de texto relevantes (título, género, sinopsis, palabras clave) en una única columna de texto (el "documento") para capturar la mayor cantidad de información temática por película.

- __Normalización de Texto__: Conversión a minúsculas y eliminación de caracteres no alfabéticos (o alfanuméricos) para estandarizar el vocabulario.

- __Manejo de Stopwords__: Se experimentó con la eliminación de stopwords (palabras comunes) para evaluar su impacto en la discriminación de términos.

___2. Técnicas de Vectorización (Representación Numérica)___

Se aplicaron y compararon tres métodos de vectorización distintos:

___A. One-Hot Encoding (Representación Dispersa)___

- __Método__: Cada palabra única en el vocabulario se convierte en una columna. Un valor de 1 indica la presencia de la palabra en la sinopsis, y 0 su ausencia.

- __Resultado__: Produce matrices muy grandes y dispersas, donde la información de frecuencia no se utiliza.

___B. Bag of Words (BoW)___

- __Método__: Similar a One-Hot, pero el valor de la celda representa la frecuencia con la que aparece cada palabra en el documento (sinopsis).

- __Implementación__: Se utilizó CountVectorizer de Scikit-learn.

- __Limitación__: Las palabras de muy alta frecuencia (incluso después de eliminar stopwords) dominan la representación, sin considerar su importancia relativa en todo el corpus.

___C. TF-IDF (Term Frequency-Inverse Document Frequency)___

- __Método__: Este enfoque pondera la frecuencia de un término (TF) por la rareza de ese término en el conjunto completo de sinopsis (IDF).

$$ TF-IDF = TF * IDF $$

- __Implementación__: Se utilizó TfidfVectorizer de Scikit-learn.

- __Ventaja__: Minimiza el impacto de palabras muy comunes (como "película" o "historia") y maximiza el peso de los términos distintivos que realmente definen el tema de la película (como "espionaje", "galaxia" o "apocalipsis").

___3. Métricas de Similitud___

Se calcularon las similitudes entre la matriz de vectorización final (preferiblemente TF-IDF) y una sinopsis de consulta para obtener las películas candidatas:

___Similitud del Coseno (Cosine Similarity)___:
Mide el coseno del ángulo entre dos vectores. Es la métrica ideal para texto, ya que mide la orientación de los vectores (la similitud temática) y es independiente de la magnitud o longitud de la sinopsis. Un valor más cercano a 1 indica mayor similitud.

___Producto Punto___:
Mide la proyección escalar de un vector sobre otro. Es sensible a la magnitud de los vectores (la extensión de la sinopsis) y no es óptima para comparar documentos de longitud variable.

## Conclusiones

- __Vectorización (Acierto)__: La implementación de TF-IDF demostró ser el enfoque más efectivo. Al ponderar los términos según su rareza en todo el conjunto de datos, logra capturar la importancia temática de las palabras, garantizando que el modelo se enfoque en lo que hace única a una película (p. ej., "espionaje" es más importante que "el").

- __Métrica de Similitud (Acierto)__: La Similitud del Coseno es la métrica de elección, ya que al ser independiente de la longitud, asegura que una sinopsis corta pero muy relevante temáticamente no sea penalizada frente a una sinopsis larga y menos específica.