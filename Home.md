# Proyecto 1 - Inteligencia de Negocios

#### Integrantes
- Frank Worman Garcia Eslava
- Carlos Enrique Peñuela Mejia
- Juan Pablo Baldion Castillo

## Sección 1 Documentación del proceso de aprendizaje automático

CanvasML: https://github.com/jpbaldion/Proyecto1_BI/blob/main/CanvasML%20v1.2.1.pdf

## Sección 2 Entendimiento y preparación de los datos

Para el desarrollo del modelo se cuenta con un conjunto de 57063 registros de noticias compuestas por un Título y una Descripción, así mismo cada noticia está etiquetada con un Label el cual representa si es esta es una noticia falsa (0) o no (1). El conjunto no está balanceado ya que se cuenta con más registros de noticias verdaderas que falsas.

Se observa que la mayoría de los artículos hablan de cuestiones políticas ya que las palabras que más se repiten es gobierno, presidente, ministra, partido, congreso, entre otras. Así mismo, se intuye que las noticias son principalmente de España ya que se repiten varias veces palabras como Sánchez (apellido del presidente de España), psoe, podemos, pp y vox (Partidos políticos de España), Catalunya, Madrid (ciudades de España), entre otros indicativos.

![image](https://github.com/user-attachments/assets/372b9462-55ff-4e38-a0b4-cb45602b34f4)
![image](https://github.com/user-attachments/assets/91b8ffeb-dc23-4e87-9645-32e628bba572)
![image](https://github.com/user-attachments/assets/8c463aef-d05e-45e4-a937-cc0d6e02e0b3)


Encontramos 449 registros duplicados y alrededor 2,8% de los registros tiene vacía la columna “Titulo”, tanto los duplicados, como los registros con datos faltantes fueron descartados para la construcción del modelo.
Para la preparación del texto primero se tokenizo los títulos y descripciones para luego pasar todas la palabras a minúsculas, reemplazar los números, remover los signos de puntuación, caracteres no ASCII y por último remover las stopwords utilizando la lista en español que es proporcionada por defecto por la librería nltk.

Se separa un 20% de los datos para realizar las pruebas.


## Sección 3 Modelado y evaluación

1. **Modelo de Regresión Logística** (Frank Worman García Eslava)
La regresión logística es un algoritmo supervisado empleado para problemas de clasificación binaria. En este proyecto se utiliza para predecir la veracidad de una noticia (falsa o verdadera).
Se modela la probabilidad de que una noticia pertenezca a una clase utilizando una función sigmoide, asignando un valor entre 0 y 1.
Con un umbral de decisión (por ejemplo, 0.5), se clasifica la noticia en "falsa" o "verdadera".
Ventajas:
Alta interpretabilidad y eficiencia en problemas de clasificación con dos clases.
2. **Modelo K-Means** (Carlos Enrique Peñuela Mejia)
Algoritmo de aprendizaje  de clustering no supervisado utilizado como experimentación de este tipo de algoritmo es tareas de clasificación de este tipo. Este algoritmo agrupa las noticias en k clusters basándose en similitudes en sus características textuales. Permite identificar agrupaciones naturales que pueden corresponder a noticias de veracidad similar, sirviendo para validar y enriquecer el análisis realizado con modelos supervisados.
Ventajas:
Identificación de patrones y grupos sin necesidad de etiquetas previas, lo que puede aportar información adicional sobre la distribución de las noticias.
Métricas de Evaluación:
Se utilizó el coeficiente de silueta para medir la cohesión y separación de los clusters
3. **Modelo Naïve Bayes** (Juan Pablo Baldion Castillo)
Algoritmo de aprendizaje automático supervisado basado en el teorema de Bayes ampliamente utilizado para la clasificación de datos. Es un algoritmo probabilístico el cual calcula la probabilidad de que una instancia pertenezca a una clase. No requiere necesariamente una cantidad amplia de datos. Es un algoritmo que se utiliza bastante para la clasifición de textos. Fuente: https://arxiv.org/pdf/2102.04458
Dado que el conjunto de datos no están balanceados se intenta realizar una compensación ajustando el class_prior a un valor de [0.5, 0,5] ya que esto evita que el modelo favorezca automáticamente la categoría con más muestra y, por ende, mejora la detección de la categoría minoritaria. Así mismo se reduce el alpha a un 0,1 con el objetivo de suavizar el Laplace para obtener un modelo más estable y mejore la detección de patrones en la clase minoritaria.
Si analizamos los resultados del modelo entrenado evaluando los datos que se utilizaron para entrenarlo se obtiene las siguientes conclusiones: 
- El modelo alcanza una exactitud cercana al 90% en los datos de entrenamiento.
- Presenta un recall para Fake de ~81.8%: todavía hay un porcentaje de noticias Fake que se clasifican como Real (3,491).
- El recall para Real es muy alto (~95.6%), indicando que la mayoría de las noticias Real se clasifican correctamente.
- Los puntajes F1 son bastante sólidos, especialmente para Real (91.5%).
En conjunto, estos números sugieren que el modelo se desempeña bien en entrenamiento, con un ligero sesgo a confundir algunas noticias Fake como Real (FN para Fake).
Sin embargo, cuando le pasamos los datos de test, los cuales son completamente nuevos para el modelo encontramos que el rendimiento baja: 
- La exactitud baja al 70.2%, marcando una caída notable de casi 20 puntos porcentuales respecto al entrenamiento (90%).
- El recall para Fake (54.4%) se reduce drásticamente; casi la mitad de las noticias Fake (2,148) se clasifican erróneamente como Real.
- Para la clase Real, el recall (81.4%) y la precisión (71.8%) son mejores que para Fake, pero también por debajo de los valores en entrenamiento.
 

## Sección 4 Resultados
Se evaluaron tres enfoques de aprendizaje automático para la detección de noticias falsas: Regresión Logística, K-Means y Naïve Bayes. Cada uno de estos modelos presenta características y limitaciones que influyeron en su desempeño.

Regresión Logística: se destacó como el modelo más eficiente para la tarea, con una precisión del 92% y un recall del 8% en la fase de prueba. Su buen desempeño se debe a su capacidad para modelar relaciones lineales entre las características extraídas de los textos y la etiqueta de clasificación. Sin embargo, la reducción en su precisión en comparación con el conjunto de entrenamiento (76%) sugiere la presencia de sobreajuste, lo que indica que el modelo ajustó demasiado bien a los datos de entrenamiento y perdió generalización sobre datos nuevos. A pesar de esto, el alto valor de recall lo convierte en una opción óptima para la detección de noticias falsas, ya que minimiza los falsos negativos y permite identificar la mayoría de las noticias falsas, contribuyendo a la misión de la organización de combatir la desinformación.

Naïve Bayes: mostró un desempeño intermedio, con una precisión de 90% y un F1-score de 90% en la fase de prueba. Si bien este modelo probabilístico es eficaz en escenarios donde la independencia entre características es una suposición razonable. Además, la presencia de ambigüedades y términos con múltiples significados puede afectar la calidad de las predicciones. No obstante, su rápido tiempo de entrenamiento y su relativa robustez lo convierten en una opción viable cuando se requieren soluciones computacionalmente eficientes.

K-Means: al ser un modelo de aprendizaje no supervisado, no logró un desempeño satisfactorio para la tarea de clasificación de noticias falsas. Con una precisión de apenas 34% y un recall de 0.018% en la fase de prueba, sus resultados indican que los datos no forman grupos bien diferenciados en el espacio vectorial utilizado para el clustering. Esto es esperable, ya que el análisis de texto en entornos no supervisados suele requerir técnicas avanzadas de reducción de dimensionalidad o embeddings semánticos que preserven mejor la estructura de los datos. Dado su bajo rendimiento, este modelo no resulta adecuado para la detección de noticias falsas en el contexto del proyecto.

A partir de los resultados obtenidos, se concluye que la regresión logística es el modelo más adecuado para la tarea de clasificación de noticias falsas debido a su alto recall y precisión, lo que garantiza la detección efectiva de contenido potencialmente engañoso. Esto permite a la organización implementar estrategias de mitigación de desinformación con una base sólida en modelos analíticos.



### Identificación de palabras clave en noticias falsas
Para comprender mejor los patrones lingüísticos que caracterizan las noticias falsas, se realizó un análisis de frecuencia de términos en los textos clasificados como falsos. Algunas de las palabras más recurrentes incluyen:

a. Palabras sensacionalistas: "urgente", "exclusivo", "impactante", "revelador", "descubierto".
b. Términos que apelan a la emocionalidad y el miedo: "alarmante", "peligro", "conspiración", "crisis", "amenaza".

2. Justificación de la importancia de este análisis para la organización
Este análisis es fundamental para la organización por las siguientes razones:

Optimización del modelo de detección de noticias falsas:

a. La identificación de términos característicos permite mejorar la selección de características utilizadas en los modelos de aprendizaje automático.

b. Desarrollo de estrategias preventivas contra la desinformación:

c. Conociendo los patrones lingüísticos de las noticias falsas, la organización puede desarrollar filtros automáticos para identificar contenido sospechoso en tiempo real.
Se pueden implementar alertas tempranas para advertir a los lectores cuando un artículo contenga una alta densidad de términos sospechosos.

## Sección 5 Trabajo en equipo

### Roles y Puntos
- 
- Carlos Enrique Peñuela Mejia – Líder de Analítica - 33
- Juan Pablo Baldion Castillo – Líder de Datos - 33

#### Frank Worman Garcia Eslava – Líder del Proyecto - 34 Puntos
**Tareas**
- Entendimiento de los datos
- Limpieza de los datos
- Implementación de algoritmo de regresión logística

#### Carlos Enrique Peñuela Mejia – Líder de Analítica - 33 Puntos
**Tareas**
- Análisis de resultados
- Video de presentación
- Implementación del algoritmo de K-means

#### Juan Pablo Baldion Castillo – Líder de Datos - 33 Puntos
 **Tareas**
- Preparación de los datos y vectorización de los datos
- Redacción del CanvasML
- Implementación del algoritmo Naive Bayes

## Video del proyecto: https://www.youtube.com/watch?v=CHYbJaYDCEk
