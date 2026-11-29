# Enunciado del caso: intrusión en Nexora Solutions S.L.

## Contexto

Nexora Solutions S.L. es una empresa ficticia española de servicios tecnológicos con 40 empleados. Mantiene un dominio Active Directory y recursos SMB internos con documentación de proyectos, facturas y expedientes ficticios de clientes. Un equipo del departamento de soporte tiene acceso remoto RDP habilitado y dos interfaces de red; una conecta con la zona de acceso remoto y otra con el segmento corporativo.

## Incidente simulado

Una cuenta ficticia de soporte ha sido comprometida por un atacante (las credenciales se entregan en el guion; **no se roba ni fuerza ninguna contraseña real**). El atacante entra por RDP, reconoce el equipo y los recursos del dominio, aprovecha una tarea de mantenimiento preparada con permisos excesivos para demostrar escalada **local** mediante una acción inocua, configura persistencia benigna y accede a información ficticia de clientes alojada en carpetas compartidas indebidamente permisivas. Posteriormente transfiere una selección de documentos ficticios a un servidor receptor en la VM de Kali y realiza una prueba reversible de cifrado de archivos de laboratorio.

Las defensas observan accesos remotos anómalos, creación de tareas, modificaciones de archivos, conexiones y accesos SMB. La empresa carece de un procedimiento formal de incidentes.

## Rol y misión

El alumno actúa como responsable del equipo de respuesta y debe demostrar: identificación de amenazas, preparación, detección, clasificación, preservación de evidencias, análisis de alcance, reconstrucción temporal, contención, erradicación, recuperación validada, notificación y lecciones aprendidas.

## Premisas verificables

- Debe existir evidencia real para afirmar éxito de cada fase.
- La sospecha de exfiltración del relato no demuestra por sí sola una brecha de datos real.
- Solo se usan datos inventados y máquinas controladas. El servidor AD no se compromete como Domain Admin.
- La simulación de cifrado no usa malware ni se propaga.
- Se mantiene la rúbrica de los seis apartados del profesor, incorporando las actividades adicionales del enunciado original como prácticas o material complementario cuando correspondan.

## Preguntas que responderá el informe

1. ¿Cuál fue el vector de acceso y por qué se permitió?
2. ¿Qué identidades, sistemas y archivos estaban en riesgo?
3. ¿Qué registros confirman cada fase, y cuáles son solo hipótesis?
4. ¿Qué contención detiene la amenaza sin destruir evidencias innecesariamente?
5. ¿Cómo garantizar una recuperación sin reintroducir el acceso indebido?
6. ¿Qué obligaciones de privacidad y qué CERT/CSIRT son pertinentes?
7. ¿Qué medidas preventivas disminuirían la probabilidad y el impacto de una repetición?
