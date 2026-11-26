# Operación Brecha Interna

**Trabajo práctico: Gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. (40 empleados)

## Caso investigado

Se estudia un acceso no autorizado por RDP a un puesto Windows 11 mediante la cuenta `soporte.externo`. Desde el equipo afectado se investiga la consulta de recursos compartidos, el uso de tareas programadas y una transferencia controlada de documentos ficticios. El objetivo es **detectar el incidente, conservar evidencias, contenerlo y comprobar la recuperación**.

La historia toma como referencia general técnicas documentadas en incidentes reales, sin utilizar malware ni datos personales auténticos. No se considera comprometido el controlador de dominio por el simple hecho de acceder a un recurso compartido SMB.

## Entorno de pruebas

| Máquina | Función | Red e IP |
|---|---|---|
| `KALI-ATTACK` | Origen de la intrusión simulada | `INT-EXT`: `172.16.50.10` (configuración prevista) |
| `NX-WS01` | Windows 11 Pro, puesto afectado | `INT-EXT`: `172.16.50.20`; `INT-CORP`: `10.20.30.20` |
| `NX-DC01` | Windows Server 2025, AD, DNS y SMB | `INT-CORP`: `10.20.30.10` |

Dominio: `ad.nexora.test`. Todo el entorno funciona en redes internas aisladas de VirtualBox.

## Apartados de la entrega

| Apartado | Actividades realizadas o documentadas | Peso |
|---|---|---:|
| [1. Prevención](01-prevencion-concienciacion/informe.md) | Riesgos, normas, formación, cartel y criptografía | 15 % |
| [2. Detección](02-deteccion-auditoria/informe.md) | Identificación del incidente, eventos, herramientas, OSINT y ficha | 20 % |
| [3. Investigación](03-investigacion-analisis/informe.md) | Evidencias, análisis RDP/SMB, red, SHA-256 y custodia | 20 % |
| [4. Respuesta](04-respuesta-recuperacion/informe.md) | Aislamiento, bloqueo, revocación, erradicación y recuperación | 20 % |
| [5. Notificación](05-notificacion-cert/informe.md) | Comunicación, AEPD y CERT/CSIRT | 15 % |
| [6. Simulación](06-simulacion/informe.md) | Reunión y decisiones ante las cuatro circunstancias propuestas | 10 % |

La correspondencia exacta con el enunciado se encuentra en [`docs/04-matriz-cobertura.md`](docs/04-matriz-cobertura.md). La documentación técnica del entorno se guarda en `laboratorio/`, las capturas y resultados en `evidencias/` y **toda la bibliografía únicamente en `fuentes/`**.

Las casillas sin resultados en las tablas de prácticas están reservadas para mediciones y capturas auténticas. No representan acciones ya verificadas. El documento final se entregará en PDF con portada, índice, resultados y conclusiones.
