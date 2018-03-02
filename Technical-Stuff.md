Listed below are some notes I made while compiling this version of Blockland v20 for Mac.

***

* the v20 Mac binary was downloaded off cloud.blockland.us, which means it's still on the servers; the blob hash should be f5797c4decac42976c93ea87e58f882ed2a729d7
* the base scripts are taken from v19 Mac; the dso version v20 Mac seems to be looking for is 190, which is basically v19
* this was tested on macOS High Sierra 10.13; the game should work on whatever version you're using though
* the .app reads version 19m, I didn't bother updating the Info.plist
* no, BlocklandLoader v20 (a version of BlocklandLoader for v20 Windows created by Clay Hanson for B4v21) will not work with v20 Mac, that only works for Windows
* i've also provided Script_CustomMS (credit goes to Clay Hanson) because hosting on the actual master server on an older version can earn you a revoke

[UPDATE: MARCH 2ND, 2018]
**Additions**
1. Map_SFix (edit of the Slopes map that fixes discolored textures, credit to Heedicalking)
2. default save folders for Bedroom, Kitchen & Slate (forgot to add those in when I was making this, whoops)
3. ADD_ON_LIST.cs and colorSet.txt to config/server (default stuff)

**Removals**
1. Bot, DayCycle, Gamemode, Ground, Sky, SpeedKart, and Water add-ons (they only work in v21 so they're not necessary, also they were somewhat making the dmg size big)
2. latestManifest.dat (we're not using the launcher, lol)
3. Map_SewerSystem (I left that in there when I was initially testing the v20 Mac binary)
4. hats folder in base (unnecessary)
5. crapOns_Cache.cs (i have no idea if that was supposed to be there)
6. thumbnail images for some sun images in base/lighting (those only work in v21 for the environment settings)