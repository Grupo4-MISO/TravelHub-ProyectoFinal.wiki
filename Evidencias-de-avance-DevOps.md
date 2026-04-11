# Metodología de Trabajo: Gitflow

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

---