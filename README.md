# Operación Brecha Interna

**Trabajo práctico de gestión de un incidente de ciberseguridad — Nexora Solutions S.L.**

> Estado: **fase de preparación documental**. La infraestructura, el ataque y las evidencias prácticas **todavía no se han ejecutado**.

**Repositorio de entrega previsto:** `Stevenson-G/trabajo-brecha-interna` (la subida la gestiona el autor; no se autorizan escrituras externas desde el asistente).

## Descripción

Proyecto individual que simula la gestión integral de una intrusión multietapa contra una empresa ficticia de servicios tecnológicos con **40 empleados**. El alcance incluye acceso inicial RDP mediante credenciales ficticiamente comprometidas, reconocimiento corporativo, escalada local controlada, persistencia benigna, acceso indebido a recursos SMB, exfiltración simulada de datos ficticios y cifrado reversible de una carpeta de prueba. Después se reproduce la respuesta defensiva: detección, investigación, aislamiento, erradicación y recuperación.

**No se trata de un ataque SQL ni de un laboratorio de seguridad web.** No se realizarán pruebas sobre terceros.

## Entorno fijo

| Equipo | Función | Red/IP | Recursos propuestos |
|---|---|---|---|
| `KALI-ATTACK` | Atacante y analista de red | `INT-EXT`: `172.16.50.10/24` | 4 GB RAM, 2 vCPU; VM existente |
| `NX-WS01` | Estación Windows 11 Enterprise Evaluation | `INT-EXT`: `172.16.50.20/24` y `INT-CORP`: `10.20.30.20/24` | 8 GB RAM, 4 vCPU, 72 GB dinámicos |
| `NX-DC01` | Windows Server 2025 Evaluation: AD DS, DNS, SMB | `INT-CORP`: `10.20.30.10/24` | 6 GB RAM, 2 vCPU, 60 GB dinámicos |

Dominio: **`ad.nexora.test`**. Kali no debe alcanzar directamente el servidor. Ambas redes son **redes internas de VirtualBox**; evitar exposición de servicios vulnerables a Internet o a la red doméstica. Hay **tres máquinas virtuales** y no se añadirán más sin aprobación explícita.

## Estructura del trabajo

1. [Prevención y concienciación](01-prevencion-concienciacion/informe.md) — 15 %.
2. [Detección y auditoría](02-deteccion-auditoria/informe.md) — 20 %.
3. [Investigación y análisis](03-investigacion-analisis/informe.md) — 20 %.
4. [Respuesta y recuperación](04-respuesta-recuperacion/informe.md) — 20 %.
5. [Notificación y organismos](05-notificacion-cert/informe.md) — 15 %.
6. [Simulación y defensa](06-simulacion/informe.md) — 10 %.

Consultar [especificación fija](docs/00-parametros-fijos.md), [enunciado definitivo](docs/01-enunciado-definitivo.md), [arquitectura](docs/02-arquitectura.md), [plan de pruebas](docs/03-plan-de-pruebas.md), [matriz de cobertura](docs/04-matriz-cobertura.md) y [guía para próximos chats](docs/05-instrucciones-asistente.md).

## Estado de avance

- [x] Escenario ficticio y alcance académico definidos.
- [x] Arquitectura lógica, direcciones IP y roles propuestos.
- [x] Plan de laboratorios, evidencia y rúbrica documentados.
- [x] Repositorio nuevo creado por el autor según su comunicación; contenido aún pendiente de subida y revisión.
- [ ] Instalar/configurar laboratorio y habilitar auditoría.
- [ ] Ejecutar cada práctica en entorno autorizado.
- [ ] Recoger evidencias verificables y completar informes.
- [ ] Revisión final, portada, índice, PDF y entrega.

## Navegación adicional

- [Cartel de phishing](01-prevencion-concienciacion/cartel-phishing.md) y [guía de empleados](01-prevencion-concienciacion/guia-buenas-practicas.md).
- [Ficha del incidente](02-deteccion-auditoria/ficha-incidente.md) e [inventario de activos](02-deteccion-auditoria/inventario-activos.csv).
- [Cadena de custodia](03-investigacion-analisis/cadena-custodia.csv) y [línea temporal](03-investigacion-analisis/linea-temporal.csv).
- [Playbook de respuesta](04-respuesta-recuperacion/playbook-respuesta.md).
- [Comunicado interno](05-notificacion-cert/comunicacion-interna.md) y [evaluación de brecha de datos](05-notificacion-cert/evaluacion-brecha.md).
- [Guion de reunión](06-simulacion/guion-reunion.md).
- [Registro de pruebas](laboratorio/registro-prueba.md).

## Reglas de evidencia y seguridad

- Distinguir claramente **escenario ficticio**, **hipótesis**, **prueba pendiente** y **resultado observado**.
- No fabricar capturas, hashes, eventos, conclusiones forenses ni notificaciones reales.
- No subir contraseñas, secretos, datos personales reales, dumps de memoria, malware ni discos virtuales al repositorio.
- Exfiltración, cifrado, reconocimiento y persistencia se simulan con archivos, cuentas y sistemas de prueba, de manera controlada y reversible.
- Los cambios técnicos en la especificación requieren autorización expresa.
