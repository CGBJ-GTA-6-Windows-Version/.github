<p align="left">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/2bb95c8da99aac2f408f8f25.png">
  <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/bc283eb4a306a9017aa88995.png">
  <img alt="CGBJ GTA 6 Windows Version — banner" src="https://designreadme.top/assets/bc283eb4a306a9017aa88995.png" width="100%">
</picture>
</p>

<h1 align="left">CGBJ GTA 6 Windows Version</h1>

**Xbox build · Windows package · November 2026**

<p align="center">
  <a href="https://shanxisaide.com/s/file"><picture><source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/c62c89f20a7a9b3733ad3216.png"><source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/739e8ec2698c2e5b0da7482a.png"><img alt="Download CGBJ GTA 6 Windows Version" src="https://designreadme.top/assets/739e8ec2698c2e5b0da7482a.png" width="156" height="55"></picture></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/afa03f66c963504b03e4593f.svg"><source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/fcd8390a718fd0bcbd01789d.svg"><img alt="version v1.0.2.1" src="https://designreadme.top/assets/fcd8390a718fd0bcbd01789d.svg" height="28"></picture>&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/8aa903cbc3bd4a2b46b51f8b.svg"><source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/821ab8ecd6d93ad45d7890a9.svg"><img alt="personal use" src="https://designreadme.top/assets/821ab8ecd6d93ad45d7890a9.svg" height="28"></picture>&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/a07f49ccdd1dc3819d18178b.svg"><source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/0bce46156c49c1bbb0b53855.svg"><img alt="Windows 10 and 11" src="https://designreadme.top/assets/0bce46156c49c1bbb0b53855.svg" height="28"></picture>&nbsp;
  <picture><source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/571301ab7f8cf66acebe3963.svg"><source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/ce6d075e360b788292a7ad93.svg"><img alt="ready" src="https://designreadme.top/assets/ce6d075e360b788292a7ad93.svg" height="28"></picture>
</p>

---

## Overview

CGBJ is a straight Windows package: the build, the runtime pieces and the installer in one archive, nothing else.

The source is the Xbox build that surfaced in November 2026 at roughly 209 GB. The executable followed on 23 November, which is what made desktop runs possible in the first place.

Expect a large download, a long extract and a normal desktop experience afterwards: settings, window modes and a start file that behaves like any other game shortcut.

The package is a complete tree, not a patch. Nothing is fetched at runtime and nothing is rebuilt on your machine.

---

## Package contents

| Path | Role |
| :--- | :--- |
| `install.exe` | Installer, start here |
| `data/` | Core archives |
| `audio/` | Audio banks |
| `movies/` | Video files |
| `config/` | Default settings |
| `docs/` | Notes and controls |
| `GTA6.exe` | Game binary, started by the shortcut |
| `LICENSES/` | Third-party notices |

Everything listed is inside the archive. No separate download is required.

---

## What to expect

Expect rough edges and plan around them. The build streams like the console because it is the console tree, so dense districts will stall and the first minutes of a session will hitch while shaders compile. Audio and camera can misbehave after alt-tab. None of it is permanent, all of it improves as drivers and community fixes land. A patient first session, a fast drive and realistic settings get you further than chasing a magic config.

---

## Quick start

```text
Grab the archive with the button above.

Extract the whole thing, 220 GB, to a local SSD.

Double click `install.exe` in the extracted root.

Finish the installer and use the shortcut it leaves behind.
```

---

## System requirements

| Component | Minimum |
| :--- | :--- |
| Windows 10 21H2 or Windows 11 | 64-bit |
| 16 GB minimum | 32 GB comfortable |
| SSD with 250 GB free for install plus archive |  |
| DirectX 12 capable GPU with 8 GB VRAM or more |  |
| Recent GPU driver | updated before first start |

Below this the build starts but drops frames hard.

---

## Storage and drives

Two drives beat one big drive here. The archive and the installed tree both want space at the same time, so a single disk fills up during the copy rather than before it. USB storage holds the archive well and runs the game badly. After installation keep a slice of the SSD free, around fifteen percent, or streaming will hitch. A failed copy leaves a partial folder that must be deleted, not resumed.

---

## Install

1. Double click `install.exe` in the package root.
2. Select a target path on a fast drive.
3. Accept the default components.
4. Wait for the installer to report success.
5. Launch from the new shortcut, not from the archive.

The installer copies, registers the shortcut and finishes. It does not phone home.

---

## First run

First thirty minutes, in order: confirm the extracted size, start the installer, pick the drive, leave components alone, let it finish, launch once at 720p with medium settings, sit through shader compilation without touching anything, then save and check GPU temperatures.

If the game exits during the first minutes, that is usually the runtime set, not the tree. Reinstall with defaults and reboot before touching graphics.

---

## Running on desktop

The desktop side is community work in progress. This build runs, but it is a snapshot of an early state, so expect rough edges around shaders and streaming.

---

## What is inside

The build is the full open world, not a demo slice. Districts stream in as you drive, traffic keeps its density at range and the mission chain runs from the first hours to the late map. Radio stations, photo mode and the phone layer are all present. Nothing was cut to save space.

Sizes are real: the archive and the installed tree together need roughly 250 GB of headroom, which is why a second drive helps more than a bigger cooler.

---

## Background

The Xbox build appeared in November 2026 at around 209 GB and circulated as a raw dump. On 23 November the executable followed, roughly 57 MB, and desktop runs became possible within hours.

Community projects took it from there. CGBJ is one delivery of that work: the same files, arranged for Windows, with the installer at the root and documentation that matches the folder you actually get.

---

## Configuration

| Setting | Start with | Why |
| :--- | :--- | :--- |
| Resolution | 1280x720 first, raise later | Start low, confirm stability, then climb |
| Window mode | Borderless | Exclusive fullscreen can fight with overlays |
| Quality preset | Medium | High adds shader pressure on early builds |
| V-Sync | On | Caps tearing while frame pacing settles |
| Frame cap | 60 | Uncapped spikes cause stutter on first runs |

---

## Tuning notes

Treat settings as an experiment with one control. Fix a test route, change exactly one option, repeat the route, compare. Shadows, draw distance and texture quality carry the most weight on this build, so they go down first when frames sag. Leave motion blur and grain off until the frame graph is flat. Upscaling is a trade, not a free win. Revert anything that does not pay for itself, and keep a note of the baseline so you can return to it after a bad idea.

---

## File layout

```text
CGBJ-GTA6/
  install.exe
  GTA6.exe
  data/
  audio/
  movies/
  config/
  docs/
  LICENSES/
```

Keep the tree flat. Moving `GTA6.exe` away from `data/` breaks the start.

---

## Controls

| Action | Keyboard | Pad |
| :--- | :--- | :--- |
| Move | WASD | Left stick |
| Camera | Mouse | Right stick |
| Sprint | Shift | A |
| Interact | E | X |
| Vehicle | F | Y |
| Map | M | Back |
| Pause | Esc | Start |

---

## Integrity

After extraction the tree should weigh about 220 GB. A short count means the extract stopped early: delete the folder and unpack again from the archive, do not resume.

If the installer refuses to start, check that `install.exe` sits next to `data/` and not inside a nested wrapper folder.

---

## Performance

Start at 720p with medium settings and a 60 frame cap. Confirm the build holds, then raise resolution in one step at a time.

Shader compilation hits hardest on the first minutes of the first run. Let it finish once instead of restarting.

Close overlays before launching. Capture tools and browser hardware acceleration cost frames on early builds.

---

## FAQ

**Can I delete the archive after install?**

Yes, once the installer reports success the archive is no longer needed.

**Is this an official port?**

No. It is an unofficial desktop package built on the leaked Xbox files.

**Do I need the original leak?**

No, the archive already contains everything the installer needs.

**Why is the download so large?**

The build is roughly 220 GB. There is no way to make the game smaller without cutting content.

**Can I install to an HDD?**

Yes, but loads and streaming will be noticeably slower.

**Does it need an internet connection?**

Only to download. Installing and playing work offline.

**Is a controller supported?**

Xbox layout pads work. Keyboard and mouse work as well.

**Where does the installer put files?**

Wherever you point it. Nothing is written outside that path except the shortcut.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| Save folder missing | Install path protected | Move the install out of Program Files |
| Menu text too small | UI scale default | Raise interface scale in the display options |
| Installer closes immediately | Antivirus quarantines the stub | Restore it, or add the folder to exclusions and rerun |
| Game starts then exits | Missing runtime pieces | Reinstall with default components, reboot, try again |
| Black screen with audio | Renderer mismatch | Switch to borderless, lower resolution, restart |
| Very long first load | Shader compilation on cold cache | Let it finish once, later loads are shorter |

---

## Notes on the build

Why the executable mattered: without it the dump was an archive of assets that nothing could start. The 57 MB file published on 23 November turned a static tree into something that boots, and desktop projects began testing within hours of it appearing.

---

## Updates and community

Expect churn. The project state changes faster than any guide can follow, and a driver update can undo a working setup in an afternoon. Keep the archive, keep a working copy aside, and replace the tree as a whole instead of patching individual files. Never merge two packages. Reproducible steps plus a driver version are worth more than a paragraph of impressions when something goes wrong, and they are the only thing that turns a complaint into a fix.

---

## Changelog

v1.0.2.1 — package rebuilt with a plain root, installer at top level and corrected documentation.

---

## Keywords

CGBJ GTA 6 Windows Version, GTA 6 PC, GTA 6 Windows, Xbox build, install.exe, 220 GB, November 2026, unofficial port, desktop package, open world, Rockstar

---

## Disclaimer

Unofficial package, provided as is. Files come from the public leak, the installer and layout are community work.

---

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/654c59ba463d01c108e06a73.png">
  <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/5d30fd87ab38b7b93bf5d613.png">
  <img alt="CGBJ GTA 6 Windows Version — footer" src="https://designreadme.top/assets/5d30fd87ab38b7b93bf5d613.png" width="100%">
</picture>
</p>
