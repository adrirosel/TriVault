# TriVault — Estado actual

> Fotografía del proyecto a **4 de diciembre de 2026** (rama `main`).
> Siguientes pasos: [hoja-de-ruta.md](hoja-de-ruta.md) · Visión y reglas de trabajo: [CONTEXT.md](../CONTEXT.md) · Especificación original: [especificacion-tecnica.md](especificacion-tecnica.md)

## 1. Resumen

TriVault es una aplicación personal de finanzas con tres "cubos" de dinero (diario, emergencia e inversión), control de ingresos y gastos, seguimiento de fondos indexados y medición del impacto de la inflación.

| Bloque | Estado | Dónde |
|---|---|---|
| Fase 1 — Núcleo: auth JWT, cuentas, categorías, movimientos y transferencias atómicas, CI | ✅ Cerrada | PR #1 |
| PWA — app instalable en el móvil con lectura sin conexión | ✅ Hecha | PR #2 |
| Fase 2 — Fondos indexados, analítica y dashboard | ✅ Hecha | PR #3 |
| Fase 3 — Importación de extractos, webhook móvil, bot de Telegram | ⏳ Pendiente | [Hoja de ruta](hoja-de-ruta.md) |
| Fase 4 — Producción en Supabase + Vercel | ⏳ Pendiente | [Hoja de ruta](hoja-de-ruta.md) |

---

## 2. Arquitectura

```text
trivault/
├── backend/                 FastAPI + SQLAlchemy 2 + Alembic (Python 3.11)
│   ├── app/
│   │   ├── main.py          create_app(): CORS + routers bajo /api/v1
│   │   ├── core/            config (pydantic-settings), database (engine), security (bcrypt + JWT)
│   │   ├── api/deps.py      get_db, get_current_user (Bearer JWT → usuario en BD)
│   │   ├── api/routes/      auth, accounts, categories, transactions, funds, analytics
│   │   ├── services/        lógica de negocio (una función por caso de uso)
│   │   ├── schemas/         Pydantic v2 de entrada/salida
│   │   └── models/          ORM (6 tablas)
│   ├── alembic/versions/    migraciones
│   └── tests/               pytest contra MySQL real
├── frontend/                React 18 + Vite + TypeScript + Tailwind v4, PWA (vite-plugin-pwa)
├── docker-compose.yml       MySQL 8 local (puerto 3307)
└── .github/workflows/ci.yml CI: ruff, Alembic, pytest, build del frontend
```

### Recorrido de una petición

```text
HTTP → router (app/api/routes/*.py)
     → Depends(get_current_user)   valida firma, caducidad y type=access del JWT; carga el usuario
     → schema Pydantic             valida tipos, Decimal, reglas de forma (422 si falla)
     → service (app/services/*.py) filtra SIEMPRE por user_id
        └─ escrituras de dinero → unit_of_work() + lock_accounts()   (app/services/_uow.py)
     → schema de salida            fechas en UTC con offset (app/schemas/types.py → UtcDatetime)
```

Piezas reutilizables que debe usar cualquier funcionalidad nueva:

| Pieza | Archivo | Para qué |
|---|---|---|
| `unit_of_work(db)` | `backend/app/services/_uow.py` | Un único `commit`; `rollback` explícito ante cualquier excepción |
| `lock_accounts(db, ids, user_id)` | `backend/app/services/_uow.py` | `SELECT … FOR UPDATE` de varias cuentas en orden de id (evita deadlocks); 404 si alguna es ajena |
| `_apply_effect(...)` | `backend/app/services/transaction_service.py` | Aplica (+1) o revierte (−1) el efecto de un movimiento en los saldos |
| `validate_transaction_shape(...)` | `backend/app/schemas/transaction.py` | Reglas tipo ↔ categoría ↔ cuenta destino, compartidas entre alta y edición |
| `replay_contributions(...)` | `backend/app/services/fund_service.py` | Reconstruye una posición de fondo desde sus operaciones (coste medio) |
| `UtcDatetime` | `backend/app/schemas/types.py` | Normaliza fechas a UTC con zona (MySQL `DATETIME` no guarda zona) |

---

## 3. Modelo de datos

Migraciones: `9554e14f4961_initial_schema` → `3f1c2a7b9d10_fund_contributions_affects_cash` (head).
Todas las tablas de negocio llevan `user_id` (FK a `users`, `ON DELETE CASCADE`). Importes en `Numeric(12,2)`, participaciones y valor liquidativo en `Numeric(12,4)`. Los enums se guardan como VARCHAR + CHECK (`native_enum=False`) por portabilidad MySQL ↔ PostgreSQL.

| Tabla | Columnas principales | Restricciones |
|---|---|---|
| `users` | `email` (único, normalizado), `password_hash` (bcrypt), `annual_inflation_rate` (5,2; por defecto 2.50), `telegram_chat_id` (reservado Fase 3) | — |
| `accounts` | `name`, `bucket_type` (`daily`/`emergency`/`investment`), `current_balance`, `currency` (solo `EUR`) | El cliente nunca escribe `current_balance` tras crearla |
| `categories` | `name`, `type` (`income`/`expense`), `is_fixed` | Única por `(user_id, name, type)` |
| `transactions` | `account_id`, `destination_account_id?`, `category_id?`, `amount`, `type` (`income`/`expense`/`transfer`), `description?`, `transaction_date` (UTC), `import_hash?` (reservado Fase 3) | `amount > 0`; FKs `RESTRICT` |
| `fund_positions` | `account_id` (cuenta `investment`), `isin`, `fund_name`, `shares`, `total_invested`, `current_nav`, `last_updated` | Única por `(user_id, account_id, isin)` |
| `fund_contributions` | `fund_position_id`, `operation_date`, `order_type` (`buy`/`sell`), `shares`, `purchase_nav`, `gross_amount`, `fee`, `notes?`, `affects_cash` | `shares > 0`, `purchase_nav > 0`, `gross_amount > 0`, `fee >= 0` |

---

## 4. Reglas de negocio vigentes

**Seguridad y aislamiento**
- Cada consulta filtra por el `user_id` del token. Un recurso ajeno o inexistente responde **404** (nunca 403), para no revelar que existe.
- Login sin enumeración de usuarios: mismo 401 y mismo coste de bcrypt exista o no el email.
- CORS con orígenes explícitos; `*` está prohibido en producción. `SECRET_KEY` de ≥ 32 caracteres.

**Dinero**
- Nunca se usa `float` en el backend: `Decimal` en Python y `Numeric` en SQL.
- Solo se admite **EUR**: no se crean cuentas en otra divisa y se rechazan las transferencias entre divisas distintas.
- Una **transferencia** se guarda en una sola fila con `destination_account_id`; descuenta del origen y abona al destino en la misma transacción.
- La **categoría** de un movimiento tiene que ser del mismo tipo que el movimiento (ingreso ↔ ingreso, gasto ↔ gasto).
- **Editar un movimiento** (`PATCH`) permite cambiar cualquier campo: se revierte el efecto antiguo y se aplica el nuevo en un solo `commit`.
- Toda escritura que toca saldos bloquea las cuentas implicadas en orden de id y hace un único `commit`. Hay un test que fuerza un fallo a mitad de operación y comprueba el rollback.

**Fechas**
- Se guardan en UTC y se devuelven con offset (`…Z`).
- La analítica agrupa por mes en la zona IANA del cliente (`tz`, por defecto `Europe/Madrid`).

**Inversión**
- La cuenta `investment` es el **efectivo del bróker**:
  - Una compra descuenta `bruto + comisión` y una venta abona `bruto − comisión`.
  - Sin efectivo suficiente la compra se rechaza (422).
- `affects_cash = false` registra **posiciones históricas** (anteriores a usar TriVault) sin mover efectivo.
- `shares` y `total_invested` de una posición **se recalculan siempre** reproduciendo todas sus operaciones en orden de fecha (coste medio). Consecuencias:
  - Las operaciones con fecha pasada y los borrados son exactos.
  - No se puede vender más de lo que se tenía en esa fecha.
  - No se puede borrar una compra que deje sin cubrir una venta posterior.
- El valor liquidativo (NAV) se actualiza **a mano**. Si la posición aún no tiene NAV, toma el de la primera operación.
- El ISIN se valida con su dígito de control (ISO 6166).

**Analítica**
- Flujo de caja y tasa de ahorro excluyen las transferencias. La tasa es `(ingresos − gastos) / ingresos × 100`, o `null` sin ingresos.
- Erosión por inflación = saldo de `daily` + `emergency` × IPC anual del usuario (y su equivalente mensual).
- Rentabilidad real de un fondo:
  - Coste ajustado = Σ coste de cada compra × `(1 + IPC)^(años desde la compra)`; las ventas lo reducen por coste medio.
  - Rentabilidad real = (valor de mercado − coste ajustado) / coste ajustado.
  - "Bate al IPC" si el valor de mercado supera el coste ajustado.

---

## 5. Referencia de la API

Base: `/api/v1`. Documentación interactiva: `/api/v1/docs`. Todas las rutas salvo `register`, `login` y `health` requieren `Authorization: Bearer <token>`. Respuestas comunes a todas las rutas protegidas: **401** sin token o con token inválido, **422** si falla la validación.

### Auth — `app/api/routes/auth.py`
| Método | Ruta | Éxito | Errores | Notas |
|---|---|---|---|---|
| POST | `/auth/register` | 201 | 409 email ya registrado | Contraseña de 8+ caracteres y ≤ 72 bytes |
| POST | `/auth/login` | 200 `{access_token}` | 401 | JWT HS256, 60 min, sin refresh |
| GET | `/auth/me` | 200 | — | |
| PATCH | `/auth/me` | 200 | — | Solo `annual_inflation_rate` (0–100) |

### Cuentas — `app/api/routes/accounts.py`
| Método | Ruta | Éxito | Errores | Notas |
|---|---|---|---|---|
| GET | `/accounts` | 200 | — | |
| POST | `/accounts` | 201 | — | `initial_balance ≥ 0`, solo `EUR` |
| GET | `/accounts/{id}` | 200 | 404 | |
| PATCH | `/accounts/{id}` | 200 | 404 | Solo `name` y `bucket_type` |
| DELETE | `/accounts/{id}` | 204 | 404, 409 si tiene movimientos o fondos | |

### Categorías — `app/api/routes/categories.py`
| Método | Ruta | Éxito | Errores | Notas |
|---|---|---|---|---|
| GET | `/categories` | 200 | — | |
| POST | `/categories` | 201 | 409 duplicada | |
| GET | `/categories/{id}` | 200 | 404 | |
| PATCH | `/categories/{id}` | 200 | 404, 409 | `name`, `is_fixed` |
| DELETE | `/categories/{id}` | 204 | 404, 409 si tiene movimientos | |

### Movimientos — `app/api/routes/transactions.py`
| Método | Ruta | Éxito | Errores | Notas |
|---|---|---|---|---|
| GET | `/transactions` | 200 | — | Filtros: `account_id` (origen o destino), `date_from` (incl.), `date_to` (excl.), `type`, `category_id`, `limit` (≤ 500), `offset` |
| POST | `/transactions` | 201 | 404 cuenta/categoría ajena, 422 reglas | |
| GET | `/transactions/{id}` | 200 | 404 | |
| PATCH | `/transactions/{id}` | 200 | 404, 422 | Edición completa; `null` borra categoría/destino |
| DELETE | `/transactions/{id}` | 204 | 404 | Revierte saldos |

### Fondos — `app/api/routes/funds.py`
| Método | Ruta | Éxito | Errores | Notas |
|---|---|---|---|---|
| GET | `/funds` | 200 | — | Incluye `market_value` calculado |
| POST | `/funds` | 201 | 404 cuenta ajena, 422 cuenta no `investment` / ISIN inválido, 409 duplicado | |
| GET | `/funds/{id}` | 200 | 404 | |
| PATCH | `/funds/{id}` | 200 | 404, 422 | Solo `fund_name` y `current_nav` |
| DELETE | `/funds/{id}` | 204 | 404, 409 si tiene operaciones | |
| GET | `/funds/{id}/contributions` | 200 | 404 | Más recientes primero |
| POST | `/funds/{id}/contributions` | 201 | 404, 422 venta > participaciones / sin efectivo / comisión > bruto en venta | Fecha no futura |
| DELETE | `/funds/{id}/contributions/{cid}` | 204 | 404, 422 si deja una venta sin cubrir | Revierte efectivo |

### Analítica — `app/api/routes/analytics.py`
| Método | Ruta | Devuelve |
|---|---|---|
| GET | `/analytics/summary` | Patrimonio neto y, por cubo: total, efectivo, valor de fondos y nº de cuentas |
| GET | `/analytics/cashflow?date_from&date_to&tz&months` | Ingresos, gastos, neto, tasa de ahorro, gasto fijo/variable, desglose por categoría, serie mensual. Las fechas deben llevar zona (422 si no); `months` 1–24 |
| GET | `/analytics/inflation` | IPC, saldo líquido, pérdida anual y mensual |
| GET | `/analytics/funds` | Por posición y total: valor, invertido, plusvalía nominal (€ y %), coste ajustado, inflación acumulada, rentabilidad real, `beats_inflation` |

### Otros
| Método | Ruta | Notas |
|---|---|---|
| GET | `/health` | Sin autenticación |

---

## 6. Calidad

### Tests (47, pytest contra MySQL 8)

| Archivo | Tests | Cubre |
|---|---|---|
| `test_auth.py` | 6 | Health y cabeceras CORS, registro con email normalizado y duplicados, límite de 72 bytes, anti-enumeración, login y `/me`, tokens caducados, manipulados, de otro tipo o de usuario borrado |
| `test_accounts.py` | 5 | Los 3 cubos con Decimal, saldo no editable por PATCH, IDOR, borrado bloqueado con historial, solo EUR |
| `test_categories.py` | 3 | Alta, PATCH e IDOR, borrado bloqueado con movimientos |
| `test_transactions.py` | 15 | Saldos atómicos, transferencias, borrado que revierte, validaciones, IDOR, rollback a mitad de transferencia, tipo de categoría, divisa, edición completa, UTC |
| `test_funds.py` | 11 | ISIN, cuenta `investment`, efectivo del bróker y coste medio, venta excesiva, saldo insuficiente, posición histórica, borrados, IDOR, rollback, orden de reproducción |
| `test_analytics.py` | 7 | Resumen con fondos, cashflow sin transferencias, tasa nula, fechas sin zona y zona inválida, erosión, rentabilidad real a 4 años, filtros de movimientos |

Cada test corre dentro de una transacción que se deshace al terminar (`tests/conftest.py`), usando la base de datos aislada `TEST_DATABASE_URL`. Los helpers compartidos están en `tests/helpers.py`.

### CI — `.github/workflows/ci.yml`
Se ejecuta en cada PR y en cada push a `develop` o `main`:
1. **Backend**: `ruff check`, `alembic upgrade head` + `downgrade base` (prueba de ida y vuelta) y `pytest`, contra un servicio MySQL 8.
2. **Frontend**: `npm ci` y `npm run build` (incluye `tsc --noEmit`).

### Ejecutar en local
```bash
docker compose up -d                                   # MySQL en 127.0.0.1:3307
cd backend
pip install -r requirements.txt -r requirements-dev.txt
alembic upgrade head
ruff check . && pytest
uvicorn app.main:app --reload --port 8000
```
```bash
cd frontend && npm install && npm run dev              # http://127.0.0.1:5173 (proxy /api → :8000)
npm run build && npm run preview                       # para probar el service worker de la PWA
```

---

## 7. Frontend actual (funcional, sin diseño definitivo)

El frontend es un **cliente mínimo** para usar la API; el diseño visual se rehará más adelante.

| Página | Ruta | Consume |
|---|---|---|
| Login / Registro | `/login`, `/register` | `/auth/*` |
| Dashboard | `/` | `/analytics/summary`, `/cashflow`, `/inflation`, `/funds`, `/accounts`, `/transactions?limit=6`, `PATCH /auth/me` |
| Cuentas | `/cuentas` | `/accounts` |
| Categorías | `/categorias` | `/categories` |
| Movimientos | `/transacciones` | `/transactions`, `/accounts`, `/categories` |
| Inversiones | `/inversiones` | `/funds`, `/funds/{id}/contributions`, `/analytics/funds`, `/accounts` |

- **Cliente HTTP** (`src/api/client.ts`): añade el JWT guardado en `localStorage` a cada petición; ante un 401 cierra la sesión, salvo en `/auth/login` y `/auth/register`.
- **PWA** (`vite.config.ts`, `src/pwa/`):
  - Manifest e iconos.
  - Service worker con precache de la app y `NetworkFirst` para los `GET /api/v1/*` en la caché `trivault-api-get`; esa caché se borra al cerrar sesión.
  - Aviso de actualización.
  - Banner "Sin conexión"; los botones con `requiresNetwork` se deshabilitan sin red.
- **Gráficos**: Recharts y componentes propios en `src/components/charts/`.
- **Layout**: barra lateral en escritorio y barra inferior en móvil (`src/components/layout/`).

---

## 8. Limitaciones conocidas

| Limitación | Impacto | Se resuelve en |
|---|---|---|
| Sin límite de intentos en login | Fuerza bruta posible | [Hoja de ruta 0.1](hoja-de-ruta.md#01-rate-limit-en-autenticación) |
| El saldo inicial no es un movimiento | El saldo no se puede reconstruir desde el historial | [0.2](hoja-de-ruta.md#02-saldo-inicial-como-movimiento) / [0.3](hoja-de-ruta.md#03-reconciliación-de-saldos) |
| `GET /transactions` no devuelve el total | No se puede paginar de forma completa | [0.4](hoja-de-ruta.md#04-paginación-con-total) |
| JWT de 60 min sin refresh, sin cambio de contraseña | Sesiones cortas; no hay recuperación | [0.5](hoja-de-ruta.md#05-gestión-de-sesión-y-contraseña) |
| No se puede borrar la cuenta de usuario | Requisito RGPD | [0.6](hoja-de-ruta.md#06-borrado-de-la-cuenta-de-usuario) |
| Sin importación de extractos, webhook ni Telegram | Todo se registra a mano | [Fase 3](hoja-de-ruta.md#bloque-1--fase-3-importación-de-extractos) |
| Solo probado en MySQL; sin despliegue | No hay producción | [Fase 4](hoja-de-ruta.md#bloque-4--fase-4-producción-supabase--vercel) |
| Bundle del frontend de ~740 KB (Recharts) | Primera carga más lenta | Rediseño del frontend |
