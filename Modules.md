# Modules

![Modules list](images/modules.jpg)

The module list is the home screen — every module MageWiki-AI has ever
scanned, across every store you've pointed it at, in one table.

## Reading a row

- **Enabled** — whether the module is actually turned on in this store's
  `app/etc/config.php`. "Unknown" specifically means the module was found on
  disk but isn't listed in `config.php` at all (common for a module that was
  installed but never `bin/magento module:enable`d, or Magento's own
  internal test scaffolding bundled with core).
- **State** — where the module is in the scan pipeline:
  `pending → scanning → analyzing → embedding → up_to_date`, or `failed` /
  `paused_budget` if something went wrong or the monthly LLM budget ran out
  mid-scan. A failed module says why on its own page, and is tried again at
  night, up to three times in a row.
- **README** / **Tests** — whether the module ships its own human-written
  readme file / a `Test/` directory, parsed from disk — not related to the
  AI-generated documentation (see [The Module Page](The-Module-Page)).
- **Quality** — a row of colored badges, one per check that found something
  (secrets, CVEs, PHPStan errors, outdated dependencies, ...). "clean" means
  every check ran and found nothing; "PHP checks waiting" means some PHP tools
  have no result for this module yet, and the next scan runs them. See
  [Quality & Security Checks](Quality-and-Security-Checks) for what each
  badge means.
- **Tags** — assigned from a fixed vocabulary (`payments`, `checkout`,
  `security`, ...), either because a deterministic signal matched (a
  dependency on `Magento_Payment` implies `payments`) or because the AI
  judged it from the module's actual behavior.

Click a row to expand it in place and see its top quality findings without
leaving the list, or click the module's name to open its full
[module page](The-Module-Page).

## Filtering

- The search box matches on module name or Composer package name.
- **Source** distinguishes where a module physically lives:
  `app_code` (your own store's custom code), `vendor` (installed via
  Composer), or `standalone` (an in-house module scanned on its own, outside
  a full store checkout).
- **Enabled status** has three states, not two — "Unknown" is its own
  filter, specifically useful for finding modules that exist on disk but
  were never registered in `config.php` (Magento's own internal
  `*TestModule*` scaffolding is the most common real-world case).

## Paging through a large fleet

The list is paginated (25/50/100/200 rows at a time, selectable at the
bottom) rather than rendering every matched module at once — useful once
you're scanning a real fleet with hundreds of modules. Export CSV below
still covers the full filtered set, not just the page you're looking at.

## Jumping in from a number

Every KPI tile on the [Stats](Stats) page is a link — click "Outdated
dependencies" and you land here already filtered to exactly the modules
behind that count, instead of having to re-derive the filter by hand.

## Exporting

**Export CSV** downloads the currently filtered/sorted view, not the whole
fleet — useful for a one-off report without scripting against the API.
