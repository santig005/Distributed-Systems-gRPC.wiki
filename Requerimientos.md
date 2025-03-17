
1. Requerimientos Funcionales
Definen qué debe hacer el sistema y cómo debe comportarse ante las interacciones de los usuarios o componentes.

ID	Descripción	Componente Asociado
RF-01	El cliente debe poder enviar peticiones HTTP REST al API Gateway (ej: crear usuario, consultar productos).	Cliente, API Gateway
RF-02	El API Gateway debe enrutar las peticiones REST a los microservicios correspondientes (ej: /api/users → Microservicio de Usuarios).	API Gateway
RF-03	Los microservicios deben comunicarse entre sí mediante gRPC (ej: servicio de Pedidos consulta precios al servicio de Productos).	Microservicios
RF-04	El MOM debe almacenar mensajes en cola si un microservicio no está disponible y reintentar su entrega al recuperarse.	MOM, Microservicios
RF-05	Los microservicios deben recuperar mensajes pendientes del MOM tras una caída y procesarlos de manera idempotente.	Microservicios, MOM
RF-06	El sistema debe permitir la creación, lectura, actualización y eliminación (CRUD) de entidades (usuarios, productos, pedidos).	Microservicios
RF-07	El API Gateway debe manejar autenticación básica (ej: validar tokens JWT en cabeceras).	API Gateway
2. Requerimientos No Funcionales
Definen cómo debe funcionar el sistema en términos de calidad, rendimiento y restricciones técnicas.

ID	Categoría	Descripción	Métrica/Estándar
RNF-01	Escalabilidad	El API Gateway y los microservicios deben escalar horizontalmente ante aumento de carga.	Soporte para contenedores (Docker) y balanceo de carga.
RNF-02	Rendimiento	El sistema debe responder a peticiones REST en menos de 500 ms bajo carga de 1000 solicitudes/sec.	Herramientas: JMeter, K6.
RNF-03	Disponibilidad	El MOM debe garantizar una disponibilidad del 99.9% (tolerancia a fallos en colas).	RabbitMQ con clúster y réplicas.
RNF-04	Seguridad	Todas las comunicaciones REST/gRPC deben usar HTTPS/TLS.	Certificados SSL (Let’s Encrypt).
RNF-05	Tolerancia a Fallos	El sistema debe recuperarse automáticamente si un microservicio falla, sin pérdida de mensajes.	MOM con colas duraderas y acuses de recibo (ACKs).
RNF-06	Observabilidad	Monitorear métricas de rendimiento y logs en tiempo real.	Herramientas: Prometheus + Grafana, ELK Stack.
RNF-07	Mantenibilidad	El código debe ser modular, documentado y con cobertura de pruebas >80%.	Pruebas unitarias (Go: testing, Java: JUnit).
RNF-08	Compatibilidad	El cliente debe funcionar en navegadores modernos (Chrome, Firefox) y dispositivos móviles.	Pruebas con Lighthouse.
RNF-09	Eficiencia en Mensajería	El MOM debe procesar 10,000 mensajes/minuto sin cuellos de botella.	RabbitMQ con configuraciones de concurrencia.
RNF-10	Despliegue	El sistema debe desplegarse en AWS usando infraestructura como código (Terraform).	Plantillas de CloudFormation o Terraform.
Explicación Clave
Priorización:

RF-04 (MOM) y RNF-05 (Tolerancia a Fallos) son críticos para garantizar la resiliencia del sistema.

RNF-02 (Rendimiento) y RNF-09 (Eficiencia) aseguran que el sistema maneje cargas altas en entornos reales.

Tecnologías Alineadas:

gRPC (RF-03): Usar Protocol Buffers para serialización binaria, ideal para comunicación entre microservicios.

RabbitMQ (RNF-03): Colas duraderas y políticas de reintento configuradas vía x-message-ttl.

Cumplimiento de Objetivos:

Failover (RF-04): Logra el objetivo de recuperación de datos tras fallos.

Autenticación (RF-07): Contribuye a la seguridad requerida en el API Gateway.

Próximos Pasos
Validar requerimientos con casos de uso (ej: "Como usuario, quiero consultar productos para asegurar RF-06").

Priorizar implementación según dependencias técnicas (ej: definir contratos gRPC antes de desarrollar microservicios).

Documentar APIs con OpenAPI (REST) y protobuf (gRPC) para alineación técnica.