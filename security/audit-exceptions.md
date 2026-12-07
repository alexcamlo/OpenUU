# RustSec audit exceptions

Each entry is passed to `cargo audit --ignore` in `.github/workflows/security-audit.yml`.
Every exception needs a reason why it is not exploitable in the LAN-only desktop build and a
review date. Remove the entry as soon as an upgrade path exists.

| Advisory | Crate | Lockfile | Reason | Review by |
|---|---|---|---|---|
| RUSTSEC-2026-0620 | curve25519-dalek 4.1.3 | workspace | Pulled only by `libadb` 0.9 (Android wireless-ADB pairing in `local_adb.rs`). Reachable only through `openuu_adb_pair_json` / `openuu_adb_exec_shell_json`, called solely by the Android app, which is not approved for this fork. The macOS/Windows apps never call it. The iroh path uses curve25519-dalek 5.1.0 (patched). Fix: drop or upgrade `libadb`, or make it an Android-only dependency. | 2027-01-31 |
| RUSTSEC-2023-0071 | rsa 0.9.10 | workspace | Same `libadb`-only path (ADB key signing on the local device). Marvin is a timing attack on RSA decryption; ADB auth signs locally and exposes no decryption oracle. Not reachable from desktop apps. | 2027-01-31 |
| RUSTSEC-2026-0543 | chrono 0.4.45 (unmaintained) | workspace, web | Informational (unmaintained), no known vulnerability. Pulled transitively by iroh's `netwatch`/`wmi` and by the web client. No fixed version exists. | 2027-01-31 |
| RUSTSEC-2024-0436 | paste 1.0.15 (unmaintained) | web | Informational, compile-time proc-macro only, pulled by `rustls-rustcrypto` in the web client (not approved for this fork). | 2027-01-31 |
