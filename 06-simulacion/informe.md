# 6. Simulación de una reunión de respuesta

La actividad representa una reunión del equipo de respuesta a incidentes de Nexora Solutions S.L. El ejercicio se desarrolla como una **simulación de mesa**: se asignan papeles a coordinación de seguridad, análisis técnico, administración de sistemas, dirección y privacidad, sin añadir equipos virtuales al laboratorio.

## Circunstancias y decisiones

| Situación planteada | Decisión justificada |
|---|---|
| Se descubre otro equipo infectado | Ampliar el alcance de la investigación, aislarlo y comparar sus indicadores con los del primer equipo. En el ejercicio, ese segundo equipo es hipotético. |
| Aparecen indicios de extracción de datos | Conservar los registros, comprobar qué archivos pudieron transferirse y valorar las obligaciones relativas a datos personales. |
| El atacante conserva acceso | Mantener la contención, revisar las cuentas y eliminar el mecanismo de persistencia antes de recuperar los servicios. |
| Dirección pide recuperación inmediata | Priorizar los servicios esenciales, pero restaurarlos solo cuando sea razonable confiar en que no volverán a comprometerse. |

Las decisiones se apoyan en los principios de contención, preservación de evidencias y recuperación segura. La presión por recuperar servicios no debe conducir a restablecer una conexión insegura.

El [guion de la simulación](guion-reunion.md) recoge las intervenciones de los participantes y la justificación de sus decisiones.
