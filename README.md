# Still good

Notes from putting a 2017 laptop back into daily use, and an argument for fixing
the one you already have.

## Why I bothered

Like anyone who's put in the effort to find and read this, I have a few too many
projects on my plate at any given time. Moreover, there's always another shinier
project to distract oneself with, or to do while procrastinating on existing
projects.

One such procrastination was that I didn't want to sit at my primary PC in the
basement to edit stills or do light script work for a video project, so I needed
a laptop.

I am fortunate to have a work perk that incentivises me to acquire new hardware
every couple of years. Due for another allocation this winter, I was torn. I
needed a laptop, but a 2-in-1, with a stylus, to do the light work from the couch
or bed. At the same time, inspired by an adjacent project, I wanted a home lab,
with a NAS unit and local LLM servicing capabilities that would let me degoogle
my googled home.

Then I remembered I already had a laptop. My Ultrabook from a summer internship
midway through undergrad did most of what I wanted on paper, but years of bloat,
neglect and misuse left an experience that my repasting and new battery couldn't
solve.

Having recently become Linux-curious, I set out to see if I could breathe some
life into the old shell, and make deciding what to buy next an **And** instead of
an **Or**.

## The machine

An HP Spectre x360 13-ac0XX. Two cores, four threads, an i7-7500U, 16 GB of RAM,
integrated graphics. In 2026 that reads like a spec sheet you would apologise
for.

It runs a browser with too many tabs, a note-taking app, a photo editor, and a
terminal. It does all of that without the fans coming on. The thing it is
genuinely bad at, sustained all-core compilation, is a thing I ask of it roughly
never.

## What was actually wrong with it

It turned itself off. Not a crash, not a panic, no warning. It would simply be
off.

The logs were no help, and not for the reason I expected. The Linux install was
days old, so its journal held nothing but the install. Whatever had been
happening to this machine had been happening for years, under a different
operating system, and none of it was written down anywhere I could still read.

The history was in the drive itself. SMART counters are lifetime counters: they
survive reinstalls, they survive changing operating system, and they had been
quietly accumulating the whole time. Read on 12 August, before I had touched
anything:

```
power_on_hours    1,754
power_cycles      6,942
unsafe_shutdowns    142
```

Roughly seventy-three days of powered-on time across nine years, which is its own
small indictment of how much I used this thing. A power cycle for every fifteen
minutes of uptime sounds alarming and mostly is not: laptops power their drives
down at idle deliberately, and a controlled power-down is a normal event.

The third line is the one that matters. **142 unsafe shutdowns**, roughly one
power-down in fifty where the drive got no warning at all. That is not a drive
worn out by years of hard work. It had barely been used. It was losing power
without being told, while sitting idle.

The prime suspect is NVMe APST, Autonomous Power State Transition. The drive is
allowed to drop into deeper sleep states on its own, and SK hynix modules of this
era have a documented habit of not coming back from the deepest one. This drive's
configuration permitted exactly that state. The internet's advice is to disable
APST entirely:

```
nvme_core.default_ps_max_latency_us=0
```

That works, and it also throws away every power saving the feature exists to
provide, on a laptop, where battery life is the reason you bought a laptop. The better fix is to
permit the states that work and forbid the one that does not:

```
nvme_core.default_ps_max_latency_us=2500
```

The kernel compares **exit latency alone**, so 2500 permits PS3 at 1000 µs and
blocks PS4 at 5000 µs. Nearly all the saving, none of the hang.

That 2500 is not a magic number, it is read off this drive. Run `nvme id-ctrl` on
yours, find the exit latency of the deepest state you do not trust, and pick a
value below it.

Since then the counter has moved once, during a reboot four days later, after the
journal had already stopped cleanly. That looks like something going wrong late
in shutdown rather than the idle hang that produced the other 142. Across three
boots and eleven suspends since, nothing has been added at idle, and the machine
has not switched itself off.

I should be straight about how much that proves. I changed six things that week:
a fresh Fedora install, a kernel upgrade hours before the parameter, thermald and
powertop, this setting, and a desktop environment two days later. Newer kernels
also carry updated quirk tables for exactly this class of drive. So this is not a
controlled experiment and I am not going to pretend it is. What I can say is that
the APST configuration matched the known failure signature, the mitigation costs
nothing, and the machine has been stable since.

There is a tidier version of this fix that I did not get. The kernel keeps a
quirk table for drives that cannot survive their own deepest sleep state, and
tags them `NVME_QUIRK_NO_DEEPEST_PS`, which does permanently and for everyone
what my boot parameter does for me. This drive, an SK hynix PC300 at `1c5c:1284`,
is not in that table.

## The thermal ceiling, and why "just compile it" is bad advice

Put all four threads under load and this chassis goes from the high forties to
86 °C in thirty seconds, and into the low nineties inside a minute. That is what
a 13.8 mm convertible does. It was never built to hold all-core load and it does
not pretend to.

It matters because a lot of Linux advice assumes a machine that can sustain
load. "Just build it from source" is a sentence written by someone with a
desktop. Compiling dlib here took ten minutes at two parallel jobs, most of it
spent near the top of that range.

The workaround is just deciding on purpose:

- Limit parallelism rather than accepting `nproc`. `-j2`, not `-j4`.
- Build once, package the result, install the package. Do not rebuild.
- Do long builds attended, on mains power, and watch the temperature.

## GNOME could not do what I wanted, and that was structural

I wanted widgets on the desktop. A system monitor, a clock, the sort of thing
that makes a machine feel like yours.

No ordinary application can put one there. Doing that needs `wlr-layer-shell`, a
Wayland protocol for surfaces that live at a specific layer of the compositing
stack, and Mutter, GNOME's compositor, does not implement it. The request to add
it was opened in 2019 and closed without one, and no extension can add a protocol
the compositor refuses to speak. A draft successor has been sitting in
wayland-protocols for years, so "never" is too strong, but there is no sign of it
changing soon.

What GNOME does have is shell extensions, which run inside the compositor and can
draw on the desktop without any protocol at all. Widget extensions exist and they
work. They also break on GNOME upgrades, and they reduce to hoping somebody else
keeps maintaining your desk clock. I wanted this to be a feature of the platform,
not a dependency on a volunteer.

So I switched to KDE Plasma, where the same thing is a built-in feature rather
than a fight. Four hundred packages and about a gigabyte and a half on disk. On
a machine with 433 GB free that is not a real cost.

The general lesson: when the platform says no twice, check whether it is saying
"not yet" or "not ever". They look identical from the outside and they are not
the same problem.

## The camera everyone thought was broken

The laptop has an infrared camera for Windows Hello. On Linux it appeared not
to.

`v4l2-ctl --list-formats` shows only colour formats. There is a second video
node and it carries metadata, not video. A bug report for this exact camera sat
for five years ending with the reporter giving up, and it is still what you find
when you search for the problem.

The camera works fine. It does not expose infrared as a separate stream, it
**mode-switches**: one byte written to a vendor extension unit and the same
video node starts returning greyscale infrared frames with the emitters lit.

Face unlock now works on this laptop, in real infrared, in a dark room.

The thing worth passing on is that **enumeration is not the same as
capability**. Everything visible said the feature was absent. It was
one layer down, in the USB descriptors, behind a vendor control with no
documentation. Sometimes "unsupported" means "nobody has looked".

Details and code: https://github.com/MSloan14/hp-rgbir-ir-mode

## Pair it with something stronger instead of replacing it

The single most useful change was not to the laptop.

The archive lives on a desktop with real storage. The laptop cannot hold it and
does not try. Instead it pulls the day's work over the network, edits locally at
full speed, and pushes the finished files back.

This turns "not enough disk" from a hardware problem into a workflow. The
desktop stays where it is, alone in the basement, doing the storing and the
processing it is good at. I am upstairs with the household, on the machine I
actually want to be holding. That was the whole point. The machine with the
storage was never the machine I wanted to be sitting at.

The tool: https://github.com/MSloan14/footage-shuttle

## What it cost

A weekend's worth of hours, spread across a week of evenings. Most of it was
diagnosis rather than typing.

Money: nothing further. The repaste and the battery were already spent, before
any of this, and neither fixed the actual problem. The obvious physical repairs
are where most people start, and here they were the wrong place. The fault, as
best I can tell, was a default setting.

What I have now is a laptop that boots in seconds, unlocks by looking at it,
runs cool and quiet, holds a charge, and does the work I actually give it.

And the winter allocation goes on the home lab.

## If you want to try this

Start with the boring diagnosis rather than a reinstall.

- `smartctl -a` or `nvme smart-log` on the drive. `power_on_hours`,
  `power_cycles`, `unsafe_shutdowns` and reallocated sectors will tell you
  whether the hardware is genuinely tired or just misconfigured.
- Check the battery's actual design-versus-current capacity before assuming it
  needs one.
- Watch temperatures under a real workload, not a benchmark, and find out where
  it throttles.
- Then choose a desktop environment that fits the machine rather than the one
  that was already there.

The likely outcome, and it was mine, is that nothing is broken. It was
configured for a different decade and nobody revisited it.

It can also go the other way, and the same counters will tell you. Reallocated
sectors, media errors, a battery at a fraction of its design capacity: that is a
machine telling you to stop, and the diagnosis has still done its job by saying
so early. I know the cost of skipping it. I guessed twice, paste and battery,
before I measured once.

## Gotchas, in case they come up for you

Things that went wrong while I was doing this. None of them are essential to
the argument above, but if you go down the same road you may well meet them.

**I bricked the camera.** While probing for the infrared control I wrote a
different vendor control, and the firmware hung so completely it stopped
answering device descriptor reads. USB reset, port disable, unbinding the
controller: nothing. It took a suspend-to-RAM, which actually cuts power to the
module, to bring it back. The tool I published refuses that control by name, so
nobody has to rediscover it the way I did.

**A safety check silently did nothing for a day.** I wrote a guard so a stale
timer could not switch the camera mid-capture. It stored its state in a
directory under `/run` that an unprivileged user cannot create, and I had
wrapped the failure in a bare `except: pass`. So every check read a default
value, concluded everything was fine, and did nothing. The guard existed. It was
decorative. The published version creates that directory at boot and no longer
swallows the error.

**A cancel button that did not cancel.** Clicking Cancel killed the Python
process but not the `rsync` child, which happily kept copying at full speed
while the interface said "Cancelled". The fix was one line, turning `SIGTERM`
into the same unwind that Ctrl-C causes. What I had actually tested, up to that
point, was that Cancel *appeared* to work.

**I killed my own shell four times** with `pkill -f` patterns that matched the
command I was running. Documented it in my own notes after the second time. Did
it twice more.

**I put the wrong name in a licence file**, inferred from a Unix username.
Checking an existing published repo would have taken thirty seconds.

**One fault is still there.** Sometimes the screen stays black when I open the
lid and the machine needs a suspend cycle to come back. I know about it and I
have not fixed it, because it costs me a button press perhaps once a day and I
would rather have the time. Deciding what you are not going to fix is part of the
same job as deciding what to fix.

Every one of these looked like it was working. The bricked camera is the only one
that announced itself.

---

*Written with AI assistance and verified on the machine described. Why that is,
disclosed: https://github.com/MSloan14/manifesto*

*Prose here is CC BY 4.0. The code it describes is licensed per repo.*
