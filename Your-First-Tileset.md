## Introduction

In our final "your first" tutorial, let's make something serious: a deepslate tileset.

[[/images/Your-First-Tileset/deepslate_demo.png|deepslate_demo.png]]

Deepslate is a block introduced in Minecraft 1.17 that has several interesting aspects:

- It can contain ores
- It has a unique texture on the top
- It has unique sounds
- It can be crafted into other blocks
- It has cobble and brick derivatives

...and Strata supports all of these! This makes deepslate an excellent example.

 _NOTE: Strata does not currently support derivatives like, but not limited to, chiseled blocks and polished walls._

## Instructions

Create another resource pack with the following directory structure.

_NOTE: Deepslate assets will not be provided for legal reasons. The tutorial assumes you have an adequate understanding of Minecraft's asset system to acquire them yourself._

```
resourcepacks
└── StrataDeepslate
    ├── assets
    │   └── strata
    │       ├── config
    │       │   └── strata
    │       │       └── tiledata
    │       │           └── strata
    │       │               └── deepslate.txt
    │       ├── sounds
    │       │   └── block
    │       │       └── deepslate
    │       │           ├── break1.ogg
    │       │           ├── break2.ogg
    │       │           ├── break3.ogg
    │       │           ├── break4.ogg
    │       │           ├── place1.ogg
    │       │           ├── place2.ogg
    │       │           ├── place3.ogg
    │       │           ├── place4.ogg
    │       │           ├── place5.ogg
    │       │           ├── place6.ogg
    │       │           ├── step1.ogg
    │       │           ├── step2.ogg
    │       │           ├── step3.ogg
    │       │           ├── step4.ogg
    │       │           ├── step5.ogg
    │       │           └── step6.ogg
    │       ├── sounds.json
    │       └── textures
    │           └── blocks
    │               ├── cobbled_deepslate.png
    │               ├── deepslate_bricks.png
    │               ├── deepslate.png
    │               ├── deepslate_top.png
    │               └── polished_deepslate.png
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

With boilerplate and assets out of the way, let's break down `deepslate.txt`. For the main block, start off with

```
generate deepslate stone
# Ores can take on various properties of this block
host
hardness 3
texture strata:blocks/deepslate
# The top of deepslate has a different texture than the other sides
textureUp strata:blocks/deepslate_top
# These sound events come from a sounds.json in Strata's domain so they get the "strata:" prefix
soundEvents strata:block.deepslate.break strata:block.deepslate.step strata:block.deepslate.place strata:block.deepslate.hit strata:block.deepslate.fall
# This is a special blockstate provided by Strata.
# Sides are randomly mirrored left/right or inverted up/down with no rotation.
blockstate strata:proto_cube_mi
lang.en Deepslate
# Pirate speak? Aye, lad!
lang.en_pt Tough rock
```

For secondary tile types, add

```
generate deepslate cobble
hardness 3.5
texture strata:blocks/cobbled_deepslate
soundEvents strata:block.deepslate.break strata:block.deepslate.step strata:block.deepslate.place strata:block.deepslate.hit strata:block.deepslate.fall
lang.en Cobbled Deepslate
lang.en_pt Tough pebbles

generate deepslate stonebrick
hardness 3.5
texture strata:blocks/deepslate_bricks
soundEvents strata:block.deepslate.break strata:block.deepslate.step strata:block.deepslate.place strata:block.deepslate.hit strata:block.deepslate.fall
lang.en Deepslate Bricks
lang.en_pt Bricks o' tough rock

generate deepslate stonepolished
hardness 3.5
texture strata:blocks/polished_deepslate
soundEvents strata:block.deepslate.break strata:block.deepslate.step strata:block.deepslate.place strata:block.deepslate.hit strata:block.deepslate.fall
lang.en Polished Deepslate
lang.en_pt Good lookin' tough rock
```

For ternary types, add

```
generate deepslate cobblestairs
lang.en Cobbled Deepslate Stairs
lang.en_pt Stairs o' tough pebbles

# This block doesn't exist
# generate deepslate stonestairs
# lang.en Deepslate Stairs

generate deepslate stonebrickstairs
lang.en Deepslate Brick Stairs
lang.en_pt Stairs o' bricks o' tough rock

generate deepslate cobbleslab
lang.en Cobbled Deepslate Slab
lang.en_pt Slab o' tough pebbles

# This block doesn't exist
# generate deepslate stoneslab
# lang.en Deepslate Slab

generate deepslate stonebrickslab
lang.en Deepslate Brick Slab
lang.en_pt Slab o' bricks o' tough rock

generate deepslate cobblewall
lang.en Deepslate Cobblestone Wall
lang.en_pt Wall o' tough pebbles

# This block doesn't exist
# generate deepslate stonewall
# lang.en Deepslate Wall

generate deepslate stonebrickwall
lang.en Deepslate Brick Wall
lang.en_pt Wall o' bricks o' tough rock
```

Ternary types derive most information from their parent (a primary or secondary type) to reduce redundancy. Therefore, there is very little that needs to be defined.

As always, consult `.../docs/Strata.txt` for detailed documentation.

## Test your understanding

- Can you create a blackstone resource pack?
