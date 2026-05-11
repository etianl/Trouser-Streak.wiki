> [[Home]] · [[TrouserStreak Modules]] · [[TrouserHunting Modules]] · [[TrouserOP-Creative Modules]] · [[Commands]]

This page covers the **TrouserStreak** module category from the Meteor Client modules menu.

## Index

### A–F

- [Aim Bot](#aim-bot)
- [AnHero](#anhero)
- [Attribute Swap](#attribute-swap)
- [AutoDrop](#autodrop)
- [AutoLavaCaster](#autolavacaster)
- [AutoMountain](#automountain)
- [AutoStaircase](#autostaircase)
- [AutoTnt](#autotnt)
- [Auto Wither](#auto-wither)
- [BetterAutoSign](#betterautosign)
- [BetterScaffold](#betterscaffold)
- [BlockListMineCommand](#blocklistminecommand)
- [BoatKill](#boatkill)
- [BoatNoclip](#boatnoclip)
- [Book And Quill Dupe](#book-and-quill-dupe)
- [BungeeSpoofer](#bungeespoofer)
- [Crossbow Machine Gun](#crossbow-machine-gun)
- [FreeBoatRide](#freeboatride)
- [FlightAntikick](#flightantikick)

### G–M

- [InfiniteElytra](#infiniteelytra)
- [Infinite Reach](#infinite-reach)
- [InfiniteTools](#infinitetools)
- [Inventory Dupe](#inventory-dupe)
- [InstaMineNuker](#instaminenuker)
- [InstaSafetyBox](#instasafetybox)
- [ItemTractorBeam](#itemtractorbeam)
- [KnockBackModifier](#knockbackmodifier)
- [LavaAura](#lavaaura)
- [LecternCrash](#lecterncrash)
- [MaceKill](#macekill)
- [MultiUse](#multiuse)

### N–S

- [Packet Delay](#packet-delay)
- [PlayerJoinedAlarm](#playerjoinedalarm)
- [PortalGodMode](#portalgodmode)
- [ProjectileLauncher](#projectilelauncher)
- [Projectile Teleport](#projectile-teleport)
- [RedstoneNuker](#redstonenuker)
- [RemoteEnderChest](#remoteenderchest)
- [ShulkerDupe](#shulkerdupe)
- [SpearKill](#spearkill)
- [StatsHud](#statshud)
- [StorageLooter](#storagelooter)
- [SuperInstaMine](#superinstamine)

### T–Z

- [Teleport](#teleport)
- [TPAura](#tpaura)
- [TPFly](#tpfly)
- [TrailMaker](#trailmaker)
- [TrouserBuild](#trouserbuild)

---

## Aim Bot

Locks your view onto the LivingEntity that you were aiming at when the module is activated. (requested by DXRK-0078 in [Issue: 169](https://github.com/etianl/Trouser-Streak/issues/169))

[Back to top](#trouserstreak-modules)

---

## AnHero

Become An Hero! (Credits to etianl :D)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Hero Multiplier` | **Number** — The multiplier value for how fast to become an hero. |

</details>

[Back to top](#trouserstreak-modules)

---

## Attribute Swap

Swaps the current main hand item with another item on the hotbar for a single tick when you attack an entity. The attributes from the target item you are swapping to will be applied to the item you are swapping from. (Credits to [DonKisser](https://github.com/DonKisser) for this module! Their inspiration was this video: https://www.youtube.com/watch?v=q99eqD_fBqo)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `shield-breaker` | **Toggle** — Swap to an axe from your hotbar when attacking to disable the shield of someone who is blocking. |
| `Shield Breaker No Swap` | **Toggle** — Do not attribute swap to another item after shield is broken |
| `target-slot` | **Number** — The hotbar slot to swap to when attacking. |
| `swap-back` | **Toggle** — Swap back to the original slot after a short delay. |
| `swap-back-delay` | **Number** — Delay in ticks before swapping back to the previous slot. |

</details>

[Back to top](#trouserstreak-modules)

---

## AutoDrop

Drops the stack in your selected slot, or choose a slot to dump. (Credits to etianl :D)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `No Throw Tools` | **Toggle** — No Throw tools |

</details>

[Back to top](#trouserstreak-modules)

---

## AutoLavaCaster

Timer based lavacasting bot. Aim at the top of the block you want to cast on and activate the module. (Credits to etianl :D) 

It places lava, then after an amount of time removes the lava, places the water after a specified delay, removes it after a specified delay, it will build the mountain upward, tower you up and repeat. 
 
**AutoLavaCaster Notes:**\
By default the timings are based on the last set of stairs made with AutoMountain! (UseLastMountain mode)
- UseLastMountain timing mode calculates the flow rate correctly if the top of the mountain is a 45 degree angle and the rest is going straight down to the ground.
- Do not disable AutoMountain before done building the mountain you want to cast on, it can break the timing for the above option. Pause by pressing useKey if you intend to make more stairs on that mountain.
- The FortyFiveDegreeStairs timing mode estimates based on 45degree stairs down to sealevel(Y63), or down to Y-60 if you are below Y64.
- The ChooseBottomY timing mode estimates time based on 45degree stairs going down to the Y level you set.
- If you insist upon **not** starting AutoMountain paused, you can get the correct timing for the UseLastLowestBlockfromAutoMountain in AutoLavaCaster by
  1: ENABLE ResetLowestBlockOnDEACTIVATE in AutoLavaCaster and
  2: DISABLE ResetLowestBlockOnACTIVATE in AutoMountain.
  This will return the lowest block placed with AutoMountain until AutoLavacast is used.
- You can reset lowestblock after doing the above by enabling and disabling AutoLavaCaster or by pressing the button in AutoMountain options.
- **Do not use Timer with this module.**
- Rotating your character will break AutoLavaCaster. Disable rotate options in Freecam, Killaura, and any others that will rotate you when casting.
- The timing will break if the server is under 15TPS.
- If using AutoPosition and only slightly standing on a block (as far off the edge as you can get holdingshift) it will break.

<details>
<summary><strong>Timer Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `EstimateLavaTimer` | **Toggle** — ChooseBottomY mode estimates time based stairs going down to the Y level you set in the timer options from your position. |

</details>

[Back to top](#trouserstreak-modules)

---

## AutoMountain

Builds stairs for making lavacasts! (Credits to etianl :D)(Loosely based on the AutoStaircase from [Frostburn Client](https://github.com/evaan/FrostBurn))

Includes a "MountainMakerBot" option! https://www.youtube.com/watch?v=EbZs6FZrNjg

**AutoMountain Controls:**
- MouseTurn option on by default allows stairs building to be controlled by look direction.
- UseKey (Right Click) starts and pauses mountain building.
- Left and RightKeys turn stairs building.
- ForwardKey makes stairs up, Back Key makes stairs down.
- JumpKey adjusts spacing of stairs according to the OnDemandSpacing value.
- Start building, then hold SneakKey and also hold Left or RightKey as well to build stairs diagonally. Release left or right key first to continue building in the direction you were prior.

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Blocks to not use` | **Block list** — Do not use these blocks for mountains. |
| `Disable On Disconnect` | **Toggle** — Toggles the Module off when you disconnect. |

</details>
<details>
<summary><strong>Timings</strong></summary>

| Setting | What it changes |
|---|---|
| `TimerMultiplier` | **Number** — The multiplier value for Timer. |
| `DiagonalSwitchDelay` | **Number** — Delays switching direction by this many ticks when building diagonally. |
| `PauseBasedAntiKick` | **Toggle** — Helps if you're flying, or sending too many packets. |

</details>
<details>
<summary><strong>Build Options</strong></summary>

| Setting | What it changes |
|---|---|
| `UpwardBuildLimit` | **Number** — sets the Y level at which the stairs stop going up |
| `DownwardBuildLimit` | **Number** — sets the Y level at which the stairs stop going down |
| `InvertDir@UpwardLimitOrCeiling` | **Toggle** — Inverts Direction from up to down, shortly before you reach your set limit or a ceiling. |

</details>

[Back to top](#trouserstreak-modules)

---

## AutoStaircase

Builds stairs upward in the direction you are facing by running forward and jumping. (Credits to [majorsopa](https://github.com/majorsopa) for writing the original in the [Frostburn Client](https://github.com/evaan/FrostBurn). I just made it work good)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `ViewAngle` | **Number** — Angle of your view |

</details>

[Back to top](#trouserstreak-modules)

---

## AutoTnt

Automatically ignites tnt you placed. It will either be ignited immediately or after some ticks. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## Auto Wither

This allows you to build withers with just one click! (Skidded the module from here [Source](https://github.com/Germanminer/MeteorServerUtils/blob/master/src/main/java/com/example/addon/modules/AutoWither.java). Made by [Germanminer](https://github.com/Germanminer)!
Thank them for their efforts!)

[Back to top](#trouserstreak-modules)

---

## BetterAutoSign

Automatically writes signs with the text you specify. Includes a "Sign Aura" option which rewrites all the surrounding signs. (Credits to Meteor-Tweaks for BetterAutoSign, and to [stever9487](https://github.com/stever9487) for the Sign Aura based off of Meteor Rejects' Chest Aura.)

[Back to top](#trouserstreak-modules)

---

## BetterScaffold

Give you more options for scaffolding such as bigger range. (Credits to Meteor-Tweaks)

[Back to top](#trouserstreak-modules)

---

## BlockListMineCommand

Adds a custom Baritone #mine command to your message history containing all the blocks in a blocklist that are near you. Press T then up arrow, then ENTER key to execute the command. BETTER CHAT module is recommended for infinitely long commands. (Credits to etianl :D)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Block Scan Range (vertical)` | **Number** — How far from the player's Y level to scan for matching blocks in the list. (Will only scan within the game's ) |

</details>

[Back to top](#trouserstreak-modules)

---

## BoatKill

Kills passengers in a boat using funny packets. Is patched in Minecraft 1.21.2. (Credits to [filepile](https://github.com/not-filepile) for writing this and [Nxyi](https://github.com/Nxyi) for making it only kill the passenger!)

[Back to top](#trouserstreak-modules)

---

## BoatNoclip

Allows you to disable clipping of blocks when you are in a boat. Currently only tested to be working in Paper servers of Minecraft version 1.21.11. It likely works in more servers too! (Credits to [agreed](https://github.com/aisiaiiad): [PR179](https://github.com/etianl/Trouser-Streak/pull/179)

[Back to top](#trouserstreak-modules)

---

## Book And Quill Dupe

Overflows data in a book's title to cause dupes and chunk bans. (Credits to [Thorioum](https://github.com/Thorioum)!)

<details>
<summary><strong>Book And Quill Dupe only works in servers up to version 1.21, or Vanilla 1.21.1.+</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |

</details>

[Back to top](#trouserstreak-modules)

---

## BungeeSpoofer

Allows you to join servers with an exposed bungeecord backend. (Thank you [DAMcraft](https://github.com/DAMcraft/MeteorServerSeeker))

[Back to top](#trouserstreak-modules)

---

## Crossbow Machine Gun

Turns your crossbow into a machine gun. Hold right click to activate! (Credits to [agreed](https://github.com/aisiaiiad) for making this!)

[Back to top](#trouserstreak-modules)

---

## FreeBoatRide

Gives fun boat rides to your passengers. It only works well on Paper servers with no anticheat.\
**Try giving your friend a boat ride, it will be fun I promise.**

[Back to top](#trouserstreak-modules)

---

## FlightAntikick

Moves you down on a tick-based timer. Added in due to the lack of a "Normal" mode antikick for velocity Flight in MeteorClient. Bind it to the same key as Flight. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## InfiniteElytra

Automatically toggles Elytra on/off to conserve durability and auto-uses rockets maintaining flight. (Written by etianl with inspiration from this video https://www.youtube.com/watch?v=WYIMsWBxIhI)

[Back to top](#trouserstreak-modules)

---

## Infinite Reach

Allows you to do things at a further distance than would normally be allowed. It relys on sending packets to allow you to blink to the target and back while attacking.
(Thank you to [agreed](https://github.com/aisiaiiad) for the origina! I just added handling for things other than attacking)

**Important notes:**
- While using this you may rarely take fall damage.
- If MaceKill is enabled with this you will not blink back to the start position, or it may not work at all if you are attacking with a mace.
- "Clip up" option is not available with vanilla mode because those servers do not allow enough movement packets.
- If "Clip up" is enabled and "Home Teleport" is disabled and you are NOT using a Mace you will likely die to fall damage.

**Fall damage while flying can be avoided if attacking with a Mace because it will always Mace Smash when you are flying above the target.**\
***This allows you to do Mace Smashes from a long range on vanilla servers!***

[Back to top](#trouserstreak-modules)

---

## InfiniteTools

Swaps to a junk version of the same tool you are using to conserve durability. (This was written based on the AttributeSwap module. Thank you to therandomdude for the idea! https://github.com/etianl/Trouser-Streak/issues/134)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Swap to Weakest Tool` | **Toggle** — Swaps to the weakest tool on your hotbar of the same variety as what you are using. |
| `target-slot` | **Number** — The hotbar slot to swap to when breaking blocks. |
| `swap-back` | **Toggle** — Swap back to the original slot after a short delay. |
| `swap-back-delay` | **Number** — Delay in ticks before swapping back to the previous slot. |

</details>

[Back to top](#trouserstreak-modules)

---

## Inventory Dupe

Enables a Dupe button which duplicates things in your crafting slots. **Only works on Minecraft servers on version 1.17.** (Credit to ItsVen and Da0neDatGotAway for creation of the dupe, and to B2H990 for making the fabric mod.)

[Back to top](#trouserstreak-modules)

---

## InstaMineNuker

Sends packets to instantly mine the blocks around you until they are gone. There is an option in it to make it only target instamineable blocks. (Credits to etianl and to Meteor Client as well as Meteor Rejects for some borrowed code)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Only break Instamineable blocks` | **Toggle** — Only breaks the Instamineable blocks |

</details>

[Back to top](#trouserstreak-modules)

---

## InstaSafetyBox

Places a box around you for safety using the hardest blocks available in your hotbar. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## ItemTractorBeam

Sucks up items from a very far distance using hunger points. Only works well for items on the same Y level. (Code based off of the InstaKill by Saturn5Vfive!)\
**Use this to get your netherite that is floating in lava! You will not burn if lava position is your Y-1.**

[Back to top](#trouserstreak-modules)

---

## KnockBackModifier

Modifies the direction of the knockback that you inflict. Requires you to be sprinting or using a knockback enchanted item.
This can be used to knock your target towards yourself, or to the side which would greatly affect their accuracy when pvping.

Made by etianl based on the method described by Marlow here: https://www.youtube.com/watch?v=7t0PyqYsac8

[Back to top](#trouserstreak-modules)

---

## LavaAura

Automatically lava buckets an entity's position on a tick delay, or sets the entity on fire. Also has the option of placing on every block face. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## LecternCrash

Crash 1.18.X vanilla servers and possibly below using lecterns. (Credits to Coderx-Gamer)

[Back to top](#trouserstreak-modules)

---

## MaceKill

Makes Maces do high damage by spoofing a teleport up then back down. Can also bypass totems! (Credits to etianl :D)

<details>
<summary><strong>Values higher than 22fall/4spam only work on Paper/Spigot</strong></summary>

| Setting | What it changes |
|---|---|
| `swing arm` | **Toggle** — Does not send movement packets if the attack was blocked. (prevents death) |
| `Fall height` | **Number** — Simulates a fall from this distance |
| `# spam packets` | **Number** — 4 required for max vanilla teleport of 22 blocks. 10 blocks distance per packet allowed in Paper. |

</details>
<details>
<summary><strong>Totem Bypass (PAPER ONLY)</strong></summary>

| Setting | What it changes |
|---|---|
| `# of Attacks` | **Number** — This many attacks. |

</details>

[Back to top](#trouserstreak-modules)

---

## MultiUse

Does the item use action more than once per item use. (Credits to [maytrixc](https://github.com/maytrixc))

[Back to top](#trouserstreak-modules)

---

## Packet Delay

Delays sent and received packets by a certain amount of ticks. Part of this code was skidded from Meteor Client's Packet Canceller module. (requested by DXRK-0078 in [Issue: 169](https://github.com/etianl/Trouser-Streak/issues/169))

[Back to top](#trouserstreak-modules)

---

## PlayerJoinedAlarm

Makes noise when a player joins the server or if they enter render distance. (Credits to etianl :D)

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Alarm on Player in Render Distance` | **Toggle** — rings alarms when player enters render distance |

</details>
<details>
<summary><strong>Player Entering Render Distance</strong></summary>

| Setting | What it changes |
|---|---|
| `Text Notification` | **Toggle** — Puts a notification in chat about who came into render distance. |

</details>

[Back to top](#trouserstreak-modules)

---

## PortalGodMode

Makes you invincible after you walk through a portal. You will not be able to move while invincible until you disable the module.

[Back to top](#trouserstreak-modules)

---

## ProjectileLauncher

Teleports you behind yourself then back to your original position to apply high velocity to the item you are using.\
**This allows Bows to instakill once more!**
You could also use this module to launch an ender pearl **very** far.\
There is also a **"Bow Machinegun"** option which can turn your your bow into a machinegun for rapid firing of high velocity arrows like bullets!

Thank you to [agreed](https://github.com/aisiaiiad) for demonstrating the increased velocity working and telling me about it which allowed me to recreate it. Also another small thanks to s1arvion from our Discord server for also confirming it's possible.

Thank you to Saturn5Vfive the code for legacy mode. (The original BowInstaKill method)

[Back to top](#trouserstreak-modules)

---

## Projectile Teleport

Teleports you above the target's position to launch a projectile at high speed toward the top of their head. It can be used as an instakill aura for bows. Press and/or hold the useKey to launch things at people's positions. Works best on Paper servers.

Thank you to [agreed](https://github.com/aisiaiiad) for making this! I only added a couple small things.

[Back to top](#trouserstreak-modules)

---

## RedstoneNuker

It's just the regular Nuker module from Meteor client, customized to only break things that generate redstone signals. Also with included AutoTool. Keeps you safer when placing lots of TNT. (Credits to Meteor Client for the borrowed code.)

[Back to top](#trouserstreak-modules)

---

## RemoteEnderChest

This module allows you to store an ender chest GUI far away from the original chest, allowing you to store or take things out wherever. (Thank you to Mr. Skills93 for the idea. Credits to etianl for the module. :D)

You can even destroy the ender chest and still retain it's menu!

**Opening your inventory, pressing the Escape key, or transitioning through portals will close the GUI and break your link with the Ender Chest!!!**

To allow normal player movement many controls had to be routed around this GUI.
*This can make for some wacky behaviour sometimes*

**Video demonstration: https://www.youtube.com/watch?v=Bv48zq_w58Y**

**Keys that have been routed past the GUI currently:**
- Meteor Module hotkeys
- Attack/Mining
- Use (kinda janky because we had to implement interactItem/Block/Entity)
- Forward
- Back
- Left
- Right
- Jump
- Sneak
- Sprint
- 1-9 keys for hotbar
- Scroll Wheel up/down hotbar cycling
  
**Keys I would like to implement but HAVE NOT:**
- SwapHand (default F)
- DropItem (default Q)
- Chat (default T)
- Some of the F keys, I noticed F5 doesn't work.

[Back to top](#trouserstreak-modules)

---

## ShulkerDupe

Duplicate the contents of a shulker when pressing "Dupe" in the shulker menu. Only works on Vanilla, Forge, and Fabric servers 1.19 and below. (Credits to Allah-Hack, I just made the buttons, and make it dupe slot1 as well.)

[Back to top](#trouserstreak-modules)

---

## SpearKill

Increases spear damage! Lunge mode uses increased velocity and Blink mode delays packets allowing normal movement. Thank you to [Kimtaeho](https://github.com/needitem) for Blink mode! Credits to etianl for the Lunge mode. :D

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable NoFall While Charging` | **Toggle** — Prevents fall damage when lunging downward quickly. |
| `Target Entities` | **Entity type list** — Entities to whitelist/blacklist |

</details>
<details>
<summary><strong>Blink Lunge Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Blink+Lunge` | **Toggle** — Combine Blink mode with velocity based lunging. |

</details>
<details>
<summary><strong>Blink Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Force Flush Distance` | **Number** — Distance to force a flush |
| `Aimbot` | **Toggle** — Lock on to target |

</details>

[Back to top](#trouserstreak-modules)

---

## StatsHud

Adds a text display on screen detailing some things drawn from the Statistics page.

The stats are pulled from the server you are playing on for the character you are playing, which ensures accuracy. (Credits to etianl :D)

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `scale` | **Number** — Scale of the HUD text (1.0 = normal, 0.5 = half size, 2.0 = double size). |
| `text-color` | **Color** — Color of the HUD text. |
| `text-shadow` | **Toggle** |
| `background` | **Toggle** — Show a background behind the HUD. |
| `background-color` | **Color** — Background color. |
| `padding` | **Number** — Background padding around text. |
| `pos-x` | **Number** — X position of the HUD. |
| `pos-y` | **Number** — Y position of the HUD. |
| `update-interval` | **Number** — Update stats every X ticks (20 ticks = 1 second). |

</details>
<details>
<summary><strong>Sync</strong></summary>

| Setting | What it changes |
|---|---|
| `auto-sync` | **Toggle** — Automatically request stats from server by sending a packet. |
| `sync-delay` | **Number** — Delay between sync packets (seconds). |

</details>
<details>
<summary><strong>Order and Formatting</strong></summary>

| Setting | What it changes |
|---|---|
| `stat-order` | **Text list** — Order stats appear in HUD. Default: playtime, distancetravelled, blocksbroken, mobskilled, playerkills, itemscrafted, itemsused, itemspickedup, deaths, timesincedeath, timesincesleep |
| `hourly-rates` | **Toggle** — Show hourly rates for stats. Based on total play time. |

</details>
<details>
<summary><strong>Stats</strong></summary>

| Setting | What it changes |
|---|---|
| `play-time` | **Toggle** — Show total play time. |
| `distance-travelled` | **Toggle** — Show distance travelled. |
| `blocks-broken` | **Toggle** — Show blocks broken count. |
| `blocks` | **Block list** |
| `mobs-killed` | **Toggle** — Show total mobs killed. |
| `mobs` | **Entity type list** |
| `players-killed` | **Toggle** |
| `items-crafted` | **Toggle** — Show items crafted count. |
| `items-crafted` | **Item list** |
| `items-used` | **Toggle** — Show items used count. |
| `items-used` | **Item list** |
| `items-picked-up` | **Toggle** — Show items picked up count. |
| `items-picked-up` | **Item list** |
| `deaths` | **Toggle** |
| `time-since-death` | **Toggle** — Show time since last death. |
| `time-since-sleep` | **Toggle** — Show time since last sleep. |

</details>

[Back to top](#trouserstreak-modules)

---

## StorageLooter

Automatically steals stuff from storage containers, and can put junk items in there too. (Credits to etianl :D)

<details>
<summary><strong>Settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Disable on Disconnect` | **Toggle** — Disables module on disconnecting |
| `Stop Looting on Full Inv` | **Toggle** — Disables looting when inventory is full |
| `Swap Lesser Stacks for Better Stacks` | **Toggle** — Applies to the Food, Block, And Wood item lists as well as equipment selected in the Items with limits list. |
| `Move Overlimit Items to Container` | **Toggle** — If enabled, items over the set limits will be moved to the container if there are empty slots. |
| `Move Junk Items to Container` | **Toggle** — If enabled, items over the set limits will be moved to the container if there are empty slots. |
| `Junk Items` | **Item list** — Select the items to get rid of. |
| `Containers to loot from` | **Item list** — Select the containers to loot. |
| `Max Clicks Per Tick` | **Number** — Maximum number of clicks per tick when moving items. |

</details>
<details>
<summary><strong>Auto Open Options</strong></summary>

| Setting | What it changes |
|---|---|
| `Auto Open Storage Containers` | **Toggle** — Opens and loots storage containers within reach automatically. |
| `delay between opens` | **Number** — Delay in ticks between opening chests. |
| `held open delay` | **Number** — Delay in ticks for how long the chest is held open. |
| `Sphere Range` | **Number** — Your Range, in blocks. |
| `Box Range` | **Number** — Your Range, in blocks. |
| `Swing Hand` | **Toggle** — Do or Do Not swing hand when opening chests. |

</details>
<details>
<summary><strong>Steal On Tick Options</strong></summary>

| Setting | What it changes |
|---|---|
| `AutoSteal Delay` | **Number** — Delay in ticks between stealing items from open containers. |

</details>
<details>
<summary><strong>Items</strong></summary>

| Setting | What it changes |
|---|---|
| `Min Lootable Stack Size %` | **Number** — Minimum percentage to a full stack that is eligible for looting (0-100) |

</details>

[Back to top](#trouserstreak-modules)

---

## SuperInstaMine

Based on the Meteor Rejects Instamine. I added an option called "Break Modes (Range)" which allows you to break more than one block at a time. (Credits to Meteor Rejects for the original.)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Blocks to Skip` | **Block list** — Skips instamining this block. |

</details>

[Back to top](#trouserstreak-modules)

---

## Teleport

Long range clickTP. (Credits to etianl :D)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `reach` | **Number** — Reach |

</details>

[Back to top](#trouserstreak-modules)

---

## TPAura

Uses the logic from the InfiniteReach module to automatically attack or mace smash the nearest entity to you. (Credits to etianl, and to [agreed](https://github.com/aisiaiiad) for InfiniteReach :D)

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `entities` | **Entity type list** — Entities to attack. |

</details>

[Back to top](#trouserstreak-modules)

---

## TPFly

A purely setPosition based flight. Does not use any added velocity. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## TrailMaker

Leaves blocks behind you in a trail. (Credits to etianl :D)

[Back to top](#trouserstreak-modules)

---

## TrouserBuild

Build according to a 5x5 grid centered on the block you are aiming at. Right click to build. (Credits to etianl, and to Banana for the checkboxes and idea. :D)

---

<details>
<summary><strong>View settings</strong></summary>

| Setting | What it changes |
|---|---|
| `Blocks to not use` | **Block list** — Do not use these blocks for building. |

</details>

[Back to top](#trouserstreak-modules)

---
