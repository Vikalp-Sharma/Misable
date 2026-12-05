```text
███╗   ███╗██╗███████╗ █████╗ ██████╗ ██╗     ███████╗
████╗ ████║██║██╔════╝██╔══██╗██╔══██╗██║     ██╔════╝
██╔████╔██║██║███████╗███████║██████╔╝██║     █████╗  
██║╚██╔╝██║██║╚════██║██╔══██║██╔══██╗██║     ██╔══╝  
██║ ╚═╝ ██║██║███████║██║  ██║██████╔╝███████╗███████╗
╚═╝     ╚═╝╚═╝╚══════╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚══════╝

        > registry cleanup, the terminal way
```

# Misable

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-0078D6?style=for-the-badge&logo=windows)](#)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

A lightweight Windows batch/PowerShell interactive console utility for inspecting and removing stale entries from your saved **DirectX GPU preferences** — no Registry Editor required.

---

## Overview

Windows maintains per-application GPU preferences whenever an app is assigned *High performance* or *Power saving* under **Graphics Settings** in:

```text
HKEY_CURRENT_USER\Software\Microsoft\DirectX\UserGpuPreferences
```

Over time, uninstalled or moved executables leave orphaned entries behind. **Misable** (`MisableGraphics.bat`) queries this registry key, displays an arrow-key terminal menu, asks for explicit confirmation, and deletes only the single selected value.

---

## Features

- Lists all non-default saved GPU preference entries from `HKCU`
- Interactive **Up/Down** arrow-key navigation with `Esc` cancel support
- Explicit **Yes/No** confirmation screen showing the exact target entry
- Deletes only the chosen value cleanly — leaves all other preferences untouched
- Single self-contained `MisableGraphics.bat` script with zero external dependencies

---

## Usage

1. Run `MisableGraphics.bat` directly from File Explorer or a Windows terminal.
   *(Because `HKEY_CURRENT_USER` belongs to your active user hive, standard user permissions are sufficient.)*
2. Use the **Up / Down** arrow keys to highlight the entry you want to remove, then press **Enter** (or **Esc** to quit).
3. Review the confirmation prompt, select **Yes** (Left/Up) or **No** (Right/Down), and press **Enter**.

---

## Safety Notes

- Deleted entries cannot be undone from within the tool, though Windows recreates preferences if you reassign GPU settings later in Windows Settings.
- Always back up or inspect `HKCU\Software\Microsoft\DirectX\UserGpuPreferences` before removing entries you still use.

---

## Repository Structure

```text
Misable/
├── MisableGraphics.bat   # Interactive GPU preference cleanup utility
├── README.md             # Documentation
└── LICENSE               # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
