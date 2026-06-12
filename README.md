# Análisis de Películas Imdb (PowerBI)

## Descripción del proyecto
Este proyecto presenta un análisis de películas (Entre 1980-2026) considerando un dataset con calificaciones y votos de Imdb ([**Kaggle dataset**](https://www.kaggle.com/datasets/elvisbui/imdb-top-movies-1980-2026)). Permitiendo analizar la evolución del cine desde la década de los 80 hasta la actualidad.

## Objetivos del proyecto
- Identificar las tendencias y evolución del cine a través de análisis por género, década y determinar si existe relación directa entre la cantidad de votos y las calificaciones.
- Analizar el comportamiento del género predominante y la evolución en la época con mejores evaluaciones.

## Stack Tecnológico
- Dataset (csv)
- Power BI
- DAX
- Power Query
- Git/GitHub

## Modelo de Datos Análitico
Modelo basado en esquema estrella compuesto por:

- **Movies:** Lista de películas evaluadas. Incluye calificación y cantidad de votos. 
- **Genres:** Tabla adicional creada en PowerQuery para mantener la lista de géneros a los que pertenece cada película.

<img width="780" height="407" alt="image" src="https://github.com/user-attachments/assets/e0c8e415-477c-44c9-9647-b348e368c56c" />


## Desarrollo
- Obtención de dataset en el sitio Kaggle.
- Incorporar fuente de datos (csv) en proyecto Power BI
- Aplicar transformaciones y limpiezas con Power Query:
    - Se duplica tabla "Movies" para independizar en una tabla nueva los géneros a los que pertenece cada película. Se renombra dicha tabla como "Genres"
    - Se elimina columna género de la tabla "Movies".
    - Se transforma la calificación de número entero a decimal.
- Por medio de la vista de modelo, se establece la relación entre la tabla "Movies" y "Genres". Con sentido bidireccional para permitir que se pueda recorrer la relación en ambos sentidos. 
- Se genera una tabla de medidas donde se incorpora:
    - Total_Peliculas: Cuenta el número total de películas.
    - Votos_Totales: Suma la cantidad de votos.
    - Avg_Rating: Calcula la calificación promedio de las películas.
    - Rnk9_Peliculas: Cuenta la totalidad de películas que se encuentran con calificaciones desde 9,0 hacia arriba.  
    - Coeficiente_Correlacion: Medida que calcula el coeficiente de correlación entre los votos y las calificaciones. 

 
## Páginas de informe e interpretación de los datos 

### Resumen General

<img width="1418" height="781" alt="image" src="https://github.com/user-attachments/assets/6aac73da-523b-4d93-8c03-91867b41112b" />

La primera página del informe, permite tener una mirada general de como se ha comportado el cine desde la década de los 80 hasta el período actual.

Se incorporan KPIs clave que muestran la cantidad total de películas, la cantidad de votos acumulados, la calificación promedio y el número de títulos calificados con nota igual o superior a 9. Estas métricas nos permiten tener un acercamiento rápido al análisis.

A través del gráfico de distribución, se observa que el género "Drama" concentra la mayor cantidad de producciones, representando el 56,73% del total, seguido por Comedia y Acción. Esto demuestra que el cine ha estado fuertemente marcado por narraciones dramáticas.

El análisis temporal visualizado en los gráficos de líneas, permite contrastar el comportamiento entre la cantidad de títulos evaluados versus la calificación promedio. Se puede identificar que la cantidad de producciones han ido en aumento con los años, a diferencia de las calificaciones promedio, que a pesar de las variaciones, tiende a la baja. Podría determinarse de forma generalizada que hoy se produce más, pero la percepción promedio del público disminuye. 

Finalmente, la tabla nos permite explorar los títulos desde los mejores calificados a los peor evaluados. 


### Análisis por género

<img width="1416" height="772" alt="image" src="https://github.com/user-attachments/assets/2fde994e-6c8e-4d7d-b97e-4ba54864d2d1" />

En la segunda página del informe los datos toman un enfoque básado en el género. Inicializando con la categoría predominante "Drama".

Esta categoría posee un total de 541 millones de votos. Si revisamos la cifra total de todos los datos en la primera página del informe (1 mil millones), podemos deducir que es una de las categorías más votadas, con poco más del 50% de la totalidad de votos.

En cuanto a la calificación promedio 6,6/10, podemos determinar que posee calificaciones sobre el promedio total (6,4/10). Y que acumula 5 de las 9 películas evaluadas sobre 9. Esto puede demostrar, que es uno de los géneros más populares.

En cuanto a la cantidad de películas evaluadas podemos notar que el peak de producciones se establece en la década del 2010.

La evolución temporal, muestra que la producción de películas de este género ha ido en aumento con un peak en el año 2018. Aunque ultimamente ha presentado caidas desde el año 2023, comparado a años anteriores.

En cuanto a la calificación promedio, la percepcion del público ha ido a la baja, donde en la década de 1980 se presentaba un promedio de 6,9/10 , mientras que en la década del 2020 hay un promedio del 6,4/10. Con un declibe sostenido de 0,1 hasta la década del 2010 y un descenso de 0,2 entre 2010 y la actualidad.

En sintesis, la producción de películas de drama ha ido en aumento durante los años, pero las calificaciones han decrecido lentamente. Con una caída más marcada entre 2010 y la actualidad.

Dichos análisis pueden revisarse en detalle por cada género. Pero en este caso se hizo enfoque en la categoría predominante.


### Análisis por década

<img width="1415" height="758" alt="image" src="https://github.com/user-attachments/assets/11b96ee8-6e68-4c10-9774-5e922e36ebee" />

Para la tércera página, enfocada en década. Se analiza el comportamiento en la década de 1980, época que presenta los mayores valores de evaluación de películas.

En dicho período se presenta un promedio de calificación de 6,6/10. Superior a la media de 6,4/10. Sin embargo, en este período no se presentan películas calificadas sobre 9. 

En 1980 se produjeron más películas del genero "Drama" con 644 peliculas de un total de mil, seguido del género comedia. Manteniendo la predominancia que se ha visto anteriormente.

A través del tiempo se puede visualizar un aumento en cantidad de películas con peak en el año 1988. Por otro lado, la calificación promedio tiende a la baja, aunque manteniendose constante por algunos años.

Se concluye que a pesar de tener un promedio sobre la media en calificaciones y la menor cantidad de producciones evaluadas (Lo que refleja los habitos de consumo de cine de la época). Se apega a la sintesis general, donde se nota un crecimiento en las producciones pero una disminución gradual en la categorización promedio. Patrón que se refleja también en las épocas posteriores.


### Votos vs calificación

<img width="1408" height="783" alt="image" src="https://github.com/user-attachments/assets/f03388ea-bffd-49d7-ae58-9571c111c821" />

La siguiente página del informe busca poder determinar si existe una relación directa entre la cantidad de votos y las calificaciones.

A través del gráfico de dispersion se puede ver claramente que no existe mayor relacion entre ambas variables, respaldado por un coeficiente de 0,26. Lo que confirma que la cantidad de votos no afecta el nivel de evaluación.

Adicionalmente, podemos visibilizar por medio de la gráfica de calor la totalización de peliculas en la que se basa el estudio y donde se concentran en mayor medida. Se visibiliza que la categoría "Drama" acumula la mayor cantidad de películas, con especial concentracion en la década del 2010. Esto refuerza las conclusiones anteriores de su predominancia.

Así mismo, podemos divisar en el detalle de películas por calificaciones y votos que hay gran variación entre estas dos variables. Por ejemplo, la pelicula "Mission C1000", con una de las mejores calificaciones (9,3/10) posee solo 5.776 votos, mientras que la película "The Shawshank Redemption" (misma calificación), cuenta con una cantidad de 3.182.733 votos. 

En conclusión, la cantidad de votos refleja popularidad pero no determina la calidad percibida.

Este hallazgo refuerza la idea de que popularidad y calidad son métricas complementarias, y deben analizarse en conjunto para comprender la evolución del cine.

>[!NOTE]
>
>Dentro del proyecto puede encontrar un archivo PDF con las páginas del informe de Power BI.
>

