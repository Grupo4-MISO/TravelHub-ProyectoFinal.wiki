## Problema de Negocio a Resolver:

El cliente (TravelHub) es una empresa de tecnología de viajes con presencia en 6 países de Latinoamérica que opera una plataforma digital de reservas de hospedaje y tours, entre otros servicios. 
En términos generales el problema de negocio que afronta el cliente es **la baja competitividad de su plataforma derivada de algunas insuficiencias en el rendimiento** lo cual se traduce en pérdida de ingresos (fuga de clientes, pérdida de reservas, reprocesos) y vulnerabilidades por incumplimiento de normativas en los países donde opera.
Las insuficiencias en el rendimiento son: 
-	Tiempos de búsqueda elevados (3 – 5 segundos) que generan una tasa de abandono del 25% al 30%, representando pérdidas de $300.000 anuales.
-	Baja frecuencia de sincronización de inventario, lo que genera entre 50 a 80 casos diarios de inconsistencias en las reservas, como reventa de habitaciones, las cuales se solucionan manualmente en su mayoría con tiempos de respuesta de 4 a 8 horas para el cliente. 
-	 12% de transacciones falsamente rechazadas, que implican costos de $180.000
-	Límite de 150 transacciones por minuto, cuando se necesitan 400 transacciones por minuto en las temporadas de alta demanda.
-	Incumplimiento normativo en algunos de los países que opera. 
-	Dificultad para agregar nuevos proveedores.


## Objetivos de los stakeholders
-	Incrementar los ingresos anuales en un 25% en los próximos 3 años
-	Reducir costos operativos en un 15% a través de automatización y eficiencia
-	Reducir abandonos del carrito al 8%-10% (actualmente 25%-30%) mejorando experiencia de usuario y aumentando conversión
-	Alcanzar cumplimiento PCI-DSS 3.2.1, GDPR y normativas locales en cada país dentro de 12 meses.

## Riesgos Identificados
-	Complejidad de integración con sistemas PMS heterogéneos cuya adaptación puede traer sobrecostos o retrasos
-	Rechazo o resistencia de usuarios al cambio de plataforma
-	Brecha de seguridad durante la migración
-	Limitación de recursos técnicos (equipo de 4 personas)
-	Fallas en infraestructura cloud durante operación
-	Problemas de rendimiento no detectados hasta producción

## Restricciones de negocio y tecnología
-	Equipo máximo de 4 personas para arquitectura (8 semanas) y 4 personas para desarrollo (8 semanas) 
-	Total 16 semanas para demostración de concepto (Proyecto I + II) 
-	Presupuesto: Limitado, requiere priorización y uso de tecnologías open-source cuando sea posible.
-	Continuidad Operacional: El sistema actual debe seguir operando durante toda la transformación (migración gradual).
-	Demostración Crítica: La demostración en semana 16 es crítica para aprobación de inversión completa.
-	Cumplimiento Normativo: Debe adherirse a regulaciones locales de cada país (6 jurisdicciones diferentes)

## Esfuerzo estimado para construir la aplicación
Estimamos un esfuerzo necesario de 384 horas-hombre que corresponde al tiempo disponible del equipo de 4 desarrolladores, durante 12 horas/semana para las 16 semanas de ejecución del proyecto.

## Modelo de contexto

![Arquitectura-Travelhub-Modelo de contexto](https://github.com/user-attachments/assets/5fe4894e-476f-4bee-88fe-f4fd48e3598d)

## Modelo de dominio

![Arquitectura-Travelhub-Modelo de dominio](https://github.com/user-attachments/assets/86672a68-8811-4f23-a61a-c2aea1049181)

## Modelo de componentes

![Arquitectura-Travelhub-Modelo de Componentes](https://github.com/user-attachments/assets/5fff92ee-6fd4-43e9-bfa5-043f079eab4c)

## Modelo de despliegue

![Arquitectura-Travelhub-Modelo de despliegue](https://github.com/user-attachments/assets/d0913159-a890-4b2b-aa1c-5c36209d15d6)
