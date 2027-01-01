# Roadmap

## Shipped (v0.1.0)

- `fix` — typo auto-correct, punctuation collapse, slang expansion, code-fence passthrough
- `lint` — shouting / punctuation / slang / length findings, `--strict` exit code
- `dict` — custom auto-correct dictionary (add/remove/list/clear/path)
- `mod perms` — permission bit lookup and OR-combining
- `mod plan` — server role/channel blueprints by tier

## Planned

- **`embed`** — generate Discord embed JSON (title, description, color, fields) from flags or stdin.
- **`webhook`** — send a message to a Discord webhook URL.
- **`translate`** — proper auto-correct / translation pass for non-English Discord text.
- **Discord API** — live server/channel/role inspection via a bot token.
- **Config file** — per-project defaults (dictionary path, slang toggles, webhook URL).

## Ideas

- Batch / multi-file linting for channel archives.
- `--json` output for `lint` and `mod perms` to script against.
- Shell completions.