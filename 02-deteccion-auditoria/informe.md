# 2. Detección y auditoría

El incidente de Nexora Solutions S.L. comienza con un acceso por RDP mediante una cuenta de soporte utilizada sin autorización. Desde el equipo afectado se plantea el acceso a recursos compartidos y la ejecución de tareas no permitidas. La detección se basa en revisar los accesos, la actividad de Windows y las comunicaciones de red.

## 2.1. Clasificación y gravedad del incidente

| Aspecto | Valoración |
|---|---|
| Tipo de incidente | Compromiso de credenciales y acceso no autorizado |
| Actividades asociadas | Uso indebido de privilegios, persistencia, acceso a archivos compartidos y posible extracción de información |
| Confidencialidad | Potencialmente afectada por el acceso a documentos internos |
| Integridad | En riesgo por las modificaciones y el cifrado de archivos simulados |
| Disponibilidad | En riesgo si los documentos dejan de ser accesibles |
| Gravedad inicial | **Alta**, por la posibilidad de afectar a cuentas, archivos y servicios corporativos |

La clasificación como **alta** es una valoración inicial del escenario. El alcance real de cada acción se determina mediante los registros; una conexión sospechosa no demuestra por sí sola que se hayan extraído datos.

## 2.2. Sistemas y servicios afectados

| Sistema o servicio | Motivo de revisión |
|---|---|
| `NX-WS01` (Windows 11) | Equipo al que se accede por RDP; sesiones, procesos, tareas programadas y conexiones |
| `NX-DC01` (Windows Server) | Autenticaciones del dominio y accesos a carpetas SMB |
| Cuenta `soporte.externo` | Identidad utilizada para el acceso remoto |
| Recursos compartidos | Posibles accesos a documentos sin los permisos adecuados |
| RDP, Active Directory y SMB | Servicios involucrados en el recorrido del incidente |

`KALI-ATTACK` representa al atacante y al receptor de datos dentro del laboratorio; **no es otro equipo comprometido de Nexora Solutions**. Consultar una carpeta SMB tampoco demuestra que el controlador de dominio haya sido comprometido.

## 2.3. Herramientas de detección y monitorización

| Herramienta | Uso |
|---|---|
| Visor de eventos y PowerShell | Revisar inicios de sesión, tareas y actividad del sistema operativo |
| Microsoft Defender | Consultar alertas y comprobaciones del antivirus |
| Sysmon | Registrar procesos, conexiones y cambios relevantes en el equipo |
| Firewall de Windows | Examinar reglas y conexiones bloqueadas o permitidas cuando el registro está habilitado |
| Wireshark o tcpdump | Analizar el tráfico de la red de laboratorio |
| Nmap | Identificar los puertos expuestos del equipo de prueba |

## 2.4. Registros que se deben analizar

| Fuente | Registro o evento | Qué permite comprobar |
|---|---|---|
| Seguridad de Windows | **4624**, inicio de sesión tipo 10 | Sesión remota por RDP registrada correctamente |
| Seguridad de Windows | **4625** | Intentos fallidos de inicio de sesión, si se producen |
| Seguridad de Windows | **4698** | Creación de tareas programadas, cuando su auditoría está habilitada |
| Windows Server | **5140 y 5145** | Acceso y comprobaciones de permisos en recursos compartidos, según la auditoría configurada |
| Windows Server | **4663** | Acceso a archivos con la auditoría de objetos y permisos adecuada |
| Sysmon | **1, 3 y 11** | Creación de procesos, conexiones de red y creación de archivos, según configuración |
| Microsoft Defender | Historial de protección | Alertas relacionadas con software o actividad sospechosa |
| Firewall y captura de red | Registros y paquetes | Origen, destino, puertos y volumen de comunicaciones |

Para este caso son especialmente importantes una conexión RDP desde `172.16.50.10` hacia `172.16.50.20` por el puerto TCP 3389, los accesos SMB desde `NX-WS01` a `NX-DC01` por TCP 445 y la transferencia simulada de archivos desde Windows hacia Kali. Esas comunicaciones se interpretan junto con los registros del sistema y no de forma aislada.

La ausencia de un evento no demuestra que la acción no haya ocurrido: es necesario comprobar antes que la auditoría correspondiente estaba activada.

## 2.5. Investigación OSINT de direcciones IP y dominios

OSINT consiste en consultar información de fuentes abiertas para obtener contexto sobre una dirección IP o un dominio sospechoso. En una investigación pueden emplearse consultas DNS, WHOIS/RDAP y servicios de reputación como VirusTotal o AbuseIPDB, sin contactar con infraestructuras potencialmente maliciosas.

En este laboratorio, `172.16.50.10`, `172.16.50.20` y `10.20.30.10` son **direcciones privadas de prueba**, por lo que no tienen una reputación pública útil como indicadores de un atacante real. Su análisis corresponde a las capturas de red y a los registros internos. Para practicar OSINT público se utiliza, de manera independiente, un indicador publicado en una fuente abierta verificable, anotando su procedencia y la fecha de consulta.

El resultado de una plataforma de reputación se utiliza como indicio, no como prueba definitiva de que una dirección sea maliciosa.

## 2.6. Registro del incidente

La clasificación, los activos relacionados y la gravedad inicial se recogen en la [ficha de incidente INC-2026-001](ficha-incidente.md). La identificación de cuentas, máquinas y comunicaciones sirve para decidir qué evidencias investigar y qué medidas de contención aplicar.
