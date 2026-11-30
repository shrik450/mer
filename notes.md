# Running notes while I write up the thesis

- Storing everything should mean we don't really need to freeze anything, right?
- [isolation] Could WASM-based agents/routines with no root filesystem (or a
  pure virtual/SQLite-backed FS like Workers) be a true zero-capability
  baseline, vs. what stops running BYO CLI agents like Claude Code that way?
- [plan] Rough phasing to discuss: 0 nouns on paper → 1 authority core (grants →
  environment, pure) → 2 one box, one space, enforced (one dir + one egress
  host) → 3 reconciliation + promotion on one box → 4 real identity (Kanidm,
  agent identities, principal chain) → 5 many boxes, placement, laptops come and
  go → 6 storage + sharing → 7 native client (maybe a thin one earlier). Should
  identity come before reconciliation?
- [plan] Language: Rust (iglu, crun-style libs) vs Go (tsnet, Incus client,
  u-root). Decide before the first production code.
- [plan] Phases 2 and 5 are mechanism-heavy; worth throwaway prototypes first
  (e.g. bubblewrap + egress proxy).
- [runtime] Research: Incus looks like the best Linux workload runtime (system
  containers + VMs + OCI, snapshots, near-live migration, OpenFGA per-instance
  auth, TrueNAS driver, LTS to 2031). No desired state or cross-server
  scheduling. Needs kernel >= 6.12.
- [runtime] Hibernation (RAM + disk snapshot, wake on request) came up as the
  answer to dozens of idle agents on limited RAM. Tension with "we don't need to
  freeze anything". Incus containers with soft memory limits may be enough for
  interactive spaces. References: E2B single-node self-host, Cloud Hypervisor,
  Agent Substrate's design.
- [macos] Apple `container` machines (persistent Linux, RAM not given back),
  Tart/Lima for macOS guests (Apple licence: 2 macOS VMs per Mac), srt/Seatbelt
  for local confinement. Nothing hibernates on macOS.
- [network] Tailscale grants can carry custom app capabilities (JSON) readable
  via tsnet/local API: could be mer's policy channel. Headscale has grants since
  0.29. Tailscale Services = stable names for previews that move. Free plan caps
  tags and groups.
- [identity] Tailscale identity stops at the node; two spaces on one box look
  the same. mer needs its own identity per space.
- [identity] IdP: Kanidm (POSIX accounts, SSH keys) or Pocket ID (passkeys only,
  light). Authentik 2026.8 does RFC 8693 on-behalf-of tokens. tsidp still
  experimental.
- [egress] Placeholder-token egress proxy is a commodity now: iron-proxy,
  OneCLI, NVIDIA OpenShell, Infisical Agent Vault. Borrow it. agentgateway for
  per-tool MCP policy.
- [security] Lethal trifecta / prompt injection: isolation isn't enough when a
  space has private data + untrusted input + egress. Meta's "Rule of Two" could
  lint grant sets and force approval on the third leg.
- [ux] Approval UX to copy: exe.dev step-up (request fails with an approval
  link; approve for 10m/1h/6h/1d), Codex "wait for approval" on new domains.
- [ux] Promotion: scratch space → declared service in one action is the payoff
  of unification (trip-plan site, an agent's throwaway tool).
  - TENSION: promoting an experiment shouldn't turn a mutable pet space into a
    declared service; export/move the data and declare a clean, reproducible
    service instead. Maybe both hold: same _kind_ of thing, but promotion is a
    re-declaration, not a status flip. Presses on the thesis line that cattle
    loads are declared semi-cattle loads.
- [storage] Leaning: data has a home (ZFS on the NAS, zfs send to a second box,
  restic/Kopia offsite), served per grant by a mer file server that knows
  identity (NFS sec=sys trusts client UIDs). Syncthing for laptop folders,
  Garage for S3. Avoid Ceph/JuiceFS. "Storage home unreachable" should be a
  visible state, never a hung mount.
  - TENSION: the alternative is POSIX views only on the same box (reflinks /
    bind mounts + OverlayFS scratch) and scoped S3/HTTP/MCP across boxes, with
    no network filesystem mounts at all. Fits "data has a home" and "never a
    hung mount" better than a per-grant NFS/9P server.
- [seamless] u-root `cpu` (modern Plan 9 cpu) can't reconnect; sessions die when
  the laptop sleeps. Seamless should run the other way: the box owns the space,
  the laptop mounts/syncs and gets ports published.
- [client] Mutagen is dormant (last release Feb 2025). Coder Desktop (VPN
  hostnames + two-way sync) shows the "feels local" pattern works.
- [reconcile] Laptop returning with a stale space: look at Nomad's
  disconnect/reconcile semantics. Uncloud (CRDT state, no control plane) is a
  reference for nodes that come and go.
- [reconcile] iglu's lifecycle.rs / idle.rs as a reference loop. Tripwire: if we
  start rebuilding service discovery, overlay networking or an operator
  framework, revisit Kubernetes.
- [landscape] Nothing does most of mer. Closest: Olares (k3s app store,
  multi-node alpha), Coder (workspaces + Desktop), umbrelOS 2.0 (per-agent
  revocable MCP tokens), AX + Agent Substrate (agent runtime; no on-behalf-of
  identity, no per-actor storage).
- [landscape] Hosted vendors now run on your compute: Claude Code self-hosted
  environments, Cursor self-hosted machines (the agent loop stays with them).
- [landscape] Churn: Daytona went closed source, DevPod dead, Mutagen dormant,
  OpenAI bought Tart's makers and is buying Ona; Nomad, ZeroTier and Teleport
  have restrictive licences. Keep mer's model independent and compile it down to
  replaceable backends.
- [auth] Biscuit-style tokens for offline attenuated delegation: a coordinating
  agent (e.g. Puck) spawns a worker space with a narrowed subset of its own
  grants, with quick revocation.
- [auth] One-way laptop asymmetry: you push out into the fabric freely;
  authority flows back onto your laptop only via explicit client action. No
  remote workload holds a grant on your laptop. Maybe a foundation later.
- [isolation] Kernel co-location rule: untrusted/high-exposure spaces (partner's
  agents, web-browsing agents) shouldn't share a host kernel with high-stakes
  data (NAS) unless a VM separates them.
- [isolation] Fast startup for fresh spaces without iglu's squashfs/cold-cache
  trap: shared read-only stores, warm caches, opportunistic CoW on
  Btrfs/ZFS/APFS, clean fallback on plain ext4.
- [workloads] Extends the freeze question above: on sleep, is cleanly stopping
  processes enough (0 RAM, survives host reboots, keeps mutable disk +
  transcripts + scrollback, ~1-2s wake) vs. a live RAM freeze? Linux cgroup
  freeze doesn't free RAM anyway.
- [workloads] Examples to design against: RomM + MariaDB + nightly dump/restore
  check; Home Assistant + Zigbee/MQTT; single-trip ephemeral sites; shared
  platform Postgres vs. per-service DBs; scheduled routines; backup
  verification.
- [workloads] Cold moves across x86_64-linux ↔ arm64-darwin laptops must move
  portable workspace state + env spec, not raw Linux rootfs/VM disks. Offline
  laptop autonomy when disconnected.
- [reconcile] Avoid 2-node Raft quorum traps on 2-5 pet boxes + a sleeping
  laptop: prefer one SQLite primary + independent host daemons.
- [gate] Secret injection and lethal-trifecta defense: LLM/MCP base-URL proxy;
  Git smart-HTTP proxy with short-lived repo/branch-scoped GitHub App tokens (no
  raw ssh-agent); TLS MITM only on exact secret-bound FQDNs, passthrough
  elsewhere so rustls/webpki-roots binaries don't break; drop UDP/443 QUIC;
  block private IPs and DNS rebinding. Watch Claude Code / Codex consumer OAuth
  refresh quirks vs. API keys.
- [sharing] Immutable published artifacts (static, strict CSP, no running
  container) vs. live previews (per-preview origin, Fetch Metadata / same-site
  CSRF hardening), both gated by explicit share grants.
- [storage] Plain local filesystems on the NAS and boxes; no distributed FS
  consensus (Ceph/Longhorn). MinIO CE reportedly dead (unverified); VersityGW or
  Rust s3s over plain POSIX for S3.
- [storage] Databases (SQLite/Postgres) always on local disk; Litestream → S3
  for SQLite backups. Never SQLite or heavy builds over NFS/SMB/FUSE.
- [ux] Server-owned PTY + libghostty-vt (no tmux in the transport) +
  reconnectable framed stream over Tailscale, so sessions survive Wi-Fi drops
  and lid-close without losing scrollback or Kitty graphics.
- [ux] Uniform BYO-agent driving and attention: OSC 7501 + Claude/Codex/Pi hooks
  (working/blocked/done/error) + ACP over stdio bridged by the remote daemon.
- [ux] Remote seams to close: collision-free local ports
  (/etc/resolver/mer.local + socket watch + workspace-scoped WKWebView for
  literal localhost:3000); remote screenshot paste (Cmd+V upload +
  bracketed-paste path + reverse clipboard socket with xclip/wl-paste shims to
  avoid the PTY race); non-VS-Code editing (~/.mer/ssh_config ProxyCommand → Zed
  Remote / Neovim).
- [prior-work] Reusable pieces: the infra host foundation
  (NixOS/comin/Kanidm/Tailscale/Caddy/Restic/observability) and pure Rust slices
  of iglu (attention, standing, idle, preview hardening, host-attested socket
  channel, openat2 symlink-safe reads).
