# Changelog

## 2026-12-01 — La base de datos se muda al servidor de Mejora Gemeseg
- El servidor propio `capacitador-db` costaba ~9 USD/mes casi sin uso. La base pasa a ser la base `capacitador` dentro de `gemeseg-db` (proyecto `mejora-gemeseg`), con usuario propio `capacitador` limitado a 8 conexiones y sin acceso a los datos de Mejora. Datos copiados y verificados tabla por tabla (21 tablas, mismas filas).
- `cloudbuild.yaml`: `_SQL_INSTANCE` apunta a `gemeseg-db`, `--set-cloudsql-instances` (quita la conexión al servidor viejo) y `--max-instances=2`. `src/lib/prisma.ts`: máximo 3 conexiones por instancia.
- `capacitador-db` queda apagado (no borrado) unas dos semanas como respaldo; después se borra guardando una copia.

## 2026-10-19 — Solo 3 cursos de ejemplo, con lecciones de varios tipos
- `scripts/seed-ejemplos.mjs` deja **3 cursos de ejemplo**: Prevención de riesgos y extintores (fichas, video, enlace, exámenes), Primeros auxilios básicos (video, imagen, archivo, enlace; curso libre) y Plan de emergencia y evacuación (mixto: sesiones en vivo, y ahora también video, enlace y fichas). Se quitan Inducción, Uso proporcional de la fuerza, Atención al cliente y el borrador de Control de accesos.
- La descripción del curso mixto ya no dice que la asistencia cuenta para completar el curso (es formativa).
- En producción la descripción y las lecciones nuevas del curso mixto ya se aplicaron desde el panel de administración; los cursos sobrantes se retiran desde allí o recargando los ejemplos con el script (que reemplaza los cursos «(Ejemplo)»).

## 2026-10-19 — El índice del curso se actualiza al completar una lección o aprobar un examen
- Hallazgo en la prueba en producción: tras «Marcar como completada» o aprobar un examen el índice (lado izquierdo) seguía con el avance y el módulo anteriores hasta recargar la página (p. ej. «3 de 16» cuando ya eran 4, o el módulo anterior aún abierto). Ahora esas dos acciones recalculan el índice (`revalidatePath` del layout, como ya hacía «Finalizar módulo»). Solo `cursos/[courseId]/actions.ts`; sin migración.

## 2026-10-19 — Módulos como acordeón
- El selector del índice pasa a **acordeón**: cada módulo es un encabezado con su estado (`✓` finalizado, en curso, 🔒 bloqueado); el desplegado muestra sus submódulos y lecciones, y al abrir otro el anterior se pliega. Los bloqueados no se abren. «Finalizar módulo» sigue dentro del módulo actual. Solo pantalla (`module-selector.tsx`); sin migración. Sin probar a mano en el navegador.

## 2026-10-19 — Las sesiones en vivo ya no frenan el curso; los módulos se finalizan solos
- **Las sesiones en vivo no cuentan para el avance ni para completar el curso.** Son formativas: el curso queda **completo y con certificado final al finalizar todos los módulos**, sin esperar la asistencia que registra el instructor. El «N de M actividades» y las barras de avance (curso, panel, listados de avance) cuentan solo lecciones y exámenes. La asistencia se sigue registrando y consultando aparte. Corrige el caso observado: dos certificados de módulo emitidos pero sin certificado final y con «faltan actividades».
- **Finalización automática del módulo.** Al terminar la última lección o aprobar el último examen, el módulo se finaliza solo: se emite su certificado y se abre el siguiente (antes había que pulsar «Finalizar módulo», y quien aprobaba el examen creía haber terminado). Quien ya tenía un módulo terminado o el curso con todos los módulos finalizados se actualiza (y certifica) al abrir el curso. El botón «Finalizar módulo» ya no llega a mostrarse.
- Archivos: `src/lib/progress.ts`, `cursos/[courseId]/layout.tsx` y `page.tsx`; sin migración. **Verificado en local** con un flujo completo contra la BD (examen 100 %, módulos, sesiones sin asistencia): antes quedaba «en progreso» 4/6 sin certificado final; ahora «completado» 4/4 con certificado final.

## 2026-10-16 — Los módulos como lista desplegable (ajuste del cambio de abajo)
- **Lista desplegable de módulos en el índice del curso.** El primer despliegue del día escondía todos los módulos menos el actual y no se podía volver atrás; no gustó. Ahora arriba del índice hay un selector «Módulo» con **todos** los módulos, cada uno con su estado: `✓` finalizado, `●` en curso, `🔒` bloqueado. Debajo se muestra solo el contenido del módulo elegido. Al entrar queda en el módulo actual y, si se abre una actividad de otro módulo, la lista la sigue; tras «Finalizar módulo» pasa sola al siguiente.
- **Módulos finalizados: se pueden volver a abrir** para repasar (contenido, fichas y examen); el avance y los certificados no se pierden.
- **Módulos pendientes posteriores al actual: se ven con candado y no se pueden elegir**, ni abrir escribiendo la dirección, hasta finalizar el anterior.
- **Vista previa del personal:** el mismo selector, sin estados ni candados y sin guardar nada.
- Si el instructor agrega contenido a un módulo ya finalizado, ese módulo vuelve a ser el actual y los demás módulos finalizados siguen abiertos.
- Solo pantalla y reglas de acceso (`src/lib/progress.ts`, `module-selector.tsx`, `course-sidebar.tsx`); **sin migración**. El campo `visible` de los módulos se reemplazó por `locked` y se quitó `review`.
- **Verificado en local:** compilación de producción, tipos y lint; 36 comprobaciones de la lógica contra la BD local con usuarios desechables (se borraron). Sin probar a mano en el navegador el selector.

## 2026-10-16 — Un módulo a la vez, certificados por módulo y fichas de pregunta y respuesta
*En producción desde el 2026-10-16 (commit `0399fac`).*
- **Un módulo a la vez (todos los cursos).** *(Esta primera versión mostraba solo el módulo actual; ver el ajuste de arriba, que lo cambió a una lista desplegable.)* Al terminar sus actividades (sea un examen o no) aparece **«Finalizar módulo»** (en el índice, en la página del curso y al final de la lección o del examen). Al pulsarlo el módulo queda finalizado, se emite su certificado y se pasa al **siguiente módulo**. Al finalizar el último módulo el curso queda completo (sigue esperando las sesiones en vivo pendientes). Las sesiones en vivo no impiden finalizar un módulo (las registra el instructor). Módulos sin actividades se omiten.
- **Reapertura.** Si el instructor agrega contenido a un módulo ya finalizado, ese módulo se reabre para quien lo había finalizado (así nadie queda atascado en un curso secuencial).
- **Alumnos que ya venían avanzados (retroactivo).** Sus módulos ya terminados cuentan como finalizados si siguieron con otro módulo o el curso estaba completo; se registran y certifican la primera vez que abren el curso. Los certificados finales ya emitidos no cambian.
- **Vista previa del personal.** Instructores y administradores no cursan: ven un **selector de módulo** (sigue a la actividad abierta) sin guardar nada.
- **Certificados.** Uno **por módulo** (al finalizarlo, solo si el módulo tiene la casilla **«Emite certificado»**, activada por defecto) y el **final del curso** (el de siempre). Misma vigencia del curso y mismo flujo de PDF con QR; el PDF y la verificación pública (`/verificar/<código>`) indican si es de módulo o final. «Mis certificados» y la página del curso los listan; solo el final se renueva y renueva todo el curso. Las pantallas y reportes que contaban «el certificado» (panel, avance, Excel, resumen de administración) siguen mirando solo el final.
- **Fichas de pregunta y respuesta** (nuevo tipo de lección «Fichas»). El instructor escribe un texto introductorio y agrega fichas (pregunta de opción única, múltiple o verdadero/falso, 2 a 8 opciones y una **retroalimentación**). La persona elige una respuesta, pulsa **Responder** y siempre aparece una **ventana** con «¡Bien hecho!» o «Revisemos esta respuesta», la respuesta correcta si falló y la retroalimentación; puede reintentar. Son **formativas**: no guardan respuestas, no cuentan para la nota y no impiden continuar. Se califican en el servidor (las respuestas correctas no salen antes de responder).
- **Ventana de confirmación propia** (`confirm-dialog-button.tsx`, sin `window.confirm`), usada al eliminar fichas. Los demás botones de eliminar del panel siguen con `ConfirmButton` (diálogo nativo del navegador).
- Migración `20261016220648_modules_certificates_cards`: **solo aditiva** (`Module.issuesCertificate` por defecto verdadero, tabla `ModuleCompletion`, `Certificate.kind`/`moduleId`/`moduleTitle` con tipo «curso» por defecto, tablas `LessonCard` y `LessonCardOption`, valor `CARDS` en `LessonType`). Corre sola en el despliegue (`migrate deploy`).
- Curso de ejemplo «Prevención de riesgos y uso de extintores (Ejemplo)» con una lección de 3 fichas (`scripts/seed-ejemplos.mjs`).
- **Verificado en local:** compilación de producción, tipos y lint; 35 comprobaciones de la lógica real contra la BD local (flujo módulo a módulo, certificados, retroactivo, reapertura y vista previa) con usuarios desechables que se borraron; PDF de módulo revisado a la vista. **Pendiente de probar a mano en el navegador:** el flujo completo como alumno (índice, botón, fichas y ventana).

## 2026-10-02 — Sesiones en vivo (cursos síncronos y mixtos)
- **Nuevo tipo de lección «Sesión en vivo»**: fecha, hora de inicio (hora de Ecuador), enlace de la reunión (Meet, Zoom, Teams, Webex u otro `https://`), **instructor responsable** (usuario Instructor o Administrador) e indicaciones para los participantes. Un curso es asíncrono, en vivo o mixto según lo que contenga; la sesión se reordena como cualquier lección.
- **Asistencia para 200+ inscritos** (`/admin/cursos/<curso>/sesion/<sesión>/asistencia`): lista de verificación en vivo con una casilla por persona que se **guarda al instante**; «Marcar todos» (o «los que se ven» si hay filtro), «Quitar marcas», **«Cerrar asistencia»** (quien quedó sin marcar pasa a «No asistió»), «Justificar» por persona, búsqueda por nombre o cédula, filtro por grupo y vista Todos / Sin marcar / Con marca, contadores fijos arriba y refresco automático cada 8 s por si otra persona también marca. Solo marca el instructor responsable o un administrador; otros instructores ven la lista sin poder editar.
- **Estados**: Asistió, Justificada y No asistió. Asistió y Justificada cuentan como sesión cumplida.
- **Reglas de avance**: la sesión cuenta para completar el curso y emitir el certificado, pero **nunca bloquea** el contenido siguiente, tampoco en cursos secuenciales. La persona no puede marcarla como completada; depende del instructor. Marcar la última asistencia pendiente completa el curso y emite el certificado automáticamente.
- **Estudiante**: la lección muestra fecha con día de la semana, hora, instructor, indicaciones y el botón «Unirme a la sesión» (pestaña nueva); su asistencia aparece cuando se registra. El panel «Mis cursos» tiene el bloque **«Próximas sesiones en vivo»** (hasta 5, incluye las iniciadas hace menos de 2 horas) y las tarjetas indican «Incluye sesiones en vivo».
- **Instructores**: `/admin/sesiones` («Sesiones en vivo») lista próximas y pasadas (45 días) con acceso directo a tomar asistencia; el administrador ve todas.
- **Reportes**: tabla «Sesiones en vivo» en `/avance/cursos/<id>` (asistieron, justificadas, ausentes, sin marcar) y en el Excel, una hoja «Sesiones en vivo» y la columna «Sesiones en vivo cumplidas» por persona.
- **Auditoría**: cada acción masiva de asistencia (marcar todos, quitar marcas, cerrar) queda como **un solo evento** (no uno por persona).
- **Rendimiento comprobado en producción** con 250 inscritos sintéticos: la lista carga en menos de 1 s y «Marcar todos» termina en unos 2 s.
- **Recertificación con sesiones**: la asistencia cuenta solo si se marcó después del inicio del ciclo vigente. Al renovar un curso que tiene sesiones, **hay que reprogramar sus fechas y volver a marcar la asistencia**.
- Decisiones del usuario: horario igual para todos; sin calendario .ics, sin enlace oculto hasta la hora, sin hora de fin ni grabaciones; sin correos. Sin hora de fin, una sesión se considera «en curso» hasta 2 horas después de iniciar (`SESSION_WINDOW_MS` en `src/lib/sessions.ts`).
- Curso de ejemplo mixto «Plan de emergencia y evacuación (Ejemplo, mixto)» con 3 sesiones (una pasada y dos próximas, con fechas relativas a hoy). El script de ejemplos ahora acepta `--solo=TEXTO` para cargar un curso sin borrar el avance de los demás.
- **Corregido en los scripts de ejemplo**: las fechas se enviaban en la hora local del equipo y quedaban corridas 5 horas; ahora se envían en UTC. Aplica a futuras cargas, no a código de la plataforma.
- Migración `20261002100000_live_sessions` (nuevo valor `SESSION`, `Lesson.startsAt`/`instructorId`, tabla `SessionAttendance`).

## 2026-10-02 — Ajustes tras la prueba del usuario
- **Administración sin cursos pendientes:** se quitaron 4 inscripciones pendientes de `sistemas@gemeseg.com` (las había creado el script de ejemplos al inscribir a todas las cuentas) y el script ahora solo inscribe estudiantes. Registro completo y forma de revertir en [docs/cambios/2026-10-02-admin-sin-cursos-pendientes.md](cambios/2026-10-02-admin-sin-cursos-pendientes.md).
- **Botón «Enviar comentarios»:** guardaba bien, pero la confirmación aparecía arriba de la página, lejos del botón, y parecía no hacer nada. Ahora el formulario muestra «Enviando…», confirma junto al botón («Comentarios enviados. ¡Gracias por ayudarnos a mejorar!»), cuenta los caracteres y cambia a «Actualizar comentarios» (`feedback-form.tsx`).
- **Comentario de prueba «bien» reemplazado** por un comentario de ejemplo (el original queda en el documento de cambios).
- **Interfaz con más color y movimiento sobrio:** cada curso tiene un color de identidad estable, repartido por orden de creación para que cursos vecinos no repitan (se ve igual en «Mis cursos», en la página del curso y en la lista de administración); portada de «Mis cursos» con degradado azul marino, indicadores (por iniciar, en curso, completados, por renovar) y tarjetas que se elevan al pasar el cursor; resumen de administración con indicadores en color y accesos rápidos; indicadores de avance con icono. Un solo momento de movimiento al abrir una pantalla (las tarjetas aparecen en cascada y las barras de avance se llenan); se respeta «reducir movimiento».
- Panel de una cuenta de gestión sin cursos: explica que no recibe cursos y ofrece ir a los cursos o al avance.
- Auditoría: nueva etiqueta «Comentario reemplazado».

## 2026-10-01 — Sesión 2 (Fase 3: auditoría, campos de registro, importación, perfil)
- **Auditoría** (`/admin/auditoria`, solo administrador): registra quién hizo qué y cuándo (usuarios, grupos, campos de registro, cursos, módulos, lecciones, exámenes, preguntas, asignaciones, certificados emitidos y recertificaciones, importaciones, cambios de contraseña). Filtros por texto, tipo de acción y fechas, con paginación. Nunca guarda contraseñas. Es de mejor esfuerzo: si falla el registro, la acción original no se interrumpe (`src/lib/audit.ts`).
- **Campos de registro configurables** (`/admin/campos`, solo administrador): campos de texto o de lista de opciones, obligatorios u opcionales, con orden y opción de ocultar. Aparecen en el registro, en «Mi perfil», en la ficha de la persona y como columnas del Excel de avance. Las respuestas se guardan en `User.extraFields` con una clave estable; al eliminar un campo las respuestas guardadas se conservan.
- **Importación masiva por CSV** (`/admin/usuarios/importar`): acepta coma o punto y coma, BOM y tildes; vista previa fila por fila con errores (cédula, nombres, correo, repetidos en el archivo, ya registrados) antes de crear nada; agrega el cero inicial que Excel quita a las cédulas de 9 dígitos; crea los grupos nuevos; hasta 500 filas. Cada cuenta recibe una contraseña inicial aleatoria de 10 caracteres que se descarga **una sola vez** en un CSV (no se guarda ni se audita). Plantilla descargable con los campos de registro.
- **Mi perfil** (`/perfil`): datos de la cuenta, datos adicionales y **cambio de contraseña dentro de la plataforma** (sin correos). Las cuentas importadas quedan con `mustChangePassword` y ven un aviso hasta cambiarla; quien tenga campos obligatorios sin completar ve un aviso para completar su perfil.
- **Accesibilidad:** enlace «Saltar al contenido», botón de acción con contraste AA (#D6341A con texto blanco), enlaces naranjas oscurecidos sobre fondo claro, `main` con destino, avisos con `role` adecuado, movimiento reducido respetado.
- **Rendimiento y seguridad:** pantalla de carga para la zona autenticada; `--cpu-boost` en Cloud Run para acortar el arranque en frío; cabeceras `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` y `Strict-Transport-Security`; se oculta `X-Powered-By`. No se activó una política CSP estricta porque hay que contemplar Firebase, YouTube/Vimeo y Cloud Storage; queda como mejora.
- Efecto de la pantalla de carga: las redirecciones por permisos (p. ej. un estudiante que abre `/admin`) ocurren un instante después de mostrar el esqueleto, nunca se muestra el contenido protegido.
- Pruebas en producción con navegador real: 28 comprobaciones nuevas de la Fase 3 y regresión de las anteriores. Datos de prueba borrados.
- **Pendiente por decisión del usuario:** dominio propio `capacitacion.gemeseg.com` (se hace al final). Mejora futura sugerida: política CSP, límite de intentos en el registro y alertas de uso.

## 2026-10-01 — Sesión 2 (Fase 2: avance, certificados y recertificación)
- **Decisiones del usuario:** sin correos (el certificado solo se descarga en la plataforma); vigencia del certificado de **12 meses por defecto y configurable por curso** (vacío = no vence); la **cédula acepta exactamente 10 números** y nada más (sin validar dígito verificador ni extranjeros).
- **Certificados:** se emiten solos al completar el curso (`src/lib/certificates.ts`), con copia del nombre, cédula y curso al momento de emitir. PDF A4 horizontal con logo, curso, fechas, código `GMS-XXXX-XXXX` y QR (`src/lib/certificate-pdf.ts`), descargable en «Mis certificados» y en la página del curso. Verificación pública sin iniciar sesión en `/verificar` y `/verificar/<código>` (vigente, vencido o inexistente; la cédula sale enmascarada).
- **Recertificación:** el avance se cuenta por ciclos (`Enrollment.cycleStartedAt`). Con el certificado por vencer (30 días) o vencido, el estudiante pulsa «Renovar certificación»: el ciclo se reinicia, los certificados anteriores se conservan y al completar de nuevo se emite uno nuevo.
- **Avance (instructor y administrador):** `/avance` (general: personas, completados, avance medio, certificados vigentes/por vencer/vencidos, tabla por curso y lista «requieren seguimiento»), `/avance/cursos/<id>` (por módulo, por persona, estadísticas de cada examen y de cada pregunta, comentarios) y `/avance/personas/<id>`. Filtro por grupo. Exportación a Excel (`/api/reportes/avance`, 3 hojas: resumen, detalle por persona, exámenes).
- **Comentarios finales** del curso (texto libre, opcional) al completarlo.
- **Interfaz:** Archivo (ancho variable) como única familia, encabezado azul marino con el logo claro, paneles planos con borde fino, avance segmentado (un segmento por actividad), iconos de trazo fino en lugar de emojis, pantallas de ingreso con panel de marca. Sobrio y con foco visible.
- **Cursos de ejemplo** (`scripts/seed-ejemplos.mjs`, repetible): 6 cursos que cubren progresión secuencial y libre, todos los tipos de lección (texto, video de YouTube verificado, enlace oficial, imagen y PDF subidos al bucket), los tres tipos de pregunta, exámenes con nota mínima distinta, intentos limitados, orden fijo o aleatorio, examen sin lecciones, curso sin exámenes, certificado de 12 y 24 meses y sin vencimiento, y un borrador con casos límite. Más tres grupos de ejemplo. Se inscribió a las dos cuentas existentes. Todos llevan «(Ejemplo)» en el título para borrarlos fácilmente.
- **Corregido:** al repetir una lección en un nuevo ciclo no se actualizaba la fecha y no contaba (detectado por la prueba de recertificación).
- Prueba de extremo a extremo en producción con navegador real: 65 comprobaciones (cédula, certificado, PDF, verificación pública, comentarios, avance, Excel, permisos, recertificación y segundo certificado). Datos de prueba borrados.
- Descartado por decisión del usuario: correos de aviso y recordatorios. Los pendientes y vencimientos se ven en «Mis cursos», «Mis certificados» y en `/avance`.

## 2026-10-01 — Sesión 2 (Fase 1: panel de administración, cursos y exámenes)
- **Esquema:** migración `content_order_and_filename` (el `order` de módulos/submódulos/lecciones deja de ser único para poder reordenar; `Lesson.fileName`).
- **Estudiante:** «Mis cursos» con avance y fecha límite; visor de curso con navegación lateral (plegable en móvil); lecciones de texto, video YouTube/Vimeo (iframe `youtube-nocookie`), enlace, imagen y archivo; exámenes calificados en el servidor (las respuestas correctas nunca viajan al navegador), orden aleatorio, nota mínima, intentos máximos y reintentos.
- **Progresión:** secuencial (cada actividad se desbloquea al completar la anterior, validado en el servidor) o libre, configurable por curso. La inscripción pasa sola a EN CURSO y COMPLETADO (`src/lib/progress.ts`).
- **Administración (instructor y administrador):** cursos → módulos → submódulos → lecciones con reordenado, examen por submódulo (opción única, múltiple, verdadero/falso), grupos, asignación masiva (todos los estudiantes activos o un grupo) e individual con fecha límite, lista de inscritos con avance y vista previa sin guardar avance.
- **Solo administrador:** usuarios con búsqueda, cambio de rol, grupo y activación; no puede cambiarse el propio rol ni quedar el sistema sin administradores. Un usuario desactivado pierde el acceso de inmediato.
- Páginas 404 y de error en español. `src/proxy.ts` protege `/panel`, `/cursos` y `/admin` (comprobación optimista); la real es `src/lib/dal.ts`.
- **Subida de archivos** (video propio hasta 2 GB, imagen hasta 10 MB, documento hasta 100 MB): URLs firmadas de Cloud Storage (`src/lib/storage.ts`; el tope de tamaño va firmado en la URL). Habilitado en producción: API `iamcredentials.googleapis.com`, rol `roles/iam.serviceAccountTokenCreator` de la cuenta de Compute sobre sí misma y CORS del bucket `capacitaciongemeseg-media` (solo la URL de Cloud Run). Si se agrega un dominio propio hay que añadirlo al CORS (`gcloud storage buckets update gs://capacitaciongemeseg-media --cors-file=...`). El bucket sigue privado; las lecturas usan URLs firmadas de 15 minutos.
- Prueba de extremo a extremo con navegador real contra producción (42 comprobaciones: registro, roles, grupos, curso, lecciones, reordenado, examen, secuencial, aprobado/reprobado, asignaciones, desactivación, eliminación); usuarios y datos de prueba borrados al terminar.
- Subidas probadas en producción (imagen, video, documento: subir, mostrar, descargar con nombre, bucket no público, tipo no permitido rechazado, borrar la lección borra el archivo). **Fase 1 completa.**

## 2026-10-01 — Sesión 2 (Fase 1: registro e inicio de sesión)
- Decisión del usuario: **sin verificación de correo** (más de 200 personas poco técnicas). Se quitó el envío del correo y el aviso del panel; la recuperación de contraseña se mantiene.
- Registro, inicio de sesión, recuperación de contraseña, panel protegido (`/panel`) y cierre de sesión. Firebase Auth en el navegador; el servidor intercambia el ID token por una cookie de sesión `httpOnly` de Firebase (7 días) y la verifica en `src/lib/dal.ts`. `src/proxy.ts` solo hace la comprobación optimista de cookie.
- `POST /api/auth/register` crea la cuenta con Firebase Admin y el usuario en la base (rol `STUDENT`); si falla la base, borra la cuenta de Firebase para no dejarla huérfana.
- Decisión del usuario: **la validación del dígito verificador de la cédula queda desactivada por ahora** (`VALIDATE_CEDULA = false` en `src/lib/validation/auth.ts`). El campo sigue siendo obligatorio, único y sale en el certificado; se acepta cualquier documento de 5 a 20 letras o números. El validador módulo 10 de `src/lib/cedula.ts` se conserva para activarlo después.
- La config pública de Firebase (`NEXT_PUBLIC_*`) se incrusta al compilar: se pasa como `--build-arg` desde sustituciones del activador `deploy-main` (no están en el repositorio).
- La cuenta de Compute recibió `roles/firebaseauth.admin` (crear usuarios y emitir cookies de sesión).
- Probado en producción: registro, cédula duplicada, sesión, panel y cierre de sesión. Usuarios de prueba borrados.
- Para desarrollo local con Firebase Admin hace falta `gcloud auth application-default login` con la cuenta del proyecto y `GOOGLE_CLOUD_QUOTA_PROJECT=capacitaciongemeseg` en `.env`.

## 2026-09-30 — Sesión 2 (Fase 0, infraestructura GCP, paso a paso con el usuario)
- Proyecto GCP `capacitaciongemeseg` creado por el usuario. Había llegado al límite de 5 proyectos por cuenta de facturación; se liberó cupo quitando la facturación a un "Default Gemini Project" sin uso detectado, y se vinculó el proyecto nuevo.
- APIs habilitadas: Cloud Run, Cloud SQL Admin, Cloud Build, Artifact Registry, Secret Manager, Cloud Storage, Identity Toolkit y Firebase.
- Firebase agregado al proyecto; Authentication con correo/contraseña habilitado.
- App web registrada en Firebase (`1:636310739015:web:f795554051ec1629c7f962`); su configuración pública va en `.env` (local, ignorado) y los nombres de variable en `.env.example`.
- Región elegida: `us-east1`. Cloud SQL `capacitador-db` (PostgreSQL 16, edición Enterprise, `db-f1-micro`, sin alta disponibilidad, 10 GB con autoaumento, respaldo diario 05:00 UTC). Conexión: `capacitaciongemeseg:us-east1:capacitador-db`. Se subirá a `db-custom-1-3840` cuando haya usuarios reales.
- Base `capacitador` y usuario `app`; la contraseña se generó al azar y vive **solo** en el secreto `DATABASE_URL` de Secret Manager.
- Artifact Registry `capacitador` (Docker, `us-east1`) y bucket privado `gs://capacitaciongemeseg-media` (acceso público bloqueado).
- Permisos de la cuenta de servicio de Compute (la que ejecuta Cloud Run): `cloudsql.client`, acceso al secreto `DATABASE_URL` y `storage.objectAdmin` sobre el bucket.
- GitHub conectado a Cloud Build (1.ª generación). Activador `deploy-main`: push a `^main$` ejecuta `cloudbuild.yaml`. En proyectos nuevos hay que indicar la cuenta de servicio del activador; se usa la de Compute (`636310739015-compute@developer.gserviceaccount.com`) con `run.admin`, `artifactregistry.writer`, `logging.logWriter`, `cloudbuild.builds.builder` y `iam.serviceAccountUser` sobre sí misma.
- Primer despliegue en Cloud Run: https://capacitador-gemeseg-lshoj7uz4q-ue.a.run.app (`/api/health` responde ok con la base conectada).
- El usuario `app` pasó a ser dueño de la base `capacitador` (hecho a mano en Cloud SQL Studio como `postgres`; así puede crear tablas en `public`).
- `cloudbuild.yaml` ahora tiene el paso `migrate`: corre `prisma migrate deploy` con el Cloud SQL Auth Proxy (socket `/cloudsql`) antes de desplegar. Migraciones `init` y `rename_dni_to_cedula` aplicadas en producción.
- Pendiente: agregar la URL `*.run.app` a los dominios autorizados de Firebase (cuando exista el login).

## 2026-09-30 — Sesión 2 (Fase 0, parte local)
- Stack confirmado; DNI obligatorio y en el certificado ([00-requisitos.md](00-requisitos.md)).
- Proyecto Next.js 16 + TypeScript + Tailwind 4 creado en la raíz del repo, con `output: "standalone"`.
- Prisma 7.10.0 (fijada, sin usar el release candidate 8) con adaptador `pg`. Esquema completo y migración inicial `init` en `prisma/`.
- `src/lib/prisma.ts`: cliente creado al primer uso, para que `next build` no exija `DATABASE_URL`.
- Endpoint `GET /api/health` (comprueba la base de datos).
- `docker-compose.yml` con PostgreSQL 16 local en el puerto **5433** (el 5432 estaba ocupado en la máquina de desarrollo).
- `Dockerfile` multi-etapa para Cloud Run; imagen construida y probada contra la base local.
- `cloudbuild.yaml` (build, push y deploy) y guía [02-gcp-setup.md](02-gcp-setup.md). No se ha ejecutado nada contra GCP.
- Pendiente: migraciones en producción (la imagen no incluye el CLI de Prisma).
- Decisiones posteriores: proyecto GCP nuevo; dominio propio opcional (DNS lo administra el usuario en cPanel); documento = **cédula ecuatoriana**.
- Campo `User.dni` renombrado a `cedula` (migración `rename_dni_to_cedula`, conserva datos) y validador módulo 10 en `src/lib/cedula.ts`.
- Identidad visual: logos en `public/brand/`, ícono de la app, colores `#100F31` y `#EE3B1B`; portada provisional en español reemplaza la plantilla de Next.js.

## 2026-09-30 — Sesión 1
- Repositorio `Capacitador-Gemeseg` estaba vacío; se clonó y se creó la rama `main`.
- Ronda de preguntas de requisitos con el usuario; respuestas registradas en [00-requisitos.md](00-requisitos.md).
- Propuesta de arquitectura en [01-arquitectura.md](01-arquitectura.md) y roadmap en [05-roadmap.md](05-roadmap.md).
