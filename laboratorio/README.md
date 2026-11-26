# Laboratorio de Operación Brecha Interna

El entorno reproduce una intrusión controlada en la empresa ficticia Nexora Solutions S.L. Está compuesto por Kali Linux, Windows Server 2025 (`NX-DC01`) y Windows 11 Pro (`NX-WS01`).

## Infraestructura configurada

El servidor `NX-DC01` tiene asignada la dirección `10.20.30.10/24`, actúa como controlador de dominio `ad.nexora.test` y dispone de DNS y recursos SMB. Windows 11 Pro `NX-WS01` pertenece al dominio y tiene interfaces `172.16.50.20/24` y `10.20.30.20/24`. Ambas redes carecen de puerta de enlace configurada.

En el dominio se han creado las OU `Nexora/Usuarios`, `Nexora/Grupos` y `Nexora/Equipos`; los grupos `GG-Soporte`, `GG-Desarrollo`, `GG-Administracion`, `GG-Direccion`; y los usuarios `soporte.externo`, `ana.soporte`, `maria.admin` y `svc-mantenimiento`. Los recursos compartidos `Publico`, `Clientes`, `Finanzas` y `Proyectos` contienen archivos de prueba sin datos reales.

## Pruebas por completar en el laboratorio

1. Verificar acceso real a SMB con `soporte.externo` y comprobar permisos NTFS y del recurso compartido.
2. Conectar Kali a `INT-EXT`, con IP `172.16.50.10/24`, y comprobar que no alcance directamente el servidor.
3. Preparar RDP y activar la auditoría necesaria en Windows 11 y Server antes del ataque.
4. Guardar una instantánea del entorno con una configuración conocida y segura.
5. Ejecutar de forma controlada las fases del incidente y contrastar sus resultados con los registros.
6. Bloquear el acceso no autorizado y comprobar la recuperación del servicio y los datos ficticios.

La creación de usuarios, carpetas y compartidos **no prueba** todavía el funcionamiento correcto de sus permisos. No se presenta ninguna fase ofensiva como realizada hasta disponer de registros de ejecución.

## Límites de seguridad

No usar modo puente, cuentas personales ni datos reales. No habilitar comunicación directa Kali → DC. Desactivar portapapeles compartido y carpetas del anfitrión antes de ejecutar pruebas ofensivas. Mantener las contraseñas fuera de GitHub y ejecutar únicamente scripts benignos y reversibles en los equipos autorizados.
