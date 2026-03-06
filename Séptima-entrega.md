# Análisis de resultados - Experimento I

## Configuración Terraform

Inicialmente, fue necesario configurar Terraform para aprovisionar la infraestructura en AWS. Los servicios a desplegar incluyen EKS, RDS, ECR y ElastiCache. Para automatizar el proceso se utilizó un Makefile, de modo que, mediante la ejecución del comando `make deploy`, se realiza la creación de los servicios de infraestructura mencionados, el push de las imágenes de Docker al repositorio de ECR y la configuración del Ingress, que actúa como punto de entrada hacia los pods desplegados en el clúster de Kubernetes.

A continuación, se presenta la estructura de Terraform que permite implementar este proceso de aprovisionamiento y despliegue.

<img width="296" height="370" alt="imagen" src="https://github.com/user-attachments/assets/b1239249-ea1a-408d-b8a9-6b8309be6eaa" />
