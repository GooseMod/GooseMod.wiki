### Untethered (Update Server Method)
1. Find your Discord user data directory: Branch refers to the Discord version branch (Stable, Canary, PTB) you want to mod. Stable has no suffix.
    - For Linux: `~/.config/discord<branch suffix>/`
    - For Windows: `%appdata%\discord<branch suffix>\`
    - For Mac: `~/Library/Application Support/discord<branch suffix>/`
2. There should be a `settings.json`, add the following line to the end of it: Make sure to format the JSON properly (add comma in the previous line)
```json
"UPDATE_ENDPOINT": "https://updates.goosemod.com"
```
3. Restart Discord fully via killing the process (Task Manager, `pkill`, etc.) or quitting via the system tray icon

It should now be installed! If you have any issues you can get help in the help channel of the Discord.