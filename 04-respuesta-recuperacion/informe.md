# 4. Respuesta y recuperación

La respuesta ante el incidente tiene como objetivos detener el acceso no autorizado, proteger la información, eliminar los mecanismos utilizados por el atacante y restablecer los servicios de Nexora Solutions S.L.

## 4.1. Procedimiento de actuación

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

## 4.2. Ciberresiliencia

| Principio | Aplicación al caso |
|---|---|
| **Anticipación** | Formación, contraseñas protegidas, control de RDP y copias de seguridad |
| **Resistencia** | Firewall, segmentación, antivirus, auditoría y permisos mínimos |
| **Recuperación** | Restauración de documentos y servicios desde un estado fiable |
| **Evolución** | Revisión de los errores que permitieron el ataque y mejora de las medidas de seguridad |

La vuelta a la actividad normal debe ser gradual: primero se verifica que el mecanismo de acceso no autorizado ha sido eliminado y después se restablecen las conexiones y servicios necesarios.
