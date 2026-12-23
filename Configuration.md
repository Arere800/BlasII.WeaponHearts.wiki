# Configuration

The options are in `Modding/config/Weapon Hearts.cfg`. The file is created the first time the game runs with the mod.

```json
{
  "heartScale": 3.0,
  "frameScale": 3.0,
  "bottomMargin": 0.0,
  "equipAnywhere": false
}
```

| Option | Default | Meaning |
|---|---|---|
| `heartScale` | 3 | Scale of the big heart image. With 3, each pixel of the image is drawn as a 3 × 3 block, like the rest of the game |
| `frameScale` | 3 | Scale of the frame (`marco.png`). Whole numbers (1, 2, 3) look sharp |
| `bottomMargin` | 0 | Distance from the bottom of the picture area (positive = higher) |
| `equipAnywhere` | false | Allow equipping hearts from the inventory anywhere (normally only at a prie dieu). Useful for testing |

Changes in this file need a game restart.
