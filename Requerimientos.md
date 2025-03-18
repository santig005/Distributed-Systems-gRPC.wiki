| ID    | Descripción                                                        | Componente Asociado               |
|-------|--------------------------------------------------------------------|-----------------------------------|
| RF-01 | El cliente debe enviar peticiones HTTP REST al API Gateway (ej: crear usuario). | Cliente, API Gateway             |
| RF-02 | El API Gateway debe enrutar peticiones REST a los microservicios correspondientes. | API Gateway                      |
| RF-03 | Los microservicios deben comunicarse entre sí mediante gRPC.      | Microservicios                   |
| RF-04 | El MOM debe almacenar mensajes en cola si un microservicio está caído. | MOM                               |
| RF-05 | Los microservicios deben recuperar y procesar mensajes pendientes tras una caída. | Microservicios, MOM              |
| RF-06 | El sistema debe permitir operaciones CRUD en las entidades (usuarios, productos). | Microservicios                   |
| RF-07 | El API Gateway debe gestionar autenticación (ej: validar tokens JWT). | API Gateway                      |
