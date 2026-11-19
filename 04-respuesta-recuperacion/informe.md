# Apartado 4. Respuesta y recuperación (20 %)

> Estado: **plan redactado; validación práctica pendiente**. El procedimiento operativo completo está en [playbook-respuesta.md](playbook-respuesta.md).

## Objetivos

Contener una intrusión originada en una sesión RDP no autorizada; preservar la evidencia esencial; revocar cuentas y sesiones; eliminar persistencia benigna; corregir permisos excesivos; recuperar archivos de prueba y comprobar que el acceso original ha quedado bloqueado.

## Plan de actuación

| Fase | Acción prevista | Verificación necesaria |
|---|---|---|
| Contención | Aislar NX-WS01 de `INT-EXT` e `INT-CORP` en VirtualBox una vez guardadas las evidencias volátiles críticas | Comprobar que se interrumpen las comunicaciones relevantes |
| Bloqueo | Restringir RDP y la salida a receptor simulado | Repetir prueba de acceso desde Kali |
| Identidades | Deshabilitar o restablecer cuenta comprometida, revocar sesiones y revisar grupos | Autenticación indebida rechazada |
| Erradicación | Eliminar tarea de persistencia y corregir configuración de mantenimiento | Ausencia de nuevas ejecuciones; auditoría activa |
| Recuperación | Restaurar copias de archivos de prueba y validar servicios legítimos | Hashes y accesos autorizados correctos |
| Evolución | Política de acceso remoto con MFA, mínimo privilegio, auditoría y pruebas periódicas de recuperación | Acta de acciones y responsables |

## Ciberresiliencia

- **Anticipación:** inventario, formación, revisión de RDP, planes de respuesta y copias protegidas.
- **Resistencia:** redes segmentadas, cuentas con mínimos privilegios, restricciones SMB y monitorización.
- **Recuperación:** recuperación escalonada de un entorno limpio, priorización de servicios y verificación de datos.
- **Evolución:** análisis postincidente, modificación de controles y actualización del procedimiento.

## Evidencia a completar después del laboratorio

LAB-10 a LAB-12, resultados de pruebas de conectividad, registros de revocación de credenciales, captura de retirada de tareas y recuperación de documentos ficticios.
