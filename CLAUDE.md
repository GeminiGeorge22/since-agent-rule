# Dependencies: check what changed

Before adding, upgrading or writing code against a dependency, call the `since` MCP tool `whats_new_free` with the package and the version in use (for example `npm:react@18.2.0`, `pypi:httpx@0.24.1`, `runtime:nodejs@20`). If it reports a major version behind, a deprecation, an end of life or a new advisory, read the notes before writing code. Pass `next_since` from the last answer as `since`.
