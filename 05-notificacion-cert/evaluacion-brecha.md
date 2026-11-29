# Evaluación de una posible brecha de datos personales

**Ejercicio de análisis jurídico hipotético**, no notificación real a la AEPD. El laboratorio utiliza exclusivamente datos inventados.

## Preguntas a documentar

| Pregunta | Información que se necesita | Estado |
|---|---|---|
| ¿Existió una violación de seguridad de datos personales? | Categorías de datos, acceso, pérdida, alteración o divulgación | **No en el laboratorio:** solo existen datos ficticios y E01 registra acceso denegado a `Clientes` |
| ¿Cuándo se tuvo constancia? | Momento de conocimiento razonable de la posible brecha | No existe constatación de una brecha real; 29/11/2026 14:08:52 es la hora del evento RDP simulado, **no** el momento de conocimiento de una fuga |
| ¿Qué interesados y datos podrían verse afectados? | Clientes y empleados; categorías, volumen y sensibilidad | En un supuesto real, se identificarían los afectados, pero en las pruebas no se ha constatado divulgación de datos personales |
| ¿Qué riesgos se derivan? | Fraude, suplantación y perjuicios posibles | En una fuga real dependerían del tipo de datos y su exposición; no cabe asignar un riesgo real a los datos inventados |
| ¿Es notificable a la AEPD? | Probabilidad de riesgo para derechos y libertades | **No por esta simulación**; en un incidente real se aplicaría el criterio del artículo 33 RGPD según el riesgo acreditado |
| ¿Es necesario informar a interesados? | Alto riesgo y excepciones del artículo 34 RGPD | **No por esta simulación**; en el supuesto real dependería de la evaluación de alto riesgo |
| ¿Qué medidas se adoptaron? | Contención, recuperación y mitigación | Existe un plan documentado en el apartado 4; no se presenta como ejecutado en las pruebas E01–E06 |

## Criterios jurídicos aplicables

El artículo 33 del RGPD exige notificar a la autoridad de control una violación de datos personales, sin dilación indebida y cuando sea posible dentro de 72 horas desde su conocimiento, salvo que sea improbable que constituya un riesgo para derechos y libertades. El artículo 34 regula la comunicación al interesado cuando sea probable un alto riesgo, con condiciones y excepciones. Todas las brechas de datos personales deben documentarse conforme al artículo 33.5.

