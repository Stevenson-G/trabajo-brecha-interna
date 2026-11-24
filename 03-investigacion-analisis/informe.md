# 3. Investigación y análisis

La investigación busca reconstruir el acceso no autorizado a `NX-WS01`, comprobar qué recursos internos se utilizaron y determinar si hubo transferencia o modificación de archivos. Las conclusiones deben basarse en evidencias del laboratorio, no únicamente en el relato del incidente.

## 3.1. Evidencias necesarias

| Evidencia | Origen | Utilidad |
|---|---|---|
| Eventos de inicio de sesión | `NX-WS01` y `NX-DC01` | Identificar cuentas, horas y tipos de acceso |
| Actividad de procesos y tareas | Windows y Sysmon | Reconocer ejecuciones no autorizadas y persistencia |
| Accesos a recursos compartidos | `NX-DC01` | Determinar carpetas y cuentas utilizadas |
| Captura de red | Wireshark o tcpdump | Examinar direcciones, protocolos y transferencias |
| Archivos ficticios originales y recuperados | Carpeta de pruebas | Comparar contenido e integridad |
| Configuración del equipo | Cuentas, permisos y firewall | Identificar qué debilidad permitió el incidente |

La adquisición de datos volátiles, como conexiones y procesos, se prioriza cuando es posible hacerlo sin aumentar el daño. Los archivos y registros originales se preservan y el análisis se efectúa sobre copias.

## 3.2. Integridad y cadena de custodia

Cada evidencia recibe un identificador y se registra su origen, fecha y hora con zona horaria, persona que la recoge y operaciones realizadas. Se conserva una copia original protegida y se calcula su hash SHA-256 para verificar que no cambia durante el traslado o el análisis.

La [cadena de custodia](cadena-custodia.csv) permite documentar quién ha tenido acceso a cada archivo y con qué finalidad. Para proteger la información, solo se publican en GitHub capturas y resultados revisados, sin contraseñas, datos personales reales ni volcados completos que puedan contenerlos.

## 3.3. Análisis del correo y el adjunto sospechosos

Como actividad complementaria de investigación se examina un **correo ficticio de phishing con un adjunto inocuo**. Esta práctica no modifica el vector de acceso principal del caso, que es RDP.

En el correo se revisan el remitente, el dominio, la dirección de respuesta, los encabezados, los enlaces y las señales de suplantación. En el adjunto se comprueban su nombre, extensión, tipo de archivo y hash, sin ejecutar contenido desconocido. Los hallazgos se relacionan con las técnicas de ingeniería social y la conservación de evidencias digitales.

## 3.4. Análisis de las conexiones sospechosas

El tráfico relevante del laboratorio incluye la sesión RDP entre Kali y Windows 11, los accesos SMB al servidor y la transferencia simulada de documentos ficticios al receptor de Kali. Se comparan direcciones, puertos, horas, conexiones y registros de las aplicaciones.

Una conexión a TCP 3389 puede corresponder a RDP, y otra a TCP 445 puede corresponder a SMB; por sí solas no demuestran un compromiso. Para valorar una posible extracción se contrasta la captura con el registro del receptor y los archivos transferidos.

## 3.5. Cálculo y utilidad de SHA-256

SHA-256 genera un resumen de 256 bits que permite comparar el contenido de dos archivos. Si cambia un archivo, su hash será, con una probabilidad extremadamente alta, diferente. En análisis forense se utiliza para comprobar que una copia mantiene la misma información que el original.

**En PowerShell:**

```powershell
Get-FileHash -Path '.\archivo-prueba.txt' -Algorithm SHA256
```

**En Kali Linux:**

```bash
sha256sum archivo-prueba.txt
```

La práctica consiste en calcular el hash de un archivo ficticio, modificar su contenido y volver a calcularlo. Los valores obtenidos se documentan junto con las capturas correspondientes. Un hash demuestra coincidencia de contenido, pero por sí solo no identifica al autor ni acredita la fecha de creación.

## 3.6. Reconstrucción del incidente

La línea temporal ordena la autenticación por RDP, la ejecución de tareas, el acceso a recursos SMB y las transferencias. Cada acontecimiento debe relacionarse con una evidencia identificada y con su hora real. De ese modo es posible separar actividades demostradas de sospechas y explicar el alcance del incidente.
