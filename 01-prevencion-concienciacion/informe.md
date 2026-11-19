# Apartado 1. Prevención y concienciación (15 %)

## 1.1. Contexto y activos prioritarios

Nexora Solutions S.L., empresa ficticia de 40 empleados, dispone de cuentas de dominio, estación Windows de soporte, controlador de dominio, recursos compartidos y documentación ficticia de clientes. Sus necesidades incluyen confidencialidad de expedientes, integridad de configuraciones y disponibilidad del servicio corporativo.

## 1.2. Análisis inicial de riesgos

Escala cualitativa provisional: **probabilidad** e **impacto** bajos/medios/altos. Estos valores son estimaciones del escenario y deben revisarse tras la investigación.

| Amenaza o debilidad | Prob. | Impacto | Control preventivo |
|---|---|---|---|
| Credenciales de soporte comprometidas | Alta | Alto | MFA, accesos condicionales, rotación y bloqueo de cuentas |
| RDP accesible desde zona remota | Media | Alto | VPN/ZTNA, filtrado por origen, MFA, bastión y registro |
| Puesto con doble conexión a segmentos | Media | Alto | Segmentar y restringir flujos, no usar puestos como salto corporativo |
| Tarea local con permisos excesivos | Media | Alto | Mínimo privilegio, revisión de ACL, cuentas de servicio dedicadas |
| Permisos excesivos sobre `Clientes` | Alta | Alto | Grupos AD, permisos NTFS/share mínimos, auditoría y revisión trimestral |
| Persistencia no detectada | Media | Alto | Sysmon/EDR, alertas por creación de tareas y servicios |
| Copia no autorizada de datos | Media | Alto | Supervisión, DLP si procede, límites de acceso y salida |
| Cifrado o pérdida de disponibilidad | Media | Alto | Copias 3-2-1, restauraciones probadas, segmentación |
| Phishing e ingeniería social | Alta | Alto | Formación, filtrado de correo, SPF/DKIM/DMARC, canal de reporte |

## 1.3. Política de seguridad para puestos de trabajo

1. Utilizar cuentas nominales y autenticación multifactor donde sea posible.
2. No compartir contraseñas; emplear gestor autorizado; aplicar mínimo privilegio.
3. Mantener sistema, aplicaciones y antivirus actualizados.
4. Bloquear la sesión al ausentarse y cifrar dispositivos corporativos.
5. No ejecutar adjuntos, macros ni programas no autorizados.
6. Acceder a recursos remotos solo mediante mecanismos aprobados, auditados y restringidos.
7. Al detectar anomalías, **informar inmediatamente** y no borrar registros ni reiniciar por iniciativa propia salvo instrucciones del equipo de respuesta.
8. Respetar permisos de carpetas; no copiar datos corporativos a dispositivos personales.
9. Mantener copias de seguridad gestionadas y comprobar su restauración periódicamente.
10. Facilitar el aislamiento técnico y la preservación de evidencias durante un incidente.

## 1.4. Plan de concienciación

| Colectivo | Formación | Frecuencia | Evaluación |
|---|---|---|---|
| Toda la plantilla (40) | Phishing, contraseñas, MFA y reporte de incidentes | Incorporación + recordatorio trimestral | Cuestionario y tasa de reporte |
| Soporte y administración | RDP, identidad, permisos, registros y acceso a datos | Trimestral | Simulacro técnico |
| Desarrollo | Gestión de secretos, actualizaciones y permisos mínimos | Semestral | Revisión de controles |
| Dirección | Riesgos de negocio, continuidad y notificación | Semestral | Simulación de crisis |

Indicadores: porcentaje de personal formado, resultados de preguntas, tiempo de reporte, adherencia a MFA y tiempo de retirada de accesos obsoletos. El objetivo es mejorar, no sancionar automáticamente errores de buena fe.

## 1.5. Cartel de phishing y guía

Pendiente de maquetar visualmente. Mensajes mínimos del cartel: verificar remitente y dominio, desconfiar de la urgencia, no abrir adjuntos inesperados, comprobar enlaces sin abrirlos, no proporcionar contraseñas y reportar mediante el canal de la empresa. La guía explicará el procedimiento de reporte y acciones iniciales del empleado.

## 1.6. Criptografía aplicada al caso

| Tecnología | Concepto y utilidad | Aplicación posible |
|---|---|---|
| Simétrica (AES) | Misma clave para cifrar y descifrar; adecuada para grandes volúmenes | Copias y archivos corporativos |
| Asimétrica (RSA/ECC) | Par de claves pública/privada, con usos diferentes según algoritmo | Cifrado híbrido, autenticación y firmas |
| SHA-256 | Resumen determinista; una variación del archivo suele alterar su hash | Comprobar integridad de evidencias, no demostrar identidad por sí solo |
| Certificado X.509 | Vincula identidad o dominio con una clave pública bajo una autoridad | TLS, autenticación de servidores |
| Firma electrónica/digital | Mecanismos para asociar firma a documento; la digital aporta verificación criptográfica | Autenticidad e integridad de comunicaciones y actas |
| PKI | Gestión de emisión, validación y revocación de certificados | Identidades corporativas y comunicaciones seguras |
| (EC)Diffie-Hellman | Acuerdo de secreto compartido a través de canal observable; debe autenticarse | Establecimiento de claves en comunicaciones TLS |

Práctica posterior: generar un hash SHA-256, cifrar y firmar un documento ficticio con GPG/OpenSSL, verificar su integridad y registrar capturas.
