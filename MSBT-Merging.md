Place your **unbundled** MSBT file(s) in `/patches/msbt/` by following the same hierarchy as the game's `fe_asset_message` directory (`patches/msbt/message/us/usen/accessories.msbt` for example).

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

(`patches/msbt/message/us/usen/**item**.msbt`) is the correct way  
(`patches/msbt/message/us/usen/**Item**.msbt`) is incorrect