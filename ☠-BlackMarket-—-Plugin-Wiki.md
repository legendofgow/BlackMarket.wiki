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
12. [Black Pearl Currency](#black-pearl-currency)
13. [FAQ](#faq)

---

## Overview

BlackMarket is a pirate-themed shop plugin where players spend either **Black Pearls** (a custom item) or **Vault money** to open crates and receive randomly enchanted weapons, armor, tools, special items — or any custom reward executed via a console command.

**Flow:** `/crate` → Main GUI → Click crate → Confirm purchase → Spinning animation → Receive item or command reward

---

## Compatibility

| Component | Supported versions |
|---|---|
| **Minecraft Java Edition** | 1.18 — 1.21.x |
| **Java** | 17, 21 |
| **Server software** | Paper, Spigot, Purpur |
| **Vault** | 1.7+ *(optional, only for Vault payment mode)* |
| **Economy plugins** | EssentialsX, CMI, iConomy, and any other Vault-compatible plugin |
| **Custom item plugins** | Oraxen, MMOItems, ItemsAdder, and any plugin with console commands |

### Version notes

- **1.18 – 1.20.x** — fully supported, Java 17 or higher required
- **1.21.x** — fully supported, Java 21 required
- **26.x (2026 format)** — not yet supported; support will be added once Paper releases a stable 26.x build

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
| `/crate give <player> <amount>` | Gives Black Pearls to a player | `blackmarket.admin` |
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
lang: pl_PL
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
| `pearls` | Players pay with **Black Pearls** (custom item). No extra plugins needed. |
| `vault` | Players pay with **Vault economy money**. Requires Vault + an economy plugin. |

Switch between modes with `/crate reload` — no restart needed.

---

### Black Pearl

```yaml
black-pearl:
  custom-model-data: 9001
```

Only relevant in `pearls` mode. The `custom-model-data` ID distinguishes the Black Pearl from a regular Ender Pearl. Change it to match your resource pack if needed. The name and lore are defined in your language file.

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
- Players receive Black Pearls from admins via `/crate give <player> <amount>`.
- Each crate uses the `cost` field from `config.yml`.
- The main GUI shows the player's Pearl count.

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
| `not-enough-pearls` | Not enough Black Pearls (pearl mode) | `%cost%` |
| `not-enough-money` | Not enough money (vault mode) | `%cost%`, `%balance%` |
| `purchase-success` | Item or reward received message | `%item%`, `%crate%` |
| `give-success` | Admin give confirmation | `%amount%`, `%player%` |
| `reload-success` | Reload confirmation | — |
| `player-not-found` | Player not online | — |
| `invalid-amount` | Not a valid number | — |
| `vault-not-available` | Vault not set up correctly | — |
| `payment-error` | Generic payment failure | — |
| `main-gui-title` | Main GUI window title | — |
| `main-gui-pearls-name` | Pearl counter item name (pearl mode) | — |
| `main-gui-pearls-have` | Pearl counter lore (pearl mode) | `%amount%` |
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
| `black-pearl-name` | Black Pearl item name | — |
| `black-pearl-lore` | Black Pearl lore (list) | — |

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
    cost: 5               # Black Pearl price (pearl mode)
    vault-cost: 2500      # Money price (vault mode)
    slot: 11              # GUI slot (0–26)
    material: CHEST       # Any valid Minecraft material
    lore:
      - "&7Description line."
      - ""
      - "&fPearl price: &5%cost%"
      - "&fMoney price: &6%vault-cost%"
      - "&7Click to buy!"
```

> `%cost%` → replaced with `cost` value
> `%vault-cost%` → replaced with `vault-cost` value

### Main GUI slot layout

```
[ 0][ 1][ 2][ 3][ 4][ 5][ 6][ 7][ 8]   ← border
[ 9][10][11][12][13][14][15][16][17]   ← crate slots
[18][19][20][21][22][23][24][25][26]   ← border (22 = balance/pearl counter)
```

Default crate slots: `11, 12, 13, 14, 15`

---

## Loot Pools & Enchants

Each crate has a matching loot pool under `loot-pools:`. The ID must match the crate ID exactly.

BlackMarket supports two types of loot entries: **standard items** with random enchants, and **command rewards** that execute any console command.

### Standard item entry

```yaml
loot-pools:
  my_crate:
    items:
      - type: WEAPON      # WEAPON, ARMOR, TOOL, SPECIAL
        weight: 30        # Relative chance
        material: DIAMOND_SWORD
    enchants:
      SHARPNESS:
        chance: 80        # 0-100% probability this enchant appears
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

Weights are relative. If three items have weights `50`, `30`, `20` — the total is `100`, so chances are 50%, 30%, 20%. Standard items and command rewards share the same weight pool.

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

Command rewards let you add **any custom item or reward** to a loot pool by executing a console command when the player wins. This makes BlackMarket compatible with plugins like **Oraxen**, **MMOItems**, **ItemsAdder**, **EssentialsX**, and any other plugin that has console commands.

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
| `command` | ✅ | Console command to run. `%player%` is replaced with the player's name |
| `display-name` | ✅ | Name shown in the animation GUI and in the chat reward message. Supports color codes and hex colors |
| `material` | ✅ | Icon displayed during the animation GUI spin. Any valid Minecraft material |

### Plugin examples

**Oraxen:**
```yaml
- type: COMMAND
  weight: 5
  command: "oraxen give %player% ruby_sword 1"
  display-name: "&#c42119Ruby Sword"
  material: IRON_SWORD
```

**MMOItems:**
```yaml
- type: COMMAND
  weight: 5
  command: "mmoitems give %player% SWORD EXCALIBUR"
  display-name: "&6Excalibur"
  material: GOLDEN_SWORD
```

**ItemsAdder:**
```yaml
- type: COMMAND
  weight: 5
  command: "iagive %player% namespace:item_id 1"
  display-name: "&bCustom Item"
  material: DIAMOND
```

**EssentialsX (give items):**
```yaml
- type: COMMAND
  weight: 10
  command: "give %player% diamond 5"
  display-name: "&b5x Diamond"
  material: DIAMOND
```

**Economy reward (coins, shards, etc.):**
```yaml
- type: COMMAND
  weight: 15
  command: "eco give %player% coins 500"
  display-name: "&6500 Coins"
  material: GOLD_NUGGET
```

**Multiple commands** — not natively supported, but you can use a plugin like **DeluxeMenus** or **CommandTimer** to chain commands, or create a custom alias with your server's command alias plugin.

### How it works

1. Player wins a command reward in the spin animation.
2. The plugin shows the `display-name` and `material` icon in the result GUI.
3. After the animation, the command is executed by the **console** (full permissions).
4. `%player%` in the command is replaced with the winning player's username.
5. The player receives a chat message showing the `display-name` of their reward.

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

Set `enabled: false` to disable any sound individually.

Full list of sound names: [Minecraft Wiki — Sounds](https://minecraft.wiki/w/Sounds.json)

---

## Black Pearl Currency

The Black Pearl is a custom **Ender Pearl** identified by `CustomModelData`. Only relevant in `pearls` mode.

### Giving pearls to players

```
/crate give <player> <amount>
```

### Using a resource pack

Create a resource pack that overrides the model for `custom_model_data: 9001`. Set the same ID in both your pack and `config.yml` under `black-pearl.custom-model-data`.

---

## FAQ

**Q: Which Minecraft versions are supported?**
Minecraft Java Edition 1.18 through 1.21.x. Java 17 minimum, Java 21 required for 1.21.x.

**Q: Will it work on 26.x (the new 2026 version format)?**
Not yet. Support will be added once Paper releases a stable build for 26.x.

**Q: Can I use Oraxen / MMOItems / ItemsAdder items as rewards?**
Yes. Use `type: COMMAND` in the loot pool and put the plugin's give command in the `command` field. Any plugin with a console give command is supported.

**Q: Can I mix standard items and command rewards in the same crate?**
Yes. Standard items and command rewards can coexist in the same loot pool with their own weights.

**Q: Can I run multiple commands for one reward?**
Not directly in one entry. Use a command chaining plugin or create a command alias on your server.

**Q: Can I switch payment mode without restarting?**
Yes. Change `payment.mode` in `config.yml` and run `/crate reload`.

**Q: Can I add more crates?**
Yes. Add a new entry under `crates:` and a matching entry under `loot-pools:` with the same ID, then run `/crate reload`.

**Q: What happens if a player's inventory is full when receiving a standard item?**
The item is dropped at their feet. Command rewards are unaffected by inventory space.

**Q: Do I need to restart after changes?**
No. `/crate reload` reloads `config.yml` and the active language file.

**Q: Can I create my own language file?**
Yes. Copy any `.yml` from `lang/`, rename it, translate the values, and set `lang: <your_code>` in `config.yml`.

---

*BlackMarket © legendofgow — FuriaPolska.pl*
