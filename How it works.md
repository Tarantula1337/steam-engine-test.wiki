- Checks your installed Steam games for updates every hour and has the Steam client install them, also games you bought on another device (optional).
- Wakes the PC when there is work to do (Wake-on-LAN box, smart plug, script, anything with a button or switch in Home Assistant) and shuts it down again once it has been idle long enough.
- Asks by push notification whether to shut down a PC that someone started by hand and then left idle, and never shuts down while Steam downloads, a game runs, a plugin needs the PC or a stream is connected.
- Pushes with buttons: install all updates, delete a large game when space runs out, shut down.
- A dashboard card of its own: your Steam library with its artwork, updates, installs and the PC's buttons, with no extra download.
- Optional active hours: automatic updates and installs only at a time of day you choose.
- Start a game from Home Assistant on a switched-off PC: it wakes, skips the lock once (optional) and the game is running when you sit down.
- Events for automations of your own: job done, update found, new purchase, game started or ended.
- One settings page in Home Assistant for all wait times.

> **Status: early beta.** It runs on one setup so far. Names and notifications are in English or German, following the language of Home Assistant.

## Integration

```
Home Assistant                                Windows PC
  Steam Engine integration  <---- MQTT ---->    Steam agent (scheduled task at logon)
  (logic, settings, pushes)                     install.ps1 / uninstall.ps1 (Steam client)
                                                report.ps1 (library and update history,
                                                  started by the agent every 30 minutes)
```

The PC side is a small PowerShell agent. It reports the Steam library, the download state, the last input and the network traffic by MQTT discovery and takes commands (install, uninstall, shut down, restart, lock). The integration decides when to wake the PC, what to install and when to shut down. No Home Assistant token is stored on the PC. The messages are described in [PROTOCOL.md](../blob/master/PROTOCOL.md).

Update checks and new purchases are looked up online (api.steamcmd.net, Steam Web API), so the PC stays off until there really is something to do. The update check compares the build of each game and the manifest of each installed depot, so it also finds updates that change one depot and keep the build.

[[Home]]
