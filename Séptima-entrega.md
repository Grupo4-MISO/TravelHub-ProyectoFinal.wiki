# Análisis de resultados - Experimento I

## Configuración Terraform

Inicialmente, fue necesario configurar Terraform para aprovisionar la infraestructura en AWS. Los servicios a desplegar incluyen EKS, RDS, ECR y ElastiCache. Para automatizar el proceso se utilizó un Makefile, de modo que, mediante la ejecución del comando `make deploy`, se realiza la creación de los servicios de infraestructura mencionados, el push de las imágenes de Docker al repositorio de ECR y la configuración del Ingress, que actúa como punto de entrada hacia los pods desplegados en el clúster de Kubernetes.

A continuación, se presenta la estructura de Terraform que permite implementar este proceso de aprovisionamiento y despliegue.

<img width="296" height="370" alt="imagen" src="https://github.com/user-attachments/assets/b1239249-ea1a-408d-b8a9-6b8309be6eaa" />

## Configuración del experimento

La configuración del experimento se realiza utilizando la herramienta Apache JMeter, la cual permite simular múltiples usuarios concurrentes y medir el comportamiento del sistema bajo diferentes niveles de carga. En el experimento propuesto para la arquitectura definida, se busca validar si la implementación del patrón arquitectónico Cache-Aside Pattern en el servicio de búsquedas permite cumplir con el requisito no funcional de latencia (≤ 800 ms en p95). El objetivo es verificar si esta estrategia optimiza el flujo de consulta de disponibilidad de hospedajes dentro de la arquitectura de microservicios de TravelHub.

Para esta validación se plantea una concurrencia de 600 usuarios simultáneos, escenario que puede ser simulado mediante JMeter. No obstante, la carga se incrementa de manera gradual o incremental, ya que el propósito principal del experimento es evaluar los tiempos de respuesta y el cumplimiento del requisito de latencia, y no realizar una prueba de estrés sobre la API.

En este contexto, la configuración del experimento contempla los siguientes parámetros principales: la concurrencia objetivo, el tiempo requerido para alcanzar dicha concurrencia y los pasos o incrementos de carga (número de peticiones o usuarios adicionales) que permiten escalar progresivamente hasta llegar al nivel de concurrencia establecido.

A continuación, se presenta la configuración del experimento:

<img width="1440" height="670" alt="imagen" src="https://github.com/user-attachments/assets/c5318d6b-e043-40f3-97e3-e290753cee8c" />

## Resultados del experimento

### Evidencias de que la caché está actuando

Para efectos del experimento, es importante validar que el mecanismo de caché esté funcionando correctamente. Para ello, se analizan los hilos ejecutados durante la prueba de carga, observando el comportamiento de la latencia a medida que se procesan las solicitudes.

Inicialmente, la latencia tiende a ser más alta, ya que las primeras consultas deben resolverse directamente contra los servicios y bases de datos. Posteriormente, una vez que los resultados de estas consultas son almacenados en caché, las solicitudes equivalentes pueden resolverse más rápidamente, lo que se traduce en una reducción significativa en los tiempos de respuesta.

En este caso, se puede observar que este comportamiento esperado efectivamente ocurre: a medida que avanza la ejecución de los hilos, la latencia disminuye, lo que evidencia que las respuestas están siendo recuperadas desde la capa de caché en lugar de consultar nuevamente en los servicios backend. 

Este comportamiento debe observarse tanto al inicio como durante la ejecución del experimento, ya que se configuró un TTL (Time To Live) de 2 minutos para las entradas almacenadas en la caché. Debido a esta configuración, una vez que el TTL expira, las consultas deben resolverse nuevamente contra las fuentes de datos originales y posteriormente volver a almacenarse en la caché.

La elección de este valor de TTL responde a un requerimiento del dominio del sistema: la disponibilidad de hospedajes debe mantenerse sincronizada con los sistemas PMS (Property Management System) de los hoteles en un tiempo cercano al tiempo real, permitiendo un máximo de 2 minutos de desfase en la actualización de la información. De esta manera, se logra un equilibrio entre consistencia de los datos y optimización del rendimiento, aprovechando los beneficios de la caché sin comprometer la actualización periódica de la disponibilidad.

**Primera solicitudes**

<img width="886" height="323" alt="imagen" src="https://github.com/user-attachments/assets/ba093c40-c8b6-4811-8198-e071ba0a49db" />

**Solicitudes posteriores**

<img width="842" height="344" alt="imagen" src="https://github.com/user-attachments/assets/72930418-0d06-411d-954a-453e9c605485" />



 
