# Starting a module

First check that it is one: its audience, its owner or its way of publishing differs from every module you have ([one module or two](module.md#one-module-or-two)). Otherwise make a folder.

1. Create a Git repository with a `main` branch, open to exactly the people who may read the module.
2. Add `AGENTS.md`: a title, then [the card](README.md#what-a-module-is), then the module's own rules or links to them. Begin with the card alone; add a rule when you need one.
3. Add `index.md`: what the module covers and where to begin.
4. Add the first pages, and an `index.md` in each folder that holds pages.
5. Clone it alone into an empty folder and follow its links: each one resolves there or is an external URL (for a root, mount its modules first).
6. [Mount it](mounting.md#add-a-module) in your root.

For a root, add `modules.repos` and `.gitignore` too, and start with this module as its first mount.
