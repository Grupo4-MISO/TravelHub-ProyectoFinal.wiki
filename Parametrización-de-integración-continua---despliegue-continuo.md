# Parametrización de Integración Continua y Despliegue Continuo (CI/CD)

## Introducción

Este documento describe la configuración de integración continua y despliegue continuo (CI/CD) implementada para una arquitectura basada en microservicios. La solución está construida sobre servicios de AWS y permite automatizar el proceso de construcción, validación y despliegue de aplicaciones tanto de backend como de frontend. El objetivo principal es garantizar entregas rápidas, consistentes y reproducibles mediante pipelines automatizados.

## Arquitectura General

La solución utiliza un enfoque desacoplado donde cada microservicio cuenta con su propio pipeline de CI/CD. La orquestación del proceso se realiza mediante AWS CodePipeline, mientras que la ejecución de tareas se delega a AWS CodeBuild. Las imágenes Docker generadas son almacenadas en Amazon Elastic Container Registry (ECR) y posteriormente desplegadas en un clúster de Kubernetes administrado mediante Amazon Elastic Kubernetes Service (EKS). Para la gestión de despliegues se utiliza Helm, mientras que kubectl permite la interacción directa con el clúster.

El frontend cuenta con un pipeline independiente, el cual se despliega a través de un servicio de distribución, permitiendo desacoplar completamente la capa de presentación del backend.

## Flujo de Integración y Despliegue

El flujo de CI/CD se activa automáticamente cada vez que se realiza un push a la rama principal del repositorio. Este evento desencadena la ejecución del pipeline correspondiente al servicio afectado. En primer lugar, se ejecuta la fase de integración continua, donde se instalan dependencias, se ejecutan pruebas automatizadas y se construye una imagen Docker de la aplicación. Posteriormente, la imagen es etiquetada utilizando un identificador basado en el hash del commit y enviada al repositorio ECR.

Una vez completada la fase de integración, se genera un artefacto que contiene la referencia de la imagen construida. Este artefacto es consumido por la fase de despliegue continuo, la cual se encarga de actualizar la aplicación en el clúster de Kubernetes utilizando Helm. De esta forma, cada cambio en el código se refleja automáticamente en el entorno de ejecución.

## Integración Continua (CI)

La fase de integración continua está definida mediante un archivo `buildspec.yml`. En esta etapa se configura el entorno de ejecución utilizando Python 3.11 y se definen variables de entorno como la región de AWS y el URI del repositorio en ECR.

Durante la fase de preconstrucción se instalan las dependencias del proyecto y se ejecutan pruebas automatizadas con pytest, lo que permite validar la calidad del código antes de generar la imagen. Posteriormente, se realiza la autenticación contra ECR utilizando credenciales temporales generadas por AWS.

En la fase de construcción se crea la imagen Docker de la aplicación y se etiqueta utilizando un identificador único derivado del commit. Finalmente, en la fase posterior a la construcción, la imagen es subida a ECR y se genera un archivo JSON que contiene la URI completa de la imagen. Este archivo es fundamental para el proceso de despliegue.

Los artefactos generados incluyen el archivo de detalle de la imagen, los charts de Helm necesarios para el despliegue, el archivo de configuración de CD y los manifiestos de Kubernetes.

## Despliegue Continuo (CD)

El despliegue continuo se define en el archivo `buildspec_CD.yml`. En esta fase se instalan herramientas necesarias como Helm y kubectl, las cuales permiten interactuar con el clúster de Kubernetes.

Durante la etapa previa al despliegue se configura el acceso al clúster EKS mediante la actualización del kubeconfig. Se realizan validaciones para verificar la identidad del rol IAM, la generación de tokens de acceso y la conectividad con el clúster. Estas validaciones garantizan que el entorno esté correctamente configurado antes de proceder con el despliegue.

A continuación, se procesa el artefacto generado en la fase de integración para obtener la URI de la imagen Docker, separando el repositorio y la etiqueta. Esta información es utilizada en la fase de despliegue para actualizar la aplicación mediante Helm.

El despliegue se realiza utilizando el comando `helm upgrade --install`, lo que permite instalar o actualizar el servicio en Kubernetes de forma idempotente. Adicionalmente, se aplican configuraciones de red mediante manifiestos de tipo Ingress, los cuales permiten exponer los servicios hacia el exterior.

## Estructura de Pipelines

El sistema cuenta con múltiples pipelines independientes, uno por cada microservicio del backend y uno adicional para el frontend. Esta estructura permite desplegar cambios de manera aislada sin afectar otros componentes del sistema, facilitando la escalabilidad y el mantenimiento.

Cada pipeline sigue el mismo patrón de integración y despliegue, garantizando consistencia en el proceso y reduciendo la complejidad operativa.

## Backend

El backend está compuesto por múltiples microservicios contenerizados mediante Docker. Cada servicio es desplegado en el clúster de Kubernetes y expuesto mediante configuraciones de red que permiten su acceso a través de endpoints definidos. Esta arquitectura permite escalar servicios de manera independiente y mejorar la resiliencia del sistema.

## Frontend

El frontend cuenta con un pipeline independiente que permite su construcción y despliegue desacoplado del backend. Este enfoque facilita la entrega continua de cambios en la interfaz de usuario sin interferir con los servicios backend, permitiendo una evolución más ágil del sistema.

## Versionamiento

El versionamiento de las imágenes se realiza utilizando los primeros caracteres del hash del commit asociado al cambio. Este enfoque permite mantener trazabilidad entre el código fuente y la versión desplegada, facilitando procesos de auditoría y rollback en caso de fallos.

## Conclusión

La implementación de CI/CD descrita permite automatizar completamente el ciclo de vida de las aplicaciones, desde la integración del código hasta su despliegue en producción. El uso de herramientas gestionadas de AWS, junto con contenedores y Kubernetes, proporciona una solución escalable, robusta y alineada con prácticas modernas de desarrollo de software. Esta arquitectura facilita la entrega continua, mejora la calidad del código y reduce el tiempo necesario para llevar cambios a producción.

## Evidencias AWS

<img width="1613" height="522" alt="imagen" src="https://github.com/user-attachments/assets/feb834c0-c116-4d5a-b925-07a80584917d" />
