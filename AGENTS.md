# Instructions for AI agents

## Commands

Use the scripts in `package.json`. The repository uses Yarn 4 (`corepack enable`) and VitePress.

* Build: `yarn build` (runs `yarn gen-repl`, then `vitepress build`; passes). Preview with `yarn docs:dev`.
* There are no tests; the link check runs in CI (`check-docs-links.yml`) after the docs are built.
* `bridge.py` is the Python wrapper that the page's live examples run in Pyodide. It is a copy of `pyodide_bridge.py` in `source-academy/torch`: change it there first, and copy it here, so the two do not drift.
* The PyTorch version that links point to is `PYTORCH_VERSION` in `PytorchLink.vue`.
* Pages use small syntax plugins (`[[torch.Tensor.shape]]`, `[shape]({torch.Tensor.shape})`); see the README.

## Comments

* Write no comment by default. Add one only to say why: a constraint, a non-obvious decision, a workaround, an invariant, or a trap.
* Never say what the code already says. Never tell history: no issue or pull request numbers (a TODO is the exception, below), review findings, "used to" or "previously". That belongs in the commit message and the pull request.
* No commented-out code. Delete it; git remembers.
* A TODO links an issue: `TODO(#123): ...`. This is the one place for an issue number in a comment, because the link is what keeps the TODO from rotting.
* When you change or delete code, fix or delete the comments about it.
* Generated, never hand-edited: `.vitepress/repl-cache.json` (written by `yarn gen-repl`) and `.vitepress/dist` (build output); `bridge.py` is vendored from `torch` (see above)
* To clean up existing comments, follow the guide <https://docs.sourceacademy.org/developer/comment-cleanup> (source: `app/developer/comment-cleanup.md` in the `docs` repository).
