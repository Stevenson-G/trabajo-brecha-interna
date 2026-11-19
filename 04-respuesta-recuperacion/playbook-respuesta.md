# Apartado 4. Playbook de respuesta y recuperación (20 %)

## 4.1. Activación

Activar al detectar acceso RDP anómalo, tarea no autorizada, actividad SMB extraña u otros indicadores con impacto significativo. Registrar evento, alcance, persona que decide y hora.

## 4.2. Contención inicial

1. Conservar la información volátil razonablemente disponible (conexiones, procesos, usuarios conectados), priorizando detener daño activo si es necesario.
2. Aislar `NX-WS01` de `INT-EXT` e `INT-CORP` en VirtualBox **después de registrar el estado previo**, si la situación lo permite.
3. Confirmar desde Kali que RDP ya no funciona y desde el servidor que el equipo cliente no mantiene acceso SMB.
4. Deshabilitar/revocar la cuenta de acceso remoto simulada, invalidar sesiones y exigir credenciales nuevas.
5. Aplicar reglas de firewall y restricciones de origen. Un cambio en la IP del atacante no equivale a erradicar persistencia.

## 4.3. Erradicación

- Revisar tareas programadas, procesos, servicios, permisos y credenciales.
- Eliminar la tarea benigna de persistencia creada para la práctica.
- Arreglar permisos excesivos de mantenimiento y ACL del recurso compartido.
- Reducir exposición RDP y planificar acceso remoto mediante controles adecuados (MFA, bastión o VPN empresarial si corresponde).
- Cuando no pueda garantizarse limpieza, reinstalar o restaurar desde una base validada.

## 4.4. Recuperación

- Recuperar los documentos ficticios desde una copia protegida previa, no desde archivos de origen incierto.
- Verificar hashes o contenido esperado, disponibilidad de SMB, autenticación de AD y servicios básicos.
- Devolver de manera gradual la conectividad al equipo; vigilar nuevos eventos anómalos.
- Repetir prueba de acceso inicial y comprobar que ya no se permite; revisar que cuentas legítimas sí funcionan.

## 4.5. Ciberresiliencia

| Principio | Acción del proyecto |
|---|---|
| Anticipación | Mapa de riesgos, formación, auditoría y copias verificadas |
| Resistencia | Mínimo privilegio, segmentación, Defender, logs y restricciones de acceso |
| Recuperación | Playbook, aislamiento, copias limpias, restauración y verificación |
| Evolución | Post-mortem, mejoras, nuevos controles y simulacros |

## 4.6. Condiciones de cierre

No declarar incidente resuelto hasta confirmar: ausencia de acceso RDP indebido, tarea eliminada, permisos corregidos, integridad/restauración validada, seguimiento de eventos y documentación de lecciones.
