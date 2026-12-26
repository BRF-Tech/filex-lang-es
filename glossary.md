# filex — Spanish glossary (es)

The terminology used across `translations/es.json`. One English concept → one Spanish term,
everywhere in the product. When a term below does not fit a sentence, rephrase the sentence —
do not switch terms.

## Voice and register

- **Neutral, international Spanish.** No regionalisms (no *vosotros*, no *ordenador*/*computadora*
  — see "computer" below; *agregar* rather than the Spain-marked *añadir*; *escriba* rather than
  *introduzca* / *ingrese*; *costo* rather than *coste*).
- **Usted**, consistently: *Escriba su contraseña*, *Su cuenta*, *Pídale a un administrador…*.
  Never *tú*.
- **Buttons and menu items are infinitives**: *Guardar*, *Eliminar*, *Cambiar nombre*,
  *Crear enlace*. Headings and labels are nouns: *Configuración*, *Papelera*, *Versiones*.
- **Status words agree with an implied masculine subject** (*el archivo*, *el elemento*) unless
  the sentence names a feminine one: *Activado*, *Guardado*, *Copiado*, *Cancelado*.
- **Sentence case** for everything (Spanish does not title-case): *Atajos de teclado*, not
  *Atajos De Teclado*, even where the English is Title Case ("Keyboard Shortcuts").
- Opening **¿ ¡** on every question/exclamation: *¿Eliminar?*, *¿Seguro?*.
- **Quotation marks**: keep exactly the characters the English uses (“ ” or " "), so the UI's
  typography does not change under the translation.
- *solo* without accent (RAE 2010): *Solo lectura*, *solo administradores*.
- Keep UI labels short. Spanish runs 20–30 % longer than English; in buttons, tabs, chips and
  column headers prefer the shortest natural wording (see the length notes in the README).

## Syntax that must survive (never translated)

| What | Rule |
|---|---|
| `{placeholder}` | kept verbatim; words around it are translated |
| `a \| b` (admin SPA plurals) | exactly TWO branches, `one \| other` — Spanish's CLDR categories, singular first |
| `key` / `key_one` (explorer / server plurals) | one key per CLDR category; the plain key is `other` (see “Plurals” below) |
| `{'@'}` | kept exactly (vue-i18n literal); never a bare `@` in an admin-SPA string |
| `@` in explorer strings | literal, never escaped (the explorer's `t()` is a plain replace) |
| the keys in both tables (`in: both`, 74 in v0.47.0) | no `@`, no bar, no `{'…'}` at all — one value is drawn by both engines |
| `%` right before `{` (admin) | write `{'%'}{percent}`; `%{x}` is vue-i18n's old modulo form and eats the `%` |
| `` `code` `` spans, `<…>` tokens, env vars, CLI flags, paths, key combos | verbatim |
| `tag:` search syntax | verbatim — the server parses it (`tag:factura` is fine; `etiqueta:` would not work) |
| a syntax token in angle brackets (`root:<storage>://<folder>`) | **translated**, like the Turkish catalogue's `root:<depo>://<klasör>` — it describes what the reader types, it is not a literal (Burak, 2026-09-23). The number of `<…>` tokens must stay the same |

| `plugin:<driver>`, `name://folder`, `storage://folder`, `main://projects/acme` | verbatim |
| leading/trailing spaces, trailing `…` `:` | kept |

## Product and proper names — untouched

filex, ONLYOFFICE (the product's one spelling, never translated), draw.io / diagrams.net, WebDAV, SFTP, FTP, FTPS,
NFS / NFSv3, SMB / CIFS, NAS, S3, MinIO, Hetzner, AWS, Backblaze B2, ClamAV, clamd, MCP, API,
REST, PIN, OIDC, LDAP, Active Directory, SSO, TOTP, 2FA, RBAC, JWT, SMTP, TLS, HTTPS, CIDR, DN,
ETag, MIME, SHA-256, HMAC, ed25519, PEM, PKCS#8, WebAssembly, Wasm, GitHub, Claude, rclone,
restic, Cyberduck, WinSCP, FileZilla, PuTTYgen, davfs2, sshfs, s3fs, WinFsp, macFUSE, Finder,
GNOME Files, Dolphin, PowerShell, Markdown, CSV, PDF, PWA, Windows, macOS, Linux, Keycloak,
Auth0, Authentik, Bleve, Vue, React, Go, cron, webhook, token, endpoint, bucket, host, proxy.

## Terms

| English | Spanish | Notes |
|---|---|---|
| file | archivo | |
| folder | carpeta | directory → directorio |
| item (a file or folder) | elemento | 1 elemento / {n} elementos |
| storage (a mounted backend) | almacenamiento (pl. almacenamientos) | "Add storage" → *Agregar almacenamiento* |
| drive | unidad | Windows "drive letter" → *letra de unidad*; macOS/WebDAV mounted drive → *la unidad*. ⚠ a drive on the READER’s own machine only — never a filex storage. v0.43.0 removed that sense from the English ("Drives" in the destination picker became "Storages"), so no string here may borrow it back |
| mount / mounted | montar / montaje / montado | "mount point" → *punto de montaje* |
| connection | conexión | "How to connect" → *Cómo conectarse* |
| share (verb) | compartir | |
| share / share link | enlace compartido | admin "Shares" → *Enlaces compartidos*; "My shares" → *Mis enlaces* |
| shared with me | compartido conmigo | |
| SMB share (a network share) | recurso compartido | only for SMB/CIFS; not a share link |
| link | enlace | "Copy link" → *Copiar enlace* |
| request files / file request | solicitar archivos / solicitud de archivos | |
| upload link, request link, drop link | enlace de subida / enlace de solicitud | |
| upload (verb / noun) | subir / subida | "Uploaded" → *Subido* |
| download (verb / noun) | descargar / descarga | |
| sync | sincronizar / sincronización | "Sync runs" → *Ejecuciones de sincronización* |
| trash | papelera | "Move to trash" → *Mover a la papelera*; "Empty trash" → *Vaciar la papelera* |
| delete / delete permanently | eliminar / eliminar definitivamente | |
| purge | purgar | |
| remove | quitar | (for detaching things: a key, a tag, a plugin) |
| restore | restaurar | |
| rename | cambiar nombre | |
| version | versión | "Version history" → *Historial de versiones* |
| snapshot | instantánea | |
| tag (noun / verb) | etiqueta / etiquetar | ⚠ never use *etiqueta* for "label" |
| label (a name you give a token/key/export) | descripción | UI label/caption → *texto*, *título* |
| star / starred / unstar | destacar / destacados / quitar de destacados | column "Star" → *Destacado* |
| recent | recientes | |
| home | inicio | |
| app (WebAssembly app) | aplicación (pl. aplicaciones) | "Apps" → *Aplicaciones* |
| plugin (storage plugin) | complemento | "Storage plugins" → *Complementos de almacenamiento* |
| driver | controlador | |
| manifest | manifiesto | |
| signature / sign | firma / firmar | "signed app" → *aplicación firmada* |
| signer | firmante | |
| requester | solicitante | |
| filled by | completado por | |
| initials | iniciales | |
| box (a field placed on a PDF) | recuadro | |
| field | campo | |
| permission | permiso | |
| grant (noun) / grant (verb) | permiso / conceder | "Grant revoked" → *Permiso revocado* |
| access | acceso | "Who has access" (was "People with access" until v0.50.0, now that groups are listed too) → *Quién tiene acceso* |
| revoke | revocar | |
| owner | propietario | |
| administrator / admin | administrador / admin | "Admin panel" → *Panel de administración*; "Admins only" → *Solo administradores* |
| operator | operador | |
| instance | instancia | |
| tenant / multi-tenant | inquilino / multiinquilino | |
| user / account | usuario / cuenta | |
| role: Administrator / User / Viewer | Administrador / Usuario / Lector | |
| permission level: Viewer / Editor / Owner | Lector / Editor / Propietario | |
| viewer (the preview component) | visor | |
| sign in / sign out / sign-in | iniciar sesión / cerrar sesión / inicio de sesión | "Log out" → *Cerrar sesión* |
| username / password | nombre de usuario / contraseña | |
| email (v0.43.0 respelt English's "e-mail") | correo electrónico | *correo* in tight labels and compounds; no Spanish string says *e-mail* |
| two-factor authentication / 2FA | autenticación de dos factores / 2FA | "second factor" → *segundo factor* |
| recovery code / recovery key | código de recuperación / clave de recuperación | |
| key escrow / escrow key | custodia de claves / clave de custodia | |
| encrypted / encrypt / decrypt | cifrado / cifrar / descifrar | "end-to-end encrypted" → *cifrado de extremo a extremo* |
| lock / locked / unlock | bloquear / bloqueado / desbloquear | file lock → *bloqueo* |
| permission (what an API key may do) | permiso (pl. *permisos*) | ⚠ v0.43.0 retired English's "scope" for this: one term on every screen — the column, the field, the hint, the refusal from the server |
| API key (the ONE term since v0.43.0 — English retired "API token") | clave de API (pl. *claves de API*) | every screen: *Claves de API*, *Nueva clave de API*, *clave de API creada* |
| token (somebody else's — a Bearer token, an OIDC *token endpoint*, a plugin's remote token) | token | the only surviving use; never for a filex API key |
| access key / secret key | clave de acceso / clave secreta | |
| secret (a webhook/client secret) | secreto | |
| scope (OIDC only) | ámbito | ⚠ ONLY the OIDC scope names an identity provider defines (`authProviders.fields.scopes`). What an API key may do is a **permission** since v0.43.0, and `search.scope` ("Look in") is no longer a scope at all |
| claim (OIDC) | claim | "Role claim" → *Claim de rol* |
| header (HTTP) | encabezado | |
| endpoint | endpoint | kept, as in the S3/AWS consoles |
| bucket | bucket | kept |
| export (NFS) | exportación | |
| path / root | ruta / raíz | |
| host / port | host / puerto | |
| quota | cuota | |
| retention | retención | |
| job / queue / queued | tarea / cola / en cola | |
| operation | operación | operations tray → *bandeja de operaciones* |
| audit log | registro de auditoría | |
| log | registro | |
| replica / replication | réplica / replicación | |
| webhook | webhook | |
| search index | índice de búsqueda | |
| storage scan / scan exclusions | escaneo / rutas excluidas del escaneo | the walk over a storage (*Escanear cada*); a virus scan stays *análisis* |
| catalogue (what the scan records) | catálogo | "not catalogued" → *no se incorporan al catálogo* |
| catalog (verb) / cataloged / cataloging (v0.44.0) | catalogar / catalogado / catalogando | *Catalogar todo*, *Carpetas catalogadas* |
| lazy catalog (a sync mode) | catálogo diferido | as *carga diferida* for lazy loading; its behaviors *Primero lo que se abre, el resto en segundo plano* / *Solo al abrir*; the background pass → *pasada en segundo plano* (not *recorrido*, which is the tour) |
| watch / watched (a folder, for changes made outside filex) | vigilar / vigilado | as *Vigilancia en vivo* |
| usage (the storage-used figure) | espacio usado | as *{used} usados*; the *Uso y costo* page is a different thing |
| archive (a .zip / .7z file) | archivo comprimido (pl. *archivos comprimidos*) | *archivo* alone is a file; admin "Archives" → *Archivos comprimidos*; "solid archive" → *archivo comprimido sólido* |
| extract / extraction | extraer / extracción | "Extract here" → *Extraer aquí* |
| package manager | gestor de paquetes | Homebrew, winget and Snap stay as written |
| attempt / attempt timeout / give up after (a storage's network settings, v0.45.0) | intento / tiempo de espera por intento / abandonar tras | as *Tiempo de espera de conexión*; "Attempts per request" → *Intentos por solicitud*; retrying → *reintentos*; an S3 "store" is *almacenamiento*, as in the other S3 hints |
| drag-out download (audit, v0.45.0) | descarga por arrastre | "downloaded by dragging it out" → *descargado al arrastrarlo fuera* |
| what an update policy does here (badge, v0.45.0) | *Solo anuncia* / *Instala parches* / *Instala versiones menores* / *Comprobación desactivada* | third person, the install is the subject; the policy's own name stays an infinitive (*solo anunciar*) |
| storage order (navigation panel and admin Storages, v0.46.0) | *Subir* / *Bajar* / *Ordenar por nombre* / *Usar el orden predeterminado* | short verbs, like the other row menus; *Restablecer el orden predeterminado* on the admin page |
| queued purge / restore / rename (operations panel and admin tray, v0.47.0) | kind: *Eliminación definitiva* / *Restauración* / *Cambio de nombre*; tray: *Eliminando definitivamente* / *Restaurando* / *Cambiando el nombre* | nouns beside *Eliminación*, *Movimiento*; the admin tray keeps its gerunds; column "Deleted by" → *Eliminado por* |
| a count that failed, beside the one that worked (v0.47.0) | *{failed} con error* | number-neutral, as in `access.ui.mail_partial`: *3 elementos restaurados; 1 con error: …* |
| a dialog closed while it works (v0.47.0) | *Continuar* / *Detener y cerrar* | "this page says when it is done" → *esta página avisará cuando termine* |
| an app's own updates (Apps list and install wizard, v0.47.0) | *actualizaciones automáticas*; badges *Actualización disponible* / *Requiere aprobación* / *Error en la actualización* / *No se pudo comprobar* / *Actualizada automáticamente*; button *Buscar actualizaciones*; row action *Revisar la actualización* | the check itself is *comprobación* / *comprobar*, as on the Updates page; "approval" → *aprobación*; the app's source → *origen*, as *Origen* on its details |
| an app's `filex` range (v0.47.0) | *Funciona con filex {requires}; este servidor ejecuta {filex}* / *No compatible con este filex* | "this is {filex}" names the server, as `server.notify.update_available.body` does; "development build" → *compilación de desarrollo* |
| pattern (glob) | patrón (glob) | *Patrón de ruta*; the pattern itself (`.git`, `*.tmp`, `downloads/incomplete/**`) stays as written |
| emptying the trash / server log | vaciado de la papelera / registro del servidor | "Emptying the trash…" → *Vaciando la papelera…* |
| preview | vista previa | |
| details panel (inspector) | panel de detalles | |
| command palette | paleta de comandos | |
| keyboard shortcut | atajo de teclado | |
| tour | recorrido | |
| explorer | explorador | |
| desktop app | aplicación de escritorio | |
| computer | equipo | neutral; avoids *ordenador* / *computadora* |
| settings / preferences | configuración / preferencias | |
| appearance / theme / palette | apariencia / tema / paleta | |
| branding | marca | |
| dashboard | panel principal | |
| usage & cost | uso y costo | |
| update (software) / upgrade | actualización / actualizar | |
| default | predeterminado | "Reset to default" → *Restablecer valores predeterminados* |
| custom / customize | personalizado / personalizar | |
| enable / disable / enabled / disabled / on / off | activar / desactivar / activado / desactivado | |
| healthy / reachable / unreachable | operativo / accesible / inaccesible | |
| pending / running / failed / done | pendiente / en ejecución / fallido / completado | "Done" button → *Listo* |
| retry / try again | reintentar / volver a intentarlo | |
| dismiss | descartar | |
| undo | deshacer | |
| refresh / reload | actualizar / recargar | |
| reset | restablecer | |
| enter (type into a field) | escribir | *Escriba un número…* |
| click / right-click / tap / tick | hacer clic / hacer clic con el botón derecho / tocar / marcar | |
| drag / drop | arrastrar / soltar | |
| required / optional | obligatorio / opcional | |
| probe (conformance) | prueba | "Conformance report" → *Informe de conformidad* |
| wake-up (scheduled app) | activación | |
| payload / severity | carga útil / gravedad | |
| language pack | paquete de idioma | |
| string (a translatable text) | cadena | "{count} strings" → *{count} cadenas* |
| translated (coverage) | traducido | "{percent}% translated" → *{percent}% traducido* |
| grant (verb, in the share dialog) | dar acceso / conceder | "Create user + grant" → *Crear usuario y dar acceso* |
| e-mail salutation "Hello," | *Hola:* | Spanish letters take a colon after the salutation |
| slot (a free concurrency slot) | espacio (libre) | not *hueco* (Spain-colloquial) |
| mouse | — | avoided: *ratón* is Spain-only, *mouse* Latin-American. Rephrased ("al hacer clic", "con el puntero") |
| backend | backend | kept, as developers say it |
| role (a named set of permissions; every person has exactly one, v0.49.0) | rol (pl. *roles*) | page and side nav "Roles" → *Roles*; "New role" → *Nuevo rol*; "Role name" → *Nombre del rol* |
| built-in role (Administrator / User / Viewer) | rol integrado | badge "Built-in" → *Integrado*; the three names stay *Administrador / Usuario / Lector*; "Edit the {role} role" → *Editar el rol {role}* |
| custom role | rol personalizado | badge "Custom" → *Personalizado*; its name is the administrator's own text, never translated (`{rule}`, `{name}`, `{role}`) |
| permission (what a role allows, v0.49.0) | permiso (pl. *permisos*) | the same word as an API key's permission; "{count} of {total} permissions" → *{count} de {total} permisos* |
| exception (a per-person override) | excepción (pl. *excepciones*) | "Exceptions for this person" → *Excepciones para esta persona*; "Clear exceptions" → *Borrar excepciones*; audit "exceptions changed" → *excepciones cambiadas* |
| Inherit / Allow / Deny (buttons) | Heredar / Permitir / Denegar | the role summary's "Allows: / Denies:" → *Permite: / Deniega:*; a group's "All / None" → *Todos / Ninguno* |
| Allowed / Denied (the result beside a permission) | Permitido / Denegado | agree with *el permiso*; its source is a lowercase fragment after " · ": *rol integrado*, *rol “X”*, *excepción para esta persona*, *solo administradores*, *cuenta de solo lectura*, *el rol “X” está desactivado* |
| preset (a ready-made set of ticks) | preajuste | "Preset:" → *Preajuste:*; Full admin / Standard user / Read-only / Upload-only / Guest / Custom → *Administrador completo / Usuario estándar / Solo lectura / Solo subida / Invitado*; the badge of a person whose permissions match no preset → *Permisos personalizados* (not *Personalizado*, the custom-role badge) |
| limits (of a role) | límites | "Limits from roles" → *Límites de los roles*; "Largest file (MB)" → *Tamaño máximo de archivo (MB)*; "share-link lifetime" → *vigencia de los enlaces compartidos* |
| switch off / switched off (a custom role) | desactivar / desactivado | as enable / disable; badge "Off" → *Desactivado* |
| Folder access (the page that was "Permissions": per-file and per-folder grants, v0.49.0) | acceso a carpetas | page, side nav and audit resource → *Acceso a carpetas*; a folder grant in the new strings → *acceso a carpetas* (*Ver y revocar todos los accesos a carpetas*). The older `grants.*` strings keep *permiso* |
| install request / plugin request (v0.49.0) | solicitud de instalación / solicitud de complemento | page "Install requests" → *Solicitudes de instalación*; statuses agree with *la solicitud*: *En espera / Aprobada / Rechazada / Caducada / Origen cambiado*; "Requested by" → *Solicitante* |
| a refused action (`server.perm.action.*`, slotted as `{action}`) | lowercase infinitive phrase | *crear claves de API*, *eliminar archivos definitivamente*; the six sentences put it after *para*, *puede*, *le permite* and inside *el permiso “…”* |
| an app permission's Default (v0.49.0, role and person editors) | Predeterminado | the choice beside *Permitir* / *Denegar*; with what it comes to: *Predeterminado (permitido)* / *Predeterminado (denegado)*; the source after " · " → *valor predeterminado de la aplicación*; the app's own default: *Valor predeterminado de la aplicación: todos / quienes pueden modificar archivos / solo administradores* |
| a role's name in other languages (v0.49.0) | nombre y descripción en otros idiomas | *Nombre del rol ({language})*, *Descripción ({language})*; "{count} languages" → *{count} idiomas* |
| group (a named set of people, v0.50.0 pre-release) | grupo (pl. *grupos*) | "New group" → *Nuevo grupo*; members → *miembros*; "through the group “X”" → *a través del grupo “X”*; "SSO groups" → *Grupos SSO*; "How they joined" → *Cómo se unió*: *Agregado* / *SSO*; "Group folder access" → *Acceso a carpetas del grupo*; "Role priority" → *Prioridad del rol*; "User or group" → *Usuario o grupo* |
| identity provider / sign-in provider (v0.50.0 pre-release) | proveedor de identidad / proveedor de inicio de sesión | the second as the audit resource *Proveedor de inicio de sesión* |
| sign-in security (admin page, v0.50.0 pre-release) | seguridad del inicio de sesión | page title and audit resource; the side nav says *Seguridad de acceso* (see the notes below) |
| wrong attempt / failed attempt (v0.50.0 pre-release) | intento fallido (pl. *intentos fallidos*) | "Wrong attempts per account" → *Intentos fallidos por cuenta*; "Wrong credentials." → *Credenciales incorrectas.*; "Attempts left before a lock: {n}" → *Intentos restantes antes del bloqueo: {n}* |
| lock (a sign-in lock on an account or an address, v0.50.0 pre-release) / locked | bloqueo / bloqueado | as a file lock; "Locks" → *Bloqueos*; "First lock" / "Longest lock" → *Primer bloqueo* / *Bloqueo más largo*; "Lock step" → *Nivel de bloqueo*; "Locked for {time}" → *Bloqueado durante {time}*; "Only locks in force" → *Solo bloqueos vigentes* |
| lift the lock / lock lifted (v0.50.0 pre-release) | levantar el bloqueo / bloqueo levantado | never *desbloquear* here (see the notes below); "Lift all locks" → *Levantar todos los bloqueos*; "Lifted by an administrator" → *Levantado por un administrador*; "The lock ran out" → *El bloqueo caducó* |
| counting window / counting (v0.50.0 pre-release) | ventana de recuento / en recuento | status "Counting" → *En recuento* |
| allowed addresses / allow-list / exempt (v0.50.0 pre-release) | direcciones permitidas / exento | "No address is exempt." → *Ninguna dirección está exenta.*; the event "Allow-list pass" → *Exento por dirección permitida* |
| trusted proxy (v0.50.0 pre-release) | proxy de confianza (pl. *proxies de confianza*) | as `authProviders.fields.trusted_proxies`; "edge server" → *servidor perimetral*; "link-local" → *de vínculo local* (Windows' own term; *enlace* is a share link); "loopback" stays; "this machine" → *este equipo* |
| door (where a sign-in comes in: web form, WebDAV, FTP, SFTP, S3, v0.50.0 pre-release) | vía de acceso | column "Door" → *Vía de acceso*; "Web form" → *Formulario web*; "Other" → *Otra* (agrees with *la vía*, while a reason's "Other" is *Otro*) |
| test account (v0.50.0 pre-release) | cuenta de prueba | "the test passes" → *la prueba se supera*; "give an account" → *indique una cuenta* |
| super administrator (v0.50.0 pre-release) | superadministrador | one word (prefix *super-*); "becomes a super administrator" → *pasa a ser una cuenta de superadministrador*, which keeps the agreement with *la cuenta* |
| first sign-in / the first sign-in rule (v0.50.0 pre-release) | primer inicio de sesión / la regla del primer inicio de sesión | "Open an account at the first sign-in" → *Crear una cuenta en el primer inicio de sesión*; "gets an account" → *obtiene una cuenta* |
| Linux account / Windows account / operating-system account (v0.50.0 pre-release) | cuenta de Linux / cuenta de Windows / cuenta del sistema operativo | "this machine" → *este equipo*, as "computer"; the Windows policy by its Spanish name, *Tener acceso a este equipo desde la red*; the built-in account names (Administrator, Guest, NT AUTHORITY) stay as the English writes them |
| realm (the login form's field, v0.50.0 pre-release) | realm | kept, as *claim*: *Realm* as the label, *el realm {realm}* in a sentence (see the notes below) |
| thumbnail / draw a thumbnail (v0.50.0) | miniatura / generar una miniatura | "Thumbnail repair" → *Reparación de miniaturas*; "drew it" → *la generó*; *dibujar* only for the PDF signature's drawn style |
| handler (what draws a kind's thumbnail: filex or an app, v0.50.0) | gestor (pl. *gestores*) | "Handlers asked" → *Gestores consultados*; "drawn by a fallback" → *generada por un gestor de reserva* |
| default apps (which app opens a kind of file, v0.50.0) | aplicaciones predeterminadas | page, tab, settings section and audit resource; "Opens with" → *Se abre con*; "kind" (of file) → *tipo* |
| tools (admin page, v0.50.0) | herramientas | *Herramientas → Reparación de miniaturas* |
| own domain (a tenant's, v0.50.0) | dominio propio | "Own address" → *Dirección propia*; "Bring a certificate" → *Cargar un certificado*; "its people" (a tenant's) → *sus usuarios* |
| SSO identity / bound to it / SSO bind (v0.50.0) | identidad SSO / vinculada a ella / vínculo SSO | "Remove SSO bind" → *Quitar el vínculo SSO*; an account whose first SSO sign-in fixed its identity refuses another identity with the same address |
| waiting for approval / approve and switch on (an account opened switched off by SSO, v0.50.0) | pendiente de aprobación / aprobar y activar | the security hints (*trust_email*, *show_refusal_reason*) keep every condition of the English: what stays off, who can then sign in to what |
| encryption policy (who may encrypt, v0.51.0) | política de cifrado | admin page and menu "Encryption" → *Cifrado*; "Who may encrypt" → *Quién puede cifrar*; the four options *Desactivado - nadie, ni siquiera los administradores* / *Solo administradores* / *Todas las personas cuyo rol lo permita* / *Todas las personas cuyo rol lo permita, previa aprobación de un administrador*; the role permission "Encrypt" → *Cifrar* (`server.perm.action` → *cifrar archivos*) |
| encryption request (v0.51.0) | solicitud de cifrado (pl. *solicitudes de cifrado*) | as an install request: "Request encryption…" → *Solicitar cifrado…*; "Request an encrypted folder…" → *Solicitar una carpeta cifrada…*; "Send request" → *Enviar solicitud*; "Reason" → *Motivo*; "Requested by" → *Solicitante*; the column "Requested" → *Fecha de solicitud* |
| approval / approve / reject (an encryption request, v0.51.0) | aprobación / aprobar / rechazar | "an administrator’s approval" → *la aprobación de un administrador*; buttons *Aprobar* / *Rechazar…*; statuses agree with *la solicitud*: *En espera / Aprobada / Rechazada / Caducada / Usada*; "approved by {who}" → *aprobada por {who}*; "answered" → *respondida*; "lapse" → *caducar*; the audit verb "used" → *usada* (its resource is *Solicitud de cifrado*) |
| new encrypted folder / new encrypted file / encrypted where it is (v0.51.0) | carpeta cifrada nueva / archivo cifrado nuevo / cifrada donde está | the three kinds of approval: *Esta carpeta, cifrada donde está* / *Una carpeta cifrada nueva en esta carpeta* / *Un archivo cifrado nuevo en esta carpeta*; "directly inside" → *directamente dentro de* |
| tenant encryption (the platform operator's switch, v0.51.0) | cifrado del inquilino | "Encryption available" → *Cifrado disponible*; states *Activado* / *Desactivado* (agree with *el cifrado*); the operator's own row "Platform operator" → *Operador de la plataforma* |
| Identity providers (v0.51.0, was "Auth providers") | proveedores de identidad | page title and menu alike, the term of the identity provider row above; "No identity providers enabled" → *No hay proveedores de identidad activados* (see the v0.51.0 notes) |
| Search index (menu item, v0.51.0, was "Search") | índice de búsqueda | the same words as the page title and the audit resource |
| admin mega menu (v0.51.0) | menú de administración | top entries *Archivos y almacenamiento* / *Personas y seguridad* / *Sistema*; columns *Archivos*, *Almacenamiento*, *Complementos e integraciones*, *Personas y acceso*, *Seguridad*, *Personalización*, *Mantenimiento y registros*; "Menu" → *Menú* |
| menu hint (the short line under each menu item, v0.51.0) | - | at most two lines in the menu's 232 px column: a noun phrase (*Cuentas y sus roles*) or an usted imperative (*Busque un archivo y abra sus versiones*), never an infinitive |
| Save as (an app saves a file to a place the reader picks, v0.51.0) | guardar en | picker title "Save to" → *Guardar en*, as the drafts column; "Save here" → *Guardar aquí*; "{app}: save “{name}” to" → *{app}: guardar “{name}” en* |
| saved beside (ONLYOFFICE's save in another format, v0.51.0) | guardado junto al original | an edit → *edición*: "Your edit was saved as {saved}" → *Su edición se guardó como {saved}*; audit *guardado junto al original, en otro formato (ONLYOFFICE)* / *guardado no escrito (ONLYOFFICE)*; "spreadsheet editor" → *editor de hojas de cálculo*; ONLYOFFICE's own File menu → *Archivo* |
| search by meaning / AI search (v0.75.0) | búsqueda por significado / búsqueda con IA | the choice in "Look in" → *Por significado*; "tag suggestions" → *sugerencias de etiquetas*; "embedding model" → *modelo de embeddings*; index (verb) → *indexar* |
| keep (a folder on this computer or phone, v0.75.0) | mantener | "Keep on phone" → *Mantener en el teléfono*; "kept folder" → *carpeta mantenida en el teléfono*; "Save offline" → *Guardar sin conexión*; "Offline files" → *Archivos sin conexión*; of two versions or files "keep both" stays *conservar* |
| Files On-Demand (v0.75.0) | Archivos a petición | Windows' own name; "File Explorer" → *Explorador de archivos*, its menu entries as Spanish Windows writes them (*Mantener siempre en este dispositivo*, *Liberar espacio*, *Mostrar más opciones*) |
| tray (of the operating system, v0.75.0) | bandeja del sistema | the operations tray stays *bandeja de operaciones* |
| app settings (desktop app, v0.75.0) | configuración de la aplicación | beside *Configuración de usuario* |
| reconnect (an account, v0.75.0) | volver a conectar | |
| this computer's / this phone's sign-in (what is stored, v0.75.0) | la sesión de este equipo / de este teléfono | "no longer accepts" → *ya no acepta*; "signed out" → *sesión cerrada* |
| one's edit / saved beside (v0.75.0) | su edición / junto a | as the v0.51.0 row |
| Document Server on {server} (v0.75.0) | Document Server | kept in the desktop app, where it names the server's product |
| portable copy / build (v0.75.0) | copia portátil / compilación | |
| keyring / keystore (v0.75.0) | llavero / almacén de claves | |
| passkey (v0.75.0) | llave de acceso | not *clave de acceso*, the S3 access key |
| picture (taken with the camera) / photo (v0.75.0) | foto | "Take picture" → *Tomar foto*; "camera roll" → *carrete*; the profile picture and an image file stay *imagen* |
| back up / backup (v0.75.0) | hacer copia de seguridad / copia de seguridad | short buttons: *Hacer copia ahora*, *Hacer copia solo con Wi-Fi* |
| something "needs you" (phone notifications, v0.75.0) | requiere su atención | |
| Files app / Nearby devices (v0.75.0) | aplicación Archivos / Dispositivos cercanos | the phone's own names; iPhone: *Explorar*, *Fototeca* |
| import (from another cloud, v0.75.0) | importación / importar | columns "From" / "To" → *Origen* / *Destino*; "app password" → *contraseña de aplicación*; "skipped" → *omitido*; "bring" → *traer* |
| bulk rename (v0.75.0) | cambiar el nombre de varios elementos | "Rename all…" → *Cambiar todos los nombres…*; counts and row notes may use *renombrado* |
| damaged file / damaged file check (v0.75.0) | archivo dañado / comprobación de archivos dañados | |
| files without an entry (in the trash, v0.75.0) | archivos sin entrada | "Put into a folder" → *Colocar en una carpeta*; "left out" → *excluido* |
| confirm (an email address, v0.75.0) | confirmar | "Address to confirm" → *Dirección por confirmar*; "turn down" → *rechazar* |
| bind (of an account to a sign-in identity, v0.75.0) | vínculo | "Sign-in identity" → *Identidad de inicio de sesión*; "sign-in proxy" → *proxy de inicio de sesión* |
| paired app (v0.75.0) | aplicación vinculada | a folder paired for sync → *emparejada*, as *emparejamiento* |

**v0.49.0 (roles and permissions) — notes:**

- `nav.roles` and `permissions.title` are *Roles*, spelled as in English: `scripts/style-check.mjs` reports them as IDENTICAL errors. Add "Roles" to its KEEP_WORDS (ordinary words spelled the same), or the two keys to IDENTICAL_OK.
- The audit verbs approve / reject / expire / supersede are feminine (*aprobada*, *rechazada*, *caducada*, *cerrada porque cambió su origen*): their only resource is *Solicitud de complemento*, so the row reads "Solicitud de complemento: aprobada", as the request's own status badges do.
- "change files" → *modificar archivos* everywhere (label, refusal, and the "add, change, delete or share" notes), so the read-only notes name the same permission as the grid.
- Refusals (all 168 read): *Su cuenta no tiene permiso para {action}.* · *Un administrador ha desactivado el permiso “{action}” para su cuenta.* · *Solo un administrador puede {action}.* · *El rol “{rule}” está desactivado, así que no puede {action}.* · *El rol “{rule}” no le permite {action}.* · *Una cuenta de solo lectura no puede {action}.*

**v0.50.0 (pre-release: sign-in security, operating-system accounts, realms, groups) - notes:**

- **realm → *realm*.** The English uses it as the name of a concept (a sign-in space of its own, the tenant a sign-in goes to), and every Spanish candidate is taken in the same release: *dominio* is the Windows domain and the e-mail domain (`authProviders.fields.domain`, `email_domain`), *ámbito* is the OIDC scope, *espacio* and *organización* say something else. So it stays, like *claim*: *Realm* as the field label, lowercase in a sentence (*Esta dirección pertenece al realm {realm}.*). `scripts/style-check.mjs` lists "Realm" in KEEP_WORDS for this.
- **door → *vía de acceso*.** *Puerta* is literal and reads oddly in a column; *entrada* is already "entry" (an allow-list entry). *Vía de acceso* names the web form, WebDAV, FTP and SFTP naturally, in the subtitle (*en todas las vías de acceso*) and as the column header.
- **lift the lock → *levantar el bloqueo*, never *desbloquear*.** The English chose "lift" (not "unlock") so a sign-in lock does not read like an encrypted folder being unlocked or a file lock being released (`audit.verb.unlock` → *desbloqueado*). *Levantar el bloqueo* keeps that distance and is how Spanish says it for an account. The audit verb is *bloqueo levantado*.
- **Sign-in security in the side nav → *Seguridad de acceso*.** *Seguridad del inicio de sesión* (30 characters) would be cut with an ellipsis in the 240 px side nav, like *Ejecuciones de sincronización*; the short form pairs with *Proveedores de acceso* just above it. The page title and the audit resource keep the full term.
- **"Wrong credentials." → *Credenciales incorrectas.*** (server): the sign-in form, a WebDAV client and an FTP client all show it, so it names no field; the admin panel's own sentence keeps the fields, as `login.errInvalid` does.
- **"locked at failed attempt {limit}" → *se bloquea al llegar a {limit} intentos fallidos*.** The same moment without an ordinal (*{limit}.º*), which Spanish cannot put after a placeholder cleanly.
- **Groups speak of a person without a gender**: *¿Quitar a esta persona ahora?*, *quite a esta persona del grupo*, *si el proveedor de identidad todavía la incluye* (*la persona*), never *quitarlo*.

**v0.51.0 (pre-release: encryption policy and requests, admin mega menu, ONLYOFFICE for CSV) - notes:**

- **Identity providers → *Proveedores de identidad*, in the menu too.** Until v0.50.0 the page title said *Proveedores de autenticación* and the 240 px side nav *Proveedores de acceso*. v0.51.0 renamed both in English to "Identity providers" and replaced the side nav with a mega menu whose columns wrap, so the menu now carries the full term. `nav.loginSecurity` keeps *Seguridad de acceso* (its English did not change).
- **request → *solicitud*, as for the install requests.** The encryption requests reuse the words of `pluginRequests.*` (*En espera*, *Aprobada*, *Rechazada*, *Caducada*, *Motivo*, *Solicitante*), so the two approval pages read alike; *petición* is not used.
- **The audit verbs of an encryption request are feminine** (*aprobada*, *rechazada*, *caducada*, *usada*), as for the plugin request: the row reads "Solicitud de cifrado: usada". The shared verbs *creado* / *actualizado* stay masculine (one key serves every resource).
- **Security sentences keep every condition**: "administrators included" → *ni siquiera los administradores* / *tampoco sus administradores*; "everybody else is refused" → *se rechaza a cualquier otra persona*; "can be used once, and not on a folder inside it" → *se puede usar una vez, y no sirve para una carpeta que esté dentro de ella*.

## Plurals — Spanish's CLDR categories

Since filex v0.43.0 every table picks a form by the **CLDR category** of the count in the reader's
language (`Intl.PluralRules` in the browser, `x/text` on the server). Spanish has **two**: `one`
(exactly 1) and `other` (everything else, 0 included).

| Where | How the forms are written |
|---|---|
| explorer / server keys | `key_one` beside the plain key, **which is `other`** (there is no `key_other`) |
| admin keys (vue-i18n) | **two** forms in ONE string, split by a bar: `one | other`. ⚠ Never three — at three branches the renderer switches to the classic rule and sends 0 to the first one |

- **Every form keeps the count placeholder** — `"{n} elemento"`, never `"1 elemento"`. A literal
  digit is the bug v0.43.0 fixed in filex's own English and Turkish, and the ten `server.*`
  `_one` forms whose English still types `1` are written with `{count}` here anyway (the server
  always fills it; `srvtext.Plural` sets `count` before every other value).
- **A form is written only where the words change.** `"{n}%"`, `"{n} / {m}"`, `"Página {n} de {m}"`,
  `"{i} de {n}"`, `"Versión {n}"`, `"Mostrar {count} más"` read the same for every count and
  deliberately have no `_one`; the validator lists them under `--plurals` and that is expected.
- **Never write `_zero`, `_two`, `_few` or `_many`.** Spanish has no such category; the validator
  reports the key as `UNUSED` and filex never shows it. (Modern CLDR does list `many` for Spanish,
  but only for exact millions — filex deliberately treats Spanish as `one` / `other`.)

## Decisions that were hard (and why)

- **storage → *almacenamiento*.** Long (15 letters) but the only term that means a mounted backend
  and not a physical disk. One tile cannot fit the plural: the dashboard stat card
  (`dashboard.stats.storages`, uppercase, no wrap, overflow visible) has a 72 px label box at
  1024 px and 114 px at 1280 px, and *ALMACENAMIENTOS* measures 120 px — it spills out of the
  card at every width. There the label is the abbreviation **Almacen.** (61 px), which is the
  same width the English *Storages* takes. ⚠ It was *Unidades* until v0.43.0; that was the one
  place this pack called a storage a drive, and the release removed exactly that word from the
  English, so the tile now abbreviates the real term instead of borrowing a wrong one.
- **plugin → *complemento*, app → *aplicación*.** filex has two kinds of extension and English keeps them
  apart as "plugin" (a storage driver) and "app" (a WebAssembly app). Leaving *plugin* in English would
  have blurred that; *complemento* / *aplicación* keep the split visible.
- **label ≠ tag.** *Etiqueta* is reserved for tags (a user-facing feature). A token's/key's "label" is
  *Descripción*; an app's "Label" field beside "Name" is *Título*.
- **share (link) vs SMB share.** A share link is *enlace compartido*; the SMB/CIFS network share is
  *recurso compartido* — the term Spanish Windows uses.
- **Sync runs in the side nav → *Sincronizaciones*.** *Ejecuciones de sincronización* is kept for the page
  title, but was cut with an ellipsis in the 240 px admin side nav (measured).
- **Auth providers in the side nav → *Proveedores de acceso*** (page title keeps *Proveedores de autenticación*). Until v0.50.0; since v0.51.0 both say *Proveedores de identidad* (see the v0.51.0 notes).
- **Active syncs tile → *Sinc. activas*.** The only abbreviation in the pack: a single 16-letter word
  (*Sincronizaciones*) clipped in the tile at 1280 px; two short words wrap like "TAREAS EN COLA".
- **Client software instructions** (FileZilla, WinSCP, Cyberduck) use the menu names of their Spanish
  builds (*Archivo → Gestor de sitios → Nuevo sitio*, *Nuevo marcador*). Option strings a Spanish build may
  not translate stay in English inside quotes ("Use virtual host style"). **A reviewer should verify
  these against the current Spanish builds.**
- **Windows / macOS names** are the Spanish system names (*Este equipo*, *Conectar a unidad de red…*,
  *Símbolo del sistema*, *Ir → Conectarse al servidor…*, *Ubicaciones*, *Configuración del Sistema*).
- **Gender agreement** follows the thing described, so the same English word can have two forms:
  *Activado* (webhook, plugin) vs *Activada* (rule, app, 2FA); *Instalado* (plugin) vs *Instalada* (app).
- **Dash style.** A plain hyphen, never an em dash or an en dash (filex's rule since 2026-09-30):
  " - " between two clauses, "a-z" and "0-9" for a range, and an aside that Spanish would set between
  rayas is written with plain hyphens too, its spaces as they were. The validator refuses a long dash.
  Where the English has " - ", the Spanish keeps it in some explanatory sentences and uses ":" in
  others; both read naturally in Spanish UI text. A native reviewer may want to unify it.
- **"Done"**: *Listo* on a button that closes a step, *Completado* as a status.
