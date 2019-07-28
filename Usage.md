To start the application:

1. Start osu!.
2. Start StreamCompanion.
3. Start osu-practice-tool.
4. Change the current map in osu!.

Important: Do not run more than one instance of this tool at the same time.

## Actions

While in game, you can do the following actions. These will generate an .osz file and place it in your Songs directory. Press `F5` after each to refresh.

### Changing ApproachRate, CircleSize, OverallDifficulty, and HPDrainRate

To generate a map with a modified CircleSize (CS), ApproachRate (AR), OverallDifficulty (OD), or HPDrainRate (HP) for the currently selected map:

* Press `Alt-<O>-<X>` where `<O>` is one of C, A, O, H corresponding to CS, AR, OD, and HP and `<X>` is the number corresponding to the target AR.
    * For CS10, AR10, etc. Press `Alt-<O>-T`. 
    * If defined in the options, `Alt-<O>-U` generates a map with the custom difficulty.
    * e.g. `Alt-A-5` generates an AR5 version of the current map.
    * e.g. `Alt-C-8` generates an CS8 version of the current map.
    * e.g. `Alt-O-T` generates an OD10 version of the current map.
    * e.g. `Alt-H-U` generates an HP1.4 version of the current map if custom HP is set to 1.4.
* Commands will do nothing if the map difficulty is already the target setting.

### Change gameplay speed

To generate a map with a modified playback rate for the currently selected map:

* Press `Alt-Shift-1` to `Alt-Shift-4` for rates 1.1x to 1.4x.
* Press `Alt-Shift-5` to `Alt-Shift-9` for rates 0.5x to 0.9x.
* Press `Alt-Shift-H` for the rate 1.33x.
    * This negates the effect of the HalfTime mod.
* Press `Alt-Shift-D` for the rate 0.67x.
    * This negates the effect of the DoubleTime mod.
* If defined in the options, `Alt-Shift-U` generates a map with the custom rate.
* If change pitch with rate is set in the options, the pitch will be shifted (like with the NightCore mod).
* Note: Multiple rates can be generated at once, though the status text will not reflect this.
* Note: This may take some time, especially for longer maps.

### Copy a map to a separate folder

* Press `Alt-Shift-C`.
* This is useful if you wish to avoid placing generated maps in the same folder.

### Add 100 combo to the start of a map

To generate an map with 100 zero-duration spinners added 1 second before the first hit object:

* Press `Alt-F`.
* Spinners with zero duration are completed automatically.
* Using this on a map with this already applied will add 100 more spinners.

### Split a map by bookmarks

To split the hit objects of a map to separate difficulties, defined by bookmark times:

* Edit the map, placing bookmarks where you want to split the map.
* Rename the difficulty name to have "(Split)" at the end.
* Select the map in song selection and press `Alt-P`.

This will generate `# of bookmarks + 1` difficulties.

### Split a map by bookmarks adding combo.

* Follow the same steps as above.
* Press `Alt-Shift-P` instead of `Alt-P`.

This will generate `# of bookmarks + 1` difficulties, with spinners added equal to the max combo before the section.

### Remove all SliderVelocity (SV) changes (osu!mania)

To generate a map with no SV changes for the current map:

* Press `Alt-V`.
* This will do nothing if the map difficulty name contains "No SVs".
* Note: This may not work for maps with highly variable bpm (e.g. 0 or Infinity).

### Remove all Long Notes (LNs) (osu!mania)

To generate a map with all LNs replaced with regular notes:

* Press `Alt-L`.
* This will do nothing if the map difficulty name contains "No LNs".


