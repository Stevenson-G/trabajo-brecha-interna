# Operación Brecha Interna

**Trabajo práctico: Gestión de un incidente de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. · **Actividad:** servicios tecnológicos · **Plantilla:** 40 empleados

## Descripción del incidente

Nexora Solutions S.L. sufre una intrusión simulada que comienza con el uso indebido de una cuenta de soporte remoto. El acceso se produce por RDP a un equipo Windows 11. Desde esa estación, el atacante aprovecha permisos incorrectos, mantiene una tarea programada de persistencia y consulta archivos compartidos a los que no debería tener acceso. El escenario también contempla una transferencia controlada de documentos ficticios y una prueba de cifrado reversible de archivos de laboratorio.

El objetivo del trabajo es analizar cómo prevenir el incidente, detectarlo, investigar sus evidencias, contenerlo y recuperar el entorno. La simulación se inspira de forma general en técnicas documentadas en campañas reales como BianLian, sin reproducir malware ni atribuir el incidente ficticio a un grupo concreto. La simulación utiliza **exclusivamente máquinas y datos ficticios**. El acceso a recursos compartidos del servidor no equivale a haber comprometido el controlador de dominio.

## Entorno del laboratorio

| Equipo | Sistema y función | Direcciones IP |
|---|---|---|
| `KALI-ATTACK` | Kali Linux; pruebas de acceso y análisis de tráfico | `172.16.50.10` |
| `NX-WS01` | Windows 11 Pro; estación afectada | `172.16.50.20` y `10.20.30.20` |
| `NX-DC01` | Windows Server 2025; Active Directory, DNS y archivos SMB | `10.20.30.10` |

Las redes aisladas de VirtualBox son `INT-EXT` (`172.16.50.0/24`) e `INT-CORP` (`10.20.30.0/24`). El dominio de prueba es `ad.nexora.test`. Kali no tiene acceso directo al servidor y ninguna máquina vulnerable debe exponerse a la red doméstica ni a Internet.

## Contenido del trabajo

| Apartado | Contenido | Evaluación |
|---|---|---:|
| [1. Prevención y concienciación](01-prevencion-concienciacion/informe.md) | Riesgos, normas, formación, cartel y criptografía | 15 % |
| [2. Detección y auditoría](02-deteccion-auditoria/informe.md) | Clasificación, registros, herramientas y OSINT | 20 % |
| [3. Investigación y análisis](03-investigacion-analisis/informe.md) | Evidencias, accesos RDP, tráfico, custodia y SHA-256 | 20 % |
| [4. Respuesta y recuperación](04-respuesta-recuperacion/informe.md) | Contención, erradicación, restauración y ciberresiliencia | 20 % |
| [5. Notificación y organismos](05-notificacion-cert/informe.md) | Comunicación, AEPD y CERT/CSIRT | 15 % |
| [6. Simulación](06-simulacion/informe.md) | Reunión de respuesta y decisiones ante nuevos escenarios | 10 % |

Los materiales para empleados se incluyen en el apartado 1. Los documentos de registro y custodia se encuentran en los apartados 2 y 3. La arquitectura y las prácticas del laboratorio están recogidas en `docs/` y `laboratorio/`. Las fuentes bibliográficas se centralizan en [`fuentes/REFERENCIAS.md`](fuentes/REFERENCIAS.md).

## Alcance y evidencias

El caso empresarial es ficticio. Las conclusiones basadas en la actividad técnica del laboratorio deben respaldarse con capturas o registros obtenidos durante las pruebas. Las hipótesis del escenario no se presentan como resultados observados.

El repositorio no incluye contraseñas reales, malware, datos personales auténticos ni capturas que contengan información sensible. El documento PDF de entrega se organiza a partir de los seis apartados anteriores.
