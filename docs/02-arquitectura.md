# Diseño de arquitectura del laboratorio

## Diagrama

```mermaid
flowchart TD
  K["KALI-ATTACK\n172.16.50.10"] --> E["INT-EXT\n172.16.50.0/24"]
  E --> W["NX-WS01\n172.16.50.20 / 10.20.30.20"]
  W --> C["INT-CORP\n10.20.30.0/24"]
  C --> D["NX-DC01\n10.20.30.10\nAD DS / DNS / SMB"]
```

La conexión del diagrama representa **topología lógica**, no necesariamente direccionamiento/ruteo IP entre redes. Windows 11 tiene dos interfaces pero no realiza encaminamiento IP. Kali y Windows Server nunca comparten un segmento de red.

## Recursos

| Equipo | SO | RAM | vCPU | Disco |
|---|---|---:|---:|---:|
| KALI-ATTACK | Kali Linux existente (verificar versión) | 4 GB | 2 | Disco existente, 40 GB estimados |
| NX-DC01 | Windows Server 2025 Evaluation Standard Desktop Experience | 6 GB | 2 | 60 GB dinámico |
| NX-WS01 | Windows 11 Enterprise Evaluation | 8 GB | 4 | 72 GB dinámico |

El consumo nominal simultáneo es 18 GB de RAM; host 14 GB restantes antes de sobrecostes. Los discos dinámicos no ocupan inmediatamente su tamaño máximo. Reservar espacio de seguridad suficiente para ISO, actualizaciones, evidencias y snapshots.

## Identidad, estructura empresarial y permisos

- Dominio: `ad.nexora.test` / `NEXORA`.
- OU propuestas: `Usuarios`, `Equipos`, `Grupos`.
- Grupos: `GG_Desarrollo`, `GG_Soporte`, `GG_Administracion`, `GG_Direccion`.
- Cuentas de laboratorio: `soporte.externo`, `ana.soporte`, `maria.admin`, `svc-mantenimiento`, `admin.lab`, `auditor.lab`. El resto de 40 cuentas se podrán generar ficticiamente con CSV.
- Compartidos de laboratorio: `Publico`, `Clientes`, `Finanzas`, `Proyectos`. Solo datos ficticios.
- La debilidad de permisos se aplicará a **una carpeta de prueba** y se restaurará tras investigación.

## Seguridad e instalación

1. Crear VM y configurar redes internas antes de instalar roles vulnerables.
2. Instalar Windows Server con AD DS/DNS, Windows 11 y unión al dominio.
3. Aplicar actualizaciones y crear línea base; activar auditoría antes de pruebas.
4. Probar DNS, unión al dominio y SMB; comprobar que Kali **no puede** llegar al servidor.
5. Crear snapshots limpios; introducir configuraciones débiles exclusivamente para las prácticas, en orden documentado.
6. Aislar al terminar y recuperar desde la configuración segura.

## Comprobaciones pendientes (no ejecutar fuera del laboratorio)

- Verificar la IP en cada tarjeta, DNS, ping limitado y acceso SMB legítimo.
- Comprobar ausencia de acceso desde Kali a `10.20.30.10`.
- Comprobar que los clientes nunca tienen un adaptador puente ni rutas hacia la LAN doméstica durante el escenario.
- Comprobar el número real de versión/ISO disponible; si una edición cambia, solicitar aprobación antes de alterar la especificación.
