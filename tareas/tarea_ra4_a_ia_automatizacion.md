# Práctica IA (RA4 · a) — Automatización y optimización

## 1) Proceso elegido
- **Nombre del proceso:** Clasificación, priorización y asignación de tickets de soporte técnico (Triaje de Incidencias).
- **Contexto (empresa/servicio web/IT):** Departamento de Soporte y Operaciones IT (Helpdesk) en una empresa de software como servicio (SaaS).
- **Rol/es implicados:** Agente de Soporte Nivel 1 (L1) / Coordinador de Mesa de Ayuda (Helpdesk Triager).

## 2) ANTES (sin IA)
- **Pasos (5–7):**
  1. El cliente o usuario interno genera un ticket a través de un formulario web o correo electrónico explicando su problema.
  2. El ticket entra en una bandeja de entrada general ("Bolsa común") sin ninguna etiqueta o prioridad asignada por defecto.
  3. El Agente L1 abre el ticket de forma manual y lee el texto de la descripción para comprender el problema.
  4. El Agente L1 busca en la base de conocimientos o histórico si el problema es crítico (p. ej., caída del servidor) o menor (p. ej., cambio de contraseña).
  5. El Agente L1 asigna manualmente la prioridad (Baja, Media, Alta, Crítica) y la categoría (Facturación, Bug de Software, Hardware, Accesos).
  6. El Agente L1 redirige el ticket al equipo especialista correspondiente (Soporte N2, Administradores de Redes, Desarrolladores).
- **Tiempo aproximado por caso:** Entre 15 y 20 minutos por ticket (desde que entra hasta que se asigna correctamente al equipo adecuado).
- **Problemas / cuellos de botella:** - **Efecto cuello de botella:** Si entran muchos tickets a la vez (p. ej., por una caída del servicio), el agente L1 se satura y los tickets críticos tardan horas en ser detectados.
  - **Error humano:** Clasificaciones erróneas debido a la fatiga o ambigüedad en la descripción del usuario, lo que provoca rebotes del ticket entre departamentos ("ping-pong de tickets").
## 3) DESPUÉS (con IA)
- **¿Qué automatiza la IA?:** La IA automatiza la **extracción** de entidades clave del texto, la **clasificación** automática de la categoría del ticket y la **predicción** del nivel de urgencia o prioridad en tiempo real nada más recibir el mensaje.
- **¿Qué queda para humanos?:** Los humanos se encargan de la **validación** de casos marcados con "baja confianza" por la IA, la resolución de **excepciones** complejas y la toma de **decisiones críticas** (como activar un protocolo de crisis si la IA detecta una anomalía masiva).
- **Datos necesarios (tipos de datos, sin datos personales):** - Texto plano de los logs de error adjuntos.
  - Texto de la descripción y el asunto del ticket (anonimizado).
  - Metadatos del sistema (sistema operativo del usuario, componente del software afectado, hora de creación).
- **Modelo/técnica (NLP, clasificación, recomendación, visión, etc.):** Procesamiento de Lenguaje Natural (NLP) mediante modelos de clasificación de texto basados en Transformers (como BERT o LLMs ajustados) para clasificación multiclase y análisis de sentimiento/urgencia.

## 4) Optimización (mejora medible)
Define 3 métricas con valores antes/después:
- **Tiempo:** Tiempo Medio de Triaje y Asignación (MTTA). 
  - *Antes:* 18 minutos por ticket. 
  - *Después:* Menos de 30 segundos por ticket (reducción del 97%).
- **Coste:** Horas operativas del equipo L1 dedicadas exclusivamente a organizar la bandeja de entrada.
  - *Antes:* 2 agentes a tiempo completo (80 horas semanales) dedicados solo al triaje.
  - *Después:* 1 agente dedica solo 5 horas semanales a revisar excepciones de la IA (ahorro de más del 90% en horas de gestión de triaje).
- **Calidad:** Tasa de rebote del ticket (tickets mal asignados que vuelven a reasignarse).
  - *Antes:* 22% de tasa de rebote por errores de clasificación humana.
  - *Después:* Reducción a un 4% de tasa de rebote gracias a la precisión del modelo NLP entrenado.

## 5) Diagrama del flujo (ASCII o Mermaid)
```mermaid
graph TD
    A[Ticket de Usuario] --> B{¿Hay IA integrada?}
    
    subgraph Proceso ANTES
    B -->|No| C[Agente L1 lee el ticket manual]
    C --> D[Determina prioridad a ojo]
    D --> E[Busca departamento idóneo]
    E --> F[Asignación Manual a N2/N3]
    end

    subgraph Proceso DESPUÉS
    B -->|Sí| G[Modelo NLP analiza texto]
    G --> H{¿Confianza > 85%?}
    H -->|Sí| I[Clasificación y Asignación Automática]
    H -->|No| J[Bandeja de Revisión Humana - L1]
    J --> I
    end

    I --> K[Resolución por el Técnico Especialista]

6) Riesgos y mitigación
Riesgo 1: Alucinaciones o falsos negativos en incidencias críticas. Que el modelo NLP no interprete bien la ironía o el lenguaje de un usuario enfadado y clasifique una caída total del sistema como una consulta de "Baja prioridad".

Mitigación 1: Humano en el bucle (Human-in-the-loop) y umbrales de confianza. Configurar un umbral de seguridad: cualquier ticket cuyo score de confianza de la IA sea inferior al 85% se desvía automáticamente a revisión manual. Además, palabras clave críticas (ej: "seguridad", "hack", "caído") saltan la IA e imponen prioridad alta por regla dura.

Riesgo 2: Deriva del modelo (Model Drift) por cambios en el producto. Si la empresa lanza un módulo de software nuevo, la IA no sabrá clasificar los nuevos tipos de errores porque no estaban en sus datos de entrenamiento.

Mitigación 2: Auditoría, reentrenamiento continuo y trazabilidad. Establecer un pipeline de auditoría mensual donde se revise el 5% de los tickets automatizados y se reentrene el modelo trimestralmente con los nuevos tipos de tickets generados en producción.

7) Fuente oficial
Enlace: Documentación oficial de Google Cloud sobre soluciones de IA aplicadas a la clasificación y atención al cliente (Contact Center AI / Document AI para clasificación de texto): https://cloud.google.com/solutions/contact-center-ai-platform