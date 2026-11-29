# Operación Brecha Interna

**Informe técnico · Gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. (40 empleados)  
**Fecha:** 29/11/2026  
**Autor:** _completar antes de entregar_

> **Alcance:** práctica aislada basada en un caso adaptado de acceso RDP; las evidencias E01–E06 no demuestran malware, exfiltración, persistencia ni escalada. La investigación de phishing se basa en una fuente pública independiente. Las medidas de contención y recuperación están propuestas, no ejecutadas.

## Índice

1. Prevención y concienciación
2. Detección y auditoría
3. Investigación y análisis
4. Respuesta y recuperación
5. Notificación y CERT/CSIRT
6. Simulación
7. Conclusiones
8. Anexos: ficha, cartel, guía, comunicación y reunión
9. Fuentes consultadas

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

### 1.5. Utilidad de los mecanismos criptográficos

| Concepto | Utilidad en la empresa |
|---|---|
| **Cifrado simétrico** | Protege archivos mediante una misma clave secreta para cifrar y descifrar. |
| **Cifrado asimétrico** | Permite proteger información mediante un par de claves, pública y privada. |
| **Función hash** | Genera una huella digital que ayuda a comprobar si un archivo ha cambiado. |
| **Certificado digital** | Vincula una identidad con una clave pública y permite comprobarla. |
| **Firma electrónica** | Permite firmar documentos; una firma digital criptográfica también permite verificar su integridad. |
| **PKI** | Es la infraestructura utilizada para emitir, administrar y revocar certificados digitales. |
| **Diffie-Hellman** | Permite acordar un secreto compartido utilizado para establecer claves de comunicación segura; requiere autenticación para evitar suplantaciones. |

---

## 2. Detección y auditoría

El incidente simulado parte del uso no autorizado de una cuenta de soporte por RDP. Su investigación revisa sesiones de Windows, recursos SMB y conexiones de red; la ejecución de tareas no autorizadas solo es una hipótesis del escenario.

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

`KALI-ATTACK` representa el **origen controlado del acceso RDP**, no otro equipo comprometido de Nexora. **No se ha demostrado recepción o extracción de archivos hacia Kali**. Consultar una carpeta SMB tampoco demuestra que el controlador de dominio haya sido comprometido.

### 2.3. Herramientas de detección y monitorización

| Herramienta | Aplicación al incidente |
|---|---|
| Visor de eventos y PowerShell | Consultar los accesos RDP y registros de Windows; se utilizó `Get-WinEvent` en E03. |
| Microsoft Defender | Revisar posibles alertas de malware y su historial de protección. |
| Firewall de Windows | Examinar accesos RDP permitidos o bloqueados y los registros si estaban habilitados. |
| Wireshark o tcpdump | Analizar el tráfico de red y verificar IP, puertos y tiempos. |

Defender, los registros del firewall y las capturas de tráfico se proponen como fuentes de investigación; **no se presentan como pruebas ejecutadas**.

### 2.4. Registros que se deben analizar

| Fuente | Registro | Utilidad |
|---|---|---|
| Seguridad de Windows | Evento **4624**, tipo 10 | Inicio de sesión RDP; se acreditó en E03. |
| Seguridad de Windows | Evento **4625** | Intentos fallidos, si existieran. |
| Auditoría del servidor | Eventos **5140 y 5145**, si está habilitada | Accesos y comprobaciones sobre recursos SMB. |
| Microsoft Defender | Historial de protección | Alertas del antivirus, si se produjeron. |
| Firewall y red | Registros del firewall, captura de paquetes y conexión E05 | IP de origen y destino, puerto y estado de la comunicación. |

En E05 se documentó una conexión RDP TCP 3389 desde `172.16.50.10` hasta `172.16.50.20`. No demuestra una transferencia de documentos ni una infección. La ausencia de registros solo es interpretable después de comprobar que su auditoría estaba habilitada.

### 2.5. Investigación OSINT de direcciones IP y dominios

OSINT consiste en consultar información de fuentes abiertas para obtener contexto sobre una dirección IP o un dominio sospechoso. En una investigación pueden emplearse consultas DNS, WHOIS/RDAP y servicios de reputación como VirusTotal o AbuseIPDB, sin contactar con infraestructuras potencialmente maliciosas.

En este laboratorio, `172.16.50.10`, `172.16.50.20` y `10.20.30.10` son **direcciones privadas de prueba**, por lo que no tienen una reputación pública útil como indicadores de un atacante real. Su análisis corresponde a las capturas de red y a los registros internos.

#### Consulta OSINT complementaria (29/11/2026)

Se consultó **de forma pasiva** el informe público de CERT Polska «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor» (09/05/2023). Este caso **no está relacionado con Nexora**: se utiliza exclusivamente para cumplir la actividad académica de investigación de indicadores públicos. La fuente y su enlace se registran en [fuentes consultadas](../fuentes/REFERENCIAS.md).

| Indicador público | Resultado de la consulta en la fuente | Valoración |
|---|---|---|
| `5.63.152.179` | CERT Polska lo incluyó como servidor desde el que se distribuían componentes maliciosos de PowerDash | **Indicador histórico** relacionado con una campaña de 2023; no se ha verificado que conserve ese uso hoy |
| `95.163.240.184` | Identificado en el informe como servidor de mando y control (C2) | Indicador histórico de infraestructura C2 de esa campaña; no supone una conexión observada desde Nexora |
| Puerto `8000` y ruta `/dash/post_data/` del segundo host | Descritos como punto de registro de equipos infectados en 2023 | Dato contextual del informe, **no** una URL consultada activamente |
| `track.adform.net` | CERT Polska encontró este dominio de seguimiento dentro de una URL del documento malicioso que redirigía al servidor `5.63.152.179` | **Dominio legítimo de Adform**, utilizado en aquella campaña como intermediario de redirección; no se atribuye carácter malicioso al servicio ni relación con Nexora |

**Método:** búsqueda de la fuente abierta, lectura de su apartado de indicadores de compromiso y contraste de la función de cada IP con la descripción técnica. No se visitaron esas IP ni se descargó código malicioso. La reputación y titularidad actuales de las direcciones quedan **sin verificar**; una atribución histórica no basta para considerar hostil a su propietario actual.

**Contraste del dominio:** la publicación de CERT Polska recoge `track.adform.net` en una URL de redirección que terminaba en `5.63.152.179`. La [documentación oficial de Adform](https://www.adformhelp.com/hc/en-us/articles/9740578281873-Learn-About-Site-Tracking-Privacy-Information) confirma que `track.adform.net` es su dominio de seguimiento para EMEA. La señal sospechosa es **la redirección concreta hacia un servidor implicado en la campaña**, no la mera existencia del dominio legítimo. La consulta ha sido pasiva y documental: no se ha visitado la URL, efectuado un análisis DNS/RDAP propio ni comprobado la situación actual de las IP.

No se ha identificado ningún **dominio sospechoso en Nexora** en las capturas E01–E06. Por tanto, los indicadores públicos anteriores son históricos y ajenos al laboratorio; si apareciera uno propio se contrastaría con DNS, RDAP/WHOIS y registros internos.

### 2.6. Registro del incidente

La clasificación, los activos relacionados y la gravedad inicial se recogen en la ficha de incidente INC-2026-001 (anexo A). La identificación de cuentas, máquinas y comunicaciones sirve para decidir qué evidencias investigar y qué medidas de contención aplicar.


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

Se recopilarían registros y archivos sin alterar los originales y se analizarían copias. Para cada evidencia se documentarían **identificador, equipo de origen, fecha y hora, responsable, método de obtención, ubicación protegida y hash SHA-256**. En cada transferencia se anotarían persona que entrega y recibe, momento y motivo, y se comprobaría nuevamente el hash. Aquí se **explica** la cadena de custodia; no se afirma que se haya implantado formalmente ni se añade un registro innecesario.

### 3.3. Análisis del correo y el adjunto sospechosos

Para cubrir esta actividad del enunciado **sin convertir el phishing en el vector de Nexora**, se investigó una campaña real publicada por CERT Polska el **09/05/2023**: «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor». Se trata de **investigación documental de una muestra publicada por terceros**, no de análisis forense directo de un correo `.eml` ni de ejecución de un archivo malicioso. Su referencia está en [fuentes consultadas](../fuentes/REFERENCIAS.md).

| Elemento | Hallazgo verificable en el informe público | Interpretación |
|---|---|---|
| Correo | Solicita al destinatario un presupuesto en respuesta a una consulta adjunta | La supuesta petición comercial se utiliza como señuelo para abrir el documento |
| Remitente | CERT Polska indica que los mensajes se enviaban desde una **cuenta de correo comprometida** | Un remitente real o conocido no garantiza que el mensaje sea legítimo; no se dispone aquí de cabeceras completas para validar SPF/DKIM/DMARC |
| Adjunto | `Zapytanie_ofertowe_2023_0118806.doc`, documento Word identificado en los indicadores de la campaña | Archivo asociado al intento de infección; no se ha descargado ni ejecutado |
| SHA-256 | `d5c03af59492198d99889f5ec84f96129019ba933c5d8e3614866861c28ab4e6` | Huella **publicada por CERT Polska**, no calculada en nuestras máquinas |
| Ejecución descrita | CERT Polska explica que el documento explota **CVE-2017-0199**, descarga una carga HTA y llega a PowerDash | El análisis externo identifica capacidad de ejecución, persistencia y comunicación remota; **no se reprodujo en Nexora** |
| Servidores | Servidores `5.63.152.179` (descarga) y `95.163.240.184` (C2) según la publicación | Indicadores históricos para contrastar con registros, no direcciones de nuestro laboratorio |
| Enlace del documento | `track.adform.net`, empleado para redirigir hacia `5.63.152.179` según CERT Polska | El servicio de seguimiento es legítimo; el riesgo radica en la redirección maliciosa documentada. No se ha abierto el enlace ni investigado un correo recibido en Nexora. |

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

### 3.6. Capturas de investigación

#### E04 — Reconocimiento de cuentas y recursos compartidos

![E04. Enumeración de usuarios de dominio y recursos de NX-DC01](../evidencias/E04_reconocimiento_AD_SMB.png)

**Procedimiento:** desde la sesión RDP de `soporte.externo` en NX-WS01 se ejecutaron `net user /domain` y `net view \\NX-DC01`.

**Resultado e interpretación:** se enumeraron cuentas del dominio y los recursos `Clientes`, `Finanzas`, `NETLOGON`, `Proyectos`, `Publico` y `SYSVOL`. Es una prueba de **descubrimiento de información**: listar recursos no significa tener permiso para abrir todos sus archivos, como demuestra E01.

#### E06 — Cálculo de hash SHA-256

![E06. Cálculo SHA-256 del archivo aviso.txt](../evidencias/E06_hash_SHA256.png)

**Procedimiento:** desde PowerShell se ejecutó `Get-FileHash` con algoritmo `SHA256` sobre el archivo ficticio `\\NX-DC01\Publico\aviso.txt`.

**Resultado e interpretación:** se obtuvo una huella digital hexadecimal del contenido. Este valor puede compararse con un cálculo futuro para comprobar si el archivo sigue siendo idéntico. No acredita por sí solo que el archivo estuviese intacto antes de esta primera medición.

Las evidencias RDP (E02, E03 y E05) aparecen en el apartado 2 para evitar repetir capturas.

---

## 4. Respuesta y recuperación

La respuesta ante el incidente tiene como objetivos detener el acceso no autorizado, proteger la información, eliminar los mecanismos utilizados por el atacante y restablecer los servicios de Nexora Solutions S.L.

### 4.1. Procedimiento de actuación

Las medidas siguientes son un **plan propuesto**, no tareas ejecutadas durante E01–E06.

| Fase exigida | Actuación y verificación |
|---|---|
| **Aislamiento** | Registrar los datos volátiles disponibles y aislar `NX-WS01` de las redes del laboratorio si se confirma actividad dañina; comprobar que cesan las conexiones no autorizadas. |
| **Bloqueo de conexiones** | Restringir RDP y las comunicaciones no justificadas en firewall y reglas de acceso; verificar que el origen sospechoso no conecta. |
| **Revocación de credenciales** | Deshabilitar o restablecer la cuenta comprometida, invalidar sesiones y revisar privilegios; comprobar que las credenciales anteriores ya no funcionan. |
| **Eliminación de la amenaza** | Revisar procesos, servicios y tareas programadas; eliminar mecanismos maliciosos **solo si se identifican**. Corregir permisos excesivos **solo si se confirman**; E01 mostró denegación correcta a `Clientes`. |
| **Recuperación** | Restaurar desde copia fiable si se encuentran archivos alterados, comprobar AD y SMB y reincorporar el equipo gradualmente. |
| **Prevención de nuevos incidentes** | Exigir acceso remoto controlado, MFA donde proceda, mínimo privilegio, actualizaciones, copias y seguimiento de registros. |

**Criterio de cierre:** permitir el servicio normal únicamente tras verificar que cesó el acceso indebido, que la causa se corrigió y que el acceso legítimo continúa funcionando. Ante un ataque activo, detener el daño tiene prioridad frente a conservar toda la información volátil.

### 4.2. Ciberresiliencia

| Principio | Aplicación al caso |
|---|---|
| **Anticipación** | Formación, contraseñas protegidas, control de RDP y copias de seguridad |
| **Resistencia** | Firewall, segmentación, antivirus, auditoría y permisos mínimos |
| **Recuperación** | Restauración de documentos y servicios desde un estado fiable |
| **Evolución** | Revisión de los errores que permitieron el ataque y mejora de las medidas de seguridad |

La vuelta a la actividad normal debe ser gradual: primero se verifica que el mecanismo de acceso no autorizado ha sido eliminado y después se restablecen las conexiones y servicios necesarios.

---

## 5. Notificación y organismos de respuesta

Cuando se produce un incidente de ciberseguridad, la empresa debe informar a los responsables internos, valorar si existe una violación de datos personales y determinar qué organismos pueden ayudar en su gestión.

### 5.1. Comunicación interna

El responsable de seguridad informa a dirección, al departamento de sistemas y, si puede haber datos personales afectados, al responsable de privacidad. La comunicación incluye una descripción de los hechos conocidos, sistemas implicados, medidas adoptadas y recomendaciones para los empleados.

El modelo de comunicación interna (anexo D) comunica la investigación de un posible acceso no autorizado sin afirmar que se hayan robado datos antes de comprobarlo.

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

El guion de la simulación (anexo E) recoge las intervenciones de los participantes y la justificación de sus decisiones.

---

## Conclusiones

Las pruebas acreditan acceso RDP a `NX-WS01` con `soporte.externo` (E02), su evento de seguridad (E03), una conexión TCP (E05), enumeración de cuentas y recursos SMB (E04), control de permisos (E01) y cálculo del hash SHA-256 (E06). En la comprobación realizada, `Clientes` denegó el acceso a la cuenta de soporte. **No se ha acreditado una fuga de datos ni una infección real.**

La respuesta propuesta incluye aislamiento, bloqueo de conexiones, revocación de credenciales, investigación de persistencia, recuperación fiable y refuerzo de controles. El análisis de una campaña pública de CERT Polska sirve para practicar OSINT y examinar un señuelo de correo malicioso, pero **no pertenece al incidente de Nexora**.

El ejercicio muestra la necesidad de distinguir evidencia comprobada de hipótesis y de no declarar un incidente resuelto hasta ejecutar y verificar las medidas de respuesta. La adaptación del caso RDP y el análisis documental de correo están sujetos a la aceptación del docente.

---

## Anexos exigidos

### Anexo A. Ficha de registro del incidente

### Ficha de registro del incidente — INC-2026-001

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

#### Valoración inicial

En un incidente empresarial real, el uso indebido de credenciales podría justificar una **valoración inicial alta**. En este laboratorio, la actividad confirmada se limita a un acceso RDP autorizado para la simulación, reconocimiento y comprobaciones SMB. No se ha acreditado ninguna fuga de datos.

#### Medidas de actuación

Se **propone** aislar el equipo afectado, revocar credenciales, revisar posibles tareas no autorizadas y recuperar desde copia fiable únicamente si se detectan alteraciones. Se conservarían los registros relevantes. **Estas medidas no se han ejecutado durante la simulación E01–E06.**


### Anexo B. Cartel de phishing

### ¡ALTO! ANTES DE HACER CLIC

**Nexora Solutions S.L. — Prevención del phishing**

#### Señales de alerta

- **Urgencia falsa:** «Tu cuenta se bloqueará en diez minutos».
- **Remitente sospechoso:** el nombre parece conocido, pero la dirección no coincide.
- **Enlace extraño:** solicita iniciar sesión en una página desconocida.
- **Archivo inesperado:** pide instalar software, habilitar macros o facilitar credenciales.
- **Solicitud MFA no iniciada por ti:** pide aprobar un acceso que no reconoces.

#### Qué debes hacer

1. **Verifica** el remitente y la dirección completa del enlace.
2. **Confirma** las peticiones por un canal de contacto conocido.
3. **No compartas** contraseñas ni códigos de verificación.
4. **Comunica** el mensaje sospechoso al departamento de informática.

**Si ya has abierto el enlace o facilitado información:** deja de interactuar con el mensaje, informa inmediatamente y conserva el correo para que pueda investigarse.


### Anexo C. Guía de buenas prácticas

### Guía de buenas prácticas de ciberseguridad

**Nexora Solutions S.L. — Para todos los empleados**

#### Protege tu cuenta

- No compartas contraseñas ni códigos de verificación.
- Utiliza contraseñas diferentes y activa la autenticación multifactor (MFA).
- Si recibes una solicitud de inicio de sesión que no reconoces, recházala e informa a informática.

#### Cuida tu ordenador

- Bloquea la pantalla cuando te ausentes (`Windows + L`).
- Instala las actualizaciones indicadas por informática.
- No desactives el antivirus ni el firewall.
- No instales programas o conectes dispositivos USB desconocidos.

#### Trabaja con los archivos de forma segura

- Consulta solo las carpetas que necesitas para trabajar.
- No envíes documentos de clientes a correos personales.
- Revisa a quién envías un documento antes de compartirlo.
- Utiliza únicamente las herramientas de acceso remoto autorizadas.

#### Reconoce mensajes sospechosos

Desconfía de correos que pidan contraseñas, indiquen una urgencia inesperada, incluyan enlaces extraños o soliciten abrir archivos que no esperabas. Comprueba el remitente y verifica la petición por otro canal conocido.

#### ¿Qué hago si creo que ha ocurrido un incidente?

1. Deja de utilizar el archivo o enlace sospechoso.
2. Comunícalo cuanto antes al departamento de informática por el canal interno establecido.
3. Indica qué ha ocurrido, a qué hora y en qué equipo.
4. No borres mensajes, registros ni archivos relacionados: pueden servir como pruebas.
5. Sigue las instrucciones de informática para aislar o recuperar el equipo.

**Recuerda:** protege tus credenciales, accede solo a la información que necesitas y avisa rápidamente si observas algo extraño.


### Anexo D. Modelo de comunicación interna

### Modelo de comunicación interna durante el incidente

> **Simulación académica. No enviar como comunicado real.** Los hechos y el estado se actualizarán cuando exista evidencia del laboratorio.

**Asunto:** Aviso interno de seguridad — investigación de accesos no autorizados

Estimado equipo:

El departamento de informática está investigando indicios de acceso no autorizado a un puesto de soporte y a determinados recursos internos. Por el momento se está verificando el alcance; no puede afirmarse que se hayan comprometido datos personales hasta completar la investigación.

Se preparan medidas de contención y revisión de credenciales, que se confirmarán cuando se ejecuten. Hasta nuevo aviso, no utilicéis accesos remotos no autorizados, no abráis archivos sospechosos y comunicad a soporte cualquier aviso inesperado de inicio de sesión, solicitud MFA o comportamiento anómalo del equipo.

No borréis mensajes ni alteréis el equipo si sospecháis que puede contener evidencias. Las indicaciones de recuperación y la normalización de los servicios se comunicarán por los canales habituales.

**Coordinación del incidente — Nexora Solutions S.L. (empresa ficticia)**


### Anexo E. Guion de la reunión simulada

### Reunión simulada del equipo de respuesta

**Empresa:** Nexora Solutions S.L.  
**Incidente:** INC-2026-001  
**Modalidad:** simulación académica de mesa con roles asignados.

#### Participantes

- **Coordinación de seguridad:** dirige la respuesta y establece prioridades.
- **Analista de seguridad:** explica los indicadores y los límites de las pruebas.
- **Administración de sistemas:** propone las acciones técnicas de contención y recuperación.
- **Dirección:** representa las necesidades de continuidad del negocio.
- **Responsable de privacidad:** valora las consecuencias para los datos personales.

#### Desarrollo de la reunión

**Coordinación:** «Se ha comunicado un acceso no autorizado por RDP a una estación de soporte. Necesitamos delimitar el alcance y evitar que continúe la actividad».

**Analista:** «Hemos confirmado una sesión RDP, consultas de recursos y una conexión TCP. La existencia de tareas programadas maliciosas o una extracción de archivos es únicamente una hipótesis que aún requeriría pruebas».

##### Situación 1. Aparece otro equipo infectado

**Administración de sistemas:** «Propongo aislar el segundo equipo, revisar si comparte credenciales con el primero y comparar los registros de ambos».

**Coordinación:** «Se amplía el alcance de la investigación y se comprueba si el incidente afecta a más usuarios. El segundo equipo es una hipótesis de la reunión, no una cuarta máquina del laboratorio».

##### Situación 2. Posible extracción de datos

**Analista:** «Detectamos señales de una transferencia. Comprobaremos el origen, el destino y qué documentos se han transmitido».

**Privacidad:** «Si hubiera datos personales reales comprometidos, evaluaríamos el riesgo y la posible obligación de informar a la AEPD y a las personas afectadas».

##### Situación 3. El atacante mantiene acceso

**Administración de sistemas:** «Antes de reabrir la conectividad, hay que identificar y eliminar la persistencia y revocar las credenciales utilizadas».

**Coordinación:** «El equipo permanecerá aislado mientras no podamos confirmar que el acceso indebido ha sido eliminado».

##### Situación 4. Dirección solicita recuperar inmediatamente los servicios

**Dirección:** «Es importante recuperar el servicio cuanto antes. ¿Qué se puede restablecer con seguridad?».

**Coordinación:** «Primero recuperaremos los servicios esenciales desde un estado fiable. No reincorporaremos equipos comprometidos por acelerar la vuelta a la actividad».

#### Acuerdos de la simulación

| Acuerdo | Responsable | Justificación |
|---|---|---|
| Contener los equipos afectados | Sistemas y coordinación | Evitar que la intrusión se extienda |
| Preservar y contrastar evidencias | Analista | Determinar el alcance real |
| Revocar accesos no autorizados | Sistemas | Impedir nuevos inicios de sesión |
| Valorar consecuencias sobre datos personales | Privacidad | Cumplir las obligaciones de protección de datos |
| Restablecer los servicios de forma gradual | Dirección y sistemas | Recuperar actividad sin reintroducir la amenaza |


---

## Fuentes y referencias

1. **Enunciado original y criterios de evaluación (03/11/2026)**. Jesús Niño, *Trabajo práctico: Gestión de un incidente de ciberseguridad*. https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-03.md
2. **CERT Polska (09/05/2023)**, Michał Praszmo, *Malspam campaign delivering PowerDash – a tiny PowerShell backdoor*. Fuente de los indicadores OSINT y del análisis documental del correo y archivo. https://cert.pl/en/posts/2023/05/powerdash-malspam/
3. **RGPD**, Reglamento (UE) 2016/679, artículos 33 y 34 (notificación de violaciones de datos personales). https://eur-lex.europa.eu/eli/reg/2016/679/oj
4. **AEPD**, información sobre gestión y notificación de brechas de datos personales. https://www.aepd.es/
5. **INCIBE-CERT**, servicios de respuesta a incidentes. https://www.incibe.es/incibe-cert
6. **CCN-CERT**, equipo de respuesta del Centro Criptológico Nacional. https://www.ccn-cert.cni.es/
7. **Adform Help**, *Learn About Site Tracking Privacy Information*. Identificación de `track.adform.net` como dominio oficial de seguimiento (EMEA). https://www.adformhelp.com/hc/en-us/articles/9740578281873-Learn-About-Site-Tracking-Privacy-Information
