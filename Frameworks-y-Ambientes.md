## Definición de frameworks y ambientes

| Ítem | Framework / Ambiente | Justificación y uso |
|------|----------------------|---------------------|
| **Framework para pruebas** | **Pytest, Jasmine, Cypress, JUnit, Monkey Testing (Cypress) y GUIRipper (Playwright)** | Para las pruebas unitarias del backend se utilizará Pytest, mientras que para el frontend web se empleará Jasmine. Las pruebas end-to-end (E2E) del componente web se realizarán con Cypress, y para el componente móvil se utilizará JUnit. Adicionalmente, se incorporarán técnicas de pruebas de reconocimiento mediante Monkey Testing con Cypress y GUIRipper con Playwright, con el fin de identificar comportamientos inesperados en la interfaz. |
| **Framework del componente web** | **Angular** | El componente web se desarrollará con Angular, el cual proporciona soporte nativo para testing (Angular Testing Utilities) y módulos de internacionalización (i18n), permitiendo validar funcionalidades y soportar múltiples idiomas. |
| **Framework del componente móvil** | **.NET MAUI** | El componente móvil se implementará con .NET MAUI, framework multiplataforma que permite pruebas automatizadas mediante JUnit y herramientas de testing .NET. |
| **Ambiente cloud y herramientas de testing para backend** | **AWS EKS y GitHub Actions** | El backend será desplegado en AWS utilizando Amazon EKS (Kubernetes) para garantizar escalabilidad y orquestación de contenedores. Para la automatización de pruebas se utilizará GitHub Actions, integrando la ejecución de pruebas unitarias y validaciones continuas dentro del pipeline de CI/CD. |
