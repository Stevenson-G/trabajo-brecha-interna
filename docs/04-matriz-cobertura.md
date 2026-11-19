# Matriz de cobertura de la evaluación

| Apartado | Puntos originales que deben aparecer | Archivo | Evidencia complementaria |
|---|---|---|---|
| 1 (15%) | Riesgos, normas de puesto, formación, cartel phishing, guía, cifrado simétrico/asimétrico, hash, certificados, firmas, PKI, Diffie-Hellman | `01-prevencion-concienciacion/informe.md` | Cartel y guía, prueba de hash/firma pendiente |
| 2 (20%) | Clasificación/gravedad, sistemas, herramientas, logs antivirus/firewall/SO/red, OSINT de IP/dominios, ficha | `02-deteccion-auditoria/informe.md` | Logs RDP, eventos y ficha; OSINT de indicadores públicos separados de IP privadas |
| 3 (20%) | Recogida, integridad, correo/adjunto complementarios, conexiones, custodia, SHA-256 | `03-investigacion-analisis/informe.md` | CSV custodia, PCAP saneado, capturas, SHA y EML ficticio |
| 4 (20%) | Aislamiento, bloqueos, credenciales, erradicación, restauración, no repetición, ciberresiliencia | `04-respuesta-recuperacion/playbook-respuesta.md` | Comparativa de comunicación y permisos antes/después |
| 5 (15%) | Comunicación interna, criterios AEPD, CERT/CSIRT, >= 2 equipos | `05-notificacion-cert/informe.md` | Modelo de comunicado, análisis de decisión sin notificación real |
| 6 (10%) | Reunión, otro equipo, indicios exfiltración, persistencia, presión de dirección | `06-simulacion/guion-reunion.md` | Acta ficticia de simulación y decisiones justificadas |

## Entrega transversal

- PDF: portada, índice, seis apartados, capturas REALES, lista de herramientas/resultados, conclusiones y fuentes.
- GitHub: Markdown, configuraciones, fichas y evidencias saneadas; no malware ni credenciales.
- Las pruebas de correo y adjunto se conservan como ejercicio complementario para respetar la rúbrica aunque el incidente principal es de RDP, no phishing.
