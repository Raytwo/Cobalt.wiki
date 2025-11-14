Using Cobalt, you can include custom sprites in your mod.

| Name                | Dimensions (px) | Path                               | Description                                                                                             |
|---------------------|-----------------|------------------------------------|---------------------------------------------------------------------------------------------------------|
| Job                 | 48x48           | **patches/icon/job/**              | Pixel sprites displayed in various places in the UI, determined by class and unit names. Scroll down for list used in job icons. [Link to examples, in zip.](https://discord.com/channels/1081322520516493384/1343323973814980629/1343324889343463557) |
| Item                | 64x64           | **patches/icon/item/**             | Item icons. [Examples 1](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209792/) & [Examples 2.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209793/) |
| Skill               | 56x56           | **patches/icon/skill/**            | Skill icons. [Examples 1](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/211076/) & [Examples 2.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/211077/) |
| Facethumb (Unit)    | 188x74          | **patches/icon/facethumb/unit/**   | Unit thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208611/) |
| Facethumb (Emblem)  | 188x74          | **patches/icon/facethumb/emblem/** | Emblem thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208613/) |
| Facethumb (Bond)    | 188x74          | **patches/icon/facethumb/bond/**   | Bond ring character thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208688/) |
| Bond Ring Face      | 300x300         | **patches/icon/face/**             | Bond ring image shown in ring menus. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210431/) |
| Godface             | 388x388         | **patches/icon/emblem/godface/**   | Emblem face icons for the Ring Reference menu. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210352/) |
| Godring             | 74x74           | **patches/icon/emblem/godring/**   | Emblem ring icons shown in menus. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209131/) |
| Godsymbol           | 72x72           | **patches/icon/emblem/godsymbol/** | Emblem symbol icons shown in places like the smithy (supports hex colors from .txt file with same name) [All pictures above Emblem Rings - Weapon Engraving fall under here.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209627/) |
| Mapstatus           | 48x48*          | **patches/icon/mapstatus/**        | *If any of the dimensions are below 48, the picture will be stretched to 48. If any are above 48, picture won't show.<br><br>Various icons displayed on the battle map. [Pictures labeled as Effect Icons fall under here.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/) |
| Mapstatus (Godface) | 64x64           | **patches/icon/mapstatus/**        | Emblem face icons for Engage Gauge on the map. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210388/) |
| InfoThumb (Gmap)    | 468x256         | **patches/ui/gmap/infothumb/**     | Chapter thumbnail on the world map. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210686/) |

***
As of `1.25.1`, unit job icons with file name convention `UnitIcon_UnitIcon.png` will be used if the resulting `UnitIcon_JobIcon_ItemID` sprite does not exist, instead of the default black silhouette. This allows one file to be use as the default icon for a custom unit (`068Lueur_068Lueur.png` will be used if any `068Lueur_Job_Item` does not exist).

As of `1.22.3`, job sprites added through Cobalt must have the main body be fully opaque, otherwise the semi-transparent pixels will be flattened to white, producing an inaccurate sprite.

As of `0.34.0`, skill icons added through Cobalt are now properly sized. Please be aware that your sprite files now have to be 56x56 pixels, so add more padding around them. This bug was due to AssetStudio cropping the sprites and misleading us on the size.

Files are expected to be in PNG format and use the same naming convention as inside of the SpriteAtlas (e.g. `001Lueur_602DragonKing_Sword.png` for a job)

<details>
<summary>Open for all of the Characters Icon IDs to characters that are recruitable in vanilla. Used for job icons. Alear has two for male/female version.</summary>

001Lueur<br>
049Il<br>
051Lueur<br>
099El<br>
100Alfred<br>
101Boucheron<br>
102Louis<br>
103Jean<br>
150Celine<br>
152Etie<br>
153Chloe<br>
200Diamand<br>
201Staluke<br>
203Umber<br>
250Jade<br>
251Lapis<br>
252Citrinica<br>
253Yunaka<br>
254Saphir<br>
301Zelkova<br>
302Kagetsu<br>
303Rosado<br>
304Linden<br>
350Ivy<br>
351Hortensia<br>
352Goldmary<br>
400Fogato<br>
401Pandoro<br>
402Bonet<br>
403Seadas<br>
450Misutira<br>
452Merin<br>
453Panetone<br>
500Vandre<br>
501Clan<br>
502Mauve<br>
503Gregory<br>
550Fram<br>
551Veyre<br>
552Anna<br>
553Selestia<br>
554Madeline
</details>