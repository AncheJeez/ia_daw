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
