Práctica IA (RA4 · b+c) — Big Data, análisis, rentabilidad y valoración IA
1) Caso y objetivo de negocio

Empresa/sector (real o ficticia):
Amazon — comercio electrónico.

Problema a resolver:
Mostrar a cada usuario los productos que realmente le interesan entre millones de artículos disponibles.

Objetivo de negocio (rentabilidad):
Aumentar ventas y el valor medio de compra mediante sistemas de recomendación personalizados.

2) Big Data: recogida masiva de datos

El sistema trabaja con Big Data porque maneja grandes cantidades de datos con mucho volumen, gran velocidad de generación y variedad de formatos.

Fuentes de datos

    Fuente 1: Historial de compras de los usuarios
    Incluye productos comprados, fecha, precio, categorías y frecuencia de compra.

    Fuente 2: Navegación en la web
    Datos de páginas visitadas, productos vistos, tiempo en cada página, clics y búsquedas.

    Fuente 3: Valoraciones y reseñas de productos
    Comentarios escritos por los usuarios y puntuaciones de productos.

Volumen / velocidad (estimación)

Millones de usuarios activos diarios.

Miles de eventos por segundo (clics, búsquedas, compras).

Terabytes o petabytes de datos generados continuamente.

Formatos de datos

Texto (reseñas de usuarios)

Eventos de navegación

Datos estructurados de compras

Series temporales (historial de actividad)

3) Tratamiento/análisis: pipeline de datos
Ingesta (captura/eventos)

Los datos se capturan automáticamente cuando el usuario:

navega por la web, hace clic en un producto, realiza una compra, escribe una reseña

Estos eventos se envían a sistemas de streaming de datos
Limpieza / normalización

Se eliminan datos incorrectos o duplicados y se estandarizan formatos como:
identificadores de usuario, categorías de productos, fechas y precios, Almacenamiento (data lake / warehouse)

Los datos se almacenan en grandes sistemas distribuidos como:
Data Lakes para datos masivos, Data Warehouses para análisis estructurado, Preparación de variables (features)

Se generan variables útiles para el modelo de IA, por ejemplo:
productos más vistos por un usuario, categorías favoritas, frecuencia de compra, similitud entre usuarios


4) IA aplicada: modelo y decisión
Tipo de IA / técnica

    Sistema de recomendación (machine learning)
    Basado en filtrado colaborativo y predicción de preferencias.

    Entrada del modelo

El modelo utiliza datos como:

    historial de compras

    productos vistos

    usuarios similares

    valoraciones de productos

    Salida del modelo

El sistema genera una lista de:

    productos recomendados para cada usuario

Ejemplo:

    “Clientes que compraron este producto también compraron…”

La empresa usa estas recomendaciones para mostrar productos personalizados en la web


5) Rentabilidad: KPIs antes/después
KPI 1 (tasa de conversión)

    Antes: 3 % de visitantes compraban un producto

    Después: 4.5 %

Por qué mejora la rentabilidad:
Las recomendaciones muestran productos relevantes y aumentan las compras.

KPI 2 (valor medio del carrito)

    Antes: 40 € por compra

    Después: 55 €

Por qué mejora la rentabilidad:
Los usuarios añaden productos sugeridos al carrito.

KPI 3 (ventas generadas por recomendaciones)

    Antes: 10 % de ventas provenientes de sugerencias

    Después: 30 %

Por qué mejora la rentabilidad:
La IA dirige al usuario hacia productos que probablemente comprará.

6) Diagrama del pipeline (mermaid)
flowchart TD

A[Usuarios / Web / App] --> B[Ingesta de datos<br>(clics, compras, reseñas)]
B --> C[Limpieza y normalización]
C --> D[Almacenamiento<br>(Data Lake / Warehouse)]
D --> E[Preparación de variables]
E --> F[Modelo de IA<br>(recomendación)]
F --> G[Recomendaciones personalizadas]
G --> H[Decisión de negocio<br>(mostrar productos sugeridos)]

7) Riesgos y mitigación
Riesgo 1: Sesgo en los datos

El sistema puede recomendar siempre los mismos productos populares y limitar la diversidad.

Mitigación 1:
Implementar revisión humana y auditorías del algoritmo, además de introducir diversidad en las recomendaciones.

Riesgo 2: Privacidad de los usuarios

El análisis de comportamiento puede afectar a la privacidad.

Mitigación 2:
Aplicar anonimización de datos y cumplimiento del RGPD, limitando el acceso a información personal.

8) Valoración (criterio c): importancia presente y futura de la IA

Actualmente la inteligencia artificial es una herramienta clave para las empresas porque permite analizar grandes cantidades de datos y tomar decisiones más rápidas y precisas. Las empresas utilizan IA para mejorar la productividad, automatizar procesos, personalizar servicios y detectar fraudes o anomalías. Esto aumenta la eficiencia y reduce costes operativos.

En el futuro, la IA probablemente evolucionará hacia sistemas más avanzados como IA generativa, agentes autónomos y automatización inteligente de procesos. Muchas tareas administrativas o analíticas podrán realizarse automáticamente, permitiendo a los trabajadores centrarse en tareas más creativas o estratégicas.

En conclusión, la IA tendrá un papel cada vez más importante en la economía y en la sociedad. Su uso puede generar grandes beneficios para empresas y usuarios, pero debe desarrollarse de forma responsable, transparente y con supervisión humana para minimizar riesgos.

9) Fuentes oficiales

Big Data / analítica:
https://www.ibm.com/topics/big-data

IA / sistemas de recomendación:
https://developers.google.com/machine-learning/recommendation