# ☣️ ConfinementRP

### Turn your SCP: Secret Laboratory server into a real roleplay experience.

**ConfinementRP** is an all-in-one plugin for servers running [EXILED](https://github.com/ExMod-Team/EXILED). SCPs wait locked in their chambers until someone opens the wrong door. The Plague Doctor can speak to his victims before he cures them. And you create your own roles, commands and Discord bot, all in simple config files, **without writing a single line of code**.

---

## 🎭 Choose your edition

| | 🏙️ **DarkRP** | 🚨 **Containment Breach** |
|---|---|---|
| **Made for** | Roleplay servers | Servers close to the base game |
| **SCPs** | Wait in containment until their door is opened | Spawn as in the normal game |
| **Tesla gates** | Off at first, back on with the first reinforcement wave or the first freed SCP | Normal |
| **Decontamination** | The MTF Captain can launch it | Same command available, off by default |
| **All other features** | ✅ | ✅ |

> Install **only one** of the two editions.

---

## ✨ Features

### 🧟 SCPs
- **SCP-049 proximity voice**: press **Alt** to talk to nearby humans with your usual voice key. Press it again to go back to SCP chat. You choose the distance, and which other SCPs can do it.
- **SCP-096 rage reworked**: the rage lasts as long as a target is alive, with a rage circle that stays full. SCP-096 sees a live list of its targets with name, distance and zone. Position, size and colours are up to you.
- **SCP-079** is no longer removed automatically when it is the last SCP. The three generators still stop it.
- **`.confinement`**: an SCP who no longer wants to play can step down and become a spectator.

### 👤 Custom roles
Create as many roles as you like: name, health, size, items, ammo, permanent effects, spawn chance, limit per round, welcome message, and even **your own spawn and death sounds**. You can also make secret roles that only your staff can recognise. A ready-to-copy example (the Janitor) is included.

### ⌨️ Custom commands
Build player commands by listing simple actions: heal, give or take an item, apply an effect, play a sound, teleport, announce something, clean up the floor... Set who can use them, the cooldown and the uses per round. The included example, `.clear`, sends a **flying broom** to clean the room. 🧹

### 🗺️ Your map, your rules
- **Spawn points** placed in game for each role.
- **Custom exits** placed in game, where you decide what each role becomes when it escapes, cuffed or not.
- **Surface exit barriers** that open for everyone (SCP:SL 15.0).

### 🤖 Discord bot (optional)
Connect your own bot to show the player count, answer `/joueurs` (players online) and `/help`, and run **your own commands**. A command can also send an announcement in game, limited to the Discord roles you choose.

### 🛠️ Server tools
- **AFK detection** with a warning, then spectator, then a kick if it keeps happening.
- **Daily automatic restart** with the days, time and countdown you want (off by default).
- **Freeze monitoring** in the console and **automatic config backups**.
- **Every message can be edited**: text, colour, size and duration.
- **Update notice** when a new version is out. Nothing is ever downloaded or installed for you.

---

## 📥 Download

| Your server | File to take |
|---|---|
| **SCP:SL 14.2** with EXILED 9 | `ConfinementRP-v1.0.0-EXILED-9.zip` |
| **SCP:SL 15.0** with EXILED 10 | `ConfinementRP-v1.0.0-EXILED-10.zip` |

➡️ **[Go to the Releases page](https://github.com/LeDrFou-SCP/ConfinementRP/releases)**

## 🚀 Installation

1. Open the zip, then the `ConfinementRP` folder, and choose `DarkRP` or `Containment Breach`.
2. Put its `ConfinementRP.dll` in `EXILED/Plugins/`.
3. Restart your server. The config files are created automatically in `EXILED/Configs/`, one file per feature.
4. Change what you want, then type `rpconfig reload` in Remote Admin. No restart needed.

## 🔑 Main admin commands

| Command | What it does | Permission |
|---|---|---|
| `rpaide` | Shows the help | none |
| `rproles` | Lists players and their roles | `confinementrp.liste` |
| `rpclasse <name> [id]` | Gives a custom role | `confinementrp.roles` |
| `spawnpoint add <role>` | Places a spawn point | `confinementrp.apparitions` |
| `rpsortie 1` | Places an exit | `confinementrp.sorties` |
| `rpconfig reload` | Reloads the config | `confinementrp.config` |
| `scprelease` | Frees every waiting SCP (DarkRP) | `confinementrp.scp` |

Give `confinementrp.*` for everything at once.

---

## 📌 Good to know

- Default messages and config comments are in **French** 🇫🇷. In-game messages can be translated in `messages.yml`.
- This is the **first public version**. Found a bug or have an idea? [Open an issue](https://github.com/LeDrFou-SCP/ConfinementRP/issues).
- Never share your Discord bot token.

---

**Made with ❤️ by LeDrFou.** Not affiliated with Northwood Studios or the EXILED team.
