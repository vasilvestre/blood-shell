# blood-shell

A small, deterministic, non-executing shell command parser for Blood.
It turns compound shell commands into ordered segments, operators and a conservative effect model for static trace analysis, discovery and recipe compilation.

## Status

Version 0.1.0, parser and test corpus in progress. The library never executes, evaluates or sources shell text.

## Metadata

- Package: `shell` (Blood 0.0.25)
- Language: Blood
- License: MIT

## Install

Add the GitHub package as a Blood dependency once published:

```sh
blood pkg add --name=shell --path=shell https://github.com/vasilvestre/blood-shell
```

## Design

- `parse_shell_action` returns a conservative `ShellAction` with ordered `ShellSegment` values, connectors, redirection shapes, env assignments, cwd mutations and opaque/swallow flags.
- All exported shapes are value-free: no raw arguments, paths, URLs, env values or heredoc bodies.
- Unsupported or ambiguous shell constructs fail closed to opaque instead of being guessed.
