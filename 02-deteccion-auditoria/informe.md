# 2. Detección y auditoría

## 2.1. Clasificación del incidente y gravedad

**Clasificación:** acceso remoto no autorizado mediante credenciales comprometidas y posible acceso indebido a documentos. **Gravedad inicial estimada:** alta si se confirma acceso a información restringida o permanencia del atacante. El alcance y la gravedad finales se revisarán con las pruebas, sin darlos por demostrados.

## 2.2. Sistemas y servicios que podrían verse afectados

| Sistema | Servicio afectado o investigado | Motivo |
|---|---|---|
| `NX-WS01` | RDP y sesión de Windows | Punto previsto de acceso inicial |
| `NX-DC01` | AD DS, autenticación y carpetas SMB | Validación de credenciales y autorización de archivos |
| `KALI-ATTACK` | Conexión de prueba y captura de tráfico | Origen controlado de la simulación, no víctima confirmada |

## 2.3. Herramientas de detección y registros que consultaría

| Herramienta / fuente | Registro o información | Para qué se consulta |
|---|---|---|
| Visor de eventos / PowerShell en `NX-WS01` | Seguridad: eventos 4624 (tipo 10 para RDP) y 4625 | Investigar inicio de sesión, usuario, horario y errores de autenticación |
| Visor de eventos en `NX-DC01` | Seguridad: eventos de autenticación y acceso a SMB; 5140 y 5145 si su auditoría está habilitada | Relacionar una cuenta con el acceso a recursos compartidos |
| Microsoft Defender | Alertas y estado de protección | Comprobar si existe alguna detección registrada; no presuponerla |
| Firewall de Windows | Reglas y registros de conexiones, si se han habilitado | Revisar qué comunicaciones permite o bloquea |
| Wireshark o tcpdump en Kali | Tráfico de red capturado en la interfaz de prueba | Contrastar IP, puerto, dirección y horario de las conexiones |

## 2.4. Pruebas de laboratorio y resultados

| Actividad | Herramienta o registro | Resultado observado | Captura |
|---|---|---|---|
| Comprobar conexión RDP y evento de inicio de sesión | `NX-WS01` · Seguridad | — | — |
| Comparar acceso permitido y denegado a carpetas | `NX-WS01` / `NX-DC01` · SMB y NTFS | — | — |
| Revisar antivirus y firewall | Windows / Defender | — | — |
| Analizar tráfico de la conexión | Kali · Wireshark/tcpdump | — | — |

## 2.5. Investigación OSINT de IP y dominio sospechosos

El requisito de OSINT se resolverá con **indicadores públicos procedentes de un caso documentado**. Las direcciones del laboratorio (`172.16.50.0/24` y `10.20.30.0/24`) son privadas, por lo que consultar su reputación pública no demostraría nada sobre esta intrusión ficticia.

| IP o dominio público investigado | Fuente / herramienta OSINT | Resultado y fecha de consulta | Evidencia |
|---|---|---|---|
| — | — | — | — |

Se indicará expresamente que estos indicadores externos **no son conexiones reales de nuestro laboratorio**.

## 2.6. Ficha de registro del incidente

Se incluye la [ficha del incidente INC-2026-001](ficha-incidente.md), con los datos conocidos y campos pendientes de verificar. La ficha está exigida por el profesor; no es necesario elaborar un inventario CSV independiente.
