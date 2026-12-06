Stacked: part 10 of 14; builds on #PREV; review in order

This branch is cumulative (it contains pieces 1 to 9). This piece's own change is its last 6 commits; the earlier ones belong to the pull requests before it.

Tenth of fourteen. Depends on piece 9. Memory names, the default save memory, a note suggestion tool, and recall.

- Tools show each memory as `{ name, id }` and accept a name or an id for `memory`; a save with no memory goes to the default.
- The default save memory is the one the person chose in their wallet (`defaultMemory` in settings) when it is bound, otherwise
  "General", otherwise the first by name. `memory_context` marks it.
- `suggest_note(text, memoryKey?)` sends the person a signed suggestion for their profile over the chat; nothing is written to
  the VTA.
- Recall reads memories granted after pairing and drops revoked ones (`auth/whoami` at connect and periodically).
- The recall hook connects over REST only and starts without memory when it cannot; mediator session events go to the log file.
- Recall reads an offered room from its host, within the D52 bounds, as serve's poll does.

Tested on this commit alone: fmt, clippy `-D warnings`, tests, default and `--all-features`: 720 tests default, 968 with `--all-features` (2 ignored), 0 failures (commit `54f8168`).

We would prefer to merge these with Create a merge commit, which keeps each piece and its sign-off intact
