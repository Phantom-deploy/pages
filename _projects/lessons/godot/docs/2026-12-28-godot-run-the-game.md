---
layout: post
title: Run the OCS VR Game
description: Find the scene the game starts with and run it with the buttons in the Godot toolbar
permalink: /godot/run-the-game
categories: [Godot]
author: Aryan Malik
breadcrumb: true
toc: true
---

**Step 3 of 5.** At the end of this page, the game is running on your computer, and you know which file started it.

You need `vr-game` open in Godot, from [step 2]({{ site.baseurl }}/godot/open-the-game).

## Find the main scene

A project can have hundreds of scenes. The one that opens first is the **main scene**.

1. Open **Project > Project Settings**.
2. Under **Application**, click **Run**.
3. Look at **Main Scene**. In our game it's `scenes/menus/menu.tscn`, the home menu.
4. Close the window. You don't need to change anything.

You can see the same thing in `project.godot`, which is a text file:

```text
[application]

run/main_scene="res://scenes/menus/menu.tscn"
```

## Run it

The run buttons are at the top right of the editor. They're the same on Windows, Mac and Linux.

![The run buttons at the top right of the Godot editor]({{ site.baseurl }}/images/projects/godot/run-buttons.png)

| Button, from the left | What it does |
| --- | --- |
| Play sign | **Run Project.** Starts the main scene, so the whole game |
| Two bars | Pauses the game |
| Square | Stops the game |
| Clapperboard with a play sign | **Run Current Scene.** Starts only the scene you have open |
| Clapperboard with a folder | Lets you choose a scene to start |

1. Click **Run Project**, the play sign.
2. The game opens in its own window and shows the home menu.
3. Click the square to stop it, or close the game's window.

You don't need a headset. Without one, the game runs in a window and you play with the mouse.

## Run one scene by itself

This is how you test the part you're working on, without going through the menu.

1. In the **FileSystem** panel, open `scenes`, then `setup_pc`, and double click `unbox.tscn`.
2. Click **Run Current Scene**, the clapperboard with the play sign.
3. You're at the desk with a new PC in its box. Press on a part, drag it and let go.
4. Stop it with the square.

## Read what the game says

The **Output** panel at the bottom of the editor shows messages from the game while it runs. If something breaks, look there first. Errors are red and name the script and the line.

## If something is wrong

| What you see | What to do |
| --- | --- |
| The run buttons are grey or nothing happens | The first import is still going. Wait for it to finish |
| The wrong thing starts | You clicked the clapperboard. Use the play sign for the whole game |
| A message about OpenXR in the Output panel | That's normal without a headset. The game still runs in a window |
| The game is slow | Close other big programs, and plug your laptop in |

**Next:** [Explore the OCS VR Game]({{ site.baseurl }}/godot/explore-the-game)
