# VeyShell for Scoop

[VeyShell](https://github.com/1atex/VeyShell) is an open-source SSH and SFTP client for Windows x64. This bucket installs the portable archive from [GitHub Releases](https://github.com/1atex/VeyShell/releases). Scoop checks its SHA-256 digest before extraction.

## Install

With [Scoop](https://scoop.sh/) and Git installed, run these commands in PowerShell.

```powershell
scoop bucket add veyshell https://github.com/1atex/scoop-bucket
scoop install veyshell/veyshell
```

Open **VeyShell** from the Start menu or run `veyshell` in your terminal. The executable inside the archive is named `Veyra.exe`. The binaries use a self-signed certificate, so Windows may show an untrusted publisher warning.

## Update

```powershell
scoop update
scoop update veyshell
```

Use Scoop to manage this copy. A separately installed NSIS copy has its own update process.

## Uninstall

```powershell
scoop uninstall veyshell
scoop bucket rm veyshell
```

See the [source code and license](https://github.com/1atex/VeyShell) or [report a packaging issue](https://github.com/1atex/scoop-bucket/issues).
