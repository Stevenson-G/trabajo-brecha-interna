# Operación Brecha Interna

**Informe técnico: gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. — 40 empleados — servicios tecnológicos  
**Fecha del documento:** 29 de noviembre de 2026  
**Autor / grupo:** _completar antes de entregar_

> **Ámbito del ejercicio.** La actividad de laboratorio utiliza únicamente máquinas virtuales y datos de prueba. Las evidencias E01–E06 respaldan una sesión RDP, el reconocimiento de usuarios y compartidos, controles de acceso SMB, una conexión TCP activa y el cálculo de SHA-256. La escalada, persistencia, exfiltración, cifrado, contención y recuperación se plantean como **hipótesis o procedimientos**, no como hechos demostrados.

## Resumen ejecutivo

Se estudia una intrusión simulada mediante el uso de credenciales conocidas de una cuenta de soporte remoto de Nexora Solutions S.L. El acceso desde Kali a una estación Windows 11 unida a Active Directory, las consultas de dominio/SMB y los registros de Windows permiten estudiar prevención, detección, investigación y respuesta. En la comprobación de permisos, la cuenta pudo consultar el recurso `Publico`, pero no `Clientes`. No se observaron pruebas de extracción de documentos ni de persistencia.

El informe incluye prevención y formación, clasificación y auditoría, integridad y cadena de custodia, un análisis documental **independiente** de correo malicioso e indicadores OSINT de CERT Polska, un plan de respuesta, consideraciones de notificación y una reunión simulada con cuatro situaciones. **El estudio documental del correo no equivale a examinar el correo/adjunto original; la aceptación de esta alternativa corresponde al docente.**

## Índice

1. [Prevención y concienciación](#1-prevención-y-concienciación)
2. [Detección y auditoría](#2-detección-y-auditoría)
3. [Investigación y análisis](#3-investigación-y-análisis)
4. [Respuesta y recuperación](#4-respuesta-y-recuperación)
5. [Notificación y organismos de respuesta](#5-notificación-y-organismos-de-respuesta)
6. [Simulación](#6-simulación-de-una-reunión-de-respuesta)
7. [Conclusiones](#conclusiones)
8. [Anexos](#anexos)
9. [Fuentes](#fuentes-y-referencias)

## Equipos y redes de la simulación

| Equipo | Función | IP |
|---|---|---|
| `KALI-ATTACK` | Origen de la sesión RDP y equipo de pruebas | `172.16.50.10` |
| `NX-WS01` | Estación Windows 11 Pro | `172.16.50.20` y `10.20.30.20` |
| `NX-DC01` | Windows Server 2025, AD DS y SMB | `10.20.30.10` |

Redes internas de VirtualBox: `INT-EXT` y `INT-CORP`. Dominio: `ad.nexora.test` (`NEXORA`). Kali no alcanza directamente `NX-DC01`.



---

## 1. Prevención y concienciación

Nexora Solutions S.L. es una empresa de servicios tecnológicos con 40 empleados. El incidente analizado consiste en el uso no autorizado de una cuenta de soporte para acceder por RDP a un equipo de la empresa. En un escenario real, una vez dentro, un atacante **podría** aprovechar permisos excesivos y acceder a documentación compartida; **estas acciones no se demostraron** en E01–E06.

Para disminuir la probabilidad y las consecuencias de un incidente similar, se establecen las siguientes medidas de prevención y formación.

### 1.1. Riesgos y amenazas principales

| Amenaza | Riesgo para Nexora Solutions | Medida preventiva |
|---|---|---|
| Robo de credenciales | Acceso a cuentas corporativas sin autorización | Contraseñas únicas y autenticación multifactor (MFA) |
| Acceso remoto inseguro | Entrada a un ordenador por RDP | Permitir el acceso remoto solo a usuarios y equipos autorizados |
| Permisos excesivos | Consulta de archivos o ejecución de tareas sin necesidad laboral | Aplicar el principio de mínimo privilegio |
| Malware y ransomware | Pérdida o bloqueo de archivos | Antivirus, actualizaciones y copias de seguridad |
| Phishing | Robo de contraseñas o descarga de archivos peligrosos | Formación y comprobación de mensajes sospechosos |
| Falta de supervisión | Detección tardía de accesos anómalos | Registrar los accesos y establecer un canal de aviso |

En el caso estudiado destacan especialmente la protección del acceso remoto y la revisión de permisos sobre los recursos compartidos.

### 1.2. Normas de seguridad para los puestos de trabajo

1. Utilizar una cuenta personal y no compartir contraseñas ni códigos de verificación.
2. Activar MFA en los servicios donde esté disponible.
3. Bloquear la sesión de Windows al ausentarse del puesto (`Windows + L`).
4. Mantener los equipos actualizados y no desactivar el antivirus ni el firewall.
5. No instalar programas ni abrir adjuntos desconocidos sin autorización.
6. Usar únicamente los accesos remotos autorizados por la empresa.
7. Consultar y compartir solo la documentación necesaria para el trabajo.
8. No almacenar documentos de clientes en cuentas o dispositivos personales.
9. Comunicar de inmediato cualquier acceso extraño, alerta o cambio inesperado en el equipo.

### 1.3. Plan de formación y concienciación

El plan se dirige a los 40 empleados y combina una explicación inicial con recordatorios breves.

| Actividad | Contenido | Frecuencia |
|---|---|---|
| Sesión de seguridad | Contraseñas, MFA, bloqueo de pantalla y acceso remoto | Al incorporarse a la empresa |
| Taller de phishing | Identificación de correos falsos, enlaces y archivos sospechosos | Cada seis meses |
| Recordatorio de incidentes | Cómo informar de un problema y qué datos facilitar al equipo de informática | Trimestral |

La formación se evalúa con un cuestionario corto y un ejemplo de correo sospechoso. El objetivo es comprobar que los empleados reconocen señales de fraude y saben a quién avisar.

### 1.4. Materiales de concienciación

Se incluyen dos materiales dirigidos a los empleados:

- **Cartel de phishing:** muestra señales de alerta como remitentes falsos, mensajes urgentes, enlaces extraños y solicitudes inesperadas de códigos MFA.
- **Guía de buenas prácticas:** resume las recomendaciones para proteger cuentas, ordenadores, documentos y accesos remotos.

Aunque el acceso inicial del caso se produce por RDP, el phishing se trata como amenaza habitual y como parte de las actividades de concienciación de la empresa.

### 1.5. Conceptos básicos de criptografía

| Concepto | Utilidad en la empresa |
|---|---|
| **Cifrado simétrico** | Protege archivos mediante una misma clave secreta para cifrar y descifrar. |
| **Cifrado asimétrico** | Permite proteger información mediante un par de claves, pública y privada. |
| **Función hash** | Genera una huella digital que ayuda a comprobar si un archivo ha cambiado. |
| **Certificado digital** | Vincula una identidad con una clave pública y permite comprobarla. |
| **Firma electrónica** | Permite firmar documentos; una firma digital criptográfica también permite verificar su integridad. |
| **PKI** | Es la infraestructura utilizada para emitir, administrar y revocar certificados digitales. |
| **Diffie-Hellman** | Permite acordar un secreto compartido utilizado para establecer claves de comunicación segura; requiere autenticación para evitar suplantaciones. |

El cifrado ayuda a proteger la confidencialidad de los documentos. Las funciones hash facilitan la comprobación de integridad, especialmente durante una investigación de seguridad. Los certificados y las firmas digitales permiten verificar identidades y autenticidad cuando se utilizan correctamente.

### 1.6. Conclusión

La protección de credenciales, el control del acceso remoto, la limitación de permisos y la formación de los empleados reducen las oportunidades de ataque. Estas medidas también ayudan a que una intrusión tenga menor alcance y pueda detectarse antes.


---

## 2. Detección y auditoría

El incidente de Nexora Solutions S.L. comienza con un acceso por RDP mediante una cuenta de soporte utilizada sin autorización. Desde el equipo afectado se plantea el acceso a recursos compartidos y la ejecución de tareas no permitidas. La detección se basa en revisar los accesos, la actividad de Windows y las comunicaciones de red.

### 2.1. Clasificación y gravedad del incidente

| Aspecto | Valoración |
|---|---|
| Tipo de incidente | Compromiso de credenciales y acceso no autorizado |
| Actividades observadas | Acceso RDP, reconocimiento del dominio y consulta de recursos SMB; **no se ha demostrado extracción de información** |
| Confidencialidad | Exposición potencial; el acceso a `Clientes` resultó denegado en las pruebas |
| Integridad | Sin modificaciones maliciosas demostradas en las pruebas disponibles |
| Disponibilidad | Sin impacto observado en los servicios durante las pruebas |
| Gravedad inicial | **Alta si fuese un acceso externo real**, por el potencial compromiso de credenciales; en el laboratorio es una simulación controlada |

Esta clasificación expresa el **riesgo hipotético de un incidente real**, no el impacto de la práctica. En el laboratorio se han verificado la sesión RDP, el reconocimiento y una conexión TCP; no hay pruebas de exfiltración, persistencia o escalada de privilegios.

### 2.2. Sistemas y servicios afectados

| Sistema o servicio | Motivo de revisión |
|---|---|
| `NX-WS01` (Windows 11) | Equipo al que se accede por RDP; sesiones, procesos, tareas programadas y conexiones |
| `NX-DC01` (Windows Server) | Autenticaciones del dominio y accesos a carpetas SMB |
| Cuenta `soporte.externo` | Identidad utilizada para el acceso remoto |
| Recursos compartidos | Posibles accesos a documentos sin los permisos adecuados |
| RDP, Active Directory y SMB | Servicios involucrados en el recorrido del incidente |

`KALI-ATTACK` representa al atacante y al receptor de datos dentro del laboratorio; **no es otro equipo comprometido de Nexora Solutions**. Consultar una carpeta SMB tampoco demuestra que el controlador de dominio haya sido comprometido.

### 2.3. Herramientas de detección y monitorización

En las capturas aportadas se han utilizado PowerShell, el Visor de eventos, CMD y FreeRDP. El resto de herramientas se enumeran como **opciones de monitorización**, no como herramientas ya ejecutadas:

| Herramienta | Uso |
|---|---|
| Visor de eventos y PowerShell | Revisar inicios de sesión, tareas y actividad del sistema operativo |
| Microsoft Defender | Consultar alertas y comprobaciones del antivirus |
| Sysmon | Registrar procesos, conexiones y cambios relevantes en el equipo |
| Firewall de Windows | Examinar reglas y conexiones bloqueadas o permitidas cuando el registro está habilitado |
| Wireshark o tcpdump | Analizar el tráfico de la red de laboratorio |
| Nmap | Identificar los puertos expuestos del equipo de prueba |

### 2.4. Registros que se deben analizar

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

### 2.5. Investigación OSINT de direcciones IP y dominios

OSINT consiste en consultar información de fuentes abiertas para obtener contexto sobre una dirección IP o un dominio sospechoso. En una investigación pueden emplearse consultas DNS, WHOIS/RDAP y servicios de reputación como VirusTotal o AbuseIPDB, sin contactar con infraestructuras potencialmente maliciosas.

En este laboratorio, `172.16.50.10`, `172.16.50.20` y `10.20.30.10` son **direcciones privadas de prueba**, por lo que no tienen una reputación pública útil como indicadores de un atacante real. Su análisis corresponde a las capturas de red y a los registros internos.

#### Consulta OSINT complementaria (29/11/2026)

Se consultó **de forma pasiva** el informe público de CERT Polska «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor» (09/05/2023). Este caso **no está relacionado con Nexora**: se utiliza exclusivamente para cumplir la actividad académica de investigación de indicadores públicos. La fuente y su enlace se registran en `fuentes/REFERENCIAS.md`.

| Indicador público | Resultado de la consulta en la fuente | Valoración |
|---|---|---|
| `5.63.152.179` | CERT Polska lo incluyó como servidor desde el que se distribuían componentes maliciosos de PowerDash | **Indicador histórico** relacionado con una campaña de 2023; no se ha verificado que conserve ese uso hoy |
| `95.163.240.184` | Identificado en el informe como servidor de mando y control (C2) | Indicador histórico de infraestructura C2 de esa campaña; no supone una conexión observada desde Nexora |
| Puerto `8000` y ruta `/dash/post_data/` del segundo host | Descritos como punto de registro de equipos infectados en 2023 | Dato contextual del informe, **no** una URL consultada activamente |

**Método:** búsqueda de la fuente abierta, lectura de su apartado de indicadores de compromiso y contraste de la función de cada IP con la descripción técnica. No se visitaron esas IP ni se descargó código malicioso. La reputación y titularidad actuales de las direcciones quedan **sin verificar**; una atribución histórica no basta para considerar hostil a su propietario actual.

Esta investigación cumple la parte documental de OSINT de una fuente pública, pero no debe confundirse con análisis de tráfico del laboratorio. El resultado de una plataforma de reputación se utiliza como indicio, no como prueba definitiva de que una dirección sea maliciosa.

### 2.6. Registro del incidente

La clasificación, los activos relacionados y la gravedad inicial se recogen en la [ficha de incidente INC-2026-001](../02-deteccion-auditoria/ficha-incidente.md). La identificación de cuentas, máquinas y comunicaciones sirve para decidir qué evidencias investigar y qué medidas de contención aplicar.


### 2.7. Evidencias del laboratorio

Las siguientes capturas corresponden al entorno autorizado. Solo se describen resultados que aparecen en ellas.

#### E01 — Comprobación de permisos SMB

![E01. Cuenta soporte.externo, acceso a Publico y denegación de Clientes](../evidencias/E01_permisos_SMB.png)

**Procedimiento:** en Windows 11 se ejecutó CMD con las credenciales de `NEXORA\soporte.externo` y se consultaron dos recursos compartidos de `NX-DC01`.

**Resultado e interpretación:** se pudo listar `\\NX-DC01\Publico` y ver `aviso.txt`, mientras que `\\NX-DC01\Clientes` respondió «Acceso denegado». Esto demuestra que la cuenta tenía acceso al recurso público, pero no a la información de clientes en la situación comprobada.

#### E02 — Acceso RDP desde Kali

![E02a. Inicio de la conexión FreeRDP desde Kali](../evidencias/E02a_inicio_RDP.jpeg)

![E02b. Sesión de Windows 11 desde Kali con identidad y equipo comprobados](../evidencias/E02b_sesion_RDP.jpeg)

**Procedimiento:** se utilizó FreeRDP desde Kali Linux para conectar con `172.16.50.20` (NX-WS01) empleando `NEXORA\soporte.externo`. En la sesión remota se ejecutaron `whoami` y `hostname`.

**Resultado e interpretación:** `whoami` devolvió `nexora\soporte.externo` y `hostname` devolvió `NX-WS01`. La segunda captura confirma la sesión establecida; la primera únicamente documenta su inicio. La utilización de credenciales comprometidas forma parte de la **simulación**, no de un robo real de contraseñas.

#### E03 — Registro de inicio de sesión RDP

![E03. Evento 4624 de tipo 10 asociado a soporte.externo](../evidencias/E03_evento_4624.png)

**Procedimiento:** se consultó el registro Seguridad de NX-WS01 mediante `Get-WinEvent` y se seleccionó el evento 4624 con ID de registro `6449`.

**Resultado e interpretación:** el registro corresponde al **29/11/2026 a las 14:08:52**, cuenta `soporte.externo`, tipo de inicio **10 (RemoteInteractive)** e IP de origen `172.16.50.10`. Esto confirma que Windows registró un inicio de sesión remoto desde la dirección asignada a Kali.

#### E05 — Análisis de conexión RDP

![E05. Conexión TCP RDP establecida identificada con netstat](../evidencias/E05_conexion_RDP.png)

**Procedimiento:** dentro de NX-WS01 se ejecutó `netstat -ano -p tcp | findstr ":3389"` durante la conexión remota.

**Resultado e interpretación:** aparece `172.16.50.20:3389` conectado a `172.16.50.10:35576`, con estado **ESTABLISHED** y PID `7608`. La línea `0.0.0.0:3389 LISTENING` indica que el equipo escucha en ese puerto. Esta evidencia muestra una conexión TCP activa y complementa E03; no demuestra por sí sola un comportamiento malicioso fuera de la simulación.


---

## 3. Investigación y análisis

La investigación del incidente **simulado** busca documentar el acceso RDP a `NX-WS01`, los recursos que pudieron enumerarse y los registros disponibles. No se ha demostrado transferencia de información ni modificación maliciosa de archivos.

### 3.1. Evidencias necesarias

| Evidencia | Origen | Utilidad |
|---|---|---|
| Eventos de inicio de sesión | `NX-WS01` y `NX-DC01` | Identificar cuentas, horas y tipos de acceso |
| Actividad de procesos y tareas | Windows y Sysmon | Reconocer ejecuciones no autorizadas y persistencia |
| Accesos a recursos compartidos | `NX-DC01` | Determinar carpetas y cuentas utilizadas |
| Captura de red | Wireshark o tcpdump | Examinar direcciones, protocolos y transferencias |
| Archivos ficticios originales y recuperados | Carpeta de pruebas | Comparar contenido e integridad |
| Configuración del equipo | Cuentas, permisos y firewall | Identificar qué debilidad permitió el incidente |

La adquisición de datos volátiles, como conexiones y procesos, se prioriza cuando es posible hacerlo sin aumentar el daño. Los archivos y registros originales se preservan y el análisis se efectúa sobre copias.

### 3.2. Integridad y cadena de custodia

Cada evidencia recibe un identificador y se registra su origen, fecha y hora con zona horaria, persona que la recoge y operaciones realizadas. Se conserva una copia original protegida y se calcula su hash SHA-256 para verificar que no cambia durante el traslado o el análisis.

**Cómo se documentaría la cadena de custodia:** anotaríamos, para cada evidencia, su identificador, origen, fecha y hora de recogida, persona responsable, método utilizado, ubicación de la copia protegida, hash SHA-256 y cualquier transferencia de custodia (a quién, cuándo y con qué motivo). El profesor solicita **explicar el procedimiento**, por lo que no se presenta un registro de custodia cumplimentado. Solo publicamos capturas de prueba revisadas, sin secretos ni datos personales reales.

### 3.3. Análisis del correo y el adjunto sospechosos

#### Análisis documental complementario: correo malicioso y archivo adjunto

Para cubrir esta actividad del enunciado **sin convertir el phishing en el vector de Nexora**, se investigó una campaña real publicada por CERT Polska el **09/05/2023**: «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor». Se trata de **investigación documental de una muestra publicada por terceros**, no de análisis forense directo de un correo `.eml` ni de ejecución de un archivo malicioso. Su referencia está en `fuentes/REFERENCIAS.md`.

| Elemento | Hallazgo verificable en el informe público | Interpretación |
|---|---|---|
| Correo | Solicita al destinatario un presupuesto en respuesta a una consulta adjunta | La supuesta petición comercial se utiliza como señuelo para abrir el documento |
| Remitente | CERT Polska indica que los mensajes se enviaban desde una **cuenta de correo comprometida** | Un remitente real o conocido no garantiza que el mensaje sea legítimo; no se dispone aquí de cabeceras completas para validar SPF/DKIM/DMARC |
| Adjunto | `Zapytanie_ofertowe_2023_0118806.doc`, documento Word identificado en los indicadores de la campaña | Archivo asociado al intento de infección; no se ha descargado ni ejecutado |
| SHA-256 | `d5c03af59492198d99889f5ec84f96129019ba933c5d8e3614866861c28ab4e6` | Huella **publicada por CERT Polska**, no calculada en nuestras máquinas |
| Ejecución | El documento explota **CVE-2017-0199** y recupera una carga HTA; la cadena termina desplegando PowerDash | El riesgo consiste en ejecución de código, persistencia y comunicación remota, de acuerdo con el análisis externo |
| Servidores | Servidores `5.63.152.179` (descarga) y `95.163.240.184` (C2) según la publicación | Indicadores históricos para contrastar con registros, no direcciones de nuestro laboratorio |

**Conclusión:** el correo intenta inducir la apertura de un documento que desencadena una cadena de ejecución maliciosa. La respuesta adecuada sería preservar el mensaje y sus cabeceras, aislar el adjunto sin abrirlo, comprobar su hash y buscar indicadores relacionados en los registros. En nuestro proyecto **no se manejó el adjunto original** ni hay evidencia de que Nexora recibiera ese mensaje. Si el profesor exige análisis directo de una muestra, este estudio documental sería insuficiente y haría falta una actividad adicional autorizada.

### 3.4. Análisis de las conexiones sospechosas

Se ha observado la sesión RDP entre Kali y Windows 11 mediante E03 y E05, y la enumeración de recursos SMB mediante E04. No existe todavía evidencia de exfiltración. Se comparan direcciones, puertos, hora y registros obtenidos para distinguir lo observado de lo hipotético.

Una conexión a TCP 3389 puede corresponder a RDP, y otra a TCP 445 puede corresponder a SMB; por sí solas no demuestran un compromiso. Para valorar una posible extracción se contrasta la captura con el registro del receptor y los archivos transferidos.

### 3.5. Cálculo y utilidad de SHA-256

SHA-256 genera un resumen de 256 bits que permite comparar el contenido de dos archivos. Si cambia un archivo, su hash será, con una probabilidad extremadamente alta, diferente. En análisis forense se utiliza para comprobar que una copia mantiene la misma información que el original.

**Comando utilizado en la prueba:**

```powershell
Get-FileHash -Path "\\NX-DC01\Publico\aviso.txt" -Algorithm SHA256 | Format-List
```

Se obtuvo un hash del archivo ficticio sin modificarlo. La captura E06 incluye el valor devuelto. El cálculo establece una referencia de comparación, pero no verifica por sí solo la integridad del archivo antes de esa medición.

### 3.6. Reconstrucción del incidente

Los hechos **observados** son la autenticación RDP, la enumeración de usuarios y recursos, la conexión TCP y el cálculo de hash, documentados en E02–E06. Una investigación real registraría su cronología con las horas de las fuentes correspondientes. No se atribuyen ejecuciones de tareas ni transferencias de archivos sin pruebas.


### 3.7. Capturas de investigación

#### E04 — Reconocimiento de cuentas y recursos compartidos

![E04. Enumeración de usuarios de dominio y recursos de NX-DC01](../evidencias/E04_reconocimiento_AD_SMB.png)

**Procedimiento:** desde la sesión RDP de `soporte.externo` en NX-WS01 se ejecutaron `net user /domain` y `net view \\NX-DC01`.

**Resultado e interpretación:** se enumeraron cuentas del dominio y los recursos `Clientes`, `Finanzas`, `NETLOGON`, `Proyectos`, `Publico` y `SYSVOL`. Es una prueba de **descubrimiento de información**: listar recursos no significa tener permiso para abrir todos sus archivos, como demuestra E01.

#### E06 — Cálculo de hash SHA-256

![E06. Cálculo SHA-256 del archivo aviso.txt](../evidencias/E06_hash_SHA256.png)

**Procedimiento:** desde PowerShell se ejecutó `Get-FileHash` con algoritmo `SHA256` sobre el archivo ficticio `\\NX-DC01\Publico\aviso.txt`.

**Resultado e interpretación:** se obtuvo una huella digital hexadecimal del contenido. Este valor puede compararse con un cálculo futuro para comprobar si el archivo sigue siendo idéntico. No acredita por sí solo que el archivo estuviese intacto antes de esta primera medición.

Las evidencias de acceso RDP (E02), evento de seguridad (E03) y conexión TCP (E05) se muestran en el [apartado 2](../02-deteccion-auditoria/informe.md#27-evidencias-del-laboratorio) para evitar repetir capturas.


---

## 4. Respuesta y recuperación

La respuesta ante el incidente tiene como objetivos detener el acceso no autorizado, proteger la información, eliminar los mecanismos utilizados por el atacante y restablecer los servicios de Nexora Solutions S.L.

### 4.1. Procedimiento de actuación

| Medida | Actuación | Comprobación |
|---|---|---|
| Aislamiento | Separar `NX-WS01` de las redes del laboratorio una vez preservada la información crítica, si la situación lo permite | El equipo deja de mantener conexiones no autorizadas |
| Bloqueo de conexiones | Restringir RDP y las comunicaciones no justificadas mediante reglas de acceso | El acceso desde Kali deja de estar permitido |
| Revocación de credenciales | Deshabilitar o cambiar las credenciales comprometidas y revisar sesiones y permisos | Las credenciales anteriores ya no permiten acceder |
| Eliminación de la amenaza | Retirar las tareas no autorizadas y corregir permisos inseguros | No se reproduce la actividad anómala |
| Recuperación | Restaurar los archivos ficticios desde copias fiables y comprobar los servicios de dominio y archivos | Los documentos recuperados conservan su contenido y los accesos legítimos funcionan |
| Prevención de recaídas | Mantener acceso remoto restringido, cuentas con permisos mínimos, actualizaciones y registros | La misma vía de acceso queda bloqueada o protegida |

El aislamiento debe priorizar detener la actividad dañina. La conservación de evidencias no justifica permitir que continúe un ataque activo.

### 4.2. Ciberresiliencia

| Principio | Aplicación al caso |
|---|---|
| **Anticipación** | Formación, contraseñas protegidas, control de RDP y copias de seguridad |
| **Resistencia** | Firewall, segmentación, antivirus, auditoría y permisos mínimos |
| **Recuperación** | Restauración de documentos y servicios desde un estado fiable |
| **Evolución** | Revisión de los errores que permitieron el ataque y mejora de las medidas de seguridad |

La vuelta a la actividad normal debe ser gradual: primero se verifica que el mecanismo de acceso no autorizado ha sido eliminado y después se restablecen las conexiones y servicios necesarios.

El [procedimiento detallado de respuesta](../04-respuesta-recuperacion/playbook-respuesta.md) recoge el orden de las actuaciones técnicas.


---

## 5. Notificación y organismos de respuesta

Cuando se produce un incidente de ciberseguridad, la empresa debe informar a los responsables internos, valorar si existe una violación de datos personales y determinar qué organismos pueden ayudar en su gestión.

### 5.1. Comunicación interna

El responsable de seguridad informa a dirección, al departamento de sistemas y, si puede haber datos personales afectados, al responsable de privacidad. La comunicación incluye una descripción de los hechos conocidos, sistemas implicados, medidas adoptadas y recomendaciones para los empleados.

El [modelo de comunicación interna](../05-notificacion-cert/comunicacion-interna.md) comunica la investigación de un posible acceso no autorizado sin afirmar que se hayan robado datos antes de comprobarlo.

### 5.2. ¿Cuándo se informa a la AEPD?

La Agencia Española de Protección de Datos (AEPD) es la autoridad de control competente para muchas empresas españolas. Según el artículo 33 del Reglamento General de Protección de Datos (RGPD), una violación de seguridad de datos personales debe notificarse a la autoridad competente sin dilación indebida y, cuando sea posible, dentro de las **72 horas desde que el responsable tiene constancia**, salvo que sea improbable que suponga un riesgo para los derechos y libertades de las personas.

Si la violación puede causar un **alto riesgo** para las personas afectadas, el artículo 34 establece la comunicación a los interesados sin dilación indebida, con las condiciones y excepciones previstas en la norma. La empresa debe documentar las brechas de datos personales y las decisiones adoptadas, incluso cuando no procede notificar a la autoridad.

En Nexora Solutions, el criterio dependería de si la intrusión hubiera afectado realmente a datos personales de clientes o empleados y del riesgo generado. **El laboratorio solo utiliza datos ficticios**, por lo que no constituye una brecha real que deba notificarse a la AEPD.

### 5.3. Organismos CERT/CSIRT

Un CERT o CSIRT es un equipo especializado en la prevención, el análisis y la coordinación de la respuesta ante incidentes de seguridad informática.

| Organismo | Función y utilidad para el caso |
|---|---|
| **INCIBE-CERT** | Ofrece servicios de respuesta e información sobre incidentes para ciudadanos y empresas privadas dentro de su ámbito de actuación. Es la referencia principal que Nexora Solutions podría consultar. |
| **CCN-CERT** | Equipo de respuesta vinculado al Centro Criptológico Nacional, con funciones especializadas en el ámbito público y otros sistemas de su competencia. Su papel dependería del contexto y de los servicios afectados. |

La coordinación externa se realiza cuando el alcance o la gravedad lo justifican y se comparte únicamente la información necesaria, evitando divulgar datos personales o evidencias sensibles sin protección.

### 5.4. Registro de las comunicaciones

Para cada comunicación se documenta quién informa, a quién, cuándo, qué hechos se conocen y qué decisión se adopta. Esta trazabilidad permite justificar la gestión del incidente y corregir posibles fallos de coordinación.


---

## 6. Simulación de una reunión de respuesta

La actividad representa una reunión del equipo de respuesta a incidentes de Nexora Solutions S.L. El ejercicio se desarrolla como una **simulación de mesa**: se asignan papeles a coordinación de seguridad, análisis técnico, administración de sistemas, dirección y privacidad, sin añadir equipos virtuales al laboratorio.

### Circunstancias y decisiones

| Situación planteada | Decisión justificada |
|---|---|
| Se descubre otro equipo infectado | Ampliar el alcance de la investigación, aislarlo y comparar sus indicadores con los del primer equipo. En el ejercicio, ese segundo equipo es hipotético. |
| Aparecen indicios de extracción de datos | Conservar los registros, comprobar qué archivos pudieron transferirse y valorar las obligaciones relativas a datos personales. |
| El atacante conserva acceso | Mantener la contención, revisar las cuentas y eliminar el mecanismo de persistencia antes de recuperar los servicios. |
| Dirección pide recuperación inmediata | Priorizar los servicios esenciales, pero restaurarlos solo cuando sea razonable confiar en que no volverán a comprometerse. |

Las decisiones se apoyan en los principios de contención, preservación de evidencias y recuperación segura. La presión por recuperar servicios no debe conducir a restablecer una conexión insegura.

El [guion de la simulación](../06-simulacion/guion-reunion.md) recoge las intervenciones de los participantes y la justificación de sus decisiones.


---

## Conclusiones

1. Las seis evidencias técnicas E01–E06 permiten demostrar una conexión RDP con una cuenta de soporte simulada, el evento de autenticación correspondiente, la enumeración de usuarios y recursos, el resultado de permisos SMB y la obtención de un hash SHA-256.
2. **No hay prueba de acceso a `Clientes`** para `soporte.externo`: el recurso devolvió «Acceso denegado». Tampoco hay prueba de exfiltración, persistencia, escalada de privilegios o cifrado.
3. La correlación entre registros de inicio de sesión, conexiones de red e identidad del usuario ofrece más contexto que observar un único dato aislado.
4. La propuesta de contención consiste en aislar el equipo, revocar credenciales, restringir RDP, verificar posibles mecanismos no autorizados y restaurar desde copias fiables. **No se afirma que esta respuesta se ejecutara en las máquinas virtuales**.
5. En una empresa real sería necesario documentar el alcance, valorar riesgos para los afectados, comunicar internamente, evaluar el RGPD y recurrir a un CERT/CSIRT competente si procede.
6. El análisis de PowerDash es **documental e independiente del incidente de Nexora**. Los indicadores que cita son históricos y no se deben atribuir a las máquinas del laboratorio.

## Anexos

Los anexos se incluyen íntegramente aquí para facilitar la lectura y la exportación del documento. También se mantienen en archivos Markdown separados dentro del repositorio para su edición.



---

## Anexo A. Ficha de incidente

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

### Valoración inicial

En un incidente empresarial real, el uso indebido de credenciales podría justificar una **valoración inicial alta**. En este laboratorio, la actividad confirmada se limita a un acceso RDP autorizado para la simulación, reconocimiento y comprobaciones SMB. No se ha acreditado ninguna fuga de datos.

### Medidas de actuación

Se establece el aislamiento del equipo afectado, la revisión y revocación de credenciales comprometidas, la comprobación de tareas programadas, la corrección de permisos sobre recursos compartidos y la restauración de archivos de prueba. La investigación preserva los registros necesarios para reconstruir la secuencia del incidente.


---

## Anexo B. Cartel de concienciación

**Nexora Solutions S.L. — Prevención del phishing**

### Señales de alerta

- **Urgencia falsa:** «Tu cuenta se bloqueará en diez minutos».
- **Remitente sospechoso:** el nombre parece conocido, pero la dirección no coincide.
- **Enlace extraño:** solicita iniciar sesión en una página desconocida.
- **Archivo inesperado:** pide instalar software, habilitar macros o facilitar credenciales.
- **Solicitud MFA no iniciada por ti:** pide aprobar un acceso que no reconoces.

### Qué debes hacer

1. **Verifica** el remitente y la dirección completa del enlace.
2. **Confirma** las peticiones por un canal de contacto conocido.
3. **No compartas** contraseñas ni códigos de verificación.
4. **Comunica** el mensaje sospechoso al departamento de informática.

**Si ya has abierto el enlace o facilitado información:** deja de interactuar con el mensaje, informa inmediatamente y conserva el correo para que pueda investigarse.


---

## Anexo C. Guía de buenas prácticas

**Nexora Solutions S.L. — Para todos los empleados**

### Protege tu cuenta

- No compartas contraseñas ni códigos de verificación.
- Utiliza contraseñas diferentes y activa la autenticación multifactor (MFA).
- Si recibes una solicitud de inicio de sesión que no reconoces, recházala e informa a informática.

### Cuida tu ordenador

- Bloquea la pantalla cuando te ausentes (`Windows + L`).
- Instala las actualizaciones indicadas por informática.
- No desactives el antivirus ni el firewall.
- No instales programas o conectes dispositivos USB desconocidos.

### Trabaja con los archivos de forma segura

- Consulta solo las carpetas que necesitas para trabajar.
- No envíes documentos de clientes a correos personales.
- Revisa a quién envías un documento antes de compartirlo.
- Utiliza únicamente las herramientas de acceso remoto autorizadas.

### Reconoce mensajes sospechosos

Desconfía de correos que pidan contraseñas, indiquen una urgencia inesperada, incluyan enlaces extraños o soliciten abrir archivos que no esperabas. Comprueba el remitente y verifica la petición por otro canal conocido.

### ¿Qué hago si creo que ha ocurrido un incidente?

1. Deja de utilizar el archivo o enlace sospechoso.
2. Comunícalo cuanto antes al departamento de informática por el canal interno establecido.
3. Indica qué ha ocurrido, a qué hora y en qué equipo.
4. No borres mensajes, registros ni archivos relacionados: pueden servir como pruebas.
5. Sigue las instrucciones de informática para aislar o recuperar el equipo.

**Recuerda:** protege tus credenciales, accede solo a la información que necesitas y avisa rápidamente si observas algo extraño.


---

## Anexo D. Procedimiento detallado de respuesta

### 4.1. Activación

Activar al detectar acceso RDP anómalo, tarea no autorizada, actividad SMB extraña u otros indicadores con impacto significativo. Registrar evento, alcance, persona que decide y hora.

### 4.2. Contención inicial

1. Conservar la información volátil razonablemente disponible (conexiones, procesos, usuarios conectados), priorizando detener daño activo si es necesario.
2. Aislar `NX-WS01` de `INT-EXT` e `INT-CORP` en VirtualBox **después de registrar el estado previo**, si la situación lo permite.
3. Confirmar desde Kali que RDP ya no funciona y desde el servidor que el equipo cliente no mantiene acceso SMB.
4. Deshabilitar/revocar la cuenta de acceso remoto simulada, invalidar sesiones y exigir credenciales nuevas.
5. Aplicar reglas de firewall y restricciones de origen. Un cambio en la IP del atacante no equivale a erradicar persistencia.

### 4.3. Erradicación

- Revisar tareas programadas, procesos, servicios, permisos y credenciales.
- Si se detecta una tarea o mecanismo de persistencia no autorizado, conservar primero los indicios relevantes y retirarlo de forma controlada. **No se ha demostrado persistencia en E01–E06.**
- Corregir permisos de mantenimiento o de recursos SMB **si se confirma que son excesivos**. E01 demuestra que el acceso a `Clientes` ya estaba denegado para `soporte.externo`.
- Reducir exposición RDP y planificar acceso remoto mediante controles adecuados (MFA, bastión o VPN empresarial si corresponde).
- Cuando no pueda garantizarse limpieza, reinstalar o restaurar desde una base validada.

### 4.4. Recuperación

- Recuperar los documentos ficticios desde una copia protegida previa, no desde archivos de origen incierto.
- Verificar hashes o contenido esperado, disponibilidad de SMB, autenticación de AD y servicios básicos.
- Devolver de manera gradual la conectividad al equipo; vigilar nuevos eventos anómalos.
- Repetir prueba de acceso inicial y comprobar que ya no se permite; revisar que cuentas legítimas sí funcionan.

### 4.5. Ciberresiliencia

| Principio | Acción del proyecto |
|---|---|
| Anticipación | Mapa de riesgos, formación, auditoría y copias verificadas |
| Resistencia | Mínimo privilegio, segmentación, Defender, logs y restricciones de acceso |
| Recuperación | Playbook, aislamiento, copias limpias, restauración y verificación |
| Evolución | Post-mortem, mejoras, nuevos controles y simulacros |

### 4.6. Condiciones de cierre

No declarar un incidente real resuelto hasta confirmar: ausencia de acceso RDP indebido, retirada de posibles mecanismos de persistencia **si existen**, corrección de permisos **si procede**, recuperación validada, seguimiento de eventos y lecciones aprendidas. **Estas comprobaciones son parte del plan de respuesta, no acciones acreditadas como ejecutadas en el laboratorio.**


---

## Anexo E. Comunicación interna

> **Simulación académica. No enviar como comunicado real.** Los hechos y el estado se actualizarán cuando exista evidencia del laboratorio.

**Asunto:** Aviso interno de seguridad — investigación de accesos no autorizados

Estimado equipo:

El departamento de informática está investigando indicios de acceso no autorizado a un puesto de soporte y a determinados recursos internos. Por el momento se está verificando el alcance; no puede afirmarse que se hayan comprometido datos personales hasta completar la investigación.

Se están aplicando medidas de contención y revisión de credenciales. Hasta nuevo aviso, no utilicéis accesos remotos no autorizados, no abráis archivos sospechosos y comunicad a soporte cualquier aviso inesperado de inicio de sesión, solicitud MFA o comportamiento anómalo del equipo.

No borréis mensajes ni alteréis el equipo si sospecháis que puede contener evidencias. Las indicaciones de recuperación y la normalización de los servicios se comunicarán por los canales habituales.

**Coordinación del incidente — Nexora Solutions S.L. (empresa ficticia)**

### Criterios de revisión antes de publicar

- Confirmar qué equipos están afectados con datos verificables.
- No atribuir el ataque a personas sin evidencias.
- Revisar con el responsable de privacidad la información comunicable.
- Establecer un único canal de contacto para dudas y avisos.


---

## Anexo F. Evaluación de brecha de datos

**Ejercicio de análisis jurídico hipotético**, no notificación real a la AEPD. El laboratorio utiliza exclusivamente datos inventados.

### Preguntas a documentar

| Pregunta | Información que se necesita | Estado |
|---|---|---|
| ¿Existió una violación de seguridad de datos personales? | Categorías de datos, acceso, pérdida, alteración o divulgación | **No en el laboratorio:** solo existen datos ficticios y E01 registra acceso denegado a `Clientes` |
| ¿Cuándo se tuvo constancia? | Momento de conocimiento razonable de la posible brecha | No existe constatación de una brecha real; 29/11/2026 14:08:52 es la hora del evento RDP simulado, **no** el momento de conocimiento de una fuga |
| ¿Qué interesados y datos podrían verse afectados? | Clientes y empleados; categorías, volumen y sensibilidad | En un supuesto real, se identificarían los afectados, pero en las pruebas no se ha constatado divulgación de datos personales |
| ¿Qué riesgos se derivan? | Fraude, suplantación y perjuicios posibles | En una fuga real dependerían del tipo de datos y su exposición; no cabe asignar un riesgo real a los datos inventados |
| ¿Es notificable a la AEPD? | Probabilidad de riesgo para derechos y libertades | **No por esta simulación**; en un incidente real se aplicaría el criterio del artículo 33 RGPD según el riesgo acreditado |
| ¿Es necesario informar a interesados? | Alto riesgo y excepciones del artículo 34 RGPD | **No por esta simulación**; en el supuesto real dependería de la evaluación de alto riesgo |
| ¿Qué medidas se adoptaron? | Contención, recuperación y mitigación | Existe un plan documentado en el apartado 4; no se presenta como ejecutado en las pruebas E01–E06 |

### Criterios jurídicos aplicables

El artículo 33 del RGPD exige notificar a la autoridad de control una violación de datos personales, sin dilación indebida y cuando sea posible dentro de 72 horas desde su conocimiento, salvo que sea improbable que constituya un riesgo para derechos y libertades. El artículo 34 regula la comunicación al interesado cuando sea probable un alto riesgo, con condiciones y excepciones. Todas las brechas de datos personales deben documentarse conforme al artículo 33.5.


---

## Anexo G. Guion de la reunión

**Empresa:** Nexora Solutions S.L.  
**Incidente:** INC-2026-001  
**Modalidad:** simulación académica de mesa con roles asignados.

### Participantes

- **Coordinación de seguridad:** dirige la respuesta y establece prioridades.
- **Analista de seguridad:** explica los indicadores y los límites de las pruebas.
- **Administración de sistemas:** propone las acciones técnicas de contención y recuperación.
- **Dirección:** representa las necesidades de continuidad del negocio.
- **Responsable de privacidad:** valora las consecuencias para los datos personales.

### Desarrollo de la reunión

**Coordinación:** «Se ha comunicado un acceso no autorizado por RDP a una estación de soporte. Necesitamos delimitar el alcance y evitar que continúe la actividad».

**Analista:** «Hemos confirmado una sesión RDP, consultas de recursos y una conexión TCP. La existencia de tareas programadas maliciosas o una extracción de archivos es únicamente una hipótesis que aún requeriría pruebas».

#### Situación 1. Aparece otro equipo infectado

**Administración de sistemas:** «Propongo aislar el segundo equipo, revisar si comparte credenciales con el primero y comparar los registros de ambos».

**Coordinación:** «Se amplía el alcance de la investigación y se comprueba si el incidente afecta a más usuarios. El segundo equipo es una hipótesis de la reunión, no una cuarta máquina del laboratorio».

#### Situación 2. Posible extracción de datos

**Analista:** «Detectamos señales de una transferencia. Comprobaremos el origen, el destino y qué documentos se han transmitido».

**Privacidad:** «Si hubiera datos personales reales comprometidos, evaluaríamos el riesgo y la posible obligación de informar a la AEPD y a las personas afectadas».

#### Situación 3. El atacante mantiene acceso

**Administración de sistemas:** «Antes de reabrir la conectividad, hay que identificar y eliminar la persistencia y revocar las credenciales utilizadas».

**Coordinación:** «El equipo permanecerá aislado mientras no podamos confirmar que el acceso indebido ha sido eliminado».

#### Situación 4. Dirección solicita recuperar inmediatamente los servicios

**Dirección:** «Es importante recuperar el servicio cuanto antes. ¿Qué se puede restablecer con seguridad?».

**Coordinación:** «Primero recuperaremos los servicios esenciales desde un estado fiable. No reincorporaremos equipos comprometidos por acelerar la vuelta a la actividad».

### Acuerdos de la simulación

| Acuerdo | Responsable | Justificación |
|---|---|---|
| Contener los equipos afectados | Sistemas y coordinación | Evitar que la intrusión se extienda |
| Preservar y contrastar evidencias | Analista | Determinar el alcance real |
| Revocar accesos no autorizados | Sistemas | Impedir nuevos inicios de sesión |
| Valorar consecuencias sobre datos personales | Privacidad | Cumplir las obligaciones de protección de datos |
| Restablecer los servicios de forma gradual | Dirección y sistemas | Recuperar actividad sin reintroducir la amenaza |


---

## Fuentes y referencias

- [Enunciado y temario docente: clases de ciberseguridad (03/11/2026)](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-03.md).
- [CERT Polska (09/05/2023): «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor»](https://cert.pl/en/posts/2023/05/powerdash-malspam/). Fuente de la investigación OSINT y del correo/archivo malicioso **externos** al laboratorio.
- [Reglamento (UE) 2016/679, RGPD, artículos 33 y 34](https://eur-lex.europa.eu/eli/reg/2016/679/oj).
- [INCIBE-CERT](https://www.incibe.es/incibe-cert) y [CCN-CERT](https://www.ccn-cert.cni.es/).
- Referencias detalladas por apartados: [`fuentes/REFERENCIAS.md`](../fuentes/REFERENCIAS.md); consulta documental: [`fuentes/registro-consultas.md`](../fuentes/registro-consultas.md).

**Limitación de alcance:** no se ha examinado directamente la muestra de correo malicioso y no se ha ejecutado la respuesta/recuperación. La evaluación de si las actividades documentales sustituyen la práctica literal corresponde al profesor.
