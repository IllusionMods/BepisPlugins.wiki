## Overview
Zip mods are currently placed in a new directory labeled `/mods/`, *without extraction*, that is to say you just plop the .zip or .zipmod file in that folder.

Using the sideloader format for mods yields a bunch of benefits. At the time of writing, the notable gains are:

  - List loading via raw .csv files instead of needing to have them in an asset bundle
  - Easy distribution/installation/uninstallation as it's just dragging and dropping a single file
  - Missing mod warnings can help track down mods used by a character
  - Override individual assets in asset bundles without overwriting them so your install remains undamaged
  
What the universal auto ID resolver means for you:

  - You can use multiple mods together with conflicting IDs, and it'll automatically shift them for you without needing to do anything
  - This is also carried over to loading/saving cards, so you can share cards made with this with other people who have this plugin without fear of wrong IDs
  - This is all done in a decentralized way (in other words, without a centralized database), meaning you don't have to register anything, anywhere.
  
HOWEVER, there are some catches:

  - Only mods loaded via the .zip format are supported
  - Mod cards created without this plugin are not compatible, HOWEVER the reverse is not true: You're able to give cards produced by this plugin to people without the plugin and it'll work fine
  - Your manifest GUID *cannot* change and must be unique to the mod, for this to keep working after mod updates
  - Your item IDs cannot *cannot* change either for future versions of your mod to work as expected (which is the case for normal mods anyway)
  - Your item IDs cannot conflict with themselves, i.e. you can't have two hairs in the same mod with the same ID (which is also the case for normal mods)
  - Your item IDs need to be under 100 million (100,000,000) (for now)
  
If you can satisfy all this, then everything is all done behind the scenes to make this as painless as possible, for both modders and end users.


## Creating a .zip mod
### File content
Right now you can use either asset emulation (raw .png files in the .zip file, similar to the existing asset emulation), or you can have the actual .unity3d files in the zip.

Examples:
If you have a file named `bundle.unity3d`, and you want it to appear to the game to be in the `abdata/custom/` folder, it's pretty much the same directory structure as the normal game. So if you wanted to put this into a zip file, the filename in the zip file should be:

```abdata/custom/bundle.unity3d```

where `abdata` and `custom` are folders, and the `custom` folder is inside the `abdata` folder.

When zipping a mod containing a unity3d file you can choose to zip it without compression. This will allow it to be streamed directly from the .zip instead of needing to load the whole thing in to memory, significantly reducing the performance impact and RAM usage. Be warned that CAB string randomization does not work together with streaming so you must manually give all of your unity3d files unique CAB strings.

For asset emulation, say you had a texture named `eye.png`, and wanted it inside an asset bundle called `mt_eye.unity3d` which was placed inside `abdata/custom/`. In this case, you should pretend the asset bundle is actually a folder. The path in the zip file for this would be:

`abdata/custom/mt_eye/eye.png`

**Note that currently only Texture2D assets are supported via asset emulation, and they have to have the `.png` extension. This will most likely not be extended to include other types of assets.**

### Manifest
Every .zip needs a manifest with information about the mod itself. This is required, and the .zip will not be loaded if this file is not included. This information needs to be placed in `manifest.xml`, and needs to be in the root of the .zip, i.e. not in any folders.

Here is an example manifest.xml:
```xml
<manifest schema-ver="1">
	<guid>com.bepis.bepiseyes</guid>
	<name>Test eyes</name>
	<version>1.0.0</version>
	<author>Bepis</author>
	<description>shitty eye pack</description>
	<website>abc.xyz</website>
	<game>Koikatsu</game>
</manifest>
```

***

A description of each entry:

`guid` - The unique ID of the mod. **Required.** To help ensure that these are unique to you, you can do what I do and use something similar to Java's package naming convention. A good example template is `com.[your name].[name of your mod]`.

`name` - The display name of your mod. *Optional.*

`version` - The display version of your mod. Can be any text. If the user has two mods with the same guid this entry is used to determine which one to load - only the highest version number will be loaded. *Optional.*

`author` - The name of the person who created the mod. *Optional.*

`description` - A description of your mod, and/or what it does. *Optional.* Can be as big as you want. Completely up to you about whatever goes in here.

`website` - A URL to your website/link to the page for this mod. *Optional.*

`game` - Specify a game the mod should load on. If left empty, the mod will load for any game that supports Sideloader. Currently "Koikatsu", "EmotionCreators", and "AI Girl" are the only valid options. *Optional.*

***


If you want a bare minimum template, you can use this:
```xml
<manifest schema-ver="1">
	<guid>com.bepis.bepiseyes</guid>
</manifest>
```

### Lists
Lists located inside .unity3d do not work in the .zip mod loader, so you need to use the .csv format to load lists into the game. All .csv files located in `list\characustom\` and any subfolders from there in the zip will be loaded, and not from anywhere else. They must also have the `.csv` extension.

Here's an example of one:

```
408
0
Assets/Illusion/assetbundle/chara/list/characustom/00/mt_eye_00.bytes
ID,Kind,Possess,Name,MainAB,EyeTex,ThumbAB,ThumbTex
9999,0,1,Spurdo Spärde,chara/mt_eye_00.unity3d,cw_t_hitomi_9999,chara/thumb/mt_eye_00.unity3d,thumb_hitomi_9999
```

The first 4 lines must exist, while the first 2 strictly must be numbers only, with no commas.

The first line (`408`) is the category number for this list, and each one defines what category this list is for (iris textures, highlight textures, back hair etc.). You can get this number from SB3U.

The second line (`0`) is the distribution number. This line is not used by the game but must exist, put anything you like.

The third line (`Assets/Illusion/assetbundle/chara/list/characustom/00/mt_eye_00.bytes`) is the file path of the list, before being packed into an asset bundle. This line is not used by the game but must exist, put anything you like.

The fourth line are the names of the columns, separated by commas. This information you can also get from SB3U. These are different for every category number.

All lines onward are the comma separated data, which match the positioning of the column names. Note that if the amount of commas in these lines do not match the amount of commas in the column line (line 4), you will cause *really* weird character model bugs, due to causing the list loader to crash half-way through loading.

## Summary

If you prefer to see an actual functioning .zip mod, you can download an example one [here](https://github.com/bbepis/BepisPlugins/blob/master/Wiki%20Content/Example%20Zipmod.zip) to study.

For a step-by-step walkthrough of how to make a texture mod see [this guide](https://github.com/bbepis/BepisPlugins/wiki/Creating-.zip-mods-step-by-step-guide).