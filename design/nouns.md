# Nouns

> **Status: WIP.** Under discussion. Nothing here is settled until the owner
> confirms it.

The vocabulary mer is built on: what gets isolated, what holds authority, what
can be granted, and how a grant shows up. This is phase 0 work, on paper only.

## Foundations

The owner has stated these positions; they shape every noun below.

### Authority is constructed, not checked

For the system capabilities mer provides to a space (files, network, devices,
secrets), authorization isn't "check whether this is allowed, then do it".
Everything starts at the strongest isolation possible with the fewest
capabilities possible, and authority is _given_ by placing capabilities inside
the boundary. In the owner's words: "it isn't just check if this is allowed and
then do it. It's more doing it requires the check."

Example: if a space isn't authorized to see a file, the file doesn't appear in
it. It isn't denied; it isn't there. Granting access means working out how that
file then appears in the space.

So isolation and access control are two views of the same thing.

### Check-then-act still has its place

Some things can only work as check-then-act: web APIs, routing, identity. That's
fine. The constructed-authority model applies to the system capabilities mer
provides to spaces.

### Authority lives in the isolation boundary, never in agents

Anything that can reach a holder of authority can borrow it. The owner's
analogy: "if I have authority X and you are my friend, and I'm like, oh, you can
come with me, and I'll just do this for you. You also have the authority just
because you have access to me." So authority can only be enforced where there's
isolation, which means it has to live with the boundary, not with the agents
inside it.

### Many agents per space is fine

A space can hold several agents, as iglu allows, and spaces can have different
setups. Agents in one space share its authority.

## Consequences we've discussed

- **The core is a function from grants to an environment.** Instead of an
  allow/deny function consulted before each action, the authority core computes
  what a space's environment contains (which file trees are mounted where, which
  network destinations are reachable, which secrets the proxy injects, which
  devices exist). It's still pure and exhaustively testable; enforcement is
  realizing that environment.
- **Two forms of capability.** Most things can simply be absent from a space's
  namespace (files, routes, devices). Things behind a shared server (mer's own
  API, a file server serving several spaces) can't be made absent; there the
  capability is an unforgeable handle the space holds. Without the handle
  there's nothing to call, so "doing requires the check" still holds.
- **Changing grants means reconciling a live environment.** If grants define the
  environment, granting or revoking on a running space means converging it to a
  new desired state, which is the reconciler's job. Authority and
  reconciliation meet here.
- **Agents in one space are attributed, not separately authorized.** We can
  record which agent did what (and on whose behalf), but within a space agents
  are mutually trusted. To give agents different authority, give them different
  spaces.
- **Nesting gives attenuation.** A space could start a child space holding a
  subset of its own capabilities. That makes "agents can control agents, with
  less authority" structural rather than a rule to enforce.
- **Asking needs a door.** If ungranted things don't exist, a space can't ask
  for them by name. One broker that every space has (like Sandstorm's
  Powerbox) is where requests and approvals happen.
- **Revocation stops future access, not past copies.** Data already read may
  have been copied, and on Unix a file that's already open survives an
  unmount.

## Draft nouns

These are proposals to argue over, not agreed terms.

| Noun | Draft meaning |
|---|---|
| **Principal** | A person, identified by the IdP. All authority originates with a principal. |
| **Space** (name open) | The isolation boundary that holds capabilities. Services, scratch spaces and routines might all be spaces that differ in lifecycle, not in kind. Can nest. |
| **Agent / process** | Runs inside a space and has the space's authority. Identifiable for attribution only. |
| **Resource** | Something that can be granted: a file tree, a network endpoint, a secret, a device, a mer API operation. |
| **Grant** | Gives a space a capability on a resource: rights, an expiry, and whether it can be passed on (only ever as a subset). |
| **Capability** | How a grant shows up inside a space: a mount, a route, a credential injected by a proxy, a handle. |
| **Environment** | The computed contents of a space: a function of its grants and the box it runs on. |
| **Box** | A machine where spaces are realized. It offers isolation mechanisms above the floor. |

## Rejected

- **Check-then-act authorization for system capabilities**, meaning one module
  that answers allow, deny or ask before each action and enforcement points that
  apply the answer. Rejected because ungranted things should not exist in a
  space rather than be denied. (This was an early proposal by an agent; check-
  then-act remains right for web APIs, routing and identity.)
- **Authority held by agents.** Rejected because whatever can reach an agent can
  borrow its authority; authority can only be enforced where there's isolation.

## Open questions

- **Naming:** is "space" the right word, and does one noun really cover services
  and scratch spaces, differing only in lifecycle?
- **What does a space start with?** A root filesystem, a scratch directory and
  the broker door? Or truly nothing: WASM-based agents with no filesystem, or a
  library- or SQLite-backed one like Workers. What stops BYO CLI agents like
  Claude Code from running that way? (Also parked in `notes.md`.)
- **Live environment changes, both ways:** how does a capability granted
  mid-session appear inside an already-running space, and disappear on revoke,
  without restarting it? Or do changes only take effect on restart?
- **Where does asking happen?** Two candidates: at mediated crossings (egress,
  Git, MCP), where a request already passes through a proxy and can pause for
  approval; or through an explicit request to mer that materializes the grant
  on approval. Possibly both.
- **Durable actor identity:** is a workload itself the non-human actor, or is
  there a durable identity (e.g. Puck, commonplace) that survives restarts,
  moves between boxes, and routines that sleep? If authority lives in spaces,
  what does a durable identity own, and how does it relate to the spaces it
  runs in?
- **Who can grant?** Only principals, or also spaces holding a capability marked
  as delegatable? The second is what lets agents start agents.
- **Shared spaces:** if a partner's agent runs in your space, it runs with your
  space's authority and attribution records the partner. Does sharing a space
  simply mean mutual trust within it?
- **Where does a principal's authority live?** People aren't isolated in a
  space; they act through clients and mer's API (check-then-act). How does that
  meet the constructed model?

## Prior art

Plan 9 per-process namespaces; Fuchsia's component framework (a component's
namespace contains only the capabilities routed to it); WASI preopened
directories; Capsicum; Sandstorm's grains and Powerbox; object-capability
security generally.
