---
name: project-shell-pitfalls
description: "Shell traps met on this macOS/zsh setup (2026-10-27): no `timeout`, zsh keeps a space-separated variable as one word, quoted heredocs keep backslash escapes, parallel Bash calls share one cwd"
metadata:
  type: project
---

Four traps that each cost a retry on October 27, 2026, in `/Users/brock/dev/politiboop`:

- **macOS has no `timeout`.** A `fetch-article.js` run wrapped in it fails before Chrome starts and `--save` writes nothing, silently. Run it bare; it has its own timeout.
- **zsh does not word-split an unquoted variable.** `F="a.json b.json"; git add $F` passes one pathspec and fails. Write the paths out, use an array, or `${=F}`.
- **A single-quoted heredoc keeps backslash escapes.** A compile script written inside `<<'EOF'` turned every `\\u2019` into a literal escape in six wiki pages. Type the character itself, or use an unquoted heredoc when the script needs no `$` variables protected.
- **Parallel Bash calls share one shell.** A `cd` in one call moved another into a different repo, where a `printf >> .gitignore` landed in the wrong repository (reverted before commit). Use `git -C` and absolute paths and no `cd` whenever calls may run at the same time (see [[feedback-parallel-bash-shared-cwd]]).

**How to apply:** before a batch of edits or commits, write a `.cjs` or `.sh` file with absolute paths and run it; never chain `cd` across parallel calls; never build a pathspec list in one variable.
