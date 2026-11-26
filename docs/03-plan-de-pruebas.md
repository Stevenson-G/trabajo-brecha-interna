# Pruebas prácticas necesarias para el informe

El enunciado pide **capturas de pruebas prácticas, herramientas utilizadas y resultados obtenidos**. Se realizarán solo las pruebas que permitan demostrar detección, investigación o respuesta. Los resultados aún no obtenidos permanecerán vacíos.

| Prueba | Actividad | Máquinas | Qué demuestra | Apartado |
|---|---|---|---|---|
| P-01 | Comprobar acceso normal a recursos SMB y permisos efectivos | `NX-WS01`, `NX-DC01` | Recursos afectados y acceso autorizado | 2 y 3 |
| P-02 | Registrar un inicio RDP desde Kali | Kali, `NX-WS01` | Detección y registros de autenticación | 2 y 3 |
| P-03 | Revisar Defender, firewall y tráfico | Kali, `NX-WS01` | Herramientas y conexiones | 2 y 3 |
| P-04 | Reproducir y corregir un permiso SMB excesivo sobre datos ficticios | `NX-DC01`, `NX-WS01` | Acceso indebido y medidas preventivas | 3 y 4 |
| P-05 | Transferir un archivo ficticio autorizado y comparar hashes | `NX-WS01`, Kali | Análisis de conexiones y SHA-256 | 3 |
| P-06 | Aislar el puesto y bloquear acceso/conexión comprometidos | `NX-WS01`, `NX-DC01` | Contención y revocación | 4 |
| P-07 | Restablecer y verificar servicios | `NX-WS01`, `NX-DC01` | Recuperación y prevención de recurrencias | 4 |

**No requiere laboratorio virtual:** el cartel, las normas y el plan de formación (apartado 1); la investigación OSINT y la ficha (apartado 2); la explicación de preservación y cadena de custodia, junto con el análisis complementario del correo/archivo (apartado 3); la explicación de ciberresiliencia (apartado 4); la notificación y los CERT (apartado 5); y la reunión simulada (apartado 6).

**No exigido:** crear una cronología CSV o una plantilla de custodia, desarrollar malware, añadir otras VM, demostrar escalada de privilegios o implantar persistencia. No se realizarán como actividades obligatorias.

**Estado real:** dominio, dos Windows y recursos SMB preparados; faltan validación de accesos, configuración de Kali y las pruebas anteriores.
