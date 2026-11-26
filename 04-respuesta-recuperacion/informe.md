# 4. Respuesta y recuperación

El objetivo es cortar el acceso indebido, conservar evidencias y restaurar el funcionamiento legítimo de `NX-WS01` y de los recursos SMB.

## 4.1. Procedimiento y prueba de eficacia

| Actuación exigida | Aplicación prevista en el laboratorio | Antes | Después | Evidencia |
|---|---|---|---|---|
| Aislar equipo | Desconectar temporalmente las interfaces de `NX-WS01` en VirtualBox | — | — | — |
| Bloquear conexiones | Aplicar restricción de RDP/firewall y comprobar desde Kali | — | — | — |
| Revocar credenciales | Deshabilitar/cambiar contraseña de `soporte.externo` en AD | — | — | — |
| Eliminar amenaza | Retirar tarea simulada si se creó; corregir permisos SMB/NTFS vulnerables | — | — | — |
| Recuperar servicios | Reconectar de forma controlada y validar acceso autorizado y archivos | — | — | — |
| Prevenir repetición | Revisar RDP, permisos, auditoría y contraseñas | — | — | — |

**Precauciones:** deshabilitar una cuenta impide nuevos inicios según la aplicación de las políticas, pero **no garantiza cerrar una sesión RDP ya abierta**; revisar también las sesiones activas. El aislamiento de red interrumpe temporalmente servicios y conexiones, lo cual debe constar en la evaluación. Antes de borrar tareas o archivos de prueba, conservar lo necesario para explicar la actividad.

## 4.2. Ciberresiliencia

| Principio | Aplicación comprobable |
|---|---|
| Anticipación | Política de cuentas, mínimos privilegios, formación |
| Resistencia | Firewall, restricciones RDP, auditoría |
| Recuperación | Restablecimiento de archivos y servicios con comprobación |
| Evolución | Corregir la causa y repetir las pruebas antes/después |

La respuesta se considerará completa únicamente si se comprueba que el acceso indebido ha cesado **y** los usuarios legítimos pueden seguir trabajando.
