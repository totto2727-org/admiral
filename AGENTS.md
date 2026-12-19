# admiral

Async-first declarative CLI module for MoonBit with typed arguments, `argv > env > config > default` resolution, portable field editors, schema output, shell completion, and `util/target-file-discovery`.

## Commands

Run from the repository root inside `nix develop`:

- `moon info` — Regenerate `.mbti` interfaces after public API changes.
- `moon check` — Type-check all packages and supported targets (`js+native+wasm`).
- `moon check src/usage_examples.mbt.md` / `moon test src/usage_examples.mbt.md` — Check and run root README examples.
- `moon check src/util/target-file-discovery/README.mbt.md` / `moon test src/util/target-file-discovery/README.mbt.md` — Check and run target-file-discovery README examples.
- `moon test` — Run package, blackbox, whitebox, and documentation tests.
- `moon test --target wasm` — Verify CLI and field editor tests on linear Wasm.
- `moon -C examples check --target native ./tui/src/main` — Check the optional terminal picker example.
- `moon package --list` — Confirm files included in Mooncakes publication.
- `nix flake check --all-systems --no-build` — Validate the Nix flake across all systems.

## Rules

- Keep the core CLI (`src`), portable editor contract (`src/interactive`), and `src/util/target-file-discovery` compatible with `js+native+wasm` (JavaScript preferred). Never import TTY detection or `totto2727/tui` into core packages; keep terminal UI in `examples/tui/`.
- Keep the CLI parsing, precedence, field-editor, and completion contract aligned with [specs/cli-parser.fsl](specs/cli-parser.fsl).
- Place trait extensions with their type or trait implementation; do not collect unrelated declarations in `extensions.mbt`.
- Keep committed documentation in English and maintain [docs/upstream-differences.md](docs/upstream-differences.md) for fork differences from `mizchi/admiral`.
- Keep root `README.mbt.md` as the physical module overview with relative symlink `README.md -> README.mbt.md`, and keep `src/util/target-file-discovery/README.mbt.md` for the discovery helper. Do not add a `CLAUDE.md`.
- Document public APIs with `///` comments (Mooncakes is the canonical API index) and keep `moon.mod` metadata synchronized before release.
