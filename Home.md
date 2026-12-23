# Weapon Hearts Wiki

Welcome! This wiki explains how to customize **Weapon Hearts** and how to create your own content. No programming is needed: hearts, effects, images and the prie dieu figure are plain files.

For installation and basic usage, see the [README](https://github.com/Arere800/BlasII.WeaponHearts#readme).

## Guides

| Page | What you will learn |
|---|---|
| [Creating Hearts](Creating-Hearts) | Step by step: make a new heart for any weapon |
| [Images and Animation](Images-and-Animation) | Image sizes, pixel scale, spritesheets and frames |
| [Effects Reference](Effects-Reference) | Every effect type you can use in `effect.json` |
| [Prie Dieu Figure](Prie-Dieu-Figure) | Change the figure behind the prie dieus and its animations |
| [Configuration](Configuration) | Options in `Weapon Hearts.cfg` |

## Where the files are

All the mod's content is inside the game's `Modding` folder:

```
Modding/
├── plugins/WeaponHearts.dll          the mod
├── config/Weapon Hearts.cfg          options (created on first launch)
├── localization/Weapon Hearts.txt    menu texts
└── data/Weapon Hearts/
    ├── marco.png                     frame shown behind every heart
    ├── _PrieDieu/                    prie dieu figure
    ├── Censer/                       Veredicto
    ├── Rapier/                       Sarmiento & Centella
    ├── Rosary Blade/                 Ruego al Alba
    ├── Mea Culpa/                    Mea Culpa
    └── Whip/                         Embrujo
```

> **Tip:** the hearts folders are read again every time you open the hearts window, and the prie dieu figure every time you change zone. You can edit files with the game open and see the changes right away.
