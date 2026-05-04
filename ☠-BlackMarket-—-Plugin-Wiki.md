# ☠ BlackMarket — Plugin Wiki

> **Author:** legendofgow | **Website:** FuriaPolska.pl | **Version:** 1.0.0 | **MC:** 1.21.1 | **Java:** 21

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Commands & Permissions](#commands--permissions)
4. [config.yml](#configyml)
5. [Language Files](#language-files)
6. [Adding / Editing Crates](#adding--editing-crates)
7. [Loot Pools & Enchants](#loot-pools--enchants)
8. [Sounds](#sounds)
9. [Black Pearl Currency](#black-pearl-currency)
10. [FAQ](#faq)

---

## Overview

BlackMarket is a pirate-themed crate plugin where players spend **Black Pearls** (a custom currency item) to open crates and receive randomly enchanted weapons, armor, tools, and special items.

**Flow:** `/crate` → Main GUI → Click crate → Confirm purchase → Spinning animation → Receive item

---

## Installation

1. Drop `BlackMarket-1.0.0.jar` into your `plugins/` folder.
2. Restart the server.
3. The plugin will generate:
   ```
   plugins/BlackMarket/
   ├── config.yml
   └── lang/
       ├── pl_PL.yml
       ├── en_US.yml
       ├── de_DE.yml
       └── ... (15 languages total)
   ```
4. Edit `config.yml` and your chosen language file.
5. Run `/crate reload` to apply changes without restarting.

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

---

## config.yml

### Language setting

```yaml
lang: pl_PL
```

Change this to any available language code. See [Language Files](#language-files) for the full list.

---

### Black Pearl

```yaml
black-pearl:
  custom-model-data: 9001
```

| Field | Description |
|---|---|
| `custom-model-data` | Unique ID that distinguishes the Black Pearl from a regular Ender Pearl. **Do not change** unless you have a resource pack using a different ID. |

> ⚠️ The name and lore of the Black Pearl are defined in your language file, not here.

---

### Animation

```yaml
animation-ticks: 40
```

Controls how long the spinning animation lasts. `20 ticks = 1 second`. Recommended range: `20–80`.

---

### Confirm GUI slots

```yaml
confirm-gui:
  confirm-slot: 15
  decline-slot: 11
  crate-slot: 13
```

These are the inventory slot numbers (0–26) in the 3-row confirmation window.

```
Slot layout (3 rows × 9 columns):
[ 0][ 1][ 2][ 3][ 4][ 5][ 6][ 7][ 8]
[ 9][10][11][12][13][14][15][16][17]
[18][19][20][21][22][23][24][25][26]
         ↑           ↑       ↑
       CANCEL      CRATE   CONFIRM
        (11)       (13)     (15)
```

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
| `not-enough-pearls` | Not enough currency | `%cost%` |
| `purchase-success` | Item received message | `%item%`, `%crate%` |
| `give-success` | Admin give confirmation | `%amount%`, `%player%` |
| `reload-success` | Reload confirmation | — |
| `player-not-found` | Player not online | — |
| `invalid-amount` | Not a valid number | — |
| `main-gui-title` | Title of main GUI window | — |
| `main-gui-pearls-name` | Pearl counter item name | — |
| `main-gui-pearls-have` | Pearl counter lore line | `%amount%` |
| `main-gui-pearls-hint` | Pearl counter hint lore | — |
| `main-gui-enough` | Shown on crate when player can afford it | `%amount%` |
| `main-gui-not-enough` | Shown on crate when player cannot afford | `%amount%` |
| `confirm-gui-title` | Title of confirm window | — |
| `confirm-gui-crate-price` | Price line in confirm window | `%cost%` |
| `confirm-gui-crate-question` | Question line in confirm window | — |
| `confirm-gui-confirm-name` | Confirm button name | — |
| `confirm-gui-confirm-lore-1` | Confirm button lore line 1 | — |
| `confirm-gui-confirm-lore-2` | Confirm button lore line 2 | `%cost%` |
| `confirm-gui-decline-name` | Decline button name | — |
| `confirm-gui-decline-lore` | Decline button lore | — |
| `animation-result-name` | Result arrow name after spin | — |
| `animation-item-name` | Name shown during spinning | — |
| `black-pearl-name` | Black Pearl item name | — |
| `black-pearl-lore` | Black Pearl item lore (list) | — |

### Color codes

You can use `&` color codes and hex colors in any text value:

```yaml
prefix: "&#2d1b69☠ &5&lBlack Market &8» &f"
```

| Format | Example | Result |
|---|---|---|
| `&a` – `&f` | `&aHello` | Standard Minecraft colors |
| `&l` | `&l&fBold` | Bold text |
| `&n` | `&nUnderline` | Underlined text |
| `&#RRGGBB` | `&#ff5500Text` | Custom hex color |

---

## Adding / Editing Crates

Crates are defined in `config.yml` under the `crates:` section.

### Example crate

```yaml
crates:
  my_crate:           # Internal ID — must be unique, no spaces
    name: "&6My Crate"      # Display name shown in GUI (supports color codes)
    cost: 5                  # How many Black Pearls it costs
    slot: 11                 # Inventory slot in the main GUI (0–26)
    material: CHEST          # Item material (any valid Minecraft material)
    lore:                    # Description lines shown in GUI
      - "&7This is my crate."
      - ""
      - "&fCost: &5%cost% &fBlack Pearls"
      - "&7Click to buy!"
```

> `%cost%` in lore is automatically replaced with the crate's cost value.

### Main GUI slot layout (3 rows × 9)

```
[ 0][ 1][ 2][ 3][ 4][ 5][ 6][ 7][ 8]   ← border row
[ 9][10][11][12][13][14][15][16][17]   ← crate slots
[18][19][20][21][22][23][24][25][26]   ← border row (22 = pearl counter)
```

Default crate slots: `11, 12, 13, 14, 15`

### Supported materials (examples)

```
CHEST, BARREL, TRAPPED_CHEST, ENDER_CHEST,
SOUL_SAND, SHULKER_BOX, ANCIENT_DEBRIS, NETHERITE_BLOCK
```

Any valid [Minecraft Material](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html) works.

---

## Loot Pools & Enchants

Each crate has a matching loot pool in `config.yml` under `loot-pools:`. The ID must match the crate ID exactly.

### Item entry

```yaml
loot-pools:
  my_crate:
    items:
      - type: WEAPON      # Item category: WEAPON, ARMOR, TOOL, SPECIAL
        weight: 30        # Relative chance — higher = more likely
        material: DIAMOND_SWORD
```

### Item types and which enchants they can receive

| Type | Examples | Compatible enchants |
|---|---|---|
| `WEAPON` | Sword, Axe | Sharpness, Fire Aspect, Looting, Knockback, Smite, Sweeping Edge, Unbreaking, Mending |
| `WEAPON` (bow) | Bow, Crossbow | Power, Punch, Flame, Infinity, Unbreaking, Mending |
| `ARMOR` | Helmet, Chestplate, Leggings, Boots | Protection, Fire/Blast/Projectile Protection, Thorns, Feather Falling, Aqua Affinity, Respiration, Unbreaking, Mending |
| `TOOL` | Pickaxe, Shovel, Axe | Efficiency, Fortune, Silk Touch, Unbreaking, Mending |
| `SPECIAL` | Elytra, Shield | Unbreaking, Mending |

> The plugin automatically filters enchants that are incompatible with the item type. You do not need to create separate enchant lists per item.

### Enchant entry

```yaml
    enchants:
      SHARPNESS:
        chance: 80      # Probability this enchant appears at all (0–100)
        min-level: 1    # Minimum enchantment level
        max-level: 4    # Maximum enchantment level (random between min and max)
```

### How weight works

Weight is relative. If you have three items with weights `40`, `30`, `30` — the total is `100`, so the chances are 40%, 30%, 30%. If weights are `10`, `10`, `80` — the last item appears 80% of the time.

### All supported enchant names

```
SHARPNESS, SMITE, BANE_OF_ARTHROPODS, KNOCKBACK, FIRE_ASPECT,
LOOTING, SWEEPING_EDGE, PROTECTION, FIRE_PROTECTION,
BLAST_PROTECTION, PROJECTILE_PROTECTION, THORNS, FEATHER_FALLING,
AQUA_AFFINITY, RESPIRATION, EFFICIENCY, FORTUNE, SILK_TOUCH,
UNBREAKING, MENDING, POWER, PUNCH, FLAME, INFINITY
```

---

## Sounds

All sounds are configured in `config.yml` under `sounds:`.

```yaml
sounds:
  animation-result:
    enabled: true               # Set to false to disable this sound
    sound: "ENTITY_PLAYER_LEVELUP"  # Minecraft sound name
    volume: 1.0                 # Volume (0.0 – 2.0)
    pitch: 1.0                  # Pitch (0.5 = low, 2.0 = high)
```

### Sound events

| Key | When it plays |
|---|---|
| `confirm-open` | Player opens the confirm window |
| `confirm-decline` | Player clicks Cancel |
| `animation-tick` | During the fast phase of the spin |
| `animation-slowdown` | During the slow phase of the spin |
| `animation-result` | When the result appears |
| `not-enough` | Player cannot afford the crate |

### Finding sound names

Full list of Minecraft sound names: [Minecraft Wiki — Sounds](https://minecraft.wiki/w/Sounds.json)

Use the format `CATEGORY_SOUND_NAME`, e.g. `BLOCK_CHEST_OPEN`, `ENTITY_EXPERIENCE_ORB_PICKUP`.

---

## Black Pearl Currency

The Black Pearl is a custom **Ender Pearl** identified by its `CustomModelData` tag. Players cannot craft or find it — only admins can distribute it.

### Giving pearls to players

```
/crate give <player> <amount>
```

Examples:
```
/crate give Steve 10
/crate give Alex 50
```

### How the plugin identifies Black Pearls

The plugin checks two things: the item must be an `ENDER_PEARL` and its `CustomModelData` must equal the value set in `config.yml` (`9001` by default). Regular Ender Pearls will never be consumed.

### Using a resource pack

If you want the Black Pearl to look different from a regular Ender Pearl, create a resource pack that overrides the model for `custom_model_data: 9001`. The plugin is already set up for this — just set the same ID in your pack and in `config.yml`.

---

## FAQ

**Q: Can I add more crates?**
Yes. Add a new entry under `crates:` and a matching entry under `loot-pools:` with the same ID. Then run `/crate reload`.

**Q: Can I remove crates?**
Yes. Delete the entry from both `crates:` and `loot-pools:`, then run `/crate reload`.

**Q: Can players stack Black Pearls?**
Yes, they stack like regular Ender Pearls (up to 16 per slot).

**Q: What happens if the player's inventory is full when they receive an item?**
The item is dropped at the player's feet.

**Q: Can I use PlaceholderAPI placeholders in crate names or lore?**
Not in the current version. This may be added in a future update.

**Q: How do I translate the crate names and lore?**
Crate names and lore are defined in `config.yml` under `crates:` and are not part of the language file system. Edit them directly in `config.yml`.

**Q: Do I need to restart the server after changes?**
No. Run `/crate reload` to reload both `config.yml` and the active language file without restarting.

**Q: Can I create my own language file?**
Yes. Copy any existing `.yml` from the `lang/` folder, rename it (e.g. `sv_SE.yml`), translate the values, and set `lang: sv_SE` in `config.yml`.

---

*BlackMarket © legendofgow — FuriaPolska.pl*
