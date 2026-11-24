# Ficha de registro del incidente — INC-2026-001

**Empresa:** Nexora Solutions S.L.  
**Naturaleza:** simulación académica de un incidente de ciberseguridad.

| Campo | Información del caso |
|---|---|
| Identificador | INC-2026-001 |
| Detección | Actividad anómala de acceso remoto y consultas a recursos internos en el escenario planteado |
| Fecha y hora | Se determinan a partir de los registros obtenidos en la simulación; no se asigna una hora ficticia como evidencia |
| Clasificación | Credenciales comprometidas y acceso no autorizado por RDP |
| Gravedad inicial | Alta |
| Estación implicada | `NX-WS01` |
| Servicio de archivos y autenticación | `NX-DC01`, mediante Active Directory y SMB |
| Cuenta investigada | `soporte.externo` |
| Posible impacto | Acceso a documentos internos, ejecución de tareas y alteración de archivos de prueba |
| Datos utilizados | Exclusivamente documentos y cuentas ficticios |
| Evidencias principales | Eventos de autenticación, tareas programadas, accesos SMB y tráfico capturado en el laboratorio |
| Responsable | Coordinación de seguridad de Nexora Solutions (rol simulado) |
| Estado del caso | Ejercicio de investigación y respuesta sobre infraestructura de pruebas |

## Valoración inicial

Se considera un incidente de gravedad alta porque la utilización no autorizada de credenciales puede permitir el acceso a información corporativa y la modificación de archivos. La mera existencia de comunicaciones con una dirección IP no confirma una fuga de datos: es necesario relacionarlas con las acciones realizadas y el contenido transferido.

## Medidas de actuación

Se establece el aislamiento del equipo afectado, la revisión y revocación de credenciales comprometidas, la comprobación de tareas programadas, la corrección de permisos sobre recursos compartidos y la restauración de archivos de prueba. La investigación preserva los registros necesarios para reconstruir la secuencia del incidente.
