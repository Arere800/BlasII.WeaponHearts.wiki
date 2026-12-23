# Prie Dieu Figure

The mod places a figure behind every prie dieu. Everything about it is in `Modding/data/Weapon Hearts/_PrieDieu/`.

![Prie dieu figure](https://raw.githubusercontent.com/Arere800/BlasII.WeaponHearts/main/images/prie-dieu-figure.png)

## Files

| File | Required | Use |
|---|---|---|
| `figure.png` or `figure_sheet.png` | **Yes** | Figure for every prie dieu level (still or animated) |
| `figure_appear_sheet.png` | No | Appear animation, played once before the normal one |
| `figure_level1.png` / `figure_level1_sheet.png` | No | Figure only for level 1 prie dieus (also `level2`, `level3`) |
| `figure_level1_appear_sheet.png` | No | Appear animation only for that level |
| `info.json` | No | Options (see below) |

For each prie dieu level the mod uses the level's own image if it exists, and the default one otherwise. Without `figure.png` / `figure_sheet.png` no figure is shown.

## Size

The game is drawn at **640 × 360**, so a figure 300 px tall fills almost the whole screen height. Reference sizes of the prie dieus:

| Prie dieu | Size |
|---|---|
| Level 1 | 68 × 128 px |
| Level 2 | 73 × 190 px |
| Level 3 | 131 × 201 px |

- Recommended canvas: about **96–134 px wide and 240–300 px tall**.
- The **bottom center** of the image stands on the floor, centered on the prie dieu. The prie dieu covers the lower part.
- To make the figure taller, just make the image taller: it grows upwards.
- To lift the whole figure, leave transparent space at the bottom of the image or use `OffsetY`.
- Draw it **complete**: level 1 and 2 prie dieus are narrow and cover less of it.

## Appear animation

- **Default:** it plays the first time the player gets close to the prie dieu in each zone (`AppearDistance`).
- **With `OnlyWhenKneeling: true`:** it plays every time the player kneels, and plays **backwards** when the player gets up.
- Without an appear animation, the figure is always visible (or fades in and out with `OnlyWhenKneeling`).

To make a "rise from behind the prie dieu" animation, use the same canvas as `figure.png` and move the drawing down in the first frames, ending exactly where it is in `figure.png`. All sheets use the same `FrameWidth` × `FrameHeight`.

## info.json

```json
{
  "Fps": 8,
  "FrameWidth": 96,
  "FrameHeight": 300,
  "Frames": 0,
  "AppearFps": 10,
  "AppearDistance": 160,
  "OffsetX": 0,
  "OffsetY": 0,
  "BobAmplitude": 4,
  "BobPeriod": 3,
  "SortingLayer": "After Player",
  "SortingOrder": -2,
  "OnlyWhenKneeling": false,
  "FadeTime": 0.5
}
```

| Option | Meaning |
|---|---|
| `Fps` | Speed of the normal animation |
| `FrameWidth` / `FrameHeight` | Size of one frame of the sheets |
| `Frames` | Frames of the normal sheet to use (0 = all) |
| `AppearFps` | Speed of the appear animation |
| `AppearDistance` | Distance (game pixels) at which the figure appears |
| `OffsetX` / `OffsetY` | Move the figure, in game pixels |
| `BobAmplitude` | How many pixels it floats up and down (0 = still) |
| `BobPeriod` | Seconds for one float cycle |
| `SortingLayer` / `SortingOrder` | Drawing order (see below) |
| `OnlyWhenKneeling` | Only show it while the player is kneeling |
| `FadeTime` | Fade duration when there is no appear animation |

### Drawing order

In Blasphemous 2 the layer names are reversed: **`After Player` is drawn behind the player** and **`Before Player` in front**. The prie dieu is in `After Player` with order 0 (its shadow -1), so the default `After Player` / `-2` puts the figure behind the prie dieu and behind the Penitent One.

Changes in `_PrieDieu` are applied when you change zone.
