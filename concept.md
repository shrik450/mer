# mer product concept and requirements

mer is a private compute fabric for running personal services, interactive
workspaces, scratch environments, and agent workloads across the owner's
machines. It provides shared routing, identity, workload inventory, and a
control API across execution environments. It separates reproducible,
source-managed services from interactive, runtime-managed places while running
both on the same fabric.

## Workloads and placement

A **box** is a physical or virtual machine that contributes compute, memory,
storage, and hardware capabilities. Boxes are first-class from the start, with
support for different capacities, attached storage, power profiles, and
locations, including cloud hosts.

A **workload** is a named, isolated unit of compute. Examples include an
always-on household service, a project workspace for a person or coding agent, a
scratch environment with no project, a lightweight worker, and an always-on
agent that coordinates work across boxes.

Each workload runs on one box. The owner selects the box directly or uses
placement rules based on box traits such as capacity, storage locality, power
use, and fault isolation. Placement is visible in the workload inventory, and
state can stay local to the box. Transparent live migration and distributed
filesystems are outside the required scope. Box boundaries should contain
failures, resource contention, and compromise.

### Services and places

mer manages every workload and its exposed endpoints. The inventory identifies
each workload's kind and placement. Workloads fall into two kinds with distinct
state and ownership models:

- **Services** are reproducible workloads defined in signed source control, with
  pinned software, healthchecks, restart and upgrade policies, and explicitly
  separated durable data volumes. Source control is the single owner of a
  service's existence and configuration; mer converges boxes to match it.
  Changes, updates, rollbacks, and removals flow through source control
  (authored directly, proposed by agents, or submitted as commits or pull
  requests by a client). The control API exposes operational actions on
  services, such as inspecting health and logs, restarting, stopping or
  quarantining in an emergency, and opening a debug shell. If a box is lost,
  rebuild the service from source control and restore its data volumes from
  backup.
- **Places** are interactive, mutable compute environments—such as project
  workspaces, scratch environments, or ad-hoc trials—created on demand by the
  owner or an authorized workload under source-controlled templates and
  policies. mer's runtime state owns their lifecycle directly through the
  control API: creating, modifying, sleeping, waking, and deleting a place
  require no source control change. Places are not backed up into source
  control; durable work leaves a place through Git pushes or explicit data
  export. A place can last minutes or months and survives mer upgrades, but is
  not rebuilt from source control if a box is lost.

Both services and places can use any execution environment whose capabilities
fit them. Turning an experiment into a permanent service does not convert a
mutable place into a source-managed pet; instead, the owner backs up or exports
any data to keep and defines a new service in source control with its own
reproducible specification, healthchecks, upgrade policy, and durable volume.

## Execution environments

mer enforces the same contract for workloads in every execution environment.

- Authenticate and authorize access to exposed surfaces.
- Isolate workloads from the host, LAN, and other workloads by default. Enforce
  resource limits and explicit rules for inbound and outbound access.
- Scope grants and let the owner inspect and revoke them.
- Expose kind, placement, state, health, and output through the control API.
  Support operational actions for every workload, and direct creation,
  modification, and deletion for places.

An execution environment documents the capabilities it supports:

| Capability | Supported models                                                                                                                                                |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Execution  | Lightweight workers, application environments, or full computers with the owner's shell, tools, settings, sign-ins, and support for nested tools such as Docker |
| Terminals  | Persistent interactive sessions, on-demand debug shells, or environments without shell access                                                                   |
| Lifecycle  | Always on, wake on request or scale to zero, or suspend and resume with files and terminal history preserved and live processes restored where supported        |
| Storage    | Stateless execution, embedded state, separate durable volumes, or a mutable root filesystem                                                                     |

The initial release can support one or two execution environments. Additional
environments must meet the same workload contract.

## Identity, access, and clients

Users authenticate once per device and use that identity across authorized
surfaces. The owner can give their partner or other users access to individual
hosted services. Standard browsers can open those services without separate
per-service sign-in.

Workloads start with only the permissions explicitly allowed by policy. The
owner can grant any authority they hold, including deployment or destructive
operations. Grants must be easy to issue, inspect, modify, and revoke
immediately. Service grants are defined in source control; place grants are
issued and modified through the control API within source-controlled policy
limits. Any grant can be revoked operationally in an emergency. Actions taken
under a grant are attributable to the workload and the grant. Human approval can
be required for sensitive operations.

A coordinating agent is an ordinary workload with explicit grants. The core API
manages workloads and sessions. Agent status and coordination can build on those
primitives.

The owner controls mer through their own native clients, starting with desktop.
The clients support creating and managing places, operating on services (and
optionally submitting source-control changes for them), attaching to terminals,
and inspecting grants and workload status. Every control API operation is
available to native clients, CLI tools, and authorized workloads. Routine
administration uses these interfaces.

### Box foundation

Each box has a minimal foundation accessible only through the approved private
network. Inbound access from the LAN or public internet is blocked. Workload
policy can allow outbound internet access. Access to the host, LAN, or peer
workloads requires explicit permission.

The foundation anchors identity, device approval, and deployment source
verification. An out-of-band remote shell on the private network is reserved for
recovery when mer is unavailable.

## Product requirements

### R1. Understandable

An operator can trace a task to the smallest change that accomplishes it. Keep
responsibilities, state transitions, and invariants explicit. Minimize custom
code and integration work so the system remains understandable and can evolve
incrementally.

### R2. Declarative

Manage box configuration, fabric policies, templates, and permanent services as
code so the system can be audited and rebuilt from scratch. Manage storage
definitions, users, routes, and grant policies as code where possible. Places
are intentionally excluded from source control; only their templates and
governing policies live in code. Runtime data has its own durability and
recovery requirements.

### R3. Low friction

Creating and closing places must be fast enough for routine experimentation.
Places can start empty and require no project. Interactive terminals persist
across disconnects. Idle workspaces can sleep and wake so many workspaces can
stay available with low idle overhead. Upgrades preserve workloads. Use native
clients for control and standard browsers for hosted services. Reserve remote
shell access to boxes for recovery.

### R4. Secure

Assume any workload, agent, or credential can be compromised. Use isolation,
least privilege, and separation of privilege to contain failures. Authenticate
and authorize requests independently of network reachability, and fail closed.
Protect control accounts, signing keys, and upstream code. Make it possible to
inspect what is running and what changed, and to restore known-good declared
state.

The threat model prioritizes three harms:

- Theft of the owner's or their partner's private data.
- Abuse of compute or accounts for cryptomining, botnets, proxies, or unwanted
  API and cloud charges.
- Compromise of the owner's devices, code hosting, keys, or control accounts
  through a workload or box.

Likely vectors, in rough priority order, are known software vulnerabilities,
malicious dependencies or images, misled or compromised agents, takeover of a
root control account, and zero-days. Physical access or theft, hardware recovery
without backups, and well-funded targeted attackers are out of scope.
Ransomware-resistant recovery is a follow-on capability.

### R5. Efficient

Compare designs on workload creation and wake latency, iteration speed, and CPU
and memory overhead across heterogeneous boxes. Efficiency is a tradeoff
criterion with no fixed minimum.

## Release scope

### Day 1

- Model heterogeneous boxes explicitly and expose workload placement.
- Enforce private-network ingress, authenticated access on every exposed
  surface, and per-user access to hosted services.
- Enforce per-workload isolation, network policy, and resource limits.
- Manage all workloads through mer. Reconcile services from verified source
  control (with operational actions through the API), and require
  source-controlled policies and templates to authorize places.
- Provide scoped, attributable grants for actions mediated by mer and enforce
  revocation on subsequent requests.
- Rebuild services from source control and attach durable data volumes restored
  using external backup tools.
- Ship a native client with persistent terminals and fast place creation and
  teardown. Support routine operations without SSH. The architecture must be
  able to support many sleeping workspaces and full-computer environments.
- Require phishing-resistant control accounts, explicit private-network device
  approval, and pinned dependencies.

### Follow-on capabilities

- Add execution environments under the same workload contract, from lightweight
  workers to full computers.
- Deliver and manage credentials for workloads.
- Streamline standing up a service from work done in a place—including data
  handoff, starter service specs, and building and deploying custom services.
- Update and roll back individual workloads or boxes independently. Support
  agent-proposed updates through pull requests, with testing and automatic
  rollback. Keep development tools current, alert when security patches are
  overdue, and use a minimum age for dependency updates.
- Send logs and security alerts off-device, ideally to an independent cloud
  host.
- Manage backups and restores of workload data through mer. Test restores and
  store irreplaceable backups where workloads and boxes cannot delete them.
- Show whether agents are working, waiting, or done. Add structured
  coordination, monitoring, and agent-assisted triage. Support an in-workload
  browser the user can watch an agent operate.
- Expand sharing beyond the household. Add mobile management where useful and
  access to workload data from local tools.

## Open decisions

1. **Approval defaults.** Should destructive and deployment actions require
   human approval by default, with per-grant overrides?
2. **Signed commits.** Should Day 1 deployment already require signed commits
   from approved signers, or should that check follow the initial deploy loop?
3. **Suspend and resume.** Should full-computer places always retain files and
   terminal history across sleep and usually resume live processes? Services and
   workers can use always-on or wake-on-request lifecycles.
4. **Control resilience.** Must surviving boxes remain independently
   controllable when another box is offline, or can the first release use a
   designated primary control box?
5. **Initial rollout.** Should the first release run services on the homeserver
   and places on the devbox, or start on one box and add the second immediately
   afterward?

## Inputs for evaluating implementations

- Identify which resources each environment can isolate, including CPU, memory,
  storage, networking, devices, processes, identity, and the kernel.
- Compare isolation boundaries from language isolates and process sandboxes
  through app containers, system containers, microVMs, full VMs, and separate
  machines.
- Specify how sleep, copy, upgrades, backup, and loss affect ephemeral memory,
  local mutable storage, separate durable data, and source-controlled service
  and platform configuration.
- Map ingress, egress, and box-to-box access by actor and resource. Include the
  owner, household users, guests, workloads, agents, and the internet, as well
  as services, terminals, data, the control API, and secrets.
- Trace end-to-end flows for persistent terminals, native clients, and browser
  access to hosted services.
- Map concrete adversaries and attack vectors to the assets in the threat model.
- Evaluate against the two target boxes, their hardware limits, existing
  services, Docker and Nix workflows, agent workloads, and the complexity
  requirements.
