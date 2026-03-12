El siguiente documento constituye el soporte técnico del prototipado de la aplicación TravelHub. Contiene las especificaciones mínimas que debe cumplir el aplicativo en su versión inicial (MVP1) para brindar una experiencia que dé cumplimiento a las historias de usuario definidas.

El equipo de desarrollo podrá agregar los efectos o retoques visuales que considere pertinentes para facilitar la experiencia del usuario en el entorno de producción, siempre que estas adiciones mantengan los estándares aquí definidos.  

### Identidad Visual y Componentes Globales

**Logotipo:** La marca principal utiliza una combinación de colores en azul petróleo #015C77 para "Travel" y coral #F06D51 para "Hub".  

<img width="377" height="97" alt="image" src="https://github.com/user-attachments/assets/734d06c1-9b51-4011-b575-007ad1aecef9" />

Estos mismos colores, se utilizan en los controles del usuario para generar asociación con la marca. 

<img width="359" height="91" alt="image" src="https://github.com/user-attachments/assets/064716ac-9175-4ac4-8374-3782a0289fc6" />

**Navegación:** El sistema cuenta con menús de navegación que incluyen opciones para Buscar, Reservas, Ayuda y gestión de la Cuenta (Usuario o Alojamiento).

Tanto en la versión web como en la versión móvil las barras deben adaptarse al tipo de cuenta que haya accedido 

<img width="406" height="81" alt="image" src="https://github.com/user-attachments/assets/066fdb30-fe62-42f8-b14f-72e3fead0e80" />

<img width="423" height="89" alt="image" src="https://github.com/user-attachments/assets/8148374f-7e1b-40f6-ab5e-adddb53c8e84" />

**Iconografía:** Se hará uso de íconos minimalistas en las barras de navegación junto con el nombre de la vista a la cual se puede navegar
 
<img width="921" height="67" alt="image" src="https://github.com/user-attachments/assets/4ec22193-01be-4b5b-bfb3-047bd6e8e336" />
 
### Módulo de Búsqueda y Resultados

**Formulario de Búsqueda:** Debe permitir la entrada de "Ciudad destino", fechas de "Check-In" y "Check-Out" (formato YYYY-MM-DD), y un selector de huéspedes que detalle habitaciones, adultos y niños.

<img width="895" height="107" alt="image" src="https://github.com/user-attachments/assets/5b865362-9b2c-48a1-9683-9cc6ec7cece5" />

**Tarjetas de Producto (Hoteles):** Las tarjetas deben mostrar una imagen representativa, el nombre del Hotel, la ubicación, la calificación y el precio por noche. Esto aplica tanto para la versión web como la móvil y tanto para las tarjetas pequeñas (hotel destacado) como las tarjetas estándar (resultado búsqueda)
 
<img width="347" height="310" alt="image" src="https://github.com/user-attachments/assets/4aea6481-aa7b-4358-9789-3effa21f8116" />

<img width="805" height="227" alt="image" src="https://github.com/user-attachments/assets/218b3f11-aee3-49e6-a01e-48e946a86da6" />

### Flujo de Reserva y Gestión de Usuario

**Confirmación de Reserva:** Previo a la confirmación de la reserva, debe mostrarse todos los datos críticos antes del pago: nombre del titular, hotel, fechas de estancia, número de personas y el precio total, así cómo el medio de pago. 

<img width="408" height="588" alt="image" src="https://github.com/user-attachments/assets/9d0f893f-4d22-4f21-b507-e1a929e59db9" />

**Cancelación:** Debe haber un mecanismo de confirmación de la cancelación de la reserva. El prototipo propone un modal, pero se podrá hacer también una sección desplegable dentro de la misma vista de cancelación de reservas

<img width="420" height="248" alt="image" src="https://github.com/user-attachments/assets/58e38e98-7fe7-42e2-96a4-2c7cb5536e6a" />
 
### Gestión de Habitaciones: 

La gestión de habitaciones y de reservas son funcionalidades propias y exclusivas de los alojamientos. 
Como mínimo al momento de gestionar las habitaciones se deben poder identificar por su número o id, podrán tener un “tipo” de habitación visible. Así mismo debe ser visible la capacidad máxima de cada habitación, los ingresos del último mes y las reservas activas.

<img width="921" height="356" alt="image" src="https://github.com/user-attachments/assets/180b5a48-f10f-4ec7-98dc-f9741d6b61ef" />

 
### Control de Reservas:

El tablero para gestión de reservas debe ser independiente de la gestión de habitaciones. Las reservas deben tener un estado visible y además como mínimo, deben mostrar un identificador, la habitación, el valor y las fechas de entrada-salida a las cuales está asociada. 
El tablero de control de reservas debe ser interactivo, puesto que al hacer click sobre una reserva, se debe dirigir a la vista que permita su gestión, de acuerdo con las Historias de Usuario.
 
 
<img width="921" height="355" alt="image" src="https://github.com/user-attachments/assets/93f6ce1c-7aa8-4168-9ce9-b59241735397" />

<img width="502" height="281" alt="image" src="https://github.com/user-attachments/assets/56657e59-18e1-4fe2-8969-67b1a885fb9a" />



