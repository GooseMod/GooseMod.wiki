### Untethered (Update Server Method)
(0. Remove any old GooseMod installation methods / etc.)
1. Find your Discord user data directory: Branch refers to the Discord branch you want to mod (eg: canary, ptb), and stable has no suffix
    - For Linux: `~/.config/discord<branch suffix>/`
    - For Windows: `%appdata%\discord<branch suffix>\`
    - For Mac: Not known yet, if you're wanting to test Mac please say in the Discord
2. There should be a `settings.json`, add the following line to the end of it: Make sure to format the JSON properly (add comma in the previous line)
```json
"UPDATE_ENDPOINT": "https://updates.goosemod.com"
```
3. Restart Discord fully via killing the process (Task Manager, `pkill`, etc.) or quitting via the system tray icon

It should now be installed! If you have any issues you can get help in the help channel of the Discord.