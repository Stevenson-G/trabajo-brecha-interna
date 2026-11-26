# 2. Detección y auditoría

## 2.1. Clasificación, gravedad y alcance

**Tipo:** uso no autorizado de credenciales y acceso remoto RDP. **Gravedad estimada:** alta *si se confirma acceso a información restringida o persistencia*. La gravedad definitiva depende de los resultados, no de la historia prevista.

| Activo | Qué se investiga |
|---|---|
| `NX-WS01` | Inicio RDP, procesos, sesiones, conexiones y tareas |
| `NX-DC01` | Autenticación de dominio, permisos y recursos SMB |
| `soporte.externo` | Inicios de sesión y alcance efectivo de su cuenta |
| `KALI-ATTACK` | Origen autorizado de la simulación y tráfico registrado |

## 2.2. Herramientas y registros a revisar

| Fuente | Indicador que buscamos | Condición |
|---|---|---|
| Seguridad de Windows en `NX-WS01` | Evento **4624, tipo de inicio 10**; 4625 para fallos | Revisar evento y cuenta; no basta contar eventos 4624 |
| Seguridad de `NX-DC01` | Eventos **5140** (recurso SMB) y **5145** (comprobación detallada) | Debe estar activada la auditoría adecuada |
| Microsoft Defender | Estado y alertas que existan realmente | No suponer detección de una acción benigna |
| Firewall de Windows | Reglas, estado y registro de conexiones si se configuró | Guardar configuración previa |
| Wireshark o tcpdump en Kali | Tráfico hacia Windows 11 y su transferencia simulada | Captura en la interfaz correcta |

## 2.3. Pruebas y evidencias

| ID | Actividad práctica | Qué registrar | Resultado real | Evidencia |
|---|---|---|---|---|
| D-01 | Abrir sesión RDP con `soporte.externo` desde Kali | Evento, cuenta, hora, tipo 10 y origen | — | — |
| D-02 | Acceder a `Publico` y probar una carpeta restringida | Acceso permitido/denegado, ACL SMB/NTFS y eventos disponibles | — | — |
| D-03 | Consultar Defender y firewall de `NX-WS01` | Configuración observada y alertas existentes | — | — |
| D-04 | Capturar tráfico de prueba | IP origen/destino y puertos | — | — |

**Importante:** un evento 5145 requiere auditoría detallada de uso compartido. Un resultado vacío puede indicar falta de configuración de auditoría, no ausencia de actividad.

## 2.4. OSINT sobre IP y dominio

Las IP `172.16.50.x` y `10.20.30.x` son privadas: no tienen reputación pública propia. Para satisfacer el requisito OSINT se analizará **por separado** un indicador público obtenido de una fuente contrastable; no se presentará como participante de este incidente ficticio.

| Indicador y fuente pública | Consulta realizada | Resultado obtenido | Fecha/captura |
|---|---|---|---|
| — | — | — | — |

## 2.5. Ficha del incidente

Véase la [ficha INC-2026-001](ficha-incidente.md). Solo se rellenarán los hallazgos confirmados.
