# Starlight Seasons v6.3 — Tester Guide & Privacy Notice

**Instant Browser Play:** https://holodratic.github.io/starlight-seasons-testing/  
**Repository:** https://github.com/Holodratic/starlight-seasons-testing  
**Live TRL-5 Release Seal:** `AUD13 = 0x43d7b64350df2892`

## 1. How to Unlock & Play
1. Open the browser link above (or clone the repo and run `python3 -m http.server 8000`, then open `http://localhost:8000`).
2. **Review & Accept EULA 1 (Required):** Confirms strictly anonymized game analytics (`<= 1,024 bytes` per tuple) for stability and balance. **No personal or private data is ever collected, stored, or shared into the network.**
3. **EULA 2 (Optional — Default OFF):** Opt in only if you wish to test anonymized Aletheia network asset probes. Revocable anytime; still zero personal or private data ever.
4. Enter the **tester access password** provided separately by the creator and click **Accept EULA & Decrypt Starlight Seasons**.
5. Your browser derives the decryption key locally via `PBKDF2-HMAC-SHA256` (600,000 iterations) and decrypts `payload/starlight_v6_3.enc.json` in memory via `AES-256-GCM`.

## 2. Integrity & Zero-PII Verification
- Full EULA documents live in `eula/`.
- File-by-file SHA-256 checksums live in `SHA256SUMS.txt`.
- Formal verification receipt (`0-FP/0-DIV` HoloVault-MATEX kernels, Lean 4.14.0, Z3, `REG-13`) lives in `governance/ALETHEIA_STARLIGHT_V6_3_MATEX_RECEIPT.json`.
