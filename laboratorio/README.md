# Laboratorio de Nexora Solutions

## Infraestructura

| Máquina | Función | IP |
|---|---|---|
| `KALI-ATTACK` | Emulación autorizada del atacante | `172.16.50.10` prevista |
| `NX-WS01` | Equipo Windows 11 Pro unido al dominio | `172.16.50.20` y `10.20.30.20` |
| `NX-DC01` | Windows Server 2025, AD, DNS y SMB | `10.20.30.10` |

Redes internas: `INT-EXT` y `INT-CORP`; dominio `ad.nexora.test`. Kali no accede directamente a `NX-DC01`.

## Configuración realizada

Se han instalado las dos máquinas Windows, creado el dominio, unido `NX-WS01`, creado las OU, grupos y usuarios de prueba y compartido cuatro carpetas: `Publico`, `Clientes`, `Finanzas` y `Proyectos`. La creación se verificó mediante comandos y capturas compartidos durante la preparación.

## Comprobaciones necesarias para documentar el incidente

| Prueba | Qué se debe observar | Apartado |
|---|---|---|
| Permisos iniciales de `soporte.externo` | Lectura de `Publico` y denegación de carpetas restringidas | 2 y 3 |
| Acceso RDP desde Kali | Sesión y evento de autenticación asociado | 2 y 3 |
| Consultas SMB y tarea de prueba | Actividad y registros correspondientes | 3 |
| Transferencia ficticia y hashes | Archivo recibido y comprobación de integridad | 3 |
| Aislamiento, revocación y restauración | Diferencias comprobables antes/después | 4 |

**Situación actual:** los accesos SMB efectivos, la integración de Kali, la auditoría y la simulación RDP/transferencia/recuperación todavía no se han comprobado. La red vulnerable debe permanecer aislada, sin modo puente ni carpetas compartidas con el anfitrión. Desactivar el portapapeles bidireccional durante las pruebas ofensivas.
