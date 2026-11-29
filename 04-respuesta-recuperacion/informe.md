# 4. Respuesta y recuperación

La respuesta ante el incidente tiene como objetivos detener el acceso no autorizado, proteger la información, eliminar los mecanismos utilizados por el atacante y restablecer los servicios de Nexora Solutions S.L.

## 4.1. Procedimiento de actuación

| Medida | Actuación | Comprobación |
|---|---|---|
| Aislamiento | Separar `NX-WS01` de las redes del laboratorio una vez preservada la información crítica, si la situación lo permite | El equipo deja de mantener conexiones no autorizadas |
| Bloqueo de conexiones | Restringir RDP y las comunicaciones no justificadas mediante reglas de acceso | El acceso desde Kali deja de estar permitido |
| Revocación de credenciales | Deshabilitar o cambiar las credenciales comprometidas y revisar sesiones y permisos | Las credenciales anteriores ya no permiten acceder |
| Eliminación de la amenaza | Retirar las tareas no autorizadas y corregir permisos inseguros | No se reproduce la actividad anómala |
| Recuperación | Restaurar los archivos ficticios desde copias fiables y comprobar los servicios de dominio y archivos | Los documentos recuperados conservan su contenido y los accesos legítimos funcionan |
| Prevención de recaídas | Mantener acceso remoto restringido, cuentas con permisos mínimos, actualizaciones y registros | La misma vía de acceso queda bloqueada o protegida |

El aislamiento debe priorizar detener la actividad dañina. La conservación de evidencias no justifica permitir que continúe un ataque activo.

## 4.2. Ciberresiliencia

| Principio | Aplicación al caso |
|---|---|
| **Anticipación** | Formación, contraseñas protegidas, control de RDP y copias de seguridad |
| **Resistencia** | Firewall, segmentación, antivirus, auditoría y permisos mínimos |
| **Recuperación** | Restauración de documentos y servicios desde un estado fiable |
| **Evolución** | Revisión de los errores que permitieron el ataque y mejora de las medidas de seguridad |

La vuelta a la actividad normal debe ser gradual: primero se verifica que el mecanismo de acceso no autorizado ha sido eliminado y después se restablecen las conexiones y servicios necesarios.

El [procedimiento detallado de respuesta](playbook-respuesta.md) recoge el orden de las actuaciones técnicas.
