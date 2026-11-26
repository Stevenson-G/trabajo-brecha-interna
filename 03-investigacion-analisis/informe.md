# 3. Investigación y análisis

**Caso:** posible acceso no autorizado mediante RDP a `NX-WS01` con la cuenta `soporte.externo`. Las actividades pendientes no se presentan como realizadas.

## 3.1. Evidencias que sería necesario recopilar

| Evidencia necesaria | Procedencia | Utilidad para la investigación |
|---|---|---|
| Registros de autenticación y sesiones RDP | `NX-WS01` y `NX-DC01` | Determinar cuenta, fecha, origen y tipo de acceso |
| Registros y permisos de las carpetas SMB | `NX-DC01` | Comprobar qué recurso se consultó y si existían permisos inadecuados |
| Registros de firewall y captura de tráfico | Windows y Kali | Analizar conexiones, direcciones, protocolos y horarios |
| Información de procesos y tareas, si existen | `NX-WS01` | Identificar actividades o persistencia sospechosas |
| Copia del archivo ficticio investigado | Windows y Kali | Comparar contenido mediante SHA-256 |

## 3.2. Cómo preservaría la integridad

Primero identificaría y anotaría el origen, la fecha y la hora de cada evidencia. Exportaría los registros y trabajaría sobre **copias**, evitando modificar los originales. Guardaría las copias en una ubicación con acceso restringido y calcularía su **SHA-256** para poder comprobar posteriormente si han cambiado. Si necesitara trasladar una evidencia, conservaría el archivo sin modificar y comprobaría de nuevo el hash. Una captura de pantalla ayuda a explicar una prueba, pero no sustituye al registro original cuando este puede conservarse.

## 3.3. Cómo documentaría la cadena de custodia

A cada evidencia le asignaría un identificador, por ejemplo `EV-01`, y anotaría **qué se recogió, de qué equipo procede, quién lo obtuvo, cuándo y cómo se extrajo**. También registraría su ubicación de almacenamiento, el tamaño y el hash SHA-256 cuando corresponda. Cada vez que la evidencia cambiase de responsable o ubicación, dejaría constancia de **quién la entrega, quién la recibe, la fecha, la hora y el motivo**. Antes y después del traslado comprobaría su integridad. Así podría justificarse su recorrido desde la obtención hasta el análisis o la presentación.

**El enunciado pide explicar este procedimiento, no confeccionar un registro de custodia real.** Por ello no se incluye una plantilla CSV adicional.

## 3.4. Investigación del correo electrónico y archivo malicioso

El enunciado exige esta actividad expresamente, aunque el **vector de entrada de nuestro incidente sea RDP**. Para cumplirlo sin modificar la historia del ataque, se documentará **como comprobación complementaria e independiente** un mensaje sospechoso y el informe público de análisis de un archivo malicioso. No se ejecutará ni descargará malware al laboratorio.

Se examinarán el remitente, las cabeceras, los enlaces o indicadores del correo y la identificación/hash del archivo reportado. Se distinguirá qué datos provienen del mensaje y cuáles de fuentes públicas. **Pendiente:** elegir un caso documentado, efectuar la investigación y adjuntar resultados. No se afirmará que ese correo causó la intrusión de Nexora.

| Comprobación requerida | Resultado de la investigación | Fuente o evidencia |
|---|---|---|
| Remitente, cabeceras y posibles suplantaciones del correo | Pendiente | — |
| Archivo señalado como malicioso: nombre, hash y comportamiento documentado | Pendiente | — |
| Valoración conjunta del correo y del archivo | Pendiente | — |

## 3.5. Análisis de conexiones sospechosas

En la prueba autorizada se compararán **origen, destino, puerto, protocolo y hora** de las conexiones con los eventos del sistema. Se investigarán RDP (`3389/TCP`), SMB (`445/TCP`) y, si se realiza, la transferencia controlada de un archivo ficticio. La presencia de una conexión no basta por sí sola para demostrar exfiltración: hay que contrastarla con el archivo y el resto de registros.

| Actividad de laboratorio | Conexión / registro identificado | Resultado observado | Captura |
|---|---|---|---|
| Inicio de sesión RDP desde Kali hacia `NX-WS01` | — | — | — |
| Consulta de recursos SMB desde `NX-WS01` hacia `NX-DC01` | — | — | — |
| Transferencia de archivo ficticio desde `NX-WS01` hacia Kali | — | — | — |

## 3.6. Cálculo de SHA-256 y su utilidad

En `NX-DC01` se calculará el SHA-256 de un archivo de prueba:

```powershell
Get-FileHash 'C:\Nexora\Datos\Clientes\clientes.txt' -Algorithm SHA256
```

En Kali, **si se ha recibido una copia autorizada del mismo archivo**, se comprobará con:

```bash
sha256sum clientes.txt
```

| Archivo | SHA-256 obtenido | Evidencia |
|---|---|---|
| Original en Windows | — | — |
| Copia recibida en Kali | — | — |

Si ambos hashes coinciden, el contenido de los archivos coincide con una probabilidad extremadamente alta. El hash permite **verificar integridad**, pero no demuestra por sí solo quién realizó la copia ni que hubiera un ataque real.

**Límite del laboratorio:** Kali no se conecta directamente a `NX-DC01`; la copia, si se realiza, deberá pasar por `NX-WS01` con los permisos configurados para la prueba.
