# Contributing to Pelle Nyberg / Corax CoLAB

First off, thank you for considering contributing to this profile repository!

## Where to Start

If you spot a broken link, outdated workflow, typo, or have an improvement suggestion, please open an issue before making larger changes.

## Fork and Create a Branch

1. Fork this repository and clone your fork locally.
2. Create a descriptive branch from `main` (for example, `fix/readme-badge` or `docs/update-contributing`).

## Make Your Changes and Verify

- Keep changes focused and preserve the existing automated section markers (such as `<!--START_SECTION:waka-->`, `<!--START_SECTION:activity-->`, and `<!-- BLOG-POST-LIST:START -->`).
- Ensure all Markdown files pass `markdownlint-cli2 "**/*.md"` without warnings or errors.
- Verify any updated links, badges, or workflow files work as expected.

## Open a Pull Request

1. Ensure your branch is up to date with `origin/main`.
2. Push your branch to your fork and open a Pull Request targeting `main`.
3. Fill out the Pull Request template clearly so the change is easy to review.

## Merging a Pull Request (Maintainers)

A Pull Request can be merged into `main` once:

- All required CI checks (including `Markdown Lint`) pass.
- There are no unresolved review comments or merge conflicts.
- The branch is up to date with `main`.
