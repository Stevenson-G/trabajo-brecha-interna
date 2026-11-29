# Operación Brecha Interna — Nexora Solutions S.L.

Trabajo práctico de **gestión de un incidente de ciberseguridad**. Empresa y ataque simulados en un laboratorio aislado: uso no autorizado de `soporte.externo` por RDP, reconocimiento del dominio, comprobación de recursos SMB y registros de Windows. No se ha demostrado exfiltración, persistencia ni escalada de privilegios.

**Entrega:** [Informe técnico completo en Markdown](entrega/informe-final.md) · [PDF exigido por el profesor](entrega/informe-final.pdf)

## Los seis apartados

1. [Prevención y concienciación](01-prevencion-concienciacion/informe.md) — [cartel](01-prevencion-concienciacion/cartel-phishing.pdf) y [guía](01-prevencion-concienciacion/guia-buenas-practicas.md).
2. [Detección y auditoría](02-deteccion-auditoria/informe.md) — [ficha del incidente](02-deteccion-auditoria/ficha-incidente.md), OSINT y evidencias E01, E02, E03 y E05.
3. [Investigación y análisis](03-investigacion-analisis/informe.md) — integridad, custodia, estudio documental de correo/archivo y evidencias E04 y E06.
4. [Respuesta y recuperación](04-respuesta-recuperacion/informe.md) — procedimiento de actuación y ciberresiliencia.
5. [Notificación y CERT/CSIRT](05-notificacion-cert/informe.md) — [modelo de comunicación interna](05-notificacion-cert/comunicacion-interna.md).
6. [Simulación](06-simulacion/informe.md) — [guion de reunión](06-simulacion/guion-reunion.md) para los cuatro escenarios.

[Fuentes consultadas](fuentes/REFERENCIAS.md) · [Capturas originales](evidencias/)

## Alcance y limitaciones

Las **seis evidencias E01–E06** se documentan mediante siete capturas originales. La prueba RDP tuvo lugar entre Kali (`172.16.50.10`) y Windows 11 (`172.16.50.20`), unido al dominio `ad.nexora.test` cuyo servidor `NX-DC01` utiliza `10.20.30.10`.

La investigación OSINT y del correo se basa en una campaña pública **independiente** documentada por CERT Polska, contrastando dos IP históricas y el uso de un dominio de seguimiento legítimo en una redirección; no acredita phishing en Nexora. El caso RDP (40 empleados) es una **adaptación** del supuesto original del profesor (correo malicioso y ~100 empleados): conviene confirmar su aceptación.

**Autor:** _completar antes de entregar_. En caso de editar los Markdown, actualizar también `entrega/informe-final.pdf`.
