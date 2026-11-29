# Reunión simulada del equipo de respuesta

**Empresa:** Nexora Solutions S.L.  
**Incidente:** INC-2026-001  
**Modalidad:** simulación académica de mesa con roles asignados.

## Participantes

- **Coordinación de seguridad:** dirige la respuesta y establece prioridades.
- **Analista de seguridad:** explica los indicadores y los límites de las pruebas.
- **Administración de sistemas:** propone las acciones técnicas de contención y recuperación.
- **Dirección:** representa las necesidades de continuidad del negocio.
- **Responsable de privacidad:** valora las consecuencias para los datos personales.

## Desarrollo de la reunión

**Coordinación:** «Se ha comunicado un acceso no autorizado por RDP a una estación de soporte. Necesitamos delimitar el alcance y evitar que continúe la actividad».

**Analista:** «La actividad que investigamos incluye sesiones remotas, tareas programadas y consultas a recursos compartidos. Debemos revisar los eventos y las capturas de red antes de afirmar que hubo extracción de información».

### Situación 1. Aparece otro equipo infectado

**Administración de sistemas:** «Propongo aislar el segundo equipo, revisar si comparte credenciales con el primero y comparar los registros de ambos».

**Coordinación:** «Se amplía el alcance de la investigación y se comprueba si el incidente afecta a más usuarios. El segundo equipo es una hipótesis de la reunión, no una cuarta máquina del laboratorio».

### Situación 2. Posible extracción de datos

**Analista:** «Detectamos señales de una transferencia. Comprobaremos el origen, el destino y qué documentos se han transmitido».

**Privacidad:** «Si hubiera datos personales reales comprometidos, evaluaríamos el riesgo y la posible obligación de informar a la AEPD y a las personas afectadas».

### Situación 3. El atacante mantiene acceso

**Administración de sistemas:** «Antes de reabrir la conectividad, hay que identificar y eliminar la persistencia y revocar las credenciales utilizadas».

**Coordinación:** «El equipo permanecerá aislado mientras no podamos confirmar que el acceso indebido ha sido eliminado».

### Situación 4. Dirección solicita recuperar inmediatamente los servicios

**Dirección:** «Es importante recuperar el servicio cuanto antes. ¿Qué se puede restablecer con seguridad?».

**Coordinación:** «Primero recuperaremos los servicios esenciales desde un estado fiable. No reincorporaremos equipos comprometidos por acelerar la vuelta a la actividad».

## Acuerdos de la simulación

| Acuerdo | Responsable | Justificación |
|---|---|---|
| Contener los equipos afectados | Sistemas y coordinación | Evitar que la intrusión se extienda |
| Preservar y contrastar evidencias | Analista | Determinar el alcance real |
| Revocar accesos no autorizados | Sistemas | Impedir nuevos inicios de sesión |
| Valorar consecuencias sobre datos personales | Privacidad | Cumplir las obligaciones de protección de datos |
| Restablecer los servicios de forma gradual | Dirección y sistemas | Recuperar actividad sin reintroducir la amenaza |
