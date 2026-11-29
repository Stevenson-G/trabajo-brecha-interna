# 2. Detección y auditoría

El incidente de Nexora Solutions S.L. comienza con un acceso por RDP mediante una cuenta de soporte utilizada sin autorización. Desde el equipo afectado se plantea el acceso a recursos compartidos y la ejecución de tareas no permitidas. La detección se basa en revisar los accesos, la actividad de Windows y las comunicaciones de red.

## 2.1. Clasificación y gravedad del incidente

| Aspecto | Valoración |
|---|---|
| Tipo de incidente | Compromiso de credenciales y acceso no autorizado |
| Actividades observadas | Acceso RDP, reconocimiento del dominio y consulta de recursos SMB; **no se ha demostrado extracción de información** |
| Confidencialidad | Exposición potencial; el acceso a `Clientes` resultó denegado en las pruebas |
| Integridad | Sin modificaciones maliciosas demostradas en las pruebas disponibles |
| Disponibilidad | Sin impacto observado en los servicios durante las pruebas |
| Gravedad inicial | **Alta si fuese un acceso externo real**, por el potencial compromiso de credenciales; en el laboratorio es una simulación controlada |

Esta clasificación expresa el **riesgo hipotético de un incidente real**, no el impacto de la práctica. En el laboratorio se han verificado la sesión RDP, el reconocimiento y una conexión TCP; no hay pruebas de exfiltración, persistencia o escalada de privilegios.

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

En las capturas aportadas se han utilizado PowerShell, el Visor de eventos, CMD y FreeRDP. El resto de herramientas se enumeran como **opciones de monitorización**, no como herramientas ya ejecutadas:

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

En el laboratorio se ha observado una sesión RDP desde `172.16.50.10` hacia `172.16.50.20` por TCP 3389 y se han consultado recursos SMB de `NX-DC01`. **No se ha demostrado una transferencia de documentos hacia Kali.** Estas comunicaciones se interpretan junto con los registros, no de forma aislada.

La ausencia de un evento no demuestra que la acción no haya ocurrido: es necesario comprobar antes que la auditoría correspondiente estaba activada.

## 2.5. Investigación OSINT de direcciones IP y dominios

OSINT consiste en consultar información de fuentes abiertas para obtener contexto sobre una dirección IP o un dominio sospechoso. En una investigación pueden emplearse consultas DNS, WHOIS/RDAP y servicios de reputación como VirusTotal o AbuseIPDB, sin contactar con infraestructuras potencialmente maliciosas.

En este laboratorio, `172.16.50.10`, `172.16.50.20` y `10.20.30.10` son **direcciones privadas de prueba**, por lo que no tienen una reputación pública útil como indicadores de un atacante real. Su análisis corresponde a las capturas de red y a los registros internos.

### Consulta OSINT complementaria (29/11/2026)

Se consultó **de forma pasiva** el informe público de CERT Polska «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor» (09/05/2023). Este caso **no está relacionado con Nexora**: se utiliza exclusivamente para cumplir la actividad académica de investigación de indicadores públicos. La fuente y su enlace se registran en `fuentes/REFERENCIAS.md`.

| Indicador público | Resultado de la consulta en la fuente | Valoración |
|---|---|---|
| `5.63.152.179` | CERT Polska lo incluyó como servidor desde el que se distribuían componentes maliciosos de PowerDash | **Indicador histórico** relacionado con una campaña de 2023; no se ha verificado que conserve ese uso hoy |
| `95.163.240.184` | Identificado en el informe como servidor de mando y control (C2) | Indicador histórico de infraestructura C2 de esa campaña; no supone una conexión observada desde Nexora |
| Puerto `8000` y ruta `/dash/post_data/` del segundo host | Descritos como punto de registro de equipos infectados en 2023 | Dato contextual del informe, **no** una URL consultada activamente |

**Método:** búsqueda de la fuente abierta, lectura de su apartado de indicadores de compromiso y contraste de la función de cada IP con la descripción técnica. No se visitaron esas IP ni se descargó código malicioso. La reputación y titularidad actuales de las direcciones quedan **sin verificar**; una atribución histórica no basta para considerar hostil a su propietario actual.

Esta investigación cumple la parte documental de OSINT de una fuente pública, pero no debe confundirse con análisis de tráfico del laboratorio. El resultado de una plataforma de reputación se utiliza como indicio, no como prueba definitiva de que una dirección sea maliciosa.

## 2.6. Registro del incidente

La clasificación, los activos relacionados y la gravedad inicial se recogen en la [ficha de incidente INC-2026-001](ficha-incidente.md). La identificación de cuentas, máquinas y comunicaciones sirve para decidir qué evidencias investigar y qué medidas de contención aplicar.


## 2.7. Evidencias del laboratorio

Las siguientes capturas corresponden al entorno autorizado. Solo se describen resultados que aparecen en ellas.

### E01 — Comprobación de permisos SMB

![E01. Cuenta soporte.externo, acceso a Publico y denegación de Clientes](../evidencias/E01_permisos_SMB.png)

**Procedimiento:** en Windows 11 se ejecutó CMD con las credenciales de `NEXORA\soporte.externo` y se consultaron dos recursos compartidos de `NX-DC01`.

**Resultado e interpretación:** se pudo listar `\\NX-DC01\Publico` y ver `aviso.txt`, mientras que `\\NX-DC01\Clientes` respondió «Acceso denegado». Esto demuestra que la cuenta tenía acceso al recurso público, pero no a la información de clientes en la situación comprobada.

### E02 — Acceso RDP desde Kali

![E02a. Inicio de la conexión FreeRDP desde Kali](../evidencias/E02a_inicio_RDP.jpeg)

![E02b. Sesión de Windows 11 desde Kali con identidad y equipo comprobados](../evidencias/E02b_sesion_RDP.jpeg)

**Procedimiento:** se utilizó FreeRDP desde Kali Linux para conectar con `172.16.50.20` (NX-WS01) empleando `NEXORA\soporte.externo`. En la sesión remota se ejecutaron `whoami` y `hostname`.

**Resultado e interpretación:** `whoami` devolvió `nexora\soporte.externo` y `hostname` devolvió `NX-WS01`. La segunda captura confirma la sesión establecida; la primera únicamente documenta su inicio. La utilización de credenciales comprometidas forma parte de la **simulación**, no de un robo real de contraseñas.

### E03 — Registro de inicio de sesión RDP

![E03. Evento 4624 de tipo 10 asociado a soporte.externo](../evidencias/E03_evento_4624.png)

**Procedimiento:** se consultó el registro Seguridad de NX-WS01 mediante `Get-WinEvent` y se seleccionó el evento 4624 con ID de registro `6449`.

**Resultado e interpretación:** el registro corresponde al **29/11/2026 a las 14:08:52**, cuenta `soporte.externo`, tipo de inicio **10 (RemoteInteractive)** e IP de origen `172.16.50.10`. Esto confirma que Windows registró un inicio de sesión remoto desde la dirección asignada a Kali.

### E05 — Análisis de conexión RDP

![E05. Conexión TCP RDP establecida identificada con netstat](../evidencias/E05_conexion_RDP.png)

**Procedimiento:** dentro de NX-WS01 se ejecutó `netstat -ano -p tcp | findstr ":3389"` durante la conexión remota.

**Resultado e interpretación:** aparece `172.16.50.20:3389` conectado a `172.16.50.10:35576`, con estado **ESTABLISHED** y PID `7608`. La línea `0.0.0.0:3389 LISTENING` indica que el equipo escucha en ese puerto. Esta evidencia muestra una conexión TCP activa y complementa E03; no demuestra por sí sola un comportamiento malicioso fuera de la simulación.
