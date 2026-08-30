> [[Home]] · [[TrouserStreak Modules]] · [[TrouserHunting Modules]] · [[TrouserOP-Creative Modules]] · [[Commands]]

This page covers the **TrouserOP/Creative** module category from the Meteor Client modules menu.

## Index

### A–F

- [Airstrike+](#airstrike)
- [ArmorStandImages](#armorstandimages)
- [AutoCommand](#autocommand)
- [AutoDisplays](#autodisplays)
- [AutoNames](#autonames)
- [AutoScoreboard](#autoscoreboard)
- [AutoTexts](#autotexts)
- [AutoTitles](#autotitles)
- [Boom+](#boom)
- [ExplosionAura](#explosionaura)
- [ForceOPBook](#forceopbook)
- [ForceOPSign](#forceopsign)
- [ForceTP](#forcetp)

### G–M

- [HandOfGod](#handofgod)
- [MultiverseAnnihilator](#multiverseannihilator)

### N–S

- [NbtEditor](#nbteditor)
- [OPplayerTPmodule](#opplayertpmodule)
- [OPServerKillModule](#opserverkillmodule)

### T–Z

- [UUIDBan](#uuidban)
- [Voider+](#voider)

---

## Airstrike+

Rains down entities from the sky. (Credits to tax ewasiowon for the original, modified by etianl) **CREATIVEMODE**

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |
| `Entity to Spawn` | **Text** — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt |
| `Mixer` | **Toggle** — Mixes entities. |
| `Entity2 to Spawn` | **Text** — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt |
| `Random Prefix for Name` | **Toggle** — Makes Boss Stacker module not work. |
| `Custom Name` | **Text** — Name the Entity |
| `Rainbow Name Colors` | **Toggle** — Name Colors are randomly selected. |
| `HeightAboveHead` | **Number** — How far from your Characters Y level to spawn at. |
| `speed` | **Number** — speed of entities |
| `delay` | **Number** — its in ticks |
| `Concurrent Spawns` | **Number** — How many entities to spawn per tick. |
| `Airstrike Everyone (OP)` | **Toggle** — REQUIRES OP mode. |

</details>
<details>
<summary><strong>NORMAL Spawn Egg Options</strong></summary>

| Setting | What it changes |
|---|---|
| `CustomNameVisible` | **Toggle** — CustomNameVisible or not. |
| `Absorption Points` | **Number** — How much absorption. |
| `Specify Age` | **Toggle** — Add an Age NBT tag. |
| `Invulnerable` | **Toggle** — Invulnerable or not |
| `ExplosionPower/Radius` | **Number** — For Creepers and Fireballs |
| `Slime/Magma Cube Size` | **Number** — It's size, 100 is really big. |
| `Specify falling_block` | **Toggle** — Add an NBT tag defining what is the falling block. |

</details>
<details>
<summary><strong>AIRSTRIKE EVERYONE Command Options</strong></summary>

| Setting | What it changes |
|---|---|
| `CustomNameVisible` | **Toggle** — CustomNameVisible or not. |
| `Absorption Points` | **Number** — How much absorption. |
| `Specify Age` | **Toggle** — Add an Age NBT tag. |
| `Invulnerable` | **Toggle** — Invulnerable or not |
| `ExplosionPower/Radius` | **Number** — For Creepers and Fireballs |
| `Slime/Magma Cube Size` | **Number** — It's size, 100 is really big. |
| `Specify falling_block` | **Toggle** — Add an NBT tag defining what is the falling block. |

</details>

[Back to top](#trouseropcreative)

---

## ArmorStandImages

Summon images into your world!
This module uses commands to summon invisible armor stands that have colored blocks on their head to form the image.
The image is processed per pixel and similarly colored blocks will be used per pixel.

Made based on code suggested by [Dylanvip2024](https://github.com/Dylanvip2024) **OPERATOR**

[Back to top](#trouseropcreative)

---

## AutoCommand

Run a list of operator commands at the push of a button! (Credits to [aaaasdfghjkllll](https://github.com/aaaasdfghjkllll)) **OPERATOR**

[Back to top](#trouseropcreative)

---

## AutoDisplays

Spams block displays around all player's heads to blind them or text displays around them for trolling and advertising. (Credits to etianl :D) **OPERATOR**

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |
| `Toggle Module if not OP` | **Toggle** — Turn this off to prevent the bug of module always being turned off when you join server. |
| `Spawn for yourself` | **Toggle** — Whether or not to summon displays for yourself. |
| `Kill Entities` | **Toggle** — Whether to remove existing entities before creating new ones. Reduces lag. |
| `Use Command Delay` | **Toggle** — Adds delay between commands to prevent kicks |
| `Command Delay` | **Number** — Ticks between each command |
| `Tick Delay` | **Number** — Delay in ticks before creating block and text displays. |
| `Kill Delay` | **Number** — Delay in ticks before removing existing entities. |
| `Compatibility Mode` | **Toggle** — Use spawn eggs instead of commands (creative only, no OP). |

</details>
<details>
<summary><strong>Block Display Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Block` | **Block** — The block to be displayed. |
| `Block Brightness` | **Number** — Light level of the entity. |

</details>
<details>
<summary><strong>Text Display Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Text Brightness` | **Number** — Light level of the entity. |
| `Background Color` | **Color** — The background color with transparency. |

</details>

[Back to top](#trouseropcreative)

---

## AutoNames

Change player name colors, prefix, suffix in tab and chat. Credits to [DedicateDev](https://github.com/DedicateDev) **OPERATOR**

[Back to top](#trouseropcreative)

---

## AutoScoreboard

Creates a custom scoreboard. Useful for advertising. Credits to [aaaasdfghjkllll](https://github.com/aaaasdfghjkllll) **OPERATOR**

[Back to top](#trouseropcreative)

---

## AutoTexts

Spawns text around you by creating invisible armor stands. Thank you to [DedicateDev](https://github.com/DedicateDev)! **CREATIVEMODE**

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |

</details>
<details>
<summary><strong>Text Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Texts` | **Text list** — Text lines to display |
| `Rainbow` | **Toggle** — Randomly cycles through all available colors |

</details>
<details>
<summary><strong>Spawn Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Radius` | **Number** — Spawn radius |
| `Height` | **Number** — Base spawn height relative to player |
| `Height Variation` | **Toggle** — Enable random height variation |
| `Spawn Delay` | **Number** — Delay between spawns in ticks |
| `Spawn Count` | **Number** — How many to spawn per tick |

</details>
<details>
<summary><strong>Miscellaneous</strong></summary>

| Setting | What it changes |
|---|---|
| `Mute Sounds` | **Toggle** — Prevents playing armor stand placement sounds |

</details>

[Back to top](#trouseropcreative)

---

## AutoTitles

Displays text across the screen of all the individuals who are online on a server. Thank you [ogmur](https://www.youtube.com/@Ogmur) for figuring out the commands. **OPERATOR**

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Toggle Module if not OP` | **Toggle** — Turn this off to prevent the bug of module always being turned off when you join server. |
| `FadeIn Seconds` | **Number** — How long for the title to fadein, in seconds |
| `Duration Seconds` | **Number** — How long for the title to stay for, in seconds |

</details>

[Back to top](#trouseropcreative)

---

## Boom+

Throws entities or spawns them on the targeted block when you click (Credits to tax ewasiowon for the original, modified by etianl) **CREATIVEMODE**

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Entity to Spawn` | **Text** — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma_cube, tnt |
| `Custom Name` | **Text** — Name the Entity |
| `OnTarget` | **Toggle** — spawns on target |
| `speed` | **Number** — fastness of thing |
| `FULLAUTO` | **Toggle** — FULL AUTO BABY! |
| `FULLAUTOTickDelay` | **Number** — Tick Delay for FULLAUTO option. |

</details>
<details>
<summary><strong>Nbt Options</strong></summary>

| Setting | What it changes |
|---|---|
| `CustomNameVisible` | **Toggle** — CustomNameVisible or not. |
| `Health Points` | **Number** — How much health. |
| `Absorption Points` | **Number** — How much absorption. |
| `Age` | **Number** — It's age, 0 is baby. |
| `Invulnerable` | **Toggle** — Invulnerable or not |
| `Never Despawn` | **Toggle** — adds PersistenceRequired tag. |
| `NoAI` | **Toggle** — NoAI |
| `HasVisualFire` | **Toggle** — HasVisualFire or not |
| `NoGravity` | **Toggle** — NoGravity or not |
| `Silent` | **Toggle** — adds Silent tag. |
| `Glowing` | **Toggle** — Glowing or not |
| `Ignited` | **Toggle** — Pre-ignite creeper or not. |
| `Charged Creeper` | **Toggle** — powered creeper or not. |
| `Creeper/TNT Fuse` | **Number** — In ticks |
| `ExplosionPower/Radius` | **Number** — For Creepers and Fireballs |
| `Slime/Magma Cube Size` | **Number** — It's size, 100 is really big. |
| `falling_block entity block` | **Block** — What is created when specifying falling_block as the entity. |

</details>

[Back to top](#trouseropcreative)

---

## ExplosionAura

Spawns creepers at your position as you move that explode instantly. (Credits to etianl :D) **CREATIVEMODE**

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `ExplosionTickDelayAroundPlayer` | **Number** — Tick Delay for exploding around the player. |
| `ClickExplosion` | **Toggle** — spawns on target |

</details>

[Back to top](#trouseropcreative)

---

## ForceOPBook

Create malicious books that can execute commands when clicked. Requires creative mode for you to make them, and requires you to give it to an operator and have them click it. (This is an old method, but credits to etianl for writing this implementation.) **CREATIVEMODE**

[Back to top](#trouseropcreative)

---

## ForceOPSign

Create malicious signs that can execute commands when clicked. Requires creative mode for you to make them, and requires you to give it to an operator and have them place and click it while they are also in creative mode. The signs placed appear blank and commands executed may not appear in the server chat response for commands.\
(Credits to CrushedPixel for their first implementation of a ForceOP sign module https://www.youtube.com/watch?v=KofDNaPZWfg, and to etianl for writing this implementation.) **CREATIVEMODE**

<details>
<summary><strong>Command Modes</strong></summary>

| Setting | What it changes |
|---|---|
| `Version Warning` | **Toggle** — Warns you about the module not working in MC server versions less than 1.20.5. |

</details>
<details>
<summary><strong>Command Parameters</strong></summary>

| Setting | What it changes |
|---|---|
| `Clone Sign Y Level` | **Number** — Clones the sign to this Y level above the sign. |
| `TerminationTop PLAYERS` | **Number** — Height /fill'd around Players |

</details>

[Back to top](#trouseropcreative)

---

## ForceTP

Forcibly teleport any entity you desire.
You can teleport them to wherever you click, to the void, or even to another player's location (if within render distance).
You can also choose to teleport everyone on the server. (Credits to etianl :D) **CREATIVEMODE**

<details>
<summary><strong>UUID Options. Right Click entity to get UUID, or choose playername.</strong></summary>

| Setting | What it changes |
|---|---|
| `All Players` | **Toggle** — Spawn pearls for all players in tab list instead of single target. |
| `Player Name` | **Text** — Player name to get UUID from |

</details>

[Back to top](#trouseropcreative)

---

## HandOfGod

Runs the "/fill" command in many different ways. Destroy worlds with ease! (Credits to etianl :D) **OPERATOR**

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |
| `Permission Level Hold` | **Toggle** — Prevents the code running until you get the correct permission level. |

</details>
<details>
<summary><strong>Click Options</strong></summary>

| Setting | What it changes |
|---|---|
| `ClickBlock` | **Block** — What is created when clicking (Default: Lava) |
| `Replace Blocks` | **Toggle** — Replace certain blocks in the selection instead of all blocks |
| `ClickWidth` | **Number** — The width of the click fill |
| `ClickHeight` | **Number** — The height of the click fill |
| `ClickDepth` | **Number** — The depth of the click fill |
| `Lightning` | **Toggle** — Lightning on/off |
| `SweepAwayRadius` | **Number** — radius |
| `SweepAwayStartingDistance` | **Number** — Starting distance from character for the sweeper. |

</details>
<details>
<summary><strong>Player-Centered Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Replace Blocks` | **Toggle** — Replace certain blocks in the selection instead of all blocks |
| `Replacement Block` | **Block** — What is put in place of the replaced blocks (Default: Lava) |
| `NukeAroundPlayer` | **Toggle** — Runs /fill air around you every tick. |
| `MagicEraserDistance` | **Number** — Distance from player which the layer is /fill'ed |
| `VoiderAura` | **Toggle** — Runs /fill on a single layer to your specified radius in a range from above your head to beneath your feet. |
| `VerticalRange` | **Number** — How Far vertically from player to void. |
| `Roofer` | **Toggle** — Runs /fill on the world at a set height |
| `radius` | **Number** — radius |
| `height` | **Number** — height |
| `TickDelay` | **Number** — Tick Delay for running /fill. |

</details>
<details>
<summary><strong>Troll Other Players!</strong></summary>

| Setting | What it changes |
|---|---|
| `Replace Blocks` | **Toggle** — Replace certain blocks in the selection instead of all blocks |
| `OtherPlayerWidth` | **Number** — Width /fill'd around player |

</details>
<details>
<summary><strong>Troll Non-Player Entities!</strong></summary>

| Setting | What it changes |
|---|---|
| `Replace Blocks` | **Toggle** — Replace certain blocks in the selection instead of all blocks |

</details>

[Back to top](#trouseropcreative)

---

## MultiverseAnnihilator

Deletes every world listed on a server that has the Multiverse plugin installed. (credits to [ogmur](https://www.youtube.com/@Ogmur) for writing this) **OPERATOR**

[Back to top](#trouseropcreative)

---

## NbtEditor

Generates items with modified NBT data.  (Credits to etianl :D) **CREATIVEMODE**

<details>
<summary><strong>Nbt Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Copy Itemstack` | **Toggle** — Copies the item as well as NBT data. |
| `Entity to Spawn` | **Text** — What is created. Ex: fireball, villager, minecart, lightning_bolt, magma cube, area effect cloud |
| `Item to create.` | **Item** — Pick one. If you aren't already holding an item this is what you get. |
| `CustomNameVisible` | **Toggle** — CustomNameVisible or not. |
| `Absorption Points` | **Number** — How much absorption. |
| `Age` | **Number** — It's age, 0 is baby. |
| `Invulnerable` | **Toggle** — Invulnerable or not |
| `ExplosionPower/Radius` | **Number** — For Creepers and Fireballs |
| `Slime/Magma Cube Size` | **Number** — It's size, 100 is really big. |
| `Effects` | **Status effect list** — List of potion effects. |
| `Potion Duration(ticks)` | **Number** — Potion Duration in ticks |
| `Potion Amplifier` | **Number** — Potion Amplifier |
| `Enchants` | **EnchantmentList** — List of enchantments. |
| `Enchantment Level` | **Number** — Enchantment Level. |

</details>
<details>
<summary><strong>Area Effect Cloud Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Cloud Duration(ticks)` | **Number** — Cloud Duration in ticks |
| `Cloud Radius` | **Number** — Cloud Radius in blocks |
| `Cloud Particle` | **Text** — Cloud particles. Examples: note, flame, block cobblestone, item apple, item lava_bucket, block_marker dirt, falling_dust sand |

</details>

[Back to top](#trouseropcreative)

---

## OPplayerTPmodule

Uses operator commands to teleport you to each player online one by one at the push of a button, or those players to you one by one. (Thank you to [ogmur](https://www.youtube.com/@Ogmur) for the idea.) **OPERATOR**

[Back to top](#trouseropcreative)

---

## OPServerKillModule

Runs a set of operator commands to disable a server and cover up the tracks of the kill command. (Credits to etianl :D) **OPERATOR**

[Back to top](#trouseropcreative)

---

## UUIDBan

Uses funny Operator level commands to ban a player.

- First, the target player gets kicked.
- Then after a delay an entity is created using /summon with their UUID. **This prevents the targeted player from joining back until that entity is killed by /kill.**

You can choose a target player by either right clicking on them, or by typing in their name. There is also an option to execute commands for all players simultaneously.
Commands are executed by either pressing the attackKey, or on a tick delay if that is disabled.

Originally created by KI10, modified heavily by etianl. Thank you to KI10 for the new ban method! **OPERATOR**

---

## Voider+

Runs /fill commands from the top down. (Credits to tax ewasiowon for the original, modified by etianl) **OPERATOR**

---

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |
| `Toggle Module if not OP` | **Toggle** — Turn this off to prevent the bug of module always being turned off when you join server. |
| `radius` | **Number** — radius |
| `UsePlayerY` | **Toggle** — Use the player's Y level for calculating where voider will start. |
| `maxheight` | **Number** — maxheight |
| `minheight` | **Number** — minheight |

</details>

[Back to top](#trouseropcreative)

---
