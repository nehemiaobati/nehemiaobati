# CodeIgniter 4 System Architecture Standard

## Part 0: Philosophy — Simple vs. Easy

> *"Conflating \[Simple and Easy\] is why we're drowning in complexity."* — **Rich Hickey** (*"Simple Made Easy"*, 2011)

| Attribute | Simple (Standard) | Easy (Anti-Pattern) |
| ----- | ----- | ----- |
| **Root / Nature** | *Simplex* ("one fold/braid"); objective structure | *Adjacens* ("nearby/at hand"); subjective convenience |
| **Focus** | Single deterministic responsibility; disentangled | Familiarity, proximity, copy-paste, global shortcuts |
| **Cost** | Deliberate upfront design, strict contracts, refactoring | Zero initial friction; complected/braided dependencies |
| **Outcome** | Long-term maintainability, deterministic debugging, linear scale | Rapid start, cascading failures, high defect debt |

* **Easy (FORBIDDEN):** `$this->request->getPost()` or `session()` in Services/Models; inline `$db->table()` in Controllers/Views; `$var ?? 'default'` masking missing View data.
* **Simple (REQUIRED):** Typed scalars, DTOs, and Entities passed into HTTP-agnostic Services; DB access strictly in constructor-injected Models; explicit View contracts failing on missing/malformed keys. Disentanglement MUST NOT be sacrificed for brevity or convenience.

## Part 1: Core Meta-Rules

* **Scope & Placeholders:** Applies unconditionally to EVERY file, class, trait, helper, entity, view, pager, command, filter, migration, seeder, config, cell, decorator, and test. Use generic placeholders (`DomainController`, `DomainService`, `DomainEntity`, `DomainModel`, `domain_id`, `[ModuleName]`, `[BrandName]`).
* **RFC 2119 Language:** Normative clauses MUST use ONLY `MUST`, `MUST NOT`, `REQUIRED`, `SHALL`, `SHALL NOT`, and `FORBIDDEN`. Non-normative modals are **FORBIDDEN**.
* **Zero Fallbacks & Zero Suppression:** Unvalidated defaults, `??` masking missing keys/dependencies, `env('KEY', 'default')`, `old('field', '')`, blind casts (`(int)`, `(string)`, `(float)`, `(bool)`, `(array)`) on `mixed` or `array|string|null` (`strict_old_string()` returning `''` solely when `old($key) === null` on initial `GET` is the sanctioned empty-state contract), `Referer`-dependent `redirect()->back()`, unchecked `service()`/`model()`/`session()`/`$this->validator`/`$file->move()`/`$db->transCommit()`, silent swallows, PHP `@`, and JS `|| ''` fallbacks or silent no-ops are **FORBIDDEN**. Operations MUST succeed deterministically or fail explicitly.
* **Starter Preservation:** Edits to `system/` are **FORBIDDEN**. Edits to starter boilerplate (`app/Config/*`, `app/Controllers/BaseController.php`, `app/Views/errors/*`, `app/Common.php`, `app/Language/*`) MUST be restricted strictly to native property switches, array additions/removals, and commenting/uncommenting existing lines; rewriting starter classes or stripping untouched defaults is **FORBIDDEN**.
* **Alignment & Quality Gates:** Align with this standard and `ux-ui-bootstrap5-architect` (all normative Bootstrap 5.3 rules are self-contained in §10 and Appendices 9–10). Verify every route and inspect `writable/logs/*.log` for zero `'warning'`/`'error'`/`'critical'` entries, notices, or DB warnings. CI/pre-commit hooks MUST enforce **PHPStan Level 8** (`phpstan-strict-rules`, `codeigniter/phpstan-codeigniter`, complete `@throws`), **PHPCS (`PSR-12`)** on authored pure PHP (excluding unchanged starter files), syntax/pattern checks on `Views/`/`Pagers/`, and automated scans rejecting forbidden fallbacks and non-RFC keywords.

## Part 2: Modular Architecture (`app/Modules/[ModuleName]/`)

Root `app/` is reserved strictly for shared infrastructure (layouts, `BaseController`, filters, `strict_view_helper`, global events, home routes, starter config deltas).

* **2.1 Module Layout:** Create only populated directories, EXCEPT `Config/Routes.php` and `Config/Services.php` (**REQUIRED** per module) and `Database/Migrations/` (**REQUIRED** when owning tables): `Commands/`, `Config/{Routes.php,Services.php}`, `Controllers/`, `Database/{Migrations/,Seeds/}`, `Entities/`, `Helpers/` (`[name]_helper.php`), `Libraries/` (exclusive home of business logic, Services, DTOs, exceptions), `Models/`, `Views/`.
* **2.2 Scaffold & Autoload:** Create module layout manually or via project scaffolding (`php spark make:module` does not exist in core CI4). Add `'App\Modules\[ModuleName]' => APPPATH . 'Modules/[ModuleName]'` to `$psr4` in `app/Config/Autoload.php` (enables `migrate --all` and `Config\Modules`).
* **Services (`Config/Services.php`):** Extend `BaseService`; define typed static factory accepting nullable deps and `bool $getShared = true`. When `true`, use `static::getSharedInstance(...)` + `instanceof` guard (`RuntimeException`). When `false`, resolve concrete models via `model(...)` without redundant `instanceof`. Shared cross-module services belong in `app/Config/Services.php`. Consumers MUST resolve via `Services::domainService()` or `service('domainService')` + `instanceof` only when return type is nullable/`object`.
* **Routes & Filters:** Wrap module routes in `$routes->group('domain', ['namespace' => 'App\Modules\[ModuleName]\Controllers'], static function (RouteCollection $routes): void { ... });`. Register all filter aliases in `app/Config/Filters.php` (`auth`, `throttle`, global `'csrf'` in `$globals['before']`). `'auth'` MUST precede `'throttle:...,...,tenant'` so unauthenticated requests return `401`. Public/unauthenticated routes (such as home, login, registration, and sitemaps) MUST NOT apply `'auth'` or `'throttle:...,...,tenant'` (apply `'throttle:...,...,ip'` when throttled). Whenever `'auth'` or `'throttle:...,...,tenant'` is enforced, the application MUST provide an unauthenticated session-issuing boundary whose Controller action regenerates the session and sets a validated positive `int` `'user_id'` on credential verification (and destroys the session on logout); relying solely on test session injection without a live session producer is **FORBIDDEN**.
* **Helpers:** Global autoloading in `app/Config/Autoload.php` is **FORBIDDEN**. Load `['strict_view', 'form']` in `BaseController::initController()` via `$this->helpers` before `parent::initController(...)`. Load module helpers per-controller via CI4 `FileLocator` syntax (`'App\Modules\[ModuleName]\domain'`; `Helpers\` in name **FORBIDDEN**).
* **Tenant Boundary:** Resolve tenant/account ID strictly from validated auth context—never request params, headers, or filenames. Single-user tenants use positive `userId` (`owner_id`); multi-user tenants MUST resolve an authorized `tenantId` and scope all records, relationships, cache keys, jobs, and storage roots by it while keeping `userId` as a separate ownership check.

## Part 3: Layer Responsibilities

* **3.1 Controllers (`Controllers/`):** Extend `Controller`/`BaseController`. Return `string|ResponseInterface` (HTML) or `ResponseInterface` (redirect/JSON/download). Resolve Services in `__construct()`; accessing `$this->request`/`$this->response`/`session()` in `__construct()` is **FORBIDDEN**. Validate all POST/PUT/PATCH/JSON (`getJSON()`)/query/route/header inputs via Validation service, assert `$this->validator !== null`, and read ONLY `$this->validator->getValidated()` with explicit type checks (`getPost()`/`getGet()`/`getJSON()` unvalidated **FORBIDDEN**). Numeric route params targeting `int` MUST use `([0-9]{1,18})` and explicit checks (`<= 0` -> `400`). Validate actor via `SessionActor::resolveId()` (`401` or named login redirect when null). `SessionActor` is strictly read-only; mutating `'user_id'` (after Service-level credential verification) and destroying session state MUST occur strictly inside authentication Controller actions (session writes in Services, Models, Views, Filters, or `__construct()` are **FORBIDDEN**). Enforce tenant isolation in persistence/service ops; cross-tenant IDs MUST NOT disclose existence. HTML actions MUST pass `<= 5` lines of view logic + all 9 SEO keys (`brandName`, `pageTitle` [`50–60` chars with `| [BrandName]`], `metaDescription` [`120–155` chars], `canonicalUrl` [`string|null`, HTTPS self-canonical on indexable/paginated `?page=N`, `null` on `noindex`], `robotsTag` [`'index, follow'`|`'noindex, follow'`|`'noindex, nofollow'`], `metaImage` [HTTPS URL], `metaImageAlt`, `ogLocale`, `schemaJson` [`array<string, mixed>|null`]), plus `'data'` for data views. `metaKeywords` is **FORBIDDEN**. Non-HTML downloads/APIs MUST emit `X-Robots-Tag: noindex, nofollow`. Browser forms (`create()`, `upload()`) with invalid foreign refs MUST handle `DomainNotFoundException` via PRG `->withInput()` + `'errors'`; resource-ID routes (`edit()`, `update()`, `delete()`, `download()`) return `404`. DB queries, `new` Models/DB, business logic, filesystem ops (`is_file()`, `unlink()`, `mkdir()`), inline HTML, `redirect()->back()`, and leaking `$e->getMessage()` are **FORBIDDEN**.
* **3.2 Services (`Libraries/`):** House 100% of business rules, external APIs, workflows, transactions, and storage ops. Inject Models/sub-services via `__construct()`, declare typed `private`/`protected` properties at class top (dynamic properties **FORBIDDEN**), and obtain DB via `$this->domainModel->db` (or injected `BaseConnection`). `\Config\Database::connect()` and `new` Models inside methods/loops are **FORBIDDEN**. Wrap multi-write mutations in deterministic transactions (§4.9), enforce tenant scope, and return `Entity`, `array<int, Entity>`, DTOs, scalars, or `void`; throw typed exceptions on failure (`['status' => 'error', ...]` **FORBIDDEN**). Superglobals (`$_POST`, `$_GET`, `$_FILES`, `$_SERVER`, `$_COOKIE`, `$_REQUEST`, `$_ENV`), `session()`, `RequestInterface`, `ResponseInterface`, redirects, and flash data are **FORBIDDEN**. Topology MUST stay strictly vertical (`Controller -> MainService -> Model` or `Controller -> OrchestratorService -> SubService -> Model`); triangular ping-pong and direct Brother-Service calls (`ModuleAService <-> ModuleBService`) are **FORBIDDEN**.
* **3.3 Models (`Models/`):** Extend `CodeIgniter\Model`; define `$table`, `$primaryKey`, `$returnType = DomainEntity::class`, `$allowedFields` (**REQUIRED**), `$useTimestamps = true`, `$dateFormat = 'datetime'`, `$createdField`, `$updatedField`, `$deletedField`. Stateful tables set `$useSoftDeletes = true`; immutable audit tables set `$useSoftDeletes = false` and omit `deleted_at`. Inherited untyped properties (`$table`, `$primaryKey`, `$returnType`, `$allowedFields`, `$useTimestamps`, `$dateFormat`, `$createdField`, `$updatedField`, `$deletedField`, `$useSoftDeletes`, `$useAutoIncrement`) MUST omit native PHP types and carry `@var` PHPDoc. Model-level `$casts`, business logic, Controller/View invocation, and `Faker\Generator` imports are **FORBIDDEN**.
* **3.4 Entities (`Entities/`):** Extend `CodeIgniter\Entity\Entity`; pass Entities across layer boundaries (raw associative arrays **FORBIDDEN**). Omit native PHP types on `$casts` and `$dates` (carry `@var` PHPDoc). Cast `DECIMAL`/money as `'string'` (`'float'` **FORBIDDEN**). List all timestamps (including `deleted_at`) in `$dates` (`Time|null`), declare one-tag-per-line `@property` PHPDoc, and type all accessors/mutators. DB queries, services, and business logic are **FORBIDDEN**.
* **3.5 Views (`Views/`) & 3.6 Helpers (`Helpers/`):** Views MUST start with `<?php`, `declare(strict_types=1);`, `use`, and multiline `@var` PHPDoc typing `View $this` and all inputs. Page views immediately call `<?= $this->extend('layouts/default') ?>` and define `content`, up to 5 ID-free `nav_items`, `overflow_nav_items`, single `primary_action`, `footer_links`, and `styles`/`scripts` when needed. Each page MUST have one `<h1>` inside `<main>` (no `<h1>`–`<h6>` in header/offcanvas) and `<section>`/`<article>` landmarks; layout MUST provide `<header>`, `<nav>`, `<main>`, `<footer>`. Partials/pagers MUST omit `$this->extend(...)`. Max `if`/`elseif`/`else` depth is `1` (excluding outer `foreach`); max consecutive executable raw PHP block is `5` lines (excluding top `declare`/`use`/`@var` header). Escape dynamic scalars with `esc($v, 'html'|'attr'|'js')` and validate via `strict_view_helper`. DB calls, Service/Model instantiation, and raw `session()`/`old()`/`lang()` are **FORBIDDEN**. Helpers MUST contain pure stateless typed functions in `[name]_helper.php` loaded via Controller `$helpers` (business logic, DB, mutable globals **FORBIDDEN**).

## Part 4: Database Schema & Management Standards

* **4.1–4.3 Engine & Types:** Use `ENGINE=InnoDB`, `CHARACTER SET utf8mb4`, `COLLATE utf8mb4_unicode_ci` (`latin1`/`utf8` **FORBIDDEN**), `ROW_FORMAT=DYNAMIC`. Surrogate PK `id` MUST be `INT UNSIGNED`, `BIGINT UNSIGNED` (no display width like `'constraint' => 11`), or `BINARY(16)` UUIDv7/ULID (business PKs and 36-char UUIDs **FORBIDDEN**; `BINARY(16)` sets `$useAutoIncrement = false` and hex/UUID route regex). Use narrowest types: `DECIMAL(p,s)` for money/exact numbers (`FLOAT`/`DOUBLE`/PHP `float` **FORBIDDEN**), `TINYINT(1)` `0|1` booleans (`"Y"/"N"/"true"/"false"` **FORBIDDEN**), `DATETIME`/`TIMESTAMP` (`INT`/string dates **FORBIDDEN**), `CHAR(len)`/`VARCHAR(N)` (`TEXT`/`JSON` for unbounded/structured payloads only).
* **4.4–4.6 Integrity, Indexes & Naming:** Set `'null' => false` unless nullable semantics apply; use `addUniqueKey()` and `addForeignKey($field, $table, $targetField, $onUpdate, $onDelete)` with explicit `CASCADE`/`RESTRICT` (orphans **FORBIDDEN**). Index FKs (`[entity]_id`), multi-state `status` (`>= 3` states), composite filters (selectivity -> equality -> range/sort), and range/sort timestamps (`created_at`); standalone boolean indexes and volatile per-request indexes (`last_seen_at`) are **FORBIDDEN**. Use `snake_case`, plural entity tables, alphabetical singular pivot tables (`domain_user`), PK `id`, FK `[parent]_id`, `is_`/`has_`/`must_` booleans, `*_at` timestamps.
* **4.6.1 Tenancy:** Tenant-owned rows MUST include non-null `tenant_id` (or `owner_id` for 1:1 user-tenants), FK to local tenant table if present (external IdP IDs validated via auth boundary), tenant-leading indexes, and per-tenant composite unique keys (global uniqueness MUST be justified, e.g., shared `domains.slug`). Services MUST reject cross-tenant links before writes.
* **4.7–4.8 Soft Deletes & Queries:** Raw SQL `DELETE` on core entities is **FORBIDDEN**. Stateful tables require `created_at NOT NULL`, `updated_at NULL`, `deleted_at NULL`; immutable logs omit `updated_at`/`deleted_at`. Composite unique keys on soft-deletable tables MUST use a `NULL`-when-deleted generated discriminator column (`active_key`) or archive table without blocking re-creation of soft-deleted business keys. `SELECT *` is **FORBIDDEN**—all Model reads (`find()`, `first()`, `findAll()`, `paginate()`) MUST chain `->select(...)`. Raw `$db->query()` is **FORBIDDEN** except multi-CTE/window aggregates with bindings and `@rationale` PHPDoc.
* **4.9–4.10 Transactions, Migrations & Seeders:** Multi-write mutations (`> 1` write) MUST use `$db->transBegin()`, `$db->transCommit()` (checking both `bool` returns, throwing `RuntimeException` on `false`), and `if ($db->transDepth > 0) { $db->transRollback(); }` in `catch (\Throwable $e)` logging `'critical'` and rethrowing (`transException(true)->transStart()`/`transComplete()` **FORBIDDEN**). Batch updates MUST use `whereIn(...)->set(...)->update()`. Schema changes MUST use DDL-only Migrations (DML **FORBIDDEN**; do not call `disableForeignKeyChecks()`/`enableForeignKeyChecks()` on `Migration::$db`). Active dev fixes revise base migration + `php spark migrate:refresh --all`; production uses forward non-breaking migrations. `down()` drops child tables before parents. Seeders (`MainSeeder`) MUST be declarative/idempotent (`for`/`while`/`%`/`rand()` **FORBIDDEN**). Provision order: `migrate --all` -> `migrate:refresh --all` (local dev conflict) -> `db:seed MainSeeder` -> `migrate:status`.

## Part 5: Code Quality, Typing & Documentation

Pure PHP (`app/`, `tests/`, excluding `Views/`/`Pagers/`) MUST follow **PSR-12** (`<= 120` chars/line) starting with `declare(strict_types=1);` + blank line + `namespace`. PHPDoc tags MUST be one-per-line: classes declare `@package`, `@author`, `@since`; methods declare `@param`, `@return`, `@throws`; properties declare `@var` + native type (except §3.3/§3.4/§12/§14 CI4 untyped parent-property exemptions). Use `PascalCase` classes, `camelCase` methods/vars, `snake_case` columns/keys; leading-underscore methods (`_helper()`) are **FORBIDDEN**—group `private`/`protected` helpers under `// --- Helper Methods ---` before public callers. Native return types and PHPStan array generics (`array<int, DomainEntity>`) are **REQUIRED**.

## Part 6: Request, Response & Protocol

* **6.1 Routing:** Keep `$autoRoute = false;` in `app/Config/Routing.php`. Closure route targets and Controller Attributes (`#[Filter]`, etc.) are **FORBIDDEN**; declare routes/filters in `Config/Routes.php` and `Config/Filters.php` (closures allowed only for route groups). Name every route (`'as' => ...`), bound `int` params with `([0-9]{1,18})`, and resolve via `url_to()` (hardcoded URIs **FORBIDDEN**). Public indexable URLs use `kebab-case`; serve `/robots.txt` (pointing to `/sitemap.xml`) and XML sitemap without disallowing public `noindex` pages.
* **6.2 PRG:** Mutating requests MUST NOT return `view()`; follow Validate -> `validator !== null` -> `getValidated()` -> Entity -> Service -> flash -> `redirect()->to(url_to(...))`. On validation error or `\Throwable`, log `'error'` (for exceptions) and redirect to a named route without leaking `$e->getMessage()` (`redirect()->back()` **FORBIDDEN**).
* **6.3 JSON / API Resources:** Return `['status' => 'success'|'error'|'validation_error', 'message' => string, 'result' => mixed, 'errors' => array<string, string>, 'csrf_token' => csrf_hash()]` with HTTP `200`/`201`/`400`/`422`/`401`/`403`/`404`/`429`/`500` and `X-Robots-Tag: noindex, nofollow`. Any `API Resource`/`Transformer` MUST wrap typed Entities/DTOs from explicit `->select(...)` queries.
* **6.4 SSE:** Set `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`, `X-Robots-Tag: noindex, nofollow`; call `session_write_close()` before looping; emit `csrf_hash()` initially; flush via `if (ob_get_level() > 0) { ob_flush(); } flush();`; exit cleanly when `connection_aborted() !== 0`.

## Part 7: Security Protocols

* **7.1–7.2 CSRF & Validation:** Enable global `'csrf'` in `app/Config/Filters.php` and `$redirect = false` in `app/Config/Security.php`. Forms MUST use `form_open()`/`form_open_multipart()` (duplicate `csrf_field()` **FORBIDDEN**). JSON responses MUST include `csrf_token`. Layouts MUST render `<meta name="csrf-token">`, `csrf-header`, and `csrf-field`; client JS MUST throw `Error` if missing/invalid. Controllers MUST enforce §3.1 validation.
* **7.3 Env & Secrets:** Run `cp env .env && cp env .env.example` at start. `.env` is gitignored with local values only; `.env.example` stays committed, synchronized with all app env keys, and holds safe non-secret placeholders only (replaced before production launch). Read required secrets ONLY via `strict_env('KEY')` (hardcoded secrets and `env('KEY', 'default')` **FORBIDDEN**). Do not use `service('settings')` unless `codeigniter4/settings` is installed and verified via `instanceof`.
* **7.4 Throttling:** Sensitive/heavy routes MUST apply `ThrottleFilter` (`throttle:[capacity],[seconds],[tenant|ip]`). `'tenant'` MUST bucket strictly by trusted tenant ID (no client IP); `'ip'` is explicit for unauthenticated routes. Bucket by matched route name, validate positive digit args (`InvalidArgumentException`), and return HTTP `429` with `Retry-After` and `X-Robots-Tag: noindex, nofollow` (JSON envelope for AJAX/`Accept: application/json`, explicit `429` body for browser; `redirect()->back()` **FORBIDDEN**).
* **7.5 XSS & URLs:** Escape dynamic values with `esc($v, 'html'|'attr'|'js')`. Validate dynamic `href`/`src` URLs via `safe_url()` (`http`/`https`/single-`/` relative; rejecting `//`, `javascript:`, `data:`, `vbscript:`) before `esc($url, 'attr')`. Exempt ONLY `form_open()`, `form_open_multipart()`, `form_close()`, `$this->include()`, `$this->renderSection()`, `csp_script_nonce()`, `csp_style_nonce()`, and `json_encode($schemaJson, JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR)`.

## Part 8: Native File Handling, Storage & Streaming

* **Prohibited:** `$_FILES`, `header()`, `file_get_contents()`, `readfile()`, cloud/external stores, binary data in session, user files under `public/`.
* **Storage & Uploads:** Store durable files under `WRITEPATH . 'uploads/[ModuleName]/[userId]/'` (or `[tenantId]/[userId]/`) outside `FCPATH`, using `WRITEPATH . 'tmp/'` for temps. Controllers narrow `$this->request instanceof IncomingRequest`, use `getFile()`/`getFileMultiple()`, and validate `uploaded`, `max_size`, `mime_in`, `ext_in` (plus `is_image`, `max_dims` on image-only endpoints). Services assert `$file instanceof UploadedFile && $file->isValid() && ! $file->hasMoved()`, check `$file->getMimeType()` against allowlist, generate `$file->getRandomName()` (`getClientName()` **FORBIDDEN**), assert `$file->move($dir, $name) === true`, save relative path/MIME/ext in `metadata` inside a transaction, `unlink()` on rollback (`'critical'` log + `RuntimeException` if cleanup fails), and delete superseded files after `transCommit()`.
* **Downloads:** Sit behind `auth`, enforce ownership/status (`401`/`403`/`404`) and path containment in Service (`DocumentDownload` DTO), set `X-Robots-Tag: noindex, nofollow`, and stream via `DownloadResponse` without deleting durable files. Upload views MUST use `form_open_multipart(url_to(...))` with `.is-invalid`/`.invalid-feedback`.

## Part 9: Error Handling, Logging & Environment

* **Exceptions & Logging:** Services throw `DomainNotFoundException`, `DomainAuthorizationException`, or `RuntimeException`; Controllers catch `403`/`404` and `\Throwable` (`500`/PRG) without exposing `$e->getMessage()`. Production renders `app/Views/errors/html/production.php`. Log via `log_message('critical'|'error'|'info', $msg, $context)` (`critical`: DB/disk/cleanup failure; `error`: unexpected runtime/transaction/upload failure; `info`: milestones and expected `403`/`404` denials).
* **Environments:** `.env.example` documents production (`CI_ENVIRONMENT=production`, `display_errors=0`, Toolbar Off) and dev (`development`, `display_errors=1`, Toolbar On). Testing uses `CI_ENVIRONMENT=testing`, `ini_set('display_errors', '0');` in `app/Config/Boot/testing.php`, and Toolbar Off. Committing `d()`, `dd()`, `die()`, `var_dump()`, or `print_r()` is **FORBIDDEN**.

## Part 10: Frontend Blueprints & Bootstrap 5.3

* **Framework & Theme:** Maintain parity with `ux-ui-bootstrap5-architect` using native Bootstrap 5.3+ utilities/components only. Base layout embeds light/dark `--bs-*`/`--theme-*` tokens and `:focus-visible` rules (Appendix 9) inside `<style <?= csp_style_nonce() ?>>` (ONLY allowed hex colors). Custom component CSS, `style=""`, and third-party CSS frameworks are **FORBIDDEN**. Set `data-bs-theme="light|dark"` on `<html>`, `bg-body` on `<body>`, preserve `bg-body-tertiary` contrast, persist `ui-theme` in `localStorage` without silent catches, inject module chrome via `renderSection('nav_items'|'overflow_nav_items'|'primary_action'|'footer_links')`, and use `<span class="h5 offcanvas-title mb-0">` in offcanvas.
* **Interactions, Media & SEO:** `form[data-loading-form="true"]` submit buttons show disabled spinner on submit and restore on `pageshow` bfcache navigation. Icon-only buttons require accessible name + Bootstrap tooltip. Forms implement default, `.focus-ring`, `.is-invalid`, warning, and `.is-valid` states (Appendix 10). `<img>` tags require `width`, `height`, `alt` (`fetchpriority="high"` LCP hero; `loading="lazy"` below fold); `public/assets/images/og-default.jpg` (or configured `metaImage`) MUST exist locally. Marketing `<h1>` targets `4–10` words (`2–6` workspace), `.lead` `14–28` words. Render all 9 SEO keys (§3.1); serialize `$schemaJson` ONLY via `json_encode(..., JSON_HEX_TAG | JSON_UNESCAPED_SLASHES | JSON_UNESCAPED_UNICODE | JSON_PRETTY_PRINT | JSON_THROW_ON_ERROR)`.

## Part 11: Bootstrap 5.3 Pagination Template

Applications MUST add `'bs_full' => 'App\Views\Pagers\bs_full'` to `$templates` in `app/Config/Pager.php`. File `app/Views/Pagers/bs_full.php` is **REQUIRED**:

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

* **Commands & Daemons:** Extend `BaseCommand` (`$group`, `$name`, `$description`, `$usage`, `$arguments`, `$options` untyped with `@var` PHPDoc), catch `\Throwable` in `run(array $params): int`, return `\EXIT_SUCCESS` or `\EXIT_ERROR`. Tenant jobs require explicit tenant scope (cross-tenant runs limited to privileged system commands with per-tenant isolation/logging). Prompts use `CLI::prompt()`/`promptByKey()` with validation; daemons use `SignalTrait` (`registerSignals()`, `while (! $this->shouldTerminate())`, `unregisterSignals()` in `finally`).
* **Assets & Analysis:** Deploy vendor assets to `public/assets/vendor/` via `CodeIgniter\Publisher\Publisher` (manual copy and CDNs **FORBIDDEN**). `phpstan.neon.dist` sets level 8, includes `vendor/phpstan/phpstan-strict-rules/rules.neon` + `vendor/codeigniter/phpstan-codeigniter/extension.neon`, bootstraps `vendor/autoload.php` + `phpstan-bootstrap.php`, scans `system/Common.php`, CI4 helpers, and authored pure PHP, and excludes `Views/`/`Pagers/` (checked via `php -l` and template scan). CI runs `phpstan analyse --no-progress`, `phpcs --standard=PSR12`, and `phpunit --no-coverage`.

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

Use `CodeIgniter\View\Cells\Cell` (`view_cell(...)`) for data-fetching widgets, `ViewDecoratorInterface` in `Config\View::$decorators` for global transforms, and `Events::trigger(...)` for secondary actions. Set `$CSPEnabled = true` in `app/Config/App.php` and use `csp_script_nonce()`/`csp_style_nonce()` exclusively (`{csp-script-nonce}` **FORBIDDEN**). Configure CORS via `CodeIgniter\Filters\Cors` (`cors`, `app/Config/Cors.php`; `*` in production **FORBIDDEN**). Under worker runtimes (FrankenPHP, RoadRunner, Swoole), services MUST NOT store mutable request state in static properties; reset request-scoped services via `Services::reset()` or non-shared factories.

## Part 14: Testing Architecture

Run `./vendor/bin/phpunit` (`php spark test` does not exist). Extend `CIUnitTestCase`, call `parent::setUp()`/`tearDown()`, freeze/restore clock with `Time::setTestNow(...)`, and clean cache + call `Services::reset()` in `tearDown()`. `DatabaseTestTrait` tests set `$migrate = true`, `$namespace`, use a MySQL/MariaDB driver supporting all DDL attributes, and pass 3 args to `seeInDatabase()`, `dontSeeInDatabase()`, and `seeNumRecords($expected, $table, $where)`. Use `Fabricator` under `tests/_support/Fakers/` (raw SQL `INSERT` in tests and `Faker` in `Models/` **FORBIDDEN**). `FeatureTestTrait` tests pass normalized relative paths from `url_to()` (stripping `indexPage`), assert redirects against full `url_to()`, send `csrf_token() => csrf_hash()` on mutations, use `withSession([...])`, and inject doubles via `Services::injectMock()`.

## Part 15: Boot & Deployment SOP

* **Local Boot:** Run `cp env .env && cp env .env.example`, configure `.env` (gitignored) and safe placeholders in `.env.example` (tracked), provision `app/Database/Seeds/MainSeeder.php` (including a deterministic local verification credential when `'auth'` routes exist) and `public/assets/images/og-default.jpg`, and run `composer install` -> `php spark migrate --all` -> `php spark db:seed MainSeeder`.
* **Production Deploy:** Set `CI_ENVIRONMENT = production`, `display_errors = 0`; run `composer install --no-dev --optimize-autoloader --no-interaction`, `php spark optimize`, `php spark migrate --all`; set web root strictly to `/public` (block `/app`, `/system`, `/writable`, `/vendor`; write access to `writable/` only).

## Part 16: Endpoint Verification & Log-Auditing Loop

Verify every route in `php spark routes` via headless browser or `curl -i` (NEVER `-L`, checking status codes, `Location` headers, CSRF mutations, and verifying protected routes both unauthenticated for `401`/login redirect and authenticated via a live session cookie from the login boundary) while inspecting `writable/logs/*.log`. Fix failures per MVC-S, purge logs (preserving `.gitkeep`/`index.html`), and repeat until all routes pass with zero `'warning'`/`'error'`/`'critical'` entries, notices, or DB warnings.

## Appendix: Canonical Reference Implementation

> **PHPDoc Note:** `SessionActor.php`, `DomainEntity.php`, `DomainModel.php`, and `DomainController::create()` show full Part 5 PHPDoc formatting. Boilerplate docblocks are omitted from other condensed snippets below for context efficiency; full Part 5 PHPDocs remain **REQUIRED** in all authored code.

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

Extends `CodeIgniter\Config\BaseService` in `App\Modules\[ModuleName]\Config`:

```php
public static function domainService(
    ?DomainModel $d = null,
    ?DomainsModel $p = null,
    bool $shared = true
): DomainService
{
    if ($shared) {
        $svc = static::getSharedInstance('domainService', $d, $p);
        if (! $svc instanceof DomainService) {
            throw new RuntimeException('Failed to resolve shared DomainService.');
        }
        return $svc;
    }
    return new DomainService($d ?? model(DomainModel::class), $p ?? model(DomainsModel::class));
}
```

### 3. `app/Modules/[ModuleName]/Config/Routes.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Config;

use CodeIgniter\Router\RouteCollection;

/** @var RouteCollection $routes */
$routes->group('domain', ['namespace' => 'App\Modules\[ModuleName]\Controllers'], static function (
    RouteCollection $r
): void {
    $r->get('record', 'DomainController::index', ['as' => 'domain.record.index', 'filter' => 'auth']);
    $r->get('record/new', 'DomainController::new', ['as' => 'domain.record.new', 'filter' => 'auth']);
    $r->post(
        'record',
        'DomainController::create',
        ['as' => 'domain.record.create', 'filter' => ['auth', 'throttle:5,60,tenant']]
    );
    $r->get(
        'record/([0-9]{1,18})/edit',
        'DomainController::edit/$1',
        ['as' => 'domain.record.edit', 'filter' => 'auth']
    );
    $r->put(
        'record/([0-9]{1,18})',
        'DomainController::update/$1',
        ['as' => 'domain.record.update', 'filter' => ['auth', 'throttle:10,60,tenant']]
    );
    $r->delete(
        'record/([0-9]{1,18})',
        'DomainController::delete/$1',
        ['as' => 'domain.record.delete', 'filter' => ['auth', 'throttle:10,60,tenant']]
    );
    $r->post(
        'file/upload',
        'DomainController::upload',
        ['as' => 'domain.file.upload', 'filter' => ['auth', 'throttle:10,60,tenant']]
    );
    $r->get(
        'file/download/([0-9]{1,18})',
        'DomainController::download/$1',
        ['as' => 'domain.file.download', 'filter' => ['auth', 'throttle:30,60,tenant']]
    );
});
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

Implements `FilterInterface`: `before()` returns `null` when `SessionActor::resolveId() !== null`, else resolves `service('response')` (`instanceof ResponseInterface`) -> `$response->setStatusCode(401, 'Unauthorized')`; `after()` returns `null`.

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

class ThrottleFilter implements FilterInterface
{
    private function resolveRouteBucket(): string
    {
        $router = service('router');
        if (! $router instanceof Router) {
            throw new RuntimeException('Router service unavailable.');
        }
        $opts = $router->getMatchedRouteOptions();
        if (! is_array($opts) || ! isset($opts['as']) || ! is_string($opts['as']) || $opts['as'] === '') {
            throw new RuntimeException('Matched route MUST define route name ("as") for throttling.');
        }
        return $opts['as'];
    }

    public function before(RequestInterface $request, $arguments = null): ?ResponseInterface
    {
        if (! $request instanceof IncomingRequest) {
            return null;
        }
        if ($arguments === null || count($arguments) !== 3
            || ! ctype_digit($arguments[0]) || ! ctype_digit($arguments[1])
        ) {
            throw new InvalidArgumentException('ThrottleFilter requires throttle:[limit],[seconds],[scope].');
        }
        $cap = (int) $arguments[0];
        $sec = (int) $arguments[1];
        $scp = $arguments[2];
        if ($cap <= 0 || $sec <= 0 || ($scp !== 'tenant' && $scp !== 'ip')) {
            throw new InvalidArgumentException('Invalid ThrottleFilter arguments or scope.');
        }
        $throttler = service('throttler');
        if (! $throttler instanceof ThrottlerInterface) {
            throw new RuntimeException('Throttler service unavailable.');
        }
        $subject = $request->getIPAddress();
        if ($scp === 'tenant') {
            $tid = SessionActor::resolveId();
            if ($tid === null) {
                throw new RuntimeException('Authenticated tenant scope unavailable.');
            }
            $subject = (string) $tid;
        }
        $key = 'throttle_' . hash('sha256', $scp . '|' . $subject . '|' . $this->resolveRouteBucket());
        if ($throttler->check($key, $cap, $sec, 1) === false) {
            $res = service('response');
            if (! $res instanceof ResponseInterface) {
                throw new RuntimeException('Response service unavailable.');
            }
            $res->setStatusCode(429, 'Too Many Requests')->setHeader('Retry-After', (string) $sec)
                ->setHeader('X-Robots-Tag', 'noindex, nofollow');
            if ($request->isAJAX() || str_contains($request->getHeaderLine('Accept'), 'application/json')) {
                return $res->setJSON([
                    'status' => 'error', 'message' => 'Too many requests. Please try again later.',
                    'result' => null, 'errors' => [], 'csrf_token' => csrf_hash(),
                ]);
            }
            return $res->setBody('Too many requests. Please try again later.');
        }
        return null;
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null): ?ResponseInterface
    {
        return null;
    }
}
```

### 5. `app/Modules/[ModuleName]/Database/Migrations/CreateDomainTable.php`

*(Parent `CreateDomainsTable.php`: `domains` with `id` `INT UNSIGNED`, globally unique `slug` `VARCHAR(120)`, `created_at`/`updated_at`/`deleted_at`, same InnoDB/utf8mb4 options.)*

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Database\Migrations;

use CodeIgniter\Database\Migration;

class CreateDomainTable extends Migration
{
    public function up(): void
    {
        $this->forge->addField([
            'id' => ['type' => 'INT', 'unsigned' => true, 'auto_increment' => true, 'null' => false],
            'domain_id' => ['type' => 'INT', 'unsigned' => true, 'null' => false],
            'owner_id' => ['type' => 'INT', 'unsigned' => true, 'null' => false],
            'value' => ['type' => 'DECIMAL', 'constraint' => '12,2', 'default' => '0.00', 'null' => false],
            'is_active' => ['type' => 'TINYINT', 'constraint' => 1, 'default' => 0, 'null' => false],
            'metadata' => ['type' => 'TEXT', 'null' => true],
            'created_at' => ['type' => 'DATETIME', 'null' => false],
            'updated_at' => ['type' => 'DATETIME', 'null' => true],
            'deleted_at' => ['type' => 'DATETIME', 'null' => true],
        ]);
        $this->forge->addField('active_key TINYINT(1) GENERATED ALWAYS AS (IF(deleted_at IS NULL, 1, NULL)) VIRTUAL');
        $this->forge->addKey('id', true);
        $this->forge->addKey('domain_id');
        $this->forge->addKey(['domain_id', 'is_active']);
        $this->forge->addUniqueKey(['owner_id', 'domain_id', 'active_key']);
        $this->forge->addKey('created_at');
        $this->forge->addForeignKey('domain_id', 'domains', 'id', 'CASCADE', 'RESTRICT');
        $this->forge->createTable('domain_records', true, [
            'ENGINE' => 'InnoDB', 'CHARACTER SET' => 'utf8mb4', 'COLLATE' => 'utf8mb4_unicode_ci',
            'ROW_FORMAT' => 'DYNAMIC',
        ]);
    }

    public function down(): void
    {
        $this->forge->dropTable('domain_records', true);
    }
}
```

### 6. `Entities/` & `Models/`

*(Parent `DomainsEntity`/`DomainsModel` mirror `DomainEntity`/`DomainModel` for `domains` with `SELECT_ID_COLUMN = 'id'` and `$allowedFields = ['slug']`.)*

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

#### `Models/DomainModel.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Models;

use App\Modules\[ModuleName]\Entities\DomainEntity;
use CodeIgniter\Model;

/** @property-read \CodeIgniter\Database\BaseConnection<mixed, mixed> $db */
class DomainModel extends Model
{
    public const SELECT_LIST_COLUMNS     = 'id, domain_id, owner_id, value, is_active, created_at';
    public const SELECT_FULL_COLUMNS     = 'id, domain_id, owner_id, value, is_active, metadata, '
        . 'created_at, updated_at, deleted_at';
    public const SELECT_DOCUMENT_COLUMNS = 'id, domain_id, owner_id, is_active, metadata';
    public const SELECT_SYNC_COLUMNS     = 'id, owner_id';

    /** @var string */
    protected $table = 'domain_records';
    /** @var string */
    protected $primaryKey = 'id';
    /** @var 'array'|'object'|class-string */
    protected $returnType = DomainEntity::class;
    /** @var list<string> */
    protected $allowedFields = ['domain_id', 'owner_id', 'value', 'is_active', 'metadata'];
    /** @var bool */
    protected $useTimestamps = true;
    /** @var 'date'|'datetime'|'int' */
    protected $dateFormat = 'datetime';
    /** @var string */
    protected $createdField = 'created_at';
    /** @var string */
    protected $updatedField = 'updated_at';
    /** @var string */
    protected $deletedField = 'deleted_at';
    /** @var bool */
    protected $useSoftDeletes = true;
}
```

### 7. `Libraries/` (DTO, Exceptions & `DomainService`)

* `DocumentDownload`: `final class DocumentDownload { public function __construct(public readonly string $filePath, public readonly string $downloadName) {} }`
* Exceptions: `DomainNotFoundException extends RuntimeException`, `DomainAuthorizationException extends RuntimeException`.

#### `Libraries/DomainService.php` (Containment, Transactions & Batch Patterns)

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Libraries;

use App\Modules\[ModuleName]\Entities\DomainEntity;
use App\Modules\[ModuleName]\Models\DomainModel;
use App\Modules\[ModuleName]\Models\DomainsModel;
use CodeIgniter\Database\BaseConnection;
use CodeIgniter\HTTP\Files\UploadedFile;
use InvalidArgumentException;
use RuntimeException;
use Throwable;

class DomainService
{
    /** @var array<string, string> */
    private const ALLOWED_MIME_EXTENSIONS = ['application/pdf' => 'pdf', 'image/jpeg' => 'jpg', 'image/png' => 'png'];

    protected DomainModel $domainModel;
    protected DomainsModel $domainsModel;

    public function __construct(DomainModel $domainModel, DomainsModel $domainsModel)
    {
        $this->domainModel  = $domainModel;
        $this->domainsModel = $domainsModel;
    }

    /** @return BaseConnection<mixed, mixed> */
    private function requireConnection(): BaseConnection
    {
        return $this->domainModel->db;
    }

    private function resolveContainedPath(string $relativePath, int $actorId): ?string
    {
        $prefix = 'uploads/domain/' . $actorId . '/';
        if (! str_starts_with($relativePath, $prefix) || str_contains($relativePath, '..')
            || str_contains($relativePath, '\\')
        ) {
            throw new RuntimeException('Stored path escapes private directory.');
        }
        $root = realpath(WRITEPATH . 'uploads/domain/' . $actorId);
        $path = realpath(WRITEPATH . $relativePath);
        if ($root === false || $path === false) {
            return null;
        }
        if (! str_starts_with($path, $root . DIRECTORY_SEPARATOR)) {
            throw new RuntimeException('Resolved path escapes private directory.');
        }
        return $path;
    }

    public function processUploadedDocument(UploadedFile $file, int $domainId, int $actorId): string
    {
        if ($domainId <= 0 || $actorId <= 0) {
            throw new InvalidArgumentException('Domain and actor IDs must be positive.');
        }
        if (! $file->isValid() || $file->hasMoved()) {
            throw new RuntimeException('Invalid upload: ' . $file->getErrorString());
        }
        $mime = $file->getMimeType();
        if (! isset(self::ALLOWED_MIME_EXTENSIONS[$mime])) {
            throw new RuntimeException('Disallowed MIME type: ' . $mime);
        }
        $ext = self::ALLOWED_MIME_EXTENSIONS[$mime];
        $dir = WRITEPATH . 'uploads/domain/' . $actorId . '/';
        if (! is_dir($dir) && ! mkdir($dir, 0755, true) && ! is_dir($dir)) {
            throw new RuntimeException('Failed to create directory: ' . $dir);
        }
        $stem = pathinfo($file->getRandomName(), PATHINFO_FILENAME);
        if (preg_match('/\A[a-zA-Z0-9_-]+\z/', $stem) !== 1) {
            throw new RuntimeException('Invalid generated filename.');
        }
        $name = $stem . '.' . $ext;
        $storedPath = $dir . $name;
        $relPath = 'uploads/domain/' . $actorId . '/' . $name;
        if ($file->move($dir, $name) !== true || ! is_file($storedPath)) {
            throw new RuntimeException('Failed to move uploaded file.');
        }
        $db = $this->requireConnection();
        if (! $db->transBegin()) {
            if (is_file($storedPath) && ! unlink($storedPath)) {
                log_message('critical', 'Cleanup failed after transBegin error');
                throw new RuntimeException('Transaction begin and file cleanup failed.');
            }
            throw new RuntimeException('Failed to begin document metadata transaction.');
        }
        try {
            /** @var DomainEntity|null $record */
            $record = $this->domainModel->select(DomainModel::SELECT_DOCUMENT_COLUMNS)
                ->where('domain_id', $domainId)->where('owner_id', $actorId)->first();
            if (! $record instanceof DomainEntity) {
                throw new DomainNotFoundException('Target domain record not found.');
            }
            $meta = $record->metadata === null ? [] : $record->metadata;
            $prev = isset($meta['storage_path']) && is_string($meta['storage_path']) ? $meta['storage_path'] : null;
            $meta['storage_path'] = $relPath;
            $meta['mime_type'] = $mime;
            $meta['extension'] = $ext;
            $record->metadata = $meta;
            if (! $this->domainModel->save($record) || ! $db->transCommit()) {
                throw new RuntimeException('Failed to persist or commit document metadata.');
            }
            if ($prev !== null && $prev !== $relPath) {
                $old = $this->resolveContainedPath($prev, $actorId);
                if ($old !== null && is_file($old) && ! unlink($old)) {
                    log_message('error', 'Failed to delete superseded upload', ['path' => $old]);
                }
            }
            log_message('info', 'DomainService::processUploadedDocument completed', ['domain_id' => $domainId]);
            return $relPath;
        } catch (Throwable $e) {
            if ($db->transDepth > 0) {
                $db->transRollback();
            }
            if (is_file($storedPath) && ! unlink($storedPath)) {
                log_message('critical', 'Rollback cleanup failed', ['path' => $storedPath]);
                throw new RuntimeException('Persistence and private upload cleanup failed.', 0, $e);
            }
            if (! $e instanceof DomainNotFoundException) {
                log_message('error', 'processUploadedDocument failed: ' . $e->getMessage());
            }
            throw $e;
        }
    }
}
```

* **Other `DomainService` Methods:**
  * `createRecord(DomainEntity $entity, int $tenantId): DomainEntity`: validates `$tenantId > 0`, `owner_id === $tenantId`, `domain_id > 0`, parent `DomainsEntity` (`SELECT_ID_COLUMN`); transactional insert + re-hydrate `SELECT_FULL_COLUMNS` + `'critical'` log on error.
  * `getAllRecords(int $actorId): array<int, DomainEntity>` / `getRecordById(int $id, int $actorId): DomainEntity`: `owner_id`-scoped `SELECT_LIST_COLUMNS`/`SELECT_FULL_COLUMNS` queries (`DomainNotFoundException` if missing).
  * `updateRecord(DomainEntity $entity, int $actorId): DomainEntity` / `deleteRecord(int $id, int $actorId): void`: transactional scoped fetch -> `save()` or `where('owner_id', $actorId)->delete($id)` -> `'info'` log (`'critical'` on non-404 `\Throwable`).
  * `prepareAuthorizedDownload(int $domainId, int $actorId): DocumentDownload`: `SELECT_DOCUMENT_COLUMNS` scoped by `domain_id`+`owner_id`; `DomainAuthorizationException` if inactive; validates `metadata` (`storage_path`, `mime_type`, `extension`) against `ALLOWED_MIME_EXTENSIONS`; resolves via `resolveContainedPath()`.
  * `syncRecords(bool $isDryRun): int`: dry-run counts `SELECT_SYNC_COLUMNS` where `is_active = 0`; live run batches `array_chunk($ids, 500)` via `whereIn('id', $chunk)->where('is_active', 0)->set(['is_active' => 1])->update()` inside `transBegin`/`transCommit`.

### 8. `app/Modules/[ModuleName]/Controllers/DomainController.php`

```php
<?php

declare(strict_types=1);

namespace App\Modules\[ModuleName]\Controllers;

use App\Controllers\BaseController;
use App\Libraries\SessionActor;
use App\Modules\[ModuleName]\Entities\DomainEntity;
use App\Modules\[ModuleName]\Libraries\DomainNotFoundException;
use App\Modules\[ModuleName]\Libraries\DomainService;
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
    /** @var DomainService */
    protected DomainService $domainService;

    /** @throws RuntimeException When DomainService cannot be resolved. */
    public function __construct()
    {
        $service = service('domainService');
        if (! $service instanceof DomainService) {
            throw new RuntimeException('DomainService is unavailable.');
        }
        $this->domainService = $service;
    }

    // --- Helper Methods ---

    /** @throws RuntimeException When validator service is uninitialized. */
    private function requireValidator(): ValidationInterface
    {
        if ($this->validator === null) {
            throw new RuntimeException('Validation service was not initialized.');
        }
        return $this->validator;
    }

    /**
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
        $seo = [
            'brandName' => 'Domain Portal', 'pageTitle' => $pageTitle, 'metaDescription' => $metaDescription,
            'canonicalUrl' => null, 'robotsTag' => 'noindex, nofollow',
            'metaImage' => base_url('assets/images/og-default.jpg'), 'metaImageAlt' => $metaImageAlt,
            'ogLocale' => 'en_US', 'schemaJson' => null,
        ];
        foreach (array_keys($extra) as $k) {
            if (array_key_exists($k, $seo)) {
                throw new InvalidArgumentException('Extra payload cannot override SEO key: ' . $k);
            }
        }
        return array_merge($seo, $extra);
    }

    // --- Public Actions ---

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
                ->withInput()->with('errors', $this->requireValidator()->getErrors());
        }
        /** @var array<string, mixed> $valid */
        $valid = $this->requireValidator()->getValidated();
        if (! is_string($valid['domain_id']) || ! ctype_digit($valid['domain_id']) || ! is_string($valid['value'])) {
            throw new RuntimeException('Validated input types do not match contract.');
        }
        $domainId = (int) $valid['domain_id'];
        try {
            $this->domainService->createRecord(new DomainEntity([
                'domain_id' => $domainId, 'owner_id' => $actorId, 'value' => $valid['value'],
                'is_active' => false, 'metadata' => ['source' => 'web_admin'],
            ]), $actorId);
            return redirect()->to(url_to('domain.record.index'))->with('success', 'Record created successfully.');
        } catch (DomainNotFoundException $e) {
            return redirect()->to(url_to('domain.record.new'))
                ->withInput()->with('errors', ['domain_id' => 'Selected domain does not exist.']);
        } catch (Throwable $e) {
            log_message('error', 'DomainController::create failed: ' . $e->getMessage(), [
                'domain_id' => $domainId, 'actor_id' => $actorId,
            ]);
            return redirect()->to(url_to('domain.record.new'))
                ->withInput()->with('error', 'Failed to save record. Please try again.');
        }
    }
}
```

* **Other `DomainController` Actions (All enforce `SessionActor::resolveId()` -> `401`):**
  * `index(): string|ResponseInterface` / `new(): string|ResponseInterface`: render `Views\record\{index,new}` via `buildViewPayload(...)`.
  * `edit(int $id): string|ResponseInterface` / `update(int $id): ResponseInterface` / `delete(int $id): ResponseInterface`: `400` if `<= 0`; validate `value` & `is_active` (`permit_empty|in_list[0,1]`) on `update`; PRG to `index` on success, `'info'`+`404` on `DomainNotFoundException`, `'error'`+PRG `edit` on `\Throwable`.
  * `upload(): ResponseInterface`: narrows `IncomingRequest`; validates `domain_id` & `document` (`uploaded|max_size[5120]|mime_in[pdf,jpg,png]|ext_in[pdf,jpg,jpeg,png]`); `getFile('document')` -> `processUploadedDocument`; PRG `->withInput()`+`'errors'` to `index` on validation or `DomainNotFoundException` (`'info'`).
  * `download(int $domainId): ResponseInterface`: `400` if `<= 0`; `prepareAuthorizedDownload` -> `$this->response->download($dto->filePath, null, true)` (`assert instanceof DownloadResponse`), `setFileName($dto->downloadName)->setHeader('X-Robots-Tag', 'noindex, nofollow')`; `404`/`403` (`'info'`) or `500` (`'error'`).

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

### 10. Module Views (`Views/record/edit.php` & Pattern Snippets)

*(Views `record/index.php` and `record/new.php` reuse the `@var` SEO header, `layouts/default` extension, `nav_items`, and `primary_action` structure shown in `record/edit.php`.)*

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

#### `record/index.php` Loop & Multipart Snippet

```php
<?php foreach ($data as $record) : ?>
    <?php if ($record->created_at === null) : throw new \RuntimeException('Missing created_at.'); endif ?>
    <tr>
        <td><?= esc((string) $record->id, 'html') ?></td>
        <td><?= esc($record->created_at->toLocalizedString('yyyy-MM-dd HH:mm'), 'html') ?></td>
        <td><a href="<?= esc(safe_url(url_to('domain.record.edit', $record->id)), 'attr') ?>">Edit</a></td>
    </tr>
<?php endforeach ?>
```

```php
<?= form_open_multipart(safe_url(url_to('domain.file.upload')), ['data-loading-form' => 'true']) ?>
<input class="form-control focus-ring <?= esc(field_validation_class($documentError, $documentWarning, ''), 'attr') ?>"
       type="file" id="domainDocument" name="document"
       aria-describedby="<?= esc(field_aria_describedby('domainDocumentHelp', $documentError, 'domainDocumentError', $documentWarning, 'domainDocumentWarning'), 'attr') ?>"
       aria-invalid="<?= $documentError !== null ? 'true' : 'false' ?>" required>
<?= form_close() ?>
```

### 11. `app/Commands/DomainSyncCommand.php`

`DomainSyncCommand extends BaseCommand` (`$group = 'Domain'`, `$name = 'domain:sync'`, `$usage = 'domain:sync [options]'`, `$options = ['--dry-run' => ...]`; untyped per §12 with `@var` PHPDoc): `run(array $params): int` resolves `service('domainService')` (`instanceof DomainService`), prints `$service->syncRecords($isDryRun)`, returns `\EXIT_SUCCESS`, or logs `'error'` and returns `\EXIT_ERROR` on `\Throwable`.

### 12. Test Suite (`Fabricator`, Canonical Test & Required Matrix)

* `tests/_support/Fakers/DomainFabricatorModel.php`: `class DomainFabricatorModel extends DomainModel` with `public function fake(Generator &$faker): array` returning `['domain_id' => 1, 'owner_id' => 10, 'value' => number_format($faker->randomFloat(2, 10, 5000), 2, '.', ''), 'is_active' => 0]`.

#### `tests/Controllers/DomainControllerTest.php` (Canonical Harness & Upload/Stream Test)

```php
<?php

declare(strict_types=1);

namespace Tests\Controllers;

use App\Modules\[ModuleName]\Libraries\DomainService;
use App\Modules\[ModuleName]\Models\DomainModel;
use App\Modules\[ModuleName]\Models\DomainsModel;
use CodeIgniter\Cache\CacheInterface;
use CodeIgniter\HTTP\Files\UploadedFile;
use CodeIgniter\I18n\Time;
use CodeIgniter\Router\RouteCollection;
use CodeIgniter\Test\CIUnitTestCase;
use CodeIgniter\Test\DatabaseTestTrait;
use CodeIgniter\Test\FeatureTestTrait;
use Config\Services;
use PHPUnit\Framework\MockObject\MockObject;
use RuntimeException;

class DomainControllerTest extends CIUnitTestCase
{
    use DatabaseTestTrait;
    use FeatureTestTrait;

    /** @var bool */
    protected $migrate = true;
    /** @var list<string>|string|null */
    protected $namespace = 'App\Modules\[ModuleName]';

    private function cleanCache(): void
    {
        $c = service('cache');
        if (! $c instanceof CacheInterface) {
            throw new RuntimeException('Cache unavailable.');
        }
        $c->clean();
    }

    protected function setUp(): void
    {
        parent::setUp();
        Time::setTestNow('2026-11-13 10:00:00');
        $this->cleanCache();
        $routes = service('routes');
        if (! $routes instanceof RouteCollection) {
            throw new RuntimeException('RouteCollection unavailable.');
        }
        require APPPATH . 'Modules/[ModuleName]/Config/Routes.php';
    }

    protected function tearDown(): void
    {
        $this->cleanCache();
        Time::setTestNow();
        Services::reset();
        parent::tearDown();
    }

    private function routePath(string $routeName, int|string ...$args): string
    {
        $path = parse_url(url_to($routeName, ...$args), PHP_URL_PATH);
        if (! is_string($path) || $path === '') {
            throw new RuntimeException('Route URL missing path.');
        }
        $indexPage = config(\Config\App::class)->indexPage;
        return ($indexPage !== '' && str_starts_with($path, '/' . $indexPage . '/'))
            ? substr($path, strlen('/' . $indexPage)) : $path;
    }

    public function testUploadPersistsPrivateFileAndDownloadRouteStreamsItsBytes(): void
    {
        $domainId = model(DomainsModel::class)->insert(['slug' => 'document-domain'], true);
        self::assertIsInt($domainId);
        $recordId = model(DomainModel::class)->insert([
            'domain_id' => $domainId, 'owner_id' => 10, 'value' => '15.00', 'is_active' => 1, 'metadata' => null,
        ], true);
        self::assertIsInt($recordId);
        $contents   = "%PDF-1.4\nprivate-document-fixture\n";
        $filename   = '0123456789abcdef0123456789abcdef.pdf';
        $storageDir = WRITEPATH . 'uploads/domain/10/';
        $storedPath = $storageDir . $filename;
        try {
            /** @var UploadedFile&MockObject $file */
            $file = $this->createMock(UploadedFile::class);
            $file->method('isValid')->willReturn(true);
            $file->method('hasMoved')->willReturn(false);
            $file->method('getMimeType')->willReturn('application/pdf');
            $file->method('getRandomName')->willReturn($filename);
            $file->expects(self::once())->method('move')->with($storageDir, $filename)->willReturnCallback(
                static fn (string $d, string $n): bool => file_put_contents($d . $n, $contents) === strlen($contents)
            );
            $service = service('domainService');
            if (! $service instanceof DomainService) {
                throw new RuntimeException('DomainService unavailable.');
            }
            self::assertSame('uploads/domain/10/' . $filename, $service->processUploadedDocument($file, $domainId, 10));
            $http = $this->withSession(['user_id' => 10])->get($this->routePath('domain.file.download', $domainId));
            $http->assertStatus(200);
            $http->assertHeader('X-Robots-Tag', 'noindex, nofollow');
            ob_start();
            $http->response()->send();
            $streamed = ob_get_clean();
            self::assertSame($contents, $streamed);
            self::assertFileExists($storedPath);
        } finally {
            if (is_file($storedPath) && ! unlink($storedPath)) {
                throw new RuntimeException('Failed cleanup: ' . $storedPath);
            }
        }
    }
}
```

#### Required Module Test Matrix

| Case | Setup & Assertion |
| --- | --- |
| Index HTML & CSP nonce | `GET` `domain.record.index` -> `200`, `<h1>` `'Domain Records'`, `'No domain records found.'`; `ob_start()` + `send()` verifies `Content-Security-Policy` `nonce-` matches `nonce="` in body. |
| Tenant scope | `getAllRecords(10)` excludes `owner_id=99`; `createRecord($entityOwner10, 99)` throws `InvalidArgumentException`. |
| Create PRG | Valid `POST` -> redirect `index` + `assertSessionHas('success')` + `seeInDatabase()`; invalid `POST` -> redirect `new` + `errors` + `seeNumRecords(0, 'domain_records', [])`. |
| CSRF & Auth | Invalid CSRF throws `SecurityException` (no Referer redirect); missing actor -> `401`. |
| Download & throttle | Cross-tenant `Fabricator` (`DomainFabricatorModel`) -> `404`; ID `0` -> `400`; missing -> `404`; 31st hit -> `429` + `X-Robots-Tag: noindex, nofollow`, other tenant -> `404`. |
| `safe_url()` & rollback | `safe_url()` allows `/domain/record` & `https://...`, rejects `//`, `/\`, `"\n"`, `javascript:`, `user@`; mocked `BaseConnection::transBegin() === false` unlinks `$storedPath`. |
| Edit, Update, Delete | Owned `edit` -> `200`, other -> `404`; valid `PUT` -> redirect `index` + DB update; invalid `PUT` -> redirect `edit`; `DELETE` sets `deleted_at = '2026-11-13 10:00:00'`, other tenant -> `404`, and `POST` recreate succeeds under `active_key`. |
