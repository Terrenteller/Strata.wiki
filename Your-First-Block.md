Let's start with something whimsical and fun: cowstone and milk ore!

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
    │       │               ├── cowstone.txt
    │       │               └── ore.txt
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

We state that the resource pack is designed for Minecraft 1.12.2 and give it a succinct description. The resource pack selection GUI does not provide much space for text, so we keep it short and sweet. The formatting code `§e§o` represents yellow and italicized, respectively. That part should stand out to remind users that simply activating the resource pack is not enough. Strata can only create things when the game starts.

Next, we'll need a texture for our cowstone and resource pack.

1. Locate `cow.png` either in Minecraft's assets or from your favourite texture pack
2. Crop out a 16x16 area with no transparency
3. Save it as `.../resourcepacks/StrataCowstone/assets/strata/textures/blocks/cowstone.png`
4. Copy `cowstone.png` to `.../resourcepacks/StrataCowstone/pack.png`

With our resource pack framework in place and cowstone texture ready to go, let's get started on the file which makes the magic happen. Create `.../resourcepacks/StrataCowstone/assets/strata/config/strata/tiledata/strata/cowstone.txt`. The file can be named anything and be located in any subdirectory under the last `strata`. Although there looks to be a lot of redundancy around the use of directories named `strata`, each one is important for different reasons. Let's go over that real quick.

- `assets/strata` is for entirely new Strata content which does not override assets from other sources
- `config/strata` matches Strata's on-disk configuration directory
- `tiledata/strata` is for tile data specific to Strata

NOTE: Unlike the first two, the last instance of `strata` under `tiledata` can be changed. Directory names here follow mod ID strings. Strata will only load tile data from directories with names that match active mod IDs. This organization should be leveraged so Strata does not create content using assets from inactive or removed mods. Because Strata cannot be deactivated, only uninstalled, it is safe and expected to put new content in `tiledata/strata` as Strata's mod ID is `strata`.

Returning our attention to `cowstone.txt` and its contents, copy and paste the following lines into the file.

```
generate cowstone stone
host
hardness 2.0
texture strata:blocks/cowstone
soundEvents minecraft:entity.cow.death minecraft:entity.slime.jump minecraft:block.slime.hit minecraft:entity.cow.step minecraft:block.slime.step
lang.en Cowstone
```

Rather than duplicating and maintaining tile data documentation here, please consult `.../docs/Strata.txt` (or in the repo) for an in-depth explanation of each line. This file is kept up-to-date, distributed with Strata, and unpacked on game load. Don't forget to check the game log files if you encounter issues.

Once you're comfortable with understanding how cowstone works, create `.../resourcepacks/StrataCowstone/assets/strata/config/strata/tiledata/strata/ore.txt` with the contents

```
ore milk
type stone
hardness 2.0
texture minecraft:items/bucket_milk
soundEvents minecraft:block.slime.hit minecraft:block.slime.hit minecraft:block.slime.hit minecraft:block.slime.hit minecraft:block.slime.hit
convertsTo minecraft:milk_bucket
lang.en Cow Juice (Milk Ore)
```

Test your understanding of cowstone and milk ore by placing a bunch down in creative and mining it in survival mode. Does it behave as you'd expect? Can you make a cake with it?