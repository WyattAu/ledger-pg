# AGENTS.md; ledger-pg

<!-- gen-agents-md v1 managed: begin (regenerate with scripts/gen-agents-md.py) -->
Generated 2026-12-09 from engineering-standards/estate.yml.

**What this is**: PostgreSQL persistence for double-entry: the accounting core's database adapter. Registered 2026-10-26; graduates to core when a consumer composes it.

| Registry | |
|---|---|
| area | money |
| status | support |
| crates.io | `ledger-pg` |
| site | https://ledger-pg.wyattau.com/ |
| docs tier | k |

**Canon**: validation ladder and invariants live in engineering-standards/
AGENTS.md; fleet rules in ~/.config/opencode/instructions/; key pattern
in the estate-keys skill. Dogfood before writing: `gh search code --owner WyattAu`.
<!-- gen-agents-md v1 managed: end -->

<!-- hand-authored: preserved on regeneration -->
## Hard rules

- (repo-specific rules; what would break if an agent ignored them?)

## Known traps

- (lessons that cost real debugging time)
<!-- end hand-authored -->

## Where the truth lives

| Concern | File |
|---|---|
| Agent contract | `AGENTS.md` |
| Public API and usage | `README.md` |
| Release history | `CHANGELOG.md` |
| Pattern adoption status | `PATTERN_ADOPTION.md` |
| Supply-chain attestations | `supply-chain/` |
| Test surface | `tests/` |
