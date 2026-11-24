# 1. Prevención y concienciación

**Empresa:** Nexora Solutions S.L. (ficticia, 40 empleados).  
**Incidente del ejercicio:** acceso no autorizado por RDP utilizando una cuenta comprometida. Después se simulan acciones sobre el equipo afectado y el acceso indebido a documentos compartidos.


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

## 1.3. Plan de formación y concienciación

| Actividad | Contenido | Cuándo |
|---|---|---|
| Sesión inicial (45 minutos) | Contraseñas, MFA, bloqueo de equipos y trabajo remoto. | Al comenzar el plan y para nuevas incorporaciones. |
| Taller práctico (30 minutos) | Cómo detectar un phishing, revisar enlaces y comunicar sospechas. | Cada seis meses. |
| Recordatorio breve (15 minutos) | Qué hacer si se detecta una alerta o posible intrusión. | Cada trimestre. |

## 1.4. Cartel de phishing y guía de buenas prácticas

Se han preparado dos materiales independientes dentro de esta misma carpeta:

- **`cartel-phishing.pdf`** (y su versión editable `cartel-phishing.md`): ayuda a reconocer correos falsos y explica qué hacer antes de abrir un enlace o archivo.
- **`guia-buenas-practicas.md`**: resume las principales normas para proteger las cuentas, los equipos y los documentos.

Aunque el incidente principal **no comienza por phishing**, el cartel se incluye porque el enunciado lo exige y porque el phishing sigue siendo una amenaza para cualquier empresa.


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

## 1.5. Conclusión

La empresa podría reducir el riesgo de una intrusión como la del ejercicio protegiendo las cuentas, limitando el acceso remoto, aplicando permisos mínimos, manteniendo copias de seguridad y formando a sus empleados. Estas medidas no eliminan todos los ataques, pero dificultan que una intrusión tenga consecuencias graves.
