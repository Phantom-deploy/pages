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

## Make a project

1. Open Godot. The **Project Manager** appears.
2. Click **Create**.
3. Name it `Catch the Coins` and choose where to save it. Godot makes a new folder for it there.
4. For **Renderer**, choose **Compatibility**. It runs on the most computers. For a Quest game you would choose **Mobile**.
5. Click **Create** again. The editor opens.

A Godot project is just a folder. The file `project.godot` marks it as a project, and everything else you make goes beside it. To open a project someone gave you, use **Import** in the Project Manager and pick its `project.godot`.

## Check that it works

1. In the **Scene** panel, click **2D Scene**. You get one node called `Node2D`.
2. Right click it, choose **Attach Script**, and click **Create**.
3. Delete everything in the new script and paste this in:

    ```gdscript
    extends Node2D


    func _ready() -> void:
    	print("Hello, Godot!")
    ```

4. Click **Run Current Scene** at the top right of the editor. It's the clapperboard with the play sign, the fourth button here. Save the scene as `hello.tscn` when Godot asks.

    ![The run buttons at the top right of the Godot editor]({{ site.baseurl }}/images/projects/godot/run-buttons.png)

An empty window opens, and `Hello, Godot!` appears in the **Output** panel at the bottom of the editor. That is your first Godot program.

**Copying code:** GDScript uses indentation like Python does. Use tabs, and don't mix tabs and spaces in one file.

**Next:** [Your First Godot Game]({{ site.baseurl }}/godot/first-game)
