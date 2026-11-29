# Changelog

All notable changes to the `dedup-rs` project will be documented in this file.

## [3.3.0]

### Internal
- argon2 0.5.3 → 0.6.0, bip39 2.2.2 → 3.0.0, chacha20poly1305 0.10.1 → 0.11.0, getrandom 0.2.17 → 0.4.3, infer 0.19.0 → 0.22.0, mail-parser 0.11.9 → 1.0.2, quick-xml 0.41.0 → 0.42.0, symphonia 0.5.5 → 0.6.1, criterion 0.5.1 → 0.8.2, rfd 0.17.2 → 0.18.0, rodio 0.22.2 → 0.23.0 ([dedup-33](https://github.com/paxel/dedup-rs/issues/33)).
- The indirect crates to their newest compatible releases; the fuzz crate's lockfile likewise. redb stays on 2.6 because redb 3 and later cannot open the existing index files ([dedup-33](https://github.com/paxel/dedup-rs/issues/33)).
- Workflow actions: ossf/scorecard-action v2.5.0 → v2.6.0, github/codeql-action v4.39.3 → v4.39.5 ([dedup-33](https://github.com/paxel/dedup-rs/issues/33)).

---

Historical changes have been moved to [OLDER_CHANGES.md](OLDER_CHANGES.md).
