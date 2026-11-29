# AEGIX — Política de Privacidad / Privacy Policy

Fecha / Date: 29 de noviembre de 2026 / November 29, 2026.
Aplicación / Application: AEGIX (1576722522051707013).
Responsable / Operator: equipo de desarrollo AEGIX (AdonisJared).

## Español

### 1. Alcance y datos
Esta política corresponde a la versión 0.1.0 en modo observación, aún no desplegada en producción según el estado conocido. Cuando se ejecuta en un servidor autorizado, AEGIX recibe eventos de incorporación de miembros, datos de servidor y permisos, eventos sensibles de auditoría (identificadores de servidor, evento, ejecutor y objetivo, tipo de acción), marcas temporales e información necesaria para responder a comandos. Cuenta incorporaciones por servidor. El código actual no recoge contenido de mensajes, mensajes privados, contraseñas ni datos de pago. La biblioteca de Discord puede almacenar temporalmente datos de la API en memoria.

### 2. Finalidad
Monitorización de seguridad, detección de patrones de entradas y acciones administrativas repetidas, alertas, diagnóstico y revisión de incidentes. Las alertas no constituyen pruebas concluyentes. No se aplican sanciones automáticas ni se venden datos, se utilizan para publicidad o se emplean para entrenar IA.

### 3. Destinatarios
Discord proporciona los eventos y recibe las alertas. Los administradores deben restringir el canal de alertas a personal autorizado. El equipo operador puede consultar registros técnicos para mantenimiento e incidentes. Si se utiliza Railway, este proveedor procesa datos y registros necesarios para el alojamiento. Podrán realizarse comunicaciones exigidas por ley. No se comparten datos con anunciantes.

### 4. Conservación
No existe base de datos persistente en la versión actual. Los contadores y registros de deduplicación en memoria desaparecen al reiniciar. Los registros emitidos a la salida del proceso pueden conservarse en el proveedor de alojamiento y las alertas de Discord pueden permanecer hasta que se eliminen. Antes del despliegue, el operador debe configurar y verificar los controles de retención y eliminación, limitarla a lo necesario y actualizar esta política. No se afirma un plazo técnico de conservación que aún no se ha comprobado. Los datos de API se actualizarán o eliminarán sin demora injustificada cuando se solicite, dejen de ser necesarios, termine el servicio o lo exijan Discord o la ley, salvo obligación legal de conservarlos.

### 5. Derechos y contacto
Para solicitar acceso, corrección o eliminación, o plantear consultas, utiliza [el repositorio de soporte](https://github.com/AdonisJared/AEGIX-Legal/issues/new) o pide al administrador de tu servidor que te ponga en contacto con el operador. Abre una solicitud con título genérico y pide un canal privado para verificar identidad y tramitarla; no publiques identificadores personales, credenciales ni registros sensibles. El operador deberá facilitar una vía privada y responder sin demora injustificada. Retirar el bot detiene nuevos eventos de ese servidor, pero no borra automáticamente registros previos.

### 6. Seguridad y cambios
El operador debe proteger las credenciales, limitar los permisos y el acceso a registros y verificar los controles de privacidad antes de desplegar. Ningún sistema garantiza seguridad absoluta. Esta política debe actualizarse antes de introducir nuevos tratamientos, como IA, bases de datos o copias de seguridad. Consulta también la [Política de Privacidad de Discord](https://discord.com/privacy).

## English

This notice covers observation-only v0.1.0, not yet deployed to production as far as known. AEGIX receives member-join events, guild and permission information, selected audit-log event IDs, actor and target IDs, action types, timestamps and information needed for command responses. It counts joins per guild. The current code does not collect message content, private messages, passwords or payment data. Discord library caches may temporarily store API data.

Data is used for security monitoring, alerts, diagnostics and incident review. Alerts are not conclusive evidence. This version does not automatically sanction users. Data is not sold, used for advertising or AI training.

Discord supplies events and receives alerts. Authorized server staff may see alerts in configured channels. Operators may access technical logs. If Railway is used, it processes hosting data and logs. Disclosure may be required by law.

There is no persistent application database in this release. In-memory counters reset on restart. Hosting logs and Discord alerts may persist. Before deployment, the operator must verify retention and deletion controls, limit retention to what is necessary and update this notice. API data must be promptly updated or deleted upon applicable requests, when no longer necessary, when the service ends or as required by Discord or law, except where legally required to retain it.

To request access, correction or deletion, use [the support repository](https://github.com/AdonisJared/AEGIX-Legal/issues/new) or ask your server administrator to connect you with the operator. Request a private contact channel using a generic issue title; do not post personal identifiers, credentials or sensitive logs publicly. The operator must provide a private means of handling requests and respond without undue delay. Removing the bot stops new events but does not automatically erase historical logs.

The operator must protect credentials, restrict permissions and access to logs, and verify privacy controls before deployment. No security system is infallible. This notice must be updated before adding new data processing features. See also [Discord's Privacy Policy](https://discord.com/privacy).
