# Lecciones Aprendidas

## Introducción

Durante el desarrollo del proyecto **TravelHub** se aplicaron diferentes prácticas y enfoques propios de la ingeniería de software moderna, incluyendo diseño arquitectónico, prototipado de interfaces, planificación basada en historias de usuario y una estrategia de pruebas orientada a garantizar la calidad del sistema.

A lo largo del proceso surgieron diversos aprendizajes tanto a nivel técnico como metodológico. En esta sección se presentan las principales lecciones aprendidas relacionadas con la arquitectura del sistema, el proceso de diseño de prototipos, la estrategia de pruebas definida para el desarrollo y la planificación de funcionalidades mediante historias de usuario.

---

# Lecciones aprendidas sobre la arquitectura

Uno de los aprendizajes más relevantes del proyecto fue la importancia de realizar **decisiones arquitectónicas tempranas alineadas con los atributos de calidad del sistema**. En este caso, requerimientos como la alta disponibilidad, la escalabilidad y la resiliencia guiaron la selección de una arquitectura basada en microservicios.

El uso de microservicios permitió separar claramente las responsabilidades del sistema en componentes especializados, tales como reservas, inventario, clientes, proveedores y transacciones. Esta separación facilitó comprender mejor el dominio del problema y diseñar servicios independientes que pueden evolucionar de manera desacoplada.

Otro aprendizaje importante fue la utilidad del **patrón CQRS (Command Query Responsibility Segregation)** para separar las operaciones de lectura y escritura. Esta decisión permitió optimizar el desempeño de las consultas del motor de búsquedas sin comprometer la consistencia de las operaciones transaccionales del sistema.

Asimismo, se evidenció el valor de incorporar **mecanismos de comunicación asíncrona mediante mensajería**, los cuales permiten desacoplar procesos entre servicios y mejorar la tolerancia a fallos del sistema. Este tipo de comunicación facilita además la escalabilidad, ya que permite que múltiples consumidores procesen eventos de forma independiente.

Finalmente, la incorporación de **mecanismos de caché** demostró ser una estrategia efectiva para mejorar los tiempos de respuesta del sistema, especialmente en escenarios con alta carga de consultas. El experimento realizado permitió validar que este enfoque contribuye significativamente al cumplimiento de los requisitos de latencia definidos para el sistema.

---

# Lecciones aprendidas sobre los prototipos web y móvil

El proceso de prototipado de las interfaces web y móvil permitió obtener una visión más clara de cómo los usuarios interactuarían con el sistema antes de implementar la solución completa.

Una de las principales lecciones fue la importancia de **visualizar los flujos de usuario desde etapas tempranas del proyecto**. La construcción de prototipos permitió identificar con mayor facilidad los pasos necesarios para realizar acciones clave dentro del sistema, como la búsqueda de hospedajes, la consulta de disponibilidad y la realización de reservas.

Adicionalmente, el desarrollo de prototipos tanto para **plataformas web como móviles** permitió considerar distintos contextos de uso y diseñar interfaces adaptadas a las necesidades de cada tipo de dispositivo. Esto ayudó a mejorar la experiencia del usuario y a validar que las funcionalidades principales del sistema fueran intuitivas y fáciles de utilizar.

El prototipado también facilitó la comunicación entre los miembros del equipo, ya que permitió discutir y validar ideas de manera visual antes de invertir esfuerzo en su implementación técnica.

---

# Lecciones aprendidas sobre la estrategia de pruebas

La definición de una estrategia de pruebas desde las primeras etapas del proyecto permitió establecer un marco claro para garantizar la calidad del sistema durante su desarrollo. En lugar de limitar las pruebas a una fase final, se definió un **plan de pruebas progresivo**, en el cual diferentes tipos de pruebas se aplican a lo largo del ciclo de desarrollo.

Una de las principales lecciones aprendidas fue la importancia de estructurar las pruebas en distintos niveles, cada uno enfocado en validar aspectos específicos del sistema.

En primer lugar, se consideran las **pruebas unitarias**, cuyo objetivo es verificar el correcto funcionamiento de los componentes individuales del sistema, como funciones, clases o módulos dentro de los microservicios. Estas pruebas permiten detectar errores en etapas tempranas del desarrollo y facilitan el mantenimiento del código al asegurar que cada unidad funcional se comporte como se espera.

En segundo lugar, se incluyen **pruebas de integración**, las cuales permiten validar la interacción entre distintos componentes del sistema. Dado que la arquitectura propuesta se basa en microservicios, este tipo de pruebas resulta especialmente relevante, ya que permite verificar que los servicios puedan comunicarse correctamente mediante APIs o mecanismos de mensajería, así como validar el intercambio de datos entre ellos.

Finalmente, se contemplan **pruebas end-to-end (E2E)**, cuyo objetivo es validar el comportamiento del sistema completo desde la perspectiva del usuario final. Estas pruebas simulan escenarios reales de uso, como la búsqueda de hospedajes, la consulta de disponibilidad o la realización de una reserva, verificando que todos los componentes involucrados funcionen de manera coordinada.

La combinación de estos tres niveles de pruebas permite establecer una estrategia de aseguramiento de calidad más robusta, en la cual los errores pueden detectarse en diferentes etapas del desarrollo. Esto contribuye a reducir riesgos durante la evolución del sistema y facilita la incorporación de nuevas funcionalidades sin comprometer la estabilidad de la plataforma.

---

# Lecciones aprendidas sobre las historias de usuario

El uso de historias de usuario permitió estructurar las funcionalidades del sistema de manera clara y centrada en las necesidades de los distintos tipos de usuarios de la plataforma.

Una de las principales lecciones fue que las historias de usuario facilitan la **comprensión del sistema desde la perspectiva del usuario final**, lo que ayuda a priorizar aquellas funcionalidades que generan mayor valor para el negocio.

Además, la definición de historias de usuario permitió descomponer el sistema en funcionalidades más pequeñas y manejables, lo cual facilita la planificación del desarrollo y la identificación de dependencias entre componentes.

También se evidenció la importancia de acompañar las historias de usuario con **criterios de aceptación claros**, ya que estos permiten definir de manera precisa cuándo una funcionalidad puede considerarse completa.

En conjunto, el uso de historias de usuario contribuyó a mantener un enfoque iterativo en el diseño del sistema y a asegurar que las decisiones técnicas estuvieran alineadas con las necesidades del dominio del problema.

---

# Conclusión

El desarrollo del proyecto permitió aplicar diversos conceptos fundamentales de la ingeniería de software, desde el diseño arquitectónico hasta la planificación del desarrollo y la definición de estrategias de calidad.

Entre los principales aprendizajes se destaca la importancia de diseñar arquitecturas alineadas con los atributos de calidad del sistema, utilizar prototipos para validar la experiencia de usuario, establecer una estrategia de pruebas estructurada durante el desarrollo y organizar las funcionalidades mediante historias de usuario centradas en el valor para el usuario.

Estos aprendizajes constituyen una base importante para el desarrollo de sistemas más robustos, escalables y orientados a las necesidades reales de los usuarios.
