# Descripción del caso: Operación Brecha Interna

## Contexto de la empresa

Nexora Solutions S.L. es una empresa ficticia de servicios tecnológicos con 40 empleados. Utiliza Active Directory para administrar sus cuentas y mantiene documentación de proyectos, facturas y clientes en recursos compartidos SMB. Dispone de un puesto de soporte con acceso remoto mediante RDP.

## Antecedente real

El escenario toma como referencia las técnicas descritas en un aviso conjunto de las agencias FBI, CISA y ACSC sobre el grupo **BianLian**. El informe documenta el aprovechamiento de credenciales RDP válidas para entrar en organizaciones, el reconocimiento de redes y la extracción de información con fines de extorsión. Este antecedente permite explicar por qué el acceso remoto y los permisos de las cuentas representan riesgos empresariales reales.

**Nexora Solutions, sus personas y sus registros son ficticios.** No se atribuye el incidente simulado al grupo BianLian ni se afirma reproducir sus herramientas, su malware o la totalidad de su actividad.

## Desarrollo del incidente

Un tercero dispone de las credenciales de la cuenta de soporte `soporte.externo`. El origen de la contraseña se da por supuesto en el ejercicio: no se necesita robarla ni realizar ataques de fuerza bruta. Con esas credenciales, el tercero accede por RDP a `NX-WS01`, un puesto de soporte con visibilidad de la red interna.

Tras el acceso, inspecciona usuarios, servicios y carpetas compartidas de la empresa. Una tarea de mantenimiento con permisos deliberadamente inseguros permite representar una elevación **local** de privilegios mediante una acción inocua; una segunda tarea sirve para simular persistencia sin ejecutar malware. Un permiso excesivo sobre un recurso SMB permite acceder a documentos empresariales ficticios. Parte de esos documentos se transfiere a un receptor controlado en Kali y se realiza una prueba de cifrado reversible sobre copias.

En respuesta, el equipo de seguridad debe determinar el alcance mediante los registros, bloquear el acceso indebido, eliminar los mecanismos implantados, corregir los permisos, recuperar archivos y comprobar que los servicios legítimos siguen operativos.

## Alcance técnico

- `KALI-ATTACK`: equipo autorizado que representa el origen de la intrusión y recibe los datos ficticios.
- `NX-WS01`: puesto Windows 11 Pro al que se accede mediante RDP.
- `NX-DC01`: Windows Server 2025 que proporciona Active Directory, DNS y SMB.
- Redes internas aisladas `INT-EXT` y `INT-CORP`; dominio `ad.nexora.test`.

La lectura de archivos SMB no equivale a ejecutar código en el servidor ni a comprometer el controlador de dominio. El ejercicio emplea únicamente cuentas, documentos y máquinas autorizadas.

## Objetivo del trabajo

Identificar las causas del incidente, justificar su clasificación y gravedad, investigar accesos, tareas y comunicaciones, preservar evidencias, explicar la contención y recuperación, valorar las posibles obligaciones de notificación y representar una reunión de respuesta. La existencia de cada actividad técnica deberá acreditarse mediante registros o capturas obtenidos en el laboratorio.
