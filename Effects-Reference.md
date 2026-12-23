# Effects Reference

Effects go in the `effect.json` of each heart. A heart can have any number of effects:

```json
{
  "Effects": [
    { "Type": "PrayerDamage", "Percent": 100 },
    { "Type": "FervourCost", "Percent": 100 },
    { "Type": "PrayerDuration", "Seconds": 5 }
  ]
}
```

> A heart only works while **its weapon is in the player's hands**. When the player switches weapons, the effects change automatically.

## Effect types

| Type | Fields | Effect |
|---|---|---|
| `WeaponDamage` | `Weapon`, `Percent` | Damage of a weapon |
| `PrayerDamage` | `Percent` | Damage of all Prayers |
| `DamageTaken` | `Percent` | Damage the player receives |
| `FervourCost` | `Percent` | Fervour cost of Prayers |
| `PrayerDuration` | `Seconds` | Extra seconds for time-based Prayers |
| `DashMomentum` | — | Keep the dodge speed after dodging (ground and air) |
| `Stat` | `Stat`, `Value`, `Percent` | Any game stat, by its internal name |

### Percent

`Percent` is added to the base value: `30` = 30% more, `100` = double, `-50` = half.

### WeaponDamage

- `Weapon` empty → the weapon the heart belongs to.
- `Weapon: "All"` → every weapon.
- Or one of: `Censer`, `Rapier`, `Rosary Blade`, `Mea Culpa`, `Whip`.

```json
{ "Type": "WeaponDamage", "Percent": 25 }
```

### DamageTaken

Double damage:

```json
{ "Type": "DamageTaken", "Percent": 100 }
```

25% less damage:

```json
{ "Type": "DamageTaken", "Percent": -25 }
```

### PrayerDuration

Affects time-based Prayers: Seguiriya, Tiento, Alboreá, Jabera, Tañir and Carcelera del Dulce Socorro.

```json
{ "Type": "PrayerDuration", "Seconds": 5 }
```

### DashMomentum

After a dodge the player keeps walking at the dodge speed (with its afterimage) until stopping. No fields.

```json
{ "Type": "DashMomentum" }
```

### Stat (advanced)

Changes any game stat by its internal name. `Value` adds a fixed amount and `Percent` a percentage.

```json
{ "Type": "Stat", "Stat": "Prayer Fervour Cost Factor", "Percent": 100 }
```

Internal stat names can be found with UnityExplorer (assets of type `ModifiableStatID`). If the name doesn't exist, the mod writes an error in the log.

## Errors

If a type is misspelled, or the `.json` has a syntax error (a missing comma or quote), that heart has no effect and the error is written in the MelonLoader log. You can check your files with any online JSON validator.
