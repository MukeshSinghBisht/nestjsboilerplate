# GMS Backend — New Module Prompt Template
**Prepared:** April 20, 2026
**Use this file:** When a BA or PM hands you a new feature/module to build. Fill in the sections marked `[FILL]` before pasting to Copilot or any AI agent.

---

## HOW TO USE THIS TEMPLATE

1. Copy this entire file
2. Fill in every `[FILL]` placeholder
3. Delete any section that does not apply (e.g. no queues needed → delete the Queue section)
4. Paste the completed prompt to Copilot / agent
5. Review generated code against the **NON-NEGOTIABLE RULES** checklist at the bottom

---

## FILLED EXAMPLE (Admin Login)

> Below is how a developer would fill this out for "admin login". Replace with your actual feature.

---

# GMS Backend — Module Implementation Prompt
**Module:** Core → Auth (Admin Login)
**Phase:** 1
**Requested by:** BA Team — "start working on admin login"
**Date:** [today's date]

---

## 1. CONTEXT — what already exists

The base project skeleton is already set up from `nestjs_base_setup_prompt.md`. The following infrastructure is available and must be used:

- `PrismaService` — all writes and transactional reads (`src/prisma/prisma.service.ts`)
- `PrismaReadService` — all list/report queries (`src/prisma/prisma-read.service.ts`)
- `GlobalExceptionFilter` — already wired globally, all errors go through it
- `ResponseInterceptor` — already wired globally, all responses are wrapped in `{ success, data, meta }`
- `TimeoutInterceptor` — 10s global timeout, already wired
- `CorrelationIdMiddleware` — `x-correlation-id` already on every request
- `ErrorCodes` + `ErrorMessages` — in `src/common/errors/` — import from here, never hardcode strings
- `PaginationDto` — in `src/common/dto/pagination.dto.ts` — extend for all list endpoints
- All enums — in `src/common/enums/index.ts`
- BullMQ `notifications` queue, `escalation` queue, `reports` queue — already registered
- `SharedModule` — `@Global()`, available everywhere without re-importing

Do NOT re-create or re-wire any of the above. Do NOT re-define `AppModule`. Do NOT touch `main.ts`.

---

## 2. MODULE BEING BUILT

**Module name:** `CoreModule`
**Sub-feature:** Auth — Admin Login (employee code + password, JWT, single-active-session)
**Location in project:** `src/modules/core/`

This module lives inside the already-existing `src/modules/core/` placeholder folder. Uncomment its import in `app.module.ts`.

---

## 3. PRISMA MODELS TO ADD

Add these models to `prisma/schema.prisma`. Follow the index rule strictly.

```prisma
model UserAccount {
  id              String    @id @default(uuid())
  employee_code   String    @unique  // login identifier for employees
  username        String    @unique
  password        String              // bcrypt hash — never store plaintext
  full_name       String
  mobile          String?
  office_id       String?
  is_active       Boolean   @default(true)
  deleted_at      DateTime?
  created_at      DateTime  @default(now())
  updated_at      DateTime  @updatedAt

  sessions        UserSession[]
  user_roles      UserRole[]

  @@index([employee_code])
  @@index([office_id])
  @@index([created_at])
}

model UserSession {
  id               String    @id @default(uuid())  // this id IS the jti — used directly in JWT payload
  user_account_id  String
  // NOTE: session_token field removed — UserSession.id serves as jti directly.
  // JWT payload: { sub: user.id, jti: session.id }. No separate token column needed.
  status           String    @default("active")  // active | force_expired | logged_out
  ip_address       String?
  user_agent       String?
  last_active_at   DateTime  @default(now())
  query_count      Int       @default(0)
  created_at       DateTime  @default(now())
  expires_at       DateTime

  user_account     UserAccount @relation(fields: [user_account_id], references: [id])

  @@index([user_account_id])
  @@index([status, expires_at])  // queried together on every protected request: WHERE status='active' AND expires_at > now()
  @@index([status, created_at])
}
```

**Index rule reminder:** Every foreign key column and every frequently filtered column (`status`, `created_at`, `employee_code`) must have `@@index`. Migrations without proper indexes will be rejected in code review.

After adding models, run:
```bash
# Local development only:
npx prisma migrate dev --name add_user_accounts_sessions
npx prisma generate
# CI/CD and production: prisma migrate deploy (handled by CI pipeline — never run locally)
```

---

## 4. FILES TO CREATE

```
src/modules/core/
├── core.module.ts
├── auth/
│   ├── auth.controller.ts
│   ├── auth.service.ts
│   ├── auth.module.ts              ← standalone sub-module; CoreModule imports AuthModule
│   ├── strategies/
│   │   ├── local.strategy.ts       ← validates employee_code + password
│   │   └── jwt.strategy.ts         ← validates JWT, loads user + scope
│   └── dto/
│       ├── login.dto.ts
│       └── login-response.dto.ts
```

---

## 5. API ENDPOINTS TO IMPLEMENT

**Controller path + route method rules (Copilot gets both wrong):**
Always specify BOTH `path` AND `version` in the controller decorator:
```typescript
@Controller({ path: 'auth', version: '1' })  // ✅ correct
```
Never use these forms:
```typescript
@Controller({ version: '1' })   // ❌ no path — routes won't resolve
@Controller('auth')              // ❌ no version — breaks URI versioning
```
The `path` maps to the URL segment. `version: '1'` maps to `/api/v1/`. Both are required.

Inside the controller, route methods use ONLY the sub-path — never repeat the controller path:
```typescript
@Post('login')    // ✅ resolves to POST /api/v1/auth/login
@Post('/login')   // ✅ also valid (leading slash is fine)
@Post('auth/login') // ❌ WRONG — resolves to /api/v1/auth/auth/login
```

**Guard usage — exact rule:**
`SessionGuard` extends `JwtAuthGuard` internally. This means JWT decoding and session validation are both done by `SessionGuard` alone.
```typescript
@UseGuards(SessionGuard)             // ✅ on all authenticated endpoints (handles JWT + session)
@UseGuards(SessionGuard, RolesGuard) // ✅ add RolesGuard after when role check also needed
@UseGuards(JwtAuthGuard, SessionGuard) // ❌ WRONG — runs JWT decoding twice
```
`@Public()` decorator is already defined at `src/common/decorators/public.decorator.ts` (created in base setup). It sets metadata key `isPublic: true` via `SetMetadata`. The global `JwtAuthGuard` (which `SessionGuard` extends) already checks this metadata and skips auth when present. Do NOT redefine `@Public()` or bypass guards manually in controller logic — use only `@Public()`.

**Never return Prisma models directly from controllers or services:**
```typescript
return user;               // ❌ includes password, internal fields
return this.mapToDto(user) // ✅ always map to a response DTO
```
Response DTOs are plain object mappings — do NOT rely on class-transformer `plainToClass` for auto-mapping. Map manually:
```typescript
private mapToDto(user: UserAccount): UserResponseDto {
  return { id: user.id, full_name: user.full_name, employee_code: user.employee_code, ... };
  // never spread the whole object — always list fields explicitly
}
```

**Exception throw shape — always structured, never plain strings:**
```typescript
// ✅ correct — GlobalExceptionFilter reads code + message from the body
throw new UnauthorizedException({ code: ErrorCodes.SESSION_EXPIRED, message: ErrorMessages[ErrorCodes.SESSION_EXPIRED] });

// ❌ WRONG — breaks the error contract, client gets { message: 'Session expired' } with no code
throw new UnauthorizedException('Session expired');
```
Throwing plain strings is NOT allowed anywhere in the project.

All responses are auto-wrapped by `ResponseInterceptor` — do not wrap manually.

| Method | Path | Auth | Description |
|--------|------|------|--------------|
| POST | `/api/v1/auth/login` | Public | Employee login — returns JWT + session |
| POST | `/api/v1/auth/logout` | JWT | Invalidate active session |
| GET  | `/api/v1/auth/me` | JWT | Returns current user profile + scope |

**Request / Response shapes:**

`POST /auth/login`
```typescript
// Request body (LoginDto):
{ employee_code: string; password: string; }

// Response data (after ResponseInterceptor wrapping):
{
  access_token: string;     // JWT
  expires_in: number;       // seconds
  user: {
    id: string;
    full_name: string;
    employee_code: string;
    office_id: string | null;
    scope: { scope_type: string; scope_id: string | null; }
    roles: string[];
  }
}
```

---

## 6. BUSINESS LOGIC RULES

Implement exactly these rules — do not invent extras, do not skip any:

1. **Login validation:** Find `UserAccount` by `employee_code` using `findFirst` (NOT `findUnique`). Although `employee_code` is UNIQUE, `findUnique` does not support extra `where` conditions — Prisma will silently ignore additional filters including those injected by soft-delete middleware. Using `findUnique` means soft-deleted users can still log in. Use `findFirst` with explicit `deleted_at: null` instead:
   ```typescript
   // ✅ correct — findFirst allows soft-delete + active check in one query
   const user = await this.prisma.userAccount.findFirst({
     where: { employee_code: dto.employee_code, deleted_at: null, is_active: true },
     select: { id: true, employee_code: true, full_name: true, password: true, is_active: true, office_id: true },
   });
   // ❌ WRONG — findUnique cannot carry extra where conditions; soft-deleted users are returned
   const user = await this.prisma.userAccount.findUnique({ where: { employee_code: dto.employee_code } });
   ```
   If not found → throw structured `UnauthorizedException` with `ErrorCodes.INVALID_CREDENTIALS`. Never reveal *which* field failed.

2. **Password check:** `bcrypt.compare(dto.password, user.password)`. If fails → same `INVALID_CREDENTIALS` error.

   **Timing attack note:** This phase does NOT implement full constant-time protection. A uniform error message is sufficient for Phase 1. To prevent timing side-channels on "user not found", run `bcrypt.compare` against a dummy hash even when the user does not exist:
   ```typescript
   // DUMMY_HASH must be a VALID bcrypt hash. Generate it once with:
   //   require('bcrypt').hashSync('gms_dummy_password_do_not_use', 10)
   // and paste the result below. Do NOT use a made-up string — bcrypt.compare will throw.
   const DUMMY_HASH = '$2b$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lh.G';
   const hash = user ? user.password : DUMMY_HASH;
   const valid = await bcrypt.compare(dto.password, hash);
   if (!user || !valid) throw new UnauthorizedException({ code: ErrorCodes.INVALID_CREDENTIALS, ... });
   ```
   This ensures both code paths take roughly the same time. The dummy hash above is a valid bcrypt hash — replace only by regenerating with `bcrypt.hashSync`.

3. **Single-active-session:** Before creating a new session, set all existing rows with `user_account_id = user.id AND status = 'active'` to `status = 'force_expired'`. Then insert a new `UserSession` row. Use `prisma.$transaction` to do both atomically.

   **Transaction rule — strictly enforced:** Inside a `$transaction` block, ALWAYS use `tx.*` for every operation. NEVER mix `this.prisma.*` and `tx.*` inside the same transaction — mixing them causes partial commits and race conditions:
   ```typescript
   // ✅ correct
   await this.prisma.$transaction(async (tx) => {
     await tx.userSession.updateMany({ ... });  // uses tx
     await tx.userSession.create({ ... });       // uses tx
   });

   // ❌ WRONG — partial commit risk
   await this.prisma.$transaction(async (tx) => {
     await this.prisma.userSession.updateMany({ ... }); // outside tx!
     await tx.userSession.create({ ... });
   });
   ```

   **Race condition note (Phase 1 limitation):**
   Single-active-session enforcement is best-effort in Phase 1. Two concurrent login requests arriving simultaneously may both pass the `updateMany` step and create two active sessions before either sees the other's row.
   - This is **acceptable for Phase 1** — the `expires_at` check and session status check in `SessionGuard` still bound the damage
   - **Phase 2 fix:** add a DB-level unique partial index on `(user_account_id) WHERE status = 'active'`, OR acquire a Redis lock per `user_account_id` during login
   - Do NOT claim single-active-session is fully guaranteed in this phase

4. **JWT payload:** Sign with `jwtService.sign({ sub: user.id, jti: session.id, scope: userScope, roles: roleNames })`. `jti` = `UserSession.id` (the newly created row's id). `scope` = `{ scope_type, scope_id }` derived from user's primary role.

   **JWT payload size rule:**
   - `roles` must be an array of strings (`string[]`) — lightweight identifiers only, never full role objects
   - Do NOT embed permissions, menu lists, or any large arrays in the JWT payload
   - Keep total token size under 2 KB — bloated tokens increase latency on every request

   **JWT expiry + session expiry must always match:**
   Install and use the `ms` package to parse `JWT_EXPIRES_IN` into milliseconds:
   ```bash
   npm install ms
   npm install --save-dev @types/ms
   ```
   ```typescript
   import ms from 'ms';
   const expiresIn = this.configService.get<string>('JWT_EXPIRES_IN', '8h');
   const expiresAt = new Date(Date.now() + ms(expiresIn));
   // Set UserSession.expires_at = expiresAt when creating the session row
   ```
   **NEVER hardcode `expires_at` manually.** Always derive it from `JWT_EXPIRES_IN` via `ms()`. If you change the JWT expiry in `.env`, the session expiry updates automatically. Hardcoding a date or a raw number creates a silent divergence.

5. **JWT strategy:** On every protected request, after decoding JWT, verify that a `UserSession` row exists with `id = jti AND status = 'active' AND expires_at > now()`. If not → throw `UnauthorizedException` with `ErrorCodes.SESSION_EXPIRED`. This is the `SessionGuard` implementation.

   ```typescript
   // SessionGuard check (use PrismaService, not PrismaReadService — this is a security check):
   // Use findFirst (not findUnique) — lets the DB filter by status and expires_at using the @@index([status, expires_at]).
   // findUnique fetches the row by PK then checks status/expires_at in application memory — wastes CPU on every request.
   const session = await this.prisma.userSession.findFirst({
     where: {
       id: jti,
       status: 'active',
       expires_at: { gt: new Date() },
     },
   });
   if (!session) {
     throw new UnauthorizedException({ code: ErrorCodes.SESSION_EXPIRED, ... });
   }
   ```

6. **Logout:** Read `jti` from `req.user.jti` (populated by `JwtStrategy.validate()` — do NOT accept `jti` from request body, params, or headers). Set `UserSession.status = 'logged_out'` using:
   ```typescript
   // Use updateMany (not update) — update throws if the row does not exist (e.g. already deleted).
   // updateMany silently affects 0 rows when the session is already gone, preserving idempotency.
   await this.prisma.userSession.updateMany({
     where: { id: jti },
     data: { status: 'logged_out' },
   });
   // Do NOT filter by status — idempotency means already-inactive sessions silently succeed
   ```
   **Logout must be idempotent** — if the session is already `force_expired`, `logged_out`, or deleted, still return success. Do not throw an error on double-logout.

   **`req.user` safety rule:** `req.user` is trusted ONLY when set by `JwtStrategy.validate()` via `SessionGuard`. Never manually assign, override, or mutate `req.user` in controllers or services. If a controller method does not use `@UseGuards(SessionGuard)`, treat `req.user` as untrusted.

7. **Password writes:** Any service method that creates or updates a password MUST hash it with `bcrypt.hash(password, 10)` before writing. Never write plaintext passwords to the database:
   ```typescript
   // ✅ correct
   const hashed = await bcrypt.hash(dto.password, 10);
   await this.prisma.userAccount.create({ data: { ...dto, password: hashed } });

   // ❌ WRONG
   await this.prisma.userAccount.create({ data: { ...dto } }); // dto.password is plaintext
   ```

8. **Select optimization:** Never return the `password` field from a `UserAccount` query. Always use `select` or `omit` to exclude it:
   ```typescript
   const user = await this.prisma.userAccount.findUnique({
     where: { employee_code },
     select: { id: true, employee_code: true, full_name: true, password: true, is_active: true, office_id: true },
     // ↑ include password ONLY in the login service for bcrypt.compare — never in response DTOs
   });
   ```
   Response DTOs must NEVER include the `password` field.

9. **Soft delete:** `UserAccount` has `deleted_at`. Soft-delete filtering behaviour depends on context:

   | Context | `deleted_at: null` injected? |
   |---------|-----------------------------|
   | Normal `PrismaService` calls: `findMany`, `findFirst` | ✅ automatically |
   | `findUnique` (any context) | ⚠ NOT applied — Prisma ignores extra `where` beyond the unique field. **Never use `findUnique` on soft-deleteable models for auth or data access.** |
   | Inside `$transaction` (the `tx` client) | ❌ NOT applied — `tx` is a raw Prisma client |
   | Raw `$queryRaw` calls | ❌ NOT applied |

   **Mandatory rule:**
   - Outside transactions, `findMany`/`findFirst`: **NEVER** add `where: { deleted_at: null }` manually — it is already injected by middleware
   - Inside a `$transaction` block querying soft-deleteable models: **ALWAYS** write queries in this form:
     ```typescript
     await tx.someModel.findFirst({ where: { ...conditions, deleted_at: null } });
     await tx.someModel.findMany({ where: { ...conditions, deleted_at: null } });
     ```
   - Missing `deleted_at: null` inside a transaction is considered a **critical bug** — it returns soft-deleted records silently

   **EXCEPTION — Auth / security queries:**
   For authentication and security-sensitive lookups (login, session validation, permission checks), **ALWAYS explicitly include `deleted_at: null`** regardless of whether middleware should inject it. Do NOT rely on middleware injection for security logic:
   - Middleware does NOT apply to `findUnique`
   - Middleware does NOT apply inside `$transaction`
   - Security logic must be explicit and deterministic — an implicit injection failing silently is a critical vulnerability
   ```typescript
   // ✅ correct — explicit deleted_at: null in all auth queries
   const user = await this.prisma.userAccount.findFirst({
     where: { employee_code: dto.employee_code, deleted_at: null, is_active: true },
   });
   ```

10. **Throttling:** The global `ThrottlerGuard` is already wired in `AppModule`. Do NOT disable throttling on `/auth/login` — login is the highest-value brute-force target. The existing global limit applies automatically. A per-IP stricter limit is a Phase 2 hardening item.

11. **Session DB hit per request (scaling note):**
    The current `SessionGuard` hits the DB on every authenticated request (one `findFirst` per request). This is correct and intentional for Phase 1 — it guarantees freshness.
    ```typescript
    // TODO (Phase 2 — Performance): Cache session status in Redis.
    // Key: session:{jti}, TTL = remaining JWT lifetime.
    // Validate via Redis first, fall back to DB on miss.
    // Do NOT prematurely optimize — DB-first is intentional for correctness in Phase 1.
    ```

12. **No cascading deletes:**
    ```md
    NEVER add `onDelete: Cascade` to any Prisma relation in this project.
    All deletes must be soft-deletes (deleted_at timestamp) unless a DB admin explicitly approves a hard delete.
    Reason: audit trails, recovery, compliance. A cascade delete silently destroys audit history.
    ```

13. **Brute-force protection (Phase 2 — document now):**
    ```typescript
    // TODO (Phase 2 — Security): Add failed_attempt_count and lock_until columns to UserAccount.
    // Lock the account after 5 consecutive failed login attempts.
    // Reset failed_attempt_count to 0 on successful login.
    // Throw ErrorCodes.ACCOUNT_LOCKED with lock_until timestamp in the error body.
    ```

---

## 7. ERROR HANDLING

Use only `ErrorCodes` from `src/common/errors/error-codes.ts`. Never hardcode string error codes.

| Scenario | Exception class | ErrorCode |
|----------|----------------|-----------|
| User not found or wrong password | `UnauthorizedException` | `INVALID_CREDENTIALS` |
| Session not found or force_expired | `UnauthorizedException` | `SESSION_EXPIRED` |
| Account is_active = false | `UnauthorizedException` | `INVALID_CREDENTIALS` |

Throw pattern:
```typescript
throw new UnauthorizedException({
  code: ErrorCodes.INVALID_CREDENTIALS,
  message: ErrorMessages[ErrorCodes.INVALID_CREDENTIALS],
});
```

The `GlobalExceptionFilter` reads `code` and `message` from the exception body automatically.

**Structured throw is mandatory — plain string throws break the error contract:**
```typescript
// ✅ correct
throw new UnauthorizedException({ code: ErrorCodes.INVALID_CREDENTIALS, message: ErrorMessages[ErrorCodes.INVALID_CREDENTIALS] });

// ❌ WRONG — breaks GlobalExceptionFilter, client gets no error code
throw new UnauthorizedException('Invalid credentials');
```

---

## 8. GUARDS TO IMPLEMENT (complete the stubs)

These guards exist as stubs in `src/common/guards/` (outside the module folder). **You ARE allowed to modify files in `src/common/guards/` for this feature** — this is the one permitted exception to the "do not touch outside module" rule. No other files outside `src/modules/core/` may be changed.

### `session.guard.ts`
```typescript
// Full implementation:
// 1. Extend JwtAuthGuard (so JWT decoding runs first)
// 2. After JWT is decoded, read req.user.jti
// 3. Query: prisma.userSession.findFirst({ where: { id: jti, status: 'active', expires_at: { gt: new Date() } } })
//    Use findFirst (not findUnique) — DB filters by the @@index([status, expires_at]) index
// 4. If null: throw UnauthorizedException(SESSION_EXPIRED)
// 5. Attach session to request: req.session = sessionRow
// IMPORTANT: Use PrismaService (not PrismaReadService) — this is a security gate, not a read query
```

### `auth.module.ts` — required wiring (Copilot frequently misses this)
```typescript
import { PassportModule } from '@nestjs/passport';
import { JwtModule } from '@nestjs/jwt';

@Module({
  imports: [
    PassportModule.register({ defaultStrategy: 'jwt' }),
    JwtModule.registerAsync({
      useFactory: (config: ConfigService) => ({
        // NEVER provide a default for JWT_SECRET — if missing, the app must fail at startup, not sign with undefined
        secret: config.get<string>('JWT_SECRET'),
        signOptions: { expiresIn: config.get<string>('JWT_EXPIRES_IN', '8h') },
      }),
      inject: [ConfigService],
    }),
  ],
  providers: [
    AuthService,
    LocalStrategy,   // ← must be in providers[], not just imported
    JwtStrategy,     // ← must be in providers[], not just imported
  ],
  controllers: [AuthController],
  exports: [AuthService, JwtModule],
})
export class AuthModule {}
// Without PassportModule and both strategies in providers[], guards will silently fail.
```

### `jwt.strategy.ts`
```typescript
// validate() must return:
// { id, employee_code, full_name, office_id, scope, roles, jti }
// Load roles via: prisma.userRole.findMany({ where: { user_account_id: user.id }, include: { role: true } })
// Assumes Role and UserRole models exist (added when RolesModule is implemented).
// For now, return roles: [] and scope default as placeholder — do NOT hallucinate Role/UserRole schema.
// If Role/UserRole models are NOT in schema.prisma yet:
//   return { ..., roles: [], scope: { scope_type: 'global', scope_id: null } }
// This is a STRUCTURAL PLACEHOLDER ONLY.
// It does NOT grant or restrict any access. It must NOT be used for authorization decisions.
// Actual enforcement happens only via RolesGuard and ScopeGuard (stubs in this phase).
// Do NOT assume 'global' means full access — no access control is active until guards are implemented.
```

**Role + Scope models note:** `Role`, `UserRole`, `Permission`, `RolePermission` models are NOT defined in this pass. `jwt.strategy.ts` must query them IF they exist, or return safe empty defaults:
- `roles: []`
- `scope: { scope_type: 'global', scope_id: null }` — **STRUCTURAL PLACEHOLDER ONLY. Does NOT grant or restrict access. Must NOT be used for authorization decisions.**

Do NOT invent or assume their schema — use only what is currently in `prisma/schema.prisma`.

**`PrismaService` vs `PrismaReadService` — global rule (applies to every module):**

| Use | When |
|-----|------|
| `PrismaService` | ALL writes, ALL transactions, ALL security checks (auth, guards, session validation, permission checks) |
| `PrismaReadService` | ONLY non-critical reads: list endpoints, reports, dashboards |

**`PrismaReadService` — hard prohibition:**

`PrismaReadService` is **strictly for:**
- List endpoints
- Reports
- Dashboards

It is **forbidden in:**
- Guards (any guard)
- Auth services
- Session validation
- Permission checks

Violation = security bug. A stale read replica can return an old session row, allowing revoked sessions to pass validation.

**Global prefix assumption:** All route paths in this project assume `app.setGlobalPrefix('api')` and `VersioningType.URI` are configured in `main.ts` (done in base setup). `@Controller({ path: 'auth', version: '1' })` resolves to `/api/v1/auth/...`. Do NOT add `/api/v1` to controller or route paths manually.

**Audit logging:** All auth actions (login, logout) must be logged by the already-wired `AuditLogInterceptor`. The interceptor logs method, url, userId, status, and duration automatically. You do NOT need to add manual logging inside `AuthService` — just ensure the controller does not suppress the interceptor. Never log `password`, `otp`, or `access_token` values in any log statement.

---

## 9. DTO VALIDATION RULES

All DTOs must use `class-validator` decorators. `ValidationPipe` is already global with `whitelist: true, forbidNonWhitelisted: true`.

```typescript
// login.dto.ts
export class LoginDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(50)
  @Matches(/^[A-Z0-9_]+$/, { message: 'employee_code must be uppercase alphanumeric with underscores' })
  // ↑ Reject garbage input early — prevents injection of unexpected characters before DB lookup
  employee_code: string;

  @IsString()
  @IsNotEmpty()
  @MinLength(6)
  @MaxLength(255) // 100 is too short — password managers generate long passwords; 255 is safe
  password: string;
}
```

**Controller rules (both are mandatory):**
- Controllers must NEVER access `PrismaService` or `PrismaReadService` directly. All DB access must go through services.
- Controllers must contain **ZERO business logic**. The only permitted logic is: call a service method, return the result. Any conditional, calculation, or data-shaping logic in a controller is a violation — move it to the service.

**Async rule:** Every `await`-able call must be awaited unless it is explicitly fire-and-forget. Fire-and-forget calls must be annotated:
```typescript
// intentional: async event dispatch, result not needed
void this.notificationsQueue.add(NotificationEvents.LOGIN_ALERT, payload);
```
An unawaited promise that is NOT annotated is a bug — unhandled rejections are swallowed silently.

Do NOT add `@ApiProperty()` decorators yet — Swagger is globally enabled (base setup wires `SwaggerModule`), but DTO annotations are added in a separate documentation pass. Skipping `@ApiProperty()` now is intentional and correct.

**Service design rule (testability):** Keep distinct operations in separate private methods rather than one large inline block. This is not about abstraction — it is about making each step independently testable without restructuring the class later:
```typescript
// ✅ extractable — each step can be unit-tested independently
private async validateUser(employeeCode: string): Promise<UserAccount> { ... }
private async expireExistingSessions(userId: string, tx: Prisma.TransactionClient): Promise<void> { ... }
private buildJwtPayload(user: UserAccount, session: UserSession): JwtPayload { ... }
```

---

## 10. QUEUE EVENTS (if this feature fires any)

This feature fires no direct queue events at login. However, future OTP-reset will use `NotificationEvents.OTP_REQUESTED`. Document the intent with a comment in the service:
```typescript
// TODO (Phase 1 — OTP Reset): dispatch NotificationEvents.OTP_REQUESTED via notificationsQueue
// when password reset OTP is generated. See nestjs_setup_prompt.md §OTP Reset.
```

---

## 11. COMMENTING STANDARD (mandatory)

Apply the commenting standard from `nestjs_base_setup_prompt.md §COMMENTING STANDARD` to every file:

- Every `.ts` file: file-level JSDoc header (what it does, why it exists, constraints)
- Every non-obvious block: inline comment explaining *why*
- Every stub/TODO: `// TODO (PhaseN — ModuleName): what + why deferred`
- Files > 60 lines: `// --- Section Name ---` dividers
- Do NOT comment obvious lines

---

## 12. NON-NEGOTIABLE RULES (checklist — verify before marking done)

Before considering this module complete, every item below must be satisfied:

**Structure**
- [ ] Module folder is `src/modules/core/` — no new top-level folders invented
- [ ] `CoreModule` is imported in `app.module.ts` (uncomment the placeholder line)
- [ ] No new `PrismaClient` instances created — only inject `PrismaService` or `PrismaReadService`
- [ ] No new Redis instances created — use existing queue or `ReportCacheUtil`

**API**
- [ ] All controllers use `@Controller({ path: 'auth', version: '1' })` — both `path` AND `version` always present
- [ ] All authenticated routes use `@UseGuards(SessionGuard)` — NOT `@UseGuards(JwtAuthGuard, SessionGuard)` (SessionGuard extends JwtAuthGuard; stacking both runs JWT decoding twice)
- [ ] No manual response wrapping — `ResponseInterceptor` handles it
- [ ] No Prisma models returned directly — every service method maps to a response DTO
- [ ] No `try/catch` swallowing errors silently — throw NestJS exceptions, let `GlobalExceptionFilter` handle them

**Database**
- [ ] All new Prisma models have `@@index` on every FK and frequently filtered column
- [ ] Write operations use `PrismaService`, list queries use `PrismaReadService`
- [ ] Migration file created with `prisma migrate dev --name <descriptive_name>`
- [ ] `prisma/migrations/` committed to git (never gitignored)

**Business logic**
- [ ] Single-active-session enforcement implemented (force_expire old, insert new, in one `$transaction`)
- [ ] `$transaction` block uses ONLY `tx.*` — never mixes `this.prisma.*` inside a transaction block
- [ ] `UserSession.expires_at` set to `now() + JWT_EXPIRES_IN` — matches JWT expiry exactly
- [ ] `SessionGuard` checks `expires_at > now()` in addition to `status = 'active'`
- [ ] Passwords hashed with `bcrypt.hash(password, 10)` on all create/update paths
- [ ] `password` field excluded from all response DTOs and non-login queries
- [ ] Logout is idempotent — already-inactive sessions return success, not an error
- [ ] Session validated on every protected request via `SessionGuard`
- [ ] Scope object present in JWT payload

**Error handling**
- [ ] Only `ErrorCodes` constants used — no hardcoded strings
- [ ] Errors thrown as NestJS exceptions — not returned as `{ success: false }` from controllers
- [ ] No 500 errors swallowed — all unexpected errors propagate to `GlobalExceptionFilter`

**Comments**
- [ ] Every file has a JSDoc file-level header
- [ ] Every stub has a `// TODO (PhaseN):` comment
- [ ] No silent, uncommented logic blocks

**Formatting**
- [ ] `npm run lint` passes with 0 errors
- [ ] `npm run format` applied before committing
- [ ] Commit message follows Conventional Commits: `feat(auth): add JWT login and session guard`

---

## WHAT NOT TO DO

- Do NOT implement OTP reset in this pass — that is a separate BA requirement
- Do NOT implement `RolesGuard` or `ScopeGuard` fully yet — stubs are enough for this feature
- Do NOT add all 89 Prisma models — only the models listed in Section 3
- Do NOT write tests yet — testing phase is separate
- Do NOT add `@ApiProperty()` decorators — Swagger pass is separate
- Do NOT re-configure `ThrottlerModule`, `BullModule`, or `ConfigModule` — already done in `AppModule`

**Allowed external file changes (only these — nothing else outside the module folder):**
- `prisma/schema.prisma` — add new models only
- `src/app.module.ts` — uncomment the module import line only
- `src/common/guards/` — complete stubs for guards used by this module
- `src/common/errors/error-codes.ts` and `error-messages.ts` — ONLY when adding new `ErrorCode` constants required by this module
- `src/common/enums/index.ts` — ONLY when adding new enum values required by this module

No other files outside `src/modules/core/` may be created or modified.

---

---
---

# BLANK TEMPLATE (copy from here for a new feature)

---

# GMS Backend — Module Implementation Prompt
**Module:** [FILL: e.g. CoreModule → Auth, MastersModule → Geography]
**Sub-feature:** [FILL: e.g. Admin Login, Pincode Management, Consignment Booking]
**Phase:** [FILL: 1 / 2 / 3]
**Requested by:** [FILL: BA Team note or ticket reference]
**Date:** [FILL: today's date]

---

## 1. CONTEXT — what already exists

The base project skeleton is already set up. The following infrastructure is available and must be used — do not re-create any of it:

- `PrismaService` — all writes and transactional reads (`src/prisma/prisma.service.ts`)
- `PrismaReadService` — all list/report/GET queries (`src/prisma/prisma-read.service.ts`)
- `GlobalExceptionFilter` — wired globally
- `ResponseInterceptor` — wired globally, all responses auto-wrapped in `{ success, data, meta }`
- `TimeoutInterceptor` — 10s global timeout, wired globally
- `CorrelationIdMiddleware` — `x-correlation-id` on every request
- `ErrorCodes` + `ErrorMessages` — `src/common/errors/` — import from here only
- `PaginationDto` — `src/common/dto/pagination.dto.ts` — extend for all list endpoints
- All enums — `src/common/enums/index.ts`
- BullMQ queues: `notifications`, `escalation`, `reports` — already registered
- `SharedModule` — `@Global()`, available everywhere

Do NOT re-define `AppModule`, `main.ts`, or any existing provider.

---

## 2. MODULE BEING BUILT

**Module name:** [FILL: e.g. `MastersModule`]
**Sub-feature:** [FILL: e.g. Pincode CRUD]
**Location:** `src/modules/[FILL]/`

This module lives inside the already-existing placeholder folder. Uncomment its import in `app.module.ts`.

---

## 3. PRISMA MODELS TO ADD

[FILL: Paste exact Prisma model definitions here. Follow this template for each model:]

```prisma
model [ModelName] {
  id          String    @id @default(uuid())
  // ... fields
  deleted_at  DateTime?            // soft-delete — PrismaService middleware filters this automatically
  created_at  DateTime  @default(now())
  updated_at  DateTime  @updatedAt

  // INDEX RULE: every FK column and frequently filtered column must have @@index
  @@index([created_at])
  @@index([<fk_column>])           // add one line per FK and filtered column
}
```

After adding models, run:
```bash
# Local development only:
npx prisma migrate dev --name [FILL: descriptive_migration_name]
npx prisma generate
# CI/CD and production: prisma migrate deploy (handled by CI pipeline — never run locally against staging/prod)
```

---

## 4. FILES TO CREATE

[FILL: List only the files that need to be created for this feature. Do not invent extra files.]

```
src/modules/[module]/
├── [module].module.ts
├── [feature]/
│   ├── [feature].controller.ts
│   ├── [feature].service.ts
│   └── dto/
│       ├── create-[feature].dto.ts
│       ├── update-[feature].dto.ts
│       └── [feature]-response.dto.ts     ← optional, only if response shape needs transformation
```

---

## 5. API ENDPOINTS TO IMPLEMENT

[FILL: List each endpoint.]

**Controller path rule (critical — Copilot gets this wrong):**
Always specify BOTH `path` AND `version`:
```typescript
@Controller({ path: '[feature]', version: '1' })  // ✅
@Controller({ version: '1' })                     // ❌ no path
@Controller('[feature]')                          // ❌ no version
```

**Guard usage — exact rule (`SessionGuard` extends `JwtAuthGuard`):**
```typescript
@UseGuards(SessionGuard)               // ✅ on all authenticated endpoints
@UseGuards(SessionGuard, RolesGuard)   // ✅ add RolesGuard when role check also needed
@UseGuards(JwtAuthGuard, SessionGuard) // ❌ WRONG — runs JWT decoding twice
```
`@Public()` (from `src/common/decorators/public.decorator.ts`) bypasses `SessionGuard`. Do NOT redefine it.

**Never return Prisma models directly. Map manually to response DTO:**
```typescript
return this.toDto(record);  // ✅
return record;              // ❌ leaks sensitive fields
```

| Method | Path | Auth | Description |
|--------|------|------|--------------|
| [FILL] | [FILL] | [Public / `@UseGuards(SessionGuard)` / `@UseGuards(SessionGuard, RolesGuard)`] | [FILL] |

**Required for every list endpoint:**
- Accept `PaginationDto` query params (`?page=1&limit=20`)
- Return `{ data: T[], meta: { page, limit, total, totalPages } }` — hoisted by `ResponseInterceptor`
- Use `PrismaReadService` (not `PrismaService`)
- Max `limit` is 100 — enforced by `PaginationDto`

---

## 6. BUSINESS LOGIC RULES

[FILL: List every business rule exactly as given by the BA. Be specific. Do not paraphrase.]

1. [FILL]
2. [FILL]

**Atomic operations:** Any operation that touches more than one table must use `prisma.$transaction(async (tx) => { ... })`.

**Transaction rule — strictly enforced:** Inside a `$transaction` block, use ONLY `tx.*` for every DB call. NEVER mix `this.prisma.*` and `tx.*` — mixing causes partial commits and race conditions:
```typescript
// ✅ correct
await this.prisma.$transaction(async (tx) => {
  await tx.tableA.update({ ... });
  await tx.tableB.create({ ... });
});

// ❌ WRONG — partial commit risk
await this.prisma.$transaction(async (tx) => {
  await this.prisma.tableA.update({ ... }); // outside the transaction!
  await tx.tableB.create({ ... });
});
```

**Password writes:** Any create or update involving a password field MUST hash it first:
```typescript
const hashed = await bcrypt.hash(dto.password, 10);
// then write `hashed`, never `dto.password`
```

**Select discipline:** For any model that has sensitive fields (`password`, `api_key`, `token`), always use `select` to exclude them from queries that don't need them. Never return those fields in response DTOs.

---

## 7. ERROR HANDLING

[FILL: Map every error scenario to an ErrorCode. Only use codes from `src/common/errors/error-codes.ts`. If a new code is needed, add it there first.]

| Scenario | Exception class | ErrorCode |
|----------|----------------|-----------|
| [FILL] | [FILL] | [FILL] |

Throw pattern (use this exact shape — `GlobalExceptionFilter` reads it):
```typescript
throw new [ExceptionClass]({
  code: ErrorCodes.[CODE],
  message: ErrorMessages[ErrorCodes.[CODE]],
});
```

If a new `ErrorCode` is needed that doesn't exist yet, add it to `src/common/errors/error-codes.ts` and `error-messages.ts` first, then use it here.

---

## 8. GUARDS / PERMISSIONS REQUIRED

[FILL: Specify which guards each endpoint needs.]

- `@UseGuards(SessionGuard)` — on all authenticated endpoints
- `@UseGuards(SessionGuard, RolesGuard)` + `@Roles('[role]')` — when a specific role is required
- `@Public()` — on public endpoints (bypasses SessionGuard; defined at `src/common/decorators/public.decorator.ts`)
- Never use `@UseGuards(JwtAuthGuard, SessionGuard)` — SessionGuard already extends JwtAuthGuard

**Scope filtering rule:** Any endpoint that lists records scoped to an organization unit (branch, region, zone) must apply scope filtering. Use the `ScopeGuard` + `scope-filter.util.ts` pattern. Never return all records to a `branch_user` — they must only see their branch's data.

---

## 9. DTO VALIDATION RULES

[FILL: Define key validation rules. All DTOs use `class-validator`. `ValidationPipe` is already global.]

All DTOs must:
- Use `@IsString()`, `@IsNotEmpty()`, `@IsOptional()`, `@IsUUID()`, `@IsEnum()` etc. from `class-validator`
- Use `@Type(() => Number)` for numeric query params (required for `PaginationDto` to work)
- Use `@MaxLength()` on all string fields
- NOT use `@ApiProperty()` yet — Swagger pass is separate

---

## 10. QUEUE EVENTS (if this feature fires any)

[FILL: List any BullMQ events this feature should fire. If none, write "None — no async events for this feature."]

Pattern for dispatching a queue event from a service:
```typescript
// Inject the queue:
@InjectQueue(NOTIFICATION_QUEUE) private readonly notifQueue: Queue

// Dispatch:
await this.notifQueue.add(NotificationEvents.[EVENT_NAME], {
  // payload
});
```

---

## 11. COMMENTING STANDARD (mandatory — apply to every file)

Apply the commenting standard from `nestjs_base_setup_prompt.md §COMMENTING STANDARD`:

- Every `.ts` file: JSDoc file-level header — what it does, why it exists, key constraints
- Non-obvious logic: inline comment explaining *why* (not what)
- Every stub: `// TODO (PhaseN — ModuleName): what to implement + why deferred`
- Files > 60 lines: `// --- Section Name ---` dividers
- Do NOT comment obvious lines

---

## 12. NON-NEGOTIABLE RULES (checklist — verify before marking done)

**Structure**
- [ ] Module is inside `src/modules/[name]/` — no new top-level folders
- [ ] Module imported in `app.module.ts`
- [ ] No new `PrismaClient` instances — only inject `PrismaService` / `PrismaReadService`
- [ ] No new Redis instances — use existing queues or `ReportCacheUtil`

**API**
- [ ] All controllers: `@Controller({ path: '[name]', version: '1' })` — both path and version always present
- [ ] All authenticated routes: `@UseGuards(SessionGuard)` — NOT `@UseGuards(JwtAuthGuard, SessionGuard)` (stacking both runs JWT decoding twice)
- [ ] No manual response wrapping — `ResponseInterceptor` handles it
- [ ] No Prisma models returned directly — every service method maps to a response DTO
- [ ] All list endpoints: use `PrismaReadService`, return `{ data, meta }` shape
- [ ] No `try/catch` swallowing errors silently

**Database**
- [ ] Every new Prisma model: `@@index` on all FK and filtered columns
- [ ] Write operations: `PrismaService`; list/report queries: `PrismaReadService`
- [ ] Migration created and named descriptively
- [ ] `prisma/migrations/` committed to git

**Business logic**
- [ ] All rules from Section 6 implemented — none skipped
- [ ] Multi-table operations use `prisma.$transaction` — and ONLY `tx.*` inside the block
- [ ] Password writes use `bcrypt.hash(password, 10)` — never plaintext
- [ ] Sensitive fields (`password`, `api_key`) excluded from all non-auth query `select`s and all response DTOs
- [ ] Logout / cancel operations are idempotent — already-inactive records return success, not error
- [ ] Scope filtering applied on all list endpoints (no branch_user seeing all records)

**Error handling**
- [ ] Only `ErrorCodes` constants — no hardcoded strings
- [ ] All errors thrown as NestJS exceptions — not returned from controllers

**Comments**
- [ ] Every file has JSDoc header
- [ ] Every stub has `// TODO (PhaseN):` comment
- [ ] No silent uncommented logic blocks

**Formatting**
- [ ] `npm run lint` passes 0 errors
- [ ] `npm run format` applied
- [ ] Commit: `feat([module]): [what was added]`

---

## WHAT NOT TO DO

**Allowed external file changes (only these — nothing else outside the module folder):**
- `prisma/schema.prisma` — add new models only
- `src/app.module.ts` — uncomment the module import line only
- `src/common/guards/` — complete stubs for guards used by this module
- `src/common/errors/error-codes.ts` and `error-messages.ts` — ONLY when adding new `ErrorCode` constants required by this module
- `src/common/enums/index.ts` — ONLY when adding new enum values required by this module

No other files outside `src/modules/[this module]/` may be created or modified.

- Do NOT implement features not listed in Section 5 — scope creep is rejected
- Do NOT add `@ApiProperty()` — Swagger pass is separate
- Do NOT write tests — testing is a separate phase
- Do NOT add all 89 Prisma models — only models in Section 3
- Do NOT re-configure `ThrottlerModule`, `BullModule`, `ConfigModule`, or global middleware
- Do NOT invent new folder conventions — follow the structure in Section 4

---

## REFERENCE FILES

When generating this module, treat these files as authoritative:

| File | Purpose |
|------|---------|
| `prepareddocs/nestjs_base_setup_prompt.md` | All infrastructure standards, commenting rules, non-negotiables |
| `prepareddocs/nestjs_setup_prompt.md` | Full 89-table schema, auth architecture, business rules, all 4 module scopes |
| `developer_docs/additionalfeatures_db_diagram_9april26.md` | Full DB diagram — use for Prisma model definitions |
| `prepareddocs/additionalfeatures/additionalfeatures_solution_details.md` | Feature-level design decisions |
| `src/common/errors/error-codes.ts` | All error codes — extend here if needed |
| `src/common/enums/index.ts` | All TypeScript enums — extend here if needed |
| `prisma/schema.prisma` | Current schema — add new models here only |
