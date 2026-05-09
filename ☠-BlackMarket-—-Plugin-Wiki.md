# ☠ BlackMarket — Plugin Wiki

> **Author:** legendofgow | **Server:** FuriaPolska.pl | **Version:** 1.0.0

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Compatibility](#compatibility)
3. [Installation](#installation)
4. [Commands & Permissions](#commands--permissions)
5. [config.yml](#configyml)
6. [Payment Modes](#payment-modes)
7. [Language Files](#language-files)
8. [Adding / Editing Crates](#adding--editing-crates)
9. [Loot Pools & Enchants](#loot-pools--enchants)
10. [Command Rewards](#command-rewards)
11. [Sounds](#sounds)
12. [Currency Item](#currency-item)
13. [FAQ](#faq)

---

## Overview

BlackMarket is a pirate-themed shop plugin where players spend either **a custom currency item** or **Vault money** to open crates and receive randomly enchanted weapons, armor, tools, special items — or any custom reward executed via a console command.

**Flow:** `/crate` → Main GUI → Click crate → Confirm purchase → Spinning animation → Receive item or command reward

---

## Compatibility

| Component | Supported versions |
|---|---|
| **Minecraft Java Edition** | 1.18 — 26.1.x ✅ |
| **Java** | 17, 21, 25 |
| **Server software** | Paper, Spigot, Purpur |
| **Vault** | 1.7+ *(optional, only for Vault payment mode)* |
| **Economy plugins** | EssentialsX, CMI, iConomy, and any other Vault-compatible plugin |
| **Custom item plugins** | Oraxen, MMOItems, ItemsAdder, and any plugin with console commands |

### Version notes

- **1.18 – 1.20.x** — fully supported, Java 17 or higher required
- **1.21.x** — fully supported, Java 21 required
- **26.1.x** — fully supported and tested ✅, Java 25 required

> ⚠️ Paper is strongly recommended over Spigot for better performance and compatibility.

> ⚠️ Purpur and other Paper-based forks are supported. Spigot-only forks (Mohist, Magma) are not officially tested.

---

## Installation

1. Drop `BlackMarket-1.0.0.jar` into your `plugins/` folder.
2. *(Optional)* If using Vault mode: make sure **Vault** and an economy plugin (e.g. EssentialsX) are installed.
3. Restart the server.
4. The plugin will generate:
   ```
   plugins/BlackMarket/
   ├── config.yml
   └── lang/
       ├── pl_PL.yml
       ├── en_US.yml
       └── ... (15 languages total)
   ```
5. Edit `config.yml` and your chosen language file.
6. Run `/crate reload` to apply changes without restarting.

---

## Commands & Permissions

| Command | Description | Permission |
|---|---|---|
| `/crate` | Opens the Black Market GUI | `blackmarket.use` |
| `/crate open` | Same as above | `blackmarket.use` |
| `/crate give <player> <amount>` | Gives currency items to a player | `blackmarket.admin` |
| `/crate reload` | Reloads config and language files | `blackmarket.admin` |

**Aliases:** `/blackmarket`, `/bm`

**Default permissions:**
- `blackmarket.use` — granted to all players (`default: true`)
- `blackmarket.admin` — granted to OPs only (`default: op`)

**LuckPerms example:**
```
/lp group vip permission set blackmarket.use true
/lp group admin permission set blackmarket.admin true
```

> **Note:** `/crate give` only works in **Pearl mode**. In Vault mode, give money using your economy plugin's commands.

---

## config.yml

### Language

```yaml
lang: en_US
```

Change to any available language code. See [Language Files](#language-files) for the full list.

---

### Payment mode

```yaml
payment:
  mode: "pearls"
```

| Value | Description |
|---|---|
| `pearls` | Players pay with the **custom currency item** configured in `black-pearl`. No extra plugins needed. |
| `vault` | Players pay with **Vault economy money**. Requires Vault + an economy plugin. |

Switch between modes with `/crate reload` — no restart needed.

---

### Currency item

```yaml
black-pearl:
  material: ENDER_PEARL
  custom-model-data: 9001
  glow: true
```

| Field | Description |
|---|---|
| `material` | Any valid Minecraft material. Change it to anything you like — `AMETHYST_SHARD`, `NETHER_STAR`, `GOLD_NUGGET`, etc. |
| `custom-model-data` | Unique ID that distinguishes this item from its normal version. Set to `0` to disable — the item will then be identified by name only. |
| `glow` | `true` = enchantment glow effect on the item. |

**Examples:**
```yaml
# Amethyst Shard as currency
material: AMETHYST_SHARD
custom-model-data: 0
glow: false

# Nether Star as premium currency
material: NETHER_STAR
custom-model-data: 0
glow: false
```

> The currency item's name and lore are defined in your language file (`black-pearl-name`, `black-pearl-lore`). Update them to match your chosen material.

---

### Animation

```yaml
animation-ticks: 40
```

How long the spinning animation lasts. `20 ticks = 1 second`. Recommended range: `20–80`.

---

### Confirm GUI slots

```yaml
confirm-gui:
  confirm-slot: 15
  decline-slot: 11
  crate-slot: 13
```

Inventory slot numbers (0–26) in the 3-row confirmation window.

```
[ 0][ 1][ 2][ 3][ 4][ 5][ 6][ 7][ 8]
[ 9][10][11][12][13][14][15][16][17]
[18][19][20][21][22][23][24][25][26]
         ↑           ↑       ↑
       CANCEL      CRATE   CONFIRM
        (11)       (13)     (15)
```

---

## Payment Modes

### Pearl mode (`mode: "pearls"`)

- No extra plugins required.
- Players receive currency items from admins via `/crate give <player> <amount>`.
- Each crate uses the `cost` field from `config.yml`.
- The main GUI shows the player's currency item count.

### Vault mode (`mode: "vault"`)

- Requires **Vault** and a compatible economy plugin (EssentialsX, CMI, etc.).
- Each crate uses the `vault-cost` field from `config.yml`.
- The main GUI shows the player's money balance.
- Admins give money using the economy plugin's own commands.

### Switching modes

Change `payment.mode` in `config.yml` and run `/crate reload`. The GUI, confirm window, and all messages update automatically.

---

## Language Files

Located in `plugins/BlackMarket/lang/`. Set the active language in `config.yml` with `lang: <code>`.

### Available languages

| Code | Language |
|---|---|
| `pl_PL` | 🇵🇱 Polish |
| `en_US` | 🇺🇸 English |
| `de_DE` | 🇩🇪 German |
| `fr_FR` | 🇫🇷 French |
| `es_ES` | 🇪🇸 Spanish |
| `pt_BR` | 🇧🇷 Portuguese (Brazil) |
| `ru_RU` | 🇷🇺 Russian |
| `zh_CN` | 🇨🇳 Chinese (Simplified) |
| `hi_IN` | 🇮🇳 Hindi |
| `ar_SA` | 🇸🇦 Arabic |
| `ja_JP` | 🇯🇵 Japanese |
| `ko_KR` | 🇰🇷 Korean |
| `tr_TR` | 🇹🇷 Turkish |
| `it_IT` | 🇮🇹 Italian |
| `nl_NL` | 🇳🇱 Dutch |

### Creating a custom language

1. Copy `en_US.yml` and rename it, e.g. `sv_SE.yml`.
2. Translate all values (text to the right of the `:`).
3. Set `lang: sv_SE` in `config.yml`.
4. Run `/crate reload`.

### Language file keys reference

| Key | Description | Placeholders |
|---|---|---|
| `prefix` | Plugin prefix shown before messages | — |
| `no-permission` | No permission message | — |
| `not-enough-pearls` | Not enough currency items (pearl mode) | `%cost%` |
| `not-enough-money` | Not enough money (vault mode) | `%cost%`, `%balance%` |
| `purchase-success` | Item or reward received message | `%item%`, `%crate%` |
| `give-success` | Admin give confirmation | `%amount%`, `%player%` |
| `reload-success` | Reload confirmation | — |
| `player-not-found` | Player not online | — |
| `vault-not-available` | Vault not set up correctly | — |
| `payment-error` | Generic payment failure | — |
| `main-gui-title` | Main GUI window title | — |
| `main-gui-pearls-name` | Currency counter item name (pearl mode) | — |
| `main-gui-pearls-have` | Currency counter lore (pearl mode) | `%amount%` |
| `main-gui-pearls-hint` | Hint lore line (both modes) | — |
| `main-gui-enough` | Crate lore — can afford (pearl mode) | `%amount%` |
| `main-gui-not-enough` | Crate lore — cannot afford (pearl mode) | `%amount%` |
| `main-gui-vault-balance-name` | Balance item name (vault mode) | — |
| `main-gui-vault-balance-have` | Balance item lore (vault mode) | `%balance%` |
| `main-gui-enough-vault` | Crate lore — can afford (vault mode) | `%balance%` |
| `main-gui-not-enough-vault` | Crate lore — cannot afford (vault mode) | `%balance%` |
| `confirm-gui-title` | Confirm window title | — |
| `confirm-gui-crate-price` | Price line (pearl mode) | `%cost%` |
| `confirm-gui-crate-price-vault` | Price line (vault mode) | `%cost%` |
| `confirm-gui-crate-question` | Question line | — |
| `confirm-gui-confirm-name` | Confirm button name | — |
| `confirm-gui-confirm-lore-1` | Confirm button lore 1 | — |
| `confirm-gui-confirm-lore-2` | Confirm button lore 2 (pearl mode) | `%cost%` |
| `confirm-gui-confirm-lore-2-vault` | Confirm button lore 2 (vault mode) | `%cost%` |
| `confirm-gui-decline-name` | Cancel button name | — |
| `confirm-gui-decline-lore` | Cancel button lore | — |
| `animation-result-name` | Result arrow name | — |
| `animation-item-name` | Name shown during spin | — |
| `black-pearl-name` | Currency item name | — |
| `black-pearl-lore` | Currency item lore (list) | — |

### Color codes

| Format | Result |
|---|---|
| `&a` – `&f` | Standard Minecraft colors |
| `&l` | Bold |
| `&n` | Underline |
| `&#RRGGBB` | Custom hex color (1.16+) |

---

## Adding / Editing Crates

```yaml
crates:
  my_crate:               # Internal ID — unique, no spaces
    name: "&6My Crate"    # Display name (supports color codes)
    cost: 5               # Currency item price (pearl mode)
    vault-cost: 2500      # Money price (vault mode)
    slot: 11              # GUI slot (0–26)
    material: CHEST       # Any valid Minecraft material
    lore:
      - "&7Description line."
      - "&fPrice: &5%cost% &8/ &6%vault-cost%$"
      - "&7Click to buy!"
```

### Main GUI slot layout

```
[ 0][ 1][ 2][ 3][ 4][ 5][ 6][ 7][ 8]   ← border
[ 9][10][11][12][13][14][15][16][17]   ← crate slots
[18][19][20][21][22][23][24][25][26]   ← border (22 = balance/currency counter)
```

Default crate slots: `11, 12, 13, 14, 15`

---

## Loot Pools & Enchants

Each crate has a matching loot pool under `loot-pools:`. The ID must match the crate ID exactly.

### Standard item entry

```yaml
loot-pools:
  my_crate:
    items:
      - type: WEAPON
        weight: 30
        material: DIAMOND_SWORD
    enchants:
      SHARPNESS:
        chance: 80
        min-level: 1
        max-level: 4
```

### Item types and compatible enchants

| Type | Examples | Compatible enchants |
|---|---|---|
| `WEAPON` | Sword, Axe | Sharpness, Fire Aspect, Looting, Knockback, Smite, Sweeping Edge, Unbreaking, Mending |
| `WEAPON` (bow) | Bow, Crossbow | Power, Punch, Flame, Infinity, Unbreaking, Mending |
| `ARMOR` | Helmet, Chestplate, Leggings, Boots | Protection, Fire/Blast/Projectile Protection, Thorns, Feather Falling, Aqua Affinity, Respiration, Unbreaking, Mending |
| `TOOL` | Pickaxe, Shovel, Axe | Efficiency, Fortune, Silk Touch, Unbreaking, Mending |
| `SPECIAL` | Elytra, Shield | Unbreaking, Mending |

### How weight works

Weights are relative. Items with `weight: 80` out of a total of `100` appear 80% of the time. Standard items and command rewards share the same weight pool.

### All supported enchant names

```
SHARPNESS, SMITE, BANE_OF_ARTHROPODS, KNOCKBACK, FIRE_ASPECT,
LOOTING, SWEEPING_EDGE, PROTECTION, FIRE_PROTECTION,
BLAST_PROTECTION, PROJECTILE_PROTECTION, THORNS, FEATHER_FALLING,
AQUA_AFFINITY, RESPIRATION, EFFICIENCY, FORTUNE, SILK_TOUCH,
UNBREAKING, MENDING, POWER, PUNCH, FLAME, INFINITY
```

---

## Command Rewards

Add any custom item or reward to a crate loot pool by executing a console command when the player wins.

### Configuration

```yaml
- type: COMMAND
  weight: 5
  command: "oraxen give %player% ruby_sword 1"
  display-name: "&#c42119Ruby Sword"
  material: IRON_SWORD
```

| Field | Required | Description |
|---|---|---|
| `type` | ✅ | Must be `COMMAND` |
| `weight` | ✅ | Chance weight, same as normal items |
| `command` | ✅ | Console command to run. `%player%` = player's name |
| `display-name` | ✅ | Name shown in GUI and chat. Supports color codes |
| `material` | ✅ | Icon displayed in the animation GUI |

### Plugin examples

```yaml
# Oraxen
command: "oraxen give %player% ruby_sword 1"

# MMOItems
command: "mmoitems give %player% SWORD EXCALIBUR"

# ItemsAdder
command: "iagive %player% namespace:item_id 1"

# EssentialsX
command: "give %player% diamond 5"

# Economy reward
command: "eco give %player% coins 500"
```

---

## Sounds

```yaml
sounds:
  animation-result:
    enabled: true
    sound: "ENTITY_PLAYER_LEVELUP"
    volume: 1.0
    pitch: 1.0
```

| Key | When it plays |
|---|---|
| `confirm-open` | Player opens the confirm window |
| `confirm-decline` | Player clicks Cancel |
| `animation-tick` | During the fast phase of the spin |
| `animation-slowdown` | During the slow phase of the spin |
| `animation-result` | When the result appears |
| `not-enough` | Player cannot afford the crate |

Set `enabled: false` to disable any sound. Full list of sound names: [Minecraft Wiki — Sounds](https://minecraft.wiki/w/Sounds.json)

---

## Currency Item

The currency item is fully configurable. By default it is an **Ender Pearl** with `CustomModelData 9001`, but you can change it to any Minecraft item.

### Configuration

```yaml
black-pearl:
  material: ENDER_PEARL   # Any Minecraft material
  custom-model-data: 9001 # Set to 0 to disable
  glow: true              # Enchantment glow effect
```

### Giving currency to players

```
/crate give <player> <amount>
```

### Using a resource pack

Create a resource pack that overrides the model for your chosen material at the configured `custom-model-data` value. The plugin uses `custom-model-data` to distinguish the currency item from the normal version of that material.

---

## FAQ

**Q: Which Minecraft versions are supported?**
Minecraft Java Edition 1.18 through 26.1.x. Java 17 minimum for 1.18–1.20.x, Java 21 for 1.21.x, Java 25 for 26.1.x.

**Q: Was 26.1.x tested?**
Yes — the plugin was successfully tested on Paper 26.1.2 with Java 25.

**Q: Can I change the currency item from Ender Pearl to something else?**
Yes. Change `black-pearl.material` in `config.yml` to any Minecraft material, update `black-pearl-name` and `black-pearl-lore` in your language file, and run `/crate reload`.

**Q: Can I use Oraxen / MMOItems / ItemsAdder items as rewards?**
Yes. Use `type: COMMAND` in the loot pool with the plugin's give command in the `command` field.

**Q: Can I mix standard items and command rewards in the same crate?**
Yes. Both types coexist in the same loot pool with their own weights.

**Q: Can I switch payment mode without restarting?**
Yes. Change `payment.mode` in `config.yml` and run `/crate reload`.

**Q: Can I add more crates?**
Yes. Add a new entry under `crates:` and a matching entry under `loot-pools:` with the same ID, then run `/crate reload`.

**Q: What happens if a player's inventory is full when receiving a standard item?**
The item is dropped at their feet. Command rewards are unaffected by inventory space.

**Q: Do I need to restart after changes?**
No. `/crate reload` reloads `config.yml` and the active language file.

---

*BlackMarket © legendofgow — FuriaPolska.pl*
