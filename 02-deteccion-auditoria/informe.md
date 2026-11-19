# Apartado 2. Detección y auditoría (20 %)

## 2.1. Clasificación inicial

**Categorías propuestas:** compromiso de credenciales, acceso no autorizado por RDP, abuso de privilegios en endpoint, accesos indebidos a recursos SMB y posible exfiltración/alteración de disponibilidad. **Gravedad provisional: alta**, porque pueden afectar a datos y operaciones; confirmar alcance e impacto mediante evidencias. En el informe final no afirmar exfiltración sin prueba real.

## 2.2. Activos y servicios bajo sospecha

- `NX-WS01`: sesiones RDP, procesos, tarea de mantenimiento, persistencia, Defender, conexiones.
- `NX-DC01`: autenticación AD, DNS, recursos SMB, políticas y auditorías.
- `KALI-ATTACK`: máquina de pruebas; sus logs de receptor de datos y PCAP son fuentes de la simulación, **no** un equipo real de la empresa.
- Cuentas: `soporte.externo`, cuentas legítimas de soporte y servicio local.
- Información: archivos ficticios en carpetas `Clientes`, `Publico`, `Proyectos`, `Finanzas`.

## 2.3. Fuentes de monitorización

| Fuente | Indicadores | Condición |
|---|---|---|
| Windows Security | 4624 (tipo 10 para RDP), 4625, 4672, 4698, 5140/5145, 4663 | Configurar directivas necesarias; eventos pueden variar |
| Sysmon | 1 proceso, 3 conexión, 11 archivo, 13 cambios registro | Requiere instalación y filtros apropiados |
| Defender | Historial y eventos de detección, prueba EICAR | EICAR complementario, no malware auténtico |
| Firewall Windows | Reglas, conexiones permitidas o bloqueadas si se habilita registro | Verificar captura previa |
| Wireshark/tcpdump | Flujo RDP hacia WS y transferencia de prueba hacia Kali | Solo redes INT-EXT/INT-CORP autorizadas |
| AD/DNS/SMB | Identidades, pertenencia a grupos, ACL y accesos | Requiere auditoría de compartidos/archivos |

## 2.4. OSINT

Las IP del laboratorio (`172.16.50.0/24`, `10.20.30.0/24`) son **privadas** y no representan indicadores de amenaza públicos. Para cumplir el apartado OSINT, elegir indicadores públicos publicados en reportes técnicos, documentar procedencia y fecha, y consultar fuentes de reputación en modo pasivo. No consultar el servicio remoto del supuesto atacante ni cargar datos internos privados a plataformas públicas.

## 2.5. Ficha inicial

ID: `INC-2026-001`; fecha de detección: **pendiente**; gravedad provisional **alta**; sistemas confirmados: **ninguno aún (laboratorio no ejecutado)**; estado: **escenario definido, pruebas pendientes**; fuga real: **no aplica — datos de laboratorio ficticios**. Utilizar `02-deteccion-auditoria/ficha-incidente.md` tras LAB-03.
