# Estado de las pruebas del laboratorio

Esta tabla identifica **únicamente las actividades ya verificadas con capturas** y las acciones exigidas que quedan pendientes. No se ha realizado un ataque real ni se afirma haber ejecutado pruebas opcionales.

| ID | Actividad | Evidencia | Estado |
|---|---|---|---|
| E01 | Comprobación de permisos sobre SMB | `evidencias/E01_permisos_SMB.png` | Realizada |
| E02 | Sesión RDP desde Kali a NX-WS01 | `evidencias/E02a_inicio_RDP.jpeg` y `E02b_sesion_RDP.jpeg` | Realizada |
| E03 | Evento 4624, tipo 10, usuario e IP de origen | `evidencias/E03_evento_4624.png` | Realizada |
| E04 | Enumeración de usuarios y recursos compartidos | `evidencias/E04_reconocimiento_AD_SMB.png` | Realizada |
| E05 | Conexión TCP 3389 establecida | `evidencias/E05_conexion_RDP.png` | Realizada |
| E06 | SHA-256 de `aviso.txt` | `evidencias/E06_hash_SHA256.png` | Realizada |
| — | Consulta OSINT pública independiente del laboratorio | Apartado 2.5 y `fuentes/registro-consultas.md` | Documentada con fuente CERT Polska de 2023 |
| — | Diseñar aislamiento, contención y recuperación | Apartado 4 | Procedimiento redactado; **no ejecutado** |
| — | Analizar correo y archivo sospechoso | Apartado 3.3 | Investigación documental; **sin examen directo** de una muestra |

La investigación OSINT pública no puede atribuir reputación externa a IP privadas del laboratorio. El correo/archivo malicioso figura en el enunciado original: se incluye un caso documental separado, pero **si el docente exige inspeccionar la muestra original, esa actividad sigue pendiente**. El RDP no sustituye automáticamente este requisito.

Se deben conservar las imágenes originales; cualquier anotación posterior se hará sobre una copia, sin alterar los resultados visibles.
