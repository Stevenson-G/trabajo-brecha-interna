# 1. Prevención y concienciación

**Proyecto:** Operación Brecha Interna  
**Organización:** Nexora Solutions S.L. — empresa ficticia de servicios tecnológicos, 40 empleados  
**Peso del apartado:** 15 %  
**Estado:** análisis y controles propuestos redactados; implantación y comprobaciones de laboratorio pendientes.

> **Delimitación:** la empresa y los empleados son ficticios. Las vulnerabilidades que se describen pertenecen al guion del laboratorio, no a una auditoría realizada. Las probabilidades, impactos y objetivos numéricos son estimaciones que se revisarán después de ejecutar las pruebas. No se ha verificado todavía ningún control en las máquinas virtuales.

## 1.1. Objetivo y contexto de prevención

Este apartado define las acciones que Nexora Solutions debería adoptar para reducir la probabilidad de una intrusión y limitar sus consecuencias. El escenario principal comienza con el acceso por RDP mediante una cuenta de soporte comprometida, seguido de reconocimiento de Active Directory, escalada local por una tarea mal configurada, persistencia benigna, acceso indebido a SMB, transferencia de archivos ficticios y cifrado reversible de una carpeta de pruebas.

El enfoque combina prevención **organizativa** (responsabilidades, formación y procedimientos), **técnica** (identidad, configuración, segmentación y copias de seguridad) y **humana** (detección y comunicación tempranas). Se aplicarán los principios de confidencialidad, integridad, disponibilidad, autenticidad, trazabilidad, mínimo privilegio y defensa en profundidad.

### Activos relevantes

| Activo | Función empresarial | Necesidad de seguridad predominante |
|---|---|---|
| Identidades y grupos del dominio `ad.nexora.test` | Autenticación y autorización corporativas | Autenticidad, integridad y trazabilidad |
| `NX-DC01` (AD DS, DNS, SMB) | Servicios de identidad, nombres y archivos | Disponibilidad e integridad; confidencialidad de documentos |
| `NX-WS01` (puesto de soporte) | Administración y soporte a usuarios | Integridad del equipo y protección de credenciales |
| Recursos `Clientes`, `Finanzas`, `Proyectos`, `Publico` | Documentación de negocio ficticia | Confidencialidad, integridad y disponibilidad |
| Registros del sistema y conexiones | Detección, investigación y auditoría | Integridad, trazabilidad y disponibilidad |
| Copias de seguridad | Continuidad del negocio | Disponibilidad, integridad y posibilidad de restauración |

**Observación:** la infraestructura de solo tres máquinas virtuales representa una simplificación técnica de la empresa de 40 empleados. No es una arquitectura recomendada para producción: en el laboratorio AD y los archivos comparten un mismo servidor, y el cliente dispone deliberadamente de dos interfaces.

## 1.2. Identificación y valoración de riesgos

### Método utilizado

Se aplica una matriz cualitativa simplificada de **probabilidad (P)** e **impacto (I)**, con valores del 1 al 5. **Riesgo inherente = P × I**, antes de medidas correctoras. Estas puntuaciones son hipótesis de evaluación, no frecuencias calculadas de incidentes reales.

- **Probabilidad:** 1 = rara; 2 = baja; 3 = posible; 4 = probable; 5 = muy probable.
- **Impacto:** 1 = insignificante; 2 = menor; 3 = moderado; 4 = grave; 5 = crítico.
- **Prioridad:** 1–5 baja; 6–10 moderada; 11–15 alta; 16–25 crítica.

| ID | Amenaza o debilidad | Activo principal | P | I | P×I | Prioridad | Medida prioritaria |
|---|---|---|---:|---:|---:|---|---|
| R01 | Uso indebido de credenciales filtradas | Cuentas de dominio | 4 | 5 | 20 | Crítica | MFA, revisión de sesiones, revocación de credenciales |
| R02 | RDP habilitado sin acceso remoto seguro | `NX-WS01` | 4 | 5 | 20 | Crítica | Gateway/VPN con MFA, reglas de origen, NLA y auditoría |
| R03 | Equipo de soporte conectado a dos zonas | Segmentos de red | 3 | 5 | 15 | Alta | Separación de funciones y filtrado estricto de flujos |
| R04 | Tarea de mantenimiento con ACL insegura | `NX-WS01` | 3 | 5 | 15 | Alta | Revisar permisos de script, tarea y cuenta ejecutora |
| R05 | Autorizaciones SMB demasiado amplias | `Clientes` / `Finanzas` | 4 | 5 | 20 | Crítica | Permisos mínimos de recurso y NTFS; revisión por grupos |
| R06 | Persistencia no detectada por tareas programadas | Puestos Windows | 3 | 4 | 12 | Alta | Auditoría y alertas por tareas y servicios nuevos |
| R07 | Transferencia no autorizada de información | Datos de clientes | 3 | 5 | 15 | Alta | Segmentación, control de salida, revisión de accesos |
| R08 | Cifrado no autorizado / ransomware | Documentos y equipos | 3 | 5 | 15 | Alta | Copias aisladas, restricciones, respuesta y restauración |
| R09 | Phishing o suplantación de soporte | Cuentas y correo | 4 | 4 | 16 | Crítica | Formación, reporte, MFA y protección de correo |
| R10 | Falta de procedimiento de incidentes | Empresa completa | 4 | 5 | 20 | Crítica | Playbook, responsables, simulacros y canales de escalado |
| R11 | Software o sistemas sin actualizar | Puestos y servidores | 3 | 4 | 12 | Alta | Inventario, parches priorizados y validación |
| R12 | Registros insuficientes o no preservados | Evidencias | 4 | 4 | 16 | Crítica | Auditoría avanzada, retención y exportación protegida |

La priorización inicial sitúa por delante los riesgos R01, R02, R05, R09, R10 y R12. Para cada uno se establecerá un propietario del control y una prueba de verificación, no solo una recomendación genérica.

### Aplicación de la tríada CIA al escenario

- **Confidencialidad:** riesgo de lectura y transferencia de archivos de `Clientes` por una cuenta con permisos indebidos.
- **Integridad:** modificaciones no autorizadas en tareas, archivos o configuraciones de `NX-WS01`.
- **Disponibilidad:** indisponibilidad temporal de documentos por cifrado simulado; posible interrupción si el equipo debe aislarse.

## 1.3. Medidas preventivas y de protección

### 1.3.1. Controles técnicos

| Código | Control propuesto | Justificación | Responsable funcional | Verificación prevista |
|---|---|---|---|---|
| C01 | MFA para identidad y acceso remoto | Una contraseña robada no debe bastar para entrar | Sistemas / identidad | Intento de acceso sin segundo factor rechazado en producción |
| C02 | RDP solo detrás de gateway o VPN aprobada, con NLA y alcance limitado | Evitar acceso directo y restringir orígenes | Redes / sistemas | Reglas y pruebas de conectividad autorizada |
| C03 | Deshabilitar cuentas obsoletas y sesiones revocadas | Reducir exposición de credenciales reutilizadas | Identidad | Revisión mensual del ciclo de vida de cuentas |
| C04 | Administradores separados de usuarios ordinarios | Limitar el impacto de una cuenta comprometida | Sistemas | Pertenencia a grupos y privilegios revisados |
| C05 | ACL estrictas en tareas y scripts de mantenimiento | Impedir escalada local mediante ficheros modificables | Sistemas | Revisión de propietario y ACL; ejecución de prueba segura |
| C06 | Grupos de acceso a SMB y mínimo privilegio | Impedir lectura de documentos fuera de funciones | Administrador de archivos | Pruebas positivas y negativas de acceso |
| C07 | Segmentación y firewall en los endpoints | Limitar conectividad lateral y salidas | Redes | Matriz de flujos antes/después |
| C08 | EDR/antivirus y Sysmon con auditoría planificada | Proporcionar detección y trazabilidad | Seguridad | Comprobar registros y eventos esperados |
| C09 | Gestión de parches e inventario | Reducir vulnerabilidades conocidas | Sistemas | Informe de versiones y pendientes |
| C10 | Copias 3-2-1, copia protegida y restauraciones | Garantizar recuperación tras cifrado o borrado | Sistemas / continuidad | Restaurar un archivo ficticio y comparar SHA-256 |
| C11 | Protección de registros y sincronización horaria | Reconstruir hechos con fiabilidad | Seguridad / sistemas | Exportación, control de acceso y coherencia de fechas |
| C12 | Control de intercambio de datos sensibles | Reducir errores y exfiltración | Seguridad / responsables de datos | Auditoría de accesos y revisión de flujos de salida |

**Distinción entre empresa real y laboratorio:** no implementaremos una VPN corporativa, un gateway RDP o un SIEM como cuarta máquina; la solución real recomendada se documenta como referencia. En la práctica únicamente recrearemos las debilidades acordadas y mostraremos correcciones posibles en las tres VM, utilizando las redes internas de VirtualBox.

### 1.3.2. Normas obligatorias para los puestos de trabajo

1. Cada trabajador utilizará una cuenta **individual**, sin compartirla con compañeros o proveedores.
2. Las contraseñas serán únicas y se almacenarán únicamente en el gestor aprobado; los administradores no solicitarán contraseñas por correo o mensajería.
3. El MFA deberá estar habilitado donde se preste el servicio; una solicitud inesperada se rechazará y notificará.
4. El acceso remoto a la infraestructura se hará únicamente por el sistema aprobado, sin exponer RDP directamente a Internet.
5. Solo se instalarán aplicaciones, extensiones, controladores y scripts autorizados; queda prohibido desactivar el antivirus o firewall por iniciativa propia.
6. Los dispositivos se mantendrán actualizados; se bloqueará la sesión siempre que el puesto quede desatendido.
7. Los documentos corporativos no se enviarán a nubes o correos personales, ni a dispositivos de almacenamiento no autorizados.
8. Los permisos de carpetas se concederán según funciones y se retirarán al cambiar de puesto o finalizar la relación laboral.
9. Ante una señal sospechosa se avisará **de inmediato** por el canal aprobado. El empleado no borrará mensajes, archivos o registros ni reinstalará el sistema.
10. El aislamiento de equipos, la revocación de cuentas y la preservación de pruebas se realizarán siguiendo instrucciones del equipo de respuesta.
11. La información sensible se cifrará cuando proceda y las claves se gestionarán por medios corporativos, evitando guardarlas junto con los datos protegidos.
12. Los trabajadores participarán en las acciones de formación y ejercicios de reporte sin utilizar material ni datos reales de terceros.

### 1.3.3. Auditoría preventiva y comprobación

Antes de declarar que un control está implantado se recogerán evidencias de configuración: usuarios y grupos de AD, membresías de administradores locales, reglas de firewall, ACL de carpetas, versión de Defender, políticas de auditoría, tareas programadas, copia de seguridad y posibilidad de restauración. Cada hallazgo incluirá **identificador, activo, evidencia, riesgo, responsable, acción correctora y fecha de revisión**.

La empresa debería auditar trimestralmente accesos remotos y permisos sensibles, y mensualmente cuentas obsoletas y parches críticos; estas frecuencias son propuestas de política, no requisitos legales universales.

## 1.4. Plan de formación y concienciación

### Objetivos de aprendizaje

Al finalizar el plan los empleados deberán reconocer mensajes sospechosos, proteger credenciales y MFA, usar correctamente los recursos compartidos, identificar accesos remotos anómalos y saber **qué comunicar, a quién y qué NO hacer** para no destruir evidencias.

### Públicos y contenidos

| Colectivo | Contenido específico | Modalidad | Periodicidad propuesta |
|---|---|---|---|
| Toda la plantilla (40) | Phishing, MFA, contraseñas, clasificación de datos, reporte | Taller interactivo de 60 minutos | Incorporación y recordatorio trimestral |
| Soporte y sistemas | RDP, sesiones, tareas, permisos, registros y contención | Laboratorio guiado de 90 minutos | Trimestral |
| Desarrollo | Gestión de secretos, actualización de dependencias, mínimo privilegio | Taller de casos de 60 minutos | Semestral |
| Administración y dirección | Documentos sensibles, continuidad, comunicación y decisiones | Reunión / simulacro de 60 minutos | Semestral |

La misma persona puede recibir formación transversal y específica; la tabla **no supone** grupos disjuntos ni cambia el número de empleados.

### Calendario de despliegue propuesto

| Momento | Actividad | Entregable |
|---|---|---|
| T0: puesta en marcha | Evaluación inicial anónima y explicación del canal de reporte | Línea base del conocimiento |
| Semana 1 | Taller general y entrega de guía | Registro de participación |
| Semana 2 | Difusión de cartel y microejercicio de detección de phishing | Cartel y respuestas de práctica |
| Mes 1 | Sesión técnica de soporte sobre acceso remoto y permisos | Lista de comprobación de seguridad |
| Trimestre siguiente | Simulación de aviso de incidente, sin sancionar errores de buena fe | Acta y acciones de mejora |
| Cada trimestre | Recordatorio breve y medición | Indicadores actualizados |
| Cada año | Revisión del plan tras nuevas amenazas o incidentes | Plan revisado |

### Indicadores y evaluación

| Indicador | Cálculo | Meta inicial propuesta |
|---|---|---|
| Cobertura de formación | Formados / 40 × 100 | Al menos 95 % |
| Conocimiento adquirido | Respuestas correctas / preguntas × 100 | Al menos 80 % de promedio |
| Reporte de mensajes sospechosos | Reportes válidos / simulaciones identificadas × 100 | Al menos 80 % |
| Tiempo de comunicación | Mediana de minutos entre detección y aviso | Reducir respecto a la línea base |
| Cumplimiento de MFA | Cuentas elegibles con MFA / total elegibles × 100 | 100 % en accesos críticos |
| Permisos anómalos corregidos | Hallazgos corregidos / hallazgos detectados × 100 | 100 % de los críticos antes del cierre |

Los valores de la columna «Meta» son objetivos propuestos. **No se han medido resultados reales.** Los ejercicios de concienciación se harán con criterios transparentes y sin recopilar contraseñas ni castigar automáticamente errores.

### Responsabilidades

- **Dirección:** aprobar la política, asignar recursos y respaldar la cultura de aviso temprano.
- **Responsable de ciberseguridad:** coordinar formación, registrar indicadores y promover simulacros.
- **Administración de sistemas:** demostrar controles técnicos, corregir configuraciones y atender reportes.
- **Responsables de área:** garantizar participación y revisar accesos de sus equipos.
- **Empleados:** seguir las normas y comunicar anomalías sin manipular pruebas.

## 1.5. Materiales de concienciación

Se han redactado dos materiales complementarios destinados a toda la plantilla:

- `cartel-phishing.md`: mensajes breves para reconocer intentos de suplantación, frenar acciones impulsivas y comunicar sospechas. Se acompaña de un cartel en PDF imprimible.
- `guia-buenas-practicas.md`: instrucciones concretas sobre cuentas, dispositivos, datos, trabajo remoto y notificación de incidentes.

El cartel trata phishing como requisito académico y amenaza transversal. **No sustituye el vector principal del incidente**, que sigue siendo el abuso de credenciales para acceder por RDP.

## 1.6. Criptografía aplicada al caso

### 1.6.1. Cifrado simétrico

Utiliza una misma clave secreta (o material criptográfico derivado de ella) para cifrar y descifrar. Es eficiente para grandes volúmenes, pero exige custodiar adecuadamente las claves. **Ejemplo:** AES-256 empleado para cifrar copias de seguridad y documentos que contengan información sensible. Debe utilizarse un modo autenticado apropiado (por ejemplo, AES-GCM) y gestionar las claves fuera del repositorio.

### 1.6.2. Cifrado asimétrico

Se basa en un par de claves pública y privada. Dependiendo del algoritmo, permite cifrado/intercambio seguro de claves o firma digital. **Ejemplo:** un sistema de cifrado híbrido protege documentos con una clave simétrica, y protege el intercambio de esa clave con criptografía de clave pública. RSA y los algoritmos basados en curvas elípticas no son intercambiables en todos sus usos: hay algoritmos especializados para firma o acuerdo de claves.

### 1.6.3. Funciones hash

Una función hash como **SHA-256** produce un resumen de longitud fija a partir de un archivo. Se utiliza para comprobar si el contenido se mantiene idéntico antes y después de una transferencia o análisis. **Ejemplo:** calcular SHA-256 de una copia forense y volver a calcularlo al iniciar el análisis. Una coincidencia respalda la integridad del contenido, pero el hash **no prueba quién creó el archivo** ni reemplaza la cadena de custodia. Para contraseñas deben usarse funciones especializadas y lentas con sal, no SHA-256 simple.

### 1.6.4. Certificados digitales

Un certificado X.509 vincula una identidad o nombre de servicio con una clave pública mediante la firma de una autoridad emisora. Los certificados permiten comprobar la identidad del servidor cuando se valida correctamente su cadena de confianza, vigencia y nombre. **Ejemplo:** proteger un portal corporativo de acceso remoto con TLS válido y verificar que el cliente conecta al servidor correcto.

### 1.6.5. Firmas electrónicas y firmas digitales

Una **firma electrónica** es un concepto amplio con implicaciones jurídicas y distintas modalidades. La **firma digital** es un mecanismo criptográfico que permite comprobar integridad y vínculo con una clave privada, bajo los supuestos de custodia y confianza correspondientes. **Ejemplo:** firmar un acta de respuesta al incidente y verificar que no ha cambiado después de su aprobación. No todas las firmas electrónicas tienen el mismo valor probatorio o nivel de garantía.

### 1.6.6. Infraestructura de clave pública (PKI)

Una PKI organiza la emisión, distribución, validación, renovación y revocación de certificados. Incluye una **autoridad de certificación (CA)**, mecanismos de registro/validación de identidades y servicios de consulta de estado, como CRL u OCSP cuando corresponda. **Ejemplo:** identidad de equipos y certificados de servicios internos. Los certificados revocados o caducados deben dejar de considerarse confiables según la política y el mecanismo de validación.

### 1.6.7. Diffie-Hellman y ECDHE

Diffie-Hellman permite a dos partes acordar un secreto compartido a través de un canal que puede ser observado. Por sí solo **no autentica** a los participantes y es vulnerable a intermediarios si no se combina con autenticación. Las variantes efímeras, como ECDHE, favorecen el secreto hacia adelante (*forward secrecy*) en protocolos bien diseñados. **Ejemplo:** establecimiento de claves en TLS autenticado mediante certificados; el cifrado posterior del tráfico es simétrico.

### 1.6.8. Tabla comparativa y relación con el incidente

| Tecnología | Garantía principal | Uso en Operación Brecha Interna | Limitación esencial |
|---|---|---|---|
| AES-GCM | Confidencialidad e integridad autenticada | Proteger datos y respaldos ficticios | Proteger claves y nonces; no evita acceso legítimo abusivo |
| Cifrado asimétrico | Protección del intercambio / confidencialidad según algoritmo | Proteger intercambio de claves | Más costoso; requiere autenticar claves |
| SHA-256 | Comprobación de integridad | Hashes de evidencias y restauraciones | No autentica autor ni reemplaza custodia |
| X.509 | Asociación de identidad con clave pública | Autenticar servicios TLS | Debe validarse cadena, vigencia y nombre |
| Firma digital | Integridad y autenticidad bajo confianza en la clave | Documentación de incidente | Depende de custodia de clave privada |
| PKI | Gestión de confianza y certificados | Servicios e identidades empresariales | Operación y revocación requieren gestión |
| (EC)DHE | Acuerdo de secreto compartido | Sesión segura con claves efímeras | Sin autenticación es vulnerable a MITM |

### 1.6.9. Práctica propuesta (pendiente de laboratorio)

**LAB-CRYPTO-01 — Integridad de un documento ficticio.** Crear `acta-laboratorio.txt`, calcular su SHA-256 y conservar el resultado. Modificar una copia, volver a calcular el hash y explicar la diferencia. No existe todavía hash obtenido ni captura.

**LAB-CRYPTO-02 — Cifrado y firma de un documento de prueba.** Utilizar GPG/OpenSSL con claves generadas exclusivamente para el laboratorio, verificar el descifrado y la firma, documentar los comandos ejecutados y capturar los resultados. No reutilizar claves privadas reales ni subirlas al repositorio.

## 1.7. Evaluación de eficacia y mejora continua

Tras la ejecución del incidente, Nexora Solutions verificará si las medidas preventivas habrían detenido o limitado cada fase: autenticación fuerte para RDP, restricciones de ACL para evitar escalada local, permisos SMB mínimos, monitorización de tareas y flujos de salida, y restauración probada. Los resultados se incorporarán en los apartados 2–4, sin trasladarlos aquí como hechos antes de obtener evidencias.

El plan debe actualizarse cuando se produzca un incidente, cambie la infraestructura, se detecten nuevas vulnerabilidades o los indicadores de formación no alcancen sus objetivos.

## 1.8. Conclusión provisional

El riesgo central de Nexora Solutions no depende de una única debilidad: surge de **varias barreras insuficientes**. La contraseña comprometida permite el acceso RDP; los privilegios mal delimitados amplían el impacto; los permisos SMB excesivos exponen documentos; y la monitorización y recuperación débiles complican la respuesta. La combinación de controles técnicos, procedimientos y capacitación busca romper la cadena en más de un punto. Esta conclusión es conceptual y será contrastada con las pruebas del laboratorio.

**Pendiente para cierre del apartado:** validar los controles en las VM, ejecutar las dos prácticas criptográficas, adjuntar capturas reales, registrar los valores observados y revisar la valoración residual de los riesgos. Las referencias bibliográficas de este apartado están centralizadas exclusivamente en `fuentes/`.
