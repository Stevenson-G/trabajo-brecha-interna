# 2. Detección y auditoría

## 2.1. Clasificación y gravedad

El incidente simulado se clasifica como **compromiso de credenciales y acceso no autorizado**. La gravedad inicial se valora como **alta** porque la cuenta utilizada puede facilitar el acceso a archivos internos. Esta clasificación corresponde al riesgo previsto; el alcance de cada acción debe confirmarse con los registros.

## 2.2. Sistemas y servicios investigados

| Elemento | Motivo de revisión |
|---|---|
| `NX-WS01` | Inicio de sesión RDP, procesos, tareas y conexiones |
| `NX-DC01` | Autenticación del dominio y accesos a carpetas SMB |
| `soporte.externo` | Cuenta utilizada en la intrusión simulada |
| Carpetas `Publico`, `Clientes`, `Finanzas` y `Proyectos` | Verificación de permisos y accesos indebidos |

Kali representa el origen autorizado de la prueba. El acceso a un recurso SMB **no demuestra un compromiso del controlador de dominio**.

## 2.3. Herramientas y registros

| Herramienta o fuente | Qué se comprueba |
|---|---|
| Visor de eventos / PowerShell | Evento 4624, tipo 10, para sesiones RDP; 4625 si hay intentos fallidos |
| Auditoría de Windows Server | Eventos 5140/5145 de acceso SMB, cuando la auditoría esté habilitada |
| Programador de tareas y registros de Windows | Creación y actividad de tareas no autorizadas |
| Microsoft Defender | Alertas o estado de protección |
| Firewall de Windows | Reglas y registros, si su registro está configurado |
| Wireshark / tcpdump | Origen, destino y puertos de comunicaciones del laboratorio |

La ausencia de un evento no prueba que una acción no haya ocurrido: primero debe comprobarse que la auditoría correspondiente estaba activada.

## 2.4. Comprobaciones prácticas de detección

**Prueba D-01. Inicio de sesión remoto.** Se examinarán los registros del equipo `NX-WS01` y se contrastará la sesión de `soporte.externo` con la conexión realizada desde Kali.

**Prueba D-02. Acceso a carpetas.** Se comparará el acceso permitido a `Publico` con la respuesta ante una carpeta restringida y se revisarán los registros disponibles en `NX-DC01`.

**Prueba D-03. Estado de protección.** Se comprobarán las configuraciones del firewall y el estado de Microsoft Defender.

| Prueba | Resultado observado | Evidencia/captura | Interpretación |
|---|---|---|---|
| D-01 · Acceso RDP | — | — | — |
| D-02 · Acceso SMB | — | — | — |
| D-03 · Firewall y Defender | — | — | — |

## 2.5. Investigación OSINT

El enunciado exige investigar direcciones IP y dominios mediante fuentes abiertas. Las direcciones `172.16.50.0/24` y `10.20.30.0/24` son privadas y pertenecen a nuestro laboratorio, por lo que no corresponde atribuirles reputación pública maliciosa.

Para cubrir esta actividad se documentará, **como demostración independiente**, una consulta DNS y una consulta de información pública/reputación de un indicador publicado por una fuente verificable. Se indicará su origen y no se afirmará que participó en el incidente ficticio.

| Indicador consultado y fuente | Herramienta | Resultado de la consulta | Captura/fecha |
|---|---|---|---|
| — | — | — | — |

## 2.6. Registro del incidente

La información del caso se recoge en la [ficha INC-2026-001](ficha-incidente.md), que se completará con las fechas y los resultados obtenidos en las pruebas.
