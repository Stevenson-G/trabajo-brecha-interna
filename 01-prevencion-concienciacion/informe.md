# 1. Prevención y concienciación

**Escenario:** uso indebido de la cuenta `soporte.externo` y acceso a documentos corporativos.

## 1.1. Riesgos y medidas

| Riesgo | Medida propuesta |
|---|---|
| Credenciales comprometidas | Cuentas individuales, contraseñas seguras, MFA cuando esté disponible y revisión de cuentas |
| RDP no autorizado | Limitar usuarios autorizados, redes de origen y accesos remotos |
| Carpetas con permisos excesivos | Mínimo privilegio y revisión de permisos SMB y NTFS |
| Pérdida o alteración de documentos | Defender, actualizaciones y copias de seguridad verificadas |
| Phishing | Formación y canal de aviso a informática |

## 1.2. Normas para puestos de trabajo

No compartir credenciales; bloquear la pantalla; mantener antivirus, firewall y actualizaciones; acceder solo a los documentos necesarios; no habilitar RDP sin autorización; comunicar incidentes rápidamente.

## 1.3. Plan de concienciación

| Actividad | Público | Frecuencia propuesta |
|---|---|---|
| Seguridad de cuentas y acceso remoto | Toda la plantilla | Incorporación |
| Identificación de phishing | Toda la plantilla | Semestral |
| Comunicación de incidentes | Toda la plantilla | Trimestral |

Material entregado: [cartel de phishing](cartel-phishing.pdf) y [guía de buenas prácticas](guia-buenas-practicas.md).

## 1.4. Aplicación de la criptografía

| Concepto exigido | Utilidad en seguridad |
|---|---|
| Cifrado simétrico | Confidencialidad de archivos con una clave compartida |
| Cifrado asimétrico | Protección/intercambio de claves mediante par pública-privada |
| Función hash | Verificación de integridad; se demostrará con SHA-256 en el laboratorio |
| Certificado digital | Asociación verificable de una identidad a una clave pública |
| Firma electrónica | Autenticidad e integridad cuando se emplean mecanismos de firma adecuados |
| PKI | Emisión, validación y revocación de certificados |
| Diffie-Hellman | Acuerdo de claves sobre un canal potencialmente inseguro |

## 1.5. Comprobación práctica

| Prueba | Equipo / herramienta | Resultado obtenido | Captura |
|---|---|---|---|
| Política de contraseñas del dominio | `NX-DC01` · `Get-ADDefaultDomainPasswordPolicy` | — | — |
| Estado del firewall | `NX-WS01` · `Get-NetFirewallProfile` | — | — |

Estas comprobaciones muestran configuraciones observadas; no demuestran por sí solas que todas las medidas propuestas estén implantadas.
