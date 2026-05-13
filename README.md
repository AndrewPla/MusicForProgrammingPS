# MusicForProgrammingPS

A PowerShell module for [musicforprogramming.net](https://musicforprogramming.net) — browse episodes, download them, and start playback, all from the terminal.

Works on **Windows**, **macOS**, and **Linux** (PowerShell 5.1+ / PowerShell 7+).

---

## Installation

### Option A — Clone and import manually

```powershell
git clone https://github.com/AndrewPla/MusicForProgrammingPS.git
Import-Module ./MusicForProgrammingPS/MusicForProgrammingPS.psd1
```

### Option B — Copy to your module path (persistent)

```powershell
# Clone into your personal module directory so it auto-loads
$dest = Join-Path ($env:PSModulePath -split [IO.Path]::PathSeparator | Select-Object -First 1) 'MusicForProgrammingPS'
git clone https://github.com/yourname/MusicForProgrammingPS.git $dest
```

Then in any new session:

```powershell
Import-Module MusicForProgrammingPS
```

Or add that line to your PowerShell profile (`$PROFILE`) so it loads automatically.

---

## Quick Start

```powershell
# Browse what's available (local first, falls back to the RSS feed)
Get-MusicForProgramming

# Download a couple of episodes to the default location
Save-MusicForProgramming -EpisodeNumber 1, 2, 3

# Start playing — local files are preferred automatically
Start-MusicForProgramming

# Play a specific episode
Start-MusicForProgramming -EpisodeNumber 42
```

---

## Commands

### `Get-MusicForProgramming`

Returns episode information. Checks your local music directory first — if you have files downloaded, it returns those. If the directory is empty or doesn't exist yet, it fetches the episode list from the RSS feed.

```powershell
# Browse everything (local or online)
Get-MusicForProgramming

# Table view
Get-MusicForProgramming | Format-Table EpisodeNumber, Title, Duration, PublishedDate

# Specific episode
Get-MusicForProgramming -EpisodeNumber 78

# Only local files, no network request
Get-MusicForProgramming -Local

# Filter by artist
Get-MusicForProgramming | Where-Object Title -like '*Datassette*'

# Episodes longer than 2 hours
Get-MusicForProgramming | Where-Object Duration -gt '2:00:00'
```

---

### `Save-MusicForProgramming`

Downloads episodes to your local music directory with progress bars. Files are named using the standard convention (`music_for_programming_NN-artist.mp3`) so they work seamlessly with the other commands.

```powershell
# Download a single episode
Save-MusicForProgramming -EpisodeNumber 78

# Download several episodes
Save-MusicForProgramming -EpisodeNumber 1, 2, 3

# Download all Datassette episodes (piped from Get-)
Get-MusicForProgramming | Where-Object Title -like '*Datassette*' | Save-MusicForProgramming

# Download everything (will prompt for confirmation)
Save-MusicForProgramming -All

# Download everything, no prompt, return file objects
Save-MusicForProgramming -All -Confirm:$false -PassThru

# Re-download (overwrite existing files)
Save-MusicForProgramming -EpisodeNumber 42 -Force
```

---

### `Start-MusicForProgramming`

Plays an episode. Automatically prefers a local file over streaming.
Runs in the background by default. Use `Stop-MusicForProgramming` to stop playback,
or `-Foreground` if you want blocking playback.

```powershell
# Random episode (local if downloaded, otherwise streams)
Start-MusicForProgramming

# Specific episode
Start-MusicForProgramming -EpisodeNumber 42

# Explicitly random
Start-MusicForProgramming -Random

# Foreground (blocking) playback
Start-MusicForProgramming -EpisodeNumber 42 -Foreground
```

---

### `Stop-MusicForProgramming`

Stops the currently tracked background playback process.

```powershell
Stop-MusicForProgramming

# Force stop
Stop-MusicForProgramming -Force
```

---

## Default Music Directory

All three commands share a single `-Path` parameter that defaults to:

| Platform | Default path |
|---|---|
| macOS | `~/Music/MusicForProgramming` |
| Linux | `~/Music/MusicForProgramming` |
| Windows | `~\Music\MusicForProgramming` |

### Changing the default path

The cleanest way is `$PSDefaultParameterValues` in your PowerShell profile (`$PROFILE`):

```powershell
# Add this to your $PROFILE to permanently change the default for all three commands
$PSDefaultParameterValues['*-MusicForProgramming:Path'] = 'D:\Music\MFP'
```

This single entry covers `Get-MusicForProgramming`, `Save-MusicForProgramming`, and `Start-MusicForProgramming` because the wildcard `*-MusicForProgramming` matches all of them.

To open your profile for editing:

```powershell
code $PROFILE        # VS Code
notepad $PROFILE     # Notepad (Windows)
nano $PROFILE        # nano (macOS/Linux)
```

If the profile file doesn't exist yet:

```powershell
New-Item -ItemType File -Path $PROFILE -Force
```

---

## Playback Details

| Platform | Local file | Stream URL |
|---|---|---|
| macOS | `afplay` (blocking) | `open <url>` |
| Linux | `mpg123` / `mpv` / `ffplay` / `vlc` (first found) | `Start-Process <player>` or `xdg-open` |
| Windows | `Invoke-Item` (default app) | `Start-Process <url>` |

On Linux, install at least one CLI audio player for best results:

```bash
# Debian/Ubuntu
sudo apt install mpg123

# Fedora
sudo dnf install mpg123

# Arch
sudo pacman -S mpg123
```
