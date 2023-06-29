## Introduction

Let's create something serious to wrap-up our content creation adventure: a deepslate tile set.

[[/images/Your-First-Tile-Set/deepslate_demo.png|deepslate_demo.png]]

Deepslate is a block introduced in Minecraft 1.17 that has several interesting features:

- It drops cobble instead of itself when harvested without silk touch
- The cobble can be smelted into the original stone and both can be crafted into other blocks
- It has a unique texture on the top which has rotation restrictions
- It has unique sounds
- It can contain ores
- It is equivalent to stone in some recipes, but not all

This makes deepslate an excellent showcase of Strata's capabilities _and_ limitations.

## Instructions

Create a resource pack with the following structure. For legal reasons, deepslate assets will not be provided.

```
resourcepacks
└── StrataDeepslate
    ├── assets
    │   └── strata
    │       ├── config
    │       │   └── strata
    │       │       └── tiledata
    │       │           └── strata
    │       │               └── deepslate.txt
    │       ├── sounds
    │       │   └── block
    │       │       └── deepslate
    │       │           ├── break1.ogg
    │       │           ├── break2.ogg
    │       │           ├── break3.ogg
    │       │           ├── break4.ogg
    │       │           ├── place1.ogg
    │       │           ├── place2.ogg
    │       │           ├── place3.ogg
    │       │           ├── place4.ogg
    │       │           ├── place5.ogg
    │       │           ├── place6.ogg
    │       │           ├── step1.ogg
    │       │           ├── step2.ogg
    │       │           ├── step3.ogg
    │       │           ├── step4.ogg
    │       │           ├── step5.ogg
    │       │           └── step6.ogg
    │       ├── sounds.json
    │       └── textures
    │           └── blocks
    │               ├── cobbled_deepslate.png
    │               ├── deepslate_bricks.png
    │               ├── deepslate.png
    │               ├── deepslate_top.png
    │               └── polished_deepslate.png
    ├── pack.mcmeta
    └── pack.png
```

In `pack.mcmeta`, put

```
{
  "pack": {
    "pack_format": 3,
    "description": "Deepslate for Strata\n§e§oRestart after adding!"
  }
}
```

In `sounds.json`, put

```
{
  "block.deepslate.break": {
    "sounds": [
      "strata:block/deepslate/break1",
      "strata:block/deepslate/break2",
      "strata:block/deepslate/break3",
      "strata:block/deepslate/break4"
    ],
    "subtitle": "subtitles.block.generic.break"
  },
  "block.deepslate.fall": {
    "sounds": [
      "strata:block/deepslate/step1",
      "strata:block/deepslate/step2",
      "strata:block/deepslate/step3",
      "strata:block/deepslate/step4",
      "strata:block/deepslate/step5",
      "strata:block/deepslate/step6"
    ]
  },
  "block.deepslate.hit": {
    "sounds": [
      "strata:block/deepslate/step1",
      "strata:block/deepslate/step2",
      "strata:block/deepslate/step3",
      "strata:block/deepslate/step4",
      "strata:block/deepslate/step5",
      "strata:block/deepslate/step6"
    ],
    "subtitle": "subtitles.block.generic.hit"
  },
  "block.deepslate.place": {
    "sounds": [
      "strata:block/deepslate/place1",
      "strata:block/deepslate/place2",
      "strata:block/deepslate/place3",
      "strata:block/deepslate/place4",
      "strata:block/deepslate/place5",
      "strata:block/deepslate/place6"
    ],
    "subtitle": "subtitles.block.generic.place"
  },
  "block.deepslate.step": {
    "sounds": [
      "strata:block/deepslate/step1",
      "strata:block/deepslate/step2",
      "strata:block/deepslate/step3",
      "strata:block/deepslate/step4",
      "strata:block/deepslate/step5",
      "strata:block/deepslate/step6"
    ],
    "subtitle": "subtitles.block.generic.footsteps"
  }
}
```

_NOTE: Fall (hard-landing) sounds do not have a subtitle and are normally never heard, but Strata provides a client-side option to play these sounds for blocks it creates._

With boilerplate written and assets collected, let's break down `deepslate.txt`. For the primary tile type, put

```
generate deepslate stone
# Allow ores to appear and behave like this block
host
hardness 3
explosionResistance 6
texture strata:blocks/deepslate
# The top of deepslate has a different texture than the other sides
textureUp strata:blocks/deepslate_top
# These sounds come from a sounds.json in Strata's domain
soundEvents strata:block.deepslate.break strata:block.deepslate.step strata:block.deepslate.place strata:block.deepslate.hit strata:block.deepslate.fall
# This special block state has textures randomly mirrored left/right and inverted up/down, but not rotated by 90 or 270 degrees
blockState strata:proto_cube_mi
lang.en Deepslate
# Pirate speak? Aye!
lang.en_pt Tough rock
```

By default, stone tile types convert to and substitute for vanilla stone in recipes that are replicated by Strata to include Strata's items. The same goes for cobblestones, slabs, and so forth (see `convertsTo`). According to [https://bugs.mojang.com/browse/MC-177904](https://bugs.mojang.com/browse/MC-177904), deepslate is not intended to be a replacement for stone in every recipe. Unfortunately, Strata does not have the fine-grained recipe control necessary to match the intended behaviour. If you consider the Mojang bug legitimate and unresolved, then Strata probably does what you want out-of-the-box. If you accept Mojang's stance, then you will need `convertsTo -` and a recipe configuration mod to add the exact recipes.

For secondary tile types, add

```
generate deepslate cobble
hardness 3.5
texture strata:blocks/cobbled_deepslate
lang.en Cobbled Deepslate
lang.en_pt Tough pebbles

generate deepslate stonebrick
hardness 3.5
texture strata:blocks/deepslate_bricks
lang.en Deepslate Bricks
lang.en_pt Bricks o' tough rock

generate deepslate stonepolished
hardness 3.5
texture strata:blocks/polished_deepslate
lang.en Polished Deepslate
lang.en_pt Good lookin' tough rock
```

For tertiary tile types, add

```
generate deepslate cobblestairs
lang.en Cobbled Deepslate Stairs
lang.en_pt Stairs o' tough pebbles

generate deepslate stonebrickstairs
lang.en Deepslate Brick Stairs
lang.en_pt Stairs o' bricks o' tough rock

generate deepslate cobbleslab
lang.en Cobbled Deepslate Slab
lang.en_pt Slab o' tough pebbles

generate deepslate stonebrickslab
lang.en Deepslate Brick Slab
lang.en_pt Slab o' bricks o' tough rock

generate deepslate cobblewall
lang.en Deepslate Cobblestone Wall
lang.en_pt Wall o' tough pebbles

generate deepslate stonebrickwall
lang.en Deepslate Brick Wall
lang.en_pt Wall o' bricks o' tough rock
```

Secondary and tertiary tile types are described with fewer lines each because they take reasonable defaults from their parent tile type. Notice there are fewer blocks, too. Deepslate is not normally found in every form Strata supports. Conversely, the more exotic derivatives like chiseled blocks, cracked blocks, and polished walls are not supported by Strata at this time. Clever use of primary-only tile sets can circumvent this but carries the risk of future incompatibility.

As always, consult `docs/Strata.txt` for detailed documentation.

## Try it out

- Can you create a blackstone resource pack?
