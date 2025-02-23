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

## Sección 5 Trabajo en equipo

### Roles y Puntos
- Frank Worman Garcia Eslava – Líder del Proyecto - 34
- Carlos Enrique Peñuela Mejia – Líder de Analítica - 33
- Juan Pablo Baldion Castillo – Líder de Datos - 33
