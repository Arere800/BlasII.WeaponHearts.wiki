# Creating Hearts

Every heart is a folder. To make a new one you copy an existing folder, rename it and replace what you want.

## 1. Choose the weapon

Hearts go inside the folder of their weapon in `Modding/data/Weapon Hearts/`. The folder names are the game's internal weapon names:

| Folder | Weapon | Menu name |
|---|---|---|
| `Censer` | Veredicto | Incenses |
| `Rapier` | Sarmiento & Centella | Hilts |
| `Rosary Blade` | Ruego al Alba | Rosaries |
| `Mea Culpa` | Mea Culpa | Hearts |
| `Whip` | Embrujo | Chains |

## 2. Copy a heart folder

Copy one of the included hearts, for example `Mea Culpa/COR01`, into the weapon folder you chose and **rename it**. The folder name is the heart's **ID**:

- It must be **unique** across all weapons (if two folders have the same name, the second one is ignored).
- It is **saved with the player's game**, so don't rename a heart after you start using it.
- Hearts are listed in **alphabetical order** of their IDs.
- Folders whose name starts with `_` are ignored (useful for drafts and backups).

A heart folder looks like this:

```
COR01/
├── info.json          animation settings
├── effect.json        what the heart does
├── localization.txt   name and description in each language
├── icon.png           small icon in the list
├── heart_sheet.png    big animated image (or heart.png for a still image)
└── marco.png          (optional) frame for this heart only
```

Only `localization.txt` is really needed to show a heart: without images it uses the game's default picture, and without `effect.json` it does nothing.

## 3. Name and description — `localization.txt`

```
lang: en
name: Heart of Oils
desc: Increases sword damage by 30%.\n<color=#e91a23>You take double damage</color>.

lang: es
name: Corazón de los Óleos
desc: Aumenta en un 30% el daño de la espada.\n<color=#e91a23>Recibes el doble de daño</color>.
```

- One block per language, starting with `lang:` and the language code (`en`, `es`, `fr`...).
- `\n` makes a new line. `<color=#e91a23>...</color>` colors part of the text (the red the game uses for drawbacks).
- The text follows the game's language. If that language is missing, English is used.
- Lines starting with `#` are comments.
- Long descriptions are fine: the player can scroll them with **I / K**.

## 4. Images

| File | Size | Notes |
|---|---|---|
| `icon.png` | **18 × 20 px** | Icon at the left of the list |
| `heart.png` | free (about **50 × 55 px**) | Still big image |
| `heart_sheet.png` | frames of about **50 × 55 px** | Animated big image, all frames in one sheet |
| `marco.png` | about **141 × 173 px** | Optional frame behind the heart |

See [Images and Animation](Images-and-Animation) for the details (pixel scale, spritesheets and frames).

## 5. Animation settings — `info.json`

Only needed if you use `heart_sheet.png`:

```json
{ "Fps": 7, "FrameWidth": 54, "FrameHeight": 54, "Frames": 0 }
```

| Field | Meaning |
|---|---|
| `Fps` | Frames per second |
| `FrameWidth` / `FrameHeight` | Size of **one** frame in the sheet |
| `Frames` | How many frames to use (0 = all). Useful when the last row of the sheet is not full |

## 6. Effect — `effect.json`

A list of effects that are combined:

```json
{
  "Effects": [
    { "Type": "WeaponDamage", "Weapon": "Mea Culpa", "Percent": 30 },
    { "Type": "DamageTaken", "Percent": 100 }
  ]
}
```

All the effect types are in the [Effects Reference](Effects-Reference). Remember that a heart only works while its weapon is in the player's hands.

## 7. Test it

1. Open the game (or keep it open).
2. Open the hearts window: inventory → weapons tab → **N**, or kneel at a prie dieu and press **N**.
3. Your heart appears in the list. Equip it at a prie dieu to test the effect.

If something is wrong (a missing comma in a `.json`, a spritesheet with the wrong size...), the mod writes the error in the MelonLoader console and log.

## Recipes

- **Same effect, new look:** copy a heart, rename it and replace only the images and `localization.txt`.
- **Same look, new effect:** copy a heart, rename it and change only `effect.json` and the description.
- **A heart for another weapon:** copy it into another weapon folder. If it uses `WeaponDamage` without `Weapon`, it automatically boosts the weapon it belongs to.
