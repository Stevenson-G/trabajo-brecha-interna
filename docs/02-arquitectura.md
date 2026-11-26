# Arquitectura del laboratorio

## Infraestructura

```mermaid
flowchart LR
    K["KALI-ATTACK<br/>172.16.50.10"] --- E["INT-EXT<br/>172.16.50.0/24"]
    E --- W["NX-WS01 · Windows 11 Pro<br/>172.16.50.20<br/>10.20.30.20"]
    W --- C["INT-CORP<br/>10.20.30.0/24"]
    C --- D["NX-DC01 · Windows Server 2025<br/>10.20.30.10<br/>AD DS / DNS / SMB"]
```

El diagrama representa las interfaces conectadas a cada segmento, **no un encaminamiento automático**. Windows 11 tiene dos interfaces sin actuar como router; Kali no debe tener acceso directo a Windows Server.

| Equipo | RAM | CPU | Disco | Función |
|---|---:|---:|---:|---|
| `KALI-ATTACK` | 4 GB previstos | 2 previstas | Existente | Equipo de pruebas |
| `NX-DC01` | 4 GB | 2 | 50 GB dinámico | Controlador de dominio, DNS y SMB |
| `NX-WS01` | 4 GB | 2 | 64 GB dinámico | Puesto Windows 11 Pro, objetivo de RDP |

## Identidad y servicios

- Dominio: `ad.nexora.test`; NetBIOS: `NEXORA`.
- OU creadas: `Nexora/Usuarios`, `Nexora/Grupos` y `Nexora/Equipos`.
- Grupos: `GG-Soporte`, `GG-Desarrollo`, `GG-Administracion`, `GG-Direccion`.
- Usuarios: `soporte.externo`, `ana.soporte`, `maria.admin`, `svc-mantenimiento`.
- Recursos compartidos: `Publico`, `Clientes`, `Finanzas`, `Proyectos`, con documentos totalmente ficticios.

## Seguridad del entorno

El laboratorio utiliza redes internas VirtualBox. No se habilita el modo puente ni el reenvío IP. Se desactivará el portapapeles bidireccional durante la simulación ofensiva. Los permisos normales SMB/NTFS deben probarse desde una cuenta de dominio antes de introducir la configuración vulnerable, y las opciones de auditoría deben estar activadas antes de producir los eventos que se desean analizar.
