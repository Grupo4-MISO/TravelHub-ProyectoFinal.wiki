# CI/CD de Microservicios con AWS CodePipeline y CodeBuild

Este repositorio implementa un flujo de **Integración Continua (CI)** y
**Despliegue Continuo (CD)** para los microservicios del sistema,
utilizando **AWS CodePipeline**, **AWS CodeBuild**, **Amazon ECR** y
**Amazon EKS**.

Cada microservicio sigue la misma estructura de automatización basada en
dos archivos clave:

-   `buildspec_CI.yml` → Encargado del proceso de **Integración
    Continua**
-   `buildspec_CD.yml` → Encargado del proceso de **Despliegue
    Continuo**

------------------------------------------------------------------------

# Arquitectura General del Flujo

1.  Se realiza un **push a la rama `main`**
2.  **CodePipeline** se activa automáticamente
3.  Se ejecuta **CodeBuild (CI)**:
    -   Instala dependencias
    -   Ejecuta pruebas
    -   Construye la imagen Docker
    -   Publica la imagen en **Amazon ECR**
    -   Genera artifact (`imageDetail.json`)
4.  Se ejecuta **CodeBuild (CD)**:
    -   Se conecta al cluster de **EKS**
    -   Despliega usando **Helm**
    -   Actualiza el Ingress

------------------------------------------------------------------------

# Estructura por Microservicio

Todos los microservicios siguen el mismo flujo:

-   autenticador
-   busquedas
-   clientes
-   comentarios
-   inventarios
-   proveedores
-   reservas
-   transacciones

------------------------------------------------------------------------

# 1. Integración Continua --- `buildspec_CI.yml`

## Fase: install

-   Define el entorno (Python 3.11)

```yaml
install:
  runtime-versions:
    python: 3.11
```

## Fase: pre_build

-   Instala dependencias
-   Ejecuta pruebas con pytest

```bash
pre_build:
  commands:
    - cd autenticadorapp
    - pip install -r requirements.txt
    - pytest tests/ -v
```

## Login en ECR

-   Autenticación con AWS ECR

```bash
aws ecr get-login-password | docker login
```

## Generación del tag

-   Usa hash del commit como versión

```bash
IMAGE_TAG=$(echo $CODEBUILD_RESOLVED_SOURCE_VERSION | cut -c 1-7)
```

## Fase: build

-   Construye imagen Docker
-   La etiqueta para ECR

```bash
docker build -t auth-app:$IMAGE_TAG .
docker tag auth-app:$IMAGE_TAG $REPOSITORY_URI:$IMAGE_TAG
```

## Fase: post_build

-   Hace push a ECR
-   Genera `imageDetail.json`

```bash
docker push $REPOSITORY_URI:$IMAGE_TAG
```

## Artifacts

Incluye: - Helm chart - Configuración de despliegue - Metadata de imagen

```bash
printf '{"image_uri":"%s"}' "$REPOSITORY_URI:$IMAGE_TAG" > imageDetail.json

artifacts:
  files:
    - autenticadorapp/imageDetail.json
    - autenticadorapp/chart/**/*
    - autenticadorapp/buildspec_CD.yml
    - k8s/gateway-ingress.yaml
```
------------------------------------------------------------------------

# 2. Despliegue Continuo --- `buildspec_CD.yml`

## install

-   Instala Helm y kubectl

```bash
curl https://.../get-helm-3 | bash
curl -LO kubectl
```

## pre_build

-   Configura acceso a EKS

```bash
export AWS_REGION=us-east-1
aws eks update-kubeconfig
```

-   Valida conexión

```bash
aws sts get-caller-identity
kubectl get nodes
```

-   Lee `imageDetail.json`

```bash
IMAGE_URI=$(jq -r '.image_uri' autenticadorapp/imageDetail.json)
```

## build

-   Despliega con Helm

```bash
helm upgrade --install autenticador-app ./autenticadorapp/chart \
  --set image.repository=$IMAGE_REPO \
  --set image.tag=$IMAGE_TAG
```

## Ingress

-   Aplica configuración de gateway

```bash
kubectl apply -f k8s/gateway-ingress.yaml
```

------------------------------------------------------------------------

# Flujo Completo

```
Git Push (main)
   ↓
CodePipeline
   ↓
CodeBuild (CI)
   ↓
Docker Build + Push (ECR)
   ↓
Artifact (imageDetail.json)
   ↓
CodeBuild (CD)
   ↓
Helm Deploy → EKS
   ↓
Microservicio actualizado
```

------------------------------------------------------------------------

# 3. CI/CD para Funciones Lambda (Contenedores)

Las funciones Lambda siguen un flujo simplificado de CI/CD basado en imágenes Docker.

## Estructura

Cada Lambda (por ejemplo: envío de correos, procesamiento, etc.) tiene su propio `buildspec.yml`.

---

## Flujo del `buildspec` de Lambda

### pre_build

- Se detiene el pipeline si ocurre un error (`set -e`)
- Navega al directorio de la función

```bash
cd email
aws ecr get-login-password | docker login
IMAGE_TAG = hash del commit
```

### build 

Construcción de la imagen Docker de la Lambda y Tag de la imagen

```bash
docker build -t email-app:$IMAGE_TAG .
docker tag email-app:$IMAGE_TAG $REPOSITORY_URI:$IMAGE_TAG
```

### post-build

Push a ECR

```bash
docker push $REPOSITORY_URI:$IMAGE_TAG
```

### Actualización automática de Lambda

```bash
aws lambda update-function-code \
  --function-name email-app \
  --image-uri $REPOSITORY_URI:$IMAGE_TAG
```

### Flujo completo

```
Git Push (main)
   ↓
CodePipeline
   ↓
CodeBuild
   ↓
Docker Build + Push (ECR)
   ↓
Lambda Update (image)
   ↓
Función actualizada
```

### Evidencias de ejecución

<img width="1197" height="754" alt="imagen" src="https://github.com/user-attachments/assets/6c73cd13-f964-481d-a875-18f296f42b03" />

# Integración Continua (CI) - Aplicación Móvil TravelHub
Descripción General

El proyecto móvil TravelHub implementa un proceso de Integración Continua (Continuous Integration - CI) utilizando GitHub.

Este proceso automatiza la validación de los tests unitarios de la aplicación móvil cada vez que un desarrollador crea un Pull Request (PR) hacia la rama develop.

El objetivo principal del workflow es:

- Detectar errores antes de fusionar código.
- Garantizar estabilidad en la rama de desarrollo.
- Validar automáticamente la integridad de la aplicación.
- Reducir errores manuales durante integración de funcionalidades.

## Flujo General del Proceso CI

El pipeline se ejecuta automáticamente bajo el siguiente flujo:

```bash
Desarrollador crea Pull Request
            ↓
GitHub detecta PR hacia develop
            ↓
GitHub Actions inicia workflow CI
            ↓
Se prepara entorno macOS
            ↓
Se instala .NET SDK 10
            ↓
Se instalan workloads de .NET MAUI
            ↓
Se restauran dependencias
            ↓
Se ejecutan tests unitarios
            ↓
GitHub reporta resultado del pipeline
```

## Trigger del Workflow

El workflow está configurado para ejecutarse únicamente cuando se crea o actualiza un Pull Request dirigido a la rama:

```YAML
develop
```

Configuración utilizada:

```YAML
on:
  pull_request:
    branches:
      - develop
```

GitHub ejecutará automáticamente el pipeline de validación. Esto asegura que únicamente código validado pueda integrarse a la rama principal de desarrollo.

## Estructura del Job

El workflow define un job llamado:

```YAML
unit-tests
```
Este job contiene todos los pasos necesarios para:

- Descargar el código.
- Configurar .NET.
- Instalar MAUI.
- Restaurar dependencias.
- Ejecutar pruebas unitarias.
