# blood-shell

[![BloodPkg](https://bloodpkg.org/badge/vasilvestre/blood-shell.svg)](https://bloodpkg.org/pkg/vasilvestre/blood-shell/)

A small, deterministic, non-executing shell command parser for Blood.
It turns compound shell commands into ordered segments, operators and a
conservative effect model for static trace analysis, discovery and recipe
compilation.

## Status

Version 0.1.1. Package `shell`, Blood 0.0.25, no capabilities (`caps: []`).
The library never executes, evaluates or sources shell text.

## Install

```sh
blood pkg add --name=shell github:vasilvestre/blood-shell@v0.1.1
```

## Quick API

```blood
let action = parse_shell_action("cd repo && make test")
assert action.segments.len() == 2
assert action.ops[1] == .And
assert action.segments[0].cd_target == "relative"
assert action.is_test

let shape = shell_action_shape(action)
let seg_shape = segment_shape(action.segments[0])

let profile = shell_profile("git push origin main")
assert profile.effect == .Remote
assert profile.is_push

let names = verbs("git status && npm install")
assert first_verb("git push origin main") == "git push"
assert shell_effect("rm -rf build") == .Destroy
```

Public entry points: `parse_shell_action`, `shell_action_shape`,
`segment_shape`, `shell_profile`, `shell_effect`, `ShellProfile`, `Effect`
and `Effect.name`, `ShellOp.name`, `is_test_command`, `is_push_command`,
`is_merge_command`, `is_pr_checks_command`, `verbs`, `first_verb`.

## Supported shell subset

- single and double quotes, backslash escapes, line continuations and comments
- connectors and pipelines: `;`, newline, `&&`, `||`, `|`, `|&`, `&`
- redirections and fd duplication: `>`, `>>`, `>|`, `2>&1`, `&>`, `<`, `<>`, `/dev/null`
- heredocs `<<` and `<<-` with quoted delimiter detection, bodies skipped
- here-strings `<<<`
- prefix and standalone `env` assignments, `export` style env mutation counts
- `cd` targets reduced to shapes such as `relative`, `absolute`, `parent`, `home`, `dash`, `dynamic`
- generic wrapper prefixes such as `sudo`, `env`, `timeout`, `time`
- subshells `(...)` modeled as isolated segments with their own state
- bounded input, depth, segment, token and heredoc caps

Command substitution `$(...)`, arithmetic `$((...))`, backticks, process
substitution and brace groups are recognized structurally but never guessed:
they are marked opaque and fail closed to the conservative `Destroy` effect.

## Inline Python scripts

Quoted heredoc bodies and literal `-c` arguments for `python` and `python3`
become a value-free `ShellScript` fact on the segment. A lexical scan detects
imports and calls without executing, importing or evaluating the source, and
produces `ScriptSignals` plus a conservative effect. Unquoted heredocs with
`$` or backtick expansion, script file arguments, `-m`, unsupported flags,
external stdin pipelines and incomplete bodies stay `Destroy`.

`script_shape` formats a deterministic token such as `py:hd:q:sr`: language,
form, quoting and fixed-order signal codes. It never contains source, SQL,
paths, imports or identifiers.

## Opaque fail-closed rule

Ambiguous, malformed, unterminated or unsupported constructs set `opaque` on
the affected segment and `has_opaque` on the action. An opaque action has the
`Destroy` effect. Unrecognized programs also classify as `Destroy`. Effects are
never silently dropped when a command is split into segments.

The structured shapes `shell_action_shape` and `segment_shape` are value-free:
they carry verbs, operators, counts and flags, but never raw arguments, paths,
URLs, env values or heredoc bodies.

## Non-execution guarantee

The parser only inspects bytes. It does not spawn a shell, run a process,
source a file, expand variables or touch the filesystem or network.

## File layout

- `types.blood`: `Effect`, `ShellOp`, `ShellSegment`, `ShellAction`, caps and scanner structs
- `word.blood`: word-level parser helpers
- `word_clean.blood`: quote scrubbing, splitting, heredoc stripping, verbs
- `scan.blood`: quote and nesting scanners, redirection target classification
- `redir.blood`: redirection, heredoc and fd duplication parsing
- `step.blood`: one step per recognized shell character or token class
- `driver.blood`: segment finishing, connector handling, parse driver
- `classify.blood`: program effect classification tables and rules
- `profile.blood`: `ShellProfile`, `shell_profile`, `shell_effect` and signals
- `script.blood`: inline Python script detection and analyzer entry
- `python_lex.blood`: bounded Python lexical tokenizer and argument readers
- `python_state.blood`: Python import bindings, calls and lexical state
- `python_rules.blood`: Python module effects and SQL keyword facts
- `python_calls.blood`: Python call, open, sqlite and method classification
- `action.blood`: conservative action builder and opaque fallbacks
- `shape.blood`: value-free action, segment and script shapes
- `*_tests.blood`: parser, clean-word, profile and script test suites

## Corpus fixture

`fixtures/full-corpus.txt` is the public regression corpus: 59,023 distinct
anonymized real agent shell commands, one command per line, with `\\`, `\n`,
`\r` and `\t` escaped. It contains anonymized placeholder values only and no raw
private content. The producer verified it against the anonymization denylist.

`corpus_tests.blood` reads the fixture with the test-only `Fs` capability
(`test_caps: [.Fs]` in `package.blood`) and checks every line:

- parsing never fails, shapes are non-empty and single-line, and placeholder
  literals never leak into action or segment shapes
- segment effect ranks never exceed the action effect rank
- opaque actions and opaque scripts classify as `Destroy`
- non-opaque script effect ranks never exceed their segment effect rank
- every tenth command is parsed twice for deterministic shape, segment and
  operator lengths, and `shell_profile` agrees with the parsed action on
  effect and check signals plus `verbs(cmd)`
- the processed entry count equals 59,023
- synthetic edge cases cover duplicate redirects, quoted and unquoted heredocs,
  `<<-` tab stripping, `&>`, `stdbuf -oL`, the input cap and an empty command

Run the corpus tests with `blood test`, or only the fixture and edge cases with
`blood test corpus_tests.blood`.

## License

MIT. See `LICENSE`.