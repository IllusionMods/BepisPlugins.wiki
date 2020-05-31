## BGMLoader
Loads custom BGMs and clips played on game startup. Stock audio is replaced during runtime by custom clips from BepInEx\Plugins\BGM and BepInEx\Plugins\IntroClips directories.

### Intro clips
Intro clips replace the voice clips when the game starts. They have to be placed inside BepInEx\Plugins\IntroClips and be in .wav format. They can have any filenames, as long as they have the .wav extension, e.g. `\BepInEx\Plugins\IntroClips\evil-laugh.wav`. Intro clips are only supported in some games.

### BGM clips
BGM clips replace the background music played in the game. They have to be placed inside `BepInEx\Plugins\BGM` and be in .ogg format. Their filenames need to be in `BGMxx.ogg` format, where xx is the number of the background music, e.g. `\Koikatsu\BepInEx\Plugins\BGM\BGM00.ogg`. Different games use different numbers for different BGMs, but 00 is universally the title music.

#### List of background clips used by Koikatsu
```
BGM00 - Title
BGM01 - MapMoveDay
BGM02 - MapMoveEve
BGM03 - Custom
BGM04 - Communication
BGM05 - Encounter
BGM06 - Lover
BGM07 - Anger
BGM08 - HSceneGentle
BGM09 - HScene
BGM10 - HScenePeep
BGM11 - Sad
BGM12 - Reminiscence
BGM13 - Date
BGM14 - MorningMenu
BGM15 - NightMenu
BGM16 - SystemMenu
BGM17 - StaffRoom
BGM18 - Daytime
BGM19 - Evening
BGM20 - Memories
BGM21 - StaffRoom_01
BGM22 - NightMenu_01
BGM23 - Cool
BGM24 - Lively
BGM25 - Park
BGM26 - Caffe
BGM27 - Config
```