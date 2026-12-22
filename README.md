# GlassBackup

**GlassBackup** is a Windows desktop application for making secure, incremental backups of the folders you care about to a NAS or any other storage location (local/network folder, WebDAV, SFTP or FTP), with optional AES-256-GCM encryption. It also lets you clone a whole drive or folder to another disk, capture a full Windows system image, and restore that image onto a brand-new disk.

Built with Electron. The interface is in Spanish.

---

## Downloads

| File | Description |
|---|---|
| `GlassBackup-Setup-1.0.0.exe` | Installer (NSIS). Installs GlassBackup, creates Desktop and Start Menu shortcuts, and lets you choose the installation folder. |
| `GlassBackup-Portable-1.0.0.exe` | Portable version. No installation needed — just run it. |

Both files are attached to the **Releases** section of this repository.

> The builds are not code-signed, so Windows SmartScreen may show a warning the first time you run them. Choose *More info → Run anyway*.

---

## What it is for

- Keep **versioned, incremental backups** of specific folders (documents, photos, projects...) on a NAS or remote server.
- Protect backups with **AES-256-GCM encryption** so nobody can read them on the destination.
- **Restore** any file from any previous snapshot, to the original location or somewhere else.
- Create and restore **Windows System Restore points** (snapshots of Windows) from the same app.
- **Clone** a drive or folder to a new disk/location, or create a full **system image (.wim)** of Windows and apply it to a new disk to migrate your system.

---

## Features

### Backup
- Choose any number of folders to back up, each with its own exclusion filters (one pattern per line, e.g. `node_modules`, `*.tmp`).
- Incremental backups: only new or modified files are uploaded after the first copy.
- Every backup creates a **snapshot** (point-in-time version) so you can go back to an earlier state.
- Retention: keeps the last *N* snapshots (default 15) and removes older ones automatically.
- Scheduling: manual, daily at a chosen time, or every *N* hours.
- Start with Windows, minimize to tray, and desktop notifications.

### Destinations
- **Local / network folder** — any local path, external drive, or SMB share (`\\NAS\share\folder`).
- **WebDAV** — Nextcloud, ownCloud, Synology WebDAV Server, etc. (option to allow self-signed certificates).
- **SFTP** — SSH server with password or private key.
- **FTP** — plain or FTPS.

A "Test destination" button checks the connection and reports whether the repository already exists and whether it is encrypted.

### Security
- Optional end-to-end encryption of the backup repository with **AES-256-GCM** (key derived from your password with scrypt).
- Passwords for destinations and encryption are stored encrypted with the Windows DPAPI (`safeStorage`), never in plain text.
- Encrypted repositories ask for the password when backing up or restoring; a wrong password is rejected.

### Restore
- Browse the snapshots stored on the destination and restore a whole snapshot or selected files.
- Restore to the original path or to a different folder.
- Works with encrypted repositories (asks for the password).

### Windows snapshots (System Restore)
- Lists existing Windows System Restore points.
- Creates a new restore point (with a description).
- Restores the system to a selected restore point.
- Opens the Windows System Protection settings directly.

### Clone (new)
Three ways to copy your system or data to a new disk/location:

1. **Drive or folder** — copies a whole drive (`D:\`) or folder to another drive or folder (local, external or UNC network path) using Windows `robocopy` in backup mode (copies protected/hidden system files, preserves timestamps and attributes).
   - *Add / update* mode: copies new or changed files without deleting anything on the destination.
   - *Mirror* mode: makes the destination identical to the source (extra files on the destination are removed).
   - Excludes `$RECYCLE.BIN`, `System Volume Information`, `pagefile.sys`, `hiberfil.sys` and `swapfile.sys`.
   - Shows live progress: files copied, bytes, speed and current file.

2. **System image (Windows)** — captures the complete Windows system drive (`C:\`) into a single `.wim` file (using `dism /Capture-Image`), with fast or maximum compression and optional integrity verification. The image can be saved to another disk or a network share. Live progress percentage is shown.

3. **Clone image to a new disk** — writes a `.wim` image onto a new (non-system) disk: partitions the disk (GPT + EFI partition for UEFI systems, MBR + active partition for BIOS systems), applies the image with `dism /Apply-Image`, and makes the disk bootable with `bcdboot`. After that you only need to change the boot order in the BIOS/UEFI to start Windows from the new disk.

Clone operations run elevated (Windows will show a UAC prompt) and can be cancelled from the progress overlay. Safety checks prevent cloning a drive onto itself, into a subfolder of itself, or onto the system disk, and warn when there may not be enough free space.

### History
- Every backup, restore, Windows snapshot and clone operation is recorded with date, status, size and details.
- History can be cleared from the app.

---

## How to use it

### 1. Install / run
Run `GlassBackup-Setup-1.0.0.exe` and follow the wizard, or simply run `GlassBackup-Portable-1.0.0.exe`.

### 2. Add folders to back up
Open **Carpetas** → add the folders you want to protect. You can enable/disable each folder individually.

### 3. Configure the destination
Open **Destino** → choose the type (Local/network folder, WebDAV, SFTP or FTP) → fill in the path/server and credentials → **Comprobar destino** → **Guardar destino**.

### 4. (Optional) Enable encryption
Open **Seguridad** → enable encryption → enter a password (twice). You can choose whether the app remembers it. Keep this password safe: without it the encrypted backups cannot be restored.

### 5. Run a backup
On the **Inicio** page press **Hacer copia ahora**. A progress overlay shows files, bytes and speed. When finished, a new snapshot is created on the destination.

To automate it, open **Ajustes** and enable the schedule (daily at a time, or every N hours), start with Windows, notifications and minimize to tray.

### 6. Restore files
Open **Restaurar** → select a snapshot → choose what to restore and where → restore. Encrypted repositories ask for the password.

### 7. Windows restore points
Open **Snapshot de Windows** → create a restore point before big changes, or restore to a previous one.

### 8. Clone a drive, folder or the system
Open **Clonar**:
- **Unidad o carpeta** tab: pick source and destination (drive dropdown or *Examinar...*), choose *Añadir / actualizar* or *Espejo*, and press **Iniciar clonado**.
- **Sistema (Windows)** tab:
  - *Crear imagen del sistema*: choose a destination folder (another disk or NAS), file name, compression and verification → **Crear imagen del sistema**.
  - *Clonar imagen a un disco nuevo*: select the `.wim` file, select the target disk (only non-system disks are listed), confirm the warning and press **Clonar al disco nuevo**.

All clone operations ask for administrator permission (UAC) and can be cancelled.

---

## Requirements

- Windows 10/11 (x64).
- For cloning/system image: administrator rights (UAC).
- For system image capture/apply: `dism.exe` (included in Windows).
- For backups to a NAS: network access to the share/server.

---

## Where data is stored

- Configuration, history and Windows snapshot cache: `%APPDATA%\GlassBackup` (Electron `userData` folder).
- Backups: in the destination you configure (a repository folder with snapshots and manifests).
- System images: wherever you choose to save the `.wim` file.

---

## Troubleshooting

- **UAC prompt cancelled** — clone operations need administrator rights; run again and accept the prompt.
- **"No hay espacio suficiente"** — free space on the destination is smaller than the data to copy/capture. For system images try maximum compression or another destination.
- **Destination is a mapped network drive (e.g. `Z:`)** — clone operations translate mapped drives to their UNC path automatically, but the elevated process must be able to reach the share. Using the UNC path directly (`\\NAS\share`) is the most reliable option.
- **Portable app cannot be overwritten while running** — close GlassBackup (including the tray icon → *Salir*) before replacing the executable.
- **SmartScreen warning** — the builds are unsigned; choose *More info → Run anyway*.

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
