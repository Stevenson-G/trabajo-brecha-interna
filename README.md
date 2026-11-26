# Operación Brecha Interna

**Trabajo práctico de gestión de incidentes de ciberseguridad**  
**Empresa ficticia:** Nexora Solutions S.L. · 40 empleados

## Incidente estudiado

Se simula que un tercero utiliza credenciales comprometidas de `soporte.externo` para acceder por RDP a `NX-WS01`. Desde esa sesión se investigan los recursos del dominio, los accesos a carpetas SMB y una posible transferencia de documentos ficticios. Después se realiza la contención, la revisión de evidencias y la recuperación del servicio.

Es una **simulación autorizada**, basada de forma general en técnicas documentadas para BianLian. No se atribuye ningún ataque real a Nexora. El acceso a un archivo SMB alojado en `NX-DC01` no significa que se haya comprometido el controlador de dominio.

## Laboratorio

| Equipo | Función | Dirección |
|---|---|---|
| `KALI-ATTACK` | Origen simulado; red pendiente de verificar | `172.16.50.10` prevista |
| `NX-WS01` | Windows 11 Pro, puesto afectado | `172.16.50.20` / `10.20.30.20` |
| `NX-DC01` | Windows Server 2025, AD DS, DNS y SMB | `10.20.30.10` |

Redes internas VirtualBox: `INT-EXT` e `INT-CORP`. Dominio: `ad.nexora.test`. Kali no debe alcanzar directamente al servidor.

## Desarrollo del trabajo

1. [Prevención y concienciación](01-prevencion-concienciacion/informe.md)
2. [Detección y auditoría](02-deteccion-auditoria/informe.md)
3. [Investigación y análisis](03-investigacion-analisis/informe.md)
4. [Respuesta y recuperación](04-respuesta-recuperacion/informe.md)
5. [Notificación y CERT/CSIRT](05-notificacion-cert/informe.md)
6. [Simulación de la reunión](06-simulacion/informe.md)

Las prácticas se organizan en [plan de pruebas](docs/03-plan-de-pruebas.md) y se relacionan con los requisitos del profesor en la [matriz de cobertura](docs/04-matriz-cobertura.md). Las capturas y resultados aún pendientes se añadirán a `evidencias/`. Bibliografía centralizada en [`fuentes/REFERENCIAS.md`](fuentes/REFERENCIAS.md).

**Estado:** infraestructura Windows y recursos SMB creados; todavía no están validados los permisos efectivos, la integración de Kali ni las pruebas de intrusión y respuesta. Las tablas vacías son espacios para **resultados reales, no pruebas ya ejecutadas**.

**Cuestión pendiente de aprobación docente:** el enunciado pide investigar un correo y un archivo malicioso. Este trabajo propone estudiar en su lugar un inicio RDP con credenciales comprometidas. Se deja identificada la diferencia hasta que el profesor confirme que acepta la adaptación.

**Entrega requerida:** PDF con portada, índice, seis apartados, capturas, herramientas/resultados, conclusiones y fuentes; publicado en GitHub según el enunciado.
