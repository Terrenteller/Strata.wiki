## Introduction

Let's continue with unrealistic-but-educational content in the form of "omni ore"!

This will be a block which looks like all of the ores because it drops all of the ores.

## Instructions

Create another resource pack with the following directory structure.

```
resourcepacks
└── StrataOmniOre
    ├── assets
    │   └── strata
    │       ├── config
    │       │   └── strata
    │       │       └── tiledata
    │       │           └── strata
    │       │               └── omni_ore.txt
    │       └── textures
    │           └── blocks
    │               └── omni_ore.png
    ├── pack.mcmeta
    └── pack.png
```

In a nearly identical `pack.mcmeta`, put

```
{
  "pack": {
    "pack_format": 3,
    "description": "Omni ore for Strata\n§e§oRestart after adding!"
  }
}
```

Unlike cowstone, we can't moooo-ch a texture off the game quite as easily... but you can from this tutorial! Let's use [[/images/Your-First-Ore/omni_ore.png|omni_ore.png]] for `pack.png` and `omni_ore.png`. 

Finally, create `omni_ore.txt` with the contents

```
ore omni_ore
type stone
# The sum of individual ore hardnesses
hardness 21.0
# Normally harvestable with a diamond pickaxe (at least)
harvestLevel 3
texture strata:blocks/omni_ore
dropGroup.coal minecraft:coal
dropGroup.diamond minecraft:diamond
dropGroup.emerald minecraft:emerald
dropGroup.gold minecraft:gold_ore
dropGroup.iron minecraft:iron_ore
# Lapis is not a distinct item in 1.12.2
dropGroup.lapis minecraft:dye:4 4-9
dropGroup.redstone minecraft:redstone 4-5
lang.en Omni Ore
```

As before, please consult `.../docs/Strata.txt` for detailed documentation.

## Test your understanding

- Can you create an ore for mob drops?
    - Bonus points if it sounds like the mob
- Can you create copper ore using assets from 1.18?
