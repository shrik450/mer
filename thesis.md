# The Thesis for Mer

> [!NOTE]
> This doc is entirely human written. Agents are forbidden from writing in it.

I am building mer. Mer is a

Personal scale: for you, your friends and family, with a low-digit, worst case
few dozen devices on it, making the most use of a few pet-class devices;

self hosted: on _your_ devices;

agent native: defines and gives identities to agents, and also lets you control
agents as workloads and gives them the capabilities to control the system and
other agents just like you can (if you'll let 'em!);

seamless: bridges your interactive, client devices (like a laptop) and always-on
"boxes" such that the experience feels local to your client device;

compute fabric: makes a controlled "computer" out of all your compute, storage
and networking so you can give access to any and all of those to many
semi-cattle workloads and agents in the _shape_ they need

with a _delightful_, native user experience.

This document aims to lay down the thesis I have in mind as I'm building it.

> [!NOTE]
> Quick update as of 2026-12-04 08:31: Rex is now public and Mitchell Hashimoto
> mentioned on HN that part of the business model for Rex is going to be access
> control for businessess, which subsumes a huge part of my thesis too! I think
> Rex is probably going to be the solution I'm reaching for here in ~some time.

## Personal Scale

Mer is driven by my needs running personal scale workloads on personal scale
hardware. Since "personal scale" is the core idea I'm building on, I will start
by characterizing it.

I define personal-scale as belonging to one person or a small group of people
who are operating it at a small scale, often for non-commercial reasons. This
can be one person running a homeserver on a VPS, a family with a self-hosted
system in their basement, a group of friends sharing the cost and utility of a
bigger box with a few GPUs, or a micro enterprise hosting or renting their own
compute for internal usage.

But why do you need compute anyway? Why not just personal devices? I won't bore
you with the reasons for self-hosting at the personal scale, such as privacy,
control, reducing your dependence on services and lowering your long-term cost.
You can use them for a mix of hosting services that you or your group needs,
e.g. a forge, some personal tools, a note service; remote development, where you
have "bursty" loads of writing and running code, builds or jobs; and storing and
retrieving files off your personal devices (like a NAS). And if you share the
compute, you can split the costs across a few people!

A key constraint of personal scale is that you are limited in resources. This is
both money, which constrains what hardware you can get; and personnel,
constraining your operational capabilities. The upside is that personal scale
has fewer requirements. Your workloads, and compute needs, are relatively small:
a few dozen CPU cores, a few hundred GB of memory, a few TB of storage, maybe a
few GPUs. You don't have many obligations, such as SLAs, and your threat models
can be much simpler.

At that scale and for those purposes[^1], a giant cloud provider like AWS[^2] is
likely not cost-efficient. They're more meant for easy scale-up and scale-down
style workflows. If you use them, you're likely overpaying for compute vs buying
and operating your own, or even renting a VPS or dedicated server. I did the
math on this for my own needs and the payback time on owning and operating the
hardware was in \<5 years, a very reasonable timeframe for most people.
Therefore, I think personal scale ought to be self hosted, ideally on-prem or
colocated, but maybe as VPSes or on dedicated servers like Kimsufi.

[^1]:
    I strongly believe that this will apply even for mid-scale companies running
    services, but that isn't the concern here for other reasons.

[^2]:
    You _might_ be able to get away with using Cloudflare Workers or AWS
    Lambdas, but only if they can fit your workflows fully, and I don't think of
    them as general solutions to all workload needs you will have.

Because you're buying these things with limited budget, you don't get to be
picky or buy at scale. You get a mini PC or NAS here, a used tower there, a mac
mini for macOS specific workloads and so on. And you need to utilize the compute
on your laptops or gaming PC or other such things, and those devices are not
always online; they "come and go".

And since you have limited compute that you're operating, you need to use it for
_all_ of your needs, instead of having separate boxes for separate needs. You
are also more sensitive to waste. A service taking too much of your limited RAM
is more concerning to you than it is to e.g. Shopify.

In short, instead of tons of "cattle" class devices, you have a small fleet of
"pet" class devices.

The other constraint - personnel - is also very important. You have very few
people working on ops - often one - and none full time. You have to make
tradeoffs based on that to maintain your sanity. Any friction is lethal: if you
can't do it easily you just won't do it. You also cannot afford to have to
recreate state by hand; you're not getting paid to do it. The alternative to
things being easy and immediate is decay and the system not being used at all.

Therefore, you're a lot more sensitive to user experience. Industries or large
companies can force their employees to do a lot of things, but on your own time,
for yourself, it's hard to convince yourself to work around issues, put up with
friction and manually maintain systems.

Typically, despite all the simplifications we just made, the "costs" (both
monetary and operational) of doing this have not been worth it. However, agents
have changed the underlying needs, by adding a lot more personal scale workloads
that use them:

- Self-hosting services is more useful, as you can work through the
  configuration or setup costs more easily with agents, and create bespoke
  services that meet your needs much better. Often, the hosted service can be
  even be ephemeral or short-term, like a trip plan for a single trip that you
  put up as a site to coordinate.
- If you're using agents heavily - whether for personal day to day use, like
  OpenClaw/Hermes style or for development - you need a way to keep them running
  outside your laptop, which can turn on and off at the drop of a hat.
- If you're doing this much, you probably also want routines that run at certain
  times or on certain events, which also need higher availability than a laptop
  can provide.

In short, my workloads range from cattle (the hosted services) to semi-cattle:
scratch spaces, agents writing code with state, a short-term hosted service that
an agent threw up.

## What is the gap?

Let's start with the simplest solution. You put all of your boxes on tailscale
(or a VPN of your choice) and give yourself and your group SSH access into them.

### For agent workloads

The biggest issue you run into when you start doing that for development is the
seam between your "client" and the "remote". You have to deliberately share
files between them using tools like scp or rsync, and you have to deliberately
bridge ports using SSH. This makes it annoying to work on the remote, and often
you'll start something locally, then hit a point where you need something to run
on the remote and manually switch it over. This adds a lot of friction, and
often forces a "develop on local until you need the remote" approach, which
underutilizes your hardware. Compare that to proprietary services, like Claude
Code on Web, where it's super easy to start and work on the remote and keep
things remote.

For the agent-driven and scratch workloads, using bare machines is also really
limited. The proprietary, subscription-based services are pushing the envelope
of what you can achieve with agents. Think the Claude app and Duet, ChatGPT Work
and Dots, Grok Bot, Muse and many more. For the average use case - ask a
question, make a recipe, plan a trip, organize your mail - they're super useful,
and with the more advanced ones you can even accomplish coding tasks and host
small tools. Many of my coworkers have found using Claude empowering: they've
built small tools and jigs to do their work better and they never have to think
about the infrastructure.

So what options do you have for agent workloads on your boxes? At least for
coding, you have tools like Herdr, Rex, T3 Code, Coder - this space has been
really popular and hotly contested. that work on your boxes, but mostly solve
this problem for coding-shaped tasks. You work in terminals, or on projects with
worktrees. If your workloads fit that shape - i.e. you only ever create
ephemeral worktrees on projects and work on them until they're shipped - they're
pretty good. They won't (always) help you host services or control access for
multi-user, and if you want to just hop on and ask a question they will actively
make things worse at times, but they've decided not to solve that niche so I
can't blame them. They're just incomplete for my needs.

But the biggest issue with these solutions is that as soon as you step into
running agents and sharing your devices you really need a threat model. You
don't want agents going rogue and exfiltrating your keys, and you don't want
your private data being leaked to your friends as they're using it, and you want
to have reasonable backups and things like that. You want to be able to control
what your services and agents have access to, and just SSH or UNIX users aren't
enough to do that. I believe the only true solutions to this trust problem are
isolation and access control. More on that later.

### For hosting services

On the SSH + VPN side, you can easily host services with many different simple
solutions, my favourite being podman quadlets. While agents have lowered the
effort required to manage them, it hasn't gone to zero either. My experiments
with agents managing services led to sloppy scripts that often failed subtly or
had issues keeping my services up to date or reproducible. When things failed, I
still had to build my own observability. I couldn't afford to go all-in on
agents watching my systems and automating management at all times, and their
sloppy code made me lose trust in the scripts, so I had to babysit agents into
managing my systems.

The better (if more complex) solutions here are self-hosted PaaS (like Dokku),
or a good programmatic reconciliation system (like K3S with Flux). Even with
this setup, agents can handle the fuzzy stuff (such as writing the service
declarations) to keep the ops requirements low.

These solutions are fine, but they're also pretty single-purpose. They can host
and manage your services, but your semi-cattle needs are out of scope. For
example, Kubernetes can't make your on-and-off client devices part of the
fabric, it doesn't have first-class support for mutable scratchspaces, and it
doesn't bundle in per-actor, fine-grained grants to storage or networking.
They're also not very fun to use, and feel very much like the kind of tools you
ought to get paid to use.

### The shared gap

I believe that you can do cattle-class loads well if you can manage semi-cattle
workloads well, as cattle loads can be treated as semi-cattle loads that are
declared and must conform to that declaration. So, a good system can unify these
two loads and make them both trivial. But beyond unifying these two classes of
workloads, I'm also left dreaming about some of the cool features and that large
enterprise solutions have, and which I think are useful at personal scale too:

- Access control is awesome, especially when applied to agent work too. I want
  my documents agent to have access to my documents, but not all the others.
  It'd also be nice if I could give selective access to some documents or to
  other services. This ties into isolation too. I think of access control more
  broadly than it is usually defined - for example, agents shouldn't be given
  access to keys and secrets and access to those should ideally be through
  proxies.

- Isolation protects against my threat model a lot better. If an agent goes
  rogue, it shouldn't be able to access everything (see above), or affect other
  agents and users. If there is a vulnerability in one of the services I host,
  isolation reduces the risk of that turning into a full-scale breach. Once
  again, I think a better view of isolation goes beyond the usual definition and
  ties into access control. Access control shouldn't just be "check and allow";
  you should isolate to the level of access granted as far as possible.

- Seamless control over your compute, storage and networking means you can have
  a variety of boxes and agents or services running on one can reach into the
  other, so you can place your storage and your workloads where they make sense.
  Your mac-only software running on a mac mini can still use your NAS storage to
  work, and kick off agents on your homeserver. Seamlessness is what makes
  access control and isolation not be huge annoyances.

- Automating management makes it so much easier for you to do all of this. You
  can't manually run routines or check the outputs every week, you need a system
  that can do all of those and only escalate to you when it is critical.
  Declarative management also helps recover from disasters and handle more boxes
  coming on.

- Multi-user/tenancy with an IdP makes this so much easier to share without
  having to do tons of manual effort and teaching less technical/infra savvy
  people.

Most importantly, I think a true solution here could be unified - it does all of
these things for all of the classes of workloads I'm talking about - without
being overly complex or "kitchen sink". I think of it as making a unified
computer out of all your computers, and being able to manage all of its
"processes" like an OS. You have some process that are "dynamic" and run
interactively, like agents and scratch workloads, and you have some that are
declared as services, like you would with SystemD units. You can create users
and share files between them, and use networking and process isolation to
isolate workloads. These are all just analogies - the actual technical solutions
are a little more complex as we're bridging computers - but I think they make
the point that a common solution isn't really out of the ordinary or a pipe
dream.

That's also why I have intentionally skipped over solutions like Fly Sprites or
exe.dev. Sure, you can get burstable microVMs for agents - but they don't solve
_any_ other problems, and you basically end up back at "boxes over SSH" anyway.

A really cool point of comparison here is Google's ax - they've built an agent
native system on top of kubernetes that does a lot of these things already. My
big problem is that, as is typical of Google's open source efforts, ax seems
like it's built for Google and only incidentally open source. It's designed for
fleets of hundreds or thousands of devices on kubernetes, and it doesn't really
care about "user experience" and selective grants, as Google can make other
google-internal services do that.

That's the main problem with the enterprise solutions for these; they aren't
built for personal scale. They can just throw compute at problems, they work at
ridiculous scales, they can ignore your client devices or use them as "thin"
clients, and they make tradeoffs against things you care about to work at scales
you don't care about. Their definitions of these features are not complete to
reduce the friction and increase the joy for a user at the personal scale. Most
importantly, you can tell that they don't think that all of these issues ought
to be solved by a single solution, as they can just throw multiple solutions
with their own dedicated resources at different problems[^3].

\[^3\]: I am generally very sympathetic to the UNIX philosphy of many small
things instead of a big thing, but I feel like applying that to the OS itself
makes things worse and drops opportunities to unify capabilities.

### What would this look like?

I think that's the gap: we don't have a good, easy to use solution that can
place cattle and semi-cattle workloads on a few pet-class devices, and give you
great control and a delightful experience on the user clients that come on and
off. Here's what I think an ideal would look like:

- My partner or I can spin up a scratch workspace, work with an agent on a large
  dataset she has stored on any of the computers, and when that's done give the
  other controlled access to an artifact or preview of the results so we can
  collaborate;
- I can manage my services declaratively but make it easy to see what the status
  of each service and perfor routine maintenance. but more importantly, I can
  share the storage between these things, my other workspaces and agents;
- I can spin up agents or workspaces and they access only what I grant them;
- My partner and I can have dozens of workspaces open and scale them up and down
  as we like so we can use our capacity as much as possible, using isolation
  primitives and shapes that are suited to the tasks we're doing;
- All of this must be fast, trivial and managed with phishing resistant
  identity;
- All of these with an experience that is almost indistinguishable from creating
  worktrees or tabs on your own local device, with a delightful native app
  erasing the difference between remote and local except when that distinction
  is useful for other reasons.

I really emphasize delight, but it's hard to define, and depends a lot on
product vision. But fundamentally, I don't think a good infrastructural solution
needs to have only a CLI interface that you have to chuck agents at to make use
of. A native app that works just like your current terminal multiplexer or
development environment, but bridges the gaps so you can start and stay
remote-first or use your laptop as you would any other part of the network, is
what I'm looking for.

## Why Now?

Of course, to anyone reading this who has some background in systems it's
obvious that I'm not nearly the first person to hit upon this need. Plan 9 was
famously built to blend local and remote, and Sandstorm had many of the access
control systems I talk about. Why do I think this will succeed now?

Part of it is chutzpah: I think I can just do it! But also part of it is that I
think the moment has changed, and with it, some of the issues and critique of
those projects have too.

- Agents can tolerate higher latencies, and in fact given the latency of LLM
  calls it's fine if file access is slower.
- We've built tons of fundamental infrastructural primitives along the way that
  have explored the space of the sub-problems and has made these tasks easier.
- I think a reasonable solution that is tailored to these needs - and not
  general - can be succesful.

But - and this is an important but - this thesis has stayed awy from discussing
techincal choices or implementation details for an important reason. This is
more or less half a thesis: I'm not laying out an implementation plan, just what
I believe it should look like. That in many ways is the biggest risk here.

## What it shouldn't be

Every vision is made clearer by explaining what it is not, so to be clear:

1. Mer will not aim to manage source or revision control and package management.
2. Mer does not aim for high availability, to scale up to thousands of boxes,
   clearly hostile tenants etc.
3. Mer is not necessarily a build system or CI, but you _can_ make it run CI- or
   build-shaped workloads. It's just not solving the interface side of that
   problem.
4. Mer doesn't build its own agents; you bring your own: claude code, codex, pi,
   agy, opencode, any other agent.
5. Mer isn't intended to be a commercial solution. It is built for my needs, and
   I anticipate other people will have these needs too, but I don't think there
   will be enough for this to be a widely-used commercial solution. That's fine!
   We're all having fun with agents :)

## The Thesis

In summary, I think there's a great opportunity to build a product that stitches
together all the hardware a small group of people use. It should be able to
orchestrate compute, storage, networking, identity and agents to give you total
control over your hardware with a delightful user experience - like an operating
system across all your computers.

With agents, personal scale now has a pressing need for hardware scale. I've
always _wanted_ to have remote boxes to develop on, but with agents, I _need_
them. But because the only places where remote boxes have been a necessity have
been large enterprises for development and hosting workflows, pre-agent
solutions like kubernetes are mostly designed for that.

At the personal scale, you can't afford to have single-purpose boxes, so you
should be able to self-host on them. While in the past self hosting was less fun
and potentially not as useful, with agents that's become a lot more useful and
easy. Instead of your agent compute fabric fighting for room with your
self-hosting compute fabric, the same solution that distributes your agent
workloads should also distribute your hosting workloads, and make it easier for
your agents to do that management reliably.

I think there's a brutal gap in this space right now. Your only choice, if you
also have my needs, is to cross the chasm of setting up K8S and configuring it
and using its frankly opaque interface and then bolting on dozens of other
solutions to handle things like preview environments and so on, and then you're
maintaining a fragile patchwork solution with a terrible user experience that
you basically have to use agents to drive at great friction.

And that's the gap I'm aiming to fill with mer.
