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

## Caso documental complementario verificado (29/11/2026)

- **CERT Polska — Michał Praszmo (9 de mayo de 2023).** «Malspam campaign delivering PowerDash – a tiny PowerShell backdoor». https://cert.pl/en/posts/2023/05/powerdash-malspam/
  - **Uso en el apartado 2.5:** consulta OSINT pasiva sobre las IP históricas `5.63.152.179` (entrega de cargas) y `95.163.240.184` (C2), tal y como aparecen en los indicadores de la fuente.
  - **Uso en el apartado 3.3:** análisis documental del señuelo de correo, el adjunto Word `Zapytanie_ofertowe_2023_0118806.doc`, su SHA-256 publicado y su relación con CVE-2017-0199.
  - **Límites:** no se descargaron archivos ni se visitó infraestructura maliciosa. Los indicadores se refieren a la campaña de 2023; **su uso o reputación actual no se ha comprobado**. No existe relación con el incidente simulado de Nexora.
