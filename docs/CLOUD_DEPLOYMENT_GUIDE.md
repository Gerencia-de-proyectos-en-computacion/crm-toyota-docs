# Guía Oficial de Despliegue en la Nube (`S/ 0.00` — Ruta B sin Azure)

## ¿Por qué NO Netlify para el Backend Java / ML Python?
**Netlify** y **Vercel** son plataformas CDN + Serverless para Frontends y funciones efímeras Node/Go; **no alojan contenedores Docker persistentes de Java 21 (Spring Boot) ni procesos FastAPI con modelos `.joblib` cargados en memoria**.
Por ello la topología productiva ideal y 100% gratuita es:

## Topología Dual en Producción (Aislamiento Completo por Rama)

El ecosistema opera con **dos entornos cloud completamente aislados** (bases de datos, backends y frontends separados), compartiendo únicamente el microservicio stateless `ml-service` (`RandomForestRegressor`):

### 1. Entorno Single-Tenant (`main` — Estabilidad Mostrador)

| Capa | Servicio Cloud (`S/ 0.00`) | URL / Identificador en Producción | Estado |
| :--- | :--- | :--- | :--- |
| **Base de Datos PostgreSQL 17** | **Supabase** (`us-west-2`, Supavisor `aws-1-us-west-2.pooler.supabase.com:5432`) | Proyecto `cowbnhbvctewgznicrde` (rol `crm_main_app`) | **ACTIVO (`V1`–`V7` + RLS)** |
| **Frontend Web (`Vue 3`)** | **Vercel** (`crm-toyota-frontend`) | `https://crm-toyota-frontend.vercel.app` | **EN PRODUCCIÓN (`200 OK` + CORS OK)** |
| **Backend (`Spring Boot 3.4`)** | **Railway Docker** *(respaldo gratuito en Render)* | Proyecto `crm-toyota-single-tenant` / `https://crm-toyota-backend-main-production.up.railway.app` | **EN PRODUCCIÓN (`UP`, sin cold start)** |
| **Microservicio ML (`FastAPI`)** | **Render.com Free Docker** | `https://crm-toyota-ml.onrender.com` | **EN PRODUCCIÓN (`v0.2.0`)** |

### 2. Entorno Multi-Tenant SaaS (`feat/multi-tenant` — `SUPER_ADMIN` + Suscripciones)

| Capa | Servicio Cloud | URL / Identificador en Producción | Estado |
| :--- | :--- | :--- | :--- |
| **Base de Datos PostgreSQL 17** | **Supabase** (`us-east-1`, Supavisor `aws-2-us-east-1.pooler.supabase.com:5432`) | Proyecto `crm-toyota-multitenant` (`emolsbaanofemgxqqvvl`, rol `crm_mt_app`) | **ACTIVO (`V1`–`V8` + RLS en 16 tablas)** |
| **Frontend Web (`Vue 3`)** | **Vercel** (`crm-toyota-frontend-mt`) | `https://crm-toyota-frontend-mt.vercel.app` | **EN PRODUCCIÓN (`200 OK` + CORS OK)** |
| **Backend (`Spring Boot 3.4`)** | **Railway Docker (`iad`)** | Proyecto `crm-toyota-multitenant` / `https://crm-toyota-backend-mt-production.up.railway.app` | **EN PRODUCCIÓN (`UP`)** |
| **Microservicio ML (`FastAPI`)** | **Render.com Free Docker** *(compartido stateless)* | `https://crm-toyota-ml.onrender.com` | **EN PRODUCCIÓN (`v0.2.0`)** |

**Credenciales seed de verificación (Multi-Tenant `feat/multi-tenant`):**
- **Soporte TI (`SUPER_ADMIN`, `tenant_id = NULL`):** `superadmin` / `SuperAdmin2026!` ➔ Consola `/plataforma/talleres` (`/api/v1/platform/tenants`).
- **Admin Taller 1 (`Surquillo Motors SAC`, plan `PRO`):** `admin` / `Toyota2026!` (bloqueado con `HTTP 403` si intenta consultar `/api/v1/platform/tenants`).
- **Recepción / Almacén Taller 1:** `recepcion` / `Toyota2026!` y `almacen` / `Toyota2026!`.

> **Nota operativa Render Free Tier (Cold Start):** Tras 15 minutos sin tráfico, los contenedores gratuitos en Render entran en reposo y demoran ~30–50 segundos en despertar ante la primera petición (`503 OUT_OF_SERVICE` transitorio mientras Spring Boot inicializa Hikari/Flyway). Antes de una entrevista con taller o defensa oral, abrir `https://crm-toyota-backend.onrender.com/actuator/health` y `https://crm-toyota-ml.onrender.com/health` 1 minuto antes. En Railway (`feat/multi-tenant`) el arranque fue de ~21s y permanece caliente sin cold start.

---

## Paso 1: Obtener la Cadena JDBC Pooler de tu Supabase (`1 minuto`)
1. Entra a tu panel de Supabase del proyecto `InjustShin's Project` (`cowbnhbvctewgznicrde`) ➔ botón superior **Connect** ➔ pestaña **JDBC** ➔ modo **Session Pooler (IPv4 compatible, puerto `5432`)** o **Transaction Pooler (puerto `6543` agregando `?prepareThreshold=0`)**:
   - `DATABASE_URL`: `jdbc:postgresql://aws-0-us-west-2.pooler.supabase.com:6543/postgres?prepareThreshold=0&sslmode=require` *(verifica el host exacto que muestra tu modal Connect en Supabase)*
   - `DATABASE_USERNAME`: `postgres.cowbnhbvctewgznicrde`
   - `DATABASE_PASSWORD`: *(la contraseña que definiste al crear tu proyecto Supabase)*

---

## Paso 2: Desplegar `crm-toyota-ml` y `crm-toyota-backend` (Elige Opción A o B — 3 minutos)

### Opción A (Recomendada por potencia — 16 GB RAM gratis, sin tarjeta): Hugging Face Spaces Docker
1. Crea cuenta gratis en `https://huggingface.co` ➔ **New Space**:
   - **Space 1 (`crm-toyota-ml`):** Elige **Docker (Blank)** ➔ Público ➔ Sube o sincroniza el repo `Gerencia-de-proyectos-en-computacion/crm-toyota-ml`. En *Settings > Variables and secrets*, agrega secret `ML_INTERNAL_API_KEY = crm-toyota-internal-ml-key-2026`. Tu URL pública será `https://<tu-usuario>-crm-toyota-ml.hf.space`.
   - **Space 2 (`crm-toyota-backend`):** Elige **Docker (Blank)** ➔ Público ➔ Sincroniza `Gerencia-de-proyectos-en-computacion/crm-toyota-backend`. En *Settings > Variables and secrets*, agrega:
     - `DATABASE_URL` = *(tu cadena JDBC Pooler del Paso 1)*
     - `DATABASE_USERNAME` = `postgres.cowbnhbvctewgznicrde`
     - `DATABASE_PASSWORD` = *(tu clave de BD Supabase)*
     - `ML_MODE` = `http`
     - `ML_SERVICE_URL` = `https://<tu-usuario>-crm-toyota-ml.hf.space`
     - `ML_INTERNAL_API_KEY` = `crm-toyota-internal-ml-key-2026`
     - `CORS_ALLOWED_ORIGINS` = `https://*.vercel.app,http://localhost:5173`

### Opción B (Conexión directa en 2 clics con tu Organización GitHub): Render.com Free Docker
1. Entra en `https://dashboard.render.com` con tu cuenta GitHub (`InjustShin`).
2. Clic en **New + ➔ Blueprint** (o **Web Service**):
   - Conecta `Gerencia-de-proyectos-en-computacion/crm-toyota-ml` (detecta automáticamente `render.yaml` y `Dockerfile`). Copia su URL `https://crm-toyota-ml-xxxx.onrender.com`.
   - Conecta `Gerencia-de-proyectos-en-computacion/crm-toyota-backend` y pega `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` y `ML_SERVICE_URL`.

---

## Paso 3: Conectar la URL del Backend en Vercel (`30 segundos`)
Una vez tengas la URL HTTPS de `crm-toyota-backend` (ej. `https://...-crm-toyota-backend.hf.space` o `https://crm-toyota-backend.onrender.com`), ejecuta en PowerShell dentro de `crm-toyota\frontend-web`:

```powershell
vercel env add VITE_API_BASE_URL production
# Pega la URL HTTPS de tu backend (sin barra final)
vercel --prod
```
¡Y tu URL de Vercel queda 100% conectada en vivo a Backend + ML + Supabase!
