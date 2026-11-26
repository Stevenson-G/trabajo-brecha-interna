# 3. Investigación y análisis

La investigación se centra en el acceso inicial por RDP, las acciones realizadas desde `NX-WS01`, los accesos a recursos SMB y la posible transferencia de documentos ficticios. En esta adaptación del caso, el análisis de la sesión remota **sustituye al análisis del correo y del adjunto del escenario original**.

## 3.1. Evidencias y conservación

| Evidencia | Procedencia | Para qué sirve |
|---|---|---|
| Registros de inicio de sesión | `NX-WS01` y `NX-DC01` | Identificar cuenta, hora y tipo de acceso |
| Procesos y tareas programadas | `NX-WS01` | Comprobar acciones y posible persistencia |
| Accesos SMB y permisos | `NX-DC01` | Determinar qué documentación pudo consultarse |
| Captura de tráfico y registro del receptor | Windows 11 y Kali | Analizar las conexiones y la transferencia simulada |
| Archivo original y copia | Windows y Kali | Verificar integridad con SHA-256 |

Se anotará la hora y zona horaria de cada sistema, se conservarán los registros originales y el análisis se realizará sobre copias. Los movimientos de evidencias se documentan en la [cadena de custodia](cadena-custodia.csv).

## 3.2. Investigación de la intrusión

**Prueba I-01. Acceso inicial.** Contrastar el registro del inicio de sesión RDP con la cuenta `soporte.externo`, la dirección de origen y la hora de la conexión.

**Prueba I-02. Actividad dentro del equipo.** Identificar procesos, tareas y accesos a archivos relacionados con el recorrido simulado del atacante.

**Prueba I-03. Conexiones y transferencia.** Comparar el tráfico RDP (TCP 3389), SMB (TCP 445) y la transferencia controlada de un documento ficticio desde Windows 11 hacia Kali. Una conexión por sí sola no demuestra que se hayan extraído datos.

| Prueba | Registro o archivo examinado | Hallazgo observado | Evidencia/captura |
|---|---|---|---|
| I-01 · RDP | — | — | — |
| I-02 · Actividad y SMB | — | — | — |
| I-03 · Transferencia | — | — | — |

## 3.3. Prueba SHA-256

El cálculo del hash permite comparar el contenido de un archivo original y su copia. En `NX-DC01`, con un archivo ficticio:

```powershell
Get-FileHash -Path 'C:\Nexora\Datos\Clientes\clientes.txt' -Algorithm SHA256
```

En Kali se puede calcular el hash de la copia recibida:

```bash
sha256sum clientes.txt
```

| Archivo | SHA-256 obtenido | Coincidencia | Evidencia |
|---|---|---|---|
| Original en Windows | — | — | — |
| Copia recibida en Kali | — | — | — |

La coincidencia de hashes aporta una comprobación de integridad, pero no identifica por sí sola al autor de una acción.

## 3.4. Reconstrucción del incidente

Las acciones comprobadas se ordenarán por fecha y hora en la [línea temporal](linea-temporal.csv). Cada conclusión del análisis deberá apoyarse en un registro, archivo o captura real de las pruebas realizadas.
