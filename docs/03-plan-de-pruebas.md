# Plan mínimo de pruebas del laboratorio

Cada prueba debe generar **una captura o un registro**, un resultado real y una interpretación breve. No se debe confundir el resultado esperado con el obtenido.

| ID | Actividad necesaria | Máquina(s) | Qué debe mostrarse | Informe |
|---|---|---|---|---|
| LAB-01 | Verificar conectividad, dominio y permisos SMB/NTFS iniciales | `NX-WS01`, `NX-DC01` | Acceso permitido/denegado y ACL | 2, 3 |
| LAB-02 | Configurar auditoría y registrar acceso RDP con cuenta de prueba | Kali, `NX-WS01` | Conexión + evento 4624, tipo 10 | 2, 3 |
| LAB-03 | Revisar Defender, firewall y actividad de red | Kali, `NX-WS01` | Estado y tráfico realmente visible | 2 |
| LAB-04 | Revisar accesos SMB y una configuración intencionadamente excesiva | `NX-WS01`, `NX-DC01` | Comparación de permisos y accesos antes/después | 2, 3, 4 |
| LAB-05 | Transferir un archivo **ficticio** desde el equipo afectado hacia Kali | Tres VM en la ruta prevista | Registro de conexión, copia y hashes | 3 |
| LAB-06 | Preservar evidencias y reconstruir la cronología | `NX-WS01`, `NX-DC01`, Kali | Eventos, hashes, cadena de custodia | 3 |
| LAB-07 | Aislar, bloquear la conexión, revocar la cuenta y corregir el acceso | `NX-WS01`, `NX-DC01`, Kali | Prueba fallida del acceso indebido | 4 |
| LAB-08 | Restaurar y verificar funcionamiento legítimo | `NX-WS01`, `NX-DC01` | Servicio y documentos accesibles solo por usuarios autorizados | 4 |

**Opcional si aporta evidencia y no retrasa la entrega:** una tarea programada benigna para observar persistencia y su retirada. **No es requisito del profesor** demostrar escalada de privilegios, desplegar ransomware ni cifrar archivos. No se requiere una cuarta VM.

**Aclaración técnica:** permisos de administrador local en `NX-WS01` no conceden por sí mismos acceso a carpetas del servidor restringidas por AD. Para LAB-04, la vulnerabilidad simulada sería un permiso **SMB/NTFS** excesivo que pueda demostrarse y corregirse de forma reversible.

**Estado actual:** configurado Windows Server, dominio, Windows 11 Pro y cuatro compartidos. Falta confirmar permisos efectivos, integrar Kali y ejecutar LAB-02 a LAB-08. Toda actividad que todavía no se haya realizado debe aparecer como *pendiente* en los informes.
