# Images and Animation

## Pixel scale

Blasphemous 2 is drawn at **640 × 360** and scaled ×3 on a 1080p screen. Draw your images at **real pixel size** (1 pixel of your image = 1 pixel of the game). The mod scales them ×3 for you, so they look as sharp as the game's own art.

Rules for sharp images:

- **Don't resize** your art with smoothing (bilinear, bicubic...). If you need to resize, use *nearest neighbor* and integer factors.
- Use **PNG with transparency**. JPG adds noise around the pixels.
- Keep the background transparent, not black.

## Sizes

| Image | Recommended size | Used in |
|---|---|---|
| `icon.png` | 18 × 20 px | List of hearts |
| `heart.png` / heart frames | about 50 × 55 px | Big image on the right |
| `marco.png` | about 141 × 173 px | Frame behind the big image |
| Prie dieu figure | about 96–134 px wide, 240–300 px tall | See [Prie Dieu Figure](Prie-Dieu-Figure) |

The big image is placed at the bottom of the picture area and centered inside the frame. Its scale and position can be adjusted in [Configuration](Configuration).

## Still image or animation

For the big image you can use any of these (the first one found is used):

1. `heart.png` — a still image.
2. `heart_sheet.png` — an animation in one sheet.
3. `heart_0.png`, `heart_1.png`, `heart_2.png`... — an animation in separate files.

## Spritesheets

A spritesheet is one image with all the frames, all the **same size**:

```
┌────┬────┬────┬────┐
│ 0  │ 1  │ 2  │ 3  │   frames are read left to right,
├────┼────┼────┼────┤   then top to bottom
│ 4  │ 5  │ 6  │    │
└────┴────┴────┴────┘
```

- Set the size of **one frame** in `info.json` (`FrameWidth`, `FrameHeight`).
- The sheet width must be a multiple of `FrameWidth`, and its height a multiple of `FrameHeight`. If not, the mod shows an error and the heart has no image.
- If the last row is not full, set `Frames` to the real number of frames.
- A single row (all frames side by side) is the easiest.

## Smooth animations

- Every frame lasts exactly `1 / Fps` seconds. 6–10 fps is usual for pixel art.
- Keep the character in the **same place** in every frame: if the drawing moves inside the frame, it will jump.
- For a loop, the last frame should lead naturally into the first one.

## Frames (backgrounds)

- `marco.png` in `Modding/data/Weapon Hearts/` is used for every heart.
- A `marco.png` inside a heart folder is used only for that heart.
- Without any `marco.png`, the heart is shown without a frame.
