---
cover: >-
  https://cdn.discordapp.com/attachments/896841738621177896/966831327984893992/unknown.png
coverY: 0
---

# 🧑‍🌾 Farming Mechanic

### How does it work?

Nexo lets you make plants out of furniture that grow through stages you define.\
Each stage is its own Nexo item with an `evolution`-section pointing to the next stage.

**delay -** How long the plant needs before it can grow to the next stage (10s, 2m, ...)\
**probability -** The chance, from 0 to 1, that the plant grows each time it is checked once the delay has passed. Defaults to `1`\
**light\_boost -** Makes the plant grow faster when the light level at it is high enough\
&#x20;   **minimum\_light\_level -** The light level needed for the boost\
&#x20;   **boost\_tick -** How many extra ticks of growth the plant gets per check while lit\
**rain\_boost\_tick -** How many extra ticks of growth the plant gets per check while it rains on it. Covered plants do not get the boost\
**bone\_meal\_chance -** The chance, from 0 to 1, that bone meal grows the plant to the next stage\
**next\_stage -** The Nexo item the plant grows into. Leave it out on the last stage

**farmland\_required** is set on the furniture itself, and removes the plant when the block below it is not farmland.

```yaml
rose_plant:
  itemname: "<gradient:#46EEAA:#2CBFC7>Rose Plant"
  material: COOKED_BEEF
  Pack:
    model: custom/plants/rose_stage_1

rose_seed:
  itemname: "<gradient:#46EEAA:#2CBFC7>Rose Seed"
  material: PAPER
  Mechanics:
    furniture:
      item: rose_plant_stage1
      farmland_required: true
      evolution:
        delay: 10s
        probability: 0.5
        light_boost:
          minimum_light_level: 10
          boost_tick: 100
        rain_boost_tick: 100
        bone_meal_chance: 0.5
        next_stage: rose_plant_stage1
      drop:
        silktouch: true
  Pack:
    model: custom/plants/rose_stage_1
```

How often plants are checked is set with `evolution_check_delay` in `mechanics.yml`, in ticks:

```yaml
furniture:
  evolution_check_delay: 200
```

Every check adds that many ticks of growth, plus any light or rain boost.\
Once the growth reaches the `delay`, each check rolls the `probability` until the plant grows.

### First stage

```yaml
rose_plant_stage1:
  material: PAPER
  Mechanics:
    furniture:
      farmland_required: true
      evolution:
        delay: 10s
        probability: 0.5
        light_boost:
          minimum_light_level: 10
          boost_tick: 100
        bone_meal_chance: 0.5
        next_stage: rose_plant_stage2
      drop:
        silktouch: true
  Pack:
    model: custom/plants/rose_stage_1
```

### Second stage

```yaml
rose_plant_stage2:
  material: PAPER
  Mechanics:
    furniture:
      farmland_required: true
      evolution:
        delay: 10s
        probability: 0.5
        light_boost:
          minimum_light_level: 10
          boost_tick: 100
        bone_meal_chance: 0.5
        next_stage: rose_plant_stage3
      drop:
        silktouch: true
  Pack:
    model: custom/plants/rose_stage_2
```

### Third stage

```yaml
rose_plant_stage3:
  material: PAPER
  Mechanics:
    furniture:
      farmland_required: true
      drop:
        silktouch: true
        loots:
          - { nexo_item: rose_seed, max_amount: 2, probability: 0.75 }
          - { nexo_item: rose_plant, max_amount: 5, probability: 0.55 }
  Pack:
    model: custom/plants/rose_stage_3
```

The plants can have as many stages as you want.\
Each stage needs its own model, made by you, the plugin does not generate them.

***
