# The Module Page

![A module page's header and Overview](images/module-page.jpg)

Click any module's name to open its full page — a header card of hard facts,
followed by an AI-written README and the real findings from every quality
check.

## The header card

Composer name, version (Composer's own version wins over `module.xml`'s
`setup_version`, since the latter is often stale on a module using
declarative schema), license, homepage, author, required PHP extensions,
and the Magento modules it depends on — all parsed, none guessed.

If the module ships a standalone-runnable `vendor/bin/phpunit`, a badge here
also shows its real `Test/Unit/` results (pass/fail count and code
coverage) — the one fact on this page that comes from actually *running*
the module's own code rather than reading it; see
[Quality & Security Checks](Quality-and-Security-Checks)'s "Real test
execution" section for the sandboxing behind it.

If the AI analysis failed, the reason (a wrong API key, an empty account, no
answer in time) is shown here too.

## The README tab

This is the part the AI writes, and it's built to never invent facts:

- **Overview / Description** — what the module does, in two lengths.
- **Features** — every bullet cites the exact class behind it
  (`source: Vendor\Module\Model\Thing`). A feature the model can't point to
  a real source for gets rejected during validation, not shown.
- **Integrations** — external systems the module talks to (Stripe, Klaviyo,
  a self-hosted LLM, ...).
- **Configuration** — every `system.xml` field, grouped by section → group
  exactly the way they're grouped in the admin panel, so a 90-field module
  doesn't turn into a wall of text.
- **Risks** — HIGH / MEDIUM / LOW severity, written from the actual code
  (an anonymous endpoint with no ownership check, a secret printed to
  stdout by a CLI command, ...). If the facts don't support a risk claim,
  the model says "unknown" instead of guessing — you'll see this verbatim
  for things like enabled status when `config.php` genuinely doesn't say.
- **For PMs** vs **For developers** — the same facts, twice: once in plain
  business language with no class names, once with every class, event, and
  config path a developer would actually need.
- **Plugins** / **Observers** — parsed straight from `di.xml`/`events.xml`,
  shown as structured rows (intercepted type → plugin class, event name →
  observer class), not AI prose describing them.

The line below the description says which model wrote it, with which prompt
version, for which content hash, and when, so you always know whether it's
stale relative to the code.

## Layout and Extension attributes

Two more cards built from the module's own files, shown when there is
something to show: the pages whose layout the module changes and the blocks it
moves or removes, and the fields it adds to Magento's data interfaces through
`extension_attributes.xml`.

## Quality findings

The last card is the real output of PHPStan, PHPMD, phpcs, a PHP-compat
check, a CVE scan, and a hardcoded-secret scanner — see
[Quality & Security Checks](Quality-and-Security-Checks) for what each one
means. This part costs zero LLM tokens; it's the same every time you scan
the same code.

With `REMEDIATION_ENABLED=true` in `.env`, an **Explain** button next to a
finding asks the AI what it means and how to fix it. That is a paid call, so it
is off by default.

## Similar modules and History

**Similar modules** lists other modules that do nearly the same thing, and any
two can be compared side by side. **History** shows what changed between scans:
new or fixed findings, a changed state, a module switched on or off.

## Dependency graph

A link at the top opens a focused view of just this module's dependency
edges — see [Dependency Graph](Dependency-Graph).
