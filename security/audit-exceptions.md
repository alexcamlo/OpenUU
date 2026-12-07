# RustSec audit exceptions

Each entry is passed to `cargo audit --ignore` in `.github/workflows/security-audit.yml`.
Every exception needs a reason why it is not exploitable in the LAN-only desktop build and a
review date. Remove the entry as soon as an upgrade path exists.

There are no vulnerability exceptions: `libadb` (which pulled curve25519-dalek 4.1.3 and rsa 0.9.10) was removed together with Android wireless-ADB activation. Only "unmaintained" notices without a fixed version remain.

| Advisory | Crate | Lockfile | Reason | Review by |
|---|---|---|---|---|
| RUSTSEC-2026-0543 | chrono 0.4.45 (unmaintained) | workspace, web | Informational (unmaintained), no known vulnerability. Pulled transitively by iroh's `netwatch`/`wmi` and by the web client. No fixed version exists. | 2027-01-31 |
| RUSTSEC-2024-0436 | paste 1.0.15 (unmaintained) | web | Informational, compile-time proc-macro only, pulled by `rustls-rustcrypto` in the web client (not approved for this fork). | 2027-01-31 |
