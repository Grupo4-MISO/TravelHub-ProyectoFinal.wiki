# Objetivos de negocio

A continuación, se van a plantear los objetivos de negocio:

## 1. Crecimiento en el número de propiedades
|Objetivo de negocio||
|-------|---------|
|Descripción del objetivo|Se espera poder aumentar la base actual de hospedajes en la plataforma, inciando con 1200 y llegando hasta las 2500 propiedades.|
|Tiemplo de cumplimiento|3 años|
|Mejora esperada al negocio|Crecimiento en un 108% en el número de propiedades. |
|Cómo afecta la arquitectura del sistema|<ul><li>Escalabilidad horizontal en los componentes responsables de la indexación y búsqueda de propiedades (por ejemplo, motor de búsqueda o servicio de listings).</li><li>Revisión de estrategias de particionado de datos y caché para asegurar tiempos de respuesta consistentes, incluso con el crecimiento del dataset.</li></ul>|

## 2. Crecimiento financiero

|Objetivo de negocio||
|-------|---------|
|Descripción del objetivo|Se espera aumentar los ingresos anuales de la compañía, por medio de automatización y mejorando la eficiencia, iniciando con 51.6M hasta llegar a los 100.7M|
|Tiemplo de cumplimiento|3 años|
|Mejora esperada al negocio|Crecimiento de un 25% en los ingresos de forma anual. |
|Cómo afecta la arquitectura del sistema|<ul><li>La arquitectura debe estar preparada para incorporar progresivamente automatización en procesos clave (e.g. revisión de contenido, validación de documentos, onboarding de proveedores).</li><li>Se deberán disponibilizar recursos e interfaces internas (e.g. eventos, APIs, pipelines de datos) que permitan integrar agentes de automatización o IA sin rediseñar el sistema.</li><li>Es fundamental adoptar patrones de eficiencia operativa como event-driven architecture y serverless para cargas intermitentes.</li><li>Se requiere instrumentar el sistema para medir consumo y rendimiento, habilitando decisiones costo-beneficio (observabilidad financiera).</li></ul>|

# Restricciones de negocio

## 1. Tiempo de desarrollo
|| Restricciones de negocio|
|-------|---------|
|Descripción de la restricción|La implementación de un prototipo funcional debe llevarse a cabo en 16 semanas. |
|Usuario que expresa la restricción| Gerente general |
|Justificación para esta restricción|Es clave modernizar el sistema actual para mejorar la retención y fidelidad de usuarios, así como optimizar costos operativos en el corto plazo. El prototipo es el primer paso para validar estas mejoras.|
|Cómo afecta la arquitectura del sistema|<ul><li>La arquitectura debe diseñarse para ser implementada de forma iterativa e incremental, priorizando funcionalidades críticas desde el inicio.</li><li>Es necesario aplicar principios de desacoplamiento progresivo, permitiendo que los nuevos componentes convivan y se integren temporalmente con el sistema actual sin provocar regresiones ni interrupciones.</li><li>Se recomienda adoptar una estructura modular y de rápida iteración (e.g., microservicios) para cumplir con el horizonte de 16 semanas sin comprometer calidad técnica.</li></ul>|

## 2. Presupuesto para el desarrollo
|| Restricciones de negocio|
|-------|---------|
|Descripción de la restricción|El presupuesto asignado al proyecto es limitado, por lo que debe priorizarse el uso de tecnologías open source para reducir costos de licenciamiento y operación. |
|Usuario que expresa la restricción| Gerente financiero|
|Justificación para esta restricción|Se busca optimizar el uso de los recursos de la compañía mediante la reducción de gastos asociados a licencias propietarias y servicios con costos variables. Esto permitirá enfocar el presupuesto en áreas estratégicas sin comprometer la sostenibilidad operativa.|
|Cómo afecta la arquitectura del sistema|<ul><li>La elección del stack tecnológico debe priorizar frameworks, herramientas y servicios open source con comunidades activas y soporte comprobado (ej: PostgreSQL, Redis, Kubernetes, Prometheus, etc.).</li><li>Se debe diseñar una arquitectura que favorezca el auto-hosting y la gestión operativa interna (e.g. despliegue en clusters propios, observabilidad con stack OSS, CI/CD basado en herramientas open source).</li><li>El diseño debe contemplar modularidad para reemplazar fácilmente componentes comerciales si es necesario (e.g., swap de motor de búsqueda o gateway de pagos).</li></ul>|

# Restricciones de tecnología

## 1. Equipo técnico 
|| Restricciones de tecnología|
|-------|---------|
|Descripción de la restricción| El equipo para el deseño de la arquitectura y el desarrollo será de máximo 4 personas para las 16 semanas.|
|Usuario que expresa esta restricción​|Director de tecnología|
|Justificación para esta restricción​|Este es el equipo de desarrollo con el que cuenta la empresa y que se ajusta al presupuesto disponible.|
|Cómo afecta la arquitectura del sistema|<ul><li>El diseño arquitectónico debe favorecer la simplicidad, la modularidad y la implementación incremental para maximizar la productividad del equipo reducido.</li><li>Se deben evitar soluciones que impliquen una alta carga operativa o complejidad innecesaria.</li><li>La automatización de tareas repetitivas (CI/CD, pruebas, despliegue) se vuelve crítica para cumplir con los tiempos sin comprometer calidad.</li></ul>|

## 2. Uso de microservicios
|| Restricciones de tecnología|
|-------|---------|
|Descripción de la restricción|Se debe hacer uso de microservicios para el diseño y la implementación de la arquitectura, para favorecer la manteniblidad y modularidad del sistema.|
|Usuario que expresa esta restricción|Director de tecnología|
|Justificación para esta restricción​|La adopción de una arquitectura de microservicios permite desarrollar, desplegar y escalar funcionalidades de forma independiente. Esto facilita la evolución del sistema, la asignación concurrente de equipos a distintos dominios y reduce el riesgo de regresiones en cambios locales.|
|Cómo afecta la arquitectura del sistema|<ul><li>La arquitectura debe estar organizada en servicios independientes, alineados con límites claros de dominio (DDD), expuestos mediante APIs bien definidas.</li><li>Se deben incorporar tecnologías y herramientas que faciliten la gestión del ciclo de vida de los microservicios (e.g., discovery, observabilidad, despliegue automatizado, gestión de configuración distribuida).</li><li>El diseño debe considerar una estrategia robusta de comunicación entre servicios (sincrónica/asíncrona), manejo de fallos, y patrones como circuit breaker, retries y backpressure.</li><li>Es recomendable definir contratos de servicio (OpenAPI) desde etapas tempranas y aplicar principios de versionado y desacoplamiento evolutivo.</li><li>La implementación debe prever una estrategia de orquestación adecuada (e.g., Kubernetes), junto con monitoreo distribuido (e.g., Prometheus + Grafana, OpenTelemetry) y logging centralizado.</li></ul>|

## 3. Tiempo para plantear la arquitectura
|| Restricciones de tecnología|
|-------|---------|
|Descripción de la restricción|El diseño de la arquitectura se debe realizar en 8 semanas. |
|Usuario que expresa esta restricción|Director de tecnología|
|Justificación para esta restricción​|Para evitar perder clientes, el proyecto tiene una fecha límite de lanzamiento y para poder iniciar lo antes posible con su implementación se debe tener listo el diseño de la arquitectura en el tiempo definido.|
|Cómo afecta la arquitectura del sistema|<ul><li>El proceso de diseño debe ser iterativo e incremental, habilitando validaciones tempranas con stakeholders mediante entregables intermedios (por ejemplo: modelos C4, prototipos de referencia, ADRs tempranos).</li><li>Se requiere documentar decisiones clave en formatos accesibles para distintos perfiles (técnicos, producto, negocio), usando herramientas que faciliten la revisión y colaboración.</li><li>El diseño debe habilitar un enfoque de delivery progresivo, permitiendo puestas en producción parciales o piloto mediante estrategias como MVP, feature toggles y strangler pattern.</li><li>Es preferible evitar arquitecturas que requieran validaciones extensas de múltiples equipos o dependencias externas que puedan bloquear el avance dentro del marco temporal acotado.</li></ul>|

# Requisitos de calidad
|Requisito de calidad |Escenario en el que es relevante|
|-------|---------|
|Desempeño (Performance)|Las consultas de búsqueda de hospedaje por ciudad, fecha y capacidad deben responder en menos de 800ms. Asimismo, el procesamiento de pagos debe completarse en menos de 2 segundos.|
|Disponibilidad (Availability)|El sistema debe garantizar una disponibilidad del 99.95%. Se deben incluir mecanismos de auto-recuperación (self-healing) y despliegues sin tiempo de inactividad (Zero-downtime).|
|Modificabilidad (Maintainability)|Cualquier cambio mayor en la lógica de negocio o actualización de módulos debe poder realizarse con un esfuerzo de entre 40 y 60 horas hombre, lo que exige un diseño altamente desacoplado.|
|Interoperabilidad|El sistema debe sincronizarse en tiempo real con los sistemas PMS (Property Management Systems) de los 1,200 hoteles asociados, utilizando protocolos estándar como Webhooks y APIs REST.|
|Seguridad|El manejo de datos de tarjetas de crédito debe cumplir estrictamente con el estándar PCI-DSS 3.2.1. Se requiere autenticación multi-factor (MFA) para el acceso al portal de hoteles.|
|Facilidad de ser usado (Usability)|La plataforma debe ofrecer una experiencia consistente a través de tres frentes: Portal Web, Aplicación Móvil (iOS/Android) y Portal de Hoteles, adaptándose a las necesidades de viajeros y administradores.|