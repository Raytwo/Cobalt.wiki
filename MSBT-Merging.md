Place your **unbundled** .txt file(s) in `/patches/msbt/` by following the same hierarchy as the game's `fe_asset_message` directory (`patches/msbt/message/us/usen/accessories.txt` for example).

The .txt file is what you receive when using [astra-msbt](https://github.com/thane98/astra-msbt) to dump a msbt into plain text for editing. You can also just make your own .txt as long as it follows the proper format, which is depicted in the below example. 

If you use astra-msbt to first dump and then edit it, it is recommended you remove any base game entries from the .txt, as they are not needed.

The MSBT can contain only added/edited entries, so it is totally fine to copy-paste between different languages for ease of distribution.

The following MSBT patch is completely valid and will add 2 new labels to the file it is patching:
```ini
[MAID_QueenNia]
Lifesage Attire

[MAID_H_QueenNia]
The casual outfit of Queen Nia, a healer hailing from Aionios.
Her command of water can fell foes and heal allies in the same beat.
```

![msbtmergingClarity](https://github.com/Raytwo/Cobalt/assets/98361228/e7afdfdc-56fa-4358-bff3-949d2059af2c)

(the MSBT file names are case sensitive and must strictly be named the exact same way as the game's MSBT bundles are)  

(`patches/msbt/message/us/usen/**item**.txt`) is the correct way  
(`patches/msbt/message/us/usen/**Item**.txt`) is incorrect