# 3. Investigación y análisis

Se investigará el acceso RDP a `NX-WS01`, la actividad de la cuenta `soporte.externo`, los recursos SMB y la transferencia ficticia de archivos. **Esta adaptación no cubre literalmente la investigación de correo y adjunto exigida en el enunciado original; requiere validación docente.**

## 3.1. Evidencias y preservación

| Evidencia | Origen | Qué permite comprobar |
|---|---|---|
| Inicio de sesión y autenticación | Seguridad de `NX-WS01` y `NX-DC01` | Quién accede y cuándo |
| Procesos y tareas, si se usan | `NX-WS01` | Acciones dentro del equipo |
| Permisos y registros de acceso SMB | `NX-DC01` | Acceso efectivo a documentación |
| Captura de red y archivo recibido | Kali / `NX-WS01` | Comunicación y transferencia |
| Hash SHA-256 | Original y copias de archivo | Coincidencia del contenido |

Para cada evidencia: anotar fecha, hora y zona horaria; guardar el original; calcular hash de la copia cuando proceda; registrar accesos y transferencias en [`cadena-custodia.csv`](cadena-custodia.csv). No modificar deliberadamente el original durante el análisis.

## 3.2. Actividades prácticas

| ID | Qué se hará | Resultado observado | Evidencia |
|---|---|---|---|
| I-01 | Identificar la sesión RDP y contrastar usuario/origen/hora | — | — |
| I-02 | Comparar permisos SMB con el acceso realmente conseguido | — | — |
| I-03 | Examinar tareas y procesos del equipo, si se reproducen | — | — |
| I-04 | Revisar conexiones RDP (3389), SMB (445) y transferencia ficticia | — | — |
| I-05 | Calcular SHA-256 del archivo antes y después de transferirlo | — | — |

**Limitación técnica:** Kali no debe conectarse directamente a `NX-DC01`. Si el archivo original reside en el servidor, el recorrido previsto es **SMB hacia `NX-WS01` y después transferencia controlada hacia Kali**. Una elevación de privilegios local en `NX-WS01` no concede permisos de dominio adicionales en el servidor.

## 3.3. SHA-256

Para comprobar el documento original alojado en `NX-DC01`:

```powershell
Get-FileHash 'C:\Nexora\Datos\Clientes\clientes.txt' -Algorithm SHA256
```

Cuando se haya copiado por el recorrido permitido hasta Kali:

```bash
sha256sum clientes.txt
```

| Archivo | SHA-256 observado | ¿Coincide? | Captura |
|---|---|---|---|
| Original en `NX-DC01` | — | — | — |
| Copia intermedia en `NX-WS01` | — | — | — |
| Archivo recibido en Kali | — | — | — |

Una coincidencia verifica el mismo contenido, no demuestra por sí sola quién lo copió. La cronología se registrará en [`linea-temporal.csv`](linea-temporal.csv).
