## Introduction

Let's start with something whimsical and fun: cowstone!

[[/images/Your-First-Block/cowstone_demo.png|cowstone_demo.png]]

\* Milk ore not included.

## Instructions

With Forge and Strata installed, we will create a new resource pack with the following structure. Resource packs are the intended way to organize and distribute content for Strata.

```
resourcepacks
└── StrataCowstone
    ├── assets
    │   └── strata
    │       ├── config
    │       │   └── strata
    │       │       └── tiledata
    │       │           └── strata
    │       │               └── cowstone.txt
    │       └── textures
    │           └── blocks
    │               └── cowstone.png
    ├── pack.mcmeta
    └── pack.png
```

_NOTE: In MC 1.13, `textures/blocks` became `textures/block`._

First, we need to fill-in the file that describes the resource pack. In `pack.mcmeta`, put

```
{
  "pack": {
    "pack_format": 3,
    "description": "Cowstone for Strata\n§e§oRestart after adding!"
  }
}
```

We state that the resource pack is for Minecraft 1.12.2 and give it a succinct description. The resource pack selection GUI does not provide much space for text, so we keep it short and sweet. The formatting code `§e§o` represents yellow and italicized, respectively. Order is important. That part will stand out to remind users that simply activating the resource pack is not enough. Strata can only create things when the game starts. Be sure to save the file as UTF-8 otherwise the formatting code will not work.

Next, we'll need a texture for our cowstone and resource pack. Let's use [[/images/Your-First-Block/cowstone.png|cowstone.png]] for `cowstone.png` and `pack.png`.

With our resource pack framework in place and cowstone texture ready to go, we will create `cowstone.txt`. The use of directories named `strata` in the full file path may appear redundant, but each is important for a different reason:

- `assets/strata` is the base path for overriding Strata's core assets or providing new ones
- `config/strata` matches Strata's real configuration directory
- `tiledata/strata` is for tile data not specific to any other mod

One of these is not like the others. Unlike the first two instances of `strata`, the last one under `tiledata` can be changed. Immediate subdirectories of `tiledata` are expected to be named after a mod ID and are only loaded when their corresponding mod is present and active. This organization should be leveraged so Strata does not create content for or use assets from inactive or missing mods. Because Strata cannot be deactivated, only uninstalled, it is safe and expected to put new content in `tiledata/strata` as Strata's mod ID is `strata`.

Moving on, copy and paste the following lines into `cowstone.txt`, enable the resource pack, and restart the game.

```
generate cowstone stone
# Cowstone should resemble a cow
texture strata:blocks/cowstone
# Cowstone should sound like a cow
soundEvents minecraft:entity.cow.death minecraft:entity.slime.jump minecraft:entity.cow.step minecraft:block.slime.hit minecraft:block.slime.step
# Cows moo sometimes, too
ambientSound 0.2 1.0 minecraft:entity.cow.ambient
# Cowstone isn't a real cow, but it's not a real stone either
convertsTo -
# The cowstone hivemind cannot communicate its true name
lang.en Cowstone
```

You should now have a cubic meter of ominous, faceless mooing to enrich the world with by creative or world-gen means. Rather than duplicating and maintaining tile data documentation on the wiki, please consult `docs/Strata.txt` (or in the repo) for an in-depth explanation of each line. This file is kept up-to-date, distributed with Strata, and refreshed on game load. Don't forget to check the game log files if you encounter issues!

## Try it out

- Can you add a face to the front and udders to the bottom?
    - Hint: you'll need a different blockstate for those sides to always point in the expected directions
- Can you add meaty or leathery fragments?
    - You'll need to have enabled a server option for them to drop
- Can you create amethyst and calcite blocks using assets from 1.17?
    - Bonus points for sounds
