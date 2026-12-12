---
icon: text-size
---

# Text Effects by Akis

{% hint style="warning" %}
This pack replaces the text core shaders, so other packs or plugins that replace them too (e.g. MythicHud) need to be merged with it.
{% endhint %}

## Text Effects Shader

Color your text with one of the hex codes below and it gets that effect. Works on Minecraft 1.20.4 to 26.4.

![All effects in chat](https://cdn.modrinth.com/data/Ezmcjiu7/images/a9b6c48525b31633c5b66d38c3d91c4d8299643e.gif)

## How to add to Nexo

* Download the pack from [Modrinth](https://modrinth.com/resourcepack/text-effects-by-akis) or [GitHub](https://github.com/YeahAkis/Text-Effects-by-Akis)
* Drop the ZIP into `Nexo/pack/external_packs`
* Run `/n rl all` or restart the server

## How to use

Use the hex code as the color of your text, for example with MiniMessage:

```
<#E6FFFE>This text is rainbow
```

## Effects and their hex codes

| **Effect**       | **Hex Color** | **Effect**           | **Hex Color** |
| ---------------- | ------------- | -------------------- | ------------- |
| White, no shadow | `#4E5C24`     | Orange 3D            | `#E6EBFE`     |
| Rainbow          | `#E6FFFE`     | Flowing colors       | `#E6EBFA`     |
| Wave             | `#E6FFFA`     | Glow                 | `#E6E7FE`     |
| Rainbow wave     | `#E6FBFE`     | Gold shine, sparkle  | `#E6E7FA`     |
| Jump             | `#E6FBFA`     | Shake                | `#E6E3FE`     |
| Rainbow jump     | `#E6F7FE`     | Glitch               | `#E6E3FA`     |
| Blink            | `#E6F7FA`     | Sway                 | `#E6DFFE`     |
| Outline          | `#E6F3FE`     | Pulse                | `#E6DFFA`     |
| Rainbow outline  | `#E6F3FA`     | Pink shadow          | `#E6DBFE`     |
| Gradient         | `#E6EFFE`     | Chromatic aberration | `#E6DBFA`     |
| Purple 3D        | `#E6EFFA`     | Bounce               | `#E6D7FE`     |

## Changing effects

Every effect is set in `assets/minecraft/shaders/include/text_effects_config.glsl` inside the pack, one line per color:

```glsl
TEXT_EFFECT(0xFF00AA) { rainbow(); wave(); outline(0x000000); }
```

The [README](https://github.com/YeahAkis/Text-Effects-by-Akis#changing-effects) lists everything you can put in the braces.

## Animated Glyphs

Sprite animated glyphs, the default on 1.21.10 and newer, work alongside this pack.

Shader based [animated glyphs](../../configuration/glyphs/animated-glyphs.md) use the same core shaders. If your server uses them, the two have to be merged by hand, see [Merging with other shader packs](https://github.com/YeahAkis/Text-Effects-by-Akis#merging-with-other-shader-packs).
