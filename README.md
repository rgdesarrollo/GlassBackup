<p align="center">
  <img src="assets/logo.png" alt="GlassBackup logo" width="128" height="128" />
</p>

<h1 align="center">GlassBackup</h1>

<p align="center">
  <strong>Secure, incremental backups, restore, Windows restore points and full drive/system cloning — in one clean Windows app.</strong>
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Version" src="https://img.shields.io/badge/version-1.0.0-6366f1?style=for-the-badge" /></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-7c3aed?style=for-the-badge&logo=windows&logoColor=white" />
  <img alt="Electron" src="https://img.shields.io/badge/Electron-45-06b6d4?style=for-the-badge&logo=electron&logoColor=white" />
  <img alt="License" src="https://img.shields.io/badge/license-MIT-22c55e?style=for-the-badge" />
</p>

<p align="center">
  <a href="../../releases/latest"><strong>⬇ Download for Windows</strong></a>
</p>

---

## Overview

**GlassBackup** is a Windows desktop application for protecting the folders you care about and for migrating your system to a new disk.

It makes **incremental, versioned backups** of selected folders to a NAS or any other storage location — local/network folder, WebDAV, SFTP or FTP — with optional **AES-256-GCM end-to-end encryption**. Every backup creates a snapshot you can browse and restore from at any time.

It also includes **Windows System Restore points**, and a **Clone** section that copies a whole drive or folder to another disk, captures a full **Windows system image (`.wim`)**, and writes that image onto a brand-new disk to migrate Windows.

Built with Electron. The interface is in Spanish.

---

## Screenshots

<p align="center">
  <img src="assets/screenshots/home.png" alt="GlassBackup home" width="820" />
</p>

<table>
  <tr>
    <td width="50%"><img src="assets/screenshots/folders.png" alt="Folders" /></td>
    <td width="50%"><img src="assets/screenshots/restore.png" alt="Restore" /></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/screenshots/clone.png" alt="Clone drive or folder" /></td>
    <td width="50%"><img src="assets/screenshots/clone-system.png" alt="System image and disk clone" /></td>
  </tr>
</table>

---

## Features

| | Feature | What it does |
|---|---|---|
| 🗂️ | **Folder backups** | Back up any number of folders, each with its own exclusion filters (`node_modules`, `*.tmp`, ...). |
| ⚡ | **Incremental & versioned** | Only new or changed files are uploaded after the first copy. Every run creates a snapshot. |
| 🗄️ | **Multiple destinations** | Local/network folder (SMB `\\NAS\share`), WebDAV (Nextcloud, Synology, ownCloud...), SFTP (password or private key) and FTP/FTPS. |
| 🔐 | **AES-256-GCM encryption** | Optional end-to-end encryption of the repository (scrypt key derivation). Passwords are stored with Windows DPAPI, never in plain text. |
| ♻️ | **Restore** | Browse snapshots, restore a whole snapshot or selected files to the original or a different folder. |
| 🕒 | **Scheduling** | Manual, daily at a chosen time, or every N hours. Start with Windows, minimize to tray, desktop notifications. |
| 🧹 | **Retention** | Keep the last *N* snapshots (default 15); older ones and their exclusive data are removed automatically. |
| 🖥️ | **Windows restore points** | List, create and restore Windows System Restore points from the app. |
| 💽 | **Clone drive / folder** | Copy a drive or folder to another disk or location with `robocopy` in backup mode. *Add/update* or *Mirror* mode, protected/hidden files included, live progress. |
| 📦 | **System image (.wim)** | Capture the complete Windows drive with `dism /Capture-Image` — fast or maximum compression, optional integrity check. |
| 🚀 | **Clone image to a new disk** | Partition a new disk (GPT+EFI for UEFI, MBR for BIOS), apply the `.wim` and make it bootable with `bcdboot`. |
| 📜 | **History** | Every backup, restore, snapshot and clone is recorded with date, status, size and details. |

---

## Download

Both files are attached to the **[latest release](../../releases/latest)**:

| File | Description |
|---|---|
| `GlassBackup-Setup-1.0.0.exe` | Installer (NSIS). Installs GlassBackup, creates Desktop and Start Menu shortcuts and lets you choose the installation folder. |
| `GlassBackup-Portable-1.0.0.exe` | Portable version. No installation needed — just run it. |

> The builds are not code-signed, so Windows SmartScreen may show a warning the first time. Choose **More info → Run anyway**.

---

## Quick start

1. **Install or run** — run `GlassBackup-Setup-1.0.0.exe` and follow the wizard, or simply launch `GlassBackup-Portable-1.0.0.exe`.
2. **Add folders** — open **Carpetas** and add the folders to protect. You can enable/disable each one and add exclusion filters.
3. **Choose destination** — open **Destino**, pick the type (Local/network folder, WebDAV, SFTP or FTP), fill in the path/server and credentials, press **Comprobar destino**, then **Guardar destino**.
4. **(Optional) Encrypt** — open **Seguridad**, enable encryption and set a password. Keep it safe: without it the encrypted backups cannot be restored.
5. **Back up** — press **Hacer copia ahora** on the **Inicio** page. A progress overlay shows files, bytes and speed, and a new snapshot is created on the destination.
6. **Automate** — in **Ajustes** enable the schedule (daily at a time or every N hours), start with Windows, notifications and minimize to tray.

---

## How to use it

### Restore files
Open **Restaurar** → select a snapshot → choose the files to restore and the destination (original path or another folder) → restore. Encrypted repositories ask for the password.

### Windows restore points
Open **Snapshot de Windows** → create a restore point before big changes, or restore the system to a previous one. The button *Abrir Protección del sistema* opens the Windows settings directly.

### Clone a drive or folder
Open **Clonar** → **Unidad o carpeta**:

- Pick the **source** and **destination** from the drive dropdowns or with **Examinar...** (local drives, external disks or UNC network paths).
- Choose the copy mode:
  - **Añadir / actualizar** — copies new or changed files without deleting anything on the destination.
  - **Espejo (idéntico)** — makes the destination identical to the source (extra files on the destination are removed).
- **Copiar archivos protegidos y ocultos** uses `robocopy` backup mode (`/B`). `$RECYCLE.BIN`, `System Volume Information`, `pagefile.sys`, `hiberfil.sys` and `swapfile.sys` are always excluded.
- Press **Iniciar clonado**. Windows asks for administrator permission (UAC); the progress overlay shows files, bytes, speed and the current file, and can be cancelled.

### Create a Windows system image
Open **Clonar** → **Sistema (Windows)**:

- Choose the **destination folder** for the image (another disk or a network share), the **file name** (`.wim`) and **compression** (fast or maximum).
- Optionally enable **Verificar integridad**.
- Press **Crear imagen del sistema**. The image captures the whole Windows drive (`C:\`) with `dism /Capture-Image`; live progress percentage is shown.

### Clone the image to a new disk
In the same **Sistema (Windows)** tab, under **Clonar imagen a un disco nuevo**:

1. Select the `.wim` file (its name and uncompressed size are shown).
2. Select the **target disk** — only disks that do not contain the system are listed.
3. Confirm the warning and press **Clonar al disco nuevo**.

GlassBackup partitions the disk (GPT + EFI partition on UEFI systems, MBR + active partition on BIOS systems), applies the image with `dism /Apply-Image` and makes it bootable with `bcdboot`. Then just change the boot order in the BIOS/UEFI to start Windows from the new disk.

> Safety checks prevent cloning a drive onto itself, into a subfolder of itself, or onto the system disk, and warn when there may not be enough free space.

---

## Requirements

- **Windows 10 / 11 (x64)**
- **Administrator rights (UAC)** for clone and system image operations
- `dism.exe`, `robocopy.exe`, `diskpart.exe` and `bcdboot.exe` — all included in Windows
- Network access to the NAS/server for remote destinations

---

## Where data is stored

| Data | Location |
|---|---|
| Configuration, history, Windows snapshot cache | `%APPDATA%\GlassBackup` |
| Backups | The destination you configure (repository folder with snapshots and manifests) |
| System images | Wherever you save the `.wim` file |

---

## Troubleshooting

- **UAC prompt cancelled** — clone operations need administrator rights; run again and accept the prompt.
- **"No hay espacio suficiente"** — free space on the destination is smaller than the data to copy/capture. For system images try maximum compression or another destination.
- **Destination is a mapped network drive (e.g. `Z:`)** — clone operations translate mapped drives to their UNC path automatically, but the elevated process must be able to reach the share. Using the UNC path directly (`\\NAS\share`) is the most reliable option.
- **Portable app cannot be overwritten while running** — close GlassBackup (including the tray icon → *Salir*) before replacing the executable.
- **SmartScreen warning** — the builds are unsigned; choose **More info → Run anyway**.

---

## Building from source (for developers)

```bash
npm install --ignore-scripts
node node_modules/electron/install.js
npm test          # integration tests
npm run dist      # builds Setup + Portable into dist/
```

The app is written in plain JavaScript (Electron main process + renderer) with no UI framework. Tests live in `test/run-tests.js`.

---

## License

MIT © EdwardTech
