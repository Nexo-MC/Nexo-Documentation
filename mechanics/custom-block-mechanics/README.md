# 📦 Custom Block Mechanics

Nexo has several options for making Custom Blocks.\
They all come with a few restrictions due to the nature of how custom blocks can be implemented.\
NOTEBLOCK type custom blocks are for normal 1x1x1 blocks like Stone, Dirt etc...\
It uses the vanilla NoteBlock and thus disables most of the redstone functionality for it\
\
CHORUSBLOCK type custom blocks are based on the Chorus Plant block.\
It is mainly used for transparent blocks, like leaves.\
The hitbox is not a normal 1x1x1 so it is adviced to only use this for transparent block needs\
\
STRINGBLOCK type custom blocks are for plants, decoration etc...\
It uses the vanilla TripWire block and thus disables most of the redstone functionality for it

Every type of custom block can also emit [light](custom-block-light.md) and pick between several [variants](block-variants.md) when placed.

{% hint style="danger" %}
On all Paper-Servers you are HEAVILY recommended to disable block-updates for the types of custom blocks you plan to use.\
These can be found in \`MyServerFolder/configs/paper-global.yml\`
{% endhint %}

{% hint style="warning" %}
Due to the nature of Custom Blocks, these for the most part completely disable the original blocks vanilla functionality.\
NOTEBLOCK-type does have an option to "reimplement" the functionality, but it has some minor flaws.\
STRINGBLOCK-type completely disables vanilla functionality.\
If you want either of these, you will likely have to disable these mechanics.
{% endhint %}

## Custom Block Sounds

Custom blocks play their own `block_sounds` by muting the vanilla wood and stone sounds in the ResourcePack.\
Nexo then plays a copy of the vanilla sound for normal blocks that use them.\
Wood sounds are muted when `custom_block_sounds` is enabled. Stone sounds are muted when StringBlocks or Furniture use custom sounds.

```yaml
custom_blocks:
  custom_block_sounds:
    enabled: true
    # If false, mobs stepping or falling on custom blocks also play their sounds
    players_only: true
```

With `players_only: false`, mobs walking on custom blocks play the block's step and fall sounds, like players do.\
Silent mobs are skipped. Leave it on if you notice lag from many mobs walking on custom blocks
