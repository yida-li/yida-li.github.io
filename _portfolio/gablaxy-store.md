---
description: "The Gablaxy Store: a small Shopify store I run on a Shopify staff account. Custom Liquid theme on GitHub, keyboard easter eggs and a 3D-printed robot modelled in Python."
og_image: "gablaxy-teaser.jpg"
title: "The Gablaxy Store"
excerpt: "Personal project: a small Shopify store and its theme code<br/><img src='/images/gablaxy-teaser.jpg'>"
collection: portfolio
permalink: /portfolio/gablaxy-store/
order: 0
---

*Nov 2026 – present · Personal project*

[gablaxy.com](https://gablaxy.com) · [Theme code on GitHub](https://github.com/yida-li/Gablaxy) · [Commit history](https://github.com/yida-li/Gablaxy/commits/main)

## Where it came from

Gablaxy runs on my **Shopify staff account** (the store is on Shopify's Staff Business plan). I set it up as a sandbox: a real store where I can try the things I deal with every day in merchant support, like themes, checkout settings, shipping zones, domains and the Admin API, without touching anyone else's shop.

It needed something to sell, so I invented a crew of small robots, each stuck with one strong mood. Melvin is the grumpy one and he came first. Mindi worries, Zed naps, Murt is always angry. The original metal crew is "sold out" because the planet that built them, Gablaxy Prime, went offline (nobody paid the factory's electricity bill). That lore is half joke, half excuse for a store where most things can't actually be bought.

## The theme

The store started on Shopify's free Dawn theme. I reworked it into a dark "mission control" look where each robot is a crew member with a file. That meant a custom Liquid section for the crew list on the homepage, a CSS layer on top of Dawn, and a few product templates, like a "Build your own bot" request form built on Shopify's contact form.

All of the theme code lives in a GitHub repo connected through Shopify's GitHub integration. If I push a commit, the live store updates about a minute later. If I change something in the Shopify theme editor instead, Shopify commits it back to GitHub on its own (as `shopify[bot]`, with my name in the message). So the commit history is a real log of how the store changed.

## The easter eggs

This is the part I enjoyed most. There's a small JavaScript file in the theme (`assets/gablaxy-fun.js`) that does three things:

* **Hover a robot** in the catalog and it blinks, then its eyelids droop and it says one line in its own mood. Melvin sighs, Murt just says "WHAT.", Zed asks for five more minutes.
* **Type `42`** anywhere on the site and Melvin wakes up in a pop-up, not happy about it. 42 is a nod to a certain book about hitchhiking across the galaxy. Pack a towel (there's one in the footer).
* **Type `yida`** and you find the engineer: a robot with a cyan visor who tells you there's no prize and to leave him alone.

The typing trick is a keyboard listener that keeps only the last few keys you pressed:

```js
typed = (typed + e.key.toLowerCase()).slice(-4);
if (typed.slice(-2) === '42') showToast('melvin');
else if (typed === 'yida') showToast('yida');
```

It ignores you while you're typing in the search box or a form, so searching for "42 cm robot" doesn't set it off. The pop-up is announced to screen readers, and the animations switch off for anyone who has "reduce motion" turned on.

## Printing Melvin

I wanted at least one robot to be real, so I modelled Melvin in Python instead of a 3D editor: boxy head, heavy eyelids, frown, antennae and a "MELVIN" chest plate, all built from code. Every overhang has a 45° slope under it, so he prints standing up with no supports.

He came off my Prusa MK4S at 7.7 cm tall in sparkly black PLA, about 18.5 g of filament and an hour of printing. He has a bit of stringing on top, which I left. He's now Plastic Melvin, the only robot in the store that actually exists. The model and print files are in the repo under [`3d-models/mini-melvin`](https://github.com/yida-li/Gablaxy/tree/main/3d-models/mini-melvin).

## Star Patrol

The store also has a little space shooter, [Melvin's Star Patrol](https://gablaxy.com/pages/star-patrol). Melvin picks a ride from the store's hangar (a saucer, a shuttle, a warship, a hover tank or a battle mech, each in the eight PLA colours) and flies it against space rocks, drones, gunships and mines. Every fourth wave, Gloop, the big green alien pet, shows up hungry as the boss. Each ride has its own weapon, and the mech can raise a shield.

The ships aren't drawings: they're the same 3D models I print, packed into small files and drawn with three.js, with Melvin sitting in his real seat. The game reuses the files the store's Print Lab already loads, so it adds nothing to the other pages. When you lose, it links you to the real ride in the store.

![Melvin's Star Patrol: picking a ride, a wave of space rocks, and Gloop the boss](/images/gablaxy-star-patrol.webp)

## How I built it

I used Claude Code as a pair programmer for most of this: the theme work, the Admin API changes and the Melvin model. I decided what I wanted, reviewed every change and checked it on the live store before keeping it.

**Tech:** Shopify (Liquid, JSON templates, Admin GraphQL API), JavaScript, CSS, Git/GitHub, Python, PrusaSlicer, Prusa MK4S

### Homepage
![Gablaxy homepage](/images/gablaxy-home.webp)

### Product page
![Gablaxy product page](/images/gablaxy-product.webp)

### Before the redesign
![Homepage before the redesign](/images/gablaxy-before.webp)
