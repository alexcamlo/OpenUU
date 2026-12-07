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


### Authentication hardening (branch `claude/lan-auth-hardening`)
- The Host no longer starts an iroh endpoint and no longer advertises its device code or iroh endpoint id over mDNS. Only the direct private-IP QUIC listener accepts connections.
- Host passwords: at least 8 characters and not digits only, enforced in `openuu_start_host`. Missing or legacy 6-digit passwords are replaced by a strong CSPRNG password on start (and on app load in macOS/Windows). A weak custom password typed in settings is replaced at next start with a status notice; the settings UI does not yet validate it inline.
- Brute force: per-source limit (5 / 10 min) plus a host-wide budget (20 failures / 10 min locks out all unauthenticated sources for 10 min). Peers with a verified trusted key are exempt. An attacker on the LAN can therefore deny new pairings for 10 minutes at a time, but cannot guess the password.
- Still open: first-use pairing sends the password before the host is verified (TOFU); passwords and keys are stored unencrypted on disk; desktop UI still shows WAN settings; macOS updater stubs; runtime tests on real macOS/Windows hosts and over Tailscale.
- Audit exceptions and their justification: `security/audit-exceptions.md`.

## Evidence: 2026-12-07

Commit b483eda5ec031b49912b21dc3dab027ed163f05e: [desktop CI](https://github.com/alexcamlo/OpenUU/actions/runs/47785196507) passed; [security audit](https://github.com/alexcamlo/OpenUU/actions/runs/47785189452) failed. NuGet passed. RustSec found curve25519-dalek 4.1.3 and 5.0.0 (RUSTSEC-2026-0620, fixed >=5.1.0), rsa 0.9.10 (RUSTSEC-2023-0071, fixed >=0.10.0), url 2.5.8 (RUSTSEC-2026-0592, fixed >=2.5.9), unmaintained chrono and yanked pin-project-lite 0.2.17. Separate web lockfile also has unmaintained paste. Investigate dependency paths and reachable desktop code before disposition; no findings waived. Semgrep reported 25 URL references including updater code, settings, installer metadata, comments and test fixtures. Windows updater scheduling and upstream browser launch disabled in 975876a3ede6ec81cf47dc3d9df424de092e1ace; verification pending.

Use a disposable isolated test network with default-deny egress, permitting only actual authorized peer addresses and confirmed session ports. Deny public IPv4/IPv6 and DNS for OpenUU independently of its code; do not globally block Tailscale's own control traffic. No public forwarding or UPnP. Capture traffic at each lifecycle stage and verify firewall denial of attempted public access. No installation candidate approved.

## Follow-up evidence: 2026-12-07 10:31 UTC

At acfc8a3a081d1b30da8a1308b350050ec63c5903, [desktop CI](https://github.com/alexcamlo/OpenUU/actions/runs/47790926256) passed Windows compilation and 29 core tests; macOS job logs unavailable (GitHub returned BlobNotFound), so macOS success is not established for this revision. [Security audit](https://github.com/alexcamlo/OpenUU/actions/runs/47790926464) passed NuGet but failed RustSec and static review. Workspace RustSec reports serde_json 1.0.154 (RUSTSEC-2026-0650 and -0649, >=1.0.157), url 2.5.8 (RUSTSEC-2026-0592, >=2.5.9), chrono unmaintained and pin-project-lite warning. Separate web lockfile reports both serde_json advisories and unmaintained chrono/paste. Recheck all prior advisories after dependency resolution; no waiver. Static findings remain open, including desktop settings/updater references. Commit cbefe55d182b302736582d1d6afd1a4a3cf61a30 disables residual private relay HTTP probe and coordination HTTP client construction, and removes public IP from UDP route selection (which previously did not send a payload). Verification pending. No runtime or installation approval.
