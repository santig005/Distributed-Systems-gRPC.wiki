## Arquitectura del Sistema

A continuación se describen los principales aspectos de la arquitectura utilizando el modelo C4 (solo nivel 2) y diagrama de despliegue.

---

### C4 Nivel 2 - Diagrama de Contenedores

Este diagrama muestra cómo el sistema distribuido está compuesto por varios contenedores: el cliente REST, el API Gateway, los microservicios y el Middleware de Mensajes (MOM).


![image](https://github.com/user-attachments/assets/7ef037aa-ab7a-4b37-b9a3-453dee23a015)


- **Cliente REST:** Cliente realiza peticiones HTTP al sistema.
- **API Gateway:** Punto de entrada para todas las solicitudes, expone una API REST.
- **Microservicios:** Cuatro servicios distribuidos que se comunican por gRPC.
  - **Usuarios**
  - **Productos**
  - **Pedidos**
  - **Notificaciones**
- **MOM (Middleware Orientado a Mensajes):** Garantiza la entrega y recuperación de mensajes en caso de fallos en los microservicios.
- **Bases de datos:** Cada microservicio puede tener su propia base de datos.

---

### Diagrama de Despliegue

El siguiente diagrama muestra cómo los contenedores del sistema se despliegan en diferentes nodos o entornos. Puede incluir instancias de Docker, máquinas virtuales, servicios en la nube, etc.


![image](https://github.com/user-attachments/assets/ef26aa53-70de-4042-aa50-c81ce4614298)


- **Cliente:** Se ejecuta localmente o desde un navegador/postman.
- **API Gateway:** Único punto de entrada al sistema. Desplegado en una instancia EC2.
- **Microservicios:** (Usuarios, Productos, Pedidos, Notificaciones) se ejecuta en su propia instancia EC2.
- **MOM (RabbitMQ):** También está desplegado en una instancia EC2 independiente.
- **Base de Datos:** Cada microservicio se conecta a su propia base de datos, que puede estar servicios externos como MongoDB Atlas, etc.


### Diagrama de Secuencia – Crear Pedido

Este diagrama representa el flujo completo que ocurre cuando un cliente realiza una solicitud para crear un pedido. Muestra cómo los distintos componentes del sistema interactúan entre sí, incluyendo el uso del Middleware Orientado a Mensajes (MOM) en caso de fallos.


![image](https://github.com/user-attachments/assets/82e363a4-0c77-4182-a19f-fdf86056e6d8)


1. El **Cliente REST** envía una solicitud HTTP `POST /pedido` al **API Gateway**.
2. El **API Gateway** reenvía la solicitud al **Microservicio de Pedidos**.
3. El microservicio consulta información del usuario al **Microservicio de Usuarios** usando gRPC.
4. Luego, solicita información del producto al **Microservicio de Productos**, también vía gRPC.
5. Si ocurre un fallo en alguno de estos pasos, se envía el mensaje al **MOM** para su posterior reprocesamiento.
6. Finalmente, si todo va bien, se solicita al **Microservicio de Notificaciones** que envíe una confirmación al cliente.

---

#### El micro servicio pedido está caido

![image](https://github.com/user-attachments/assets/ab26e5b8-3c1f-4521-b02d-27ff966b5731)


#### El micro servicio se recupera

![image](https://github.com/user-attachments/assets/375301e2-5234-46c2-b345-07c0e7fdaca2)



---


