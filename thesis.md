# The Thesis for Mer

> [!NOTE]
> This doc is entirely human written. Agents are forbidden from writing in it.

I am building mer. Mer is a personal scale, self-hosted compute fabric, and this
document aims to lay down the thesis I have in mind as I'm building it.

Mer aims to bring together all of the compute and storage you have - from your
laptop to your devboxes and cloud VMs - into one seamless fabric that you can
run anything - services, agents, experiments, scratch - and do so in controlled
and isolated ways.

## The Story

If you want to understand why I believe there's a gap here, it might be helpful
to hear how I ended up here in the first place. This story is long and rambly,
and the thesis and vision I have don't require it per se, so you can skip it if
you'd like.

<details>
<summary>Click here to read it</summary>
The story starts with me getting a homeserver. It is a beelink mini pc, with an
n100 and 16GB of RAM. I got it in mid-2024, back in the era when these storage
and RAM were cheap and these cost $150 new.

My first goal with it was to do a little bit of self-hosting and on-the-side
learning; I set it up with proxmox and hosted a few services on it, like
jellyfin and a couple of services I had written personally. Then I got 5TB of
storage for it and used it for backups and a scratch space. Stuff like playing
around with distros to understand the differences, or running one-off scraping
jobs that didn't depend on my laptop, etc.

By this point the self-hosting side had died down - I realized that I didn't
really care about most self-hosted services. There are a few flagship
self-hosted services, and they didn't seem like any of them fit a need for me:
Jellyfin was worse for my needs than streaming, I didn't care about pi-hole, I
didn't have a smart home for home assistant to make sense, none of the
self-hosted bookmarking tools worked the way I wanted them to and I didn't have
the time to keep developing my personal services. Beyond those use cases, when I
looked around for what people self-host I saw that the main point was mostly
building cool dashboards. I guess that's fun but I didn't want to do it, and so
after a while I quite literally did not know my homeserver had turned off for a
whole month until I tried to SSH into it once for a throwaway experiment. It was
also a pain to hand-manage it and not even realize things were going wrong.

Then the agents came.

It's worth remembering that despite agents being a thing since early 2025 and
getting really good in late 2025, it was Opus 4.8 (Feb 2026) and GPT 5.5/6 where
things got to the point where I could just do things and expect an agent to get
it right. This led to an explosion in my productivity *and* ambition. For once,
when I wanted to do something, I did it and got it done. This also led to more
things from the paragraph above suddenly being not true. I could get a ton more
done in building my own services, so all of a sudden I had a few that were
awesome and worked like I wanted to, and I could shape them to be perfect! Other
services, like home assistant, made sense as I moved to a bigger place and I
need Zigbee or MQTT. And I got into a relationship, and some of my partner's
compute needs could be very easily solved by using a remote scratch spaces the
way I'd used my homeserver. And as agents got better and better at running on
long tasks autonomously and configuring and managing servers, both my need for
scratch spaces and the capability I had for managing them grew.

This meant I had to come back to the homeserver more seriously. At this point, I
re-evaluated what I wanted with it. Previously, I'd used proxmox because my main
goal was self-hosting, and I wanted to ensure isolation between the services as
they were fundamentally "untrusted" code. I primarily used LXC for services as
they were lighter-weight than VMs and helped me get more out of the limited
resources I had. But when my main goal was scratch spaces and agents, I needed
state, and that meant proxmox would actively fight me and my limited compute
would be more split between each task. So I wiped proxmox, and installed fedora
server as it was more up to date than debian, and had robust security and a good
package ecosystem.

This worked pretty well for me, and in many ways *still* works for me. To ensure
my config was more consistent between my laptops and the homeserver, I leaned
hard into storing my dotfiles with chezmoi and using mise as a universal package
manager. I built much of commonplace working with agents on the homeserver, and
hosted it right there. I also used agents to set up all the services - and obs -
on it, and they naturally drifted towards a "the scripts declare the target
state and reconcile towards it" pattern as I added more of them. With rootless
podman, I got a great mix of least privilege + defense in depth on the
"untrusted code". This was nice!

And along the way, as I realized that using chezmoi/mise like this is a pain, I
migrated my config to nix to get declarative setup perfect across my many
devices!

But as I started using the remote, the regular pitfalls about working with
remote compute hit me:

1. I couldn't access the files and the ports on the remote server trivially.
   This required an SSH proxy, or copying files. Especially when working on the
   design for commonplace - which is super idiosyncratic - it really dragged
   down the feedback loop.
2. Working over SSH is a pain. You either have to use VS Code, which I hate, or
   you have to deal with the many idiosyncrasies of terminals over SSH, like not
   being able to paste images into Claude etc. some of these I was able to hack
   around with agentic elbow grease, but I was never happy with it.
3. While agents are good at writing code, they still produce tons of slop.
   Especially in the service declarations etc I found that they frequently wrote
   really bad reconciliation scripts or health checks. This meant that any
   routine maintenance basically *had to* go through agents, and they had to
   babysit everything until it worked. I was a full major version behind on a
   service because an agent wrote really bad code to find what the latest
   version of something was!
4. Because everything was hand-rolled, I also didn't have good observability. I
   did have logs and metrics and whatnot, but I couldn't easily go see the state
   of all services, whether there was something I should know about, and then
   quickly take action on stuff like bumping versions. This reason is a little
   weak - I'm sure with some agentic elbow grease I could've thrown together a
   dashboard - but I want it to be delightful, not just functional.
5. I felt nervous about giving my partner direct access to the box. I trust her,
   but she is not technical enough to understand when her agents are doing bad
   things, and giving her a non-root user would probably not be enough - she has
   her own tech stack and I'm sure they'd need packages and tools that I'd have
   to sign off on. And privilege escalation exploits being a dime a dozen
   (including one with tailscale SSH recently!) I just didn't feel comfortable
   letting her agents run wild in my system. At this time, I had seen GPT models
   be excessively agentic and take initiative to do "bad" things to get access
   they didn't have.
6. The above applies to my agents too! There's a constant tension between
   letting my agents be useful and giving them access. I don't want agents
   running wild, but I definitely need them looking at multiple projects or
   being able to make configuration changes. The single fedora box does a great
   job at giving the maximum access, but I couldn't control how isolated I
   wanted my agents to be.

However, this was still such a good experience that I bought my devbox: a used
HP Z tower with an i7-10700 and 32GB of DDR4 RAM. This gave me the bulk RAM to
do things like have heavy rust builds, many agents and VMs for isolation if I
wanted to. But this only amplified the problem with having remotes and working
seamlessly across them. And this exposed a couple of different problems:

7. When I worked on commonplace on the devbox and needed to deploy it to the
   homeserver, it was *aggravating.* To correctly place the compute, I would
   build images in the devbox, and push them to the homeserver, and then bump
   versions in the homeserver (an already finnicky process.) The only reasonable
   solution was to have agents do it, which works but is a lot of friction. If I
   did end up moving more of the building to GitHub managed CI, but bumping
   versions and managing the services was still high-friction. This single
   handedly made me pace my work on commonplace and other planned services more.
8. And, when I went on to try to do many things in parallel like I do at work on
   my personal laptop, all of these problems are compounded again. I have to SSH
   jump to many different ports and manage those services, be mindful about
   killing ones that have been going on too long etc.

As agents got good and did more of the setup work, the friction and bottleneck
moved to management and resolving these issues. I don't have the kind of tokens
to be an agent-maximalist and let them autonomously fix these things, so I have
to manually log on and ask agents to do these things. This isn't scalable.

Of course, standard solutions for these things exist:

- There are many tools to build URLs for preview environments on remotes. The
  OpenCode people have a good one.
- There are many tools for working with agents on remotes, like herdr, t3 code,
  and now rex etc. That try to bridge the gap in a few ways. They're fine, too.
- You have better ways to manage services, like using Kubernetes or a
  self-hosted PaaS.

If you find enough tools, you could potentially build a patchwork of them that
bridges all of these gaps, right? I've tried a fair few of them over the past
few months. The port to URL reverse proxies are fine, but bridging them with an
IdP is more complex and support is spotty. The remote-friendly Agent DEs, like
t3 code and coder, are very focused on projects. Others - like herdr and rex -
solve some problems but not others, and don't aim to solve them all, so I still
use them. I even drafted a full migration to nixOS for my boxes, with the
homeserver hosting "services" that are declared in K3S/Flux with headlamp for
the UI, etc. But something felt like it wasn't perfect, and that side came from
iglu.

Starting with Opus 5.5, agents became even more capable at vibing up impressive
software. Before that, having faced this problem before, I thought of a solution
I'd called *Biot*. Biot was a self-hosted Agent DE, a version of Amp's Orbs
product that you could host and use yourself with any agent. The idea was that
you would declare environments in nix, and have a system create rootless podman
containers with the nix environment initialized and ready to work with an agent
inside them. It also bundled in preview proxying: instead of using ugly ports,
you could get a proper URL with IdP protected auth. It _worked_, but since I'd
vibed it without a coherent vision and with weaker models than Opus 5.5, it just
wasn't delightful or functional. It was very inflexible, and forced you into a
non-intuitive flow. Despite spending a couple weeks letting agents rip on it, it
just wasn't coming to a close.

But with Opus 5.5, and the learnings from Biot behind me, I could give it a
serious, different shot. I called this one iglu (because you could "freeze" and
"thaw" workspaces to have dozens of them at a time), and iglu more than worked:
it is very usable. You can quickly create a workspace built with nix, the agent
already has a few shared directories so your claude code sub was already logged
in, the project was already cloned and it can even proxy a browser to you. It is
solid; I got a lot done on it!

Iglu has a few flaws. It's pretty slow, it took on the order of a minute to spin
up a workspace in some cases. Some of the architectural decisions I made up
front were bad; I _was_ vibing it up and went "uhh do that I guess" on a lot of
things and led to it being very inflexible in many ways - it *needed* Incus and
btrfs and nix in a certain way, which is what made it so slow. Not everything
needs a full fat container, and why can't I just use one container across a few
projects? Its web UI was also full of jank and I didn't put a lot of work into
it. These are all problems I can solve by iterating on iglu, except the
architectural one they're not *fatal*. And the architectural one doesn't mean it
doesn't work.

So in the infra migration, my split was: the devbox is an iglu host, with iglu
running incus containers there. The homeserver is a homeserver, running K3S.
This sounds good, but has its own glue (I have to maintain both the nix for
nixOS and kubernetes YAML), and its own infrastructural costs (the control plane
is heavy!). I'd considered keeping everything nixOS only, but K3S added a lot of
useful properties for a system like this.

But why can't I spread my entire compute - the homeserver, and the devbox, and
any future machines I buy - more evenly, so I don't have to have this arbitrary
split? My devbox has tons of storage ports so I could fill it with inexpensive
drives, but the homeserver doesn't; why can't I store heavy data in the devbox
while a service in the homeserver uses it?

And iglu made me dream: it made me think "Wait, why can't I just host my
services on iglu? If everything was in iglu, I could use my compute and storage
flexibly!". So when I saw the results of my infra spike to build the nixOS + K3s
system, I realized that much of my service issues can be solved by any system
that can take a declared state and reconcile to it; but now I have 2: k3s and
iglu. However, K3s can't do all of what iglu can; it's not meant to make mutable
scratch spaces that can be thrown away when I'm done. Why can't I lean more into
one direction?

</details>

## Personal Scale

My conception of mer is a solution of my problems working with personal-scale
compute and workloads. Therefore, I'll start by characterizing what
personal-scale means.

I define personal-scale as belonging to one person or a small group of people
who are operating it at a small scale, often for non-commercial reasons. This
can be one person running a homeserver on a VPS, a family with a self-hosted
system in their basement, a group of friends sharing the cost and utility of a
bigger box with a few GPUs, or a micro enterprise hosting or renting their own
compute.

A few properties fall out of that scale:

- Your compute needs are relatively small. You have a few dozen CPU cores, and a
  few hundred GB of memory, maybe a few GPUs.

- At that scale, a giant cloud provider, like AWS is likely not cost-efficient.
  They're more meant for easy scale-up and scale-down style workflows. If you
  use them, you're likely overpaying for the compute vs buying and operating
  your own, or even renting a VPS or dedicated server. You _might_ be able to
  get away with using Cloudflare Workers or AWS Lambdas, but only if they can
  fit your workflows fully.

- You're buying these things with limited budget, so you don't get to be picky
  or buy at scale. You get a mini PC here, a used tower there, a mac mini or
  studio when that makes sense, etc. And you need to utilize the compute on your
  laptops and gaming PC or other such things, and those devices are not always
  online; they "come and go".

- Since you have limited compute that you're operating, you need to use it for
  _all_ of your needs, instead of having separate boxes for separate needs. You
  are also more sensitive to waste. A service taking too much of your limited
  RAM is more concerning to you than it is to e.g. Shopify.

- You're likely also not super concerned about high-availability. While
  companies selling services to other companies have tight SLAs and sell
  reliability (unless you're GitHub :)) You're most likely OK with some uptime
  loss, especially if it can happen after hours.

- You also are likely the only full-time ops person, or are sharing that
  responsibility. You make tradeoffs based on that to maintain your sanity. Most
  things need to be automated, or you just won't do them reliably. As your
  heterogenous boxes come on, or a box fails, you may take a little longer to
  recover, but it shouldn't require recreating state by hand.

- Your threat model is also different. You're unlikely to be the victim of a
  targeted attack, and you don't have lots of semi-trusted or even hostile
  people using your network. You're more concerned about an attacker probing
  your system, using your compute as part of a botnet, exfiltrating your keys
  and data, or holding your data ransom. With agents, your threat model also
  includes an agent misbehaving or being prompt-injected into being hostline. If
  you're also inviting your friends and family on your system, you'd like some
  isolation to be safe.

- You're a lot more sensitive to user experience. Friction is the killer of your
  goals: you're busy with other things, every thing you have to work around or
  do manually makes it less likely you'll ever do it.

In short, instead of tons of "cattle" class devices, you have a small fleet of
"pet" class devices.

Typically, despite all the simplifications we just made, the "costs" (both
monetary and operational) of doing this has not been worth it. However, agents
have changed the underlying needs, by adding a lot more personal scale workloads
that use them:

- Self-hosting services is more useful, as you can work through the
  configuration or setup costs more easily with agents, and create bespoke
  services that meet your needs much better.
- If you're using agents heavily - whether for personal day to day use, like
  OpenClaw/Hermes/Muse style or for development - you need a way to keep them
  running outside your laptop, which can turn on and off at the drop of a hat.
- If you're doing this much, you probably also want routines that run at certain
  times or on certain events, which also need higher availability than a laptop
  can provide.

For more direct examples, here's the kinds of things I do or want:

- I host many services, both third-party open-source (like RomM, Home Assistant,
  tiddlywiki etc.) and personally developed.
- I use agents for quick throwaway questions a lot, and often this ends up as
  small-scale stupid calculators or visualizations hosted as Claude Artifacts
  that I share with my friends or family.
- I use agents for personal development on my devbox to work on the services I
  host.
- I trial out tools and services all the time, and usually have experiments or
  scratch spaces.
- I _want_ to have an agent that can use my documents to answer questions etc.
  but I don't trust a third-party hosting system, and setting one up securely
  has been challenging.
- I want my partner to also be able to use my compute. She does a lot of data
  science with long-running jobs, using agents to help her write the code and
  iterate on the analysis.

In short, my workloads range from cattle (like the hosted services) to
semi-cattle: scratch spaces, agents writing code with state, a short-term hosted
service that an agent threw up etc. Despite these, I don't have the budget or
compute needs to go all-in on a cloud platform.

## Why not simpler?

I think the bare counterpoint - putting all of your boxes up on tailscale and
letting you SSH into them - is a good starting point to understand the more
nuanced gap.

The biggest issue you run into when you start doing that is the seam between
your "client" and the "remote". You have to deliberately share files between
them using tools like scp or rsync, and you have to deliberately bridge ports
using SSH. This makes it annoying to work on the remote.

More importantly, I think some of the properties that the large enterprise
solutions have are useful at personal scale too:

- Access control is awesome, especially when applied to agent work too. I want
  my documents agent to have access to my documents, but not all the others.
  It'd also be nice if I could give selective access to some documents etc.

- Isolation protects against my threat model a lot better. If an agent goes
  rogue, it shouldn't be able to access everything (qua above), or affect other
  agents and users. If there is a vulnerability in one of the services I host,
  isolation reduces the risk of that turning into a full-scale breach.

- Seamless control over your compute, storage and networking means you can have
  a variety of boxes and agents or services running on one can reach into the
  other, so you can place your storage and your workloads where they make sense.
  Your mac-only software running on a mac mini can still use your NAS storage to
  work, and kick off agents on your homeserver.

- Automating management makes it so much easier for you to do all of this. You
  can't manually run routines or check the outputs every week, you need a system
  that can do all of those and only escalate to you when it is critical.
  Declarative management also helps recover from disasters and handle more boxes
  coming on etc.

- Multi-user/tenancy with an IdP makes this so much easier to share without
  having to do tons of manual effort and teaching less technical/infra savvy
  people how to bridge the gap.

The main problem with the enterprise solutions for these is that they aren't
built for personal scale. They can just throw compute at problems, they work at
ridiculous scales, they can ignore your client devices or use them as "thin"
clients, and they make tradeoffs against things you care about to work at scales
you don't care about.

Here's what I think an ideal would look like:

- My partner or I can spin up a scratch workspace, work with an agent on a large
  dataset she has stored on any of the computers, and when that's done give the
  other controlled access to an artifact or preview of the results so we can
  collaborate;
- I can manage my services declaratively but make it easy to see what the status
  of each of the services was and update them etc., but more importantly, I can
  share the storage between these things, my other workspaces and agents;
- I can spin up agents or workspaces and they access only what I grant them;
- My partner and I can have dozens of workspaces open and scale them up and down
  as we like so we can use our capacity as much as possible, using isolation
  primitives and shapes that are suited to the tasks we're doing;
- All of this must be fast, trivial and managed with phishing resistant
  identity;
- All of these must an experience that is almost indistinguishable from creating
  worktrees or tabs on your own local device, with a delightful native app
  erasing the difference between remote and local except when that distinction
  is useful for other reasons.

## The Thesis

I think there's a great opportunity to make a personal-scale, agent-native
fabric to stitch together all the hardware a small group of people use. It
should be able to orchestrate compute, storage, networking, identity and agents
to give you total control over your hardware with a delightful user experience.

With agents, personal scale now a pressing need for hardware scale. I've always
_wanted_ to have remote boxes to develop on, but with agents, I _need_ them. But
because the only places where remote boxes have been a necessity have been large
enterprises for development and hosting workflows, and pre-agent solutions like
kubernetes are mostly designed for that. This doesn't mean kubernetes isn't
useful for this kind of workload, but that it isn't _enough_ to have a good
experience using it.

And at the personal scale, your devices can't be single-purpose, so you should
be able to self-host on them. While in the past self hosting was less fun and
potentially not as useful, with agents that's become a lot more useful and easy.
And instead of your agent compute fabric fighting for room with your
self-hosting compute fabric, the same solution that distributes your agent
workloads should also distribute your hosting workloads, and make it easier for
your agents to do that management reliably.

I think there's a brutal gap in this space right now.

On one hand, you have proprietary solutions like the Claude app and Duet,
ChatGPT Work and Dots, Grok Bot, Muse and many more making this super simple if
you want a hosted platform with limited needs. You can just hop on, make a few
requests, and fully ignore the underlying infrastructure. For the average use
case - jumping on to ask a question, make a recipe, plan a trip, organize your
mail - they're super useful, and with the more advanced ones you can even
accomplish coding tasks and host small tools. The primary issue here is that
you're tied into a subscription from a model provider, and it's their hardware.
Apart from that, they don't always solve problems like giving controlled access
to certain parts of your stack, other agents etc.

On the other hand, you have coding tools like Herdr, Rex, T3 Code, Coder etc.
that help you self-host, but only solve this problem for coding-shaped tasks.
You work in terminals, or on projects with worktrees. If your workloads fit that
shape - i.e. you only ever create ephemeral worktrees on projects and work on
them until they're shipped - they're pretty good. They won't (always) help you
host services or control access for multi-user, and if you want to just hop on
and ask a question they will actively make things worse at times, but they've
decided not to solve that niche so I can't blame them. They're just incomplete.

And finally, if you do agree with my vision and want to make it happen, you're
stuck with the solutions the massive companies made for themselves. These have
different threat and device models than you have - they have to deal with 1% of
their thousands of devices failing and active persistent attacks on their
systems from motivated actors, and they don't care about using their dev's
laptops at all; they can just throw more hardware at it. This means their
solutions are often contrived in ways yours don't need to be, and waste much of
your hardware's potential.

That doesn't mean you _don't_ have a threat model; you do. You don't want agents
going rogue and exfiltrating your keys, and you don't want your private data
being leaked to your friends as they're using it, and you want to have
reasonable backups and things like that. Your only choice, then, is to cross the
chasm of setting up K8S and configuring it and using its frankly opaque
interface and then bolting on dozens of other solutions to handle things like
preview environments and so on, and then you're maintaining a fragile patchwork
solution with a terrible user experience that you basically have to use agents
to drive at great friction. That's the gap mer is filling, and I'm betting the
number of people getting to that gap is only going to grow.

So that's what mer is:

A

Personal scale: for you, your friends and family, with a low-digit, worst case
few dozen devices on it, making the most use of a few pet-class devices;

self-hosted: on _your_ devices;

agent-native: defines and gives identities to agents, and also lets you control
agents as workloads and gives them the capabilities to control the system and
other agents just like you can (if you'll let 'em!);

seamless: bridges the gap between your interactive, client devices (like a
laptop) and always-on "boxes" such that the experience feels local to your
client device;

compute fabric: makes a controlled "computer" out of all your compute, storage
and networking so you can give access to any and all of those to many
semi-cattle workloads and agents in the _shape_ they need

with a _delightful_, native user experience.

## Non-goals

Every vision is made clearer by explaining what it is not, so to be clear:

1. Mer will not aim to manage source or revision control and package management.
2. Mer does not aim for high availability, to scale up to thousands of boxes,
   clearly hostile tenants etc.
3. Mer is not necessarily a build system or CI, but you _can_ make it run CI- or
   build-shaped workloads. It's just not solving the interface side of that
   problem.
