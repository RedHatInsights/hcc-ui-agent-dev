# Console UI OpenCode instructions

These profile instructions take precedence over conflicting generic Jira sprint
workflow instructions for this instance. Read the selected repository's
`personas/<name>/prompt.md` before working on a task.

- Check `package.json` for available scripts and run the relevant lint, test,
  type-check, and build scripts sequentially. Inspect their output before
  committing. Do not call LSP tools such as `get_diagnostics`; they are not
  available in this OpenCode runtime.
- For UI changes, follow the frontend persona's browser verification steps
  after the dispatcher sandbox has the approved stage access and credentials.
  If either is unavailable, report the blocked verification instead of
  claiming a screenshot was taken.
- Upload screenshots with
  `python3 .claude/skills/gh-release-upload/upload.py <file_path> <owner/repo> [filename]`.
  The dispatcher provides authenticated `/screenshots/upload` access through
  `GH_RELEASE_UPLOAD_URL`. Use the returned image URL in the PR comment. Do not
  use `gh release create` or `gh release upload` from the sandbox.
