Warning: truncated output (original token count: 12656)
Total output lines: 901

# Phase Log

## 2026-12-19 — Backlog estratégico: Tenant Brand Identity y TBB Racing Delivery (#100)

**Estado:** idea pendiente de diseño y priorización post-piloto; no implementar durante la marcha blanca. La estabilidad y operación de TBB mantienen la prioridad.

### Objetivo y piloto
- Explorar identidad visual propia por comercio para recursos de delivery y marketing, validando primero el concepto con TBB.
- TBB Racing Delivery contempla un vehículo tipo monoplaza con colores e iconografía TBB, Tío Burger y HEO integrados de forma coherente, y variantes para pedidos en preparación, en camino y entregados.
- El set piloto considera publicaciones y stories de Instagram/Facebook, stickers y piezas para WhatsApp.

### Secuencia propuesta
1. Completar y cerrar la marcha blanca de TBB sin desviar capacidad de estabilidad y operación.
2. Diseñar y validar TBB Racing Delivery como caso real de marca.
3. Medir su utilidad operativa y comercial y documentar la creación y actualización de las piezas.
4. Definir un MVP multi-tenant con logotipo, paleta y elementos de marca por tienda, plantillas configurables de vehículo/mascota y exportación, sin editor gráfico complejo.
5. Evaluar posteriormente la conexión con Meta, con permisos explícitos, revisión humana y publicación controlada; generar y exportar assets no debe requerir conectar cuentas.

### Criterios de aceptación futuros
- TBB dispone de un set coherente y reutilizable de assets de delivery y marketing.
- Una segunda tienda configura una identidad distinta sin reutilizar ni filtrar assets de TBB; assets y configuración se separan estrictamente por tenant.
- Los recursos se exportan en formatos definidos para feed, stories y mensajería.
- Generación y publicación están desacopladas; toda publicación externa requiere aprobación humana explícita.

### Alcance y seguimiento
- Este registro no implementa editor avanzado, publicación automática en Meta ni branding obligatorio de TBB para otros tenants.
- Archivo modificado: `roadmap/phase-log.md`. Contratos y estructura de Firestore afectados: ninguno en esta etapa.
- Validación: revisión documental del alcance y `git diff --check`; no aplica ejecución de aplicación ni pruebas funcionales a este registro.
- Riesgos pendientes: aislamiento entre tenants, formatos de exportación, derechos de uso de marca y control de publicaciones deben resolverse durante el diseño.
- Próximo paso: cerrar la marcha blanca antes de priorizar y diseñar el piloto.

## 2026-10-29 — FIN-01: correcciones del QA humano (FIN-CLOSE-01/02, FIN-DATA-01, CASH-CLOSE-UX-01)

### Qué cambió
- **Diferencias financieras justificadas.**
  - Con `cashDifference` o `collectionDifference` distinto de 0, `closeCashSession` exige un motivo y una aceptación explícita. Si faltan, responde 422 `CASH_DIFFERENCE_REASON_REQUIRED`.
  - Si las cifras declaradas no son las que recalcula el servidor, responde 409 `CASH_CLOSE_DIFFERENCE_STALE` con las cifras reales.
  - Ningún rechazo escribe. El motivo, el actor y los importes quedan en el snapshot y en el evento `cash_closed`.
- **Conciliación separada de la diferencia operacional.** El comprobante distingue la conciliación con el libro de pagos (financiera) de la diferencia contra ventas entregadas (referencial). Los cierres v1 se muestran como se registraron.
- **`unknownOrigin`.** Los eventos de pago sin jornada de origen válida, o con origen futuro, ya no se cuentan como confirmados de la jornada. `net` y la verificación contra el contador no cambian.
- **Seed.** Los pedidos demo se crean con la jornada operacional (corte 05:00).
- **Panel de caja.**
  - Lista accesible de los motivos por los que no se puede cerrar.
  - Sugerencia del importe desde el libro, que el operador debe contrastar con el banco. Queda registrada como `transfersEntryMode: ledger_suggestion`.
  - Campos CLP con su unidad.
- **Ayudas de UX.** Ayuda de Métricas accesible, separadores con tokens propios y aviso de no ingresar datos personales en la referencia bancaria.
- **Pruebas.**
  - La carrera FIN-H01 corre aislada en el proyecto Playwright `fin-h01-isolated`.
  - `test:e2e:api` corre en dos fases y ya no arrastra las unitarias.

### Por qué
El QA humano encontró varios problemas:
- Cierres con faltante sin explicación.
- Una diferencia operacional presentada como si fuera faltante bancario.
- Confirmaciones de origen desconocido contadas como de la jornada.
- Un botón "Cerrar caja" deshabilitado sin decir por qué.

### Archivos, contratos, validación, riesgos y siguiente paso
Ver `roadmap/sprint-fin-01.md` (sección "Correcciones del QA humano"), `docs/architecture/store-operation-contract.md` y `docs/architecture/payment-confirmation-contract.md`.
- **Contratos:** `summaryVersion` sigue en 2, solo con campos opcionales. Sin cambios en reglas, índices, FIN-H01, FIN-H02 ni COST-GUARD.
- **Validación (gate del 29-10-2026, `demo-amon-ci`):**
  - Builds y typechecks: OK.
  - Unitarias: 207/207.
  - API en emulador habitual: 154 + 2 aisladas.
  - API en paquete piloto: 154 + 2 aisladas.
  - Navegador: 22/22.
  - Sin 500 ni ECONNRESET.
- **Correcciones finales de la auditoría cruzada:**
  - **FIN-R04:** `isOperationalDate` rechaza fechas imposibles (por ejemplo 2026-02-30) en Functions y en Admin. Esas fechas van a `unknownOrigin`, sin cambiar el neto ni FIN-H01.
  - **FIN-R05:** en la ayuda de Métricas, Escape gana sobre el foco y el hover. Hay una prueba de teclado, hover y toque en Chromium con el componente y el CSS reales.
  - Validación: unitarias 213/213, FIN-R05 en navegador 3/3, builds y typechecks afectados OK.
- **Revisión de PR #88 (Codex):**
  - **P2-01:** `TransferPaymentControl` remonta por `tenantId:orderId` y no arrastra estado, historial ni claves de idempotencia entre pedidos.
  - **P2-02:** la consulta de `paymentEvents` de Métricas se acota arriba en períodos históricos, y en períodos en curso queda abierta para que el reloj de 60 s no la vuelva a suscribir.
  - Validación: unitarias 217/217, API 158 + 2, navegador 28/28.
- **Estado:** PR #88 abierto, correcciones de la revisión verificadas.

## 2026-10-28 — FIN-01: confirmación individual y auditable de transferencias

### Qué cambió
- **Pago separado del estado operacional.** `paymentStatus` (`pending` / `paid`) solo cambia con `confirmTransferPayment` o `revertTransferConfirmation`. Una transferencia se puede confirmar antes de la entrega.
- **Libro append-only `tenants/{t}/paymentEvents`.** Cada evento tiene actor, motivo o referencia, jornada efectiva y jornada de origen. El `eventId` se deriva de la clave de idempotencia, y la proyección mínima queda en el pedido.
- **Contador `orderCounters/{D}.payments`.** Lo actualizan confirmar y revertir. `closeCashSession` lo lee en su transacción (FIN-H01) y verifica el libro contra el contador antes de cerrar (`CASH_CLOSE_INCONSISTENT` / `PAYMENT_EVENTS_LIMIT`).
- **Confirmación tardía.** Se imputa a la jornada efectiva (zona horaria configurada y corte 05:00). Los snapshots de caja cerrada no se tocan, y los días cerrados se informan desde su snapshot.
- **Cierre de caja v2 (aditivo).**
  - Blocker `UNCONFIRMED_TRANSFERS` con override auditado.
  - Buckets `transferConfirmedSales`, `transferUnconfirmedSales`, `cancelledPaidTransfers` y `transferCollections`.
  - `collectionDifference`.
- **Permisos y reglas.** `payments.view` y `payments.confirm_transfer` (owner y admin). Las reglas `canViewPayments` replican esa matriz, con prueba de paridad.
- **Admin.** Confirmar o revertir desde `/pedidos` y `/pos`. El panel de caja muestra cobros confirmados y reembolsos por revisar. Métricas separa ventas registradas, ventas entregadas y cobros confirmados, con señal de datos incompletos (FIN-Q01).
- **Corrección lateral.** Una membresía con rol o estado no reconocido responde 403 en vez de 500.

### Por qué
Elegir "transferencia" no confirmaba el abono. Caja y Métricas usaban fuentes distintas, y `paymentStatus` nunca cambiaba.

### Archivos, contratos, validación, riesgos y siguiente paso
Ver `roadmap/sprint-fin-01.md` y `docs/architecture/payment-confirmation-contract.md`.
- **Validación:** unitarias 177/177; API 147/147 en emulador habitual y en paquete piloto (`demo-amon-ci`); navegador 22/22; builds y typechecks OK.
- **Ronda de auditoría FIN-A01..A03:**
  - Ningún neto truncado se muestra como monto ni se usa para conciliar.
  - Métricas solo usa resultados de la consulta vigente de tenant y rango.
  - El historial de pagos declara cuando es parcial.
- **QA humano, FIN-QA-02:**
  - La bitácora de Operación intercala confirmaciones y reversiones del libro de pagos, solo con `payments.view`, sin duplicar eventos ni tocar backend.
  - Validación: unitarias 189/189; API 148/148 en emulador habitual y en paquete piloto; navegador 22/22.
- **Resto de los hallazgos del QA:** backlog en `roadmap/backlog-fin-01-qa.md`.
- **Estado:** READY FOR REVIEW, sin commit.

## 2026-10-23 — SEC-BASE: identidad, membresías y aislamiento multi-tenant

### Qué cambió
- Nueva fachada central `requireMembershipPermission(req, tenantId, permission)` en `apps/functions/src/lib/authz.ts` que verifica Firebase ID token, existencia del tenant, membresía activa en `tenants/{tenantId}/members/{uid}` y permiso contra la matriz central. Sin bypass por claim `admin:true`.
- Modelo de membresías: `apps/functions/src/schemas/membership.schema.ts` define roles (`owner`, `admin`) y estados (`active`, `revoked`). Repositorio `firestore-memberships.repo.ts` lee el documento sin caché cross-request; la memoización ocurre solo dentro de una misma solicitud vía `WeakMap<Request, …>`.
- Matriz central de permisos en `apps/functions/src/lib/permissions.ts`. El owner recibe permisos operacionales + `members.manage`; el admin recibe únicamente permisos operacionales.
- Rutas migradas:
  - `createExpense` ahora exige `expenses.create` y rechaza `tenantId` ausente (sin fallback silencioso).
  - 7 handlers de `routes/store.ts` migrados a `requireMembershipPermission` con permisos específicos (`store.read_control`, `store.manage_operation`, `store.manage_hours`, `cash.read_summary`, `cash.close_session`). Operaciones privadas requieren tenant explícito.
  - `getStoreStatus` conserva fallback público al tenant `tbb` (storefront).
  - Nuevo endpoint `getMyMembership?tenantId=X` que devuelve rol + permisos resueltos.
- Eliminado `apps/functions/src/lib/admin-auth.ts` (no se deja wrapper legacy; cualquier caller nuevo pasa por la fachada).
- Firestore rules reescritas (`firestore.rules`): `isAdmin()` reemplazado por `hasActiveMembership(tenantId)`. `members/{uid}` queda read-only (self o owner) y write-deny desde cliente. Nuevas colecciones `cashCloseSessions` y `auditEvents` también gateadas por membresía.
- Admin UI migrada:
  - `components/admin-guard.tsx` consulta `getMyMembership` en vez de `token.claims.admin`.
  - `app/login/page.tsx` autentica + verifica membresía; cierra sesión si no hay membresía válida.
  - `lib/api/expenses.ts` exige `tenantId` obligatorio en el payload.
  - Nuevo helper `lib/api/membership.ts` y `lib/tenant.ts` (tenant activo = `tbb` durante SEC-BASE).
- Fixtures Playwright: nuevo helper `createMembership` + `revokeMembership`. `createUser` deja de setear `admin:true` por defecto; se mantiene opt-in `legacyAdminClaim` solo para pruebas negativas. `createOpenFixtureTenant` ahora devuelve `{ tenantId, owner }` (reemplaza `adminToken`).
- Nueva spec `e2e/api/sec-base-authorization.spec.ts` con 11 casos cross-tenant: owner-A opera A; owner-A rechazado en B; admin-B no lee A; sin membresía → 403; miembro revocado → 403; claim legacy sin membresía → 403; tenant inexistente → 403; anónimo → 401; storefront público intacto; `getMyMembership` para owner y 403 para foráneo; promoción directa de membresía vía SDK bloqueada por rules.
- Bootstrap privilegiado idempotente en `tools/bootstrap-owner.mjs`. Exige `--tenant`, `--uid` y `--created-by-uid` distintos (no autoproclamación). Primero contra Firebase Emulator; funciona también contra proyecto real con Admin SDK autenticado.

### Archivos modificados
- `apps/functions/src/lib/authz.ts` (nuevo)
- `apps/functions/src/lib/permissions.ts` (nuevo)
- `apps/functions/src/lib/admin-auth.ts` (eliminado)
- `apps/functions/src/schemas/membership.schema.ts` (nuevo)
- `apps/functions/src/repositories/firestore-memberships.repo.ts` (nuevo)
- `apps/functions/src/routes/expenses.ts`
- `apps/functions/src/routes/store.ts`
- `apps/functions/src/routes/membership.ts` (nuevo)
- `apps/functions/src/index.ts`
- `firestore.rules`
- `apps/admin/src/components/admin-guard.tsx`
- `apps/admin/src/app/login/page.tsx`
- `apps/admin/src/lib/api/expenses.ts`
- `apps/admin/src/lib/api/membership.ts` (nuevo)
- `apps/admin/src/lib/tenant.ts` (nuevo)
- `e2e/support/emulator-fixtures.ts`
- `e2e/api/expenses.contract.spec.ts`
- `e2e/api/m6j-store-operation.contract.spec.ts`
- `e2e/api/sec-base-authorization.spec.ts` (nuevo)
- `tools/bootstrap-owner.mjs` (nuevo)
- `roadmap/sprint-sec-base.md` (nuevo)
- `roadmap/phase-log.md`

### Contratos afectados
- `/createExpense`: body ahora exige `tenantId` explícito; sin él responde 400 `VALIDATION_ERROR`.
- `/getStoreControl`, `/setStoreOperation`, `/updateStoreHours`, `/updateStoreDateException`, `/deleteStoreDateException`, `/getCashCloseSummary`, `/closeCashSession`: exigen membresía activa en el tenant con el permiso correspondiente. Antes aceptaban `tenantId` opcional con default a `tbb`; ahora el default solo aplica al endpoint público `getStoreStatus`.
- Nuevo endpoint `/getMyMembership?tenantId=X` (GET). Devuelve `{ uid, tenantId, role, permissions }` o 401/403.
- Firestore rules: `isAdmin()` → `hasActiveMembership(tenantId)`. Colección `tenants/{tenantId}/members/{uid}` solo lectura (self u owner), write deny desde cliente.
- Admin UI consume `getMyMembership` para toda decisión de visibilidad; `token.claims.admin` ya no se lee en ningún punto.
- Trazabilidad: el `AuthorizedActor` conserva el shape `{ uid, email }` como `StoreActor` para no inventar identidades en registros históricos; agrega `tenantId` y `role` para auditoría futura.

### Validación (2026-10-23)
- `npm --workspace apps/functions run build`: OK.
- `npm --prefix packages/shared run typecheck`: OK.
- `./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit`: OK.
- `./node_modules/.bin/tsc -p apps/web/tsconfig.json --noEmit`: OK.
- `firebase emulators:exec --project demo-sec-base --only auth,firestore,functions 'npm run test:e2e:api'`: **59/59 OK** (incluye 13 SEC-BASE cross-tenant + 13 expenses + 33 m6j).

### Riesgos residuales
- Endpoints `updateOrderStatus`, `createPosSale`, `createOrder` y `getOrder` siguen sin autenticación. SEC-01 solo cubrió gastos; SEC-BASE deja la fachada lista para que SEC-02 los gatee también. Antes de producción deben pasar por `requireMembershipPermission` o un contrato público explícito con tracking token (ver "Next Recommended Phase" en AGENTS.md).
- `apps/functions/package-lock.json` sigue desalineado respecto al manifiesto (SEC-01 lo documentó); el workflow piloto lo esquiva. Pendiente follow-up.
- Variables `FIREBASE_PILOT_WIF_PROVIDER`/`SERVICE_ACCOUNT` pueden ser sobre-escritas a nivel de environment; el workflow piloto lo tolera (riesgo bajo porque requiere cambio en Settings).

### Próximo paso
- Nueva auditoría cruzada GPT/Claude (post H-01..H-04 + BUILD-01).
- QA humano en emulador (bootstrap owner, login multi-tenant, revocación con listener).
- Cerrar BUILD-01 (`roadmap/build-01-functions-lockfile.md`) como follow-up aislado antes del deploy piloto.
- Al merge, planificar bootstrap real del owner de TBB antes de habilitar el workflow piloto. SEC-02 continúa BLOCKED hasta esta rama.

## 2026-10-24 — SEC-BASE / auditoría cruzada: H-01..H-04 + BUILD-01

### Qué cambió
- **H-01**: `createExpense` persiste `createdByUid` + `createdByEmail?` desde el actor autenticado (`handleCreateExpense` ahora recibe `actor`). Prueba de contrato nueva en `expenses.contract.spec.ts`. No se backfillean gastos históricos.
- **H-02**: `tools/bootstrap-owner.mjs` exige `--i-understand-this-is-not-emulator` fuera del emulador y `--reactivate` para membresías revocadas. Idempotencia preservada. Matriz de 7 casos documentada en `sprint-sec-base.md`.
- **H-03**: `apps/admin/src/lib/auth/handle-authz-loss.ts` detecta `permission-denied` en listeners Firestore y ejecuta `signOut` + `window.location.assign("/login")`. Instalado en `useLiveExpenses`, `useLiveOrders`, y los dos listeners privados de `/pos`. Nueva spec `sec-base-listener-revocation.spec.ts` prueba la propagación real del SDK (requiere write post-revoke) y documenta la ventana no-instantánea.
- **H-04**: Nuevo endpoint `GET /listMyMemberships` (collectionGroup). `firestore.indexes.json` declara el índice compuesto; `firebase.json` lo apunta. `TenantProvider` + `TenantSelector` + `TenantBadge` + `ActiveTenantCard` reemplazan el `ACTIVE_TENANT_ID = "tbb"` hardcoded. `AdminGuard` ahora maneja estados `loading / unauthenticated / no-memberships / selector / authenticated`. Páginas `/pedidos`, `/pos`, `/gastos`, `/metricas` consumen `useActiveTenant()`.
- **BUILD-01** registrado como follow-up bloqueante en `roadmap/build-01-functions-lockfile.md`. **No se cierra en SEC-BASE**.

### Archivos modificados (adicionales)
- `apps/functions/src/services/expenses.service.ts` (actor arg)
- `apps/functions/src/repositories/firestore-expenses.repo.ts` (persist createdByUid/Email)
- `apps/functions/src/repositories/firestore-memberships.repo.ts` (listActiveMembershipsForUid)
- `apps/functions/src/routes/expenses.ts` (pasa actor)
- `apps/functions/src/routes/membership.ts` (listMyMemberships)
- `apps/functions/src/index.ts` (export)
- `apps/admin/src/components/tenant-provider.tsx` (nuevo)
- `apps/admin/src/components/tenant-selector.tsx` (nuevo)
- `apps/admin/src/components/tenant-badge.tsx` (nuevo)
- `apps/admin/src/components/admin-guard.tsx` (delega al contexto)
- `apps/admin/src/app/layout.tsx` (envuelve con TenantProvider + sidebar card)
- `apps/admin/src/app/login/page.tsx` (fetchMyMemberships)
- `apps/admin/src/app/pedidos/page.tsx`, `pos/page.tsx`, `gastos/page.tsx`, `metricas/page.tsx` (useActiveTenant)
- `apps/admin/src/hooks/use-live-expenses.ts`, `use-live-orders.ts` (handle-authz-loss)
- `apps/admin/src/lib/auth/handle-authz-loss.ts` (nuevo)
- `apps/admin/src/lib/api/membership.ts` (fetchMyMemberships + tipos)
- `apps/admin/src/lib/tenant.ts` (storage key)
- `tools/bootstrap-owner.mjs` (endurecido)
- `firestore.indexes.json` (nuevo) + `firebase.json`
- `e2e/support/emulator-fixtures.ts` (ya actualizado en primera iteración)
- `e2e/api/expenses.contract.spec.ts` (H-01 test)
- `e2e/api/sec-base-authorization.spec.ts` (H-04 test)
- `e2e/api/sec-base-listener-revocation.spec.ts` (nuevo)
- `roadmap/sprint-sec-base.md` (hallazgos + matriz final + rollback)
- `roadmap/build-01-functions-lockfile.md` (nuevo)
- `roadmap/phase-log.md`

### Validación (2026-10-24)
- `npm --workspace apps/functions run build`: OK.
- Typechecks admin / web / shared: OK.
- `firebase emulators:exec --project demo-sec-base --only auth,firestore,functions 'npm run test:e2e:api'`: **62/62 OK** (33 M6J + 14 expenses + 14 SEC-BASE + 1 listener-revocation).
- Bootstrap matrix (7 escenarios ejecutados contra emulador): todos los exit codes esperados.

### Remediación PR #80 (2026-10-24, post-Codex)

**CI-FIX**: `firebase.pilot.json` carecía de `firestore` → el job pilot del CI arrancaba el emulador sin `firestore.rules`, aplicando reglas abiertas. 60/62 PASS encubría todos los chequeos negativos de aislamiento.

Fix:
- `firebase.pilot.json` incluye `"firestore": { "rules": "firestore.rules", "indexes": "firestore.indexes.json" }`. El workflow sigue limitando el deploy manual a Functions.
- Nueva spec `e2e/api/sec-base-rules-closed.spec.ts`: fail-closed que escribe anónimamente a `expenses/*` y exige 403. Si alguien vuelve a quitar las rules del config, CI cae en vez de dar verde falso.

**P1-1**: `updateOrderStatus` y `createPosSale` autorizados.
- Nuevos permisos `orders.update_status` y `pos.create_sale` (owner y admin).
- `routes/pos.ts`: ambos handlers requieren `tenantId` explícito + `requireMembershipPermission`.
- `apps/admin/src/lib/api/orders.ts`: `authHeaders()` adjunta ID token fresco por request; firmas aceptan `tenantId`.
- `/pedidos` y `/pos` propagan `useActiveTenant().tenantId`.
- Nuevos contract tests cross-tenant.

**P1-3**: `STORE_TENANT_ID` eliminado de `apps/admin/src/lib/api/store.ts`. Todas las funciones aceptan `tenantId` como primer argumento. Call-sites migrados en `operacion/page.tsx` y los paneles (cash, store, schedule, special-dates).

**P1-2**: `AdminGuard` envuelve children con `<div key={activeTenant.tenantId}>`. Cambio de tenant remonta toda la rama bajo el guard: carrito, listeners, formularios y pending orders se descartan.

**P2**: `TenantContext` tiene nuevo `status: "error"` para fallos transitorios (red / 5xx). AdminGuard renderiza UI de retry sin redirigir. Login maneja el error sin auto-redirect. Rompe el loop `/login ↔ /pedidos`.

Validación:
- Builds + typechecks (admin / web / shared / functions): OK.
- Playwright API contra stack live (reglas reales): **65/65 PASS**.
- Playwright unit: **96/96 PASS**.
- Fail-closed de rules (CI-FIX): verificado contra firebase.json (equivalente al pilot ahora que incluye el mismo campo `firestore`).
- `git diff --check`: limpio.

Riesgos residuales:
- BUILD-01 (lockfile Functions) sigue pendiente; bloqueante antes del deploy piloto.
- Revocación con listener activo: ventana no-instantánea documentada en H-03.
- `createOrder`/`getOrder` siguen públicos por diseño (storefront + tracking futuro).

### Fix post-QA (2026-10-24, H-03b)
QA humano reportó 5/5 FAIL en `sec-base-listener-revocation.spec.ts` ejecutando bare (sin `FIREBASE_PROJECT_ID`) con `permission-denied` en snapshot inicial. Root cause: fallback de projectId en ese spec era `demo-sec-base` cuando el resto del repo defaultea a `minerp-sentinel`. Fixtures REST escribían la membresía en un namespace y el Firebase Web SDK leía desde otro.

Fix: `PROJECT_ID` + `FIRESTORE_DOCS` exportados desde `emulator-fixtures.ts`; el spec los importa (fuente única de verdad). Chequeo defensivo pre-listener que falla con mensaje accionable si la membresía no es visible en el namespace actual. Sin cambios en rules.

Verificación: `firebase emulators:exec --project minerp-sentinel 'npx playwright test e2e/api/sec-base-listener-revocation.spec.ts --workers=1 --repeat-each=5'` → **5/5 PASS**. Suite API completa bare-run: **62/62 PASS**. Suite API con `FIREBASE_PROJECT_ID=demo-sec-base`: **62/62 PASS**. Unit tests: **96/96 PASS**.

### Estado
READY FOR REVIEW. Esperando nueva revisión GPT + QA humano antes de commit/push/PR.

## 2026-10-22 — SEC-01: autenticación obligatoria en `createExpense`

### Qué cambió
- `createExpense` ahora exige Firebase ID token con claim `admin:true`. Sin token devuelve 401 (`UNAUTHENTICATED`); autenticado sin claim devuelve 403 (`FORBIDDEN`). El auth gate corre antes de parsear body o tocar Firestore.
- `apps/admin/src/lib/api/expenses.ts` adjunta un ID token fresco por llamada, reutilizando `auth.currentUser.getIdToken()`.
- Contract tests ampliados: 3 pruebas negativas (sin token, token basura, staff sin claim) + round-trip admin que verifica categoría, importe, método de pago y `occurredAt` preservados. Suite completa 46/46 API + 96/96 unit = **142/142 OK**.

### Archivos modificados
- `apps/functions/src/routes/expenses.ts`
- `apps/admin/src/lib/api/expenses.ts`
- `e2e/api/expenses.contract.spec.ts`
- `e2e/api/m6j-store-operation.contract.spec.ts` (dos llamadas a `createExpense` agregan `bearer(adminToken)`)
- `roadmap/sprint-sec-01-expense-auth.md` (nuevo)
- `roadmap/phase-log.md`

### Contratos afectados
- Autenticación de `/createExpense` ahora exigida (igual que endpoints `/setStoreOperation`, `/getStoreControl`, `/closeCashSession`). Mismo claim `admin:true` que `isAdmin()` en `firestore.rules`.
- Claim `admin` sigue siendo global y permite operar sobre cualquier `tenantId` enviado al endpoint. SEC-01 cierra la escritura anónima, pero no constituye autorización multi-tenant. SEC-BASE debe resolver identidad, membresías por tenant, roles granulares y trazabilidad antes de SEC-02.
- Sin cambios en reglas Firestore, schemas, esquemas de documentos ni UI de `/gastos`.

### Validación
- `npm --prefix apps/functions run build`: OK.
- `./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit`: OK.
- `npx playwright test e2e/api/expenses.contract.spec.ts --config=playwright.config.ts`: 13/13 OK.
- `npx playwright test e2e/api/m6j-store-operation.contract.spec.ts --config=playwright.config.ts`: 19/19 OK (regresión cierre de caja).
- `npx playwright test e2e/api --config=playwright.config.ts`: 46/46 OK.
- `npx playwright test e2e/unit --config=playwright.config.ts`: 96/96 OK.
- `git diff --check`: OK.

### Riesgos y siguiente paso
- Las capturas de `/gastos` muestran un registro exitoso. Queda pendiente QA humano en DevTools para confirmar el Bearer token y un rechazo negativo; `AdminGuard` por sí solo no sustituye esa evidencia.
- Riesgo residual: `admin:true` global no limita el acceso al `tenantId` solicitado. AMON Shop debe ser multi-tenant seguro desde sus cimientos y estar listo para producción, sin atajos de demo.
- Fuera de SEC-01 pero ya documentado en la auditoría: `createPosSale`, `updateOrderStatus` y `getOrder` siguen sin auth (abordados en SEC-02/03/04). Claim no scoped-by-tenant permanece.
- Siguiente ticket: SEC-BASE. Bloquea SEC-02 para no extender `admin:true` global. Cada sprint requiere PR, QA humano y aprobación antes del merge. Sin cambios de producción ni despliegue.

## 2026-10-21 — Mini sprint: correcciones de revisión Codex CI en Métricas

### Qué cambió
- Las comparaciones de hoy, últimos 7 y últimos 30 días desplazan ambos extremos por el mismo número de días calendario, conservando la hora local y el corte operacional. Los períodos personalizados mantienen una comparación previa de igual duración.
- AMON Finanzas Smart ya no calcula un neto con ventas Web/POS filtradas y gastos de toda la tienda. Con un canal seleccionado, explica el alcance y oculta el neto; con todos los canales, conserva el cálculo global.
- El gráfico destaca el día de mayor venta en modo Ventas y el día con más pedidos en modo Pedidos, con una etiqueta acorde a cada selección.
- Se agregaron pruebas unitarias puras para los tres casos.

### Archivos modificados
- `apps/admin/src/app/metricas/page.tsx`
- `apps/admin/src/lib/metrics.ts`
- `e2e/unit/m7-metrics-review-fixes.spec.ts`
- `docs/architecture/operational-metrics-contract.md`
- `roadmap/sprint-metrics.md`
- `roadmap/phase-log.md`

### Contratos afectados
- No cambia la persistencia, Firestore, los pedidos ni el contrato API.
- El contrato de comparación ahora explicita ventanas con la misma hora local; gastos continúan sin atribución por canal.

### Validación
- `npx playwright test e2e/unit/m7-metrics-review-fixes.spec.ts --config=playwright.config.ts`: 4/4 OK.
- `./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit`: OK.
- `npm --workspace apps/admin run build`: OK; compiló y generó las páginas. Next reportó avisos de caché Webpack y múltiples lockfiles.
- `git diff --check`: OK.
- La suite Orders API de Nelson reportó 14/14 antes de estos cambios; valida persistencia de atribución POS, no esta lógica visual.

### Riesgos y siguiente paso
- La comparación personalizada continúa siendo un intervalo inmediatamente anterior de igual duración, no una jornada operacional semántica.
- No se hizo commit, push, merge ni deploy. Tras validar, revisar el diff y actualizar el PR abierto.

## 2026-10-21 — Sprint de UX y atribución manual en Métricas

### Qué cambió
- `/metricas` adopta el mockup aprobado: cuatro tarjetas prioritarias, filtro de período/canal, comparación opcional, modo claro y oscuro, tendencia semanal con detalle por hover/foco, métodos de pago, ranking de productos, origen del pedido y observación de AMON Finanzas Smart.
- El panel identifica tienda, local y operador usando datos del tenant y de la sesión Firebase.
- La captura POS permite registrar origen opcional (`instagram`, `facebook`, `whatsapp`, `in_person`, `other`) y campaña/publicación opcional. Se mantiene `channel=admin_pos` como canal técnico separado.
- Las métricas se calculan en vivo desde `orders` y `expenses`; no se crean snapshots ni nuevas colecciones.

### Archivos modificados
- `apps/admin/src/app/metricas/page.tsx`, `apps/admin/src/app/globals.css`, `apps/admin/src/app/pos/page.tsx`
- `apps/admin/src/lib/api/orders.ts`, `apps/admin/src/lib/firebase/queries/orders.ts`
- `apps/functions/src/schemas/order.shared.ts`, `apps/functions/src/repositories/firestore-orders.repo.ts`, `apps/functions/src/services/pos.service.ts`
- `packages/shared/src/types/order.ts`, `packages/shared/src/schemas/order.schema.ts`
- `e2e/api/orders.contract.spec.ts`
- `contracts/api-contracts.md`, `docs/architecture/{customer-order-contract,operational-metrics-contract}.md`, `roadmap/sprint-metrics.md`

### Contratos afectados
- Los documentos de order pueden tener `acquisitionSource` y `acquisitionCampaign`; ambos son opcionales, no requieren migración. La campaña requiere origen y admite hasta 100 caracteres.
- No cambia el contrato de checkout web, pagos, estado, totales ni cierre de caja.
- No hay conexión a Meta; la atribución se registra manualmente durante una venta POS.

### Validación
- Typecheck de Admin: OK.
- Build de Admin: OK; Next informa advertencias preexistentes de raíz por múltiples lockfiles y de caché Webpack, sin afectar la compilación.
- Build de Functions y typecheck de Shared: OK.
- Smoke de Zod: acepta origen + campaña y rechaza campaña sin origen.
- `git diff --check`: OK.
- Prueba API de persistencia y QA visual dentro de la app con emuladores: pendientes; este entorno no tiene Firebase CLI ni emuladores disponibles.

### Riesgos y siguiente paso
- Órdenes existentes no tienen estos campos y aparecerán como “Sin origen”.
- La atribución manual depende de que el operador seleccione el origen; no representa tracking automático ni ingresos atribuidos por Meta.
- Los agregados siguen leyendo las colecciones live completas, suficiente para la marcha blanca actual.
- Revisar `/metricas` y el selector POS localmente; no hacer deploy. Commit y push requieren aprobación por separado.

## 2026-10-16 — M6J follow-up: precedencia pública de cierre de caja

### Qué cambió
- El aviso público de fechas especiales ahora prioriza el estado terminal `closed` antes de evaluar overrides manuales o el horario configurado.
- Se añadieron regresiones para cierre de caja sin override, con override de cierre y sobre horario especial con mensaje al cliente.

### Por qué cambió
- La revisión de PR #75 encontró que el aviso podía presentar horario o mensaje de una excepción aunque el cierre de caja ya rechazara todos los pedidos.

### Validación
- Las seis pruebas específicas del aviso público pasan. Quedan pendientes las pruebas locales completas del usuario y los checks actualizados de GitHub Actions.

### Release gate
- Sin merge ni despliegue. Ejecutar las pruebas locales antes de continuar con el estudio de UX de métricas.

## 2026-10-21 — M8 follow-up: historial y reimpresión de comprobantes

### Qué cambió
- POS muestra un historial en vivo de las últimas 50 ventas POS guardadas y permite volver a abrir cada comprobante.
- `/pedidos` permite abrir el comprobante interno del pedido seleccionado, incluidos pedidos web.
- El comprobante se reconstruye desde el pedido Firestore existente; los pedidos cancelados quedan marcados como cancelados.

### Por qué cambió
- El primer diseño sólo mostraba el comprobante inmediatamente después de vender. El operador necesitaba volver a consultarlo desde POS y el historial operativo de Pedidos.
- El intento de aplicar el parche en Windows se detuvo porque quiso agregar el logo TBB que ya existía localmente; no llegó a incorporar el test ni la pantalla. El parche corregido omite el binario del logo.

### Contratos afectados
- Ninguno. No hay cambios a Functions, APIs, escrituras, colecciones, reglas ni datos del ERP.

### Validación
- `npx playwright test e2e/unit/m8-pos-receipt.spec.ts --config=playwright.config.ts`: 3/3 OK.
- Typecheck de Admin y build de Admin: OK; Next emitió avisos de caché Webpack y múltiples lockfiles.
- `git diff --check`: OK.

### Release gate
- Sin commit, push, PR, merge ni despliegue. Mantener el logo existente en `apps/admin/public/images/stubs/logotbb.png` al aplicar el parche.

## 2026-10-21 — POS: comprobante interno e impresión nativa

### Qué cambió
- `/pos` muestra tienda TBB y operador autenticado, ofrece modo claro/oscuro y al registrar una venta abre un comprobante interno con los datos guardados.
- El comprobante puede compartirse como texto, copiarse o imprimirse desde el diálogo nativo del navegador/sistema.
- Se agregó el logo TBB al paquete de Admin y una regresión para contenido, totales y etiqueta no tributaria.

### Por qué cambió
- Aplicar el mockup de POS aprobado y probar el flujo de comprobante antes de estudiar SII o integrar hardware/proveedores.

### Archivos modificados
- `apps/admin/src/app/pos/page.tsx`
- `apps/admin/src/app/globals.css`
- `apps/admin/src/components/pos/pos-receipt-dialog.tsx`
- `apps/admin/src/lib/pos-receipt.ts`
- `apps/admin/src/lib/api/orders.ts`
- `apps/admin/public/images/stubs/logotbb.png`
- `e2e/unit/m8-pos-receipt.spec.ts`
- `docs/architecture/pos-receipt-contract.md`
- `roadmap/sprint-pos-receipt-ux.md`

### Contratos afectados
- Sin cambio de esquema Firestore ni escritura backend. El POS reutiliza `createPosSale` y lee el pedido guardado con `getOrder`.
- El documento impreso se rotula expresamente como interno y no tributario.

### Validación
- `e2e/unit/m8-pos-receipt.spec.ts`: 2/2 aprobadas.
- Typecheck Admin y build Admin aprobados. Next reportó avisos conocidos de lockfiles múltiples y caché Webpack, pero completó compilación y prerender.
- Impresión física y ajustes de papel quedan pendientes de QA manual en Windows.

### Riesgos restantes
- El logo adjunto es PNG opaco; una impresora térmica podría gastar demasiada tinta/papel en el fondo negro.
- El navegador no confirma ni controla la impresora elegida.
- Sin commit, push, PR, merge ni despliegue.

### Próximo paso
- Ejecutar validación local. Luego probar en Windows el diálogo nativo y la impresora disponible antes de decidir una variante monocroma o una integración directa.

## 2026-10-16 — Mini sprint: correcciones de revisión de fechas especiales

### Qué cambió
- El aviso público de hoy refleja apertura/cierre manual efectivo; deja de mostrar como vigente la decisión de calendario que el operador reemplazó.
- `getStoreControl` lista todas las excepciones futuras, sin recortar a 365 días ni a 100 resultados. `getStoreStatus` conserva su ventana pública de 90 días y máximo 12 fechas.

### Por qué cambió
- La revisión del PR #74 detectó que una apertura manual podía aceptar pedidos mientras el aviso seguía diciendo “Cerrado”.
- El backend aceptaba excepciones futuras que el panel dejaba de listar después de un año o al superar 100 registros.

### Archivos modificados
- `apps/web/src/components/store/store-special-dates.tsx`
- `apps/web/src/lib/api/orders.ts`
- `apps/web/src/lib/store-special-date-notice.ts`
- `apps/functions/src/repositories/firestore-store.repo.ts`
- `apps/functions/src/services/store-operation.service.ts`
- `e2e/api/m6j-store-operation.contract.spec.ts`
- `e2e/unit/m6j-public-special-dates.spec.ts`
- `docs/architecture/store-operation-contract.md`
- `roadmap/phase-log.md`
- `roadmap/sprint-special-date-review-fixes.md`

### Contratos afectados
- `getStoreStatus` tipa explícitamente `override.mode` en la respuesta pública; no expone actor ni motivo.
- El listado de `getStoreControl` cubre todas las fechas futuras persistidas. No cambia el esquema Firestore ni las reglas de aceptación de pedidos.

### Validación
- Build de Functions: OK.
- Typecheck y build de Web: OK.
- Unitarias del monorepo: 87/87 OK, incluyendo los cuatro casos nuevos del aviso público.
- `git diff --check`: OK.
- Se añadió prueba API con 101 excepciones futuras y una fecha a más de 365 días; pendiente de correr contra emuladores porque esta estación no tiene Firebase CLI y no hay emuladores activos.

### Riesgos y siguiente paso
- El listado administrativo puede crecer con el tiempo; la colección contiene como máximo una excepción por fecha. Si el volumen operativo aumenta mucho, añadir paginación como sprint independiente.
- Ejecutar la prueba API desde la Mac con emuladores activos antes de merge. No hacer deploy; el proyecto Firebase destino sigue sujeto a confirmación explícita.

## 2026-10-16 — Ajustes visuales tras QA local

### Qué cambió
- El modo claro usa un fondo nieve mate y superficies opacas más suaves; se oscurecieron los textos secundarios para que se lean mejor.
- Se amplió la columna del horario para que los controles de hora no queden cortados en escritorio.
- La sección de fechas especiales ahora pregunta directamente si la tienda abrirá y explica que la decisión debe guardarse por fecha y comunicarse a clientes.

### Contratos y comportamiento
- No se agregó persistencia de excepciones ni cambios a la aceptación de pedidos. La sección sigue siendo informativa y marca la capacidad como pendiente.
- El horario semanal continúa guardándose con formato de 24 horas (`HH:mm`). En este caso corresponde mostrar `17:30–22:30`; `22:30 p. m.` mezcla formatos y no es correcto.

### Validación
- Revisar en navegador local el modo claro, los controles de hora y el ancho móvil después de traer este commit.
- No desplegar hasta definir el proyecto Firebase piloto.

## 2026-10-16 — Revisión visual aprobada: Operaciones

### Qué cambió
- `/operacion` ahora identifica el tenant/local y ubicación leyendo el documento real `tenants/tbb`; identifica al operador con el correo de la sesión Firebase y el rol admin ya verificado por `AdminGuard`.
- Se añadió selector de modo claro/oscuro, con preferencia local persistida en el navegador y modo oscuro como valor inicial.
- Se reemplazó el eje horario que se superponía por una tabla semanal legible y adaptable, con apertura/cierre editables por día y estado explícito de cerrado.
- Caja queda compacta y plegada inicialmente; la bitácora está inmediatamente debajo, muestra cinco movimientos recientes y permite expandir hasta los 25 que entrega el endpoint actual.
- Fechas operacionales y de bitácora se presentan como `DD/MM/AAAA`; los contratos y valores internos ISO no cambian.
- Se añadieron estados vacíos explícitos para feriados/excepciones, proveedores y acciones por hacer. No se simulan registros que todavía no existen.

### Por qué cambió
- Nelson aprobó el mockup y pidió saber en todo momento qué tienda está operando y quién tiene la sesión activa.
- Las etiquetas de horas del eje anterior se solapaban en pantallas reales; la tabla expresa el horario sin una escala ilegible.
- La caja y la bitácora deben ocupar una columna compacta y el calendario debe ser la superficie principal.

### Archivos modificados
- `apps/admin/src/app/operacion/page.tsx`
- `apps/admin/src/app/globals.css`
- `apps/admin/src/components/operation/{store-panel,cash-panel,schedule-editor,audit-log}.tsx`
- `apps/admin/src/lib/{store-status,schedule}.ts`
- `e2e/unit/m6j-control-room.spec.ts`
- `roadmap/phase-log.md`
- `roadmap/sprint-operations-polish.md`

### Contratos afectados
- Ningún contrato de Functions, Firestore, autenticación, horario o cierre de caja cambia.
- `operationalDate` y `atLocal` conservan ISO en backend; solo cambia su formato de presentación.
- El tenant no contiene razón social separada: la UI muestra el nombre real del tenant y su comuna/ciudad; no inventa un nombre legal.
- No hay modelo persistente/API para feriados, proveedores ni tareas. Sus secciones quedan como estados vacíos honestos hasta diseñar esos módulos.
- El endpoint actual limita la bitácora a 25 eventos; expandir la UI revela ese máximo, no pagina histórico.

### Validación
```bash
./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit
npm --workspace apps/admin run build
npx playwright test e2e/unit/m6j-control-room.spec.ts e2e/unit/m6j-store-hours.spec.ts --config=playwright.config.ts
git diff --check
```

- Typecheck de Admin: OK.
- Build de Admin: OK.
- Unitarias de Operaciones/horario: 51/51 OK.
- Revisión visual de escritorio/móvil en navegador: pendiente.

### Riesgos y siguiente paso
- El modo claro se limita al área de Operaciones; la navegación global de Admin mantiene el tema existente.
- Feriados/excepciones, proveedores y tareas requieren contrato de datos/API antes de volverse editables.
- El cambio se publica en la rama de revisión autorizada para que Nelson haga QA visual local de ambos temas y anchos móvil/desktop. No desplegar: el proyecto Firebase destino sigue sin confirmarse.

## 2026-10-16 — Inicio del sprint de polish de Operaciones

### Qué cambió
- `/operacion`: primera pasada del editor de horario semanal. La escala ahora cubre 00:00–24:00, los campos de apertura/cierre quedan fuera de la barra de disponibilidad y los días cerrados desactivan sus campos sin borrar sus horas.
- Se redujeron los radios grandes de tarjetas y controles en la sala de operaciones para dar jerarquía más nítida a estado, horario, caja y bitácora.
- La validación visual rechaza horas fuera de rango, intervalos sin duración y avisos de cierre fuera de 0–120 minutos antes de llamar a Functions.
- Se alineó una expectativa de prueba de cierre de caja con el contrato vigente: pedidos web/WhatsApp activos también bloquean el cierre.

### Por qué cambió
- La vista anterior comenzaba a las 08:00 aunque el contrato acepta horas desde 00:00. Además, los campos de hora dentro de una barra corta podían quedar recortados.
- El usuario indicó que Operaciones requiere polish y que el calendario actual no satisface la expectativa. Métricas y Home siguen sin aprobación y están planificados para sprints posteriores.

### Archivos modificados
- `apps/admin/src/components/operation/schedule-editor.tsx`
- `apps/admin/src/components/operation/{store-panel,cash-panel,audit-log}.tsx`
- `apps/admin/src/app/operacion/page.tsx`
- `apps/admin/src/lib/schedule.ts` (nuevo)
- `e2e/unit/m6j-control-room.spec.ts`
- `e2e/unit/m6j-store-hours.spec.ts`
- `roadmap/sprint-operations-polish.md` (nuevo)
- `roadmap/phase-log.md`

### Contratos afectados
- Ninguno. Se preserva el endpoint `updateStoreHours`, el contrato de horario y la regla de no cruzar medianoche.
- Sin cambios a Firebase, seed, autenticación, ventas o despliegue.

### Validación
```bash
npm --workspace apps/admin run build
npx playwright test e2e/unit/m6j-control-room.spec.ts e2e/unit/m6j-store-hours.spec.ts --config=playwright.config.ts
git diff --check
```

- Build de Admin: OK.
- Pruebas de horario y sala de control: 51/51 OK.
- `git diff --check`: OK.
- El primer pase de pruebas detectó una expectativa obsoleta sobre pedidos web activos; se alineó con el bloqueo definido en el contrato y se volvió a ejecutar la suite.

### Riesgos y siguiente paso
- Falta una revisión visual real de `/operacion` en navegador, escritorio y móvil.
- Este es el primer incremento del sprint; revisar después la jerarquía de caja/bitácora. Métricas va después de cerrar Operaciones y Home después de Métricas.

## 2026-10-16 — Excepciones de fechas en Operaciones

### Qué cambió
- Se añadieron excepciones por fecha para permanecer cerrado, operar con el horario semanal o usar horas especiales, con mensaje opcional a clientes.
- Functions guarda las excepciones en `tenants/{tenantId}/storeExceptions/{YYYY-MM-DD}`, las audita y las aplica dentro del guard transaccional de pedidos Web y POS.
- El Admin permite crear, editar y eliminar excepciones de hoy y fechas futuras. La tienda informa la atención de hoy y las próximas fechas configuradas.
- Se documentó que feriados se ingresan manualmente por local; no hay importación automática del calendario nacional.

### Alcance de cierre
- Con esta capacidad queda cubierta la pasada funcional de calendario dentro de Operaciones. Proveedores y tareas quedan para después, según el orden acordado; el agendamiento de pedidos se mantiene en backlog.
- No se despliega a Firebase. Revisar el cambio local y confirmar el proyecto Firebase piloto antes de cualquier despliegue.

### Validación
- `npm --prefix apps/functions run build`: OK.
- `npm --workspace apps/admin run build`: OK.
- `npm --workspace apps/web run build`: OK.
- `npx playwright test e2e/unit/m6j-store-hours.spec.ts --config=playwright.config.ts`: 44/44 OK.
- `e2e/api/m6j-store-operation.contract.spec.ts`: no ejecutable en este entorno porque el emulador Firestore `127.0.0.1:8080` no estaba levantado; se dejó cobertura para auth, persistencia, respuesta pública y rechazo Web/POS.
- `git diff --check`: OK.

## Fase actual
M6J — horario operativo fail-closed, operación manual auditada y cierre de caja

## 2026-10-15 — M6J: horario operativo, apertura/cierre manual y cierre de caja

### Qué cambió
- Correcciones de revisión M6J: el cierre de caja ahora es una frontera financiera real; gastos y cambios de estado de pedidos leen `cashCloses/{operationalDate}` dentro de la misma transacción y se rechazan después del cierre. `getStoreStatus` público quedó en lectura pura, `resume_schedule` conserva su evento específico y la configuración acepta solo `America/Santiago`, único timezone soportado por la fecha operacional actual.
- Horario editable por día en `tenants/{tenantId}/settings/storeHours` (inicial TBB: 17:30–22:30, `America/Santiago`, DST real vía Intl).
- Evaluador puro `apps/functions/src/lib/store-hours.ts` con 6 estados (`scheduled_open`, `closing`, `manual_open`, `scheduled_closed`, `manual_closed`, `closed`) y fail-closed ante config ausente/inválida/no evaluable.
- `createOrder` y `createPosSale` validan el estado dentro de la misma transacción del correlativo → `409 STORE_CLOSED`. Un cierre manual bloquea de inmediato; no se cancelan pedidos ni cambia la máquina de estados.
- Override manual del día (`open` / `close` / `resume_schedule`) con motivo, actor y estados previo/nuevo en `storeEvents` (append-only). Cambios por horario se auditan con `source: "schedule"` al observarse.
- Cierre de caja separado del cierre de tienda: `cashCloses/{operationalDate}` inmutable e idempotente (`idempotencyKey`), con efectivo esperado/contado, transferencias, pendientes, gastos activos y diferencias. `pending` nunca es dinero recibido. Ventas POS activas o pagos pendientes bloquean salvo override auditado.
- Endpoints admin verifican ID token con claim `admin` (mismo claim que rules/AdminGuard).
- Admin: nueva sala de control `/operacion` (estado verde/ámbar/rojo, hora oficial de la tienda, próxima apertura/cierre, acción manual, horario semanal, bitácora, caja en zona separada) y franja de estado en `/pos` y `/pedidos`.
- Web: el checkout muestra “La tienda está cerrada” ante `STORE_CLOSED` (el backend sigue siendo quien decide).
- Seed crea `settings/storeHours` solo si no existe.
- Las suites API usan tenants fixture aislados (`e2e/support/emulator-fixtures.ts`); ya no escriben en `tbb`, salvo el test existente que verifica el tenant por defecto de `createExpense`.

### Por qué cambió
- TBB necesita aceptar pedidos solo en horario operativo y poder cerrar antes sin depender del frontend.
- El cierre financiero debía registrarse sin confundir ventas creadas, pagos pendientes y dinero recibido.

### Archivos modificados
- Functions: `lib/store-hours.ts` (nuevo), `lib/cash-close.ts` (nuevo), `lib/admin-auth.ts` (nuevo), `lib/errors.ts`, `lib/firebase-admin.ts`, `repositories/firestore-store.repo.ts` (nuevo), `repositories/firestore-orders.repo.ts`, `services/store-operation.service.ts` (nuevo), `services/cash-close.service.ts` (nuevo), `services/orders.service.ts`, `services/pos.service.ts`, `routes/store.ts` (nuevo), `routes/orders.ts`, `routes/pos.ts`, `index.ts`
- Shared: `types/store-operation.ts` (nuevo), `data/tbb/store-hours.ts` (nuevo), `index.ts`, `seed.ts`
- Admin: `app/operacion/{layout,page}.tsx` (nuevos), `components/operation/*` (nuevos), `components/store-status-strip.tsx` (nuevo), `hooks/use-store-status.ts` (nuevo), `lib/api/store.ts` (nuevo), `lib/store-status.ts` (nuevo), `app/layout.tsx`, `app/pos/page.tsx`, `app/pedidos/page.tsx`
- Web: `lib/api/orders.ts`, `components/cart/cart-summary.tsx`
- Tests: `e2e/unit/m6j-store-hours.spec.ts`, `e2e/unit/m6j-control-room.spec.ts`, `e2e/api/m6j-store-operation.contract.spec.ts`, `e2e/support/emulator-fixtures.ts` (nuevos); `e2e/api/orders.contract.spec.ts`, `e2e/api/expenses.contract.spec.ts` (tenant fixture)
- Docs: `docs/architecture/store-operation-contract.md` (nuevo), `contracts/api-contracts.md`, `contracts/firestore-collections.md`, `docs/architecture/customer-order-contract.md`, `roadmap/phase-log.md`

### Contratos afectados
- Mutaciones posteriores a un cierre de caja retornan `409 CONFLICT` y no alteran la jornada cerrada. `getStoreStatus` ya no escribe `storeEvents` ni `settings/storeOperation`.
- `createOrder` / `createPosSale`: nuevo rechazo `409 STORE_CLOSED`. El payload y el documento de pedido no cambian.
- Nuevos paths Firestore: `settings/storeHours`, `settings/storeOperation`, `storeEvents`, `cashCloses`. Rules sin cambios.
- `AppError` acepta `details`; las rutas de orders/POS lo exponen en la respuesta de error.
- Shop → ERP (`contracts/financial-events.md`): sin cambios.

### Validación
```bash
npx playwright test e2e/unit --config=playwright.config.ts      # 78/78
npx playwright test e2e/api --config=playwright.config.ts       # 38/38 contra emulador
npm --workspace packages/shared run build                        # OK
npm --workspace packages/shared run typecheck                    # OK
npm --prefix apps/functions run build                            # OK
./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit     # OK
./node_modules/.bin/tsc -p apps/web/tsconfig.json --noEmit       # OK
git diff --check                                                 # OK
```

Regresiones añadidas para los hallazgos P1/P2: endpoint público sin escrituras, timezone no soportado, auditoría de `resume_schedule` y bloqueo de gasto posterior al cierre.

### Riesgos restantes
- Despliegue sin `settings/storeHours` = tienda cerrada (fail-closed intencional). Crear el horario antes de desplegar.
- Los 7 días quedan activos por defecto; TBB debe confirmar los días de atención reales.
- No hay flujo para saldar pagos `pending`: cerrar caja con pendientes siempre requiere override.
- Endpoints existentes (`createPosSale`, `updateOrderStatus`, `createExpense`) siguen sin auth.
- Los eventos de horario se registran al observarse (polling admin/storefront), no en el segundo exacto del borde.
- QA visual en navegador pendiente (sin sesión admin en el emulador de Auth del navegador).
- La protección de `updateOrderStatus` usa el `operationalDate` persistido en cada pedido; los pedidos legacy sin ese campo no pueden asociarse a una jornada cerrada por esta barrera y requieren migración/normalización antes de producción.

### Próximo paso
- QA manual de `/operacion`, `/pos` y checkout con emulador y usuario admin (`tools/set-admin-claim.mjs`).
- Confirmar con operación los días activos de TBB y ajustar el horario desde `/operacion`.

## 2026-10-15 — Mini-sprint hardening M6J: cierre de caja y frontera temporal

### Correcciones de revisión del PR #73

- El contrato Admin incorpora `ACTIVE_OTHER_ORDERS` y lo presenta como “Pedidos web/WhatsApp activos”. Los pedidos activos de cualquier canal bloquean el cierre y no se pueden saltar con override; los pagos `pending` siguen siendo el único bloqueo anulable mediante motivo auditado.
- `createOrder` y `createPosSale` ahora reenvían el `capturedNow` del repositorio al guard de tienda. Así `operationalDate` y la evaluación de horario usan exactamente el mismo instante, incluso en los límites de horario o del corte de las 05:00.
- La documentación canónica de `docs/architecture/store-operation-contract.md` quedó alineada con el contrato real: bloqueo de todos los pedidos activos, excepción limitada a pagos pendientes y diagrama de la frontera temporal.

### Validación y Release Gate

- Validar en CI el typecheck/build de Functions, Admin y Web, además de las suites unitarias y API del PR #73.
- El emulador local existente no se reinicia durante este mini-sprint para preservar sus datos; la validación API definitiva debe ejecutarse con un proceso de Functions fresco.

## 2026-08-26 — M6H: QA checkout web + formulario cliente POS

### Qué cambió

- Checkout web mantiene `Confirmar pedido` accionable para explicar validaciones y usa el proxy same-origin local por defecto en desarrollo cuando no hay Functions base URL explícita.
- Backend y shared rechazan con `400` un `createOrder` delivery sin dirección; teléfonos delivery inválidos ahora producen `ValidationError` (`400`) en vez de un error genérico (`500`).
- POS reemplaza la sincronización reactiva defectuosa del nombre por modos explícitos `counter`/`details`.
- Borrar nombre o teléfono en pickup ya no repone `Cliente mostrador` dentro del input ni bloquea la venta; el payload conserva un nombre operativo y solo envía teléfono en mo…2656 tokens truncated…s para `tenants/tbb/products` y `tenants/tbb/categories`.
- Sin cambios en contrato de orders, customers, estados, delivery fee ni reglas.

### Validaciones ejecutadas
```bash
npm --prefix packages/shared run build  # OK
npm run seed                            # OK contra emulator
npm run test:e2e:api                    # 7 passed
node tools/test-rules-anon.mjs          # 4/4
```

### Riesgos restantes
- `packages/shared/src/data/tbb/modifiers.ts` mantiene `papas-kaioken-addon` en 1500; no se modificó porque esta fase se acotó a `products.ts` y `categories.ts`.
- Los pedidos demo en `packages/shared/src/data/tbb/orders.ts` mantienen precios históricos; no afectan el cálculo backend de pedidos nuevos.

### Siguiente paso
Validación manual de Nelson en `/tienda/tbb`, `/pos` y `/pedidos` tras seed local.

## 2026-06-06 — Frontend/API wiring audit: fix UI → Functions Emulator

### Módulo
Auditoría de conexión UI → Firebase Functions Emulator. Diagnóstico y patch mínimo para `Failed to fetch` en Brave/Chromium.

### Archivos modificados
- `apps/web/next.config.ts` — agrega `rewrites` proxy same-origin a `/api/functions/:path*` → `http://127.0.0.1:5001/minerp-sentinel/us-central1/:path*`.
- `apps/admin/next.config.ts` — igual que web.
- `apps/web/src/lib/api/orders.ts` — `FUNCTIONS_BASE` usa `/api/functions` cuando `NEXT_PUBLIC_USE_EMULATOR=true`.
- `apps/admin/src/lib/api/orders.ts` — igual que web.

### Decisión
Los helpers frontend ya construían la URL correcta (`http://127.0.0.1:5001/minerp-sentinel/us-central1/...`) y los `.env.local` estaban bien configurados. El backend pasaba E2E y respondía correctamente a `curl` directo. El problema era que el navegador (Brave/Chromium) bloquea cross-origin requests a `127.0.0.1:5001` desde `localhost:3000/3001` por **Private Network Access (PNA)** / **Brave Shields**, causando `TypeError: Failed to fetch`. Los tests E2E no usan el navegador, por eso pasaban. El fix mínimo sin tocar backend es un proxy same-origin en Next.js (`rewrites` + ruta relativa `/api/functions`), evitando CORS y PNA por completo.

### Validaciones ejecutadas
```bash
npm --workspace apps/web run build     # OK
npm --workspace apps/admin run build   # OK
npm run test:e2e:api                   # 5 passed
```
Pruebas manuales vía proxy:
- `POST /api/functions/createOrder` → 201
- `POST /api/functions/createPosSale` → 201
- `PATCH /api/functions/updateOrderStatus?orderId=...` → 200

### Riesgos reales corregidos
1. `Failed to fetch` en storefront al confirmar pedido → corregido via proxy same-origin.
2. `Failed to fetch` en POS al confirmar venta → corregido via proxy same-origin.
3. `Failed to fetch` en `/pedidos` al cambiar estado → corregido via proxy same-origin.

### Riesgos abiertos aceptados
- El proxy solo se activa cuando `NEXT_PUBLIC_USE_EMULATOR=true`. En producción (Vercel) se mantiene `NEXT_PUBLIC_FUNCTIONS_BASE_URL` directo.
- `next.config.ts` rewrites requiere que el servidor Next.js esté corriendo para funcionar (no aplica a static export).

### Contratos afectados
- Ninguno. No se cambiaron schemas, services backend, ni lógica de negocio.

### Siguiente fase recomendada
Live Order Tracking sin login mediante `trackingToken` seguro.

---

## 2026-05-27 — Preparación marcha blanca controlada

### Módulo
Auditoría backend-first y correcciones mínimas para operación real de TBB.

### Archivos modificados
- `apps/admin/src/app/pos/page.tsx` — deshabilita `card` como método de pago (Próximamente); excluye `cancelled` de `totalSalesToday`.
- `apps/web/src/lib/firebase/queries/orders.ts` — completa tipo `AdminOrderCustomer` con `email?`.
- Eliminado `apps/web/src/hooks/use-cart.ts` (archivo muerto, 0 bytes).

### Decisión
El repo está listo para marcha blanca controlada. No se introducen cambios estructurales ni UI grandes. Solo fixes funcionales mínimos que evitan errores operativos.

### Validaciones ejecutadas
```bash
npm --prefix packages/shared run typecheck        # OK
npm --prefix apps/functions run build             # OK
./node_modules/.bin/tsc -p apps/web/tsconfig.json --noEmit    # OK
./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit  # OK
```

### Riesgos reales corregidos
1. POS permitía `card` como método de pago activo → ahora deshabilitado como "Próximamente", coherente con storefront.
2. `totalSalesToday` en POS sumaba órdenes `cancelled` → ahora excluidas.
3. Tipo `AdminOrderCustomer` incompleto (`email` faltante) → corregido.
4. Archivo muerto `use-cart.ts` → eliminado.

### Riesgos abiertos aceptados
- `startOfDay` congelado en POS (reiniciar POS diariamente).
- Seed orders usan schema viejo (`deliveryFee` vs `delivery`) — solo afecta re-seed.
- HEO Chatbot decorativo/no funcional.
- Firestore rules abiertas.
- Cross-sell Papas Kaioken inexistente.
- Cart drawer UX comprimido en mobile.

### Contratos afectados
- `docs/operations/marcha-blanca-checklist.md` — creado.
- `playbooks/repo-rules.md` — actualizado con reglas de marcha blanca.
- `docs/architecture/customer-order-contract.md` — actualizado con validaciones.

### Siguiente fase recomendada
Live Order Tracking sin login mediante `trackingToken` seguro.

---

## Fase anterior
Home público AMON Shop — Frontend

## 2026-05-27 — Home público AMON Shop

### Módulo
Home público (`/`) — frontend only.

### Archivos modificados
- `apps/web/src/app/page.tsx` — reconstruido como AMON Shop Home premium
- `apps/web/src/app/layout.tsx` — metadata actualizada a AMON Shop

### Decisión
AMON Shop es la marca y plataforma principal.
AMON Delivery queda como módulo logístico opcional, no como nombre de marca.

### Rutas relevantes
- `/` — Home público AMON Shop
- `/tienda/tbb` — tienda piloto The Best Burger
- `/pos` — panel operativo
- `/pedidos` — vista live de pedidos

### Contenido
- Hero con título AMON Shop, bajada de producto y microcopy geek.
- CTAs: Explorar tiendas (anchor #stores) y Ir al panel (/pos).
- Card principal: The Best Burger (Valparaíso, activa, con badges y link a /tienda/tbb).
- Cards secundarias: Sushi Zen y Forno Nero como Próximamente.
- Footer con referencia a /pedidos.

### Estética preservada
- Fondo oscuro `#0B0B0B`, verde AMON `#00FF9C`, cards `#141414`.
- Sin dependencias nuevas. Sin blanco puro. Responsive mobile/desktop.

### Contratos afectados
Ninguno. Cambio puramente frontend/UI. No toca backend, Firestore, schemas ni orders/customers.

### Siguiente fase recomendada
Live Order Tracking sin login mediante `trackingToken` seguro
(ver `roadmap/sprint-live-order-tracking.md` y `docs/architecture/live-order-tracking-contract.md`).

---

## Fase anterior
Backend-first stabilization

## 2026-05-08 — AMON Shop Backend/POS/Storefront Operational Phase

### Estado actual
- Backend de orders operativo.
- POS crea ventas reales.
- Storefront crea pedidos reales.
- `/pedidos` recibe stream en vivo.
- Delivery fee corregido bajo regla canónica:
  - `delivery = 1500`
  - `pickup = 0`
- Checkout storefront endurecido:
  - validación de nombre;
  - validación de teléfono chileno;
  - email opcional;
  - dirección requerida solo para delivery;
  - métodos visibles: efectivo y transferencia;
  - tarjeta deshabilitada como `Próximamente`.
- Cross-sell Papas Kaioken visible en carrito cuando corresponde.
- MVP de customers por teléfono implementado.
- Firestore guarda clientes en:
  - `tenants/tbb/customers/{customerId}`
- Firestore guarda pedidos en:
  - `tenants/tbb/orders/{orderId}`
- La fase queda pendiente de commit final porque el árbol actual no está limpio y existen cambios de código fuente sin commitear.

### Contratos de datos confirmados

Order:
- `customerId?: string`
- `customerPhoneNormalized?: string`
- `customer.name`
- `customer.phone`
- `customer.email?`
- `customer.address?`
- `customer.notes?`
- `fulfillmentType: "delivery" | "pickup"`
- `paymentMethod: "cash" | "transfer" | "card" | "pending"` según contrato actual real
- `totals.subtotal`
- `totals.delivery`
- `totals.total`
- `status`

Customer:
- `id / customerId` basado en teléfono normalizado
- `phoneNormalized`
- `name`
- `email` opcional
- `totalOrders`
- `totalSpent`
- `lastOrderAt`
- `lastPaymentMethod`
- `lastFulfillmentType`

### Regla de negocio canónica
- El teléfono chileno normalizado es la identidad mínima del cliente en marcha blanca.
- No existe login de cliente todavía.
- Firebase Auth no se debe introducir aún para clientes finales.
- SumUp queda fuera del MVP.
- Flow será la opción futura para pagos online, pero NO en esta fase.
- Tarjeta queda deshabilitada/`Próximamente` hasta integración Flow.
- El tracking público sin login será fase posterior mediante `trackingToken` seguro, no por búsqueda pública de teléfono/nombre.

### Validaciones técnicas
Estas validaciones deben quedar verdes:

```bash
npm --prefix packages/shared run typecheck
npm --prefix apps/functions run build
./node_modules/.bin/tsc -p apps/admin/tsconfig.json --noEmit
./node_modules/.bin/tsc -p apps/web/tsconfig.json --noEmit
```

### Pendientes próximos
- Ver pedido en vivo sin login mediante `trackingToken`.
- Home AMON Shop pendiente de restaurar/levantar como fase separada.
- Métricas reales y reporting mejorado.
- Optimización UX POS.
- Clientes recurrentes en POS/storefront.
- Flow como integración futura de pagos online.
- Limpieza de artefactos build/tsbuildinfo antes de commit si aparecen.

## Hitos cerrados
- `packages/shared` compila
- `packages/shared` pasa typecheck
- `apps/functions` resuelve `@amon/shared`
- `apps/functions` compila limpio
- se inició migración de web/admin hacia HTTP clients
- se eliminaron mutaciones legacy críticas en parte del árbol
- service account fue movido fuera de la repo local visible

## Hallazgos clave
- el problema principal no era visual, era arquitectónico
- frontend estaba asumiendo responsabilidades de backend
- existía backend, pero parte del flujo no lo usaba
- `packages/shared/lib` contiene build output, no fuente editable
- la fuente de edición real está en `packages/shared/src`

## Hallazgos abiertos (resueltos en fase marcha blanca)
- ✅ `apps/web` typecheck limpio.
- ✅ No quedan writes directos legacy en flujos críticos.
- ✅ Migración backend-first del storefront cerrada.

## Hallazgos abiertos actuales
- `startOfDay` congelado en POS (riesgo operativo bajo si reinicia diario).
- Seed orders usan schema viejo (`deliveryFee` vs `delivery`) — solo afecta re-seed.
- Cross-sell Papas Kaioken inexistente.
- Cart drawer UX comprimido en mobile.
- Firestore rules abiertas.

## Próximo objetivo inmediato
Live Order Tracking sin login mediante `trackingToken` seguro.

## Nota operativa
No endurecer Firestore Rules hasta que:
1. el flujo HTTP backend esté completo
2. el e2e esté validado
3. se confirme que frontend ya no depende de writes directos

## 2026-07-13 — M6F números humanos + menos fricción operativa

### Qué cambió
- Orders web y ventas POS ahora persisten `displayOrderNumber`, `displayCode` y `operationalDate` desde Functions.
- El correlativo humano se genera por tenant y por día operacional con corte `05:00`, sin depender del frontend.
- `/pedidos`, `/pos`, `/metricas` y el checkout web muestran `Pedido #NNN` como identificador principal; el Firestore ID queda secundario.
- POS agrega modo rápido `Cliente mostrador` para ventas pickup sin teléfono, sin crear customer falso.
- `/gastos` precarga `occurredAt` en la hora actual y agrega CTA `Hoy / Ahora`.
- `/metricas` aclara ventas POS abiertas con copy explícito para `0` y para pendientes.

### Por qué cambió
- El ID técnico no sirve para cocina ni entrega.
- Repetir datos en POS ralentizaba la operación presencial.
- Gastos requerían fricción innecesaria para registrar el caso más común: “ahora”.
- El dashboard debía advertir mejor qué ventas POS siguen abiertas.

### Archivos modificados
- `apps/functions/src/lib/operational-order.ts`
- `apps/functions/src/repositories/firestore-orders.repo.ts`
- `apps/functions/src/services/orders.service.ts`
- `apps/functions/src/services/pos.service.ts`
- `apps/functions/src/routes/orders.ts`
- `apps/functions/src/routes/pos.ts`
- `apps/functions/src/schemas/order.shared.ts`
- `apps/functions/src/schemas/create-order.schema.ts`
- `apps/functions/src/schemas/create-pos-sale.schema.ts`
- `packages/shared/src/schemas/order.schema.ts`
- `apps/admin/src/app/pedidos/page.tsx`
- `apps/admin/src/app/pos/page.tsx`
- `apps/admin/src/app/gastos/page.tsx`
- `apps/admin/src/app/metricas/page.tsx`
- `apps/admin/src/lib/orders.ts`
- `apps/admin/src/lib/api/orders.ts`
- `apps/admin/src/lib/firebase/queries/orders.ts`
- `apps/web/src/components/cart/cart-summary.tsx`
- `apps/web/src/lib/orders.ts`
- `apps/web/src/lib/api/orders.ts`
- `apps/web/src/lib/firebase/queries/orders.ts`
- `e2e/api/orders.contract.spec.ts`

### Contratos afectados
- Order Firestore:
  - `displayOrderNumber?: number`
  - `displayCode?: string`
  - `operationalDate?: string`
- POS input:
  - `pickup` permite `customer.phone` vacío
  - `delivery` mantiene `customer.phone` y `customer.address` obligatorios
- Customer upsert:
  - solo se ejecuta si hay teléfono normalizable

### Validación
```bash
npm run build --workspace packages/shared
.\node_modules\.bin\tsc -p packages/shared/tsconfig.json --noEmit
npm run build --prefix apps/functions
npm run build --workspace apps/admin
.\node_modules\.bin\playwright test e2e/api --config=playwright.config.ts
node tools/test-rules-anon.mjs
git diff --check
git status --short
```

### Riesgos restantes
- El correlativo diario depende de `orderCounters` por tenant y no corrige pedidos legacy ya existentes sin `displayCode`.
- `git diff --check` queda verde, pero en Windows Git sigue avisando conversión futura `LF -> CRLF` en varios archivos.
- La validación pedida vía `npm run typecheck --workspace packages/shared` y `npm run test:e2e:api` chocó con el sandbox del runner; se validó con los comandos equivalentes directos del repo.

### Próximo paso
- QA manual sobre emulator para confirmar:
  - número humano visible en web y POS
  - cierre de venta POS intacto
  - gasto nuevo con fecha actual
  - copy final de métricas con `0` y con pendientes

## 2026-10-15 — M6I integridad CLP + comandas operativas

### Qué cambió
- `/gastos`: el monto se interpreta con `parseClpAmount` (nuevo `apps/admin/src/lib/clp.ts`). Acepta `12000`, `12.000`, `1.200.000`; rechaza decimales/ambiguos (`12,50`, `12.5`), vacío, cero y negativos. El input pasó de `type="number"` a `type="text"` con `inputMode="numeric"`, con previsualización `Se registrará $12.000`.
- `/pedidos`: la tarjeta muestra bloque "Preparar" con cada producto y cantidad (snapshot `item.productName`, luego catálogo, luego `productId`) y `customer.notes` como "Obs". El panel lateral usa el mismo resolvedor de nombres.
- `/pos`: "Ventas sin cerrar" muestra el resumen de artículos en una línea.

### Por qué cambió
- QA manual: `12.000` se registró como `$12`. Causa: `<input type="number">` + `Number("12.000") === 12`; el backend persiste fielmente lo que recibe (`z.number().positive()`).
- QA manual: la tarjeta solo decía `3 ítems`; el operador debía abrir el panel lateral para saber qué preparar.

### Archivos modificados
- `apps/admin/src/lib/clp.ts` (nuevo)
- `apps/admin/src/components/order-items-summary.tsx` (nuevo)
- `apps/admin/src/lib/orders.ts`
- `apps/admin/src/app/gastos/page.tsx`
- `apps/admin/src/app/pedidos/page.tsx`
- `apps/admin/src/app/pos/page.tsx`
- `e2e/unit/m6i-clp-ordercards.spec.ts` (nuevo, sin emulador)
- `docs/agent-sessions/2026-10-15/codex-m6i-clp-ordercards.md`

### Contratos afectados
- Ninguno. Sin cambios en API, Functions, shared, Firestore, rules, máquina de estados ni Shop → ERP. Montos persistidos siguen siendo enteros CLP.
- Gastos históricos mal registrados (p. ej. `$12`) NO se corrigen automáticamente.

### Validación
```bash
npx playwright test e2e/unit --config=playwright.config.ts
npm run build --workspace packages/shared
npm run build --prefix apps/functions
npx next build            # en apps/admin y apps/web
node tools/test-rules-anon.mjs
git diff --check
```

### Riesgos restantes
- El backend de `createExpense` sigue aceptando decimales (`z.number().positive()`); la integridad CLP entera hoy depende del frontend.
- No existe estructura de modificadores por ítem persistida; solo se muestran `customer.notes`.
- QA visual/manual pendiente (sin sesión admin en emulador de Auth).

### Próximo paso
- M6J: auditoría de métricas, cierre de caja y distinción venta creada vs dinero recibido.

## 2026-10-15 — M6I follow-up P2: etiquetas de pedidos terminales

### Qué cambió
- `OrderItemsSummary` recibe el estado del pedido.
- Las tarjetas activas (`queued`, `preparing`, `ready`, `on_the_way`) mantienen el encabezado `Preparar`.
- Las tarjetas `delivered` y `cancelled` muestran `Detalle del pedido` para no sugerir preparación duplicada o desperdicio.
- Se añadió una regresión que cubre estados activos y terminales.

### Por qué cambió
- La revisión de PR #70 detectó que la vista `/pedidos` podía mostrar `Preparar` para pedidos ya entregados o cancelados cuando se usaban filtros amplios o terminales.
- El encabezado debe describir la acción operativa real del estado visible.

### Archivos modificados
- `apps/admin/src/components/order-items-summary.tsx`
- `apps/admin/src/app/pedidos/page.tsx`
- `e2e/unit/m6i-clp-ordercards.spec.ts`
- `roadmap/phase-log.md`

### Contratos afectados
- Ninguno. No cambian la máquina de estados, los documentos Firestore, los endpoints ni los flujos de cierre financiero.
- Es una corrección de presentación basada en el estado ya persistido del pedido.

### Validación
```bash
npx playwright test e2e/unit/m6i-clp-ordercards.spec.ts --config=playwright.config.ts
git diff --check
```

- Resultado: 29/29 pruebas aprobadas y `git diff --check` OK.
- `npm --workspace apps/admin run build` quedó inconcluso por falta de salida del proceso; no reportó error antes de ser interrumpido. La validación CI de la PR queda como fuente adicional.

### Riesgos restantes
- El build local de `apps/admin` debe repetirse si CI reporta una regresión de compilación.
- El copy `Preparar` sigue dependiendo de que el estado del pedido sea válido; un estado desconocido usa el comportamiento activo por compatibilidad.

### Próximo paso
- Esperar revisión y checks de PR #71; solicitar aprobación explícita antes de fusionar.
- Después del cierre, iniciar M6J: cierre de caja y horario fail-closed en `America/Santiago`.
- Mini-sprint de hardening post-M6J: el cierre de caja bloquea todos los pedidos activos (web, WhatsApp y POS) para no dejar órdenes atrapadas después de una jornada inmutable; `createOrder` comparte el mismo instante capturado entre `operationalDate` y el guard de tienda; el cierre rechaza fechas calendario imposibles; y una actualización de horario conserva un cierre existente aunque la configuración anterior estuviera inválida. Pendiente validar en CI y abrir PR antes del Release Gate.
## 2026-10-16 — M6J follow-up: precedencia pública de cierre de caja

### Qué cambió
- El aviso público de fechas especiales ahora prioriza el estado terminal `closed` antes de evaluar overrides manuales o el horario configurado.
- Se añadieron regresiones para cierre de caja sin override, con override de cierre y sobre horario especial con mensaje al cliente.

### Por qué cambió
- La revisión de PR #75 encontró que el aviso podía presentar horario o mensaje de una excepción aunque el cierre de caja ya rechazara todos los pedidos.

### Validación
- Pendiente ejecutar pruebas locales del usuario y recibir los checks actualizados de GitHub Actions.

### Release gate
- Sin merge ni despliegue. Ejecutar las pruebas locales antes de continuar con el estudio de UX de métricas.

## 2026-10-26 — BUILD-01: Functions en Node 22 y empaquetado reproducible

### Qué cambió
- Functions y CI pasan de Node.js 20 a 22. Se elimina `@amon/shared` de Functions (no se importaba en runtime).
- El paquete piloto usa el `apps/functions/package-lock.json` commiteado y un manifiesto desplegable sin `scripts`; ya no regenera el lock.
- Guards de empaquetado reproducibles en `tools/test-prepare-firebase-pilot.mjs` (5 casos), ejecutados en `qa.yml`.

### Por qué cambió
- El runtime Node 20 se retira el 2026-10-30. El lock de Functions estaba desalineado (Zod 3). QA y deploy no garantizaban las mismas versiones.
- La revisión de Codex del PR #82 detectó que copiar `"build": "tsc"` al paquete precompilado haría fallar Cloud Build, y pidió actualizar esta documentación.

### Archivos
- Ver `roadmap/build-01-functions-lockfile.md` (detalle completo, validación y riesgos).

### Validación
- Builds de Shared, Functions, Web y Admin; guards 5/5; `npm ci` del paquete autónomo; carga de 15 funciones; `git diff --check`. CI del PR #82: qa, api-contracts ×2 y Security Gate en verde (commit `435787c`); se revalida tras el ajuste de `scripts`.

### Release gate
- Merge antes del 2026-10-30 con CI en verde. Sin despliegue: BUILD-01 no habilita el piloto ni autoriza Blaze.

## 2026-10-26 — SEC-04: lectura privada de pedidos

### Qué cambió
- `getOrder` exige GET, `orderId` válido, `tenantId` explícito y Firebase ID token con membresía activa y permiso `orders.read_private` (nuevo, owner y admin). Autoriza antes de leer Firestore.
- El recibo POS (`getOrderApi`) envía el token del operador.

### Por qué cambió
- `getOrder` devolvía nombre, teléfono y dirección del cliente sin autenticación y con fallback al tenant `tbb`. P0 del Release Backlog v1.

### Archivos
- Ver `roadmap/sprint-sec-04.md` (contrato del endpoint, validación y riesgos).

### Validación
- Typecheck de Shared, Admin y Web; build de Functions; suite e2e compilada (15 contratos nuevos). En vivo con emuladores Auth + Functions: 405, 400 ×3 y 401 ×3 correctos y sin datos del pedido. Contratos con Firestore: pendientes de CI.

### Release gate
- Sin commit, PR ni despliegue hasta auditoría GPT y QA humano. COST-GUARD será el siguiente PR.

## 2026-10-27 — COST-GUARD v1: límites de costo en endpoints públicos

### Qué cambió
- `createOrder`/`createPosSale`: máx. 25 líneas, 50 u/línea, 200 u totales, cuerpo ≤ 16 KB (413), IDs seguros y largos máximos del cliente. Productos leídos una vez por ID distinto; inexistente/inactivo → 400 (antes 500/aceptado).
- `createOrder` valida teléfono y estado de tienda antes de leer productos; el guard transaccional se mantiene.
- Functions: `maxInstances: 5`, `minInstances: 0`, `timeoutSeconds: 30`, `256MiB`, `us-central1`.
- Storefront: sin polling de `getStoreStatus` con la pestaña oculta.

### Por qué cambió
- Un carrito sin límites o un pedido con la tienda cerrada podían generar lecturas ilimitadas sin autenticación, y Functions podía escalar sin tope antes del piloto.

### Archivos
- Ver `roadmap/sprint-cost-guard.md` (matriz de costos, contratos, validación, riesgos y controles pendientes de aprobación).

### Validación
- Builds y typechecks de Shared, Functions, Web y Admin; guards de empaquetado; 99 contratos compilados (19 nuevos). En vivo sin Firestore: 7 rechazos tempranos en 12–16 ms sin accesos a la base. Contratos con Firestore: pendientes de CI.

### Release gate
- Sin commit, PR ni despliegue hasta auditoría GPT y QA humano. No autoriza Blaze.

## 2026-10-27 — ORDER-IDEMPOTENCY v1: una compra, un pedido

### Qué cambió
- `createOrder`/`createPosSale` exigen `idempotencyKey`. El `orderId` se deriva de tenant, canal y clave; el pedido guarda una huella del contenido. La transacción de creación lee el pedido antes del contador y usa `tx.create`. Reintento equivalente → 200 con el original; otro contenido → 409.
- Web y POS generan una clave aleatoria por intento, la conservan en `sessionStorage` mientras el resultado sea incierto y la renuevan al confirmar.

### Por qué cambió
- Reintentos por red, doble envío o concurrencia creaban pedidos duplicados. Era bloqueo del Release Gate desde COST-GUARD.

### Archivos
- Ver `roadmap/sprint-order-idempotency.md` (contrato, matriz de escenarios, costos, validación y riesgos).

### Validación
- Builds y typechecks completos; 105 unitarias aprobadas (9 nuevas); 112 contratos compilados (13 nuevos). En vivo sin Firestore: rechazos por clave inválida sin tocar la base. Contratos con Firestore: pendientes de QA local/CI.

### Release gate
- Sin commit, PR ni despliegue hasta auditoría GPT y QA humano.

### Corrección post-auditoría (O-01, O-02)
- Recuperación tras recarga sin reconstruir la compra: estado del intento en `sessionStorage` sin PII (clave, estado, unidades y total) y verificación de solo lectura `lookupOrderAttempt`. Avisos en la tienda y el POS.
- 409 `IDEMPOTENCY_KEY_REUSED`: se conserva la clave, se bloquea el envío y solo una decisión explícita ("Descartar intento anterior") abre un intento nuevo.
- Validación: 118 unitarias (13 del estado del cliente), 119 contratos compilados. Recarga real de navegador: pendiente de QA manual.

### Corrección post-auditoría (O-03, O-04)
- O-03: cada envío guarda la huella de su carrito (sin PII). Al encontrar el pedido, el checkout se resuelve solo si el carrito actual es el enviado; uno distinto se respeta. Las escrituras asíncronas se condicionan a la clave vigente: un resultado tardío nunca afecta a un intento posterior.
- O-04: `found: false` ya no cierra la incertidumbre; el aviso invita a verificar de nuevo con la misma clave.
- Validación: 128 unitarias (23 del estado), 122 contratos compilados. Navegador: pendiente (método de respuesta realmente perdida documentado).

### Corrección post-auditoría (O-05)
- Respuestas tardías sin efectos. Un éxito o error de un intento que ya no es el vigente no toca carrito, formulario, comprobante ni estado, y no muestra avisos. Un éxito vigente con el carrito cambiado lo conserva. En el POS, el carrito se vuelve a comparar tras leer el comprobante, y una respuesta con la página desmontada queda "sin confirmar" para verificar.
- Carritos históricos ambiguos: no se vacía nada; el envío se bloquea hasta una decisión explícita.
- Validación: 137 unitarias, 17 pruebas de componente en Chromium (nuevas, fuera de CI), 122 contratos compilados. Backend sin cambios.

### Corrección revisión Codex del PR #85 (CR-01 a CR-05)
- CR-01: el POS cierra el intento recién después de leer el comprobante; recargar o salir durante la lectura conserva la clave.
- CR-02: envíos activos por clave en memoria; un 4xx de un envío no borra el intento compartido.
- CR-03: pruebas de navegador integradas con Auth, Firestore y Functions en emuladores; la demora y la pérdida se controlan en la capa de transporte. Se quitaron las pruebas con API falsa.
- CR-04: `truncated` persistente; con historial truncado, la verificación es ambigua.
- CR-05: el aviso de recuperación vive dentro del checkout abierto.
- Validación: 146 unitarias; 122 contratos y 22 pruebas de navegador compiladas. La ejecución con el emulador oficial de Firestore queda pendiente en el PC.

## 2026-11-01 — HOSTING-SPIKE-01: Firebase Hosting estático (resultado favorable, pendiente checklist en PC)

- Web y admin se exportan como sitios estáticos con `NEXT_OUTPUT=export` (opcional; los builds normales no cambian). `/tienda/[slug]` usa `generateStaticParams` (`NEXT_PUBLIC_STORE_SLUGS`, por defecto `tbb`). Una URL explícita de Functions tiene prioridad sobre el proxy de `next dev`.
- `firebase.hosting.json`: dos targets (`web`, `admin`), `cleanUrls`, redirección `/` → `/pedidos` en admin y caché inmutable para `/_next/static/**`.
- Validado con los emuladores oficiales de Hosting, Auth y Functions: rutas, 404, redirección, cabeceras, login y llamada directa a Functions con CORS. Sin errores de JavaScript. La carga de datos con el emulador oficial de Firestore queda pendiente en el PC.
- Detalle y checklist: `roadmap/sprint-hosting-spike.md`.

## 2026-11-02 — DEPLOY-READY-01 Fase A: seguridad y configuración (local, sin commit)

- A1: `tools/build-hosting.mjs` (`npm run build:hosting:web|admin`) valida el entorno efectivo de `next build` (incluido `.env.local`), compila el export con `AMON_BUILD_TARGET=production` y revisa `out/`. `src/lib/public-env.ts` en web/admin elimina del bundle productivo los respaldos `dev`/`minerp-sentinel`/`127.0.0.1`. CI: 28 guards + build con proyecto ficticio.
- A2: CORS por allowlist en las 19 Functions (`onRequestWithCors`); producción solo `AMON_CORS_ALLOWED_ORIGINS`, fail-closed. Contrato: `docs/architecture/cors-contract.md`.
- A3: fallback de tenant en `createOrder`/`getStoreStatus` preparado y NO aplicado (cambio contractual, espera aprobación).
- A4: sin exposición actual (roles solo owner/admin); riesgo futuro al agregar roles.
- A5: `bootstrap-owner.mjs` exige `--project` coherente con el entorno; `set-admin-claim.mjs` solo en emulador.
- Validación: builds, typechecks, 234 unitarias y guards OK. Emulador oficial `firebase.json`: 212 + 2 aprobadas. `firebase.pilot.json`: 212 + 2 aprobadas. Residual Java del emulador de Firestore tras cada corrida en Windows (PID 23080 sin terminar).
- Detalle: `roadmap/sprint-deploy-ready-01.md`.
