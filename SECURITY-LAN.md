# LAN-only security hardening (experimental)

Do not deploy this branch on real devices until the release gates below pass. It is not a security certification.

## Threat model
Only explicitly authorized personal devices on a trusted LAN or via Tailscale subnet routers. No public port forwarding, no upstream coordination, relay, STUN or automatic updates. Private IP ranges alone are not authorization. Restrict host firewall to actual trusted subnet/router addresses and configure Tailscale grants/ACLs; subnet routers can SNAT traffic. Retain peer authentication and encryption; verify first-use peer fingerprints independently. Use unique strong credentials.

## Release gates
- Compile and test shared Rust core (`cargo test --locked -p openuu-core`) and native macOS/Windows clients on their target platforms. Run dependency vulnerability audits and manually review build scripts before executing them.
- Audit all native code, FFI and dependencies for network access, public fallback, update paths, authentication, local secret storage, input/capture lifetime, file transfer validation, and privilege/persistence. Android, iOS and web clients are not approved by this initial desktop review.
- Verify host startup and direct numeric private IP connection both on LAN and through a subnet router. Verify invalid credentials, unknown peers, changed pinned certificates, public endpoints, and failed direct connections are rejected. Test host shutdown, capture shutdown and peer revocation.
- Observe traffic at startup, idle, discovery, failed connection, active streaming, disconnect and update controls; no public destination traffic from OpenUU is acceptable. Enforce independent outbound restrictions and narrow inbound firewall rules; do not rely solely on IP validation in application code.
- Build only reviewed commits from this fork; no upstream binaries or automatic upstream merges. Do not grant screen recording, accessibility or administrator access to unverified binaries. Do not use on sensitive work systems without authorization.

## Known limitations
The first hardening pass modifies defaults, direct QUIC peer checks, WAN initialization, public coordination/STUN entry points, and desktop update entry points. Native callers may still expect WAN initialization, discovery may depend on it, and other networking paths remain unaudited. QUIC first-use trust and migration require further review. No target-platform builds or runtime tests have been completed. Do not treat this branch as ready for use.
