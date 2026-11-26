# Estado y continuación del trabajo

La empresa, el incidente y las seis partes del informe están definidos. El temario del profesor se utiliza como base teórica y las referencias se centralizan en `fuentes/`. Los documentos se entregan redactados como parte del trabajo final, sin presentar como hechos las pruebas todavía no ejecutadas.

## Preparación completada

- Windows Server 2025 (`NX-DC01`) instalado con Active Directory y DNS para `ad.nexora.test`.
- Windows 11 Pro (`NX-WS01`) configurado con dos redes y unido al dominio.
- OU, grupos y cuatro cuentas ficticias creados.
- Cuatro recursos SMB creados en el servidor con documentos de prueba.
- Alcance del incidente definido y antecedente real documentado: técnicas de acceso RDP de BianLian.

## Comprobaciones y pruebas por realizar

1. Verificar acceso SMB y permisos efectivos desde `NX-WS01` con usuarios de dominio; revisar ACL NTFS antes de introducir debilidades.
2. Preparar Kali en `INT-EXT`, confirmar conectividad con Windows 11 y ausencia de acceso directo al servidor.
3. Configurar auditoría, Sysmon y RDP; guardar instantánea segura.
4. Reproducir el acceso RDP, reconocimiento, tarea insegura, persistencia benigna, SMB y transferencia de archivos de prueba.
5. Preservar registros, hashes y línea temporal; ejecutar contención, erradicación y recuperación.
6. Insertar únicamente los resultados obtenidos en los apartados 2–4 y generar el PDF definitivo.

La teoría de prevención, notificación y el guion de simulación ya están redactados, pero requieren una lectura final de coherencia antes de la entrega. No se necesitan nuevas máquinas, una práctica de phishing ajena al caso ni metodologías de análisis de riesgo adicionales.
