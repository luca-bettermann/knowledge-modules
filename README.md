# knowledge-modules

Knowledge as modules: Markdown wikis that people read and agents maintain, each in its own Git repository, mounted together into one personal root.

The idea starts from Andrej Karpathy's [LLM wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f): instead of retrieving from raw documents on every question, an agent keeps a wiki of pages up to date, one page per concept, linked and revised as understanding grows. That works well for one person. It breaks down once knowledge is shared: a team's pages need review and publication, your own notes stay private, and one repository has one set of readers.

A module is such a wiki with one audience, one owner and one way of publishing. Wherever those differ, the knowledge is a separate module; within one audience, it is a folder. Each module's history then holds only its own changes.

This repository defines the format, and it is itself the first module you mount. It owns what a module is and how modules are mounted, changed and started; it links to Karpathy's gist for the idea. How a good page is written is not part of the format.

## What a module is

- A Git repository of Markdown pages that depends on nothing outside itself.
- An `AGENTS.md` at its root that opens with the card:

  ```markdown
  - **Audience:** the members of a research group
  - **Owner:** the group's knowledge maintainer (approves changes)
  - **Contribution:** merge requests to `main`
  - **Publication:** a static site built from `main`
  ```

  Every rule for the module (voice, page names, frontmatter, checks) is in that file or linked from it.
- An `index.md` at its root, from which every page can be reached.
- Self-contained: a link resolves inside the module or goes to an external URL. Only a root also links into the modules it mounts.
- A change enters only through the flow its card names, once its owner accepts it.

Everything else is the module's own choice: [what a module is](module.md) has the details.

## Mount modules

A personal root is a module that mounts others as folders. It lists them in `modules.repos` (a [vcs2l](https://github.com/ros-infrastructure/vcs2l) manifest):

```json
{"repositories": {
  "knowledge-modules": {"type": "git", "url": "https://github.com/luca-bettermann/knowledge-modules.git", "version": "main"},
  "group-wiki": {"type": "git", "url": "https://git.example.org/group/wiki.git", "version": "main"}
}}
```

Mount or update all of them, from anywhere. Update the root itself first (`git -C <root> pull --ff-only`), so that a module newly added to its manifest is mounted in the same run:

```sh
vcs import --skip-existing --input <root>/modules.repos <root>
vcs custom <root> --nested --git --args merge --ff-only
```

Add each mounted folder to the root's `.gitignore` in the same commit as its manifest entry, so it is never committed to the root; `git status` shows it as untracked if the line is missing. Details, including removing a module: [mounting](mounting.md).

Links go one way: your pages link into a module, never the reverse. To move something of yours into a module, propose it through that module's flow; once merged, replace your passage with a link ([promotion](promotion.md)).

## Start a module

[new-module.md](new-module.md): a repository, the card, a first `index.md`.

## Indexes

Every folder with pages has an `index.md`: its landing page, written for that folder. There is no generator; the agent and the author keep each index current, as in Karpathy's original.

## Licence

MIT.
