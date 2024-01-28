Using Cobalt, you can include custom sprites in your mod.

- New job sprites are loaded from `/patches/icon/job/`
- New item sprites are loaded from `/patches/icon/item/`
- New skill sprites are loaded from `/patches/icon/skill/`
- New facethumb sprites are loaded from `/patches/icon/facethumb/unit/``, ``/patches/icon/facethumb/emblem/``, ``/patches/icon/facethumb/bond/``
- New bond ring face sprites are loaded `from /patches/icon/face/`.

Dimensions (in pixels)
- Job: 48x48
- Item: 64x64
- Skill: ~~52x52~~  **56x56**: As of `0.34.0`, skill icons added through Cobalt are now properly sized. Please be aware that your sprite files now have to be 56x56 pixels, so add more padding around them. This bug was due to AssetStudio cropping the sprites and misleading us on the size.
- Facethumb: 188x74
- Bond ring face: 300x300

Files are expected to be in PNG format and use the same naming convention as inside of the SpriteAtlas (e.g. `001Lueur_602DragonKing_Sword.png` for a job)