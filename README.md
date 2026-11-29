# Operación Brecha Interna

**Trabajo práctico: Gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. · **Actividad:** servicios tecnológicos · **Plantilla:** 40 empleados

## Descripción del incidente

Nexora Solutions S.L. representa una intrusión **simulada** que comienza con el uso de credenciales de una cuenta de soporte remoto para acceder por RDP a Windows 11. Las pruebas realizadas hasta ahora confirman el inicio de sesión, el reconocimiento del dominio, el acceso permitido y denegado a distintos recursos SMB, una conexión RDP activa y el cálculo SHA-256 de un archivo ficticio. **No se afirma que hayan ocurrido una escalada de privilegios, persistencia, exfiltración ni cifrado de archivos.**

El objetivo del trabajo es analizar cómo prevenir el incidente, detectarlo, investigar sus evidencias, contenerlo y recuperar el entorno. La simulación utiliza **exclusivamente máquinas y datos ficticios**. El acceso a recursos compartidos del servidor no equivale a haber comprometido el controlador de dominio.

## Entorno del laboratorio

| Equipo | Sistema y función | Direcciones IP |
|---|---|---|
| `KALI-ATTACK` | Kali Linux; pruebas de acceso y análisis de tráfico | `172.16.50.10` |
| `NX-WS01` | Windows 11 Pro; estación utilizada en el incidente simulado | `172.16.50.20` y `10.20.30.20` |
| `NX-DC01` | Windows Server 2025; Active Directory, DNS y archivos SMB | `10.20.30.10` |

Las redes aisladas de VirtualBox son `INT-EXT` (`172.16.50.0/24`) e `INT-CORP` (`10.20.30.0/24`). El dominio de prueba es `ad.nexora.test`. Kali no tiene acceso directo al servidor y ninguna máquina vulnerable debe exponerse a la red doméstica ni a Internet.

## Contenido del trabajo

| Apartado | Contenido | Evaluación |
|---|---|---:|
| [1. Prevención y concienciación](01-prevencion-concienciacion/informe.md) | Riesgos, normas, formación, cartel y criptografía | 15 % |
| [2. Detección y auditoría](02-deteccion-auditoria/informe.md) | Clasificación, registros, herramientas y OSINT | 20 % |
| [3. Investigación y análisis](03-investigacion-analisis/informe.md) | Evidencias reales, análisis de conexión, custodia explicada, SHA-256 y caso documental complementario de correo malicioso | 20 % |
| [4. Respuesta y recuperación](04-respuesta-recuperacion/informe.md) | Contención, erradicación, restauración y ciberresiliencia | 20 % |
| [5. Notificación y organismos](05-notificacion-cert/informe.md) | Comunicación, AEPD y CERT/CSIRT | 15 % |
| [6. Simulación](06-simulacion/informe.md) | Reunión de respuesta y decisiones ante nuevos escenarios | 10 % |

Los materiales para empleados se incluyen en el apartado 1. La ficha de incidente está en el apartado 2; el apartado 3 explica cómo se documentaría la cadena de custodia sin elaborar un registro adicional. La arquitectura y las prácticas del laboratorio están recogidas en `docs/` y `laboratorio/`. Las fuentes bibliográficas se centralizan en [`fuentes/REFERENCIAS.md`](fuentes/REFERENCIAS.md).

## Alcance y evidencias

El caso empresarial es ficticio. Las conclusiones basadas en la actividad técnica del laboratorio deben respaldarse con capturas o registros obtenidos durante las pruebas. Las hipótesis del escenario no se presentan como resultados observados.

El repositorio no incluye contraseñas reales, malware ni datos personales auténticos. Las capturas de las pruebas están en [`evidencias/`](evidencias/README.md) y deben revisarse antes de publicarlas. El **informe principal editable en Markdown** está en [`entrega/informe-final.md`](entrega/informe-final.md), con portada, seis apartados, conclusiones, anexos, fuentes y capturas enlazadas. Se conserva también la [exportación PDF](entrega/informe-final.pdf) como formato complementario para la entrega docente.

## Evidencias prácticas disponibles

Las **seis evidencias E01–E06**, sus explicaciones y las indicaciones de qué señalar en cada captura están recogidas en [evidencias/README.md](evidencias/README.md). Las imágenes se muestran en los informes 2 y 3 mediante rutas relativas para que puedan verse en VS Code y en GitHub.


## Cómo consultar y entregar

Abre [`entrega/informe-final.md`](entrega/informe-final.md) en GitHub o VS Code (vista previa con `Ctrl + Shift + V`). El documento conserva las imágenes de `evidencias/` mediante rutas relativas. **Markdown es la fuente de edición**; si modificas el texto, vuelve a exportarlo a PDF cuando el profesor lo exija. Antes de enviar, completa autor/grupo y revisa las limitaciones del análisis documental.
