# Apartado 5. Notificación y organismos de respuesta (15 %)

## 5.1. Comunicación interna — borrador del caso ficticio

**Asunto:** Aviso interno: investigación de acceso no autorizado en el entorno corporativo de pruebas

> El equipo de seguridad está investigando indicios de uso no autorizado de una cuenta de soporte y accesos a recursos internos. Se han iniciado medidas preventivas de contención. Se solicita no compartir credenciales, no eliminar correos o registros relacionados y reportar cualquier actividad anómala al canal designado. Se facilitarán actualizaciones verificadas a medida que avance la investigación.

Esta comunicación sirve de modelo académico; **no corresponde a una incidencia real**.

## 5.2. Evaluación jurídica RGPD/AEPD

- Identificar si existe una **violación de seguridad de datos personales**, qué categorías de datos están afectadas y cuántas personas potencialmente impactadas.
- Evaluar probabilidad y gravedad de riesgo para derechos y libertades de personas físicas.
- Según el artículo 33 RGPD, notificar a autoridad de control competente **sin dilación indebida y, de ser posible, dentro de 72 horas desde que se tiene constancia**, salvo que sea improbable que el incidente entrañe riesgo para las personas. Documentar todas las brechas y decisiones.
- Si existe **alto riesgo**, evaluar comunicación a interesados conforme al artículo 34 RGPD, sin dilación indebida, con sus excepciones y condiciones legales.
- La mera sospecha de tráfico externo no demuestra exfiltración ni activa automáticamente una notificación: hay que investigar, determinar constancia de brecha y justificar la decisión.
- En nuestro laboratorio solo habrá datos ficticios. No se notificará un incidente real a la AEPD.

**Pendiente:** verificar que los criterios jurídicos estén actualizados antes de la entrega.

## 5.3. CERT/CSIRT

| Organismo | Función y alcance relevante |
|---|---|
| INCIBE-CERT | Equipo nacional de referencia para ciudadanos y sector privado en sus ámbitos de actuación; orientación y coordinación de gestión de incidentes |
| CCN-CERT | Capacidad nacional de respuesta orientada a administraciones y sistemas dentro de su ámbito; no asumir que sustituye a INCIBE en empresas privadas |
| CSIRT.es | Plataforma de colaboración de equipos de respuesta, como referencia complementaria |

## 5.4. Protocolo de escalado

Técnico que detecta → responsable de respuesta → dirección/continuidad y privacidad → organismos competentes y afectados cuando proceda. Registrar fecha, destinatarios, fundamento de la decisión y contenido comunicado.

**Pendiente:** completar la evaluación jurídica hipotética y comprobar la normativa aplicable.
