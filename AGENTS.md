# AGENTS.md

mer is a personal-scale, self-hosted, seamless, agent-native compute fabric.
Start by reading [`thesis.md`](./thesis.md) for the full vision and rationale.

> [!IMPORTANT]
> `thesis.md` is strictly human-written. Never modify it.

## How we work

We are building mer step by step so that its owner understands every part of it
and why it works the way it does. Speed is not the goal; understanding is.

There are two kinds of code, and the rules differ:

- **Prototypes** are written on request to explore an idea, test a mechanism, or
  answer a question quickly. They don't need prior discussion or full
  understanding. Keep them separate from production code, and never promote
  prototype code into production directly: what we learn from a prototype feeds
  the design discussion, and the production version is written fresh under the
  rules below.
- **Production code** is mer itself, and follows these rules:
  - **Discuss before code.** Design each module in conversation first: its
    purpose, its interface, and the alternatives. Write code only for what has
    been discussed and agreed.
  - **One module at a time.** Don't scaffold ahead or build parts of areas we
    haven't reached yet, even if it seems helpful.
  - **Propose, don't decide.** Suggest interfaces and designs with their
    tradeoffs; the owner makes the call.
  - **Small, explained changes.** Keep diffs small enough to read in one
    sitting, and explain what each change does and why.

## Notes & design docs

- **`notes.md` is the raw inbox / parking lot**:
  - When the owner mentions a good idea, tangent, or question worth revisiting
    later (outside what we're currently focused on), append a short, raw bullet
    to `notes.md` with a light topic tag (e.g. `[isolation]`, `[auth]`, `[ux]`).
    Don't formalize or expand it.
  - When starting work on a design area, check `notes.md` for parked items
    relevant to that area and bring them into the discussion.
  - Never treat anything in `notes.md` as decided, approved, or a requirement.
- **`design/` holds living design notes**, one doc per area:
  - Each doc states its status at the top: **WIP** (under discussion) or
    **Settled** (the owner has confirmed they fully understand and agree with
    what's captured).
  - Capture discussions in a WIP doc as they happen, so nuance isn't lost
    between sessions. Only mark a doc Settled after the owner confirms.
  - Docs are freeform, but keep the reasoning and what we rejected, not just
    conclusions; otherwise rejected ideas get re-proposed.
  - Never edit a design doc to match the code. If the implementation drifts
    from a design doc, raise it with the owner.
  - Settled docs capture current thinking, not rigid law; they stay revisable
    through discussion as we learn.
- Both `notes.md` and `design/` are committed to the repository.

## Goals

Keep all of these in view as we design so early choices don't box out later
ones:

- Unify declarative services ("cattle"), mutable scratch/agent spaces
  ("semi-cattle"), and lightweight routines across a small fleet of
  heterogeneous pet boxes (Linux servers, Mac Minis, intermittent laptops, cloud
  VMs).
- Multi-user (owner, partner, friends) with phishing-resistant human identity
  and first-class identities for agents and workloads.
- Fine-grained, revocable, delegatable access control paired with isolation
  matched to the threat model — including keeping raw secrets out of untrusted
  sandboxes via proxies.
- Cross-box storage and controlled artifact/preview sharing.
- A delightful native client that erases the local↔remote seam while keeping BYO
  agents (`claude code`, `codex`, `opencode`, `pi`, `agy`, `openclaw`, etc.)
  first-class.
- Automated, low-friction operations without babysitting ad-hoc scripts.

## Non-goals

Not high availability, not thousands of boxes, not clearly hostile tenants, not
a CI or build system, not source control or package management, and not an agent
of its own. See the thesis for details.

## Principles

- **Understandable over clever:** Build small, deep modules (in John
  Ousterhout's sense) that one person can hold completely in their head.
- **Vanilla & incremental:** Fit into whatever OS and filesystem a box already
  runs. Do not mandate NixOS, Btrfs, or a specific host layout; treat things
  like CoW filesystems, Nix environments, and KVM microVMs as optional
  capabilities a box can offer, not prerequisites.
- **Own the model, borrow the mechanisms:** mer's own ideas — actors, grants,
  workloads, reconciliation, placement — are built in-house, simply, on
  libraries. Security-critical and undifferentiated mechanisms are always
  borrowed, never hand-rolled: cryptography, human identity (an external IdP
  like Kanidm), sandboxing mechanisms (namespaces/seccomp via tools like
  bubblewrap or crun, VMMs, Apple's Virtualization framework), the transport
  mesh, and terminal rendering (`libghostty`). A module's interface can be
  entirely ours while the mechanism under it is borrowed.
- **Authority is constructed, not checked:** For the system capabilities mer
  gives a space (files, network, devices, secrets), a space starts at the
  strongest isolation with nothing in it, and each grant makes something exist
  inside it. An ungranted file isn't denied; it isn't there. Isolation and
  access control are two views of the same thing. Check-then-act is still right
  where nothing else works, such as web APIs, routing, and identity.
- **Authority lives in the isolation boundary, never in agents:** Anything that
  can reach a holder of authority can borrow it, so authority can only be
  enforced where there is isolation. Agents in the same space share its
  authority; to give agents different authority, give them different spaces.
- **An isolation floor, then shapes:** There is a weakest isolation mer will
  accept on any box. Above that floor, boxes advertise the isolation
  capabilities they offer, workloads declare the shape they need, and placement
  matches them. An optional capability never silently means "not isolated".
- **Stay flexible:** Beyond these goals and principles, nothing is carved in
  stone. Module boundaries, technical choices, and build order will evolve as we
  design and learn.

## Vocabulary

The vocabulary is being worked out in [`design/nouns.md`](./design/nouns.md)
(WIP). Until it's settled:

- Authority belongs to isolation boundaries (spaces), not to agents.
- **Workload:** _what runs_ — a service, a scratch space, or a routine. Don't
  use "actor" for a kind of workload.

## Design areas

Loose starting buckets to work through one by one (expect them to merge, split,
or reshape as we go):

- Authorization & grants (what a space is given, and who can give it)
- Isolation & execution (enforcement inside a box)
- Workloads & reconciliation (services, scratch spaces, routines)
- Network crossings (egress, secret proxies, previews; enforcement at the edge)
- Storage & sharing across boxes (enforcement at the file server)
- Sessions, BYO-agent affordances & native client
