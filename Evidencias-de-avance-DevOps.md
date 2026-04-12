
# Ejecución pruebas automáticas
Muestra del resultado de la última ejecución de los [actions](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/actions):

![CI Status](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/actions/workflows/pr-develop-ci.yml/badge.svg)

Cada action compila el proyecto y ejecuta las pruebas definidas para cada servicio, para garatnizar que todas se ejecutan correctamente.
En caso de que alguna prueba falle, falla el pipeline y no se permite hacer merge del PR hasta que se corrijan los test que fallan.
<img width="833" height="690" alt="image" src="https://github.com/user-attachments/assets/a47751ac-d161-42c5-ad68-0a19731c0b34" />

# Commits y Pull Request a los proyectos

## Pull Requests

En los siguientes enlaces podemos ver la información de los PRs y su estado actual.
- [PRs abiertos](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/pulls?q=is%3Apr+is%3Aopen)
- [PRs merged](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/pulls?q=is%3Apr+is%3Amerged)
- [PRs por etiqueta](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/pulls?q=is%3Apr+label%3Afeature)

También podemos ver los commits y PRs hechos en la pestaña del resumen de actividad de los repos:
<img width="949" height="572" alt="image" src="https://github.com/user-attachments/assets/1b3392a7-c0e3-419c-ba99-e11a3400a774" />

## Commits

En el siguiente enlace se ven los contribuyentes de commits a los repositorios:
- [Commits backend](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal/graphs/contributors)

<img width="1004" height="896" alt="imagen" src="https://github.com/user-attachments/assets/905b25dc-3dc7-44fa-b8e3-a8836c9d922c" />

- [Commits frontend](https://github.com/Grupo4-MISO/TravelHub-ProyectoFinal-FrontEnd)

<img width="958" height="788" alt="imagen" src="https://github.com/user-attachments/assets/09d53385-0450-47ad-896f-15e984d5ab9c" />

# Manual de Metodología de Trabajo: Gitflow y Estándares de Calidad

Para garantizar la estabilidad del código y facilitar la colaboración entre los miembros del equipo, implementamos **Gitflow**. Este flujo de trabajo permite que cada nueva funcionalidad, corrección o mejora se desarrolle de forma aislada, asegurando que la rama principal siempre contenga código listo para producción.

## Estructura de Ramas

### 1. Ramas Principales (Larga duración)
* **`main`**: Es la rama de producción. Contiene el historial de lanzamientos oficiales y el código que se encuentra actualmente desplegado en los ambientes productivos. **No se permite el desarrollo directo sobre esta rama.**
* **`develop`**: Es la rama de integración. Contiene las últimas funcionalidades terminadas, probadas y aceptadas. Es la base de donde parten las nuevas características y donde se integran una vez validadas.

### 2. Ramas de Apoyo (Temporales)
* **`feature/`**: Se utilizan para el desarrollo de nuevas funcionalidades o historias de usuario. 
    * **Origen:** `develop`.
    * **Destino:** `develop`.
    * **Nomenclatura:** Debe seguir el formato `HUXXX-nombre-de-la-feature` (ejemplo: `HU001-login-auth`).
* **`hotfix/`**: Ramas críticas para corregir errores en producción de forma inmediata.
    * **Origen:** `main`.
    * **Destino:** `main` y `develop`.
* **`release/`**: Ramas de preparación para un nuevo despliegue a producción; se utilizan para pruebas finales y correcciones menores.
    * **Origen:** `develop`.
    * **Destino:** `main` y `develop`.

### 3. Estrategia de Versionamiento (SemVer)
Adoptamos el estándar de Versionamiento Semántico (Semantic Versioning) para identificar los lanzamientos en producción mediante el formato 
MAJOR.MINOR.PATCH:

    * MAJOR: Cambios que rompen la compatibilidad hacia atrás.

    * MINOR: Incorporación de nuevas funcionalidades (retrocompatibles).

    * PATCH: Corrección de errores o errores críticos (bugfixes).

---

## Reglas de Trabajo para las Ramas

Para mantener la integridad del repositorio y un historial de cambios limpio, se deben seguir estrictamente las siguientes reglas:

1.  **Protección de Ramas:** Las ramas `main` y `develop` están protegidas. No se permite realizar `push` directo. Todos los cambios deben integrarse mediante **Pull Requests (PR)**.
2.  **Ciclo de Vida de una Feature:**
    * Toda nueva tarea debe nacer desde la versión más reciente de `develop`.
    * Antes de iniciar el trabajo, asegúrate de ejecutar `git pull origin develop`.
3.  **Gestión de Pull Requests (PR):**
    * Ningún PR puede ser integrado a `develop` sin la aprobación de al menos un revisor (Code Review).
    * El código debe pasar todas las pruebas automáticas y linters antes de ser considerado para revisión.
4.  **Sincronización:** Si la rama `develop` recibe actualizaciones mientras trabajas en tu `feature`, es responsabilidad del desarrollador integrar esos cambios en su rama local (vía `git merge develop` o `git rebase develop`) para resolver conflictos antes de solicitar el PR.
5.  **Limpieza de Repositorio:** Una vez que una rama `feature`, `hotfix` o `release` ha sido integrada con éxito, **debe ser eliminada** tanto local como remotamente para evitar la acumulación de ramas obsoletas.
6.  **Mensajes de Commit:** Los mensajes deben ser descriptivos y, preferiblemente, incluir el ID de la tarea.
    * *Ejemplo:* `feat: HU001 implementar validación de tokens JWT`.
7. Integración Continua (CI) y Validación Automática
La rama develop cuenta con un Pipeline de Integración Continua (CI) vinculado. Cada vez que se solicita un merge o se realiza un cambio, el sistema ejecuta automáticamente los siguientes procesos:
   * Ejecución de Pruebas Unitarias: Validación de la lógica de negocio para asegurar que los nuevos cambios no rompan funcionalidades existentes.
   * Compilación del Proyecto: Verificación de que el código es estable y está libre de errores sintácticos o de dependencias.
   * Análisis Estático (Opcional): Revisión automática de estándares de seguridad y arquitectura.

El paso exitoso de este pipeline es un requisito obligatorio para que los cambios sean aptos para su integración definitiva, garantizando así la estabilidad del entorno de desarrollo.

<img width="1285" height="927" alt="image" src="https://github.com/user-attachments/assets/f1e4449d-4933-4ce7-9c14-e25749e529ea" />

8. Revisión por Pares (Code Review)
Para asegurar que el código no solo funcione, sino que sea mantenible y de alta calidad, implementamos un proceso de Revisión de Pares. Antes de integrar cualquier cambio en develop, un miembro del equipo debe actuar como revisor para validar:
   * Cumplimiento de Estándares: Adherencia a las guías de estilo y convenciones del proyecto.
   * Detección de "Code Smells": Identificación de código redundante, funciones excesivamente complejas o falta de modularidad.
   * Transferencia de Conocimiento: Asegurar que más de una persona comprenda la implementación de la nueva funcionalidad.
   * Optimización: Sugerir mejores enfoques que puedan haber sido pasados por alto.
---

