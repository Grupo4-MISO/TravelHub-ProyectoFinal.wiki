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

## 5. Integración Continua (CI)
Cada cambio o PR activa un pipeline que incluye:
* **Compilación del Proyecto**: Verificación de estabilidad y dependencias.
* **Ejecución de Pruebas Unitarias**: Validación de lógica de negocio.
* **Análisis Estático**: Revisión de estándares de seguridad y arquitectura.

El éxito de este pipeline es un requisito obligatorio para la integración definitiva.

<img width="964" height="504" alt="imagen" src="https://github.com/user-attachments/assets/b831e360-eb7d-4902-906e-c02e0230d312" />