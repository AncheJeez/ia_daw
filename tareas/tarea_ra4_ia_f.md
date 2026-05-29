# Práctica IA (RA4 · f) — IA, tratamiento de datos y minería de datos

## 1) Caso de uso
- **Tipo de aplicación:** Plataforma de Comercio Electrónico (E-commerce B2C) desarrollada con arquitectura web moderna.
- **Problema:** Los usuarios experimentan fatiga de decisión debido a un catálogo muy extenso. La tasa de conversión de carritos abandonados es alta y el ticket medio de compra es bajo debido a la falta de personalización en tiempo real.
- **Usuario:** Cliente final de la tienda web (comprador) y Administrador de marketing (interesado en las métricas de venta).

## 2) Datos y minería de datos
- **Datos:** - *Datos de interacción (Behavioral logs):* Clics en productos, tiempo de permanencia en una página, historial de búsqueda y productos añadidos al carrito.
  - *Datos transaccionales:* Historial de compras anteriores, combinaciones de productos comprados juntos y método de pago.
  - *Metadatos del producto:* Categoría, precio, stock y etiquetas.
- **Tipo minería:** **Clustering (Segmentación)** para agrupar usuarios con comportamientos similares (Algoritmo K-Means) y **Reglas de Asociación** (Algoritmo Apriori/FP-Growth) para descubrir qué productos se compran frecuentemente juntos (Cross-selling).

## 3) Pipeline
- **Recogida:** Los clics e interacciones del usuario en el Frontend se capturan mediante eventos de JavaScript y se envían de forma asíncrona mediante una cola de mensajes (como RabbitMQ o Kafka) para no bloquear el hilo principal, almacenándose en una base de datos NoSQL (MongoDB/Elasticsearch) en forma de logs de actividad.
- **Limpieza:** Un script programado (Job) elimina registros duplicados causados por doble clic, filtra peticiones sospechosas provenientes de bots o web scrapers, y maneja los valores nulos (por ejemplo, rellenando categorías faltantes con etiquetas por defecto).
- **Transformación:** Conversión de las variables categóricas (como el tipo de dispositivo o país) mediante *One-Hot Encoding*. Se normalizan los rangos de precios y el tiempo de navegación, y se construye una matriz dispersa de usuario-artículo (*User-Item Matrix*) que representa las interacciones.
- **Entrenamiento:** Un microservicio en Python (utilizando Scikit-Learn o MLflow) ejecuta el entrenamiento del modelo de clustering de manera offline una vez al día (batch processing) aprovechando las horas de menor carga del servidor.
- **Predicción:** El modelo entrenado genera una API de inferencia que, al recibir el ID de un usuario activo, predice a qué clúster pertenece y calcula el *score* de afinidad para el top 5 de productos recomendados en menos de 50 milisegundos.
- **Uso:** El backend consume esta predicción y añade dinámicamente un array JSON de "productos recomendados" en la respuesta de la API que carga la página principal o el carrito del usuario.

## 4) Integración (DAW/DAM)
- **Backend:** Desarrollado en Node.js (Express) o Java (Spring Boot). Este backend actúa como API Gateway. Cuando recibe una petición de la app, consulta al microservicio de IA (Python/FastAPI) de forma interna, combina las IDs de los productos recomendados con la información real de la base de datos relacional (PostgreSQL para stock y precios actualizados) y sirve la respuesta.
- **Frontend:** Aplicación Single Page Application (SPA) en React/Vue o App Móvil (Flutter/Kotlin). Cuenta con un componente reutilizable llamado `<RecommendedProducts />` que realiza un `fetch()` a la API del backend, mapea los datos y renderiza un carrusel dinámico de productos de forma asíncrona (Lazy Loading).
- **Flujo:** 1. El usuario navega por la web y añade un smartphone al carrito.
  2. El frontend envía el evento al backend.
  3. El backend notifica al servicio de minería de datos.
  4. La IA predice que los usuarios que compran ese móvil suelen comprar un protector de pantalla específico.
  5. El frontend renderiza visualmente el protector en la sección "Comprados juntos habitualmente" antes de que el usuario finalice el pago.

## 5) Valor añadido
- **Mejora:** Personalización absoluta de la experiencia de usuario. En lugar de mostrar productos estáticos o los más vendidos globales, la interfaz se adapta al interés del usuario en tiempo real.
- **Sin IA:** La plataforma mostraría los mismos productos genéricos a todo el mundo, o dependería de reglas manuales y rígidas introducidas por los administradores (ej: "si compra móvil, sugerir siempre la funda X"), requiriendo un mantenimiento humano insostenible para miles de productos.
- **Rentabilidad:** Incremento medible de entre el 15% y el 25% en el valor medio del carrito (AOV - *Average Order Value*) gracias al Cross-selling efectivo, junto con un aumento de la retención de usuarios debido a una navegación más fluida y relevante.