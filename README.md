# Validando hipótesis de negocio con pruebas estadísticas / Validating business hypothesis using statistical tests 

## ES Español (English below)

**Rol:** Analista de Datos (Prácticas).
**Herramientas:** Jupyter Notebook, Python (Pandas, Numpy, Scipy, Matplotlib y Seaborn).
**Habilidades:** Exploración, validación y análisis estadístico de experimento A/B.

### Descripción del proyecto
Proyecto de Bootcamp TripleTen para una empresa de marketing digital con el fin de ejecutar un experimento A/B en la página de inicio (landing page), comparando dos versiones (A y B) con el objetivo de mejorar la tasa de conversión y el valor económico por usuario.

### Objetivos del proyecto
Explorar, validar y analizar estadísticamente el experimento A/B para identificar diferencias significativas entre las páginas y traducir los resultados en recomendaciones para el negocio. Se busca responder las siguientes preguntas
- ¿Existe una diferencia significativa en el gasto promedio por usuario convertido entre ambas versiones?
- ¿Qué versión de la página (A o B) genera mayor tasa de conversión?
- ¿La conversión depende de la fuente de tráfico?
- ¿El tipo de usuario (nuevo o recurrente) influye en la conversión?
- ¿Qué hallazgos o insights permiten optimizar la estrategia de marketing y el diseño de la página de inicio (landing page)?

### Preparación de los datos  
Se utilizó un dataset (landing_experiment.csv), el cual se exploró y se validó la calidad de los datos que se requerían para el presente análisis. 

#### Tareas realizadas:  
- Carga de datos y descripción general.
- Análisis y validación de datos.
- Cálculo de estadísticas para medir diferentes variables entre ambas páginas (gasto_promedio por usuario y prueba T de Student).
- Comparación de tasas de conversión para ambas versiones (Prueba Z).
- Relación entre la fuente de tráfico y la conversión y entre tipo de usuario y conversión (prueba chi-cuadrada).
- Creación de visualización y gráficos del Experimento A/B.
- Reporte de hallazgos.

### Hallazgos clave

Comparación de página (A vs B)
- Gasto promedio por usuario que convirtió: en total, los usuarios que convirtieron en la Página A gastaron en promedio 61.08, mientras que los que conviertieron en la Página B gastaron una media de 68.74, es decir, 7.65 más respecto a los primeros.
- Interpretación: Esta diferencia fortalece el supuesto de que la Página B tiene mejor promedio de gasto respecto a la Página A, ya que esa diferencia de 7.65 representa un 10% más

Tasa de conversión:
- La Página A tiene una tasa de conversión de 12.57%, mientras que la Página B de 15.96%
- Interpretación: La Página B tiene una diferencia en la tasa de conversión de 3.38% mayor respecto a la Página A, mostrando que es más eficiente en este rubro

Segmentación por fuente de tráfico
- En cuanto a la fuente de tráfico, vemos que el órganico es el que mayor número de usuarios y conversiones tiene, sin embargo, proporcionalmente las cuatro fuentes de tráfico reflejan un promedio de conversión muy similar (evidencia de pruebas estadísticas y gráficos de barras).
- Interpretación: La fuente de tráfico orgánica tiene mayor impacto en cuanto a número de usuarios se refiere, pero a final de cuentas, todas convierten proporcionalmente de manera parecida. El estudio de Chi-cuadrada nos muestra que sí hay una asociación entre ambas variables.

Segmentación por tipo de usuario
- Aquí se pudo observar que los usuarios nuevos son los que más convierten en cuanto a cantidad, sin embargo, proporcionalmente hablando, tanto los nuevos como los recurrentes arrojaron una tasa de conversión muy similar.
- Interpretación: La prueba estadística nos mostró que no hay evidencia de una asociación entre estas dos variables, por lo que el tipo de usuario no parece presentar alguna relevancia para comprender las conversiones

### Recomendaciones
Dado que la Página B tiene mejor tasa de comversión y mayor gasto promedio y total, se puede proponer que es más eficiente, aunque deben realizarse más pruebas, quizá en periodos de tiempo diferentes.
Los usuarios nuevos realizan más conversiones y la fuente orgánica de tráfico es la más dominante; se pueden diseñar campañas de marketing para enfocarse en esas categorías para aumentar la cantidad de ventas.


# Validating business hypothesis using statistical tests

## EN English (Spanish above)


**Role:** Data Analyst (Intern).
**Tools:** Jupyter Notebook, Python (Pandas, Numpy, Scipy, Matplotlib and Seaborn).
**Skills:** Exploration, validation and statistical analysis of an A/B Test. 

### Project description
TripleTen Bootcamp project for a digital marketing business in order to execute an A/B Test on the landing page, comparing two versions of it (A and B) aiming to improve the conversion rate and the economic value per user. 

### Project goals
Explore, validate and statistically analyze an A/B Test in order to identify meaningfull differences between the versions of the landing page and translate the results into insights for the business. The following questions must be addressed:
- Is there a significative difference in the average spend per user converted among both versions?
- Which landing page version (A or B) has a better convertion rate?
- Is the convertion related the traffic source?
- The type of user influences the convertion?
- Which insights or findings allow to improve the marketing strategy and the landing page´s design?

### Data preparation  
One dataset was used (landing_experiment.csv): it was explored and then a quality data validation in order to perform the current analysis.

#### Tasks performed:  
- Data load and general descriptions.
- Data Analysis and Validation.
- Statistical analysis for several variables among both landing pages (average_spend per user and T-Test).
- Convertion rate comparison for both versions (Z-Test).
- Relation between traffic source and convertion rate and between user type and convertion rate (Chi-square test).
- Graphic and visualization creation of the A/B Test.
- Insight report

### Key Findings

Landing Page Comparsion (versions A and B)
- Average_spend per user that converted: the users that converted on Page A spend an average of 61.08, whereas the users from Page B spent and average of 68.74, which is 7.65 more than the first ones. 
- Interpretation: this difference supports the idea that Page B has a better average_spend than Page A (10% more).

Convertion Rate:
- Page A has a convertion rate of 12.57%, whereas Page B convertion rate is higher: 15.96%
- Interpretation: Page B has a 3.38% more convertion than Page A, being more efficient. 

Traffic source segmentation
- Regarding traffic source, the organic is the one that has more users and convertions, although the four traffic sources have a very similar convertion rate average, as the statistical tests and graphics show).
- Interpretation: the organic traffic source has more impact in number of users, but at the end, all of them convert similarly. The Chi-square tests demonstrates that there is a correlation between both variables. 

User type segmentation
- The new users convert more (in amount), but the convertion rate is very similar among both types or user. 
- Interpretation: The statistical tests show that there´s no evidence of a relationship between these two variables. 

### Recommendations
Since Page B has a better convertion rate and a higher average_spend, it is more efficient, although more tests are suggested (like with different time periods).
The new users convert more and the organic source of traffic is more predominant, therefore suggesting a marketing focus on these categories to see if that impacts the amount of sales. 
