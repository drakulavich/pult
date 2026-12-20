# CLAUDE.md

Every line below traces to a mistake someone actually made here. If something in
this project surprises or confuses you, say so in your reply rather than coding
around it: that is how a line earns its place, or how the code earns a fix.

- **Never fail loudly.** Claude Code renders whatever the command prints, so a
  malformed payload or a missing `bun` prints one dim line and exits 0. This has
  been broken twice: a non-string `display_name` threw out of `plain()`, and a
  non-string `cwd` threw out of `cwd.split()`. Both printed a stack trace where
  the status line goes.
- **The payload is parsed once, into `Session`.** `parse()` is the only place
  that touches the raw JSON, and `num()`, `percent()`, `str()`, `bool()` and
  `obj()` are the only way through it:
  the type says what the sender promised, not what arrives, so a `number` shows up
  as JSON null or a string. Below `parse()` the types are facts and the renderer
  reads them directly. Assigning a raw field to `Session` does not compile, which
  is what stops the two crashes above coming back. A field that arrived unusable
  is null, and its section is dropped rather than rendering a zero, a placeholder,
  or `NaN`.
- **One subprocess.** The line re-renders every `refreshInterval` seconds and
  `run()` is the only thing it shells out to. `status --porcelain=v2 --branch`
  answers the branch and whether the tree is dirty together, so the usual render
  costs one call. The repository name needs `rev-parse --git-common-dir`, which
  no status output carries, so that second call is made only when the payload
  left the repository unnamed (#3) and status has already found a work tree to
  name. Wanting another git fact means arguments on a call that already runs,
  not a new one, and a test counts the calls. The one exception is `--zapara`:
  `refreshLoad()` starts `zapara status` through `sh … &`, unwaited, on every
  render whose status file is stale, missing or invalid, and only when a
  `zapara` is installed. There is no throttle: the fresh file ends the starts,
  and a duplicate start is harmless because zapara writes atomically. A marker
  file was tried first and cost three review rounds over ownership and races.
  A test counts those starts too.
- **The main test pins the whole rendered line as one regex.** When it fails,
  decide whether the new line is right and update the regex deliberately. It is
  not flake, and it is the only thing watching the output as a whole.

Bun runs `pult.ts` directly: no build, and nothing to install to run it or to
run the tests. The devDependencies are the checks: `bun run typecheck` and CI
use `bun check` to hold the rule above, and `bun run lint` runs `bun fmt`,
`bun lint` and knip.
