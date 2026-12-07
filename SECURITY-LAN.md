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
The first hardening pass modifies defaults, direct QUIC peer checks, WAN initialization, public coordination/STUN entry points, and desktop update entry points. Native callers may still expect WAN initialization, discovery may depend on it, and other networking paths remain unaudited. QUIC first-use trust and migration require further review. Target-platform builds have passed at the baseline below; runtime acceptance tests remain outstanding. Do not treat this branch as ready for use.


## Evidence: 2026-12-07

Commit b483eda5ec031b49912b21dc3dab027ed163f05e: [desktop CI](https://github.com/alexcamlo/OpenUU/actions/runs/47785196507) passed; [security audit](https://github.com/alexcamlo/OpenUU/actions/runs/47785189452) failed. NuGet passed. RustSec found curve25519-dalek 4.1.3 and 5.0.0 (RUSTSEC-2026-0620, fixed >=5.1.0), rsa 0.9.10 (RUSTSEC-2023-0071, fixed >=0.10.0), url 2.5.8 (RUSTSEC-2026-0592, fixed >=2.5.9), unmaintained chrono and yanked pin-project-lite 0.2.17. Separate web lockfile also has unmaintained paste. Investigate dependency paths and reachable desktop code before disposition; no findings waived. Semgrep reported 25 URL references including updater code, settings, installer metadata, comments and test fixtures. Windows updater scheduling and upstream browser launch disabled in 975876a3ede6ec81cf47dc3d9df424de092e1ace; verification pending.

Use a disposable isolated test network with default-deny egress, permitting only actual authorized peer addresses and confirmed session ports. Deny public IPv4/IPv6 and DNS for OpenUU independently of its code; do not globally block Tailscale's own control traffic. No public forwarding or UPnP. Capture traffic at each lifecycle stage and verify firewall denial of attempted public access. No installation candidate approved.
