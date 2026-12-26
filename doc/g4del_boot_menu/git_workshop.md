# Git workshop for the G4DEL firmware workspace

![Visual table of contents for Git workshop for the G4DEL firmware workspace](../images/cards/g4del_boot_menu-git_workshop.png)

*Visual summary card generated from this Markdown page; it is a navigation aid, not a board capture.*

This workshop teaches the Git workflow used to maintain the Gooxi G4DEL
coreboot/EDK2 documentation and firmware branches. It is written for a
newcomer who can use a terminal but has not maintained a firmware tree before.
The examples use the repositories in this workspace:

- Coreboot: `/home/uefi/workspace/uefi_coreboot`
  (`https://github.com/mahdi-sahebi/uefi_coreboot.git`)
- EDK2 checkout: `payloads/external/edk2/workspace/mahdi-sahebi`
  (`https://github.com/mahdi-sahebi/uefi_edk2.git`)

The EDK2 directory is a separate Git checkout nested inside the coreboot
workspace. It is intentionally ignored by the surrounding coreboot Git tree.
Run Git commands in the correct directory: `git status` in coreboot does not
show uncommitted changes in the nested EDK2 checkout, and vice versa.

## 1. Install and identify yourself

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
```

Use the identity you want attached to commits. Verify the effective settings
with `git config --list --show-origin`. The official reference is
[git-config](https://git-scm.com/docs/git-config).

## 2. Clone and inspect the repository

```bash
git clone https://github.com/mahdi-sahebi/uefi_coreboot.git
cd uefi_coreboot
git status
git log --oneline --decorate -10
git remote -v
```

`origin` is the remote you cloned from. `upstream` is the conventional name
for the project you track when working in a fork. Add it only when you need
to compare with upstream coreboot:

```bash
git remote add upstream https://review.coreboot.org/coreboot.git
git remote -v
git fetch upstream
```

Coreboot's source mirror and contribution guide are linked from the
[coreboot documentation](https://doc.coreboot.org/). See the official
[git-clone](https://git-scm.com/docs/git-clone) and
[git-remote](https://git-scm.com/docs/git-remote) pages for the complete
option lists.

## 3. Read the tree before changing it

```bash
pwd
git status --short --branch
git branch -vv
git log --oneline --decorate --graph -20
git show --stat HEAD
git diff
git diff --cached
```

- `git status` tells you the branch and whether files are modified, staged, or
  untracked.
- `git diff` shows unstaged edits; `git diff --cached` shows what will enter
  the next commit.
- `git log --oneline --decorate --graph` shows branch labels and merges.
- `git show <commit>` shows a commit and its patch; `git show --stat` shows
  only the file summary.

Never commit build output, downloaded firmware blobs, private keys, or full
SPI dumps. The coreboot build already puts generated files in `build/`; the
G4DEL documentation policy keeps factory blobs and full ROMs out of source
control. See [build and inspection](../build.md) and
[board.fmd and flash layout](../01_uefi_concepts/board_fmd/board_fmd_and_flash_layout.md).

## 4. Create a working branch

```bash
git switch -c docs/g4del-comprehensive
git branch --show-current
```

`git switch -c` creates a branch at the current commit and checks it out.
Keep one topic per branch, and do not edit a remote branch directly on the
server. Use `git switch <branch>` to return to an existing local branch and
`git branch -a` to list local and remote-tracking branches. The official
manual is [git-switch](https://git-scm.com/docs/git-switch).

If you start from a known remote branch:

```bash
git fetch origin
git switch -c docs/g4del-comprehensive origin/refactor/doc
```

This creates a local branch tracking `origin/refactor/doc` at the fetched
commit. Check it with `git branch -vv`.

## 5. Make and review a change

```bash
nano doc/g4del_boot_menu/git_workshop.md
git status --short
git diff -- doc/g4del_boot_menu/git_workshop.md
git add doc/g4del_boot_menu/git_workshop.md
git diff --cached --check
git diff --cached --stat
```

`git add` stages the exact content that will be committed. Use `git add -p`
for selective staging, and `git restore <file>` to discard an unwanted
unstaged edit. `git diff --cached --check` catches trailing whitespace and
conflict markers before a commit. See
[git-add](https://git-scm.com/docs/git-add) and
[git-restore](https://git-scm.com/docs/git-restore).

## 6. Write a clear commit

The repository uses a topic-prefixed subject style. The recommended form is:

```text
docs: add Git workshop for G4DEL contributors
```

Examples from this documentation branch include `docs: add G4DEL flash
descriptor guide and region map`. Firmware commits often use tags such as
`[FIX]`, `[UPDATE]`, or `[DOC]`; follow the convention of the branch you are
changing and keep the subject under about 72 characters. Put the reason, the
evidence, and the verification boundary in the body:

```bash
git commit -m "docs: add Git workshop for G4DEL contributors" \
  -m "Explain clone, branch, review, commit, and evidence rules for newcomers.
Include links to the official Git manual and the repository documentation."
```

Every commit should answer: what changed, why it changed, how it was checked,
and what remains unverified. Do not claim hardware validation from a compile
or a Markdown edit. See the general
[development conventions](../development_conventions.md) for more detail.
Use [git-commit](https://git-scm.com/docs/git-commit) for amend and message
options; avoid amending commits that have already been shared.

## 7. Inspect and undo safely

```bash
git log -p -1                    # show the last change
git show HEAD:doc/g4del_boot_menu/git_workshop.md
git restore --staged <file>      # unstage, keep working copy
git restore <file>               # discard unstaged working edit
git revert <commit>              # new commit that reverses an old commit
git cherry-pick <commit>         # copy a commit onto the current branch
```

Use `git revert` for published history. `git reset --hard` destroys local
edits and is not a normal workflow tool. `git rebase -i` rewrites history;
use it only on a private branch before pushing. See
[git-revert](https://git-scm.com/docs/git-revert),
[git-cherry-pick](https://git-scm.com/docs/git-cherry-pick), and
[git-rebase](https://git-scm.com/docs/git-rebase).

## 8. Work with the nested EDK2 checkout

```bash
cd payloads/external/edk2/workspace/mahdi-sahebi
git status --short --branch
git log --oneline --decorate -10
git remote -v
cd /home/uefi/workspace/uefi_coreboot
git status --short --branch
```

Typical EDK2 branches in this bring-up are `feature/boot-menu` and release
branches copied from Dasharo. Before a firmware build, record the exact EDK2
commit (`git rev-parse HEAD`) because coreboot's defconfig can point at a
branch name rather than an immutable revision. A branch name can move; a
build artifact is reproducible only when both the coreboot and EDK2 commits
are recorded.

## 9. Fetch, compare, and push

```bash
git fetch origin
git log --oneline --decorate --left-right --graph \
  HEAD...origin/feature/boot-menu
git push -u origin docs/g4del-comprehensive
git status --short --branch
```

`git fetch` downloads new commits without changing your working tree.
`git pull --ff-only` updates a clean branch only when the remote can be
fast-forwarded; it refuses to invent a merge silently. The first push of a
new branch uses `-u` to configure upstream tracking. Subsequent pushes use
`git push`. See [git-fetch](https://git-scm.com/docs/git-fetch),
[git-push](https://git-scm.com/docs/git-push), and
[git-pull](https://git-scm.com/docs/git-pull).

If a remote has advanced, integrate it deliberately:

```bash
git fetch origin
git log --oneline HEAD..origin/feature/boot-menu
git merge --ff-only origin/feature/boot-menu
```

Use a pull request for review when the GitHub remote supports it. Keep
generated artifacts, flash images, credentials, and unrelated firmware
changes out of documentation branches. The GitHub documentation for
[pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
and [about branches](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches)
is a useful reference.

## Command quick reference

| Goal | Command | Boundary or note |
| --- | --- | --- |
| Confirm branch and working tree | `git status --short --branch` | Do not commit build artifacts or ROM dumps |
| Review the G4DEL range | `git log --oneline origin/gooxie-g4del..HEAD` | Resolve the baseline and HEAD explicitly when recording evidence |
| Check a patch for whitespace errors | `git diff --check` | Run before staging or committing |
| Stage only intended documentation | `git add doc/path/to/page.md` | Stage individual paths instead of assuming everything is intended |
| Commit a documentation change | `git commit -m "docs: concise change summary"` | State what changed and the evidence boundary |
| Synchronize with the remote | `git fetch origin` followed by the chosen rebase or merge | Never rewrite pushed shared history with force-push |
| Inspect the nested EDK2 checkout | `git -C payloads/external/edk2/workspace/mahdi-sahebi status` | EDK2 changes belong in that repository, not this one |

## 10. Practice exercises

1. Create a branch named `practice/git-workshop-<yourname>` from the current
   HEAD, add a one-paragraph note to a temporary file, inspect it with
   `git diff`, stage it, and make one commit.
2. Run `git log --stat -1` and explain which files changed.
3. Restore an uncommitted change with `git restore` and confirm `git status`
   is clean.
4. Compare the G4DEL branch with the Dasharo baseline:

   ```bash
   git log --oneline origin/gooxie-g4del..HEAD | less
   git diff --stat origin/gooxie-g4del..HEAD -- doc/
   ```

5. Make a commit that names the exact source file and evidence path it
   documents, then verify the final status with:

   ```bash
   git status --short --branch
   git log --oneline -5
   ```

## Related pages

- [Documentation index](../README.md)
- [Development conventions](../development_conventions.md)
- [Build and inspection](../build.md)
- [Git reference](https://git-scm.com/docs)
- [GitHub flow guide](https://docs.github.com/en/get-started/using-github/github-flow)
