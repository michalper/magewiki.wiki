# Dependency Graph

![Magento_Catalog's dependency graph](images/dependency-graph.jpg)

Open from the link at the top of any [module page](The-Module-Page) — a
focused view of that one module's real relationships, not a tangle of the
whole fleet at once.

## Reading it

The scanned module sits in the center, pinned in place while every other
node settles into a non-overlapping position around it (a force-directed
layout — nodes repel each other and edges pull connected ones together, so
labels never collide no matter how many are on screen). Each connected node
is either another module or an external class, color-coded by the kind of
relationship:

- **depends on** (blue) — a real `module.xml` sequence/dependency.
- **overrides** (purple) — a `di.xml` `<preference>`.
- **plugins** (orange) — a `di.xml` `<plugin>` intercepting a class that
  belongs to the other node.

## Going deeper

**Depth** (top right) controls how many hops out from the center module the
graph expands — 1 shows only direct relationships, 2 and 3 pull in the
dependencies of those dependencies, and so on. This is the main way to walk
a dependency chain several levels deep; clicking any module node still jumps
straight into *that* module's own graph (reset to depth 1) if you'd rather
re-center on it instead.

## When there are too many to draw

A module with dozens of relationships, at any depth (a core module like
`Magento_Catalog` or `Magento_Backend` is a real example), hits a size cap
on the whole graph rather than rendering an unusably large one. When that
happens, the page says so directly (e.g. "hit the size limit for one
graph") and shows the live node count next to the graph — if depth 2 and
depth 3 show the exact same count, that's how you know depth 3 didn't
actually reveal anything new; the cap was already reached at depth 2.

The graph can also end up wider or taller than its own box once there are
enough nodes — scroll or drag inside it to see the rest (the page opens
already centered on the module you're looking at).
