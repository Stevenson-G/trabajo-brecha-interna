# Correspondencia con los criterios de evaluación

| Apartado | Actividades exigidas | Documentos |
|---|---|---|
| 1. Prevención y concienciación (15 %) | Riesgos, normas para los puestos, plan de formación, cartel de phishing, buenas prácticas y fundamentos criptográficos | `01-prevencion-concienciacion/informe.md`, `cartel-phishing.md` y `guia-buenas-practicas.md` |
| 2. Detección y auditoría (20 %) | Clasificación, gravedad, sistemas afectados, herramientas, registros, OSINT y ficha de incidente | `02-deteccion-auditoria/informe.md` y `ficha-incidente.md` |
| 3. Investigación y análisis (20 %) | Recopilación, conservación de integridad, correo y adjunto de ejemplo, conexiones, custodia y SHA-256 | `03-investigacion-analisis/informe.md` (custodia explicada, E04/E06 y análisis documental complementario de correo y adjunto publicado por CERT Polska) |
| 4. Respuesta y recuperación (20 %) | Aislamiento, bloqueo, revocación, erradicación, recuperación, prevención y ciberresiliencia | `04-respuesta-recuperacion/informe.md` y `playbook-respuesta.md` |
| 5. Notificación y organismos (15 %) | Comunicación interna, obligaciones RGPD/AEPD y dos CERT/CSIRT | `05-notificacion-cert/informe.md`, `comunicacion-interna.md` y `evaluacion-brecha.md` |
| 6. Simulación (10 %) | Reunión con cuatro situaciones nuevas y decisiones justificadas | `06-simulacion/informe.md` y `guion-reunion.md` |

## Evidencias técnicas de entrega

Los registros y capturas de las máquinas virtuales deben proceder de pruebas reales. Las explicaciones y decisiones de los informes describen el caso simulado y no sustituyen las evidencias. El informe editable [`entrega/informe-final.md`](../entrega/informe-final.md) reúne las secciones, resultados y anexos. Si la entrega docente exige PDF, se adjunta también su exportación; las acciones hipotéticas no se presentan como ejecutadas.

Las referencias bibliográficas se encuentran exclusivamente en `fuentes/`.

## Estado de las pruebas mostradas

- **E01–E03 y E05:** incorporadas a `02-deteccion-auditoria/informe.md`.
- **E04 y E06:** incorporadas a `03-investigacion-analisis/informe.md`.
- **Correo y archivo malicioso:** se añade análisis documental de un caso público de CERT Polska; no se efectuó análisis forense directo de una muestra. Si el docente requiere la muestra original, sigue siendo una limitación.
- **Sin evidencia todavía:** contención y recuperación ejecutadas; no se presentan como hechos consumados.
