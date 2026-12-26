# Starlight Seasons v6.3 — Public Encrypted Testing Package

Anyone may download or clone this repository, review both Zero-PII EULAs (`eula/`), and verify the SHA-256 manifest (`SHA256SUMS.txt`).

- **Zero Personal or Private Data Ever:** Only strictly anonymized game analytics (`ALETHEIA-GLL-v1.0 <= 1,024 B`) are shared under EULA 1; EULA 2 (network asset testing) is optional and Default OFF.
- **Encrypted Access Gate:** `payload/starlight_v6_3.enc.json` is encrypted with `PBKDF2-HMAC-SHA256` (600,000 iterations) + `AES-256-GCM`. Players need the tester password provided by the creator to decrypt and play in `index.html`.
- **HoloVault-MATEX v1.0 Binary Protection:** `bin/libstarlight_matex_gate_stripped.so` uses Cross-Modulus PS-RRNS-MBA, Non-Abelian SL_2(F_M31) opaque predicates, CFF dispatch, and full ELF symbol/comment stripping.
