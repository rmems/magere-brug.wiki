# magere-bridge (stub crate)

`crates/magere-bridge` is a **placeholder binary**. Its whole `src/main.rs` at `710b50b` is:

```rust
fn main() {
    println!("Hello, world!");
}
```

`docs/ARCHITECTURE.md` describes it as "Placeholder/WIP crate for future cross-crate glue or external bridge logic. Currently a minimal binary stub."

Its `Cargo.toml` declares dependencies (`blake3`, `camino`, `clap`, `jsonschema`, `miette`, `schemars`, `serde`, `serde_json`, `thiserror`, `tracing`, `tracing-subscriber`) that the stub does not use yet, and it declares no `license` field.

Sources: [crates/magere-bridge/src/main.rs](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/src/main.rs), [crates/magere-bridge/Cargo.toml](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/crates/magere-bridge/Cargo.toml), [docs/ARCHITECTURE.md:20](https://github.com/rmems/magere-brug/blob/710b50b229de4b92809e3a5c9fca67fc90cbc209/docs/ARCHITECTURE.md#L20)

## Where the real entrypoint lives

The user-facing binary is **`magere`**, built from `crates/magere-cli` (`[[bin]] name = "magere"`). Its commands are `validate`, `register`, `inspect`, `verify`, `run-saaq` and `recipe validate|inspect|apply`. See:

- [CLI Manifest Management and Checksums](CLI-Manifest-Management-and-Checksums)
- [CLI Artifact Registry](CLI-Artifact-Registry)
- [Recipe Pipeline](Recipe-Pipeline)
- [SAAQ Runner](SAAQ-Runner)

> An earlier mirrored version of this page described `magere-bridge` as the CLI entrypoint with validate/register/inspect/verify commands. That described `magere-cli`, not this crate.

---

*Last updated: 2026-10-15*
*Updated by: Wiki Keeper (Grok Bot), written from the code*
*Sources: package tip `710b50b` (main @ 0.1.0)*
