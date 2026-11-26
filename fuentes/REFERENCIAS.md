# Fuentes y referencias

## Teoría docente prioritaria

Repositorio general: https://github.com/jesusninoc/ClasesMasterCiberseguridad

| Archivo | Tema principal y uso en este trabajo |
|---|---|
| [2026-10-02.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-02.md) | Guía docente: prevención, taxonomía, investigación y respuesta |
| [2026-10-04.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-04.md) | Prevención, normas del puesto, plan de formación y criptografía |
| [2026-10-19.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-19.md) | Cifrado simétrico/asimétrico, funciones hash, firmas, certificados, PKI y Diffie-Hellman |
| [2026-10-26.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-26.md) | Clasificación de incidentes, OSINT, auditoría y controles |
| [2026-11-02.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-02.md) | Investigación y recopilación de evidencias; prácticas forenses en Windows/Linux |
| [2026-11-03.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-03.md) | Trabajo práctico original y rúbrica |
| [2026-11-09.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-09.md) | Respuesta, ciberresiliencia, restauración, notificación y CERT/CSIRT |
| [2026-11-16.md](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-16.md) | Ejercicios PowerShell/Bash: auditoría, eventos, procesos, red, hashes y OSINT |

## Localización de referencias por apartado

| Apartado | Clases principales | Documentación oficial de apoyo |
|---|---|---|
| 1. Prevención y concienciación | 2026-10-04 y 2026-10-19 | NIST, Microsoft Learn |
| 2. Detección y auditoría | 2026-10-26 y 2026-11-16 | Microsoft Learn, MITRE ATT&CK |
| 3. Investigación y análisis | 2026-11-02 y 2026-11-16 | Microsoft Learn, NIST |
| 4. Respuesta y recuperación | 2026-11-09 | NIST, Microsoft Learn |
| 5. Notificación y organismos | 2026-11-09 | RGPD, AEPD, INCIBE-CERT, CCN-CERT, CSIRT.es |
| 6. Simulación y defensa | 2026-11-03 y 2026-11-09 | NIST |

## Antecedente real del incidente y criterios de investigación

- **FBI, CISA y ACSC (2023; aviso AA23-136A actualizado posteriormente), «#StopRansomware: BianLian Ransomware Group»**. Describe acceso inicial mediante credenciales RDP válidas, reconocimiento de la red y exfiltración. Referencia aplicada al contexto ficticio de Nexora; no implica que el grupo haya atacado a la empresa del ejercicio. https://www.cyber.gov.au/advisory/stopransomware-bianlian-ransomware-group
- **Microsoft Learn, «4624(S): An account was successfully logged on»**. Explica los registros de inicio de sesión y el tipo 10 (RemoteInteractive). https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4624
- **AEPD, «Notificación de brechas de datos personales a la Autoridad de Control»**. Criterios de riesgo para notificación. https://www.aepd.es/derechos-y-deberes/cumple-tus-deberes/medidas-de-cumplimiento/brechas-de-datos-personales-notificacion
- **AEPD, «Comunicación de brechas de datos personales a los interesados»**. Criterio de alto riesgo. https://www.aepd.es/derechos-y-deberes/cumple-tus-deberes/medidas-de-cumplimiento/comunicacion-de-brechas-de-datos

## Complementos oficiales por consultar o citar al redactar

- Microsoft Learn (Windows Server, Active Directory, Sysmon, registros): https://learn.microsoft.com/
- MITRE ATT&CK (tácticas/técnicas; no inventar mapeos): https://attack.mitre.org/
- NIST Computer Security Incident Handling: https://csrc.nist.gov/
- INCIBE-CERT: https://www.incibe.es/incibe-cert
- CCN-CERT: https://www.ccn-cert.cni.es/
- CSIRT.es: https://www.csirt.es/
- AEPD, brechas de seguridad: https://www.aepd.es/
- Texto oficial RGPD: https://eur-lex.europa.eu/eli/reg/2016/679/oj

La normativa, compatibilidad de versiones y enlaces oficiales se verificarán antes de la entrega. No se reproducen literalmente grandes fragmentos de materiales de terceros.

## Referencias específicas para el apartado 1 — Prevención y concienciación

Se ha consultado prioritariamente el temario del profesor para estructurar riesgos, protección del puesto, sensibilización, auditorías internas y fundamentos criptográficos. La información se ha aplicado con redacción propia al escenario ficticio.

| Fuente | Material utilizado | Estado |
|---|---|---|
| [Clase 2026-10-04](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-04.md) | Principios CIA, mínimo privilegio, políticas de puesto, planes de formación, material y auditorías | Consultada para redacción del apartado 1 |
| [Clase 2026-10-19](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-10-19.md) | AES, asimétrica, SHA-256, firmas, certificados, PKI y Diffie-Hellman | Consultada para redacción del apartado 1 |
| [Clase 2026-11-16](https://github.com/jesusninoc/ClasesMasterCiberseguridad/blob/main/2026/2026-11-16.md) | Prácticas de PowerShell, SHA-256 y OpenSSL para fases prácticas futuras | Consultada; práctica pendiente |
| [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) | Marco complementario de gobierno y reducción del riesgo | Fuente oficial de apoyo; ampliar si se usa específicamente |
| [Microsoft Learn — Windows Security](https://learn.microsoft.com/en-us/windows/security/) | Orientación complementaria para controles de Windows | Fuente oficial de apoyo; revisar antes de implantar |
| [INCIBE](https://www.incibe.es/) | Concienciación empresarial y guías prácticas | Fuente oficial de apoyo; ampliar al preparar el PDF final |

Las tablas de riesgo, responsables, frecuencias y umbrales de objetivos son **elaboración propia para Nexora Solutions**; no deben presentarse como valores publicados por esas fuentes.
