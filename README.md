# BetterMaces

[![banner](https://cdn.modrinth.com/data/cached_images/acedb138dd2684f02a22a3d73565044b8359d5cc_0.webp)](https://modrinth.com/plugin/bettermaces)

Welcome to BetterMaces! This plugin completely overhauls vanilla Minecraft mace mechanics by adding progressive custom tiers, catastrophic legendary abilities, and balancing elements like tactical cooldowns. Designed for high-intensity survival, PvP, and RPG servers.

## Download

You can find the official releases, updates, and community changelogs directly on Modrinth:
**[Download BetterMaces on Modrinth](https://modrinth.com/plugin/bettermaces)**

---

## Core Mechanics

BetterMaces shifts the vanilla mace away from a basic one-off item into a multi-tier endgame weapon progression ecosystem. Every single custom mace features unique behaviors hardcoded into the weapon's identity:

* **Tiered Cooldowns:** Higher damage potential is balanced by scaling weapon cooldowns. Lower tiers allow rapid-fire strikes, while legendary tiers require precise timing due to longer recharge delays.
* **Custom NBT & Lore:** Each tier features distinctive, un-burnable custom item lore, specialized color-coded titles, and unique high-level enchantments scaling up to Level 50 baked directly into the item data.
* **Dynamic Impact Listeners:** Custom Java listeners handle localized entity damage modification, potion effect injection on targets, and environmental block explosions or particle trails upon a successful landing smash.

---

## Complete Weapon Directory (All 5 Tiers)

### 1. Bastion Mace
* **Theme:** The Nether's Wrath
* **Tier Cooldown:** Low
* **Combat Attributes:** Forged in the basalt deltas of the Nether. On hit, it delivers crushing physical damage paired with localized fire and weight:
  * Applies **Slowness** to the target.
  * Triggers **Ignite** to set opponents on fire.

### 2. Wither Mace
* **Theme:** The Decay Bringer
* **Tier Cooldown:** Medium
* **Combat Attributes:** Infused directly with a compressed Wither Heart. It infects anything it touches with rapid cell rot:
  * Multiplies base impact damage to deal a devastating **10x damage** blow.
  * Inflicts **Wither II** on the victim, draining their remaining health bar.

### 3. End Mace
* **Theme:** The Reality Breaker
* **Tier Cooldown:** High
* **Combat Attributes:** Harnesses raw ender distortion fields to shatter spatial coordinates on impact:
  * Delivers a massive **25x damage** modifier.
  * Launches impacted enemies high into the air, causing extreme fall damage vulnerability.
  * **Soulbound Trait:** Bound permanently to its master's dimensional profile—the item instantly **vanishes if dropped** on the ground to prevent theft.

### 4. Void Mace
* **Theme:** The Singularity
* **Tier Cooldown:** Very High
* **Combat Attributes:** The epicenter of absolute vacuum energy. A single strike creates localized cosmic anomalies:
  * Inflicts an overwhelming **50x damage** multiplier on direct hits.
  * Strikes the target location with high-voltage lightning.
  * Triggers a built-in **Black Hole** event, pulling in and trapping all nearby entities inside its inescapable gravity radius.

### 5. Matrix Mace
* **Theme:** The Thunderstorm
* **Tier Cooldown:** Extreme
* **Combat Attributes:** The ultimate apex weapon of the plugin, overriding standard game loops to summon an apocalyptic weather event on a single target coordinate:
  * **25x Lightning Barrage:** On a successful hit, the plugin fires off **25 consecutive lightning bolts** instantly onto the exact target block.
  * Obliterates the primary target and clears out any defensive structures or mobs within the immediate area-of-effect radius.

---

## Technical Admin Configuration

### Commands
* `/givemace <player> <type>`
  * **Description:** Bypasses survival crafting loops to directly inject a specific tiered weapon (`bastion`, `wither`, `end`, `void`, or `matrix`) into a targeted player's inventory slot.

### Permissions
* `bettermaces.admin`
  * **Type:** Operator / Admin level.
  * **Description:** Grants full node access to run the weapon spawning command blocks, command executables, and tab-completion arguments.

---

## Developer Installation & Requirements

1. **Server Core:** Ensure your server platform (Spigot, Paper, Purpur, etc.) is running **Minecraft 1.21 or higher** to natively support base mace components.
2. **Runtime Environment:** Verify your server host environment uses **Java 21 (JDK 21)** or newer. 
3. **Deployment:** Drop the compiled `BetterMaces.jar` binary file into your directory's standard `/plugins/` folder.
4. **Initialization:** Run a clean server startup/restart cycle to allow the plugin to generate internal asset systems and establish instance listeners.

---

## License & Ownership
All Rights Reserved. **Proplay Studio**
