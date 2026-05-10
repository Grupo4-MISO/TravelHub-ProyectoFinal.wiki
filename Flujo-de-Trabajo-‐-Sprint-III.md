# Flujo de Trabajo y Estrategia de Versionamiento

Para garantizar la estabilidad del código y facilitar la colaboración entre los miembros del equipo, implementamos estrategias adaptadas a cada tipo de proyecto, incluyendo la nueva aplicación móvil y el sistema de mocks de pago.

---

## 1. Estrategia General: Gitflow
Se aplica a los proyectos principales y a la Aplicación Móvil. Permite el desarrollo aislado y asegura que la rama principal siempre esté lista para producción.

### Ramas Principales (Larga duración)
* **main**: Rama de producción. Contiene los lanzamientos oficiales. No se permite el desarrollo directo.
* **develop**: Rama de integración. Contiene las funcionalidades terminadas y validadas.

### Ramas de Apoyo (Temporales)
* **feature/**: Desarrollo de nuevas funcionalidades o historias de usuario.
    * Origen: develop.
    * Destino: develop.
    * Nomenclatura: HUXXX-nombre-de-la-feature.
* **hotfix/**: Corrección de errores críticos en producción.
    * Origen: main.
    * Destino: main y develop.
* **release/**: Preparación para despliegue y pruebas finales.
    * Origen: develop.
    * Destino: main y develop.

---

## 2. Estrategia de Rama Única: Aplicación de Mocks de Pago
Para la aplicación de Mocks de Pago, se utiliza un flujo optimizado:
* Se trabaja sobre una única rama.
* Tiene configurada Integración y Despliegue Continuo (CI/CD) de forma automática.
* Cualquier cambio integrado se despliega de inmediato para facilitar las pruebas.

---

## 3. Estrategia de Versionamiento (SemVer)
Adoptamos el estándar de Versionamiento Semántico (MAJOR.MINOR.PATCH):
* **MAJOR**: Cambios que rompen la compatibilidad hacia atrás.
* **MINOR**: Incorporación de nuevas funcionalidades retrocompatibles.
* **PATCH**: Corrección de errores o bugfixes.

---

## 4. Reglas de Trabajo Obligatorias

1. **Protección de Ramas**: Las ramas main y develop están protegidas. Los cambios se integran únicamente mediante Pull Requests (PR).
2. **Ciclo de Vida**: Toda tarea debe nacer de la versión más reciente de develop. Ejecute git pull origin develop antes de iniciar.
3. **Gestión de PR**: Requieren aprobación de al menos un revisor (Code Review) y deben superar las pruebas automáticas.
4. **Sincronización**: El desarrollador debe integrar los cambios de develop en su rama local para resolver conflictos antes de finalizar el PR.
5. **Limpieza**: Tras la integración exitosa, la rama de origen (feature, hotfix o release) debe ser eliminada local y remotamente.
6. **Mensajes de Commit**: Deben ser descriptivos e incluir el ID de la tarea.
    * Ejemplo: feat: HU001 implementar validación de tokens JWT.

---

## 5. Integración Continua (CI) Backend y Móvil
Cada cambio o PR activa un pipeline que incluye:
* **Compilación del Proyecto**: Verificación de estabilidad y dependencias.
* **Ejecución de Pruebas Unitarias**: Validación de lógica de negocio.
* **Análisis Estático**: Revisión de estándares de seguridad y arquitectura.

Pipeline de configuración para la integración continua:

```yaml
name: PR Build and Unit Tests

on:
  pull_request:
    branches:
      - develop

jobs:
  python-validate-and-test:
    name: Validate and Test (${{ matrix.service.name }})
    runs-on: ubuntu-latest
    env:
      SQLALCHEMY_DATABASE_URI: 'sqlite:///:memory:'
      SQLALCHEMY_TRACK_MODIFICATIONS: "false"
      DATABASE_URL: 'sqlite:///:memory:'
    strategy:
      fail-fast: false
      matrix:
        service:
          - name: busquedas_app
            path: busquedas_app
            tests_path: tests
          - name: inventario_app
            path: inventario_app
            tests_path: tests
          - name: reserva_app
            path: reserva_app
            tests_path: tests
          - name: comentariosapp
            path: comentariosapp
            tests_path: tests
          - name: autenticadorapp
            path: autenticadorapp
            tests_path: tests
          - name: proveedoresapp
            path: proveedoresapp
            tests_path: tests
          - name: transaccionesapp
            path: transaccionesapp
            tests_path: tests
          - name: clientesapp
            path: clientesapp
            tests_path: tests
          - name: proveedoresapp
            path: proveedoresapp
            tests_path: tests

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.10"

      - name: Install dependencies
        working-directory: ${{ matrix.service.path }}
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest

      - name: Validate Python compile
        run: python -m compileall ${{ matrix.service.path }}

      - name: Run unit tests
        working-directory: ${{ github.workspace }}
        env:
          PYTHONPATH: ${{ matrix.service.path }}
        run: pytest -q ${{ matrix.service.path }}/${{ matrix.service.tests_path }}

  docker-build:
    name: Docker Build (${{ matrix.service.name }})
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        service:
          - name: busquedas_app
            path: busquedas_app
          - name: inventario_app
            path: inventario_app
          - name: reserva_app
            path: reserva_app
          - name: comentariosapp
            path: comentariosapp
          - name: autenticadorapp
            path: autenticadorapp
          - name: proveedoresapp
            path: proveedoresapp
          - name: transaccionesapp
            path: transaccionesapp
          - name: clientesapp
            path: clientesapp
          - name: proveedoresapp
            path: proveedoresapp
            
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Build Docker image
        run: docker build -t ${{ matrix.service.name }}:pr-${{ github.sha }} ${{ matrix.service.path }}

  required-checks:
    name: Required Checks
    runs-on: ubuntu-latest
    needs:
      - python-validate-and-test
      - docker-build
    if: always()

    steps:
      - name: Verify upstream jobs
        env:
          PYTHON_VALIDATE_RESULT: ${{ needs.python-validate-and-test.result }}
          DOCKER_BUILD_RESULT: ${{ needs.docker-build.result }}
        run: |
          echo "python-validate-and-test => ${PYTHON_VALIDATE_RESULT}"
          echo "docker-build => ${DOCKER_BUILD_RESULT}"

          if [ "${PYTHON_VALIDATE_RESULT}" != "success" ] || [ "${DOCKER_BUILD_RESULT}" != "success" ]; then
            echo "One or more required jobs failed."
            exit 1
          fi

          echo "All required jobs passed."

```

El éxito de este pipeline es un requisito obligatorio para la integración definitiva.

<img width="964" height="504" alt="imagen" src="https://github.com/user-attachments/assets/b831e360-eb7d-4902-906e-c02e0230d312" />

Pipeline de configuración para la integración continua de app móvil:

```YAML
name: Run Mobile App Unit Tests

on:
  pull_request:
    branches:
      - develop

jobs:
  unit-tests:
    runs-on: macos-latest

    defaults:
      run:
        working-directory: TravelHub/TravelHub.Tests

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Setup .NET 10
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: '10.0.x'

      - name: Install MAUI workloads
        run: dotnet workload install maui

      - name: Restore dependencies
        run: dotnet restore TravelHub.Tests.csproj

      - name: Run unit tests
        run: dotnet test TravelHub.Tests.csproj --no-restore --verbosity normal 
```

El éxito de este pipeline es obligatorio para la mezcla de código:

<img width="931" height="361" alt="imagen" src="https://github.com/user-attachments/assets/75dc86a0-468d-4455-9edc-62b41ce160a0" />
