# CodeIgniter 4 System Architecture Standard

## Part 0: Philosophy — Simple vs. Easy

> *"Conflating \[Simple and Easy\] is why we're drowning in complexity."* — **Rich Hickey** (*"Simple Made Easy"*, 2011)

| Attribute | Simple (Standard) | Easy (Anti-Pattern) |
| ----- | ----- | ----- |
| **Root / Nature** | *Simplex* ("one fold/braid"); objective structure | *Adjacens* ("nearby/at hand"); subjective convenience |
| **Focus** | Single deterministic responsibility; disentangled | Familiarity, proximity, copy-paste, global shortcuts |
| **Cost** | Deliberate upfront design, strict contracts, refactoring | Zero initial friction; complected/braided dependencies |
| **Outcome** | Long-term maintainability, deterministic debugging, linear scale | Rapid start, cascading failures, high defect debt |

### CI4 Paradigm Mappings

* **Easy (FORBIDDEN):** `$this->request->getPost()` or `session()` inside Services/Models; inline `$db->table()` queries in Controllers/Views; `$var ?? 'default'` masking missing View payloads.

* **Simple (REQUIRED):** Typed scalars, DTOs, and Entities passed into HTTP-agnostic Services; DB access strictly inside constructor-injected Models; explicit View data contracts failing immediately on missing or malformed keys.

* **Core Mandate:** Disentanglement MUST NOT be sacrificed for developer comfort, brevity, or convenience.

## Part 1: Core Meta-Rules

* **Universal Scope:** This standard SHALL apply unconditionally to EVERY file, class, trait, helper, entity, view, pager, command, filter, migration, seeder, config, cell, decorator, and test. Zero exceptions.

* **Project-Agnostic:** Specifications and reference examples MUST use generic placeholders (`DomainController`, `DomainService`, `DomainEntity`, `DomainModel`, `domain_id`, `[ModuleName]`, `[BrandName]`).

* **Deterministic Language (RFC 2119):** Normative requirements MUST use ONLY `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, and `FORBIDDEN`. Every other modal or advisory formulation is non-normative and **FORBIDDEN**.

* **Zero Fallbacks & Zero Suppression:** Unvalidated defaults, null-coalescing chains (`??`) masking missing keys or dependencies, `env('KEY', 'default')`, `old('field', '')`, blind casts (`(int)`, `(string)`, `(float)`, `(bool)`, `(array)`) on `mixed` or `array|string|null` (`strict_old_string()` returning `''` solely when `old($key) === null` on initial `GET` renders is the sanctioned empty-state contract), `Referer`-dependent `redirect()->back()`, unchecked `service()` / `model()` / `session()` / `$this->validator` / `$file->move()` / `$db->transCommit()`, silent exception swallows, PHP's `@` error-suppression operator, and JS `|| ''` fallbacks or silent no-ops are **FORBIDDEN**. Operations MUST succeed deterministically or fail explicitly.

* **Starter Preservation:** Modifications to CI4 framework core (`system/`) are **FORBIDDEN**. Edits to starter boilerplate (`app/Config/*`, `app/Controllers/BaseController.php`, `app/Views/errors/*`, `app/Common.php`, `app/Language/*`) MUST be restricted strictly to native property value switches, array additions/removals, and commenting/uncommenting existing lines; rewriting starter classes or stripping untouched defaults is **FORBIDDEN**.

* **Pre-Task Alignment:** Agents and engineers MUST load and align with this standard and the companion `ux-ui-bootstrap5-architect` frontend standard before any design, refactor, or implementation; all normative Bootstrap 5.3 requirements are self-contained in Part 10 and Appendices 9–10.

* **Runtime Verification & Log Audit:** Engineers MUST execute active self-verification across all routes (automated tests, CLI, `curl`, local HTTP) and inspect `writable/logs/*.log` for zero `'warning'`, `'error'`, or `'critical'` entries (and zero PHP notices or DB warnings) before declaring completion.

* **Static Analysis & Style Gate:** CI and pre-commit hooks MUST enforce **PHPStan Level 8** with `phpstan-strict-rules`, `codeigniter/phpstan-codeigniter`, and complete `@throws` contracts on authored PHP source, **PHPCS (`PSR-12`)** on authored pure PHP files (including module code, custom config, helpers, filters, and tests, excluding unchanged CI4 starter files), a dedicated syntax/template-pattern check for mixed PHP/HTML files (`Views/`, `Pagers/`), and an automated pattern check rejecting forbidden fallback constructs and non-RFC keywords.

## Part 2: Folder Structure & Modular Architecture

Enforces decoupled **Modular MVC-S** under `app/Modules/`. Root `app/` is reserved strictly for shared core infrastructure (base layouts, base controllers, core filters, strict view helpers, global events, core home routing, and minimal starter config deltas).

### 2.1 Module Layout (`app/Modules/[ModuleName]/`)

Only directories containing files SHALL be created, EXCEPT `Config/Routes.php` and `Config/Services.php`, which are **REQUIRED** for every module. `Database/Migrations/` is **REQUIRED** for every module that owns persistent database tables:

* `Commands/` (Spark CLI)

* `Config/{Routes.php,Services.php}` (Module routing & DI container)

* `Controllers/` (HTTP orchestration)

* `Database/{Migrations/,Seeds/}` (Schema DDL & idempotent seeders)

* `Entities/` (Type-safe records)

* `Helpers/` (`[name]_helper.php`)

* `Libraries/` (Services, DTOs, domain exceptions—exclusive home of business logic)

* `Models/` (DB access)

* `Views/` (Escaped Bootstrap 5.3 templates)

### 2.2 Registration Protocol

* **Scaffold:** Engineers MUST create the exact module layout manually or via project scaffolding (`php spark make:module` does not exist in core CodeIgniter 4).

* **Namespace (`app/Config/Autoload.php`):** Modules MUST add `'App\Modules\[ModuleName]' => APPPATH . 'Modules/[ModuleName]'` to `$psr4` (enables `php spark migrate --all` and `Config\Modules` discovery).

* **Services (`Config/Services.php`):** Module service factories MUST extend `CodeIgniter\Config\BaseService` and define a typed static factory method accepting nullable injected dependencies and `bool $getShared = true` (e.g., `domainService(?DomainModel $domainModel = null, ?DomainsModel $domainsModel = null, bool $getShared = true): DomainService`).

  * When `$getShared` is `true`, the factory MUST resolve via `static::getSharedInstance('domainService', $domainModel, $domainsModel)` and assert `instanceof DomainService` (throwing `RuntimeException` on mismatch).

  * When `$getShared` is `false`, the factory MUST resolve known model classes with `model(...)` and instantiate the service; CI4's class-string model helper already resolves the declared concrete type, so a redundant `instanceof` check is **FORBIDDEN**.

  * Cross-module shared services MUST reside in `app/Config/Services.php`. Consumers MUST resolve services via `Services::domainService()`, or via `service('domainService')` paired with an `instanceof` guard whenever the service helper return type is nullable or `object` (where CI4 conditional return types already narrow `service(...)` to the exact concrete class, redundant `instanceof` checks that PHPStan flags as always-true MUST NOT be added).

* **Routes (`Config/Routes.php`):** Module routes MUST be wrapped inside `$routes->group('domain', ['namespace' => 'App\Modules\[ModuleName]\Controllers'], static function (RouteCollection $routes): void { ... });`.

* **Filters:** Every alias used by a route MUST be registered in `app/Config/Filters.php`. This blueprint adds `auth` and `throttle` to `$aliases` and enables `csrf` in `$globals['before']`. On routes combining authentication and tenant-scoped throttling, `'auth'` MUST precede `'throttle:...,...,tenant'` in the route `$filter` array so unauthenticated requests fail deterministically with HTTP `401`. Public/unauthenticated routes (such as home, login, registration, and sitemaps) MUST NOT apply `'auth'` or `'throttle:...,...,tenant'` (apply `'throttle:...,...,ip'` when throttled). Whenever `'auth'` or `'throttle:...,...,tenant'` is enforced, the application MUST provide an unauthenticated session-issuing boundary whose Controller action regenerates the session and sets a validated positive `int` `'user_id'` on credential verification (and destroys the session on logout); relying solely on test session injection without a live session producer is **FORBIDDEN**.

* **Helpers:** Global helper autoloading in `app/Config/Autoload.php` is **FORBIDDEN**. Shared core helpers (`['strict_view', 'form']`) MUST be loaded in `app/Controllers/BaseController::initController()` via `$this->helpers` before `parent::initController(...)` so shared layouts (`layouts/default`, `partials/flash_messages`) never fail on undefined helper functions. Module-specific helpers MUST be declared per-controller using CI4 `FileLocator` syntax (e.g., `'App\Modules\[ModuleName]\domain'`; specifying `Helpers\` inside the helper name is **FORBIDDEN**).

* **Tenant Boundary:** Every authenticated request MUST resolve its tenant/account identifier from trusted, validated authentication context; request parameters, form fields, headers, and filenames MUST NOT select the tenant. The reference examples use one user per tenant, so the positive authenticated `userId` serves as the tenant key and is stored as `owner_id`. Systems where multiple users share a tenant MUST resolve a separate authorized `tenantId` and scope every tenant-owned record, relationship, cache key, job, and storage root by that ID; actor `userId` remains a separate ownership check.

## Part 3: Layer Responsibilities

### 3.1 Controllers (`Controllers/`)

* **MUST** extend `CodeIgniter\Controller` or `App\Controllers\BaseController` and declare explicit native return types: `string|ResponseInterface` for HTML view actions and `ResponseInterface` for redirect, JSON, and file download actions (`DownloadResponse` and `RedirectResponse` implement `ResponseInterface`).

* **MUST** resolve Services in `__construct()` via `service(...)` paired with an explicit `instanceof` assertion (throwing `RuntimeException` on mismatch). Accessing `$this->request`, `$this->response`, or `session()` inside `__construct()` is **FORBIDDEN** (request context is injected later via `initController()`).

* **MUST** validate all HTTP input (POST/PUT/PATCH bodies, JSON payloads via `getJSON()`, query parameters, route parameters, and expected headers) via the Validation service. Controllers MUST assert `$this->validator !== null` (throwing `RuntimeException` if null) and retrieve validated input ONLY via `$this->validator->getValidated()` with explicit type checks (`getPost()`, `getGet()`, and `getJSON()` without prior validation are **FORBIDDEN**). Route parameters MUST use bounded regex constraints (e.g., `([0-9]{1,18})` so values exceeding `PHP_INT_MAX` do not cause `TypeError`) and MUST be validated explicitly in the Controller (e.g., `$domainId <= 0` MUST fail with HTTP `400`).

* **MUST** validate authenticated actor identity from `session()` strictly via a centralized resolver (`SessionActor::resolveId()`, enforcing `is_int($raw)` or `is_string($raw) && ctype_digit($raw)` with value `> 0`); Controllers MUST resolve the tenant/account key from that trusted identity or an authorized membership lookup, never from client input. Unauthenticated requests MUST fail deterministically with HTTP `401 Unauthorized` (or explicit redirect to the named login route for browser flows). `SessionActor` is strictly read-only; mutating `'user_id'` (after Service-level credential verification) and destroying session state MUST occur strictly inside authentication Controller actions (session writes in Services, Models, Views, Filters, or `__construct()` are **FORBIDDEN**).

* **Tenant Isolation:** Every tenant-owned read, write, update, delete, export, and download MUST constrain the query by the resolved tenant ID; authorization MUST be enforced in the persistence/service operation, not only in the Controller or View. Cross-tenant IDs MUST NOT disclose whether another tenant's record exists.

* **View Payloads & SEO Metadata:** HTML actions MUST pass pre-formatted view payloads (`<= 5` lines of view logic) via a centralized payload builder and all 9 SEO metadata keys to every HTML view:

  * `brandName` (`string` — consistent site/brand identifier)

  * `pageTitle` (`string` — primary topic first; target `50–60` characters when formatted as `[PageTitle] | [BrandName]`)

  * `metaDescription` (`string` — natural, active-voice summary targeting `120–155` characters)

  * `canonicalUrl` (`string|null` — absolute HTTPS self-referencing URL on public indexable pages, including `?page=N` paginated collections; `null` on `noindex` pages)

  * `robotsTag` (`string` — `'index, follow'` for public indexable pages; `'noindex, follow'` for public non-indexable utility pages; `'noindex, nofollow'` for private/authenticated pages)

  * `metaImage` (`string` — absolute HTTPS social preview image URL)

  * `metaImageAlt` (`string` — descriptive alternative text for social preview cards)

  * `ogLocale` (`string` — e.g., `'en_US'`)

  * `schemaJson` (`array<string, mixed>|null` — JSON-LD payload matching visible on-page copy)

  * Data-rendering views MUST additionally receive `'data'`. Emitting `metaKeywords` (`<meta name="keywords">`) is **FORBIDDEN**. Non-HTML download and API responses MUST emit `X-Robots-Tag: noindex, nofollow`.

* **PRG Reference Errors vs. Missing Resource IDs:** Mutating browser form actions (`create()`, `upload()`) where the user supplies a foreign reference MUST handle `DomainNotFoundException` via PRG redirect with `->withInput()` and field-level `'errors'`; route-parameter resource actions (`edit()`, `update()`, `delete()`, `download()`) MUST return HTTP `404` on missing or cross-tenant IDs without disclosing record existence.

* **FORBIDDEN:** DB queries/Query Builder, `new` Model/DB instantiation, business logic, direct filesystem operations (`is_file()`, `unlink()`, `mkdir()`), inline HTML, `redirect()->back()`, and leaking raw `$e->getMessage()` in HTTP or flash responses.

### 3.2 Services (`Libraries/`)

* **MUST** house 100% of business rules, external APIs, persistence workflows, transactions, and filesystem/storage operations.

* **MUST** inject Models/sub-services via `__construct()`, declare all properties with explicit visibility (`private`/`protected`) and native types at class top (dynamic properties **FORBIDDEN**), and obtain DB connections via `$this->domainModel->db` (or constructor-injected `BaseConnection`). Calling `\Config\Database::connect()` or instantiating `new` Models inside methods or loops is **FORBIDDEN**.

* **MUST** wrap multi-write mutations in deterministic transactions (Section 4.9), enforce tenant scope for tenant-owned operations, and return `Entity`, `array<int, Entity>`, typed DTOs, typed scalars, or `void`. On failure, Services MUST throw typed domain or runtime exceptions (returning error arrays such as `['status' => 'error', ...]` is **FORBIDDEN**).

* **FORBIDDEN:** Superglobals (`$_POST`, `$_GET`, `$_FILES`, `$_SERVER`, `$_COOKIE`, `$_REQUEST`, `$_ENV`), `session()`, `RequestInterface`, `ResponseInterface`, HTTP redirects, and session flash data.

* **Topology:** Service dependencies MUST remain strictly vertical (`Controller -> MainService -> Model` or `Controller -> OrchestratorService -> SubService -> Model`). Triangular ping-pong (Controller calling both MainService and its internal SubService) is **FORBIDDEN**; MainService MUST act as Facade. Same-tier Brother-Services (`ModuleAService` <-> `ModuleBService`) MUST NOT call each other directly (cross-module orchestration MUST route through `OrchestratorService`).

### 3.3 Models (`Models/`)

* **MUST** extend `CodeIgniter\Model` and define `$table`, `$primaryKey`, `$returnType = DomainEntity::class`, `$allowedFields` (**FORBIDDEN** to omit), `$useTimestamps = true`, `$dateFormat = 'datetime'`, `$createdField`, `$updatedField`, and `$deletedField`.

* **Tenancy & Lifecycle:** Tenant-owned tables MUST store their tenant/account key; tenant-owned Model reads and writes MUST be reachable only through Service operations that apply the trusted tenant scope to each query. Controllers and Views MUST NOT invoke Models directly. Stateful tables MUST set `$useSoftDeletes = true`; immutable append-only audit/log tables MUST set `$useSoftDeletes = false` and omit `deleted_at`.

* **CI4 Inheritance Exemption:** Overridden untyped properties inherited from `CodeIgniter\Model` (`$table`, `$primaryKey`, `$returnType`, `$allowedFields`, `$useTimestamps`, `$dateFormat`, `$createdField`, `$updatedField`, `$deletedField`, `$useSoftDeletes`, `$useAutoIncrement`) MUST NOT declare native PHP types (which trigger a PHP Fatal Error against CI4's untyped parent declarations) and MUST instead carry `@var` PHPDoc annotations with descriptions.

* **FORBIDDEN:** Model-level `$casts` (conflicts with Entity casts), business workflows, direct invocation from Views or Controllers, and importing dev-only `Faker\Generator` into production Models (test factories belong under `tests/_support/`).

### 3.4 Entities (`Entities/`)

* **MUST** extend `CodeIgniter\Entity\Entity` and represent all persistent data across layer boundaries (passing raw associative arrays across layers is **FORBIDDEN**).

* **MUST** define `$casts` (e.g., `'id' => 'integer'`, `'domain_id' => 'integer'`, `'owner_id' => 'integer'`, `'value' => 'string'`, `'is_active' => 'boolean'`, `'metadata' => '?json-array'`), following the CI4 untyped-parent-property exemption (`@var` PHPDoc **REQUIRED**; native PHP types omitted on `$casts` and `$dates`). `DECIMAL` and monetary columns MUST cast as `'string'` (`'float'` casts are **FORBIDDEN**).

* **MUST** list all timestamp fields (including `deleted_at` when soft deletes are enabled) in `$dates` (returned as `\CodeIgniter\I18n\Time|null`) and annotate every virtual/column attribute plus `$dates` via one-tag-per-line `@property` PHPDoc on the class. Typed accessors/mutators (e.g., `setPassword(string $pass): static`) MUST declare explicit parameter and return types.

* **FORBIDDEN:** DB queries, service dependencies, or business workflows.

### 3.5 Views (`Views/`)

* **MUST** open with `<?php` and `declare(strict_types=1);` followed by a top-level multiline `@var` PHPDoc block typing `\CodeIgniter\View\View $this` and every variable supplied to the template.

* **Layout & Structure:** Module page views MUST immediately follow the PHP header with `<?= $this->extend('layouts/default') ?>` and place page content in `section('content')`, up to five primary navigation links in `section('nav_items')`, additional links in `section('overflow_nav_items')`, the single header CTA in `section('primary_action')`, and any footer utility links in `section('footer_links')`. Primary navigation fragments MUST be ID-free because the layout renders them for desktop and offcanvas navigation. Each page MUST provide exactly one `<h1>` inside `<main>` alongside semantic `<section>` and `<article>` landmarks; header/offcanvas chrome MUST NOT emit heading tags (`<h1>`–`<h6>`) before `<main>`. The shared layout MUST provide semantic `<header>`, `<nav>`, `<main>`, and `<footer>` landmarks. Views MUST define `styles` or `scripts` sections when they contribute page-specific assets. Reusable partials (`app/Views/partials/*`) and pager templates (`app/Views/Pagers/*`) MUST omit `$this->extend(...)`.

* **Complexity & Escaping:** Maximum conditional (`if`/`elseif`/`else`) nesting depth is `1` (exclusive of outer `foreach` data iteration); maximum consecutive executable raw PHP block is `5` lines (excluding the top-of-file `declare(strict_types=1);`, `use`, and `@var` PHPDoc header block); all dynamic scalar output MUST be escaped via `esc($v, 'html'|'attr'|'js')` and validated via `strict_view_helper` functions (blind casts and `old('field', '')` fallbacks are **FORBIDDEN**).

* **FORBIDDEN:** DB calls, Service/Model instantiation, and raw unvalidated access to `session()`, `old()`, or `lang()`.

### 3.6 Helpers (`Helpers/`)

* Helpers MUST contain pure stateless functions in `[helper_name]_helper.php`, loaded via Controller `$helpers`. Every function MUST declare explicit parameter and return types. Business logic, DB queries, and mutable global state are **FORBIDDEN**.

## Part 4: Database Schema & Management Standards

* **4.1 Engine/Charset:** Tables MUST use `ENGINE=InnoDB`, `CHARACTER SET utf8mb4`, `COLLATE utf8mb4_unicode_ci` (`latin1` and 3-byte `utf8` **FORBIDDEN**), and `ROW_FORMAT=DYNAMIC`.

* **4.2 Keys:** Tables MUST define surrogate PK `id` (business PKs such as email, slug, or tax ID **FORBIDDEN**): `INT UNSIGNED` or `BIGINT UNSIGNED` (omitting legacy MySQL integer display-width constraints such as `'constraint' => 11`), or `BINARY(16)` UUIDv7/ULID (36-char string UUIDs **FORBIDDEN**). `BINARY(16)` PKs MUST set `$useAutoIncrement = false` on the Model, cast deterministically on the Entity, and use explicit UUID/hex route constraints rather than `(:num)`. FKs MUST match the parent PK type, length, and unsigned attribute.

* **4.3 Column Types:** Columns MUST use the narrowest exact fit: `TINYINT`/`SMALLINT`/`INT`/`BIGINT` (`UNSIGNED` for IDs and counts); `DECIMAL(precision,scale)` for monetary and exact numeric values (`FLOAT`/`DOUBLE` in SQL and `float` casts in PHP Entities/Services **FORBIDDEN**); `TINYINT(1)` with strict `0|1` default (`"Y"/"N"/"true"/"false"` **FORBIDDEN**); `DATETIME`/`TIMESTAMP` for temporals (UNIX `INT` or string dates **FORBIDDEN**); `CHAR(len)` fixed and `VARCHAR(N)` bounded (`TEXT`/`JSON` for unbounded payloads or structured metadata only).

* **4.4 Integrity:** Migrations MUST set explicit `'null' => false` (`NOT NULL`) on all columns unless explicit nullable semantics apply; `UNIQUE` constraints MUST use `addUniqueKey()`; foreign keys MUST use explicit `addForeignKey($field, $table, $targetField, $onUpdate, $onDelete)` specifying both `ON UPDATE` (`CASCADE` or `RESTRICT`) and `ON DELETE` (`RESTRICT` or `CASCADE`; orphan records **FORBIDDEN**).

* **4.5 Indexes:** `addKey` is **REQUIRED** on FKs (`[entity]_id`), multi-state status columns (`status` with >= 3 distinct states), composite filter keys (e.g., `['domain_id', 'is_active']`), and temporal sort/range columns (`created_at`). `addUniqueKey` is **REQUIRED** on unique lookup columns (`email`, `slug`, `hash`). Composite keys MUST be ordered: highest selectivity -> equality -> range/sort. Single-column low-selectivity boolean indexes (e.g., standalone `addKey('is_active')`) and volatile per-request indexes (`last_seen_at`) are **FORBIDDEN**.

* **4.6 Naming:** Tables and columns MUST use `snake_case` (`camelCase` and `kebab-case` **FORBIDDEN**); entity tables MUST be plural; pivot tables MUST be named as alphabetical singular nouns (`domain_user`); PK MUST be `id`; FK MUST be `[parent]_id`; booleans MUST be prefixed `is_`/`has_`/`must_`; timestamps MUST be suffixed `*_at`.

* **4.6.1 Tenancy:** Every tenant-owned row MUST include a non-null tenant/account key (`tenant_id`, or `owner_id` only when one user is exactly one tenant). A local tenant/account table MUST be referenced by an FK; an external identity-provider ID MUST be validated through the trusted authentication boundary and documented as external. Tenant-leading indexes are **REQUIRED** for tenant-scoped filters. Unique business keys MUST be unique per tenant using composite unique keys; global uniqueness MUST be explicit and justified. Shared reference catalogs MUST be explicitly identified as global. Cross-tenant relationships MUST be rejected in the Service before writes.

* **Reference Scope:** The canonical example uses the validated session `user_id` as the external account/tenant key in `owner_id` and has no local `users` table; applications with a local account table MUST add the matching FK. The `domains` table is a globally shared reference catalog, and its `slug` is intentionally globally unique.

* **4.7 Lifecycle/Soft Deletes:** Raw SQL `DELETE` on core entities is **FORBIDDEN**. Stateful tables MUST include `created_at DATETIME NOT NULL`, `updated_at DATETIME NULL`, and `deleted_at DATETIME NULL` (`NULL` = active). Composite `addUniqueKey(...)` constraints on soft-deletable tables MUST NOT block re-creating a soft-deleted business key; applications MUST enforce active-only uniqueness via a generated `NULL`-when-deleted discriminator column (e.g., `active_key`) or isolate soft-deleted history into an archive table. Immutable audit/log tables MUST omit `updated_at` and `deleted_at` and set `$useSoftDeletes = false`.

* **4.8 Querying:** `SELECT *` is **FORBIDDEN**—all queries (including Model `find()`, `first()`, `findAll()`, and `paginate()`) MUST specify explicit columns via `->select(...)` prior to execution. Raw `$db->query()` is **FORBIDDEN** except for multi-CTE or window-function aggregate reports that Query Builder is unable to express; such queries MUST use parameterized bindings and carry an inline `@rationale` PHPDoc comment explaining why Query Builder is unable to express them.

* **4.9 Transactions:** Multi-write mutations (> 1 DB write) MUST use deterministic manual transactions (`$db->transBegin()`, `$db->transCommit()`, and `if ($db->transDepth > 0) { $db->transRollback(); }` inside `catch (\Throwable $e)`), verifying the boolean return values of `transBegin()` and `transCommit()` (throwing `RuntimeException` on `false`), logging `'critical'`, and rethrowing `$e`. Using `transException(true)->transStart()` / `transComplete()` is **FORBIDDEN** due to sticky `transException` state across shared connections. Batch updates (`whereIn(...)->set(...)->update()`) MUST be used instead of per-row `UPDATE` loops.

* **4.10 Migrations & Seeders:**

  * Schema changes MUST occur strictly via Migrations (manual DDL **FORBIDDEN**). Active local development defects MUST revise the initial creation migration + `php spark migrate:refresh --all`; deployed production MUST use non-breaking forward migrations.

  * Local development schema unification MUST merge alters into the base `createTable()` and purge redundant staged alters; deployed production base migrations MUST NOT be mutated.

  * Migrations MUST remain DDL-only (DML `INSERT`/`UPDATE`/`DELETE` **FORBIDDEN**). `down()` MUST revert `up()` in reverse dependency order; child tables MUST be dropped before parent tables. Migration code MUST NOT call `disableForeignKeyChecks()` or `enableForeignKeyChecks()` through `Migration::$db`, whose declared `ConnectionInterface` does not expose those methods.

  * Seeders (`php spark db:seed MainSeeder`) MUST be declarative and idempotent with all FKs populated (`for`/`while`/`%`/`rand()` **FORBIDDEN**).

  * Provisioning sequence MUST run: `php spark migrate --all` -> (if local dev conflict) `php spark migrate:refresh --all` -> `php spark db:seed MainSeeder` -> `php spark migrate:status`.

## Part 5: Code Quality, Typing & Documentation

* **Format & Strictness:** All pure PHP files (`app/`, `tests/`, excluding mixed PHP/HTML `Views/` and `Pagers/`) MUST comply with **PSR-12** (120-character maximum line length). Every PHP file MUST begin with `declare(strict_types=1);` as the first statement, followed by one blank line and `namespace` (for class/config files).

* **PHPDoc:** Every PHPDoc tag MUST occupy its own line (packing multiple tags onto one line is **FORBIDDEN**). Classes MUST declare `@package`, `@author`, and `@since`. Methods MUST declare `@param` (with descriptions), `@return`, and `@throws` for every thrown or propagated exception. Properties MUST declare a `@var` PHPDoc type/description AND native PHP types—EXCEPT overridden untyped CI4 parent properties (`CodeIgniter\Model`, `CodeIgniter\Entity\Entity`, `CodeIgniter\Controller::$helpers`, `CodeIgniter\CLI\BaseCommand`, `CodeIgniter\Test\DatabaseTestTrait`), which MUST omit native types and carry `@var` PHPDoc descriptions.

* **Naming:** Code MUST use `PascalCase` classes, `camelCase` methods/properties/variables, and `snake_case` DB columns/array keys. Leading-underscore method prefixes (e.g., `_privateHelper()`) are **FORBIDDEN** (`PSR-12` violation); visibility MUST be enforced via `private`/`protected` keywords, grouped under `// --- Helper Methods ---` BEFORE public callers.

* **Return Contracts:** Explicit native return types are **REQUIRED** on all functions and methods; PHPStan generics (e.g., `array<int, DomainEntity>`) are **REQUIRED** on all array parameters and returns.

## Part 6: Request, Response & Protocol

* **6.1 Routing & SEO URLs:** `public bool $autoRoute = false;` (CI4 starter default) MUST remain `false` in `app/Config/Routing.php`. Closure route targets and CI4 Controller Attributes (`#[Filter]`, etc.) for routing or filtering are **FORBIDDEN**; all route bindings and filter assignments MUST live explicitly in `Config/Routes.php` and `Config/Filters.php`, using closure callbacks solely to group declarations. Every route MUST be named (`'as' => ...`), numeric route parameters targeting `int` controller arguments MUST use bounded regex constraints (`([0-9]{1,18})`), and URIs MUST be resolved via `url_to()` (hardcoded URIs **FORBIDDEN**). Public indexable routes MUST use descriptive lowercase `kebab-case` slugs (`/[domain]/[slug]`); public sites MUST serve `/robots.txt` (referencing `/sitemap.xml`) and an XML sitemap of canonical indexable URLs. Public `noindex` utility pages MUST NOT be disallowed in `/robots.txt`.

* **6.2 PRG (`POST`/`PUT`/`PATCH`/`DELETE`):** Controllers MUST NOT return `view()` from mutating requests and MUST follow: Validate -> assert `$this->validator !== null` -> `$this->validator->getValidated()` -> Entity -> Service -> flash -> `redirect()->to(url_to(...))`. On validation error or `\Throwable`, Controllers MUST log `'error'` (for exceptions) and `redirect()->to(url_to(...))` to an explicit named route (`redirect()->back()` is **FORBIDDEN**). Controllers MUST NOT leak `$e->getMessage()`.

* **6.3 AJAX Envelope & API Resources:** JSON endpoints (including any CI4 `API Resource` / `Transformer` outputs) MUST return `['status' => 'success'|'error'|'validation_error', 'message' => string, 'result' => mixed, 'errors' => array<string, string>, 'csrf_token' => csrf_hash()]` paired with deterministic HTTP status codes (`200`/`201` on `success`, `400`/`422` on `validation_error`, `401`/`403`/`404`/`429`/`500` on `error`) and `X-Robots-Tag: noindex, nofollow`. Any `Transformer` MUST wrap typed `Entity` or DTO instances fed by explicit `->select(...)` queries.

* **6.4 SSE:** Streaming endpoints MUST set `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`, and `X-Robots-Tag: noindex, nofollow`; call `session_write_close()` before the stream loop; emit `csrf_hash()` in the initial packet; flush each packet with `if (ob_get_level() > 0) { ob_flush(); } flush();`; and terminate cleanly when `connection_aborted() !== 0`.

## Part 7: Security Protocols

* **7.1 CSRF:** Protection MUST be enabled and registered globally in `app/Config/Filters.php` (`$globals['before']` includes `'csrf'`). `app/Config/Security.php` MUST set `$redirect = false` so invalid tokens fail with an explicit error instead of CI4's production Referer-based redirect. Forms MUST use `form_open()` or `form_open_multipart()` (duplicate `csrf_field()` **FORBIDDEN**). All JSON responses MUST include `csrf_token`. Layout `<meta name="csrf-token">`, `<meta name="csrf-header">`, and `<meta name="csrf-field">` tags are **REQUIRED**; client JavaScript MUST throw an `Error` if any CSRF `<meta>` element or token string is missing or invalid.

* **7.2 Validation:** Controllers MUST validate all input strictly, assert `$this->validator !== null`, and retrieve data exclusively via `$this->validator->getValidated()`.

* **7.3 Environment Files & Secrets:** At the start of development, applications MUST create both local environment files from the committed CodeIgniter template using `cp env .env && cp env .env.example`; this MUST happen before adding application configuration. `.env` MUST be gitignored and contain developer-specific values only. `.env.example` MUST remain committed, complete, production-ready as a configuration template, and synchronized with every environment key read by the application, every supported environment-specific setting, and every added/removed configuration value. It MUST document required values and provide safe non-secret placeholders for deployment-specific values (for example database credentials, encryption keys, OAuth secrets, and production hostnames); it MUST NOT contain real credentials or imply that placeholder secrets are safe for deployment. Production deployment MUST replace every placeholder with a unique, secure value before launch. Applications MUST read required secrets ONLY via `strict_env('KEY')`, asserting `is_string($val) && $val !== ''` and throwing `RuntimeException` when unset (`env('KEY', 'default')` and hardcoded secrets are **FORBIDDEN**). `service('settings')` MUST NOT be used unless `codeigniter4/settings` is installed and its return value is verified via `instanceof`.

* **7.4 Throttling:** Auth, payment, and heavy endpoints MUST apply `App\Filters\ThrottleFilter` (`throttle` alias in `app/Config/Filters.php`), e.g., `'filter' => 'throttle:5,60,tenant'` or `'filter' => 'throttle:5,60,ip'`. Tenant-specific limits MUST key the throttle bucket strictly by the trusted tenant/account ID (omitting the client IP so IP rotation cannot bypass tenant quotas); unauthenticated/global IP limits MUST pass explicit `'ip'` scope. Throttle keys MUST use the matched route name (preventing parameter-bypass on routes such as `file/download/([0-9]{1,18})`). Filter arguments MUST be validated as positive digit strings (`ctype_digit` and `> 0`, throwing `InvalidArgumentException`). Throttled requests MUST deterministically return HTTP `429 Too Many Requests` (`ResponseInterface`) with `Retry-After` and `X-Robots-Tag: noindex, nofollow` headers (JSON envelope for AJAX/`Accept: application/json`, explicit `429` error body for browser requests; `redirect()->back()` is **FORBIDDEN**).

* **7.5 XSS & URL Safety:** Views MUST escape ALL dynamic scalar values, URLs, tokens, and dates via `esc($v, 'html'|'attr'|'js')`. Dynamic URLs rendered into `href` or `src` attributes MUST be validated for safe schemes (`http`, `https`, or relative `/`, rejecting `//`, `javascript:`, `data:`, and `vbscript:`) via `safe_url()` BEFORE `esc($url, 'attr')`. Exempt ONLY structural helpers: `form_open()`, `form_open_multipart()`, `form_close()`, `$this->include()`, `$this->renderSection()`, `csp_script_nonce()`, `csp_style_nonce()`, and `json_encode($schemaJson, JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR)` inside `<script type="application/ld+json">` (`JSON_HEX_TAG` prevents `</script>` breakout XSS).

## Part 8: Native File Handling, Storage & Streaming

* **Prohibited:** `$_FILES`, `header()`, `file_get_contents()`, `readfile()`.

* **8.1 Private Storage:** `WRITEPATH . 'uploads/[ModuleName]/[userId]/'` MUST hold durable user documents and MUST remain outside `FCPATH`; `WRITEPATH . 'tmp/'` MUST hold only request-scoped temporary files. The path's `userId` MUST come from the authenticated identity, never request input. For shared-tenant applications, storage MUST instead be scoped to the authorized tenant and, where user-private documents are needed, the authenticated user (for example `WRITEPATH . 'uploads/[ModuleName]/[tenantId]/[userId]/'`). Persistent binary data in session and user documents under `public/` are **FORBIDDEN**. Storage MUST use only native CI4/PHP local file handling; cloud services, external object stores, and storage adapters are **FORBIDDEN**. Services MUST move validated uploads with CI4's `UploadedFile::move()` into a generated, MIME-derived filename under the private directory and persist only the relative storage path, validated MIME type, and canonical extension in the record's DB `metadata` within a transaction. If persistence fails after the move, Services MUST roll back the transaction and explicitly `unlink()` the stored file; cleanup failure MUST be logged as `'critical'` and thrown as `RuntimeException`. When re-uploading to a record with a previously stored file, Services MUST delete the superseded file after `transCommit()` succeeds (preventing orphaned files). Downloads MUST authorize the actor and tenant before resolving the stored relative path and MUST use CI4's `DownloadResponse` to stream the existing private file. Durable downloads MUST NOT be deleted after sending. Stored paths MUST be constrained to the resolved user's private storage root; paths from request input MUST NOT be used.

* **8.2–8.4 Uploads:** Controllers MUST narrow `$this->request instanceof IncomingRequest`, retrieve single uploads via `$this->request->getFile('key')` and multiple uploads via `getFileMultiple('key')`, and validate (`uploaded`, `max_size`, `mime_in`, `ext_in`; plus `is_image`, `max_dims` exclusively on image-only endpoints). Services MUST assert `$file instanceof UploadedFile && $file->isValid() && ! $file->hasMoved()` (throwing `RuntimeException` with `$file->getErrorString()`, cleaning up prior files in multi-file loops), inspect bytes via `$file->getMimeType()` against an explicit allowlist (client extension or headers MUST NOT be trusted), generate `$file->getRandomName()` (`getClientName()` is **FORBIDDEN** for storage paths), and assert `$file->move($dir, $name) === true`.

* **8.5 Downloads:** Controllers MUST delegate authorization and private-path resolution to the Service (`DocumentDownload` DTO), set `X-Robots-Tag: noindex, nofollow`, and return CI4's `DownloadResponse` for the durable private file. CI4 `DownloadResponse` sets MIME, `Content-Length`, `Content-Disposition`, and `Content-Transfer-Encoding: binary`, and emits file contents in 1 MiB chunks; it does not use HTTP `Transfer-Encoding: chunked`. Download endpoints MUST sit behind `auth` routes and enforce actor ownership/permissions and record status (`401` unauthenticated, `403` unauthorized, `404` missing record/asset) before streaming. Tests MUST verify the streamed bytes and MUST verify the durable file remains available after the response is sent.

* **8.6 Upload Views:** Upload forms MUST use `form_open_multipart(url_to(...))` (raw `<form enctype=...>` **FORBIDDEN**) with Bootstrap 5.3 `.is-invalid`/`.invalid-feedback` bindings.

## Part 9: Error Handling, Logging & Environment

* **Exceptions:** Services MUST throw typed exceptions (`DomainNotFoundException`, `DomainAuthorizationException`, `RuntimeException`) on failure. Controllers MUST catch typed exceptions (`404` / `403`) and `\Throwable` (`500` or PRG error redirect), log context, and return sanitized messages (Controllers MUST NOT expose raw `$e->getMessage()`). Production errors MUST render `app/Views/errors/html/production.php`.

* **Logging:** Applications MUST log via `log_message('critical'|'error'|'info', $msg, $context)` (`critical`: DB, disk, or private storage cleanup failure; `error`: unexpected runtime, transaction, or upload failure; `info`: business milestones and expected `403`/`404` authorization/lookup denials).

* **Environments:** `.env.example` MUST show the required `CI_ENVIRONMENT`, `app.baseURL`, database connection/group, logging, and other application-consumed keys with safe placeholders; its production profile MUST set `CI_ENVIRONMENT=production`, `display_errors=0`, and Toolbar Off, while the development profile MUST document `CI_ENVIRONMENT=development`, `display_errors=1`, and Toolbar On. Testing MUST use `CI_ENVIRONMENT=testing`, `ini_set('display_errors', '0');` in `app/Config/Boot/testing.php` (overriding the starter default `'1'`), and Toolbar Off. The actual deployment `.env` MUST provide real environment-specific values and MUST NOT be copied from the example without replacing all placeholders. Committing `d()`, `dd()`, `die()`, `var_dump()`, or `print_r()` is **FORBIDDEN**.

## Part 10: Frontend Blueprints & Bootstrap 5.3

* **Framework:** Views MUST maintain full parity with `ux-ui-bootstrap5-architect` and use native Bootstrap 5.3+ utilities and components (`.container`, `.container-fluid`, `.row`, `.col-*`, `.vstack`, `.hstack`, `.gap-*`, `.form-floating`, `.btn-primary`, `.btn-outline-secondary`, `.btn-outline-danger`/`.btn-danger`, `.hstack.gap-2`). The base layout MUST include the complete light/dark `--bs-*` theme-variable mapping and `--theme-*` aliases, plus `:focus-visible` rules (Appendix 9), inside `<style <?= csp_style_nonce() ?>>`; these mandated theme tokens are the ONLY exception to the prohibition on hardcoded hex colors. Other custom component CSS, inline `style=""`, hardcoded hex colors, and third-party CSS frameworks are **FORBIDDEN**.

* **Themes, Surfaces & Layouts:** Layouts MUST render `data-bs-theme="light|dark"` on `<html>`, set `bg-body` on `<body>` (preserving `bg-body-tertiary` stepped card contrast in dark mode), and provide a working, accessible theme toggle that persists `ui-theme` in `localStorage` without silent exception handling. Page views MUST extend `layouts/default`; the layout MUST NOT couple to module routes (module navigation, the single primary header action, and any footer links MUST be injected via `renderSection('nav_items')`, `renderSection('overflow_nav_items')`, `renderSection('primary_action')`, and `renderSection('footer_links')`). The header MUST use the sticky Bootstrap navbar, desktop `navbar-nav`, and offcanvas menu pattern in Appendix 9 (with `<span class="h5 offcanvas-title mb-0">` instead of `<h2>`). Page content MUST preserve light/dark contrast and theme-aware surfaces.

* **Interaction States & Media:** Interactive buttons MUST support Bootstrap default, hover, active, disabled, and submit-bound loading states (`form[data-loading-form="true"]`); submit buttons MUST enter a disabled spinner/loading state while a marked form submits and MUST restore their original state on browser `pageshow` bfcache navigation. Every icon-only button MUST have an accessible name and Bootstrap tooltip. Forms MUST implement default, `.focus-ring`, `.is-invalid`, warning, and `.is-valid` states using server-provided validation messages/state and the accessible feedback markup pattern in Appendix 10. Every `<img>` MUST specify explicit `width`, `height`, and `alt` (`fetchpriority="high"` for LCP hero media; `loading="lazy"` for below-the-fold media), and `public/assets/images/og-default.jpg` (or the configured `metaImage`) MUST exist locally.

* **SEO, Brand, Natural Leads & JSON-LD:** Layouts MUST render `brandName`, `pageTitle` (`[PageTitle] | [BrandName]`, `50–60` chars target), `metaDescription` (`120–155` chars natural active-voice prose), `robotsTag`, conditional `canonicalUrl` (self-canonical on indexable pages including `?page=N`), `metaImage`, `metaImageAlt`, `ogLocale`, and `schemaJson`. Marketing hero `<h1>` copy MUST target `4–10` words (`2–6` words for workspace `<h1>`), paired with natural `.lead` subtext targeting `14–28` words (`1–2` sentences leading cleanly to the primary CTA). `$schemaJson` MUST reflect visible on-page content and MUST be serialized ONLY via `json_encode($schemaJson, JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR)` (manual JSON concatenation or `esc(..., 'js')` is **FORBIDDEN**).

## Part 11: Bootstrap 5.3 Pagination Template

Applications MUST add `'bs_full' => 'App\Views\Pagers\bs_full'` to `$templates` in `app/Config/Pager.php`. File `app/Views/Pagers/bs_full.php` is **REQUIRED** (providing crawlable `<a href="...">` links for search discovery):

```php
<?php

declare(strict_types=1);

use CodeIgniter\Pager\PagerRenderer;
use CodeIgniter\View\View;

/**
 * @var View $this
 * @var PagerRenderer $pager
 */
$pager->setSurroundCount(2);
?>
<nav aria-label="<?= esc(strict_lang('Pager.pageNavigation'), 'attr') ?>">
    <ul class="pagination pagination-sm justify-content-center flex-wrap mb-0">
        <?php if ($pager->hasPreviousPage()) : ?>
            <li class="page-item">
                <a href="<?= esc(safe_url(strict_string($pager->getFirst(), 'Pager first URI')), 'attr') ?>"
                   class="page-link"
                   aria-label="<?= esc(strict_lang('Pager.first'), 'attr') ?>">
                    <span aria-hidden="true">&laquo;&laquo;</span>
                </a>
            </li>
            <li class="page-item">
                <a href="<?= esc(safe_url(strict_string($pager->getPreviousPage(), 'Pager previous URI')), 'attr') ?>"
                   class="page-link"
                   aria-label="<?= esc(strict_lang('Pager.previous'), 'attr') ?>">
                    <span aria-hidden="true">&laquo;</span>
                </a>
            </li>
        <?php else : ?>
            <li class="page-item disabled"><span class="page-link" aria-hidden="true">&laquo;&laquo;</span></li>
            <li class="page-item disabled"><span class="page-link" aria-hidden="true">&laquo;</span></li>
        <?php endif ?>
        <?php foreach ($pager->links() as $link) : ?>
            <li class="page-item <?= strict_bool($link['active'], 'Pager link active') ? 'active' : '' ?>"
                <?= strict_bool($link['active'], 'Pager link active') ? 'aria-current="page"' : '' ?>>
                <a href="<?= esc(safe_url(strict_string($link['uri'], 'Pager link URI')), 'attr') ?>"
                   class="page-link"><?= esc(strict_string($link['title'], 'Pager link title'), 'html') ?></a>
            </li>
        <?php endforeach ?>
        <?php if ($pager->hasNextPage()) : ?>
            <li class="page-item">
                <a href="<?= esc(safe_url(strict_string($pager->getNextPage(), 'Pager next URI')), 'attr') ?>"
                   class="page-link"
                   aria-label="<?= esc(strict_lang('Pager.next'), 'attr') ?>">
                    <span aria-hidden="true">&raquo;</span>
                </a>
            </li>
            <li class="page-item">
                <a href="<?= esc(safe_url(strict_string($pager->getLast(), 'Pager last URI')), 'attr') ?>"
                   class="page-link"
                   aria-label="<?= esc(strict_lang('Pager.last'), 'attr') ?>">
                    <span aria-hidden="true">&raquo;&raquo;</span>
                </a>
            </li>
        <?php else : ?>
            <li class="page-item disabled"><span class="page-link" aria-hidden="true">&raquo;</span></li>
            <li class="page-item disabled"><span class="page-link" aria-hidden="true">&raquo;&raquo;</span></li>
        <?php endif ?>
    </ul>
</nav>

```

## Part 12: Tooling, CLI & Publisher

* **Spark Commands:** Commands MUST extend `CodeIgniter\CLI\BaseCommand` in `app/Commands/` or module `Commands/`, defining `$group`, `$name`, `$description`, `$usage`, `$arguments`, `$options` (untyped per CI4 parent exemption, with `@var` PHPDoc), and `run(array $params): int` catching `\Throwable` and returning `\EXIT_SUCCESS` or `\EXIT_ERROR`. Tenant jobs MUST receive or resolve an explicit tenant scope; cross-tenant processing MUST be limited to documented, privileged system-wide commands and MUST apply each tenant's isolation and logging rules.

* **Prompts & Signals:** Interactive commands MUST use `CLI::prompt()` / `CLI::promptByKey()` with validation callbacks. Daemons MUST use `CodeIgniter\CLI\SignalTrait`, invoke `$this->registerSignals()`, loop on `while (! $this->shouldTerminate())`, and call `$this->unregisterSignals()` inside `finally` for deterministic `SIGINT`/`SIGTERM` cleanup.

* **Assets (`Publisher`):** Vendor assets MUST be deployed to `public/assets/vendor/` via `CodeIgniter\Publisher\Publisher`. Manual `public/` copy-paste and runtime external CDN links in layouts are **FORBIDDEN**.

* **Static Analysis Configuration:** `phpstan.neon.dist` MUST set level 8 and include both `vendor/phpstan/phpstan-strict-rules/rules.neon` and `vendor/codeigniter/phpstan-codeigniter/extension.neon`; it MUST bootstrap `vendor/autoload.php` and a root `phpstan-bootstrap.php` defining `APPPATH`, `APP_NAMESPACE`, `SYSTEMPATH`, `ROOTPATH`, `FCPATH`, `WRITEPATH`, `ENVIRONMENT`, `EXIT_SUCCESS`, and `EXIT_ERROR` for analysis. Analysis MUST scan CI4 `system/Common.php`, CI4 helper definitions, and authored helpers; analyze all authored pure-PHP files; and exclude mixed PHP/HTML views and pager templates from PHPStan. Those templates MUST receive `php -l` and the dedicated template-pattern check instead. Verification pipelines MUST execute `phpstan analyse --no-progress`, `phpcs --standard=PSR12` on authored pure-PHP paths, and `phpunit --no-coverage`.

### `phpstan-bootstrap.php`

```php
<?php

declare(strict_types=1);

define('APPPATH', __DIR__ . '/app/');
define('APP_NAMESPACE', 'App');
define('SYSTEMPATH', __DIR__ . '/vendor/codeigniter4/framework/system/');
define('ROOTPATH', __DIR__ . '/');
define('FCPATH', __DIR__ . '/public/');
define('WRITEPATH', __DIR__ . '/writable/');
define('ENVIRONMENT', 'testing');
define('EXIT_SUCCESS', 0);
define('EXIT_ERROR', 1);

```

## Part 13: Advanced Architecture

* **View Cells & Decorators:** Reusable data-fetching UI widgets MUST be implemented as `CodeIgniter\View\Cells\Cell` (`view_cell(...)`); service calls inside raw views are **FORBIDDEN**. Global output transforms MUST implement `CodeIgniter\View\ViewDecoratorInterface` in `Config\View::$decorators`.

* **Events:** Non-blocking secondary actions (emails, metrics) MUST trigger via `CodeIgniter\Events\Events::trigger('eventName', $payload)`.

* **CSP & CORS:** Applications MUST enable `public bool $CSPEnabled = true;` in `app/Config/App.php` and configure strict CSP directives in `app/Config/ContentSecurityPolicy.php` using `<?= csp_script_nonce() ?>` and `<?= csp_style_nonce() ?>` exclusively (`{csp-script-nonce}` placeholder strings are **FORBIDDEN**). CORS MUST be managed via `CodeIgniter\Filters\Cors` (`cors` alias, `app/Config/Cors.php`); wildcard `*` origins in production are **FORBIDDEN**.

* **Worker Mode:** Under long-lived worker runtimes (FrankenPHP, RoadRunner, Swoole via a dedicated worker adapter package), services MUST NOT store mutable request state in static properties; controllers MUST be instantiated per request and request-scoped services MUST be reset via `Services::reset()` or non-shared factories.

## Part 14: Testing Architecture

* **Suite & Clock:** PHPUnit (`./vendor/bin/phpunit`) is **REQUIRED** for every module, service, model, controller, filter, and command (`php spark test` does not exist in core CI4). Tests MUST extend `CodeIgniter\Test\CIUnitTestCase`, call `parent::setUp()` / `parent::tearDown()`, freeze time with `Time::setTestNow(...)`, and restore with `Time::setTestNow()`.

* **Database (`DatabaseTestTrait`):** Database tests MUST declare `protected $migrate = true;` and `protected $namespace = 'App\Modules\[ModuleName]';` (or `null` / `array<int, string>` when core `App` migrations are also needed). CI4 refreshes migrations per test by default; tests MUST use an isolated database whose driver supports every migration attribute (the shown MySQL-specific table options require MySQL/MariaDB, not the appstarter's default SQLite test group in `app/Config/Database.php::$tests`). Tests MUST assert state via `seeInDatabase()`, `dontSeeInDatabase()`, and `seeNumRecords($expected, $table, $where)`; the third argument is **REQUIRED**, including `[]` for no criteria.

* **Data (`Fabricator`):** Tests MUST use `CodeIgniter\Test\Fabricator` with test-only faker subclasses under `tests/_support/Fakers/` implementing `fake(Generator &$faker): array`. Production `Models/` MUST NOT import `Faker\Generator` (`--no-dev` safe). Raw SQL `INSERT` statements in tests are **FORBIDDEN**.

* **HTTP (`FeatureTestTrait`):** Feature tests MUST resolve requests from named routes and pass a relative URI path to `$this->get()`, `$this->post()`, `$this->put()`, and `$this->delete()`: CI4 `url_to()` returns a full absolute URL, while `FeatureTestTrait` expects a path. Tests MUST normalize the path from `url_to()` and remove the configured `indexPage` prefix; redirects MUST be asserted against the full `url_to()` value. Mutations MUST include `csrf_token() => csrf_hash()`, authenticated flows MUST use `withSession([...])`, and tests MUST assert `TestResponse` (`assertStatus()`, `assertOK()`, `assertRedirectTo()`, `assertSessionHas()`, `assertSee()`).

* **Mocks:** Tests MUST inject test doubles via `\Config\Services::injectMock('name', $mock)` and reset them deterministically in `tearDown()` via `\Config\Services::reset()`.

## Part 15: Boot & Deployment SOP

* **Local Boot:** At the start of development, run `cp env .env && cp env .env.example`, then configure local-only values in `.env` and safe documented placeholders in `.env.example`; verify `.env` is ignored and `.env.example` is tracked. Keep the example synchronized whenever configuration keys or required environment values change, without copying local secrets into it. Then ensure `app/Database/Seeds/MainSeeder.php` (including a deterministic local verification credential when `'auth'` routes exist) and `public/assets/images/og-default.jpg` are provisioned, and run `composer install` -> `php spark migrate --all` -> `php spark db:seed MainSeeder`.

* **Production Deploy:** (1) `CI_ENVIRONMENT = production`, `display_errors = 0`; (2) `composer install --no-dev --optimize-autoloader --no-interaction`; (3) `php spark optimize`; (4) `php spark migrate --all`; (5) Set web server document root strictly to `/public` (block `/app`, `/system`, `/writable`, `/vendor`; grant web user write access exclusively to `writable/`).

## Part 16: Endpoint Verification & Log-Auditing Loop

1. Engineers MUST verify every route in `php spark routes` via headless browser or `curl -i` (engineers MUST NOT pass `-L`, so intermediate status codes and PRG `Location` headers are verified explicitly; mutating `POST`/`PUT`/`PATCH`/`DELETE` routes MUST be tested with valid CSRF tokens; protected routes MUST be verified both unauthenticated for `401`/login redirect and authenticated via a live session cookie from the login boundary; assuming template correctness without execution is **FORBIDDEN**).

2. Engineers MUST inspect `writable/logs/*.log` simultaneously for exceptions, DB warnings, or PHP notices.

3. On any failure, engineers MUST analyze the stack trace -> fix per MVC-S -> purge `writable/logs/*.log` (preserving `.gitkeep` and `index.html`) -> re-test -> repeat until every route passes with zero `'warning'`, `'error'`, or `'critical'` log entries (and zero PHP notices or DB warnings).

## Appendix: Canonical Reference Implementation

### 1. Starter Configuration Deltas (Add/Edit Only)

#### `app/Config/Autoload.php` (Add Module Namespace to `$psr4`)

```php
public $psr4 = [
    APP_NAMESPACE              => APPPATH,
    'App\Modules\[ModuleName]' => APPPATH . 'Modules/[ModuleName]',
];

```

#### `app/Controllers/BaseController.php` (Uncomment & Set Core Helpers in `initController()`)

```php
$this->helpers = ['strict_view', 'form'];

```

#### `app/Config/Filters.php` (Add Custom Aliases & Enable Global CSRF)

```php
// Add to existing $aliases:
'auth'     => \App\Filters\AuthFilter::class,
'throttle' => \App\Filters\ThrottleFilter::class,

// Uncomment in $globals['before']:
'csrf',

```

#### `app/Config/App.php`, `app/Config/Security.php` & `app/Config/Boot/testing.php`

* `app/Config/App.php`: set `public bool $CSPEnabled = true;`

* `app/Config/Security.php`: set `public bool $redirect = false;`

* `app/Config/Boot/testing.php`: set `ini_set('display_errors', '0');`

#### `app/Config/ContentSecurityPolicy.php` (Directive Property Overrides)

```php
public $defaultSrc     = ['self'];
public $scriptSrc      = ['self'];
public array|string $scriptSrcElem = ['self'];
public array|string $scriptSrcAttr = ['none'];
public $styleSrc       = ['self'];
public array|string $styleSrcElem  = ['self'];
public array|string $styleSrcAttr  = ['none'];
public $imageSrc       = ['self', 'data:'];
public $connectSrc     = ['self'];
public $fontSrc        = ['self'];
public $baseURI        = ['self'];
public $formAction     = ['self'];
public $frameAncestors = ['none'];
public $objectSrc      = ['none'];

```

The application MUST verify the generated CSP response header and matching nonce attributes over HTTP.

### 2. `app/Modules/[ModuleName]/Config/Services.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Config;

use App\Modules\[ModuleName]\Libraries\DomainService;
use App\Modules\[ModuleName]\Models\DomainModel;
use App\Modules\[ModuleName]\Models\DomainsModel;
use CodeIgniter\Config\BaseService;
use RuntimeException;

/**
 * Module service container definitions.
 *
 * @package App\Modules\[ModuleName]\Config
 * @author  Senior Developer
 * @since   1.0.0
 */
class Services extends BaseService
{
    /**
     * Resolves the DomainService instance.
     *
     * @param DomainModel|null  $domainModel  Injected domain record model for test overrides.
     * @param DomainsModel|null $domainsModel Injected parent domain model for test overrides.
     * @param bool              $getShared    Whether to return the shared container instance.
     *
     * @return DomainService
     *
     * @throws RuntimeException When the shared service cannot be resolved.
     */
    public static function domainService(
        ?DomainModel $domainModel = null,
        ?DomainsModel $domainsModel = null,
        bool $getShared = true
    ): DomainService {
        if ($getShared) {
            $service = static::getSharedInstance('domainService', $domainModel, $domainsModel);
            if (! $service instanceof DomainService) {
                throw new RuntimeException('Failed to resolve shared DomainService instance.');
            }

            return $service;
        }

        if ($domainModel === null) {
            $domainModel = model(DomainModel::class);
        }
        if ($domainsModel === null) {
            $domainsModel = model(DomainsModel::class);
        }

        return new DomainService($domainModel, $domainsModel);
    }
}

```

### 3. `app/Modules/[ModuleName]/Config/Routes.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Config;

use CodeIgniter\Router\RouteCollection;

/** @var RouteCollection $routes */
$routes->group(
    'domain',
    ['namespace' => 'App\Modules\[ModuleName]\Controllers'],
    static function (RouteCollection $routes): void {
        $routes->get(
            'record',
            'DomainController::index',
            ['as' => 'domain.record.index', 'filter' => 'auth']
        );
        $routes->get(
            'record/new',
            'DomainController::new',
            ['as' => 'domain.record.new', 'filter' => 'auth']
        );
        $routes->post(
            'record',
            'DomainController::create',
            ['as' => 'domain.record.create', 'filter' => ['auth', 'throttle:5,60,tenant']]
        );
        $routes->get(
            'record/([0-9]{1,18})/edit',
            'DomainController::edit/$1',
            ['as' => 'domain.record.edit', 'filter' => 'auth']
        );
        $routes->put(
            'record/([0-9]{1,18})',
            'DomainController::update/$1',
            ['as' => 'domain.record.update', 'filter' => ['auth', 'throttle:10,60,tenant']]
        );
        $routes->delete(
            'record/([0-9]{1,18})',
            'DomainController::delete/$1',
            ['as' => 'domain.record.delete', 'filter' => ['auth', 'throttle:10,60,tenant']]
        );
        $routes->post(
            'file/upload',
            'DomainController::upload',
            ['as' => 'domain.file.upload', 'filter' => ['auth', 'throttle:10,60,tenant']]
        );
        $routes->get(
            'file/download/([0-9]{1,18})',
            'DomainController::download/$1',
            ['as' => 'domain.file.download', 'filter' => ['auth', 'throttle:30,60,tenant']]
        );
    }
);

```

### 4. Session Actor & Security Filters (`app/Libraries/` & `app/Filters/`)

#### `app/Libraries/SessionActor.php`

```php
<?php

declare(strict_types=1);

namespace App\Libraries;

use RuntimeException;

/**
 * Centralized, deterministic session actor identity validator.
 *
 * @package App\Libraries
 * @author  Senior Developer
 * @since   1.0.0
 */
final class SessionActor
{
    /**
     * Resolves and strictly validates the authenticated actor ID from session.
     *
     * @return int|null Positive actor ID, or null when unauthenticated.
     *
     * @throws RuntimeException When the session user_id value is malformed.
     */
    public static function resolveId(): ?int
    {
        $raw = session('user_id');
        if ($raw === null) {
            return null;
        }
        if (is_int($raw) && $raw > 0) {
            return $raw;
        }
        if (is_string($raw) && ctype_digit($raw) && (int) $raw > 0) {
            return (int) $raw;
        }

        throw new RuntimeException('Malformed session user_id value.');
    }
}

```

#### `app/Filters/AuthFilter.php`

```php
<?php

declare(strict_types=1);

namespace App\Filters;

use App\Libraries\SessionActor;
use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use RuntimeException;

/**
 * Requires a strictly validated authenticated actor in the session.
 *
 * @package App\Filters
 * @author  Senior Developer
 * @since   1.0.0
 */
final class AuthFilter implements FilterInterface
{
    /**
     * Rejects requests without an authenticated actor.
     *
     * @param RequestInterface        $request   Current incoming HTTP request.
     * @param array<int, string>|null $arguments Filter arguments.
     *
     * @return ResponseInterface|null
     *
     * @throws RuntimeException When the response service is unavailable or session actor value is malformed.
     */
    public function before(
        RequestInterface $request,
        $arguments = null
    ): ?ResponseInterface {
        if (SessionActor::resolveId() !== null) {
            return null;
        }

        $response = service('response');
        if (! $response instanceof ResponseInterface) {
            throw new RuntimeException('Response service is unavailable.');
        }

        return $response->setStatusCode(401, 'Unauthorized');
    }

    /**
     * Leaves the generated response unchanged.
     *
     * @param RequestInterface        $request   Current incoming HTTP request.
     * @param ResponseInterface       $response  Generated HTTP response.
     * @param array<int, string>|null $arguments Filter arguments.
     *
     * @return ResponseInterface|null
     */
    public function after(
        RequestInterface $request,
        ResponseInterface $response,
        $arguments = null
    ): ?ResponseInterface {
        return null;
    }
}

```

#### `app/Filters/ThrottleFilter.php`

```php
<?php

declare(strict_types=1);

namespace App\Filters;

use App\Libraries\SessionActor;
use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\IncomingRequest;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Router\Router;
use CodeIgniter\Throttle\ThrottlerInterface;
use InvalidArgumentException;
use RuntimeException;

/**
 * Deterministic rate-limiting filter returning HTTP 429 on limit exhaustion.
 *
 * @package App\Filters
 * @author  Senior Developer
 * @since   1.0.0
 */
class ThrottleFilter implements FilterInterface
{
    // --- Helper Methods ---

    /**
     * Resolves a parameter-invariant named route identifier for rate-limit bucketing.
     *
     * @return string
     *
     * @throws RuntimeException When the router service is unavailable or the matched route has no name.
     */
    private function resolveRouteBucket(): string
    {
        $router = service('router');
        if (! $router instanceof Router) {
            throw new RuntimeException('Router service is unavailable.');
        }

        $options = $router->getMatchedRouteOptions();
        if (! is_array($options) || ! isset($options['as']) || ! is_string($options['as']) || $options['as'] === '') {
            throw new RuntimeException('Matched route MUST define a non-empty route name ("as") for throttling.');
        }

        return $options['as'];
    }

    // --- Public API ---

    /**
     * Enforces request throttling before controller dispatch.
     *
     * @param RequestInterface        $request   Current incoming HTTP request.
     * @param array<int, string>|null $arguments Filter arguments [limit, seconds, scope].
     *
     * @return ResponseInterface|null
     *
     * @throws InvalidArgumentException When filter arguments or scope are invalid.
     * @throws RuntimeException         When throttler, URI, tenant scope, or response services fail.
     */
    public function before(
        RequestInterface $request,
        $arguments = null
    ): ?ResponseInterface {
        if (! $request instanceof IncomingRequest) {
            return null;
        }
        if ($arguments === null || count($arguments) !== 3) {
            throw new InvalidArgumentException('ThrottleFilter requires throttle:[limit],[seconds],[scope].');
        }
        if (! ctype_digit($arguments[0]) || ! ctype_digit($arguments[1])) {
            throw new InvalidArgumentException('ThrottleFilter arguments must be positive integers.');
        }

        $capacity = (int) $arguments[0];
        $seconds  = (int) $arguments[1];
        if ($capacity <= 0 || $seconds <= 0) {
            throw new InvalidArgumentException('ThrottleFilter limit and window must exceed zero.');
        }

        $scope = $arguments[2];
        if ($scope !== 'tenant' && $scope !== 'ip') {
            throw new InvalidArgumentException('ThrottleFilter scope must be "tenant" or "ip".');
        }

        $throttler = service('throttler');
        if (! $throttler instanceof ThrottlerInterface) {
            throw new RuntimeException('Throttler service is unavailable.');
        }

        $subject = $request->getIPAddress();
        if ($scope === 'tenant') {
            $tenantId = SessionActor::resolveId();
            if ($tenantId === null) {
                throw new RuntimeException('Authenticated tenant scope is unavailable to ThrottleFilter.');
            }
            $subject = (string) $tenantId;
        }

        $key = 'throttle_' . hash('sha256', $scope . '|' . $subject . '|' . $this->resolveRouteBucket());
        if ($throttler->check($key, $capacity, $seconds, 1) === false) {
            $response = service('response');
            if (! $response instanceof ResponseInterface) {
                throw new RuntimeException('Response service is unavailable.');
            }

            $response->setStatusCode(429, 'Too Many Requests')
                ->setHeader('Retry-After', (string) $seconds)
                ->setHeader('X-Robots-Tag', 'noindex, nofollow');

            if ($request->isAJAX() || str_contains($request->getHeaderLine('Accept'), 'application/json')) {
                return $response->setJSON([
                    'status'     => 'error',
                    'message'    => 'Too many requests. Please try again later.',
                    'result'     => null,
                    'errors'     => [],
                    'csrf_token' => csrf_hash(),
                ]);
            }

            return $response->setBody('Too many requests. Please try again later.');
        }

        return null;
    }

    /**
     * Post-controller hook (no-op).
     *
     * @param RequestInterface        $request   Current HTTP request.
     * @param ResponseInterface       $response  Generated HTTP response.
     * @param array<int, string>|null $arguments Filter arguments.
     *
     * @return ResponseInterface|null
     */
    public function after(
        RequestInterface $request,
        ResponseInterface $response,
        $arguments = null
    ): ?ResponseInterface {
        return null;
    }
}

```

### 5. `app/Modules/[ModuleName]/Database/Migrations/`

#### `CreateDomainsTable.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Database\Migrations;

use CodeIgniter\Database\Migration;

/**
 * Creates the parent domains reference table.
 *
 * @package App\Modules\[ModuleName]\Database\Migrations
 * @author  Senior Developer
 * @since   1.0.0
 */
class CreateDomainsTable extends Migration
{
    /**
     * Applies the migration schema changes.
     *
     * @return void
     */
    public function up(): void
    {
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'unsigned'       => true,
                'auto_increment' => true,
                'null'           => false,
            ],
            'slug' => [
                'type'       => 'VARCHAR',
                'constraint' => 120,
                'null'       => false,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => false,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);
        $this->forge->addKey('id', true);
        $this->forge->addUniqueKey('slug'); // Globally shared reference catalog.
        $this->forge->createTable('domains', true, [
            'ENGINE'        => 'InnoDB',
            'CHARACTER SET' => 'utf8mb4',
            'COLLATE'       => 'utf8mb4_unicode_ci',
            'ROW_FORMAT'    => 'DYNAMIC',
        ]);
    }

    /**
     * Reverts the migration schema changes.
     *
     * @return void
     */
    public function down(): void
    {
        $this->forge->dropTable('domains', true);
    }
}

```

#### `CreateDomainTable.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Database\Migrations;

use CodeIgniter\Database\Migration;

/**
 * Creates the domain_records schema with strict foreign keys and indexes.
 *
 * @package App\Modules\[ModuleName]\Database\Migrations
 * @author  Senior Developer
 * @since   1.0.0
 */
class CreateDomainTable extends Migration
{
    /**
     * Applies the migration schema changes.
     *
     * @return void
     */
    public function up(): void
    {
        $this->forge->addField([
            'id' => [
                'type'           => 'INT',
                'unsigned'       => true,
                'auto_increment' => true,
                'null'           => false,
            ],
            'domain_id' => [
                'type'     => 'INT',
                'unsigned' => true,
                'null'     => false,
            ],
            'owner_id' => [
                'type'     => 'INT',
                'unsigned' => true,
                'null'     => false,
            ],
            'value' => [
                'type'       => 'DECIMAL',
                'constraint' => '12,2',
                'default'    => '0.00',
                'null'       => false,
            ],
            'is_active' => [
                'type'       => 'TINYINT',
                'constraint' => 1,
                'default'    => 0,
                'null'       => false,
            ],
            'metadata' => [
                'type' => 'TEXT',
                'null' => true,
            ],
            'created_at' => [
                'type' => 'DATETIME',
                'null' => false,
            ],
            'updated_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
            'deleted_at' => [
                'type' => 'DATETIME',
                'null' => true,
            ],
        ]);
        $this->forge->addField('active_key TINYINT(1) GENERATED ALWAYS AS (IF(deleted_at IS NULL, 1, NULL)) VIRTUAL');
        $this->forge->addKey('id', true);
        $this->forge->addKey('domain_id');
        $this->forge->addKey(['domain_id', 'is_active']);
        $this->forge->addUniqueKey(['owner_id', 'domain_id', 'active_key']);
        $this->forge->addKey('created_at');
        $this->forge->addForeignKey('domain_id', 'domains', 'id', 'CASCADE', 'RESTRICT');
        $this->forge->createTable('domain_records', true, [
            'ENGINE'        => 'InnoDB',
            'CHARACTER SET' => 'utf8mb4',
            'COLLATE'       => 'utf8mb4_unicode_ci',
            'ROW_FORMAT'    => 'DYNAMIC',
        ]);
    }

    /**
     * Reverts the migration schema changes.
     *
     * @return void
     */
    public function down(): void
    {
        $this->forge->dropTable('domain_records', true);
    }
}

```

### 6. `Entities/` & `Models/`

#### `Entities/DomainEntity.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Entities;

use CodeIgniter\Entity\Entity;
use CodeIgniter\I18n\Time;

/**
 * Persistent domain record entity.
 *
 * @package App\Modules\[ModuleName]\Entities
 * @author  Senior Developer
 * @since   1.0.0
 *
 * @property int                       $id
 * @property int                       $domain_id
 * @property int                       $owner_id
 * @property string                    $value
 * @property bool                      $is_active
 * @property array<string, mixed>|null $metadata
 * @property Time|null                 $created_at
 * @property Time|null                 $updated_at
 * @property Time|null                 $deleted_at
 */
class DomainEntity extends Entity
{
    /**
     * Attribute cast definitions.
     *
     * @var array<string, string>
     */
    protected $casts = [
        'id'        => 'integer',
        'domain_id' => 'integer',
        'owner_id'  => 'integer',
        'value'     => 'string',
        'is_active' => 'boolean',
        'metadata'  => '?json-array',
    ];

    /**
     * Timestamp fields mutated to Time instances.
     *
     * @var list<string>
     */
    protected $dates = ['created_at', 'updated_at', 'deleted_at'];
}

```

#### `Entities/DomainsEntity.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Entities;

use CodeIgniter\Entity\Entity;
use CodeIgniter\I18n\Time;

/**
 * Persistent parent-domain entity.
 *
 * @package App\Modules\[ModuleName]\Entities
 * @author  Senior Developer
 * @since   1.0.0
 *
 * @property int       $id
 * @property string    $slug
 * @property Time|null $created_at
 * @property Time|null $updated_at
 * @property Time|null $deleted_at
 */
class DomainsEntity extends Entity
{
    /**
     * Attribute cast definitions.
     *
     * @var array<string, string>
     */
    protected $casts = [
        'id'   => 'integer',
        'slug' => 'string',
    ];

    /**
     * Timestamp fields mutated to Time instances.
     *
     * @var list<string>
     */
    protected $dates = ['created_at', 'updated_at', 'deleted_at'];
}

```

#### `Models/DomainModel.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Models;

use App\Modules\[ModuleName]\Entities\DomainEntity;
use CodeIgniter\Model;

/**
 * Persistence gateway for domain_records records.
 *
 * @package App\Modules\[ModuleName]\Models
 * @author  Senior Developer
 * @since   1.0.0
 *
 * @property-read \CodeIgniter\Database\BaseConnection<mixed, mixed> $db
 */
class DomainModel extends Model
{
    /**
     * Explicit column list for listing views.
     */
    public const SELECT_LIST_COLUMNS = 'id, domain_id, owner_id, value, is_active, created_at';

    /**
     * Explicit full column list for newly created record hydration.
     */
    public const SELECT_FULL_COLUMNS = 'id, domain_id, owner_id, value, is_active, metadata, '
        . 'created_at, updated_at, deleted_at';

    /**
     * Explicit column list for authorized upload and download operations.
     */
    public const SELECT_DOCUMENT_COLUMNS = 'id, domain_id, owner_id, is_active, metadata';

    /**
     * Explicit column list for batch synchronization candidate queries.
     */
    public const SELECT_SYNC_COLUMNS = 'id, owner_id';

    /**
     * Target database table name.
     *
     * @var string
     */
    protected $table = 'domain_records';

    /**
     * Primary key column name.
     *
     * @var string
     */
    protected $primaryKey = 'id';

    /**
     * Entity class hydrated on queries.
     *
     * @var 'array'|'object'|class-string
     */
    protected $returnType = DomainEntity::class;

    /**
     * Mass-assignable columns.
     *
     * @var list<string>
     */
    protected $allowedFields = ['domain_id', 'owner_id', 'value', 'is_active', 'metadata'];

    /**
     * Enables automatic timestamp management.
     *
     * @var bool
     */
    protected $useTimestamps = true;

    /**
     * Database datetime format string.
     *
     * @var 'date'|'datetime'|'int'
     */
    protected $dateFormat = 'datetime';

    /**
     * Creation timestamp column.
     *
     * @var string
     */
    protected $createdField = 'created_at';

    /**
     * Update timestamp column.
     *
     * @var string
     */
    protected $updatedField = 'updated_at';

    /**
     * Soft-delete timestamp column.
     *
     * @var string
     */
    protected $deletedField = 'deleted_at';

    /**
     * Enables soft deletes on stateful records.
     *
     * @var bool
     */
    protected $useSoftDeletes = true;
}

```

#### `Models/DomainsModel.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Models;

use App\Modules\[ModuleName]\Entities\DomainsEntity;
use CodeIgniter\Model;

/**
 * Persistence gateway for parent domains records.
 *
 * @package App\Modules\[ModuleName]\Models
 * @author  Senior Developer
 * @since   1.0.0
 *
 * @property-read \CodeIgniter\Database\BaseConnection<mixed, mixed> $db
 */
class DomainsModel extends Model
{
    /**
     * Explicit primary-key lookup column list.
     */
    public const SELECT_ID_COLUMN = 'id';

    /**
     * Target database table name.
     *
     * @var string
     */
    protected $table = 'domains';

    /**
     * Primary key column name.
     *
     * @var string
     */
    protected $primaryKey = 'id';

    /**
     * Entity type for parent domain rows.
     *
     * @var 'array'|'object'|class-string
     */
    protected $returnType = DomainsEntity::class;

    /**
     * Mass-assignable columns.
     *
     * @var list<string>
     */
    protected $allowedFields = ['slug'];

    /**
     * Enables automatic timestamp management.
     *
     * @var bool
     */
    protected $useTimestamps = true;

    /**
     * Database datetime format string.
     *
     * @var 'date'|'datetime'|'int'
     */
    protected $dateFormat = 'datetime';

    /**
     * Creation timestamp column.
     *
     * @var string
     */
    protected $createdField = 'created_at';

    /**
     * Update timestamp column.
     *
     * @var string
     */
    protected $updatedField = 'updated_at';

    /**
     * Soft-delete timestamp column.
     *
     * @var string
     */
    protected $deletedField = 'deleted_at';

    /**
     * Enables soft deletes.
     *
     * @var bool
     */
    protected $useSoftDeletes = true;
}

```

### 7. `Libraries/` (DTO, Typed Exceptions & `DomainService`)

#### `Libraries/DocumentDownload.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Libraries;

/**
 * Immutable DTO representing an authorized private document download.
 *
 * @package App\Modules\[ModuleName]\Libraries
 * @author  Senior Developer
 * @since   1.0.0
 */
final class DocumentDownload
{
    /**
     * Constructs the download descriptor.
     *
     * @param string $filePath     Absolute path to the authorized private file in WRITEPATH.
     * @param string $downloadName Safe client-facing filename with verified extension.
     */
    public function __construct(
        public readonly string $filePath,
        public readonly string $downloadName
    ) {
    }
}

```

#### `Libraries/DomainNotFoundException.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Libraries;

use RuntimeException;

/**
 * Thrown when a requested domain record or private document does not exist.
 *
 * @package App\Modules\[ModuleName]\Libraries
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainNotFoundException extends RuntimeException
{
}

```

#### `Libraries/DomainAuthorizationException.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Libraries;

use RuntimeException;

/**
 * Thrown when an actor lacks authorization for a domain resource.
 *
 * @package App\Modules\[ModuleName]\Libraries
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainAuthorizationException extends RuntimeException
{
}

```

#### `Libraries/DomainService.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Libraries;

use App\Modules\[ModuleName]\Entities\DomainEntity;
use App\Modules\[ModuleName]\Entities\DomainsEntity;
use App\Modules\[ModuleName]\Models\DomainModel;
use App\Modules\[ModuleName]\Models\DomainsModel;
use CodeIgniter\Database\BaseConnection;
use CodeIgniter\HTTP\Files\UploadedFile;
use InvalidArgumentException;
use RuntimeException;
use Throwable;

/**
 * Business logic orchestrator for domain records and document storage.
 *
 * @package App\Modules\[ModuleName]\Libraries
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainService
{
    /**
     * Allowed MIME types mapped to canonical file extensions.
     *
     * @var array<string, string>
     */
    private const ALLOWED_MIME_EXTENSIONS = [
        'application/pdf' => 'pdf',
        'image/jpeg'      => 'jpg',
        'image/png'       => 'png',
    ];

    /**
     * Injected domain persistence model.
     *
     * @var DomainModel
     */
    protected DomainModel $domainModel;

    /**
     * Injected parent domain catalog model.
     *
     * @var DomainsModel
     */
    protected DomainsModel $domainsModel;

    /**
     * Constructs the DomainService instance.
     *
     * @param DomainModel  $domainModel  Injected domain record model.
     * @param DomainsModel $domainsModel Injected parent domain model.
     */
    public function __construct(DomainModel $domainModel, DomainsModel $domainsModel)
    {
        $this->domainModel  = $domainModel;
        $this->domainsModel = $domainsModel;
    }

    // --- Helper Methods ---

    /**
     * Returns the active BaseConnection instance.
     *
     * @return BaseConnection<mixed, mixed>
     */
    private function requireConnection(): BaseConnection
    {
        return $this->domainModel->db;
    }

    /**
     * Ensures a private storage directory exists with 0755 permissions.
     *
     * @param string $dir Absolute directory path under WRITEPATH.
     *
     * @return void
     *
     * @throws RuntimeException When directory creation fails.
     */
    private function ensureDirectory(string $dir): void
    {
        if (! is_dir($dir) && ! mkdir($dir, 0755, true) && ! is_dir($dir)) {
            throw new RuntimeException('Failed to create private storage directory: ' . $dir);
        }
    }

    /**
     * Validates and resolves a relative upload path confined to the actor's private directory.
     *
     * @param string $relativePath Relative path under WRITEPATH.
     * @param int    $actorId      Authenticated actor identifier (> 0).
     *
     * @return string|null Canonical absolute file path, or null when the file does not exist.
     *
     * @throws RuntimeException When the path escapes the actor's private storage directory.
     */
    private function resolveContainedPath(string $relativePath, int $actorId): ?string
    {
        $expectedPrefix = 'uploads/domain/' . $actorId . '/';
        if (
            ! str_starts_with($relativePath, $expectedPrefix)
            || str_contains($relativePath, '..')
            || str_contains($relativePath, '\\')
        ) {
            throw new RuntimeException('Stored document path escapes its private storage directory.');
        }

        $storageRoot  = realpath(WRITEPATH . 'uploads/domain/' . $actorId);
        $resolvedPath = realpath(WRITEPATH . $relativePath);
        if ($storageRoot === false || $resolvedPath === false) {
            return null;
        }
        if (! str_starts_with($resolvedPath, $storageRoot . DIRECTORY_SEPARATOR)) {
            throw new RuntimeException('Resolved document path escapes its private storage directory.');
        }

        return $resolvedPath;
    }

    /**
     * Removes a superseded private upload file without failing a committed transaction.
     *
     * @param string|null $previousRelativePath Prior relative storage path.
     * @param string      $currentRelativePath  Newly committed relative storage path.
     * @param int         $actorId              Authenticated actor identifier.
     *
     * @return void
     */
    private function cleanupSupersededUpload(
        ?string $previousRelativePath,
        string $currentRelativePath,
        int $actorId
    ): void {
        if ($previousRelativePath === null || $previousRelativePath === $currentRelativePath) {
            return;
        }

        try {
            $previousPath = $this->resolveContainedPath($previousRelativePath, $actorId);
        } catch (RuntimeException $e) {
            log_message('error', 'Refused cleanup of invalid superseded upload path: ' . $e->getMessage(), [
                'previous_path' => $previousRelativePath,
                'actor_id'      => $actorId,
            ]);

            return;
        }

        if ($previousPath !== null && is_file($previousPath) && ! unlink($previousPath)) {
            log_message('error', 'Failed to delete superseded private upload', [
                'previous_path' => $previousPath,
                'actor_id'      => $actorId,
            ]);
        }
    }

    // --- Public API ---

    /**
     * Persists a new DomainEntity inside an explicit database transaction.
     *
     * @param DomainEntity $entity   Validated entity to persist.
     * @param int          $tenantId Authenticated tenant/account identifier.
     *
     * @return DomainEntity
     *
     * @throws InvalidArgumentException When tenant scope or domain identifiers are invalid.
     * @throws DomainNotFoundException  When the referenced parent domain does not exist.
     * @throws RuntimeException         When insertion, retrieval, or commit fails.
     * @throws Throwable                When an unexpected persistence error occurs.
     */
    public function createRecord(DomainEntity $entity, int $tenantId): DomainEntity
    {
        if ($tenantId <= 0 || $entity->owner_id !== $tenantId || $entity->domain_id <= 0) {
            throw new InvalidArgumentException('Tenant scope or domain identifier is invalid.');
        }

        /** @var DomainsEntity|null $parentDomain */
        $parentDomain = $this->domainsModel->select(DomainsModel::SELECT_ID_COLUMN)->find($entity->domain_id);
        if (! $parentDomain instanceof DomainsEntity) {
            throw new DomainNotFoundException('Referenced parent domain does not exist.');
        }

        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            throw new RuntimeException('Failed to begin database transaction.');
        }

        try {
            $insertedId = $this->domainModel->insert($entity, true);
            if (! is_int($insertedId) && ! is_string($insertedId)) {
                throw new RuntimeException('Database record insertion failed.');
            }

            /** @var DomainEntity|null $savedEntity */
            $savedEntity = $this->domainModel
                ->select(DomainModel::SELECT_FULL_COLUMNS)
                ->where('owner_id', $tenantId)
                ->find($insertedId);
            if (! $savedEntity instanceof DomainEntity) {
                throw new RuntimeException('Failed to retrieve newly created domain entity.');
            }

            if (! $db->transCommit()) {
                throw new RuntimeException('Database transaction commit failed.');
            }

            return $savedEntity;
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            log_message(
                'critical',
                'DomainService::createRecord failed: ' . $e->getMessage(),
                [
                    'domain_id' => $entity->domain_id,
                    'owner_id'  => $tenantId,
                    'trace'     => $e->getTraceAsString(),
                ]
            );
            throw $e;
        }
    }

    /**
     * Retrieves the actor's active and inactive domain records for listing views.
     *
     * @param int $actorId Authenticated actor identifier (> 0).
     *
     * @return array<int, DomainEntity>
     *
     * @throws InvalidArgumentException When actor identifier is non-positive.
     */
    public function getAllRecords(int $actorId): array
    {
        if ($actorId <= 0) {
            throw new InvalidArgumentException('Actor identifier must be positive.');
        }

        /** @var array<int, DomainEntity> $records */
        $records = $this->domainModel
            ->select(DomainModel::SELECT_LIST_COLUMNS)
            ->where('owner_id', $actorId)
            ->findAll();

        return $records;
    }

    /**
     * Retrieves a single tenant-owned domain record by its primary key.
     *
     * @param int $recordId Positive record identifier.
     * @param int $actorId  Authenticated actor identifier (> 0).
     *
     * @return DomainEntity
     *
     * @throws InvalidArgumentException When record or actor identifiers are non-positive.
     * @throws DomainNotFoundException  When the record does not exist or belongs to another tenant.
     */
    public function getRecordById(int $recordId, int $actorId): DomainEntity
    {
        if ($recordId <= 0 || $actorId <= 0) {
            throw new InvalidArgumentException('Record and actor identifiers must be positive.');
        }

        /** @var DomainEntity|null $record */
        $record = $this->domainModel
            ->select(DomainModel::SELECT_FULL_COLUMNS)
            ->where('id', $recordId)
            ->where('owner_id', $actorId)
            ->first();
        if (! $record instanceof DomainEntity) {
            throw new DomainNotFoundException('Domain record does not exist.');
        }

        return $record;
    }

    /**
     * Updates mutable fields (value, is_active) on a tenant-owned domain record inside a transaction.
     *
     * @param DomainEntity $entity  Entity containing target id, owner_id, value, and is_active.
     * @param int          $actorId Authenticated actor identifier (> 0).
     *
     * @return DomainEntity
     *
     * @throws InvalidArgumentException When tenant scope or record identifier is invalid.
     * @throws DomainNotFoundException  When the record does not exist or belongs to another tenant.
     * @throws RuntimeException         When transaction begin, update, re-hydration, or commit fails.
     * @throws Throwable                When an unexpected persistence error occurs.
     */
    public function updateRecord(DomainEntity $entity, int $actorId): DomainEntity
    {
        if ($actorId <= 0 || $entity->id <= 0 || $entity->owner_id !== $actorId) {
            throw new InvalidArgumentException('Tenant scope or record identifier is invalid.');
        }

        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            throw new RuntimeException('Failed to begin update transaction.');
        }

        try {
            /** @var DomainEntity|null $existing */
            $existing = $this->domainModel
                ->select(DomainModel::SELECT_FULL_COLUMNS)
                ->where('id', $entity->id)
                ->where('owner_id', $actorId)
                ->first();
            if (! $existing instanceof DomainEntity) {
                throw new DomainNotFoundException('Domain record does not exist.');
            }

            $existing->value     = $entity->value;
            $existing->is_active = $entity->is_active;

            if (! $this->domainModel->save($existing)) {
                throw new RuntimeException('Failed to update domain record.');
            }

            /** @var DomainEntity|null $updated */
            $updated = $this->domainModel
                ->select(DomainModel::SELECT_FULL_COLUMNS)
                ->where('id', $entity->id)
                ->where('owner_id', $actorId)
                ->first();
            if (! $updated instanceof DomainEntity) {
                throw new RuntimeException('Failed to retrieve updated domain entity.');
            }

            if (! $db->transCommit()) {
                throw new RuntimeException('Failed to commit update transaction.');
            }

            log_message('info', 'DomainService::updateRecord completed', [
                'record_id' => $entity->id,
                'owner_id'  => $actorId,
            ]);

            return $updated;
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            if (! $e instanceof DomainNotFoundException) {
                log_message('critical', 'DomainService::updateRecord failed: ' . $e->getMessage(), [
                    'record_id' => $entity->id,
                    'owner_id'  => $actorId,
                    'trace'     => $e->getTraceAsString(),
                ]);
            }
            throw $e;
        }
    }

    /**
     * Soft-deletes a tenant-owned domain record inside a transaction.
     *
     * @param int $recordId Positive record identifier.
     * @param int $actorId  Authenticated actor identifier (> 0).
     *
     * @return void
     *
     * @throws InvalidArgumentException When record or actor identifiers are non-positive.
     * @throws DomainNotFoundException  When the record does not exist or belongs to another tenant.
     * @throws RuntimeException         When transaction begin, delete, or commit fails.
     * @throws Throwable                When an unexpected persistence error occurs.
     */
    public function deleteRecord(int $recordId, int $actorId): void
    {
        if ($recordId <= 0 || $actorId <= 0) {
            throw new InvalidArgumentException('Record and actor identifiers must be positive.');
        }

        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            throw new RuntimeException('Failed to begin soft-delete transaction.');
        }

        try {
            /** @var DomainEntity|null $existing */
            $existing = $this->domainModel
                ->select('id')
                ->where('id', $recordId)
                ->where('owner_id', $actorId)
                ->first();
            if (! $existing instanceof DomainEntity) {
                throw new DomainNotFoundException('Domain record does not exist.');
            }

            if (! $this->domainModel->where('owner_id', $actorId)->delete($recordId)) {
                throw new RuntimeException('Failed to soft-delete domain record.');
            }

            if (! $db->transCommit()) {
                throw new RuntimeException('Failed to commit soft-delete transaction.');
            }

            log_message('info', 'DomainService::deleteRecord soft-deleted record', [
                'record_id' => $recordId,
                'owner_id'  => $actorId,
            ]);
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            if (! $e instanceof DomainNotFoundException) {
                log_message('critical', 'DomainService::deleteRecord failed: ' . $e->getMessage(), [
                    'record_id' => $recordId,
                    'owner_id'  => $actorId,
                    'trace'     => $e->getTraceAsString(),
                ]);
            }
            throw $e;
        }
    }

    /**
     * Validates and stores a document in private WRITEPATH storage with transactional metadata.
     *
     * @param UploadedFile $file     Uploaded file instance.
     * @param int          $domainId Target domain identifier (> 0).
     * @param int          $actorId  Authenticated actor identifier (> 0).
     *
     * @return string Relative path within the private WRITEPATH upload directory.
     *
     * @throws InvalidArgumentException When domain or actor identifiers are non-positive.
     * @throws DomainNotFoundException  When the target record does not exist.
     * @throws RuntimeException         When file validation, private move, transaction, or cleanup fails.
     * @throws Throwable                When an unexpected processing error occurs.
     */
    public function processUploadedDocument(UploadedFile $file, int $domainId, int $actorId): string
    {
        if ($domainId <= 0 || $actorId <= 0) {
            throw new InvalidArgumentException('Domain and actor identifiers must be positive.');
        }
        if (! $file->isValid() || $file->hasMoved()) {
            throw new RuntimeException('Invalid uploaded file: ' . $file->getErrorString());
        }

        $mimeType = $file->getMimeType();
        if (! isset(self::ALLOWED_MIME_EXTENSIONS[$mimeType])) {
            throw new RuntimeException('Disallowed MIME type detected: ' . $mimeType);
        }
        $extension = self::ALLOWED_MIME_EXTENSIONS[$mimeType];

        $dir = WRITEPATH . 'uploads/domain/' . $actorId . '/';
        $this->ensureDirectory($dir);

        $randomName = $file->getRandomName();
        $randomStem = pathinfo($randomName, PATHINFO_FILENAME);
        if (preg_match('/\A[a-zA-Z0-9_-]+\z/', $randomStem) !== 1) {
            throw new RuntimeException('Generated upload filename is invalid.');
        }
        $secureName   = $randomStem . '.' . $extension;
        $storedPath   = $dir . $secureName;
        $relativePath = 'uploads/domain/' . $actorId . '/' . $secureName;

        if ($file->move($dir, $secureName) !== true) {
            throw new RuntimeException('Failed to move uploaded file into private storage.');
        }
        if (! is_file($storedPath)) {
            throw new RuntimeException('Uploaded file is missing from private storage after move.');
        }

        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            if (is_file($storedPath) && ! unlink($storedPath)) {
                log_message('critical', 'Failed to remove private upload after transaction start failure', [
                    'stored_path' => $storedPath,
                    'domain_id'   => $domainId,
                ]);
                throw new RuntimeException('Failed to start metadata transaction and remove private upload.');
            }
            throw new RuntimeException('Failed to begin document metadata transaction.');
        }

        try {
            /** @var DomainEntity|null $record */
            $record = $this->domainModel
                ->select(DomainModel::SELECT_DOCUMENT_COLUMNS)
                ->where('domain_id', $domainId)
                ->where('owner_id', $actorId)
                ->first();
            if (! $record instanceof DomainEntity) {
                throw new DomainNotFoundException('Target domain record not found.');
            }

            $metadata = $record->metadata;
            if ($metadata === null) {
                $metadata = [];
            }
            $previousPath = isset($metadata['storage_path']) && is_string($metadata['storage_path'])
                ? $metadata['storage_path']
                : null;

            $metadata['storage_path'] = $relativePath;
            $metadata['mime_type']    = $mimeType;
            $metadata['extension']    = $extension;
            $record->metadata         = $metadata;

            if (! $this->domainModel->save($record)) {
                throw new RuntimeException('Failed to persist document metadata.');
            }
            if (! $db->transCommit()) {
                throw new RuntimeException('Failed to commit upload metadata transaction.');
            }

            $this->cleanupSupersededUpload($previousPath, $relativePath, $actorId);
            log_message('info', 'DomainService::processUploadedDocument completed', [
                'domain_id'    => $domainId,
                'actor_id'     => $actorId,
                'storage_path' => $relativePath,
            ]);

            return $relativePath;
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            if (is_file($storedPath) && ! unlink($storedPath)) {
                log_message('critical', 'Failed to remove private upload during rollback', [
                    'stored_path' => $storedPath,
                    'domain_id'   => $domainId,
                ]);
                throw new RuntimeException('Document persistence failed and private upload cleanup failed.', 0, $e);
            }
            if (! $e instanceof DomainNotFoundException) {
                log_message(
                    'error',
                    'DomainService::processUploadedDocument failed: ' . $e->getMessage(),
                    ['domain_id' => $domainId, 'actor_id' => $actorId, 'trace' => $e->getTraceAsString()]
                );
            }
            throw $e;
        }
    }

    /**
     * Authorizes actor access and resolves the document from private WRITEPATH storage.
     *
     * @param int $domainId Target domain identifier (> 0).
     * @param int $actorId  Authenticated actor identifier (> 0).
     *
     * @return DocumentDownload
     *
     * @throws InvalidArgumentException     When domain or actor identifiers are non-positive.
     * @throws DomainNotFoundException      When the record or document metadata is missing.
     * @throws DomainAuthorizationException When the record is inactive.
     * @throws RuntimeException             When stored metadata or its private path is invalid.
     */
    public function prepareAuthorizedDownload(int $domainId, int $actorId): DocumentDownload
    {
        if ($domainId <= 0 || $actorId <= 0) {
            throw new InvalidArgumentException('Domain and actor identifiers must be positive.');
        }

        /** @var DomainEntity|null $record */
        $record = $this->domainModel
            ->select(DomainModel::SELECT_DOCUMENT_COLUMNS)
            ->where('domain_id', $domainId)
            ->where('owner_id', $actorId)
            ->first();
        if (! $record instanceof DomainEntity) {
            throw new DomainNotFoundException('Domain record does not exist.');
        }
        if (! $record->is_active) {
            throw new DomainAuthorizationException('Actor unauthorized or record inactive.');
        }

        $meta = $record->metadata;
        if (
            ! is_array($meta)
            || ! isset($meta['storage_path'], $meta['mime_type'], $meta['extension'])
            || ! is_string($meta['storage_path'])
            || ! is_string($meta['mime_type'])
            || ! is_string($meta['extension'])
        ) {
            throw new DomainNotFoundException('Document metadata is missing from domain record.');
        }

        if (
            ! isset(self::ALLOWED_MIME_EXTENSIONS[$meta['mime_type']])
            || self::ALLOWED_MIME_EXTENSIONS[$meta['mime_type']] !== $meta['extension']
        ) {
            throw new RuntimeException('Stored document MIME type and extension are inconsistent.');
        }

        $filePath = $this->resolveContainedPath($meta['storage_path'], $actorId);
        if ($filePath === null) {
            throw new DomainNotFoundException('Private document file does not exist.');
        }

        return new DocumentDownload($filePath, 'domain_document_' . $domainId . '.' . $meta['extension']);
    }

    /**
     * Synchronizes inactive domain records in a deterministic batch transaction.
     *
     * @param bool $isDryRun When true, counts candidates without mutating database state.
     *
     * @return int Number of candidate or synchronized records.
     *
     * @throws RuntimeException When transaction or batch update fails.
     * @throws Throwable        When an unexpected synchronization error occurs.
     */
    public function syncRecords(bool $isDryRun): int
    {
        if ($isDryRun) {
            /** @var array<int, DomainEntity> $pending */
            $pending = $this->domainModel
                ->select(DomainModel::SELECT_SYNC_COLUMNS)
                ->where('is_active', 0)
                ->findAll();

            return count($pending);
        }

        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            throw new RuntimeException('Failed to begin sync transaction.');
        }

        try {
            /** @var array<int, DomainEntity> $pending */
            $pending = $this->domainModel
                ->select(DomainModel::SELECT_SYNC_COLUMNS)
                ->where('is_active', 0)
                ->findAll();
            if ($pending === []) {
                if (! $db->transCommit()) {
                    throw new RuntimeException('Failed to commit empty sync transaction.');
                }

                return 0;
            }

            $ids       = [];
            $tenantIds = [];
            foreach ($pending as $record) {
                $ids[]                        = $record->id;
                $tenantIds[$record->owner_id] = $record->owner_id;
            }

            foreach (array_chunk($ids, 500) as $chunkIds) {
                $updated = $this->domainModel
                    ->whereIn('id', $chunkIds)
                    ->where('is_active', 0)
                    ->set(['is_active' => 1])
                    ->update();
                if (! $updated) {
                    throw new RuntimeException('Failed to batch-activate domain records.');
                }
            }

            if (! $db->transCommit()) {
                throw new RuntimeException('Failed to commit sync transaction.');
            }

            $count = count($ids);
            log_message('info', 'DomainService::syncRecords activated records', [
                'count'       => $count,
                'tenant_ids'  => array_values($tenantIds),
                'system_wide' => true,
            ]);

            return $count;
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            log_message('critical', 'DomainService::syncRecords failed: ' . $e->getMessage(), [
                'trace' => $e->getTraceAsString(),
            ]);
            throw $e;
        }
    }
}

```

### 8. `app/Modules/[ModuleName]/Controllers/DomainController.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Controllers;

use App\Controllers\BaseController;
use App\Libraries\SessionActor;
use App\Modules\[ModuleName]\Entities\DomainEntity;
use App\Modules\[ModuleName]\Libraries\DomainAuthorizationException;
use App\Modules\[ModuleName]\Libraries\DomainNotFoundException;
use App\Modules\[ModuleName]\Libraries\DomainService;
use CodeIgniter\HTTP\DownloadResponse;
use CodeIgniter\HTTP\Files\UploadedFile;
use CodeIgniter\HTTP\IncomingRequest;
use CodeIgniter\HTTP\ResponseInterface;
use CodeIgniter\Router\Exceptions\RouterException;
use CodeIgniter\Validation\ValidationInterface;
use InvalidArgumentException;
use RuntimeException;
use Throwable;

/**
 * HTTP orchestration controller for domain records and authorized documents.
 *
 * @package App\Modules\[ModuleName]\Controllers
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainController extends BaseController
{
    /**
     * Injected DomainService facade.
     *
     * @var DomainService
     */
    protected DomainService $domainService;

    /**
     * Constructs the DomainController and resolves stateless service facade.
     *
     * @throws RuntimeException When DomainService cannot be resolved.
     */
    public function __construct()
    {
        $service = service('domainService');
        if (! $service instanceof DomainService) {
            throw new RuntimeException('DomainService is unavailable.');
        }

        $this->domainService = $service;
    }

    // --- Helper Methods ---

    /**
     * Asserts that the active validation instance is initialized.
     *
     * @return ValidationInterface
     *
     * @throws RuntimeException When validator service is uninitialized.
     */
    private function requireValidator(): ValidationInterface
    {
        if ($this->validator === null) {
            throw new RuntimeException('Validation service was not initialized.');
        }

        return $this->validator;
    }

    /**
     * Builds the standardized 9-key SEO view payload with optional extra keys.
     *
     * @param string               $pageTitle       Page heading title.
     * @param string               $metaDescription Concise page description.
     * @param string               $metaImageAlt    Social preview image alt text.
     * @param array<string, mixed> $extra           Additional view payload keys.
     *
     * @return array<string, mixed>
     *
     * @throws InvalidArgumentException When an extra key collides with a reserved SEO key.
     */
    private function buildViewPayload(
        string $pageTitle,
        string $metaDescription,
        string $metaImageAlt,
        array $extra = []
    ): array {
        $seoPayload = [
            'brandName'       => 'Domain Portal',
            'pageTitle'       => $pageTitle,
            'metaDescription' => $metaDescription,
            'canonicalUrl'    => null,
            'robotsTag'       => 'noindex, nofollow',
            'metaImage'       => base_url('assets/images/og-default.jpg'),
            'metaImageAlt'    => $metaImageAlt,
            'ogLocale'        => 'en_US',
            'schemaJson'      => null,
        ];
        foreach (array_keys($extra) as $extraKey) {
            if (array_key_exists($extraKey, $seoPayload)) {
                throw new InvalidArgumentException('Extra payload cannot override reserved SEO key: ' . $extraKey);
            }
        }

        return array_merge($seoPayload, $extra);
    }

    // --- Public Actions ---

    /**
     * Displays the domain record listing view.
     *
     * @return string|ResponseInterface
     *
     * @throws InvalidArgumentException When actor scope or view payload keys are invalid.
     * @throws RuntimeException         When session actor identity is malformed.
     */
    public function index(): string|ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }

        return view(
            'App\Modules\[ModuleName]\Views\record\index',
            $this->buildViewPayload(
                'Domain Records',
                'Review and audit active domain records, document uploads, and status history.',
                'Domain Portal record overview interface',
                ['data' => $this->domainService->getAllRecords($actorId)]
            )
        );
    }

    /**
     * Displays the record creation form view.
     *
     * @return string|ResponseInterface
     *
     * @throws InvalidArgumentException When view payload keys collide with reserved SEO keys.
     * @throws RuntimeException         When session actor identity is malformed.
     */
    public function new(): string|ResponseInterface
    {
        if (SessionActor::resolveId() === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }

        return view(
            'App\Modules\[ModuleName]\Views\record\new',
            $this->buildViewPayload(
                'Create Domain Record',
                'Submit a validated domain entry with amount tracking for your workspace.',
                'Domain Portal record creation form'
            )
        );
    }

    /**
     * Validates and persists a new domain record via PRG.
     *
     * @return ResponseInterface
     *
     * @throws RouterException  When target redirect route resolution fails.
     * @throws RuntimeException When validated input keys or session state are malformed.
     */
    public function create(): ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }

        $rules = [
            'domain_id' => 'required|is_natural_no_zero',
            'value'     => 'required|decimal|greater_than[0]|max_length[13]',
        ];
        if (! $this->validate($rules)) {
            return redirect()->to(url_to('domain.record.new'))
                ->withInput()
                ->with('errors', $this->requireValidator()->getErrors());
        }

        /** @var array<string, mixed> $valid */
        $valid = $this->requireValidator()->getValidated();
        if (! is_string($valid['domain_id']) || ! ctype_digit($valid['domain_id']) || ! is_string($valid['value'])) {
            throw new RuntimeException('Validated input types do not match contract.');
        }

        $domainId = (int) $valid['domain_id'];
        try {
            $this->domainService->createRecord(new DomainEntity([
                'domain_id' => $domainId,
                'owner_id'  => $actorId,
                'value'     => $valid['value'],
                'is_active' => false,
                'metadata'  => ['source' => 'web_admin'],
            ]), $actorId);

            return redirect()->to(url_to('domain.record.index'))
                ->with('success', 'Record created successfully.');
        } catch (DomainNotFoundException $e) {
            return redirect()->to(url_to('domain.record.new'))
                ->withInput()
                ->with('errors', ['domain_id' => 'Selected domain does not exist.']);
        } catch (Throwable $e) {
            log_message('error', 'DomainController::create failed: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
                'trace'     => $e->getTraceAsString(),
            ]);

            return redirect()->to(url_to('domain.record.new'))
                ->withInput()
                ->with('error', 'Failed to save record. Please try again.');
        }
    }

    /**
     * Displays the edit form view for a tenant-owned domain record.
     *
     * @param int $recordId Positive record identifier from route parameter.
     *
     * @return string|ResponseInterface
     *
     * @throws InvalidArgumentException When record identifier, actor scope, or payload keys are invalid.
     * @throws RuntimeException         When session actor identity is malformed.
     */
    public function edit(int $recordId): string|ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }
        if ($recordId <= 0) {
            return $this->response->setStatusCode(400, 'Bad Request');
        }

        try {
            $record = $this->domainService->getRecordById($recordId, $actorId);

            return view(
                'App\Modules\[ModuleName]\Views\record\edit',
                $this->buildViewPayload(
                    'Edit Domain Record',
                    'Update validated record values, active status, or soft-delete this record.',
                    'Domain Portal record edit form',
                    ['data' => $record]
                )
            );
        } catch (DomainNotFoundException $e) {
            log_message('info', 'DomainController::edit not found: ' . $e->getMessage(), [
                'record_id' => $recordId,
                'actor_id'  => $actorId,
            ]);

            return $this->response->setStatusCode(404, 'Not Found');
        }
    }

    /**
     * Validates and updates a tenant-owned domain record via PRG.
     *
     * @param int $recordId Positive record identifier from route parameter.
     *
     * @return ResponseInterface
     *
     * @throws RouterException  When target redirect route resolution fails.
     * @throws RuntimeException When validated input types or session state are malformed.
     */
    public function update(int $recordId): ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }
        if ($recordId <= 0) {
            return $this->response->setStatusCode(400, 'Bad Request');
        }

        $rules = [
            'value'     => 'required|decimal|greater_than[0]|max_length[13]',
            'is_active' => 'permit_empty|in_list[0,1]',
        ];
        if (! $this->validate($rules)) {
            return redirect()->to(url_to('domain.record.edit', $recordId))
                ->withInput()
                ->with('errors', $this->requireValidator()->getErrors());
        }

        /** @var array<string, mixed> $valid */
        $valid = $this->requireValidator()->getValidated();
        if (! is_string($valid['value'])) {
            throw new RuntimeException('Validated value does not match contract.');
        }

        $isActive = false;
        if (array_key_exists('is_active', $valid)) {
            if (! is_string($valid['is_active']) || ($valid['is_active'] !== '0' && $valid['is_active'] !== '1')) {
                throw new RuntimeException('Validated is_active does not match contract.');
            }
            $isActive = $valid['is_active'] === '1';
        }

        try {
            $this->domainService->updateRecord(new DomainEntity([
                'id'        => $recordId,
                'owner_id'  => $actorId,
                'value'     => $valid['value'],
                'is_active' => $isActive,
            ]), $actorId);

            return redirect()->to(url_to('domain.record.index'))
                ->with('success', 'Record updated successfully.');
        } catch (DomainNotFoundException $e) {
            log_message('info', 'DomainController::update not found: ' . $e->getMessage(), [
                'record_id' => $recordId,
                'actor_id'  => $actorId,
            ]);

            return $this->response->setStatusCode(404, 'Not Found');
        } catch (Throwable $e) {
            log_message('error', 'DomainController::update failed: ' . $e->getMessage(), [
                'record_id' => $recordId,
                'actor_id'  => $actorId,
                'trace'     => $e->getTraceAsString(),
            ]);

            return redirect()->to(url_to('domain.record.edit', $recordId))
                ->withInput()
                ->with('error', 'Failed to update record. Please try again.');
        }
    }

    /**
     * Soft-deletes a tenant-owned domain record via PRG.
     *
     * @param int $recordId Positive record identifier from route parameter.
     *
     * @return ResponseInterface
     *
     * @throws RouterException  When target redirect route resolution fails.
     * @throws RuntimeException When session actor identity is malformed.
     */
    public function delete(int $recordId): ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }
        if ($recordId <= 0) {
            return $this->response->setStatusCode(400, 'Bad Request');
        }

        try {
            $this->domainService->deleteRecord($recordId, $actorId);

            return redirect()->to(url_to('domain.record.index'))
                ->with('success', 'Record deleted successfully.');
        } catch (DomainNotFoundException $e) {
            log_message('info', 'DomainController::delete not found: ' . $e->getMessage(), [
                'record_id' => $recordId,
                'actor_id'  => $actorId,
            ]);

            return $this->response->setStatusCode(404, 'Not Found');
        } catch (Throwable $e) {
            log_message('error', 'DomainController::delete failed: ' . $e->getMessage(), [
                'record_id' => $recordId,
                'actor_id'  => $actorId,
                'trace'     => $e->getTraceAsString(),
            ]);

            return redirect()->to(url_to('domain.record.edit', $recordId))
                ->with('error', 'Failed to delete record. Please try again.');
        }
    }

    /**
     * Validates and processes an uploaded domain document via PRG.
     *
     * @return ResponseInterface
     *
     * @throws RouterException  When target redirect route resolution fails.
     * @throws RuntimeException When request type or validated input is malformed.
     */
    public function upload(): ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }

        if (! $this->request instanceof IncomingRequest) {
            throw new RuntimeException('Upload action requires IncomingRequest.');
        }

        $rules = [
            'domain_id' => 'required|is_natural_no_zero',
            'document'  => [
                'label' => 'Domain Document',
                'rules' => [
                    'uploaded[document]',
                    'max_size[document,5120]',
                    'mime_in[document,application/pdf,image/jpeg,image/png]',
                    'ext_in[document,pdf,jpg,jpeg,png]',
                ],
            ],
        ];
        if (! $this->validate($rules)) {
            return redirect()->to(url_to('domain.record.index'))
                ->withInput()
                ->with('errors', $this->requireValidator()->getErrors());
        }

        /** @var array<string, mixed> $valid */
        $valid = $this->requireValidator()->getValidated();
        if (! is_string($valid['domain_id']) || ! ctype_digit($valid['domain_id'])) {
            throw new RuntimeException('Validated domain_id does not match contract.');
        }
        $domainId = (int) $valid['domain_id'];

        $file = $this->request->getFile('document');
        if (! $file instanceof UploadedFile || ! $file->isValid() || $file->hasMoved()) {
            return redirect()->to(url_to('domain.record.index'))
                ->with('error', 'The uploaded file failed validation or processing.');
        }

        try {
            $this->domainService->processUploadedDocument($file, $domainId, $actorId);

            return redirect()->to(url_to('domain.record.index'))
                ->with('success', 'File uploaded and processed successfully.');
        } catch (DomainNotFoundException $e) {
            log_message('info', 'DomainController::upload not found: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
            ]);

            return redirect()->to(url_to('domain.record.index'))
                ->withInput()
                ->with('errors', ['domain_id' => 'Selected domain does not exist.']);
        } catch (Throwable $e) {
            log_message('error', 'DomainController::upload failed: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
                'trace'     => $e->getTraceAsString(),
            ]);

            return redirect()->to(url_to('domain.record.index'))
                ->with('error', 'File processing failed. Please try again.');
        }
    }

    /**
     * Streams an authorized domain document from private storage.
     *
     * @param int $domainId Positive domain identifier from route parameter.
     *
     * @return ResponseInterface
     *
     * @throws RuntimeException When session actor identity is malformed.
     */
    public function download(int $domainId): ResponseInterface
    {
        $actorId = SessionActor::resolveId();
        if ($actorId === null) {
            return $this->response->setStatusCode(401, 'Unauthorized');
        }
        if ($domainId <= 0) {
            return $this->response->setStatusCode(400, 'Bad Request');
        }

        try {
            $dto      = $this->domainService->prepareAuthorizedDownload($domainId, $actorId);
            $download = $this->response->download($dto->filePath, null, true);
            if (! $download instanceof DownloadResponse) {
                throw new RuntimeException('Failed to initialize DownloadResponse.');
            }

            $download->setFileName($dto->downloadName);
            $download->setHeader('X-Robots-Tag', 'noindex, nofollow');

            return $download;
        } catch (DomainNotFoundException $e) {
            log_message('info', 'DomainController::download not found: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
            ]);

            return $this->response->setStatusCode(404, 'Not Found');
        } catch (DomainAuthorizationException $e) {
            log_message('info', 'DomainController::download forbidden: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
            ]);

            return $this->response->setStatusCode(403, 'Forbidden');
        } catch (Throwable $e) {
            log_message('error', 'DomainController::download failed: ' . $e->getMessage(), [
                'domain_id' => $domainId,
                'actor_id'  => $actorId,
                'trace'     => $e->getTraceAsString(),
            ]);

            return $this->response->setStatusCode(500, 'Internal Server Error');
        }
    }
}

```

### 9. Strict Helpers, Base Layout & Flash Partials

#### `app/Helpers/strict_view_helper.php`

```php
<?php

declare(strict_types=1);

if (! function_exists('strict_string')) {
    /**
     * Asserts a value is a non-empty string.
     *
     * @param mixed  $value   Candidate scalar value.
     * @param string $context Diagnostic label on failure.
     *
     * @return string
     *
     * @throws \RuntimeException When the value is not a non-empty string.
     */
    function strict_string(mixed $value, string $context): string
    {
        if (! is_string($value) || $value === '') {
            throw new \RuntimeException('Expected non-empty string for ' . $context);
        }

        return $value;
    }
}

if (! function_exists('strict_bool')) {
    /**
     * Asserts a value is strictly boolean.
     *
     * @param mixed  $value   Candidate value.
     * @param string $context Diagnostic label on failure.
     *
     * @return bool
     *
     * @throws \RuntimeException When the value is not boolean.
     */
    function strict_bool(mixed $value, string $context): bool
    {
        if (! is_bool($value)) {
            throw new \RuntimeException('Expected boolean for ' . $context);
        }

        return $value;
    }
}

if (! function_exists('strict_lang')) {
    /**
     * Resolves a localized string via lang(), failing on missing or array keys.
     *
     * @param string $line Translation key.
     *
     * @return string
     *
     * @throws \RuntimeException When lang() does not return a non-empty string.
     */
    function strict_lang(string $line): string
    {
        return strict_string(lang($line), 'lang(' . $line . ')');
    }
}

if (! function_exists('strict_old_string')) {
    /**
     * Retrieves flashed scalar old() input, rendering empty string only when absent (null).
     *
     * @param string $key Form field name.
     *
     * @return string
     *
     * @throws \RuntimeException When old() contains a non-string payload.
     */
    function strict_old_string(string $key): string
    {
        $value = old($key);
        if ($value === null) {
            return '';
        }
        if (! is_string($value)) {
            throw new \RuntimeException('Expected string old input for field: ' . $key);
        }

        return $value;
    }
}

if (! function_exists('strict_flash_string')) {
    /**
     * Retrieves a session flash string when present, rejecting non-string payloads.
     *
     * @param string $key Session flash key.
     *
     * @return string|null
     *
     * @throws \RuntimeException When the flash payload exists but is not a string.
     */
    function strict_flash_string(string $key): ?string
    {
        if (! session()->has($key)) {
            return null;
        }
        $value = session($key);
        if (! is_string($value)) {
            throw new \RuntimeException('Expected string flash payload for key: ' . $key);
        }

        return $value;
    }
}

if (! function_exists('strict_flash_errors')) {
    /**
     * Retrieves session validation error messages as a strict string list.
     *
     * @param string $key Session flash errors key.
     *
     * @return array<int|string, string>
     *
     * @throws \RuntimeException When errors payload is not an array of strings.
     */
    function strict_flash_errors(string $key = 'errors'): array
    {
        if (! session()->has($key)) {
            return [];
        }
        $raw = session($key);
        if (! is_array($raw)) {
            throw new \RuntimeException('Expected array flash payload for key: ' . $key);
        }

        $validated = [];
        foreach ($raw as $field => $message) {
            if (! is_string($message)) {
                throw new \RuntimeException('Malformed flash error entry for field: ' . (string) $field);
            }
            $validated[$field] = $message;
        }

        return $validated;
    }
}

if (! function_exists('strict_field_error')) {
    /**
     * Retrieves a single field validation error from session flash data.
     *
     * @param string $field Field name.
     *
     * @return string|null
     *
     * @throws \RuntimeException When the stored error is not a string.
     */
    function strict_field_error(string $field): ?string
    {
        $value = session('errors.' . $field);
        if ($value === null) {
            return null;
        }
        if (! is_string($value)) {
            throw new \RuntimeException('Malformed validation error for field: ' . $field);
        }

        return $value;
    }
}

if (! function_exists('safe_url')) {
    /**
     * Validates that a URL uses http, https, or a single-slash relative path.
     *
     * @param string $url Target URL string.
     *
     * @return string
     *
     * @throws \InvalidArgumentException When an unsafe or unsupported URI scheme is supplied.
     */
    function safe_url(string $url): string
    {
        if ($url === '') {
            throw new \InvalidArgumentException('URL cannot be empty.');
        }
        if (preg_match('/[\x00-\x20\x7f\\\\]/', $url) === 1) {
            throw new \InvalidArgumentException('URL contains whitespace, control characters, or backslashes.');
        }
        if (str_starts_with($url, '/') && ! str_starts_with($url, '//')) {
            return $url;
        }

        $parts = parse_url($url);
        if (
            $parts === false
            || ! isset($parts['scheme'], $parts['host'])
            || isset($parts['user'])
            || isset($parts['pass'])
            || ! in_array(strtolower($parts['scheme']), ['http', 'https'], true)
        ) {
            throw new \InvalidArgumentException('Disallowed or malformed URL.');
        }

        return $url;
    }
}

if (! function_exists('field_validation_class')) {
    /**
     * Computes the deterministic Bootstrap 5.3 validation state class for a form input.
     *
     * @param string|null $error    Field validation error message, if any.
     * @param string|null $warning  Field warning message, if any.
     * @param string      $oldValue Previously submitted string value, or empty on initial GET.
     *
     * @return string
     */
    function field_validation_class(?string $error, ?string $warning, string $oldValue): string
    {
        if ($error !== null) {
            return 'is-invalid';
        }
        if ($warning !== null) {
            return 'border-warning';
        }

        return $oldValue !== '' ? 'is-valid' : '';
    }
}

if (! function_exists('field_aria_describedby')) {
    /**
     * Builds the space-separated aria-describedby attribute value for a form input.
     *
     * @param string      $helpId    Help-text element ID.
     * @param string|null $error     Field validation error message, if any.
     * @param string      $errorId   Error feedback element ID.
     * @param string|null $warning   Field warning message, if any.
     * @param string|null $warningId Warning feedback element ID.
     *
     * @return string
     */
    function field_aria_describedby(
        string $helpId,
        ?string $error,
        string $errorId,
        ?string $warning = null,
        ?string $warningId = null
    ): string {
        if ($error !== null) {
            return $helpId . ' ' . $errorId;
        }
        if ($warning !== null && $warningId !== null) {
            return $helpId . ' ' . $warningId;
        }

        return $helpId;
    }
}

if (! function_exists('strict_env')) {
    /**
     * Retrieves a required non-empty environment variable, throwing when unset or empty.
     *
     * @param string $key Environment variable name.
     *
     * @return string
     *
     * @throws \RuntimeException When the environment variable is missing or empty.
     */
    function strict_env(string $key): string
    {
        $value = env($key);
        if (! is_string($value) || $value === '') {
            throw new \RuntimeException('Required environment variable is missing or empty: ' . $key);
        }

        return $value;
    }
}

```

#### `app/Views/layouts/default.php`

```php
<?php

declare(strict_types=1);

use CodeIgniter\View\View;

/**
 * @var View                      $this
 * @var string                    $brandName
 * @var string                    $pageTitle
 * @var string                    $metaDescription
 * @var string                    $robotsTag
 * @var string|null               $canonicalUrl
 * @var string                    $metaImage
 * @var string                    $metaImageAlt
 * @var string                    $ogLocale
 * @var array<string, mixed>|null $schemaJson
 */
$csrfTokenName = csrf_token();
if (! is_string($csrfTokenName) || $csrfTokenName === '') {
    throw new \RuntimeException('CSRF token name is unavailable.');
}
$fullTitle = $pageTitle === $brandName ? $brandName : $pageTitle . ' | ' . $brandName;
?>
<!DOCTYPE html>
<html lang="en" data-bs-theme="light">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="csrf-token" content="<?= esc(csrf_hash(), 'attr') ?>">
    <meta name="csrf-header" content="<?= esc(csrf_header(), 'attr') ?>">
    <meta name="csrf-field" content="<?= esc($csrfTokenName, 'attr') ?>">
    <title><?= esc($fullTitle, 'html') ?></title>
    <meta name="description" content="<?= esc($metaDescription, 'attr') ?>">
    <meta name="robots" content="<?= esc($robotsTag, 'attr') ?>">
    <?php if ($canonicalUrl !== null) : ?>
        <link rel="canonical" href="<?= esc(safe_url($canonicalUrl), 'attr') ?>">
        <meta property="og:url" content="<?= esc(safe_url($canonicalUrl), 'attr') ?>">
    <?php endif ?>
    <meta property="og:type" content="website">
    <meta property="og:site_name" content="<?= esc($brandName, 'attr') ?>">
    <meta property="og:locale" content="<?= esc($ogLocale, 'attr') ?>">
    <meta property="og:title" content="<?= esc($fullTitle, 'attr') ?>">
    <meta property="og:description" content="<?= esc($metaDescription, 'attr') ?>">
    <meta property="og:image" content="<?= esc(safe_url($metaImage), 'attr') ?>">
    <meta property="og:image:alt" content="<?= esc($metaImageAlt, 'attr') ?>">
    <meta name="twitter:card" content="summary_large_image">
    <meta name="twitter:title" content="<?= esc($fullTitle, 'attr') ?>">
    <meta name="twitter:description" content="<?= esc($metaDescription, 'attr') ?>">
    <meta name="twitter:image" content="<?= esc(safe_url($metaImage), 'attr') ?>">
    <meta name="twitter:image:alt" content="<?= esc($metaImageAlt, 'attr') ?>">
    <script <?= csp_script_nonce() ?>>
        const savedTheme = window.localStorage.getItem('ui-theme');
        if (savedTheme === 'light' || savedTheme === 'dark') {
            document.documentElement.dataset.bsTheme = savedTheme;
        } else if (savedTheme !== null) {
            window.localStorage.removeItem('ui-theme');
            console.error('Removed invalid stored UI theme value:', savedTheme);
        }
    </script>
    <link rel="stylesheet"
          href="<?= esc(safe_url(base_url('assets/vendor/bootstrap/css/bootstrap.min.css')), 'attr') ?>">
    <?php if ($schemaJson !== null) : ?>
        <script type="application/ld+json">
            <?= json_encode(
                $schemaJson,
                JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR
            ) ?>
        </script>
    <?php endif ?>
    <style <?= csp_style_nonce() ?>>
        :root,
        [data-bs-theme="light"] {
            --bs-primary: #0057ff;
            --bs-primary-rgb: 0, 87, 255;
            --bs-primary-bg-subtle: #ebf1ff;
            --bs-primary-border-subtle: #b8d0ff;
            --bs-primary-text-emphasis: #003399;

            --bs-body-bg: #ffffff;
            --bs-body-bg-rgb: 255, 255, 255;
            --bs-body-color: #0a0a0d;
            --bs-body-color-rgb: 10, 10, 13;

            --bs-secondary-bg: #f8f9fa;
            --bs-tertiary-bg: #f1f3f5;
            --bs-secondary-color: rgba(10, 10, 13, 0.62);
            --bs-border-color: rgba(10, 10, 13, 0.1);

            --bs-link-color: #0057ff;
            --bs-link-hover-color: #0041c2;
            --bs-focus-ring-color: rgba(0, 87, 255, 0.28);

            --bs-box-shadow-sm: 0 2px 8px rgba(10, 10, 13, 0.04);
            --bs-box-shadow: 0 8px 24px rgba(10, 10, 13, 0.07);
            --bs-box-shadow-lg: 0 16px 40px rgba(10, 10, 13, 0.12);
        }
        [data-bs-theme="dark"] {
            --bs-primary: #3b82f6;
            --bs-primary-rgb: 59, 130, 246;
            --bs-primary-bg-subtle: rgba(59, 130, 246, 0.14);
            --bs-primary-border-subtle: rgba(59, 130, 246, 0.3);
            --bs-primary-text-emphasis: #93c5fd;

            --bs-body-bg: #0a0a0d;
            --bs-body-bg-rgb: 10, 10, 13;
            --bs-body-color: #f8f9fa;
            --bs-body-color-rgb: 248, 249, 250;

            --bs-secondary-bg: #121217;
            --bs-tertiary-bg: #1a1a22;
            --bs-secondary-color: rgba(248, 249, 250, 0.62);
            --bs-border-color: rgba(248, 249, 250, 0.1);

            --bs-link-color: #60a5fa;
            --bs-link-hover-color: #93c5fd;
            --bs-focus-ring-color: rgba(59, 130, 246, 0.35);

            --bs-box-shadow-sm: none;
            --bs-box-shadow: 0 0 0 1px rgba(248, 249, 250, 0.08);
            --bs-box-shadow-lg: 0 16px 40px rgba(0, 0, 0, 0.55);
        }
        :root,
        [data-bs-theme="light"],
        [data-bs-theme="dark"] {
            --theme-bg-canvas: var(--bs-body-bg);
            --theme-card-bg: var(--bs-card-bg);
            --theme-text-primary: var(--bs-body-color);
            --theme-border-color: var(--bs-border-color);
            --theme-accent: var(--bs-primary);
        }
        :focus-visible {
            outline: 2px solid var(--theme-accent) !important;
            outline-offset: 3px !important;
        }
    </style>
    <?= $this->renderSection('styles') ?>
</head>
<body class="bg-body text-body min-vh-100 d-flex flex-column">
    <header class="navbar navbar-expand-lg sticky-top bg-body border-bottom">
        <nav class="container" aria-label="Primary navigation">
            <a class="navbar-brand fw-bold"
               href="<?= esc(safe_url(base_url('/')), 'attr') ?>"><?= esc($brandName, 'html') ?></a>
            <ul class="navbar-nav me-auto gap-lg-2 d-none d-lg-flex">
                <?= $this->renderSection('nav_items', true) ?>
            </ul>
            <div class="d-flex align-items-center gap-2 ms-auto order-lg-3">
                <button id="themeToggle" type="button" class="btn btn-outline-secondary btn-sm"
                        aria-pressed="false" aria-label="Toggle color theme">Theme: Light</button>
                <?= $this->renderSection('primary_action') ?>
                <button class="navbar-toggler" type="button" data-bs-toggle="offcanvas"
                        data-bs-target="#primaryOffcanvas" aria-controls="primaryOffcanvas"
                        aria-label="Open menu">
                    <span class="navbar-toggler-icon me-2" aria-hidden="true"></span>
                    <span>Menu</span>
                </button>
            </div>
            <div class="offcanvas offcanvas-end" tabindex="-1" id="primaryOffcanvas"
                 aria-labelledby="primaryOffcanvasLabel">
                <div class="offcanvas-header border-bottom">
                    <span class="h5 offcanvas-title mb-0"
                          id="primaryOffcanvasLabel"><?= esc($brandName, 'html') ?></span>
                    <button type="button" class="btn-close" data-bs-dismiss="offcanvas"
                            data-bs-toggle="tooltip" data-bs-title="Close menu" aria-label="Close"></button>
                </div>
                <div class="offcanvas-body">
                    <ul class="navbar-nav me-auto gap-lg-2">
                        <?= $this->renderSection('nav_items', true) ?>
                        <?= $this->renderSection('overflow_nav_items') ?>
                    </ul>
                </div>
            </div>
        </nav>
    </header>
    <main class="flex-grow-1">
        <div class="container pt-4">
            <?= $this->include('partials/flash_messages') ?>
        </div>
        <div class="container my-4">
            <?= $this->renderSection('content') ?>
        </div>
    </main>
    <footer class="bg-body-secondary border-top py-4 mt-auto">
        <div class="container d-flex flex-column flex-sm-row justify-content-between align-items-center gap-2 small
                    text-body-secondary">
            <span>&copy; <?= esc(date('Y'), 'html') ?> <?= esc($brandName, 'html') ?></span>
            <?= $this->renderSection('footer_links') ?>
        </div>
    </footer>
    <div class="toast-container position-fixed bottom-0 end-0 p-3" aria-live="polite" aria-atomic="true">
        <div id="feedbackToast" class="toast shadow-lg border" role="status">
            <div class="toast-header">
                <strong class="me-auto text-body"><?= esc($brandName, 'html') ?></strong>
                <button type="button" class="btn-close" data-bs-dismiss="toast"
                        data-bs-toggle="tooltip" data-bs-title="Close notification" aria-label="Close"></button>
            </div>
            <div id="feedbackToastBody" class="toast-body"></div>
        </div>
    </div>
    <script src="<?= esc(safe_url(base_url('assets/vendor/bootstrap/js/bootstrap.bundle.min.js')), 'attr') ?>"></script>
    <script <?= csp_script_nonce() ?>>
        window.getCSRFToken = () => {
            const meta = document.querySelector('meta[name="csrf-token"]');
            if (!(meta instanceof HTMLMetaElement)) {
                throw new Error('Missing meta[name="csrf-token"] element.');
            }
            const token = meta.getAttribute('content');
            if (typeof token !== 'string' || token.length === 0) {
                throw new Error('CSRF meta token content is empty or invalid.');
            }
            return token;
        };
        window.updateCSRFToken = (token) => {
            if (typeof token !== 'string' || token.length === 0) {
                throw new Error('Cannot update CSRF token with an empty or non-string value.');
            }
            const meta = document.querySelector('meta[name="csrf-token"]');
            const fieldMeta = document.querySelector('meta[name="csrf-field"]');
            if (!(meta instanceof HTMLMetaElement) || !(fieldMeta instanceof HTMLMetaElement)) {
                throw new Error('Required CSRF meta elements are missing.');
            }
            const fieldName = fieldMeta.getAttribute('content');
            if (typeof fieldName !== 'string' || fieldName.length === 0) {
                throw new Error('CSRF field name meta content is empty or invalid.');
            }
            meta.setAttribute('content', token);
            document.querySelectorAll(`input[name="${CSS.escape(fieldName)}"]`).forEach((input) => {
                if (input instanceof HTMLInputElement) {
                    input.value = token;
                }
            });
        };
        window.showFeedbackToast = (message) => {
            if (typeof message !== 'string' || message.length === 0) {
                throw new Error('Feedback toast message must be a non-empty string.');
            }
            const toastEl = document.getElementById('feedbackToast');
            const bodyEl = document.getElementById('feedbackToastBody');
            if (!(toastEl instanceof HTMLElement) || !(bodyEl instanceof HTMLElement)) {
                throw new Error('Required feedback toast elements are missing.');
            }
            bodyEl.textContent = message;
            bootstrap.Toast.getOrCreateInstance(toastEl).show();
        };
        document.addEventListener('DOMContentLoaded', () => {
            document.querySelectorAll('[data-bs-toggle="tooltip"]').forEach((el) => {
                new bootstrap.Tooltip(el);
            });
            const themeBtn = document.getElementById('themeToggle');
            if (!(themeBtn instanceof HTMLButtonElement)) {
                throw new Error('Missing theme toggle button.');
            }
            const currentTheme = document.documentElement.dataset.bsTheme;
            if (currentTheme !== 'light' && currentTheme !== 'dark') {
                throw new Error('Document theme is invalid.');
            }
            themeBtn.setAttribute('aria-pressed', String(currentTheme === 'dark'));
            themeBtn.textContent = currentTheme === 'dark' ? 'Theme: Dark' : 'Theme: Light';
            themeBtn.addEventListener('click', () => {
                const nextTheme = document.documentElement.dataset.bsTheme === 'dark' ? 'light' : 'dark';
                document.documentElement.dataset.bsTheme = nextTheme;
                window.localStorage.setItem('ui-theme', nextTheme);
                themeBtn.setAttribute('aria-pressed', String(nextTheme === 'dark'));
                themeBtn.textContent = nextTheme === 'dark' ? 'Theme: Dark' : 'Theme: Light';
            });
            document.querySelectorAll('form[data-loading-form="true"]').forEach((form) => {
                if (!(form instanceof HTMLFormElement)) {
                    throw new Error('Loading-state target is not a form.');
                }
                form.addEventListener('submit', (event) => {
                    if (!(event.submitter instanceof HTMLButtonElement)) {
                        throw new Error('Form submission has no button submitter.');
                    }
                    const button = event.submitter;
                    const loadingLabel = button.getAttribute('data-loading-label');
                    if (loadingLabel === null || loadingLabel === '') {
                        throw new Error('Submit button is missing its loading label.');
                    }
                    if (!button.hasAttribute('data-original-label')) {
                        const originalLabel = button.textContent;
                        if (originalLabel === null || originalLabel === '') {
                            throw new Error('Submit button is missing its initial label.');
                        }
                        button.setAttribute('data-original-label', originalLabel);
                    }
                    const spinner = document.createElement('span');
                    spinner.className = 'spinner-border spinner-border-sm me-2';
                    spinner.setAttribute('role', 'status');
                    spinner.setAttribute('aria-hidden', 'true');
                    button.replaceChildren(spinner, document.createTextNode(loadingLabel));
                    button.disabled = true;
                    button.setAttribute('aria-busy', 'true');
                });
            });
            window.addEventListener('pageshow', (event) => {
                if (!event.persisted) {
                    return;
                }
                document.querySelectorAll('button[data-original-label][aria-busy="true"]').forEach((button) => {
                    if (!(button instanceof HTMLButtonElement)) {
                        throw new Error('bfcache restore target is not a button.');
                    }
                    const originalLabel = button.getAttribute('data-original-label');
                    if (originalLabel === null || originalLabel === '') {
                        throw new Error('Submit button is missing its stored original label.');
                    }
                    button.textContent = originalLabel;
                    button.disabled = false;
                    button.removeAttribute('aria-busy');
                });
            });
            document.querySelectorAll('[data-copy-text]').forEach((btn) => {
                if (!(btn instanceof HTMLButtonElement)) {
                    throw new Error('Copy target is not a button.');
                }
                btn.addEventListener('click', async () => {
                    const value = btn.getAttribute('data-copy-text');
                    if (value === null || value === '') {
                        throw new Error('Missing non-empty data-copy-text attribute.');
                    }
                    const originalLabel = btn.textContent;
                    if (originalLabel === null || originalLabel === '') {
                        throw new Error('Copy button has no initial label.');
                    }
                    try {
                        await navigator.clipboard.writeText(value);
                        btn.classList.remove('btn-outline-secondary');
                        btn.classList.add('btn-success');
                        btn.textContent = 'Copied';
                        window.showFeedbackToast(`Copied "${value}" to clipboard.`);
                    } catch (err) {
                        btn.classList.remove('btn-outline-secondary');
                        btn.classList.add('btn-danger');
                        btn.textContent = 'Copy Failed';
                        window.showFeedbackToast('Clipboard permission denied or unavailable.');
                        console.error('Clipboard operation failed:', err);
                    } finally {
                        window.setTimeout(() => {
                            btn.classList.remove('btn-success', 'btn-danger');
                            btn.classList.add('btn-outline-secondary');
                            btn.textContent = originalLabel;
                        }, 1800);
                    }
                });
            });
        });
    </script>
    <?= $this->renderSection('scripts') ?>
</body>
</html>

```

#### `app/Views/partials/flash_messages.php`

```php
<?php

declare(strict_types=1);

use CodeIgniter\View\View;

/** @var View $this */
$successMessage = strict_flash_string('success');
$errorMessage   = strict_flash_string('error');
$errorList      = strict_flash_errors('errors');
?>
<?php if ($successMessage !== null) : ?>
    <div class="alert alert-success alert-dismissible fade show" role="alert">
        <?= esc($successMessage, 'html') ?>
        <button type="button" class="btn-close" data-bs-dismiss="alert"
                data-bs-toggle="tooltip" data-bs-title="Dismiss message" aria-label="Close"></button>
    </div>
<?php endif ?>
<?php if ($errorMessage !== null) : ?>
    <div class="alert alert-danger alert-dismissible fade show" role="alert">
        <?= esc($errorMessage, 'html') ?>
        <button type="button" class="btn-close" data-bs-dismiss="alert"
                data-bs-toggle="tooltip" data-bs-title="Dismiss message" aria-label="Close"></button>
    </div>
<?php endif ?>
<?php if ($errorList !== []) : ?>
    <div class="alert alert-danger alert-dismissible fade show" role="alert">
        <ul class="mb-0">
            <?php foreach ($errorList as $error) : ?>
                <li><?= esc($error, 'html') ?></li>
            <?php endforeach ?>
        </ul>
        <button type="button" class="btn-close" data-bs-dismiss="alert"
                data-bs-toggle="tooltip" data-bs-title="Dismiss message" aria-label="Close"></button>
    </div>
<?php endif ?>

```

### 10. Module Views (`Views/record/{index,new,edit}.php`) & Upload Form Snippet

#### `Views/record/index.php`

```php
<?php

declare(strict_types=1);

use App\Modules\[ModuleName]\Entities\DomainEntity;
use CodeIgniter\View\View;

/**
 * @var View                      $this
 * @var string                    $brandName
 * @var string                    $pageTitle
 * @var string                    $metaDescription
 * @var string                    $robotsTag
 * @var string|null               $canonicalUrl
 * @var string                    $metaImage
 * @var string                    $metaImageAlt
 * @var string                    $ogLocale
 * @var array<string, mixed>|null $schemaJson
 * @var array<int, DomainEntity>  $data
 */
?>
<?= $this->extend('layouts/default') ?>
<?= $this->section('nav_items') ?>
    <li class="nav-item">
        <a class="nav-link" href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>">Records</a>
    </li>
<?= $this->endSection() ?>
<?= $this->section('primary_action') ?>
    <a href="<?= esc(safe_url(url_to('domain.record.new')), 'attr') ?>"
       class="btn btn-primary px-3 py-2">Create Record</a>
<?= $this->endSection() ?>
<?= $this->section('content') ?>
<section aria-labelledby="recordsHeading">
    <div class="vstack gap-4">
        <div class="d-flex justify-content-between align-items-center">
            <h1 class="fs-4 fw-semibold mb-0" id="recordsHeading">Domain Records</h1>
        </div>
        <article class="card bg-body-tertiary shadow-sm border" aria-labelledby="recordListHeading">
            <div class="card-body p-0">
                <h2 class="visually-hidden" id="recordListHeading">Domain records list</h2>
                <?php if ($data === []) : ?>
                    <p class="p-4 text-center text-body-secondary mb-0">No domain records found.</p>
                <?php endif ?>
                <div class="table-responsive<?= $data === [] ? ' d-none' : '' ?>">
                        <table class="table table-hover table-striped align-middle mb-0">
                            <thead>
                                <tr>
                                    <th scope="col" class="ps-3">ID</th>
                                    <th scope="col">Domain Ref</th>
                                    <th scope="col">Value</th>
                                    <th scope="col">Status</th>
                                    <th scope="col">Created</th>
                                    <th scope="col" class="pe-3 text-end">Actions</th>
                                </tr>
                            </thead>
                            <tbody>
                                <?php foreach ($data as $record) : ?>
                                    <?php
                                    if ($record->created_at === null) {
                                        throw new \RuntimeException('Persisted DomainEntity missing created_at.');
                                    }
                                    ?>
                                    <tr>
                                        <td class="ps-3"><?= esc((string) $record->id, 'html') ?></td>
                                        <td><?= esc((string) $record->domain_id, 'html') ?></td>
                                        <td>$<?= esc($record->value, 'html') ?></td>
                                        <td>
                                            <?php if ($record->is_active) : ?>
                                                <span class="badge bg-success-subtle text-success-emphasis
                                                             border border-success-subtle">Active</span>
                                            <?php else : ?>
                                                <span class="badge bg-warning-subtle text-warning-emphasis
                                                             border border-warning-subtle">Inactive</span>
                                            <?php endif ?>
                                        </td>
                                        <td class="text-body-secondary small">
                                            <?= esc(
                                                $record->created_at->toLocalizedString('yyyy-MM-dd HH:mm'),
                                                'html'
                                            ) ?>
                                        </td>
                                        <td class="pe-3 text-end">
                                            <a href="<?= esc(
                                                safe_url(url_to('domain.record.edit', $record->id)),
                                                'attr'
                                            ) ?>"
                                               class="btn btn-outline-secondary btn-sm">Edit</a>
                                        </td>
                                    </tr>
                                <?php endforeach ?>
                            </tbody>
                        </table>
                </div>
            </div>
        </article>
    </div>
</section>
<?= $this->endSection() ?>

```

#### `Views/record/new.php`

```php
<?php

declare(strict_types=1);

use CodeIgniter\View\View;

/**
 * @var View                      $this
 * @var string                    $brandName
 * @var string                    $pageTitle
 * @var string                    $metaDescription
 * @var string                    $robotsTag
 * @var string|null               $canonicalUrl
 * @var string                    $metaImage
 * @var string                    $metaImageAlt
 * @var string                    $ogLocale
 * @var array<string, mixed>|null $schemaJson
 */
$domainIdOld   = strict_old_string('domain_id');
$valueOld      = strict_old_string('value');
$domainIdError = strict_field_error('domain_id');
$valueError    = strict_field_error('value');
$valueWarning  = strict_flash_string('value_warning');
?>
<?= $this->extend('layouts/default') ?>
<?= $this->section('nav_items') ?>
    <li class="nav-item">
        <a class="nav-link" href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>">Records</a>
    </li>
<?= $this->endSection() ?>
<?= $this->section('primary_action') ?>
    <a href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>"
       class="btn btn-primary px-3 py-2">View Records</a>
<?= $this->endSection() ?>
<?= $this->section('content') ?>
<section aria-labelledby="newRecordHeading">
    <div class="row justify-content-center">
        <div class="col-12 col-md-8 col-lg-6">
            <article class="card bg-body-tertiary shadow-sm border">
                <div class="card-header bg-body py-3">
                    <h1 class="fs-4 fw-semibold card-title mb-0" id="newRecordHeading">Create Domain Record</h1>
                </div>
                <div class="card-body p-4">
                    <?= form_open(
                        safe_url(url_to('domain.record.create')),
                        ['id' => 'domainRecordForm', 'data-loading-form' => 'true']
                    ) ?>
                    <div class="form-floating mb-3">
                        <input type="number" name="domain_id" id="domainId" placeholder="1029"
                               class="form-control focus-ring <?= esc(
                                   field_validation_class($domainIdError, null, $domainIdOld),
                                   'attr'
                               ) ?>"
                               aria-describedby="<?= esc(
                                   field_aria_describedby('domainIdHelp', $domainIdError, 'domainIdError'),
                                   'attr'
                               ) ?>"
                               aria-invalid="<?= $domainIdError !== null ? 'true' : 'false' ?>"
                               value="<?= esc($domainIdOld, 'attr') ?>" required>
                        <label for="domainId">Domain ID</label>
                        <div class="form-text" id="domainIdHelp">
                            Enter a domain identifier you are authorized to use.
                        </div>
                        <?php if ($domainIdError !== null) : ?>
                            <div class="invalid-feedback" id="domainIdError"><?= esc($domainIdError, 'html') ?></div>
                        <?php elseif ($domainIdOld !== '') : ?>
                            <div class="valid-feedback">Domain ID passes form validation.</div>
                        <?php endif ?>
                    </div>
                    <div class="form-floating mb-4">
                        <input type="number" name="value" step="0.01" id="recordValue" placeholder="100.00"
                               class="form-control focus-ring <?= esc(
                                   field_validation_class($valueError, $valueWarning, $valueOld),
                                   'attr'
                               ) ?>"
                               aria-describedby="<?= esc(
                                   field_aria_describedby(
                                       'recordValueHelp',
                                       $valueError,
                                       'recordValueError',
                                       $valueWarning,
                                       'recordValueWarning'
                                   ),
                                   'attr'
                               ) ?>"
                               aria-invalid="<?= $valueError !== null ? 'true' : 'false' ?>"
                               value="<?= esc($valueOld, 'attr') ?>" required>
                        <label for="recordValue">Monetary Value</label>
                        <div class="form-text" id="recordValueHelp">Enter a positive amount.</div>
                        <?php if ($valueError !== null) : ?>
                            <div class="invalid-feedback" id="recordValueError"><?= esc($valueError, 'html') ?></div>
                        <?php elseif ($valueWarning !== null) : ?>
                            <div class="form-text text-warning-emphasis" id="recordValueWarning">
                                <?= esc($valueWarning, 'html') ?>
                            </div>
                        <?php elseif ($valueOld !== '') : ?>
                            <div class="valid-feedback">Value passes form validation.</div>
                        <?php endif ?>
                    </div>
                    <div class="hstack gap-2 justify-content-end">
                        <a href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>"
                           class="btn btn-outline-secondary px-3 py-2">Cancel</a>
                        <button type="submit" class="btn btn-primary px-3 py-2"
                                data-loading-label="Saving record...">Save Record</button>
                    </div>
                    <?= form_close() ?>
                </div>
            </article>
        </div>
    </div>
</section>
<?= $this->endSection() ?>

```

#### `Views/record/edit.php`

```php
<?php

declare(strict_types=1);

use App\Modules\[ModuleName]\Entities\DomainEntity;
use CodeIgniter\View\View;

/**
 * @var View                      $this
 * @var string                    $brandName
 * @var string                    $pageTitle
 * @var string                    $metaDescription
 * @var string                    $robotsTag
 * @var string|null               $canonicalUrl
 * @var string                    $metaImage
 * @var string                    $metaImageAlt
 * @var string                    $ogLocale
 * @var array<string, mixed>|null $schemaJson
 * @var DomainEntity              $data
 */
$valueOld     = strict_old_string('value');
$valueError   = strict_field_error('value');
$valueWarning = strict_flash_string('value_warning');
$activeOld    = strict_old_string('is_active');
$isActive     = $activeOld !== '' ? $activeOld === '1' : $data->is_active;
?>
<?= $this->extend('layouts/default') ?>
<?= $this->section('nav_items') ?>
    <li class="nav-item">
        <a class="nav-link" href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>">Records</a>
    </li>
<?= $this->endSection() ?>
<?= $this->section('primary_action') ?>
    <a href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>"
       class="btn btn-primary px-3 py-2">View Records</a>
<?= $this->endSection() ?>
<?= $this->section('content') ?>
<section aria-labelledby="editRecordHeading">
    <div class="row justify-content-center">
        <div class="col-12 col-md-8 col-lg-6 vstack gap-4">
            <article class="card bg-body-tertiary shadow-sm border">
                <div class="card-header bg-body py-3">
                    <h1 class="fs-4 fw-semibold card-title mb-0" id="editRecordHeading">Edit Domain Record</h1>
                </div>
                <div class="card-body p-4">
                    <?= form_open(
                        safe_url(url_to('domain.record.update', $data->id)),
                        ['id' => 'domainRecordEditForm', 'data-loading-form' => 'true'],
                        ['_method' => 'PUT']
                    ) ?>
                    <div class="form-floating mb-3">
                        <input type="number" name="value" step="0.01" id="recordValue" placeholder="100.00"
                               class="form-control focus-ring <?= esc(
                                   field_validation_class($valueError, $valueWarning, $valueOld),
                                   'attr'
                               ) ?>"
                               aria-describedby="<?= esc(
                                   field_aria_describedby(
                                       'recordValueHelp',
                                       $valueError,
                                       'recordValueError',
                                       $valueWarning,
                                       'recordValueWarning'
                                   ),
                                   'attr'
                               ) ?>"
                               aria-invalid="<?= $valueError !== null ? 'true' : 'false' ?>"
                               value="<?= esc($valueOld !== '' ? $valueOld : $data->value, 'attr') ?>" required>
                        <label for="recordValue">Monetary Value</label>
                        <div class="form-text" id="recordValueHelp">Enter a positive amount.</div>
                        <?php if ($valueError !== null) : ?>
                            <div class="invalid-feedback" id="recordValueError"><?= esc($valueError, 'html') ?></div>
                        <?php elseif ($valueWarning !== null) : ?>
                            <div class="form-text text-warning-emphasis" id="recordValueWarning">
                                <?= esc($valueWarning, 'html') ?>
                            </div>
                        <?php elseif ($valueOld !== '') : ?>
                            <div class="valid-feedback">Value passes form validation.</div>
                        <?php endif ?>
                    </div>
                    <div class="form-check mb-4">
                        <input type="hidden" name="is_active" value="0">
                        <input class="form-check-input" type="checkbox" id="isActive" name="is_active" value="1"
                               <?= $isActive ? 'checked' : '' ?>>
                        <label class="form-check-label" for="isActive">Active</label>
                    </div>
                    <div class="hstack gap-2 justify-content-end">
                        <a href="<?= esc(safe_url(url_to('domain.record.index')), 'attr') ?>"
                           class="btn btn-outline-secondary px-3 py-2">Cancel</a>
                        <button type="submit" class="btn btn-primary px-3 py-2"
                                data-loading-label="Saving changes...">Save Changes</button>
                    </div>
                    <?= form_close() ?>
                </div>
            </article>
            <article class="card bg-body-tertiary shadow-sm border border-danger-subtle"
                     aria-labelledby="softDeleteHeading">
                <div class="card-header bg-danger-subtle text-danger-emphasis py-3">
                    <h2 class="h5 card-title mb-0" id="softDeleteHeading">Soft Delete Record</h2>
                </div>
                <div class="card-body p-4">
                    <p class="text-body-secondary small mb-3">
                        Soft deleting sets <code>deleted_at</code> and hides this record from standard listings while
                        preserving audit history.
                    </p>
                    <?= form_open(
                        safe_url(url_to('domain.record.delete', $data->id)),
                        ['id' => 'domainRecordDeleteForm', 'data-loading-form' => 'true'],
                        ['_method' => 'DELETE']
                    ) ?>
                    <div class="hstack gap-2 justify-content-end">
                        <button type="submit" class="btn btn-outline-danger px-3 py-2"
                                data-loading-label="Deleting record...">Soft Delete</button>
                    </div>
                    <?= form_close() ?>
                </div>
            </article>
        </div>
    </div>
</section>
<?= $this->endSection() ?>
```

#### Upload Form Partial Snippet

```php
<?php

declare(strict_types=1);

use CodeIgniter\View\View;

/** @var View $this */
$uploadDomainOld   = strict_old_string('domain_id');
$uploadDomainError = strict_field_error('domain_id');
$documentError     = strict_field_error('document');
$documentWarning   = strict_flash_string('document_warning');
?>
<section aria-labelledby="documentUploadHeading">
    <article class="card bg-body-tertiary shadow-sm border">
        <div class="card-header bg-body py-3">
            <h2 class="h5 card-title mb-0" id="documentUploadHeading">Upload Document</h2>
        </div>
        <div class="card-body p-4">
            <?= form_open_multipart(
                safe_url(url_to('domain.file.upload')),
                ['data-loading-form' => 'true']
            ) ?>
            <div class="mb-3">
                <label for="domainIdInput" class="form-label">Domain ID</label>
                <input class="form-control focus-ring <?= esc(
                    field_validation_class($uploadDomainError, null, $uploadDomainOld),
                    'attr'
                ) ?>"
                       type="number" id="domainIdInput" name="domain_id"
                       aria-describedby="<?= esc(
                           field_aria_describedby('domainIdInputHelp', $uploadDomainError, 'domainIdInputError'),
                           'attr'
                       ) ?>"
                       aria-invalid="<?= $uploadDomainError !== null ? 'true' : 'false' ?>"
                       value="<?= esc($uploadDomainOld, 'attr') ?>" required>
                <div class="form-text" id="domainIdInputHelp">
                    Use a domain identifier you are authorized to access.
                </div>
                <?php if ($uploadDomainError !== null) : ?>
                    <div class="invalid-feedback" id="domainIdInputError">
                        <?= esc($uploadDomainError, 'html') ?>
                    </div>
                <?php elseif ($uploadDomainOld !== '') : ?>
                    <div class="valid-feedback">Domain ID passes form validation.</div>
                <?php endif ?>
            </div>
            <div class="mb-4">
                <label for="domainDocument" class="form-label">Upload Document</label>
                <input class="form-control focus-ring <?= esc(
                    field_validation_class($documentError, $documentWarning, ''),
                    'attr'
                ) ?>"
                       type="file" id="domainDocument" name="document"
                       aria-describedby="<?= esc(
                           field_aria_describedby(
                               'domainDocumentHelp',
                               $documentError,
                               'domainDocumentError',
                               $documentWarning,
                               'domainDocumentWarning'
                           ),
                           'attr'
                       ) ?>"
                       aria-invalid="<?= $documentError !== null ? 'true' : 'false' ?>" required>
                <div class="form-text" id="domainDocumentHelp">Choose a supported document file.</div>
                <?php if ($documentError !== null) : ?>
                    <div class="invalid-feedback" id="domainDocumentError"><?= esc($documentError, 'html') ?></div>
                <?php elseif ($documentWarning !== null) : ?>
                    <div class="form-text text-warning-emphasis" id="domainDocumentWarning">
                        <?= esc($documentWarning, 'html') ?>
                    </div>
                <?php endif ?>
            </div>
            <div class="hstack gap-2 justify-content-end">
                <button type="submit" class="btn btn-primary px-3 py-2"
                        data-loading-label="Uploading document...">Submit Upload</button>
            </div>
            <?= form_close() ?>
        </div>
    </article>
</section>

```

### 11. `app/Commands/DomainSyncCommand.php`

```php
<?php

declare(strict_types=1);

namespace App\Commands;

use App\Modules\[ModuleName]\Libraries\DomainService;
use CodeIgniter\CLI\BaseCommand;
use CodeIgniter\CLI\CLI;
use RuntimeException;
use Throwable;

/**
 * Synchronizes domain catalog records via Spark CLI.
 *
 * @package App\Commands
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainSyncCommand extends BaseCommand
{
    /**
     * Spark command group name.
     *
     * @var string
     */
    protected $group = 'Domain';

    /**
     * Spark command invocation name.
     *
     * @var string
     */
    protected $name = 'domain:sync';

    /**
     * Command summary description.
     *
     * @var string
     */
    protected $description = 'Synchronizes domain catalog records.';

    /**
     * Command CLI usage pattern.
     *
     * @var string
     */
    protected $usage = 'domain:sync [options]';

    /**
     * Positional CLI arguments.
     *
     * @var array<string, string>
     */
    protected $arguments = [];

    /**
     * Supported CLI options.
     *
     * @var array<string, string>
     */
    protected $options = [
        '--dry-run' => 'Simulates synchronization without database modification.',
    ];

    /**
     * Executes the domain record synchronization workflow.
     *
     * @param array<int|string, mixed> $params Parsed CLI arguments and options.
     *
     * @return int
     */
    public function run(array $params): int
    {
        $isDryRun = array_key_exists('dry-run', $params) || CLI::getOption('dry-run') !== null;
        CLI::write('Executing domain sync...', 'yellow');

        try {
            $service = service('domainService');
            if (! $service instanceof DomainService) {
                throw new RuntimeException('Failed to resolve DomainService.');
            }

            $processed = $service->syncRecords($isDryRun);
            CLI::write('Domain sync finished. Processed: ' . $processed, 'green');

            return \EXIT_SUCCESS;
        } catch (Throwable $e) {
            log_message('error', 'DomainSyncCommand failed: ' . $e->getMessage(), [
                'trace' => $e->getTraceAsString(),
            ]);
            CLI::error('Domain sync failed.');

            return \EXIT_ERROR;
        }
    }
}

```

### 12. Test Suite (`Fabricator` & Integration Tests)

#### `tests/_support/Fakers/DomainFabricatorModel.php`

```php
<?php

declare(strict_types=1);

namespace Tests\Support\Fakers;

use App\Modules\[ModuleName]\Models\DomainModel;
use Faker\Generator;

/**
 * Test-only Fabricator model providing deterministic DomainEntity fixtures.
 *
 * @package Tests\Support\Fakers
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainFabricatorModel extends DomainModel
{
    /**
     * Generates synthetic row data for Fabricator tests.
     *
     * @param Generator $faker Faker generator instance.
     *
     * @return array<string, int|string>
     */
    public function fake(Generator &$faker): array
    {
        return [
            'domain_id' => 1,
            'owner_id'  => 10,
            'value'     => number_format($faker->randomFloat(2, 10, 5000), 2, '.', ''),
            'is_active' => 0,
        ];
    }
}

```

#### `tests/Controllers/DomainControllerTest.php`

```php
<?php

declare(strict_types=1);

namespace Tests\Controllers;

use App\Modules\[ModuleName]\Entities\DomainEntity;
use App\Modules\[ModuleName]\Libraries\DomainService;
use App\Modules\[ModuleName]\Models\DomainModel;
use App\Modules\[ModuleName]\Models\DomainsModel;
use CodeIgniter\Database\BaseConnection;
use CodeIgniter\HTTP\Files\UploadedFile;
use CodeIgniter\I18n\Time;
use CodeIgniter\Router\RouteCollection;
use CodeIgniter\Security\Exceptions\SecurityException;
use CodeIgniter\Test\CIUnitTestCase;
use CodeIgniter\Test\DatabaseTestTrait;
use CodeIgniter\Test\Fabricator;
use CodeIgniter\Test\FeatureTestTrait;
use Config\Services;
use InvalidArgumentException;
use PHPUnit\Framework\MockObject\MockObject;
use RuntimeException;
use Tests\Support\Fakers\DomainFabricatorModel;

/**
 * Integration tests covering DomainController, filters, and persistence.
 *
 * @package Tests\Controllers
 * @author  Senior Developer
 * @since   1.0.0
 */
class DomainControllerTest extends CIUnitTestCase
{
    use DatabaseTestTrait;
    use FeatureTestTrait;

    /**
     * Enables automatic test database migrations.
     *
     * @var bool
     */
    protected $migrate = true;

    /**
     * Restricts test migrations to the target module namespace.
     *
     * @var list<string>|string|null
     */
    protected $namespace = 'App\Modules\[ModuleName]';

    /**
     * Configures frozen test clock and module routes.
     *
     * @return void
     *
     * @throws RuntimeException When route service is unavailable.
     */
    protected function setUp(): void
    {
        parent::setUp();
        Time::setTestNow('2026-11-13 10:00:00');
        service('cache')->clean();

        $routes = service('routes');
        if (! $routes instanceof RouteCollection) {
            throw new RuntimeException('RouteCollection service unavailable.');
        }

        require APPPATH . 'Modules/[ModuleName]/Config/Routes.php';
    }

    /**
     * Resets frozen clock, cache, and mocked services.
     *
     * @return void
     */
    protected function tearDown(): void
    {
        service('cache')->clean();
        Time::setTestNow();
        Services::reset();
        parent::tearDown();
    }

    /**
     * Converts a named URL to the relative URI path accepted by FeatureTestTrait.
     *
     * @param string     $routeName Named route.
     * @param int|string ...$args   Route parameters.
     *
     * @return string
     *
     * @throws RuntimeException When the route URL has no path component.
     */
    private function routePath(string $routeName, int|string ...$args): string
    {
        $path = parse_url(url_to($routeName, ...$args), PHP_URL_PATH);
        if (! is_string($path) || $path === '') {
            throw new RuntimeException('Named route URL does not contain a path.');
        }

        $indexPage = config(\Config\App::class)->indexPage;
        if ($indexPage !== '' && str_starts_with($path, '/' . $indexPage . '/')) {
            $path = substr($path, strlen('/' . $indexPage));
        }

        return $path;
    }

    /**
     * Verifies index route renders the empty state cleanly.
     *
     * @return void
     *
     * @throws RuntimeException When the finalized CSP response body cannot be captured.
     */
    public function testIndexViewRendersSuccessfully(): void
    {
        $response = $this->withSession(['user_id' => 10])->get($this->routePath('domain.record.index'));
        $response->assertStatus(200);
        $response->assertSee('Domain Records', 'h1');
        $response->assertSee('No domain records found.');
        ob_start();
        $response->response()->send();
        $sentBody = ob_get_clean();
        if (! is_string($sentBody)) {
            throw new RuntimeException('Failed to capture finalized CSP response body.');
        }

        $cspHeader = $response->response()->getHeaderLine('Content-Security-Policy');
        self::assertNotSame('', $cspHeader);
        self::assertStringContainsString('nonce-', $cspHeader);
        self::assertStringContainsString('nonce="', $sentBody);
    }

    /**
     * Verifies list queries return only the authenticated tenant's rows.
     *
     * @return void
     *
     * @throws RuntimeException When tenant fixtures or DomainService cannot be resolved.
     */
    public function testRecordListingIsScopedToAuthenticatedTenant(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'tenant-scope-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert tenant-scope domain fixture.');
        }

        $domainModel = model(DomainModel::class);
        foreach ([10, 99] as $ownerId) {
            $recordId = $domainModel->insert([
                'domain_id' => $domainId,
                'owner_id'  => $ownerId,
                'value'     => '1.00',
                'is_active' => 1,
                'metadata'  => null,
            ], true);
            if (! is_int($recordId)) {
                throw new RuntimeException('Failed to insert tenant-scope record fixture.');
            }
        }

        $service = service('domainService');
        if (! $service instanceof DomainService) {
            throw new RuntimeException('DomainService is unavailable.');
        }

        $records = $service->getAllRecords(10);
        self::assertCount(1, $records);
        self::assertSame(10, $records[0]->owner_id);
    }

    /**
     * Verifies a record cannot be created for a tenant other than the supplied trusted scope.
     *
     * @return void
     *
     * @throws RuntimeException When DomainService cannot be resolved.
     */
    public function testCreateRejectsMismatchedTenantScope(): void
    {
        $service = service('domainService');
        if (! $service instanceof DomainService) {
            throw new RuntimeException('DomainService is unavailable.');
        }

        $entity = new DomainEntity([
            'domain_id' => 1,
            'owner_id'  => 10,
            'value'     => '1.00',
            'is_active' => true,
            'metadata'  => null,
        ]);

        $this->expectException(InvalidArgumentException::class);
        $service->createRecord($entity, 99);
    }

    /**
     * Verifies valid record creation persists data and redirects deterministically.
     *
     * @return void
     *
     * @throws RuntimeException When DomainsModel or fixture insertion fails.
     */
    public function testCreateSavesToDatabaseAndRedirects(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'core-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $response = $this->withSession(['user_id' => 10])->post($this->routePath('domain.record.create'), [
            'domain_id'  => (string) $domainId,
            'value'      => '520.45',
            csrf_token() => csrf_hash(),
        ]);

        $response->assertRedirectTo(url_to('domain.record.index'));
        $response->assertSessionHas('success');
        $this->seeInDatabase('domain_records', [
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '520.45',
            'is_active' => 0,
        ]);
    }

    /**
     * Verifies missing input fails validation and redirects to the creation form.
     *
     * @return void
     */
    public function testCreateFailsValidationOnMissingInput(): void
    {
        $response = $this->withSession(['user_id' => 10])->post($this->routePath('domain.record.create'), [
            csrf_token() => csrf_hash(),
        ]);

        $response->assertRedirectTo(url_to('domain.record.new'));
        $response->assertSessionHas('errors');
        $this->seeNumRecords(0, 'domain_records', []);
    }

    /**
     * Verifies an invalid CSRF token is rejected without a Referer redirect.
     *
     * @return void
     */
    public function testInvalidCsrfTokenThrowsSecurityException(): void
    {
        $this->expectException(SecurityException::class);
        $this->withSession(['user_id' => 10])->post(
            $this->routePath('domain.record.create'),
            [csrf_token() => 'invalid-token']
        );
    }

    /**
     * Verifies another tenant cannot discover the record or its existence.
     *
     * @return void
     *
     * @throws RuntimeException When DomainsModel or fixture insertion fails.
     */
    public function testDownloadDoesNotDiscloseRecordToOtherTenant(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'restricted-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $fabricator = new Fabricator(DomainFabricatorModel::class);
        $fabricator->setOverrides(['domain_id' => $domainId, 'owner_id' => 10, 'is_active' => 1]);
        $fabricator->create();

        $response = $this->withSession(['user_id' => 99])->get(
            $this->routePath('domain.file.download', $domainId)
        );
        $response->assertStatus(404);
    }

    /**
     * Verifies native private upload persistence and intact authorized HTTP downloads.
     *
     * @return void
     *
     * @throws RuntimeException When fixture or service setup fails.
     */
    public function testUploadPersistsPrivateFileAndDownloadRouteStreamsItsBytes(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainModel  = model(DomainModel::class);
        $service      = service('domainService');
        if (! $service instanceof DomainService) {
            throw new RuntimeException('DomainService is unavailable.');
        }

        $domainId = $domainsModel->insert(['slug' => 'document-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert document domain fixture.');
        }

        $recordId = $domainModel->insert([
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '15.00',
            'is_active' => 1,
            'metadata'  => null,
        ], true);
        if (! is_int($recordId)) {
            throw new RuntimeException('Failed to insert document record fixture.');
        }

        $contents    = "%PDF-1.4\nprivate-document-fixture\n";
        $fixturePath = WRITEPATH . 'tmp/document-upload-fixture.pdf';
        $filename    = '0123456789abcdef0123456789abcdef.pdf';
        $storageDir  = WRITEPATH . 'uploads/domain/10/';
        $storedPath  = $storageDir . $filename;

        try {
            $fixtureDirectory = dirname($fixturePath);
            if (! is_dir($fixtureDirectory) && ! mkdir($fixtureDirectory, 0755, true)) {
                throw new RuntimeException('Failed to create upload fixture directory.');
            }

            $written = file_put_contents($fixturePath, $contents);
            if ($written !== strlen($contents)) {
                throw new RuntimeException('Failed to create upload fixture.');
            }

            /** @var UploadedFile&MockObject $file */
            $file = $this->createMock(UploadedFile::class);
            $file->method('isValid')->willReturn(true);
            $file->method('hasMoved')->willReturn(false);
            $file->method('getMimeType')->willReturn('application/pdf');
            $file->method('getRandomName')->willReturn($filename);
            $file->expects(self::once())
                ->method('move')
                ->with($storageDir, $filename)
                ->willReturnCallback(static function (string $targetPath, string $name) use ($contents): bool {
                    $copy = file_put_contents($targetPath . $name, $contents);
                    if ($copy !== strlen($contents)) {
                        throw new RuntimeException('Failed to move upload fixture into private storage.');
                    }

                    return true;
                });

            $relativePath = $service->processUploadedDocument($file, $domainId, 10);
            self::assertSame('uploads/domain/10/' . $filename, $relativePath);
            self::assertFileExists($storedPath);

            $httpResponse = $this->withSession(['user_id' => 10])->get(
                $this->routePath('domain.file.download', $domainId)
            );
            $httpResponse->assertStatus(200);
            $httpResponse->assertHeader('X-Robots-Tag', 'noindex, nofollow');

            ob_start();
            $httpResponse->response()->send();
            $streamed = ob_get_clean();
            if (! is_string($streamed)) {
                throw new RuntimeException('Failed to capture streamed document response.');
            }
            self::assertSame($contents, $streamed);
            self::assertFileExists($storedPath);
        } finally {
            foreach ([$fixturePath, $storedPath] as $path) {
                if (is_file($path) && ! unlink($path)) {
                    throw new RuntimeException('Failed to clean up document test fixture: ' . $path);
                }
            }
        }
    }

    /**
     * Verifies protected routes reject requests without an actor session.
     *
     * @return void
     */
    public function testProtectedRouteRejectsMissingActorWith401(): void
    {
        $response = $this->get($this->routePath('domain.record.index'));
        $response->assertStatus(401);
    }

    /**
     * Verifies invalid and absent download resources return distinct statuses.
     *
     * @return void
     */
    public function testDownloadReturns400ForInvalidIdAnd404ForMissingRecord(): void
    {
        $invalid = $this->withSession(['user_id' => 10])->get(
            $this->routePath('domain.file.download', 0)
        );
        $invalid->assertStatus(400);

        $missing = $this->withSession(['user_id' => 10])->get(
            $this->routePath('domain.file.download', 999_001)
        );
        $missing->assertStatus(404);
    }

    /**
     * Verifies the configured download threshold returns HTTP 429 on exhaustion.
     *
     * @return void
     */
    public function testDownloadThrottleReturns429AfterConfiguredCapacity(): void
    {
        $domainId = 999_002;
        $path     = $this->routePath('domain.file.download', $domainId);

        for ($attempt = 1; $attempt <= 30; $attempt++) {
            $response = $this->withSession(['user_id' => 10])->get($path);
            $response->assertStatus(404);
        }

        $limited = $this->withSession(['user_id' => 10])->get($path);
        $limited->assertStatus(429);
        $limited->assertHeader('X-Robots-Tag', 'noindex, nofollow');

        $otherTenant = $this->withSession(['user_id' => 99])->get($path);
        $otherTenant->assertStatus(404);
    }

    /**
     * Verifies safe_url accepts supported URLs and rejects browser-normalized escape forms.
     *
     * @return void
     */
    public function testSafeUrlRejectsUnsafeTargets(): void
    {
        helper('strict_view');
        self::assertSame('/domain/record', safe_url('/domain/record'));
        self::assertSame('https://example.test/document', safe_url('https://example.test/document'));

        $unsafeUrls = [
            '//evil.test',
            '/\\evil.test',
            "/\n//evil.test",
            'javascript:alert(1)',
            'https://user@example.test/',
        ];
        foreach ($unsafeUrls as $url) {
            try {
                safe_url($url);
            } catch (InvalidArgumentException) {
                continue;
            }

            self::fail('Unsafe URL was accepted by safe_url().');
        }
    }

    /**
     * Verifies failed transaction startup removes the already-moved private file.
     *
     * @return void
     *
     * @throws RuntimeException When the test storage directory cleanup fails.
     */
    public function testUploadCompensatesWhenTransactionCannotStart(): void
    {
        $domainId   = 999_003;
        $filename   = 'fedcba9876543210fedcba9876543210.pdf';
        $storageDir = WRITEPATH . 'uploads/domain/10/';
        $storedPath = $storageDir . $filename;
        $contents   = 'failure-fixture';

        $connection = $this->createMock(BaseConnection::class);
        $connection->method('transBegin')->willReturn(false);

        $model = $this->createMock(DomainModel::class);
        (new \ReflectionProperty(\CodeIgniter\BaseModel::class, 'db'))->setValue($model, $connection);

        $domainsModel = $this->createMock(DomainsModel::class);

        /** @var UploadedFile&MockObject $file */
        $file = $this->createMock(UploadedFile::class);
        $file->method('isValid')->willReturn(true);
        $file->method('hasMoved')->willReturn(false);
        $file->method('getMimeType')->willReturn('application/pdf');
        $file->method('getRandomName')->willReturn($filename);
        $file->method('move')->willReturnCallback(
            static function (string $targetPath, string $name) use ($contents): bool {
                return file_put_contents($targetPath . $name, $contents) === strlen($contents);
            }
        );

        $service = new DomainService($model, $domainsModel);
        $this->expectException(RuntimeException::class);
        $this->expectExceptionMessage('Failed to begin document metadata transaction.');

        try {
            $service->processUploadedDocument($file, $domainId, 10);
        } finally {
            self::assertFileDoesNotExist($storedPath);
            if (is_dir($storageDir) && ! rmdir($storageDir)) {
                throw new RuntimeException('Failed to remove upload failure-test directory.');
            }
        }
    }

    /**
     * Verifies the edit view loads an owned record and returns 404 for another tenant.
     *
     * @return void
     *
     * @throws RuntimeException When fixture insertion fails.
     */
    public function testEditViewLoadsOwnedRecordAndReturns404ForOtherTenant(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'edit-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $domainModel = model(DomainModel::class);
        $recordId    = $domainModel->insert([
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '125.00',
            'is_active' => 1,
            'metadata'  => null,
        ], true);
        if (! is_int($recordId)) {
            throw new RuntimeException('Failed to insert domain record fixture.');
        }

        $owned = $this->withSession(['user_id' => 10])->get($this->routePath('domain.record.edit', $recordId));
        $owned->assertStatus(200);
        $owned->assertSee('Edit Domain Record', 'h1');
        $owned->assertSee('125.00');

        $other = $this->withSession(['user_id' => 99])->get($this->routePath('domain.record.edit', $recordId));
        $other->assertStatus(404);
    }

    /**
     * Verifies a valid PUT update persists changes and redirects to the index route.
     *
     * @return void
     *
     * @throws RuntimeException When fixture insertion fails.
     */
    public function testUpdatePersistsChangesAndRedirects(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'update-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $domainModel = model(DomainModel::class);
        $recordId    = $domainModel->insert([
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '50.00',
            'is_active' => 0,
            'metadata'  => null,
        ], true);
        if (! is_int($recordId)) {
            throw new RuntimeException('Failed to insert domain record fixture.');
        }

        $response = $this->withSession(['user_id' => 10])->put($this->routePath('domain.record.update', $recordId), [
            'value'      => '275.50',
            'is_active'  => '1',
            csrf_token() => csrf_hash(),
        ]);

        $response->assertRedirectTo(url_to('domain.record.index'));
        $response->assertSessionHas('success');
        $this->seeInDatabase('domain_records', [
            'id'        => $recordId,
            'owner_id'  => 10,
            'value'     => '275.50',
            'is_active' => 1,
        ]);
    }

    /**
     * Verifies invalid update input fails validation and redirects back to the edit route.
     *
     * @return void
     *
     * @throws RuntimeException When fixture insertion fails.
     */
    public function testUpdateFailsValidationAndRedirectsToEdit(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'invalid-update-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $domainModel = model(DomainModel::class);
        $recordId    = $domainModel->insert([
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '75.00',
            'is_active' => 0,
            'metadata'  => null,
        ], true);
        if (! is_int($recordId)) {
            throw new RuntimeException('Failed to insert domain record fixture.');
        }

        $response = $this->withSession(['user_id' => 10])->put($this->routePath('domain.record.update', $recordId), [
            'value'      => '-10.00',
            csrf_token() => csrf_hash(),
        ]);

        $response->assertRedirectTo(url_to('domain.record.edit', $recordId));
        $response->assertSessionHas('errors');
    }

    /**
     * Verifies soft delete sets deleted_at and allows re-creating the same key without disclosure.
     *
     * @return void
     *
     * @throws RuntimeException When fixture insertion fails.
     */
    public function testSoftDeleteSetsDeletedAtAndDoesNotDiscloseOtherTenant(): void
    {
        $domainsModel = model(DomainsModel::class);
        $domainId     = $domainsModel->insert(['slug' => 'delete-domain'], true);
        if (! is_int($domainId)) {
            throw new RuntimeException('Failed to insert parent domain fixture.');
        }

        $domainModel = model(DomainModel::class);
        $recordId    = $domainModel->insert([
            'domain_id' => $domainId,
            'owner_id'  => 10,
            'value'     => '90.00',
            'is_active' => 1,
            'metadata'  => null,
        ], true);
        if (! is_int($recordId)) {
            throw new RuntimeException('Failed to insert domain record fixture.');
        }

        $other = $this->withSession(['user_id' => 99])->delete(
            $this->routePath('domain.record.delete', $recordId),
            [csrf_token() => csrf_hash()]
        );
        $other->assertStatus(404);

        $deleted = $this->withSession(['user_id' => 10])->delete(
            $this->routePath('domain.record.delete', $recordId),
            [csrf_token() => csrf_hash()]
        );
        $deleted->assertRedirectTo(url_to('domain.record.index'));
        $deleted->assertSessionHas('success');
        $this->seeInDatabase('domain_records', [
            'id'         => $recordId,
            'deleted_at' => '2026-11-13 10:00:00',
        ]);

        $recreated = $this->withSession(['user_id' => 10])->post($this->routePath('domain.record.create'), [
            'domain_id'  => (string) $domainId,
            'value'      => '110.00',
            csrf_token() => csrf_hash(),
        ]);
        $recreated->assertRedirectTo(url_to('domain.record.index'));
        $recreated->assertSessionHas('success');
    }
}

```
