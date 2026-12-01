# 02 · Guía de configuración de Google Cloud

> Pasos para dejar lista la infraestructura. Nada de esto está creado todavía. Decisiones tomadas (ver [00-requisitos.md](00-requisitos.md)): se crea un **proyecto GCP nuevo**, y el dominio propio es opcional y va al final.
>
> Los valores entre `<...>` se reemplazan. Región elegida: `us-east1`. Los pasos 1 a 5 y el 3 (Cloud SQL, `db-f1-micro`) ya se ejecutaron en el proyecto `capacitaciongemeseg` (ver [CHANGELOG](CHANGELOG.md)); el resto sigue como referencia y hay que validarlo al ejecutarlo. Mapeo de dominio de Cloud Run: confirmar disponibilidad en la región antes de usarlo.

## 0. Requisitos previos

- Cuenta de facturación de Google Cloud activa.
- `gcloud` instalado y sesión iniciada: `gcloud auth login`.
- Permisos de **Owner** (o equivalentes) sobre el proyecto.

## 1. Proyecto y APIs

```bash
gcloud projects create <PROJECT_ID> --name="Capacitador Gemeseg"   # omitir si se usa uno existente
gcloud config set project <PROJECT_ID>
gcloud billing projects link <PROJECT_ID> --billing-account=<BILLING_ACCOUNT_ID>

gcloud services enable run.googleapis.com sqladmin.googleapis.com \
  cloudbuild.googleapis.com artifactregistry.googleapis.com \
  secretmanager.googleapis.com storage.googleapis.com \
  identitytoolkit.googleapis.com
```

## 2. Artifact Registry

```bash
gcloud artifacts repositories create capacitador \
  --repository-format=docker --location=us-east1
```

## 3. Cloud SQL (PostgreSQL)

> **Hoy (desde 2026-12-01)** la base NO tiene servidor propio: es la base `capacitador` dentro del servidor de Mejora Gemeseg (`mejora-gemeseg:us-central1:gemeseg-db`, `db-f1-micro`), con su propio usuario `capacitador` (sin acceso a la base de Mejora, `CONNECTION LIMIT 8`). La cuenta de servicio de Compute de este proyecto tiene `roles/cloudsql.client` en `mejora-gemeseg`. Conexión:
>
> ```
> postgresql://capacitador:<PASSWORD>@localhost/capacitador?host=/cloudsql/mejora-gemeseg:us-central1:gemeseg-db
> ```
>
> Se mudó porque un servidor propio costaba ~9 USD/mes con casi cero uso. Si el Capacitador crece (muchos alumnos a la vez), volver a darle servidor propio con los pasos de abajo. Lo que sigue es cómo se creó el servidor propio original.

```bash
gcloud sql instances create capacitador-db \
  --database-version=POSTGRES_16 --edition=ENTERPRISE --tier=db-f1-micro \
  --region=us-east1

gcloud sql databases create capacitador --instance=capacitador-db
gcloud sql users create app --instance=capacitador-db --password=<PASSWORD_SEGURA>
```

La conexión desde Cloud Run usa el socket de Cloud SQL, no una IP pública:

```
postgresql://app:<PASSWORD>@localhost/capacitador?host=/cloudsql/<PROJECT_ID>:us-east1:capacitador-db
```

Guardar esa cadena como secreto:

```bash
printf '%s' '<CADENA_ANTERIOR>' | gcloud secrets create DATABASE_URL --data-file=-
```

## 4. Firebase Authentication

1. En la [consola de Firebase](https://console.firebase.google.com) → **Agregar proyecto** → elegir el proyecto GCP existente.
2. **Authentication → Método de acceso**: habilitar *Correo electrónico/contraseña* (y Google, si se desea).
3. **Authentication → Configuración → Dominios autorizados**: agregar la URL por defecto de Cloud Run (`<servicio>-<hash>.<region>.run.app`, sin `https://`) y, cuando exista, `capacitacion.gemeseg.com`.
4. Crear una *app web* para obtener la configuración pública del cliente (`apiKey`, `authDomain`, `projectId`).
5. Para el backend se usa la cuenta de servicio de Cloud Run (credenciales por defecto de la aplicación); no se descarga ninguna llave.

## 5. Cloud Storage (videos e imágenes)

```bash
gcloud storage buckets create gs://<PROJECT_ID>-capacitador-media \
  --location=us-east1 --uniform-bucket-level-access
```

El bucket es **privado**; la app entrega archivos con URLs firmadas. Hay que configurar CORS para subida directa desde el navegador cuando se implemente esa función.

## 6. Permisos de la cuenta de servicio

La cuenta de servicio que ejecuta Cloud Run (por defecto la de Compute) necesita:

| Rol | Para qué |
|---|---|
| `roles/cloudsql.client` | Conectarse a Cloud SQL |
| `roles/secretmanager.secretAccessor` | Leer `DATABASE_URL` |
| `roles/storage.objectAdmin` sobre el bucket | Subir y firmar URLs de archivos |

La cuenta de Cloud Build (`<PROJECT_NUMBER>@cloudbuild.gserviceaccount.com`) necesita `roles/run.admin`, `roles/iam.serviceAccountUser` y `roles/artifactregistry.writer`.

## 7. Trigger de Cloud Build desde GitHub

1. Consola → **Cloud Build → Activadores → Conectar repositorio** → GitHub → `ljbarzola/Capacitador-Gemeseg`.
2. Crear un activador con evento *Push a una rama*, rama `^main$`, archivo de configuración `cloudbuild.yaml`.
3. La sustitución `_SQL_INSTANCE` está fija en `cloudbuild.yaml` (hoy `mejora-gemeseg:us-central1:gemeseg-db`); el activador solo define las de Firebase.

## 8. Dominio `capacitacion.gemeseg.com` (opcional, se hace al final)

Para que la plataforma funcione **no hace falta dominio propio**: Cloud Run entrega una URL `*.run.app` con HTTPS. Este paso se deja para cuando el usuario quiera usar `capacitacion.gemeseg.com`; el DNS lo administra él en su cPanel.

```bash
gcloud beta run domain-mappings create \
  --service=capacitador-gemeseg --domain=capacitacion.gemeseg.com \
  --region=us-east1
```

El comando devuelve los registros DNS (normalmente un `CNAME` a `ghs.googlehosted.com`). **Hay que crearlos en el cPanel de `gemeseg.com`.** El certificado SSL lo emite Google automáticamente una vez propagado el DNS.

## 9. Migraciones en producción

Resueltas: el paso `migrate` de `cloudbuild.yaml` ejecuta `prisma migrate deploy` antes de cada despliegue, usando el Cloud SQL Auth Proxy sobre el socket `/cloudsql` y el secreto `DATABASE_URL`. Requisito único: el usuario `app` debe ser dueño de la base (`ALTER DATABASE capacitador OWNER TO app;`, ejecutado una vez como `postgres`). Las migraciones deben ser compatibles hacia atrás, porque corren antes de que la nueva versión reciba tráfico.

## Checklist

- [ ] Proyecto GCP decidido y facturación vinculada
- [ ] APIs habilitadas
- [ ] Artifact Registry creado
- [ ] Cloud SQL creada, base y usuario
- [ ] Secreto `DATABASE_URL`
- [ ] Firebase Auth habilitado
- [ ] Bucket de medios
- [x] Permisos de cuentas de servicio
- [x] Trigger de Cloud Build (`deploy-main`, con la cuenta de Compute)
- [ ] Mapeo de dominio y DNS (opcional)
- [x] Estrategia de migraciones (paso `migrate` en `cloudbuild.yaml`)
