# Apartado 3. Investigación y análisis (20 %)

## 3.1. Objetivo

Reconstruir la intrusión y comprobar qué afirmaciones están realmente respaldadas por evidencias. Evitar atribuciones, cronologías y resultados fabricados.

## 3.2. Evidencias a recopilar

- Exportación de registros `Security` y `System` del cliente y servidor; logs de Sysmon y Defender.
- Configuración de tarjetas de red, estado de cuentas, grupos, GPO, permisos NTFS/share y estado de RDP.
- Configuraciones y eventos de tareas programadas.
- Inventario de procesos, servicios y conexiones activas tomadas en el momento adecuado.
- Capturas de paquetes filtradas en laboratorio y registro del receptor de exfiltración ficticia.
- Copias de archivos de prueba, tamaños, rutas y hash SHA-256 antes/después.
- Para cubrir el enunciado original, una **práctica adicional** de un correo `.eml` ficticio y un adjunto inocuo; no se cambiará el vector principal RDP.

## 3.3. Integridad y custodia

1. Asignar identificador único a cada evidencia (`EV-001`, etc.).
2. Registrar origen, fecha/hora, zona horaria, persona que recoge y metodología.
3. Preservar originales en ubicación de acceso restringido; analizar copias.
4. Calcular SHA-256 del archivo al adquirirlo y comprobarlo después de copiarlo.
5. Anotar todo traslado, acceso y modificación autorizada en `03-investigacion-analisis/cadena-custodia.csv`.
6. Evitar publicar EVTX, PCAP o volcados completos en GitHub sin revisar si contienen secretos; publicar resultados anonimizados y hashes cuando proceda.

## 3.4. SHA-256 — comandos que se ejecutarán más adelante

**Windows PowerShell (en copia de laboratorio):**

```powershell
Get-FileHash -Path '.\evidencia.txt' -Algorithm SHA256
```

**Kali Linux:**

```bash
sha256sum evidencia.txt
```

Se comparará el resultado original con una copia modificada, y se explicará por qué hashes diferentes indican contenido diferente. El hash no demuestra por sí mismo procedencia, autoría ni fecha legal.

## 3.5. Cronología forense — plantilla

| Hora con zona | Equipo/fuente | Evento | Evidencia | Confianza |
|---|---|---|---|---|
| PENDIENTE | NX-WS01 | Inicio sesión RDP | EV-___ | Por verificar |
| PENDIENTE | NX-WS01 | Tarea creada | EV-___ | Por verificar |
| PENDIENTE | NX-DC01 | Acceso SMB | EV-___ | Por verificar |
| PENDIENTE | KALI-ATTACK | Transferencia ficticia | EV-___ | Por verificar |
