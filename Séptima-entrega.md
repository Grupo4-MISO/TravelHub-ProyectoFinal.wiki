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


 
