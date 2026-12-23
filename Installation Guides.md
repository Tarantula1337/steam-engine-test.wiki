# Requirements

- Home Assistant 2026.8 or newer with the MQTT integration (e.g. the Mosquitto broker app).
- A Windows 10/11 PC with the Steam client and Windows PowerShell 5.1. The Steam client has to sign
  in by itself when it starts (account remembered, not in offline mode), because it installs the games.
- Something in Home Assistant that can switch the PC on: a button, switch or script. For example the
  button of the *Wake on LAN* integration (needs the PC's MAC address; over Wi-Fi it usually works only
  from sleep, not from off; for a PC on Wi-Fi see the [Wake-on-LAN box](hardware/wol-box/README.md)),
  a smart plug with "power on after AC loss" in the BIOS, or a small device that presses the power
  button. Optional: a binary sensor that shows whether the PC is
  reachable (e.g. Ping); without one, the agent's reports tell whether the PC is on.
- The Home Assistant Companion App for push notifications (optional: without it, choose *No pushes*).
- Optional: a Steam Web API key (steamcommunity.com/dev/apikey) and your Steam profile to notice new
  purchases and to pick games to install (without them the list of games that are not installed
  stays empty). The game details of the profile must be public. Games shared with you through Steam
  Family are not in that list (the Steam Web API only returns your own games); once installed, they
  are kept up to date like all others.

# Installation

## 1. Home Assistant

Home Assistant 2026.11 or newer, with the built-in Marketplace: [open this repository in the Marketplace](https://my.home-assistant.io/redirect/marketplace_repository/?owner=dust51490-spec&repository=steam-engine&category=integration), or *Settings → Marketplace → Add from link* (upper right) and enter `dust51490-spec/steam-engine`. Adding a repository from a link needs the GitHub connection of the Marketplace (it only reads public data). Then install **Steam Engine** and restart Home Assistant.

Home Assistant 2026.8 to 2026.10, with HACS: *HACS → ⋮ → Custom repositories*, add this repository as type *Integration*, then install **Steam Engine** and restart Home Assistant. After the update to 2026.11 the Marketplace takes it over and keeps updating it.

Manually: download `steam_engine-<version>.zip` from the release, unzip it into
`/config/custom_components/` (e.g. with the Samba share or the File editor app; you get
`/config/custom_components/steam_engine/`) and restart. To update, replace that folder with the one of the new release and restart.

Then add it under *Settings → Devices & services → Add integration → Steam Engine* and fill in the settings page (see below).

## 2. The PC

On Linux (experimental): see [linux/README.md](linux/README.md). The rest of this section is about Windows.

Download `SteamEngine-Windows-<version>.zip` from the
[releases](https://github.com/dust51490-spec/steam-engine/releases) (the same version as the integration), extract it into a folder under your user profile, e.g. `C:\Users\<you>\SteamEngine`, and double-click **`Install.cmd`** in the extracted folder. Not directly under `C:\` or on another drive (nor into a *Downloads* folder moved to another drive): other Windows accounts can change files there, and the autologon part, which runs as administrator, does not start from such a folder; then extract the zip again under your user profile. Keep the extracted folder: later changes (below) and `Uninstall.cmd` need it (or download the zip of the same version again). Windows may ask once whether to run a file from the internet; choose *Run*. With **Smart App Control** on (Windows 11), Windows blocks the downloaded scripts, which are not signed: before extracting, right-click the zip, *Properties*, tick *Unblock* at the bottom, *OK*, then extract it (again).

The commands below are run in the extracted folder (a command prompt or Windows PowerShell opened there); `Install.cmd` is the same as:

```powershell
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1
```

Instead of the zip you can also use the `windows` folder of a clone of this repository (cloned into a folder under your user profile too): it holds the same files, so from the repository's root the commands start with `windows\setup\` instead of `setup\`.

Options of the setup (below) can be given to `Install.cmd` too, e.g. `Install.cmd -Update -MqttLogin` in a command prompt (without `-Update` it runs the whole setup again). The setup asks for the MQTT broker address and login and tries the login with the broker before it saves it (a wrong password or address is asked for again), asks whether to lock the screen after an automatic logon (see below) and creates the scheduled task "Steam Engine Agent" (the agent also sends the library every 30 minutes). At the end it says whether the agent runs and reaches Home Assistant, and what is left to do there. The MQTT password is stored encrypted with Windows DPAPI for your Windows user, so run the setup as the user the scheduled tasks run as. That keeps it from other Windows accounts and from copies of the file (backups, another PC), not from programs running as your own user. MQTT on port 1883 sends the login unencrypted over the network: use an MQTT user just for Steam Engine. To enter a new MQTT login later:

```powershell
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1 -Update -MqttLogin
```

To change the MQTT address later:

```powershell
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1 -Update -MqttHost 192.168.1.10
```

The setup changes only that value in `%LOCALAPPDATA%\SteamEngine\settings.psd1` and keeps the old file as `.bak_<time>`. You can also edit the file (all keys are in
[`windows/setup/settings.example.psd1`](windows/setup/settings.example.psd1)), or run the setup with `-New`, which asks for everything again, the MQTT login too.

New games go to Steam's default library: the one with the star in Steam under *Settings → Storage*. Move the star there to change it; Steam Engine reads it before every job. If it cannot be read (no Steam account found, for example), the main Steam folder is used, as Steam itself would. If the drive of the default library is not there (a USB disk unplugged), a first install fails instead of going to another drive. Games that are installed stay where they are. A single game can go to another drive with a Steam library: pick it in the install dialog of the dashboard card, or give the action `steam_engine.install` the field `drive` (its letter, e.g. `E`). A drive that is not there fails with `drive_unavailable`.

A drive without a Steam library can be picked too, if it is a fixed NTFS drive (the card offers those with at least 10 GB free). The first install there creates the library: while the Steam client is closed for the job, Steam Engine makes the folder `<drive>:\SteamLibrary` and adds it to Steam's list of libraries (`libraryfolders.vdf`), as Steam's *Add drive* does. A drive that has a folder `SteamLibrary` with something in it is never used for that (`drive_not_suitable`). The safety net: both copies of `libraryfolders.vdf` are saved first (`.bak_<time>` next to them), the new list is checked before and after it is written, and after the client starts Steam Engine waits until Steam has loaded the new library and checks that every old library is still in Steam's list. If Steam does not take the new library, the old list is put back and the game fails with `library_not_created`; if Steam lost one of the old libraries, the old list is put back too (`library_config_lost`). In that case `<drive>:\SteamLibrary` stays on the drive, and the drive is not offered again until you delete that folder or add it in Steam's storage settings. If the old list cannot be put back (the Steam client did not close), Steam Engine writes `libraryfolders.vdf.restore_pending` in Steam's `config` folder with the backups to copy back by hand, and creates no new library until that file is deleted. A library once created stays, also when the download fails later; further games to that drive go to it. While a game runs the Steam client cannot restart, so the install waits for the game to close, as every first install does.

Games are installed and updated by the Steam client itself: a first install writes a small
`appmanifest_<appid>.acf` into Steam's default library and restarts the client, an update is started with `steam://validate/<appid>` in whatever library the game is in. Owned DLC comes along, and no Steam login is stored on the PC. The progress comes from the Steam log and the bytes the client writes. While a game runs, a first install (and an update of that game) waits and starts by itself once the game is closed.

Install folder, name and size of a game come from api.steamcmd.net (a public web API, no SteamCMD on the PC). If it does not answer, an update of an installed game still runs (without the space check); only a first install fails.

After the agent's first start the device **Steam PC** appears in Home Assistant, and the Steam Engine integration reloads by itself to pick up the agent's entities. Until then *Settings → Repairs* says that the PC side has not reported yet.

For waking to be useful the PC has to start without anyone logging in: Windows autologon. The setup offers to set it up while it is off or set up for another Windows account (then it warns: Steam Engine of your account would not start after a wake-up). It works like
[Sysinternals Autologon](https://learn.microsoft.com/sysinternals/downloads/autologon): the password is checked with a real logon first and then stored encrypted by Windows (as the LSA secret `DefaultPassword`), never in plain text. Windows asks for administrator rights for this part, and the password is typed into that window. A Microsoft account works too: it signs in with its e-mail address and account password (not the PIN; a passwordless Microsoft account needs a password first), and the setup offers to turn off "only allow Windows Hello sign-in", which would hide the password sign-in. Domain and work or school accounts are not supported. After changing the Windows password, run it again. To try it without changing anything, run `powershell -ExecutionPolicy Bypass -File setup\Set-Autologon.ps1 -State on -DryRun`.

With autologon, the setup offers to lock the screen right after each logon at the PC itself while autologon is set up, so a woken PC does not stand open (Steam and the agent keep running; a remote desktop session is not locked; without autologon the lock does nothing). It sets the lock up before autologon comes on, `-Autologon on` offers it too while it is missing, and the end of the setup warns about autologon without the lock. While autologon signs in another Windows account, the lock is not offered: it would lock every sign-in of your account by hand (`-LockAtLogon on` still sets it up). To turn either on or off later (`off` turns autologon off and deletes the stored password, or removes the lock):

```powershell
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1 -Update -Autologon on
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1 -Update -LockAtLogon on
```

Before it locks, the lock script looks for a note from Home Assistant that a game start woke the PC (see *Start games without the lock* under [Settings](#settings)). It does this after every automatic logon, because the PC does not know whether the option is on, so the desktop can stay open for up to 5 s before the lock (*Lock wait at sign-in*, section PC of the settings, 5 to 60 s: raise it when the network of the PC takes longer after the sign-in and a start from Home Assistant ends at the lock screen). Without a valid note, or when the broker cannot be reached, it locks as before.

## More PCs

One Home Assistant can look after several PCs, each with its own Steam Engine entry. Set the first PC up as above; it needs no name. For every further PC:

1. On that PC, run `Install.cmd` and give it a name when the setup asks (e.g. `Kids PC`). The setup checks that no other computer uses that name.
2. In Home Assistant, the PC shows as found under *Settings → Devices & services* once its agent runs: *Add*, then its settings follow, filled in with those of the first PC except the PC's own fields: set *PC reachable* and *Turn on with* for this PC, and *Start games without the lock* if wanted. (Or add the integration again by hand: it asks for the PC's name, the same as on the PC.)

Each PC gets a device "Steam Engine <name>" with entities of its own (`switch.steam_engine_<id>_pc`, ...; the ID is the name in lower case, letters and digits only). The actions take an optional field `pc`; without it they go to the PC without a name (while its entry is not loaded they fail, they never go to another PC). The PC's name shows in push titles and hints under Repairs only while there is more than one PC. When several PCs share one Steam account, a new purchase is reported once, with a button per PC to install it there; only the PC without a name (else the first one set up) installs new purchases by itself. A dashboard card shows one PC: add a card per PC and set its `pc` option.

## Updating

Update the integration in the Marketplace (HACS before Home Assistant 2026.11; the manual way: replace the folder) and restart Home Assistant (then reload the browser page so the dashboard card is the new one too). Then update the PC side with the scripts of the same version: extract the new `SteamEngine-Windows-<version>.zip` (in your user profile, as above; keep this folder instead of the old one) and double-click `Install.cmd` (it keeps your settings and MQTT login), or run in that folder:

```powershell
powershell -ExecutionPolicy Bypass -File setup\Install-SteamEngine.ps1 -Update
```

It only replaces changed scripts (the old one stays as `.bak_<time>`, only the newest per script) and restarts the agent. At the end it shows what the agent warns about at its start (e.g. an entry of `plugins.psd1` it left out). If the setup stops with an error, fix the cause and run the same command again.

## Uninstalling

Double-click `Uninstall.cmd` in the extracted folder: it shows what it would remove and asks before it does. The same without asking, run in that folder (add `-AutologonOff` to turn autologon off too, see below):

```powershell
powershell -ExecutionPolicy Bypass -File setup\Uninstall-SteamEngine.ps1 -Yes
```

It removes the scheduled tasks, stops the agent, removes the agent's entities (plugin entities too) in Home Assistant and deletes `%LOCALAPPDATA%\SteamEngine` (without `-Yes` it only shows what it would do). If not one entity could be removed in Home Assistant (Home Assistant or its MQTT broker not reachable), that folder stays with the MQTT login: run it again once Home Assistant is reachable. While a game is being installed, uninstalled or moved, or a move is not finished (cut off, or the old folder of a moved game not fully deleted yet), it stops, says what to do (also for a drive that is gone for good) and asks you to run it again later. Games and the Steam client stay, and so do the files of your plugins; their entries in `agent\plugins.psd1` go with the folder, so keep a copy if you set Steam Engine up again.

Windows autologon stays unless you turn it off: while it signs in your account, `Uninstall.cmd` warns and asks whether to turn it off too (Windows asks for administrator rights). That comes first: if autologon stays on (e.g. the Windows prompt declined), nothing is removed and the lock stays. From a folder other Windows accounts can change it cannot turn autologon off; it says so instead of asking (extract the zip again under your user profile and run `Uninstall.cmd` there). Kept, Windows signs in by itself at every start, and without the lock of Steam Engine the PC then stands open; the Windows password stays stored (encrypted by Windows). "Only allow Windows Hello sign-in", if the setup turned it off, stays off (*Settings → Accounts → Sign-in options*).

Then remove the integration under *Settings → Devices & services*.

[Home]
