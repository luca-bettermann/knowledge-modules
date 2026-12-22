# What a module is

The [README](README.md#what-a-module-is) lists what every module has. This page says where one module ends, what the card holds, and what the format leaves open.

## One module or two

A module has one audience, one owner and one way of publishing. Split where one of the three differs, never for a topic:

| Case | Result |
| --- | --- |
| A research group's pages on two subjects, same readers, same maintainer | one module, two folders |
| Your private notes and the group's wiki | two modules: other readers |
| Group pages that anyone may read, and group pages that stay internal | two modules: published differently |
| Files kept outside the pages only because they are large | not a module: they are references of the module that uses them |

## The card

`AGENTS.md` opens with the card, straight below its title. Each line is short; where a page of the module holds the full rule, the line links to it.

| Field | Answers |
| --- | --- |
| Audience | Who reads it, and so what a page may assume and what must stay out. |
| Owner | Who accepts a change. |
| Contribution | The one way a change enters. |
| Publication | Where readers find it: a site, the repository itself, or private. |

An agent reads the `AGENTS.md` of a module before it reads or writes anything there.

## Entry and reach

`index.md` at the root is the entry point, and every folder with pages has its own. A page is reached through that folder tree: an index need not list every page in its folder, so a site that lists them automatically needs no second list.

## Self-contained

A module works when it is cloned alone. No page, rule or check depends on where the module is mounted, or on a file outside it. A check that runs on a fresh clone of the module finds a link that leaves it. The one exception is a root: its links into the mounts in its `modules.repos` resolve once those are mounted, so they are checked then.

## What the module decides

The format says nothing on these; the module's `AGENTS.md` does, or links to the page that does:

- voice and writing rules
- folders and page names
- frontmatter and tags
- link syntax
- where references and attachments sit
- templates, diagrams, and checks before a change

## The root module

A root is a module that mounts others. It has everything above, and also `modules.repos` and one `.gitignore` line per mount: see [Mounting](mounting.md). Usually it is one person's private notes.
