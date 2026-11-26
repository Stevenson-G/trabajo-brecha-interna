# Plan de pruebas del incidente

El laboratorio utiliza tres máquinas virtuales aisladas. El objetivo de cada prueba es obtener resultados verificables sobre el acceso no autorizado a Nexora Solutions y su resolución. Los resultados todavía no ejecutados no se presentan como evidencias.

| ID | Actividad | Resultado que se verificará | Situación |
|---|---|---|---|
| LAB-00 | Preparar VirtualBox, sistemas y redes | Configuración de los tres equipos y aislamiento | **Parcial**: Server y Windows 11 instalados; Kali pendiente de integrar |
| LAB-01 | Dominio, usuarios y documentos de prueba | AD, DNS, unión al dominio, recursos SMB y permisos efectivos | **Parcial**: cuentas, dominio y compartidos creados; permisos sin probar desde cliente |
| LAB-02 | Reconocimiento de NX-WS01 desde Kali | Servicios disponibles y alcance del escaneo | No realizado |
| LAB-03 | Acceso RDP con cuenta ficticia | Inicio de sesión y evento de Windows correlacionado | No realizado |
| LAB-04 | Reconocimiento de cuentas y recursos desde Windows 11 | Comandos y registros de consulta | No realizado |
| LAB-05 | Tarea de mantenimiento con permisos inseguros | Elevación local benigna y comprobación de la causa | No realizado |
| LAB-06 | Tarea programada de persistencia benigna | Alta, detección y posterior eliminación | No realizado |
| LAB-07 | Acceso SMB con permisos incorrectos de prueba | Acceso permitido o denegado y registro del servidor | No realizado |
| LAB-08 | Transferencia de documento ficticio a Kali | Archivo recibido, registros y comparación de hashes | No realizado |
| LAB-09 | Cifrado reversible de una copia ficticia | Recuperación e integridad de los datos | No realizado |
| LAB-10 | Contención del acceso | Cuenta bloqueada y cierre de la vía RDP | No realizado |
| LAB-11 | Retirada de persistencia y corrección de permisos | Verificación de tareas y controles | No realizado |
| LAB-12 | Recuperación y comprobaciones finales | Servicios legítimos restaurados e incidente documentado | No realizado |

Antes de introducir configuraciones débiles es necesario verificar los permisos normales SMB y NTFS, activar el registro de los eventos que se desean consultar y conservar una configuración recuperable. Todas las pruebas ofensivas quedan limitadas a los equipos y datos ficticios del entorno. No se utilizarán credenciales personales ni malware real.
