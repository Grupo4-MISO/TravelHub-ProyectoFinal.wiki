## Vista funcional

![Arquitectura-Travelhub-Vista funcional](https://github.com/user-attachments/assets/7930d02f-4b00-4251-94e1-613c1cdf2475)

## Vista despliegue

![Arquitectura-Travelhub-Vista Despliegue](https://github.com/user-attachments/assets/c1fb56d0-847b-4b9f-86a2-589f84724789)

## Vista de información
<img width="1205" height="811" alt="image" src="https://github.com/user-attachments/assets/b7fefb4f-1cb1-4ec1-9c4b-271822ef5519" />

## Decisiones Arquitectónicas

### Microservicios

El uso de una arquitectura basada en microservicios favorece varios de los ASR (Architectural Significant Requirements) priorizados para el proyecto:

- **Alta disponibilidad:** Facilita la implementación de estrategias de despliegue como *rolling updates* o *blue-green deployments*, reduciendo o eliminando tiempos de indisponibilidad.
- **Aislamiento de fallos:** Permite desacoplar servicios a nivel de infraestructura, evitando que la indisponibilidad de uno afecte en cascada al resto del sistema.
- **Escalabilidad independiente:** Cada servicio puede escalar según su propia demanda, optimizando el uso de recursos.
- **Evolución controlada:** Facilita extender o modificar la lógica de un servicio sin impactar directamente a los demás, siempre que los contratos estén bien definidos.
- **Soporte para comunicación asíncrona:** Favorece arquitecturas orientadas a eventos, lo que mejora la resiliencia y el desacoplamiento.

---

### Patrón CQRS

La adopción del patrón CQRS (Command Query Responsibility Segregation) contribuye significativamente a los atributos de disponibilidad y escalabilidad:

- **Escalado independiente:** Permite escalar de manera separada los componentes de lectura y escritura según la carga específica de cada uno.
- **Aislamiento de responsabilidades:** Un fallo en el modelo de escritura no necesariamente impacta el modelo de lectura, y viceversa.
- **Optimización tecnológica:** Habilita el uso de estrategias de almacenamiento diferenciadas (por ejemplo, bases de datos relacionales para escritura y no relacionales para lectura), adaptadas a las necesidades de cada caso.
- **Mejor desempeño en consultas complejas:** El modelo de lectura puede diseñarse específicamente para consultas eficientes, sin comprometer la integridad transaccional del modelo de escritura.

---

### Comunicación asíncrona

La comunicación basada en eventos refuerza la resiliencia y el desacoplamiento del sistema:

- **Desacoplamiento total:** Los servicios no requieren conocimiento directo entre sí. Por ejemplo, el servicio de `Reservas` puede emitir un evento `NuevaReserva`, que el servicio de `Notificaciones` consume de forma independiente.
- **Escalabilidad flexible:** Es posible aumentar el número de consumidores para procesar mensajes sin afectar al productor, y viceversa.
- **Tolerancia a fallos:** Si un servicio consumidor falla, los mensajes permanecen en el sistema de mensajería hasta que el servicio se recupere, evitando pérdida de información.
- **Mejor absorción de picos de carga:** Las colas actúan como buffer, estabilizando el sistema ante variaciones abruptas de tráfico.

---

### Redundancia de la información

La redundancia controlada mejora la disponibilidad y el desempeño:

- **Uso de caché:** Implementar mecanismos de caché para datos que no cambian frecuentemente reduce la latencia y la carga sobre los servicios principales.
- **Continuidad parcial del servicio:** Permite que ciertas funcionalidades sigan operando incluso si el servicio de lectura o escritura presenta fallos temporales.
- **Replicación de datos:** Puede utilizarse replicación para asegurar disponibilidad en escenarios de alta demanda o fallos de infraestructura.

---

### Monitoreo y observabilidad

El monitoreo continuo es esencial para garantizar la estabilidad del sistema:

- **Detección temprana de fallos:** Permite identificar anomalías y alertar al equipo de forma inmediata.
- **Seguimiento de métricas clave:** Latencia, tasa de errores, disponibilidad, uso de recursos y métricas de negocio.
- **Trazabilidad distribuida:** Facilita entender el flujo de una solicitud a través de múltiples servicios.
- **Mejora continua:** Proporciona información valiosa para optimizar rendimiento y anticipar problemas antes de que afecten a los usuarios.

--------------------------------
## Experimento I

| Título del experimento | Evaluación del tiempo de respuesta del motor de búsqueda de hospedajes con patrón Cache-Aside |
|------------------------|----------------------------------------------------------------------------------------------|
| Propósito del experimento | Validar si la implementación del patrón arquitectónico Cache-Aside en el servicio de búsquedas permite cumplir el requisito no funcional de latencia (≤ 800 ms p95), optimizando el flujo de consulta de disponibilidad de hospedajes dentro de la arquitectura de microservicios de TravelHub. |
| Resultados esperados | Verificar que el tiempo de respuesta de las consultas de hospedaje sea menor o igual a 800 ms en el percentil 95 (p95) bajo una concurrencia simulada de 100 usuarios. Se espera evidenciar una reducción significativa frente al desempeño actual del sistema (3–5 segundos), especialmente en escenarios de cache hit. Adicionalmente, comparar resultados entre arquitectura base (sin caché) y arquitectura optimizada (con caché). |
| Recursos requeridos | Implementación del Servicio de Búsquedas como microservicio en Python (Flask), desplegado en Amazon EKS mediante contenedor Docker y expuesto a través de un Ingress Controller. Integración con una base de datos relacional (RDS PostgreSQL) para inventario y reservas, y una base de datos de caché (Redis o equivalente) para almacenamiento temporal de resultados de búsqueda. Uso de Apache JMeter para simular 100 usuarios concurrentes realizando consultas al endpoint GET de búsqueda. Los resultados serán procesados y analizados mediante scripts en Python para calcular métricas de latencia (promedio, p95, p99) y throughput. |
| Elementos de arquitectura involucrados | Arquitectura de microservicios, Servicio de Búsquedas, Servicio de Inventario y Servicio de Reservas (Reader). Implementación del patrón Cache-Aside donde el Servicio de Búsquedas consulta primero la capa de caché y, en caso de ausencia de datos (cache miss), realiza consultas a los servicios de inventario y reservas para calcular disponibilidad. |
| Esfuerzo estimado | Se estima un esfuerzo total de 96 horas, incluyendo: configuración de infraestructura en EKS y RDS, integración de Redis como capa de caché, implementación del flujo de búsqueda con cálculo de disponibilidad, ejecución de pruebas de carga, comparación entre arquitectura base y optimizada, y análisis estadístico de resultados. |
----------------------------------------------------------

## Experimiento II
| Título del experimento | Evaluación del mecanismo de monitoreo y notificación para garantizar 99.95% de disponibilidad |
|------------------------|----------------------------------------------------------------------------------------------|
| Propósito del experimento | Validar si la implementación de un mecanismo de monitoreo activo con reglas de alerta automatizadas permite detectar y notificar al equipo de desarrollo cualquier evento de indisponibilidad continua superior a 1 minuto, garantizando el cumplimiento del requisito no funcional de disponibilidad (99.95%) definido para TravelHub. |
| Resultados esperados | Verificar que ante cualquier evento de indisponibilidad continua mayor a 1 minuto se genere una notificación automática al equipo de desarrollo en el 100% de los casos evaluados. Adicionalmente, medir el tiempo de detección (MTTD) y comprobar que este sea menor o igual a 60 segundos. |
| Recursos requeridos | Configuración de un sistema de monitoreo basado en métricas y health checks en el clúster de Amazon EKS. Implementación de sondas de disponibilidad (liveness y readiness probes) y recolección de métricas. Configuración de reglas de alerta para el envío automático de notificaciones (correo electrónico o Slack). Simulación controlada de fallos en los microservicios (apagado de pods, bloqueo de endpoint) para validar el comportamiento del sistema de monitoreo. Registro y análisis de eventos mediante scripts en Python para calcular métricas de detección y confiabilidad de alertas. |
| Elementos de arquitectura involucrados | Arquitectura de microservicios desplegada en Amazon EKS, API Gateway, servicios productivos, sistema de monitoreo y observabilidad, motor de alertas y canales de notificación. Implementación del patrón Health Check + Alerting, donde el sistema supervisa continuamente el estado de los servicios y genera eventos automáticos cuando se detecta indisponibilidad superior al umbral definido. |
| Esfuerzo estimado | Se estima un esfuerzo total de 72 horas, incluyendo: configuración del sistema de monitoreo, definición de reglas de alerta, integración con canales de notificación, diseño de escenarios de fallo controlado, ejecución de pruebas repetidas durante el periodo experimental y análisis de resultados. |