# Correspondencia de actividades con el enunciado docente

La siguiente tabla permite comprobar que **cada actividad exigida tiene un lugar concreto en el trabajo**. Los códigos D, I y R señalan pruebas o verificaciones, no resultados ya obtenidos.

| Actividad solicitada | Dónde se explica o demuestra | Evidencia o material |
|---|---|---|
| **1. Identificar riesgos y amenazas** | Apartado 1.1 | Tabla aplicada a RDP, cuentas y permisos |
| **1. Establecer normas de seguridad del puesto** | Apartado 1.2 | Normas básicas y comprobación de firewall |
| **1. Plan de formación y concienciación** | Apartado 1.3 | Actividades y frecuencia |
| **1. Cartel de phishing y guía de buenas prácticas** | Apartado 1.3 y archivos anexos | `cartel-phishing.md/.pdf`, `guia-buenas-practicas.md` |
| **1. Cifrado, hash, certificados, firmas, PKI y Diffie-Hellman** | Apartado 1.4 | Tabla de utilidad de los siete conceptos |
| **2. Clasificar y valorar gravedad** | Apartado 2.1 | Clasificación justificada |
| **2. Identificar sistemas y servicios afectados** | Apartado 2.2 | Inventario de NX-WS01, NX-DC01, cuentas y SMB |
| **2. Herramientas de detección y monitorización** | Apartado 2.3 | Herramientas y aplicación concreta |
| **2. Registros de antivirus, firewall, SO y tráfico** | Apartados 2.3–2.4 | D-01, D-02 y D-03; capturas reales |
| **2. OSINT sobre IP y dominios** | Apartado 2.5 | Consulta pública separada del laboratorio privado |
| **2. Ficha de registro del incidente** | Apartado 2.6 | `ficha-incidente.md` |
| **3. Identificar y preservar evidencias** | Apartado 3.1 | Registros originales, copias y custodia |
| **3. Investigar correo y adjunto del caso inicial** | Adaptación RDP: apartados 3.2–3.3 | I-01 e I-02; se sustituye el vector de ataque, no se presenta phishing como realizado |
| **3. Analizar conexiones sospechosas** | Apartado 3.2, prueba I-03 | Captura y registros de RDP/SMB/transferencia |
| **3. Cadena de custodia** | Apartado 3.1 y archivo CSV | `cadena-custodia.csv` |
| **3. SHA-256 y utilidad** | Apartado 3.3 | Hash del original y de la copia |
| **4. Aislamiento y bloqueo de conexiones** | Apartado 4.1 | Comparación antes/después del acceso |
| **4. Revocación de credenciales y eliminación de amenaza** | Apartado 4.1 | Cuenta deshabilitada, tarea retirada y permisos corregidos |
| **4. Recuperación, prevención y ciberresiliencia** | Apartados 4.1–4.3 | Archivos restaurados, acceso legítimo y cuatro principios |
| **5. Comunicación interna** | Apartado 5.1 | `comunicacion-interna.md` |
| **5. Notificación de datos personales a la AEPD** | Apartados 5.2 y 5.4 | Evaluación ficticia con criterio de riesgo |
| **5. CERT/CSIRT y dos equipos** | Apartado 5.3 | INCIBE-CERT y CCN-CERT |
| **6. Reunión y cuatro circunstancias** | Apartado 6 y guion | Decisiones justificadas en las cuatro situaciones |
| **Entrega: herramientas, capturas y resultados** | Apartados 1–4, tablas de comprobación | Capturas incorporadas tras ejecutar las pruebas |
| **Entrega: conclusiones, portada, índice y fuentes** | `entrega/` y `fuentes/` | PDF final y bibliografía centralizada |

**Adaptación del caso:** el enunciado original presenta un ataque por correo malicioso. En este proyecto se utiliza acceso RDP mediante credenciales comprometidas. Por ello, la investigación del adjunto se sustituye por la de la sesión remota y sus acciones, conforme al escenario alternativo adoptado. El cartel de phishing se conserva porque sigue siendo una actividad explícita del apartado 1.
