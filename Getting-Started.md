Getting started with running a client or dedicated server should be relatively simple. Hopefully you have an authentication key, because Steam users will not be able to play the full version. (unless someone makes a Steam patch or something)

## First Things First
You'll want to grab `blockland_20mac.dmg` from the [releases page](lol), open it, and drag the Blockland v20 folder inside to any location on your Mac. Once extracted...

## Client
To start the client, run `run.command`.

## Dedicated server
To start a dedicated server in online mode, run `dedicated.command`.
To start a dedicated server in LAN mode, run `dedicatedLAN.command`.

***

NOTE: If you get a "permission denied" error when trying to run any of these .command files, open Terminal, `cd` to the Blockland v20 folder, and run `chmod +x ./filename.command` (replace filename with the name of the file)

Also, **DON'T RUN THE GAME INSIDE THE .APP.** The game will not be able to write to any files if you run it inside the .app! (etc. if you directly run the Blockland executable in `Blockland.app/Contents/MacOS` with the launcher override parameter, not from the .command files)

Always run the game using the .command files provided.