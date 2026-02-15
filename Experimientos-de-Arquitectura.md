## Experimento I

| Título del experimento | Evaluación del tiempo de respuesta del motor de búsqueda de hospedajes |
|------------------------|------------------------------------------------------------------------------------|
| Propósito del experimento | Medir y validar el tiempo de respuesta del motor de búsqueda de hospedajes, considerando consultas con y sin filtros, con el fin de verificar el cumplimiento del requisito no funcional de latencia definido para TravelHub. |
| Resultados esperados | Verificar que el tiempo de respuesta de las consultas de hospedaje sea menor o igual a 800 ms en el percentil 95 (p95). Adicionalmente, evidenciar la mejora frente al desempeño actual del sistema, cuyo tiempo de respuesta se encuentra entre 3 y 5 segundos. |
| Recursos requeridos | Desarrollo de un microservicio de búsqueda implementado en Python utilizando Flask. El microservicio será empaquetado en una imagen Docker y desplegado en Amazon EKS, expuesto mediante un Ingress. Para la evaluación de desempeño se utilizará Apache JMeter para simular carga concurrente de usuarios, y los resultados serán exportados y analizados mediante scripts de Python. |
| Elementos de arquitectura involucrados |  |
| Esfuerzo estimado | Se estima un esfuerzo total de 20 horas-persona, incluyendo actividades de desarrollo, configuración del entorno de despliegue, ejecución de pruebas de carga y análisis de resultados. |
----------------------------------------------------------

## Experimento II
| Título del experimento | Evaluación del tiempo de respuesta del servicio de detalle de propiedad |
|------------------------|--------------------------------------------------------------------------------------|
| Propósito del experimento | Medir y validar el tiempo de respuesta del servicio de detalle de una propiedad, con el fin de verificar el cumplimiento del requisito no funcional de latencia definido para TravelHub, considerando su impacto en la experiencia del usuario durante la selección del hospedaje. |
| Resultados esperados | Verificar que el tiempo de respuesta del servicio de detalle de propiedad sea menor o igual a 500 ms en el percentil 95 (p95). Adicionalmente, evidenciar la mejora frente al desempeño actual del sistema, cuyo tiempo de respuesta se encuentra entre 1.2 y 1.5 segundos. |
| Recursos requeridos | Desarrollo de un microservicio implementado en Python utilizando Flask. El microservicio será empaquetado en una imagen Docker y desplegado en Amazon EKS, expuesto mediante un Ingress. Para la evaluación de desempeño se utilizará Apache JMeter para simular carga concurrente de usuarios, y los resultados serán exportados y analizados mediante scripts de Python. |
| Elementos de arquitectura involucrados |  |
| Esfuerzo estimado | Se estima un esfuerzo total de 20 horas-persona, incluyendo actividades de desarrollo, configuración del entorno de despliegue, ejecución de pruebas de carga y análisis de resultados. |
---------------------------------------------------------

## Experimento III

| Título del experimento | Evaluación del mecanismo de monitoreo y notificación de indisponibilidad del sistema |
|------------------------|--------------------------------------------------------------------------------------|
| Propósito del experimento | Validar la capacidad del sistema para detectar y notificar eventos de indisponibilidad superiores a 1 minuto, con el fin de garantizar el cumplimiento del requisito no funcional de disponibilidad del 99.95% definido para TravelHub. |
| Resultados esperados | Verificar que el sistema genere una notificación automática al equipo de desarrollo cuando se detecte una indisponibilidad continua superior a 1 minuto, logrando que el mecanismo de alerta funcione correctamente en el 100% de los casos evaluados. |
| Recursos requeridos | Implementación de un componente monitor para chequeo de salud de los microservicios. Cuando se detecten fallas, las notificaciones serán enviadas a canales de comunicación del equipo (por ejemplo, correo electrónico o Slack). Se utilizarán scripts de simulación de fallos para validar la detección de indisponibilidad y se analizarán los resultados mediante scripts de Python. |
| Elementos de arquitectura involucrados |  |
| Esfuerzo estimado | Se estima un esfuerzo total de 16 horas-persona, incluyendo la configuración del sistema de monitoreo, definición de reglas de alerta, simulación de fallos y análisis de resultados. |

## Vista funcional

![Arquitectura-Travelhub-Vista funcional](https://github.com/user-attachments/assets/0f484014-d3fa-4190-898c-36bb512e6400)

## Vista despliegue

![Arquitectura-Travelhub-Vista Despliegue](https://github.com/user-attachments/assets/cdb6e0ed-c175-4a33-8c52-6dca3be746c1)

## Vista de información
- Modelo: Información
- Id: VC-001
- Versión 1.0

<img width="1205" height="811" alt="image" src="https://github.com/user-attachments/assets/02b53727-9549-40b1-b824-cd27b2a5495c" />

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