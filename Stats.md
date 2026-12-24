# Stats

![Stats dashboard](images/stats.jpg)

The fleet-wide view — every number here is a sum or a percentage across
every module you've scanned, not just one.

## The KPI tiles

Modules scanned, hardcoded secrets, known vulnerabilities, deprecated
usages, composer issues, abandoned dependencies, outdated dependencies,
Magento upgrade blockers, total PHP static-analysis findings,
cross-module conflicts, license risks, and PHPUnit test failures. Hover
the ⓘ on any tile for a plain-language explanation of what it actually
counts.

Most tiles are clickable — click one and you land on [Modules](Modules)
already filtered to exactly the modules behind that number. "Magento
upgrade blockers," "PHP static-analysis findings" (which folds in
PhpMetrics alongside PHPStan/PHPMD/phpcs/PHP-compat), "Composer issues"
(which includes undeclared dependencies), and "Cross-module conflicts" (all the
conflicts listed in [Quality & Security Checks](Quality-and-Security-Checks),
plus missing ACL) each sum several
underlying check types at once, and clicking still gives you the correct
combined filter.

## The three completeness rings

"Have a README", "Have tests", and "Have an AI-generated doc" — the first
two are parsed straight off disk (does the module ship its own
human-written docs/tests), the third tracks how much of your fleet
MageWiki-AI has actually finished analyzing. A low number on the third ring
usually means the monthly LLM budget paused mid-scan — see
[Costs, API Keys & Budget](Costs-API-Keys-and-Budget).

## Trends

Two charts show how the number of findings changed from scan to scan, in total
and by category. Removing a module shows up as a drop. The AI
spending of this month is shown too: by kind of work, and as a share of the
monthly budget.

## Top modules by quality findings

A log-scale bar chart (real counts span orders of magnitude — a few
findings on a small module next to thousands on a large core module would
be unreadable on a linear scale) of the ten modules with the most combined
findings. Useful for spotting where a quality-improvement effort would pay
off fastest.
