### Using GooseUpdate (Recommended)
1. Find your Discord user data directory:<br>`<channel>` refers to the Discord version channel (Stable, Canary, PTB, Development) you want to mod. Stable has no suffix.
    - For Linux: `~/.config/discord<channel>/`
    - For Windows: `%appdata%\discord<channel>\`
    - For Mac: `~/Library/Application Support/discord<channel>/`
2. There should be a `settings.json`, add the following line to the end of it: Make sure to format the JSON properly (add comma in the previous line)
```json
"UPDATE_ENDPOINT": "https://updates.goosemod.com/goosemod"
```
3. Restart Discord by quitting via the system tray icon, then opening it again.

GooseMod should now be installed! If you have any issues you can get help in the help channel of the Discord.