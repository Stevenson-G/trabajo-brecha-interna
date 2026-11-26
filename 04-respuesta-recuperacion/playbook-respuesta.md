# Procedimiento técnico de respuesta a INC-2026-001

1. **Registrar:** anotar hora, cuenta, dirección de origen y registros que justifican la sospecha de acceso RDP.
2. **Contener:** aislar `NX-WS01` con VirtualBox y comprobar que la conexión desde Kali deja de funcionar. Guardar información volátil antes si es posible sin prolongar la actividad no autorizada.
3. **Revocar:** deshabilitar en `NX-DC01` la cuenta `soporte.externo`, restablecer sus credenciales y comprobar que no puede iniciar nuevas sesiones.
4. **Eliminar:** retirar la tarea benigna de persistencia y corregir los permisos inseguros de mantenimiento y SMB.
5. **Recuperar:** restaurar las copias de documentos ficticios, comprobar SHA-256 cuando corresponda y rehabilitar los servicios autorizados.
6. **Verificar:** repetir el acceso RDP no autorizado y el acceso a carpetas restringidas; comprobar también que los usuarios legítimos conservan el acceso necesario.

| Medida | Comprobación antes | Comprobación después | Evidencia |
|---|---|---|---|
| Aislamiento y acceso RDP | — | — | — |
| Cuenta `soporte.externo` | — | — | — |
| Tarea simulada y permisos | — | — | — |
| Archivos y acceso legítimo | — | — | — |

No eliminar registros ni modificar documentos originales que deban conservarse como evidencias. La recuperación no se da por concluida hasta verificar sus resultados.
