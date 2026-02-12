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
