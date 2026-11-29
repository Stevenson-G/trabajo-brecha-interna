# 3. Investigación y análisis

La investigación del incidente **simulado** busca documentar el acceso RDP a `NX-WS01`, los recursos que pudieron enumerarse y los registros disponibles. No se ha demostrado transferencia de información ni modificación maliciosa de archivos.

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

**Cómo se documentaría la cadena de custodia:** anotaríamos, para cada evidencia, su identificador, origen, fecha y hora de recogida, persona responsable, método utilizado, ubicación de la copia protegida, hash SHA-256 y cualquier transferencia de custodia (a quién, cuándo y con qué motivo). El profesor solicita **explicar el procedimiento**, por lo que no se presenta un registro de custodia cumplimentado. Solo publicamos capturas de prueba revisadas, sin secretos ni datos personales reales.

## 3.3. Análisis del correo y el adjunto sospechosos

**Pendiente de resolver académicamente:** el enunciado original exige investigar un correo electrónico y un archivo malicioso, pero el vector inicial de nuestro caso es RDP. No se ha realizado ese análisis ni se presenta como completado. Si el docente acepta la adaptación al caso RDP, se conservará aquí la justificación; si exige la actividad literal, habrá que investigarla de forma separada y con material inocuo.

Si debe realizarse la actividad literal, se revisarían remitente, dominio, cabeceras, enlaces y características del adjunto, **sin ejecutar archivos desconocidos**. Aquí no se inventan hallazgos.

## 3.4. Análisis de las conexiones sospechosas

Se ha observado la sesión RDP entre Kali y Windows 11 mediante E03 y E05, y la enumeración de recursos SMB mediante E04. No existe todavía evidencia de exfiltración. Se comparan direcciones, puertos, hora y registros obtenidos para distinguir lo observado de lo hipotético.

Una conexión a TCP 3389 puede corresponder a RDP, y otra a TCP 445 puede corresponder a SMB; por sí solas no demuestran un compromiso. Para valorar una posible extracción se contrasta la captura con el registro del receptor y los archivos transferidos.

## 3.5. Cálculo y utilidad de SHA-256

SHA-256 genera un resumen de 256 bits que permite comparar el contenido de dos archivos. Si cambia un archivo, su hash será, con una probabilidad extremadamente alta, diferente. En análisis forense se utiliza para comprobar que una copia mantiene la misma información que el original.

**Comando utilizado en la prueba:**

```powershell
Get-FileHash -Path "\\NX-DC01\Publico\aviso.txt" -Algorithm SHA256 | Format-List
```

Se obtuvo un hash del archivo ficticio sin modificarlo. La captura E06 incluye el valor devuelto. El cálculo establece una referencia de comparación, pero no verifica por sí solo la integridad del archivo antes de esa medición.

## 3.6. Reconstrucción del incidente

Los hechos **observados** son la autenticación RDP, la enumeración de usuarios y recursos, la conexión TCP y el cálculo de hash, documentados en E02–E06. Una investigación real registraría su cronología con las horas de las fuentes correspondientes. No se atribuyen ejecuciones de tareas ni transferencias de archivos sin pruebas.


## 3.7. Capturas de investigación

### E04 — Reconocimiento de cuentas y recursos compartidos

![E04. Enumeración de usuarios de dominio y recursos de NX-DC01](../evidencias/E04_reconocimiento_AD_SMB.png)

**Procedimiento:** desde la sesión RDP de `soporte.externo` en NX-WS01 se ejecutaron `net user /domain` y `net view \\NX-DC01`.

**Resultado e interpretación:** se enumeraron cuentas del dominio y los recursos `Clientes`, `Finanzas`, `NETLOGON`, `Proyectos`, `Publico` y `SYSVOL`. Es una prueba de **descubrimiento de información**: listar recursos no significa tener permiso para abrir todos sus archivos, como demuestra E01.

### E06 — Cálculo de hash SHA-256

![E06. Cálculo SHA-256 del archivo aviso.txt](../evidencias/E06_hash_SHA256.png)

**Procedimiento:** desde PowerShell se ejecutó `Get-FileHash` con algoritmo `SHA256` sobre el archivo ficticio `\\NX-DC01\Publico\aviso.txt`.

**Resultado e interpretación:** se obtuvo una huella digital hexadecimal del contenido. Este valor puede compararse con un cálculo futuro para comprobar si el archivo sigue siendo idéntico. No acredita por sí solo que el archivo estuviese intacto antes de esta primera medición.

Las evidencias de acceso RDP (E02), evento de seguridad (E03) y conexión TCP (E05) se muestran en el [apartado 2](../02-deteccion-auditoria/informe.md#27-evidencias-del-laboratorio) para evitar repetir capturas.
