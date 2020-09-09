## Overview
Sideloader can be made to ignore specific mods, preventing them from being loaded in order to filter out mods you don't want to see anymore. This can be useful when downloading a modpack for example with [KKManager](https://github.com/IllusionMods/KKManager) since removing or editing the mods will cause them to be downloaded again and your changes undone. Blacklists are .xml files in the BepInEx\config folder and can have any file name or be placed in subfolders.

## Blacklisting Mods
A simple blacklist looks like this:
```xml
<sideloaderBlacklist>
   <blacklist guid="example.mod" reason="example" />
</sideloaderBlacklist>
```

GUID is required and must match the mod being blacklisted. Reason is not required but will be used in the missing mod warning and so can be helpful to explain why the mod isn't being used or to list an alternative.

## Blacklisting Individual Items
Sometimes a mod may have some nice items together with items you'd prefer not to see. In this case you can blacklist individual items from a mod rather than the entire mod itself:
```xml
<sideloaderBlacklist>
   <!--Blacklisting entire mods-->
   <blacklist guid="example.mod" reason="example" />
   <blacklist guid="another.example" reason="example" />

   <!--Blacklisting character items-->
   <!--Category is the numeric category the item belongs to and ID is the ID from the .csv list file-->
   <!--Blacklist as many individual items as needed, anything not specified will be loaded-->
   <blacklist guid="character item mod" reason="example">
      <item category="105" id="12" />
      <item category="105" id="13" />
   </blacklist>

   <!--Blacklisting studio items-->
   <!--ID is the ID from the .csv list file-->
   <blacklist guid="studio item mod" reason="example">
      <studioItem id="0" />
   </blacklist>

   <!--Blacklisting studio animations-->
   <!--ID, group, and category are from the .csv list file-->
   <!--Animations are resolved based on ID, group, and category unlike other studio items-->
   <!--If group and category are not specified then animations will be blacklisted based on ID alone which may result in more than one animation being blacklisted-->   
   <blacklist guid="animation mod" reason="example">
      <studioItem id="0" group="99" category="999" />
   </blacklist>
</sideloaderBlacklist>
```