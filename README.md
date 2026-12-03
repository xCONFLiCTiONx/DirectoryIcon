<img src="icon.ico" width="64" align="left" style="margin-right: 20px; border-radius: 10px;">

# DirectoryIcon

**DirectoryIcon (Windows Directory Icon Tool) is a lightweight Windows utility for customizing standard and stubborn system folder icons via `desktop.ini`, Known Folder registry overrides, and instant shell refresh.**

Instead of manually editing hidden `desktop.ini` files, fighting File Explorer's icon cache, or wondering why Windows ignores icon changes on special folders like Downloads and Favorites, DirectoryIcon automates every required file attribute, registry update, and shell notification in one clean interface.

---

## Why DirectoryIcon?

- **Windows ignores `desktop.ini` without exact attributes** — folders must carry the Read-Only or System flag and `desktop.ini` must be configured properly for Explorer to honor custom icons.
- **Known System Folders resist standard customization** — directories like Downloads, Documents, or Favorites require registry-level handling in addition to `desktop.ini`.
- **Explorer caches old icons stubbornly** — manual edits rarely show up without sending shell change notifications or restarting Explorer.
- **DirectoryIcon handles the full pipeline** — combining the native Windows icon picker, live attribute toggles, Known Folder registry overrides, one-click reset, and forced Explorer refresh.

---

## Key Features

- **Native Icon Picker (`.ico`, `.dll`, `.exe`)** — Browse standalone `.ico` files or extract embedded icons directly from system libraries like `imageres.dll` and `shell32.dll` using Win32 `PickIconDlg`.
- **Known Folder Registry Support** — Automatically detects Windows Known Folders and applies the necessary registry updates so custom icons stick reliably.
- **Live Folder & `desktop.ini` Attribute Controls** — Toggle **Hidden**, **System**, and **Read-only** flags for both the target directory and its `desktop.ini` file with immediate shell updates.
- **Global Explorer Visibility Toggles** — Switch Windows Explorer's **Show Hidden Files** and **Show System Files** settings directly from the window with instant `WM_SETTINGCHANGE` broadcast.
- **One-Click Reset & Force Refresh** — Restore any folder and its `desktop.ini` back to default, or restart Windows Explorer on demand to clear stubborn icon caches.
- **Context Menu & Dark Mode Ready** — Accepts a folder path via CLI (`DirectoryIconTool.exe "%1"`) for [xToolsMenu](https://github.com/xCONFLiCTiONx/xToolsMenu) or Explorer right-click integration, and automatically follows Windows Dark/Light mode.

---

## How It Works

1. **Select the Target Folder** — Browse to any folder or launch `DirectoryIconTool.exe "%1"` directly from a context menu; existing `desktop.ini` settings and attributes load automatically.
2. **Pick an Icon Source** — Choose an `.ico` file or select an embedded icon index from `.dll`/`.exe` libraries like `imageres.dll` and `shell32.dll`.
3. **Apply & Notify Windows Shell** — Click **Write desktop.ini and Refresh Icon** to write `[.ShellClassInfo]`, apply Known Folder registry overrides, set folder/file attributes, and broadcast `SHChangeNotify`.
4. **Fine-Tune or Reset Anytime** — Toggle hidden/system visibility live, restart Windows Explorer if needed, or click **Reset Folder & desktop.ini to Default** to revert cleanly.

---

## Privacy & Security

- **100% Local Execution** — Operates strictly on your local filesystem and Windows Registry with zero network access or telemetry.
- **Explicit Elevation Only When Needed** — Requests Administrator privileges via `app.manifest` solely to modify protected system folders and Known Folder registry entries.
- **Zero External Dependencies** — Compiles directly against the built-in Windows .NET Framework 4.8 with no third-party packages.
- **Open & Inspectable** — Single-file C# source code licensed under GPL-3.0.

---

## How It Compares

| Capability | Manual `desktop.ini` / Folder Properties | DirectoryIcon |
|---|---|---|
| **Known System Folders** | Often reverts or ignores custom icons | Automatic Known Folder registry + `desktop.ini` handling |
| **Attribute Management** | Requires `attrib` CLI commands for folder & INI | Real-time checkboxes for folder, `desktop.ini`, and Explorer visibility |
| **Icon Cache Refresh** | Changes lag until reboot or manual kill | Instant `SHChangeNotify` plus one-click Explorer restart |
| **Context Menu Integration** | Not scriptable from standard Properties UI | CLI path argument support (`DirectoryIconTool.exe "%1"`) |

---

## Usage

1. **Select Folder:** Pick the directory you want to customize (or pass it via command line).
2. **Select Icon:** Choose an `.ico` file or a library (`shell32.dll`, `imageres.dll`) to pick from embedded icons.
3. **Apply:** Click **Write desktop.ini and Refresh Icon**.
4. **Instant Refresh:** Use the checkboxes to toggle visibility or folder attributes; Explorer will update immediately.

## Compilation & Build

The tool is written in C# and targets .NET Framework 4.8 for maximum compatibility without external dependencies.

### Requirements

- Windows 10 / 11
- .NET Framework 4.0 or higher (included with Windows)

### Build Command

Compile using the standard C# compiler (`csc.exe`) included with Windows:

```powershell
C:\Windows\Microsoft.NET\Framework64\v4.0.30319\csc.exe /target:winexe /win32manifest:app.manifest /win32icon:icon.ico /out:DirectoryIconTool.exe /reference:System.Windows.Forms.dll /reference:System.Drawing.dll DirectoryIconTool.cs
```

Or build the installer package:

```powershell
.\.build-Installer.ps1
```

### Files

- `DirectoryIconTool.cs` — Main source code.
- `app.manifest` — Application manifest for Administrator privileges.
- `icon.ico` — Application executable icon.

## License

Licensed under the **GNU General Public License v3.0**. See [LICENSE](LICENSE) and [PRIVACY.md](PRIVACY.md) for details.
