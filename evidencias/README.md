# Evidencias del laboratorio

Las capturas de esta carpeta están **sin anotaciones** y proceden de las imágenes y del PDF aportados por el autor, sin generar imágenes nuevas. Se obtuvieron durante el laboratorio autorizado de Nexora Solutions S.L. Se incluyen en los informes donde corresponde a los requisitos del profesor. No muestran un incidente real fuera del entorno de pruebas.

| ID | Evidencia | Apartado del informe | Captura original |
|---|---|---|---|
| E01 | Comprobación de acceso a carpetas SMB | [2. Detección](../02-deteccion-auditoria/informe.md#e01--comprobación-de-permisos-smb) | [E01_permisos_SMB.png](E01_permisos_SMB.png) |
| E02 | Sesión RDP desde Kali con `soporte.externo` | [2. Detección](../02-deteccion-auditoria/informe.md#e02--acceso-rdp-desde-kali) | [Inicio](E02a_inicio_RDP.jpeg) · [Sesión confirmada](E02b_sesion_RDP.jpeg) |
| E03 | Evento de seguridad 4624, tipo 10 | [2. Detección](../02-deteccion-auditoria/informe.md#e03--registro-de-inicio-de-sesión-rdp) | [E03_evento_4624.png](E03_evento_4624.png) |
| E04 | Reconocimiento de cuentas y recursos del dominio | [3. Investigación](../03-investigacion-analisis/informe.md#e04--reconocimiento-de-cuentas-y-recursos-compartidos) | [E04_reconocimiento_AD_SMB.png](E04_reconocimiento_AD_SMB.png) |
| E05 | Conexión TCP RDP activa | [2. Detección](../02-deteccion-auditoria/informe.md#e05--análisis-de-conexión-rdp) | [E05_conexion_RDP.png](E05_conexion_RDP.png) |
| E06 | Cálculo del SHA-256 de un archivo ficticio | [3. Investigación](../03-investigacion-analisis/informe.md#e06--cálculo-de-hash-sha-256) | [E06_hash_SHA256.png](E06_hash_SHA256.png) |

## Indicaciones para resaltar cada captura

Si quieres añadir flechas o recuadros con Paint o una herramienta similar, hazlo sobre **una copia de la imagen original**. Mantén los comandos y resultados intactos: no alteres ni reconstruyas el contenido de las consolas. No es necesario crear ninguna evidencia adicional.

| Captura | Partes que conviene señalar |
|---|---|
| **E01** | `nexora\soporte.externo`; `\\NX-DC01\Publico` con `aviso.txt`; `\\NX-DC01\Clientes` con «Acceso denegado» |
| **E02a** | Comando `xfreerdp`, IP `172.16.50.20` y usuario de dominio. La pantalla inicial **no demuestra por sí sola una sesión completada** |
| **E02b** | `whoami` → `nexora\soporte.externo`; `hostname` → `NX-WS01`; ventana FreeRDP sobre Kali |
| **E03** | `Evento: 4624`, `TipoInicio: 10`, `Usuario: soporte.externo`, `IPOrigen: 172.16.50.10` |
| **E04** | Lista devuelta por `net user /domain`; `net view \\NX-DC01`; carpetas `Publico`, `Clientes`, `Finanzas`, `Proyectos` |
| **E05** | Conexión `172.16.50.20:3389` ↔ `172.16.50.10:35576`; `ESTABLISHED`; PID `7608` |
| **E06** | `Get-FileHash`; algoritmo `SHA256`; huella hexadecimal; ruta de `aviso.txt` |

**Publicación:** revisa las capturas antes de subirlas a GitHub y elimina información sensible si la hubiera. Los archivos de la carpeta son solo pruebas de laboratorio; las explicaciones están escritas debajo de cada imagen en los apartados 2 y 3. No se ha creado ninguna imagen nueva ni se han anotado automáticamente las originales.
