# Dependency Graph

![Ordo_Automation's dependency graph](images/dependency-graph.jpg)

Open from the link at the top of any [module page](The-Module-Page) — a
focused view of that one module's real relationships, not a tangle of the
whole fleet at once.

## Reading it

The scanned module sits in the center. Each connected node is either
another module or an external class, color-coded by the kind of
relationship:

- **depends on** (blue) — a real `module.xml` sequence/dependency.
- **overrides** (purple) — a `di.xml` `<preference>`.
- **plugins** (orange) — a `di.xml` `<plugin>` intercepting a class that
  belongs to the other node.

Click any module node to jump straight into its own dependency graph — a
quick way to walk a dependency chain several levels deep without going back
to the module list each time.

## When there are too many to draw

A module with dozens of dependents (a core module like `Magento_Backend` is
a real example) would turn the circular layout into an unreadable mess past
a point. Past that limit, the extra dependencies still appear — just as a
plain, clickable list below the graph instead of being crammed onto it.
