# 1. Prevención y concienciación

Nexora Solutions S.L. es una empresa de servicios tecnológicos con 40 empleados. El incidente analizado consiste en el uso no autorizado de una cuenta de soporte para acceder por RDP a un equipo de la empresa. En un escenario real, una vez dentro, un atacante **podría** aprovechar permisos excesivos y acceder a documentación compartida; **estas acciones no se demostraron** en E01–E06.

Para disminuir la probabilidad y las consecuencias de un incidente similar, se establecen las siguientes medidas de prevención y formación.

## 1.1. Riesgos y amenazas principales

| Amenaza | Riesgo para Nexora Solutions | Medida preventiva |
|---|---|---|
| Robo de credenciales | Acceso a cuentas corporativas sin autorización | Contraseñas únicas y autenticación multifactor (MFA) |
| Acceso remoto inseguro | Entrada a un ordenador por RDP | Permitir el acceso remoto solo a usuarios y equipos autorizados |
| Permisos excesivos | Consulta de archivos o ejecución de tareas sin necesidad laboral | Aplicar el principio de mínimo privilegio |
| Malware y ransomware | Pérdida o bloqueo de archivos | Antivirus, actualizaciones y copias de seguridad |
| Phishing | Robo de contraseñas o descarga de archivos peligrosos | Formación y comprobación de mensajes sospechosos |
| Falta de supervisión | Detección tardía de accesos anómalos | Registrar los accesos y establecer un canal de aviso |

En el caso estudiado destacan especialmente la protección del acceso remoto y la revisión de permisos sobre los recursos compartidos.

## 1.2. Normas de seguridad para los puestos de trabajo

1. Utilizar una cuenta personal y no compartir contraseñas ni códigos de verificación.
2. Activar MFA en los servicios donde esté disponible.
3. Bloquear la sesión de Windows al ausentarse del puesto (`Windows + L`).
4. Mantener los equipos actualizados y no desactivar el antivirus ni el firewall.
5. No instalar programas ni abrir adjuntos desconocidos sin autorización.
6. Usar únicamente los accesos remotos autorizados por la empresa.
7. Consultar y compartir solo la documentación necesaria para el trabajo.
8. No almacenar documentos de clientes en cuentas o dispositivos personales.
9. Comunicar de inmediato cualquier acceso extraño, alerta o cambio inesperado en el equipo.

## 1.3. Plan de formación y concienciación

El plan se dirige a los 40 empleados y combina una explicación inicial con recordatorios breves.

| Actividad | Contenido | Frecuencia |
|---|---|---|
| Sesión de seguridad | Contraseñas, MFA, bloqueo de pantalla y acceso remoto | Al incorporarse a la empresa |
| Taller de phishing | Identificación de correos falsos, enlaces y archivos sospechosos | Cada seis meses |
| Recordatorio de incidentes | Cómo informar de un problema y qué datos facilitar al equipo de informática | Trimestral |

La formación se evalúa con un cuestionario corto y un ejemplo de correo sospechoso. El objetivo es comprobar que los empleados reconocen señales de fraude y saben a quién avisar.

## 1.4. Materiales de concienciación

Se incluyen dos materiales dirigidos a los empleados:

- **Cartel de phishing:** muestra señales de alerta como remitentes falsos, mensajes urgentes, enlaces extraños y solicitudes inesperadas de códigos MFA.
- **Guía de buenas prácticas:** resume las recomendaciones para proteger cuentas, ordenadores, documentos y accesos remotos.

Aunque el acceso inicial del caso se produce por RDP, el phishing se trata como amenaza habitual y como parte de las actividades de concienciación de la empresa.

## 1.5. Conceptos básicos de criptografía

| Concepto | Utilidad en la empresa |
|---|---|
| **Cifrado simétrico** | Protege archivos mediante una misma clave secreta para cifrar y descifrar. |
| **Cifrado asimétrico** | Permite proteger información mediante un par de claves, pública y privada. |
| **Función hash** | Genera una huella digital que ayuda a comprobar si un archivo ha cambiado. |
| **Certificado digital** | Vincula una identidad con una clave pública y permite comprobarla. |
| **Firma electrónica** | Permite firmar documentos; una firma digital criptográfica también permite verificar su integridad. |
| **PKI** | Es la infraestructura utilizada para emitir, administrar y revocar certificados digitales. |
| **Diffie-Hellman** | Permite acordar un secreto compartido utilizado para establecer claves de comunicación segura; requiere autenticación para evitar suplantaciones. |

El cifrado ayuda a proteger la confidencialidad de los documentos. Las funciones hash facilitan la comprobación de integridad, especialmente durante una investigación de seguridad. Los certificados y las firmas digitales permiten verificar identidades y autenticidad cuando se utilizan correctamente.

## 1.6. Conclusión

La protección de credenciales, el control del acceso remoto, la limitación de permisos y la formación de los empleados reducen las oportunidades de ataque. Estas medidas también ayudan a que una intrusión tenga menor alcance y pueda detectarse antes.
