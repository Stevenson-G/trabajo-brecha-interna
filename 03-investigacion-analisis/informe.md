# 3. Investigación y análisis

El análisis del incidente de Nexora Solutions S.L. se centra en el acceso no autorizado mediante RDP, la utilización de una cuenta de soporte, las tareas ejecutadas en el equipo y la consulta o transferencia de documentos internos. El correo electrónico no es el vector de entrada de este caso; por tanto, la investigación se dirige a **sesiones, procesos, permisos y comunicaciones**.

## 3.1. Evidencias que se deben recopilar

| Evidencia | Sistema | Finalidad |
|---|---|---|
| Registros de autenticación y sesiones RDP | `NX-WS01` y `NX-DC01` | Determinar usuario, fecha, hora y tipo de acceso |
| Procesos y tareas programadas | `NX-WS01` | Investigar actividades no autorizadas y persistencia |
| Acceso a recursos compartidos SMB | `NX-DC01` | Comprobar con qué cuenta se consultaron los documentos |
| Registros de firewall y captura de red | Windows y Kali | Relacionar el origen y destino de las conexiones |
| Archivos originales y copias transferidas | Windows y Kali | Comprobar el contenido y su integridad |
| Permisos de usuarios y carpetas | Active Directory y NTFS/SMB | Identificar la configuración que permitió los accesos |

Cuando sea posible se registran primero la hora del sistema, las sesiones, los procesos y las conexiones activas, ya que esos datos pueden desaparecer. Se conservan los registros originales y se trabaja sobre copias para evitar alterarlos.

## 3.2. Análisis del acceso por RDP

La cuenta `soporte.externo` es el punto de partida. Los eventos de seguridad de Windows permiten buscar el identificador **4624** y, dentro de él, el **tipo de inicio de sesión 10**, correspondiente a un acceso remoto interactivo cuando se registre como tal. También se revisan los eventos **4625** si hubo intentos fallidos, junto con la hora, el equipo y la dirección de origen cuando consten en los registros.

El objetivo es contrastar la autenticación con la sesión establecida y con las acciones realizadas posteriormente. Un inicio de sesión correcto no implica por sí solo que el usuario actuase legítimamente.

## 3.3. Actividad del equipo y accesos SMB

Se estudian las tareas programadas, los procesos asociados y los cambios en el sistema. Una tarea nueva o modificada se contrasta con las cuentas que pueden administrarla y con su finalidad. Para los recursos compartidos se revisan los eventos de acceso y comprobación de permisos, como **5140, 5145** y, cuando se haya habilitado la auditoría de objetos, **4663**.

El acceso a un documento del servidor desde Windows 11 demuestra uso del recurso compartido; no implica que se haya tomado control del servidor ni de Active Directory.

## 3.4. Análisis de conexiones y posible extracción

Las comunicaciones relevantes son la entrada RDP desde `172.16.50.10` a `172.16.50.20` (TCP 3389), la consulta SMB desde `10.20.30.20` a `10.20.30.10` (TCP 445) y la transferencia simulada desde Windows 11 hacia un receptor de Kali. Se comparan registros, horas, direcciones, puertos y archivos para determinar qué ocurrió.

La mera existencia de una conexión no acredita una extracción: para confirmar la transferencia se necesita contrastar el registro del receptor, los archivos obtenidos y sus características.

## 3.5. Integridad y cadena de custodia

Cada evidencia se identifica indicando fecha, hora y zona horaria, sistema de procedencia, persona responsable, ruta de almacenamiento y operaciones realizadas. La [cadena de custodia](cadena-custodia.csv) recoge su conservación y acceso. Los archivos se copian sin modificar el original y se comparan sus resúmenes SHA-256.

En PowerShell, el cálculo puede realizarse mediante:

```powershell
Get-FileHash -Path 'C:\Nexora\Datos\Clientes\clientes.txt' -Algorithm SHA256
```

En Kali Linux se puede comparar con:

```bash
sha256sum clientes.txt
```

El mismo hash en archivos del mismo contenido aporta una comprobación de integridad, pero no prueba quién accedió a ellos ni cuándo. Si se modifica un archivo, se documentan por separado los valores antes y después.

## 3.6. Reconstrucción de la secuencia

La [línea temporal](linea-temporal.csv) organiza los accesos RDP, las tareas, la consulta de documentos y la transferencia simulada. Cada evento se relaciona con el registro que lo respalda, indicando los límites de la información disponible. Esta correlación permite determinar el alcance del incidente y justificar las actuaciones de contención y recuperación.
