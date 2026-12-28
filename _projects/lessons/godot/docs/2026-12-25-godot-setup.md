---
layout: post
title: Install Godot
description: Download Godot on Windows, Mac or Linux and set up the editor
permalink: /godot/setup
categories: [Godot]
author: Aryan Malik
breadcrumb: true
toc: true
---

**Step 1 of 5.** At the end of this page, Godot is open on your own computer and ready for the real OCS VR game.

Godot has no installer. You download one program, unzip it and open it.

## Pick the version

Use **Godot 4.7.2, standard**. The OCS VR game is made in that version, and a newer Godot can change the project files for everyone who shares them.

Take **standard**, not **.NET**. The .NET one is for writing C#, and these posts use GDScript.

## Download it

| Your computer | Download | Then |
| --- | --- | --- |
| Windows | [Godot 4.7.2 for Windows](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_win64.exe.zip) | Unzip it to a folder like `C:\Godot` and open the `.exe` |
| Mac | [Godot 4.7.2 for macOS](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_macos.universal.zip) | Unzip it and drag **Godot** into **Applications** |
| Linux | [Godot 4.7.2 for Linux](https://github.com/godotengine/godot/releases/download/4.7.2-stable/Godot_v4.7.2-stable_linux.x86_64.zip) | Unzip it, allow the file to run, and open it |

Other versions are on the [Godot download page](https://godotengine.org/download).

You need a Windows, Mac or Linux computer. Godot doesn't run on phones or Chromebooks.

**Two things that trip people up:**

- **Keep Godot and your projects out of OneDrive and iCloud.** Syncing locks files while Godot is writing them. Use a plain folder like `C:\Godot`.
- **Windows laptop with a Snapdragon chip?** Still use the Windows download above. The game's headset plugin has no ARM version for Windows.

## Open it for the first time

1. Open Godot. The **Project Manager** appears. It lists your projects, so it's empty for now.
2. If the words are too small or too big, click **Settings** at the top right and change **Display Scale**.
3. Leave the Project Manager open. You need it on the next page.

**Next:** [Open the OCS VR Game]({{ site.baseurl }}/godot/open-the-game)
