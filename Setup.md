## Requirements

- StreamCompanion (tested on v 190618.17)

This tool uses data from StreamCompanion to locate .osu files and place generated files.

## Steps

1. Install any missing requirements.
2. Add the following pattern to "Output patterns" in StreamCompanion's settings and hit "Save":
    - File/Command name: `file`
    - Save Event: `Listening` (or `All`)
    - Formatting: `!OsuFileLocation!`
    - Also check the `Enable TCP output of patterns` box at the bottom.