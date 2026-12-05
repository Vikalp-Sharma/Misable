<div align="center">

```text
███╗   ███╗██╗███████╗ █████╗ ██████╗ ██╗     ███████╗
████╗ ████║██║██╔════╝██╔══██╗██╔══██╗██║     ██╔════╝
██╔████╔██║██║███████╗███████║██████╔╝██║     █████╗  
██║╚██╔╝██║██║╚════██║██╔══██║██╔══██╗██║     ██╔══╝  
██║ ╚═╝ ██║██║███████║██║  ██║██████╔╝███████╗███████╗
╚═╝     ╚═╝╚═╝╚══════╝╚═╝  ╚═╝╚═════╝ ╚══════╝╚══════╝
```

# Misable

*Interactive Windows terminal cleanup for orphaned **DirectX GPU Preferences** in `HKCU`.*

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D6?style=for-the-badge&logo=windows)](#usage)
[![Shell](https://img.shields.io/badge/Runtime-Batch%20%2B%20PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)](MisableGraphics.bat)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)](LICENSE)

[TL;DR](#tldr) • [Features](#features) • [Workflow](#workflow) • [Usage](#usage) • [Safety Notes](#safety-notes) • [Repository Structure](#repository-structure) • [License](#license)

</div>

---

## TL;DR

**Misable** (`MisableGraphics.bat`) gives you a fast keyboard-driven menu to inspect and remove stale per-app entries saved under Windows **Graphics Settings** without touching `regedit.exe`.

- **Scoped cleanly**: Queries only `HKCU:\Software\Microsoft\DirectX\UserGpuPreferences` and automatically excludes `(default)`/blank registry properties.
- **Explicit confirmation**: Requires interactive arrow-key selection followed by a dedicated **Yes / No** confirmation step before deleting a single value.
- **Zero install**: Ships as one portable `.bat` wrapper executing an inline UTF-16LE `-EncodedCommand` PowerShell workflow.

---

## Features

- Enumerates every saved executable GPU preference entry under `HKCU\Software\Microsoft\DirectX\UserGpuPreferences`
- Smooth **Up / Down** arrow-key navigation menu with instant **Esc** exit
- Dedicated confirmation prompt showing the exact selected registry value name before removal
- Removes only the confirmed value cleanly via `Remove-ItemProperty -ErrorAction Stop`
- No UAC elevation required (operates solely within the active user's `HKEY_CURRENT_USER` hive)

---

## Workflow

```mermaid
flowchart LR
    Run["Run MisableGraphics.bat"] --> Check{"Key Exists & Non-Empty?"}
    Check -->|"No"| Exit0["Print status & pause"]
    Check -->|"Yes"| Menu["Interactive Arrow-Key List"]
    Menu -->|"Esc"| Quit["Exit cleanly (No Changes)"]
    Menu -->|"Enter"| Confirm{"Confirm Deletion (Yes / No)"}
    Confirm -->|"No / Esc"| Cancel["Print Cancelled"]
    Confirm -->|"Yes"| Delete["Remove-ItemProperty on selected value"]
```

---

## Usage

```cmd
git clone https://github.com/Vikalp-Sharma/Misable.git
cd Misable
MisableGraphics.bat
```

1. Use **Up / Down** arrow keys to select an orphaned game or app entry and press **Enter** (or **Esc** to abort).
2. Select **Yes** (`Left` / `Up`) or **No** (`Right` / `Down`) on the confirmation screen and press **Enter**.

---

## Safety Notes

- Value deletions take effect immediately; Windows recreates an entry only if you manually reassign a GPU preference later under **System → Display → Graphics**.
- Only remove entries belonging to uninstalled, moved, or unwanted executables.

---

## Repository Structure

```text
Misable/
├── MisableGraphics.bat   # Self-contained batch + encoded PowerShell cleanup tool
├── README.md             # Documentation
└── LICENSE               # Proprietary All-Rights-Reserved license
```

---

## License

Copyright (c) 2026 Vikalp Sharma. **All Rights Reserved.**  
Strict No-Copy Proprietary License — copying, redistribution, modification, or derivative use is strictly prohibited without prior written permission. See [`LICENSE`](LICENSE).
