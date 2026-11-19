# 1. Prevención y concienciación

**Empresa:** Nexora Solutions S.L. (ficticia, 40 empleados).  
**Incidente del ejercicio:** acceso no autorizado por RDP utilizando una cuenta comprometida. Después se simulan acciones sobre el equipo afectado y el acceso indebido a documentos compartidos.

Este apartado recoge las medidas básicas que la empresa debería haber aplicado para prevenir el incidente. **Son propuestas**, no controles que ya hayamos instalado o probado.

## 1.1. Principales riesgos y amenazas

| Riesgo o amenaza | Qué puede ocurrir | Prevención recomendada |
|---|---|---|
| Robo de contraseñas | Alguien accede a la cuenta de un empleado. | Contraseñas únicas, MFA y revisión de cuentas. |
| Acceso remoto inseguro (RDP) | Un atacante entra en un ordenador de la empresa. | Restringir RDP a accesos autorizados y registrar las conexiones. |
| Permisos excesivos | Una cuenta puede leer carpetas que no necesita. | Dar acceso solo a los documentos necesarios para cada puesto. |
| Configuraciones incorrectas | Una tarea de mantenimiento permite ejecutar acciones con más privilegios. | Revisar los permisos de usuarios, scripts y tareas programadas. |
| Malware y ransomware | Pueden alterarse o quedar inaccesibles los archivos. | Antivirus, actualizaciones y copias de seguridad verificadas. |
| Phishing | Un empleado revela datos o abre un archivo peligroso. | Formación para reconocer mensajes sospechosos. |
| Falta de vigilancia y respuesta | El ataque tarda más en detectarse y resolverse. | Activar registros y establecer a quién avisar en caso de incidente. |

En **Nexora Solutions**, los riesgos más relacionados con el ataque son las credenciales comprometidas, RDP mal protegido, los permisos excesivos y la falta de detección. No es necesario calcular puntuaciones de riesgo para describirlos en este ejercicio.

## 1.2. Normas de seguridad para los puestos de trabajo

La empresa comunicará estas normas a los empleados:

1. Utilizar una cuenta personal y no compartir contraseñas.
2. Activar la autenticación multifactor (MFA) cuando el sistema lo permita.
3. Bloquear el equipo al ausentarse (`Windows + L`).
4. Mantener Windows y los programas actualizados; no desactivar el antivirus ni el firewall.
5. No instalar aplicaciones ni abrir adjuntos desconocidos sin autorización.
6. Acceder a la red de la empresa únicamente mediante los sistemas de acceso remoto autorizados.
7. No copiar datos de clientes a dispositivos o servicios personales.
8. Acceder solo a las carpetas necesarias para realizar el trabajo.
9. Avisar al departamento de informática ante accesos extraños, archivos modificados o alertas de seguridad.

**Aplicación al incidente:** con MFA y un acceso remoto restringido, una contraseña filtrada por sí sola no debería ser suficiente para entrar; con permisos mínimos, se reduciría el acceso indebido a carpetas compartidas.

## 1.3. Plan de formación y concienciación

**Objetivo:** que los 40 empleados sepan reconocer incidentes frecuentes y actuar correctamente.

| Actividad | Contenido | Cuándo |
|---|---|---|
| Sesión inicial (45 minutos) | Contraseñas, MFA, bloqueo de equipos y trabajo remoto. | Al comenzar el plan y para nuevas incorporaciones. |
| Taller práctico (30 minutos) | Cómo detectar un phishing, revisar enlaces y comunicar sospechas. | Cada seis meses. |
| Recordatorio breve (15 minutos) | Qué hacer si se detecta una alerta o posible intrusión. | Cada trimestre. |

La formación se impartirá con ejemplos sencillos y demostraciones sin utilizar cuentas ni datos reales. Se entregarán el cartel y la guía de buenas prácticas preparados para este ejercicio.

**Cómo comprobar si funciona:** al terminar cada sesión se realizará un cuestionario breve. En el taller de phishing se mostrará un correo ficticio y se preguntará qué señales lo hacen sospechoso y cómo comunicarlo. Si los empleados fallan en algún tema, se reforzará en la siguiente sesión.

## 1.4. Cartel de phishing y guía de buenas prácticas

Se han preparado dos materiales independientes dentro de esta misma carpeta:

- **`cartel-phishing.pdf`** (y su versión editable `cartel-phishing.md`): ayuda a reconocer correos falsos y explica qué hacer antes de abrir un enlace o archivo.
- **`guia-buenas-practicas.md`**: resume las principales normas para proteger las cuentas, los equipos y los documentos.

Aunque el incidente principal **no comienza por phishing**, el cartel se incluye porque el enunciado lo exige y porque el phishing sigue siendo una amenaza para cualquier empresa.

## 1.5. Conceptos de criptografía y su utilidad

| Concepto | Explicación sencilla | Ejemplo de uso en la empresa |
|---|---|---|
| **Cifrado simétrico** | Utiliza la misma clave secreta para cifrar y descifrar información. | AES para proteger documentos y copias de seguridad. |
| **Cifrado asimétrico** | Utiliza una clave pública y otra privada. | Cifrar información para que solo el destinatario con la clave privada pueda leerla. |
| **Hash** | Calcula una huella digital de un archivo. Si el contenido cambia, normalmente cambia también el resultado. | Calcular SHA-256 antes y después de copiar una evidencia para comprobar su integridad. |
| **Certificado digital** | Relaciona una identidad con una clave pública y permite verificarla mediante una firma de una entidad de confianza. | Comprobar la identidad de un servidor al utilizar HTTPS. |
| **Firma electrónica (firma digital criptográfica)** | Permite comprobar quién ha firmado digitalmente un documento y si ha cambiado desde la firma, siempre que la clave y la identidad se hayan verificado correctamente. | Firmar electrónicamente un informe de la empresa. |
| **PKI** | Infraestructura que emite, gestiona y revoca certificados digitales. | Gestionar certificados de servidores y usuarios. |
| **Diffie-Hellman** | Método para acordar un secreto compartido a través de una comunicación; por sí solo no verifica la identidad de las partes. | Establecimiento seguro de claves en protocolos de comunicación como TLS con intercambio autenticado. |

Estas tecnologías tienen funciones diferentes: **el cifrado protege la confidencialidad**, **los hashes ayudan a comprobar la integridad**, y **los certificados y las firmas permiten verificar identidades y autenticidad**, según cómo se implementen.

### Práctica que realizaremos cuando esté disponible el laboratorio

En Kali o Windows calcularemos el SHA-256 de un archivo ficticio, cambiaremos su contenido y repetiremos el cálculo.

En Windows (PowerShell):

```powershell
Get-FileHash -Path .\archivo-prueba.txt -Algorithm SHA256
```

En Kali Linux:

```bash
sha256sum archivo-prueba.txt
```

**Resultado pendiente:** todavía no hemos ejecutado esta prueba. Cuando la realicemos, incluiremos una captura, ambos valores hash y una breve explicación del cambio.

## 1.6. Conclusión

La empresa podría reducir el riesgo de una intrusión como la del ejercicio protegiendo las cuentas, limitando el acceso remoto, aplicando permisos mínimos, manteniendo copias de seguridad y formando a sus empleados. Estas medidas no eliminan todos los ataques, pero dificultan que una intrusión tenga consecuencias graves.
