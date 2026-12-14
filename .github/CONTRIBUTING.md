# Contributing to the htcom-code fork of libxlsxwriter

This repository is a fork of
[jmcnamara/libxlsxwriter](https://github.com/jmcnamara/libxlsxwriter). It
carries changes that upstream has not taken, or may never take, mostly
performance and memory work for large worksheets. The root `CONTRIBUTING.md`
is upstream's guide. This file covers the fork.

## Issue first

Open an issue in this repository before the pull request, with the bug or
feature template. The issue says what and why. The pull request says how.
Small fixes of typos, formatting or comments may skip the issue.

## Upstream decision

Every change issue records whether it is also proposed upstream. Decide it on
the issue and tick its "Upstream decision" task when it is settled:

- **Propose upstream.** Upstream accepts pull requests only after the
  maintainer agrees on an issue. So the proposal is an issue or a comment on
  `jmcnamara/libxlsxwriter` first, and the change lands in the fork in the
  meantime. Link the upstream issue from the fork issue.
- **Fork only.** The change stays in this repository.

Upstream proposals use synthetic reproductions only. Never post private files,
data or names.

## Getting started

```bash
git clone git@github.com:htcom-code/libxlsxwriter.git
cd libxlsxwriter
git remote add upstream https://github.com/jmcnamara/libxlsxwriter.git
make
```

Functional tests need Python with `pytest`.

## Branch naming

`<type>/<issue>-<short-description>`: lowercase and hyphen-separated. Types:
`feat`, `fix`, `hotfix`, `refactor`, `chore`, `docs`, `test`, `perf`, `style`,
`ci`.

```
perf/2-merge-heavy-writes
chore/1-contribution-docs
```

## Commit messages

[Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body: why the change is needed, wrapped at ~72 columns>

Tags: #tag #tag
```

- Subject: imperative mood, lowercase after the colon, no trailing period,
  about 50 characters.
- One logical change per commit. A patch series keeps one commit per patch.
- Code, comments, commit messages and pull requests are in English.

## Before you push

```bash
make                    # no warnings under -ansi -pedantic -Wall -Wextra
make test_unit
make test_functional    # or: make fast_functional
```

- Follow upstream's code style (K&R, 4 spaces, `make indent` with gindent
  2.2.10), so that changes can be offered upstream as they are.
- For performance or memory work, compare the unzipped XML with `main`
  (excluding `docProps/core.xml`), and give the program and numbers in the pull
  request.
- Code that uses platform-specific I/O (such as `fopencookie` or `funopen`)
  needs a fallback that builds on Windows/MSVC.

## Pull requests

1. Branch off the latest `main`.
2. Push and open a pull request against `main` in this repository, not
   upstream, filling in the template. Link the issue with `Closes #N` (or
   `Refs #N` when more pull requests follow).
3. CI must be green.
4. A maintainer merges with **Rebase and merge**, so each commit stays in the
   history.

## Syncing with upstream

Upstream changes come in through a pull request that merges `upstream/main`
into a branch off `main`. Conflicts are resolved in that pull request, and it
is merged with a merge commit (not rebased), so upstream's commits keep their
hashes.
