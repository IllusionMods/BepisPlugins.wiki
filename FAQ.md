### Q. Why isn't the IPA emulator working?

One of two reasons:
1. You haven't got the IPA plugins in the right place. They need to go in `BepInEx\IPA` to be loaded.
2. You have IPA installed, or some remnant left behind. Specifically, what's causing the issue is that `IllusionPlugin.dll` and `IllusionLoader.dll` need to be deleted in your `KoikatuTrial_Data\Managed` folder.