# Parámetros fijos del proyecto (versión 1.0)

**Control de cambios:** no modificar ninguno de los puntos de esta página salvo petición y aprobación explícita del autor. Las dificultades técnicas deben explicarse y registrarse como alternativas propuestas, nunca ejecutarse silenciosamente.

## Identidad y alcance

- Título: **Operación Brecha Interna**.
- Empresa ficticia: **Nexora Solutions S.L.**, sector servicios tecnológicos, **40 empleados**.
- Trabajo individual y didáctico, con perspectivas Red Team / Blue Team y gestión de incidentes.
- Incidente principal: uso simulado no autorizado de credenciales RDP y reconocimiento de dominio/SMB (**demostrados en E01–E06**). Escalada local, persistencia benigna, permisos excesivos, exfiltración de documentos ficticios, cifrado reversible y recuperación son **fases hipotéticas del guion**, no pruebas ejecutadas; no añadirlas sin autorización expresa del autor.
- No reemplazar por phishing como incidente principal, SQL injection, tienda web, Active Directory comprometido a nivel de Domain Admin ni ransomware real.
- La empresa ficticia carece al inicio de un procedimiento formal de respuesta; esa ausencia es un riesgo que se corregirá.

## Hardware anfitrión (datos facilitados)

- Windows 11, VirtualBox, AMD Ryzen 7 5800X, RAM 32 GB (confirmada en conversación previa), 188 GB libres al planificar. La capacidad libre debe volver a comprobarse antes de instalar.
- Tres VM **exactamente**: Kali Linux ya instalado (`KALI-ATTACK`), Windows Server 2025 Evaluation (`NX-DC01`) y Windows 11 Pro (`NX-WS01`).
- Presupuesto VM: Kali 4 GB RAM/2 vCPU/40 GB orientativo (conservar la VM existente); DC 4 GB/2 vCPU/50 GB; cliente 4 GB/2 vCPU/64 GB.
- Discos VDI dinámicos, espacio y snapshots vigilados. Los 188 GB libres no garantizan que haya espacio suficiente para crecimiento + snapshots.

## Redes

| VM | Adaptador VirtualBox | Dirección |
|---|---|---|
| Kali | `INT-EXT` (red interna) | `172.16.50.10/24` |
| NX-WS01 | `INT-EXT` | `172.16.50.20/24` |
| NX-WS01 | `INT-CORP` (red interna) | `10.20.30.20/24` |
| NX-DC01 | `INT-CORP` | `10.20.30.10/24` |

- Dominio AD DNS `ad.nexora.test`, NetBIOS `NEXORA`; DNS de NX-WS01: `10.20.30.10`.
- Sin puerta de enlace predeterminada entre estas redes, ni encaminamiento habilitado en el cliente. **Kali no debe llegar directamente a NX-DC01.** El reconocimiento corporativo se realiza en la sesión del puesto de trabajo.
- Las redes vulnerables nunca estarán en modo puente ni accesibles por terceros. Si hiciera falta NAT temporal para actualizaciones/activación, usarlo exclusivamente en una fase de preparación segura y retirarlo antes de activar debilidades.

## Tecnologías acordadas

- Windows Server 2025 Evaluation con interfaz gráfica, Active Directory DS, DNS, SMB y políticas de auditoría.
- Windows 11 Pro como endpoint con RDP, Sysmon, Defender, auditoría avanzada y tareas de laboratorio.
- Kali con Nmap, FreeRDP, Wireshark/tcpdump, GPG, OpenSSL y utilidades necesarias. Impacket solo en pruebas autorizadas y en límites definidos.
- No introducir cuarta VM ni SIEM pesado salvo nueva aprobación.

## Alcance y evaluación

Se conservarán todos los contenidos exigidos en los **seis apartados originales**: prevención y formación/cartel phishing/criptografía (15%); detección/auditoría/OSINT/ficha (20%); investigación/custodia/SHA-256/correo y archivo de prueba complementarios (20%); aislamiento/contención/recuperación/resiliencia (20%); notificación AEPD/CERT (15%); simulación de crisis (10%). Documentación principal en Markdown, con portada, índice, capturas reales, herramientas, resultados, conclusiones y fuentes, acompañada del repositorio de GitHub. Para la entrega académica, exportar el Markdown a PDF si así lo exige el profesor.

## Condición de evidencias

Las evidencias E01–E06 se han realizado y están incluidas en `evidencias/`. Las demás acciones previstas no deben considerarse ejecutadas sin resultados comprobados. Nunca inventar evidencias, capturas ni hashes.
