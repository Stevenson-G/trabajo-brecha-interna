# Arquitectura del laboratorio

```mermaid
flowchart LR
    K["KALI-ATTACK<br/>172.16.50.10 prevista"] --- E["INT-EXT<br/>172.16.50.0/24"]
    E --- W["NX-WS01 · Windows 11 Pro<br/>172.16.50.20<br/>10.20.30.20"]
    W --- C["INT-CORP<br/>10.20.30.0/24"]
    C --- D["NX-DC01 · Windows Server 2025<br/>10.20.30.10<br/>AD / DNS / SMB"]
```

El diagrama muestra **interfaces conectadas a segmentos**, no una ruta de tráfico a través de Windows 11. El reenvío IP está prohibido; Kali no debe acceder directamente a `NX-DC01`.

| VM | Recursos | Función | Estado |
|---|---|---|---|
| `KALI-ATTACK` | 4 GB RAM y 2 vCPU previstos; disco existente | Emulación del origen | Instalada anteriormente; integración pendiente |
| `NX-WS01` | 4 GB RAM, 2 vCPU, 64 GB VDI | Windows 11 Pro | Unido al dominio |
| `NX-DC01` | 4 GB RAM, 2 vCPU, 50 GB VDI | Windows Server 2025 Evaluation | AD/DNS y recursos SMB creados |

**Dominio:** `ad.nexora.test` (`NEXORA`). **Cuentas:** `soporte.externo`, `ana.soporte`, `maria.admin`, `svc-mantenimiento`. **Carpetas:** `Publico`, `Clientes`, `Finanzas`, `Proyectos`.

**Pendiente de comprobar:** permisos SMB y NTFS efectivos, RDP, auditoría, configuración de Kali y ausencia de acceso directo Kali → servidor. No utilizar adaptador puente, carpetas compartidas con el anfitrión ni portapapeles bidireccional durante las pruebas ofensivas.
