# TriVault — Hoja de ruta

> Siguientes pasos a partir del [estado actual](estado-actual.md) (4 de diciembre de 2026).
> Orden: **Bloque 0 (deuda técnica) → Fase 3 → Fase 4**.

## Principios

1. **Backend primero.** Cada hito se cierra con su endpoint, servicio, migración (si la hay), tests y criterio de aceptación. Lo valida la API (Swagger en `/api/v1/docs` o tests), no la interfaz.
2. **Frontend mínimo.** La interfaz de cada hito se limita a lo imprescindible para usarlo: un formulario y una lista, reutilizando `Layout`, `Input`, `Select` y `Button` de `frontend/src/components/`. Nada de trabajo visual: el diseño se rehará más adelante. Toda acción que escriba lleva `requiresNetwork`.
3. **Mismas reglas que hoy** (ver [estado-actual.md §4](estado-actual.md#4-reglas-de-negocio-vigentes)):
   - Filtrar siempre por `user_id` y responder 404 en recursos ajenos.
   - Usar `Decimal` para todo importe.
   - Escrituras de saldos con `unit_of_work` + `lock_accounts` (`backend/app/services/_uow.py`).
   - Fechas con `UtcDatetime`.
   - Cada migración debe pasar el round-trip de Alembic del CI.
4. **Una rama y una PR por hito** (`feat/...`, `fix/...`), Conventional Commits y el CI en verde antes de fusionar. Al terminar cada bloque, ejecutar la skill `phase-gate-review`.

Estados: `PENDIENTE` · `EN CURSO` · `HECHO`.

---

## Bloque 0 — Deuda técnica

Huecos del backend actual que conviene cerrar antes de abrir la Fase 3, porque la importación masiva y el webhook dependen de ellos.

### 0.1 Rate-limit en autenticación
`PENDIENTE` · Prioridad alta
- **Backend**:
  - Limitar `/auth/login` y `/auth/register` por IP + email (p. ej. 5 intentos / 15 min), con un servicio `services/rate_limit.py`.
  - Almacenamiento: tabla `auth_attempts` (`key`, `window_start`, `count`). Funciona igual en MySQL y en Supabase sin añadir Redis.
  - Respuesta **429** con cabecera `Retry-After`.
- **Tests**: el 6.º intento devuelve 429; al pasar la ventana se vuelve a permitir; un login correcto no cuenta como fallo.
- **Frontend mínimo**: mostrar el mensaje del 429 (`apiErrorMessage` ya lo hace).
- **Aceptación**: no es posible probar más de N contraseñas por ventana.

### 0.2 Saldo inicial como movimiento
`PENDIENTE` · Prioridad alta (requisito de 0.3)
- **Backend**:
  - Al crear una cuenta con `initial_balance > 0`, registrar un movimiento de apertura en vez de escribir el saldo directamente.
  - Opción recomendada: nuevo valor `opening` en `TransactionType`, sin categoría. Lo excluyen el flujo de caja y la tasa de ahorro, igual que las transferencias.
  - Migración de datos: crear el movimiento de apertura de cada cuenta existente con `saldo actual − efecto neto de sus movimientos y aportaciones`.
- **Tests**: crear una cuenta con 1.000 € genera un `opening`; el cashflow no lo cuenta; borrarlo revierte el saldo.
- **Aceptación**: para toda cuenta, saldo = Σ efectos de su historial.

### 0.3 Reconciliación de saldos
`PENDIENTE`
- **Backend**:
  - `GET /accounts/{id}/reconcile` → `{stored_balance, computed_balance, difference}`. El saldo calculado reutiliza `_apply_effect` y `cash_effect` (`fund_service.py`).
  - Test de invariante que, tras cada escenario de los tests existentes, compruebe `difference == 0`.
- **Frontend mínimo**: ninguno (se usa desde Swagger).
- **Aceptación**: la reconciliación da 0 en todas las cuentas de los tests y del entorno local.

### 0.4 Paginación con total
`PENDIENTE`
- **Backend**: `GET /transactions` devuelve la cabecera `X-Total-Count` (sin romper el contrato actual de lista) y la expone en CORS con `expose_headers`.
- **Frontend mínimo**: "Cargar más" en Movimientos (`limit=50` + `offset`).
- **Tests**: el total coincide con los filtros aplicados.

### 0.5 Gestión de sesión y contraseña
`PENDIENTE`
- **Backend**:
  - `PATCH /auth/password` (contraseña actual + nueva). Al cambiarla se invalidan los tokens anteriores: nuevo campo `users.token_version` incluido en el JWT y validado en `get_current_user`.
  - `POST /auth/logout-all` incrementa `token_version`.
  - Valorar un refresh token en cookie `HttpOnly` cuando exista un dominio de producción (Fase 4). Hasta entonces, mantener el access token de 60 min.
- **Tests**: un token antiguo devuelve 401 tras cambiar la contraseña; contraseña actual incorrecta → 401/422.
- **Frontend mínimo**: formulario "Cambiar contraseña" en una página `Ajustes` simple.

### 0.6 Borrado de la cuenta de usuario
`PENDIENTE`
- **Backend**: `DELETE /auth/me` con la contraseña en el cuerpo. El `ON DELETE CASCADE` ya existe en todas las tablas.
- **Tests**: tras el borrado no queda ninguna fila con su `user_id`; contraseña incorrecta → 401.
- **Frontend mínimo**: botón en `Ajustes` que pide confirmación y la contraseña; al terminar, `logout()`, que ya borra la caché de la PWA.

### 0.7 Observabilidad y errores
`PENDIENTE`
- **Backend**:
  - Logging estructurado (JSON) con `request_id`.
  - Handler global de excepciones que devuelva 500 genérico sin trazas al cliente y registre el error.
  - Nunca registrar tokens, contraseñas ni importes junto al email.
- **Tests**: una excepción no controlada devuelve 500 con cuerpo genérico.

---

## Bloque 1 — Fase 3: Importación de extractos

Bancos objetivo: **ImaginBank**, **Revolut** y **MyInvestor**.

### 1.1 Modelo
`PENDIENTE`
- Tabla nueva `import_batches`: `id`, `user_id`, `account_id`, `source` (`imaginbank`/`revolut`/`myinvestor`), `filename`, `rows_total`, `rows_created`, `rows_duplicated`, `rows_rejected`, `created_at`.
- `transactions.import_batch_id` (FK nullable, `ON DELETE SET NULL`).
- `transactions.import_hash`: pasar de único global a único por `(user_id, import_hash)`.
- Tabla `category_rules`: `user_id`, `pattern` (texto, sin distinguir mayúsculas), `category_id`, `priority`.

### 1.2 Huella anti-duplicados
- `import_hash = SHA-256(account_id | fecha ISO | importe normalizado | concepto normalizado | n.º de ocurrencia)`.
- El número de ocurrencia distingue dos cargos idénticos el mismo día. Así, subir dos veces el mismo extracto no duplica nada, pero tampoco se pierden cargos repetidos legítimos.

### 1.3 Parsers por banco
`PENDIENTE` · requiere un **extracto real anonimizado de cada banco** como fixture (`backend/tests/fixtures/`).

Estructura: `backend/app/services/importers/`
- `base.py`: `ParsedRow(date, amount (con signo), description, external_ref?)` e interfaz `parse(content: bytes, filename) -> ParseResult(rows, rejected)`.
- `imaginbank.py`: extracto de CaixaBank/ImaginBank (CSV o XLSX) con fecha, concepto e importe con signo. Leer XLSX con `openpyxl` en modo `data_only` (nunca evaluar fórmulas).
- `revolut.py`: CSV de Revolut.
  - Solo filas con estado `COMPLETED`.
  - Importe neto = importe − comisión.
  - Solo filas en **EUR**: el resto se rechaza indicando el motivo, coherente con "solo EUR".
  - Los movimientos entre bolsillos propios se marcan "revisar" (posible transferencia).
- `myinvestor.py`: movimientos de la cuenta de efectivo. **Opcional, en una segunda iteración**: importar órdenes de compra/venta de fondos como `fund_contributions` mediante `fund_service.add_contribution`.
- Las columnas exactas de cada banco se fijan con el fixture real. El parser falla con un 422 explicativo si el formato no coincide.

### 1.4 Endpoints
`PENDIENTE`

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/imports/preview` | `multipart`: `account_id`, `source`, archivo (≤ 2 MB, `.csv`/`.xlsx`). No escribe nada. Devuelve filas nuevas, duplicadas, rechazadas (con motivo) y la categoría sugerida por `category_rules` |
| POST | `/imports/commit` | Recibe la previsualización confirmada (con categorías ajustadas). Crea los movimientos en **una sola `unit_of_work`** reutilizando las reglas de `transaction_service` y devuelve el lote |
| GET | `/imports` | Historial de lotes |
| DELETE | `/imports/{id}` | Deshace el lote: borra sus movimientos y revierte los saldos de forma atómica |
| CRUD | `/category-rules` | Reglas de categorización automática |

- Movimientos sin categoría reconocible: se exige elegirla en el commit (la regla tipo ↔ categoría se mantiene).
- **Seguridad**: validar tamaño y extensión, rechazar ficheros con macros y no guardar el fichero original (solo el resumen del lote).

### 1.5 Tests y aceptación
- Subir el mismo extracto dos veces → la segunda crea **0** movimientos.
- Una fixture por banco con su resultado esperado.
- IDOR en `account_id` y en lotes ajenos.
- Rollback si falla a mitad del commit.
- Deshacer un lote deja la reconciliación (0.3) en 0.
- **Frontend mínimo**: página "Importar" con cuenta, banco, archivo, tabla de previsualización con un selector de categoría por fila, y botón "Confirmar". Más la lista de lotes con "Deshacer".

---

## Bloque 2 — Fase 3: Registro rápido por webhook (Atajos de iOS / MacroDroid)

### 2.1 Tokens personales
`PENDIENTE`
- Tabla `api_tokens`: `user_id`, `name`, `token_hash` (SHA-256; el token en claro solo se muestra al crearlo), `scopes` (p. ej. `quick-expense`), `default_account_id`, `default_category_id`, `last_used_at`, `revoked_at`.
- Endpoints `POST/GET/DELETE /auth/tokens`.
- Rate-limit por token, reutilizando 0.1.

### 2.2 Endpoint
`PENDIENTE`
- `POST /webhooks/quick-expense` con `Authorization: Bearer <token personal>` y cuerpo `{amount, description?, account_id?, category_id?, transaction_date?}`. Si no se indican, usa la cuenta y la categoría por defecto del token.
- Idempotencia con la cabecera `Idempotency-Key`: guardar la clave y la respuesta durante 24 h para que un atajo que reintente no duplique el gasto.
- Reutiliza `transaction_service.create_transaction`.

### 2.3 Tests y aceptación
- Token revocado → 401; token sin el scope necesario → 403.
- La misma `Idempotency-Key` produce un solo movimiento.
- Una cuenta ajena en el cuerpo → 404.
- **Documentación**: guía `docs/atajo-ios.md` con la configuración del Atajo y de MacroDroid.
- **Frontend mínimo**: lista de tokens con "Crear" (muestra el token una sola vez) y "Revocar".

---

## Bloque 3 — Fase 3: Bot de Telegram

### 3.1 Vinculación
`PENDIENTE`
- `POST /telegram/link-code` genera un código de un solo uso (10 min).
- El usuario envía `/vincular <código>` al bot y se guarda `users.telegram_chat_id` (el campo ya existe).
- `DELETE /telegram/link` desvincula.

### 3.2 Webhook del bot
`PENDIENTE`
- `POST /telegram/webhook`, validado con la cabecera `X-Telegram-Bot-Api-Secret-Token`.
- Comandos:
  - `/gasto 12,50 comida [descripción]`: busca la categoría por nombre y crea el movimiento.
  - `/saldo`: resumen por cubo, reutilizando `analytics_service.summary`.
  - `/mes`: cashflow del mes, reutilizando `analytics_service.cashflow`.
- Cliente `httpx` con timeout y reintentos en `services/telegram_client.py`.

### 3.3 Recordatorio diario
`PENDIENTE`
- `GET /cron/daily-reminder` protegido con `Authorization: Bearer CRON_SECRET` (Vercel Cron).
- Idempotente por día: tabla `reminder_log` o marca de fecha, para que dos ejecuciones no envíen dos mensajes.

### 3.4 Tests y aceptación
- API de Telegram simulada.
- Secreto incorrecto → 401; un chat no vinculado no puede registrar gastos.
- Parseo de importes con coma y con punto.
- Doble ejecución del cron = un solo mensaje.
- **Frontend mínimo**: botón "Vincular Telegram" que muestra el código y el estado de vinculación.

---

## Bloque 4 — Fase 4: Producción (Supabase + Vercel)

### 4.1 Portabilidad a PostgreSQL
`PENDIENTE`
- Añadir `psycopg[binary]` a `requirements.txt`.
- CI con matriz **MySQL 8 + PostgreSQL 16**: ejecutar los mismos tests y el round-trip de Alembic en ambos.
- Revisar `UtcDatetime` y `_naive_utc` con `timestamptz` (Postgres sí guarda la zona) y los CHECKs de los enums.

### 4.2 Despliegue
`PENDIENTE`
- Backend en Vercel:
  - `DB_USE_NULL_POOL=true`.
  - Actualizar `backend/vercel.json`, que usa el formato `builds` antiguo.
  - Ejecutar `alembic upgrade head` como paso de despliegue, no en el arranque de la función.
- Secretos (`DATABASE_URL`, `SECRET_KEY`, `ALLOWED_ORIGINS`, `TELEGRAM_BOT_TOKEN`, `CRON_SECRET`) en Vercel y en GitHub, nunca en el repositorio.
- CD: preview por PR y producción al fusionar en `main`; tag `v0.N.0` al cerrar cada fase.
- `ALLOWED_ORIGINS` restringido al dominio del frontend.

### 4.3 Aceptación
- La app funciona en HTTPS con datos en Supabase.
- La **PWA se instala en un móvil real** (Android e iOS) y lee sin conexión.
- Backup y restauración de Supabase documentados.

---

## Fuera de alcance por ahora

- Multidivisa (hoy solo EUR).
- Actualización automática del valor liquidativo por ISIN.
- Escritura sin conexión (la PWA es de solo lectura offline).
- Rediseño visual del frontend: lo hará el autor más adelante. Hasta entonces el frontend sigue siendo mínimo y funcional.
