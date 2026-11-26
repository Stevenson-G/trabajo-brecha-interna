# 1. Prevención y concienciación

Nexora Solutions S.L. es una empresa ficticia de servicios tecnológicos con 40 empleados. El incidente estudiado consiste en el acceso no autorizado a un equipo corporativo mediante RDP con la cuenta `soporte.externo`. Las medidas de prevención se centran en evitar el uso indebido de cuentas y limitar el acceso a los documentos.

## 1.1. Riesgos y amenazas

| Riesgo | Medida preventiva |
|---|---|
| Robo o uso indebido de credenciales | Contraseñas únicas, MFA cuando esté disponible y revisión de cuentas |
| Acceso remoto no autorizado | Restringir los usuarios y equipos que pueden utilizar RDP |
| Permisos excesivos en carpetas | Asignar acceso solo a los grupos que lo necesitan |
| Malware o alteración de archivos | Mantener Defender, actualizaciones y copias de seguridad |
| Phishing | Enseñar a identificar mensajes y enlaces sospechosos |

## 1.2. Normas básicas para los puestos de trabajo

1. Usar cuentas individuales y no compartir contraseñas.
2. Bloquear el equipo al abandonar el puesto (`Windows + L`).
3. No desactivar el antivirus, el firewall ni las actualizaciones.
4. Acceder únicamente a los documentos necesarios para el trabajo.
5. Utilizar RDP solo cuando el departamento informático lo autorice.
6. Avisar a informática ante inicios de sesión extraños o solicitudes inesperadas de credenciales.

## 1.3. Plan de concienciación

| Actividad | Destinatarios | Frecuencia | Comprobación |
|---|---|---|---|
| Formación básica sobre cuentas y acceso remoto | Toda la plantilla | Incorporación | Preguntas breves |
| Taller de identificación de phishing | Toda la plantilla | Semestral | Ejemplo de correo sospechoso |
| Recordatorio sobre comunicación de incidentes | Toda la plantilla | Trimestral | Ejercicio de aviso a informática |

Se han elaborado el [cartel de phishing](cartel-phishing.md) y la [guía de buenas prácticas](guia-buenas-practicas.md) como materiales para empleados.

## 1.4. Utilidad de la criptografía

| Concepto solicitado | Utilidad |
|---|---|
| Cifrado simétrico | Protege documentos mediante una clave compartida para cifrar y descifrar |
| Cifrado asimétrico | Utiliza un par de claves pública y privada |
| Función hash | Permite comprobar si el contenido de un archivo ha cambiado |
| Certificado digital | Vincula una identidad con una clave pública |
| Firma electrónica | Permite firmar electrónicamente; la firma digital criptográfica puede verificar integridad y autoría |
| PKI | Organiza la emisión y gestión de certificados digitales |
| Diffie-Hellman | Permite acordar un secreto compartido para establecer claves de comunicación |

## 1.5. Comprobación en el laboratorio

La prevención también se ilustra mediante una consulta de la política de contraseñas del dominio y del estado del firewall de Windows. Estas comprobaciones muestran la configuración existente; **no demuestran que la empresa haya implantado todas las medidas recomendadas**.

| Comprobación | Equipo y comando | Resultado observado | Captura |
|---|---|---|---|
| Política de contraseñas | `NX-DC01`: `Get-ADDefaultDomainPasswordPolicy` | — | — |
| Estado del firewall | `NX-WS01`: `Get-NetFirewallProfile` | — | — |

Los resultados y las capturas de esta tabla se completan exclusivamente con salidas reales del laboratorio.
