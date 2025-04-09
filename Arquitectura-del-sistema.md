## Arquitectura del Sistema

A continuación se describen los principales aspectos de la arquitectura utilizando el modelo C4.

---

### C4 Nivel 2 - Diagrama de Contenedores

Este diagrama muestra cómo el sistema distribuido está compuesto por varios contenedores: el cliente REST, el API Gateway, los microservicios y el Middleware de Mensajes (MOM).


![image](https://github.com/user-attachments/assets/7ef037aa-ab7a-4b37-b9a3-453dee23a015)

#### 🧾 Descripción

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

### 🚀 Diagrama de Despliegue

El siguiente diagrama muestra cómo los contenedores del sistema se despliegan en diferentes nodos o entornos. Puede incluir instancias de Docker, máquinas virtuales, servicios en la nube, etc.

#### 📷 Diagrama

![Diagrama de Despliegue](./diagrams/despliegue.png) <!-- Cambia esta ruta según donde lo guardes -->

#### 🧾 Descripción

- **Cliente:** Se ejecuta localmente o desde un navegador/postman.
- **API Gateway:** Desplegado en una instancia EC2, contenedor Docker o similar.
- **Microservicios:** Cada uno puede ejecutarse como contenedor independiente o en su propia máquina virtual.
- **MOM (RabbitMQ):** Servicio de mensajería también desplegado de forma independiente.
- **Base de Datos:** Cada microservicio se conecta a su propia base de datos, que puede estar en RDS, contenedor, o servicios externos como MongoDB Atlas, etc.

---

