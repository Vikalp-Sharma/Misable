```
███╗   ███╗██╗███████╗ █████╗ ██████╗ ██╗     ███████╗
████╗ ████║██║██╔════╝██╔══██╗██╔══██╗██║     ██╔════╝
██╔████╔██║██║███████╗███████║██████╔╝██║     █████╗  
██║╚██╔╝██║██║╚════██║██╔══██║██╔══██╗██║     ██╔══╝  
██║ ╚═╝ ██║██║███████║██║  ██║██████╔╝███████╗███████╗
╚═╝     ╚═╝╚═╝╚══════╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚══════╝

        > registry cleanup, the terminal way
```

# Misable

A lightweight Windows batch tool for viewing and removing entries from your
saved **DirectX GPU preferences** — no Registry Editor required.

---

## Overview

Windows keeps a list of per-application GPU preferences (the setting you get
to when you right-click a game or app and choose *"High performance"* or
*"Power saving"* under Graphics Settings). Over time this list fills up with
entries for apps you've uninstalled or renamed, and there's no built-in way
to clean it up one entry at a time.

**Misable** is a simple `.bat` script that reads this list
directly from:

```
HKEY_CURRENT_USER\Software\Microsoft\DirectX\UserGpuPreferences
```

lets you browse it with your arrow keys, and safely deletes the entry you
select — after asking you to confirm.

---

## Features

- 📋 **Lists all saved GPU preference entries** from the registry
- ⬆️⬇️ **Arrow-key navigation** to browse entries in your terminal
- ✅ **Confirmation prompt** before anything is deleted
- 🗑️ **Deletes only the selected entry** — nothing else is touched
- 🪶 **Single `.bat` file** — no installer, no dependencies
- 🖥️ **Built for Windows 11**

---

## How It Works

1. The script queries the `UserGpuPreferences` registry key and loads every
   saved entry into a list.
2. It displays that list in the console, with the current selection
   highlighted.
3. You move up and down the list using the **arrow keys**.
4. Once you land on the entry you want to remove, press **Enter**.
5. The script asks you to **confirm the deletion** (yes/no).
6. On confirmation, it deletes only that specific value from the registry
   key — your other entries stay untouched.

---

## Installation / Usage

1. Download `Misable.bat` from this repository.
2. Right-click the file and choose **"Run as administrator"**
   (registry edits require elevated permissions).
3. Follow the on-screen list — use the arrow keys to highlight an entry.
4. Press **Enter**, then confirm when prompted.
5. Done — the entry is removed from your GPU preferences list.

> No installation needed. It's a single script you can run whenever you want
> to tidy up the list.

---

## Warnings & Notes

- ⚠️ This tool **edits the Windows Registry**. While it only removes a
  single, targeted value, always be careful when working with the registry.
- 🛡️ **Back up your registry** (or create a System Restore point) before
  running this tool if you want extra peace of mind.
- 🔑 The script must be run **as Administrator** to modify
  `HKEY_CURRENT_USER` GPU preference entries.
- 🧪 Tested on **Windows 11**. Behavior on other Windows versions is not
  guaranteed.
- 🔄 Deleted entries are **not recoverable** through the tool — Windows will
  simply regenerate a fresh entry the next time you set a GPU preference for
  that app.

---

## File Structure

```
Misable/
├── Misable.bat   # Main script
├── README.md     # This file
└── LICENSE.md    # Usage license
```

---

## License

This project is released under a **custom, restrictive license**. In short:
you're welcome to download and run it, but copying, redistributing, or
republishing the code is not permitted without permission.

See [`LICENSE.md`](./LICENSE.md) for the full terms.

---

<p align="center"><sub>Misable — a small tool for a small annoyance.</sub></p>
