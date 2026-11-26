# 4. Respuesta y recuperación

La respuesta al incidente se dirige a detener el acceso por RDP, impedir nuevas consultas indebidas de documentos y recuperar el funcionamiento normal de Nexora Solutions.

## 4.1. Procedimiento aplicado al caso

| Actuación exigida | Medida en el laboratorio | Comprobación del resultado |
|---|---|---|
| Aislamiento | Desconectar `NX-WS01` de las redes internas mediante VirtualBox | Verificar que las conexiones dejan de funcionar |
| Bloqueo de conexiones | Restringir RDP y el acceso no autorizado con el firewall o el aislamiento de la red | Repetir la prueba de conexión desde Kali |
| Revocación de credenciales | Deshabilitar `soporte.externo` y sustituir sus credenciales | Comprobar que la cuenta no puede volver a acceder |
| Eliminación de la amenaza | Retirar la tarea benigna de persistencia y corregir los permisos inseguros | Comprobar tareas y permisos de nuevo |
| Recuperación | Restaurar archivos ficticios y permitir únicamente los accesos legítimos | Verificar archivos, permisos y servicios |
| Prevención de recaídas | Limitar RDP, revisar permisos y conservar auditoría y copias de seguridad | Repetir las pruebas de acceso permitido/denegado |

Antes de eliminar una tarea o cambiar permisos, se conservan los registros necesarios para explicar la actividad detectada. Todas las acciones afectan únicamente al laboratorio autorizado.

## 4.2. Evidencias antes y después

| Verificación | Situación antes de la respuesta | Situación después | Capturas |
|---|---|---|---|
| Acceso RDP de `soporte.externo` | — | — | — |
| Tarea programada no autorizada | — | — | — |
| Acceso a documentación restringida | — | — | — |
| Archivos ficticios e integridad | — | — | — |
| Acceso normal de usuarios autorizados | — | — | — |

Los resultados se consignarán tras ejecutar y verificar cada medida. El [procedimiento técnico](playbook-respuesta.md) contiene el orden de actuación.

## 4.3. Ciberresiliencia

| Principio solicitado | Aplicación al caso |
|---|---|
| **Anticipación** | Formación, control de cuentas y revisión de permisos |
| **Resistencia** | Restricciones RDP, firewall, protección del equipo y auditoría |
| **Recuperación** | Copias de seguridad y restauración comprobada de documentos |
| **Evolución** | Corregir los fallos detectados y repetir las comprobaciones |

La recuperación se considerará validada solo cuando el acceso indebido deje de funcionar y los servicios legítimos sigan disponibles.
