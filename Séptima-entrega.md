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


### Análisis de latencia

La finalidad del experimento es validar si la arquitectura propuesta permite cumplir con el requisito de latencia de 800 ms en el percentil 95 (p95). Para ello, se registraron las latencias de las solicitudes realizadas al servicio de búsquedas bajo condiciones de concurrencia, con el objetivo de analizar el desempeño del sistema frente a múltiples peticiones simultáneas. Estos datos fueron recopilados mediante Apache JMeter, herramienta que permitió registrar y visualizar las métricas de desempeño durante la prueba. A partir de esta información se generó la siguiente gráfica, en la que se observa la evolución de la latencia de las solicitudes a lo largo de las ejecuciones del experimento:

<img width="1434" height="724" alt="imagen" src="https://github.com/user-attachments/assets/f09e289e-2355-4770-9ac8-1db1d4c5e8d0" />

A partir de la gráfica se pueden identificar dos aspectos relevantes en relación con la latencia. En primer lugar, a medida que aumenta el número de usuarios concurrentes, también se incrementa la latencia. Esto evidencia una relación directa entre el nivel de concurrencia y el tiempo de respuesta, lo cual es un comportamiento esperado en sistemas distribuidos: al incrementarse la carga sobre la API, los recursos del sistema deben atender un mayor volumen de solicitudes simultáneas, lo que naturalmente puede generar mayores tiempos de procesamiento.

En segundo lugar, se observa que la latencia, en términos generales, se mantiene por debajo del umbral de 800 ms, que corresponde al requisito definido para el percentil 95 (p95). Aunque se presentan algunos picos de latencia aproximadamente cada minuto, estos ocurren con baja frecuencia y pueden interpretarse como valores atípicos (outliers), posiblemente asociados a eventos puntuales como expiraciones de caché o fluctuaciones momentáneas en la carga del sistema. Dado su carácter esporádico, estos picos no representan un comportamiento preocupante ni comprometen el cumplimiento del requisito de latencia establecido.

### Cumplimiento de latencia

En el repositorio, específicamente en la ruta `experimentos/table.csv`, se encuentran registradas las **125,425 solicitudes** realizadas al endpoint del motor de búsquedas. Estas solicitudes corresponden al mismo conjunto de datos utilizado para construir la gráfica de latencia presentada previamente y constituyen la base para el cálculo de la latencia en el percentil 95 (p95).

A partir del reporte generado por Apache JMeter, se observa que la latencia en el percentil 95 (p95) es de 779 ms. Este resultado indica que el 95 % de las solicitudes fueron atendidas en un tiempo igual o inferior a **779 ms**, cumpliendo así con el requisito no funcional establecido de 800 ms.

En consecuencia, las decisiones de diseño adoptadas en la arquitectura, particularmente la implementación del patrón Cache-Aside Pattern, contribuyen de manera efectiva a optimizar el tiempo de respuesta del sistema. Esto permite garantizar que el motor de búsquedas opere dentro del umbral de latencia requerido, incluso bajo condiciones de concurrencia elevadas.

<img width="788" height="96" alt="imagen" src="https://github.com/user-attachments/assets/a0eaaa62-e14c-4181-9778-2814d1f39d0c" />

### Validación de peticiones

Para el experimento, era importante validar que la API no retornara errores HTTP 400 o 500 durante el periodo de medición de la latencia. Para ello, se generó una gráfica que permite monitorear los códigos de respuesta HTTP y verificar que las solicitudes fueran procesadas correctamente.

A partir de esta visualización, se confirma que el servicio respondió consistentemente con códigos HTTP 200, lo que indica que las peticiones fueron atendidas correctamente, ya sea a través de la capa de caché o mediante el flujo de consulta hacia los microservicios de inventarios y reservas.

<img width="1434" height="724" alt="imagen" src="https://github.com/user-attachments/assets/4b9607f4-82c1-4aa3-a5e1-46432a14b471" />