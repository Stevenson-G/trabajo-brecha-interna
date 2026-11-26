# Operación Brecha Interna

**Trabajo práctico: gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. (40 empleados)

## Caso elegido

Se simulará el acceso no autorizado a `NX-WS01` mediante RDP y credenciales de `soporte.externo`. Se investigarán los registros, el acceso a recursos compartidos SMB y una posible transferencia de un archivo ficticio. Después se diseñará y probará la contención y recuperación. El caso está inspirado de manera general en técnicas documentadas en incidentes reales; **no es un ataque real a Nexora**.

## Apartados del profesor

1. [Prevención y concienciación](01-prevencion-concienciacion/informe.md)
2. [Detección y auditoría](02-deteccion-auditoria/informe.md)
3. [Investigación y análisis](03-investigacion-analisis/informe.md)
4. [Respuesta y recuperación](04-respuesta-recuperacion/informe.md)
5. [Notificación y organismos de respuesta](05-notificacion-cert/informe.md)
6. [Simulación de reunión](06-simulacion/informe.md)

Las [pruebas prácticas](docs/03-plan-de-pruebas.md) recogen solo actividades útiles para los apartados anteriores. La [comprobación del enunciado](docs/04-matriz-cobertura.md) identifica lo terminado y lo pendiente. Las capturas reales se incorporarán a `evidencias/` y las referencias están en [`fuentes/REFERENCIAS.md`](fuentes/REFERENCIAS.md).

## Laboratorio

| Máquina | Función | Estado |
|---|---|---|
| `NX-DC01` · Windows Server 2025 | AD DS, DNS y SMB · `10.20.30.10` | Dominio y recursos compartidos creados |
| `NX-WS01` · Windows 11 Pro | Puesto afectado · `172.16.50.20` / `10.20.30.20` | Unido al dominio |
| `KALI-ATTACK` | Origen de la simulación · `172.16.50.10` prevista | Red e IP pendientes de comprobar |

Redes internas de VirtualBox: `INT-CORP` y `INT-EXT`, sin acceso directo Kali → controlador de dominio. **Aún no se han ejecutado ni documentado** las pruebas de intrusión, detección y recuperación.

## Límites y entrega

El profesor pide investigar **un correo y un archivo malicioso** además de analizar las conexiones. Dado que el caso principal usa RDP, esa investigación se presentará por separado, **sin atribuir el correo a este acceso inicial**. Sigue pendiente realizarla.

No se incluyen plantillas CSV de cadena de custodia ni cronología porque el enunciado pide explicar cómo se documentaría la primera, no rellenar registros adicionales. Se exige finalmente **un documento PDF** con portada, índice, seis apartados, capturas, herramientas y resultados, conclusiones y fuentes, además del repositorio GitHub.
