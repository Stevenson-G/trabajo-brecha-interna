# Laboratorio — estado real y próximos pasos

| VM | Red / IP | Estado conocido |
|---|---|---|
| `NX-DC01` | `INT-CORP` · `10.20.30.10` | Windows Server 2025, AD/DNS, grupos, cuentas, documentos y cuatro compartidos SMB creados |
| `NX-WS01` | `INT-EXT` · `172.16.50.20`; `INT-CORP` · `10.20.30.20` | Windows 11 Pro unido a `ad.nexora.test` |
| `KALI-ATTACK` | `INT-EXT` · `172.16.50.10` prevista | Kali preexistente; red y IP pendientes de validar |

## Pendiente

1. Desde `NX-WS01`, comprobar permisos SMB/NTFS de `soporte.externo` sobre `Publico` y `Clientes`. La creación del recurso compartido **no prueba el acceso efectivo**.
2. Conectar Kali a `INT-EXT` y comprobar que alcanza Windows 11, **pero no** directamente el controlador de dominio.
3. Preparar registros y la sesión RDP en `NX-WS01`; guardar la configuración inicial.
4. Realizar las pruebas LAB-02 a LAB-08 de [`docs/03-plan-de-pruebas.md`](../docs/03-plan-de-pruebas.md) e incorporar evidencias reales.

**Límites:** redes internas aisladas sin puente ni reenvío IP; sin datos personales auténticos ni malware. Desactivar el portapapeles bidireccional antes de la simulación.
