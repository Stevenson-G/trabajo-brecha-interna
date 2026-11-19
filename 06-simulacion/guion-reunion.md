# Apartado 6. Simulación de reunión del equipo de respuesta (10 %)

**Modalidad:** ejercicio individual de mesa (*tabletop*). Una persona representa sucesivamente a los responsables. Es un guion, no un acta de una reunión real.

## Roles

- Coordinador/a de ciberseguridad: establece gravedad, contención y prioridades.
- Analista SOC/forense: explica indicadores y límites de evidencia.
- Administración de sistemas: ejecuta aislamiento, bloqueos y recuperación.
- Dirección: exige continuidad y comunica prioridades comerciales.
- Responsable de privacidad: determina evaluación de datos personales y notificaciones.

## Inicio de reunión

**Coordinación:** «Detectamos una sesión RDP desde `172.16.50.10` a `NX-WS01`, junto con actividad anómala de tareas y recursos compartidos. La exfiltración es una hipótesis que debemos contrastar con PCAP y logs. Priorizamos contención y preservación proporcional de evidencia».

## Incidente adicional 1 — se identifica otro equipo infectado

**Hipótesis de mesa:** recibimos un aviso de una segunda estación, fuera de nuestras tres VM. **Decisión:** ampliar inventario y alcance, solicitar evidencia del segundo equipo, aislarlo, comparar IoC y revisar cuentas compartidas. No afirmar que la cuarta VM existe ni ejecutar una práctica que no es parte de la arquitectura.

## Incidente adicional 2 — indicios de extracción

**Analista:** «Encontramos transferencia de documentos ficticios al receptor de pruebas». **Decisión:** correlacionar origen/destino, volumen, hashes y accesos; evaluar el equivalente jurídico si fueran datos personales reales; registrar certeza e incertidumbre.

## Incidente adicional 3 — persistencia todavía activa

**Administración:** «La tarea programada reaparece tras restaurar comunicaciones». **Decisión:** mantener contención, identificar el mecanismo de reproducción y credenciales, no reincorporar el equipo a producción hasta validar erradicación.

## Incidente adicional 4 — presión de dirección

**Dirección:** «Hay que recuperar todos los servicios inmediatamente». **Respuesta razonada:** restauración gradual desde entorno limpio, priorización de servicios, ventanas de validación y aceptación documentada del riesgo residual. No reactivar un sistema aún comprometido solo para acelerar la continuidad.

## Acta final (pendiente de completar)

| Decisión | Responsable | Justificación | Evidencia | Estado |
|---|---|---|---|---|
| Contener estación | Coordinación/sistemas | Reducir exposición | EV-___ | Pendiente |
| Investigar transferencia | Analista | Confirmar alcance | EV-___ | Pendiente |
| Evaluar notificación | Privacidad | RGPD | EV-___ | Pendiente |
| Recuperación gradual | Sistemas/dirección | Continuidad sin reinfección | EV-___ | Pendiente |
