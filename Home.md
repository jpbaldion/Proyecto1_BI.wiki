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

1. Modelo de Regresión Logística (Frank Worman García Eslava)
2. Modelo K-Means (Carlos Enrique Peñuela Mejia)
3. Modelo Naïve Bayes (Juan Pablo Baldion Castillo)

## Sección 4 Resultados

## Sección 5 Trabajo en equipo

### Roles y Puntos
- Frank Worman Garcia Eslava – Líder del Proyecto - 34
- Carlos Enrique Peñuela Mejia – Líder de Analítica - 33
- Juan Pablo Baldion Castillo – Líder de Datos - 33
