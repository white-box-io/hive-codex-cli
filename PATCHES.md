# Hive patches on top of upstream Codex

Base: openai/codex tag `rust-v0.173.0`. Branch: `hive`.
Rule: keep every change here small. List each changed upstream file. Merge a stable tag once a month.

| File | Change | Why |
| --- | --- | --- |
| `codex-rs/cli/Cargo.toml` | binary renamed `codex` to `hive-codex` | never clash with the official Codex install |
| `codex-rs/utils/home-dir/src/lib.rs` | env `HIVE_CODEX_HOME`, default `~/.hive-codex` (was `CODEX_HOME`, `~/.codex`); unit test updated | own config, auth and history; official Codex untouched |

## Known leftovers
- `--version` still prints `codex-cli`. Error text still says `CODEX_HOME`. Branding later.
- Windows sandbox helper reads `CODEX_HOME` for a best-effort log (`windows-sandbox-rs/src/setup_provisioning.rs`). Check when the sandbox is used.
- Chat Completions are not supported upstream (Responses API only).

## Merge steps (monthly)
1. `git fetch upstream --tags`
2. `git merge <newest stable rust-vX.Y.Z tag>` into `hive`. Skip alpha tags.
3. Fix conflicts only in the files above.
4. `cargo build -p codex-cli --bin hive-codex`, run `hive-codex --version`, run one Hive worker task.
