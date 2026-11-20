# Pattern adoption

Declared per references/adoption-format.md; IDs resolve against
references/catalog.md in pattern-standards.

| Pattern | Status | Evidence |
|---|---|---|
| T27 | adopted | src/lib.rs:28 (debits equal credits per currency, checked inside the posting transaction) |
| P55 | adopted | src/lib.rs:11 (conditional version update; one CAS row per tenant) |
| P83 | adopted | src/lib.rs:691 (verify_chain over the SHA-256 entry hash chain; tamper tests in tests/chain.rs:1) |
| P11 | n/a | moves whole amounts; no remainder-preserving partition in this crate (canon plans that split for billing-kit) |
