---
description: "The Gablaxy Store: a small Shopify store I run as a personal project, selling 3D-printed PLA robots, alien pets, gear and ships that I model in Python and print on a Prusa MK4S. Custom Liquid theme, a 3D Print Lab and a little space game."
og_image: "gablaxy-pla-teaser.jpg"
title: "The Gablaxy Store"
excerpt: "Personal project: a Shopify store of 3D-printed PLA robots I model in Python<br/><img src='/images/gablaxy-pla-teaser.jpg'>"
collection: portfolio
permalink: /portfolio/gablaxy-store/
order: 0
---

*Nov 2026 – present · Personal project*

[gablaxy.com](https://gablaxy.com) · [The PLA crew](https://gablaxy.com/collections/the-crew) · [The Hangar](https://gablaxy.com/collections/the-hangar) · [Print Lab](https://gablaxy.com/pages/print-lab) · [Star Patrol](https://gablaxy.com/pages/star-patrol) · [Code and 3D models on GitHub](https://github.com/yida-li/Gablaxy)

![Plastic Melvin printed in seven PLA colours](/images/gablaxy-pla-colours.jpg)

## Where it came from

Gablaxy is a personal project that runs on a Shopify Staff Business account. I set it up as a sandbox: a real store where I can try the things I deal with every day in merchant support, like themes, checkout settings, shipping zones, domains and the Admin API, without touching anyone else's shop.

It needed something to sell, so I invented a crew of small robots, each stuck with one strong mood. Melvin is the grumpy one and he came first. The story is that the original metal crew was built on Gablaxy Prime, a planet that went offline when nobody paid the factory's electricity bill. So the crew is being rebuilt here on Earth, in PLA, on my 3D printer.

## The PLA line

What started as one printed Melvin is now the whole store. Everything is printed to order in Montreal on a Prusa MK4S, in eight PLA colours, and ships within Canada.

* **The crew:** Melvin and the tiny Mk. II, then Marvella, Mindi, Murt, Zed and Luma (each with their own mood), Melvin Pro, Mega Melvin at 15 cm, Yida (my own bot, with glasses), and Mew and Miao, a rat robot and a sleeping cosmic cat.
* **Pets:** Blip, a pocket-sized Pip, a big blobby Gloop, Sprocket, a boxy robot dog, and his blocky friends Chomp, Hopper, Tank, Waddle, Oinky and Slugger.
* **Gear:** a Mecha Helmet, a Pilot Helmet and a Jetpack, sized for the crew's heads and backs.
* **The Hangar:** Melvin's Saucer, the Shuttle G-01, a War Tank, the Omega Warship, the Battle Mech MX-1 and three battle vehicles (the Hornet drone, the Fang fighter and the Stomper walker), plus an Escape Pod, a Moon Base, a Launch Pad, a Sleep Pod, a Repair Bay and a set of Planet Pals.

The rides and bases all have boot pockets: two small recesses that a bot's feet press into, so it stands in the cockpit and doesn't fall over. I printed a fit test of different sizes first, and the exact size of the boot gave the best press fit, so every ride uses it.

![3D render of every model in the store: the crew, pets, helmets, rides and bases](/images/gablaxy-pla-lineup.jpg)

*3D render of the whole lineup, 39 models.*

![Real prints: Melvin and Marvella in helmets in the pink Shuttle, and Yida standing in the Sleep Pod](/images/gablaxy-pla-gear.jpg)

*Real prints: two bots in helmets in the Shuttle, and Yida in the Sleep Pod.*

## Modelled in Python

I don't use a 3D editor. Every piece is a Python script built on manifold3d, with shared helpers for boxes, slopes, engraved text and the boot pockets. Sizes and details are numbers, so changing a design means changing a line and rebuilding the file.

The scripts also check the designs before anything gets printed:

* **No supports:** every overhang gets a 45° slope under it, and the script measures what's left that is steeper than that.
* **It fits:** each ride is tested against the real models of the bots and helmets. The script works out where each bot stands and reports any overlap, so I know which bots fit in which cockpit before I print it.
* **Nothing starts in mid-air:** a layer check slices each file every 0.15 mm, the way the printer does, and flags any part that would begin with nothing under it.
* **It fits the printer:** a size check makes sure every file is at print size and inside the MK4S's 25 × 21 × 22 cm build area.

The Battle Mech MX-1 shows all of them. At 25 cm it's taller than the printer, so it's split into pieces that press together on pegs and pins. The cockpit has a slot for a black armour shield with a visor slit, or a clear window. When I found the helmets didn't fit inside, I made the cockpit taller and deeper until both helmets cleared it.

The first body print failed: the fists, the arm shield and the back thrusters started in mid-air and came out as spaghetti. The overhang check had only looked at slopes, so I wrote the layer check, made the arms separate pieces that pin onto the shoulders, and tightened the pegs to an exact-size press fit after the first legs felt loose. The second print came out clean.

![Real teal PLA print of the Battle Mech MX-1 with a pink Yida in the open cockpit, and looking out through the black shield's visor](/images/gablaxy-mech.jpg)

*Real prints: the teal MX-1 with Yida in the cockpit, and behind the black shield.*

## Printing it

Most of the crew, Sprocket, both helmets, the Saucer, the Shuttle, the Sleep Pod and the Battle Mech MX-1 have come off the printer. The other big pieces (the War Tank, the Omega Warship, the Moon Base and the battle vehicles) are designed and in the store but not printed yet. The store is honest about that: their pictures are labelled as 3D renders, and print times and grams are marked as estimates until I've printed one.

## Print Lab

The [Print Lab](https://gablaxy.com/pages/print-lab) is a page where you build a scene with any bots, pets, gear and rides, pick a colour for each piece, and watch a virtual 3D printer print it layer by layer. Then the bots climb into their seats and put on their helmets. It shows the grams and print time, and the whole scene goes to the cart in one click.

The models are the real printable files, made smaller and packed into the theme, and drawn with three.js. Where each bot sits, and which helmets fit where, comes from the same fit checks as the Python scripts, so what fits in the Print Lab fits on your desk.

![The Print Lab: the Battle Mech with Melvin inside, and a printed scene of bots and pets](/images/gablaxy-print-lab.jpg)

## Star Patrol

The store also has a little space shooter, [Melvin's Star Patrol](https://gablaxy.com/pages/star-patrol). Melvin picks a ride from the store's hangar (a saucer, a shuttle, a warship, a hover tank or a battle mech, each in the eight PLA colours) and flies it against space rocks, drones, gunships and mines. Every fourth wave, Gloop, the big green alien pet, shows up hungry as the boss. Each ride has its own weapon, and the mech can raise a shield.

The ships aren't drawings: they're the same 3D models I print, with Melvin sitting in his real seat. The game reuses the files the Print Lab already loads, so it adds nothing to the other pages. When you lose, it links you to the real ride in the store.

![Melvin's Star Patrol: picking a ride, a wave of space rocks, and Gloop the boss](/images/gablaxy-star-patrol.webp)

## The theme

The store started on Shopify's free Dawn theme. I first reworked it into a dark "mission control" look. Once the store became a line of PLA prints in eight colours, I changed it to "Candy Galaxy": a violet night sky with stars and planets in the same eight PLA colours, and yellow buttons. Under the colours there are custom Liquid sections for the crew, the Print Lab and the game, a CSS layer on top of Dawn, and product templates like a "Build your own bot" request form.

All of the theme code lives in a GitHub repo connected through Shopify's GitHub integration. When I push a commit, the live store updates about a minute later, so the commit history is a real log of how the store changed. The 3D models live in the same repo, next to the theme.

There are a few easter eggs too. Hover a robot in the catalog and it blinks and says one line in its own mood. Type `42` anywhere on the site and Melvin wakes up, not happy about it. Type `yida` and you find the engineer.

## How I built it

I used Claude Code as a pair programmer for most of this: the theme, the Admin API work, the Python models, the Print Lab and the game. I decided what I wanted, reviewed the changes, printed the parts and checked everything on the live store before keeping it.

**Tech:** Shopify (Liquid, JSON templates, Admin GraphQL API), JavaScript, three.js, CSS, Git/GitHub, Python (manifold3d, trimesh), PrusaSlicer, Prusa MK4S, PLA

### Candy Galaxy
![The live homepage in the Candy Galaxy theme](/images/gablaxy-candy-home.webp)

### The first redesign, Mission Control
![Gablaxy homepage](/images/gablaxy-home.webp)

### Before the redesign
![Homepage before the redesign](/images/gablaxy-before.webp)
