# Movilidad-urbana-y-productividad-economica-en-ciudades-de-LATAM-Caso-Practico-Tripleten
El caso propuesto se enfoca en el banco: Latin American Development Bank.

En el supuesto se debía entregar un reporte para entender cómo la movilidad urbana (niveles de congestión, tiempos de viaje, retrasos) se relacionaba con la productividad económica (PIB per cápita, desempleo) en las principales ciudades latinoamericanas.

El objetivo del banco era identificar en qué ciudades invertir en infraestructura de transporte para aumentar la productividad y el bienestar de la población.

## Boxplot
![boxplot](screenshots/boxplot.png)

## Distribución
![distribucion](screenshots/histograma.png)

## Gráfica de barras
![barras](screenshots/barras.png)

## 🧾 Resumen ejecutivo

Mediante el análisis de las siguientes variables clave: niveles de congestión, tiempos de viaje, retrasos (movilidad urbana), PIB per cápita y desempleo (productividad económica); se logró responder la pregunta central del negocio:  ¿qué relación existe entre la movilidad urbana y la productividad económica?.

De las variables clave antes mencionadas, se seleccionaron dos como ejes principales para el análisis:

- JamsDelay (FLOAT):	retraso total (en minutos) provocado por la congestión en todas las vías monitoreadas y,

- City GDP/capita (FLOAT): Producto Interno Bruto per cápita en dólares (USD); dicha variable refleja el nivel de productividad económica por habitante.


Se seleccionaron 15 ciudades (Belo Horizonte, Bogotá, Brasilia, Buenos Aires, Curitiba, Fortaleza, Lima, Ciudad de México, Montevideo, Porto Alegre, Recife, Río de Janeiro, Salvador, Santiago, Sao Paulo) de 6 diferentes países (Brasil, Colombia, Argentina, México, Uruguay y Chile) con datos correspondientes al año 2024.


**Metodología**  

- Se cargaron y exploraron los datasets con el fin de identificar columnas, tipos de datos, y comprender la estructura general de los archivos; el resultado fue una revisión preliminar que permitió entender el contenido del mismo.

- Se limpiaron y corrigieron formatos, estandarizando nombres de columnas y tipos de datos (datetime y float).

- Se extrajo el año del dataset y se  filtró por 2024  para analizar patrones generales sin depender de datos diarios. Posteriormente se calcularon los promedios de tráfico por ciudad.

- Se combinaron datasets de tráfico y economía con información unificada por ciudad mediante una intersección (inner).

- Se realizó la validación visual mediante boxplot, histograma y gráfica de barras para identificar distribuciones, outliers y tendencias generales.
