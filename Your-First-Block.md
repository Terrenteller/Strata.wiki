## Introduction

Let's start with something whimsical and fun: cowstone!

[[/images/Your-First-Block/cowstone_demo.png|cowstone_demo.png]]

\* Milk ore not included.

## Instructions

Since Strata can load tile data from resource packs, we'll do that to keep all of our new content together. This also makes it trivial to compress and distribute in the future. With Forge and Strata installed, prepare the following directory structure in the `resourcepacks` directory for the files to be created.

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

We'll go through this bottom to top to avoid context switching as we progress. In your `pack.mcmeta`, put

```
{
  "pack": {
    "pack_format": 3,
    "description": "Cowstone for Strata\n§e§oRestart after adding!"
  }
}
```

We state that the resource pack is designed for Minecraft 1.12.2 and give it a succinct description. The resource pack selection GUI does not provide much space for text, so we keep it short and sweet. The formatting code `§e§o` represents yellow and italicized, respectively. Order is important. That part should stand out to remind users that simply activating the resource pack is not enough. Strata can only create things when the game starts. Be sure to save the file as UTF-8 otherwise the formatting code will not work.

Next, we'll need a texture for our cowstone and resource pack. Let's use [[/images/Your-First-Block/cowstone.png|cowstone.png]] for `cowstone.png` and `pack.png`.

With our resource pack framework in place and cowstone texture ready to go, let's get started on the file which makes the magic happen. Create `.../resourcepacks/StrataCowstone/assets/strata/config/strata/tiledata/strata/cowstone.txt`. The file can be named anything and be located in any subdirectory under the last `strata`. Although there looks to be a lot of redundancy around the use of directories named `strata`, each one is important for different reasons. Let's go over that real quick.

- `assets/strata` is for entirely new Strata content which does not override assets from other sources
- `config/strata` matches Strata's on-disk configuration directory
- `tiledata/strata` is for tile data specific to Strata

_NOTE: Unlike the first two, the last instance of `strata` under `tiledata` can be changed. Directory names here follow mod ID strings. Strata will only load tile data from directories with names that match active mod IDs. This organization should be leveraged so Strata does not create content using assets from inactive or removed mods. Because Strata cannot be deactivated, only uninstalled, it is safe and expected to put new content in `tiledata/strata` as Strata's mod ID is `strata`._

Returning our attention to `cowstone.txt` and its contents, copy and paste the following lines into the file.

```
generate cowstone stone
# Cows have five hearts of life
hardness 5.0
# Cowstone should resemble a cow
texture strata:blocks/cowstone
# Cowstone should sound like a cow, too
soundEvents minecraft:entity.cow.death minecraft:entity.slime.jump minecraft:entity.cow.step minecraft:block.slime.hit minecraft:block.slime.step
# It only makes sense for cowstone to moo sometimes
ambientSound 0.2 1.0 minecraft:entity.cow.ambient
lang.en Cowstone
```

Rather than duplicating and maintaining tile data documentation here, please consult `.../docs/Strata.txt` (or in the repo) for an in-depth explanation of each line. This file is kept up-to-date, distributed with Strata, and unpacked on game load. Don't forget to check the game log files if you encounter issues.

## Test your understanding

- Can you add a face to the front and udders to the bottom?
    - Hint: you'll need a different blockstate for those sides to point in the directions you expect
- Can you add meaty or leathery fragments to cowstone?
- Can you create geode blocks using assets from 1.18?
    - Bonus points for sounds
