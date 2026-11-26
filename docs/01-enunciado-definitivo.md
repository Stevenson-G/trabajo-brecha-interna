# Escenario adaptado: Operación Brecha Interna

Nexora Solutions S.L. es una empresa ficticia de servicios tecnológicos con 40 empleados. El incidente comienza cuando un tercero utiliza las credenciales de la cuenta `soporte.externo` para acceder por RDP a la estación `NX-WS01`.

Desde ese equipo, el atacante realiza reconocimiento del dominio y comprueba qué carpetas compartidas puede consultar. El escenario incluye una tarea de mantenimiento mal protegida, una persistencia benigna y un permiso SMB excesivo que permite representar acciones no autorizadas. También se prevé la transferencia de un documento ficticio y, como comprobación complementaria de recuperación, el cifrado reversible de una copia de prueba.

La empresa investiga la actividad mediante los registros, corta el acceso, revoca las credenciales, corrige los permisos y comprueba que sus servicios legítimos funcionan.

**Laboratorio:** tres VM aisladas: `KALI-ATTACK`, `NX-WS01` (Windows 11 Pro) y `NX-DC01` (Windows Server 2025 con AD/DNS/SMB). Dominio: `ad.nexora.test`.

El caso toma como antecedente general técnicas documentadas en incidentes reales como BianLian. No supone que ese grupo haya atacado a Nexora ni reproduce malware real. Acceder mediante SMB a un archivo del servidor no equivale a comprometer el controlador de dominio.

El ejercicio conserva los seis apartados de la actividad docente. Al sustituir el acceso inicial por phishing por RDP, el análisis técnico del adjunto del caso inicial se reemplaza por la investigación de los registros de autenticación, las acciones del usuario y las conexiones. Se conserva el cartel de phishing exigido en prevención.
