## GooseUpdate (Recommended)
> :warning: **If you are using Discord Canary on Windows**: Please look to the last section after completing these steps!

1. Find your Discord user data directory:<br>`<channel>` refers to the Discord version channel (Stable, Canary, PTB, Development) you want to mod. Stable has no suffix.
    - For Linux: `~/.config/discord<channel>/`
    - For Windows: `%appdata%\discord<channel>\`
    - For Mac: `~/Library/Application Support/discord<channel>/`
2. There should be a `settings.json`, add the following line after the first line of the contents (below the `{`):
```json
"UPDATE_ENDPOINT": "https://updates.goosemod.com/goosemod",
```
3. Restart Discord by quitting via the system tray icon, then opening it again.

GooseMod should now be installed! If you have any issues you can get help in the help channel of the Discord.

### Troubleshooting

1. Make sure your `settings.json` is formatted correctly, here is an example of what the full contents of a file should look like:
```json
{
  "UPDATE_ENDPOINT": "https://updates.goosemod.com/goosemod",
  "BACKGROUND_COLOR": "#202225",
  "IS_MAXIMIZED": false,
  "IS_MINIMIZED": false,
  "WINDOW_BOUNDS": {
    "x": 2,
    "y": 22,
    "width": 1596,
    "height": 876
  }
}
```

### :test_tube: Discord Canary on Windows (Updater v2)

Discord recently (mid-December) updated only Canary on Windows to use a new updater. **Support for this is currently experimental.**

Along with the steps above, as with how you added the before line to your `settings.json`, also add:
```json
"NEW_UPDATE_ENDPOINT": "https://updates.goosemod.com/goosemod/",
```