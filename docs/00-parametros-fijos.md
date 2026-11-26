# Parámetros fijos del proyecto

**Proyecto:** Operación Brecha Interna. **Repositorio:** `Stevenson-G/trabajo-brecha-interna`.

## Empresa y caso

Nexora Solutions S.L. es una empresa ficticia española de servicios tecnológicos con **40 empleados**. El caso consiste en el uso no autorizado de credenciales de soporte para iniciar sesión por RDP en una estación Windows 11. Después se plantea reconocimiento de cuentas y recursos compartidos, una elevación local de privilegios mediante una tarea de mantenimiento intencionadamente insegura, persistencia benigna, acceso a documentos ficticios por permisos demasiado amplios, transferencia controlada de archivos y cifrado reversible de copias de prueba. Las actuaciones se contienen, investigan y revierten.

No sustituir el incidente por phishing, SQLi, una aplicación web, compromiso de Domain Admin ni malware real. El caso utiliza como **antecedente de referencia** las técnicas RDP y exfiltración descritas para BianLian; no se presenta como una recreación exacta de ese grupo.

## Infraestructura realmente seleccionada

| Máquina | Sistema | RAM | CPU | Disco | Situación conocida |
|---|---|---:|---:|---:|---|
| `KALI-ATTACK` | Kali Linux ya instalado | 4 GB previstos | 2 previstas | El existente | Pendiente de integrar en INT-EXT |
| `NX-DC01` | Windows Server 2025 Standard Evaluation (Desktop Experience) | 4 GB | 2 | 50 GB dinámico | Instalado, AD DS y DNS configurados |
| `NX-WS01` | Windows 11 **Pro** | 4 GB | 2 | 64 GB dinámico | Instalado y unido al dominio |

El equipo anfitrión utiliza Windows 11, Ryzen 7 5800X y 32 GB de RAM. El espacio libre debe comprobarse antes de ampliar el laboratorio. Los discos VDI son dinámicos. No cambiar la edición a Enterprise: el autor eligió Windows 11 Pro para evitar el registro de evaluación empresarial.

## Redes y dominio

| Máquina | Red de VirtualBox | Dirección |
|---|---|---|
| Kali | `INT-EXT` | `172.16.50.10/24` previsto |
| `NX-WS01`, adaptador 1 | `INT-EXT` | `172.16.50.20/24` configurado |
| `NX-WS01`, adaptador 2 | `INT-CORP` | `10.20.30.20/24` configurado |
| `NX-DC01` | `INT-CORP` | `10.20.30.10/24` configurado |

Dominio AD: `ad.nexora.test`; NetBIOS `NEXORA`; DNS corporativo: `10.20.30.10`. Sin puerta de enlace ni encaminamiento entre segmentos. Kali no debe alcanzar directamente el DC. No usar modo puente ni exponer los sistemas vulnerables a la LAN del anfitrión. Solo se permite NAT temporal en preparación segura, retirándolo antes de las pruebas de intrusión.

## Configuración confirmada hasta ahora

- `NX-DC01` funciona como controlador de dominio y resuelve `ad.nexora.test`.
- `NX-WS01` se unió al dominio; `PartOfDomain = True`.
- Se crearon `OU=Nexora` y las OU `Usuarios`, `Grupos` y `Equipos`.
- Cuentas AD habilitadas: `soporte.externo`, `ana.soporte`, `maria.admin` y `svc-mantenimiento`.
- Grupos creados: `GG-Soporte`, `GG-Desarrollo`, `GG-Administracion` y `GG-Direccion`; se informó de la asignación de usuarios a los grupos.
- En el servidor existen los documentos ficticios `aviso.txt`, `clientes.txt`, `facturacion.txt`, `proyecto.txt`.
- Se han creado los recursos SMB `Publico`, `Clientes`, `Finanzas`, `Proyectos`.

**Todavía no está comprobado** el acceso efectivo con las identidades de dominio, la combinación de permisos SMB y NTFS, el aislamiento de Kali, la auditoría de eventos ni ningún acceso RDP desde Kali. La creación de recursos compartidos no demuestra por sí sola que sus permisos estén bien aplicados.

## Requisitos del trabajo

Mantener los **seis apartados** del enunciado docente: prevención (15 %), detección (20 %), investigación (20 %), respuesta y recuperación (20 %), notificación (15 %), simulación (10 %). El análisis forense se adapta al vector RDP y sustituye el análisis de adjunto del escenario original, conforme al enfoque elegido para este caso. Se conserva el cartel general de phishing en prevención porque ese material sí forma parte del apartado 1.

Documentación final redactada como trabajo terminado y clara, sin MAGERIT ni tareas añadidas que no aporten al ejercicio. **No inventar resultados**, capturas ni horas de pruebas no realizadas. Fuentes concentradas en `fuentes/`. El usuario revisará y subirá manualmente los archivos; el asistente no modificará GitHub ni cambiará estas decisiones sin permiso.
