# validacion_de_hipotesis_con_estadistica
Proyecto de Bootcamp TripleTen: Validando hipótesis de negocio con pruebas estadísticas

Como analista de datos en el equipo de marketing digital de una empresa de ecommerce se ejecutó un experimento A/B en la página de inicio (landing page), comparando dos versiones (A y B) con el objetivo de mejorar la tasa de conversión y el valor económico por usuario.
La empresa necesita una decisión basada en datos para definir qué versión implementar, considerando la tasa de conversión, el gasto promedio y el comportamiento por canal de tráfico y tipo de usuario.
Para ello, se trabajó con el dataset: /datasets/landing_experiment.csv: información de usuarios expuestos a las versiones A y B, incluyendo región, dispositivo, fuente de tráfico, tipo de usuario, conversión y gasto.

**🎯 Objetivo:**
Explorar, validar y analizar estadísticamente el experimento A/B para identificar diferencias significativas entre las páginas y traducir los resultados en recomendaciones para el negocio.

**💡 Preguntas del negocio**
¿Existe una diferencia significativa en el gasto promedio por usuario convertido entre ambas versiones?
¿Qué versión de la página (A o B) genera mayor tasa de conversión?
¿La conversión depende de la fuente de tráfico?
¿El tipo de usuario (nuevo o recurrente) influye en la conversión?
¿Qué hallazgos o insights permiten optimizar la estrategia de marketing y el diseño de la página de inicio (landing page)?

**🎯 Aprendizaje del proyecto**
- Explorar y validar un dataset proveniente de un experimento A/B real.
- Comparar métricas de negocio mediante pruebas estadísticas apropiadas.
- Interpretar resultados estadísticos desde una perspectiva de negocio.
- Visualizar resultados para respaldar conclusiones.
- Comunicar hallazgos o insights de forma clara a stakeholders no técnicos.

**Detalles y consideraciones importantes**
Unidad de análisis: cada fila representa un usuario expuesto a una única versión de la página de inicio.
La variable landing define los grupos del experimento A/B:
A: versión de control (página A)
B: versión de prueba (página B)
converted es la variable objetivo principal del experimento:
1 → El usuario realizó una compra
0 → El usuario no convirtió
La variable gasto solo tiene valores mayores a cero cuando converted = 1.
  Esto es importante para:
Filtrar correctamente al comparar gasto promedio.
Evitar sesgos al incluir usuarios que no convirtieron.
Las variables region, traffic_source y user_type permiten analizar la conversión por segmentos y validar si existen efectos diferenciales.
El experimento está balanceado entre las versiones A y B, lo que permite aplicar pruebas estadísticas con confianza.

**📝 Plan de acción (pensamiento programático)**
Contexto del negocio: el objetivo es evaluar el experimento A/B y recomendar qué versión de la página de inicio debe implementarse, usando evidencia estadística sólida.
