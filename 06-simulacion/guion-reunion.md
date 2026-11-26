# Guion de reunión del equipo de respuesta

**Caso:** INC-2026-001 · Nexora Solutions S.L.  
**Participantes representados:** coordinación, analista, sistemas, dirección y privacidad.

**Coordinación:** «Hay indicios de acceso RDP indebido con una cuenta de soporte. Primero delimitamos qué ocurrió y contenemos el acceso».

**Situación 1 — Otro equipo infectado.**  
**Sistemas:** «Aislaremos ese equipo y compararemos sus registros con los de `NX-WS01`».  
**Coordinación:** «Se amplía la investigación. El equipo adicional es hipotético y no requiere una cuarta VM».

**Situación 2 — Indicios de extracción.**  
**Analista:** «Conservaremos la captura de tráfico y comprobaremos los archivos transferidos antes de confirmar la extracción».  
**Privacidad:** «Si hubiera datos personales reales, evaluaríamos el riesgo y la obligación de comunicación».

**Situación 3 — El atacante mantiene acceso.**  
**Sistemas:** «Revisaremos las sesiones, deshabilitaremos la cuenta afectada y eliminaremos la persistencia identificada».  
**Coordinación:** «No se restablece la conexión hasta comprobar que el acceso indebido ha terminado».

**Situación 4 — Dirección exige recuperar servicios de inmediato.**  
**Dirección:** «Necesitamos restablecer la actividad cuanto antes».  
**Coordinación:** «Recuperaremos primero los servicios esenciales desde un estado fiable; una recuperación precipitada podría reintroducir el incidente».

**Conclusión:** La reunión prioriza contención, preservación de evidencias, recuperación comprobada y comunicación proporcionada al alcance realmente identificado.
