# 🚪 Door Mechanic

Nexo lets you make a furniture that will act as a door.\
You can also specify a few extra options for additional behaviour:

**toggle\_hitbox\_on\_open** - Changes the hitbox from barriers to interactions when opened\
**open\_sound -** The sound to play when opening the door\
**close\_sound -** The sound to play when closing the door\
**open\_properties - T**he same as [Furniture Properties](./#furniture-properties), but only applied in open-state\
**is\_sliding -** If the door is sliding type or normal type\
**automatic\_close\_delay -** A duration of time before the door will close when opened (1t, 2s, 3m, etc...)\
**delay\_hitbox\_toggle -** If the swap to non-solid hitbox should be delayed until door is fully opened\
**hinge -** The side your model is hinged on, `LEFT` (default) or `RIGHT`. `NONE` turns double doors off for this door\
**toggle\_paired -** Whether opening one door of a double door also opens the other. Defaults to `true`

There is also a new **delay-property** which defines the "time to open" for the door.\
If left unspecified, the door immediatly changes state

There is also two types of doors, normal and sliding. A sliding door opens by applying the open\_properties transformations, whilst a normal door applies a rotation

### Double Doors

Placing a door directly beside another door of the same kind, facing the same way, turns them into a double door.\
The new door is mirrored so both doors hinge on their outer sides, and its hitboxes, seats, lights and text are mirrored along with it.\
With `toggle_paired` enabled, opening or closing one door also toggles the other.

Nexo generates the mirrored model in the ResourcePack for you, so no extra model is needed.

```yaml
large_wooden_door:
  Mechanics:
    furniture:
      door:
        hinge: LEFT          # LEFT, RIGHT or NONE
        toggle_paired: true
```

{% hint style="warning" %}
The hitboxes are mirrored even when the model cannot be, like ModelEngine doors, models without elements, or servers that do not use the pack Nexo generates.\
Set `hinge: NONE` on those doors to keep them from pairing
{% endhint %}

{% hint style="info" %}
The paired door only opens if the player could open it themselves, so a door inside someone else's claim stays shut.\
Double doors use `custom_model_data` flag 15 to switch to the mirrored model, so door items should not use that flag themselves
{% endhint %}

**Config Examples:**

{% columns fullWidth="true" %}
{% column width="50%" %}
{% code fullWidth="false" %}
```yaml
large_wooden_door:
  itemname: Large Wooden Door
  Pack:
    model: nexo:item/nexo_furniture/large_wooden_door
  Mechanics:
    furniture:
      limited_placing:
        floor: true
      hitbox:
        barriers: 0..1,0..2,0
      block_sounds:
        place_sound: block.wood.place
        break_sound: block.wood.break
      properties:
        translation: 0,1,0
        delay: 4t
      door:
        open_sound: block.wooden_door.open
        close_sound: block.wooden_door.close
        toggle_hitbox_on_open: true
        open_properties:
          translation: -0.85,1,0
```
{% endcode %}
{% endcolumn %}

{% column width="50%" %}
{% code fullWidth="true" %}
```yaml
large_wooden_sliding_door:
  itemname: Large Wooden Sliding Door
  Pack:
    model: nexo:item/nexo_furniture/large_wooden_door
  Mechanics:
    furniture:
      limited_placing:
        floor: true
      hitbox:
        barriers: 0..1,0..2,0
      block_sounds:
        place_sound: block.wood.place
        break_sound: block.wood.break
      properties:
        translation: 0,1,0
        delay: 4t
      door:
        is_sliding: true
        open_sound: block.wooden_door.open
        close_sound: block.wooden_door.close
        toggle_hitbox_on_open: true
        open_properties:
          translation: -1.5,1,0
```
{% endcode %}
{% endcolumn %}
{% endcolumns %}

{% embed url="https://files.gitbook.com/v0/b/gitbook-x-prod.appspot.com/o/spaces%2FTAoAxayP9PrBtX9UQ5wa%2Fuploads%2Fs8AfcHvnoLucixCBnQlR%2F2025-08-19%2015-57-54.mp4?alt=media&token=cc47ff3d-876b-46a0-8c02-ec72d214423f" %}
