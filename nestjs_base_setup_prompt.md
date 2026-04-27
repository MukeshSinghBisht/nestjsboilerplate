# GMS Backend — NestJS Base Project Setup Prompt

**Prepared:** April 20, 2026
**Purpose:** Scaffold only the base project skeleton. No business logic. No module implementation. Just the foundation that every future module will build on.

---

## WHAT THIS PROMPT DOES

Set up a production-ready **NestJS + Prisma + PostgreSQL + BullMQ + Redis** base project for the GMS logistics backend. The output should be a runnable project skeleton — `npm run start:dev` works, all infrastructure wired, no business logic yet.

---

## COMMENTING STANDARD (apply to every generated file)

Every generated file must follow this commenting standard. Copilot must not produce silent, uncommented code.

### 1. File-level header comment (required on every file)

Every `.ts` file must start with a 1–3 line comment block explaining:

- What this file is
- Why it exists / what problem it solves
- Any non-obvious constraints or rules developers must know

Example:

```typescript
/**
 * PrismaService — wraps PrismaClient with NestJS lifecycle hooks.
 * Handles connect/disconnect and applies soft-delete middleware globally.
 * Add new soft-delete model names to `softDeleteModels` as tables are created.
 */
```

### 2. Non-obvious logic (required inline)

Any line or block that is not self-explanatory must have an inline comment. This includes:

- Why a specific value was chosen (e.g. timeout ms, pool size)
- Why a guard/check exists (e.g. `findUnique` excluded from soft-delete middleware)
- Why something is deferred (e.g. `// TODO (Phase 2): ...`)
- Any NestJS/Prisma/BullMQ behavior that is not obvious from the code

### 3. TODO comments (required on all stubs)

Every stub or placeholder method must have a `// TODO:` comment that states:

- What needs to be implemented
- Which phase or module will implement it
- What inputs/outputs are expected

Format: `// TODO (PhaseN): <what to do> — <why it's deferred>`

Example:

```typescript
// TODO (Phase 1 — CoreModule): validate session_token against user_sessions table.
// Throw UnauthorizedException if token not found or status != 'active'.
```

### 4. Section dividers in large files (required for files > 60 lines)

Use `// --- Section Name ---` dividers to separate logical sections within a file.

Example in `app.module.ts`:

```typescript
// --- Global Config ---
// --- Database ---
// --- Queues ---
// --- Middleware ---
// --- Feature Modules (placeholders) ---
```

### 5. Do NOT over-comment

- Do not comment obvious lines like `return value;` or `constructor() {}`
- Do not repeat what the code already says clearly
- Comments explain *why*, not *what*

---

## TECH STACK

- **Runtime:** Node.js 20+, TypeScript (strict mode)
- **Framework:** NestJS 10+
- **ORM:** Prisma 5+ (NOT TypeORM)
- **Database:** PostgreSQL 15+
- **Queue:** BullMQ + Redis
- **Auth:** `@nestjs/jwt`, `@nestjs/passport`, `passport-jwt`, `passport-local`, `bcrypt`
- **Validation:** `class-validator`, `class-transformer`
- **Config:** `@nestjs/config` with `.env` file
- **Throttling:** `@nestjs/throttler`
- **API:** REST, versioned at `/api/v1/`

---

## FOLDER STRUCTURE TO CREATE

```
gms-backend/
├── src/
│   ├── main.ts
│   ├── app.module.ts
│   │
│   ├── common/
│   │   ├── decorators/
│   │   │   ├── current-user.decorator.ts
│   │   │   ├── roles.decorator.ts
│   │   │   └── idempotency-key.decorator.ts
│   │   ├── guards/
│   │   │   ├── jwt-auth.guard.ts
│   │   │   ├── session.guard.ts
│   │   │   ├── roles.guard.ts
│   │   │   └── scope.guard.ts
│   │   ├── interceptors/
│   │   │   ├── audit-log.interceptor.ts
│   │   │   ├── session-activity.interceptor.ts
│   │   │   ├── response.interceptor.ts
│   │   │   └── timeout.interceptor.ts
│   │   ├── middleware/
│   │   │   └── correlation-id.middleware.ts
│   │   ├── pipes/
│   │   │   └── idempotency.pipe.ts
│   │   ├── filters/
│   │   │   └── global-exception.filter.ts
│   │   ├── errors/
│   │   │   ├── error-codes.ts
│   │   │   └── error-messages.ts
│   │   ├── dto/
│   │   │   └── pagination.dto.ts
│   │   ├── enums/
│   │   │   └── index.ts
│   │   └── utils/
│   │       └── instant-or-async.util.ts
│   │
│   ├── config/
│   │   ├── database.config.ts
│   │   ├── jwt.config.ts
│   │   ├── redis.config.ts
│   │   ├── s3.config.ts
│   │   ├── sms.config.ts
│   │   └── throttler.config.ts
│   │
│   ├── prisma/
│   │   ├── prisma.module.ts
│   │   ├── prisma.service.ts
│   │   └── prisma-read.service.ts
│   │
│   ├── modules/
│   │   ├── core/           ← empty placeholder
│   │   ├── masters/        ← empty placeholder
│   │   ├── operations/     ← empty placeholder
│   │   └── billing/        ← empty placeholder
│   │
│   ├── shared/
│   │   └── shared.module.ts  ← @Global() module exporting reusable providers
│   │
│   ├── queues/
│   │   ├── notification.queue.ts
│   │   ├── report.queue.ts
│   │   └── workers/
│   │       ├── sms.worker.ts
│   │       └── report.worker.ts
│   │
│   ├── reports/
│   │   ├── reports.module.ts         ← empty placeholder, registers ReportWorker
│   │   └── report-cache.util.ts      ← Redis cache utility for report responses
│   │
│   └── storage/
│       └── storage.service.ts
│
├── prisma/
│   └── schema.prisma
│
├── developer_docs/
│   ├── LOCAL_SETUP.md
│   ├── DEVELOPER_GUIDELINES.md
│   ├── INFRA_REQUIREMENTS.md
│   ├── BRANCHING_STRATEGY.md
│   ├── RELEASE_PROMOTION_CHECKLIST.md
│   └── additionalfeatures_db_diagram_9april26.md
│
├── .env.example
├── .env
├── .gitignore
├── .nvmrc
├── package.json
├── tsconfig.json
└── nest-cli.json
```

---

## FILES TO GENERATE

### 1. `package.json` — dependencies and scripts

Use **exact pinned versions** — no `^` or `~` on NestJS, Prisma, BullMQ, or any critical infra package. Unpinned `^` versions silently upgrade on `npm install` and introduce hidden regressions in production.

```json
"dependencies": {
  "@nestjs/common": "10.3.2",
  "@nestjs/core": "10.3.2",
  "@nestjs/platform-express": "10.3.2",
  "@nestjs/config": "3.2.0",
  "@nestjs/jwt": "10.2.0",
  "@nestjs/passport": "10.0.3",
  "@nestjs/throttler": "5.1.2",
  "@nestjs/schedule": "4.0.1",
  "@nestjs/bullmq": "10.1.1",
  "@nestjs/swagger": "7.3.0",
  "bullmq": "5.4.2",
  "ioredis": "5.3.2",
  "swagger-ui-express": "5.0.0",
  "passport": "0.7.0",
  "passport-jwt": "4.0.1",
  "passport-local": "1.0.0",
  "@prisma/client": "5.11.0",
  "class-validator": "0.14.1",
  "class-transformer": "0.5.1",
  "bcrypt": "5.1.1",
  "helmet": "7.1.0",
  "uuid": "9.0.1",
  "reflect-metadata": "0.2.2",
  "rxjs": "7.8.1",
  "joi": "17.12.2"
},
"devDependencies": {
  "prisma": "5.11.0",
  "@types/node": "20.12.2",
  "@types/bcrypt": "5.0.2",
  "@types/passport-jwt": "4.0.1",
  "@types/passport-local": "1.0.38",
  "@types/uuid": "9.0.8",
  "typescript": "5.4.3",
  "ts-node": "10.9.2",
  "ts-node-dev": "2.0.0",
  "@nestjs/cli": "10.3.2",
  "@nestjs/schematics": "10.1.1",
  "@nestjs/testing": "10.3.2",
  "@types/swagger-ui-express": "4.1.6",
  "prettier": "3.2.5",
  "eslint": "8.57.0",
  "@typescript-eslint/eslint-plugin": "7.4.0",
  "@typescript-eslint/parser": "7.4.0",
  "eslint-config-prettier": "9.1.0",
  "eslint-plugin-import": "2.29.1",
  "husky": "9.0.11",
  "lint-staged": "15.2.2",
  "@commitlint/cli": "19.2.2",
  "@commitlint/config-conventional": "19.2.2"
}
```

**ORM note:** Use `@nestjs/bullmq` (NOT `@nestjs/bull`). These are different packages. Do NOT install both — `@nestjs/bullmq` only.

**Upgrading:** When intentionally upgrading a package, pin the new exact version, commit the change, and run the full test suite before merging.

Scripts section (required — do not omit):

```json
"scripts": {
  "start": "node dist/main",
  "start:dev": "ts-node-dev --respawn --transpile-only src/main.ts",
  "build": "nest build",
  "prisma:generate": "prisma generate",
  "prisma:migrate": "prisma migrate dev",
  "prisma:deploy": "prisma migrate deploy",
  "prisma:seed": "ts-node prisma/seed.ts",
  "lint": "eslint \"src/**/*.ts\" --fix",
  "format": "prettier --write \"src/**/*.ts\"",
  "prepare": "husky install"
},
"engines": {
  "node": ">=20 <21",
  "npm": ">=10.0.0"
}
```

**Node version enforcement rules:**

- `>=20 <21` intentionally pins to Node 20.x only. Node 22 is NOT guaranteed compatible — test before widening the range.
- Also create `.nvmrc` containing `20` (see ALSO GENERATE section).
- For strict enforcement (CI and local), add `.npmrc` at project root containing:
  ```
  engine-strict=true
  ```

  This makes `npm install` fail immediately on wrong Node version instead of showing a warning.
- CI pipelines must use `npm ci` (not `npm install`) to guarantee reproducible installs from `package-lock.json`. Commit `package-lock.json` to version control.

---

### 2. `src/main.ts`

- First line: `import 'reflect-metadata';` — required for decorators to work
- Apply NestJS Logger with timestamp format:
  ```typescript
  const app = await NestFactory.create(AppModule, {
    logger: new ConsoleLogger({ timestamp: true }),
  });
  ```

  This gives every log line a timestamp. Do NOT use `Logger.overrideLogger` — the ConsoleLogger option is cleaner in NestJS 10.
- Log Node version at startup (immediately after creating the app):
  ```typescript
  const logger = new Logger('Bootstrap');
  logger.log(`Node version: ${process.version}`);
  logger.log(`App version: ${require('../package.json').version}`);
  ```

  This makes the runtime version visible in every deploy log — critical for debugging environment mismatches.
- Set request body size limit immediately after creating the app:
  ```typescript
  app.use(express.json({ limit: '1mb' }));
  app.use(express.urlencoded({ extended: true, limit: '1mb' }));
  ```

  Import `express` using `import * as express from 'express'` (not `import express from 'express'` — Express does not have a default export in CommonJS). Copilot often uses the wrong import form here, causing a runtime crash.
- Set up Swagger (enabled in all environments; disable in production by gating on `NODE_ENV` if desired):
  ```typescript
  import { DocumentBuilder, SwaggerModule } from '@nestjs/swagger';

  const swaggerConfig = new DocumentBuilder()
    .setTitle('GMS API')
    .setDescription('GMS Logistics Backend — REST API')
    .setVersion('1.0')
    .addBearerAuth()
    .build();
  const document = SwaggerModule.createDocument(app, swaggerConfig);
  // Swagger is disabled in production to avoid exposing API surface
  if (process.env.NODE_ENV !== 'production') {
    SwaggerModule.setup('docs', app, document);
    // Accessible at: http://localhost:3000/docs
  }
  ```

  Add `@nestjs/swagger` decorators (`@ApiTags`, `@ApiOperation`, `@ApiBearerAuth`) to all controllers as they are built. Do NOT use `@ApiProperty` on DTOs yet — add in the module prompts.
- Enable `ValidationPipe` globally:
  ```typescript
  new ValidationPipe({
    whitelist: true,
    forbidNonWhitelisted: true,
    transform: true,
    transformOptions: { enableImplicitConversion: true }, // prevents DTO bugs with query params (page, limit)
  })
  ```
- Enable versioning: `app.enableVersioning({ type: VersioningType.URI })`
- Set global prefix: `api`
- Enable CORS using `ConfigService`:
  ```typescript
  app.enableCors({
    origin: app.get(ConfigService).get<string>('CORS_ORIGIN', 'http://localhost:3000'),
    credentials: true,
  });
  ```

  **Security rule:** `credentials: true` is incompatible with `origin: '*'` in browsers — always use an explicit origin. The default fallback is `http://localhost:3000` for development only. In production, `CORS_ORIGIN` must be set to the actual domain.
- Apply `ResponseInterceptor` globally
- Apply `GlobalExceptionFilter` globally
- Apply `TimeoutInterceptor` globally (see section 9a)
- Add `app.use(helmet())` immediately after `const app = ...` — baseline HTTP security headers
- Add body size limits immediately after helmet: `app.use(express.json({ limit: '1mb' }))` and `app.use(express.urlencoded({ extended: true, limit: '1mb' }))` — prevents memory exhaustion from oversized payloads. Import `express` from `'express'`.
- `app.enableShutdownHooks()` — required for graceful shutdown (Prisma + BullMQ workers already handle their own cleanup, this triggers the NestJS lifecycle)
- Use NestJS built-in `Logger` (`new Logger('Bootstrap')`) for startup messages — do NOT add pino/winston yet
- All log calls throughout the project must use `new Logger(ClassName.name)` and follow the format `[ClassName] message`. Example: `[Bootstrap] Server started on port 3000`, `[SmsWorker] Job failed: otp.requested`
- Listen on `process.env.PORT` (default 3000)

---

### 3. `src/app.module.ts`

Import and configure:

- `ConfigModule.forRoot` with **Joi environment validation** — missing env vars must cause startup failure, not silent runtime bugs:

  ```typescript
  import * as Joi from 'joi';

  ConfigModule.forRoot({
    isGlobal: true,
    envFilePath: '.env',
    validationSchema: Joi.object({
      NODE_ENV: Joi.string().valid('development', 'production', 'test').default('development'),
      PORT: Joi.number().default(3000),

      DATABASE_URL: Joi.string().required(),
      DATABASE_READ_URL: Joi.string().required(),

      JWT_SECRET: Joi.string().min(16).required(),
      JWT_EXPIRES_IN: Joi.string().default('8h'),

      REDIS_HOST: Joi.string().required(),
      REDIS_PORT: Joi.number().default(6379),
      REDIS_PASSWORD: Joi.string().allow('').optional(),

      CORS_ORIGIN: Joi.string().required(),

      THROTTLE_PUBLIC: Joi.number().default(60),
      THROTTLE_AUTHENTICATED: Joi.number().default(300),
    }),
    validationOptions: { abortEarly: true }, // fail on first missing var — easier to debug
  })
  ```

  **Why this matters:** Without schema validation, a missing `JWT_SECRET` or `DATABASE_URL` causes the app to boot successfully and fail mid-request with a cryptic error. Joi validation fails the process at startup with a clear message: `"JWT_SECRET" is required`.
- `ScheduleModule.forRoot()` — required for cron jobs (report refresh, cleanup). Import from `@nestjs/schedule`.
- `ThrottlerModule` wired exactly as:

  ```typescript
  ThrottlerModule.forRootAsync({
    useFactory: (config: ConfigService) => ({
      throttlers: [
        {
          ttl: 60000, // milliseconds — NestJS v10 ThrottlerModule expects ms in this config shape
          limit: config.get<number>('THROTTLE_PUBLIC', 60),
        },
      ],
    }),
    inject: [ConfigService],
  })
  ```
- `BullModule.forRootAsync()` wired exactly as — **use `BullModule` from `@nestjs/bullmq`**, NOT from `@nestjs/bull`:

  ```typescript
  import { BullModule } from '@nestjs/bullmq';
  ```

  ```typescript
  BullModule.forRootAsync({
    useFactory: (configService: ConfigService) => ({
      connection: {
        host: configService.get<string>('REDIS_HOST', 'localhost'),
        port: configService.get<number>('REDIS_PORT', 6379),
        password: configService.get<string>('REDIS_PASSWORD') || undefined,
      },
    }),
    inject: [ConfigService],
  })
  ```

  **Redis single-connection rule:** This `BullModule.forRootAsync` connection is the **only** Redis connection config that should be defined for queues. Workers (`SmsWorker`, `ReportWorker`) and `ReportCacheUtil` each create their own `ioredis` connections — that is intentional and correct because BullMQ workers need a dedicated connection per the BullMQ spec. However, do NOT create additional Redis connections anywhere else. Any new service that needs Redis must either use `ReportCacheUtil` or request a shared `RedisService` (to be added to `SharedModule` in Phase 2).
- `BullModule.registerQueue({ name: NOTIFICATION_QUEUE }, { name: ESCALATION_QUEUE }, { name: REPORT_QUEUE })` — import queue name constants from `src/queues/notification.queue.ts` and `src/queues/report.queue.ts`
- `PrismaModule` (global — see item 4a below)
- `AppController` in the `controllers: [AppController]` array — do not omit this, Copilot may skip it
- Workers (`SmsWorker`, `ReportWorker`) registered as providers inside `AppModule` or a dedicated `QueueModule`
- `CorrelationIdMiddleware` applied globally via `configure(consumer: MiddlewareConsumer)` in `AppModule`
- `SharedModule` imported
- Placeholder imports for `CoreModule`, `MastersModule`, `OperationsModule`, `BillingModule` — leave as commented-out lines so they can be uncommented later

---

### 3a. `src/prisma/prisma.module.ts`

```typescript
import { Global, Module } from '@nestjs/common';
import { PrismaService } from './prisma.service';
import { PrismaReadService } from './prisma-read.service';

@Global()
@Module({
  providers: [PrismaService, PrismaReadService],
  exports: [PrismaService, PrismaReadService],
})
export class PrismaModule {}
```

**Usage rule (enforce as a comment in the module file):**

- `PrismaService` → all writes and transactional reads
- `PrismaReadService` → ONLY for list/report/GET endpoints
- Never use `PrismaReadService` in a write path

**Transaction pattern:** For operations that must be atomic (e.g. booking creation + CNNO pop + tracking status insert), use:

```typescript
await this.prisma.$transaction(async (tx) => {
  // use `tx` in place of `this.prisma` for all operations inside the transaction
  const cnno = await tx.cnnoPool.findFirst({ where: { ... } });
  await tx.consignment.create({ ... });
  // if any operation throws, the entire transaction is rolled back automatically
});
```

Do NOT call `this.prisma.$transaction` from a controller — always encapsulate in a service method. Full `TransactionService` wrapper is a Phase 2 task.

---

### 3b. `src/shared/shared.module.ts`

```typescript
import { Global, Module } from '@nestjs/common';
import { ReportCacheUtil } from '../reports/report-cache.util';

@Global()
@Module({
  providers: [ReportCacheUtil],
  exports: [ReportCacheUtil],
})
export class SharedModule {}
```

Add more providers here as the project grows (e.g. `StorageService`, `SmsService`). Being `@Global()` means any module can inject these without re-importing `SharedModule`.

---

### 3b. `src/app.controller.ts` — health check

```typescript
import { Controller, Get } from '@nestjs/common';
import { InjectQueue } from '@nestjs/bullmq';
import { Queue } from 'bullmq';
import { PrismaService } from '../prisma/prisma.service';
import { Public } from '../common/decorators/public.decorator';
import { NOTIFICATION_QUEUE } from '../queues/notification.queue';

@Controller({ version: '1' })
export class AppController {
  constructor(
    private readonly prisma: PrismaService,
    @InjectQueue(NOTIFICATION_QUEUE) private readonly notifQueue: Queue,
  ) {}

  @Public()
  @Get('health')
  async health() {
    // DB connectivity check
    let dbStatus = 'connected';
    try {
      await this.prisma.$queryRaw`SELECT 1`;
    } catch {
      dbStatus = 'disconnected';
    }

    // Redis connectivity check via BullMQ queue client
    let redisStatus = 'connected';
    try {
      await this.notifQueue.client.then((c) => c.ping());
    } catch {
      redisStatus = 'disconnected';
    }

    const allOk = dbStatus === 'connected' && redisStatus === 'connected';
    return {
      status: allOk ? 'ok' : 'degraded',
      db: dbStatus,
      redis: redisStatus,
      timestamp: new Date().toISOString(),
    };
  }

  @Public()
  @Get()
  root() {
    return { status: 'ok', timestamp: new Date().toISOString() };
  }
}
```

- `GET /api/v1/health` checks real DB and Redis connectivity — returns `degraded` (not `ok`) if either is down
- `GET /api/v1/` is a simple liveness probe — no dependency checks
- Both decorated with `@Public()` — no auth required
- Liveness probe (`/`) → use for Kubernetes `livenessProbe`; health check (`/health`) → use for `readinessProbe`
- After `ResponseInterceptor` wrapping, health returns `{ "success": true, "data": { "status": "ok", "db": "connected", "redis": "connected", "timestamp": "..." } }`

**All controllers in this project must use `@Controller({ version: '1' })` — never `@Controller('path')` alone.**

---

### 4. `prisma/schema.prisma`

- `datasource db`: provider = `postgresql`, url = `env("DATABASE_URL")`
- `generator client`: provider = `prisma-client-js`
- Add **only these 3 starter models** as examples (the real 89 tables will be added module by module):

```prisma
model UserAccount {
  id          String   @id @default(uuid())
  username    String   @unique
  password    String
  is_active   Boolean  @default(true)
  deleted_at  DateTime?
  created_at  DateTime @default(now())
  updated_at  DateTime @updatedAt
}

model Office {
  id                    String   @id @default(uuid())
  name                  String
  office_type           String
  reporting_to_office_id String?
  deleted_at            DateTime?
  created_at            DateTime @default(now())
  updated_at            DateTime @updatedAt
}

model Pincode {
  id               String   @id @default(uuid())
  pincode          String   @unique
  is_oda           Boolean  @default(false)
  pincode_category String
  deleted_at       DateTime?
  created_at       DateTime @default(now())
  updated_at       DateTime @updatedAt
}

// --- Reporting infrastructure (used from Phase 1 onwards) ---

// Tracks async report jobs so clients can poll for completion
model ReportRun {
  id            String    @id @default(uuid())
  report_type   String    // e.g. 'consignment_summary', 'billing_export', 'complaint_sla'
  requested_by  String    // user_account_id
  params        Json      // the filter params used to generate this report
  status        String    @default("queued") // queued | processing | ready | failed
  file_url      String?   // S3 URL of the generated file (CSV/PDF), set when ready
  error         String?   // error message if failed
  retry_count   Int       @default(0)   // incremented on each retry; useful for debugging stuck jobs
  started_at    DateTime?               // stamped when worker picks up the job
  created_at    DateTime  @default(now())
  completed_at  DateTime?

  @@index([requested_by])
  @@index([status, created_at])
}

// Precomputed daily aggregates per office — updated by background job every 5 min
// Add more metric columns as business needs emerge
model DailyMetric {
  id              String   @id @default(uuid())
  office_id       String?  // null = organisation-wide aggregate
  date            DateTime @db.Date
  bookings_count  Int      @default(0)
  delivered_count Int      @default(0)
  rto_count       Int      @default(0)
  pending_count   Int      @default(0)
  updated_at      DateTime @updatedAt

  @@unique([office_id, date])
}
```

Add a comment block at the top:

```
// GMS Database Schema — Prisma
// Full 89-table schema will be added progressively by module.
// Current: starter models only. See developer_docs/additionalfeatures_db_diagram_9april26.md for full schema.
//
// INDEX RULE (mandatory for all tables added to this schema):
// Every table MUST define @@index for:
//   - created_at (for time-range queries and pagination ordering)
//   - All foreign key columns (office_id, user_id, customer_id, etc.)
//   - Frequently filtered columns (status, date, pincode)
// Report-facing tables without proper indexes = table scans on the replica = system degradation.
// Add indexes in the same migration that creates the table — never defer them.
```

---

### 5. `src/prisma/prisma.service.ts`

Use this exact implementation:

```typescript
import { Injectable, OnModuleInit, OnModuleDestroy } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit, OnModuleDestroy {
  constructor() {
    super();
    // Soft-delete middleware — expand softDeleteModels list as new tables are added
    this.$use(async (params, next) => {
      const softDeleteModels = ['UserAccount', 'Office', 'Pincode'];
      if (
        softDeleteModels.includes(params.model) &&
        ['findMany', 'findFirst'].includes(params.action) // findUnique intentionally excluded
      ) {
        if (!params.args) params.args = {};
        if (!params.args['where']) params.args['where'] = {};
        if (params.args['where']['deleted_at'] === undefined) {
          params.args['where']['deleted_at'] = null;
        }
      }
      return next(params);
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect(); // prevents hanging connections in dev and test
  }
}
```

- `onModuleDestroy` is required — without it connections hang in Jest tests and on nodemon restarts.

---

### 6. `src/prisma/prisma-read.service.ts`

**AWS RDS/Aurora note:** AWS does NOT automatically route reads to a read replica at the ORM level. Even with Aurora reader endpoints, Prisma does not split reads/writes on its own. `PrismaReadService` MUST be used explicitly by developers for all list/report queries. The replica URL is just a different connection string — the routing discipline is entirely in the application code.

Use this exact constructor pattern:

```typescript
import { Injectable, OnModuleInit } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaReadService extends PrismaClient implements OnModuleInit {
  constructor(private configService: ConfigService) {
    super({
      datasources: {
        db: {
          url: configService.get<string>('DATABASE_READ_URL'),
        },
      },
    });
    // Same soft-delete middleware as PrismaService
    this.$use(async (params, next) => {
      const softDeleteModels = ['UserAccount', 'Office', 'Pincode'];
      if (softDeleteModels.includes(params.model) && ['findMany', 'findFirst'].includes(params.action)) {
        if (!params.args) params.args = {};
        if (!params.args['where']) params.args['where'] = {};
        if (params.args['where']['deleted_at'] === undefined) {
          params.args['where']['deleted_at'] = null;
        }
      }
      return next(params);
    });
  }

  async onModuleInit() {
    await this.$connect();
  }

  async onModuleDestroy() {
    await this.$disconnect(); // prevents read-replica connection leak in tests and hot reload
  }
}
```

- Used ONLY for list/report GET queries — never in write paths

---

### 7. `src/common/interceptors/response.interceptor.ts`

Wrap all successful responses in:

```typescript
{
  success: true,
  data: <original response>,
  meta: <pagination meta if present, else omitted>
}
```

Edge case rules:

- If the controller returns `undefined` or `void`, set `data: null` — never emit `data: undefined`
- If the controller returns an object with a `data` key and a `meta` key (paginated response), hoist `meta` to the top level: `{ success: true, data: res.data, meta: res.meta }` — do not double-nest
- Do NOT wrap responses that are already `{ success, data }` shaped (check for `success` key to detect this)
- **Paginated responses MUST follow the shape `{ data: T[], meta: { page, limit, total, totalPages } }`** — do not support alternate keys like `items`. This is the only accepted paginated shape across the entire project.

---

### 8. `src/common/filters/global-exception.filter.ts`

Catch all exceptions and return:

```typescript
{
  success: false,
  error: {
    code: string,   // e.g. 'VALIDATION_ERROR', 'UNAUTHORIZED', 'INTERNAL_ERROR'
    message: string
  }
}
```

- Map `HttpException` → correct HTTP status
- Map unknown errors → 500 with `INTERNAL_ERROR`
- Log all 5xx errors with NestJS `Logger` and stack trace
- **ValidationPipe errors** — NestJS throws `BadRequestException` with `response.message` as a string array of constraint violations. Map these explicitly:
  ```typescript
  // When exception is BadRequestException and response.message is an array:
  code: 'VALIDATION_ERROR'
  message: Array.isArray(response.message)
    ? response.message.join('; ')
    : response.message
  ```

  This ensures the client always gets a readable string, not a raw array.

---

### 9. `src/common/interceptors/audit-log.interceptor.ts`

Skeleton only — do not implement full DB write yet (audit_logs table is Phase 3):

- Log to console for now: method, url, user id, status, duration
- **Exclude these routes entirely** (do not log request body):
  - `POST /api/v1/auth/login`
  - `POST /api/v1/auth/reset-password`
  - `POST /api/v1/auth/verify-otp`
- Strip these fields from any logged body: `password`, `otp`, `token`, `key_hash`, `captcha`
- **For ALL write endpoints (POST/PUT/PATCH/DELETE): do NOT log the full request body in production** (`NODE_ENV === 'production'`). In production, log only: method, url, user id, status code, duration. Body logging is development-only.

---

### 9a. `src/common/interceptors/timeout.interceptor.ts`

Global request timeout — prevents slow DB queries or stuck workers from hanging the HTTP connection:

```typescript
import { Injectable, NestInterceptor, ExecutionContext, CallHandler, RequestTimeoutException } from '@nestjs/common';
import { Observable, throwError, TimeoutError } from 'rxjs';
import { catchError, timeout } from 'rxjs/operators';

@Injectable()
export class TimeoutInterceptor implements NestInterceptor {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    return next.handle().pipe(
      timeout(10000), // 10 seconds global default — tuned down from 30s but allows for DB load spikes
      catchError((err) => {
        if (err instanceof TimeoutError) {
          return throwError(() => new RequestTimeoutException('Request timed out'));
        }
        return throwError(() => err);
      }),
    );
  }
}
```

- Applied globally in `main.ts`
- **10s is intentional:** 5s is too aggressive under DB load — legitimate queries on large tables (especially for reports) can take 3-7s. 10s prevents false timeouts while still protecting against stuck connections.
- Report endpoints that intentionally run longer must use the `instantOrAsync` pattern (return HTTP 202 before the timeout fires)
- Per-route override: controllers can override the global timeout by applying `TimeoutInterceptor` directly with a custom value: `@UseInterceptors(new TimeoutInterceptor(30000))`
- **Future-proofing:** The `TimeoutInterceptor` should also support a `@SetMetadata('timeout', ms)` decorator override so individual routes can declare their own timeout without wrapping. Implement this when the first route needs it — do not over-engineer now. Pattern:
  ```typescript
  // In the interceptor, read metadata before applying timeout:
  const routeTimeout = this.reflector.get<number>('timeout', context.getHandler()) ?? 10000;
  return next.handle().pipe(timeout(routeTimeout), ...);
  ```

---

### 9b. `src/common/middleware/correlation-id.middleware.ts`

Attaches a unique request ID to every request. Critical for tracing logs across services.

```typescript
import { Injectable, NestMiddleware } from '@nestjs/common';
import { Request, Response, NextFunction } from 'express';
import { v4 as uuidv4 } from 'uuid';

export const CORRELATION_ID_HEADER = 'x-correlation-id';

@Injectable()
export class CorrelationIdMiddleware implements NestMiddleware {
  use(req: Request, res: Response, next: NextFunction) {
    const correlationId = (req.headers[CORRELATION_ID_HEADER] as string) || uuidv4();
    req.headers[CORRELATION_ID_HEADER] = correlationId;
    res.setHeader(CORRELATION_ID_HEADER, correlationId); // echo back in response
    next();
  }
}
```

Apply in `AppModule`:

```typescript
configure(consumer: MiddlewareConsumer) {
  consumer.apply(CorrelationIdMiddleware).forRoutes('*');
}
```

All log statements in interceptors and workers should include `req.headers['x-correlation-id']` where available. In audit-log interceptor, log the `correlationId` alongside method/url/status.

---

### 9c. `src/common/errors/error-codes.ts`

Centralized error code constants. Import from here — never hardcode string error codes inline.

```typescript
export const ErrorCodes = {
  // Auth
  UNAUTHORIZED: 'UNAUTHORIZED',
  SESSION_EXPIRED: 'SESSION_EXPIRED',
  INVALID_CREDENTIALS: 'INVALID_CREDENTIALS',
  OTP_EXPIRED: 'OTP_EXPIRED',
  OTP_ALREADY_USED: 'OTP_ALREADY_USED',
  IDEMPOTENCY_KEY_REQUIRED: 'IDEMPOTENCY_KEY_REQUIRED',

  // Validation
  VALIDATION_ERROR: 'VALIDATION_ERROR',
  NOT_FOUND: 'NOT_FOUND',
  CONFLICT: 'CONFLICT',
  FORBIDDEN: 'FORBIDDEN',

  // Business
  PINCODE_NOT_SERVICEABLE: 'PINCODE_NOT_SERVICEABLE',
  CNNO_POOL_EXHAUSTED: 'CNNO_POOL_EXHAUSTED',
  ENTITY_BLOCKED: 'ENTITY_BLOCKED',
  RATE_CARD_NOT_FOUND: 'RATE_CARD_NOT_FOUND',
  MANIFEST_ALREADY_DISPATCHED: 'MANIFEST_ALREADY_DISPATCHED',

  // System
  INTERNAL_ERROR: 'INTERNAL_ERROR',
  REQUEST_TIMEOUT: 'REQUEST_TIMEOUT',
  REPORT_QUEUED: 'REPORT_QUEUED',
} as const;

export type ErrorCode = typeof ErrorCodes[keyof typeof ErrorCodes];
```

### `src/common/errors/error-messages.ts`

```typescript
import { ErrorCodes } from './error-codes';

export const ErrorMessages: Record<string, string> = {
  [ErrorCodes.UNAUTHORIZED]: 'Authentication required.',
  [ErrorCodes.SESSION_EXPIRED]: 'Your session has expired. Please log in again.',
  [ErrorCodes.INVALID_CREDENTIALS]: 'Invalid employee code or password.',
  [ErrorCodes.OTP_EXPIRED]: 'OTP has expired. Please request a new one.',
  [ErrorCodes.OTP_ALREADY_USED]: 'OTP has already been used.',
  [ErrorCodes.PINCODE_NOT_SERVICEABLE]: 'This pincode is not serviceable.',
  [ErrorCodes.CNNO_POOL_EXHAUSTED]: 'No consignment numbers available. Please contact admin.',
  [ErrorCodes.ENTITY_BLOCKED]: 'This entity is currently blocked.',
  [ErrorCodes.INTERNAL_ERROR]: 'An unexpected error occurred. Please try again.',
  [ErrorCodes.REQUEST_TIMEOUT]: 'Request timed out. Please try again.',
};

// Usage in a service:
//   throw new BadRequestException({ code: ErrorCodes.PINCODE_NOT_SERVICEABLE, message: ErrorMessages[ErrorCodes.PINCODE_NOT_SERVICEABLE] });
// The GlobalExceptionFilter reads code + message from the exception body automatically.
```

---

### 10. `src/common/interceptors/session-activity.interceptor.ts`

Skeleton only — stub the logic with a TODO comment:

```typescript
// TODO: On each authenticated request:
// 1. UPDATE user_sessions SET last_active_at = NOW(), query_count = query_count + 1
//    WHERE session_token = <token from JWT> AND status = 'active'
// Implement when UserSession model is added in CoreModule.
```

---

### 11. `src/common/guards/jwt-auth.guard.ts`

Standard NestJS JWT guard extending `AuthGuard('jwt')`. Add `IS_PUBLIC_KEY` metadata check so routes decorated with `@Public()` skip auth.

Also create `src/common/decorators/public.decorator.ts`:

```typescript
import { SetMetadata } from '@nestjs/common';
export const IS_PUBLIC_KEY = 'isPublic';
export const Public = () => SetMetadata(IS_PUBLIC_KEY, true);
```

The `AppController` health endpoint must be decorated with `@Public()` so it does not require auth.

---

### 12. `src/common/guards/session.guard.ts`

Skeleton — stub with TODO:

```typescript
// TODO: After JWT validation, check user_sessions table:
// - Find row WHERE session_token = JWT.jti AND status = 'active'
// - If not found or status != 'active': throw UnauthorizedException('Session expired')
// Implement when UserSession Prisma model is available.
```

---

### 13. `src/common/guards/roles.guard.ts`

Skeleton — reads `@Roles()` decorator metadata, stub permission check with TODO.

---

### 14. `src/common/guards/scope.guard.ts`

Skeleton — stub with TODO:

```typescript
// TODO: Read scope_type and scope_id from JWT payload.
// Attach to request as req.userScope for use in service-layer scope filters.
// Full enforcement via Prisma middleware when models are added.
```

---

### 15. `src/common/pipes/idempotency.pipe.ts`

No-op pass-through for now — **do NOT inject Redis** (Redis service is not formally defined yet, injection will fail):

```typescript
@Injectable()
export class IdempotencyPipe implements PipeTransform {
  transform(value: any) {
    // TODO (Phase 2): Idempotency enforcement via Redis
    // Key: idempotency:{user_id}:{endpoint_path}:{Idempotency-Key header}
    // TTL: 24h
    // Duplicate → return cached response HTTP 200
    // Missing header on required endpoint → throw 422 IDEMPOTENCY_KEY_REQUIRED
    // No Redis injection here until RedisService is formally provided.
    return value;
  }
}
```

---

### 16. `src/common/dto/pagination.dto.ts`

```typescript
export class PaginationDto {
  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  page?: number = 1;

  @IsOptional()
  @Type(() => Number)
  @IsInt()
  @Min(1)
  @Max(100)
  limit?: number = 20;
}
```

---

### 17. `src/common/enums/index.ts`

Export all TypeScript enums:

```typescript
export enum SessionStatus { active = 'active', force_expired = 'force_expired', logged_out = 'logged_out' }
export enum ScopeType { global = 'global', zone = 'zone', region = 'region', branch = 'branch' }
export enum BlockScope { booking_only = 'booking_only', all = 'all', login = 'login' }
export enum ConsignmentStatus { booked = 'booked', dispatched = 'dispatched', in_transit = 'in_transit', out_for_delivery = 'out_for_delivery', delivered = 'delivered', rto = 'rto', lost = 'lost' }
export enum ManifestType { opmf = 'opmf', ipmf = 'ipmf', drs = 'drs' }
export enum ComplaintStatus { open = 'open', in_progress = 'in_progress', escalated = 'escalated', resolved = 'resolved', closed = 'closed' }
export enum OfficeType { zonal_office = 'zonal_office', regional_office = 'regional_office', branch_office = 'branch_office' }
export enum CustomerType { individual = 'individual', direct_customer = 'direct_customer', city_franchise = 'city_franchise', outstation_franchise = 'outstation_franchise', collection_center = 'collection_center' }
export enum PincodeCategory { metro = 'metro', tier1 = 'tier1', tier2 = 'tier2', oda = 'oda', ns = 'ns', remote = 'remote' }
```

---

### 18. `src/queues/notification.queue.ts`

```typescript
export const NOTIFICATION_QUEUE = 'notifications';
export const ESCALATION_QUEUE = 'escalation';

export const NotificationEvents = {
  CONSIGNMENT_CREATED: 'consignment.created',
  DELIVERY_COMPLETED: 'delivery.completed',
  DRS_ASSIGNED: 'drs.assigned',
  COMPLAINT_RAISED: 'complaint.raised',
  COMPLAINT_ESCALATED: 'complaint.escalated',
  OTP_REQUESTED: 'otp.requested',
} as const;
```

---

### 18a. `src/queues/report.queue.ts`

```typescript
export const REPORT_QUEUE = 'reports';

export const ReportEvents = {
  GENERATE_EXPORT: 'report.generate_export',   // heavy: CSV/PDF file generation
  REFRESH_DAILY_METRICS: 'report.refresh_daily_metrics', // lightweight: update DailyMetric rows
} as const;
```

---

### 19. `src/queues/workers/sms.worker.ts`

**Do NOT make this an empty `@Injectable()` service** — the BullMQ `Worker` must be instantiated explicitly or jobs will never be processed.

Use the `@Processor()` pattern from `@nestjs/bull` if using that adapter, OR instantiate a raw BullMQ `Worker` in `onModuleInit`:

```typescript
import { Injectable, OnModuleInit, Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Worker, Job } from 'bullmq';
import { NOTIFICATION_QUEUE, NotificationEvents } from '../notification.queue';

@Injectable()
export class SmsWorker implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(SmsWorker.name);
  private worker: Worker;

  constructor(private readonly configService: ConfigService) {}

  onModuleInit() {
    const connection = {
      host: this.configService.get<string>('REDIS_HOST', 'localhost'),
      port: this.configService.get<number>('REDIS_PORT', 6379),
      password: this.configService.get<string>('REDIS_PASSWORD') || undefined,
    };

    this.worker = new Worker(
      NOTIFICATION_QUEUE,
      async (job: Job) => {
        switch (job.name) {
          case NotificationEvents.OTP_REQUESTED:
            // TODO: call ISmsService.sendOtp(job.data)
            break;
          case NotificationEvents.CONSIGNMENT_CREATED:
            // TODO: call ISmsService.sendBookingConfirmation(job.data)
            break;
          case NotificationEvents.DELIVERY_COMPLETED:
            // TODO: call ISmsService.sendDeliveryAlert(job.data)
            break;
          default:
            this.logger.warn(`[SmsWorker] Unhandled event: ${job.name}`);
        }
      },
      { connection },
    );

    this.worker.on('failed', (job, err) => {
      this.logger.error(`[SmsWorker] Job failed: ${job?.name}`, err.stack);
    });
  }

  async onModuleDestroy() {
    await this.worker?.close(); // graceful shutdown — required for Docker/PM2/Kubernetes
  }
}
```

- Redis connection reads from `ConfigService` — must match the `BullModule.forRootAsync` connection config exactly
- `worker.on('failed')` is required — without it, failed jobs silently disappear from logs

---

### 19a. `src/queues/workers/report.worker.ts`

BullMQ worker that processes `REPORT_QUEUE` jobs.

```typescript
import { Injectable, OnModuleInit, OnModuleDestroy, Logger } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { Worker, Job } from 'bullmq';
import { REPORT_QUEUE, ReportEvents } from '../report.queue';

@Injectable()
export class ReportWorker implements OnModuleInit, OnModuleDestroy {
  private readonly logger = new Logger(ReportWorker.name);
  private worker: Worker;

  constructor(private readonly configService: ConfigService) {}

  onModuleInit() {
    const connection = {
      host: this.configService.get<string>('REDIS_HOST', 'localhost'),
      port: this.configService.get<number>('REDIS_PORT', 6379),
      password: this.configService.get<string>('REDIS_PASSWORD') || undefined,
    };

    this.worker = new Worker(
      REPORT_QUEUE,
      async (job: Job) => {
        this.logger.log(`[ReportWorker] Processing: ${job.name} | id: ${job.id}`);
        switch (job.name) {
          case ReportEvents.GENERATE_EXPORT:
            // TODO: generate CSV/PDF, upload to S3, update ReportRun.status = 'ready', set file_url
            break;
          case ReportEvents.REFRESH_DAILY_METRICS:
            // TODO: aggregate consignment counts by office for today, upsert DailyMetric rows
            break;
          default:
            this.logger.warn(`[ReportWorker] Unhandled event: ${job.name}`);
        }
      },
      { connection },
    );

    this.worker.on('failed', (job, err) => {
      this.logger.error(`[ReportWorker] Job failed: ${job?.name} | id: ${job?.id}`, err.stack);
      // TODO: update ReportRun.status = 'failed', set ReportRun.error = err.message
    });
  }

  async onModuleDestroy() {
    await this.worker?.close();
  }
}
```

---

### 19b. `src/reports/report-cache.util.ts`

Redis-based cache utility for report responses. Inject and use in any report service.

```typescript
import { Injectable, Logger, OnModuleDestroy } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import Redis from 'ioredis';
import { createHash } from 'crypto';

// NOTE: This Redis connection is intentional and dedicated to report caching.
// Do NOT create additional ad-hoc Redis clients elsewhere in the app.
// Any new service needing Redis must use this util or a shared RedisService (Phase 2).
@Injectable()
export class ReportCacheUtil implements OnModuleDestroy {
  private readonly logger = new Logger(ReportCacheUtil.name);
  private readonly redis: Redis;

  constructor(private readonly configService: ConfigService) {
    this.redis = new Redis({
      host: configService.get<string>('REDIS_HOST', 'localhost'),
      port: configService.get<number>('REDIS_PORT', 6379),
      password: configService.get<string>('REDIS_PASSWORD') || undefined,
    });
  }

  buildKey(reportType: string, params: object): string {
    const hash = createHash('sha256').update(JSON.stringify(params)).digest('hex').slice(0, 16);
    return `report:${reportType}:${hash}`;
  }

  async get<T>(key: string): Promise<T | null> {
    const cached = await this.redis.get(key);
    return cached ? (JSON.parse(cached) as T) : null;
  }

  async set(key: string, value: unknown, ttlSeconds = 300): Promise<void> {
    await this.redis.set(key, JSON.stringify(value), 'EX', ttlSeconds);
  }

  async invalidate(key: string): Promise<void> {
    await this.redis.del(key);
  }

  async onModuleDestroy(): Promise<void> {
    await this.redis.quit(); // prevent connection leak on shutdown (Docker/PM2/Kubernetes)
  }
}

// Usage pattern in a report service:
//   const key = this.cache.buildKey('consignment_summary', { officeId, date });
//   const cached = await this.cache.get(key);
//   if (cached) return cached;
//   const result = await this.prismaRead.consignment.findMany(...);
//   await this.cache.set(key, result, 300); // 5 min TTL
//   return result;
```

---

### 19c. `src/common/utils/instant-or-async.util.ts`

Reusable helper that determines whether to serve a report instantly or fall back to an async job. Use this in every report/export controller.

```typescript
import { Queue } from 'bullmq';

export interface ReportRequest {
  reportType: string;
  params: object;
  userId: string;
}

export interface InstantOrAsyncResult<T> {
  mode: 'instant' | 'async';
  data?: T;              // present when mode = 'instant'
  jobId?: string;        // present when mode = 'async'
  reportRunId?: string;  // present when mode = 'async' — poll this for status
}

/**
 * Try to execute `fastQuery`. If it resolves within `timeoutMs`, return the result instantly.
 * If it times out or `forceAsync` is true, enqueue the job and return a jobId for polling.
 *
 * Usage:
 *   return instantOrAsync(
 *     { reportType: 'consignment_summary', params, userId },
 *     () => this.consignmentService.getSummary(params),
 *     this.reportQueue,
 *     2000, // 2 second limit for "instant" mode
 *   );
 */
export async function instantOrAsync<T>(
  request: ReportRequest,
  fastQuery: () => Promise<T>,
  reportQueue: Queue,
  timeoutMs = 2000,
  forceAsync = false,
): Promise<InstantOrAsyncResult<T>> {
  if (!forceAsync) {
    try {
      const result = await Promise.race([
        fastQuery(),
        new Promise<never>((_, reject) =>
          setTimeout(() => reject(new Error('TIMEOUT')), timeoutMs),
        ),
      ]);
      return { mode: 'instant', data: result };
    } catch (err) {
      if ((err as Error).message !== 'TIMEOUT') throw err;
      // fall through to async
    }
  }

  // TODO: create a ReportRun row in DB (status = 'queued') and return its id
  const job = await reportQueue.add('report.generate_export', request, {
    jobId: `report:${request.reportType}:${createHash('sha256').update(JSON.stringify(request.params)).digest('hex').slice(0, 16)}`,
    removeOnComplete: true,
    removeOnFail: false, // keep failed jobs visible for debugging
  });
  // jobId deduplication: if a job with this jobId already exists in the queue, BullMQ will NOT create a duplicate
  return { mode: 'async', jobId: String(job.id), reportRunId: undefined };
}

// HTTP response convention:
//   mode = 'instant' → HTTP 200, body = { success: true, data: result }
//   mode = 'async'   → HTTP 202, body = { success: true, data: { jobId, reportRunId, message: 'Report queued. Poll /reports/:reportRunId for status.' } }
```

---

### 20. `src/storage/storage.service.ts`

Interface + stub implementation:

```typescript
export interface IStorageService {
  generatePresignedUploadUrl(key: string, contentType: string): Promise<string>;
  getFileUrl(key: string): Promise<string>;
}
```

Implementation: logs the call and returns a mock URL string. Real AWS S3 implementation added later.

---

### 21. `.env.example`

```env
# App
NODE_ENV=development
PORT=3000
CORS_ORIGIN=http://localhost:3000

# Database
# Pool config appended to connection string — connection_limit controls max DB connections per app instance
# statement_timeout=30000 (ms) prevents runaway queries from freezing the DB
# POOL SIZING RULE: app_instances × connection_limit must NOT exceed DB max_connections
#   Example: 3 pods × 10 = 30 connections used; PostgreSQL default max_connections = 100
#   RDS db.t3.medium default: 170 connections — leave headroom for migrations and admin tools
#   If you scale to more pods, reduce connection_limit proportionally (e.g. 5 pods × 5 = 25)
DATABASE_URL=postgresql://gms_user:password@localhost:5432/gms_db?connection_limit=10&pool_timeout=30&statement_timeout=30000
DATABASE_READ_URL=postgresql://gms_user:password@localhost:5432/gms_db?connection_limit=10&pool_timeout=30&statement_timeout=30000

# JWT
JWT_SECRET=change_this_secret_before_production
JWT_EXPIRES_IN=8h

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=ap-south-1
AWS_S3_BUCKET=

# SMS
SMS_PROVIDER=msg91
SMS_API_KEY=
SMS_SENDER_ID=
SMS_DLT_ENTITY_ID=

# Google Maps
GOOGLE_MAPS_API_KEY=

# Throttler (requests per minute)
THROTTLE_AUTHENTICATED=300
THROTTLE_API_KEY=100
THROTTLE_OTP_MAX=5
THROTTLE_PUBLIC=60
```

---

### 22. `tsconfig.json`

Strict TypeScript:

```json
{
  "compilerOptions": {
    "strict": true,
    "strictNullChecks": true,
    "noImplicitAny": true,
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "target": "ES2021",
    "module": "commonjs",
    "outDir": "./dist",
    "rootDir": "./src",
    "baseUrl": "./",
    "paths": { "@common/*": ["src/common/*"] },
    "skipLibCheck": true
  }
}
```

---

## WHAT THE OUTPUT MUST DO

When complete, the following must work:

1. `npm install` — no errors
2. `npx prisma generate` — generates Prisma client from schema
3. `npx prisma migrate dev --name init` — creates the 3 starter tables in PostgreSQL
4. `npm run start:dev` — server starts on port 3000, no errors
5. `GET /api/v1/health` returns `{ "success": true, "data": { "status": "ok", "timestamp": "..." } }` — this route is `@Public()`, no auth required
6. An intentional bad request (e.g. POST with a missing required field) returns `{ "success": false, "error": { "code": "VALIDATION_ERROR", "message": "..." } }`
7. Redis connects — BullMQ registers `notifications`, `escalation`, and `reports` queues without error (check startup logs)
8. `ReportCacheUtil` and `ReportWorker` are instantiated without errors (worker connects to Redis, logs `[ReportWorker]` on startup)

---

## WHAT TO NOT DO

- Do NOT implement any auth endpoints yet
- Do NOT implement any module business logic
- Do NOT add all 89 Prisma models — only the 3 starters shown above
- Do NOT wire real SMS, S3, or Maps APIs
- Do NOT write tests yet
- Do NOT use `db push` in any environment — only `prisma migrate dev` (local) and `prisma migrate deploy` (CI/CD)
- Do NOT inject Redis directly into `IdempotencyPipe` yet — keep it as a no-op

---

## ALSO GENERATE

### `.gitignore`

```
node_modules/
dist/
.env
*.js.map
```

**Do NOT gitignore `prisma/migrations/` — migration files must be committed to version control.**

---

### `.nvmrc`

```
20
```

Ensures `nvm use` switches to Node 20.x automatically. Pair with `"engines": { "node": ">=20 <21" }` in `package.json` and `engine-strict=true` in `.npmrc` for full enforcement across dev, CI, and production.

### `.npmrc`

```
engine-strict=true
```

Makes `npm install` **fail hard** (not just warn) when the active Node version does not satisfy `engines`. Add to project root and commit it.

---

### `.prettierrc`

```json
{
  "singleQuote": true,
  "semi": true,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2
}
```

### `.eslintrc.js`

```js
module.exports = {
  parser: '@typescript-eslint/parser',
  parserOptions: {
    project: './tsconfig.json',
    sourceType: 'module',
  },
  plugins: ['@typescript-eslint', 'import'],
  extends: [
    'plugin:@typescript-eslint/recommended',
    'plugin:import/recommended',
    'prettier',
  ],
  rules: {
    '@typescript-eslint/no-explicit-any': 'warn', // 'error' is too strict — Prisma, DTO transforms, and queue payloads legitimately use `any`
    '@typescript-eslint/explicit-function-return-type': 'off',
    'import/order': [
      'error',
      {
        groups: [['builtin', 'external'], 'internal', ['parent', 'sibling']],
        'newlines-between': 'always',
      },
    ],
  },
};
```

### `lint-staged.config.js`

```js
module.exports = {
  'src/**/*.ts': ['eslint --fix', 'prettier --write'],
};
```

### `.husky/pre-commit`

Run `npx husky install` once after `npm install` to activate hooks (the `prepare` script handles this automatically on `npm install`).

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx lint-staged
```

Create this file at `.husky/pre-commit` and make it executable (`chmod +x .husky/pre-commit` on Unix). On Windows, Husky handles permissions automatically.

### `.husky/commit-msg`

```bash
#!/usr/bin/env sh
. "$(dirname -- "$0")/_/husky.sh"
npx --no -- commitlint --edit "$1"
```

Enforces [Conventional Commits](https://www.conventionalcommits.org/) on every commit message. Examples of valid messages:

- `feat(auth): add JWT session guard`
- `fix(prisma): add onModuleDestroy to read service`
- `chore(deps): upgrade bullmq to 5.5.0`

Examples of rejected messages: `"fix stuff"`, `"wip"`, `"asdf"`.

### `commitlint.config.js`

```js
module.exports = {
  extends: ['@commitlint/config-conventional'],
};
```

---

### `Dockerfile`

```dockerfile
# Stage 1: build
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime
FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/prisma ./prisma

# Generate Prisma client in the runtime image
RUN npx prisma generate

EXPOSE 3000
CMD ["node", "dist/main"]
```

**Docker rules:**

- Use `node:20-alpine` — not `node:latest`. Pinned to Node 20 to match `.nvmrc` and `engines`.
- Two-stage build: reduces final image size by excluding devDependencies and TypeScript compiler.
- `npm ci` (not `npm install`) in both stages — uses `package-lock.json` for reproducible installs.
- `prisma generate` runs in the runtime stage — the Prisma client is generated from the schema inside the image, not copied from the build stage.
- Kubernetes probes: configure `livenessProbe` on `GET /api/v1/` and `readinessProbe` on `GET /api/v1/health`.

### `.dockerignore`

```
node_modules/
dist/
.env
.git/
*.md
coverage/
.nyc_output/
```

---

### CI/CD Pipeline

Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Use Node.js 20
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Prisma generate
        run: npx prisma generate

      - name: Lint
        run: npm run lint

      - name: Build
        run: npm run build
```

**CI rules:**

- `npm ci` (not `npm install`) — lockfile is the source of truth; fails if `package-lock.json` is out of sync
- `prisma generate` runs before `lint` and `build` — TypeScript needs the generated client types to compile
- `lint` runs before `build` — catches ESLint errors before wasting compile time
- `migrate deploy` is **not** in the build job — runs in a separate deploy job after image is built and pushed
- Never run `prisma migrate dev` in CI — it creates new migration files. `migrate deploy` only.
- Pre-commit hooks can be bypassed with `--no-verify`. CI is the non-bypassable enforcement layer.

---

### `prisma/seed.ts`

Minimal seeder — creates base data needed before the app is usable:

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

async function main() {
  console.log('Seeding database...');

  // Seed a root office (HQ)
  await prisma.office.upsert({
    where: { id: 'office-hq-seed' },
    update: {},
    create: {
      id: 'office-hq-seed',
      name: 'GMS Head Office',
      office_type: 'branch_office', // update to correct enum when OfficeType is added
      reporting_to_office_id: null,
    },
  });

  // Seed a super admin user account
  await prisma.userAccount.upsert({
    where: { username: 'superadmin' },
    update: {},
    create: {
      username: 'superadmin',
      password: '$2b$10$placeholder_bcrypt_hash', // replace with bcrypt.hashSync('changeme', 10)
      is_active: true,
    },
  });

  console.log('Seeding complete.');
}

main()
  .catch((e) => { console.error(e); process.exit(1); })
  .finally(async () => { await prisma.$disconnect(); });
```

Add to `prisma/schema.prisma`:

```prisma
generator client {
  provider = "prisma-client-js"
}
// ... add after generator block:
// seed command is run via: npm run prisma:seed
```

Run via: `npm run prisma:seed`

---

### `README.md`

Generate a `README.md` at project root with this exact structure:

```markdown
# GMS Backend

GMS Backend is the NestJS-based API service for the GMS logistics management platform.
It provides the core backend foundation for authentication, masters, operations, billing, reporting, and background job processing.

## Tech Stack

| Component | Version |
|---|---|
| Node.js | 20+ |
| NestJS | 10+ |
| Prisma | 5+ |
| PostgreSQL | 15+ |
| Redis | 7+ |
| BullMQ | 5+ |

## Documentation Index

- `developer_docs/LOCAL_SETUP.md` — Local environment setup for Windows/Linux, including database/Redis setup and troubleshooting.
- `developer_docs/DEVELOPER_GUIDELINES.md` — Development standards, architecture rules, coding conventions, and implementation constraints.
- `developer_docs/INFRA_REQUIREMENTS.md` — Infrastructure and deployment requirements for running backend dependencies and services.
- `developer_docs/additionalfeatures_db_diagram_9april26.md` — Canonical database design reference; update this document whenever Prisma schema/models are changed.
- `developer_docs/BRANCHING_STRATEGY.md` — Branch model, naming conventions, commit standards, and promotion flow (`dev -> qa -> uat -> prod`).
- `developer_docs/RELEASE_PROMOTION_CHECKLIST.md` — Step-by-step checklist for release promotion across environments and hotfix flow.
- `.github/pull_request_template.md` — Mandatory PR template for change summary, testing, migration impact, rollback, and reviewer context.
```

---

### Pre-run instruction (add to README or as a comment in `.env.example`)

```
Before running the project:
1. Copy .env.example to .env: cp .env.example .env
2. Fill in DATABASE_URL, REDIS_HOST, and other required values
3. Run: npm install
4. Run: npx prisma migrate dev --name init
5. Run: npm run start:dev
```

### `nest-cli.json`

```json
{
  "$schema": "https://json.schemastore.org/nest-cli",
  "collection": "@nestjs/schematics",
  "sourceRoot": "src"
}
```
