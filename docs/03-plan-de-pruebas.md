# Pruebas del laboratorio y relación con la entrega

Se utilizan únicamente tres máquinas en redes aisladas. El objetivo de cada prueba es disponer de un **resultado comprobable y una captura útil**, no realizar configuraciones adicionales sin relación con el enunciado.

| Prueba | Acción concreta | Apartado que demuestra | Comprobación / captura |
|---|---|---|---|
| LAB-00 / LAB-01 | Verificar equipos, dominio, DNS, cuentas y recursos compartidos | Contexto de los apartados 2 y 3 | Configuración de `NX-DC01` y `NX-WS01`; permisos SMB efectivos |
| LAB-02 | Comprobar desde Kali qué puertos presenta Windows 11 | 2. Herramientas de detección | Resultado del reconocimiento autorizado |
| LAB-03 | Acceder por RDP con `soporte.externo` | 2. Registros; 3. Investigación | Sesión y evento 4624 tipo 10 si está registrado |
| LAB-04 / LAB-07 | Consultar usuarios, recursos SMB y acceso permitido/denegado | 2 y 3. Sistemas, registros y alcance | Accesos, permisos y eventos si se habilitó auditoría |
| LAB-05 / LAB-06 | Reproducir tarea de mantenimiento insegura y persistencia benigna | 3. Acciones del atacante; 4. Eliminación | Tarea creada, identificada y posteriormente retirada |
| LAB-08 | Transferir documento ficticio desde Windows a Kali | 3. Conexiones, integridad | Tráfico, archivo recibido y hashes |
| LAB-09 | Cifrar y recuperar una **copia** ficticia de prueba | 4. Recuperación (demostración complementaria) | Archivo recuperado y hash comparado |
| LAB-10 / LAB-11 | Aislar equipo, deshabilitar cuenta y corregir permisos | 4. Contención y erradicación | Repetición de pruebas antes/después |
| LAB-12 | Validar los accesos autorizados y la integridad | 4. Recuperación | Funcionamiento de AD/SMB y documentos |

Para reducir trabajo, las fases LAB-05, LAB-06 y LAB-09 se documentan solo en la medida en que aporten evidencia directa al recorrido definido. **El enunciado no exige demostrar malware real, escalada de privilegios ni cifrado extorsivo.** El incidente simulado mantiene su historia, pero la entrega se concentra en los requisitos de evaluación.

## Situación del entorno confirmada en el chat

- `NX-DC01`: Windows Server 2025, Active Directory y DNS funcionando, cuatro cuentas creadas y cuatro recursos SMB compartidos.
- `NX-WS01`: Windows 11 Pro unido a `ad.nexora.test`, con las IP de las dos redes configuradas y conectividad AD/DNS comprobada.
- Kali: máquina existente, pero aún sin integrar ni verificar en `INT-EXT`.
- Sin comprobación definitiva de permisos SMB desde `soporte.externo`; sin sesión RDP ofensiva, transferencia ni respuesta ejecutadas.

No debe confundirse una configuración preparada con el resultado de una prueba. Las capturas de preparación ya compartidas por el autor no se consideran incorporadas a GitHub hasta que se guarden allí.
