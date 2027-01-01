<img src="assets/icon.svg" width="64" height="64" alt="">

# Discord Companion

A Discord modding, spelling, and server-toolkit CLI written in
[Blood](https://blood-lang.org/). It fixes common Discord typos, lints
messages for style issues, keeps a custom auto-correct dictionary, and
spits out permission bits and server blueprints for moderation work.

No runtime dependencies, no GC — just a single small binary.

## Build

You need the [Blood toolchain](https://blood-lang.org/) (`blood.exe`).

```sh
blood check      # type-check
blood test       # run the test suite (37 tests)
blood build      # produces discord_companion.exe
blood run -- fix "teh cat"   # run without building
```

## Commands

```
discord_companion <command> [options] [text...]
```

### `fix` — auto-correct spelling and punctuation

Fixes ~20 common Discord typos (`teh` → `the`, `pls` → `please`, …),
collapses repeated punctuation, removes space-before-punctuation, and
optionally expands slang. Text inside ``` code fences is passed through
untouched.

```sh
discord_companion fix "teh cat is teh fastest"     # -> the cat is the fastest
discord_companion fix --slang "idk brb"            # -> i don't know be right back
echo "teh q" | discord_companion fix               # reads stdin
discord_companion fix --file message.txt
```

Options: `--slang` (expand slang), `--file PATH` / `--file=PATH`,
`--path PATH` / `--path=PATH` (custom dictionary), plus TEXT args.

### `lint` — lint a message for Discord issues

Flags shouting (all-caps runs), repeated punctuation (`!!!`),
space-before-punctuation, double spaces, over-long lines, and slang.

```sh
discord_companion lint "HELLO EVERYONE!!!"
discord_companion lint --strict "teh cat  is ok"   # exits 1 when issues found
```

Options: `--strict` (exit 1 if any findings), `--file`, `--path`, TEXT args.

### `dict` — manage the custom dictionary

```sh
discord_companion dict path                       # print dictionary location
discord_companion dict add <wrong> <right>        # add a rule
discord_companion dict remove <word>              # remove a rule
discord_companion dict list                       # show all rules
discord_companion dict clear                      # empty the dictionary
```

Dictionary file format is TSV (`wrong<TAB>right`, `#` comments, blank
lines skipped). Resolution order: `--path` flag, then
`$DISCORD_COMPANION_DICT`, then `~/.config/discord-companion/dictionary.txt`,
then `./dictionary.txt`.

### `mod` — moderation toolkit

```sh
discord_companion mod perms list                  # list all permission bits
discord_companion mod perms admin send            # -> 0x808 (2056)
discord_companion mod plan --tier small           # print a server blueprint
```

`mod perms` OR-combines named permissions (canonical names and common
aliases like `admin` for `administrator` are supported) and prints the
result as hex and decimal. `mod plan` prints a role/channel blueprint for
a `small`, `medium`, or `large` server.

### `help` / `version`

```sh
discord_companion help
discord_companion version          # -> discord-companion 0.1.0
```

## Input modes

`fix` and `lint` read TEXT arguments (joined with spaces) first, then
`--file PATH`, then stdin. This makes them easy to pipe into and out of:

```sh
discord_companion fix < message.txt | discord_companion lint --strict
```

## Exit codes

- `0` — success (lint only exits non-zero with `--strict` when issues exist)
- `1` — unknown command, I/O error, malformed input, or strict lint failure

## Project layout

```
src/main.blood      entry, dispatch, argument parsing, command handlers
src/fix.blood       typo table, slang, case matching, fence-aware fixer
src/lint.blood      message linter (shouting, punctuation, slang, length)
src/dict.blood      custom dictionary load/save/resolve
src/perms.blood     Discord permission bit table and combiner
src/plan.blood      server blueprints by tier
src/*_tests.blood   test suites
package.blood       Blood package manifest
```

Created in [T3 Code](https://t3.codes).