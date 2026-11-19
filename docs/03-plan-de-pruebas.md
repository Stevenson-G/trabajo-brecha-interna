# Plan de pruebas controladas

**Estado general: PENDIENTE.** No convertir el éxito previsto en un resultado observado sin evidencia.

| ID | Acción de laboratorio | Sistema | Evidencia esperada | Estado |
|---|---|---|---|---|
| LAB-00 | Preparación y aislamiento de VirtualBox | Todas | Captura de redes, recursos y bloqueo de ruta | Pendiente |
| LAB-01 | Crear dominio, grupos y datos ficticios | DC/WS | Registro de cuentas, OU, DNS y SMB | Pendiente |
| LAB-02 | Descubrimiento autorizado de servicios de WS | Kali | Salida de Nmap contra 172.16.50.20 | Pendiente |
| LAB-03 | Sesión RDP de cuenta de prueba | Kali/WS | Evento 4624 tipo 10 y correlación horaria | Pendiente |
| LAB-04 | Reconocimiento local y recursos SMB | WS/DC | Inventario y logs de acceso autorizados | Pendiente |
| LAB-05 | Escalada local por tarea vulnerable controlada | WS | Archivo marcador y traza de ejecución | Pendiente |
| LAB-06 | Tarea programada benigna de persistencia | WS | Configuración, eventos y borrado final | Pendiente |
| LAB-07 | Acceso SMB a carpeta con ACL excesivas | WS/DC | Eventos 5140/5145/4663 según auditoría | Pendiente |
| LAB-08 | Transferir archivos ficticios al Kali receptor | WS/Kali | PCAP, logs receptor, volumen y hashes | Pendiente |
| LAB-09 | Cifrado reversible de copia de archivos y recuperación | WS | Hash antes/después, restauración exitosa | Pendiente |
| LAB-10 | Contención de equipo e identidades | WS/DC | Conectividad antes/después, bloqueo de cuenta | Pendiente |
| LAB-11 | Erradicar persistencia y corregir controles | WS/DC | Tarea eliminada, ACL y RDP revisados | Pendiente |
| LAB-12 | Validación de servicios y lecciones aprendidas | Todas | Pruebas comparativas y cierre de ficha | Pendiente |

## Registro de ejecución obligatorio por prueba

- Fecha y hora con zona horaria.
- Operador, equipo origen/destino, cuenta utilizada.
- Estado anterior, objetivo, configuración ejecutada y resultado observado.
- Identificadores de archivos/capturas (sin secretos), hashes cuando proceda.
- Distinguir ausencia de eventos por falta de auditoría de ausencia de actividad.
- Acción de reversión y resultado de verificación.

## Reglas de seguridad

El análisis ofensivo se limita a las tres VM autorizadas, datos falsos y rango de red definido. Las contraseñas de prueba nunca salen del entorno. La elevación se demuestra con una acción inocua; la simulación de ransomware afecta únicamente a copias y no contiene propagación, destrucción ni persistencia encubierta.
