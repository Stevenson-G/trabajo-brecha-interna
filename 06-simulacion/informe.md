# 6. Simulación de la reunión de respuesta

La reunión reproduce la toma de decisiones ante el incidente INC-2026-001 de Nexora Solutions. Participan los roles de coordinación, analista, administración de sistemas, dirección y privacidad. La actividad es una simulación de mesa; no requiere máquinas adicionales.

## Circunstancias introducidas y decisiones

| Circunstancia del enunciado | Decisión y justificación |
|---|---|
| Se descubre otro equipo infectado | Aislarlo y revisar si comparte cuentas o indicadores con `NX-WS01`, para evitar que el incidente continúe. El segundo equipo es hipotético. |
| Aparecen indicios de extracción de datos | Preservar registros, identificar los documentos y comprobar si la transferencia se completó antes de afirmar que hubo fuga. |
| El atacante mantiene acceso a la infraestructura | Revisar cuentas, sesiones y mecanismos de persistencia; mantener la contención hasta eliminar el acceso. |
| Dirección solicita recuperar inmediatamente los servicios | Priorizar los servicios necesarios, pero restablecerlos solo cuando puedan funcionar sin reintroducir el riesgo. |

El [guion de la reunión](guion-reunion.md) desarrolla las intervenciones que justifican estas decisiones.

## Registro de la actividad

| Fecha de la simulación | Participantes o roles representados | Conclusión |
|---|---|---|
| — | — | — |

Las decisiones descritas son respuestas propuestas ante las situaciones del ejercicio y no se presentan como incidentes adicionales ocurridos realmente en el laboratorio.
