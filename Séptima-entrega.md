# Análisis de resultados - Experimento I

## Configuración Terraform

Inicialmente, fue necesario configurar Terraform para aprovisionar la infraestructura en AWS. Los servicios a desplegar incluyen EKS, RDS, ECR y ElastiCache. Para automatizar el proceso se utilizó un Makefile, de modo que, mediante la ejecución del comando `make deploy`, se realiza la creación de los servicios de infraestructura mencionados, el push de las imágenes de Docker al repositorio de ECR y la configuración del Ingress, que actúa como punto de entrada hacia los pods desplegados en el clúster de Kubernetes.

A continuación, se presenta la estructura de Terraform que permite implementar este proceso de aprovisionamiento y despliegue:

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

# Análisis de resultados - Experimento II

## Introducción
El siguiente experimento tuvo como objetivo evaluar cómo las decisiones arquitectónicas adoptadas —como el uso de una arquitectura basada en microservicios y el empleo de herramientas de orquestación para su despliegue, como Kubernetes— pueden influir en la capacidad de garantizar la disponibilidad del sistema.

En particular, se busca analizar cómo diferentes factores, tales como la latencia en la respuesta de los servicios, la indisponibilidad de componentes o el alto consumo de recursos, pueden afectar el comportamiento general del sistema.

Para abordar estos desafíos, se plantea la utilización de herramientas de monitoreo y observabilidad, como [Prometheus](https://prometheus.io/), con el fin de generar alertas que permitan identificar de manera oportuna posibles incidentes y proporcionar un nivel adecuado de visibilidad sobre el estado del ecosistema de Travel-Hub.

## Configuración del clúster
Una vez aprovisionado el clúster, es necesario instalar las herramientas de observabilidad que permitan consumir las métricas generadas por kubernetes para poder generar alertas a partir de estas. Como se mencionó anteriormente, se hará uso del stack de Prometheus, por lo que el primer paso sería instalarlo haciendo uso de [helm](https://helm.sh/):

- `helm repo add prometheus-community https://prometheus-community.github.io`
- `helm repo update`

La instalación y creación de los recursos necesarios se harán en un namespace de kubernetes específico para separarlo de los recursos de Travel-hub
- `kubectl create namespace monitoring`
- helm install {nombre-prometheus} prometheus-community/kube-prometheus-stack -f values-eks.yaml -n monitoring

Para poder configurar la forma en la que se quiere que Prometheus + Alertmanager notifiquen las alertas, en este caso se hace uso de un Webhook que publica un mensaje en Slack, sin embargo, se pueden configurar varias formas de notificar las alertas: por correo electrónico, llamadas, webhooks para integraciones personalizadas, etc. La configuración se realiza en el siguiente archivo que define la configuración del Alertmanager:

```yaml
alertmanager:
  config:
    global:
      resolve_timeout: 5m
    route:
      group_by: ['alertname']
      group_wait: 10s
      group_interval: 1m
      repeat_interval: 12h
      receiver: 'slack-notifications'
    receivers:
    - name: 'slack-notifications'
      slack_configs:
      - api_url: '{url webhook}'
        channel: '#travel-hub'
        send_resolved: true
    - name: 'null'
```



Una vez realizada la instalación de las herramientas es necesario esperar unos minutos a que se configuren todos los recursos necesarios, una vez completada Prometheus estará listo para su uso.

A continiuación mostramos un grafico muy general de la forma en que Prometheus funciona dentro del clúster:
<img width="479" height="351" alt="image" src="https://github.com/user-attachments/assets/012d16ca-c3eb-4ab3-a5e4-54427c9c9949" />

## Creación de la regla

Tras la correcta instalación de Prometheus, se define una regla de alerta que especifica la condición bajo la cual se debe generar una notificación. Esta regla permite detectar situaciones anómalas en el sistema y alertar al equipo cuando algún servicio o componente no opera conforme a lo esperado.

```yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: observabilidad-alerts-final
  namespace: monitoring
  labels:
    release: my-prometheus
spec:
  groups:
  - name: app-alerts
    rules:
    - alert: ExperimentAppDown
      expr: kube_deployment_status_replicas_available{deployment="k8s-observability-experiment"} == 0 or absent(kube_deployment_status_replicas_available{deployment="k8s-observability-experiment"})
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "La aplicación observabilidad no está disponible"
```

El anterior yaml define la configuración de la regla:
- Nombre: ExperimentAppDown
- Regla: `kube_deployment_status_replicas_available{deployment="k8s-observability-experiment"} == 0 or absent(kube_deployment_status_replicas_available{deployment="k8s-observability-experiment"})`. Esta regla valida que se tenga al menos una replica disponible del deployment definido, en este caso el deployment es k8s-observability-experiment.
- Intervalo de tiempo: 1 Minuto.

## Ejecución del experimento
Una vez creada la regla, ya se tienen todos los elementos necesarios para poder realizar el experimento, la idea es indiponibilizar el Deployment que se definió en la regla para que sea detectado por Kubernetes y se genere la alerta para que se notifique por medio de un mensaje de Slack, en menos de un segundo.

Acá se muestra la Alerta creada en Prometheus, con esto sabemos que esta activa y el estado en el que se encuentra:
<img width="1912" height="605" alt="image" src="https://github.com/user-attachments/assets/d1e85362-3651-42fb-86e3-d8c76181b9df" />

Para poder simular un escenario que permita disparar la alerta que se configuró para poder hacer seguimiento al deployment de prueba, una de los mecanismos que se pueden utilizar es el escalamiento manual que permite hacer kubernetes, si se escala a 0 el Deployment la alerta deberá detectarlo y enviar la notificación, que en este caso es un mensaje en un canal de Slack.
<img width="1624" height="544" alt="image" src="https://github.com/user-attachments/assets/d0802c11-55f1-4635-b414-96452442d6bb" />

Una vez realizado el escalado de la aplicación, es necesario esperar por el tiempo definido en la alerta para que llegue la alerta a Slack.
Es posible ver en el Dashboard de Prometheus el estado de la alerta, con esto también se puede identificar que la alerta esta configurada correctamente:
<img width="1904" height="402" alt="image" src="https://github.com/user-attachments/assets/e06f0bf9-0ce5-43ea-853d-d501abd0e75c" />
En este caso, la alerta pasó a un estado Pending, lo que quiere decir que esta siendo encolada para ser notificada.

Luego de aproximadamente 1 min, que es el tiempo que espera Prometheus para identificar que el servicio realmente se encuentra no disponible, que es un parámetro configurable al momento de crear la regla, se envía la alerta a Slack:
<img width="1496" height="130" alt="image" src="https://github.com/user-attachments/assets/540f8baa-fadf-4af0-9cf5-109fc928e64c" />

Es posible entrar en la alerta, para poder ver el detalle de la misma, esto se pueda configurar al momento de crear la alerta:
<img width="1098" height="292" alt="image" src="https://github.com/user-attachments/assets/bfc1dbf0-a079-42b4-ac03-9feb9bb32040" />


Una vez verificado que la alerta es notificada correctamente se puede volver a escalar nuevamente el deployment, lo cual, luego de unos minutos, genera otra notificación indicando que el servicio se encuentra disponible nuevamente, para esto no fue necesario hacer ninguna configuración, Prometheus se encarga de la gestión de las alertas de recuperación.
<img width="693" height="233" alt="image" src="https://github.com/user-attachments/assets/016cab55-33fe-4f75-b720-e06544ea7302" />


## Conclusiones

El uso de Prometheus como herramienta de monitoreo permite alcanzar un alto nivel de observabilidad sobre los distintos componentes que conforman el proyecto. Gracias a su capacidad para recolectar y almacenar métricas provenientes de múltiples fuentes, es posible supervisar de manera continua el estado de los recursos del clúster y de los servicios desplegados en él, lo que facilita la detección temprana de problemas que puedan afectar el rendimiento o la disponibilidad del sistema.

Adicionalmente, Prometheus permite automatizar la creación de reglas de alerta mediante scripts o configuraciones dinámicas que se ejecuten cuando se despliega un nuevo recurso dentro del clúster. De esta manera, es posible garantizar que los nuevos servicios queden monitoreados desde el momento de su creación, sin que los equipos de desarrollo deban encargarse manualmente de la configuración inicial de alertas básicas. Esto contribuye a reducir la carga operativa y promueve la adopción de buenas prácticas de observabilidad dentro del ciclo de desarrollo.

Por otra parte, el amplio conjunto de métricas disponibles permite definir alertas que van más allá de la simple detección de fallos evidentes, como la caída de un Pod. Es posible monitorear el consumo de recursos de cada servicio como CPU, memoria o almacenamiento, así como indicadores relacionados con el desempeño de las aplicaciones, por ejemplo la latencia de respuesta, el número de peticiones procesadas o la tasa de errores. Este tipo de métricas permite identificar patrones de degradación en el servicio antes de que se produzca una interrupción completa.

Asimismo, el uso de estas métricas facilita la definición de indicadores clave de servicio (SLI), los cuales pueden emplearse para establecer objetivos de nivel de servicio (SLO). A partir de estos objetivos es posible definir umbrales claros que determinen cuándo un servicio se encuentra operando dentro de los niveles esperados de calidad o cuándo se requiere una intervención por parte del equipo técnico. De esta forma, las alertas no solo responden a fallos inmediatos, sino también al incumplimiento de los objetivos de rendimiento y disponibilidad previamente definidos.

En conjunto, estas capacidades convierten a Prometheus en una herramienta fundamental para implementar una estrategia de observabilidad sólida dentro del ecosistema del proyecto. Al combinar la recolección de métricas, la definición de alertas y el establecimiento de indicadores y objetivos de servicio, es posible mejorar la capacidad de monitoreo del sistema, facilitar la detección proactiva de incidentes y contribuir a mantener la disponibilidad, estabilidad y calidad del servicio a lo largo del tiempo.
