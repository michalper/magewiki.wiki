# Repos

![Two repo cards](images/repos.png)

Once you've scanned more than one store, this page aggregates health
per-repo instead of per-module — useful for an agency or an in-house team
running several storefronts off similar codebases.

## Repo cards

Each scanned repo root gets its own card: how many of its modules are
enabled, how many have a README, how many have tests, when it was last
scanned, and the same quality-finding badges you'd see on a single module,
summed across the whole repo.

**Download SBOM** exports a standard CycloneDX 1.5 JSON document for that
repo — one component per module, with its composer name, resolved version,
license, and a `pkg:composer/...` purl — built entirely from data already
in the database, no new scan. Feed it into Dependency-Track or any other
SBOM-consuming tool for a standard software-bill-of-materials view of
what's actually installed.

## Shared across stores

A module installed under more than one repo — a shared in-house module, or
simply the same third-party package repeated across your fleet — gets
listed here once, with every store it appears in and the version installed
in each. A **drift** badge means the same module isn't at the same version
everywhere, which directly answers "did we forget to roll out that update
to all our stores?" without you cross-referencing module lists by hand.

Version comparison is based on the file content hash, not a version string
alone — two installs that are byte-for-byte identical are recognized as the
same version even if neither module declares one explicitly.
