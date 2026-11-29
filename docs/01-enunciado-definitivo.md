# Enunciado del caso: intrusión en Nexora Solutions S.L.

## Contexto

Nexora Solutions S.L. es una empresa ficticia española de servicios tecnológicos con 40 empleados. Mantiene un dominio Active Directory y recursos SMB internos con documentación de proyectos, facturas y expedientes ficticios de clientes. Un equipo del departamento de soporte tiene acceso remoto RDP habilitado y dos interfaces de red; una conecta con la zona de acceso remoto y otra con el segmento corporativo.

## Incidente simulado

**Situación de partida:** se representa el uso no autorizado de la cuenta ficticia `soporte.externo`, cuyas credenciales se conocen como parte del guion del laboratorio; **no se ha robado ni forzado ninguna contraseña real**. Desde Kali se inicia una sesión RDP en `NX-WS01`, se enumeran usuarios y recursos SMB y se estudian los registros y las comunicaciones asociadas.

**Fases planteadas en el guion, pero no acreditadas:** una posible escalada local mediante una tarea de mantenimiento insegura, persistencia benigna, acceso indebido a carpetas de clientes, transferencia simulada de archivos y cifrado reversible de documentos ficticios. Estas posibilidades se utilizan únicamente para razonar la detección, la respuesta y la recuperación. **No se realizaron ni se presentan como hechos demostrados.** La comprobación E01, de hecho, muestra que `soporte.externo` tenía acceso a `Publico`, pero no a `Clientes`.

**Resultados técnicos demostrados:** E01–E06 documentan la configuración de permisos comprobada, acceso RDP desde Kali, evento 4624 de tipo 10, reconocimiento de usuarios y compartidos, conexión TCP 3389 y cálculo SHA-256. No se ha demostrado escalada, persistencia, exfiltración, cifrado malicioso ni compromiso administrativo del controlador de dominio.

Las defensas observan accesos remotos anómalos, creación de tareas, modificaciones de archivos, conexiones y accesos SMB. La empresa carece de un procedimiento formal de incidentes.

## Rol y misión

El alumno actúa como responsable del equipo de respuesta y debe demostrar: identificación de amenazas, preparación, detección, clasificación, preservación de evidencias, análisis de alcance, reconstrucción temporal, contención, erradicación, recuperación validada, notificación y lecciones aprendidas.

## Premisas verificables

- Debe existir evidencia real para afirmar éxito de cada fase.
- La sospecha de exfiltración del relato no demuestra por sí sola una brecha de datos real.
- Solo se usan datos inventados y máquinas controladas. El servidor AD no se compromete como Domain Admin.
- Si se planteara una simulación de cifrado como ampliación autorizada, no usaría malware ni técnicas propagables; **no forma parte de las pruebas ejecutadas**.
- Se mantiene la rúbrica de los seis apartados del profesor, incorporando las actividades adicionales del enunciado original como prácticas o material complementario cuando correspondan.

## Preguntas que responderá el informe

1. ¿Cuál fue el vector de acceso y por qué se permitió?
2. ¿Qué identidades, sistemas y archivos estaban en riesgo?
3. ¿Qué registros confirman cada fase, y cuáles son solo hipótesis?
4. ¿Qué contención detiene la amenaza sin destruir evidencias innecesariamente?
5. ¿Cómo garantizar una recuperación sin reintroducir el acceso indebido?
6. ¿Qué obligaciones de privacidad y qué CERT/CSIRT son pertinentes?
7. ¿Qué medidas preventivas disminuirían la probabilidad y el impacto de una repetición?
