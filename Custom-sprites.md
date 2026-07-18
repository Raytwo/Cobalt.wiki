Using Cobalt, you can include custom sprites in your mod. If you're editing pre-existing sprites, download the AssetStudioGUI fork linked [here.](https://github.com/DivineDragonFanClub/Lythos/wiki/Resources-and-tools)

| Name                | Dimensions (px) | Path                               | Description                                                                                             |
|---------------------|-----------------|------------------------------------|---------------------------------------------------------------------------------------------------------|
| Job                 | 48x48           | **patches/icon/job/**              | Pixel sprites displayed in various places in the UI, determined by class and unit names. Scroll down for list used in job icons. [Link to examples, in zip.](https://discord.com/channels/1081322520516493384/1343323973814980629/1343324889343463557)<br><br>The linked zip shows how the sprites looks in-game and isn't just all black with an outline, but if you want to check those out anyway, they're located at<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\unit\unitindexes.bundle`<br><br><u>**Seikatsu made a python script to help make these sprites more easily. Scroll down to learn more!**</u> |
| Item                | 64x64           | **patches/icon/item/**             | Item icons. [Examples 1](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209792/) & [Examples 2.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209793/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\item\item.bundle` |
| Skill               | 56x56           | **patches/icon/skill/**            | Skill icons. [Examples 1](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/211076/) & [Examples 2.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/211077/)<details><summary>Make sure your skill sprites are like this:</summary>![Skill Icon Format Rules](https://github.com/user-attachments/assets/8ec3acd8-2e57-4416-8c29-e5f10686d323)</details>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\skill\skill.bundle` |
| Facethumb (Unit)    | 188x74          | **patches/icon/facethumb/unit/**   | Unit thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208611/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\common\unitlist\facethumb\facethumb.bundle` |
| Facethumb (Emblem)  | 188x74          | **patches/icon/facethumb/emblem/** | Emblem thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208613/)<br><br>Examples file location same as above. |
| Facethumb (Bond)    | 188x74          | **patches/icon/facethumb/bond/**   | Bond ring character thumbnail shown in sorties. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/208688/)<br><br>Examples file location same as above. |
| Bond Ring Face      | 300x300         | **patches/icon/face/**             | Bond ring image shown in ring menus. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210431/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\hub\godroom\face\face.bundle` |
| Godface             | 388x388         | **patches/icon/emblem/godface/**   | Emblem face icons for the Ring Reference menu. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210352/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\hub\ringbook\godface\godface.bundle` |
| Godring             | 74x74           | **patches/icon/emblem/godring/**   | Emblem ring icons shown in menus. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209131/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\godring\godring.bundle` |
| Godsymbol           | 72x72           | **patches/icon/emblem/godsymbol/** | Emblem symbol icons shown in places like the smithy (supports hex colors from .txt file with same name) [All pictures above Emblem Rings - Weapon Engraving fall under here.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/209627/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\godsymbol\godsymbol.bundle` |
| Mapstatus           | 48x48*          | **patches/icon/mapstatus/**        | *If any of the dimensions are below 48, the picture will be stretched to 48. If any are above 48, picture won't show.<br><br>Various icons displayed on the battle map. [Pictures labeled as Effect Icons fall under here.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210389/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_map\textures\mapstatus\mapstatus.bundle` |
| Mapstatus (Godface) | 64x64           | **patches/icon/mapstatus/**        | Emblem face icons for Engage Gauge on the map. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210388/)<br><br>In `1.25.4` & all versions before, these & the above sprites can't use the name of a pre-existing sprite, it will not replace those sprites. They must have a different name! [Will be fixed later.](https://github.com/Raytwo/Cobalt/issues/70)<br><br>Examples file location same as above. |
| InfoThumb (Gmap)    | 468x256         | **patches/ui/gmap/infothumb/**     | Chapter thumbnail on the world map. [Examples.](https://www.spriters-resource.com/nintendo_switch/fireemblemengage/asset/210686/)<br><br>Examples file location:<br>`0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\gmap\infothumb\infothumb.bundle` |

***

To know what some of the text in the below table stands for, click [link.](https://github.com/DivineDragonFanClub/Lythos/wiki/AssetTable#character-ids-and-numbers)

<details><summary>Icon ID Table - Look at this when naming your job/class sprites.</summary>

| Characters Icon ID | Classes Icon ID | Weapon Icon ID |
|-|-|-|
|<details>`001Lueur`<br>`002Lueur`<br>`049Il`<br>`051Lueur`<br>`052Lueur`<br>`099El`<br>`100Alfred`<br>`101Boucheron`<br>`102Louis`<br>`103Jean`<br>`150Celine`<br>`151Eve`<br>`152Etie`<br>`153Chloe`<br>`200Diamand`<br>`201Staluke`<br>`202Morion`<br>`203Umber`<br>`250Jade`<br>`251Lapis`<br>`252Citrinica`<br>`253Yunaka`<br>`254Saphir`<br>`300Hyacinth`<br>`301Zelkova`<br>`302Kagetsu`<br>`303Rosado`<br>`304Linden`<br>`350Ivy`<br>`351Hortensia`<br>`352Goldmary`<br>`400Fogato`<br>`400FogatoH`<br>`401Pandoro`<br>`402Bonet`<br>`403Seadas`<br>`450Misutira`<br>`451Sfoglia`<br>`452Merin`<br>`453Panetone`<br>`500Vandre`<br>`501Clan`<br>`502Mauve`<br>`503Gregory`<br>`503Gris`<br>`504Sombre`<br>`510Hector`<br>`511Senerio`<br>`512Chrom`<br>`513Robin`<br>`514Dimitri`<br>`515Claude`<br>`530Marth`<br>`531Siglud`<br>`532Leaf`<br>`533Roy`<br>`534Ike`<br>`535Byleth`<br>`550Fram`<br>`551Veyre`<br>`552Anna`<br>`553Selestia`<br>`553Sepia`<br>`554Madeline`<br>`554Marron`<br>`555Lumiere`<br>`556Veyre`<br>`560Tiki`<br>`561Camilla`<br>`562Veronica`<br>`563Edelgard`<br>`580Celica`<br>`581Lin`<br>`582Eirik`<br>`583Micaiah`<br>`584Lucina`<br>`585Kamui`<br>`702Morph`<br>`702MorphG`<br>`702MorphLC`<br>`702MorphS`<br>`706MorphDragon`<br>`710Sombre`<br>`713Phantom`<br>`715PhantomDragon`<br>`800SoldierMB`<br>`800SoldierMG`<br>`800SoldierMN`<br>`800SoldierMR`<br>`800SoldierMY`<br>`800VillagerMB`<br>`800VillagerMY`<br>`807Boss`<br>`808Boss`<br>`809Boss`<br>`810Boss`<br>`811Boss`<br>`812Boss`<br>`850SoldierFB`<br>`850SoldierFG`<br>`850SoldierFN`<br>`850SoldierFR`<br>`850SoldierFY`<br>`850VillagerFB`<br>`850VillagerFY`<br>`855Boss`<br>`997Darkness`</details> | <details><summary>Male</summary>`510Hector`<br>`511Senerio`<br>`512Chrom`<br>`513Robin`<br>`514Dimitri`<br>`515Claude`<br>`530Marth`<br>`531Siglud`<br>`532Leaf`<br>`533Roy`<br>`534Ike`<br>`535Byleth`<br>`600DragonLord`<br>`602DragonKing`<br>`604SwordFighter`<br>`606SwordMaster`<br>`608BraveHero`<br>`610LanceFighter`<br>`612Halberdier`<br>`614RoyalKnight`<br>`617AxFighter`<br>`619Berserker`<br>`621Warrior`<br>`623Archer`<br>`625Sniper`<br>`627BowKnight`<br>`630AxArmor`<br>`630LanceArmor`<br>`630SwordArmor`<br>`632General`<br>`634GreatKnight`<br>`637AxKnight`<br>`637LanceKnight`<br>`637SwordKnight`<br>`640Paladin`<br>`643WolfKnight`<br>`648GriffonKnight`<br>`653DragonKnight`<br>`658Thief`<br>`660Mage`<br>`662Sage`<br>`664MageKnight`<br>`667Monk`<br>`669MasterMonk`<br>`671HighPriest`<br>`673Dancer`<br>`678AvenirLC`<br>`679Avenir`<br>`683SuccesseurLC`<br>`684Successeur`<br>`685TirailleurLC`<br>`686Tirailleur`<br>`690CupidoLC`<br>`691Cupido`<br>`694ShadowKing`<br>`695MageCannon`<br>`697Enchant`<br>`700Barbarian`<br>`706MorphDragon`<br>`707MorphFlyingDragon`<br>`707MorphWolf`<br>`710ShadowDragon`<br>`715PhantomDragon`<br>`715PhantomFlyingDragon`<br>`715PhantomWolf`<br>`718ShadowLord`<br>`744ShadowDragonR`<br>`749ShadowLordR`<br>`800Villager`</details> <details><summary>Female</summary>`560Tiki`<br>`561Camilla`<br>`562Veronica`<br>`563Edelgard`<br>`580Celica`<br>`581Lin`<br>`582Eirik`<br>`583Micaiah`<br>`584Lucina`<br>`585Kamui`<br>`601DragonLord`<br>`603DragonKing`<br>`605SwordFighter`<br>`607SwordMaster`<br>`609BraveHero`<br>`611LanceFighter`<br>`613Halberdier`<br>`615RoyalKnight`<br>`618AxFighter`<br>`620Berserker`<br>`622Warrior`<br>`624Archer`<br>`626Sniper`<br>`628BowKnight`<br>`631AxArmor`<br>`631LanceArmor`<br>`631SwordArmor`<br>`633General`<br>`635GreatKnight`<br>`638AxKnight`<br>`638LanceKnight`<br>`638SwordKnight`<br>`641Paladin`<br>`644WolfKnight`<br>`646AxPegasus`<br>`646LancePegasus`<br>`646SwordPegasus`<br>`649GriffonKnight`<br>`651Sleipnir`<br>`654DragonKnight`<br>`656Lindwurm`<br>`659Thief`<br>`661Mage`<br>`663Sage`<br>`665MageKnight`<br>`668Monk`<br>`670MasterMonk`<br>`672HighPriest`<br>`674Dancer`<br>`675FleurageLC`<br>`676Fleurage`<br>`681ShadowPrincess`<br>`687LindwurmLC`<br>`688SleipnirLC`<br>`692PitchforkLC`<br>`693Pitchfork`<br>`696MageCannon`<br>`698Enchant`<br>`701Barbarian`<br>`706MorphDragon`<br>`707MorphFlyingDragon`<br>`707MorphWolf`<br>`715PhantomDragon`<br>`715PhantomFlyingDragon`<br>`715PhantomWolf`<br>`716Melusine`<br>`719ShadowLord`<br>`744ShadowDragonR`<br>`748ShadowPrincessR`<br>`850Villager`</details> | <details>`NoWeapon`<br>`Sword`<br>`Lance`<br>`Ax`<br>`Bow`<br>`Knife`<br>`MagicBook`<br>`Staff`<br>`Scroll`<br>`Special`</details> |
</details>

<details><summary>Seikatsu's python script</summary>

Seikatsu created a basic class sprite maker script that takes preset headless sprites, attatches the user created head sprite, and generates full body sprites based on it and inputted rgb colors. This is a python script.

NOTE: It's not perfect! Manual edits may have to be made.

First in an image editing program, line up the character head with either of the Lapis or Hysilens example heads. The bright pink pixel must be visible (it'll be gone in the final output but is needed for location purposes). The head name must match the character, like 1945Hysilens.

Second, open the "BasicSpriteScript" in a file editor and fill out these parameters to your choosing:

HEAD_GENDER = "female"

HEAD_SELECTION = "1945Hysilens"

OUTPUT_PALETTE = {
    "slot1": (70, 58, 136),
    "slot2": (64, 61, 93),
    "slot3": (222, 217, 236),
    "slot4": (65, 66, 201),
} 

Third, the output will be in the "Finished Sprites" folder.

| Seikatsu's examples | Other user examples |
|-|-|
| <img src="https://github.com/user-attachments/assets/f6ecd1a3-e52b-4f34-a0cb-349db31dd0f1" /><img src="https://github.com/user-attachments/assets/d9f070b3-a718-465a-b4ae-5cca2c40a728" /><img src="https://github.com/user-attachments/assets/e8de806f-c391-4b5f-a626-8573c3b2c697" /> | <img src="https://github.com/user-attachments/assets/cb69b713-de02-445f-b857-11d1226b6f4f" /><img src="https://github.com/user-attachments/assets/8ad72c8d-3c14-4006-9d37-747a21a4edc8" /><img src="https://github.com/user-attachments/assets/d6ec4525-97c7-43a4-bdbf-63b60b56d782" /> |

It can be opened in a text editor.
<img src="https://github.com/user-attachments/assets/8f1e7f50-88f6-4c5f-b9a9-6cce93809700" />

If issues occur, please let Seikatsu know in the [Discord server.](https://discord.gg/aP6xWBvCtQ)

[Basic Sprite Maker.zip](https://github.com/user-attachments/files/30143720/Basic.Sprite.Maker.zip)

</details>

***

As of `1.25.1`, unit job icons with file name convention `UnitIcon_UnitIcon.png` will be used if the resulting `UnitIcon_JobIcon_ItemID` sprite does not exist, instead of the default black silhouette. This allows one file to be use as the default icon for a custom unit (`068Lueur_068Lueur.png` will be used if any `068Lueur_Job_Item` does not exist).

As of `1.22.3`, job sprites added through Cobalt must have the main body be fully opaque, otherwise the semi-transparent pixels will be flattened to white, producing an inaccurate sprite.

As of `0.34.0`, skill icons added through Cobalt are now properly sized. Please be aware that your sprite files now have to be 56x56 pixels, so add more padding around them. This bug was due to AssetStudio cropping the sprites and misleading us on the size.

Files are expected to be in PNG format and use the same naming convention as inside of the SpriteAtlas (e.g. `001Lueur_602DragonKing_Sword.png` for a job/class)