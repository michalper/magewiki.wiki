# Quality & Security Checks

![Quality findings on a module page](images/quality-findings.jpg)

Every check on this page runs from parsed facts and real tools — no LLM call,
no cost, and the same result every time you scan the same code. Findings
show up as colored badges on the [Modules](Modules) list, a full table on
[The Module Page](The-Module-Page), and fleet-wide totals on
[Stats](Stats).

## Severity

- **blocking** — hardcoded secrets, known CVEs, and Magento-upgrade
  blockers. Treat these as must-fix.
- **warning** — everything else from the PHP static-analysis toolchain,
  composer packaging issues, deprecated-API usage, abandoned dependencies.
- **info** — outdated dependencies with no known vulnerability; worth
  tracking, not urgent.

## What each check actually does

- **Hardcoded secrets** — a pattern scan over every PHP and `.phtml` file
  for an API key, password, or token written directly into source instead
  of a secure config.
- **Known vulnerabilities (CVEs)** — the module's own `composer.json`
  dependencies checked against public security-advisory data. For Magento's
  own core packages (which don't exist on public Packagist — only on the
  private, auth-gated `repo.magento.com`), version data instead comes from
  Magento's public GitHub release tags.
- **Deprecated usages** — code calling something Magento has marked
  `@deprecated` for removal in a future release. Works today; will break an
  upgrade later.
- **Abandoned / outdated dependencies** — a library the maintainer has
  officially stopped supporting (abandoned) vs. one with a newer version
  simply available (outdated). Abandoned means no future fixes will ever
  come, even for a newly-discovered vulnerability.
- **Composer issues** — problems with the module's own packaging metadata.
- **License risk** — the module's composer.json declares a strong-copyleft
  license (GPL/AGPL/SSPL). A missing license is already caught by "Composer
  issues" above; this is the complementary signal — a license that *is*
  declared, but carries real redistribution obligations worth reviewing
  before bundling it into a commercial store. LGPL is deliberately not
  flagged — it's widely treated as lower-risk.
- **PHPStan / PHPMD / phpcs / PHP-compat / PhpMetrics** — a dedicated PHP
  sidecar runs the real PHP toolchain against the module's actual code. It
  picks the PHP version (`8.3`/`8.4`/`8.5`) that matches the module's own
  `composer.json` constraint, respects the module's own `phpcs.xml.dist`
  ruleset if it has one instead of forcing a generic one, and excludes test
  code from the noise by default. PhpMetrics adds the one check in this
  group that isn't a simple lint rule: continuous complexity/maintainability/
  coupling metrics, surfaced as findings only where PhpMetrics' own built-in
  risk rules fire (e.g. "too complex method," "probably bugged," "god
  object") — not as arbitrary thresholds on the raw numbers.
- **Magento upgrade blockers** — a module whose PHP version requirement or
  `magento/*` package constraint can't be satisfied by the latest Magento
  release. This is the one check that directly answers "can we upgrade?"

## Real test execution

Unlike every check above, this one actually **runs** the module's own code
rather than only reading it: when a module ships a standalone-runnable
`vendor/bin/phpunit` and its own `phpunit.xml`/`phpunit.xml.dist`, the
`php-analyzer` sidecar executes its real `Test/Unit/` suite and reports real
pass/fail counts plus a real code-coverage percentage (shown on
[The Module Page](The-Module-Page), filterable via the "PHPUnit test
failures" tile on [Stats](Stats)). A module relying only on a containing
store's own test harness (common for `vendor/magento/module-*` packages)
doesn't get this check — not a bug, the same kind of scope limit
integration/API-level tests already have.

Because this is the one place MageWiki-AI executes third-party code, it's
sandboxed in layers: the sidecar's whole container has no network route out
at all, every shell/process-spawning PHP function is disabled for the test
run specifically, and a wall-clock timeout kills a hung test outright. A test
that itself depends on real network access (e.g. a DNS-based security check)
will genuinely fail under this sandbox — a known, accepted tradeoff of
running arbitrary third-party test code safely, not a false positive to
chase down.

## Cross-module conflicts

Every check above looks at one module at a time. These five look across
the whole scanned fleet for two modules that silently fight over the same
thing — each conflict shows up as a finding on *both* modules involved,
since either one could be the one someone looks at first:

- **Plugin conflicts** — two modules each hooking the same class/method
  with an `around` plugin (execution order between two `around`s on the
  same hook isn't guaranteed by Magento), or colliding on the exact same
  `sortOrder`.
- **Composer version conflicts** — two modules requiring incompatible
  version ranges of the same package. `composer install` can only resolve
  one version for the entire store, so this is a real installer failure
  waiting to happen, not just a style concern.
- **webapi.xml route conflicts** — two modules declaring the exact same
  REST route (same URL and HTTP method). Magento merges every module's
  routes into one table at compile time; an exact duplicate means one
  module's service silently wins over the other depending on compile
  order.
- **db_schema.xml column conflicts** — two modules declaring the same
  database column (same table, same column name) with a different type or
  a different nullable setting. Magento's declarative schema merges every
  module's db_schema.xml by table/column name in module-sequence order, so
  one module's definition silently wins and the other module's own
  assumption about that column can be wrong at runtime.
- **Circular module dependencies** — module A sequenced after B, after C,
  after A in `module.xml`. Unlike the other four, this one is a guaranteed
  break rather than an ambiguous-but-working merge: Magento's own
  `setup:upgrade` explicitly detects a circular sequence and fails outright,
  so the store can't be installed or upgraded until it's broken.

## A note on count inflation

A large, actively-maintained module will legitimately show hundreds of
PHPStan findings the first time it's scanned without a real
`vendor/magento/framework` install behind it — most Magento core classes
simply don't resolve without one. MageWiki-AI's sidecar ships a stub of the
common base classes and (when the scanned store has one) uses the store's
own real autoloader, but a standalone module scanned outside any store will
always show more noise than the same module scanned as part of a full
checkout. If a count looks implausibly high for a module you know is clean,
that's usually why.
