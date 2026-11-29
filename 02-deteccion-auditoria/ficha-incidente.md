# Ficha de registro del incidente — INC-2026-001

**Empresa:** Nexora Solutions S.L.  
**Naturaleza:** simulación académica de un incidente de ciberseguridad.

| Campo | Información del caso |
|---|---|
| Identificador | INC-2026-001 |
| Detección | Actividad anómala de acceso remoto y consultas a recursos internos en el escenario planteado |
| Fecha y hora | 29/11/2026, 14:08:52 (evento 4624, registro 6449 en NX-WS01) |
| Clasificación | Credenciales comprometidas y acceso no autorizado por RDP |
| Gravedad inicial | Alta |
| Estación implicada | `NX-WS01` |
| Servicio de archivos y autenticación | `NX-DC01`, mediante Active Directory y SMB |
| Cuenta investigada | `soporte.externo` |
| Posible impacto | Exposición potencial de información; no se ha demostrado extracción, persistencia ni modificación maliciosa |
| Datos utilizados | Exclusivamente documentos y cuentas ficticios |
| Evidencias principales | E01 (acceso SMB), E02 (RDP), E03 (evento 4624), E04 (reconocimiento), E05 (netstat), E06 (SHA-256) |
| Responsable | Coordinación de seguridad de Nexora Solutions (rol simulado) |
| Estado del caso | Ejercicio de investigación y respuesta sobre infraestructura de pruebas |

## Valoración inicial

En un incidente empresarial real, el uso indebido de credenciales podría justificar una **valoración inicial alta**. En este laboratorio, la actividad confirmada se limita a un acceso RDP autorizado para la simulación, reconocimiento y comprobaciones SMB. No se ha acreditado ninguna fuga de datos.

## Medidas de actuación

Se establece el aislamiento del equipo afectado, la revisión y revocación de credenciales comprometidas, la comprobación de tareas programadas, la corrección de permisos sobre recursos compartidos y la restauración de archivos de prueba. La investigación preserva los registros necesarios para reconstruir la secuencia del incidente.
