> [!NOTE]
> Info in any Lythos or [Cobalt Wiki](https://github.com/Raytwo/Cobalt/wiki) page may be unnecessary, disorganized, outdated, inaccurate, missing, etc, so we highly encourage you to edit pages to improve them!
> 
> Assume everything is straight from the game unless stated otherwise & if there are any restrictions, you can [code mod](https://github.com/Raytwo/Cobalt/wiki/Plugin-loading) your way out of them. 
>
> Please use [Astra.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra)
>
> There is some text you may not be able to edit with Astra. If you find you can't edit some text & someone hasn't made an issue already, please make one [here.](https://github.com/thane98/Astra/issues)
>
> While testing your Astra/TXT edits & your game is running, please use the [Cobalt reload messages feature,](https://github.com/Raytwo/Cobalt/wiki/Game-data-&-message-reload) or the [Divine Dragon Debugger!](https://discord.com/channels/1081322520516493384/1512923936114081893) Both are huge time saves, but the latter is an even bigger time save!

Cobalt uses the plain text MSBT format defined by [astra-msbt](https://github.com/thane98/astra-msbt).
> [!NOTE]
> If you have a Cobalt mod currently using `.msbt` files, you can use [this](https://github.com/DivineDragonFanClub/cobalt-migrator/releases/tag/0.0.6) experimental tool to help with the migration to `.txt`.

## How to
Most of the time, you should be using [Astra.](https://github.com/DivineDragonFanClub/Lythos/wiki/Setting-up-Astra) If Astra can't edit/or add the text you're looking for, use the [Divine Dragon Debugger](https://discord.com/channels/1081322520516493384/1512923936114081893) to find it & the right file of where the text should be placed. Make sure you unview your text & view it again to see the effects apply in real time. <u>**Note while you can edit text with the debugger, it can't create the mod files or save the edits you made in the debugger within your mod files!**</u>

Use [astra-msbt](https://github.com/thane98/astra-msbt) to dump MSBT bundles into plain text for editing. You can also make your own `.txt` files as long as they follow the proper format, which is depicted in the example below.

> [!WARNING]
> If any of your message labels, `[MXID_Thing]`, contain any non Alphabet or non plain alphanumeric Alphabet characters (except underscores, `_`), Cobalt will panic! It'll likely stay this way for a long time. If the [linked issue](https://github.com/thane98/Astra/issues/41) is fixed, maybe this too will also be changed soon after.

```ini
[MAID_QueenNia]
Lifesage Attire

[MAID_H_QueenNia]
The casual outfit of Queen Nia, a healer hailing from Aionios.
Her command of water can fell foes and heal allies in the same beat.
```
The above will add 2 new labels to the file it is patching.

Place your **unbundled** `.txt` file(s) in `/patches/msbt/`, and follow the same hierarchy as the game's `fe_asset_message` directory (`patches/msbt/message/us/usen/accessories.txt`, for example).

If you wish to use a ``.txt`` file globally for any language you did not provide a localization for, place it in ``patches/msbt/message`` instead (`patches/msbt/message/accessories.txt`, for example).  
Patches in the language folders will prevail for their respective language if available.

> [!WARNING]
> Your filenames must be **LOWERCASE**.

If you use `astra-msbt` to dump an MSBT for editing, you should only keep the entries that you have changed. If you include unchanged entries, you may conflict with other mods that actually do edit those entries.

# [Unity TextMeshPro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@4.0/manual/RichText.html)

You can use Unity's TextMeshPro tags in your MSBT text. You can set parts or all of your MSBT text in any color you want, using hex codes. [Here](https://search.brave.com/search?q=hex+color+picker) is a hex color picker you can use, but you can find another online if you don't like it.

You can use it in the dialogue window, but it renders out the tags used to make rich text, until it finishes then applies it.

https://github.com/user-attachments/assets/c3ec73d3-716c-4f9c-b8a8-75b7f8d2ee1c

<img src="https://github.com/user-attachments/assets/e7e9bb3c-a350-466a-aa05-88adabd6d2fd" />

The following tags don't work:<br>`<font>`<br>`<font-weight>`<br>`<gradient>`

When you use the `<pos>` tag, in certain menus, you can see the description window resizing itself.

https://github.com/user-attachments/assets/c81bafd9-a663-4fb5-928d-44d2d027ff18

You can put pre-existing sprites in your MSBT text, but not all types of sprites can be used.

Only sprite names found in the MonoBehaviour of bundles in `0100A6301214E000\romfs\Data\StreamingAssets\aa\Switch\fe_assets_ui\icon\spriteassets` can be used in MSBT text. Replaced or additional sprites can't be added in MSBT text [by just putting them in folder paths](https://github.com/Raytwo/Cobalt/wiki/Custom-sprites) & this feature <u>**won't**</u> be added in Cobalt.

Here's an example of Rightful Ruler's help text edited:

```ini
[MSID_H_LucinaRing_Chrom]
+5% to most skill and
item proc trigger rates.

<line-height=70%><b><color=green>Adds to:</color></b><sprite="Skill" name="シグルドエンゲージ技"><sprite="Skill" name="リーフエンゲージ技"><sprite="Skill_P1" name="セネリオエンゲージ技"><sprite="Skill_P1" name="復帰阻止">

<line-height=70%><sprite="Item" name="Byleth_AegisShield"><sprite="Item" name="Byleth_RafailGem"><sprite="Item" name="Byleth_Thyrsus"><sprite="Item_P2" name="Bullet_Collapse"><sprite="Item_P2" name="Bullet_Freeze"><sprite="Item_P2" name="Bullet_Silence">

<line-height=70%><sprite="Skill" name="風薙ぎ"><sprite="Skill" name="瞬殺"><sprite="Skill" name="祈り"><sprite="Skill" name="旋風"><sprite="Skill" name="必的"><sprite="Skill" name="滅殺"><sprite="Skill" name="一攫千金">

<line-height=130%><sprite="Skill" name="金蓮"><sprite="Skill" name="華炎"><sprite="Skill" name="月光"><sprite="Skill" name="太陽"><sprite="Skill" name="虚空"><sprite="Skill" name="水鏡"><sprite="Skill" name="砂陣">
<line-height=100%><b><color=#f7b100>Luck</color></b><voffset=-0.15em><sprite="Item" name="Tonic"></voffset>Enchanter Surge

<line-height=170%><b><color=red>Doesn't add to:</color></b><sprite="Skill" name="絆盾"><sprite="Skill" name="デュアルアシスト"><sprite="Skill" name="デュアルアシスト＋">
<line-height=170%><sprite="Skill" name="大樹"><sprite="Skill" name="料理再現"><sprite="Skill" name="拾得"><sprite="Skill" name="天刻の拍動"><sprite="Skill" name="天刻の拍動＋"><sprite="Skill" name="閃花">
```

<img src="https://github.com/user-attachments/assets/506f8619-2e2b-43b6-949c-1ee834354872" />

Thanks `Ashai` for this discovery!

## Container sizes

When making your text, it is important to consider how it looks in each menu that can view it, especially with [Draconic Vibe Crystal: Runtime Randomizer + More](https://gamebanana.com/mods/502630) being a very popular mod & all.

The below chart shows the amount of lines of size 25 W's (25 is the default size of help text) that can fit in each container before the text's width changes, becomes out of view or overlaps majorly with other UI.

The table shows [5 Equip Skills](https://gamebanana.com/mods/571718) container sizes since it's also popular.

| MSBT Text | Ingame View |
|-|-|
| <pre>[Item_Shop_Help_Text]<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/80468a80-5a2b-4a13-892f-81eae8e04599" /> |
| <pre>[Manage_Items_Item_Help_Text]<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/99dafd24-bca1-482e-928a-610886bc84a7" /> |
| <pre>[Unit_Info_Item_Help_Text]<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW</pre><br><br>The picture on the right had [My Code Mods: Quality of Life Mods [Cobalt Plugin]](https://gamebanana.com/mods/480198) running. | <img src="https://github.com/user-attachments/assets/5ab841b5-5615-4fdd-a501-6cfbb142788e" /> |
|<pre>[Class_Change_Skill_Help]<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/b53ee8ec-1aa0-4492-8c42-2759d4d98465" /> |
|<pre>[Inherit_Skills_Details_Skill_Help]<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/a6c5910e-3ed1-407d-99d1-a20f3cabd04a" /> |
| <pre>[Ring_Reference_Emblem_Bond_Effects_Skill_Help]<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/4bd1f8c7-dc5d-4f5e-a831-fa8684970088" /> |
| <pre>[Ring_Reference_Bond_Ring_Effects_Skill_Help]<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWW</pre>| <img src="https://github.com/user-attachments/assets/d14d8ef5-2d14-4194-9fdb-259dd12add06" /> |
|<pre>[Unit_Info_Skill_Help_No_5EquipSkills]<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW</pre>  | <img src="https://github.com/user-attachments/assets/0d8ac37e-79b7-4c81-9b73-de657abc05bd" /> |
| <pre>[Unit_Info_Skill_Help_Yes_5EquipSkills]<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/0ccd5fa7-b16e-4110-96fd-a9d173c95749" /> |
| <pre>[Manage_Skills_Details_Skill_Help_No_5EquipSkills]<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW</pre> | <img src="https://github.com/user-attachments/assets/3e886fab-69c7-4c99-ad89-f0b35029a186" /> |
| <pre>[Manage_Skills_Details_Skill_Help_Yes_5EquipSkills]<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br>WWWWWWWWWWWWWWWWW<br></pre> | <img src="https://github.com/user-attachments/assets/01a9eb3d-0c91-4a35-801a-f0d89e5de44c" /> |