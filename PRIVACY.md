# AEGIX · Política de Privacidad / Privacy Policy

**Edición legal 3.0 · 7 de diciembre de 2026 / December 7, 2026**

Aplicación / Application: AEGIX (Discord ID `1576722522051707013`)  
Responsable del proyecto / Project operator: equipo de desarrollo AEGIX (AdonisJared).  
[Condiciones del servicio / Terms](TERMS.md) · [Contacto / Contact](https://github.com/AdonisJared/AEGIX-Legal/issues/new)

## Español

### 1. Alcance y principios

Esta política describe el tratamiento de datos por el bot, el Dashboard, la web y el soporte de AEGIX. Es un servicio independiente de Discord. Se limita el tratamiento a lo necesario para las funciones descritas, seguridad, soporte y obligaciones aplicables. Los datos se deben mantener exactos y no conservarse más de lo necesario. No se venden ni se destinan a publicidad, comercialización de datos de API, perfiles personales ajenos a la seguridad o entrenamiento de modelos con contenido de mensajes de Discord.

### 2. Categorías de datos y finalidad

| Categoría | Datos tratados | Finalidad |
|---|---|---|
| Servidor y miembros | IDs de servidor, cuentas, roles y canales; nombres e imágenes disponibles; fechas de entrada y contexto de antigüedad de cuenta; permisos | Autorización, configuración, vigilancia de seguridad y diagnóstico |
| Auditoría e incidentes | Tipo de evento, actor, objetivo, hora, cambios de permisos, referencias de evidencia, estado y notas de revisión | Detección de amenazas, trazabilidad, investigación, alertas y revisión |
| Copias estructurales | Nombres, tipos, posiciones, IDs, categorías, permisos y sobrescrituras; copia de nombre e imagen del servidor vinculada a su propietario | Comparación y recuperación autorizadas |
| Políticas y defensa | Configuración, autorizaciones, excepciones de confianza, activos protegidos, registro de acciones y sustitución de IDs | Aplicar controles autorizados y evitar duplicados o intervenciones indebidas |
| Blacklist de bots | ID y nombre de bot verificados en Discord, motivo, fecha, identidad del operador que registró el dato y cambios; autorización del propietario por servidor | Prevenir la incorporación de bots de riesgo y revisar decisiones |
| Dashboard y cuenta | ID, nombre visible, avatar cuando está disponible, candidatos a servidores, sesión, historial de accesos y seguridad, datos de verificación MFA y recuperación si se configura | Autenticar, comprobar permisos, proteger cuentas y ofrecer gestión |
| Reportes y soporte | Texto, alias opcional, datos de contacto que proporciones, evidencias, registros de revisión y archivos de texto remitidos voluntariamente | Resolver bugs, vulnerabilidades, reclamaciones y solicitudes de privacidad |
| Operación y novedades | Registros técnicos de conexión, disponibilidad y errores; IDs de canales, roles y mensajes de publicaciones autorizadas; historial de configuración y cambios | Mantener el servicio, diagnosticar fallos y publicar novedades |

Los datos de Discord se reciben mediante sus APIs y Gateway. Las configuraciones, reportes y autorizaciones también proceden de usuarios autorizados. No todos los datos se recopilan en todos los servidores. No se solicitan contraseñas de Discord, tokens de usuario, información de pago ni grabaciones de voz. No se debe aportar información médica, financiera u otra información sensible innecesaria.

### 3. Mensajes y módulos opcionales

El módulo de metadatos, cuando se habilita en el servicio, trata IDs de mensajes, canales y autores, frecuencia y menciones. Si se habilita la inspección de contenido y Discord concede el acceso necesario, el bot examina localmente texto de mensajes del servidor para repetición, dominios configurados y enlaces engañosos, y nombres/tamaños de adjuntos. El detector conserva señales y metadatos, no el texto íntegro de los mensajes; no visita los enlaces ni analiza el contenido binario de los adjuntos. No es un escáner de malware. Los mensajes directos de usuarios no forman parte de la vigilancia de contenido. Las alertas emitidas y los reportes voluntarios pueden contener información proporcionada por sus remitentes.

El operador y los administradores deben informar de los módulos aplicables y limitar la exposición de alertas y evidencias. El uso de un servidor no constituye consentimiento universal para todas las funciones.

### 4. Fundamentos y autorizaciones

Según la jurisdicción y la finalidad, el tratamiento se apoya en la prestación solicitada del servicio, intereses legítimos de seguridad y prevención del abuso cuando procedan y respeten los derechos de los usuarios, autorizaciones o consentimiento cuando sean exigibles, y obligaciones legales. La autorización del propietario para gestionar su servidor no sustituye los derechos individuales ni el consentimiento personal cuando sea necesario. El consentimiento específico puede retirarse para el futuro sin invalidar tratamientos anteriores lícitos. Si no existe fundamento válido para un tratamiento, no debe realizarse.

### 5. Autenticación, cookies y web

El Dashboard usa Discord OAuth con los alcances identify y, para instalación pública, guilds, para autenticar y localizar servidores administrables. Se almacenan el ID de usuario, un identificador de sesión protegido mediante hash y hasta 200 IDs candidatos por sesión; los permisos actuales se verifican con Discord. El token OAuth no se conserva en la base de datos. La sesión ordinaria dura una hora. Las cookies de autenticación son funcionales y se protegen mediante atributos de seguridad según el entorno HTTPS. MFA, cuando está configurado, utiliza códigos específicos de AEGIX y verificadores de recuperación protegidos; no solicita códigos de Discord.

La web guarda localmente preferencias de idioma, y el Dashboard preferencias visuales, cuando están disponibles. Son opciones funcionales, no publicidad. La web obtiene notas públicas de versiones operativas; no requiere una sesión para leerlas. Los enlaces a Discord, GitHub y otros servicios llevan a entornos sujetos a sus respectivas políticas. El alojamiento puede procesar datos técnicos de conexión conforme a sus funciones. No se utiliza la web para publicidad comportamental.

### 6. Decisiones de seguridad y revisión

Los niveles de riesgo son indicadores de eventos, no valoraciones personales ni prueba concluyente de infracción. La defensa activa puede expulsar bots con evidencia administrativa corroborada. La Blacklist puede banear bots verificados al ingresar únicamente bajo una política autorizada por el propietario del servidor, con las comprobaciones de permisos, confianza y modo aplicables. La lista no se destina a perfilar personas humanas ni a fines ajenos a la seguridad. La restauración se limita a recursos compatibles y autorizados. Se conservan registros de decisiones y se puede solicitar revisión humana de errores, corrección o retirada de una entrada de la lista por los canales de contacto. AEGIX no utiliza estos datos para decisiones laborales, crediticias, educativas, de seguros u otros fines de elegibilidad.

### 7. Destinatarios y proveedores

- **Discord:** proporciona eventos, identidad y permisos, y recibe las operaciones, alertas y publicaciones autorizadas. Consulta su [política de privacidad](https://discord.com/privacy).
- **Railway:** alojamiento, ejecución y almacenamiento de la aplicación y su base de datos. Consulta su [política de privacidad](https://railway.com/legal/privacy).
- **Administradores autorizados y operador:** los primeros consultan datos de su servidor conforme a sus permisos; el operador puede acceder a lo necesario para mantener, investigar y atender el servicio. El personal de Lyoek Community no obtiene acceso automático a datos privados de AEGIX por pertenecer a ese servidor.
- **GitHub:** documentación y canal público de contacto inicial. No envíes datos sensibles mediante issues públicos. Consulta su [declaración de privacidad](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).
- **OpenAI (función opcional Guardian GPT):** consulta manual reservada al propietario de AEGIX; se envían estadísticas agregadas y códigos de hallazgos permitidos, no nombres, mensajes, IDs de Discord ni credenciales. Se solicita no almacenar la respuesta (`store:false`); eso no constituye una garantía de retención cero. Se deben respetar las condiciones y salvaguardas del proveedor.
- **Autoridades:** cuando exista una obligación legal válida y en la medida exigida.

Los reportes privados no se publican salvo resúmenes revisados sin datos innecesarios, o reconocimientos con consentimiento específico. Los proveedores deben operar conforme a las obligaciones de privacidad y a las condiciones aplicables de Discord. El uso de servicios externos no elimina las responsabilidades propias del operador.

### 8. Transferencias internacionales

El proyecto se administra desde República Dominicana y utiliza servicios que pueden procesar información en otros países. No se afirma que todo el tratamiento esté localizado en un país concreto. Cuando sea necesario, el operador debe establecer y verificar los mecanismos de transferencia y garantías exigidos por la legislación y las condiciones de Discord, incluidas las aplicables a datos europeos o de otras jurisdicciones. Puedes solicitar información adicional por el canal privado.

### 9. Conservación y eliminación

Las siguientes son las ventanas de purga programadas actualmente en el servicio, no garantías de eliminación instantánea. La conservación debe terminar antes cuando los datos dejen de ser necesarios, cuando Discord lo exija o cuando proceda una solicitud válida de supresión, salvo obligación legal de conservación.

| Registro | Ventana programada |
|---|---|
| Eventos de seguridad y agregados horarios | 7 días |
| Copias estructurales cifradas (snapshots) | 30 días; cuota de 25 por servidor |
| Incidentes resueltos o falsos positivos | 30 días desde su creación |
| Otros incidentes | 90 días desde su creación |
| Auditoría y planes terminales de bloqueo | 90 días |
| Sesión ordinaria | 1 hora; verificadores MFA y recuperación tienen plazos propios |
| Historial de seguridad de cuenta | 30 días |
| Reportes privados cerrados y sus evidencias | 90 días sin actualización |
| Excepciones temporales e indicadores | Hasta su caducidad |

La referencia de identidad (nombre e imagen), configuraciones, activos protegidos, lista privada y su historial de cambios, registros de instalación, publicaciones y casos abiertos no tienen todos un plazo fijo automatizado comprobado. Deben revisarse periódicamente y eliminarse al dejar de ser necesarios o cuando corresponda legalmente. Los registros de alojamiento, respaldos y mensajes ya publicados en Discord tienen ciclos independientes; una interrupción puede retrasar las purgas. El operador debe verificar su ejecución y gestionar las eliminaciones también en los sistemas bajo su control.

Retirar AEGIX detiene nuevas operaciones y eventos del servidor, pero no borra inmediatamente el historial. Se puede solicitar su eliminación por el procedimiento de la sección 11. Si AEGIX deja de operar o recibe una instrucción válida de Discord, se eliminarán los datos de API según los plazos y obligaciones aplicables. Los datos cuya conservación sea exigida por ley se limitarán a esa finalidad y se eliminarán cuando cese la obligación.

### 10. Seguridad y notificaciones

Las salvaguardas implementadas incluyen cifrado autenticado AES-256-GCM de las copias estructurales, comprobación de integridad, sesiones con identificadores protegidos, verificación de permisos por servidor, controles de origen de escrituras, límites de frecuencia y MFA opcional. No se afirma que la referencia de imagen y nombre o todas las demás tablas tengan cifrado individual de aplicación; las garantías de cifrado en reposo del alojamiento y respaldos deben comprobarse y mantenerse. El operador debe proteger secretos, limitar accesos y mantener medidas técnicas y organizativas adecuadas al riesgo. Ningún sistema es invulnerable.

Ante acceso no autorizado, pérdida o compromiso razonablemente probable de datos de API, el operador iniciará la contención e investigación, informará prontamente a Discord conforme a sus condiciones y a las personas afectadas y autoridades cuando proceda, y colaborará en la remediación. Los avisos incluirán información útil sin exponer más datos ni secretos.

### 11. Derechos y canal de atención

Según la ley aplicable, puedes solicitar acceso, información sobre el tratamiento, rectificación, actualización, cancelación o supresión, oposición, limitación, portabilidad y retirada del consentimiento. Puedes impugnar una decisión de seguridad y pedir revisión humana, y acudir a una autoridad o tribunal competente, incluido el mecanismo de hábeas data cuando corresponda. No se requiere pertenecer a Lyoek Community para ejercer derechos.

**Cómo solicitarlo:** utiliza Security Program en el [Dashboard](https://aegix.up.railway.app/) y selecciona privacidad si tienes acceso. Alternativamente, abre un [issue de contacto](https://github.com/AdonisJared/AEGIX-Legal/issues/new) con un título genérico como «Solicitud privada de datos», sin publicar IDs, documentos, registros ni datos personales. El operador deberá ofrecer una vía privada de seguimiento.

En privado se pedirá solo lo necesario para identificar la cuenta, los datos solicitados y la autoridad del solicitante. No se pedirán contraseñas ni tokens. Las solicitudes se atenderán sin demora injustificada y dentro del plazo legal aplicable; para rectificación, actualización o supresión, se observará el plazo de diez días hábiles cuando resulte aplicable el artículo 8 de la Ley dominicana 172-13. Las excepciones legales deberán explicarse y limitarse; no se denegará una solicitud simplemente porque el usuario haya retirado el bot. Discord gestiona por separado los datos de su propia plataforma.

### 12. Edad y menores

AEGIX no se dirige a personas por debajo de la edad mínima permitida por Discord y su legislación. Si se conoce un tratamiento indebido de datos de un menor por debajo de esa edad, el operador debe detenerlo y eliminar los datos cuando proceda. Los representantes legales podrán ejercer los derechos que les correspondan. Se evitará solicitar datos innecesarios de menores y no se utilizarán para publicidad ni perfiles comerciales.

### 13. Cambios y referencias

La edición vigente se publica en este repositorio. Se comunicarán los cambios materiales de forma adecuada y se obtendrán las autorizaciones nuevas cuando proceda. Los cambios no legitiman retroactivamente tratamientos ilícitos. Las prácticas deben respetar las leyes aplicables, incluida la Ley 172-13 de República Dominicana cuando corresponda, y las [Condiciones para desarrolladores de Discord](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) y su [Política para desarrolladores](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy).

---

## English

### 1. Scope and principles
This policy covers the bot, dashboard, website and support of independent AEGIX. Processing is limited to stated service functionality, security, support and legal obligations. Data must be accurate and retained only as necessary. AEGIX does not sell API data, use it for advertising or unrelated personal profiling, or train models on Discord message content.

### 2. Data categories and purposes
AEGIX processes guild, member, role and channel IDs; available names and images; join and account-age context; permissions; audit actions, actors, targets, timestamps, permission changes, incident evidence references, review states and notes. It uses these for authorization, configuration, security monitoring, diagnostics, alerts and investigations. Structural snapshots include names, types, positions, IDs, parents, permissions and overrides; the separate identity reference includes the guild name, image and owner's ID. They support authorized comparison and recovery. Policies, opt-ins, exemptions, protected assets and action/ID-replacement records support authorized operations. The private bot list contains Discord-verified bot IDs and names, reasons, dates, operator IDs and changes; per-guild authorization supports join-time bot prevention and review. Dashboard data includes account ID, available display name/avatar, guild candidates, session, security history and MFA/recovery verification records where configured. Voluntary reports include text, optional alias, provided contact data, evidence and review records. Technical logs, uptime, publication channel/role/message IDs and configuration history support maintenance and authorized updates. Sources include Discord APIs/Gateway and authorized users. Not all data is processed for every guild. No Discord passwords, user access tokens, payment information or voice recordings are requested. Do not submit unnecessary sensitive information.

### 3. Optional message processing
When enabled, metadata monitoring processes message, channel and author IDs, frequency and mentions. Optional content inspection, subject to Discord access, locally checks guild message text for repetition, configured domains and deceptive links, plus attachment names/sizes. The detector keeps signal metadata rather than full message text; it does not visit links or scan attachment contents for malware. User DMs are outside content monitoring. Alerts and voluntary reports may contain information supplied by their senders. Operators and admins should disclose applicable modules and restrict evidence access. Guild membership is not blanket consent.

### 4. Legal grounds
As applicable, processing relies on requested service performance, legitimate security and abuse-prevention interests balanced against individual rights, consent or specific authorization when required, and legal obligations. Guild-owner authorization does not replace individual rights or legally required personal consent. Consent may be withdrawn prospectively without invalidating prior lawful processing. Processing without valid grounds must not take place.

### 5. Login, cookies and website
Discord OAuth uses identify and, in public mode, guilds to authenticate and discover administrable guilds. A user ID, hashed session identifier and up to 200 candidate guild IDs are stored per session; live permissions are verified with Discord. OAuth access tokens are not persisted in the database. Ordinary sessions expire after one hour. Functional login cookies have security attributes appropriate to HTTPS. Configured MFA uses AEGIX-specific codes and protected recovery verifiers, not Discord codes. The website stores language preferences locally and the dashboard stores display preferences. These are functional, not advertising. Public release notes require no session; external links are governed by their providers' policies. Hosting may process technical connection data. No behavioral advertising is used.

### 6. Security decisions and review
Risk levels are event indicators, not personal assessments or conclusive proof. Active defense can kick bots on corroborated audit evidence. The blacklist can ban verified listed bots on joins only in opted-in guilds subject to applicable safeguards. It is not for profiling humans or unrelated purposes. Restoration is limited to compatible authorized resources. Decision records support human review, correction and removal requests via support. Data is not used for employment, credit, education, insurance or other eligibility decisions.

### 7. Recipients and providers
Discord supplies events, identity and permissions and receives authorized operations and messages ([privacy](https://discord.com/privacy)). Railway hosts the application and database ([privacy](https://railway.com/legal/privacy)). Authorized admins access their guild's data; operators access necessary records for maintenance, investigations and support. Lyoek Community staff do not automatically gain access to private AEGIX data. GitHub hosts documentation and public initial contact ([privacy](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement)); never post sensitive data there. Optional owner-only, manually invoked Guardian GPT sends allowlisted aggregate statistics and finding codes to OpenAI, not Discord IDs, names, messages or credentials, and requests `store:false`, which does not guarantee zero retention. Provider terms and safeguards apply. Legally required disclosures may occur. Private reports are not publicly disclosed except reviewed summaries without unnecessary data or specifically consented recognition. Providers must comply with applicable privacy and Discord obligations; their use does not remove operator responsibilities.

### 8. International transfers
The project is administered from the Dominican Republic and uses providers that may process information elsewhere. No single-country hosting guarantee is made. The operator must establish and verify applicable transfer mechanisms and safeguards required by law and Discord, including those relevant to European or other protected data. Additional information may be requested privately.

### 9. Retention and deletion
Scheduled purge windows: security events and hourly counts 7 days; encrypted structural snapshots 30 days (25 per guild); resolved/false-positive incidents 30 days from creation; other incidents 90 days; audit and terminal lock plans 90 days; ordinary sessions one hour (MFA/recovery records have separate expiry); account security history 30 days; closed private reports and evidence 90 days after inactivity; temporary exemptions/indicators until expiry. The separate identity reference, settings, protected assets, private bot list and change history, installation records, release publications and open cases do not all have a verified fixed automated retention period. Review them regularly and delete when no longer necessary or legally required. Hosting logs, backups and Discord messages have independent cycles; outages may delay purges. These windows are not a reason to retain API data after it becomes unnecessary or a valid deletion request or Discord requirement arises. Removal stops new guild events and operations, not immediate erasure of historical data. Request deletion through section 11. On cessation or valid Discord instruction, delete API data as required. Legally mandated retention is limited to that purpose and duration.

### 10. Security and notifications
Implemented measures include authenticated AES-256-GCM structural snapshot encryption and integrity checks, protected session identifiers, guild permission verification, write-origin checks, rate limits and optional MFA. Individual application-level encryption of the separate identity image/name and all other tables is not claimed; hosting and backup encryption-at-rest safeguards must be verified and maintained. Operators must secure secrets, limit access and maintain risk-appropriate controls. No system is invulnerable. On unauthorized access, loss or reasonably likely compromise of API data, the operator will initiate containment and investigation, promptly inform Discord as required, notify affected people and authorities as applicable, and cooperate with remediation without exposing additional data or secrets.

### 11. Rights and requests
Depending on applicable law, request access, information, correction, updating, erasure, objection, restriction, portability and withdrawal of consent. Challenge security decisions and request human review. Competent authorities, courts and applicable habeas data remedies remain available. Lyoek Community membership is not required. Use Security Program in the [dashboard](https://aegix.up.railway.app/) and choose privacy if accessible, or open a [contact issue](https://github.com/AdonisJared/AEGIX-Legal/issues/new) with a generic subject only. Do not publish personal data, IDs, documents or logs. The operator must provide private follow-up and verify only the necessary identity/authority; never request passwords or tokens. Handle requests without undue delay and within legal deadlines, including the ten business day period for correction, updating or erasure where Article 8 of Dominican Law 172-13 applies. Explain and limit lawful exceptions. Uninstallation alone is not a reason to reject a request. Discord handles its own platform data separately.

### 12. Children and teens
AEGIX is not directed to anyone below Discord's or local legal minimum age. If improper processing of data from an underage person becomes known, stop processing and delete as appropriate. Legal representatives may exercise applicable rights. Avoid unnecessary data from minors and do not use it for advertising or commercial profiling.

### 13. Changes and rules
Current versions are published in this repository. Material changes should be communicated appropriately, with renewed authorization when required. No retroactive authorization of unlawful processing. Applicable privacy law, including Dominican Law 172-13 where applicable, and [Discord Developer Terms](https://support-dev.discord.com/hc/en-us/articles/8562894815383-Discord-Developer-Terms-of-Service) and [Developer Policy](https://support-dev.discord.com/hc/en-us/articles/8563934450327-Discord-Developer-Policy) must be respected.
