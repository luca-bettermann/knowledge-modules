# Mounting

A mount is a normal clone of a module, in a folder directly inside the root. The root ignores the folder, so each repository keeps its own history. The [README](README.md#mount-modules) has the manifest and the two commands. They need Git and [vcs2l](https://github.com/ros-infrastructure/vcs2l); this page was checked with vcs2l 1.1.7.

## Add a module

1. In one commit in the root: add the entry to `modules.repos`, add the folder to `.gitignore` (`group-wiki/`), and link its `index.md` from the root's `index.md`.
2. Run the two commands.
3. Run `git status` in the root: it is clean.

If `git status` lists the folder as untracked, its ignore line is missing. Add it before the next commit: `git add -A`, and any automatic backup that uses it, would otherwise record the mount in the root as an embedded repository.

## What the two commands do

- `vcs import --skip-existing` clones each listed module that is missing and fetches the ones that exist. It does not move their branches.
- `vcs custom … merge --ff-only` moves every repository to what its remote branch had at the last fetch. The root is a repository itself, so `--nested` is needed: without it, vcs2l stops at the root, leaves the mounts behind and still exits 0. It covers every repository below the root, also one that is not in the manifest. Only the first command fetches, and only the mounts, so update the root itself before both (`git -C <root> pull --ff-only`): a module newly added to its manifest is otherwise mounted one run late.

Running them again changes nothing when nothing is new.

## Keep a mount clean

A mount stays on the branch in the manifest, with no edits in it. A change to a module is made in a separate clone or worktree: see [Promotion](promotion.md).

If a mount has commits of its own and its remote has moved on, the second command names it, reports `Not possible to fast-forward` and exits 1; the other mounts still update. Keep the commits on a branch, then return the mount to its remote (`<branch>` is the one in the manifest):

```sh
git -C <root>/<module> branch <name>
git -C <root>/<module> reset --keep origin/<branch>
```

`--keep` refuses when it would overwrite an uncommitted edit.

## Two traps

**A different URL is skipped.** When a folder already holds a clone of another URL, `vcs import --skip-existing` prints `Skipped existing repository with different URL`, does not fetch it and exits 0. This happens when a module moves to another address and only the manifest changes. Compare each mount with the manifest:

```sh
vcs custom <root> --nested --git --args remote get-url origin
```

If the module moved, set the new address and run the two commands again:

```sh
git -C <root>/<module> remote set-url origin <url>
```

**Nothing is removed.** A module dropped from `modules.repos` stays on disk, and the second command still tries to update it. Remove it by hand.

## Remove a module

1. Check that nothing in the mount exists only there. The first command finds edits and ignored files, the second unpublished commits (stashed and detached ones too); both print nothing. The third lists only the mount itself, no other worktree. Move anything they show to safety first.

   ```sh
   git -C <root>/<module> status --porcelain --ignored --untracked-files=all
   git -C <root>/<module> log --oneline --all --reflog --not --remotes
   git -C <root>/<module> worktree list
   ```

2. Replace or delete the links to it in your own pages.
3. Delete the folder.
4. In one commit in the root: delete its entry in `modules.repos`, its line in `.gitignore` and its link in `index.md`.

Deleting the folder before the ignore line keeps it from showing up as untracked in between.
