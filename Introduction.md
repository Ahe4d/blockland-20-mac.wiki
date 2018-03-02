# Introduction

The idea of looking for v20 Mac came to me when I was on the B4v21 Discord, a project that aims to provide a custom master server for older versions of Blockland and allowing Steam owners of the game to play v20 fully authenticated for the first time. Some of you may know that [Pecon7 hosts a site hosting old Blockland versions for Windows and Mac.](https://old.block.land) 

***

The current list of Blockland versions hosted on the site are listed in the table below, along with whether the version was found for Windows or Mac.

Version (v) | Windows | Mac
--- |--- |---
0002 | Yes | No
RTB 1.045 | Yes | No
1.0 | Yes | No
1.03 | Yes | Yes (1.031m)
8 | Yes | No
9 | Yes | No
10 | Yes | No
11 | Yes | No
12 | Yes | No
13 | Yes | No
14 | Yes | No
15 | Yes | No
16 | Yes | Yes
17 | Yes | Yes
18 | Yes | Yes
19 | Yes | Yes
20 | Yes | No

***

All known Windows versions of the game are present, but the Mac versions only consist of v1.031m (special Mac version of v1.03) and v16 to v19. It is possible there are older Mac versions out there, but I haven't bothered to look.

On Friday, December 1st, 2017, I was looking through Mac manifest files posted on the Blockland Forum at the time v20 & the launcher released to try and find the v20 binary for Mac. I had found a few manifest files, but every hash I tried didn't have the binary hash (or maybe I was just not doing it right). Eventually I came across one manifest file that looked like it was the one. I dumped every URL found in the file and auto-downloaded them to a folder.

While looking through the downloaded files, I came across one file that was 14MB in size. I opened it in a text editor and there was all sorts of Unicode garbage, which meant this was a binary. I compared the strings in the binary I had found to v19 and v21 Mac binaries. Later I was able to confirm that the binary I had found was indeed the v20 Mac binary. Deep inside the binaries are some text that identifies the version number of the game. I did a search for `20m` in the binary I had found, and there was a line of text containing what I had searched for.

Once I had found the binary, I needed to put in base script files. v20 Mac expects DSO version 190, which is v19's DSO version. I copied the base scripts from v19 Mac into the v20 Mac folder I was creating (and what this repo is), added in the base assets, booted up the game, and there it was.

![Blockland v20 for Mac running on macOS High Sierra 10.13.](https://i.imgur.com/sAIdqts.png)

***

Check out the ["Technical Stuff"](https://github.com/Ahe4d/blockland-20-mac/wiki/) wiki page for more info like the binary's hash and other stuff.