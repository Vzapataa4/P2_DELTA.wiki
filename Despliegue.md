## Despliegue de la Aplicación

La Amassadera Inteligente está desplegada en dos nubes públicas gratuitas:

| Parte | Nube | Link |
|---|---|---|
| Aplicación (frontend React) | **Vercel** | **https://la-amassadera.vercel.app** |
| API (backend FastAPI) | **Render** (web service) | https://amassadera-api.onrender.com (documentación interactiva en `/docs`) |
| Base de datos | **Render** (PostgreSQL) | Privada, solo la usa el backend |

El link también está en el `README.md` del repositorio.

## 1. Arquitectura del despliegue

```
Navegador (Mauricio / producción)
        │  HTTPS
        ▼
Vercel ── sirve el frontend compilado (HTML, JS, CSS y el manual en PDF)
        │  HTTPS + token JWT  (VITE_API_URL)
        ▼
Render: amassadera-api ── FastAPI + uvicorn
        │  DATABASE_URL (red interna de Render)
        ▼
Render: amassadera-db ── PostgreSQL
```

**Tipo de despliegue: automático (continuo).** Render y Vercel están conectados al repositorio de GitHub. Cada merge a `main` dispara un despliegue nuevo en los dos. Y como `main` está protegida (Sprint 2), un cambio solo llega a `main` si pasó por Pull Request y el pipeline de CI (ruff, 53 pruebas de backend con cobertura mínima del 85 %, oxlint, build y 3 pruebas E2E). Es decir, **a producción solo llega código probado**.

## 2. Archivos de configuración en el repositorio

| Archivo | Para qué sirve |
|---|---|
| `render.yaml` | *Blueprint* de Render: define el backend y la base de datos como código (infraestructura como código). Cualquiera del equipo puede recrear el ambiente completo con un clic. |
| `frontend/vercel.json` | Le dice a Vercel que todas las rutas (`/inventario`, `/facturas/3`...) las resuelve React. Sin esto, recargar la página daba error 404. |
| `backend/requirements.txt` | Versiones fijas de cada librería (riesgo R9). Incluye `psycopg2-binary` para PostgreSQL. |
| `backend/app/database.py` | Usa SQLite en local y PostgreSQL en producción, según `DATABASE_URL`. Corrige el prefijo `postgres://` y revisa la conexión antes de usarla (`pool_pre_ping`). |
| `backend/app/main.py` | CORS: en producción solo acepta peticiones del dominio del frontend (`ALLOWED_ORIGINS`). |

## 3. Variables de entorno

Ningún secreto está en el código ni en el repositorio. Todos van como variables de entorno en el panel de cada nube.

| Variable | Dónde | Valor | Notas |
|---|---|---|---|
| `DATABASE_URL` | Render | Automático (lo conecta el Blueprint) | Cadena de conexión de PostgreSQL. |
| `SECRET_KEY` | Render | Automático (`generateValue`) | Firma los tokens JWT. Render genera una clave larga y aleatoria. |
| `ALLOWED_ORIGINS` | Render | `https://la-amassadera.vercel.app` | Sin `/` al final. Varias separadas por coma. |
| `ANTHROPIC_API_KEY` | Render | Se deja **vacía** | Por decisión del cliente (Review del 9/11/2026) las facturas se registran solo a mano. Sin esta key la app funciona completa: las recomendaciones e ideas de marketing se calculan con las reglas del sistema. |
| `SEED_ADMIN_PASSWORD` / `SEED_EMPLEADO_PASSWORD` | Render | Contraseñas iniciales | Opcionales. Si no se ponen, quedan las de demostración del README. |
| `PYTHON_VERSION` | Render | `3.11.9` | Igual a la del CI. |
| `VITE_LECTURA_FACTURAS` | Vercel | Se deja **vacía** | Mantiene escondido el recuadro "Subir foto de factura". Solo se pondría `ia` si algún día se activa la lectura con IA. |
| `VITE_API_URL` | Vercel | `https://amassadera-api.onrender.com` | Sin `/` al final. Se "hornea" en el build: si cambia, hay que redesplegar el frontend. |

## 4. Paso a paso

### 4.1 Backend y base de datos en Render

1. Entrar a [render.com](https://render.com) con la cuenta de GitHub.
2. **New → Blueprint** → elegir el repositorio `Vzapataa4/P2_DELTA` → rama `main`.
3. Render lee `render.yaml` y muestra lo que va a crear: el web service `amassadera-api` y la base `amassadera-db`. Pide los valores marcados como `sync: false`:
   - `ALLOWED_ORIGINS`: por ahora dejarlo vacío (se llena en el paso 4.3).
   - `ANTHROPIC_API_KEY`: dejarla vacía (las facturas se registran a mano, por decisión del cliente).
   - `SEED_ADMIN_PASSWORD` y `SEED_EMPLEADO_PASSWORD`: las contraseñas que se le van a dar a Mauricio y al personal.
4. **Apply**. Render crea la base, instala dependencias (`pip install -r requirements.txt`) y arranca con:
   `python -c "from app.seed import run; run()" && uvicorn app.main:app --host 0.0.0.0 --port $PORT`
   El *seed* solo crea los usuarios, insumos y recetas iniciales si la base está vacía; en los siguientes despliegues no toca nada.
5. Verificar: abrir `https://<servicio>.onrender.com/api/health` → debe responder `{"status":"ok"}`. Render también lo revisa solo (`healthCheckPath`) y **no pasa el tráfico a una versión nueva hasta que ese chequeo responda**.

### 4.2 Frontend en Vercel

1. Entrar a [vercel.com](https://vercel.com) con GitHub → **Add New → Project** → importar `P2_DELTA`.
2. **Root Directory:** `frontend`. Vercel detecta Vite solo (build `npm run build`, carpeta `dist`).
3. En **Environment Variables** agregar `VITE_API_URL` = la URL de Render del paso 4.1.
4. **Deploy**. Vercel entrega la URL pública: `https://la-amassadera.vercel.app`.

### 4.3 Conectar los dos (CORS)

1. En Render → `amassadera-api` → **Environment** → **Edit** → agregar (o editar) `ALLOWED_ORIGINS` = `https://la-amassadera.vercel.app`.
2. **Save Changes** (Render redespliega solo).
3. Entrar a https://la-amassadera.vercel.app e iniciar sesión. Si el login funciona, frontend, backend y base de datos están conectados.

### 4.4 (Opcional) Datos de demostración para la sustentación

En Render → `amassadera-api` → **Shell**: `python -m app.demo_data`. Agrega compras y ventas ficticias de 60 días (solo si la base no tiene ventas). El Shell de Render solo está disponible en planes pagos; en el plan gratuito, los datos de prueba se registran desde la misma app. **No hacerlo en la base que vaya a usar Mauricio con datos reales.**

## 5. Verificación después de cada despliegue

| Prueba | Resultado esperado |
|---|---|
| `GET /api/health` | `{"status":"ok"}` |
| Abrir la URL de Vercel en el celular y en el computador | Carga la pantalla de inicio de sesión |
| Iniciar sesión como administrador | Llega al Panel principal |
| Recargar la página estando en `/inventario` | Sigue en Inventario (no da 404) |
| Iniciar sesión como empleado e ir a `/ventas` | Lo devuelve a Inventario |
| Menú → Manual de usuario | Abre el PDF |

## 6. ¿Por qué el proceso es mantenible, escalable y resiliente?

- **Mantenible:** toda la configuración está versionada (`render.yaml`, `vercel.json`). Un integrante nuevo no tiene que acordarse de clics: el Blueprint recrea todo.
- **Sin pasos manuales en cada versión:** merge a `main` → CI → despliegue automático en las dos nubes.
- **Solo código probado:** la rama `main` exige Pull Request y CI en verde.
- **Sin caídas al desplegar:** Render espera a que la versión nueva responda `/api/health` antes de pasarle tráfico; si falla, sigue sirviendo la anterior.
- **Vuelta atrás rápida (rollback):** en Render, **Events → Rollback** a un despliegue anterior. En Vercel, **Deployments → Instant Rollback**.
- **Escalable:** el backend no guarda estado en memoria (la sesión va en el token JWT), así que se puede subir a un plan con más instancias sin cambiar código. Frontend y backend escalan por separado, y la base de datos se cambia solo con `DATABASE_URL`.
- **Seguro:** HTTPS en las dos nubes, secretos solo en variables de entorno, `SECRET_KEY` aleatoria, CORS restringido al dominio del frontend, contraseñas con hash bcrypt y roles validados en el backend.

## 7. Limitaciones del plan gratuito (y qué hacer)

Según la documentación de Render ([Deploy for Free](https://render.com/docs/free)):

| Limitación | Efecto | Plan |
|---|---|---|
| El web service se apaga tras **15 minutos** sin uso | La primera entrada tarda alrededor de **1 minuto** | Está explicado en el manual. Para uso diario, pasar a un plan pago de Render. |
| La base PostgreSQL gratuita **vence a los 30 días** (14 días de gracia y luego se borra) | Se pierden los datos si no se actualiza | Antes del vencimiento: pasar la base a un plan pago, o mover la base a otro PostgreSQL y cambiar solo `DATABASE_URL`. Hacer un respaldo con `pg_dump` desde el Shell (riesgo R2). |
| 750 horas de instancia al mes por cuenta | Alcanza para un servicio encendido todo el mes | Ninguno por ahora. |

Estos costos ya están contemplados en el Presupuesto de la Operación del Caso de Negocio (hosting y base de datos: $120.000/mes en el escenario de producción estable).

## 8. Problemas comunes

| Síntoma | Causa probable | Solución |
|---|---|---|
| "No se pudo conectar con el servidor" en el login | `VITE_API_URL` mal escrita, o el backend despertando | Revisar la variable en Vercel y redesplegar; esperar un minuto. |
| Error de CORS en la consola del navegador | `ALLOWED_ORIGINS` no coincide exactamente con la URL de Vercel | Copiar la URL sin `/` final y guardar. |
| 404 al recargar una página | Falta `vercel.json` | Confirmar que existe `frontend/vercel.json` y que el Root Directory es `frontend`. |
| El build de Render falla instalando librerías | Versión de Python distinta | Confirmar `PYTHON_VERSION=3.11.9`. |