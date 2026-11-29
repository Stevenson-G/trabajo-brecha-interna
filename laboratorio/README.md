# Estado y guía del laboratorio

El laboratorio ya se ha utilizado para obtener las evidencias E01–E06. Las instrucciones siguientes describen la preparación realizada y comprobaciones futuras, **no tareas pendientes de instalación**.

## Lista de instalación

1. Verificar el SO y versión exacta de Kali ya instalado, configuración de red y espacio del disco anfitrión.
2. Crear `NX-DC01` con Windows Server 2025 Evaluation Standard Desktop Experience.
3. Crear `NX-WS01` con Windows 11 Pro.
4. Definir dos redes internas VirtualBox: `INT-EXT` y `INT-CORP`; asignar IP fijas indicadas en `docs/00-parametros-fijos.md`.
5. Instalar roles AD DS/DNS y crear `ad.nexora.test`; unir Windows 11.
6. Crear cuentas, grupos y carpetas de prueba; probar acceso legítimo antes de añadir ACL insegura.
7. Activar auditoría avanzada y Sysmon; comprobar eventos de ejemplo.
8. Guardar, cuando sea conveniente, una instantánea del estado seguro. No introducir configuraciones vulnerables si no lo exige el enunciado o el autor no lo aprueba.

## Reglas básicas

- Prohibido modo puente o exponer servicios RDP/SMB al exterior.
- Si se necesita NAT temporal para actualizar, retirarlo antes de dejar sistemas deliberadamente inseguros.
- No habilitar reenvío IP ni rutas adicionales entre Kali y el DC.
- No copiar credenciales de tu equipo personal ni datos reales.
- Documentar todos los cambios, snapshots y pruebas de conectividad.

## Versiones de software

Las ediciones están fijadas por especificación; el número exacto de build de las ISO descargadas y la versión actual de Kali se registrarán tras inspeccionar los medios instalados. No asumir versiones que no hayan sido verificadas.
