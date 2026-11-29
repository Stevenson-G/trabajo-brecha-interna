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
| NX-DC01 | Windows Server 2025 Evaluation Standard Desktop Experience | 4 GB | 2 | 50 GB dinámico |
| NX-WS01 | Windows 11 Pro | 4 GB | 2 | 64 GB dinámico |

El consumo nominal simultáneo aproximado es de 12 GB de RAM; el resto queda para el equipo anfitrión y otros procesos. Los discos dinámicos no ocupan inmediatamente su tamaño máximo. Reservar espacio de seguridad suficiente para ISO, actualizaciones, evidencias y snapshots.

## Identidad, estructura empresarial y permisos

- Dominio: `ad.nexora.test` / `NEXORA`.
- OU propuestas: `Usuarios`, `Equipos`, `Grupos`.
- Grupos: `GG-Desarrollo`, `GG-Soporte`, `GG-Administracion`, `GG-Direccion`.
- Cuentas de laboratorio: `soporte.externo`, `ana.soporte`, `maria.admin`, `svc-mantenimiento`, `AdminLab` (cuenta local de NX-WS01). No es necesario crear 40 usuarios de prueba.
- Compartidos de laboratorio: `Publico`, `Clientes`, `Finanzas`, `Proyectos`. Solo datos ficticios.
- En E01 se ha verificado el acceso permitido a `Publico` y denegado a `Clientes`. No se han modificado permisos para introducir una debilidad deliberada.

## Seguridad e instalación

1. Crear VM y configurar redes internas antes de instalar roles vulnerables.
2. Instalar Windows Server con AD DS/DNS, Windows 11 y unión al dominio.
3. Aplicar actualizaciones y crear línea base; activar auditoría antes de pruebas.
4. Probar DNS, unión al dominio y SMB; comprobar que Kali **no puede** llegar al servidor.
5. Conservar snapshots limpios y documentar los permisos existentes; **no crear debilidades nuevas** sin que el enunciado lo exija y el autor lo autorice.
6. Mantener el entorno aislado y restaurar una configuración segura cuando finalicen las pruebas.

## Comprobaciones pendientes (no ejecutar fuera del laboratorio)

- Verificar la IP en cada tarjeta, DNS, ping limitado y acceso SMB legítimo.
- Comprobar ausencia de acceso desde Kali a `10.20.30.10`.
- Comprobar que los clientes nunca tienen un adaptador puente ni rutas hacia la LAN doméstica durante el escenario.
- Comprobar el número real de versión/ISO disponible; si una edición cambia, solicitar aprobación antes de alterar la especificación.
