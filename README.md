# NovaRetail: comportamiento de clientes e ingreso anual

**Pregunta de negocio:** ¿Qué variables de comportamiento están asociadas con el ingreso anual generado por los clientes?

[Ver notebook](https://github.com/maicodgonzalez/Sprint8-Explorando-factores-de-comportamiento-en-NovaRetail-/blob/main/S8%20Student%20Version-Project-NovaRetail.ipynb)

Proyecto formativo de análisis exploratorio y correlacional de clientes de comercio electrónico.

## Metodología

- Exploración de tipos de datos, valores faltantes y rangos.
- Correlaciones de variables numéricas y visualización de asociaciones.
- Análisis de variables binarias y categóricas.
- Discusión de limitaciones y propuestas de validación.

## Hallazgos documentados

La documentación existente informa correlación de Pearson de **0,97** entre compras mensuales e ingreso anual, **0,34** entre visitas e ingreso y **0,20** entre publicidad dirigida e ingreso.

La asociación entre compras e ingreso podría ser parcialmente mecánica si el ingreso se construye a partir de las compras. No debe interpretarse como un efecto independiente ni como evidencia causal. Las cifras pertenecen a la ejecución documentada; no garantizan resultados idénticos con otra versión de los datos.

## Datos y herramientas

Dataset formativo: `novaretail_comportamiento_clientes_2024.csv`. Python, pandas, NumPy, Seaborn, Matplotlib y SciPy; Jupyter Notebook.

## Revisión y reproducción

El notebook se puede revisar en GitHub. Actualmente carga el CSV desde `/datasets/novaretail_comportamiento_clientes_2024.csv`, una ruta del entorno de formación. Para ejecutarlo fuera de ese entorno se debe obtener el archivo con autorización y ajustar la ruta. El CSV y un archivo de versiones de dependencias no están incluidos en el repositorio actual.

## Limitaciones y próximos pasos

Correlación no implica causalidad. Pearson describe relaciones lineales y puede verse afectado por valores extremos. Diferenciar significancia estadística de importancia práctica. Validar las hipótesis comerciales con experimentos antes de prometer un incremento de ingresos.
